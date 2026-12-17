---
title: "Explicit Feedback"
description: "Let users rate or report AI-generated outputs with clear controls — thumbs up/down, ratings, or “Report an issue” — so quality signals stay intentional and actionable."
category: "Feedback"
status: "Recommended"
date: 2026-11-10
last_updated: 2026-12-15
contributors:
  - "Anh Nguyen"
  - "Lisa Lyman"
  - "Jingfu Tan"
  - "Applied AI UX"
---

# Explicit Feedback

---

## Overview

Explicit Feedback is the pattern of attaching intentional user reactions to AI-generated outputs. The most common controls are thumbs up/down for a quick quality judgment, star ratings when a graded score is needed, and a “Report an issue” path when users must escalate harm, policy, or clearly wrong outcomes. These usually appear on bot messages in conversational assistants and can also attach to AI results in pages, drawers, or cards. Unlike implicit signals (copy, accept, edit), these controls ask for a deliberate judgment about quality or harm. PatternFly Chatbot already ships message actions for positive/negative feedback plus optional feedback and thank-you cards; product teams using that coding structure should reuse it rather than inventing one-off rating chrome. Prefer thumbs up/down as the default in chat; use stars or Report only when the job of the signal differs.

---

## Purpose and value

- **Captures clear intent** - Thumbs, ratings, and reports are unambiguous quality signals compared with guessing from clicks alone. ([Chatbot design guidelines](https://www.patternfly.org/extensions/chatbot/overview/design-guidelines/))
- **Improves products and models** - Labeled reactions support evaluation, fine-tuning, and product prioritization. ([Deconfounding User Satisfaction Estimation from Response Rate Bias](https://research.google/pubs/deconfounding-user-satisfaction-estimation-from-response-rate-bias/),, [Rating the Pitch, Not the Product: User Evaluations of LLMs Reflect Expectations More Than Performance](https://arxiv.org/abs/2607.05113)) *****
- **Closes the loop for users** - Thank-you or acknowledgment states confirm the rating was received so feedback does not feel ignored. Prefer acknowledgment copy that briefly explains how feedback may be used when that statement is accurate; do not imply the user’s experience will change unless the product can back it up. ([Message feedback](https://www.patternfly.org/extensions/chatbot/messages/react/message-feedback/))
- **Surfaces harm and failure paths** - “Report an issue” gives a path when thumbs-down is not enough. ([5 AI RMF Core](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/)) *****
- **Standardizes on PatternFly Chatbot** - Teams already building chat on PF inherit consistent message actions and feedback cards. ([UIEUX-393](https://redhat.atlassian.net/browse/UIEUX-393))

---

## When to use

- **Generated outputs where quality varies** - Answers, summaries, plans, and code suggestions users can quickly judge.
- **Conversational assistants and copilots** - Attach feedback actions to bot messages by default in PatternFly Chatbot experiences. ([Messages](https://www.patternfly.org/extensions/chatbot/messages/))
- **After a rating** - Offer an optional feedback form then a thank-you state. Treat the submitted rating as final unless the product explicitly supports changing it; if change isn’t supported, don’t imply the control is editable after submission. ([Message feedback](https://www.patternfly.org/extensions/chatbot/messages/react/message-feedback/))
- **When users need to escalate** - Provide “Report an issue” for harmful, incorrect, or blocked outcomes. Offer a report path suited to the issue type; route urgent harm to the responsible review process and offer human support when the task cannot continue. ([5 AI RMF Core](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/)) *****
- **Quality monitoring over time** - Collect explicit signals with transparency about how feedback is used. ([5 AI RMF Core](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/), [Deconfounding User Satisfaction Estimation from Response Rate Bias](https://research.google/pubs/deconfounding-user-satisfaction-estimation-from-response-rate-bias/)) *****

### Choose the right control

- **Thumbs up/down (default in chat)** - Use for conversational assistants and copilots when users can quickly judge a single output as helpful or not. Pair with an optional feedback form and thank-you state. Prefer PatternFly Chatbot message actions over custom chrome.
- **Star ratings (1–5)** - Use sparingly, mainly outside high-volume chat message chrome, when product or model evaluation needs a graded score (for example comparing alternatives or rating a longer artifact). Do not stack stars with thumbs on the same output. *****
- **“Report an issue”** - Use when thumbs-down is not enough: harmful, unsafe, policy-related, or clearly wrong/blocked outcomes that may need human follow-up. Outside chat (cards, drawers, pages), Report (or an equivalent rating control) is often the primary explicit path. Tell users what happens next and route by issue type (quality/model feedback, human support, or safety review).

---

## When not to use

- **Do not block the primary task on feedback** - Ratings must remain optional. ([User Control and Freedom (Usability Heuristic #3)](https://www.nngroup.com/articles/user-control-and-freedom/), [User-Feedback Requests: 5 Guidelines](https://www.nngroup.com/articles/user-feedback/), [The effect of requests for user feedback on Quality of Experience](https://link.springer.com/article/10.1007/s11219-017-9373-7)) *****
- **Do not rely on explicit feedback alone for high-stakes safety** - Critical failures still need clear errors, recovery, and governance.
- **Do not invent a custom feedback UI when Chatbot actions fit** - Prefer PatternFly message actions and feedback cards.
- **Do not collect written detail without acknowledgment** - Always confirm submission with a visible acknowledgment — prefer the PatternFly thank-you card in chat; outside chat, use a toast, inline message, or equivalent confirmation that the feedback was received.
- **Do not hide how feedback will be used** - Be transparent when ratings train models or are reviewed by humans. Show this where people rate or submit — for example helper text near the control, a short line in the thank-you or acknowledgment state, or a linked privacy/feedback notice. ([5 AI RMF Core](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/)) *****
- **Do not treat every dismissive click as a rating** - Keep explicit controls distinct from copy, regenerate, or dismiss. ([Deconfounding User Satisfaction Estimation from Response Rate Bias](https://research.google/pubs/deconfounding-user-satisfaction-estimation-from-response-rate-bias/)) *****

---

## Examples and visualizations

*Screenshots below may not match existing implementations in products.*

### Thumbs up / down on a bot message

Attach positive and negative message actions to bot responses so users can rate quality in one click. ([Messages](https://www.patternfly.org/extensions/chatbot/messages/))

Thumbs up / down on a bot message

### Feedback card and thank-you state

After a thumbs selection, show an optional feedback form, then a thank-you card that confirms the rating was received. ([Message feedback](https://www.patternfly.org/extensions/chatbot/messages/react/message-feedback/))

Feedback card

Thank-you card

### Report an issue outside chat

When AI output appears outside a chatbot, provide a clear “Report an issue” or rating control using Button / Action list, and Modal or Form when more context is required. Route the report by issue type and tell the user what happens next: ordinary quality or model feedback for incorrect or unhelpful output; human support when the task cannot continue; urgent safety or policy review for harmful content. Destination is product-owned — PatternFly only supplies the UI. No Red Hat product screenshot is attached yet; validate with a live outside-chat example when one exists. *****

---

## Recommended components

**[Messages — positive / negative actions](https://www.patternfly.org/extensions/chatbot/messages/):** Default thumbs-up and thumbs-down on bot messages.

**[Message feedback](https://www.patternfly.org/extensions/chatbot/messages/react/message-feedback/):** Feedback card plus thank-you card acknowledgment.

**[Chatbot design guidelines — message feedback](https://www.patternfly.org/extensions/chatbot/overview/design-guidelines/):** Product guidance for the rating flow.

**[Button](https://www.patternfly.org/components/button) / [Action list](https://www.patternfly.org/components/action-list):** Standalone report or rating controls outside chat.

**[Form](https://www.patternfly.org/components/forms/form) / [Modal](https://www.patternfly.org/components/modal):** Optional detail and heavier escalation flows.

---

## Related standards

- Retry & Recovery
- User Override

---

## Notes for PatternFly

- **Point to Chatbot for the chat recipe** - Prefer PatternFly Chatbot message actions and feedback cards rather than reinventing thumbs UI.
- **Underlying feedback logic is app-owned** - PatternFly provides the UI; products must implement storage, privacy, and model-learning policies.

---

## Assumptions and research questions

### Assumptions

Assumptions are indicated with ***** throughout the standard.

- **Purpose and value:** Improves products and models; Surfaces harm and failure paths
- **When to use:** When users need to escalate; Quality monitoring over time
- **When not to use:** Do not block the primary task; Do not hide how feedback will be used; Do not treat every dismissive click as a rating
- **Example visualizations:** Report an issue outside chat

### Research questions

- What completion rate do optional feedback forms achieve after thumbs-down vs. thumbs-up?
- When should “Report an issue” open support escalation versus staying as model-quality feedback?
- How should products disclose that explicit feedback may train models or be reviewed by humans?
- How should explicit feedback be implemented outside of chatbot?
