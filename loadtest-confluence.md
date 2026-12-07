How to use this: it's the whole page for the 7 December long-running test, top to bottom. Geoff's description, config and summary are kept as they are. The infrastructure tables are corrected: the ones on his page still have the original sandbox values from Test 1 (API 1 instance, concurrency 80, 1Gi; OTP 1 instance; vector store 1 to 2 pods), not what ran today. Anything in **[SCREENSHOT: ...]** is a placeholder: add that image there and delete the line. Everything below the line is the page.

---

# 07/12/2026 - Load testing

## Description

One test case we have not yet run is the sustained load. This test will be an extended case for an hour with more realistic traffic, to ensure we have a stable instance for longer periods.

## Config

```
host = https://sayt.sandbox.survey-assist.gcp.onsdigital.uk

users = 25
spawn-rate = 25
run-time = 60m
stop-timeout = 2m
suggestion-pause-min = 1
suggestion-pause-max = 3
suggestion-count-min = 5
suggestion-count-max = 10
wait-time-min = 12
wait-time-max = 30
```

## Infrastructure changes

Survey Assist API:

| Setting | Run 1 |
|---|---|
| Min instances | 10 |
| Max instances | 10 |
| Concurrency per instance | 3 |
| Memory | 2Gi |
| CPU | 1 |

The only change since Test 5 is that the vector store now always pulls its image when a pod starts (Helm chart 0.2.1, deployed 4 December). This stops a restarted pod running an older cached copy of the image. It doesn't change how the vector store behaves under load.

### Setup for the other services

| Service | Setup |
|---|---|
| SAYT UI (Cloud Run) | min 2, max 2, concurrency 40, 6 workers x 8 threads per instance |
| Vector store (GKE) | Fixed at 2 pods, 8 CPU and 32GB per pod |
| Vector store shutdown settings | 20 s shutdown delay, 30 s connection draining, 45 s grace period, 300 s scale-down window, 620 s keep-alive (SA-1334) |
| OTP service (Cloud Run) | min 5, max 5, concurrency 3 |

## Outcome

### Evidence

**[ATTACHMENT: Locust report, "Locust_2026-1... uk.html, 07 Dec 2026 10:40 AM". Already on the page, keep it.]**

**[SCREENSHOT: SAYT load testing dashboard, Load balancer panels (requests per second, latency p50 / p95 / p99, 4xx and 5xx per second), time range 09:25 to 10:35. Shows steady traffic and latency for the hour, a short spike at the start, and no 5xx.]**

**[SCREENSHOT: SAYT load testing dashboard, Vector store panels (pods running, CPU per pod), time range 09:25 to 10:35. Shows a flat 2 pods with no restarts.]**

**[SCREENSHOT: SAYT load testing dashboard, Cloud Run instance count for the API and OTP, time range 09:25 to 10:35. Shows the API at 10 and OTP at 5.]**

### Results

| Measure | First run | Pass/Fail | Notes |
|---|---|---|---|
| Successful journey completions | 276 of 303 started | Pass | 13 journeys stopped by the connection blip on the Locust laptop. The rest were still in progress when the run ended |
| Request failure rate total (requests/failures) | 11770/13 | Pass | All 13 were connection drops on the Locust laptop between 10:08:49 and 10:09:03, and none reached the service. See below |
| Request failure rate SAYT (requests/failures) | 2201/2 | Pass | Both from the same blip |
| Response time total : p50 / p95 / p99 | 73/750/990 | Pass | |
| Response time SAYT : p50 / p95 / p99 | 690/990/1400 | Pass | Target p95 3 s, p99 6 s |
| Completed journeys per minute | ~4.6 | | Lower than earlier tests because of the realistic 12 to 30 s think time |
| Requests per second (avg) | 3.16 | | |

### The failures at 10:08

Locust logged 13 failures in a 15-second window: "connection aborted, broken pipe" (no response at all), and one 60-second read timeout. None of them reached GCP:

- The load balancer logged no errors in that window.
- The test's traffic at the load balancer dropped from 5 to 9 requests a second to 1 to 4 from 10:08:47, then caught up with a burst at 10:09:04.
- No deployments or changes were made at the time, and every service stayed healthy (vector store 2/2 pods with no restarts, API and OTP no 5xx).

So it was a short connectivity blip between the Locust laptop and sandbox, not the service.

### What the infrastructure showed

| Component | Result |
|---|---|
| Load balancer | 11,734 requests, 0 errors returned to users |
| SAYT UI | 0 x 5xx, no worker restarts |
| Survey Assist API | 10 instances, 0 x 5xx, 0 x 429. The 2 x 404 were "No SIC code found" for a search term, a normal no-match |
| OTP service | 5 instances, 0 x 5xx, load spread evenly (131 / 113 / 106 / 104 / 102) |
| Vector store | 2 of 2 pods throughout, 0 restarts |
| Cloud Armor | 79 blocks, all from other IPs (scanners), none from the test |

The slowest searches (5.6 to 5.8 s) were all at 09:32:02, when all 25 users reached the search question at about the same time just after the start. All returned successfully and were within the 6 s target. Latency was flat for the rest of the hour.

## Summary

Overall the sustained traffic seems to have been handled successfully, minus a blip in the middle that could have been on my end.

The infrastructure logs confirm the blip was between the Locust laptop and sandbox: those requests never reached the service, and nothing changed on the infrastructure at the time. Every service stayed stable for the full hour, with no errors returned and searches well within target (p95 under 1 s).

## Follow up

- This was the last planned sandbox load test. With the vector store fixed at 2 pods, the SAYT UI on 2 instances and the SA-1334 fixes, every run since 3 December has had 0 errors on the service side.
- The same settings will be prepared for preprod. They won't be applied until preprod functional testing is finished, followed by a short sanity run there.
- Sandbox goes back to its normal settings now that load testing is finished.
