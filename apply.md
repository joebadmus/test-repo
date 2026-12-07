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
  quick check
===
  These are read-only, so they're safe to run on the Jamf machine any time before 9.

```sh
P=survey-assist-sandbox
gcloud container clusters get-credentials survey-assist-sandbox-cluster --region=europe-west2 --project=$P

# Vector store: HPA min/max 2, 2 pods Running 1/1, no recent restarts
kubectl get hpa,pods -n vector-store

# Keep-alive 620 and pull policy Always still there (after Rupert's restart)
kubectl get deploy sayt-vector-store -n vector-store -o jsonpath='{.spec.template.spec.containers[0].args}{"\n"}{.spec.template.spec.containers[0].imagePullPolicy}{"\n"}'

# Cloud Run: min instances, max instances and concurrency
for s in sayt-ui survey-assist-api firestore-otp-api; do
  echo "== $s"
  gcloud run services describe $s --region=europe-west2 --project=$P \
    --format='value(spec.template.metadata.annotations."autoscaling.knative.dev/minScale", spec.template.metadata.annotations."autoscaling.knative.dev/maxScale", spec.template.spec.containerConcurrency)'
done
```

Here's what you should see:
- **HPA:** min 2, max 2, with 2 pods Running 1/1.
- **Args:** end with `--timeout-keep-alive 620`, and the pull policy is `Always`.
- **sayt-ui:** 2 2 (concurrency can be anything).
- **survey-assist-api:** 10 10 3.
- **firestore-otp-api:** 5 5 3.

If the HPA shows min 1, Rupert's restart or a deploy has reset it. Re-pin it and wait for both pods to be Running:

```sh
kubectl patch hpa sayt-vector-store-hpa -n vector-store -p '{"spec":{"minReplicas":2,"maxReplicas":2}}'
```
