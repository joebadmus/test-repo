# Stand-up prep, 3 December

## What I'll say

**Yesterday**
- **Load testing (SA-1277):** went through Monday's 8 errors. Seven came from the vector store: six while it scaled up and down mid-test, one we can't explain yet. The other one was a login timeout at the start. OTP spread its load evenly over all 5 instances, so that's fine. Caught up with Geoff and Steve and agreed the setup for today's run.
- **SA-1334:** raised it for the vector store scale-down errors. The chart fix is done and in draft PR #206. We'll test it separately, not in today's run.
- **SA-1127 (Themes key):** PR #197 merged. Dev and preprod are fine. Sandbox is held back so it doesn't undo the load test config.
- **SA-1328 (vector store logs showing as ERROR):** utils PR merged and v0.0.10 released. The vector store can't pick it up yet, because embed-core still pins the old version.

**Today**
- Sandbox is ready: vector store fixed at 2 pods, SAYT UI on 2 instances, API and OTP unchanged. It's been warming up since about 10:30.
- Load test with Geoff at 11:30: two 10-minute runs at 25 users, then 25 to 50.
- Then write up the results on SA-1277 and Confluence.

**Blockers**
- SA-1328 needs an embed-core release with utils v0.0.10 (Charlie), or I raise that PR myself.

## If asked

- **Why 2 pods?** The 6 scaling errors don't happen if it never scales during the test. Costs a second node for the test period.
- **Why 2 SAYT UI instances?** Resilience, not load (Steve). If one dies during the public test, users can still get in.
- **OTP timeout change?** On hold until we see the login error again.
- **Steve's labels:** he asked for infra tickets to be tagged "public test" or "desirable". Check mine are tagged (SA-1334, SA-1328, SA-1277).

## Ticket status

| Ticket | Status | Next |
|---|---|---|
| SA-1277 Load testing | Today's run at 11:30 | Record results, then put sandbox back to normal after testing finishes |
| SA-1334 Vector store scale-down | Draft PR #206 | Deploy to sandbox and test separately, then mark ready |
| SA-1127 Themes key | Merged | Delete the old shared key; NatCen apply when Dan lifts the hold |
| SA-1328 GKE log severity | utils v0.0.10 released | Blocked on embed-core release |
