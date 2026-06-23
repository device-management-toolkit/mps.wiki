# MPS (Management Presence Server) — Architecture Guide

This document provides a getting-started overview of the MPS architecture, its components, ports, APIs, and how it fits into the broader Device Management Toolkit.

---

## What is MPS?

MPS is a cloud-side microservice that maintains persistent TLS connections from Intel vPro® / Intel AMT devices via **CIRA** (Client-Initiated Remote Access). It exposes a REST API and WebSocket relay so management consoles can perform out-of-band operations—power control, KVM, SOL, certificates, and more—without the device being directly reachable on the network.

---

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    MPS Microservice (Node.js)                    │
├───────────────────────────────┬─────────────────────────────────┤
│   MPS Server (Port 4433)      │   Web Server (Port 3000)        │
│   ├─ TLS                      │   ├─ REST API  /api/v1/*        │
│   ├─ APF Protocol             │   ├─ WebSocket /relay/*         │
│   └─ Device CIRA Connections  │   │    (KVM / SOL / IDER)       │
│                               │   └─ Health & Version           │
└───────────────────────────────┴─────────────────────────────────┘
        ↕                                    ↕
   AMT Devices                         API Clients / Web UI
        
                        ↕
        ┌───────────────────────────────┐
        │   PostgreSQL (device state)   │
        │   Vault (secrets/passwords)   │
        │   Consul (config - optional)  │
        │   MQTT (events - optional)    │
        └───────────────────────────────┘
```

MPS runs **two servers in one process**:

| Server | Default Port | Purpose |
|--------|-------------|---------|
| **MPS Server** | 4433 | TLS endpoint for AMT devices connecting via CIRA |
| **Web Server** | 3000 | REST API + WebSocket relay for management clients |

---

## Ports & Network

| Service | Port | Protocol | Direction | Purpose |
|---------|------|----------|-----------|---------|
| MPS CIRA | **4433** | TLS 1.2+ | ← Inbound (devices) | Persistent device connections via APF |
| Web Server | **3000** | HTTP/WS | ← Inbound (clients) | REST API and WebSocket relay |
| PostgreSQL | 5432 | TCP | → Outbound | Device inventory, connection state |
| Vault | 8200 | HTTP | → Outbound | Device passwords & AMT credentials |
| Consul | 8500 | HTTP | → Outbound (optional) | Distributed configuration |
| MQTT Broker | user-defined | TCP/TLS | → Outbound (optional) | Lifecycle events |
| Kong Gateway | 443 | HTTPS | ← Inbound (optional) | API gateway with JWT auth |

### AMT Device Ports (tunnelled through CIRA)

| AMT Port | Service |
|----------|---------|
| 16992 | WSMAN (management commands) |
| 16994 | KVM (remote desktop) |
| 16995 | SOL (serial over LAN) |
| 16996 | IDER (IDE redirection) |

---

## Component Overview

```
src/
├── index.ts                    # Entry point, config loading, startup
├── server/
│   ├── mpsserver.ts            # TLS server, APF event handling, device auth
│   └── webserver.ts            # Express HTTP, JWT validation, WebSocket upgrade
├── amt/
│   ├── APFProcessor.ts         # APF protocol frame parser
│   ├── ConnectedDevice.ts      # Live device state (socket, credentials, limiter)
│   ├── CIRAChannel.ts          # Per-port channel to AMT device
│   ├── CIRAHandler.ts          # Sends WSMAN requests, digest auth, rate limiting
│   ├── HttpHandler.ts          # WSMAN-over-HTTP transport with digest auth
│   └── DeviceAction.ts         # High-level device operations (power, features, etc.)
├── routes/
│   ├── auth/                   # JWT token generation
│   ├── devices/                # Device CRUD, stats, tags, disconnect
│   ├── amt/                    # Power, features, certs, logs, KVM, alarms
│   ├── health/                 # Health check endpoint
│   ├── version/                # Version info
│   └── certs/                  # CIRA certificate
├── middleware/
│   ├── cira.ts                 # Verifies device is connected + tenant check
│   ├── validate.ts             # Request validation (express-validator)
│   └── custom/                 # Extension point for custom middleware
├── data/
│   ├── postgres/               # PostgreSQL provider
│   └── mongo/                  # MongoDB provider (alternative)
├── secrets/
│   └── vault/                  # HashiCorp Vault integration
├── utils/
│   ├── constants.ts            # Port definitions, timeouts, window sizes
│   ├── Environment.ts          # Singleton config holder
│   ├── MqttProvider.ts         # MQTT event publishing
│   └── wsRedirect.ts           # WebSocket ↔ CIRA bridge (KVM/SOL/IDER)
├── consul/                     # Consul config management (optional)
├── logging/                    # Winston logger
└── models/                     # TypeScript interfaces & types
```

---

## Protocol Stack

### Device → MPS (CIRA Connection)

```
AMT Device                           MPS (port 4433)
    │                                     │
    │──── TLS Handshake ─────────────────▶│
    │                                     │
    │──── APF PROTOCOLVERSION ───────────▶│
    │◀─── APF PROTOCOLVERSION ────────────│
    │                                     │
    │──── APF USERAUTH_REQUEST ──────────▶│  (MPS_PASSWORD from Vault)
    │◀─── APF USERAUTH_SUCCESS ───────────│
    │                                     │
    │◀──── APF KEEPALIVE (30s) ──────────▶│  (bidirectional heartbeat)
    │                                     │
    │  [Connection maintained indefinitely]│
```

### API Client → Device Operation (e.g., Power Action)

```
Client                Web Server             MPS Server           AMT Device
  │                      │                       │                     │
  │── POST /power/action ─▶│                     │                     │
  │                      │── ciraMiddleware ────▶│                     │
  │                      │   (find device)       │                     │
  │                      │◀── DeviceAction ──────│                     │
  │                      │                       │── CHANNEL_OPEN ────▶│ (port 16992)
  │                      │                       │◀─ CHANNEL_CONFIRM ──│
  │                      │                       │── WSMAN HTTP POST ─▶│
  │                      │                       │◀─ HTTP 401 (digest)─│
  │                      │                       │── WSMAN + Auth ────▶│
  │                      │                       │◀─ HTTP 200 (XML) ──│
  │◀── JSON Response ────│◀── Parsed result ─────│                     │
```

### WebSocket Relay (KVM/SOL/IDER)

```
Browser                Web Server                       AMT Device
  │                       │                                  │
  │── WS upgrade ────────▶│  (JWT in Sec-WebSocket-Protocol) │
  │                       │── Verify token ──▶ OK            │
  │                       │── CHANNEL_OPEN (port 16994) ────▶│
  │                       │◀─ CHANNEL_CONFIRM ───────────────│
  │                       │                                  │
  │◀════ Raw bytes (video frames / input) ══════════════════▶│
  │        (bidirectional streaming)                          │
```

---

## API Reference

All endpoints require a JWT Bearer token in the `Authorization` header (unless behind Kong which handles auth).

### Authentication

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/v1/authorize` | Login with username/password, returns JWT |
| GET | `/api/v1/authorize/redirection/{guid}` | Get short-lived token for WebSocket |

### Device Management

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/v1/devices` | List devices (supports OData: `$count`, `$skip`, `$top`, filters) |
| GET | `/api/v1/devices/stats` | Connected/disconnected/total counts |
| GET | `/api/v1/devices/tags` | Distinct tag list |
| GET | `/api/v1/devices/{guid}` | Get single device |
| POST | `/api/v1/devices` | Create device |
| PATCH | `/api/v1/devices` | Update device |
| DELETE | `/api/v1/devices/{guid}` | Delete device |
| POST | `/api/v1/devices/disconnect/{guid}` | Force disconnect device |

### Power Management

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/v1/amt/power/state/{guid}` | Current power state |
| GET | `/api/v1/amt/power/capabilities/{guid}` | Supported power actions |
| POST | `/api/v1/amt/power/action/{guid}` | Execute power action (2=on, 8=off, 10=reset, etc.) |
| POST | `/api/v1/amt/power/bootOptions/{guid}` | Set boot option (100=BIOS, 400=PXE, etc.) |

### AMT Features & Consent

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/v1/amt/features/{guid}` | Get feature state (KVM, SOL, IDER, consent) |
| POST | `/api/v1/amt/features/{guid}` | Enable/disable features |
| GET | `/api/v1/amt/userConsentCode/{guid}` | Request user consent code |
| POST | `/api/v1/amt/userConsentCode/{guid}` | Submit consent code |
| GET | `/api/v1/amt/userConsentCode/cancel/{guid}` | Cancel consent session |

### Device Info & Logs

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/v1/amt/version/{guid}` | AMT firmware version |
| GET | `/api/v1/amt/generalSettings/{guid}` | General AMT settings |
| GET | `/api/v1/amt/hardwareInfo/{guid}` | Hardware inventory |
| GET | `/api/v1/amt/log/audit/{guid}` | Audit log (paginated via `?startIndex=`) |
| GET | `/api/v1/amt/log/event/{guid}` | Event log |

### Certificates

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/v1/amt/certificates/{guid}` | List certificates |
| POST | `/api/v1/amt/certificates/{guid}` | Add certificate |
| DELETE | `/api/v1/amt/certificates/{guid}/{instanceId}` | Remove certificate |

### Alarms

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/v1/amt/alarmOccurrences/{guid}` | List alarms |
| POST | `/api/v1/amt/alarmOccurrences/{guid}` | Create alarm |
| DELETE | `/api/v1/amt/alarmOccurrences/{guid}` | Delete alarm |

### KVM & Display

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/v1/amt/kvm/displays/{guid}` | List displays |
| PUT | `/api/v1/amt/kvm/displays/{guid}` | Update display settings |
| WebSocket | `/relay/webrelay.ashx?host={guid}&port={amtPort}&mode=kvm\|sol\|ider` | Streaming relay |

### Operational

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/v1/health` | Health check (DB + Vault status) |
| GET | `/api/v1/version` | MPS version + protocol version |
| GET | `/api/v1/ciracert` | CIRA self-signed certificate (used by RPS) |
| DELETE | `/api/v1/amt/deactivate/{guid}` | Deactivate AMT on device |

---

## Authentication & Security

### Request Pipeline

```
HTTP Request
  → JSON parsing
  → JWT validation (verify signature + expiration)
  → [Custom middleware] (tenant resolution, etc.)
  → Route handler
    → ciraMiddleware (verify device connected + tenant match)
    → DeviceAction (executes operation)
  → JSON response
```

### Auth Mechanisms

| Context | Method |
|---------|--------|
| REST API | Bearer JWT in `Authorization` header |
| WebSocket | JWT in `Sec-WebSocket-Protocol` header |
| Device → MPS | MPS_PASSWORD stored in Vault |
| MPS → AMT | Digest authentication over WSMAN |

### JWT Token

- **Algorithm:** HS256
- **Secret:** Configured via `MPS_JWT_SECRET`
- **Default expiration:** 1440 minutes (24h)
- **Redirection token:** 5 minutes (for WebSocket sessions)

---

## External Dependencies

| Service | Required? | Purpose |
|---------|-----------|---------|
| **PostgreSQL** | Yes (default) | Device state, connection tracking, tags |
| **HashiCorp Vault** | Yes | Store/retrieve device passwords securely |
| **RPS** | No (but typical) | Provisions devices before MPS manages them |
| **MPS Router** | No | Routes API requests in multi-instance deployments |
| **Kong** | No | API gateway with JWT validation |
| **Consul** | No | Distributed config management |
| **MQTT Broker** | No | Publish device lifecycle events |

### How MPS Connects to Other Services

```
                    ┌───────────┐
                    │  Kong     │ ← API clients
                    │  (443)    │
                    └─────┬─────┘
                          │
          ┌───────────────┼───────────────┐
          ↓               ↓               ↓
    ┌───────────┐   ┌───────────┐   ┌───────────┐
    │  Web UI   │   │    MPS    │   │    RPS    │
    │  (nginx)  │   │(3000/4433)│   │  (8081)   │
    └───────────┘   └─────┬─────┘   └─────┬─────┘
                          │               │
                    ┌─────┴─────┐         │
                    ↓           ↓         ↓
              ┌──────────┐ ┌────────┐ (shared)
              │PostgreSQL │ │ Vault  │
              │  (5432)   │ │ (8200) │
              └──────────┘ └────────┘
```

---

## Configuration

MPS is configured via environment variables (prefix `MPS_`) or an `.mpsrc` file. Environment variables take precedence.

### Key Settings

| Env Variable | Default | Description |
|---|---|---|
| `MPS_PORT` | 4433 | CIRA device connection port |
| `MPS_WEB_PORT` | 3000 | REST API / WebSocket port |
| `MPS_COMMON_NAME` | localhost | Hostname devices connect to |
| `MPS_JWT_SECRET` | *(required)* | Secret for signing JWT tokens |
| `MPS_CONNECTION_STRING` | — | PostgreSQL connection string |
| `MPS_VAULT_ADDRESS` | http://localhost:8200 | Vault server URL |
| `MPS_VAULT_TOKEN` | — | Vault access token |
| `MPS_WEB_AUTH_ENABLED` | true | Enable built-in auth |
| `MPS_WEB_ADMIN_USER` | — | Admin username |
| `MPS_WEB_ADMIN_PASSWORD` | — | Admin password (8-32 chars, mixed case + digit + special) |
| `MPS_INSTANCE_NAME` | localhost | Instance identifier (for multi-instance) |
| `MPS_DB_PROVIDER` | postgres | `postgres` or `mongo` |
| `MPS_TLS_OFFLOAD` | false | Set `true` if TLS handled by reverse proxy |
| `MPS_GENERATE_CERTIFICATES` | true | Auto-generate self-signed certs |
| `MPS_CORS_ORIGIN` | * | Allowed CORS origins |
| `MPS_MQTT_ADDRESS` | *(empty)* | MQTT broker (e.g., `mqtt://broker:1883`) |
| `MPS_CONSUL_ENABLED` | false | Enable Consul config |

---

## CIRA Keepalive and Window size

| Parameter | Value | Description |
|-----------|-------|-------------|
| CIRA keepalive interval | 30 seconds | Heartbeat |
| CIRA window size | 81,920 bytes | Flow control (range: 64KB–1MB) |

---

## Running MPS

### Docker (recommended)

```bash
docker compose up
```

This starts MPS along with PostgreSQL and Vault.

### Local Development

```bash
npm ci
npm run build
npm start
```

### Exposed Ports in Docker

```yaml
ports:
  - "4433:4433"   # CIRA (device connections)
  - "3000:3000"   # REST API + WebSocket
```

---

## Quick Start Checklist

1. **Start dependencies** — PostgreSQL and Vault must be running
2. **Configure secrets** — Set `MPS_JWT_SECRET`, `MPS_VAULT_TOKEN`, `MPS_CONNECTION_STRING`
3. **Set admin credentials** — `MPS_WEB_ADMIN_USER` and `MPS_WEB_ADMIN_PASSWORD`
4. **Start MPS** — `docker compose up` or `npm start`
5. **Verify health** — `GET http://localhost:3000/api/v1/health`
6. **Authenticate** — `POST http://localhost:3000/api/v1/authorize` with username/password
7. **Use the JWT** — Include `Authorization: Bearer <token>` on all subsequent requests
8. **Connect a device** — Configure AMT device to CIRA-connect to `<host>:4433`
9. **Manage device** — Use REST API or Web UI for power control, KVM, etc.
