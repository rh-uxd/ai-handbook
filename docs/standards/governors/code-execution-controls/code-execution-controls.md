---
title: "Code Execution Controls"
description: "Safety controls for AI-generated code execution — preview the full script, disclose permissions and sandbox boundaries, and require explicit approval before anything runs."
category: "Governors"
status: "Experimental"
date: 2026-12-04
last_updated: 2026-12-16
contributors:
  - "Anh Nguyen"
  - "Kayla Chumley"
  - "Lisa Lyman"
  - "Applied AI UX"
---

# Code Execution Controls

---

## Overview

Code Execution Controls are the pre-run safety gate for AI-generated code or tool execution. Before the system runs anything, users see the full proposed code (or command), what permissions and resources it will touch, whether execution is sandboxed or production-impacting, and controls to approve, modify, or cancel. The pattern ends in an explicit human decision — not in runtime output.


---

## Purpose and value

- **Makes permission scope legible** - People need to know what they grant when they click execute or analyze.
- **Supports enterprise guardrails** - Limited, specific permissions — not a wildcard.
- **Separates preview from results** - Keeps Governors guidance distinct from Generation & Output.
- **Aligns with HITL expectations** - Code execution as a high-risk approval subset.

---

## When to use

- **AI proposes runnable code or shell commands** - Scripts, playbooks, manifests, or CLI snippets the assistant will execute on the user’s behalf.
- **Permissions or credentials are in play** - The run needs access the user must understand before approving.
- **Sandbox vs production matters** - The UI must state whether execution is isolated, dry-run, or will mutate live environments (Preview > Approve > Sandbox > Embed).
- **Users may edit before run** - Approval is not a blind yes/no.
- **Long or costly runs** - Disclose timeout and resource limits.
- **Developer portal / MCP / IDE assistants** - Chat or panel flows where generated code would run against real backends. ([DTUX-2820](https://redhat.atlassian.net/browse/DTUX-2820))

---

## When not to use

- **Do not auto-execute gated actions without approval** - Require this control before runnable code/shell, writes or mutations, privileged access, or sensitive-data access. Never run those on the user’s behalf immediately after generation, including from a prior approval in the same session. Do not hide the code or permissions for a gated action, and do not bypass sandbox boundaries when policy requires isolation.
- **Plain conversational answers with no execution** - If the response only explains a concept or shows code for the person to consider, that is not system execution; do not show Code Execution Controls. Extra confirmations add overhead in multi-step work. ([CHI study of confirmation frequency](https://arxiv.org/abs/2510.05307))
- **Low-risk read-only tool calls** - A harmless lookup (no write, no privilege elevation, no sensitive-data access) may proceed without a full code-preview gate; use a lighter confirmation or none if product policy allows, to avoid approval fatigue.

---

## Examples and visualizations

*Screenshots below may not match existing implementations in products.*

### In-chat approval before apply

When an agent will apply a manifest, delete a resource, or change configuration, pause the chat for an approval dialog. Show the tool and target, let users review or edit parameters, and record approve/reject in an audit trail. Same interaction model for runnable payloads before execution. ([DTUX-2820](https://redhat.atlassian.net/browse/DTUX-2820)) *****

In-chat approval before apply

*No product screenshot of the HITL approval gate yet. The agentic demo linked from DTUX-2820 is a broader experience and does not currently ship that dialog — add an RHDH Augment (or similar) in-chat approval capture when available.*

### Tool-call card with explicit run (PatternFly Chatbot)

Extend [messages with tool calls](https://www.patternfly.org/patternfly-ai/chatbot/messages/#messages-with-tool-calls) with full code body, environment disclosure, and explicit run — not implicit continuation.

### Dry-run or sandbox disclosure

Before production execute, label the environment and say what that label means for this run:

- **Dry run** - Validates or simulates the proposed change without persisting it. Say what will *not* be written, and note limits (for example skipped steps or incomplete prediction when later steps depend on earlier results).
- **Sandbox** - Runs in an isolated or non-production target. Disclose whether it can still read live data, call external services, or change anything inside that sandbox.
- **Production** - Requires a separate, explicit confirmation after dry-run/sandbox when policy expects that path. Do not reuse the earlier approval as consent to promote.

Show the label next to the run control and, when useful, list resources the script will read or write. (, [Ansible check mode](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_checkmode.html), [Kubernetes server-side dry-run](https://kubernetes.io/docs/reference/using-api/api-concepts/)) *****

*No product screenshot attached yet — add a sandbox vs production labeling example when available.*

---

## Recommended components

**[Code block](https://www.patternfly.org/components/code-block):** Full proposed script preview before approval.

**[Code editor](https://www.patternfly.org/components/code-editor):** Offer only when policy allows. Prefer parameters, step edits, or AI revision for corrections; use an editable editor only when people must change a large code block. After edits, Approve/Run uses the updated payload and refresh impact/permissions if scope changed. ([Code editor design guidelines](https://www.patternfly.org/components/code-editor/design-guidelines/), ) *****

**[Modal](https://www.patternfly.org/components/modal):** Focused pre-run review.

**[Alert](https://www.patternfly.org/components/alert):** Production-impacting scope warnings.

**[Form](https://www.patternfly.org/components/forms/form) / [Description list](https://www.patternfly.org/components/description-list):** Permissions, timeout, sandbox fields.

**[Button](https://www.patternfly.org/components/button) / [Label](https://www.patternfly.org/components/label):** Execute-specific labels and environment tags.

**[Chatbot tool calls](https://www.patternfly.org/patternfly-ai/chatbot/messages/#messages-with-tool-calls):** Inline run/cancel with code body.

---

## Related standards


---

## Notes for PatternFly

- **Pre-run code execution gate is not a PatternFly pattern yet** - Composed recipe for full script preview, permission/scoped resource disclosure, sandbox labeling, modify-before-run, and action-specific execute labels.
- **Sandbox vs production labeling** - No AI handbook–aligned guidance for Preview > Approve > Sandbox > Embed in code execution flows.
- **Editable vs read-only preview** - Code editor vs code block tradeoffs for auditability. ([PatternFly guidance](https://www.patternfly.org/components/code-editor/design-guidelines/), [Code Block](https://www.patternfly.org/components/code-block/design-guidelines/)) *****

---

## Assumptions and research questions

### Assumptions

Assumptions are indicated with ***** throughout the standard.

- **Example visualizations:** In-chat approval before apply; Tool-call card with explicit run; Dry-run or sandbox disclosure
- **Recommended components:** Code editor for modify-before-run
- **Notes for PatternFly:** Editable vs read-only preview

### Research questions

- What permission detail (paths, roles, APIs) do users require at execute time versus trusting a summary label?
- How should dry-run output be shown — still as Results after a sandbox run, or inline before production promotion?
- At what point does a code preview gate create approval fatigue compared with general Action Confirmation?
- Do users expect to edit raw commands, or only high-level parameters with the script read-only?

### Metrics to track

1. Approval-to-execution rate (segment by sandbox vs production)
2. Modification rate before run
3. Production execute without sandbox when policy recommends sandbox-first

---

## AIA/PIA policy dependency and consultation

- **Consultation:** Potential consultation: Data & AI Governance, Security. Potential consultation: No automatic review. Consultation is triggered only if the actual standard/use case introduces the relevant condition—sensitive data, third-party access, privacy implications, elevated security risk, etc.
- **Why it intersects:** Risk and oversight requirements depend on what the AI can execute and its autonomy. Security requirements may also apply beyond your policy.
