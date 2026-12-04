# Test 5 page: infrastructure additions

Each block says where it goes on Geoff's "Test 5 - 25 users, 0-3s think time, 10 mins" page. Copy the text under "Paste".

---

## 1. Infrastructure changes (replace the existing table)

**Where:** the "Infrastructure changes" table under Config.

**Paste:**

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

---

## 2. Run 3 heading (replace "to add further information")

**Where:** the "Run 3" line under Evidence.

**Paste:**

Run 3 - After deploying the vector store fix (SA-1334) at 15:26. It adds a shutdown delay and connection draining, so a pod finishes its requests before it's removed (the Test 4 failures), and a longer keep-alive to fix the 502 from run 1.

---

## 3. What the infrastructure logs showed (new section)

**Where:** under the Results table, before Summary. Heading: "What the infrastructure logs showed".

**Paste:**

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

---

## 4. Follow up (replace "Updates to infra (needs update)")

**Where:** the "Follow up" section.

**Paste:**

**Updates to infra:**

- Deployed to sandbox at 15:26: the vector store shutdown delay, connection draining and longer scale-down window (for the Test 4 failures), and the longer keep-alive (for the run 1 502). SA-1334, PR #206.
- Still to deploy: the vector store will always pull its image on restart, so it can't keep an older cached version (chart 0.2.1). Then PR #206 can be merged.
- If the settings hold, they become the preprod and public test settings: vector store fixed at 2 pods, SAYT UI 2 instances, API 10 instances with concurrency 3, OTP 5 instances (SA-1278 / SA-1280).
- To check: the logs only showed 1 SAYT UI instance serving traffic in run 3, although it was set to 2.
- Sandbox goes back to its normal settings once load testing is finished.

**Results after the changes:** 0 errors in run 3. We then reran the Test 4 scenario (25 then 50 users) with the same changes, also with 0 errors, compared with 8 in Test 4. See the next page.

---

## 5. Screenshots to add

From the **SAYT load testing** dashboard in Cloud Monitoring (`survey-assist-sandbox`). Set the time range to the run's window before taking each one.

| Screenshot | Panel | Time range (UTC) | Where on the page | What it shows |
|---|---|---|---|---|
| Run 1 errors | Load balancer: "4xx and 5xx per second" | 11:45 to 12:05 | Under Run 1 | The single 502 at 11:52 |
| Run 3 load balancer | Load balancer: requests, latency p50 / p95 / p99, and 4xx and 5xx | 15:40 to 16:05 | Under Run 3 | Steady latency, no 5xx |
| Run 3 vector store | Vector store: pods running and CPU per pod | 15:40 to 16:05 | Under Run 3 | Flat at 2 pods, no restarts |
| Run 3 API and OTP | Cloud Run: instance count for the API and OTP | 15:40 to 16:05 | Under Run 3 | API at 10, OTP at 5, nothing replaced |

Run 2 doesn't need screenshots. It's the same as run 3, and the Locust report covers it.

Don't use the terminal photos. If you want the report text on the page, paste it as a code block instead (`~/loadtest/runs/report-20261203-1545.txt` on the Jamf machine, for run 3).

---

## 6. If the 25 then 50 run goes on this page instead

Geoff planned a new page for it. If it ends up here, add it as "Run 4" with this:

Run 4 - Test 4 scenario again (25 then 50 users, 20 mins), 16:27 to 16:50, after the run 3 changes. 0 errors, compared with 8 in Test 4. Searches p50 / p95 / p99: 0.79 / 1.45 / 1.81 s at the load balancer (Test 4: 0.84 / 1.5 / 2.1 s). Vector store 2 of 2 pods, no restarts. API stayed at 10 instances with no errors or queueing.
