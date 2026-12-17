
**What's still open on our side**

| Item | Owner | When |
|---|---|---|
| Preprod apply (gateway changes, 2 pods, startup fix, UK only setting, rate limit, 14-day login, GKE exclusion) | Dan | Today |
| Helm deploy of the vector store after the apply | Dan, with me | After the apply |
| Before and after checks (SA-1279) | Me | After the Helm deploy |
| GKE node security patch: upgrade before the exclusion, or wait until after the test | Dan to decide | Today |
| Load test date, Locust access codes, WAF in preview or not, cost re-check | Geoff, Steph or Charlie, Dan, Matt | Before Christmas |
| Turn on UK only access in preprod and spot check it | Me | Early January |
| Check the login codes are generated with an expiry that covers the test | Me and Steve | Before 6/7 Jan |
| Load test runs and write-up | Me | Once the date is agreed |

**How to check the apply happened**

You can run these on Jamf. They only read, nothing changes.

1. The GKE exclusion (#221). You should see "public-test" from 18 Dec to 1 Feb:
```
gcloud container clusters describe ons-survey-assist-preprod-cluster --region europe-west2 --project ons-survey-assist-preprod --format="yaml(maintenancePolicy.window.maintenanceExclusions)"
```

2. The 14-day login (#219). After the apply, `TTL_POST_VERIFY_S` should be `1209600`. If it still says `1800`, the apply hasn't run:
```
gcloud run services describe firestore-otp-api --region europe-west2 --project ons-survey-assist-preprod --format=yaml | grep -A1 TTL_POST_VERIFY_S
```

If both show the new values, the apply has run, since everything went out together. After that, the only thing left to confirm is the Helm deploy, which you'll see when we do the SA-1279 checks.

For the meeting, you can say: all infra PRs are merged, the preprod apply is going in today, and the load test date is still to be agreed with Geoff. On the go/no-go page, the load testing and end-to-end testing items are the ones Rosanna said were missing.

Want me to draft a short message asking Dan when the preprod apply is going in today?


====
Checked preprod GKE (1.36.6-gke.1146000, Regular channel). The critical bulletin is already patched, and the control plane fix will apply automatically during the exclusion. A High node fix (GCP-2026-088) needs 1.36.6-gke.1258000, which the exclusion blocks until 1 Feb. To avoid changes before the public test, we'll leave the node patch until after the test and pick it up when the exclusion is removed.
