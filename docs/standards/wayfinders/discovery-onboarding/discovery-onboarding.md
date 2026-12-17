---
title: "Discovery & Onboarding"
description: "Help users find AI-powered features and build an accurate mental model of what AI can and cannot do — through visible entry points, progressive disclosure, concrete examples, and clear limits."
category: "Wayfinders"
status: "Recommended"
date: 2026-11-12
last_updated: 2026-12-17
contributors:
  - "Anh Nguyen"
  - "Lisa Lyman"
  - "Jingfu Tan"
  - "Foday Kargbo"
  - "Applied AI UX"
---

# Discovery & Onboarding

---

## Overview

Discovery & Onboarding is the Wayfinders standard for helping people **find** AI-powered features and **understand** what those features can and cannot do. It shows up at first contact with an assistant or AI control — empty chat states, welcome messages, starter prompts, contextual hints, capability indicators, and short progressive guidance — especially in onboard/install and early-use moments. The goal is recognition over recall: make AI visible where work already happens, including mid-task surfaces—not only a masthead chat button—and avoid burying entry points in overflow menus. Set realistic expectations and let people start simple without a forced tour. PatternFly Chatbot already ships welcome messages and welcome prompts; product teams should reuse that recipe and related PatternFly empty-state / hint patterns rather than inventing one-off “try AI” chrome.

---

## Purpose and value

- **Makes AI findable** — Visible entry points reduce “functionally invisible” assistants.
- **Builds accurate mental models** — Early guidance teaches what the AI is for and where humans stay in control.
- **Sets realistic expectations** — Concrete examples and stated limits prevent over-promise.
- **Lowers the first-use barrier** — Meaningful blank states and short starters beat lengthy tutorials or auth walls.
- **Standardizes on PatternFly Chatbot & empty-state patterns** — Welcome message, welcome prompts (≤3), Empty state, and Hint.
- **Surfaces tools and portfolio scope** — Badges, capability views, and catalogs help users recognize which tools or MCP servers are in play.

---

## When to use

