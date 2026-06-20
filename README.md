[Florida Bar Attorney Scraper](https://apify.com/fortuitous_pirate/florida-bar-attorney-scraper?fpr=data)

# Florida Bar - Attorney Directory Scraper

## Overview

Scrape attorney information from the Florida Bar directory including name, bar number, status, contact info, and practice areas. Attorney Directory Scraper. Supports keyword search, filters (City).

## Features

- Search by keywords to find specific results
- Filter results by category or type
- Export data in JSON, CSV, or Excel formats
- Extracts contact information
- Control output volume with configurable result limits
- Built-in proxy support for reliable data collection

## Use Cases

- **Track** - Track state and local government data and permits
- **Monitor** - Monitor regulatory filings and public records
- **Build** - Build databases for civic tech and transparency projects
- **Aggregate** - Aggregate local government data for community research

## Input Parameters

| Parameter | Type | Description | Default |
| --- | --- | --- | --- |
| `searchType` | string | Type of search to perform | `name` |
| `lastName` | string | Attorney's last name to search for |  |
| `firstName` | string | Attorney's first name to search for |  |
| `barNumber` | string | Florida Bar number to look up |  |
| `city` | string | City to search for attorneys in |  |
| `firmName` | string | Law firm name to search for |  |
| `practiceArea` | string | Practice area code (e.g., 'CR' for Criminal Law) |  |
| `eligibleOnly` | boolean | Only return attorneys eligible to practice law in Florida | false |
| `includeDeceased` | boolean | Include deceased attorneys in results | false |
| `maxItems` | integer | Maximum number of attorneys to scrape | `100` |
| `scrapeProfiles` | boolean | Scrape detailed profile pages for each attorney (slower but more data) | true |
| `proxyConfiguration` | object | Proxy configuration for bypassing rate limits | `{...}` |

## Output Example

Each result contains structured data like this:

```
{
  "title": "Sample Government - State/Local Result",
  "agency": "Department of Commerce",
  "date": "2025-01-15",
  "description": "Detailed description of the item...",
  "location": "San Francisco, CA",
  "documentUrl": "https://example.com/item/12345",
  "url": "https://example.com/item/12345"
}
```

## Pricing

This actor uses pay-per-result pricing:

- **$0.001** per result
- **$1.00** per 1,000 results

No monthly fees. You only pay for what you scrape. [Apify Free plan](https://apify.com/pricing) includes $5/month in platform credits.

## How to Run

### Apify Console

1. Go to the [Florida Bar - Attorney Directory Scraper](https://apify.com/fortuitous_pirate/florida-bar-attorney-scraper) actor page
2. Configure your input parameters
3. Click **Start** and wait for the results
4. Download data in JSON, CSV, or Excel format

### API

```
curl -X POST "https://api.apify.com/v2/acts/fortuitous_pirate~florida-bar-attorney-scraper/runs?token=YOUR_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 10}'
```

### Python SDK

```
from apify_client import ApifyClient

client = ApifyClient("YOUR_API_TOKEN")
run = client.actor("fortuitous_pirate/florida-bar-attorney-scraper").call(
    run_input={"maxItems": 10}
)

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Integration

Connect Florida Bar - Attorney Directory Scraper with your existing tools and workflows:

- **API access** - Programmatic access via [Apify API](https://docs.apify.com/api/v2)
- **Webhooks** - Get notified when scraping completes
- **Scheduling** - Set up recurring runs on any schedule
- **Zapier / Make** - Connect with 5,000+ apps via [Apify integrations](https://apify.com/integrations)
- **Python / Node.js SDKs** - Native client libraries for easy integration