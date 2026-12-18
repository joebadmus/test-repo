Here's your stand-up update, covering yesterday's stand-up until now.

| Ticket | What I did | Status |
|---|---|---|
| SA-1072 (GKE exclusion) | Confirmed the exclusion is live on the preprod cluster after Dan's apply, 18 Dec to 1 Feb | Done |
| GKE maintenance check | Checked versions and security bulletins. The critical fix is already in, and control plane fixes still apply during the exclusion. Decided to leave the node patch until after the public test, to avoid changes before it. Added to the after-test list | Done, node patch after the test |
| SA-1279 (preprod sizing) | Checked Dan's apply: API 10 / 10, OTP 5 / 5, SAYT UI 2, all as expected | Final checks running now |
| SA-1416 (login codes) | Confirmed login codes now last 14 days after first use in preprod | Done |
| SA-1399 / SA-1243 / SA-1334 (vector store) | Ran the preprod Helm deploy myself, with Dan's OK. Chart 0.1.2 to 0.2.2: 2 pods, longer startup, and the shutdown and keep-alive fixes from the load test | Deployed, checks running now |
| SA-1407 / SA-1301 (gateway) | Confirmed preprod is on the new gateway config (v7), so Dominic's changes are live | Done |
| Go/no-go | Prepared the infra position for the meeting. All infra changes are in, and UK only access will be turned on early January | Done |
| SA-1245 (SAYT pipeline accounts) | Reviewed Dan's #133 and #220, and agreed with Rupert to test it end to end in sandbox | Waiting on Dan's updates |

**Next**
- Finish the SA-1279 checks and update the trackers.
- Agree the load test date with Geoff.
- Chase the Locust access codes.
