It's a final health check on the preprod GKE cluster before the public test. The question is whether Google has any important upgrade or security patch waiting. If it does, we'd apply it now, before the exclusion blocks upgrades. If not, we confirm the cluster is fine to run through the test as it is.

In the 16 December refinement, it was put in the sprint to be done at the start of January, before the go/no-go on 6 January.

**Should you take it?** Yes. It goes with SA-1072, which you've just done. I'd do a quick check today, before the exclusion takes effect on Dan's apply, and a final one around 5 January.

**How to check**
Run these on the Jamf machine. They're all read-only.

1. Current versions, channel and maintenance settings:
```
gcloud container clusters describe ons-survey-assist-preprod-cluster --region=europe-west2 --project=ons-survey-assist-preprod --format="yaml(currentMasterVersion,currentNodeVersion,releaseChannel,maintenancePolicy)"
```
2. What GKE plans to upgrade to, and when support ends:
```
gcloud container clusters get-upgrade-info ons-survey-assist-preprod-cluster --region=europe-west2 --project=ons-survey-assist-preprod
```
3. Any recent or running upgrades:
```
gcloud container operations list --region=europe-west2 --project=ons-survey-assist-preprod --filter="operationType~UPGRADE" --sort-by=~startTime --limit=5
```
4. The GKE security bulletins page (cloud.google.com/kubernetes-engine/security-bulletins). Look for anything rated High or Critical that mentions 1.36 or Autopilot.

The cluster is fine if it's on a supported 1.36 patch with no upgrade waiting and nothing High or Critical outstanding. If something is outstanding, raise it with Dan before the apply.

**Reporting it on the ticket**
Add a comment with what you found, then move it to Done if nothing is needed.

> Checked the preprod GKE cluster on 17 December. It's on 1.36.6 in the Regular channel, supported until about mid-2027, with no upgrade waiting and no High or Critical security bulletins for this version. The maintenance exclusion (SA-1072) blocks minor and node upgrades from 18 December to 1 February, so nothing needed before the public test. I'll recheck on 5 January.

If you recheck on 5 January, close it then, so it's fresh for the go/no-go.

On 9 December, Rupert also mentioned that Google was forcing Redis maintenance. Redis isn't GKE, but it's worth a line on the ticket if you want to cover it.
