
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
