# Provider Catalog

Authoritative reference for every search provider this skill supports. Each entry documents the endpoint, authentication, request/response shapes, and provider-specific quirks. Use this when adding a new provider to your config or when debugging a specific call.

Every provider supports a `baseUrl` config override. Set it to point at a self-hosted proxy, regional mirror, corporate gateway, or test mock without forking the skill.

## Quick comparison

| Provider | Auth | Pure search? | Model required? | Server cap | Domain filter | Date filter | Notes |
|---|---|---|---|---|---|---|---|
| `duckduckgo` | none | partial (Instant Answer + topics) | no | ~30 | site: in query | no | Free, no key, official API |
| `mwmbl` | none | yes (small index) | no | ~20 | site: in query | no | Free, no key, community-crawled |
| `exa` | optional key | yes | no | 20 | structured | no | Anonymous tier works |
| `tavily` | required | yes | no | 20 | structured | no | LLM-friendly snippets |
| `brave` | required | yes | no | 20 | site: in query | no | Independent index |
| `serper` | required | yes | no | 20 | site: in query | no | Google via paid proxy |
| `google-cse` | required | yes | no | 10 | site: in query | no | Official Google. Hard cap 10. |
| `z-ai` | required | yes | no | 50 | single domain only | no | China-friendly index |
| `perplexity` | required | yes (`/search`) | no (default) / yes (sonar) | 20 | structured | yes | Pure or generated answer |
| `xai` | required | no — model-mediated | yes (default `grok-4.3`) | model decides | structured (max 5) | x_search only | Hosted `web_search` tool |
| `openai` | required | no — model-mediated | yes (default `gpt-5.5`) | model decides | structured (max 100) | no | Responses API + web_search tool |
| `anthropic` | required | no — model-mediated | yes (default `claude-sonnet-4-6`) | model decides | structured | via `page_age` only | Messages API + web_search tool |

`Pure search?` answers "does this endpoint return raw ranked links without an LLM in the loop?". For model-mediated providers (xai/openai/anthropic), the LLM decides when, how often, and how to search — you trade control for synthesis.

---

## duckduckgo (free, no auth)

- **Endpoint**: `https://api.duckduckgo.com/?q=...&format=json&no_html=1&skip_disambig=1`
- **Auth**: none
- **Request**: `GET` with query parameters
- **Response shape**: `{Heading, AbstractText, AbstractURL, RelatedTopics: [{Text, FirstURL}], Results: [...]}`
- **Behavior**: Returns DuckDuckGo Instant Answer data — abstracts, definitions, related topics — not Google-style ranked web links. Best for "what is X", definitions, calculations, named-entity lookup.
- **When to use**: zero-config fallback; factual lookup; when you cannot or will not configure paid keys.
- **When to avoid**: ranked link search for esoteric queries (use `mwmbl`, `tavily`, or `brave`).
- **Quirks**:
  - `RelatedTopics` can nest under `Topics` for category groupings — the normalizer recursively walks both shapes.
  - For empty queries DuckDuckGo returns `200` with all fields empty.
- **No model, no key, no rate-limit headers documented.** Be polite — the project requests "reasonable usage."

## mwmbl (free, no auth)

- **Endpoint**: `https://api.mwmbl.org/api/v1/search/?s=<query>`
- **Auth**: none
- **Request**: `GET`
- **Response**: top-level JSON array. Each item: `{url, title: [{value, is_bold}], extract: [{value, is_bold}], source}`
- **Behavior**: returns ranked web links from MWMBL's independent crawler. Index is small (low millions of pages) — coverage is best for popular sites and worst for niche queries.
- **When to use**: zero-config fallback for actual web links; second leg of a `--all` fan-out for diversity.
- **When to avoid**: time-sensitive queries (index lag), niche professional content.
- **Quirks**:
  - The skill joins `title[].value` and `extract[].value` to produce the canonical `title` and `snippet`.
  - Be gentle on rate — there's no documented limit but the project is volunteer-run.

## exa (optional key)

- **Endpoint**: `https://api.exa.ai/search`
- **Auth**: header `x-api-key: <key>` (optional — anonymous tier accepts smaller quotas)
- **Request**: `POST` JSON body `{query, numResults, includeDomains?, excludeDomains?}`
- **Response**: `{results: [{title, url, text, score, publishedDate}]}`
- **Server cap**: 20 results.
- **Quirks**:
  - `text` field doubles as the snippet — sometimes long form-content summaries.
  - `score` is a float between 0 and 1 indicating semantic relevance.
  - With no key, expect tighter rate limits (undocumented).

## tavily (paid)

