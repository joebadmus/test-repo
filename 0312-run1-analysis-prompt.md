Copy everything below the line into Claude on the Jamf laptop (VPN on, `gcloud auth login` done).

---

You're helping me analyse a load test that just ran against our GCP sandbox. **Read-only: do not change, apply, deploy, patch or restart anything.** Run the commands below, then give me a short summary I can read in two minutes.

## Context

- Project `survey-assist-sandbox`, region `europe-west2`. UK time is UTC right now, so log times match the clock.
- Load test window: **2026-12-03 from 11:45 UTC to now**. Geoff runs Locust from his laptop. Run 1 started about 11:50 (25 users, 10 minutes). He may have rerun it since.
- Failure times from Geoff's Locust report (fill in if known): `<times>`
- Setup during the run (changed by hand at 10:18 to 10:31, nothing since):
  - SAYT vector store on GKE: fixed at 2 pods (HPA min 2, max 2). Pods `sayt-vector-store-67549777b8-6xpgj` and `...-1259h`.
  - SAYT UI (Cloud Run `sayt-ui`): 2 instances, 6 gunicorn workers each, revision `sayt-ui-00073-9qf`.
  - Survey Assist API (Cloud Run `survey-assist-api`): 10 instances, concurrency 3.
  - OTP (Cloud Run `firestore-otp-api`): 5 instances, concurrency 3.
- Request path: Locust → external load balancer → `sayt-ui` → API Gateway → `survey-assist-api` → vector store (`sayt.vector-store.internal`, internal load balancer to the GKE pods). Login goes `sayt-ui` → `firestore-otp-api`.

**What failed:**
1. **2 login failures** on `/check-access` straight away: Locust said "expected 200, got 0", and Geoff's extra logging says "failure to establish connection". So no HTTP response came back.
2. **1 x 502** on business activity suggestions (`/api/business-activity-suggestions`).

**What we found on Monday (1 Dec), for comparison:**
- Search 502s came from the UI passing on a 503 from the API Gateway. The API logged a 503 naming `sayt.vector-store.internal`. The cause was vector store pods being added or removed. Today the pods are fixed, so that shouldn't happen.
- One login 503 came from `sayt-ui` timing out (`httpx.ConnectTimeout`, about 5 s) connecting to OTP.
- Known quirk: vector store logs show as ERROR in Cloud Logging even when they're INFO (SA-1328). Ignore severity for the vector store; read the message. Use `kubectl logs` for its real level.

## Commands to run

Set the window once:

```sh
P=survey-assist-sandbox
FROM=2026-12-03T11:45:00Z
gcloud container clusters get-credentials survey-assist-sandbox-cluster --region=europe-west2 --project=$P
```

**1. Load balancer: anything that wasn't a normal backend response, or was an error**

```sh
gcloud logging read "resource.type=\"http_load_balancer\" AND timestamp>=\"$FROM\" AND (httpRequest.status>=400 OR jsonPayload.statusDetails!=\"response_sent_by_backend\")" --project=$P --limit=200 --format='table(timestamp, httpRequest.requestMethod, httpRequest.requestUrl, httpRequest.status, jsonPayload.statusDetails, httpRequest.latency)'
```

**2. Load balancer: every login request, to see if the 2 failed ones arrived**

```sh
gcloud logging read "resource.type=\"http_load_balancer\" AND timestamp>=\"$FROM\" AND httpRequest.requestUrl:\"check-access\"" --project=$P --limit=500 --format='value(timestamp, httpRequest.status, jsonPayload.statusDetails, httpRequest.latency)' | sort
```

Count them and compare with the number of logins Locust attempted (25 per run, plus retries).

**3. Load balancer: Cloud Armor blocks**

```sh
gcloud logging read "resource.type=\"http_load_balancer\" AND timestamp>=\"$FROM\" AND jsonPayload.enforcedSecurityPolicy.outcome=\"DENY\"" --project=$P --limit=50 --format='value(timestamp, httpRequest.requestUrl, jsonPayload.enforcedSecurityPolicy.name)'
```

**4. SAYT UI: 5xx responses, warnings and errors, worker restarts**

