---
title: "Guided Workflows"
description: "Unify conversational clarification with structured outputs so multi-step journeys—troubleshooting, upgrades, onboarding, and support case creation—move from intake to completion without redundant handoffs."
category: "Conversation"
status: "Recommended"
date: 2026-10-02
last_updated: 2026-12-17
contributors:
  - "Anh Nguyen"
  - "Mary Shakshober-Crossman"
  - "Tina Tien"
  - "Jingfu Tan"
  - "Applied AI UX"
---

# Guided Workflows

---

## Overview

Guided workflows are the intersection of traditional sequential form-like workflows and AI-assisted experiences where AI helps to automate the form population, answer your questions as you move through the flow, and speed up the experience. They are scoped to complex, multi-step journeys—such as troubleshooting, upgrades, onboarding, and support case creation—where users would otherwise switch tools, repeat manual intake, or lose thread across disconnected handoffs. The defining interaction model pairs ongoing dialogue with structured outputs (for example, live case details or pre-filled forms) so gathered context channels directly into the next operational step.

---

## Purpose and value

- **Reduce cognitive load:** Carry forward what the user and system already know so they are not asked to restate context at every step. ([WCAG 2.2 redundant entry](https://www.w3.org/WAI/WCAG22/Understanding/redundant-entry.html)) *
- **Reduce context switching:** Keep diagnosis, clarification, and downstream actions in one continuous workspace instead of bouncing between chat, forms, and support portals.
- **Unify collection and completion:** Use conversation to gather missing facts, then map that context into structured fields, summaries, or case records automatically. A case is not complete until the user reviews and submits it and the handoff is acknowledged (HITL).
- **Speed up administrative tasks:** With AI filling in details that it already knows about you, your environments, your troubleshooting experiences, and more, users may complete requests, forms, and other related workflows with less manual entry.

---

## When to use

- **End-to-end troubleshooting:** Provide a single experience that moves from symptom intake through data collection to resolution or escalation without redundant manual inputs.
- **Support case creation with rich context:** Channel chat-derived diagnostics, environment details, and user confirmations into a case or ticket form the user can review before submitting.
- **Multi-step, context-heavy upgrades or installs:** Guide users through sequential decisions where each step depends on answers or telemetry from prior steps, with human verification (HITL) for high-impact or high-risk actions.
- **Disconnected handoffs today require manual summarization:** Use when support or operations teams would otherwise re-interview the user or copy-paste from chat into another system.

---

## When not to use

- **Simple data entry:** Prefer conventional form-driven intake when fields are known upfront and no conversational clarification is needed. Chat is not universally faster or easier than forms. ([JMIR Human Factors](https://humanfactors.jmir.org/2021/2/e25787/), [Frontiers in Digital Health](https://www.frontiersin.org/journals/digital-health/articles/10.3389/fdgth.2022.954069/full)) *
- **Single-shot questions:** Use a standard chat or contextual AI actions pattern when the user needs a quick answer rather than a sequenced workflow.
- **Open-ended co-creation:** Prefer Canvas mode for non-linear iteration on artifacts; guided workflows emphasize guardrails, progression, and a clear completion outcome. If a guided task turns into artifact editing, transition to Canvas mode.
- **Outside complex troubleshooting or case workflows:** The pattern is optimized for long, stateful interactions; lightweight tasks add unnecessary conversational overhead. ([NN/g Aesthetic and Minimalist Design](https://www.nngroup.com/articles/aesthetic-minimalist-design/)) *

---

## Examples and visualizations

*Screenshots below may not match existing implementations in products.*

### AI-assisted support case creation on Hybrid Cloud Console (Ask Support)

As the agent collects environment, symptom, and diagnostic context, downstream intake fields pre-populate for user review and edit before submission—reducing duplicate typing and summarization errors. Use form fields with clear provenance when values are AI-suggested so users can see source, verify, correct, and remove reused profile and diagnostic facts. (, [WCAG 2.2 redundant entry](https://www.w3.org/WAI/WCAG22/Understanding/redundant-entry.html)) *

Ask Support — dual-panel chat with live case details

Ask Support — diagnostic collection

Ask Support — pre-filled case fields

Ask Support — review before submit

Ask Support — submission confirmation

*The above flow is derived from the [PCM on HCC concept flows](https://www.figma.com/design/a4vLXtO1en7aNc64j0uEkt/Support-in-HCC?node-id=672-119750&t=0d2mrRDPbaKIgEYx-1).*

### OpenShift Console chat↔run steering (exploration)

Dual-panel guided workflow for OpenShift Console: chat on the right steers agentic runs and updates the console on the left—including steer checkpoints, run-aware free-form chat, and spawning new runs from conversation. Early design exploration (OCP / OLS); not yet productized—team plans to revisit when BU/eng prioritizes further. Tracked in [HPUX-2340](https://redhat.atlassian.net/browse/HPUX-2340).

OpenShift Console chat↔run steering exploration


### Ansible AI Assisted Installer on HCC

Guided chat workflow that collects deployment requirements, then generates and iterates an AAP inventory file for install—reducing manual template editing and back-and-forth with docs/support. Conversation gathers host groups, passwords, and topology details; output is structured inventory the user reviews and adjusts before use. Concept-tested 2025 Q3 (web prototype; HCC integration planned as Phase 2). (; [Figma](https://www.figma.com/proto/njRXImKdJHF1QaXaxpqBbD/Red-Hat-AI-assisted-Ansible-Installer-Inventory-File-builder?page-id=0%3A1&node-id=1-33))

Ansible AI Assisted Installer inventory chat

---

## Recommended components

- **[Chatbot](https://www.patternfly.org/extensions/chatbot/overview/demo#basic-chatbot):** Primary surface for proactive dialogue, quick replies, and tool-driven steps within a guided workflow.
- **[Drawer](https://www.patternfly.org/components/drawer):** Supports dual-panel layouts that show ongoing chat alongside structured case or workflow details.
- **[Wizard](https://www.patternfly.org/components/wizard):** Use when the workflow has explicit sequential steps with validation gates; combine with conversational prompts inside steps where clarification is needed.
- **[Progress stepper](https://www.patternfly.org/components/progress-stepper):** Communicates position in a multi-step agent journey and which steps remain.
- **[Form](https://www.patternfly.org/components/forms/form/):** Renders auto-filled intake fields the user can verify before submitting; pair with helper text that states AI-suggested values.
- **[Primary detail](https://www.patternfly.org/patterns/primary-detail):** Provides a basis for how split layouts can be achieved.

---

## Related standards

- [Structured prompts](/patterns/input-authoring/structured-prompts/)
- [Contextual AI invocation](/patterns/input-authoring/contextual-ai-invocation/)
- [Prompt templates](/patterns/input-authoring/prompt-templates/)

---

## Notes for PatternFly

- **Request for a split layout demo:** Expand drawer, chatbot, and primary-detail examples for persistent side-by-side case or form preview during multi-turn collection.

---

## Assumptions and research questions

### Assumptions

Assumptions are indicated with * throughout the standard.

- **Purpose and value:** Reduce cognitive load, Reduce context switching, Unify collection and completion, Speed up administrative tasks
- **When to use:** End-to-end troubleshooting, Support case creation with rich context, Multi-step, context-heavy upgrades or installs, Disconnected handoffs today require manual summarization
- **When not to use:** Simple data entry, Single-shot questions, Open-ended co-creation, Outside complex troubleshooting or case workflows
- **Example visualizations:** Dual-panel chat with live case details, Dynamically pre-filled support forms, Proactive diagnostic collection step

### Research questions

- When a diagnostic suggestion appears proactively, do users understand why it appeared, and when do they accept, defer, or dismiss it?
- When AI or system data prefills a case, can users detect and correct errors? What source labels help?