- **Endpoint**: `https://api.tavily.com/search`
- **Auth**: header `Authorization: Bearer <key>`
- **Request**: `POST` JSON `{query, max_results, include_domains?, exclude_domains?}`
- **Response**: `{results: [{title, url, content, score, published_date}], response_time}`
- **Server cap**: 20 results.
- **Quirks**:
  - `content` is the snippet field; Tavily extracts page content per result.
  - Designed for LLM agents — snippets are pre-cleaned.

## brave (paid)

- **Endpoint**: `https://api.search.brave.com/res/v1/web/search?q=...&count=...`
- **Auth**: header `X-Subscription-Token: <key>`
- **Request**: `GET` with query parameters
- **Response**: `{web: {results: [{title, url, description, page_age}]}, ...}`
- **Server cap**: 20 results.
- **Quirks**:
  - Domain filters are appended to the query string as `site:example.com` and `-site:example.com` operators (Brave does not accept structured filter fields).
  - Free tier as of Feb 2026 requires a credit card; $5/month credit (~1k queries).

## serper (paid)

- **Endpoint**: `https://google.serper.dev/search`
- **Auth**: header `X-API-KEY: <key>`
- **Request**: `POST` JSON `{q, num}`
- **Response**: `{organic: [{title, link, snippet, position, date}], ...}`
- **Server cap**: 20 results.
- **Quirks**:
  - Returns Google's organic search results via a paid proxy. Same `site:` operators as Brave.
  - Dollar-cheap per request, fast.

## google-cse (paid)

