# 广告库 API：批量查竞品在 Facebook、Google、TikTok、LinkedIn 投的广告

简体中文 | [English](README.md)

用代码或 AI 查竞品正在投什么广告：按关键词搜 Meta 广告库，取一个 Facebook 主页或 Google 广告主的全部广告，搜 TikTok 广告库、Creative Center 和 LinkedIn 广告。23 个接口，一把 [DataXAPI](https://dataxapi.com/zh/?ref=gh-ad-library-api) Key 都能调，按次付费，$0.002 起，**出错不收费**。不用登录平台账号，不用 Cookie，不开浏览器。

[免费拿 Key：注册送 $0.10 试用，在这里最多 50 次，不用绑卡](https://dataxapi.com/zh/signin/?button=gh-ad-library-api) · [全部接口文档](https://dataxapi.com/zh/apis/?ref=gh-ad-library-api) · [一条命令接进 AI](#让-ai-直接用一条命令接好)。最低充 $10，余额不过期；支持支付宝、微信支付和银行卡。

## 能用来做什么

| 想做的事 | 用哪个接口 | 价格 | 教程 |
|---|---|---|---|
| 按关键词搜 Meta 广告库 | [`meta.ads.search`](https://dataxapi.com/zh/apis/meta/ads/search/?ref=gh-ad-library-api) | $0.002 一次 |  |
| 取一个 Facebook 主页投的全部广告 | [`meta.advertisers.ads.list`](https://dataxapi.com/zh/apis/meta/advertisers/ads/list/?ref=gh-ad-library-api) | $0.002 一次 |  |
| 查一个 Google 广告主的广告 | [`google.advertisers.ads.list`](https://dataxapi.com/zh/apis/google/advertisers/ads/list/?ref=gh-ad-library-api) | $0.002 一次 |  |
| 查投到某个网站的 Google 广告 | [`google.domains.ads.list`](https://dataxapi.com/zh/apis/google/domains/ads/list/?ref=gh-ad-library-api) | $0.002 一次 |  |
| 搜 TikTok 广告库 | [`tiktok.ads.search`](https://dataxapi.com/zh/apis/tiktok/ads/search/?ref=gh-ad-library-api) | $0.002 一次 |  |
| 看 TikTok 热门广告素材 | [`tiktok.creative_center.ads.top.list`](https://dataxapi.com/zh/apis/tiktok/creative_center/ads/top/list/?ref=gh-ad-library-api) | $0.07 一次 |  |
| 搜 LinkedIn 广告 | [`linkedin.ads.search`](https://dataxapi.com/zh/apis/linkedin/ads/search/?ref=gh-ad-library-api) | $0.002 一次 |  |

## 让 AI 直接用：一条命令接好

WorkBuddy、Claude Code、Codex、Cursor 都能这样接。[先注册](https://dataxapi.com/zh/signin/?button=gh-ad-library-api)（免费试用，不用绑卡），电脑装好 Node.js 20 以上，把要接的客户端打开过一次再退出，然后在终端运行：

```bash
npx -y dataxapi@latest connect
```

核对浏览器里的验证码，点同意就接好了，不用复制 Key。它先备份原来的配置，只加 DataXAPI 这一项；想撤销，末尾加 `--undo`。重开客户端，直接说：

> 看看现在 Meta 上有哪些跑鞋广告在投，列出广告主和他们的卖点

查接口和价格免费，可以让它先报价再取。别的客户端看[手动配置](#接进-aimcp)。

## 快速开始

1. [注册拿 Key](https://dataxapi.com/zh/signin/?button=gh-ad-library-api)（`dx_` 开头），放进环境变量：`export DATAXAPI_API_KEY=dx_...`
2. 调一次接口：

```bash
# Meta 广告库搜索：$0.002 一次
curl -G "https://api.dataxapi.com/v1/meta/ads/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=running shoes'
```

用 Python 是这样：

```python
# pip install dataxapi
from dataxapi import DataXAPI

dx = DataXAPI()  # DATAXAPI_API_KEY
result = dx.meta.ads.search(query="running shoes")
for item in result["data"]["items"]:
    print(item)
print(result["meta"]["billing"]["amount"])
```

3. 或者跑 `examples/` 里的脚本。只用 Python 标准库（3.9 以上）；不加 `--yes` 只报价、不调用，加了才真跑，跑完告诉你实际花了多少：

| 脚本 | 做什么 | 先看要花多少 |
|---|---|---|
| [quickstart.py](examples/quickstart.py) | 取几页结果，存成 CSV | `cd examples && python3 quickstart.py 'running shoes'` |

## 真实返回长什么样

2026-12-25 真跑的一次 Meta 广告库搜索（`meta.ads.search`，`query=running shoes`、`region=US`），返回 30 条，花了 $0.002。其中几条：

| 内容 | 广告主 | 形式 | 首次投放 |
|---|---|---|---|
| HOKA | HOKA | image | 2026-09-25 |
| Flat Mate | lululemon | image | 2026-11-27 |
| OOfoam™ by OOFOS® | OOFOS | video | 2026-10-14 |
| Nike Men's Air Max Torch 4 Running Shoes (Black/Silver) | Famous Footwear | image | 2026-08-03 |

每条带的字段：`id`、`url`、`format`、`title`、`text`、`landing_url`、`advertiser.id`、`advertiser.name`、`advertiser.url`、`advertiser.avatar_url`、`images`、`first_shown_at`、`last_shown_at`。

每个接口都是同一种结构：列表在 `data.items`，单个在 `data.item`，下一页用 `page.next_cursor`，这次扣了多少在 `meta.billing.amount`，平台不给的字段为 `null` 并在 `meta.unavailable` 里写明。

## 全部 23 个接口

| 类别 | 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|---|
| 广告 | [TikTok 广告库搜索](https://dataxapi.com/zh/apis/tiktok/ads/search/?ref=gh-ad-library-api) | 按关键词或广告主名字搜 TikTok 公开广告库（欧洲地区投放的广告）：广告主、标题、视频和图片素材、首次和最近一次展示的时间、触达人数档位；最新的在前，一页 12 条。这是广告透明度记录，和创意中心的热门广告是两份数据。 | $0.002 一次 | `tiktok.ads.search` |
| 广告 | [Meta 广告库搜索](https://dataxapi.com/zh/apis/meta/ads/search/?ref=gh-ad-library-api) | 按关键词搜 Meta 广告库（Facebook、Instagram 等）里正在投放的广告：广告主、文案、标题、图片和视频素材、落地页、投放起止时间；可限定国家、只看图片或视频、按展示量或最新排序。一页 30 条。 | $0.002 一次 | `meta.ads.search` |
| 广告 | [LinkedIn 广告库搜索](https://dataxapi.com/zh/apis/linkedin/ads/search/?ref=gh-ad-library-api) | 按关键词或公司名搜 LinkedIn 广告库里的广告：广告主、文案、标题、图片和视频素材、落地页、投放起止时间、展示量档位、定向的语言和地区；可限定国家。 | $0.002 一次 | `linkedin.ads.search` |
| 广告 | [Google 广告详情](https://dataxapi.com/zh/apis/google/ads/get/?ref=gh-ad-library-api) | 按编号或链接取 Google 广告透明度中心里的一条广告：形态、标题、描述、落地页、图片和视频素材、首次和最近一次展示的时间、展示过的国家或地区、总展示量区间（平台公布时）。 | $0.002 一次 | `google.ads.get` |
| 广告 | [Google 广告透明度中心视频原片链接](https://dataxapi.com/zh/apis/google/ads/media/get/?ref=gh-ad-library-api) | 按编号或链接查 Google 广告透明度中心里的一条广告，请求带 view=full 时给出能取到的 YouTube 视频编号和观看链接，或静态图和图上识别出的文字。不是每个版本都有 YouTube 视频：透明度中心自己播放的视频，地址长期有效的给出视频文件地址，只对请求方当时有效的临时地址不给；只有文字的版本只给文字；时长、标题、描述、按钮文字按每个版本能读到的给。有的广告一次要 15 秒左右。 | $0.003 一次 | `google.ads.media.get` |
| 广告 | [LinkedIn 广告详情](https://dataxapi.com/zh/apis/linkedin/ads/get/?ref=gh-ad-library-api) | 按编号或链接取 LinkedIn 广告库里的一条广告：广告主、文案、标题、图片和视频素材、落地页、投放起止时间、展示量档位、定向的语言和地区。 | $0.002 一次 | `linkedin.ads.get` |
| 广告 | [Meta 广告详情](https://dataxapi.com/zh/apis/meta/ads/get/?ref=gh-ad-library-api) | 按广告库编号或链接取 Meta 广告库里的一条广告：广告主、文案、标题、图片和视频素材、落地页、投放起止时间、投放到哪些平台、是否还在投。 | $0.002 一次 | `meta.ads.get` |
| 广告 | [Meta 广告库历史搜索](https://dataxapi.com/zh/apis/meta/ads/history/search/?ref=gh-ad-library-api) | 按关键词搜 Meta 广告库里的在投和已停投广告。可只查停投、限定展示日期、国家和素材类型，也可匹配精确短语。一页最多 30 条。 | $0.002 一次 | `meta.ads.history.search` |
| 广告 | [Meta 广告视频字幕](https://dataxapi.com/zh/apis/meta/ads/transcript/get/?ref=gh-ad-library-api) | 按广告库编号或链接取 Meta 广告库里一条视频广告说的话，全文。 | $0.002 一次 | `meta.ads.transcript.get` |
| 广告 | [TikTok 广告库按国家搜索](https://dataxapi.com/zh/apis/tiktok/ads/region/search/?ref=gh-ad-library-api) | 按关键词或广告主名称搜索指定国家的 TikTok 广告库。覆盖欧盟和欧洲经济区各国、英国、巴西和土耳其，返回广告标题、广告主、展示日期和触达人数档位。 | $0.002 一次 | `tiktok.ads.region.search` |
| 广告 | [TikTok 广告库广告详情](https://dataxapi.com/zh/apis/tiktok/ads/get/?ref=gh-ad-library-api) | 按编号或链接取 TikTok 公开广告库里的一条广告：广告主、标题、视频和图片素材、落地页、首次和最近一次展示的时间、投放的国家、投放目标。 | $0.002 一次 | `tiktok.ads.get` |
| 广告主 | [Meta 广告主的广告](https://dataxapi.com/zh/apis/meta/advertisers/ads/list/?ref=gh-ad-library-api) | 按广告主（Facebook 主页）的编号取它在 Meta 广告库里正在投放的广告：文案、标题、图片和视频素材、落地页、投放起止时间；可限定国家、只看图片或视频、按展示量或最新排序。一页 30 条。 | $0.002 一次 | `meta.advertisers.ads.list` |
| 广告主 | [Google 广告主的广告](https://dataxapi.com/zh/apis/google/advertisers/ads/list/?ref=gh-ad-library-api) | 按广告主编号取它在 Google 广告透明度中心里的广告：形态（文字、图片、视频）、首次和最近一次展示的时间、广告截图；可限定国家、只看一种形态。一页 40 条；文案和落地页用“Google 广告详情”取。 | $0.002 一次 | `google.advertisers.ads.list` |
| 广告主 | [Google 广告主搜索](https://dataxapi.com/zh/apis/google/advertisers/search/?ref=gh-ad-library-api) | 按名称在 Google 广告透明度中心找广告主：编号、名称、登记的国家或地区、平台估计的广告数。拿到的编号用来取这个广告主的广告。 | $0.002 一次 | `google.advertisers.search` |
| 广告主 | [Meta 广告主历史广告](https://dataxapi.com/zh/apis/meta/advertisers/ads/history/list/?ref=gh-ad-library-api) | 按广告主编号查 Meta 广告库里的在投和已停投广告。可只查停投、限定展示日期、国家和素材类型。一页最多 30 条。 | $0.002 一次 | `meta.advertisers.ads.history.list` |
| 广告主 | [Meta 广告主搜索](https://dataxapi.com/zh/apis/meta/advertisers/search/?ref=gh-ad-library-api) | 按名称在 Meta 广告库里找广告主（Facebook 主页）：编号、名称、头像、类别、主页点赞数、关联的 Instagram 账号。拿到的编号用来取这个广告主的广告。 | $0.002 一次 | `meta.advertisers.search` |
| 按网站查广告 | [Google 官网域名广告查询](https://dataxapi.com/zh/apis/google/domains/ads/list/?ref=gh-ad-library-api) | 输入网站域名，查 Google 广告透明度中心里把人带到这个网站的广告。每条写明是谁投的，包括为该网站导流的其他广告主。可限定国家，一页最多 40 条。 | $0.002 一次 | `google.domains.ads.list` |
| 创意中心 | [TikTok 创意中心按国家查热门广告](https://dataxapi.com/zh/apis/tiktok/creative_center/ads/top/list/?ref=gh-ad-library-api) | 查指定国家或地区的 TikTok 创意中心热门广告，返回视频、文案、点赞数、点击率排名、预算档、投放目标，以及落地页和落地页域名、实际投放的国家。可按行业、目标和语言筛选。一次要 10–25 秒。 | $0.07 一次 | `tiktok.creative_center.ads.top.list` |
| 创意中心 | [TikTok 创意中心热门广告详情](https://dataxapi.com/zh/apis/tiktok/creative_center/ads/get/?ref=gh-ad-library-api) | 按编号取 TikTok 创意中心的一条热门广告（Top Ads）：广告视频、文案、品牌名、落地页、点赞数、评论数、分享数、时长、投放目标、行业代号、投放的国家。 | $0.002 一次 | `tiktok.creative_center.ads.get` |
| 创意中心 | [TikTok 创意中心热门广告逐秒表现](https://dataxapi.com/zh/apis/tiktok/creative_center/ads/metrics/?ref=gh-ad-library-api) | 按编号取 TikTok 创意中心一条热门广告的逐秒表现（素材页上的“互动时间分析”）：视频每一秒的点击率、转化率、点击数、转化数或观众留存（五选一），创意中心标出的高光秒数，以及这条素材在同行业里的百分位。 | $0.002 一次 | `tiktok.creative_center.ads.metrics` |
| 创意中心 | [TikTok 创意中心热门广告素材详情](https://dataxapi.com/zh/apis/tiktok/creative_center/ads/top/get/?ref=gh-ad-library-api) | 按素材编号查 TikTok 创意中心热门广告详情，包括实际投放国家、落地页、预算档、点击率排名、投放目标和互动数。返回创意中心提供的关键词、创意模式标签和配音标记。 | $0.002 一次 | `tiktok.creative_center.ads.top.get` |
| 创意中心 | [TikTok 热门广告搜索（关键词与投放国家）](https://dataxapi.com/zh/apis/tiktok/creative_center/ads/top/search/?ref=gh-ad-library-api) | 按关键词查在指定国家或地区投放过的 TikTok 创意中心热门广告，每次最多返回 20 条；加 view=full 才带视频地址、点赞评论分享数和素材记录里的投放国家或地区（有值时）。 | $0.12 一次 | `tiktok.creative_center.ads.top.search` |
| 创意中心 | [TikTok 创意中心热门广告搜索](https://dataxapi.com/zh/apis/tiktok/creative_center/ads/search/?ref=gh-ad-library-api) | 按关键词搜 TikTok 创意中心的热门广告（Top Ads）：广告视频、文案、品牌名、点赞数、时长、投放目标；一次看一个国家，可选统计周期，按推荐或点赞数排序。一页 20 条。这是表现好的广告素材展示，不是广告库：没有投放时间。 | $0.002 一次 | `tiktok.creative_center.ads.search` |

## 接进 AI（MCP）

一条命令接好的办法在[上面](#让-ai-直接用一条命令接好)。要自己配，先拿 Key。Claude Code：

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

接上以后直接用中文问，比如：看看现在 Meta 上有哪些跑鞋广告在投，列出广告主和他们的卖点。AI 花钱前可以先免费查接口和价格。也可以装成技能：`npx skills add data-x-api/skills`。

## 常见问题

### Meta 广告库 API：按关键词搜广告、查一个 Facebook 主页投的全部广告

1 次调用一页 30 条：meta.ads.search 按关键词搜 Meta 广告库里正在投放的广告，meta.advertisers.ads.list 按广告主编号取一个主页投的广告，各 $0.002 一页，带文案、标题、图片和视频素材、落地页和投放起止时间；主页的广告主编号是 facebook.pages.get 的 ext.ad_library_id。DataXAPI 有Meta 广告库接口，一次 $0.002 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/meta-ad-library-api/?ref=gh-ad-library-api

### Google 广告透明度中心 API：查一个广告主的广告、文案和投放地区

3 个接口：google.advertisers.search 按名称找广告主编号，google.advertisers.ads.list 取他的广告（一页 40 条，带形态、首次和最近展示时间、截图），google.ads.get 取单条的标题、描述、落地页、展示过的地区和展示量区间，每次 $0.002。DataXAPI 有Google 广告接口，一次 $0.002 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/google-ads-transparency-center-api/?ref=gh-ad-library-api

### TikTok 广告资料库怎么批量查

50 个词各翻 5 页约 3,000 条广告，$0.5：tiktok.ads.search 一页 12 条、$0.002，tiktok.ads.get 补落地页，tiktok.creative_center.ads.search 看某个国家的热门广告。广告库收的是在欧洲投放的广告；热门广告是另一份数据。DataXAPI 有多个TikTok接口，一次 $0.001 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/tiktok-ad-library-bulk-search/?ref=gh-ad-library-api

### LinkedIn 广告库 API：按关键词或公司名查广告

1 次调用一页约 24 条：linkedin.ads.search 传关键词（query）或公司名（advertiser），可加国家 region，$0.002 一页，每条带广告主、文案、标题、图片和视频素材、落地页、投放起止时间、展示量档位、定向的语言和地区。DataXAPI 有十几个LinkedIn接口，一次 $0.0008 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/linkedin-ad-library-api/?ref=gh-ad-library-api

### 要不要平台账号、Cookie 或扫码？

不要。只要一把 DataXAPI Key，不碰你的账号，也就不存在账号被风控的问题。

### 调用出错扣钱吗？

不扣。每次返回里的 `meta.billing.amount` 写明这次扣了多少（美元）。

### 数据有多新？

默认在你调用时从平台实时读取，返回里的 `meta.fetched_at` 写明读取时间。

### 怎么翻页？

列表接口一次返回一页，把返回里的 `page.next_cursor` 作为 `cursor` 传回去取下一页，每一页单独计费。

## 相关仓库

- [social-media-export](https://github.com/data-x-api/social-media-export)：按关键词批量导出 15 个平台的帖子和评论，存成 CSV、JSON，断了接着取
- [social-media-monitor](https://github.com/data-x-api/social-media-monitor)：每天盯同行账号和关键词，日报推到飞书、企业微信、钉钉
- [competitor-ads-finder](https://github.com/data-x-api/competitor-ads-finder)：一个官网域名查 Meta、Google、TikTok、LinkedIn 四个广告库，合成一张 CSV
- 其他平台的接口：[抖音](https://github.com/data-x-api/douyin-api)、[小红书](https://github.com/data-x-api/xiaohongshu-api)、[公众号和微信](https://github.com/data-x-api/wechat-api)、[视频号](https://github.com/data-x-api/wechat-channels-api)、[微博](https://github.com/data-x-api/weibo-api)、[B站](https://github.com/data-x-api/bilibili-api)、[知乎](https://github.com/data-x-api/zhihu-api)、[快手](https://github.com/data-x-api/kuaishou-api)、[AI 回答](https://github.com/data-x-api/ai-answers-api)、[电商](https://github.com/data-x-api/ecommerce-data-api)、[TikTok](https://github.com/data-x-api/tiktok-api)、[X（推特）](https://github.com/data-x-api/x-twitter-api)、[YouTube](https://github.com/data-x-api/youtube-api)、[Reddit](https://github.com/data-x-api/reddit-api)、[Instagram](https://github.com/data-x-api/instagram-api)
- [全部教程和问答](https://github.com/data-x-api/dataxapi/tree/main/docs/zh)

## License

MIT

<sub>接口和价格取自 DataXAPI 的目录 d47997e3f68b38b0、价格版本 197；以 [dataxapi.com/zh/apis](https://dataxapi.com/zh/apis/?ref=gh-ad-library-api) 为准。</sub>
