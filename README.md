# Hermes Sentinel

Privacy-conscious overview and sanitized reference architecture for a layered home alarm system. This repository is **documentation only**: it intentionally contains no live configuration, credentials, device identifiers, network coordinates, account names, webhook URLs, or operational runbooks.

## Included systems and services

The home installation uses the following functional components. Names are intentionally generic; exact hostnames, addresses, entity IDs, ports, tokens, device models, and deployment settings are omitted.

- **Home automation and alarm panel** — central state, supervised sensor inputs, arming policy, and alarm automations.
- **Message broker** — private event transport between local integrations.
- **Event receiver and bridge** — accepts authorized sensor-event delivery, validates and routes events to the private broker, and tracks bounded processing state.
- **Secure ingress/tunnel** — provides a narrowly scoped path for event delivery; management and control interfaces remain private.
- **Radio-device integration** — local controller/service for compatible contact sensors and keypads.
- **Chat control gateway** — isolated, policy-checked interface for explicitly authorized alarm operations; separate from sensor ingestion.
- **Optional camera-event observer** — advisory event collection and gated evaluation, separate from the door-contact alarm path.
- **Container runtime and persistent storage** — isolates services and stores application state; sensitive state remains outside this public repository.

These are descriptions of roles, not a complete deployment manifest. The optional observer and control gateway are separately gated and are not implied to be active or production-ready by this document.

## Architecture

```mermaid
flowchart LR
    S[Contact sensors] -->|authorized event| I[Scoped secure ingress]
    I --> R[Event receiver]
    R --> B[Validated event bridge]
    B -->|private event transport| M[Message broker]
    M --> H[Home automation and alarm panel]
    Z[Radio-device controller] --> H
    H -->|state and policy checks| A[Alarm automations]
    A --> O[Local alarm outputs]

    C[Chat client] --> G[Isolated control gateway]
    G -->|authorized, policy-checked request| H

    V[Camera event source] -. optional advisory events .-> Q[Camera observer]
    Q -. gated evaluation only .-> H
```

Solid paths represent the conceptual sensor/alarm flow; dotted paths are optional and advisory. This diagram intentionally omits network topology, public addresses, trust secrets, exact topics, and control endpoints.

## Security and privacy boundaries

- Do not commit runtime configuration, backups, logs, event payloads, screenshots, credentials, tokens, PINs, QR/DSK material, or household/device-specific details.
- Keep ingress limited to the event-receiver function. Keep the broker, automation UI/API, and management surfaces private.
- Treat chat control as a separate privileged boundary from event ingestion; require native identity validation and deterministic authorization.
- Fail closed when required authorization, monitoring readiness, or sensor coverage cannot be established.
- Public documentation is not a deployment guide and does not certify operational readiness, monitoring coverage, or alarm behavior.

See [SECURITY.md](SECURITY.md) for reporting guidance and [`.gitignore`](.gitignore) for repository exclusions.

## Repository contents

- `README.md` — sanitized component inventory, architecture, and safety boundaries.
- `SECURITY.md` — responsible disclosure and safe handling policy.
- `.gitignore` — common exclusions for local secrets, state, and generated artifacts.
- `LICENSE` — MIT license for the documentation in this repository.

## Contributing

Keep contributions generic and non-identifying. Before publishing, inspect the diff for secrets, private URLs, addresses, ports, account/device identifiers, operational logs, and details that could enable unauthorized access. Do not add deployment files copied from a household installation.
