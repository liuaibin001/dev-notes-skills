# AI Crawler Database

Complete reference for all tracked AI crawlers, organized by tier.

---

## Tier 1: Critical for AI Search Visibility (ALLOW)

Crawlers that power AI search products where users actively look for answers. Blocking them directly reduces visibility in AI-generated responses.

### GPTBot

| Field | Value |
|---|---|
| **Operator** | OpenAI |
| **User-Agent** | `GPTBot` |
| **Full UA String** | `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; GPTBot/1.2; +https://openai.com/gptbot)` |
| **Purpose** | Fetches content for ChatGPT web browsing, plugins, and search features. Content may be used to improve OpenAI models. |
| **Impact of Blocking** | Content will NOT appear in ChatGPT Search results or be accessible when users ask ChatGPT to browse the web. Highest-impact AI crawler. |
| **Recommendation** | **ALLOW** -- ChatGPT has 300M+ weekly active users. Blocking removes content from one of the largest AI search surfaces. |

### OAI-SearchBot

| Field | Value |
|---|---|
| **Operator** | OpenAI |
| **User-Agent** | `OAI-SearchBot` |
| **Full UA String** | `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; OAI-SearchBot/1.0; +https://docs.openai.com/bots/overview)` |
| **Purpose** | Specifically powers ChatGPT's search feature. Content accessed is NOT used for model training -- only for live search results. |
| **Impact of Blocking** | Content will not appear in ChatGPT search results even if GPTBot is allowed. |
| **Recommendation** | **ALLOW** -- Search-only crawler with no training implications. No strategic reason to block. |

### ChatGPT-User

| Field | Value |
|---|---|
| **Operator** | OpenAI |
| **User-Agent** | `ChatGPT-User` |
| **Full UA String** | `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; ChatGPT-User/1.0; +https://openai.com/bot)` |
| **Purpose** | Used when a ChatGPT user explicitly asks the model to visit a specific URL. Acts like a browser agent on behalf of the user. |
| **Impact of Blocking** | ChatGPT cannot visit pages when users ask it to read or summarize them. Prevents direct user-initiated traffic. |
| **Recommendation** | **ALLOW** -- Blocking prevents users actively trying to engage with your content through ChatGPT. |

### ClaudeBot

| Field | Value |
|---|---|
| **Operator** | Anthropic |
| **User-Agent** | `ClaudeBot` |
| **Full UA String** | `ClaudeBot/1.0; +https://www.anthropic.com/claude-bot` |
| **Purpose** | Fetches web content for Claude's features including web search, citations, and analysis tools. |
| **Impact of Blocking** | Content will not be accessible to Claude for web search or when users ask Claude to analyze specific URLs. |
| **Recommendation** | **ALLOW** -- Claude is a major AI assistant with growing market share. Blocking reduces AI search footprint. |

### PerplexityBot

| Field | Value |
|---|---|
| **Operator** | Perplexity AI |
| **User-Agent** | `PerplexityBot` |
| **Full UA String** | `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; PerplexityBot/1.0; +https://perplexity.ai/perplexitybot)` |
| **Purpose** | Powers Perplexity's AI search engine, which provides sourced answers with direct citations and links back to source pages. |
| **Impact of Blocking** | Content will not appear in Perplexity search results. Perplexity is one of the best referral traffic sources among AI search products because it always displays source links. |
| **Recommendation** | **ALLOW** -- Drives actual referral traffic and always attributes sources. High-value for publishers and businesses. |

---

## Tier 2: Important for Broader AI Ecosystem (ALLOW)

Crawlers serving large AI platforms or search ecosystems. Allowing them increases content reach.

### Google-Extended

| Field | Value |
|---|---|
| **Operator** | Google |
| **User-Agent** | `Google-Extended` |
| **Purpose** | Controls whether Google uses content for Gemini model training and AI Overviews improvement. **Blocking does NOT affect Google Search rankings or appearance in Google Search results** (controlled by Googlebot). |
| **Impact of Blocking** | Content may not be used for Gemini training or to improve AI Overviews. Content can still appear in AI Overviews based on standard search indexing. |
| **Recommendation** | **ALLOW** -- Blocking provides minimal content protection upside while reducing presence in Google's AI features. |

### GoogleOther

