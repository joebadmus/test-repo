READ-ONLY: never change, apply, deploy, patch, scale or restart anything. Fix and rerun any command that fails on syntax.

A load test just finished on GCP project survey-assist-sandbox (region europe-west2). My live monitor wrote one line per minute to the newest file in ~/loadtest/runs/ (live-*.log). Lines marked "=> OK" were clean; lines marked "=> CHECK:" list problems. The last lines may have a "=== TOTAL" summary.

Expected setup: sayt-ui 2 instances, survey-assist-api 10 (concurrency 3), firestore-otp-api 5, SAYT vector store on GKE (namespace vector-store) fixed at 2 pods. Path: Locust -> load balancer -> sayt-ui -> API Gateway -> survey-assist-api -> vector store (sayt.vector-store.internal). Login (/access, /check-access) goes sayt-ui -> firestore-otp-api. Targets: searches p95 <= 3 s, p99 <= 6 s, no errors.

Known patterns:
- Search 502 at the UI = 503 from the vector store's internal load balancer, passed back through the API and API Gateway. If the API logged "503 Service Unavailable" from sayt.vector-store.internal and no pod logged the request, it's the keep-alive issue (fix in SA-1334, not deployed yet).
- Login 503 = sayt-ui timing out (httpx.ConnectTimeout) connecting to OTP when many users log in at once.
- Slow /access requests in the first minute = the start-up login burst. Expected.
- 403s from non-test IPs = uptime checks or scanners. Ignore.
- Cloud Run replacing an instance a few minutes after load stops is normal.
- Vector store logs show as ERROR in Cloud Logging even when INFO; read the message.

Do this:
1. Open the newest ~/loadtest/runs/live-*.log. Note the first and last minute, and every CHECK line.
2. Get the run's overall numbers for the whole window (UTC):
   gcloud logging read 'resource.type="http_load_balancer" AND timestamp>="FROM" AND timestamp<="TO"' --project=survey-assist-sandbox --limit=50000 --format='value(httpRequest.status)' | sort | uniq -c
   gcloud logging read 'resource.type="http_load_balancer" AND timestamp>="FROM" AND timestamp<="TO" AND httpRequest.requestUrl:"business-activity-suggestions"' --project=survey-assist-sandbox --limit=50000 --format='value(httpRequest.latency)' | sed 's/s$//' | sort -n | awk '{a[NR]=$1} END{if(NR) printf "searches %d, p50 %.2fs, p95 %.2fs, p99 %.2fs, max %.2fs\n", NR, a[int(NR*.5)>0?int(NR*.5):1], a[int(NR*.95)>0?int(NR*.95):1], a[int(NR*.99)>0?int(NR*.99):1], a[NR]}'
3. For each CHECK minute, find the cause. Look at that minute only, in this order, and stop when you find it:
   - Load balancer errors: resource.type="http_load_balancer" AND httpRequest.status>=500 (show time, URL, statusDetails).
   - API Gateway 5xx: resource.type="apigateway.googleapis.com/Gateway" AND httpRequest.status>=500.
   - survey-assist-api: errors, warnings, anything mentioning vector-store.internal, "Shutting down" or "Started server".
   - sayt-ui: ConnectTimeout, WORKER TIMEOUT, Booting worker, 5xx.
   - firestore-otp-api: 429 or 5xx.
   - Vector store: kubectl get pods -n vector-store, kubectl get events -n vector-store, and kubectl logs --timestamps for each pod around that minute.
4. Check the vector store pods are still 2/2 Ready with 0 restarts.

Reply in plain, simple English, short, no raw log dumps (quote at most 3 key lines):

**Summary:** one line, clean or not.
**Numbers:** requests and errors by status; searches p50 / p95 / p99 / max against the targets.
**Problems:** one bullet per CHECK minute: time, what users saw, which layer caused it, likely cause, and whether it matches a known pattern or is new. "None" if clean.
**Health:** vector store pods and restarts; any Cloud Run instance replacements during the run.
**Confirmed vs guess:** one line.
