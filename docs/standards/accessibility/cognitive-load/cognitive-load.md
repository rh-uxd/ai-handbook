---
title: "Cognitive Load"
description: "Reduce the mental effort required to use AI features through progressive disclosure, clear mental models, and strategic information architecture — with AI-specific guidance on top of PatternFly accessibility."
category: "Accessibility"
status: "Experimental"
date: 2026-11-10
last_updated: 2026-12-17
contributors:
  - "Anh Nguyen"
  - "Lisa Lyman"
  - "Jingfu Tan"
  - "Foday Kargbo"
  - "Applied AI UX"
---

# Cognitive Load

---

## Overview

Cognitive Load is the Accessibility standard for keeping AI experiences understandable under pressure: progressive disclosure, digestible chunks, familiar patterns, clear defaults, and plain language. It applies wherever AI surfaces dense options, long histories, or non-deterministic output — especially troubleshooting and onboard/install workflows. This page does not replace PatternFly accessibility guidance; it adds AI-specific Do’s and Don’ts when teams embed assistants, copilots, and generative features.

---

## Purpose and value

- **Keeps AI usable under stress** - Troubleshooting and install moments already tax attention; AI should not add a second puzzle. ([UIEUX-392](https://redhat.atlassian.net/browse/UIEUX-392))
- **Supports progressive understanding** - Reveal detail as needed so novices are not flooded and experts can still dig deeper. ([PatternFly — Accessibility](https://www.patternfly.org/accessibility/accessibility))
- **Anchors a clear mental model** - Familiar patterns and plain language help, but they are not enough on their own. At the point where someone decides what to do next, make the system’s behavior explicit: what the AI can do, what information it will use, whether it will suggest or act, and what the next step will produce.
- **Limits decision fatigue** - Show the choices people need for the current task, labeled by what each will do, and recommend a default only when you can explain why it fits, what happens if they keep it, and how to change it. Fewer options help only when those options are understandable.
- **Defers to PatternFly for core a11y** - Reuses established accessibility practices; handbook content stays focused on AI-specific load.

---

## When to use

- **Progressive disclosure** - Hide advanced options, full histories, and deep explanations until the user asks for them.
- **Chunked AI output** - Break long answers, plans, and logs into scannable sections with clear headings. ([Use Clear and Understandable Content](https://www.w3.org/WAI/WCAG2/supplemental/objectives/o3-clear-content/);; )
- **Clear defaults with explanations** - Mark the recommended option and say why it fits. Functional pre-selection is fine for low-risk generative choices; for high-risk or execution actions, prefer a visual default (for example an “AI recommended” badge) and leave the control unselected so the user still confirms. ([UIEUX-392](https://redhat.atlassian.net/browse/UIEUX-392))
- **Familiar interaction patterns** - Prefer PatternFly expandables, wizards, and forms over novel AI-only chrome.
- **Long-running operations** - Show progress and status so waiting does not feel like a blank stall.
- **Limited choice sets** - Offer about 3–5 meaningful options rather than exhaustive lists.
- **Plain language** - Prefer concrete labels and outcomes over vague AI marketing verbs.

---

## When not to use

- **Do not overwhelm with too many options** - Large menus of AI actions or modes increase load; prioritize and disclose.
- **Do not hide critical information behind expandables** - Safety, impact, blast radius / target scope, and irreversible consequences must stay visible when the AI proposes an action that changes system state. ([UIEUX-392](https://redhat.atlassian.net/browse/UIEUX-392); [UXDR-6299](https://redhat.atlassian.net/browse/UXDR-6299))
- **Do not use ambiguous labels like “Enhance”** - Say what will change (for example “Summarize this log”).
- **Do not show all conversation history at once** - Paginate, collapse, or summarize older turns.
- **Do not require learning before doing** - Avoid mandatory tutorials or jargon gates before the first successful AI task.
- **Do not duplicate PatternFly a11y as a parallel handbook** - Link out for general accessibility; keep this page AI-specific.

---

## Examples and visualizations

*Screenshots below may not match existing implementations in products.*

### Progressive disclosure for secondary AI detail

Keep the primary answer or action visible; place optional reasoning, advanced settings, or “learn more” behind Expandable section or Popover. ([Expandable section](https://www.patternfly.org/components/expandable-section); [Popover](https://www.patternfly.org/components/popover))

Progressive disclosure for secondary AI detail

### Chunked setup and guided flows

Use Wizard or stepped layouts when AI setup, onboarding, or multi-parameter configuration would overwhelm a single screen. ([Wizard](https://www.patternfly.org/components/wizard); [Progress stepper](https://www.patternfly.org/components/progress-stepper); [Progress](https://www.patternfly.org/components/progress))

Chunked setup and guided flows

Chunked setup and guided flows alternate

### Limited choices with clear defaults

When the AI offers next actions or clarification options, limit the set and highlight a recommended default with helper text. ***** ([PatternFly Chatbot — Messages](https://www.patternfly.org/extensions/chatbot/messages/) (quick replies / suggested choices); [Helper text](https://www.patternfly.org/components/helper-text);  (related standard with limited-choice examples);; )

---

## Recommended components

**[Expandable section](https://www.patternfly.org/components/expandable-section):** Progressive disclosure for secondary detail (reasoning, advanced settings, optional “learn more”). Do not hide blast radius, affected resources, or other impact of generative actions behind expandables — progressive disclosure is safer for generative text than for execution. ([UXDR-6299](https://redhat.atlassian.net/browse/UXDR-6299))

**[Wizard](https://www.patternfly.org/components/wizard):** Multi-step AI setup or guided flows.

**[Progress](https://www.patternfly.org/components/progress) / [Progress stepper](https://www.patternfly.org/components/progress-stepper):** Visible progress for long AI operations. For user-driven setup, onboarding, or multi-parameter configuration, pair with Wizard. For autonomous Agentic Runs, prefer a vertical Progress stepper as an execution timeline (phases + timestamps), with nested Expandable sections for evidence or logs — so dense system output stays chronological without flooding the primary view. *****

**[Helper text](https://www.patternfly.org/components/helper-text) / [Form](https://www.patternfly.org/components/forms/form):** Defaults and short explanations next to AI controls.

**[Popover](https://www.patternfly.org/components/popover):** Contextual “learn more” without cluttering the layout.

**[Accessibility — PatternFly](https://www.patternfly.org/accessibility/accessibility):** Baseline a11y this AI guidance builds on.

---

## Related standards

- Screen Reader Compatibility
- Focus Management

---

## Notes for PatternFly

- **Keep this standard thin and AI-specific** - Point to PatternFly accessibility docs; handbook value is the AI Do’s and Don’ts.
- **No dedicated “cognitive load” PatternFly pattern** - Components above are the building blocks; AI guidelines could cross-link progressive disclosure and plain-language expectations.

---

## Assumptions and research questions

### Assumptions

Assumptions are indicated with ***** throughout the standard.

- **Purpose and value:** Anchors a clear mental model; Limits decision fatigue
- **When to use:** Chunked AI output
- **Example visualizations:** Limited choices with clear defaults

### Research questions

- What density of AI actions or suggestions per view starts to reduce discovery and trust?
- How should progressive disclosure differ for generative text versus generative actions beyond infrastructure mutation (for example install, config apply, and multi-resource changes)? *****
- How should conversation history be summarized or paginated so users can recover context without overload?
