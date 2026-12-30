# MCP tools

Live tool names below come from APIWallet's public catalog and MCP discovery card, retrieved 30 December 2026:

- [https://apiwallet.dev/api/catalog](https://apiwallet.dev/api/catalog)
- [https://apiwallet.dev/.well-known/mcp.json](https://apiwallet.dev/.well-known/mcp.json)
- [https://apiwallet.dev/docs](https://apiwallet.dev/docs)

`tools/list` on `https://apiwallet.dev/mcp` requires a valid API key, so this repository documents the public catalog rather than a captured authenticated `tools/list` payload. After you connect a client, trust the tool list that client receives for your key.

Most tools take an `endpoint` field that selects a provider service. Current per-call prices are on [apiwallet.dev/docs](https://apiwallet.dev/docs) and [apiwallet.dev/apis](https://apiwallet.dev/apis).

## `brave_search`

Independent web, news, images, and videos search.

- REST: `POST https://apiwallet.dev/v1/search/brave`
- Endpoints: `web`, `news`, `images`, `videos`
- Arguments: `endpoint`, `q`, `count`, `country`, `freshness`

## `dataforseo_serp`

Live Google Organic SERP, Maps, News, Images, keyword volume, Labs, and OnPage via DataForSEO v3. Default organic SERP when `endpoint` is omitted.

- REST: `POST https://apiwallet.dev/v1/seo/dataforseo`
- Required: `keyword`
- Arguments: `endpoint`, `keyword`, `location_code`, `language_code`, `depth`, `device`, `tasks`
- Endpoints include `serp/google/organic/live/advanced`, `serp/google/maps/live/advanced`, `keywords_data/google_ads/search_volume/live`, `dataforseo_labs/google/ranked_keywords/live`, `on_page/instant_pages`, `appendix/user_data`

## `exa_search`

Neural web search, page contents, find-similar, and cited answers.

- REST: `POST https://apiwallet.dev/v1/search/exa`
- Endpoints: `search`, `contents`, `findSimilar`, `answer`
- Arguments: `endpoint`, `query`, `numResults`, `url`, `urls`, `type`, `contents`

## `serper_google`

Google SERP verticals plus webpage scrape.

- REST: `POST https://apiwallet.dev/v1/search/serper`
- Endpoints: `search`, `images`, `news`, `videos`, `places`, `maps`, `reviews`, `shopping`, `scholar`, `patents`, `autocomplete`, `webpage`
- Arguments: `endpoint`, `q`, `gl`, `hl`, `num`, `page`, `location`, `url`, `placeId`

## `tavily_search`

AI research search and URL extraction.

- REST: `POST https://apiwallet.dev/v1/search/tavily`
- Endpoints: `search`, `extract`
- Arguments: `endpoint`, `query`, `max_results`, `search_depth`, `urls`

## `firecrawl_scrape`

Scrape a URL to markdown, HTML, or JSON; map, search, and crawl a site.

- REST: `POST https://apiwallet.dev/v1/scraping/firecrawl`
- Endpoints: `scrape`, `map`, `search`, `crawl`, `crawl_status`
- Arguments: `endpoint`, `url`, `urls`, `query`, `formats`, `limit`, `prompt`, `id`

## `scrapingbee_scrape`

Headless Chrome rendering and rotating-proxy scrape.

- REST: `POST https://apiwallet.dev/v1/scraping/scrapingbee`
- Endpoints: `scrape`, `usage`
- Arguments: `endpoint`, `url`, `render_js`

## `hunter_email`

Domain email search, email finder, and verifier.

- REST: `POST https://apiwallet.dev/v1/email/hunter`
- Endpoints: `domain_search`, `email_finder`, `email_verifier`, `account`
- Arguments: `endpoint`, `domain`, `first_name`, `last_name`, `email`, `limit`

## `prospeo_enrich`

Person and company enrichment plus B2B search.

- REST: `POST https://apiwallet.dev/v1/email/prospeo`
- Endpoints: `enrich_person`, `enrich_company`, `search_person`, `search_company`, `account`
- Arguments: `endpoint`, `data`, `filters`, `page`

## `reoon_verify`

Quick verification, SMTP power verification, and bulk list cleaning.

- REST: `POST https://apiwallet.dev/v1/email/reoon`
- Endpoints: `verify_quick`, `verify_power`, `bulk_create`, `bulk_status`, `account_balance`
- Arguments: `endpoint`, `email`, `emails`, `name`, `task_id`

## `numverify_phone`

Phone number validation, carrier, and line type.

- REST: `POST https://apiwallet.dev/v1/phone/numverify`
- Endpoints: `validate`
- Arguments: `endpoint`, `number`, `country_code`

## `ipinfo_lookup`

IP geolocation, hostname, and ASN.

- REST: `POST https://apiwallet.dev/v1/geo/ipinfo`
- Endpoints: `lookup`
- Arguments: `endpoint`, `ip`

## `screenshotone_take`

Website screenshots with a hosted image URL.

- REST: `POST https://apiwallet.dev/v1/utilities/screenshotone`
- Endpoints: `take`
- Arguments: `endpoint`, `url`, `format`, `full_page`, `block_ads`

## `urlbox_render`

Website renders to PNG, JPEG, WebP, or PDF.

- REST: `POST https://apiwallet.dev/v1/utilities/urlbox`
- Endpoints: `render`
- Arguments: `endpoint`, `url`, `format`, `full_page`, `width`

## Example `tools/call`

```bash
curl -sS https://apiwallet.dev/mcp \
  -H "Authorization: Bearer oa_live_YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
      "name": "firecrawl_scrape",
      "arguments": {
        "endpoint": "scrape",
        "url": "https://example.com",
        "formats": ["markdown"]
      }
    }
  }'
```
