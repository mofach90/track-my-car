# Bench verification plan

**No tests have run.** Use a protected, current-limited bench supply following the exact unit's first-start guide. Keep outputs disconnected. Never experiment on traction wiring. No road test is needed for the first checks.

1. **Inventory privately.** Check the variant, firmware, harness, configuration access, local SIM registration, outgoing SMS and data. Use the correct configurator. Store a rollback export outside Git and outside the chat.
2. **Prove SMS first.** With the server unreachable but cellular service available, trigger a harmless configured input event. Record elapsed time to each actual handset, not just the tracker log. Repeat after the selected sleep mode. Verify ringtone and Focus behavior on the driver's locked phone.
3. **Separate ignition from motion.** Use a simulated ignition input. Allow arming with ignition off, then move or tilt the secured test fixture. Repeat with ignition on before moving. Test gentle vibration, an immediate second attempt and a full rearm cycle. A missing towing event with ignition on is not proof of device failure.
4. **Check loss of power.** With backup charged within specification, remove the external bench supply. Check warning delivery and how long position reports continue. Restore power and verify recovery.
5. **Add Traccar.** Verify live and stale positions, event mapping, timestamps and access limits. Disable data while retaining SMS if supported. Separately test full loss of cellular service and recovery. During total loss neither SMS nor mobile data is guaranteed. Confirm what is delayed or lost.
6. **Check silence.** Compare normal parked sleep with lost reports. Stop the server separately. A stopped server cannot send its own outage warning.
7. **Before installation.** Confirm a suitable always-on auxiliary source, fuse protection, actual parked current and charging behavior. Measure temperatures at the proposed location during hot parking; winter observations alone cannot establish summer suitability. Resolve any ratings conflict before installation.

## Sanitized result format

Test ID | requirement | simulated event | sleep state | server/data/SMS availability | elapsed seconds per recipient | expected vs observed | pass/fail/blocked | next action

Record relative times and roles only. A bench pass does not prove vehicle behavior. A handset receiving a text does not prove it woke the driver.