```sh
gcloud logging read "resource.type=\"cloud_run_revision\" AND resource.labels.service_name=\"sayt-ui\" AND timestamp>=\"$FROM\" AND httpRequest.status>=429" --project=$P --limit=100 --format='value(timestamp, httpRequest.status, httpRequest.requestUrl, httpRequest.latency, resource.labels.revision_name)'
gcloud logging read "resource.type=\"cloud_run_revision\" AND resource.labels.service_name=\"sayt-ui\" AND timestamp>=\"$FROM\" AND severity>=WARNING" --project=$P --limit=100 --format='value(timestamp, severity, textPayload, jsonPayload.message)'
gcloud logging read "resource.type=\"cloud_run_revision\" AND resource.labels.service_name=\"sayt-ui\" AND timestamp>=\"$FROM\" AND (textPayload:\"Booting worker\" OR textPayload:\"WORKER TIMEOUT\" OR textPayload:\"Shutting down\" OR textPayload:\"ConnectTimeout\" OR textPayload:\"Traceback\")" --project=$P --limit=100 --format='value(timestamp, textPayload)'
```

"Booting worker" or "WORKER TIMEOUT" during the window means a worker restarted mid-test, which would drop connections.

**5. API Gateway and API: 5xx, and calls to the vector store that failed**

```sh
gcloud logging read "resource.type=\"apigateway.googleapis.com/Gateway\" AND timestamp>=\"$FROM\" AND httpRequest.status>=500" --project=$P --limit=50 --format='value(timestamp, httpRequest.status, httpRequest.requestUrl, httpRequest.latency)'
gcloud logging read "resource.type=\"cloud_run_revision\" AND resource.labels.service_name=\"survey-assist-api\" AND timestamp>=\"$FROM\" AND (httpRequest.status>=500 OR severity>=WARNING)" --project=$P --limit=100 --format='value(timestamp, severity, httpRequest.status, httpRequest.requestUrl, textPayload, jsonPayload.message)'
gcloud logging read "resource.type=\"cloud_run_revision\" AND resource.labels.service_name=\"survey-assist-api\" AND timestamp>=\"$FROM\" AND (textPayload:\"Shutting down\" OR textPayload:\"Started server\")" --project=$P --limit=50 --format='value(timestamp, textPayload)'
```

**6. OTP: errors and how load spread across instances**

```sh
gcloud logging read "resource.type=\"cloud_run_revision\" AND resource.labels.service_name=\"firestore-otp-api\" AND timestamp>=\"$FROM\" AND (httpRequest.status>=429 OR severity>=WARNING)" --project=$P --limit=50 --format='value(timestamp, severity, httpRequest.status, textPayload, jsonPayload.message)'
gcloud logging read "resource.type=\"cloud_run_revision\" AND resource.labels.service_name=\"firestore-otp-api\" AND timestamp>=\"$FROM\" AND httpRequest.status>0" --project=$P --limit=2000 --format='value(labels.instanceId)' | sort | uniq -c
```

**7. Vector store: pods, restarts, events, real errors**

```sh
kubectl get hpa,pods -n vector-store -o wide
kubectl get events -n vector-store --sort-by=.lastTimestamp | tail -30
for p in $(kubectl get pods -n vector-store -o name); do echo "== $p"; kubectl logs $p -n vector-store --since=60m | grep -E " - (ERROR|WARNING) - |Traceback|Exception" | tail -20; echo "searches: $(kubectl logs $p -n vector-store --since=60m | grep -c 'request completed')"; done
```

The search counts per pod show whether both pods took traffic.

**8. Cloud Run instance count during the window (did anything drop below its minimum?)**

```sh
for s in sayt-ui survey-assist-api firestore-otp-api; do echo "== $s"; gcloud logging read "resource.type=\"cloud_run_revision\" AND resource.labels.service_name=\"$s\" AND timestamp>=\"$FROM\"" --project=$P --limit=5000 --format='value(labels.instanceId)' | sort -u | wc -l; done
```

More instance IDs than the fixed count means an instance was replaced during the test.

If a command errors on its filter, fix the filter and rerun it rather than skipping it.

## What I want back

Keep it short and plain. No raw log dumps, just the lines that matter.

1. **Verdict for each failure, in one or two sentences:**
   - **The 2 login failures:** did they reach the load balancer? If not, say it's most likely the client or network side (Geoff's laptop, VPN, corporate network). If they did, say where they failed and why.
   - **The 502 on suggestions:** which layer produced it (load balancer, UI, API Gateway, API, vector store), the exact time, and the most likely cause. Say whether it matches Monday's pattern (API 503 naming `sayt.vector-store.internal`) or something new.
2. **Timeline:** a small table (time, component, what happened) for anything unusual in the window.
3. **Health check:** pod restarts, instance replacements, worker restarts, Cloud Armor blocks, OTP spread across 5 instances, search counts per vector store pod. One line each.
4. **Confidence:** what's confirmed by logs, and what's a guess.
5. **Next step:** what to check or change before the next run, if anything. Read-only suggestions only.
