# Paper Daily

项目每天按建筑史与遗产保护研究方向检索论文，生成中文摘要，经 GitHub Pages 发布。每日论文和会议论文分别保存。

## 你需要配置什么

| 配置 | 必须吗 | 说明 |
| --- | --- | --- |
| GitHub Pages | 必须 | 不开启就看不到网页 |
| 研究方向 | 建议配置 | 不配置会使用仓库自带示例方向 |
| 模型 API Key | 可选但推荐 | 不配置也能抓论文，但摘要会比较基础 |
| 其他运行参数 | 可不配置 | 默认值已经可以直接使用 |

## 第 1 步：Fork 或上传项目

把这个项目 Fork 到你的 GitHub 账号，或者上传到你自己的仓库。

下面假设你的仓库地址是：

```text
https://github.com/你的用户名/你的仓库名
```

## 第 2 步：开启 GitHub Pages

进入你的仓库页面，依次打开：

```text
Settings -> Pages -> Build and deployment -> Source
```

把 `Source` 选择为：

```text
GitHub Actions
```

保存后，网页会由 Actions 自动发布。

运行成功后，你可以在这里看到访问链接：

```text
Settings -> Pages
```

链接通常长这样：

```text
https://你的用户名.github.io/你的仓库名/
```

例如这个仓库对应的形式是：

```text
https://Futuresxy.github.io/paper-daily/
```

## 更新、补抓与恢复

