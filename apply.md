P=survey-assist-sandbox

# Anything at the load balancer that wasn't a normal response, 10:08:30 to 10:10
gcloud logging read 'resource.type="http_load_balancer" AND timestamp>="2026-12-07T10:08:30Z" AND timestamp<="2026-12-07T10:10:00Z" AND (httpRequest.status>=400 OR jsonPayload.statusDetails!="response_sent_by_backend")' --project=$P --format='table(timestamp,httpRequest.remoteIp,httpRequest.requestUrl,httpRequest.status,jsonPayload.statusDetails)'

# Requests per second in that window, to see if traffic from Geoff dipped
gcloud logging read 'resource.type="http_load_balancer" AND timestamp>="2026-12-07T10:08:40Z" AND timestamp<="2026-12-07T10:09:10Z"' --project=$P --limit=2000 --format='value(timestamp)' | cut -c12-19 | sort | uniq -c

# The 09:58 vector store warning in the API
gcloud logging read 'resource.type="cloud_run_revision" AND resource.labels.service_name="survey-assist-api" AND timestamp>="2026-12-07T09:58:00Z" AND timestamp<="2026-12-07T09:59:30Z" AND severity>=WARNING' --project=$P --format='value(timestamp,severity,textPayload,jsonPayload.message)'
