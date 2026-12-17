---
title: "Reasoning Display"
description: "Show a visible trace of what the AI is doing while it works — steps, tool calls, and backend logic — so users can observe, verify, and intervene before the system commits to an answer or action."
category: "Trust Builders"
status: "Recommended"
date: 2026-11-10
last_updated: 2026-12-17
contributors:
  - "Anh Nguyen"
  - "Lisa Lyman"
  - "Jingfu Tan"
  - "Applied AI UX"
---

# Reasoning Display

---

## Overview

Reasoning Display is a visible trace of what the AI is doing while it works. That trace can include steps, tool calls, and backend logic as the run progresses. It typically appears in chat experiences built on PatternFly Chatbot (Message deep thinking), and can also appear in non-chat agentic UIs as expandable sections or progress steppers. Users can watch how the AI is working, verify that the approach is sound, and stop or redirect before a flawed conclusion lands.

---

## Purpose and value

- **Makes backend logic inspectable** - Users see which tools, checks, or steps the AI is running instead of waiting on a black box. ([PatternFly Chatbot — Messages with deep thinking](https://www.patternfly.org/extensions/chatbot/messages/react/messages-with-deep-thinking/))
- **Supports verification before commitment** - People can catch flawed reasoning while it is still in progress, before they act on a finished answer.
- **Builds an accurate mental model** - Watching the system work teaches what it can do, how it decomposes problems, and where its boundaries are. (;; [Language Models Don't Always Say What They Think: Unfaithful Explanations in Chain-of-Thought Prompting](https://proceedings.neurips.cc/paper_files/paper/2023/hash/ed3fea9033a80fea1376299fa7863f4a-Abstract.html))
- **Enables mid-run intervention** - Visible thinking pairs with stop/cancel controls so users can interrupt when the AI heads the wrong direction.
- **Standardizes on PatternFly Chatbot** - Product teams already adopting PF Chatbot coding structure inherit a consistent deep-thinking treatment rather than inventing one-off “thinking” UIs. ([UIEUX-61](https://redhat.atlassian.net/browse/UIEUX-61))

---

## When to use

- **Complex or multi-step problem solving** - Troubleshooting, root-cause analysis, or multi-component diagnosis where the path matters as much as the answer.
- **Agentic tool use** - When the AI calls tools or APIs, show each decision → call → result as part of the live trace. ([Messages](https://www.patternfly.org/extensions/chatbot/messages/))
- **Longer waits where reasoning is meaningful** - Responses that take noticeable time and where streaming thought reduces uncertainty better than a generic spinner.
- **High-stakes recommendations** - Users need evidence of how the AI reached a conclusion before they approve or apply it.
- **Chat experiences built on PatternFly Chatbot** - Use Message `deepThinking` (and related tool-call / tool-response props) as the default reasoning surface. ([Messages with deep thinking](https://www.patternfly.org/extensions/chatbot/messages/react/messages-with-deep-thinking/))

---

## When not to use

- **Simple, near-instant answers** - Trivial lookups or formatting do not need a reasoning trace; it adds noise and perceived latency.
- **Post-hoc “why” is enough** - If users only need rationale after the fact, prefer Audit Trails or a collapsed explanation — do not stream thinking during the wait.
- **Confidence alone is the need** - When users mainly need to calibrate trust in the outcome, prefer Confidence Indicators over a full reasoning stream — but only if the score’s meaning is defined for the task, its values match observed accuracy, and users interpret it correctly. For a diagnosis or proposed action, keep evidence and a human review point visible; a bare score can make an unsupported recommendation look more certain. *****
- **No intervention value** - Avoid a prominent live reasoning stream when users cannot stop, correct, or act on it. Keep a user-readable summary and relevant evidence in the UI; reserve low-level technical logs for operators. *****
- **Fake or post-hoc rationalization** - Do not invent a “thought process” that does not reflect what the system actually did. ([Language Models Don't Always Say What They Think: Unfaithful Explanations in Chain-of-Thought Prompting](https://proceedings.neurips.cc/paper_files/paper/2023/hash/ed3fea9033a80fea1376299fa7863f4a-Abstract.html))

---

## Examples and visualizations

*Screenshots below may not match existing implementations in products.*

### Collapsible live thinking in chat

Display the AI's thinking as a collapsible, visually distinct block on the bot message. Reasoning can stream while the model works, then collapse by default once the final answer appears so the answer stays primary. Use PatternFly Chatbot Message `deepThinking` for this treatment. ([Messages with deep thinking](https://www.patternfly.org/extensions/chatbot/messages/react/messages-with-deep-thinking/))

Collapsible live thinking in chat

### Agentic tool trace

When an agent invokes tools or APIs, show each step as a discrete entry: what the agent decided to do, the tool it called, and the result it received. Pair Message tool-call and tool-response props with deep thinking so users see decided → called → learned. ([Messages](https://www.patternfly.org/extensions/chatbot/messages/))

Agentic tool trace

### Non-chat progress for longer runs

For longer agentic tasks outside chat (installations, upgrades, multi-step automations), show named reasoning or execution phases with pending, in-progress, completed, or failed states using a Progress stepper, with Expandable section for optional detail. (; [HPUX-2340](https://redhat.atlassian.net/browse/HPUX-2340))

Non-chat progress for longer runs


---

## Recommended components

**[Messages with deep thinking](https://www.patternfly.org/extensions/chatbot/messages/react/messages-with-deep-thinking/):** Primary PatternFly Chatbot surface for live reasoning — collapsible thought block with optional streaming.

**[Messages (tool calls / tool responses)](https://www.patternfly.org/extensions/chatbot/messages/):** Show each tool the agent invoked and what came back as part of the reasoning trace.

**[Expandable section](https://www.patternfly.org/components/expandable-section):** Collapsible reasoning blocks outside chat.

**[Progress stepper](https://www.patternfly.org/components/progress-stepper):** Named reasoning or execution phases for longer agentic runs.

**[Skeleton](https://www.patternfly.org/components/skeleton) / [Spinner](https://www.patternfly.org/components/spinner):** Structure and active-processing cues while reasoning streams in.

---

## Related standards

- Chain of Thought
- Audit Trails
- Confidence Indicators
- Explainability
- Plan Approval

---

## Notes for PatternFly

- **Deep thinking is documented; product adoption guidance is still thin** - PatternFly Chatbot already ships Message `deepThinking` and tool-call/response props. Gaps are when to default collapsed vs. expanded, how much tool detail to show by default, and how non-chat surfaces should mirror the chat treatment.
- **Inventory of live Red Hat product screenshots is still needed** - Confirm which tools and use cases already ship live thinking; screenshots should replace the placeholders in Examples and visualizations.

---

## Assumptions and research questions

### Assumptions

Assumptions are indicated with ***** throughout the standard.

- **Purpose and value:** Builds an accurate mental model
- **When to use:** Complex or multi-step problem solving; Longer waits where reasoning is meaningful
- **When not to use:** Simple, near-instant answers; Confidence alone is the need; No intervention value; Fake or post-hoc rationalization
- **Example visualizations:** Non-chat progress for longer runs

### Research questions

- Which Red Hat products already stream live thinking or tool traces in chat, and which tools appear in those traces?
- What share of users expand collapsed reasoning blocks, and does expansion change trust or intervention behavior?
- How should reasoning display vary by model capability when some backends cannot expose a true thought process?
- Under what circumstances is a confidence score enough and reasoning display is not needed or might cause confusion?
