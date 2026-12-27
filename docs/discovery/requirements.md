# Candidate requirements

All rows are proposals, not commitments. Keep IDs stable. Replace each open criterion with an agreed value or mark the requirement deferred with a reason. Record the decision ID and whether the target was actually tested.

| ID | Proposed outcome | Acceptance example | Decision still needed |
| --- | --- | --- | --- |
| R1 | Driver gets a direct parked-movement SMS with Traccar offline. | After arming and sleep, simulate sustained motion with ignition off. Verify receipt on the locked phone, then repeat after rearming. | Arming delay, qualifying motion, delivery deadline and repeat rule |
| R2 | Power-on with intent to drive is covered separately. | Compare authorized and unrecognized starts, charging and normal return. Without an authorization signal label it “power on”, never “theft”. | Every start, reliable driver recognition, or defer? |
| R3 | Loss of external supply produces a warning. | Remove external bench power; verify the actual SMS and continued reporting. Normal parking should not cause this alert. | Required backup runtime and power behavior |
| R4 | Driver can locate the vehicle; secondary contact gets agreed information. | Compare event time and last position time, including a stale or absent fix. Verify recipients separately, online and offline. | Consent, access, recipients, retention and offline fallback |
| R5 | A missed check-in produces a health warning. | Suppress reports longer than agreed; verify warning and recovery. Then stop the server itself to expose the monitoring gap. | Heartbeat interval, grace period, external monitor and cost |
| R6 | Daily use is manageable. | Rehearse parking, returning and charging without assistance. Count false positives during a pilot. | Allowed daily actions, pilot duration and nuisance threshold |

## Before design

Agree the first-release rows, exclusions and measurable thresholds. A pending experiment is acceptable if the design describes both possible outcomes and the release remains blocked until tested. Validate the primary driver's actual preferences rather than substituting the maintainer's.
