# Requirements

## Goal

Know quickly if the parked car is taken, and be able to find it.
The tracker does not prevent theft; that is left to physical measures.

## Requirements

1. Any departure from the parking spot, day or night, sends an alert.
2. Two people, the main driver and a remote contact, get it as a phone app
   notification.
3. Both can see the car's current position on a map.
4. It runs on existing, self-hosted tracking software. Custom code only if a
   real gap appears.

## First milestone: prove it before the car

Run the FMC130 on temporary 12 V power and move it out of a set zone.
Done when:

- [ ] Both phones get the alert within about a minute, in several repeated trips.
- [ ] The map shows the position and keeps updating.
- [ ] Normal GPS drift while parked triggers no alerts.

## Decisions

| Decision | Why | Trade-off |
| --- | --- | --- |
| Alert on every departure | Simple, nothing to arm, also catches daytime theft | Normal trips alert too, so people must recognise which ones are not theirs |
| App notifications, not SMS | Includes the location on a map | Needs mobile data and a running server |
| Self-host existing software | Keeps control of location history without writing a tracker platform | Updates, uptime and security are our job |

## Starting points for the architecture session

Provisional, not final decisions.

| Candidate | Why | Trade-off |
| --- | --- | --- |
| Traccar in Docker | Lists the FMC130, has departure (geofence exit) alerts and phone apps | Push to the official app needs a traccar.org API key; still to be tested |
| Small Google Cloud VM, not Cloud Run | The tracker needs a raw TCP/UDP port, which Cloud Run does not accept | Costs more than a budget VPS; move to a cheaper provider if needed |

Open questions:

- Do push notifications work with a self-hosted server, or is Telegram better?
- How do we avoid false departure alerts from GPS drift?
- VM size, region and monthly cost.
- Bench test can use a plain IP address. When do we add a domain and HTTPS?
  Needed before real location data is sent.
- Backups, updates, and how we notice that the server or tracker is offline.

## Accepted limits

No alert arrives if the server is down, or if the tracker is jammed, unplugged
or out of coverage.

## To check

- During setup: the FMC130 variant and SIM work on the local mobile networks.
- Before installation: standby draw does not drain the car's 12 V battery.

## Later

- Installation in the car
- Phone call alerts
- Tamper alerts
- Quieter alerts, if the daily ones become noise
