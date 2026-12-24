# 广告库数据接口（Ad Library API）：Meta、Google 广告透明中心、TikTok、LinkedIn 广告

**Meta Ad Library API · Google Ads Transparency API · TikTok ad library · LinkedIn ads**

这个仓库是 [DataXAPI](https://dataxapi.com/zh/?ref=gh-ad-library-api) 的广告库接口说明和能直接跑的脚本：23 个接口，一把 Key，按次付费，$0.002 起，**出错不收费**。不用登录平台账号，不用 Cookie，不开浏览器。

[免费拿 Key：试用最多 333 次，不用绑卡](https://dataxapi.com/zh/signin/?button=gh-ad-library-api) · [全部接口文档](https://dataxapi.com/zh/apis/?ref=gh-ad-library-api) · [接进 AI（MCP）](#接进-aimcp) · [English](#english)

最低充 $10，余额不过期；支持支付宝、微信支付和银行卡。

## 全部 23 个接口

### 广告

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [Google 广告详情](https://dataxapi.com/zh/apis/google/ads/get/?ref=gh-ad-library-api) | 按编号或链接取 Google 广告透明度中心里的一条广告：形态、标题、描述、落地页、图片和视频素材、首次和最近一次展示的时间、展示过的国家或地区、总展示量区间（平台公布时）。 | $0.002 一次 | `google.ads.get` |
| [Google 广告透明度中心视频原片链接](https://dataxapi.com/zh/apis/google/ads/media/get/?ref=gh-ad-library-api) | 按编号或链接查 Google 广告透明度中心里的一条广告，请求带 view=full 时给出能取到的 YouTube 视频编号和观看链接，或静态图和图上识别出的文字。不是每个版本都有 YouTube 视频：透明度中心自己播放的视频，地址长期有效的给出视频文件地址，只对请求方当时有效的临时地址不给；只有文字的版本只给文字；时长、标题、描述、按钮文字按每个版本能读到的给。有的广告一次要 15 秒左右。 | $0.003 一次 | `google.ads.media.get` |
| [LinkedIn 广告详情](https://dataxapi.com/zh/apis/linkedin/ads/get/?ref=gh-ad-library-api) | 按编号或链接取 LinkedIn 广告库里的一条广告：广告主、文案、标题、图片和视频素材、落地页、投放起止时间、展示量档位、定向的语言和地区。 | $0.002 一次 | `linkedin.ads.get` |
| [LinkedIn 广告库搜索](https://dataxapi.com/zh/apis/linkedin/ads/search/?ref=gh-ad-library-api) | 按关键词或公司名搜 LinkedIn 广告库里的广告：广告主、文案、标题、图片和视频素材、落地页、投放起止时间、展示量档位、定向的语言和地区；可限定国家。 | $0.002 一次 | `linkedin.ads.search` |
| [Meta 广告详情](https://dataxapi.com/zh/apis/meta/ads/get/?ref=gh-ad-library-api) | 按广告库编号或链接取 Meta 广告库里的一条广告：广告主、文案、标题、图片和视频素材、落地页、投放起止时间、投放到哪些平台、是否还在投。 | $0.002 一次 | `meta.ads.get` |
| [Meta 广告库搜索](https://dataxapi.com/zh/apis/meta/ads/search/?ref=gh-ad-library-api) | 按关键词搜 Meta 广告库（Facebook、Instagram 等）里正在投放的广告：广告主、文案、标题、图片和视频素材、落地页、投放起止时间；可限定国家、只看图片或视频、按展示量或最新排序。一页 30 条。 | $0.002 一次 | `meta.ads.search` |
| [Meta 广告库历史搜索](https://dataxapi.com/zh/apis/meta/ads/history/search/?ref=gh-ad-library-api) | 按关键词搜 Meta 广告库里的在投和已停投广告。可只查停投、限定展示日期、国家和素材类型，也可匹配精确短语。一页最多 30 条。 | $0.002 一次 | `meta.ads.history.search` |
| [Meta 广告视频字幕](https://dataxapi.com/zh/apis/meta/ads/transcript/get/?ref=gh-ad-library-api) | 按广告库编号或链接取 Meta 广告库里一条视频广告说的话，全文。 | $0.002 一次 | `meta.ads.transcript.get` |
| [TikTok 广告库搜索](https://dataxapi.com/zh/apis/tiktok/ads/search/?ref=gh-ad-library-api) | 按关键词或广告主名字搜 TikTok 公开广告库（欧洲地区投放的广告）：广告主、标题、视频和图片素材、首次和最近一次展示的时间、触达人数档位；最新的在前，一页 12 条。这是广告透明度记录，和创意中心的热门广告是两份数据。 | $0.002 一次 | `tiktok.ads.search` |
| [TikTok 广告库按国家搜索](https://dataxapi.com/zh/apis/tiktok/ads/region/search/?ref=gh-ad-library-api) | 按关键词或广告主名称搜索指定国家的 TikTok 广告库。覆盖欧盟和欧洲经济区各国、英国、巴西和土耳其，返回广告标题、广告主、展示日期和触达人数档位。 | $0.002 一次 | `tiktok.ads.region.search` |
| [TikTok 广告库广告详情](https://dataxapi.com/zh/apis/tiktok/ads/get/?ref=gh-ad-library-api) | 按编号或链接取 TikTok 公开广告库里的一条广告：广告主、标题、视频和图片素材、落地页、首次和最近一次展示的时间、投放的国家、投放目标。 | $0.002 一次 | `tiktok.ads.get` |

### 广告主

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [Google 广告主的广告](https://dataxapi.com/zh/apis/google/advertisers/ads/list/?ref=gh-ad-library-api) | 按广告主编号取它在 Google 广告透明度中心里的广告：形态（文字、图片、视频）、首次和最近一次展示的时间、广告截图；可限定国家、只看一种形态。一页 40 条；文案和落地页用“Google 广告详情”取。 | $0.002 一次 | `google.advertisers.ads.list` |
| [Google 广告主搜索](https://dataxapi.com/zh/apis/google/advertisers/search/?ref=gh-ad-library-api) | 按名称在 Google 广告透明度中心找广告主：编号、名称、登记的国家或地区、平台估计的广告数。拿到的编号用来取这个广告主的广告。 | $0.002 一次 | `google.advertisers.search` |
| [Meta 广告主的广告](https://dataxapi.com/zh/apis/meta/advertisers/ads/list/?ref=gh-ad-library-api) | 按广告主（Facebook 主页）的编号取它在 Meta 广告库里正在投放的广告：文案、标题、图片和视频素材、落地页、投放起止时间；可限定国家、只看图片或视频、按展示量或最新排序。一页 30 条。 | $0.002 一次 | `meta.advertisers.ads.list` |
| [Meta 广告主历史广告](https://dataxapi.com/zh/apis/meta/advertisers/ads/history/list/?ref=gh-ad-library-api) | 按广告主编号查 Meta 广告库里的在投和已停投广告。可只查停投、限定展示日期、国家和素材类型。一页最多 30 条。 | $0.002 一次 | `meta.advertisers.ads.history.list` |
| [Meta 广告主搜索](https://dataxapi.com/zh/apis/meta/advertisers/search/?ref=gh-ad-library-api) | 按名称在 Meta 广告库里找广告主（Facebook 主页）：编号、名称、头像、类别、主页点赞数、关联的 Instagram 账号。拿到的编号用来取这个广告主的广告。 | $0.002 一次 | `meta.advertisers.search` |

### domains

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [Google 官网域名广告查询](https://dataxapi.com/zh/apis/google/domains/ads/list/?ref=gh-ad-library-api) | 输入网站域名，查 Google 广告透明度中心里把人带到这个网站的广告。每条写明是谁投的，包括为该网站导流的其他广告主。可限定国家，一页最多 40 条。 | $0.002 一次 | `google.domains.ads.list` |

### 创意中心

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [TikTok 创意中心热门广告详情](https://dataxapi.com/zh/apis/tiktok/creative_center/ads/get/?ref=gh-ad-library-api) | 按编号取 TikTok 创意中心的一条热门广告（Top Ads）：广告视频、文案、品牌名、落地页、点赞数、评论数、分享数、时长、投放目标、行业代号、投放的国家。 | $0.002 一次 | `tiktok.creative_center.ads.get` |
| [TikTok 创意中心热门广告逐秒表现](https://dataxapi.com/zh/apis/tiktok/creative_center/ads/metrics/?ref=gh-ad-library-api) | 按编号取 TikTok 创意中心一条热门广告的逐秒表现（素材页上的“互动时间分析”）：视频每一秒的点击率、转化率、点击数、转化数或观众留存（五选一），创意中心标出的高光秒数，以及这条素材在同行业里的百分位。 | $0.002 一次 | `tiktok.creative_center.ads.metrics` |
| [TikTok 创意中心热门广告素材详情](https://dataxapi.com/zh/apis/tiktok/creative_center/ads/top/get/?ref=gh-ad-library-api) | 按素材编号查 TikTok 创意中心热门广告详情，包括实际投放国家、落地页、预算档、点击率排名、投放目标和互动数。返回创意中心提供的关键词、创意模式标签和配音标记。 | $0.002 一次 | `tiktok.creative_center.ads.top.get` |
| [TikTok 创意中心按国家查热门广告](https://dataxapi.com/zh/apis/tiktok/creative_center/ads/top/list/?ref=gh-ad-library-api) | 查指定国家或地区的 TikTok 创意中心热门广告，返回视频、文案、点赞数、点击率排名、预算档、投放目标，以及落地页和落地页域名、实际投放的国家。可按行业、目标和语言筛选。一次要 10–25 秒。 | $0.07 一次 | `tiktok.creative_center.ads.top.list` |
| [TikTok 热门广告搜索（关键词与投放国家）](https://dataxapi.com/zh/apis/tiktok/creative_center/ads/top/search/?ref=gh-ad-library-api) | 按关键词查在指定国家或地区投放过的 TikTok 创意中心热门广告，每次最多返回 20 条；加 view=full 才带视频地址、点赞评论分享数和素材记录里的投放国家或地区（有值时）。 | $0.12 一次 | `tiktok.creative_center.ads.top.search` |
| [TikTok 创意中心热门广告搜索](https://dataxapi.com/zh/apis/tiktok/creative_center/ads/search/?ref=gh-ad-library-api) | 按关键词搜 TikTok 创意中心的热门广告（Top Ads）：广告视频、文案、品牌名、点赞数、时长、投放目标；一次看一个国家，可选统计周期，按推荐或点赞数排序。一页 20 条。这是表现好的广告素材展示，不是广告库：没有投放时间。 | $0.002 一次 | `tiktok.creative_center.ads.search` |

## 真实返回长什么样

**Meta 广告库搜索**（`meta.ads.search`，参数 `{"query":"running shoes"}`），录下的真实返回，个人信息换成了 …：

```json
{
  "data": {
    "items": [
      {
        "id": "…",
        "url": "https://example.com/…",
        "format": "image",
        "title": "…",
        "text": "…",
        "landing_url": "https://example.com/…",
        "advertiser": {
          "id": "…",
          "name": "…",
          "url": "https://example.com/…",
          "avatar_url": "https://example.com/…"
        },
        "images": [
          "https://example.com/…",
          "https://example.com/…"
        ],
        "first_shown_at": "2026-10-07T07:00:00.000Z",
        "last_shown_at": "2026-10-12T07:00:00.000Z"
      }
    ]
  },
  "page": {
    "next_cursor": "example-cursor-1",
    "cursor_expires_at": "2026-10-12T22:48:35.000Z",
    "has_more": true,
    "returned": 28
  }
}
```

每个接口都是同一种结构：列表在 `data.items`，单个在 `data.item`，下一页用 `page.next_cursor`，这次扣了多少在 `meta.billing.amount`，平台不给的字段为 `null` 并在 `meta.unavailable` 里写明。

## 快速开始

1. [拿一把 Key](https://dataxapi.com/zh/signin/?button=gh-ad-library-api)（`dx_` 开头），放进环境变量：`export DATAXAPI_API_KEY=dx_...`
2. 调一次接口：

```bash
curl -G "https://api.dataxapi.com/v1/meta/ads/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=running shoes'
```

3. 或者跑 `examples/` 里的脚本。只用 Python 标准库（3.9 以上）；不加 `--yes` 只报价、不调用，加了才真跑，跑完告诉你实际花了多少：

| 脚本 | 做什么 | 先看要花多少 |
|---|---|---|
| [quickstart.py](examples/quickstart.py) | 取几页结果，存成 CSV | `cd examples && python3 quickstart.py 'running shoes'` |

## 接进 AI（MCP）

Claude Code：

```bash
claude mcp add --transport http --scope user dataxapi https://api.dataxapi.com/mcp --header "Authorization: Bearer $DATAXAPI_API_KEY"
```

Cursor、Cherry Studio、WorkBuddy 等支持远程 MCP 的客户端：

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

接上以后直接用中文问，比如“帮我看看这个关键词最近一个月在抖音上的热度”。AI 花钱前可以先免费查接口和价格。也可以装成技能：`npx skills add data-x-api/skills`。

## 常见问题

**要不要平台账号、Cookie 或扫码？**

不要。只要一把 DataXAPI Key，不碰你的账号，也就不存在账号被风控的问题。

**调用出错扣钱吗？**

不扣。每次返回里的 `meta.billing.amount` 写明这次扣了多少（美元）。

**数据有多新？**

默认在你调用时从平台实时读取，返回里的 `meta.fetched_at` 写明读取时间。

**怎么翻页？**

列表接口一次返回一页，把返回里的 `page.next_cursor` 作为 `cursor` 传回去取下一页，每一页单独计费。

## English

This ad library API from DataXAPI searches the Meta Ad Library (Facebook and Instagram ads), the Google Ads Transparency Center, the TikTok Ads Library and Creative Center, and LinkedIn ads, and returns the ads and who runs them as JSON. There are 23 endpoints from $0.002 a call, and you need no advertiser account at any of them. Errors are not charged.

[Get a key](https://dataxapi.com/signin/?button=gh-ad-library-api) (free trial of up to 333 calls, no card) · [All endpoints](https://dataxapi.com/apis/?ref=gh-ad-library-api) · [Prices](https://dataxapi.com/prices.json?ref=gh-ad-library-api)

### All 23 endpoints

#### Ads

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Google ad detail](https://dataxapi.com/apis/google/ads/get/?ref=gh-ad-library-api) | Get one ad of the Google Ads Transparency Center by its ID or link: format, headline, description, landing page, images and videos, when it was first and last shown, the countries or regions it was shown in, and the range of total impressions where the center publishes it. | $0.002 a call | `google.ads.get` |
| [Google Ads Transparency Center video links](https://dataxapi.com/apis/google/ads/media/get/?ref=gh-ad-library-api) | Get a Google Ads Transparency Center ad's available YouTube IDs and watch links, or its still images and their text. Ask by the ad's ID or link, with view=full. Not every variation has a YouTube video: one the center plays itself comes with its video file's address where that address lasts, and with none where it is good only for the one who asked; one of words alone comes with its words only; length, headline, description and button text come where the variation has them. Some ads take about 15 seconds. | $0.003 a call | `google.ads.media.get` |
| [LinkedIn ad detail](https://dataxapi.com/apis/linkedin/ads/get/?ref=gh-ad-library-api) | Get one ad of the LinkedIn Ad Library by its ID or link: advertiser, text, headline, images and videos, landing page, first and last day shown, bracket of impressions, the languages and locations targeted. | $0.002 a call | `linkedin.ads.get` |
| [LinkedIn Ad Library search](https://dataxapi.com/apis/linkedin/ads/search/?ref=gh-ad-library-api) | Search the ads of the LinkedIn Ad Library by keyword or by the company that advertises: advertiser, text, headline, images and videos, landing page, first and last day shown, bracket of impressions, the languages and locations targeted; can be limited to a country. | $0.002 a call | `linkedin.ads.search` |
| [Meta ad detail](https://dataxapi.com/apis/meta/ads/get/?ref=gh-ad-library-api) | Get one ad of the Meta Ad Library by its library ID or link: advertiser, text, headline, images and videos, landing page, first and last day shown, the platforms it is delivered on, and whether it is still running. | $0.002 a call | `meta.ads.get` |
| [Meta Ad Library search](https://dataxapi.com/apis/meta/ads/search/?ref=gh-ad-library-api) | Search the ads running now in the Meta Ad Library (Facebook, Instagram and Meta's other apps) by keyword: advertiser, text, headline, images and videos, landing page, first and last day shown; can be limited to a country and to image or video ads, sorted by impressions or newest first. 30 ads a page. | $0.002 a call | `meta.ads.search` |
| [Meta Ad Library history search](https://dataxapi.com/apis/meta/ads/history/search/?ref=gh-ad-library-api) | Search running and stopped ads in the Meta Ad Library by keyword. Filter by campaign status, dates shown, country and creative type, or match an exact phrase. Up to 30 ads per page. | $0.002 a call | `meta.ads.history.search` |
| [Meta ad video transcript](https://dataxapi.com/apis/meta/ads/transcript/get/?ref=gh-ad-library-api) | Get what is said in the video of a Meta Ad Library ad by its library ID or link, as one text. | $0.002 a call | `meta.ads.transcript.get` |
| [TikTok Ads Library search](https://dataxapi.com/apis/tiktok/ads/search/?ref=gh-ad-library-api) | Search TikTok's public Ads Library (ads shown in Europe) by keyword or by the advertiser's name: advertiser, headline, videos and images, when each was first and last shown, and a bracket of people reached; newest first, 12 ads a page. This is the transparency record of ads, a different set from the Creative Center's Top Ads. | $0.002 a call | `tiktok.ads.search` |
| [TikTok Ads Library search by country](https://dataxapi.com/apis/tiktok/ads/region/search/?ref=gh-ad-library-api) | Search a country's TikTok Ads Library by keyword or advertiser name. Covers the EU, EEA, United Kingdom, Brazil and Turkey, returning ad headlines, advertiser names, dates shown and reach brackets. | $0.002 a call | `tiktok.ads.region.search` |
| [TikTok Ads Library ad detail](https://dataxapi.com/apis/tiktok/ads/get/?ref=gh-ad-library-api) | Get one ad of TikTok's public Ads Library by its ID or link: advertiser, headline, videos and images, landing page, when it was first and last shown, the countries it was shown in and the campaign's objective. | $0.002 a call | `tiktok.ads.get` |

#### Advertisers

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Google advertiser's ads](https://dataxapi.com/apis/google/advertisers/ads/list/?ref=gh-ad-library-api) | Get an advertiser's ads from the Google Ads Transparency Center, by the advertiser's ID: format (text, image, video), when each was first and last shown, and a picture of it; can be limited to a country and to one format. 40 ads a page; what an ad says and where it leads come from the Google ad capability. | $0.002 a call | `google.advertisers.ads.list` |
| [Google advertiser search](https://dataxapi.com/apis/google/advertisers/search/?ref=gh-ad-library-api) | Find advertisers in the Google Ads Transparency Center by name: ID, name, the country or region they are registered in, and the center's estimate of how many ads they have. The ID is what the advertiser's ads are asked for by. | $0.002 a call | `google.advertisers.search` |
| [Meta advertiser's ads](https://dataxapi.com/apis/meta/advertisers/ads/list/?ref=gh-ad-library-api) | Get the ads an advertiser (a Facebook page) is running now in the Meta Ad Library, by the page's ID: text, headline, images and videos, landing page, first and last day shown; can be limited to a country and to image or video ads, sorted by impressions or newest first. 30 ads a page. | $0.002 a call | `meta.advertisers.ads.list` |
| [Meta advertiser ad history](https://dataxapi.com/apis/meta/advertisers/ads/history/list/?ref=gh-ad-library-api) | Find an advertiser's running and stopped ads in the Meta Ad Library by its page ID. Filter by campaign status, dates shown, country and creative type. Up to 30 ads per page. | $0.002 a call | `meta.advertisers.ads.history.list` |
| [Meta advertiser search](https://dataxapi.com/apis/meta/advertisers/search/?ref=gh-ad-library-api) | Find advertisers (Facebook pages) in the Meta Ad Library by name: ID, name, picture, category, page likes, the linked Instagram account. The ID is what the advertiser's ads are asked for by. | $0.002 a call | `meta.advertisers.search` |

#### Ads by website

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Google ads by website domain](https://dataxapi.com/apis/google/domains/ads/list/?ref=gh-ad-library-api) | Find ads in the Google Ads Transparency Center that lead to a website domain. Each ad names its advertiser, including affiliates that send traffic to the site. Filter by country and get up to 40 ads per page. | $0.002 a call | `google.domains.ads.list` |

#### TikTok Creative Center

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [TikTok Creative Center Top Ad detail](https://dataxapi.com/apis/tiktok/creative_center/ads/get/?ref=gh-ad-library-api) | Get one Top Ad of TikTok's Creative Center by its ID: the ad's video, caption, brand name, landing page, likes, comments, shares, length, campaign objective, industry code and the countries it ran in. | $0.002 a call | `tiktok.creative_center.ads.get` |
| [TikTok Creative Center Top Ad second by second](https://dataxapi.com/apis/tiktok/creative_center/ads/metrics/?ref=gh-ad-library-api) | Get one Top Ad of TikTok's Creative Center second by second (its page's "Interactive time analysis"): the click-through rate, conversion rate, clicks, conversions or viewer retention at each second of the video (one of the five), the seconds the Creative Center marks as highlights, and where the material stands in its industry. | $0.002 a call | `tiktok.creative_center.ads.metrics` |
| [TikTok Creative Center Top Ads material detail](https://dataxapi.com/apis/tiktok/creative_center/ads/top/get/?ref=gh-ad-library-api) | Get TikTok Creative Center Top Ad details by material ID, including where it ran, its landing page, budget tier, click-through rank, campaign objectives and engagement counts. Includes Creative Center's keywords, creative pattern labels and voice-over flag when available. | $0.002 a call | `tiktok.creative_center.ads.top.get` |
| [TikTok Creative Center Top Ads by country](https://dataxapi.com/apis/tiktok/creative_center/ads/top/list/?ref=gh-ad-library-api) | Get TikTok Creative Center Top Ads for a selected country, including video, caption, likes, click-through rank, budget tier, campaign objective, the landing page and its domain, and the countries each ad ran in. Filter by industry, objective and language. A call takes 10–25 seconds. | $0.07 a call | `tiktok.creative_center.ads.top.list` |
| [TikTok Top Ads search by keyword and country](https://dataxapi.com/apis/tiktok/creative_center/ads/top/search/?ref=gh-ad-library-api) | Up to 20 TikTok Top Ads a call that ran in one country, by keyword; view=full adds any videos, engagement and markets. | $0.12 a call | `tiktok.creative_center.ads.top.search` |
| [TikTok Creative Center Top Ads search](https://dataxapi.com/apis/tiktok/creative_center/ads/search/?ref=gh-ad-library-api) | Search the Top Ads of TikTok's Creative Center by keyword: the ad's video, caption, brand name, likes, length and campaign objective; one country at a time, over a chosen period, in the Creative Center's own order or by likes. 20 ads a page. This is a showcase of ads that did well, not an ad library: it has no dates. | $0.002 a call | `tiktok.creative_center.ads.search` |

### Quick start

[Create a key](https://dataxapi.com/signin/?button=gh-ad-library-api), then:

```bash
export DATAXAPI_API_KEY=dx_...
curl -G "https://api.dataxapi.com/v1/meta/ads/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=running shoes'
```

The same call in Python:

```python
# pip install dataxapi
from dataxapi import DataXAPI

dx = DataXAPI()  # reads DATAXAPI_API_KEY
result = dx.meta.ads.search(query="running shoes")
print(result["data"])
```

Every endpoint answers in one shape: a list in `data.items` or one object in `data.item`, the next page in `page.next_cursor`, what the call cost in `meta.billing.amount`. A field the platform does not give is `null` and named in `meta.unavailable`.

### Use it in Claude, Cursor or ChatGPT (MCP)

Claude Code:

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

### Questions

**Do I need a Meta, Google, TikTok or LinkedIn account?**

No. One DataXAPI key is all you need. You sign up with an email address or a Google account.

**Am I charged when a call fails?**

No, errors are not charged. `meta.billing.amount` in each answer is what that call cost, in US dollars.

**How do I get the next page?**

Where an answer has a `page.next_cursor`, send it back as `cursor` with the same parameters. Each page is a call of its own.

**How do I get every ad a Facebook page runs?**

Find the advertiser with `meta.advertisers.search`, then pass its ID to `meta.advertisers.ads.list`: 30 ads a page, with copy, images or video, landing page and run dates. The advertiser ID is not the page's own ID.

## License

MIT

<sub>接口和价格取自 DataXAPI 的目录 f0fd0221c62c6da0、价格版本 149；以 [dataxapi.com/zh/apis](https://dataxapi.com/zh/apis/?ref=gh-ad-library-api) 为准。</sub>
