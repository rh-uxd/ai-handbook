---
title: "Code execution results"
description: "Show backend details of AI-executed code and tools for niche debugging use cases that need more than a concise chain-of-thought tool trace"
category: "Generation & Output"
status: "Experimental"
date: 2026-11-05
last_updated: 2026-12-10
contributors:
  - "Kayla Chumley"
  - "Lisa Lyman"
  - "Applied AI UX"
---

# Code execution results

## Overview
Code execution results surface backend details from when an AI assistant runs code or tools on the user’s behalf. Triggered by an execution results control button, the code execution output typically appears in a chat-adjacent drawer. It separates tools called, returned values, events, timing, and errors so users can inspect, copy, download, and debug without losing that output from conversation history. This is a niche, detail-oriented pattern—not every product or user needs this depth. Chain of thought covers high-level streaming reasoning, whereas code execution results isolate deep, deterministic runtime telemetry.

---
## Purpose and value
- **Clear separation of output channels:** Keeping return values and tool-call payloads visually distinct lets users scan successes, failures, and runtime outputs at a glance instead of hunting through a raw stream.
- **Transparent step-level timing:** Exposing run status alongside execution and per-step durations—consistent with standard monitoring and history patterns—helps users pinpoint latency across reasoning, searches, and tool execution.
- **Persistent output portability:** Keeping results accessible to copy or download after the chat moves on allows users to paste stack traces into tickets, archive logs, or rerun analyses later.
- **Surface errors for diagnosis:** Show failures clearly with stack traces and labeled error channels rather than burying them in successful output. Users already treat error-related attachments as a primary diagnostic input.
- **Enable step-level debugging:** Give easy access to detailed step inputs and outputs, including live-style indicators of errors, so users can tell where an agentic run went wrong.
- **Support next actions in context:** Prefer embedding retry, edit, or fix actions near the failing output rather than forcing users to leave the results view to recover.
---
## When to use
- **Debugging failed agent or workflow runs:** A hybrid or multi-step run failed and users need deterministic runtime evidence (syntax, permissions, stderr) separate from high-level AI planning narrative.
- **Large or multi-channel output:** Output spans return values, events, or tool payloads that would overwhelm an inline chat bubble or a collapsed CoT block.
- **Preserving exact run artifacts in-session:** Users need to copy or download the exact execution output for tickets or follow-up prompts without leaving the results drawer.
- **Developer portal or IDE-adjacent assistants:** Surfaces such as RHDH agentic workflows where a dedicated execution-results drawer is appropriate beside the conversation. <a href="#assumptions" class="assumption-marker" style="color:#ee0000;font-weight:700;text-decoration:none">*</a>
---
## When not to use
Do not open a full execution-results drawer by default.
- **Plain conversational answers with no runtime:** If the assistant did not execute code or tools, do not invent an empty results drawer. A results control implies there is a recorded run to inspect, and the standard should not suggest such a run exists when it does not.
---
## Examples and visualizations
*Screenshots below may not match existing implementations in products.*

#### Red Hat Developer Hub (RHDH) - Execution results drawer
[RHDH / Augment prototype](https://agentic-524bde.pages.redhat.com/augment-citi/augment): an execution results control inline with the chat opens a right-side drawer.

RHDH prototype execution results drawer opened from chat, showing the overall results layout

Execution results drawer with a timed trace of agent steps alongside code context

Execution results drawer section focused on a tool call or output channel with copy affordances

Execution results drawer output panel preserving formatted results for inspection and copy

---
## Recommended components
- **[Code block](https://www.patternfly.org/components/code-block):** Read-only multi-line code with copy and optional show more/less. Use it for stdout, return values, and other copyable channels.
- **[Clipboard copy](https://www.patternfly.org/components/clipboard-copy):** Copies a value to the clipboard. Use it for single-line return values, command strings, or IDs beside denser code blocks.
- **[Log viewer](https://www.patternfly.org/extensions/log-viewer):** High-performance log view with search, download, and fullscreen. Use it for long stderr or streaming console output that exceeds a short code block.
- **[Alert](https://www.patternfly.org/components/alert):** Brief status messages. Use danger or warning variants to promote failures and stack-trace summaries above the raw channels.
- **[Expandable section](https://www.patternfly.org/components/expandable-section):** Reveals content hidden by default. Use it for full stack traces, large payloads, and “show more” on truncated output (with an explicit truncation warning).
- **[Drawer](https://www.patternfly.org/components/drawer):** Sliding panel for secondary detail. Use it as the shell for chat-adjacent execution results so the conversation stays in view.
- **[Label](https://www.patternfly.org/components/label):** Compact status and category annotations. Use it to mark stdout, stderr, return, duration, and success or failure.
- **[Progress](https://www.patternfly.org/components/progress):** Communicates ongoing work. Use it only while a run is still producing output; hand off completed channels to code block or log viewer.
---
## Related standards
---
## Notes for PatternFly
- **Composite execution-results pattern:** PatternFly ships code block, log viewer, alert, drawer, and expandable section, but does not document a composed “execution results” pattern that separates stdout, stderr, return, timing, and errors in one chat-adjacent drawer. Handbook authors and product teams currently assemble this as a custom composition (as in the RHDH prototype).
- **Truncation with recovery:** Code block’s show more/less helps, and log viewer supports download, but PatternFly does not define required warning copy when output is truncated for performance.
- **Failure-type differentiation:** Competitors still lack strong UX for probabilistic AI failures versus deterministic runtime failures. PatternFly has no guidance for presenting that distinction inside execution results.
- **Inline remediation actions:** Embedding retry, edit, or fix beside a failed channel is a competitive pattern (for example n8n and Mindstudio) that PatternFly does not specify for code or log output surfaces.
---
## Assumptions and research questions
<a id="assumptions"></a>
#### Assumptions
Assumptions are indicated with <a href="#assumptions" class="assumption-marker" style="color:#ee0000;font-weight:700;text-decoration:none">*</a> throughout the standard.
- **[When to use](#when-to-use):** Developer portal or IDE-adjacent assistants
#### Research questions
- Can people find what failed? Ask participants to use the results view to identify the failed step and the output that explains it. Test whether the display actually helps diagnosis.
- Can people decide what to do next? Ask what they would do after inspecting the failure—such as edit, test, retry, or escalate. Test whether the information supports a good decision.