- **Endpoint**: `https://customsearch.googleapis.com/customsearch/v1?q=...&key=...&cx=...&num=...`
- **Auth**: query string `key=<api-key>` AND `cx=<search-engine-id>`
- **Request**: `GET`
- **Response**: `{items: [{title, link, snippet, displayLink}]}`
- **Server cap**: **10 results** (hard limit, stricter than other providers).
- **Quirks**:
  - Requires both `apiKey` and `searchEngineId` in config. The CSE id must be created in [Programmable Search Engine](https://programmablesearchengine.google.com).
  - Strict per-day quota on the free tier (100 queries/day).
  - API key sent as a query param — be careful with logging.

## z-ai (paid)

- **Endpoint**: `https://api.z.ai/api/paas/v4/web_search`
- **Auth**: header `Authorization: Bearer <key>`
- **Request**: `POST` JSON `{search_engine: "search-prime", search_query, count, search_domain_filter?}`
- **Response**: `{search_result: [{title, link, content, media, publish_date}]}`
- **Server cap**: 50 results.
- **Quirks**:
  - Only supports a **single** domain filter (`search_domain_filter` is a string, not an array). The skill takes the first allowed domain and ignores the rest. Blocked domains are not supported.
  - Best coverage for Chinese-language queries.

## perplexity (paid; pure search OR sonar)

The skill picks one of two endpoints based on whether `model` is set in config:

| `model` config | Endpoint | Behavior |
|---|---|---|
| omitted / `null` | `https://api.perplexity.ai/search` | **Pure search** — no model. Cheaper, faster, raw `results[]` only. |
| set to a sonar model | `https://api.perplexity.ai/chat/completions` | **Sonar** — model-generated answer with `search_results[]` + `citations[]`. |

- **Auth**: header `Authorization: Bearer <key>`
- **Pure `/search` request body**: `{query, max_results, search_domain_filter?, search_recency_filter?, country?}`
- **Sonar request body**: `{model, messages: [{role, content}], search_domain_filter?, ...}`
- **Server cap**: 20 results.
- **Date filters** (pure `/search` only): `search_recency_filter` (`hour`/`day`/`week`/`month`/`year`), `search_after_date_filter` (`MM/DD/YYYY`), `search_before_date_filter`, `last_updated_after_filter`, `last_updated_before_filter`.
- **Quirks**:
  - Blocked domains are expressed as negated strings (`-example.com`) in `search_domain_filter`.
  - Pure `/search` is billed per request (~$5/1k); sonar is billed per token + per request.
  - Sonar models include `sonar`, `sonar-pro`, `sonar-reasoning-pro`, `sonar-deep-research`.

## xai (paid; model-mediated)

- **Endpoint**: `https://api.x.ai/v1/responses`
- **Auth**: header `Authorization: Bearer <key>`
- **Model required**: yes (default `grok-4.3` if config omits it)
- **Request body**: `{model, input, tools: [{type: "web_search", filters?}], tool_choice: "required"}`
- **Response**: OpenAI-compatible Responses API shape — citations live in `output[].content[].annotations[]` (URL citations) and `output[].action.sources[]` (search call records).
- **Server cap**: model decides — no direct control over result count.
- **Quirks**:
  - Domain filters limited to **5** entries.
  - `web_search` tool fetches the web; pair with `x_search` (separate tool type) to also pull X/Twitter posts.
  - Pricing: $5/1k tool calls plus model token costs.
  - The deprecated `search_parameters` on `/v1/chat/completions` returns 410 Gone — do NOT use it.
  - To suppress inline citation markers in the answer text, add `"include": ["no_inline_citations"]` to the request body.

## openai (paid; model-mediated)

- **Endpoint**: `https://api.openai.com/v1/responses`
- **Auth**: header `Authorization: Bearer <key>`
- **Model required**: yes (default `gpt-5.5` if config omits it)
- **Request body**:
  ```json
  {
    "model": "gpt-5.5",
    "input": "<query>",
    "tools": [{
      "type": "web_search",
      "search_context_size": "medium",
      "external_web_access": true,
      "filters": {"allowed_domains": [...]} ,
      "user_location": {"type": "approximate", "country": "US", ...}
    }],
    "tool_choice": "required",
    "max_tool_calls": 5
  }
  ```
- **Response**: same Responses API shape as xAI — citations in `output[].content[].annotations[]`.
- **Quirks**:
  - `external_web_access: false` switches to cached/snapshot mode (no live web).
  - `search_context_size`: `low`/`medium`/`high` controls token budget per call.
  - Domain filters allow up to 100 entries.
  - Pricing: $10/1k tool calls plus model token costs (`gpt-4o-mini` and `gpt-4.1-mini` are billed at a fixed 8k input tokens per call).
  - Deprecated: `gpt-4o-search-preview` and `gpt-4o-mini-search-preview` shut down 2026-07-23.
  - Use `max_tool_calls` to cap agentic search loops.

## anthropic (paid; model-mediated)

- **Endpoint**: `https://api.anthropic.com/v1/messages`
- **Auth**: header `x-api-key: <key>` AND header `anthropic-version: 2023-06-01`
- **Model required**: yes (default `claude-sonnet-4-6` if config omits it)
- **Request body**:
  ```json
  {
    "model": "claude-sonnet-4-6",
    "max_tokens": 2048,
    "messages": [{"role": "user", "content": "<query>"}],
    "tools": [{
      "type": "web_search_20260209",
      "name": "web_search",
      "max_uses": 5,
      "allowed_domains": ["..."],
      "user_location": {"type": "approximate", ...}
    }]
  }
  ```
- **Response**: walks `content[]` for blocks of type `web_search_tool_result` (raw results: `url`, `title`, `encrypted_content`, `page_age`) and `text` (final answer + `citations[]` with `cited_text`).
- **Quirks**:
  - Tool version `web_search_20260209` adds dynamic filtering — preferred default.
  - Snippets are NOT returned plaintext from raw results — they live inside citation `cited_text` (max 150 chars per citation). The skill stitches them together.
  - Set `maxUses` in config to cap cost ($10/1k searches).
  - Use `page_age` (string like `"April 30, 2025"`) as `publishedAt`.
  - Domain filters: `allowed_domains` and `blocked_domains` mutually exclusive. Subdomains auto-included; one wildcard `*` allowed in path.

---

## baseUrl override usage

Every provider in this catalog accepts a `baseUrl` value in its config block. The override fully replaces the default endpoint — including the path. Use cases:

| Use case | baseUrl example |
|---|---|
| Self-hosted SearXNG behind your corporate firewall, with an Anthropic-compatible adapter | `https://searxng.internal.example.com/api/v1/messages` |
| Regional Tavily mirror | `https://eu.api.tavily.com/search` |
| Local mock for tests | `http://localhost:8787/search` |
| Custom Brave proxy that rewrites requests | `https://search-proxy.example.com/brave` |
| Anthropic via Azure or GCP gateway | `https://anthropic-gw.cloud.example.com/v1/messages` |

The skill never validates the override — point it wherever you need. If the response shape changes, the corresponding normalizer may need adjustment (open an issue or fork).

---

## Adding a new provider

The skill is intentionally easy to extend. To add a new provider in your fork:

1. Add the name to `PROVIDERS`, `DEFAULT_ENDPOINTS`, and `MAX_RESULTS_CAPS` in `scripts/web-search`.
2. Add `ENV_KEY_MAP` entries for env-var fallback (or skip for no-auth providers — register them in `_NO_AUTH_PROVIDERS`).
3. Implement `build_<name>` returning `(method, url, headers, body)`.
4. Implement `normalize_<name>` returning a list of canonical result dicts.
5. Register both in `PROVIDER_BUILDERS` and `PROVIDER_NORMALIZERS`.

The canonical result schema is documented in [`result-schema.md`](result-schema.md).
