Same steps as last time, with two differences. The chart needs building and pushing this time, because 0.2.1 isn't in Artifact Registry yet. And the registry login has probably expired, since tokens last about an hour. Do it outside any test run.

**1. Get the latest branch** (Jamf, VPN on, in `survey-assist-terraform`):
```sh
git checkout feat/sa-1334-vector-store-scale-down && git pull
git log -1 --oneline        # expect bd61f62
gcloud config set project survey-assist-sandbox
gcloud auth print-access-token | helm registry login -u oauth2accesstoken --password-stdin europe-west2-docker.pkg.dev
```

**2. Check whether the image will change.** With `Always`, the new pods pull whatever `latest` is now. If someone has pushed a new image since the 3rd, you'd get it too. Compare the two digests:
```sh
gcloud artifacts docker tags list europe-west2-docker.pkg.dev/survey-assist-sandbox/sayt-vector-store/sayt-vector-store --filter=tag:latest --format='value(DIGEST)'
kubectl get pods -n vector-store -o jsonpath='{.items[0].status.containerStatuses[0].imageID}'; echo
```
If both end in the same `sha256:...`, nothing changes. If they differ, a newer image will go in with the deploy, so decide whether that's fine first.

**3. Check the diff:**
```sh
bash ./helm/01-check-diff.sh ons-cicd-surveyassist infra-test-config
```
Expect `imagePullPolicy` changing from `IfNotPresent` to `Always`, the chart version labels going to 0.2.1, and the HPA min going from 2 to 1 because of your pin. Anything else, send it to me.

**4. Deploy.** Leave out the version this time, so it builds and pushes 0.2.1. Use the `--force-conflicts` copy again, because your pin still owns the HPA setting:
```sh
sed 's/--create-namespace/--create-namespace --force-conflicts/' helm/02-deploy.sh > /tmp/02-deploy-force.sh
bash /tmp/02-deploy-force.sh ons-cicd-surveyassist infra-test-config
```
Type only `yes` at the prompt.

**5. Re-pin and wait.** The pod settings changed, so the pods will be replaced, and that takes a few minutes:
```sh
kubectl patch hpa sayt-vector-store-hpa -n vector-store --type merge -p '{"spec":{"minReplicas":2,"maxReplicas":2}}'
kubectl get pods -n vector-store -w
```
Wait until both pods are `1/1 Running`, then Ctrl+C.

**6. Check:**
```sh
kubectl get deploy -n vector-store -o jsonpath='{.items[0].spec.template.spec.containers[0].imagePullPolicy}'; echo
kubectl get deploy -n vector-store -o jsonpath='{.items[0].spec.template.spec.containers[0].args}'; echo
kubectl get hpa -n vector-store
```
Expect `Always`, `--timeout-keep-alive` with `620` still in the args, and the HPA at 2/2.

Once that's done, PR #206 can come out of draft.
