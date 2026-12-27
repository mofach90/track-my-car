# Discovery brief · working draft

## Problem

A driver parks a small EV in an accessible outdoor space. The driver wants an actionable warning if the vehicle moves unexpectedly, including while asleep. A trusted person may be abroad. Changing the parking location is outside scope. Determine what action the driver could take safely after receiving an alert; never design around confronting a thief.

**Chosen:** an acquired FMC130, self-hosted Traccar, DIY setup. **Unconfirmed:** exact hardware revision, firmware, carrier, vehicle signals, what currently authorizes driving, usable power while parked, thermal suitability, server location and monthly operating budget. A push button alone does not establish keyless drive authorization.

## First interview

Start with one decision: if the car is switched on and driven away, is an SMS at every power-on acceptable for the pilot, including normal trips? This would give coverage without driver recognition, but nuisance alerts could train the driver to ignore it. If not, establish what counts as authorization, what the driver will reliably do, and what should happen when a phone or tag is missing.

Then cover only unresolved branches:

1. Which events must wake the driver? Distinguish a bump, entry, lifting, sustained motion, power-on, loss of supply and a missed report. Which require an independent sensor?
2. For each event agree recipients, channel, maximum acceptable delay measured from the physical event, repeat policy and tolerable false alarms. Decide whether a remote recipient must still receive a direct SMS when the server is down.
3. Walk through leaving, returning, charging, maintenance, travel, poor coverage, a dead phone and an expired SIM. Who verifies the system is still working? Which failures need an independent monitor?
4. Confirm driver consent, access to live position versus alerts only, permitted retention and deletion, recurring cost, and a safe response plan. Use roles, never personal details.

## Evidence that changes the design

- [Towing and unplug detection](https://wiki.teltonika-gps.com/view/FMC130_Accelerometer_Features_settings): towing requires ignition OFF through the qualifying interval. Verify a reliable EV ignition source; using motion itself as ignition can defeat the intended distinction. Test rearming.
- [SMS events](https://wiki.teltonika-gps.com/view/FMC130_SMS_events): an event targets a configured number. A list of predefined numbers does not establish simultaneous delivery to two phones. Low-priority events can wait in deep sleep. Verify wake behavior and delivery on the actual firmware.
- [Electrical and temperature limits](https://wiki.teltonika-gps.com/view/FMC130_General_description): 10–30 V normal operation; with the battery installed, operating and storage limits are −20 to +40 °C. Verify the actual unit and site. Do not infer parked endurance from the backup battery rating.
- [First start](https://wiki.teltonika-gps.com/view/FMC130_First_Start): plan for a supported Windows x64 machine for USB setup. A Mac can run the documentation and server workflow.
- [Traccar device list](https://www.traccar.org/devices/): FMC130 uses the teltonika protocol, default port 5027. This confirms protocol support, not how every event is mapped or whether a connection is secure. Verify separately.

## Decision record

No interview decisions yet. Append only confirmed entries: ID · decision · reason · trade-off · affected requirement/test · outstanding evidence. End each session with the next open decision.
