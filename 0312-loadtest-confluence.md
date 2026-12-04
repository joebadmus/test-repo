How to use this: it's the whole Test 5 page, top to bottom, with Geoff's content kept as it is and the infrastructure parts filled in. Anything in **[SCREENSHOT: ...]** or **[ATTACHMENT: ...]** is a placeholder: insert that image or file there and delete the placeholder line. Everything below the line is the page.

---

# Test 5 - 25 users, 0-3s think time, 10 mins

## Description

When we ran a similar test (Test 4) we saw 2 categories of failures - one against the OTP service and a few more against the vector store. Since then things have seemed stable with adhoc tests seeing no errors.

We will be making one change to the vector store pod counts, where we will have 2 instance running opposed to the 1 - 2 scaling we had in place previously.

We want to rerun this a few times to ensure stability for bursts of users.

## Config

```
host = https://sayt.sandbox.survey-assist.gcp.onsdigital.uk

users = 25
spawn-rate = 25
run-time = 10m
stop-timeout = 2m
suggestion-pause-min = 0
suggestion-pause-max = 3
suggestion-count-min = 8
suggestion-count-max = 8
wait-time-min = 0
wait-time-max = 3
```

## Infrastructure changes

| Setting | Test 4 | Test 5, runs 1 and 2 | Test 5, run 3 |
|---|---|---|---|
| Vector store (GKE) | 1 to 2 pods (scales at 50% CPU), 8 CPU and 32GB per pod | 2 pods, 8 CPU and 32GB per pod | Same |
| SAYT UI | 1 instance | 2 instances | Same |
| Vector store shutdown delay | None | None | 20 s |
| Vector store connection draining | None | None | 30 s |
| Vector store shutdown grace period | 30 s | 30 s | 45 s |
| Vector store scale-down window | 60 s | 60 s | 300 s |
| Vector store keep-alive | 5 s | 5 s | 620 s |

The run 3 changes were deployed to sandbox at 15:26 (SA-1334, Helm chart 0.2.0). The vector store and SAYT UI changes for runs 1 and 2 were made by hand at about 10:20, an hour before the first run, to give the services time to warm up.

### Setup for the other services (same as Test 4)

