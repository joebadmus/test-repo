Yes, that's fine. It's the same deploy we planned, just earlier, and it adds a clean before-and-after to today's results. Do it between runs, and tell Geoff before you start.

**1. Get the branch** (Jamf, VPN on, from the `survey-assist-terraform` repo):
```sh
git fetch && git checkout feat/sa-1334-vector-store-scale-down && git pull
git log -1 --oneline        # expect 0d2954c (the keep-alive commit)
gcloud config set project survey-assist-sandbox
```
The deploy script uses your active gcloud project, so this step matters.

**2. Check the diff first:**
```sh
bash ./helm/01-check-diff.sh ons-cicd-surveyassist infra-test-config
```
Expect only these:
- **Deployment:** the `preStop` delay, `terminationGracePeriodSeconds: 45`, and `--timeout-keep-alive 620`.
- **Service:** the new `backend-config` annotation.
- **BackendConfig:** a new one, with 30-second draining.
- **HPA:** the scale-down window going to 300, and min replicas going from 2 back to 1. That's only because of your manual pin.

If it shows anything else, especially an image change, stop and send it to me. The chart uses the `latest` tag, so new pods could pull a newer image.

**3. Deploy:**
```sh
bash ./helm/02-deploy.sh ons-cicd-surveyassist infra-test-config
```
It shows the diff again, then asks for confirmation. Type `yes`. It also pushes chart 0.2.0 to Artifact Registry. If it fails because 0.2.0 already exists, send me the error.

**4. Pin back to 2 pods.** The deploy resets the autoscaler to 1 to 2:
```sh
kubectl patch hpa sayt-vector-store-hpa -n vector-store --type merge -p '{"spec":{"minReplicas":2,"maxReplicas":2}}'
kubectl get hpa,pods -n vector-store -w
```
Wait until both pods are `1/1 Running`, then Ctrl+C. New pods can take a few minutes because they need new nodes.

**5. Check the fix is live:**
```sh
kubectl get deploy -n vector-store -o jsonpath='{.items[0].spec.template.spec.containers[0].args}'; echo
kubectl get backendconfig -n vector-store
```
You should see `--timeout-keep-alive` and `620`, and one BackendConfig.

**6. Note the time and leave a few minutes before Geoff starts.** The pods are new, and the load balancer takes a little while to pick up the new draining setting. Run the preflight check, then go.

Paste me the diff from step 2 before you type `yes` if you want a second look.

==

```
gcloud auth print-access-token | helm registry login -u oauth2accesstoken --password-stdin https://europe-west2-docker.pkg.dev
```

====
It didn't deploy. Nothing changed in sandbox, so it's still in its earlier state.

**What happened:** at the "Type 'yes' to continue" prompt, the next commands got pasted in instead of `yes`. The script only accepts `yes`, so it printed "Deployment aborted". Your checks confirm it:
- The args have no `--timeout-keep-alive`.
- There's no BackendConfig.
- The autoscaler patch said "no change", so it's still pinned at 2.

**The good news:** chart 0.2.0 was pushed to Artifact Registry (the digest line at the top). So you can skip the build and deploy that version directly. That also avoids pushing the same version twice.

**Run it again, and type only `yes` at the prompt:**
```sh
bash ./helm/02-deploy.sh ons-cicd-surveyassist infra-test-config 0.2.0
```

**Then, one at a time:**
```sh
kubectl patch hpa sayt-vector-store-hpa -n vector-store --type merge -p '{"spec":{"minReplicas":2,"maxReplicas":2}}'
kubectl get pods -n vector-store -w
```
The watch only works on one resource type, which is why `hpa,pods -w` errored. Wait until both pods are `1/1 Running`, then Ctrl+C.

**Then check:**
```sh
kubectl get deploy -n vector-store -o jsonpath='{.items[0].spec.template.spec.containers[0].args}'; echo
kubectl get backendconfig -n vector-store
kubectl get hpa -n vector-store
```
You should see `--timeout-keep-alive` and `620` in the args, `sayt-vector-store-backend-config` listed, and the HPA at min 2, max 2.


====
That's the conflict I expected, so the `--force-conflicts` fix applies. There are two conflicts:
1. **Deployment `.spec.replicas`:** owned by `vpa-recommender`, the GKE autoscaling component that sets the pod count.
2. **Autoscaler `.spec.minReplicas`:** owned by `kubectl-patch`, which is your manual pin to 2.

Helm 4 won't overwrite settings another tool owns, so it stopped. Helm 3 would just have overwritten them.

**Run the deploy with `--force-conflicts`** (from the repo root):
```sh
sed 's/--create-namespace/--create-namespace --force-conflicts/' helm/02-deploy.sh > /tmp/02-deploy-force.sh
bash /tmp/02-deploy-force.sh ons-cicd-surveyassist infra-test-config 0.2.0
```
Type only `yes`. It's safe: Helm takes those two settings back, sets them to the chart values (1 pod, autoscaler 1 to 2), and you re-pin straight after.

**Then:**
```sh
kubectl patch hpa sayt-vector-store-hpa -n vector-store --type merge -p '{"spec":{"minReplicas":2,"maxReplicas":2}}'
kubectl get pods -n vector-store -w
```
Wait for both pods to be `1/1 Running`, then Ctrl+C, then run the three checks: keep-alive in the args, the BackendConfig exists, and the autoscaler is at 2/2.

The failed attempt may have partly applied, for example the BackendConfig might already exist. That's fine, because this run applies everything again. Helm also handles upgrading after a failed revision on its own.
