READ-ONLY: don't change, apply, deploy, patch or restart anything. Fix and rerun any command that fails on syntax.

I need the root cause of ONE error in our GCP sandbox (project survey-assist-sandbox, region europe-west2, GKE cluster survey-assist-sandbox-cluster). At 2026-12-03 11:52:51 UTC a search failed. The chain: sayt-ui returned 502 <- API Gateway 503 <- survey-assist-api (Cloud Run) got a 503 calling the SAYT vector store at sayt.vector-store.internal (internal load balancer in front of 2 GKE pods, namespace vector-store, uvicorn app). Both pods were Ready with 0 restarts; the vector store was fixed at 2 pods, so it was NOT scaling.

Hypotheses to test:
A. Keep-alive mismatch: uvicorn closes idle connections after 5 s by default, but the internal load balancer reuses them for much longer, so it sends a request on a closed connection and returns 503. Signs: "upstream connect error", "disconnect/reset before headers", "connection termination", "connection reset" in the API's error text; nothing at all in the vector store pod logs for that request; uvicorn running without --timeout-keep-alive.
B. The vector store itself returned 503 (overloaded or erroring). Signs: a 503 or error in the pod logs at that time.
C. A timeout. Signs: "timeout" in the API's error text, or a long latency.
D. Something else.

Run:

gcloud container clusters get-credentials survey-assist-sandbox-cluster --region=europe-west2 --project=survey-assist-sandbox

# 1. Everything the API logged around the error, errors first
gcloud logging read 'resource.type="cloud_run_revision" AND resource.labels.service_name="survey-assist-api" AND timestamp>="2026-12-03T11:52:45Z" AND timestamp<="2026-12-03T11:52:58Z" AND (severity>=WARNING OR httpRequest.status>=500 OR textPayload:"503" OR jsonPayload.message:"503" OR textPayload:"vector-store" OR jsonPayload.message:"vector-store")' --project=survey-assist-sandbox --limit=50 --format=json

# 2. API Gateway at that moment
gcloud logging read 'resource.type="apigateway.googleapis.com/Gateway" AND timestamp>="2026-12-03T11:52:45Z" AND timestamp<="2026-12-03T11:52:58Z" AND httpRequest.status>=500' --project=survey-assist-sandbox --limit=20 --format=json

# 3. Vector store pod logs around that time (both pods), with timestamps
for p in $(kubectl get pods -n vector-store -o name); do echo "== $p"; kubectl logs $p -n vector-store --timestamps --since-time=2026-12-03T11:52:40Z | awk '$1<="2026-12-03T11:53:05Z"' | grep -vE "GET /health|GET /ready|GET /live" | tail -40; done

# 4. GKE events and pod state
kubectl get pods -n vector-store -o wide
gcloud logging read 'resource.type="k8s_cluster" AND jsonPayload.involvedObject.namespace="vector-store" AND timestamp>="2026-12-03T11:45:00Z" AND timestamp<="2026-12-03T12:00:00Z"' --project=survey-assist-sandbox --limit=50 --format='value(timestamp, jsonPayload.reason, jsonPayload.message)'

# 5. How uvicorn is started (keep-alive setting) and the service/backend config
kubectl get deploy -n vector-store -o yaml | grep -iE -A3 "command|args|uvicorn|keep.?alive|timeout"
kubectl get svc,backendconfig -n vector-store -o yaml | grep -iE "backend-config|timeoutSec|drainingTimeoutSec|connectionDraining|neg"

# 6. Did the vector store API receive any request between 11:52:50 and 11:52:52? (proves whether the failed request reached a pod)
for p in $(kubectl get pods -n vector-store -o name); do echo "== $p"; kubectl logs $p -n vector-store --timestamps --since-time=2026-12-03T11:52:49Z | awk '$1<="2026-12-03T11:52:53Z"'; done

Reply in plain, simple English, short, no raw log dumps (quote at most 3 key lines):

1. Verdict: which hypothesis (A, B, C or D) and how sure (confirmed / likely / unclear), in one sentence.
2. Evidence: 3 bullets, the exact error text the API logged, whether the request reached a vector store pod, and the uvicorn keep-alive setting found.
3. What's ruled out: one line.
4. Fix if A: one line on what to change (e.g. uvicorn --timeout-keep-alive above the load balancer's idle timeout). If not A, one line on what to check next.
