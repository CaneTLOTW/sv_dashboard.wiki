# Vehicle testing

Use the canonical [Vehicle Validation Guide](https://github.com/CaneTLOTW/sv_dashboard/blob/develop/docs/VEHICLE_VALIDATION.en.md) for the full procedure and reusable report template.

Every real-vehicle report should identify:

- brand/model and powertrain;
- Home Assistant version;
- Stellantis Vehicles version;
- SV Dashboard version/pre-release;
- UI language;
- fresh or parallel migration install.

Universal checks cover dashboard rendering, history rebuild, Trips, GPS/positions, Statistics, restart persistence, entity namespace and absence of unsupported controls.

## Powertrain focus

- **Electric:** SOC/range, charging state/power/history, battery/SOH where available, conditioning and wake-up.
- **Hybrid:** electric and fuel data together, charging only when exposed, per-vehicle battery-capacity fallback, no invented residual/capacity, SOH when available.
- **Thermic:** fuel-first presentation, no traction-battery/charging UI, universal Trips/GPS/System still useful.

Also test notification/push wording and the tester's actual UI language where practical. Screenshots are welcome after VIN, account data and private locations are redacted.
