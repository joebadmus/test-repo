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



=====

Don't paste the earlier comment, because it's no longer right. Your output looks healthy, but the bulletins page shows two High security issues that our version doesn't fix. That makes the ticket worth raising with Dan today, before the exclusion goes on.

**What your output shows**
- **Version:** the control plane and nodes are both on 1.36.6-gke.1146000, in the Regular channel.
- **Support:** standard support ends on 9 August 2027, so we're fine there.
- **Pending upgrades:** none. Both target versions are empty, and "paused" only means GKE is waiting for the 02:00 maintenance window.
- **Recent upgrades:** GKE upgraded the control plane on 6 and 12 December and the nodes on 14 and 16 December. The node upgrades restart pods, which is exactly what the exclusion will stop.

**What the bulletins show**
- **Critical, GCP-2026-094:** already fixed. Our version is on the patched list.
- **High, GCP-2026-095 (control plane):** fixed in 1.36.7-gke.1045000 and later, which is newer than ours. The exclusion still allows control plane patches, and on our regional cluster those don't restart the pods. So GKE should apply this one on its own, even during the test.
- **High, GCP-2026-088 (node kernel crash from crafted network traffic):** fixed in 1.36.6-gke.1189000 and later. This needs a node upgrade, which the exclusion will block until 1 February, and which restarts the pods.
- **High, GCP-2026-097:** this isn't fixed by a version. It needs `container.clusters.update` permissions, which only our team has. There's an optional check we could turn on later.

So the real decision is whether to upgrade the nodes before the exclusion starts, ideally today with Dan's apply and before the load test, or to accept the risk until February. The risk is lower because the nodes are private, but it's a High bulletin, so it should be Dan's call. Upgrading would restart the two vector store pods one at a time.

To see which patched versions are available in our channel, run this on the Jamf machine. It's read-only:

```
gcloud container get-server-config --region=europe-west2 --project=ons-survey-assist-preprod --flatten=channels --filter="channels.channel=REGULAR" --format="yaml(channels.defaultVersion,channels.validVersions)"
```

Written for: Dan, on Teams.

> Hi Dan, I've checked preprod GKE for the maintenance ticket. Two High security bulletins need a newer version than ours. The control plane one should patch itself, but the node one (GCP-2026-088) needs a node upgrade, which the exclusion will block until February. Do you want to upgrade the nodes today, before the apply and the load test, or accept the risk until after the public test?

Written for: the team, as a comment on the Jira ticket. Keep the ticket open until Dan decides.

> Checked preprod GKE on 17 December. It's on 1.36.6-gke.1146000 in the Regular channel, with standard support until 9 August 2027 and no upgrade waiting. The Critical bulletin GCP-2026-094 is already fixed in this version. Two High bulletins need newer versions: GCP-2026-095 (control plane, should be patched by GKE automatically) and GCP-2026-088 (nodes, blocked by the SA-1072 exclusion until 1 February). Asked Dan whether to upgrade the nodes before the exclusion starts.

====
That's useful. The node fix is available now, but the control plane fix isn't in our channel yet.

- **Node issue (GCP-2026-088):** fixed in 1.36.6-gke.1189000 and later. 1.36.6-gke.1258000 is available in Regular. It's a patch on the same minor version, so it's a small upgrade.
- **Control plane issue (GCP-2026-095):** needs 1.36.7-gke.1045000 or later, which isn't in Regular yet. Nobody can do anything about it today. GKE should apply it once it's released, and the exclusion allows that.

There's a timing catch for the node fix. On Autopilot, the nodes follow the control plane in the 02:00 maintenance window, but the exclusion blocks node upgrades from midnight tonight once Dan applies it. So if Dan wants this patch, he'd need to upgrade the control plane today and push the exclusion's start back a day or two so the nodes can follow. Either way it restarts the two vector store pods, one at a time, before the load test rather than during it.

This is Dan's call, and the upgrade is a change to preprod, so it shouldn't come from you on the Jamf machine.

Written for: Dan, on Teams.

> Hi Dan, I've checked preprod GKE. A node security fix (GCP-2026-088, High) is available as 1.36.6-gke.1258000, but the exclusion would block it until February. Do you want to upgrade before the exclusion starts, which might mean moving its start back a day or two, or leave it until after the public test?

Written for: the team, as a comment on the Jira ticket.

> Checked preprod GKE on 17 December. It's on 1.36.6-gke.1146000 in the Regular channel, with standard support until 9 August 2027. GCP-2026-094 (Critical) is already fixed. GCP-2026-088 (High, nodes) is fixed in 1.36.6-gke.1258000, which is available, but the SA-1072 exclusion would block it until 1 February. Asked Dan whether to upgrade first. GCP-2026-095 (High, control plane) needs 1.36.7, not yet in Regular. GKE should apply it once it's released, as the exclusion allows control plane patches.
