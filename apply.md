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



```
kubectl patch hpa sayt-vector-store-hpa -n vector-store --type merge -p '{"spec":{"minReplicas":2,"maxReplicas":2}}'
```
