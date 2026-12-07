Yes, the sandbox load testing in SA-1277 is done. I'd close the ticket once sandbox is back to its normal settings and the results are on Confluence. If the team wants a stress test or the search-only test, raise a new ticket for that rather than keep this one open.

**Comment for SA-1277:**

Written for: the team reading the Jira ticket.

> Sandbox load testing is complete. With the vector store fixed at 2 pods, SAYT UI on 2 instances and the SA-1334 fixes, we had 0 errors at 25 and 50 users (3 Dec) and a clean 60-minute run at 25 users with realistic pacing (7 Dec). Searches stayed well within target throughout (p95 under 1.5 s). Results are on Confluence. Remaining: put sandbox back to its normal settings, then close. Any stress or search-only testing will go in a new ticket if needed.

**Stand-up update, ticket by ticket:**

| Ticket | Update | Next |
|---|---|---|
| **SA-1277** Sandbox load testing | The 60-minute run with Geoff this morning was clean: no errors on our side, searches well within target. The only failures came from a short connection blip on Geoff's laptop. That's the last sandbox test | Write up, put sandbox back to normal, close |
| **SA-1334** Vector store scale-down fixes | In sandbox and held up through all the runs since Thursday. PR is with Rupert for review | Merge once approved |
| **SA-1279** Preprod sizing | PR approved but has the old settings | Update to the agreed settings. Don't apply until preprod functional testing is done |
| **SA-1280** Preprod sanity run | Not started | After functional testing, if the team wants it |
| **SA-1328** Vector store log severity | Still blocked on the embed-core release | Check with Charlie |
| **SA-1127** Themes key | Merged. Sandbox apply held for load testing | Apply now that testing is finished |
| **Rupert's GKE pipeline PR** | Reviewed and agreed a simpler image check with him | He's testing it with two pods |

**To raise:** does the team want a stress test before the public test, or are we happy with where sandbox is?
