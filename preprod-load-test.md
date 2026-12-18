# Preprod load test: run sheet (SA-1280)

Created 18 December. I'm running it this time (stand-up, 18 Dec), with the same scenarios Geoff ran in sandbox. Geoff's Confluence page has the public test settings and the preprod config. Steve confirmed nobody is using preprod until January, and using up access codes is fine.

**Preprod:** project `ons-survey-assist-preprod`, cluster `ons-survey-assist-preprod-cluster` (europe-west2), host `https://sayt.preprod.survey-assist.gcp.onsdigital.uk`.

**Must happen before Steve generates the January links (around 6 or 7 Jan).** Generating codes wipes the earlier set, so if we make a Locust batch after Steve's links, we'd cancel the real ones. Running before Christmas avoids that, because Steve's batch replaces ours anyway.

## 1. Where preprod is now (checked 18 Dec)

Nothing to change in Terraform or Helm before the run. Everything below is already in place.

| Service | Preprod now | Same as the clean sandbox runs? |
|---|---|---|
| Survey Assist API | 10 fixed, concurrency 3, 2Gi | Yes |
| OTP | 5 fixed, concurrency 3 | Yes |
| SAYT UI | 2 instances, concurrency 40, 6 workers x 8 threads | Yes |
| Vector store (GKE) | Fixed 2 pods, chart 0.2.2 (shutdown fixes, keep-alive 620, startup threshold 10) | Yes |
| Cloud Armor | WAF in preview (logs only), VPN on the allow list, UK only rule off | Yes, same as sandbox |
| GKE maintenance | Exclusion 18 Dec to 1 Feb, so no node upgrades mid-run | Better than sandbox |

## 2. Prep (before the day)

| # | What | Who | How | Done |
|---|---|---|---|---|
| 1 | Run date and time | Me, Geoff if he wants to join | Pick a slot before Christmas. Allow about 2.5 hours: smoke 10 min, peak 20 min, realistic 60 min, stress 15 min, plus gaps | [ ] |
| 2 | Locust suite working on my laptop | Me | Already run it on my laptop before. Pull the latest and do the smoke run first. Geoff is off the week of 21 Dec | [ ] |
| 3 | Access codes for Locust | Me | Generate them myself using Geoff's Confluence page. First confirm with Steve that wiping the current preprod set is fine. Commands under "Making the codes" below | [ ] |
| 4 | Codes in the CSV format the suite expects | Me | Same format Geoff used in sandbox | [ ] |
| 5 | WAF stays in preview for the run | Dan | Already `owasp_rules_preview = true` in preprod. Just confirm he's happy to keep it that way | [ ] |
| 6 | Load testing dashboard in preprod | Me | Cloud Monitoring → Dashboards → SAYT load testing, project `ons-survey-assist-preprod`. If it's missing, #211 didn't apply. Ask Dan | [ ] |
| 7 | Watch scripts switched to preprod | Me | Copy `~/loadtest` to `~/loadtest-preprod` and change the project and cluster in `lt-before.sh`, `lt-watch.sh` and `lt-summary.sh` (see section 3). Run each once to check | [ ] |
| 8 | Alerts | Me | Dan has just applied the preprod alerts. Ask him who gets them, and tell those people before the stress run, as it's meant to push errors up | [ ] |
| 9 | Tell people | Me | Post in the dev channel the day before and an hour before: preprod load test, time, expect alerts and high traffic | [ ] |
| 10 | Versions under test | Me | Record image versions and digests for sayt-ui, survey-assist-api, firestore-otp-api and the vector store, and check them against the Confluence version tracker | [ ] |

**How many codes:** every journey uses a code. From the sandbox runs:

| Scenario | Codes used in sandbox |
|---|---|
| Smoke (5 users, 10 min) | about 50 |
| Peak (25 then 50 users, 0 to 3 s think time, 20 min) | about 1,000 (1,004 on 1 Dec) |
| Realistic (25 users, 12 to 30 s think time, 60 min) | about 300 (303 on 7 Dec) |
| Stress (no think time, ramp up) | the most, plan for 2,000+ |

