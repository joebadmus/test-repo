

```sh
P=survey-assist-sandbox
gcloud container clusters get-credentials survey-assist-sandbox-cluster --region=europe-west2 --project=$P --dns-endpoint

# 1. How long the model takes to load
kubectl get pods -n vector-store -l app=sayt-vector-store -o jsonpath='{range .items[*]}{.metadata.name}{"  started: "}{.status.containerStatuses[0].state.running.startedAt}{"  ready: "}{.status.conditions[?(@.type=="Ready")].lastTransitionTime}{"\n"}{end}'

# 2. Any probe failures in the last 14 days
gcloud logging read 'logName="projects/survey-assist-sandbox/logs/events" AND jsonPayload.reason="Unhealthy" AND jsonPayload.involvedObject.namespace="vector-store"' \
  --project=$P --freshness=14d --limit=50 --format='value(timestamp, jsonPayload.message)'

# 3. Memory in use now
kubectl top pod -n vector-store
```

