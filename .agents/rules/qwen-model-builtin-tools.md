# Qwen Model Built-in Tools (Harness Tools)

Reference for the built-in **Harness tools** in Qwen models offered via the QwenCloud **Token Plan**: server-side capabilities (web search, code interpreter, web scraping, two image-search tools) that the model invokes itself. Applicable to **Token Plan only, not Coding Plan**. Source: [Use built-in model tools](https://docs.qwencloud.com/token-plan/best-practices/built-in-tools.md) — page retitled from "Integrate Harness tools"; re-verified 2026-12-24.

**Whether these tools can fire at all depends on the client's API shape, not on the model alone.** Automatic invocation requires a **Responses-API** client; a Chat-Completions-only client cannot trigger them. Establish the API shape before making any containment claim — see [Security consequence](#security-consequence-the-clients-api-shape-decides-whether-denies-contain-these-tools).

## Tool overview

| Tool                 | What it does                                                                                                                       |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Web search           | Retrieves information from the internet and generates answers based on search results.                                             |
| Code interpreter     | Writes and runs Python code in a sandbox environment — e.g. mathematical calculations, data analysis.                              |
| Web scraping         | Accesses a specified URL and extracts its content to give the model the information it needs.                                       |
| Reverse image search | Searches for visually similar images from an input image — finding similar products, visual content tracing.                        |
| Text-to-image search | Searches for relevant images from text descriptions — visual Q&A, image recommendation.                                            |

## Model support

The page **no longer publishes a per-model matrix**. Its current "Supported
models" section is one sentence (verbatim, re-verified 2026-12-24):

> Choose a Token Plan model that supports the Responses API. The available tools
> vary by model.

Two conditions therefore gate support: the **plan** (Token Plan) and
**Responses-API support** in the chosen model. Confirm both per model before
relying on a tool being present or absent.

Historical snapshot — the matrix this file recorded when verified 2026-09-05
(Personal Edition; Team Edition identical). **No longer vendor-published; do not
treat as current:**

| Model         | Supported tools                                                    |
| ------------- | ------------------------------------------------------------------ |
| qwen3.8-max   | All five tools                                                     |
| qwen3.8-flash | All five tools                                                     |
| qwen3.7-max   | Web search, code interpreter, web scraping (no image-search tools) |
| qwen3.7-plus  | All five tools                                                     |

## Pricing and activation

- **Billing:** per successful invocation. Current wording scopes the Credits path
  by region — "In Singapore, Token Plan deducts Credits for each successful tool
  invocation" — with pay-as-you-go keys billed per the regional
  [built-in tool rates](https://docs.qwencloud.com/developer-guides/getting-started/pricing#built-in-tools).
- **Activation: requires a Responses-API client.** Verbatim (re-verified
  2026-12-24):

  > Use an AI coding tool that sends requests through the Responses API. Select a
  > supported model and ask a question. The model calls the appropriate built-in
  > tool when needed. **Clients that only use Chat Completions cannot trigger
  > these tools automatically.**

  The "Activation: none" wording this file carried from 2026-09-05 is
  **superseded**. That reading made the tools unconditional on model selection
  alone, which the current page contradicts.

## Security consequence: the client's API shape decides whether denies contain these tools

**Raised in review on
[intel-agency/agent-context#29](https://github.com/intel-agency/agent-context/pull/29)
(2026-12-24), then corrected the same day against the vendor page.** *When* a
client can reach these tools, a permission map does not gate them — the work
happens server-side:

| Client-side guardrail | What it still gates | What it no longer gates |
| --- | --- | --- |
| `websearch: deny` | the client's own web-search tool | the model's server-side **Web search** |
| `webfetch: deny` | the client's own fetch tool | the model's server-side **Web scraping** |
| `bash: deny` | client shell execution | the model's server-side **Code interpreter** (Python in a provider sandbox) |

That table is **conditional**. It applies only to clients that can trigger the
tools, which the vendor gates on the API shape:

| Client API shape | Auto-triggers Harness tools? | How server-side search is reached |
| --- | --- | --- |
| Responses | **Yes** | the model calls the built-in tool when needed |
| Chat Completions only | **No** — vendor states this explicitly | request opt-in: `enable_search: true` + `search_options.search_strategy: agent` or `agent_max` |
| Anthropic-compatible | Not on the Token Plan automatic path | built-in `web_search` must be declared in `tools` |

Sources, all fetched 2026-12-24: [built-in model tools](https://docs.qwencloud.com/token-plan/best-practices/built-in-tools.md),
[Web search](https://docs.qwencloud.com/developer-guides/tool-calling/web-search.md),
[OpenAI responses](https://docs.qwencloud.com/api-reference/chat/openai-responses.md).

### This repo's shipped opencode pins are Chat Completions ⇒ the denies hold

Verified 2026-12-24 against the catalog opencode resolves `alibaba-token-plan`
from (`https://models.dev/api.json`):

- provider `npm` = `@ai-sdk/openai-compatible`; `api` =
  `https://token-plan.maas.qwencloudapi.com/compatible-mode/v1`
- `@ai-sdk/openai-compatible@2.0.55` ships only `/chat/completions` and
  `/completions` endpoint literals in `dist/` — **no `/responses`**. That is a
  property of **that package**, not of the provider: the provider also offers
  `responses` and `messages` via other SDKs — see the correction in the recheck
  log below.

So the `.opencode/opencode.jsonc` pins (`alibaba-token-plan/qwen4-max`,
`alibaba-token-plan/qwen3.8-flash`) ride the **currently-selected**
Chat-Completions path (`recommended_api: chat-completions`), and
`websearch: deny` / `webfetch: deny` on `team-lead` and `team-orchestrator` are
**hard** boundaries against the server-side tools **as selected today**. The custom
`qwencloud` block in the same file is Anthropic-shaped (`@ai-sdk/anthropic`
against `/apps/anthropic/v1`), which the table puts on the declared-in-`tools`
path, not the automatic one.

The conclusion belongs to the *provider path*, not to the agent definition. The
single authoritative re-verify instruction is the **Consequence** paragraph below
— it names the full trigger set and what to check.

**Recheck log — 2026-12-24, coordinator pin `qwen3.8-max` → `qwen4-max`.** Re-fetched
`https://models.dev/api.json`: provider `alibaba-token-plan` still resolves
`npm = @ai-sdk/openai-compatible`, `api = https://token-plan.maas.qwencloudapi.com/compatible-mode/v1`,
and `qwen4-max`, `qwen3.8-max`, `qwen3.8-flash` are all present under it. A model
change within the same provider does not by itself alter the selected endpoint
shape, so the Chat-Completions conclusion carried over. The `dist/`
endpoint-literal finding above was recorded against
`@ai-sdk/openai-compatible@2.0.55`; that package was not locatable in the local
caches at recheck time, so the package-level claim is **carried forward from the
earlier reading, not re-executed** — re-verify it if the provider `npm` or version
ever changes.

**Correction to the framing (same day, raised in review on PR #30).** Saying this
provider is "Chat-Completions-only" is **wrong**. OpenCode's own per-model catalog
(`https://models.opencode.ai/experimental/v2.0/api.json`, fetched 2026-12-24)
lists for `alibaba-token-plan/qwen4-max`:

| API shape | base URL | SDK (`aisdk`) |
| --- | --- | --- |
| `chat-completions` | `…/compatible-mode/v1` | `@ai-sdk/openai-compatible` |
| `responses` | `…/compatible-mode/v1` | `@ai-sdk/openai` |
| `messages` | `…/apps/anthropic/v1` | `@ai-sdk/anthropic` |

with **`recommended_api: "chat-completions"`.** So the endpoint offers all three
shapes, and the denies hold **because OpenCode currently selects
chat-completions** — not because a Responses path is unavailable. The earlier
"ships only `/chat/completions`, no `/responses`" observation is true *of that one
npm package*, and was over-read as a property of the provider.

**Consequence — the authoritative re-verify instruction.** The containment is
**selection-dependent**. Re-verify which API OpenCode actually uses whenever
**any** of these changes: the model pin, the provider config block, either catalog
(`models.dev` or `models.opencode.ai`), or the OpenCode version. Check
**`recommended_api` and the selected `api` entry**, not just the provider's `npm`
— a switch to `responses` would make the server-side tools reachable and soften
`websearch: deny` / `webfetch: deny`. A catalog *recommendation* is not an observed
request: confirming the session's actual choice needs its HTTP session endpoint
or a request-level trace.

### Which defs this discussion is even about

Only defs that express a no-web posture through denies: `team-lead` and
`team-orchestrator` (`webfetch: deny`, `websearch: deny`), plus any
least-privilege worker that denies them. **`orchestrator` is not an example** —
it sets `webfetch: allow` / `websearch: allow`, so there is no deny to bypass.

If a pin ever does move to a Responses-API path, the options below apply, in
order of strength:

1. Select a model **without** Harness-tool support for roles that need a hard
   boundary — confirm per model, since the vendor no longer publishes a matrix.
   "Token Plan only, not Coding Plan" still makes a Coding Plan model the
   documented way out; verify entitlement before relying on it.
2. Confirm with the vendor whether a request-level parameter disables the tools,
   and set it in the provider config. **Unverified — do not assume such a
   parameter exists.**
3. Accept the exception explicitly: treat those agents as *soft* read-only, keep
   the denies, and never rely on them to contain untrusted input.

Never describe a guardrail as hard without first naming the API shape that makes
it hard.

Decision points:

- Which model supports which built-in tool, or Harness-tool cost / plan applicability → this file.
- Whether a given client can trigger them at all (API shape), or whether this repo's pins are contained → this file, "Security consequence".
- Question about the **Qwen Code CLI** (usage, configuration, features) → use the lookup rule in [qwen-code-docs.md](qwen-code-docs.md) instead — different product, different docs site.

## Refreshing this file

- Raw markdown (canonical): append `.md` to the page URL — `https://docs.qwencloud.com/token-plan/best-practices/built-in-tools.md`.
- Docs-wide index: `https://docs.qwencloud.com/llms.txt`.
- **Gzip gotcha:** that index is served **gzip-compressed**. A bare `curl -sS <url> -o llms.txt` writes binary, and `grep`/`head` then silently return nothing — which reads as "no such page" when the page is in fact indexed. Fetch with `curl --compressed`, or `gunzip -c` the saved file before searching.
- **Divergence gotcha:** the rendered HTML can diverge from the raw `.md` export (observed 2026-09-05, e.g. the `qwen3.8-flash` row and the Token-Plan-only note missing from HTML; no longer reproducing as of 2026-09-10) — when re-verifying, fetch the raw `.md` and treat it as canonical.
- **This page changes.** Between 2026-09-05 and 2026-12-24 it was retitled, lost its per-model matrix, and reversed its activation rule (from "none" to "Responses API required"). Re-read the raw `.md` before asserting anything from this file, and treat the 2026-12-24 quotes above as the current baseline.
