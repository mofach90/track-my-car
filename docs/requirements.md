# Requirements

## Goal

Know quickly if the parked car is taken, and be able to find it.
The tracker does not prevent theft; that is left to physical measures.

## Requirements

1. Any departure from a defined parking spot, day or night, sends an alert.
   Start with one spot; add others later.
2. Two people, the main driver and a remote contact, get it as a Telegram
   message.
3. Both can see the car's current position on a map.
4. It runs on existing, self-hosted tracking software. Custom code only if a
   real gap appears.

## First milestone: prove it before the car

Run the FMC130 on temporary 12 V power, with sleep disabled, and move it out
of a set zone.
Done when:

- [ ] Both phones get the alert within about a minute, in several repeated trips.
- [ ] The map shows the position and keeps updating.
- [ ] Normal GPS drift while parked triggers no alerts.
- [ ] A silent tracker and a stopped server each trigger a warning.

Then repeat with deep sleep. Some delay is acceptable; the proposed limit is
3 minutes. The detailed checks are in the
[architecture brief](../concepts_brief.md).

## Decisions

| Decision | Why | Trade-off |
| --- | --- | --- |
| Alert on every departure | Simple, nothing to arm, also catches daytime theft | Normal trips alert too, so people must recognise which ones are not theirs |
| Telegram alerts, not SMS | Can include the location; no traccar.org key needed | Needs mobile data and a running server; the live map is separate |
| Self-host existing software | Keeps control of location history without writing a tracker platform | Updates, uptime and security are our job |

## Architecture

Agreed on 2026-12-29. Details, alternatives and tracker settings are in the
[architecture brief](../concepts_brief.md).

- Traccar in Docker Compose on one small Google Cloud VM in the EU. It can move
  to a cheaper provider later.
- Live map over HTTPS, with a login for each person.
- Traccar warns when the tracker goes silent. An outside check warns when the
  server is down.
- The tracker link is unencrypted for the bench test. This is an exception to
  using HTTPS before real location data is sent. Decide on encryption before
  installation.

## Accepted limits

- No departure alert arrives while the server is down, or if the tracker is
  jammed, unplugged or out of coverage. A delayed warning should follow.
- A theft from anywhere other than a defined parking spot sends no alert.

## To check

- During setup: the FMC130 variant and SIM work on the local mobile networks.
- Before creating the VM: its size, region and monthly cost.
- Before installation: standby draw does not drain the car's 12 V battery.

## Later

- Installation in the car
- Phone call alerts
- Tamper alerts
- Quieter alerts, if the daily ones become noise
