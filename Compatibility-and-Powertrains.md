# Compatibility and powertrains

SV Dashboard follows capabilities exposed by **Stellantis Vehicles** instead of hard-coding model-specific dashboards.

Current upstream-facing brand scope includes Citroën, Peugeot, DS Automobiles, Opel and Vauxhall. Real SV validation is tracked separately from expected upstream compatibility.

## Status categories

- **Expected / upstream-supported** — architecture should support it; real SV test pending.
- **Beta testing** — immutable beta assigned to a real vehicle/tester.
- **Confirmed** — real-vehicle dashboard validation passed.

## Powertrains

- **Electric** — electric SOC/range/charging/energy features when upstream data exists.
- **Hybrid** — electric and fuel capabilities are independent and may coexist.
- **Thermic / combustion** — fuel state and consumption where available; EV-only controls stay hidden.
- **Hydrogen / unknown** — defensive capability handling only; no blanket support claim.

Canonical matrix: [`docs/VEHICLE_CAPABILITY_MATRIX.en.md`](https://github.com/CaneTLOTW/sv_dashboard/blob/develop/docs/VEHICLE_CAPABILITY_MATRIX.en.md).
