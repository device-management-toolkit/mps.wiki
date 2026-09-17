# Device power state cache

MPS caches the last successfully read power state for each managed device. This lets fleet applications retrieve power state for many devices through `GET /api/v1/devices` without opening a live WSMAN request for every device.

The existing live endpoint, `GET /api/v1/amt/power/state/:guid`, remains available when a caller needs a current reading.

## Live reads and power actions

Verified against [PR #2660](https://github.com/device-management-toolkit/mps/pull/2660), commit `7919d7a6`. The cache has three update paths:

| Trigger | Cache behavior |
| --- | --- |
| CIRA keepalive | Runs the background refresher when enabled and eligible. |
| `GET /api/v1/amt/power/state/:guid` | Sends the successful live response, then caches the reading already obtained. |
| `POST /api/v1/amt/power/action/:guid` | Sends the action response, then performs a new device read and caches it when the action succeeds as described below. |

A successful `GET /api/v1/amt/power/state/:guid` returns the live result first, then attempts to cache that same reading. A cache-write exception is logged and does not change the live response. Failed primary reads do not update the cache; the optional OS power-saving-state read falls back to `0` (unknown) on failure, including a timeout.

For `POST /api/v1/amt/power/action/:guid`, after a standard power action returns AMT success (`ReturnValue = 0`), MPS sends the action response, then reads the actual device power state and attempts to cache it. OS actions `500` (full power) and `501` (power saving) also trigger this read when the state-change call returns `0`; an OS action that reports the device is already in the requested state returns without an additional refresh. MPS does not infer the cached value from the requested action. A device may still be transitioning when the follow-up read occurs, and a failed follow-up primary read leaves the cache unchanged.

### POST power-action cache update

HTTP `200` alone does not trigger a cache update: the standard action must return numeric AMT `ReturnValue === 0`, or an OS state-change call must return numeric `0`. Rejected actions, unsupported or unknown OS states, and OS actions already at their target state skip the follow-up read.

```mermaid
sequenceDiagram
    participant Client
    participant Route as POST power/action/:guid
    participant AMT as Intel AMT device
    participant Cache as refreshCachedPowerState
    participant DB as Device database

    Client->>Route: Request power action
    Route->>AMT: Execute power action or OS state change
    AMT-->>Route: Action result
    Route-->>Client: HTTP response with action result
    opt Successful action requiring a follow-up read
        Route->>Cache: refreshCachedPowerState(req, guid)
        Cache->>AMT: getPowerState()
        AMT-->>Cache: Actual CIM power state
        Cache->>AMT: getOSPowerSavingState()
        AMT-->>Cache: IPS state, or use 0 if unavailable
        Cache->>DB: updatePowerState(values, readStartedAt, tenantId)
        DB-->>Cache: Updated or stale-write no-op
    end
```

The helper catches primary-read and database exceptions and logs them; they do not change the action response already sent. If the primary read fails or has no power state, it makes no cache write. An OS-state read failure, including a timeout, uses `0` and still permits caching the primary power state.

Code references: [GET cache update](https://github.com/device-management-toolkit/mps/blob/7919d7a614cd9e1aa8e023aa11592fc766e4cc21/src/routes/amt/getPowerState.ts#L36-L42), [standard POST action](https://github.com/device-management-toolkit/mps/blob/7919d7a614cd9e1aa8e023aa11592fc766e4cc21/src/routes/amt/powerAction.ts#L60-L63), [OS action](https://github.com/device-management-toolkit/mps/blob/7919d7a614cd9e1aa8e023aa11592fc766e4cc21/src/routes/amt/powerAction.ts#L129-L147), and [read-and-cache helper](https://github.com/device-management-toolkit/mps/blob/7919d7a614cd9e1aa8e023aa11592fc766e4cc21/src/utils/powerStateCache.ts#L24-L51).

These route-triggered updates remain active when `power_state_refresh_interval` is `0`. They do not reset the background refresher's schedule, failure count, or timeout suspension. The background refresher still updates devices that no client is actively reading.

Cache updates happen after the HTTP response, so a subsequent list request may arrive before the write finishes. The Sample UI also loads the device list before requesting each connected device's live power state. Its displayed state can therefore differ from the earlier list response. Cached state is a last-known observation, not a guarantee of immediate agreement with live reads or completion of a power transition.

## How background refresh works

An Intel AMT device normally sends a keepalive over its CIRA tunnel about every 30 seconds. MPS uses that keepalive to offer the connected device for refresh. There is no separate polling timer.

A refresh runs only when:

- background refresh is enabled;
- the device's CIRA socket is open;
- no refresh for that device is already running; and
- the device's next eligible refresh time has arrived.

```mermaid
flowchart TD
    A[CIRA keepalive] --> B{Refresh enabled?}
    B -- No --> Z[Skip]
    B -- Yes --> C{Socket open?}
    C -- No --> Z
    C -- Yes --> D{Refresh already in flight?}
    D -- Yes --> Z
    D -- No --> E{Device eligible now?}
    E -- No --> Z
    E -- Yes --> F[Wait for process-wide concurrency slot]
    F --> G[Read power state through DeviceAction]
    G --> H[Best-effort OS power-saving-state read]
    H -- Timeout --> N
    H --> I{Same connection still active?}
    I -- No --> J[Discard stale result]
    I -- Yes --> K[Write cache values and timestamp]
    K --> L[Reset failure count and schedule normal interval]
    G -- Timeout --> N[Suspend refresh until reconnect]
    G -- Other primary read failure --> M[Keep cached values and increase retry delay]
    K -- Database error --> M
```

Reads use the same `DeviceAction` and per-device limiter as live AMT operations. A process-wide Bottleneck limiter also caps the number of background reads across the MPS instance.

## Background refresh request sequence

```mermaid
sequenceDiagram
    participant AMT as Intel AMT device
    participant APF as APFProcessor
    participant MPS as MPSServer
    participant Cache as PowerStateRefresher
    participant Limit as Concurrency limiter
    participant Action as DeviceAction
    participant DB as Device database

    AMT->>APF: CIRA keepalive
    APF->>MPS: keepAliveRequest(guid)
    MPS->>Cache: maybeRefresh(guid, device)
    Cache->>Cache: Check enabled, socket, in-flight, and nextEligible
    Cache->>Limit: Schedule eligible refresh
    Limit->>Action: getPowerState()
    Action->>AMT: WSMAN Enumerate and Pull
    AMT-->>Action: CIM power state
    Limit->>Action: getOSPowerSavingState()
    Action->>AMT: WSMAN Get
    AMT-->>Action: IPS OS power-saving state
    Cache->>Cache: Verify connection state is still current
    Cache->>DB: updatePowerState(...)
    DB-->>Cache: Updated or stale-write no-op
```

If a device disconnects or reconnects while a background read is running, the refresher discards the old result. All cache writers use the read start time as `powerStateUpdatedAt`. PostgreSQL and MongoDB accept a write only when the stored timestamp is absent or no later than the incoming timestamp, preventing a completion with an older read-start timestamp from replacing a newer one.

## Cached fields

The device model exposes three server-owned, read-only fields:

| API field | PostgreSQL column | Meaning |
| --- | --- | --- |
| `powerState` | `powerstate` | Last successfully read CIM `PowerState` value |
| `osPowerSavingState` | `ospowersavingstate` | IPS `OSPowerSavingState` from the observation, or `0` (unknown) when unavailable |
| `powerStateUpdatedAt` | `powerstateupdatedat` | Start time of the read whose values were cached, not the write time or last state-change time |

The generic device update path does not write these fields, and device create or patch requests cannot seed or replace them.

Failed refreshes leave the previous values and timestamp unchanged. Consumers should use `powerStateUpdatedAt` to judge freshness and may combine it with `connectionStatus`, `lastSeen`, and `lastDisconnected`.

## Configuration

| Environment variable | `.mpsrc` key | Default | Accepted values |
| --- | --- | ---: | --- |
| `MPS_POWER_STATE_REFRESH_INTERVAL` | `power_state_refresh_interval` | 300 seconds | `30`–`86400`; `0` disables background refresh only |
| `MPS_POWER_STATE_REFRESH_JITTER` | `power_state_refresh_jitter` | 60 seconds | Any nonnegative integer |
| `MPS_POWER_STATE_MAX_CONCURRENT` | `power_state_max_concurrent` | 20 | `1`–`500` |

The first refresh after connection receives a random delay up to the configured jitter. This spreads work when many devices reconnect together.

## Background failure tracking and retries

Failure tracking is per device and exists only in the MPS process memory. A non-timeout primary power-state failure or a database exception increments the device's consecutive-failure count, preserves the existing cached row, and writes a warning log. Keepalives received before `nextEligible` are skipped and do not create additional errors.

For non-timeout failures, MPS continues retrying for as long as the device remains connected; there is no maximum attempt count and no permanent stop after 24 hours. The delay after failure number *n* is:

```text
min(refresh interval × 2^min(n, 6), 24 hours)
```

With the default five-minute interval, consecutive retry delays are 10, 20, 40, 80, 160, and 320 minutes. Further consecutive failures remain at 320 minutes. The 24-hour ceiling is reached only when the configured interval multiplied by 64 would exceed 24 hours.

A request timeout is treated differently because the timeout wrapper cannot cancel the underlying WSMAN request, which may continue occupying a per-device limiter slot. After a timeout, MPS suspends background refresh for that connection instead of scheduling another retry. Disconnecting removes the suspended entry, and reconnecting starts again with a zero failure count and a new jitter delay.

The failure count resets to zero after a successful refresh. Restarting MPS also loses the in-memory failure or suspension state.

The optional OS power-saving-state read is best effort for ordinary errors: MPS logs at `silly` level, uses `0` (unknown), and continues. A timeout from this read is propagated because its underlying request may still hold a limiter slot, so it suspends background refresh for the connection just like a primary-read timeout. A stale result from an old connection is discarded without changing the current connection's failure state.

## Database upgrade

Fresh PostgreSQL installations receive the cache columns from `data/initMPS.sql`. Before starting an upgraded MPS against an existing PostgreSQL database, follow the migration instructions in the [Device Management Toolkit documentation](https://github.com/device-management-toolkit/docs/pull/869).

`data/initMPS.sql` creates the columns for fresh installations; it does not migrate an existing table. Apply the separate `ALTER TABLE` migration even if background refresh is disabled. The migration is idempotent. MongoDB requires no schema migration; the fields are added when MPS first writes a successful reading.

## Scaling behavior

Only the MPS instance holding a device's CIRA tunnel performs background refresh for that device. Consequently, adding MPS instances does not multiply reads for an individual device. Per-device in-flight tracking prevents overlapping refreshes, while the process-wide limiter bounds total background work on each instance.
