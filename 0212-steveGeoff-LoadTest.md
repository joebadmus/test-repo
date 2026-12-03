# Load test catch-up with Geoff and Steve, 2 December

**Who:** Geoff, Steve, Joe
**Transcript:** `meeting/0212-steveGeoff-LoadTest.txt`
**Next run:** tomorrow morning, 3 December (Joe and Geoff)

## The short version

- We're in a good place. Yesterday's errors were minor, and that was extreme load. Last year's public test peaked at 8 logins a minute, not 25 in the same second.
- **Agreed:** keep the vector store at a fixed 2 pods, and run the SAYT UI on 2 instances. Keep the API at 10 and OTP at 5.
- **No code changes yet.** That includes the OTP timeout. First see if the login error happens again.
- Next: a couple of 10-minute runs at 25 users to check they're consistent, then step up from 25 to 50 to find where it starts to struggle.

## Config for the next run

| Service | Yesterday (1 Dec) | Next run | Change needed? |
|---|---|---|---|
| SAYT vector store (GKE) | 1 pod, scales to 2 at 50% CPU | **Fixed 2 pods** | **Yes** (Joe) |
| SAYT UI (Cloud Run) | 1 instance, 6 workers x 8 threads | **2 instances**, 6 workers x 8 threads each | **Yes** (Joe) |
| Survey Assist API | 10 fixed, concurrency 3 | Same | No, keep as is |
| Firestore OTP | 5 fixed, concurrency 3 | Same | No, keep as is |
| OTP connect timeout in the UI | About 5 s | Same | No, not until we see the error again |

**Don't revert the API and OTP yet.** They stay at the load test config until testing is finished. That also means **don't apply the sandbox plan** that came from today's Themes merge.

## My actions before the next run

### 1. Vector store: fixed 2 pods

