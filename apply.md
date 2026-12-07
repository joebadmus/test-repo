These are the changes made to sandbox for today's load test:

| What | Before | Now | Why |
|---|---|---|---|
| Vector store pods | 1, scaling to 2 | Fixed 2 | Stops errors from pods being added and removed mid-test |
| SAYT UI instances | 1 | 2 | Resilience: users can still get in if one instance dies |
| Pod stop delay (`preStop`) | None | 20 s | A pod keeps serving while the load balancer takes it out |
| Connection draining | None | 30 s | Requests already in progress finish before a pod goes |
| Shutdown grace period | 30 s | 45 s | Room for the stop delay plus finishing requests |
| Scale-down wait | 60 s | 300 s | Stops it removing a pod after a short dip in load |
| Keep-alive (uvicorn) | 5 s | 620 s | Stops the random 503 when the load balancer reuses a closed connection |

The API (10 instances, concurrency 3) and OTP (5 instances) haven't changed since Monday's load test setup.


====
===

**Headline:** yesterday's load test went well. We reran Monday's test, 25 users rising to 50, and got 0 errors, compared with 8 on Monday. Searches stayed well within target and were slightly faster than before, even at 50 users.

**What we changed and why**

| Change | Why |
|---|---|
| Vector store fixed at 2 pods (was 1, scaling to 2) | Most of Monday's errors came from pods being added and removed mid-test |
| SAYT UI on 2 instances (was 1) | Resilience: if one instance dies during the public test, users can still get in |
| Vector store pods finish their requests before shutting down | Requests were failing on a pod that was being removed |
| Vector store waits longer before scaling down | It was dropping a pod after a short dip in load, then adding it back |
| Longer keep-alive on the vector store | Fixed the odd random error, where the load balancer reused a connection the vector store had already closed |
| Vector store always pulls its image on restart | So a restart can't leave it running an older version. Came out of reviewing Rupert's pipeline PR |

**What we found**
- Most of Monday's errors were the vector store scaling up and down mid-test.
- The one remaining random error was the keep-alive mismatch. That's fixed now.
- A couple of login failures early on were on the test machine's side, not ours.
- The API and OTP coped fine at 50 users, with no errors or queueing.

**Where it is now**
- The vector store fixes are in sandbox, and the PR is ready for review.
- If the settings hold, they become the preprod and public test settings.
- Results are on Geoff's Confluence page.

====
 I've split the setup into two columns. "Changed before this test" shows only what moved, as was → now. "Setup during the test" shows the full config, so you can see both at a glance.

**Key:** API = instances (concurrency), OTP = instances, UI = instances, VS = vector store pods.

| # | Date and time | What we ran | Changed before this test (was → now) | Setup during the test | Result | What we learned |
|---|---|---|---|---|---|---|
| 1 | 25 Nov, ~15:24 | Laptop check, 25 users for about a minute | Nothing, sandbox as it was | API 1 (c80, 1 GB) · OTP 1 · UI 1 · VS 1 to 2 | **Failed.** 504s on search | The API was the bottleneck |
| 2 | 26 Nov, 16:08 | Step-up, 5 rising to 25 users | Nothing | Same as test 1 | **Failed** from about 15 users | The "before" figures |
| 3 | 26 Nov, ~16:30 | The same step-up | **API:** 1 → 5 to 10 instances, concurrency 80 → 5, memory 1 → 2 GB | API 5 to 10 (c5, 2 GB) · OTP 1 · UI 1 · VS 1 to 2 | **Passed.** 0 errors up to 25 users, about 800 ms median | The API change fixed it |
| 4 | 1 Dec, afternoon | Test 4: 25 users, then 50, 8 searches each | **API:** 5 to 10 → 10 fixed, concurrency 5 → 3. **OTP:** 1 → 5. **UI:** 1 process → 6 workers x 8 threads. **VS:** timing log added | API 10 (c3) · OTP 5 · UI 1 (6x8) · VS 1 to 2 | **Mostly passed.** 8 failures in 41,004 requests | Vector store scaling mid-test, 1 keep-alive error, 1 login timeout. Led to SA-1334 |
| 5 | 2 Dec, morning | Steve's own run | Nothing | Same as test 4 | No errors seen | Details with Steve |
| 6 | 3 Dec, 11:50 | Test 5, run 1: 25 users, 10 minutes | **VS:** 1 to 2 → fixed 2. **UI:** 1 → 2 instances | API 10 (c3) · OTP 5 · UI 2 · VS 2 | 2 login failures, 1 search 502 | Logins failed on the test machine's side. The 502 was keep-alive |
| 7 | 3 Dec, 12:15 | Test 5, run 2 | Nothing on our side, only better Locust logging | Same as test 6 | **Clean.** 0 errors | Better than test 4 |
| 8 | 3 Dec, 15:45 | Test 5, run 3 | **VS (SA-1334):** shutdown delay none → 20 s, draining none → 30 s, grace 30 → 45 s, scale-down wait 60 → 300 s, keep-alive 5 → 620 s | Same as test 6, plus the SA-1334 fixes | **Clean.** 0 errors, 355 journeys | The fixes caused no problems |
| 9 | 3 Dec, 16:27 | Rerun of test 4: 25 users, then 50 | Nothing | Same as test 8 | **Clean.** 0 errors (8 in test 4) | The fixes work at 50 users |
| 10 | 7 Dec, 09:30 | Long-running test: 25 users, 60 minutes, realistic pacing | **VS:** image pull "if not present" → "always" (chart 0.2.1) | Same as test 8, plus 0.2.1 | In progress | Shows whether it stays stable over time |

**In short:** the API was the first bottleneck, and fixing it got us to 25 users. Fixing the vector store at 2 pods and adding the SA-1334 shutdown fixes got us to 0 errors at 50 users.
