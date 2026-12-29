# Parked-Car Departure Alert: Concept Brief

**Author:** Mohamed Ayari
**Date:** 2026-12-29

*(U) marks a claim not yet verified in official docs or on the real unit.*

## Overview

When the car leaves its parking zone, two people get a Telegram message with its location and can follow it on a live map.

The FMC130 sends positions over plain TCP (port 5027) to self-hosted Traccar on one small Google Cloud VM in the EU. Docker Compose runs Traccar, MySQL and Caddy, which provides HTTPS for the map. No custom code is planned.

The design fits the project's size. The main risk is a tracker that has been parked and asleep for hours: it must still wake up and alert, with a short delay accepted. The bench therefore tests without sleep first, then with deep sleep.

**Coverage:** one small zone around the usual parking area to start. Other spots can be added later in Traccar. The real location stays out of this public repo.

## Analysis

All seven reviewers completed. Their main objections, merged:

| Severity | Problem | Proposed change |
| --- | --- | --- |
| Blocker | **Hidden theft.** Static navigation freezes the position while the tracker thinks it is parked. If its movement source is set wrong, a towed car may never "leave" the zone. | Start with the zone radius alone. Add static navigation only if drift requires it, and only if movement releases it with the ignition off. |
| Must be proven | **Deep sleep delays alerts.** It turns GPS and the modem off, so the tracker must wake, get a position and reconnect first (U). | User decision: test without sleep first, then test deep sleep. Some delay is acceptable. If deep sleep is too slow or misses alerts, try online deep sleep, or stay with no sleep. |
| Accepted limit | **One fixed zone.** A theft from anywhere else sends no alert. | Start with one spot and add zones later. |
| Major | **Small zone, GPS drift.** The smaller the zone, the more likely drift causes a false alert. | Draw the zone larger than the parking area itself. Set its size from the drift measured on the bench, then recheck at the real spot. |
| Major | **False silence warnings.** Traccar's timeout is 600 seconds by default, so a sleeping tracker may look dead every night. | For the sleep test, set `status.ignoreOffline=teltonika`, because the tracker disconnects whenever it sleeps. In both tests, set `status.timeout` to 2-3 times the parked reporting interval. Check that the "unknown" status still triggers a warning (U). |
| Major | **Late alerts are dropped.** By default, Traccar skips notifications for events older than 15 minutes, such as a departure during a coverage gap. | Raise `notificator.timeThreshold`, for example to 24 hours, and show the event time in the message. |
| Major | **The server check can pass while alerts are broken.** HTTPS does not cover port 5027 or Telegram. | Check HTTPS and port 5027. Choose who is told and how; UptimeRobot's free Telegram support is (U). Rule: if you drive away and get no alert, the system is broken. |
| Major | **Unclear messages.** The remote contact cannot tell a normal trip from a theft, and an old pin can look current. | Include the time and a live map link (U). Agree a rule for when the contact calls the driver. |
| Major | **Private data could reach the public repo.** `.gitignore` does not cover `traccar.xml` or database dumps. | Commit only example files. Extend `.gitignore` before setup. |

## Goals vs. Non-Goals

| Goals | Non-Goals |
| --- | --- |
| Alert both people when the car leaves a defined parking zone | Preventing theft |
| Show the current position on a map to both people | SMS, phone call or tamper alerts for now |
| Warn when the tracker or server goes silent | Alerts while the tracker is jammed or out of coverage |
| Prove the full chain on the bench before installation | Backup servers or custom code |

## Alternatives Weighed

| Option | Outcome | Reason |
| --- | --- | --- |
| Google Cloud VM, EU | **Chosen for now** | User decision. A public IPv4 address costs about USD 3.65/month; VM and disk prices are (U). |
| Hetzner VPS | Rejected for now | About EUR 5.99/month excl. VAT. It was recommended and remains an option for a later move. |
| Google free tier | Rejected | US regions only, 1 GB RAM |
| Traccar hosted account | Rejected | From USD 5.95/month; reverses self-hosting; single user account |
| Home hardware | Rejected | Depends on home power and internet, and opens a home port |
| Traccar app push | Rejected | Needs a traccar.org API key with undocumented cost and limits |
| Encrypted tracker link from day one | Deferred | Decide before the car install |
| H2, Traccar's default database | Rejected | Not recommended for production; MySQL from the start avoids a later switch |

## Key Decisions & Staging for Next Steps

**Decided by the user:** no sleep for the first test and deep sleep second, one parking zone first, self-hosting, Google Cloud for now, Telegram as the only car-alert channel, and plain TCP for the tracker for now.

**Starting tracker settings** (to confirm in Teltonika's Configurator and tune on the bench; all (U)):

| Setting | Test A: no sleep | Test B: deep sleep |
| --- | --- | --- |
| Sleep mode | Disabled, under 33 mA | Deep sleep, under 5 mA |
| Parked reporting | Every 5 minutes | Every 60 minutes |
| Traccar `status.timeout` | 15 minutes | 150 minutes |
| Traccar `status.ignoreOffline` | Not set | `teltonika` |
| Movement source | Accelerometer | Same |
| Static navigation | Off | Same |
| Moving reporting | Every 10 seconds, sent immediately | Same |

**Proposed here:**

- **Radius first.** This reverses the earlier plan to start with static navigation. Set the radius above the drift measured on the bench, and add Traccar filters only if needed.
- **Domain and HTTPS from the bench stage.** One reviewer preferred a private tunnel to save setup. HTTPS is proposed because both phones need the map. Pointing the tracker at a hostname also makes a later server move easier.
- **Access.** Only the web ports and 5027 are public. Registration is off, logins are separate, unknown devices are rejected and SSH uses IAP.
- **Accepted exposure.** Plain TCP lets someone on the network path read positions. Anyone who knows the IMEI could send false ones.

| Stage | Work |
| --- | --- |
| **1. Prepare** | Confirm the FMC130 variant, firmware, SIM and APN, and that they work on the local mobile network. Get a portable, fused 12 V supply. Choose the VM size, region and monthly cost limit. |
| **2. Set up** | Reserve a static IP and set up the domain, VM and HTTPS. Create both logins and the Telegram bot. Send each person a test message, then connect the tracker. |
| **3. Bench test** | Run the checks below. Record memory use and standby current. |
| **4. Before car install** | Decide on tracker encryption; standard Caddy may not handle raw TCP (U). Turn on OS updates and daily snapshots kept 7 days, and restore one snapshot. Rerun the key checks after any change. |
| **5. After install** | Repeat short departure and drift checks at the real spot. Confirm battery drain. |

**Proposed bench checks** (the numbers are suggestions):

- [ ] **Departure:** 10 trips with the ignition off. Both phones alert within 60 seconds of crossing the zone edge.
- [ ] **Map:** the position keeps updating for both logins during a trip.
- [ ] **Drift:** 48 hours parked, with no departure alerts and no false silence warnings.
- [ ] **Late departure:** leave the zone without coverage and reconnect after 20 minutes. The alert still arrives.
- [ ] **Failures:** a silent tracker and a stopped server each trigger a warning. The tracker may have a backup battery (U), so cutting 12 V may not silence it.
- [ ] **Reboot:** after a VM restart, the next departure alerts with no manual step.

**Test B, only after every check above passes with no sleep:**

- [ ] **Sleep departure:** 5 trips from confirmed deep sleep. Both phones alert within 3 minutes.
- [ ] **Gentle movement:** a slow, smooth move also wakes the tracker.
- [ ] **Check-in:** hourly reports arrive during sleep, with no false silence warnings. Traccar still warns when they stop.
