# Device power state cache

MPS caches the last successfully read power state for each managed device. This lets fleet applications retrieve power state for many devices through `GET /api/v1/devices` without opening a live WSMAN request for every device.

The existing live endpoint, `GET /api/v1/amt/power/state/:guid`, remains available when a caller needs a current reading.

## How it works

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
    H --> I{Same connection still active?}
    I -- No --> J[Discard stale result]
    I -- Yes --> K[Write cache values and timestamp]
    K --> L[Reset failure count and schedule normal interval]
    G -- Timeout --> N[Suspend refresh until reconnect]
    G -- Other primary read failure --> M[Keep cached values and increase retry delay]
    K -- Database error --> M
```

Reads use the same `DeviceAction` and per-device limiter as live AMT operations. A process-wide Bottleneck limiter also caps the number of background reads across the MPS instance.

## Request sequence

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

If a device disconnects or reconnects while a read is running, MPS discards the old result. PostgreSQL and MongoDB writes also compare timestamps so an older reading cannot overwrite a newer cached value.

## Cached fields

The device model exposes three server-owned, read-only fields:

| API field | PostgreSQL column | Meaning |
| --- | --- | --- |
| `powerState` | `powerstate` | Last successfully read CIM `PowerState` value |
| `osPowerSavingState` | `ospowersavingstate` | Last successfully read IPS `OSPowerSavingState`; `0` means unknown |
| `powerStateUpdatedAt` | `powerstateupdatedat` | Time associated with the cached reading |

The generic device update path does not write these fields, and device create or patch requests cannot seed or replace them.

Failed refreshes leave the previous values and timestamp unchanged. Consumers should use `powerStateUpdatedAt` to judge freshness and may combine it with `connectionStatus`, `lastSeen`, and `lastDisconnected`.

## Configuration

| Environment variable | `.mpsrc` key | Default | Accepted values |
| --- | --- | ---: | --- |
| `MPS_POWER_STATE_REFRESH_INTERVAL` | `power_state_refresh_interval` | 300 seconds | `30`–`86400`; `0` disables refresh |
| `MPS_POWER_STATE_REFRESH_JITTER` | `power_state_refresh_jitter` | 60 seconds | Any nonnegative integer |
| `MPS_POWER_STATE_MAX_CONCURRENT` | `power_state_max_concurrent` | 20 | `1`–`500` |

The first refresh after connection receives a random delay up to the configured jitter. This spreads work when many devices reconnect together.

## Failure tracking and retries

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

The migration is idempotent. MongoDB requires no schema migration; the fields are added when MPS first writes a successful reading.

## Scaling behavior

Only the MPS instance holding a device's CIRA tunnel refreshes that device. Consequently, adding MPS instances does not multiply reads for an individual device. Per-device in-flight tracking prevents overlapping refreshes, while the process-wide limiter bounds total background work on each instance.
