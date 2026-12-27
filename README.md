# FMC130 + Traccar | Parked vehicle alerts

Can a parked electric vehicle notify its driver when it is moved, even if the tracking server goes down?

This project investigates a Teltonika FMC130 with a local SIM and self-hosted Traccar. The first comparison is between two events that look similar on a map: a vehicle being towed with power off, and a vehicle powered on and driven away. A towing alarm alone cannot cover both.

**Status: discovery.** Hardware acquired. No bench results, installation, deployment, or approved architecture yet. The first release may consist entirely of settings, tests and operating instructions.

| Start here | What it contains |
| --- | --- |
| [Discovery brief](docs/discovery/brief.md) | Driver needs, verified capabilities and unresolved decisions |
| [Candidate requirements](docs/discovery/requirements.md) | Proposed behavior and a way to test each claim |
| [Bench plan](docs/verification/bench.md) | How to separate device, carrier and server failures |
| [Claude Code workflow](docs/workflow.md) | Interview, decision capture, architecture review and optional engineering |

## Public project boundary

Use synthetic examples only. Keep actual configuration, identifiers, location history, screenshots, recipient details, wiring and placement outside this checkout. The initial Git allowlist admits only named documents; it cannot protect sensitive text pasted into those documents. Review staged changes, commit metadata and issue contents before publishing. Never attach live telemetry to a public issue.

This is an alerting and recovery project. It does not control propulsion, braking, steering or starting.
