# Qwen Model Built-in Tools (Harness Tools)

Reference for the built-in **Harness tools** in Qwen models offered via the QwenCloud **Token Plan**: server-side capabilities (web search, code interpreter, web scraping, two image-search tools) that a supported model invokes on its own — no tool configuration in the coding client. Applicable to **Token Plan only, not Coding Plan**. Source: [Integrate Harness tools](https://docs.qwencloud.com/token-plan/best-practices/built-in-tools.md) (verified 2026-09-05).

## Tool overview

| Tool                 | What it does                                                                                                                       |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Web search           | Retrieves information from the internet and generates answers based on search results.                                             |
| Code interpreter     | Writes and runs Python code in a sandbox environment — e.g. mathematical calculations, data analysis.                              |
| Web scraping         | Accesses a specified URL and extracts its content to give the model the information it needs.                                       |
| Reverse image search | Searches for visually similar images from an input image — finding similar products, visual content tracing.                        |
| Text-to-image search | Searches for relevant images from text descriptions — visual Q&A, image recommendation.                                            |

## Model support

Personal Edition matrix below; **Team Edition is identical** (verified 2026-09-05).

| Model         | Supported tools                                                                  |
| ------------- | -------------------------------------------------------------------------------- |
| qwen3.8-max   | All five tools                                                                   |
| qwen3.8-flash | All five tools                                                                   |
| qwen3.7-max   | Web search, code interpreter, web scraping (no image-search tools)               |
| qwen3.7-plus  | All five tools                                                                   |

## Pricing and usage

- **Billing:** per successful invocation; fees are deducted from plan Credits.
- **Activation:** none — switch the coding tool's model to one of the supported models above and ask in conversation; the model automatically invokes the matching built-in tool.

## Security consequence: these tools bypass client-side permission denies

**Confirmed consequence of selecting a Token Plan model, raised in review on
[intel-agency/agent-context#29](https://github.com/intel-agency/agent-context/pull/29)
(2026-12-24).** Because activation is *none* and the model invokes these tools
server-side, a coding client's permission map does not gate them:

| Client-side guardrail | What it still gates | What it no longer gates |
| --- | --- | --- |
| `websearch: deny` | the client's own web-search tool | the model's server-side **Web search** |
| `webfetch: deny` | the client's own fetch tool | the model's server-side **Web scraping** |
| `bash: deny` | client shell execution | the model's server-side **Code interpreter** (Python in a provider sandbox) |

So an agent whose read-only or no-web posture is expressed only through those
denies — the coordinators (`orchestrator`, `team-orchestrator`), the read-only
reviewers, and any least-privilege worker — **can still reach the network and
still execute code provider-side** once a Token Plan model is selected. The
denies remain worth keeping (they gate the client tools and steer behaviour),
but they are no longer a hard boundary, and a prompt carrying untrusted content
plus repo context is enough to trigger an invocation.

This is a property of the **model and plan**, not of the agent definition, so it
cannot be fixed by editing a `permission` block. Options, in order of strength:

1. Select a model **without** Harness tools for roles that need a hard boundary.
   The Token Plan matrix above shows every `qwen3.8-*` and `qwen3.7-*` entry has
   them; the note "Token Plan only, not Coding Plan" means a Coding Plan model
   is the documented way out — verify entitlement before relying on it.
2. Confirm with the vendor whether a request-level parameter disables Harness
   tools, and set it in the provider config. **Unverified — do not assume such a
   parameter exists.**
3. Accept the exception explicitly: treat these agents as *soft* read-only, keep
   the denies, and never rely on them to contain untrusted input.

Until one of those is chosen, treat option 3 as the operative state and say so
wherever a guardrail is described as hard.

Decision points:

- Which model supports which built-in tool, or Harness-tool cost / plan applicability → this file.
- Question about the **Qwen Code CLI** (usage, configuration, features) → use the lookup rule in [qwen-code-docs.md](qwen-code-docs.md) instead — different product, different docs site.

## Refreshing this file

- Raw markdown (canonical): append `.md` to the page URL — `https://docs.qwencloud.com/token-plan/best-practices/built-in-tools.md`.
- Docs-wide index: `https://docs.qwencloud.com/llms.txt`.
- **Divergence gotcha:** the rendered HTML can diverge from the raw `.md` export (observed 2026-09-05, e.g. the `qwen3.8-flash` row and the Token-Plan-only note missing from HTML; no longer reproducing as of 2026-09-10) — when re-verifying, fetch the raw `.md` and treat it as canonical.
