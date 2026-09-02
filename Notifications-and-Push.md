# Notifications and push

Notification controls are opt-in. Select explicit Home Assistant Notify recipients and then enable the desired reports/warnings.

Runtime validation should cover:

- selected recipients only;
- settings persistence across reload/restart;
- test notification;
- trip and charging reports where applicable;
- range/vehicle/availability warnings;
- quiet-hours deferral and recovery handling;
- heartbeat/outage/recovery behavior;
- duplicate suppression;
- localized push wording.

The same 18-language maintenance rules apply to backend notification text as to the rest of SV Dashboard.

Canonical documentation: [`docs/NOTIFICATIONS_AND_WAKEUP.en.md`](https://github.com/CaneTLOTW/sv_dashboard/blob/develop/docs/NOTIFICATIONS_AND_WAKEUP.en.md). Active runtime QA is tracked in [issue #3](https://github.com/CaneTLOTW/sv_dashboard/issues/3).
