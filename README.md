# Ad library API: competitors' ads from the Meta Ad Library, Google Ads Transparency Center, TikTok and LinkedIn

English | [简体中文](README.zh-CN.md)

This ad library API from DataXAPI searches the Meta Ad Library (Facebook and Instagram ads), the Google Ads Transparency Center, the TikTok Ads Library and Creative Center, and LinkedIn ads, and returns the ads and who runs them as JSON. There are 23 endpoints from $0.002 a call, and you need no advertiser account at any of them. Errors are not charged.

[Get a key](https://dataxapi.com/signin/?button=gh-ad-library-api) ($0.10 of free trial credit, up to 50 calls here, no card) · [All endpoints](https://dataxapi.com/apis/?ref=gh-ad-library-api) · [Prices](https://dataxapi.com/pricing/?ref=gh-ad-library-api) · [Connect your AI in one command](#let-your-ai-use-it-one-command)

## What you can do

| Task | Endpoint | Price | Guide |
|---|---|---|---|
| Search the Meta Ad Library by keyword | [`meta.ads.search`](https://dataxapi.com/apis/meta/ads/search/?ref=gh-ad-library-api) | $0.002 a call |  |
| Every ad a Facebook page runs | [`meta.advertisers.ads.list`](https://dataxapi.com/apis/meta/advertisers/ads/list/?ref=gh-ad-library-api) | $0.002 a call |  |
| Ads of a Google advertiser | [`google.advertisers.ads.list`](https://dataxapi.com/apis/google/advertisers/ads/list/?ref=gh-ad-library-api) | $0.002 a call |  |
| Google ads that lead to a website | [`google.domains.ads.list`](https://dataxapi.com/apis/google/domains/ads/list/?ref=gh-ad-library-api) | $0.002 a call |  |
| Search the TikTok Ads Library | [`tiktok.ads.search`](https://dataxapi.com/apis/tiktok/ads/search/?ref=gh-ad-library-api) | $0.002 a call |  |
| Top ads in TikTok Creative Center | [`tiktok.creative_center.ads.top.list`](https://dataxapi.com/apis/tiktok/creative_center/ads/top/list/?ref=gh-ad-library-api) | $0.07 a call |  |
| Search LinkedIn ads | [`linkedin.ads.search`](https://dataxapi.com/apis/linkedin/ads/search/?ref=gh-ad-library-api) | $0.002 a call |  |

## Let your AI use it: one command

Works for Claude Code, Codex, Cursor and WorkBuddy. [Sign up](https://dataxapi.com/signin/?button=gh-ad-library-api) (free trial, no card), install Node.js 20 or later, open the client once and quit it, then run:

```bash
npx -y dataxapi@latest connect
```

Check the code in your browser and approve. There is no key to copy. It backs up your config and adds only the DataXAPI entry; add `--undo` to remove it. Open the client again and ask:

> Which running shoe ads are live on Meta now? List the advertisers and the claims they make.

Looking up endpoints and prices is free, so you can have it quote first. For other clients, see [manual setup](#use-it-in-claude-cursor-or-chatgpt-mcp).

## Quick start

[Create a key](https://dataxapi.com/signin/?button=gh-ad-library-api), put it in `DATAXAPI_API_KEY`, then:

```bash
# Meta Ad Library search: $0.002 a call
curl -G "https://api.dataxapi.com/v1/meta/ads/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=running shoes'
```

The same call in Python:

```python
# pip install dataxapi
from dataxapi import DataXAPI

dx = DataXAPI()  # DATAXAPI_API_KEY
result = dx.meta.ads.search(query="running shoes")
for item in result["data"]["items"]:
    print(item)
print(result["meta"]["billing"]["amount"])
```

Or run the script in `examples/`: Python 3.9 or later and nothing else. It tells you the cost first and makes the calls only when you add `--yes`.

| Script | What it does | Command |
|---|---|---|
| [quickstart.py](examples/quickstart.py) | Takes a few pages and saves them as CSV | `cd examples && python3 quickstart.py 'running shoes' --english` |

## What you get

A real call of 2026-12-25, `meta.ads.search` with `query=running shoes`, `region=US`: 30 items for $0.002. Some of them:

| Content | Advertiser | Format | First shown |
|---|---|---|---|
| HOKA | HOKA | image | 2026-09-25 |
| Flat Mate | lululemon | image | 2026-11-27 |
| OOfoam™ by OOFOS® | OOFOS | video | 2026-10-14 |
| Nike Men's Air Max Torch 4 Running Shoes (Black/Silver) | Famous Footwear | image | 2026-08-03 |

Fields of each item: `id`, `url`, `format`, `title`, `text`, `landing_url`, `advertiser.id`, `advertiser.name`, `advertiser.url`, `advertiser.avatar_url`, `images`, `first_shown_at`, `last_shown_at`.

Every endpoint answers in one shape: a list in `data.items` or one object in `data.item`, the next page in `page.next_cursor`, what the call cost in `meta.billing.amount`. A field the platform does not give is `null` and named in `meta.unavailable`.

## All 23 endpoints

| Group | Endpoint | What you get | Price | ID |
|---|---|---|---|---|
| Ads | [TikTok Ads Library search](https://dataxapi.com/apis/tiktok/ads/search/?ref=gh-ad-library-api) | Search TikTok's public Ads Library (ads shown in Europe) by keyword or by the advertiser's name: advertiser, headline, videos and images, when each was first and last shown, and a bracket of people reached; newest first, 12 ads a page. This is the transparency record of ads, a different set from the Creative Center's Top Ads. | $0.002 a call | `tiktok.ads.search` |
| Ads | [Meta Ad Library search](https://dataxapi.com/apis/meta/ads/search/?ref=gh-ad-library-api) | Search the ads running now in the Meta Ad Library (Facebook, Instagram and Meta's other apps) by keyword: advertiser, text, headline, images and videos, landing page, first and last day shown; can be limited to a country and to image or video ads, sorted by impressions or newest first. 30 ads a page. | $0.002 a call | `meta.ads.search` |
| Ads | [LinkedIn Ad Library search](https://dataxapi.com/apis/linkedin/ads/search/?ref=gh-ad-library-api) | Search the ads of the LinkedIn Ad Library by keyword or by the company that advertises: advertiser, text, headline, images and videos, landing page, first and last day shown, bracket of impressions, the languages and locations targeted; can be limited to a country. | $0.002 a call | `linkedin.ads.search` |
| Ads | [Google ad detail](https://dataxapi.com/apis/google/ads/get/?ref=gh-ad-library-api) | Get one ad of the Google Ads Transparency Center by its ID or link: format, headline, description, landing page, images and videos, when it was first and last shown, the countries or regions it was shown in, and the range of total impressions where the center publishes it. | $0.002 a call | `google.ads.get` |
| Ads | [Google Ads Transparency Center video links](https://dataxapi.com/apis/google/ads/media/get/?ref=gh-ad-library-api) | Get a Google Ads Transparency Center ad's available YouTube IDs and watch links, or its still images and their text. Ask by the ad's ID or link, with view=full. Not every variation has a YouTube video: one the center plays itself comes with its video file's address where that address lasts, and with none where it is good only for the one who asked; one of words alone comes with its words only; length, headline, description and button text come where the variation has them. Some ads take about 15 seconds. | $0.003 a call | `google.ads.media.get` |
| Ads | [LinkedIn ad detail](https://dataxapi.com/apis/linkedin/ads/get/?ref=gh-ad-library-api) | Get one ad of the LinkedIn Ad Library by its ID or link: advertiser, text, headline, images and videos, landing page, first and last day shown, bracket of impressions, the languages and locations targeted. | $0.002 a call | `linkedin.ads.get` |
| Ads | [Meta ad detail](https://dataxapi.com/apis/meta/ads/get/?ref=gh-ad-library-api) | Get one ad of the Meta Ad Library by its library ID or link: advertiser, text, headline, images and videos, landing page, first and last day shown, the platforms it is delivered on, and whether it is still running. | $0.002 a call | `meta.ads.get` |
| Ads | [Meta Ad Library history search](https://dataxapi.com/apis/meta/ads/history/search/?ref=gh-ad-library-api) | Search running and stopped ads in the Meta Ad Library by keyword. Filter by campaign status, dates shown, country and creative type, or match an exact phrase. Up to 30 ads per page. | $0.002 a call | `meta.ads.history.search` |
| Ads | [Meta ad video transcript](https://dataxapi.com/apis/meta/ads/transcript/get/?ref=gh-ad-library-api) | Get what is said in the video of a Meta Ad Library ad by its library ID or link, as one text. | $0.002 a call | `meta.ads.transcript.get` |
| Ads | [TikTok Ads Library search by country](https://dataxapi.com/apis/tiktok/ads/region/search/?ref=gh-ad-library-api) | Search a country's TikTok Ads Library by keyword or advertiser name. Covers the EU, EEA, United Kingdom, Brazil and Turkey, returning ad headlines, advertiser names, dates shown and reach brackets. | $0.002 a call | `tiktok.ads.region.search` |
| Ads | [TikTok Ads Library ad detail](https://dataxapi.com/apis/tiktok/ads/get/?ref=gh-ad-library-api) | Get one ad of TikTok's public Ads Library by its ID or link: advertiser, headline, videos and images, landing page, when it was first and last shown, the countries it was shown in and the campaign's objective. | $0.002 a call | `tiktok.ads.get` |
| Advertisers | [Meta advertiser's ads](https://dataxapi.com/apis/meta/advertisers/ads/list/?ref=gh-ad-library-api) | Get the ads an advertiser (a Facebook page) is running now in the Meta Ad Library, by the page's ID: text, headline, images and videos, landing page, first and last day shown; can be limited to a country and to image or video ads, sorted by impressions or newest first. 30 ads a page. | $0.002 a call | `meta.advertisers.ads.list` |
| Advertisers | [Google advertiser's ads](https://dataxapi.com/apis/google/advertisers/ads/list/?ref=gh-ad-library-api) | Get an advertiser's ads from the Google Ads Transparency Center, by the advertiser's ID: format (text, image, video), when each was first and last shown, and a picture of it; can be limited to a country and to one format. 40 ads a page; what an ad says and where it leads come from the Google ad capability. | $0.002 a call | `google.advertisers.ads.list` |
| Advertisers | [Google advertiser search](https://dataxapi.com/apis/google/advertisers/search/?ref=gh-ad-library-api) | Find advertisers in the Google Ads Transparency Center by name: ID, name, the country or region they are registered in, and the center's estimate of how many ads they have. The ID is what the advertiser's ads are asked for by. | $0.002 a call | `google.advertisers.search` |
| Advertisers | [Meta advertiser ad history](https://dataxapi.com/apis/meta/advertisers/ads/history/list/?ref=gh-ad-library-api) | Find an advertiser's running and stopped ads in the Meta Ad Library by its page ID. Filter by campaign status, dates shown, country and creative type. Up to 30 ads per page. | $0.002 a call | `meta.advertisers.ads.history.list` |
| Advertisers | [Meta advertiser search](https://dataxapi.com/apis/meta/advertisers/search/?ref=gh-ad-library-api) | Find advertisers (Facebook pages) in the Meta Ad Library by name: ID, name, picture, category, page likes, the linked Instagram account. The ID is what the advertiser's ads are asked for by. | $0.002 a call | `meta.advertisers.search` |
| Ads by website | [Google ads by website domain](https://dataxapi.com/apis/google/domains/ads/list/?ref=gh-ad-library-api) | Find ads in the Google Ads Transparency Center that lead to a website domain. Each ad names its advertiser, including affiliates that send traffic to the site. Filter by country and get up to 40 ads per page. | $0.002 a call | `google.domains.ads.list` |
| TikTok Creative Center | [TikTok Creative Center Top Ads by country](https://dataxapi.com/apis/tiktok/creative_center/ads/top/list/?ref=gh-ad-library-api) | Get TikTok Creative Center Top Ads for a selected country, including video, caption, likes, click-through rank, budget tier, campaign objective, the landing page and its domain, and the countries each ad ran in. Filter by industry, objective and language. A call takes 10–25 seconds. | $0.07 a call | `tiktok.creative_center.ads.top.list` |
| TikTok Creative Center | [TikTok Creative Center Top Ad detail](https://dataxapi.com/apis/tiktok/creative_center/ads/get/?ref=gh-ad-library-api) | Get one Top Ad of TikTok's Creative Center by its ID: the ad's video, caption, brand name, landing page, likes, comments, shares, length, campaign objective, industry code and the countries it ran in. | $0.002 a call | `tiktok.creative_center.ads.get` |
| TikTok Creative Center | [TikTok Creative Center Top Ad second by second](https://dataxapi.com/apis/tiktok/creative_center/ads/metrics/?ref=gh-ad-library-api) | Get one Top Ad of TikTok's Creative Center second by second (its page's "Interactive time analysis"): the click-through rate, conversion rate, clicks, conversions or viewer retention at each second of the video (one of the five), the seconds the Creative Center marks as highlights, and where the material stands in its industry. | $0.002 a call | `tiktok.creative_center.ads.metrics` |
| TikTok Creative Center | [TikTok Creative Center Top Ads material detail](https://dataxapi.com/apis/tiktok/creative_center/ads/top/get/?ref=gh-ad-library-api) | Get TikTok Creative Center Top Ad details by material ID, including where it ran, its landing page, budget tier, click-through rank, campaign objectives and engagement counts. Includes Creative Center's keywords, creative pattern labels and voice-over flag when available. | $0.002 a call | `tiktok.creative_center.ads.top.get` |
| TikTok Creative Center | [TikTok Top Ads search by keyword and country](https://dataxapi.com/apis/tiktok/creative_center/ads/top/search/?ref=gh-ad-library-api) | Up to 20 TikTok Top Ads a call that ran in one country, by keyword; view=full adds any videos, engagement and markets. | $0.12 a call | `tiktok.creative_center.ads.top.search` |
| TikTok Creative Center | [TikTok Creative Center Top Ads search](https://dataxapi.com/apis/tiktok/creative_center/ads/search/?ref=gh-ad-library-api) | Search the Top Ads of TikTok's Creative Center by keyword: the ad's video, caption, brand name, likes, length and campaign objective; one country at a time, over a chosen period, in the Creative Center's own order or by likes. 20 ads a page. This is a showcase of ads that did well, not an ad library: it has no dates. | $0.002 a call | `tiktok.creative_center.ads.search` |

## Use it in Claude, Cursor or ChatGPT (MCP)

The one-command way is [above](#let-your-ai-use-it-one-command). To set it up by hand, get a key first. Claude Code:

```bash
claude mcp add --transport http --scope user dataxapi https://api.dataxapi.com/mcp --header "Authorization: Bearer $DATAXAPI_API_KEY"
```

Cursor, in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "dataxapi": {
      "url": "https://api.dataxapi.com/mcp",
      "headers": {
        "Authorization": "Bearer dx_..."
      }
    }
  }
}
```

ChatGPT and Claude on the web or desktop: add a custom connector with the address `https://api.dataxapi.com/mcp` and sign in to DataXAPI when asked. No key to paste.

Then ask in plain words, for example: "Which running shoe ads are live on Meta now? List the advertisers and the claims they make." Your AI can look up endpoints and prices free before it spends anything.

## Questions

### Do I need a Meta, Google, TikTok or LinkedIn account?

No. One DataXAPI key is all you need. You sign up with an email address or a Google account.

### How do I get every ad a Facebook page runs?

Find the advertiser with `meta.advertisers.search`, then pass its ID to `meta.advertisers.ads.list`: 30 ads a page, with copy, images or video, landing page and run dates. The advertiser ID is not the page's own ID.

### Meta Ad Library API: search ads and get every ad a Facebook page runs

1 call, 30 ads a page: meta.ads.search searches the Meta Ad Library's running ads by keyword and meta.advertisers.ads.list lists one page's ads by advertiser ID, at $0.002 a page each, with copy, headline, image and video creatives, landing page and run dates. A page's advertiser ID is ext.ad_library_id of facebook.pages.get. DataXAPI reads Meta Ad Library with 7 endpoints, from $0.002 a call; failed calls are free. Trial credit: $0.1, charged at each endpoint’s price.

The whole answer: https://dataxapi.com/answers/meta-ad-library-api/?ref=gh-ad-library-api

### Google Ads Transparency Center API: an advertiser's ads, their copy and where they ran

3 endpoints: google.advertisers.search finds the advertiser ID by name, google.advertisers.ads.list lists their ads (40 a page, with format, first and last shown, screenshot), and google.ads.get gives one ad's headline, description, landing page, regions and impressions range, at $0.002 a call. DataXAPI reads Google Ads with 5 endpoints, from $0.002 a call; failed calls are free. Trial credit: $0.1, charged at each endpoint’s price.

The whole answer: https://dataxapi.com/answers/google-ads-transparency-center-api/?ref=gh-ad-library-api

### How do I search TikTok's Ad Library in bulk?

50 keywords at 5 pages each come to $0.5 for about 3,000 ads: tiktok.ads.search gives 12 ads a page at $0.002, tiktok.ads.get adds an ad's landing page, and tiktok.creative_center.ads.search shows a country's Top Ads. The library covers ads shown in Europe; Top Ads is a separate set. DataXAPI reads TikTok with 30+ endpoints, from $0.001 a call; failed calls are free. Trial credit: $0.1, charged at each endpoint’s price.

The whole answer: https://dataxapi.com/answers/tiktok-ad-library-bulk-search/?ref=gh-ad-library-api

### LinkedIn Ad Library API: search a company's ads by keyword or name

1 call, about 24 ads a page: linkedin.ads.search with a keyword (query) or a company name (advertiser), and region if wanted, at $0.002 a page, each ad with advertiser, copy, headline, image and video creatives, landing page, run dates, impressions band and the language and location it targets. DataXAPI reads LinkedIn with 10+ endpoints, from $0.0008 a call; failed calls are free. Trial credit: $0.1, charged at each endpoint’s price.

The whole answer: https://dataxapi.com/answers/linkedin-ad-library-api/?ref=gh-ad-library-api

### Am I charged when a call fails?

No, errors are not charged. `meta.billing.amount` in each answer is what that call cost, in US dollars.

### How do I get the next page?

Where an answer has a `page.next_cursor`, send it back as `cursor` with the same parameters. Each page is a call of its own.

## Related repositories

- [social-media-export](https://github.com/data-x-api/social-media-export): export posts and comments from 15 platforms by keyword to CSV and JSON
- [social-media-monitor](https://github.com/data-x-api/social-media-monitor): watch accounts and keywords every day, reports to Slack or Discord
- [competitor-ads-finder](https://github.com/data-x-api/competitor-ads-finder): a competitor's ads from Meta, Google, TikTok and LinkedIn in one CSV
- Other platforms: [Douyin](https://github.com/data-x-api/douyin-api), [Xiaohongshu (RedNote)](https://github.com/data-x-api/xiaohongshu-api), [WeChat](https://github.com/data-x-api/wechat-api), [WeChat Channels](https://github.com/data-x-api/wechat-channels-api), [Weibo](https://github.com/data-x-api/weibo-api), [Bilibili](https://github.com/data-x-api/bilibili-api), [Zhihu](https://github.com/data-x-api/zhihu-api), [Kuaishou](https://github.com/data-x-api/kuaishou-api), [AI answers](https://github.com/data-x-api/ai-answers-api), [E-commerce](https://github.com/data-x-api/ecommerce-data-api), [TikTok](https://github.com/data-x-api/tiktok-api), [X (Twitter)](https://github.com/data-x-api/x-twitter-api), [YouTube](https://github.com/data-x-api/youtube-api), [Reddit](https://github.com/data-x-api/reddit-api), [Instagram](https://github.com/data-x-api/instagram-api)
- [Guides and every endpoint's page](https://github.com/data-x-api/dataxapi)

## License

MIT

<sub>Endpoints and prices from the DataXAPI catalog 1de0c4eb5998179e, price book 192; [dataxapi.com/apis](https://dataxapi.com/apis/?ref=gh-ad-library-api) has the current ones.</sub>
