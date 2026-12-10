# Core configuration examples

These files are **sanitized templates**, not copies of the household's active configuration. They document the core service relationships and expected configuration shape while replacing all runtime values with placeholders. They are not safe to deploy without reviewing, supplying protected values locally, and validating against the installed software versions.

- `compose.example.yaml` — conceptual core service composition.
- `sensors.example.json` — schema-only sensor registry; contains no device IDs, entity IDs, topics, or locators.

Do not commit real secrets, exact device identifiers, private/public URLs, addresses, ports, account IDs, event history, or production data. Store local runtime values outside version control.
