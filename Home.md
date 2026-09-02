# SV Dashboard

**Stellantis Vehicle Dashboard for Home Assistant**

SV Dashboard is a capability-driven Home Assistant dashboard integration for vehicles exposed by the upstream Stellantis Vehicles integration.

## Start here

- [[Installation-and-Migration]] — HACS installation, beta policy and safe parallel migration.
- [[Vehicle-Testing]] — how to validate a new vehicle, brand or powertrain.
- [[Compatibility-and-Powertrains]] — Electric, Hybrid and Thermic capability behavior and validation status.
- [[Notifications-and-Push]] — notification setup and runtime QA.

## Validation terminology

- **Expected / upstream-supported** — upstream support exists; no real SV vehicle validation yet.
- **Beta testing** — a real vehicle/tester is validating an immutable SV beta.
- **Confirmed** — the relevant dashboard surfaces passed real-vehicle validation without a known release-blocking model-specific defect.

Current upstream-facing brand scope includes Citroën, Peugeot, DS Automobiles, Opel and Vauxhall. Compatibility is capability-driven; untested models are not presented as confirmed.

Detailed technical documentation in the repository `/docs` directory is canonical. This Wiki is intentionally a short navigation/community layer so information does not drift between independent manuals.
