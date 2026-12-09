# Sandbox revert: back to normal after load testing

Run on the Jamf laptop, on the VPN. About 30 minutes, plus a few minutes for the second vector store pod and node to go.

**What changes:**

| Service | Now (load test) | After (main) |
|---|---|---|
| Survey Assist API | 10 / 10, concurrency 3, 2Gi | 5 / 10, concurrency 5, 2Gi |
| OTP service | 5 / 5, concurrency 3 | 1 / 1, concurrency 3 |
| SAYT UI | 2 / 2 | 1 / 1 |
| Vector store HPA | 2 / 2 (patched by hand) | 1 / 2 (the chart's values) |
| Themes | Held plan | Applied |

**Important: only use targeted applies.** Rupert applied #207, the API gateway spec, to sandbox from its branch. A full apply from main would put the gateway back to the old spec and break Dominic's device info testing. The targets below only touch the Cloud Run services, the HPA and Themes.

The images are safe. Terraform ignores image changes on these services, so Dominic's device info UI deploy stays as it is.

---

## 0. Before you start

- [ ] Post in the dev channel: "Putting sandbox back to normal sizes now. The SAYT UI, API and OTP will get new revisions. Shout if you're mid-test."
- [ ] Check Dominic isn't in the middle of testing the device info UI on sandbox.

---

## 1. Snapshot sandbox (read-only)

This is the known-good load test setup to compare preprod against later. It saves to a file.

```sh
P=survey-assist-sandbox
gcloud container clusters get-credentials survey-assist-sandbox-cluster --region=europe-west2 --project=$P --dns-endpoint

{
echo "== Sandbox snapshot $(date '+%Y-%m-%d %H:%M')"
kubectl get hpa,pods -n vector-store
kubectl get hpa sayt-vector-store-hpa -n vector-store -o jsonpath='{.spec.behavior.scaleDown.stabilizationWindowSeconds}{"\n"}'
kubectl get deploy sayt-vector-store -n vector-store -o jsonpath='{.spec.template.spec.containers[0].args}{"\n"}{.spec.template.spec.containers[0].imagePullPolicy}{"\n"}{.spec.template.spec.terminationGracePeriodSeconds}{"\n"}{.spec.template.spec.containers[0].lifecycle.preStop}{"\n"}'
kubectl get backendconfig -n vector-store -o jsonpath='{range .items[*]}{.metadata.name}: {.spec.connectionDraining.drainingTimeoutSec}{"\n"}{end}'
helm list -n vector-store
for s in sayt-ui survey-assist-api firestore-otp-api; do
  echo "== $s"
  gcloud run services describe $s --region=europe-west2 --project=$P \
    --format='value(spec.template.metadata.annotations."autoscaling.knative.dev/minScale", spec.template.metadata.annotations."autoscaling.knative.dev/maxScale", spec.template.spec.containerConcurrency, spec.template.spec.containers[0].resources.limits.cpu, spec.template.spec.containers[0].resources.limits.memory)'
done
} | tee ~/sandbox-before-revert-$(date +%Y%m%d).txt
```

**Check the Cloud Run lines.** If the API and OTP already show `5 10 5` and `1 1 3`, Rupert's #207 apply already reset them, so skip them in step 3. Keep the file. It's the reference for the preprod checks.

---

## 2. Get the Terraform repo onto main

**Every Terraform command in this file runs from `main`.** Don't use any of the PR branches (#202, #207, #209, #210, #211, #213). Main already has the normal sandbox values, and that's what we're going back to.

From the `survey-assist-terraform` repo root on the Jamf laptop:

```sh
git status
```

- **If it shows changes** (anything under "Changes not staged" or "Untracked files" that you care about), stash them first: `git stash push -m "before sandbox revert"`
- **If it's clean,** carry on.

```sh
git fetch origin
git checkout main
git pull --ff-only
git log -1 --oneline
```

**Check:**
- `git branch --show-current` prints `main`.
- `git log -1` shows the same commit as the latest on main in GitHub. It's `d20648a` (#208) unless something has merged since.
- `git status` says "nothing to commit, working tree clean".

Stay on `main` for steps 3 to 5. If you switch branches for anything else, come back to `main` before running another `terraform` command.

---

## 3. Cloud Run: API, OTP and SAYT UI (Terraform, targeted)

```sh
cd survey-assist-sandbox
terraform init

terraform plan \
  -target='module.survey-assist-api.google_cloud_run_v2_service.api-cloud-run-service' \
  -target='module.firestore-otp.google_cloud_run_v2_service.firestore-otp-api' \
  -target='module.sayt-ui.google_cloud_run_v2_service.ui-cloud-run-service'
```

**The plan should say 0 to add, 3 to change, 0 to destroy:**
- API: min instances 10 to 5, max concurrency 3 to 5
- OTP: min and max instances 5 to 1
- SAYT UI: min and max instances 2 to 1

**Stop and check before applying** if the plan shows anything else, such as environment variables, the API gateway or a destroy. Something may have been changed by hand since, so ask in the channel first.

If the plan looks right:

```sh
terraform apply \
  -target='module.survey-assist-api.google_cloud_run_v2_service.api-cloud-run-service' \
  -target='module.firestore-otp.google_cloud_run_v2_service.firestore-otp-api' \
  -target='module.sayt-ui.google_cloud_run_v2_service.ui-cloud-run-service'
```

Run the same `terraform plan` again. It should say "No changes".

You don't need to apply #213 separately. It sets the SAYT UI to 1 as well, so once it's merged, sandbox will already match.

---

## 4. Vector store HPA back to 1 to 2

```sh
kubectl get hpa sayt-vector-store-hpa -n vector-store
```

- **If MINPODS is 1 and MAXPODS is 2:** it's already back (Rupert's chart deploy may have reset it). Skip to step 5.
- **If it shows 2 and 2:** set it back to the chart's values:

```sh
kubectl patch hpa sayt-vector-store-hpa -n vector-store --type merge -p '{"spec":{"minReplicas":1,"maxReplicas":2}}'
kubectl get hpa sayt-vector-store-hpa -n vector-store
```

This matches the chart exactly, so the next Helm deploy won't hit an apply conflict.

**Watch it scale down.** The HPA waits 5 minutes, then removes the second pod. The extra node goes about 10 minutes after that.

```sh
kubectl get pods -n vector-store -w
```

Press Ctrl+C once only one `sayt-vector-store` pod is left.

**Optional: confirm nothing differs from the chart.** This is read-only and shows the diff without deploying. Still on `main`:

```sh
cd ..   # back to the repo root
bash ./helm/01-check-diff.sh ons-cicd-surveyassist infra-test-config
```

The HPA section should show no difference.

---

## 5. Themes (the held plan)

Still on `main`, in the `survey-assist-sandbox` folder. This is the change that was held during load testing: the Themes Flask secret key moving to Terraform (sandbox changelog 0.24.0). Themes users get logged out once.

```sh
cd survey-assist-sandbox
terraform plan -target='module.themes' -target='module.themes-ui-flask-secret-key' -target='module.themes-ui'
```

The plan should only show Themes resources: the secret key, its secret, and the Themes UI picking it up. If it shows anything outside Themes, stop and ask Rupert. If it looks right:

```sh
terraform apply -target='module.themes' -target='module.themes-ui-flask-secret-key' -target='module.themes-ui'
```

---

## 6. Check (read-only)

Run the same commands as step 1, without the `tee`. Expect:

| Check | Expected |
|---|---|
| HPA min / max | 1 / 2, one `sayt-vector-store` pod Running |
| sayt-ui | `1  1  40  6000m  4Gi` |
| survey-assist-api | `5  10  5  1000m  2Gi` |
| firestore-otp-api | `1  1  3  2000m  512Mi` |
| Scale-down window, keep-alive, pull policy, grace, preStop, draining, chart | Unchanged from the snapshot |

Then open the sayt-ui URL and do one search, to make sure it still works.

---

## 7. Afterwards

- [ ] Post in the dev channel: "Sandbox is back to normal sizes."
- [ ] Tick section 5 of `tickets/preprod-changes-tracker.md`
- [ ] Keep `~/sandbox-before-revert-*.txt` for the preprod comparison (SA-1279)
- [ ] Later, when #207 is merged, a full sandbox plan from main should show no gateway change
