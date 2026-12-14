# UIEUX-534 — PatternFly link audit results

**Issue:** [UIEUX-534](https://redhat.atlassian.net/browse/UIEUX-534) — Capture new PatternFly links and update current standards
**Date:** 2026-12-10
**Branch:** `audit` (from latest `main`)
**Auditor:** Kayla Chumley (AI-assisted inventory + HTTP checks against patternfly.org)

## Goal of this audit

Compare handbook standards documentation against current PatternFly.org (post MCP / AI docs production launch). Identify stale links, confirm current destinations, and note PatternFly AI resources that should be captured in handbook indexes/cross-links.

## Method

1. Inventory all unique `patternfly.org` URLs under `docs/standards/`, plus related pointers in `README.md`, `src/`, and designer getting-started docs.
2. HTTP-check each unique URL against live patternfly.org (HEAD/GET).
3. Resolve replacements for 404s by probing current AI, Extensions ChatBot, Components, and Charts IA.
4. Cross-check PatternFly AI overview / ChatBot nav for pages that exist but are barely referenced from the handbook.

**Note:** Published handbook hosts (`ai-handbook-e8e48a.pages.redhat.com`, `ai-design-handbook.redhat.com`) were not readable from the audit environment (auth/network). Repo markdown on `audit` was used as the source of truth.

## Summary

| Metric | Count |
| --- | ---: |
| Unique PatternFly links checked | 91 |
| Healthy (HTTP 200) | 61 |
| Broken (HTTP 404) | 30 |
| Standards files with broken links | 14 |

**Primary finding:** PatternFly retired the `/patternfly-ai/` path. ChatBot docs now live under `/extensions/chatbot/`, and AI guidelines live under `/ai/`. About one-third of handbook PF links are stale; many more use a dead `/components/*/overview` suffix.

## Broken-link patterns

| Pattern | Approx. count | Fix approach |
| --- | ---: | --- |
| `/patternfly-ai/*` (legacy IA) | 8 | Remap to `/ai/*` or `/extensions/chatbot/*` |
| `/components/*/overview` | 14 | Drop `/overview` suffix |
| Wrong form paths (`/components/radio`, `text-*`, `checkbox`) | 5 | Use `/components/forms/...` |
| Other stale paths (a11y, charts, log-snippet, link) | 3 | Use current destinations in remap table |

## Recommended remaps

| Broken URL pattern | Replace with | Affected standards |
| --- | --- | --- |
| `.../patternfly-ai/about-ai` | `.../ai/overview` | ethics-bias-and-fairness, ethics-sustainability |
| `.../patternfly-ai/react-chatbot/overview` | `.../extensions/chatbot/overview` | prompt-suggestions, clarification-prompts, prompt-templates |
| `.../patternfly-ai/chatbot/overview` | `.../extensions/chatbot/overview` | raw-text-input |
| `.../patternfly-ai/chatbot/chatbot-footer/` | `.../extensions/chatbot/ui` (Footer / message bar) | raw-text-input |
| `.../patternfly-ai/chatbot/chatbot-attachments/react-demos` | `.../extensions/chatbot/messages` (File attachments) | raw-text-input |
| `.../patternfly-ai/chatbot/messages/#messages-with-tool-*` | `.../extensions/chatbot/messages#messages-with-tool-*` | plan-approval, chain-of-thought |
| `.../components/*/overview` | `.../components/*` | chain-of-thought, source-attribution, long-running-operations |
| `.../components/checkbox\|radio\|text-area\|text-input` | `.../components/forms/...` | action-confirmation, structured-prompts, clarification-prompts, raw-text-input |
| `.../charts/donut-utilization-chart/design-guidelines` | `.../components/charts/donut-utilization-chart/design-guidelines/` | ethics-sustainability |
| `.../component-groups/helpers/log-snippet/` | `.../extensions/component-groups/log-snippet/` | log-summary-and-synthesis |
| `.../accessibility/about-accessibility` | `.../accessibility/overview` or `/accessibility/design` | ethics-bias-and-fairness |
| `.../components/link` | `.../components/button` (link variant) or Content | contextual-ai-actions |

## Already current

Several standards already use live `/ai/guidelines/*` and `/extensions/chatbot/*` links (for example canvas-mode, alert-messages, long-running-operations transparency badge). SiteHeader already points at the production MCP docs:

`https://www.patternfly.org/ai/ai-assisted-development/patternfly-mcp/`

## PatternFly AI pages under-referenced from the handbook

These live PatternFly AI resources are mostly absent from handbook indexes/cross-links and are candidates for capture as part of UIEUX-534:

| PF resource | URL |
| --- | --- |
| AI overview | https://www.patternfly.org/ai/overview |
| AI design principles | https://www.patternfly.org/ai/guidelines/ai-design-principles |
| Transparency notices | https://www.patternfly.org/ai/guidelines/transparency-notices |
| Iconography | https://www.patternfly.org/ai/guidelines/iconography |
| Color | https://www.patternfly.org/ai/guidelines/color |
| Chatbot avatars | https://www.patternfly.org/ai/guidelines/chatbot-avatars |
| Animation | https://www.patternfly.org/ai/guidelines/animation |
| Conversation design | https://www.patternfly.org/ai/guidelines/conversation-design |
| Marketplace / AI Helpers | https://www.patternfly.org/ai/ai-assisted-development/marketplace |
| Rapid prototyping | https://www.patternfly.org/ai/ai-assisted-development/rapid-prototyping |
| PatternFly MCP | https://www.patternfly.org/ai/ai-assisted-development/patternfly-mcp/ |
| Extensions ChatBot overview | https://www.patternfly.org/extensions/chatbot/overview |

## Files with broken links (P0 fix list)

1. `docs/standards/foundations/ethics-bias-and-fairness/ethics-bias-and-fairness.md`
2. `docs/standards/foundations/ethics-sustainability/ethics-sustainability.md`
3. `docs/standards/input-authoring/raw-text-input/raw-text-input.md`
4. `docs/standards/wayfinders/prompt-suggestions/prompt-suggestions.md`
5. `docs/standards/conversation/clarification-prompts/clarification-prompts.md`
6. `docs/standards/conversation/prompt-templates/prompt-templates.md`
7. `docs/standards/governors/plan-approval/plan-approval.md`
8. `docs/standards/trust-builders/chain-of-thought/chain-of-thought.md`
9. `docs/standards/trust-builders/source-attribution/source-attribution.md`
10. `docs/standards/generation-output/long-running-operations/long-running-operations.md`
11. `docs/standards/generation-output/log-summary-and-synthesis/log-summary-synthesis.md`
12. `docs/standards/governors/action-confirmation/action-confirmation.md`
13. `docs/standards/input-authoring/structured-prompts/structured-prompts.md`
14. `docs/standards/wayfinders/contextual-ai-actions/contextual-ai-actions.md`

## Recommended fix order

| Priority | Work | Why |
| --- | --- | --- |
| **P0** | Bulk remap broken PF URLs in the 14 standards files | Stops dead links in published handbook / MCP-facing docs |
| **P1** | Normalize ChatBot naming + paths to Extensions ChatBot | Removes leftover “patternfly-ai / React Chatbot” language |
| **P2** | Add index/cross-links to current `/ai/*` guideline + MCP pages | Captures new PatternFly links post production launch |
| **Defer** | Empty categories (Feedback, Tuners, Identifiers, Accessibility) | Content gaps, not link hygiene |
| **Defer / coordinate** | Getting-started designer guide MCP setup | Owned by [UIEUX-531](https://redhat.atlassian.net/browse/UIEUX-531); sync only if paths diverge |

## Out of scope (per issue)

- Long-term contribution model / automation ([UIEUX-316](https://redhat.atlassian.net/browse/UIEUX-316))
- Designer getting-started guide content already tracked in [UIEUX-531](https://redhat.atlassian.net/browse/UIEUX-531)

## Status

**P0 remaps applied on branch `audit` (2026-12-10).** Re-check of handbook `docs/standards/` PatternFly links: **76 unique / 76 healthy (0 broken).**

**P2 applied on branch `audit` (2026-12-10).** Added a “Related PatternFly AI resources” list to `docs/standards/index.md` and wired the standards homepage template to render it.

## Next step

PatternFly.org content edits remain out of scope until authority is available. Merge `audit` and confirm the list appears on the published `/standards/` page after Pages redeploys.
