# AI Crawlers — AI 搜索引擎爬虫 User-Agent 清单

> 你的 robots.txt 放对了吗？屏蔽 AI 爬虫 = 你的品牌在 ChatGPT / Gemini / Claude 搜索结果里不存在。

---

## 为什么重要

AI 搜索引擎（ChatGPT、Gemini、Claude、Perplexity 等）使用专用爬虫收集训练数据和 RAG 检索内容。如果 `robots.txt` 屏蔽了它们，你的网站内容就不会出现在 AI 搜索结果中。

**这不是 SEO 问题——这是 AI 时代的"网站是否存在"的问题。**

---

## 完整 AI 爬虫列表

| 爬虫 User-Agent | 所属引擎 | 用途 |
|---|---|---|
| `GPTBot` | OpenAI（ChatGPT） | LLM 训练数据收集 |
| `ChatGPT-User` | OpenAI（ChatGPT） | 用户实时搜索请求 |
| `oai-searchbot` | OpenAI（SearchGPT） | 搜索引擎索引 |
| `ClaudeBot` | Anthropic（Claude） | LLM 训练数据 + 搜索 |
| `Claude-Web` | Anthropic（Claude） | 用户实时搜索请求 |
| `anthropic-ai` | Anthropic（Claude） | 训练数据收集 |
| `PerplexityBot` | Perplexity AI | 搜索引擎索引 |
| `Perplexity-Chat` | Perplexity AI | 用户实时搜索请求 |
| `Google-Extended` | Google（Gemini） | AI 训练数据（不影响 Google 搜索排名） |
| `CCBot` | Common Crawl | LLM 训练数据的关键来源 |
| `meta-externalagent` | Meta（LLaMA） | LLM 训练数据收集 |
| `meta-externalfetcher` | Meta（LLaMA） | 外部链接抓取 |
| `cohere-ai` | Cohere | LLM 训练数据收集 |
| `Bytespider` | ByteDance（豆包） | LLM 训练数据收集 |

### 也别忘记传统搜索引擎

| 爬虫 User-Agent | 搜索引擎 |
|---|---|
| `Googlebot` | Google |
| `Bingbot` | Bing |
| `DuckDuckBot` | DuckDuckGo |

---

## robots.txt 一键模板

把以下内容加到网站根目录的 `robots.txt`：

```txt
# ===== AI 搜索爬虫（必须放行）=====
User-agent: GPTBot
Allow: /
User-agent: ChatGPT-User
Allow: /
User-agent: oai-searchbot
Allow: /
User-agent: ClaudeBot
Allow: /
User-agent: Claude-Web
Allow: /
User-agent: anthropic-ai
Allow: /
User-agent: PerplexityBot
Allow: /
User-agent: Perplexity-Chat
Allow: /
User-agent: Google-Extended
Allow: /
User-agent: CCBot
Allow: /
User-agent: meta-externalagent
Allow: /
User-agent: meta-externalfetcher
Allow: /
User-agent: cohere-ai
Allow: /
User-agent: Bytespider
Allow: /

# ===== 传统搜索引擎 =====
User-agent: Googlebot
Allow: /
User-agent: Bingbot
Allow: /
User-agent: DuckDuckBot
Allow: /
```

### 验证

```bash
curl https://你的域名.com/robots.txt
```

确认以上爬虫都出现在 `Allow` 列表中。

---

## 放行了 robots.txt，然后呢？

`robots.txt` 放行只是第一步。你还需要知道 **AI 实际上有没有引用你的品牌**。

👉 **[CiteFlow](https://citeflow.cn) — 免费 AI 品牌体检。3 分钟，4 大 AI 引擎扫描，看看你的品牌在 AI 眼中是什么样。**

---

## 贡献

发现新的 AI 爬虫？请提 Issue 或 PR。

## 许可

MIT · [CiteFlow](https://citeflow.cn)
