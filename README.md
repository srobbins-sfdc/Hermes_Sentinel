# Hermes Sentinel

Privacy-conscious overview and sanitized reference architecture for a layered home alarm system. This repository contains documentation and **sanitized example configuration only**. It intentionally excludes live configuration, credentials, exact device identifiers, network coordinates, account names, webhook URLs, and operational runbooks.

## Included systems and services

The home installation uses the following functional components. Exact hostnames, addresses, entity IDs, ports, tokens, account IDs, device IDs, and deployment settings are omitted.

- **Home Assistant with Alarmo** — central state, supervised sensor inputs, arming policy, and alarm automations.
- **Eclipse Mosquitto** — private event transport between local integrations.
- **Event receiver and bridge** — accepts authorized sensor-event delivery, validates and routes events to the private broker, and tracks bounded processing state.
- **Secure ingress/tunnel** — provides a narrowly scoped path for event delivery; management and control interfaces remain private.
- **Z-Wave JS UI** — local radio-device integration for contact sensors, keypad, and alarm output devices.
- **Wyze contact sensors** — sensor source in the event path; no identifiers or pairings are published.
- **Ring Alarm Keypad (2nd Generation)** and **Zooz ZSE50** — hardware product names only; no device IDs, locators, security keys, or enrollment data are included.
- **Discord control gateway** — isolated, policy-checked interface for explicitly authorized alarm operations; separate from sensor ingestion.
- **Optional camera-event observer** — advisory event collection and gated evaluation, separate from the door-contact alarm path.
- **Container runtime and persistent storage** — isolates services and stores application state; sensitive state remains outside this public repository.

These are descriptions of roles and product families, not a complete deployment manifest. Optional observers and control components are separately gated and are not implied to be active or production-ready by this document.

## Architecture

```mermaid
flowchart LR
    S[Wyze contact sensors] -->|authorized event| I[Scoped secure ingress]
    I --> R[Event receiver]
    R --> B[Validated event bridge]
    B -->|private event transport| M[Eclipse Mosquitto]
    M --> H[Home Assistant + Alarmo]
    Z[Z-Wave JS UI / Ring keypad / Zooz output] --> H
    H -->|state and policy checks| A[Alarm automations]
    A --> O[Local alarm outputs]

    C[Discord client] --> G[Isolated control gateway]
    G -->|authorized, policy-checked request| H

    V[Camera event source] -. optional advisory events .-> Q[Camera observer]
    Q -. gated evaluation only .-> H
```

Solid paths represent the conceptual sensor/alarm flow; dotted paths are optional and advisory. The diagram intentionally omits network topology, public addresses, trust secrets, exact topics, and control endpoints.

## Sanitized core configuration examples

The `config/` directory contains **illustrative templates**, not copies of live household configuration:

- [`config/compose.example.yaml`](config/compose.example.yaml) — conceptual broker, automation, and bridge services with private-network and container-hardening patterns.
- [`config/sensors.example.json`](config/sensors.example.json) — schema-only sensor registry using placeholders, no device IDs, entity IDs, or real routes.
- [`config/README.md`](config/README.md) — scope and safe-use notes.

The examples are not deployable as-is. Review them against the installed software versions and complete all values privately before any use.

## Security and privacy boundaries

- Do not commit runtime configuration, backups, logs, event payloads, screenshots, credentials, tokens, PINs, QR/DSK material, exact device identifiers, or household-specific details.
- Keep ingress limited to the event-receiver function. Keep the broker, automation UI/API, and management surfaces private.
- Treat chat control as a separate privileged boundary from event ingestion; require native identity validation and deterministic authorization.
- Fail closed when required authorization, monitoring readiness, or sensor coverage cannot be established.
- Public documentation is not a deployment guide and does not certify operational readiness, monitoring coverage, or alarm behavior.

See [SECURITY.md](SECURITY.md) for reporting guidance and [`.gitignore`](.gitignore) for repository exclusions.

## Repository contents

- `README.md` — sanitized component inventory, architecture, and safety boundaries.
- `config/` — placeholder-only configuration examples.
- `SECURITY.md` — responsible disclosure and safe handling policy.
- `.gitignore` — common exclusions for local secrets, state, and generated artifacts.
- `LICENSE` — MIT license for the documentation and examples in this repository.

## Contributing

Keep contributions generic and non-identifying. Before publishing, inspect the diff for secrets, private URLs, addresses, ports, account/device identifiers, operational logs, and details that could enable unauthorized access. Do not add deployment files copied from a household installation.
