Yes. You can check almost all of it without changing anything. The safest way is to run `01-check-diff.sh` for preprod: it uses the same access as the deploy, except the write at the end.

**1. Install helm on the Jamf first**, if you're allowed to (`brew install helm`). That changes your machine but nothing in GCP. If Jamf blocks it, that settles it and Dan does it today.

**2. Check you can write to the cluster.** These only ask "am I allowed?" and don't change anything:

```
for r in deployments horizontalpodautoscalers ingresses services backendconfigs.cloud.google.com secrets; do echo -n "$r: "; kubectl auth can-i patch $r -n vector-store; done
```

Helm stores its release history in secrets, so you need `yes` on every line, including secrets.

**3. Check the apply put the 2 pods and startup values into the config:**

```
gcloud parametermanager parameters versions describe preprod --parameter=infra-test-config --location=global --project=ons-cicd-surveyassist --format=json | python3 -c "import sys,json,base64;print(base64.b64decode(json.load(sys.stdin)['payload']['data']).decode())" | grep -E "hpa|startup"
```

Expect min 2, max 2 and startup threshold 10. If they're missing, the Helm deploy won't change anything.

**4. Run the diff from the terraform repo root.** It only compares:

```
bash ./helm/01-check-diff.sh ons-cicd-surveyassist infra-test-config
```

If it runs, your read access is fine. The diff should mainly show the HPA min going to 2, plus the startup probe change and probably the #206 shutdown fixes, since preprod may still be on an older chart.

One permission catch: `02-deploy.sh` with no version builds the chart and pushes it to Artifact Registry in the preprod project, which needs write access there. If you pass an existing chart version as the third argument, you only need read access. Check `helm list -n vector-store` once helm is installed to see what version preprod is on.

**Is this the last set of checks?** Almost. Once the Helm deploy is done:
- Run SA-1279 checks 1 to 5 again: HPA 2 / 2 with 2 pods, scale-down 300, keep-alive 620, grace 45, preStop 20, draining 30, plus the startup threshold of 10.
- Do a quick smoke test: log in and do a search in preprod.

After that, preprod is ready for the load test. The only checks left are January ones: the UK only spot check and the login code expiry.


====

Wait until both pods show Running 1/1 with 0 restarts. The old pod gets replaced too, because the pod settings changed, so give it a minute or two. Then run the rest of the checks:

```
kubectl get hpa,pods -n vector-store
kubectl get hpa sayt-vector-store-hpa -n vector-store -o jsonpath='{.spec.behavior.scaleDown.stabilizationWindowSeconds}{"\n"}'
kubectl get deploy sayt-vector-store -n vector-store -o jsonpath='{.spec.template.spec.containers[0].args}{"\n"}{.spec.template.spec.containers[0].imagePullPolicy}{"\n"}{.spec.template.spec.terminationGracePeriodSeconds}{"\n"}{.spec.template.spec.containers[0].lifecycle.preStop}{"\n"}{.spec.template.spec.containers[0].startupProbe.failureThreshold}{"\n"}'
kubectl get backendconfig -n vector-store -o jsonpath='{range .items[*]}{.metadata.name}: {.spec.connectionDraining.drainingTimeoutSec}{"\n"}{end}'
helm list -n vector-store
```

You should see:
- 2 pods Running 1/1 with 0 restarts
- `300`
- args ending in `--timeout-keep-alive 620`, then `Always`, `45`, a 20-second sleep and `10`
- `sayt-vector-store-backend-config: 30`
- chart `0.2.2`, revision 2

Then do a quick search in preprod, and set gcloud back to sandbox. Send me the output and I'll tick the trackers and fill in SA-1279.
