```
gcloud run services describe sayt-ui --region=europe-west2 --project=survey-assist-sandbox --format='value(spec.template.metadata.annotations."autoscaling.knative.dev/minScale", spec.template.metadata.annotations."autoscaling.knative.dev/maxScale", status.latestReadyRevisionName)'
gcloud run revisions list --service=sayt-ui --region=europe-west2 --project=survey-assist-sandbox --limit=5 --format='table(metadata.name, metadata.creationTimestamp, metadata.annotations."serving.knative.dev/creator")'
```