| Field | Value |
|---|---|
| **Operator** | Google |
| **User-Agent** | `GoogleOther` |
| **Purpose** | Used by Google for various non-search-ranking purposes including research, one-off crawls, and AI-related data collection. |
| **Impact of Blocking** | Minimal impact on search rankings. May reduce presence in Google's AI research and experimental features. |
| **Recommendation** | **ALLOW** -- Low risk, moderate potential benefit for AI feature inclusion. |

### Applebot-Extended

| Field | Value |
|---|---|
| **Operator** | Apple |
| **User-Agent** | `Applebot-Extended` |
| **Purpose** | Used by Apple to train and improve Apple Intelligence features, Siri, and Apple's AI products. Separate from standard Applebot (which powers Siri search and Spotlight Suggestions). |
| **Impact of Blocking** | Content may not be used in Apple Intelligence features. Standard Siri and Spotlight functionality is unaffected (controlled by Applebot). |
| **Recommendation** | **ALLOW** -- Apple Intelligence is integrated into all Apple devices (2B+ active devices). |

### Amazonbot

| Field | Value |
|---|---|
| **Operator** | Amazon |
| **User-Agent** | `Amazonbot` |
| **Full UA String** | `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_10_1) AppleWebKit/600.2.5 (KHTML, like Gecko) Version/8.0.2 Safari/600.2.5 (compatible; Amazonbot/0.1; +https://developer.amazon.com/support/amazonbot)` |
| **Purpose** | Indexes content for Alexa answers and Amazon's AI features. |
| **Impact of Blocking** | Content will not appear in Alexa voice responses or Amazon's AI-powered search features. |
| **Recommendation** | **ALLOW** -- Relevant for voice search optimization. Lower priority than Tier 1 but no downside to allowing. |

### FacebookBot

| Field | Value |
|---|---|
| **Operator** | Meta |
| **User-Agent** | `FacebookBot` |
| **Purpose** | Used by Meta for AI features across Facebook, Instagram, WhatsApp, and Meta AI assistant. Link previews on Facebook/Instagram are handled by a different crawler and are unaffected. |
| **Impact of Blocking** | Content may not be accessible to Meta AI. |
| **Recommendation** | **ALLOW** -- Meta AI is embedded in apps with 3B+ combined users. |

---

## Tier 3: Training-Only Crawlers (ALLOW or BLOCK Based on Strategy)

Primarily used for AI model training rather than live search features. Blocking does not affect AI search visibility.

### CCBot

| Field | Value |
|---|---|
| **Operator** | Common Crawl (nonprofit) |
| **User-Agent** | `CCBot` |
| **Full UA String** | `CCBot/2.0 (https://commoncrawl.org/faq/)` |
| **Purpose** | Builds the Common Crawl dataset, used as training data by many AI companies (Google, Meta, Stability AI, others). |
| **Impact of Blocking** | Content will not appear in future Common Crawl datasets. Does NOT affect any live AI search product. |
| **Recommendation** | **CONTEXT-DEPENDENT** -- Allow for maximum long-term AI training presence. Block to control training data usage. No impact on search visibility. |

### anthropic-ai

| Field | Value |
|---|---|
| **Operator** | Anthropic |
| **User-Agent** | `anthropic-ai` |
| **Purpose** | Used by Anthropic for AI safety research and Claude model training. Separate from ClaudeBot (which powers live features). |
| **Impact of Blocking** | Content will not be used for Claude training. Does NOT affect Claude's live search or web browsing features (controlled by ClaudeBot). |
| **Recommendation** | **CONTEXT-DEPENDENT** -- Allow for training presence, block for training data control. No impact on live AI search. |

### Bytespider

| Field | Value |
|---|---|
| **Operator** | ByteDance |
| **User-Agent** | `Bytespider` |
| **Purpose** | Used by ByteDance for various AI products including TikTok's AI features and Doubao (their ChatGPT competitor in China). |
| **Impact of Blocking** | Content will not be used for ByteDance AI products. Minimal impact for Western-market businesses. |
| **Recommendation** | **BLOCK** for most Western businesses (aggressive crawling behavior reported, minimal search visibility benefit). **ALLOW** if targeting Chinese/Asian markets. |

### cohere-ai

| Field | Value |
|---|---|
| **Operator** | Cohere |
| **User-Agent** | `cohere-ai` |
| **Purpose** | Used by Cohere for model training. Cohere powers enterprise AI solutions and the Coral chat product. |
| **Impact of Blocking** | Content will not be used for Cohere model training. Minimal direct consumer-facing impact. |
| **Recommendation** | **CONTEXT-DEPENDENT** -- Low priority. Allow or block based on general training data stance. |