在 [Paper Daily](https://github.com/xinling7777777/paper-daily/actions/workflows/paper-daily.yml) 选择 **Run workflow**，分支选 `main`。`lookback_days` 默认为 7 天。超过 14 天时，OpenAlex 和 Crossref 会分段查询。回看天数限定检索范围，实际入库数量还受来源限流、相关性筛选和单次新增上限影响。

每次采集先读取 `main` 的两份 JSON。校验通过后，工作流将它们一起提交到 `web/data/`，再发布网页。每份文件达到篇数或体积上限时会裁剪，历史版本可从 Git 提交中找回。自动部署由 Paper Daily 负责，请勿用手动 Jekyll 任务替代。

- 数据源全部失败、研究配置无法读取或校验未通过时，旧版网站会保留。部分来源报错时，查看运行记录的警告和 JSON 里的 `stats.source_stats`。
- 遇到停更时，先打开 [Actions](https://github.com/xinling7777777/paper-daily/actions) 查看 Fork 提示和最后运行时间，再检查 Paper Daily 的启用状态。重新启用后手动回看缺失天数，按需增加一天交叠。
- 恢复历史记录时，在 [数据目录](https://github.com/xinling7777777/paper-daily/tree/main/web/data) 的提交历史中选择同一版本的两个文件。先核对差异，再恢复并手动运行。仅修改数据或 Markdown 文件不会自动触发采集。

## 第 3 步：配置研究方向

本仓库读取仓库所有者创建、保持开启的 [Research Interests](https://github.com/xinling7777777/paper-daily/issues/1) 配置。更新研究方向时，编辑原 Issue 即可。以下创建步骤供首次配置参考。

1. 打开仓库的 `Issues`。
2. 点击 `New issue`。
3. 选择 `Research Interests` 模板。
4. 修改 JSON 里的 `name`、`description`、`keywords`、`arxiv_categories`。
5. Issue 标题保持为 `Research Interests`。
6. 点击提交。

一个方向大概长这样：

```json
{
  "id": "llm_quantization",
  "name": "大模型低精度量化",
  "description": "关注 LLM 量化、低比特推理、KV cache 量化和推理性能优化。",
  "keywords": [
    "LLM quantization",
    "low-bit quantization",
    "INT4",
    "FP8",
    "KV cache quantization"
  ],
  "arxiv_categories": ["cs.CL", "cs.LG", "cs.AI"]
}
```

新手建议：

- `keywords` 尽量写英文，因为 arXiv 论文标题和摘要主要是英文。
- 每个方向先写 5 到 10 个关键词即可。
- 不确定分类时，可以先用 `cs.CL`、`cs.LG`、`cs.AI`。

### 配置论文来源

当前每日论文源包括 OpenAlex、Crossref、Semantic Scholar 和 arXiv。下面保留原项目的配置示例。

- `arxiv`：arXiv API，适合预印本。
- DBLP 会议题录：ISCA、MICRO、HPCA、ASPLOS、MLSys、EuroSys。

仅使用 arXiv 的最小配置示例

```json
{
  "sources": [
    { "type": "arxiv", "name": "arXiv" }
  ],
  "topics": []
}
```

如果以后要扩展普通论文来源，可以按需追加这些可选来源：

- `openalex`：OpenAlex Works API，覆盖论文、会议、期刊和机构元数据。
- `crossref`：Crossref Works API，适合 DOI 和期刊/会议元数据。
- `semantic_scholar`：Semantic Scholar Graph API，适合补充摘要、开放 PDF 和引用相关元数据。
- `google_scholar_serpapi`：通过 SerpApi 的 Google Scholar API 搜索，需要 `SERPAPI_API_KEY`。
- `feed`：RSS/Atom，自定义期刊、实验室主页或代理服务。

### 会议论文来源

本仓库按研究方向配置的会议源检索。以下为上游项目的 DBLP 示例。

- 体系结构：ISCA、MICRO、HPCA、ASPLOS
- 机器学习系统和系统：MLSys、EuroSys

默认只抓本年和去年两个会议年。会议论文通常一年更新一次，DBLP 录入也可能比官网发布时间晚一些，所以默认会覆盖最近两届。

已归档的会议论文跨年保留。采集程序会复用已有的会议年份数据。

会议源会先从 DBLP 获取题录、作者、DBLP 链接以及可用的 DOI/出版社链接。对筛选后的会议论文，系统会再按标题依次查询 arXiv、OpenAlex 和 Crossref；如果标题能可靠匹配且来源提供摘要，就回填摘要、PDF 链接和分类，再进入中文分析流程。没有找到摘要的会议论文不会默认让模型凭标题猜创新点。Semantic Scholar 默认不再参与自动搜索，避免频繁 429；如确实需要，可显式开启。

网页从 `web/data/papers.json` 读取每日论文，从 `web/data/conference_papers.json` 读取会议论文。两个文件独立计算上限。

如果你想在 Issue 里继续追加自己的会议，可以在 JSON 里加 `conference_sources.additional_venues`，默认会议不会被覆盖：

```json
{
  "conference_sources": {
    "additional_venues": [
      {
        "id": "pldi",
        "name": "PLDI",
        "group": "programming languages",
        "dblp_toc_patterns": ["db/conf/pldi/pldi{year}.bht"]
      }
    ]
  },
  "topics": [
    {
      "id": "compiler_systems",
      "name": "编译器系统",
      "description": "关注编译器优化、运行时系统和机器学习系统编译。",
      "keywords": ["compiler optimization", "runtime system", "machine learning compiler"],
      "arxiv_categories": ["cs.PL", "cs.DC"]
    }
  ]
}
```

如果你只想使用自己定义的会议源，可以设置：

```json
{
  "conference_sources": {
    "include_default_venues": false,
    "venues": [
      {
        "id": "pldi",
        "name": "PLDI",
        "group": "programming languages",
        "dblp_toc_patterns": ["db/conf/pldi/pldi{year}.bht"],
        "years": [2026, 2025]
      }
    ]
  },
  "topics": []
}
```

注意：`topics` 不能留空，实际使用时至少保留一个研究方向。

#### 自定义论文网站或期刊网站

推荐优先使用网站提供的 RSS、Atom、OAI、API 或“最新文章订阅”链接，然后配置成 `feed`：

```json
{
  "sources": [
    {
      "type": "feed",
      "name": "Nature Machine Intelligence",
      "url": "https://www.nature.com/natmachintell.rss"
    },
    {
      "type": "feed",
      "name": "自定义实验室论文",
      "url": "https://example.edu/lab/publications.atom"
    }
  ],
  "topics": []
}
```

`feed` 支持 RSS 和 Atom。它适合：

- 期刊 RSS/Atom。
- 会议或 workshop 的 accepted papers feed。
- 实验室、个人主页、机构仓库的论文订阅源。
- 你自己搭建的中转服务，把任意论文网站转换成 RSS/Atom。

如果目标网站只有普通 HTML 页面、需要浏览器渲染、验证码、搜索表单或复杂分页，当前采集器不会直接爬网页。更稳妥的做法是：用网站官方 API/RSS；或自己写一个小的代理服务，把它转换成 RSS/Atom 后再接入 `feed`。

#### 需要登录或 Token 的网站

不要把账号、密码、Cookie、Token 直接写进 Issue JSON 或 `config/interests.json`。这些配置会进入仓库历史或 Issue 页面，不安全。

对于需要认证的 RSS/Atom/API 代理，先在仓库中添加 Secrets：

```text
Settings -> Secrets and variables -> Actions -> Secrets -> New repository secret
```

常用两种方式：

1. Bearer Token：

添加 Secret：

| Name | Secret |
| --- | --- |
| `CUSTOM_FEED_BEARER_TOKEN` | 你的访问 Token |

然后在 `sources` 中引用这个 Secret 的环境变量名：

```json
{
  "sources": [
    {
      "type": "feed",
      "name": "Private Paper Feed",
      "url": "https://example.com/private/feed.xml",
      "bearer_token_env": "CUSTOM_FEED_BEARER_TOKEN"
    }
  ],
  "topics": []
}
```

采集器请求时会自动加：

```text
Authorization: Bearer <CUSTOM_FEED_BEARER_TOKEN>
```

2. 自定义 HTTP Headers：

添加 Secret：

| Name | Secret |
| --- | --- |
| `CUSTOM_FEED_HEADERS` | `{"X-API-Key":"你的 key"}` |

然后配置：

```json
{
  "sources": [
    {
      "type": "feed",
      "name": "Authenticated Journal Feed",
      "url": "https://example.com/feed.xml",
      "headers_env": "CUSTOM_FEED_HEADERS"
    }
  ],
  "topics": []
}
```

`CUSTOM_FEED_HEADERS` 必须是 JSON object。也可以包含 Cookie，但不推荐长期依赖 Cookie；Cookie 容易过期，也可能违反目标网站规则。更建议使用官方 API Token 或你自己的代理服务。

#### Google Scholar

Google Scholar 没有稳定官方公开 API，不建议直接爬网页。直接爬 Google Scholar 往往会遇到验证码、封 IP、HTML 结构变化和服务条款风险。

如果确实需要 Google Scholar，有两个推荐方式：

1. 使用 SerpApi：

添加 Secret：

| Name | Secret |
| --- | --- |
| `SERPAPI_API_KEY` | 你的 SerpApi Key |

然后在 `sources` 中启用：

```json
{
  "sources": [
    {
      "type": "google_scholar_serpapi",
      "name": "Google Scholar"
    }
  ],
  "topics": []
}
```

2. 使用第三方或自建服务转成 RSS/Atom：

```json
{
  "sources": [
    {
      "type": "feed",
      "name": "Google Scholar Proxy Feed",
      "url": "https://example.com/google-scholar-feed.xml"
    }
  ],
  "topics": []
}
```

#### 访问失败时的行为

每个来源独立运行。某个来源出现超时、429、503、认证失败或格式错误时，会记录 warning 和 `stats.source_stats`，但不会让整个采集流程崩溃。

如果所有来源都失败，并且已有历史论文数据，系统会保留已有数据，避免网页被清空。

可选的 Actions Variables / Secrets：

| Name | 示例 | 说明 |
| --- | --- | --- |
| `PAPER_SOURCES` | `arxiv,openalex,crossref` | 未在 JSON 配置 `sources` 时使用的默认来源 |
| `CONTACT_EMAIL` | `you@example.com` | 提供给 OpenAlex/Crossref 的联系邮箱，进入 polite pool |
| `CROSSREF_EMAIL` | `you@example.com` | 只给 Crossref 使用的邮箱 |
| `OPENALEX_EMAIL` | `you@example.com` | 只给 OpenAlex 使用的邮箱 |
| `SEMANTIC_SCHOLAR_API_KEY` | `...` | Semantic Scholar API Key；默认不会使用，需同时设置 `ENABLE_SEMANTIC_SCHOLAR=true` |
| `SERPAPI_API_KEY` | `...` | 启用 `google_scholar_serpapi` 时需要 |
| `CUSTOM_FEED_HEADERS` | `{"X-API-Key":"..."}` | 自定义 feed/API 代理需要额外 HTTP headers 时使用，建议配置为 Secret |
| `CUSTOM_FEED_BEARER_TOKEN` | `...` | 自定义 feed/API 代理需要 Bearer Token 时使用，建议配置为 Secret |
| `MAX_NEW_PAPERS` | `50` | 每次运行最多新增展示的论文数，避免每天论文过多 |
| `MAX_STORED_PAPERS` | `3000` | 每日论文保留上限 |
| `MAX_NEW_CONFERENCE_PAPERS` | `50` | 每次运行最多新增进入顶会精品库的会议论文数 |
| `MAX_STORED_CONFERENCE_PAPERS` | `1000` | 会议论文保留上限 |
| `MAX_SUMMARIES` | `20` | 每次最多调用模型生成中文摘要的论文数 |
| `MAX_DATA_BYTES` | `67108864` | 单个数据文件上限 64 MiB |
| `MAX_PER_TOPIC` | `30` | 每个研究方向的检索参数。不同数据源的分次查询、合并和去重会影响实际返回数量 |
| `MIN_PAPER_SCORE` | `0.08` | 有摘要论文的最低相关性分数 |
| `MIN_TITLE_ONLY_SCORE` | `0.18` | 只有标题、缺少摘要论文的最低相关性分数 |
| `MIN_CONFERENCE_SCORE` | `0.18` | 会议题录没有关键词命中时的最低相关性分数 |
| `LLM_SUMMARIZE_CONFERENCE` | `true` | 是否对已有摘要的会议论文调用模型；缺摘要的 DBLP 题录仍不会默认调用 |
| `LLM_SUMMARIZE_TITLE_ONLY` | `false` | 是否对缺少摘要的论文调用模型；默认关闭，避免标题猜测 |
| `SOURCE_DELAY_SECONDS` | `3` | 非 arXiv 来源的 topic 请求间隔 |
| `DBLP_DELAY_SECONDS` | `5` | 不同 DBLP 会议源之间的请求间隔 |
| `DBLP_PATTERN_DELAY_SECONDS` | `3` | 同一会议不同 DBLP TOC pattern 之间的请求间隔 |
| `DBLP_RETRIES` | `3` | DBLP 临时错误的最大尝试次数 |
| `MAX_PER_CONFERENCE` | `1000` | 每个 DBLP TOC 最多读取的题录数 |
| `ARXIV_QUERY_MODE` | `keyword` | `keyword` 默认只按关键词抓取，避免分类宽搜淹没相关论文；`broad` 用关键词或分类的单次宽查询；`strict` 使用关键词和分类同时匹配 |
| `ARXIV_SORT_BY` | `lastUpdatedDate` | arXiv 排序字段，默认按最近更新，能捕获当天修订的论文 |
| `ARXIV_EXPAND_CATEGORY_SEARCH` | `false` | 是否在主查询之外再按相关分类追加一次查询；默认关闭以降低 arXiv 429 风险 |
| `ARXIV_CATEGORY_MAX_RESULTS` | `10` | 每个方向额外按 arXiv 分类抓取的最大数量 |
| `MIN_DAILY_PAPERS` | `8` | 当当天时间窗内 arXiv 论文不足时，至少从最近候选中补足的每日论文数量；设为 `0` 可关闭 |
| `DAILY_BACKFILL_DAYS` | `14` | arXiv 每日不足时允许回看最近多少天的候选论文 |
| `MAX_CONFERENCE_ABSTRACT_ENRICHMENTS` | `50` | 每次最多对多少篇会议候选论文按标题补摘要 |
| `CONFERENCE_ABSTRACT_SOURCES` | `arxiv,openalex,crossref` | 顶会论文摘要回填来源顺序；默认不使用 Semantic Scholar |
| `ENABLE_SEMANTIC_SCHOLAR` | `false` | 是否允许 `semantic_scholar` 出现在论文/会议摘要搜索链路中 |
| `CONFERENCE_ABSTRACT_DELAY_SECONDS` | `3` | 会议论文标题查询之间的间隔，避免请求过密 |
| `CONFERENCE_ABSTRACT_SEARCH_RESULTS` | `5` | 每个外部来源按标题返回的候选数量 |
| `MAX_CONFERENCE_ARXIV_ENRICHMENTS` | `50` | 旧变量名，未设置 `MAX_CONFERENCE_ABSTRACT_ENRICHMENTS` 时作为兼容值 |
| `CONFERENCE_ARXIV_DELAY_SECONDS` | `3` | 旧变量名，未设置 `CONFERENCE_ABSTRACT_DELAY_SECONDS` 时作为兼容值 |
| `CONFERENCE_ARXIV_SEARCH_RESULTS` | `5` | 旧变量名，未设置 `CONFERENCE_ABSTRACT_SEARCH_RESULTS` 时作为兼容值 |
| `ARXIV_RETRY_THROTTLED` | `false` | arXiv 返回 429/503 时默认快速跳过并使用其它来源；设为 `true` 会按退避策略等待重试 |
| `ARXIV_RETRIES` | `4` | arXiv 对非 429/503 临时错误的最大尝试次数 |

## 第 4 步：配置模型 API Key！！！！翻译主要看这一步！！

不配置 API Key 也能运行；配置后中文摘要质量会更好。

进入：

```text
Settings -> Secrets and variables -> Actions -> Secrets -> New repository secret
```

如果你用 DeepSeek，添加：

| Name | Secret |
| --- | --- |
| `DEEPSEEK_API_KEY` | 你的 DeepSeek API Key |

如果你用 OpenAI，添加：

| Name | Secret |
| --- | --- |
| `OPENAI_API_KEY` | 你的 OpenAI API Key |

如果你用其他 OpenAI-compatible 服务，添加：

| Name | Secret |
| --- | --- |
| `LLM_API_KEY` | 你的服务商 API Key |

如果你需要指定模型或服务地址，再到：

```text
Settings -> Secrets and variables -> Actions -> Variables -> New repository variable
```
请针对你使用的模型服务配置
| Name | 示例 |
| --- | --- |
| `LLM_BASE_URL` | `https://api.deepseek.com/v1` |
| `LLM_MODEL` | `deepseek-v4-pro` |

只用 DeepSeek 或 OpenAI 的默认地址时，可以不填这两个变量。

## 第 5 步：第一次手动运行

进入：

```text
Actions -> Paper Daily -> Run workflow
```

第一次建议保持默认：

```text
lookback_days = 7
```

这表示第一次先拉取最近 7 天的相关论文。

点击绿色的 `Run workflow` 后等待运行完成。成功后，打开你的 GitHub Pages 链接即可查看网页：

```text
https://你的用户名.github.io/你的仓库名/
```

## 之后会自动更新

项目默认每天北京时间 06:00 自动运行一次。

定时采集从上一次成功生成数据的时间开始，新增过少时会检索近期候选论文。GitHub 可能延后启动。

网页里可以查看：

- 当天拉取的新论文
- 本周论文
- 本月论文
- 本周最相关的精选论文
- 按日期回看本周每天拉取的新论文
- 直接点击 `下载 PDF` 保存论文

## 本地预览

如果你想在自己电脑上预览页面：

```bash
python -m http.server 8000 --directory web
```

浏览器打开：

```text
http://localhost:8000
```
