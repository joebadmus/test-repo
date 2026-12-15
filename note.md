
**1. Record the journey**
1. Open an Incognito window in Chrome on the Jamf laptop, with the VPN on.
2. Press `Cmd + Option + I` and open the **Network** tab.
3. Tick **Preserve log**, and leave **Disable cache** unticked.
4. Go to `https://sayt.sandbox.survey-assist.gcp.onsdigital.uk` and log in with the code.
5. Do the whole survey at a normal pace. On the business activity question, type as you normally would, then delete it and try two or three other searches.
6. Click the download arrow in the Network tab (**Export HAR**) and save it as `sayt.har` in Downloads.

**2. Count the requests**

Paste this into Terminal on the same laptop. It only reads the file.

```bash
python3 - ~/Downloads/sayt.har <<'E'
import json, sys
from datetime import datetime
es = json.load(open(sys.argv[1]))["log"]["entries"]
es = [e for e in es if ".survey-assist.gcp.onsdigital.uk/" in e["request"]["url"] and not e.get("_fromCache")]
t = sorted(datetime.fromisoformat(e["startedDateTime"].replace("Z", "+00:00")).timestamp() for e in es)
print("Total requests:", len(t))
print("Searches:", sum("business-activity-suggestions" in e["request"]["url"] for e in es))
print("Most in any 60 seconds:", max(sum(s <= x < s + 60 for x in t) for s in t))
E
```

**"Most in any 60 seconds"** is the number Dan asked for. It covers both survey and SAYT addresses, because the limit counts them together. I tested the script on a made-up file, not a real recording.

**3. Try a worst case**

If you have a second code, do it again but type slowly, with a short pause after each letter. The page searches after a 0.3 second pause, so slow typing sends more requests than fast typing. Save that one as `sayt-slow.har` and change the filename in the first line.

Don't share the HAR files, as they contain your answers and possibly login details. Delete them when you're done.

Send me the three numbers from each run, and I'll help you work out a limit that also allows for people sharing an IP.



====
Yes, it's in a GCP bucket. For this test you may not need a code at all, though: sandbox also accepts email and password.

**Easiest: email and password**

If you have a sandbox account for the SAYT page, log in at `https://sayt.sandbox.survey-assist.gcp.onsdigital.uk/login`. The survey itself is the same, so the numbers are still good.

**Otherwise: get a code from the bucket**

In the Google Cloud console, open project `survey-assist-sandbox`, go to **Cloud Storage**, then bucket `survey-assist-sandbox-cloud-run-services`, then folder `firestore-otp-cli`. Open the newest file.

Or run this on the Jamf laptop to list the files, newest last:

```bash
gcloud storage ls -l "gs://survey-assist-sandbox-cloud-run-services/firestore-otp-cli/**" | grep gs:// | sort -k2
```

Then show the last few rows of the newest one:

```bash
gcloud storage cat "gs://PASTE_THE_FILE_PATH_HERE" | tail -5
```

Each row has an ID and either a passcode or a full login link. Enter the ID and passcode at `/access` on the same site, or just open the link.

- **Pick a row near the bottom.** Geoff's load tests probably used codes from the top, and a code stops working once its survey is completed.
- **If none of them work,** the codes have probably expired or been replaced. Ask Geoff for a spare, as he made the load test ones.
- **Don't generate a new batch yourself.** That means wiping the existing codes first, which could lock other people out.

I found the bucket and folder in our Terraform, but I can't see what's in there from here.