Ask for **5,000** to leave room for a re-run.

**Making the codes** (from the firestore-otp repo and the preprod Terraform):

- The tool won't create codes while any exist, so the current set has to be wiped first. Only do that after Steve's OK.
- Use `raw` output (ID and code pairs), which Locust logs in with. `link` gives full URLs, which is what PFR gets. Check Geoff's page agrees.
- 14 days' expiry covers the run day and a re-run. Steve's January batch replaces them.
- Running the job is allowed for the `innovation@ons.gov.uk` group. If it says permission denied, ask Dan.
- The automatic expired-code cleanup is paused in preprod, so it won't remove codes mid-run.

```sh
# 1. Wipe the current codes (only after Steve's OK)
gcloud run jobs execute firestore-otp-cli --wait --project ons-survey-assist-preprod --region europe-west2 --args "delete,--all"

# 2. Create the Locust batch
gcloud run jobs execute firestore-otp-cli --wait --project ons-survey-assist-preprod --region europe-west2 --args "create,5000,--default-expire-in-days,14,--output-format,raw"

# 3. Find and download the file, then turn it into the CSV the suite expects
gcloud storage ls gs://ons-survey-assist-preprod-cloud-run-services/firestore-otp-cli/
gcloud storage cp gs://ons-survey-assist-preprod-cloud-run-services/firestore-otp-cli/<file> .
```

## 3. Switching the scripts and commands to preprod

The watch sheet (`meeting/0112-loadtest-watch-sheet.md`) and the `lt-*.sh` scripts are written for sandbox. In each one, change:

| Sandbox | Preprod |
|---|---|
| `--project=survey-assist-sandbox` | `--project=ons-survey-assist-preprod` |
| `survey-assist-sandbox-cluster` | `ons-survey-assist-preprod-cluster` |

Everything else stays the same: namespace `vector-store`, service names `sayt-ui`, `survey-assist-api`, `firestore-otp-api`.

## 4. On the day: before the run (15 minutes)

1. VPN on. Log in and point everything at preprod:

```sh
gcloud auth login
gcloud config set project ons-survey-assist-preprod
gcloud container clusters get-credentials ons-survey-assist-preprod-cluster --region=europe-west2 --project=ons-survey-assist-preprod --dns-endpoint
kubectl config current-context
cd ~/loadtest-preprod
```

2. Check preprod hasn't changed since 18 Dec:

```sh
kubectl get hpa,pods -n vector-store
for s in sayt-ui survey-assist-api firestore-otp-api; do echo "== $s"; gcloud run services describe $s --region=europe-west2 --project=ons-survey-assist-preprod --format='value(spec.template.metadata.annotations."autoscaling.knative.dev/minScale", spec.template.metadata.annotations."autoscaling.knative.dev/maxScale", spec.template.spec.containerConcurrency)'; done
```

Expect HPA 2 / 2 with 2 pods Running and 0 restarts, sayt-ui `2 2 40`, API `10 10 3`, OTP `5 5 3`.

3. Check Locust can get through Cloud Armor from my laptop. A 200 (or a redirect to the login page) is fine. A 403 means my VPN IP isn't on the allow list:

```sh
curl -s -o /dev/null -w "%{http_code}\n" https://sayt.preprod.survey-assist.gcp.onsdigital.uk/
```

4. Take the before snapshot: `./lt-before.sh`
5. Open the dashboard, set it to the last 30 minutes, and turn on auto-refresh.
6. Open the four watch terminals from the watch sheet (section 3 there), with the preprod project.
7. Post "starting now" in the dev channel. Write down the start time.

## 5. The runs

Same settings as the sandbox runs, in this order. Write down the start and end times of each. Leave about 5 minutes between runs so the graphs separate.