| Service | Setup |
|---|---|
| Survey Assist API | 1 CPU, 2Gi memory |
| Survey Assist API max instance | 10 |
| Survey Assist API concurrency per instance | 3 |
| OTP service min/max | 5/5 |
| SAYT UI processes | 6 workers x 8 threads (Steve's change) |

## Outcome

### Evidence

**Run 1**

**[ATTACHMENT: Locust report for run 1, "Locust_2026-1... uk.html, 03 Dec 2026 12:33 PM". Already on the page, keep it.]**

**[SCREENSHOT: SAYT load testing dashboard, Load balancer panel "4xx and 5xx per second", time range 11:45 to 12:05 UTC. Shows the single 502 at 11:52.]**

**Run 2 - after making the logging changes to locust**

**[ATTACHMENT: Locust report for run 2, "Locust_2026-1... 1).html, 03 Dec 2026 12:34 PM". Already on the page, keep it.]**

**Run 3 - After making changes to infra, addressing the 502 keep alive mismatch and the delayed shutdown, deployed at 15:26 (SA-1334): a 20 s shutdown delay, 30 s connection draining and a 620 s keep-alive. Full details in the Infrastructure changes table.**

**[ATTACHMENT: Locust report for run 3, "Locust_2026-1... uk.html, 03 Dec 2026 03:58 PM". Already on the page, keep it.]**

**[SCREENSHOT: SAYT load testing dashboard, Load balancer panels (requests per second, latency p50 / p95 / p99, 4xx and 5xx per second), time range 15:40 to 16:05 UTC. Shows steady latency and no 5xx.]**

**[SCREENSHOT: SAYT load testing dashboard, Vector store panels (pods running, CPU per pod), time range 15:40 to 16:05 UTC. Shows a flat 2 pods with no restarts.]**

**[SCREENSHOT: SAYT load testing dashboard, Cloud Run instance count for the API and OTP, time range 15:40 to 16:05 UTC. Shows the API at 10 and OTP at 5.]**

### Results

| Measure | Final run | Pass/Fail | Notes |
|---|---|---|---|
| Successful journey completions | 355 | | |
| Request failure rate total (requests/failures) | 14555/0 | Pass | |
| Request failure rate SAYT (requests/failures) | 2840/0 | Pass | |
| Response time total : p50 / p95 / p99 | 73/910/1300 | Pass | |
| Response time SAYT : p50 / p95 / p99 | 700/1300/1700 | Pass | |
| Completed journeys per minute | ~35 | | |
| Requests per second (avg) | 22.69 | | |

### What the infrastructure logs showed

Locust shows what the test saw. These come from the load balancer and service logs for the same runs, and confirm where each error came from.

| | Run 1 (11:50) | Run 2 (12:15 to 12:29) | Run 3 (15:45 to 15:58) |
|---|---|---|---|
| Errors at the load balancer | 1 x 502 on search | 0 | 0 |
| Searches p50 / p95 / p99 | Not recorded | 0.66 / 1.26 / 1.67 s | 0.68 / 1.28 / 1.63 s |
| Vector store | 2 of 2 pods, no restarts | 2 of 2 pods, no restarts | 2 of 2 pods, no restarts |
| API and OTP errors | None | None | None |
| OTP load spread over 5 instances | Even | Even | Even |

**The 2 "status 0" login failures (run 1):** the load balancer logged 330 login requests during run 1, all successful. The 2 failed requests never reached GCP, so the problem was between Locust and the load balancer (the laptop or the network), not the service.

**The 502 (run 1, 11:52:51):** the API got a 503 from the vector store's internal load balancer, and passed it back to the user as a 502. Both vector store pods were healthy, and neither logged the request, so it never reached a pod. The cause was a keep-alive mismatch. The vector store closed idle connections after 5 s, but the load balancer reuses them for up to 600 s, so now and then it sent a request down a connection that had just closed. The one unexplained error in Test 4 (16:33) was most likely the same thing. Run 3 raised the keep-alive to 620 s.

**Nobody else was using sandbox:** in run 2, 99.6% of requests came from Locust. The rest were Google uptime checks and internet scanners blocked by Cloud Armor.

## Summary

We had seen a small amount of errors on the first run (2 response codes of 0, and 1 502 ).

Digging into this the initial '0' response codes we got were between locust and SAYT UI - this may have been problems on the locust/laptop end, however the logs were hiding the actual issue so we made a change to the locust to print the errors.

The 502 looked to be caused by a keep alive mismatch with the load balancer. A fix for this is proposed in the helm chart.

We then reran the test with the same setup (and tweaked locust logging). On the second run there were no errors. we then decided to make the proposed change to the helm chart and the shutdown delay effecting the failures from Test 4 and do another run.

## Follow up

**Updates to infra:**

- Deployed to sandbox at 15:26: the vector store shutdown delay, connection draining and longer scale-down window (for the Test 4 failures), and the longer keep-alive (for the run 1 502). SA-1334, PR #206.
- Still to deploy: the vector store will always pull its image on restart, so it can't keep an older cached version (chart 0.2.1). Then PR #206 can be merged.
- If the settings hold, they become the preprod and public test settings: vector store fixed at 2 pods, SAYT UI 2 instances, API 10 instances with concurrency 3, OTP 5 instances (SA-1278 / SA-1280).
- To check: the logs only showed 1 SAYT UI instance serving traffic in run 3, although it was set to 2.
- Sandbox goes back to its normal settings once load testing is finished.

**Results after the changes:** 0 errors in run 3. We then reran the Test 4 scenario (25 then 50 users) with the same changes, also with 0 errors, compared with 8 in Test 4. See the next page.
