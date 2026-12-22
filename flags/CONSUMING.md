# Consuming the flags: a minimal example

A short, dependency-free example for tools that want to check a list of papers against the SaneCite checker and keep
the result in the open flag format (`schema/v0.json`). It uses only the public API documented on sanecite.com/checker.

```python
import json
import urllib.request

BASE = "https://sanecite.com"


def check_list(ids):
    """POST up to 300 DOIs or PMIDs (free tier: 20 requests/min) to /api/check-list."""
    req = urllib.request.Request(
        f"{BASE}/api/check-list",
        data=json.dumps({"ids": ids}).encode(),
        headers={"Content-Type": "application/json"},
    )
    with urllib.request.urlopen(req, timeout=60) as resp:
        return json.load(resp)


result = check_list(["10.0000/made-up-example"])
print(result.get("ok"), result.get("complete"), len(result.get("flagged", [])))
```

Notes for consumers:

- Check `ok` and `complete` before treating an empty `flagged` list as "nothing found"; `sources_unavailable` names any
  source that could not be reached.
- A flag is an AI reading pending human review, not a finding about the authors. Keep that wording when you re-publish
  flags, and keep `severity` at or below the machine-reviewed cap in `schema/v0.json`.
- Re-use of the data requires attribution under CC BY 4.0 (`../LICENSE-DATA`); the code is MIT.
- Check `GET /api/health` for the Retraction Watch snapshot date and record it next to your results.