| # | Run | Locust settings | Why |
|---|---|---|---|
| 1 | Smoke | 5 users, spawn 1 a second, 10 min, 0 to 3 s think time | Proves the whole thing works in preprod: codes log in, traffic shows on the dashboard, reports save. Stop and fix anything before going on |
| 2 | Peak | 25 users from the start, spawn 25, then 50 after 10 min, 20 min total, 8 searches per survey (`--suggestion-count-min 8 --suggestion-count-max 8`), 0 to 3 s think time | Same as Test 4/5 on 1 and 3 Dec. Our main evidence for the public test |
| 3 | Realistic | 25 users, spawn 25, 60 min, `suggestion-pause` 1 to 3, `suggestion-count` 5 to 10, `wait-time` 12 to 30, stop-timeout 2m | Same as 7 Dec. Shows it stays stable over time |
| 4 | Stress | No think time, start at 25 users and add 25 every 3 to 5 min until the limits below are broken, or 150 users | Finds the breaking point and which part fails first. Stop as soon as errors stay above 5% |

**Pass marks (runs 1 to 3):** searches p95 ≤ 3 s and p99 ≤ 6 s, pages and saves the same. 0 unexpected errors. No pod restarts. Latency doesn't keep creeping up.

**Run 4** has no pass mark. Record the number of users when it broke, what broke first (UI, API, OTP or vector store) and the errors.

**During the runs**
- Don't change any settings mid-run, or the results can't be compared.
- Stop Locust if errors stay above about 5%, pods crash-loop, or someone reports a problem.
- If Locust shows errors, check whether they reached GCP before blaming the service. On 7 Dec, a laptop connection blip looked like failures. The troubleshooting commands are in section 4 of the watch sheet (use the preprod project).
- Latency in Locust includes the VPN. Use the load balancer and Cloud Run numbers from the dashboard and `lt-summary.sh` as the real figures.

## 6. After the runs

1. Stop the watch terminals.
2. For each run, get the numbers: `./lt-summary.sh <start> <end>` (UK time = UTC in winter).
3. Get the vector store timings with the command in section 5 of the watch sheet.
4. Save the Locust HTML and CSV reports for each run.
5. Take dashboard screenshots for each run's window: load balancer (requests, latency, 4xx/5xx), vector store pods and CPU, Cloud Run instances, Cloud Armor.
6. Check preprod came back to normal after the stress run: 2 pods, 0 restarts, no errors in the last 10 minutes.
7. Post "finished" in the dev channel.
8. Set gcloud back to sandbox: `gcloud config set project survey-assist-sandbox`

**Nothing to put back.** Unlike sandbox, preprod stays at this size for the public test, and no Cloud Armor entries were added. Scaling back down is after the public test (SA-982).

## 7. Write-up

| What | Where | Done |
|---|---|---|
| A results page for each run, like the 7 Dec page (config, Locust report, screenshots, results table, what the infrastructure showed) | Load test Confluence page | [ ] |
| Summary: setup and versions, results against pass marks, comparison with sandbox, what broke first in the stress run, risks left, recommendation for the public test | Same page | [ ] |
| Share with Matt and Steve, and mention it for the 6 Jan go/no-go | Teams | [ ] |
| Follow-up tickets for anything found | Jira | [ ] |
| Update SA-1280 and tick it in both trackers | Jira, `preprod-loadtest-todo.md`, `preprod-changes-tracker.md` | [ ] |
| Note how many codes were used, and confirm Steve's January batch replaces them | SA-1280 | [ ] |

## 8. Things to be aware of

- **Codes:** the first login of each code now lasts 14 days (SA-1416), so used codes stay valid for a while after the run. Steve's January batch wipes them, so make sure that batch happens after the load test.
- **Stress run:** it's meant to cause errors. Make sure alert recipients know, and keep it short. Preprod has to be healthy afterwards, as nobody will look at it over Christmas.
- **Cost:** preprod is already at full size every day. The runs only add a little Cloud Run and load balancer traffic.
- **The SAYT journey doesn't call Gemini,** so there's no AI quota or cost to worry about.
- **If anything breaks badly and needs a fix,** it's code freeze and the GKE exclusion is on. Raise it with Dan and Matt rather than changing preprod by hand.