- **First open of a chat or AI surface:** Show a welcome message plus a small set of welcome/starter prompts (about 3) that become the first user message when selected. ([Welcome message](https://www.patternfly.org/extensions/chatbot/ui/react/welcome-message/); [Chatbot design guidelines](https://www.patternfly.org/extensions/chatbot/overview/design-guidelines/))
- **Blank or never-used AI features:** Use Empty state / Hint to explain value and offer a clear next step instead of a barren prompt box. ([Empty state](https://www.patternfly.org/components/empty-state); [Hint](https://www.patternfly.org/components/hint))
- **Progressive disclosure of complexity:** Start with simple actions; reveal advanced tools, modes, or MCP/tool catalogs as users ask or expand.
- **Communicate limits early:** State what the AI cannot do, what requires auth or elevated access, and when a human path remains.
- **Interactive learning over lectures:** Prefer try-it starters and in-context coaching over mandatory multi-step tours before first success. ([UIEUX-394](https://redhat.atlassian.net/browse/UIEUX-394))
- **Tailor to user expertise:** Adjust depth of welcome copy, starters, and coaching for novices vs. experienced users—don’t assume one first-run story fits everyone. ([UIEUX-394](https://redhat.atlassian.net/browse/UIEUX-394)) *
- **Opt-in, context-scoped tours when needed:** A short, dismissible tour tied to the current AI surface is fine; avoid product-wide feature walkthroughs that ignore context. ([UIEUX-394](https://redhat.atlassian.net/browse/UIEUX-394)) *
- **Rediscovery after first use:** After the welcome dismisses, keep a lightweight way to reopen starters, capability hints, or “what this AI can do” later in the session or on return. ([UIEUX-394](https://redhat.atlassian.net/browse/UIEUX-394)) *

---

## When not to use

- **Do not over-promise capabilities:** Avoid marketing claims the model or tools cannot reliably meet.
- **Do not hide limitations:** Skipping “what this cannot do” sets users up for silent failure and distrust. ([UIEUX-394](https://redhat.atlassian.net/browse/UIEUX-394))
- **Do not force lengthy tutorials before first use:** Gatekeeping the first successful task with a long tour increases drop-off.
- **Do not use generic feature tours:** Product-wide walkthroughs that ignore current context teach little about *this* AI surface. Contextual Help](https://www.nngroup.com/articles/onboarding-tutorials/)) *
- **Do not dump every function in a menu:** Enumerating all tools at once overwhelms; disclose progressively.
- **Do not treat auth the same everywhere:** On public surfaces, avoid gating any value behind login when trial matters. In authenticated consoles, skip the “chat without login” pattern—instead surface why AI is limited or unavailable (RBAC, missing operator/config, disabled feature), keep a clear manual path, and state read-only vs. write/approve limits so users aren’t nudged into silent auto-apply.
- **Do not create dependency framing:** Onboarding should enable independence, not imply users cannot work without the AI. (, [Guidelines for Human-AI Interaction](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/)) *

---

## Examples and visualizations

*Screenshots below may not match existing implementations in products.*

### PatternFly Chatbot welcome message and welcome prompts

At the start of a new chat, greet the user and offer up to three welcome prompts. Selecting a prompt becomes the first user message and triggers a bot reply; dismiss the welcome after the first send. Prefer prompts scoped to the user’s location or situation in the product. Persist dismissal so repeat visits aren’t nagged (decide per user, session, or context), and keep a way to reopen starters or “what this AI can do” later. When the welcome disappears, move keyboard focus to the message input—not the page body. ([Welcome message](https://www.patternfly.org/extensions/chatbot/ui/react/welcome-message/), [Chatbot design guidelines](https://www.patternfly.org/extensions/chatbot/overview/design-guidelines/), [Chatbot UI](https://www.patternfly.org/extensions/chatbot/ui/)) *

PatternFly Chatbot welcome message and welcome prompts

### Ask Red Hat empty chat with starter prompts

Starter prompts on Ask Red Hat’s empty chat ease the blank-canvas problem and advertise capability range. Prefer context-scoped starters when the product has cluster/project/object context.

Ask Red Hat empty chat with starter prompts

### Context-scoped discovery (OpenShift Lightspeed)

Lightspeed’s masthead “Ask AI about this cluster…” entry with Suggested prompts shows discovery attached to the current object.

OpenShift Lightspeed context-scoped discovery

### Meaningful blank state for first-time AI features

When an AI feature has never been used, pair Empty state (value + next step) or Hint (lightweight coaching) instead of an empty prompt with no cues. ([Empty state](https://www.patternfly.org/components/empty-state), [Hint](https://www.patternfly.org/components/hint))

Meaningful blank state — Empty state

Meaningful blank state — Hint

---

## Recommended components

- **Pick one primary pattern per moment:** Empty state (zero-data feature), Hint (in-page nudge), or Welcome message (opening a chat pane). Don’t stack all three for the same first-run.
- **[Welcome message / ChatbotWelcomePrompt](https://www.patternfly.org/extensions/chatbot/ui/react/welcome-message/):** First-run greeting and optional welcome prompts (≤3) inside PatternFly Chatbot — use when the user is opening a chat pane (new conversation). Don’t say “Ask me anything”; state what this AI covers and what needs approval or a human path.
- **[Chatbot design guidelines — welcome](https://www.patternfly.org/extensions/chatbot/overview/design-guidelines/):** Product guidance for welcoming users and scoping starter prompts.
- **[Empty state](https://www.patternfly.org/components/empty-state):** Getting-started blank states that explain value and provide a clear next step — use when the AI feature has never been used or has no data yet.
- **[Hint](https://www.patternfly.org/components/hint):** Lightweight, dismissible coaching toward an AI entry without blocking the task — use for in-page nudges, not as a substitute for Welcome inside chat.
- **[Label](https://www.patternfly.org/components/label) / [Badge](https://www.patternfly.org/components/badge):** Compact AI or capability indicators that support recognition. (, [Icon Usability](https://www.nngroup.com/articles/icon-usability/)) *
- **[Popover](https://www.patternfly.org/components/popover):** Short “what this AI can / cannot do” detail on demand.
- **[Button](https://www.patternfly.org/components/button) / [Menu](https://www.patternfly.org/components/menus/menu):** Visible AI entry points and small sets of starter actions.

---

## Related standards

- Initial CTA (handbook backlog)
- Example Gallery (handbook backlog)

---

## Notes for PatternFly

- **Chat onboarding recipe exists; cross-surface discovery is thinner:** Welcome message + welcome prompts cover chat first-run well. Gaps remain for consistent AI entry-point visibility outside Chatbot (masthead, help panel, in-page markers) and for disclosing tool/MCP capability catalogs without dumping every function. ([UIEUX-394](https://redhat.atlassian.net/browse/UIEUX-394))
- **Auth-gated trial is a product policy + UI problem:** Research recommends basic chat without login and clear signaling of what auth unlocks; PatternFly can document the disclosure pattern even when auth policy lives in the product.
- **Missing-access entry points need a documented default:** When the user lacks RBAC or AI is unavailable, PatternFly guidance should prefer disable-with-reason over a silent empty control—or hide when showing it would only confuse. This isn’t covered by Welcome / Empty state / Hint alone.

---

## Assumptions and research questions

### Assumptions

Assumptions are indicated with * throughout the standard.

- **When to use:** Tailor to user expertise; Opt-in, context-scoped tours when needed; Rediscovery after first use
- **When not to use:** Do not use generic feature tours; Do not create dependency framing
- **Examples:** Welcome dismissal persistence and focus
- **Recommended components:** Label / Badge as capability indicators

### Research questions

- What entry-point treatments raise organic AI discovery rates beyond the UXDR-5079 baseline (chat often unseen on first view)?
- How should products disclose “basic without login” vs. “auth unlocks advanced” without trapping users?
- When do capability catalogs (tools / MCP servers) help discovery versus recreating a blank-menu overload problem?
- How should Discovery & Onboarding differ for assistants used as skill-gap bridges (RH One) versus task-scoped copilots (Lightspeed)?