The SA-1334 fix (draft PR #206) is **not** deployed for this run. It gets tested separately, so tomorrow's load test isn't affected.

**Pin it to 2 pods** (sandbox only, for the test):

```sh
kubectl get hpa -n vector-store
kubectl patch hpa sayt-vector-store-hpa -n vector-store --type merge -p '{"spec":{"minReplicas":2,"maxReplicas":2}}'
```

Use the HPA name the first command shows, if it's different.

**Check both pods are Running and Ready** (the second one takes about 1.5 minutes, because it needs a new node):

```sh
kubectl get hpa,pods -n vector-store
```

Any later Helm deploy puts it back to 1 to 2, so run the patch again after any redeploy.

### 2. SAYT UI: 2 instances

In Terraform, sandbox's SAYT UI shares its instance setting with the survey UI, Themes and genie. So change only the SAYT UI, by hand:

```sh
gcloud run services update sayt-ui --min-instances=2 --max-instances=2 --region=europe-west2 --project=survey-assist-sandbox
```

Check (expect `2 2`):

```sh
gcloud run services describe sayt-ui --region=europe-west2 --project=survey-assist-sandbox --format='value(spec.template.metadata.annotations."autoscaling.knative.dev/minScale", spec.template.metadata.annotations."autoscaling.knative.dev/maxScale")'
```

Check the 6 workers still boot in the new revision (3 Dec revision: `sayt-ui-00073-9qf`). Expect about 12 lines, 6 per instance:

```sh
gcloud logging read 'resource.type="cloud_run_revision" AND resource.labels.service_name="sayt-ui" AND resource.labels.revision_name="sayt-ui-00073-9qf" AND textPayload:"Booting worker"' --project=survey-assist-sandbox --freshness=1h --limit=20 --format='value(timestamp, textPayload)'
```

Tested 3 Dec: works as is. Two sets of "Booting worker with pid: 2" to "pid: 7" means both instances started all 6 workers.

### 3. Confirm the API and OTP are still as they were

```sh
gcloud run services describe survey-assist-api --region=europe-west2 --project=survey-assist-sandbox --format='value(spec.template.metadata.annotations."autoscaling.knative.dev/minScale", spec.template.metadata.annotations."autoscaling.knative.dev/maxScale", spec.template.spec.containerConcurrency)'
gcloud run services describe firestore-otp-api --region=europe-west2 --project=survey-assist-sandbox --format='value(spec.template.metadata.annotations."autoscaling.knative.dev/minScale", spec.template.metadata.annotations."autoscaling.knative.dev/maxScale")'
```

Expect `10 10 3` and `5 5`.

### 4. Leave time to warm up

Steve thinks the errors may partly have been because the config had only just been applied. Last year, services sometimes needed warming up before they took load. So:
- Make the changes today, not just before the run.
- Note the time of each change, so we can tell whether early errors line up with a fresh deploy.

### 5. Before the run (about 15 minutes before)

- Check with Geoff that access codes are ready.
- Dev channel notice: Geoff has posted it (not mine).
- Follow section 2 of the watch sheet (`meeting/0112-loadtest-watch-sheet.md`): log in, get cluster credentials, run `./lt-before.sh`, open the dashboard.

**Re-check nothing has moved since the changes** (someone may have applied or redeployed):

```sh
kubectl get hpa,pods -n vector-store
gcloud run services describe sayt-ui --region=europe-west2 --project=survey-assist-sandbox --format='value(spec.template.metadata.annotations."autoscaling.knative.dev/minScale", spec.template.metadata.annotations."autoscaling.knative.dev/maxScale", status.latestReadyRevisionName)'
```

Expect: HPA min 2, max 2, 2 pods `1/1 Running` with 0 restarts. SAYT UI `2 2 sayt-ui-00073-9qf`. Then re-run the step 3 commands: `10 10 3` and `5 5`.

If the HPA is back to 1 to 2, run the step 1 patch again and wait for both pods to be Ready before starting. If the SAYT UI revision has changed, someone has deployed. Check the values again and the worker boot logs.

**Once load starts, check both pods take traffic.** Each pod should log searches:

```sh
for p in $(kubectl get pods -n vector-store -l app=sayt-vector-store -o name); do echo "$p: $(kubectl logs $p -n vector-store --since=2m | grep -c 'request completed') searches in last 2 min"; done
```

Expect both counts above 0 and roughly even. If one stays at 0, tell Geoff and note the time.

- Write down the start time when Geoff starts Locust.

## Plan for today, agreed with Geoff (3 December, about 11:45)

Replaces the original plan below. At most three runs today. Geoff doesn't want to run tests for the sake of it.

1. **Run 1, start 11:50: 25 users, 10 minutes.** A retest of Monday's start-up burst, with the new setup. Check whether the login error comes back.
2. **Run 2, if run 1 is clean: rerun Monday's test.** 25 users, then step up to 50 (Monday: 25 from the start, 50 after 10 minutes, 20 minutes in total). Shows the same test passes now we've made the changes.
3. **Run 3, if run 2 is clean, likely this afternoon: sustained load at 25 users,** about 30 minutes. Before it, tell Steve it all looks good. Geoff suggested basing it on what was run last year.

Geoff also mentioned a short 30-user burst as an option, but it isn't in the three.

Geoff posts the dev channel message and generates the access codes for each run.

## The test plan agreed (2 December, superseded)

1. **A couple of 10-minute runs at 25 users**, with 8 searches per survey, to check it's consistent and error-free.
2. **Then step up from 25 to 50 users** to find the pinch point. Steve expects that to be the API: 10 instances x concurrency 3 is 30 requests at once.
3. **Later:** a longer run at 25 users (Steve mentioned up to an hour) for sustained load.
4. **If errors show up after a config change and then stop:** note it. It means we need to wait a bit after any apply before load goes on.

## What was discussed

**Steve's tests this morning** (no config changes):
- 25 access codes, 25 users at once, with 6 searches per survey, then 8. No errors.
- Left it running for about 10 more minutes during stand-up. About 100 surveys, no errors.
- His theory is that yesterday's errors came from starting the test too soon after the new config went in, or that services needed warming up. He'll ask Ethan whether they saw this last year.

**Yesterday's errors (recap):**
- **1 login error at the start:** the SAYT UI timed out (the 5 second handshake) connecting to OTP.
- **7 search errors from the vector store:** 5 before we went to 50 users, when the pod scaled down. 2 after, while it scaled up again.

**Vector store:** agreed to keep it fixed at 2 pods rather than scaling. Steve and Geoff were both happy. Two pods should comfortably handle 25 users a second.

**OTP timeout:** Geoff suggested raising it from 5 to 10 seconds as a cheap buffer. Steve wants to **reproduce it a couple of times before changing any code**, so that's on hold.
- A login error matters less than a search error. The user just clicks login again.
- A search error disables the search box and the user has to refresh.

**API:** this will be the next bottleneck at 50 users. Keep it at 10 for now.

**SAYT UI on 2 instances:** Steve's point was resilience, not load. Over a two-week public test, if GCP kills the only UI instance, nobody can get in until a new one starts. Cost isn't a concern for two weeks. Agreed to test with 2 from the start.

**Retries:** Geoff noted that with retries, a dead pod would just be retried and succeed. We're not changing code for that now.

## For later (not before the next run)

- **If the next runs are clean, these become the preprod and public test settings:**
  - Vector store: fixed 2 pods.
  - SAYT UI: 2 instances.
  - API: 10 instances, concurrency 3.
  - OTP: 5 instances.
- **Terraform:** give the SAYT UI its own instance settings, so it can be 2 without changing the other UIs. Then put all of this into the preprod config (SA-1278 / SA-1280).
- **SA-1334 (draft PR #206):** test it in sandbox separately (remove a pod under load), then mark it ready.
- **After testing finishes:** put the sandbox API, OTP, UI and vector store back to normal, and close PR #204.
- **OTP timeout:** only if the login error comes back.

## Change log, 3 December

| Time | Change |
|---|---|
| ~10:20 | Vector store HPA `sayt-vector-store-hpa` patched to min 2, max 2. New pod `sayt-vector-store-67549777b8-6xpgj` Ready after about 3m 44s. Existing pod `...-1259h` (18h old) unchanged. Both 1/1 Running, 0 restarts. CPU 0% of 50%. |
| ~10:20 | SAYT UI set to 2 instances. New revision `sayt-ui-00073-9qf`, serving 100% of traffic. Checked: `2 2`. |
| ~10:20 | API checked: `10 10 3`. OTP checked: `5 5`. Unchanged. |
| 10:24 | All checks confirmed (screenshot) |
| 10:18:49 to 10:18:50 | SAYT UI instance 1: all 6 workers booted (pids 2 to 7) within a second |
| 10:30:34 to 10:31:00 | SAYT UI instance 2: all 6 workers booted (pids 2 to 7), spread over about 26 seconds. Started about 12 minutes after the first, so count warm-up from 10:31. |
| 10:36 | API `10 10 3`, OTP `5 5`, SAYT UI `2 2` re-checked: unchanged |
| ~11:30 | Load test planned to start (about an hour of warm-up) |

## Checklist

- [x] Vector store pinned to 2 pods, both Ready
- [x] SAYT UI on 2 instances (`2 2`, revision `sayt-ui-00073-9qf`)
- [x] SAYT UI workers booting in the new revision (12 lines, 6 per instance, last at 10:31)
- [x] API (10/10/3) and OTP (5/5) confirmed unchanged
- [ ] Access codes ready (Geoff)
- [x] Dev channel notice posted (Geoff)
- [ ] Re-check before the run: HPA 2/2, both pods Ready, SAYT UI `2 2` on `sayt-ui-00073-9qf`, API `10 10 3`, OTP `5 5`
- [ ] `./lt-before.sh` snapshot taken, dashboard open
- [ ] Both vector store pods taking traffic once load starts
- [ ] Start time noted
- [ ] Run 1 (11:50): 25 users, 10 minutes
- [ ] Run 2: Monday's test again, 25 then 50 users
- [ ] Tell Steve the results before run 3
- [ ] Run 3: sustained 25 users, about 30 minutes (afternoon)
- [ ] Results on Confluence, SA-1277 updated
