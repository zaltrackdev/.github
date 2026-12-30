<p align="center">
  <a href="https://www.zaltrack.dev?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=org-profile"><img src="https://raw.githubusercontent.com/zaltrackdev/.github/main/profile/banner.png" alt="ZalTrack – Zalando Price Tracker API prices, history and alerts" width="100%"></a>
</p>

<p align="center">

[![Website](https://img.shields.io/badge/Website-zaltrack.dev-111827)](https://www.zaltrack.dev?utm_source=github&utm_medium=referral&utm_campaign=org-profile) [![Get API key](https://img.shields.io/badge/Get%20an%20API%20key-111827)](https://www.zaltrack.dev/signup?utm_source=github&utm_medium=referral&utm_campaign=org-profile) [![API docs](https://img.shields.io/badge/Docs-API%20reference-0EA5E9)](https://www.zaltrack.dev/docs?utm_source=github&utm_medium=referral&utm_campaign=org-profile)

</p>

**ZalTrack** tracks **Zalando prices and products**: add a Zalando link or an article reference to your watchlist, ZalTrack checks it on schedule, keeps every check as price history and emails you when the price drops, reaches your target or the product is back in stock. Everything in the app is available through a REST API, an MCP server and a Chrome extension.

### Why ZalTrack?

- **A watchlist that runs on its own** — each product is checked on schedule, from every 5 minutes to every 24 hours depending on the plan.
- **Price history for any article** — read every price ZalTrack has seen, free and without tracking the product.
- **Alerts by email** — price drops, target prices and products back in stock.
- **Pay for what you check** — each price check costs 1 credit (about 30 credits a month for a product checked daily) and failed checks are refunded. Free for 50 products.
- **Use it your way** — the same API key works with the REST API, the MCP server and the Chrome extension.
- **Copy-paste examples** — Python and TypeScript in each README, 7 more languages in `examples/`.

```bash
curl -G https://www.zaltrack.dev/api/v1/history \
  -H "Authorization: Bearer $ZALTRACK_API_KEY" \
  --data-urlencode "article_id=NI112N022-A11" \
  --data-urlencode "marketplace=de"
```

### Official SDKs

Use ZalTrack from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@zaltrack/sdk`](https://www.npmjs.com/package/@zaltrack/sdk) | `npm install @zaltrack/sdk` |
| Python | [`zaltrack`](https://pypi.org/project/zaltrack/) | `pip install zaltrack` |
| Go | [`zaltrack-go`](https://pkg.go.dev/github.com/zaltrackdev/zaltrack-go) | `go get github.com/zaltrackdev/zaltrack-go` |
| .NET | [`ZalTrack`](https://www.nuget.org/packages/ZalTrack) | `dotnet add package ZalTrack` |
| Ruby | [`zaltrack`](https://rubygems.org/gems/zaltrack) | `gem install zaltrack` |
| PHP | [`zaltrack/sdk`](https://packagist.org/packages/zaltrack/sdk) | `composer require zaltrack/sdk` |
| Java | [`zaltrack-java`](https://github.com/zaltrackdev/zaltrack-java) | build from source, see its README |
| CLI | [`@zaltrack/cli`](https://www.npmjs.com/package/@zaltrack/cli) | `npm install -g @zaltrack/cli` |
| MCP server | [`@zaltrack/mcp`](https://www.npmjs.com/package/@zaltrack/mcp) | `npx -y @zaltrack/mcp` |

### Repositories

- [**Zalando Price Alerts API**](https://github.com/zaltrackdev/zalando-price-alerts-api) — Get an email when a Zalando price drops or reaches your target
- [**Zalando Price History API**](https://github.com/zaltrackdev/zalando-price-history-api) — Every price ZalTrack read for a Zalando article, with lowest, highest and average
- [**Zalando Price Tracker API**](https://github.com/zaltrackdev/zalando-price-tracker-api) — A watchlist of Zalando products, checked on schedule
- [**Zalando Search API**](https://github.com/zaltrackdev/zalando-search-api) — Find the article reference of any Zalando product by keyword

### Tools

[MCP server](https://www.zaltrack.dev/api/mcp) · [Claude plugin](https://github.com/zaltrackdev/zaltrack-plugin) · [API docs](https://www.zaltrack.dev/docs?utm_source=github&utm_medium=referral&utm_campaign=org-profile) · [OpenAPI](https://www.zaltrack.dev/openapi.json)

---

📚 [API reference](https://www.zaltrack.dev/docs?utm_source=github&utm_medium=referral&utm_campaign=org-profile) · 🔑 [Get your API key](https://www.zaltrack.dev/signup?utm_source=github&utm_medium=referral&utm_campaign=org-profile) · 🌐 [www.zaltrack.dev](https://www.zaltrack.dev?utm_source=github&utm_medium=referral&utm_campaign=org-profile)
