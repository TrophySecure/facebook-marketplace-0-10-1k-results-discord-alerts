[Facebook Marketplace 0 10 1k Results Discord Alerts](https://apify.com/futurafree/facebook-marketplace-0-10-1k-results-discord-alerts?fpr=data)

# High-Efficiency Scraper: Pay for Raw Results

**Pricing: $0.10 per 1,000 results.**

Facebook delivers marketplace data in batches of **24 listings per page**. To keep our pricing transparent and sustainable, you are charged for the total number of raw results Facebook returns.

This means you pay for the "scraped" data before your custom filters, like radius, keyword matches, or deduplication kick in. You pay for exactly what the scraper sees, ensuring you get the most comprehensive market coverage for a fraction of the cost of other tools.

---

## Important: Set Memory to 128 MB for Best Performance & Lowest Cost

**Before running this actor, set the "Memory" option in the Run tab to the lowest value (128 MB).**

This ensures the actor runs efficiently and you pay the lowest possible price.

You can find this setting by scrolling all the way down and clicking before starting or scheduling a run.

---

## Facebook Marketplace Scraper

Easily discover and collect the latest Facebook Marketplace listings that match your needs — delivered straight to you, with powerful filtering and instant notifications!

---

## Features

- **Multi-Keyword Search:** Find multiple products or categories at once.
- **Price Filtering:** Set your own minimum and maximum prices for each search.
- **Location Targeting:** Get results tailored to your exact latitude and longitude.
- **Keyword Filtering:** Only get listings that match your chosen keywords.
- **Duplicate Prevention:** Never see the same listing twice — only fresh results!
- **Discord Alerts:** Get instant notifications for new listings via your Discord webhook.
- **Proxy Support:** Use Apify Proxy or your own custom proxy for reliable access.

---

## Pro Tip: Maximize Your Coverage

**Want to catch every listing and ensure nothing slips past?** Set up multiple search terms for the same item with different timeframes:

- **Search Term 1:** "iPhone" - last 24 hours
- **Search Term 2:** "iPhone" - last 3 days
- **Search Term 3:** "iPhone" - last 7 days

This staggered approach creates overlapping coverage windows, dramatically reducing the chance of missing listings that might appear between your regular searches. The more coverage windows you create, the tighter your net becomes!

---

## Input Options

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `searchTerms` | array | Yes | List of keywords to search for (e.g., `["iPhone", "PS5"]`) |
| `minPrices` | array | Yes | Minimum price for each search term - must match order (e.g., `["50", "100"]`) |
| `maxPrices` | array | Yes | Maximum price for each search term - must match order (e.g., `["2000", "1000"]`) |
| `daysListed` | array | Yes | Days since listed for each search term - must match order (e.g., `["1", "7"]`) |
| `latitude` | string | Yes | Latitude for your search location (e.g., `"42.314938"`) |
| `longitude` | string | Yes | Longitude for your search location (e.g., `"-83.0368"`) |
| `proxyConfiguration` | object | Yes | Use Apify Proxy or provide your own proxy URLs |
| `filterKeywords` | array | No | (Optional) Only save/send listings containing these keywords |
| `discordWebhook` | string | No | (Optional) Discord webhook URL for instant notifications |
| `listingsPerSearch` | integer | No | (Optional) Max listings per search term (default: 5) |
| `useDeduplication` | boolean | No | (Optional) Enable/disable duplicate filtering (default: true) |

---

## Output Example

Each result includes:

```
{
  "link": "https://www.facebook.com/marketplace/item/123456789/",
  "title": "iPhone 13 Pro Max",
  "price": "$800",
  "location": "Toronto, ON",
  "image_url": "https://...",
  "id": "123456789",
  "sources": [
    {
      "search_term": "iPhone",
      "timeframe": "1 days"
    }
  ]
}
```

---

## Real-Time Alerts

Want to be the first to know about new listings?

**Use Apify's built-in scheduling system** to run this actor automatically every 1 minute, 2 minutes, or any interval you choose.

Get real-time alerts and never miss a deal!

---

## Get Started

1. **Set your search terms, prices, and location.**
2. **Add filter keywords** (optional) to only see listings that matter to you.
3. **Add your Discord webhook** (optional) for instant notifications.
4. **Choose your proxy settings** (Apify Proxy recommended).
5. **Schedule the actor** for continuous, real-time results!

---

**Stay ahead of the crowd and let the Facebook Marketplace Scraper do the searching for you!**

---

## Data Collection & Privacy

This actor collects only **publicly available** Facebook Marketplace listing data. All information gathered comes from marketplace listings that are visible to **any user** browsing Facebook Marketplace.

No private or personally identifiable Facebook user data is collected. The data extracted is limited to:

- Item titles
- Listed prices and general locations
- Publicly visible listing images
- Marketplace listing URLs

This tool **does not** access private user profiles, messages, or any non-public information.

Legal and ethical use is your responsibility. While this actor is designed to respect privacy and only process public data, you are responsible for ensuring your use complies with all relevant laws, regulations (such as GDPR, PIPEDA, or CCPA), and the terms of service of the websites you access.

If you are unsure about your obligations or the legality of your use case, please consult a qualified legal professional.