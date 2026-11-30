# Zillow Scraper

Find Zillow property listings for sale, for rent, or recently sold. These examples call the hosted [Apify Actor](https://apify.com/deepmine/zillow-scraper) and return its default dataset as JSON.

## Quick start

Set `APIFY_TOKEN` in your shell from your [Apify integrations settings](https://console.apify.com/settings/integrations). Run one command from the repository root. Each starts a separate, billable run.

| Client | Command |
| --- | --- |
| [Python 3.10+](examples/python/run.py) | `python3 examples/python/run.py` |
| [Node.js 20+](examples/node/run.mjs) | `node examples/node/run.mjs` |
| [curl 7.55+ and Bash](examples/curl/run.sh) | `bash examples/curl/run.sh` |

Append `--dry-run` to preview the input without a token or network request. To use your own input, pass its JSON file path as an argument. For runs that take longer than five minutes, use the [asynchronous runs API](https://docs.apify.com/api/v2/act-runs-post) and fetch the finished run’s dataset.

<details>
<summary>Call the API directly</summary>

Run from the repository root with `APIFY_TOKEN` set. Each snippet uses the same example input.

**Python**

```python
import json
import os
from pathlib import Path
from urllib.request import Request, urlopen

request = Request("https://api.apify.com/v2/acts/deepmine~zillow-scraper/run-sync-get-dataset-items",
                  data=Path("examples/input.json").read_bytes(),
                  headers={"Content-Type": "application/json"})
request.add_unredirected_header("Authorization", f"Bearer {os.environ['APIFY_TOKEN']}")
with urlopen(request, timeout=310) as response:
    print(json.load(response))
```

**JavaScript (Node.js)**

```javascript
import { readFile } from 'node:fs/promises';

const response = await fetch('https://api.apify.com/v2/acts/deepmine~zillow-scraper/run-sync-get-dataset-items', {
  method: 'POST',
  headers: { Authorization: `Bearer ${process.env.APIFY_TOKEN}`, 'Content-Type': 'application/json' },
  body: await readFile('examples/input.json'),
  redirect: 'error',
});
if (!response.ok) throw new Error(`Apify returned HTTP ${response.status}`);
console.log(await response.json());
```

Save the JavaScript as an `.mjs` file and run it with Node.js.

**curl (Bash)**

```bash
curl --disable --silent --show-error --fail --max-time 310 \
  --header 'Content-Type: application/json' --header @- \
  --data-binary @examples/input.json \
  'https://api.apify.com/v2/acts/deepmine~zillow-scraper/run-sync-get-dataset-items' <<< "Authorization: Bearer ${APIFY_TOKEN:?Set APIFY_TOKEN}"
```

</details>

## Example input

Find up to five for-sale listings in Seattle. The example skips the property details add-on. See the [input form](https://apify.com/deepmine/zillow-scraper/input-schema) for more options.

```json
{
  "locations": [
    "Seattle, WA"
  ],
  "listingType": "forSale",
  "maxResults": 5,
  "includeDetails": false
}
```

## Output fields

Selected fields from the hosted dataset definition. Availability varies by record and input settings.

| Field | Meaning |
| --- | --- |
| `zpid` | Zillow property ID |
| `propertyUrl` | Listing URL |
| `address` | Listed property address |
| `priceUsd` | Numeric price in USD when available |
| `beds` | Bedroom count |
| `baths` | Bathroom count |
| `status` | Listing status |

## Pricing

USD per 1,000 events, checked on 2026-11-30 (UTC). Your Apify plan determines the tier. Check [current pricing](https://apify.com/deepmine/zillow-scraper/pricing) before running at scale.

| Event | FREE | BRONZE | SILVER | GOLD | PLATINUM | DIAMOND | When charged |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| Property | $0.89 | $0.89 | $0.88 | $0.18 | $0.18 | $0.18 | One property delivered to the dataset (from a search, or with details). If a completed run confirms nothing matched any input, one no-results row is charged at the same rate instead. |
| Property details | $1.50 | $1.50 | $1.50 | $1.50 | $1.50 | $1.50 | Add-on for a property delivered with its details (price and tax history, schools, Zestimate, HOA, description, photos), charged on top of the property. |

## MCP

Merge the `mcpServers` entry from [this config](mcp/config.json) into your Claude Desktop or Cursor configuration. Replace `YOUR_APIFY_TOKEN` in your local copy. The [Apify MCP server](https://docs.apify.com/mcp) runs via `npx` and requires Node.js 22 or later.

```json
{
  "mcpServers": {
    "zillow-scraper": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server@0.23.0",
        "--tools",
        "deepmine/zillow-scraper",
        "--no-telemetry-enabled"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

Example prompt: Find five Seattle properties for sale without the details add-on. Return URLs, prices, and bedroom counts.

## n8n

Import [workflow.json](n8n/workflow.json). In **Run Actor**, select a Header Auth credential with header name `Authorization` and value `Bearer YOUR_APIFY_TOKEN`, using your own token. Start the manual trigger to fetch the example dataset.

The companion examples use the [MIT License](LICENSE).
