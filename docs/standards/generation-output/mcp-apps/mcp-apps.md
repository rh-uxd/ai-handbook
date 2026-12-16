---
title: "MCP Apps"
description: "Optional interactive views on a tool result that help people inspect information and make controlled decisions in AI workflows"
category: "Generation & Output"
status: "Experimental"
date: 2026-11-12
last_updated: 2026-12-16
contributors:
  - "Lisa Lyman"
  - "Mark Riggan"
---

<p>🚧 <strong><em style="color:#c86500">Work in progress</em></strong> <em>(remove when ‘done’)</em></p>

# MCP Apps

## Overview
Model Context Protocol (MCP) Apps are interactive interfaces that an MCP server provides and a compatible host renders in a sandbox. Red Hat products can offer the same capability through native PatternFly components. They're embedded directly inside an AI chat, letting you view and manipulate data visually while staying in the workflow. Each view stays focused on one task, and ensures the chat always includes a complete text fallback if the visual widget fails to load or isn't supported.

---
## Purpose and value
- **Task in chat:** The user can view and work with the data inside the chat, instead of opening the full product or piecing it together from text. ([MCP Apps overview](https://modelcontextprotocol.io/extensions/apps/overview#when-to-use-mcp-apps))
- **Complete answer without the app:** When the app does not open, users still get the finding, the identifiers, the scope, the source, when it was observed, what is uncertain, and a next step. The answer stands on its own. ([OpenAI: return useful results without UI](https://developers.openai.com/plugins/build/mcp-server#return-useful-results-without-ui))
- **Trust what they are looking at:** The user can see which Red Hat service, account, environment, scope, and source is being used. They can tell live data, cached data, an interpretation, and a proposed change apart. Looking at the view does not change the system.
- **Familiar task across products:** The user can compare rows, read a trend, or inspect one resource with the same patterns wherever they work. A special view appears only when those patterns cannot do the job. When a host cannot show the app, they still get a useful result in text. ([Maintain Consistency and Adhere to Standards (Usability Heuristic #4) - NN/G](https://www.nngroup.com/articles/consistency-and-standards/), [PatternFly • Foundations and styles overview](https://www.patternfly.org/foundations-and-styles/overview/))
- **Same task, in a Red Hat product or host:** In a Red Hat product, the users get a native view of the task. In another host, they get that same task in an embedded app only when the portable view is worth it. The object, source, freshness, states, controls, and accessibility stay the same in both. ([Maintain Consistency and Adhere to Standards (Usability Heuristic #4) - NN/G](https://www.nngroup.com/articles/consistency-and-standards/), [PatternFly • Foundations and styles overview](https://www.patternfly.org/foundations-and-styles/overview/))
---
## When to use
- **Interaction improves the outcome:** Use an app when the person must compare, filter, sort, inspect supporting fields, or review an action before proceeding, and the view fits the host. A tool call does not require an app. Choose the smallest response that completes the task. ([MCP Apps overview](https://modelcontextprotocol.io/extensions/apps/overview#when-to-use-mcp-apps))
- **Focused choices:** Keep essential fields visible and move supporting detail behind an explicit action. Reduce columns, stack records, or use a labeled horizontal-scroll region when comparison requires columns. Fewer competing choices are easier to scan. ([Hick's Law](https://lawsofux.com/hicks-law/))
- **Continuity across entry points:** Keep object identity, scope, source, freshness, permissions, and approval rules consistent as a person moves between views. When users switch hosts or return later, carry forward the task, relevant evidence and artifacts, progress, and pending decisions where host capabilities and organization policy allow. Show users what they can resume.
- **Complex or interdependent tasks:** Use an app to explore complex data, configure interdependent options, inspect rich media, monitor changing state, or complete a multi-step workflow that text cannot carry alone. ([MCP Apps - Model Context Protocol](https://modelcontextprotocol.io/extensions/apps/overview#when-to-use-mcp-apps))
- **Equivalent native views:** Apply the same Table, Metrics, and Resource guidance in Red Hat-owned experiences with native components. An embedded MCP App is not required there. ([Maintain Consistency and Adhere to Standards (Usability Heuristic #4) - NN/G](https://www.nngroup.com/articles/consistency-and-standards/), [PatternFly • Foundations and styles overview](https://www.patternfly.org/foundations-and-styles/overview/))
- **Text-first hosts:** In a command-line interface, use the same capabilities with a complete text or structured result and explicit review for consequential actions. ([MCP Apps Overview](https://apps.extensions.modelcontextprotocol.io/api/documents/overview.html), [Build an MCP server – Plugins | OpenAI Developers](https://developers.openai.com/plugins/build/mcp-server#return-useful-results-without-ui))
- **Air-gapped delivery:** Preserve the shared task patterns, identity, policy, and text equivalent in disconnected deployments. Provision the host, model, server, and reviewed assets inside the approved network, and keep freshness and unavailable capabilities explicit. A local server or bundled UI alone does not establish support. ([Red Hat disconnected-deployment documentation](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.2/html/installing_and_uninstalling_openshift_ai_self-managed_in_a_disconnected_environment/deploying-openshift-ai-in-a-disconnected-environment_install))
Before a consequential action runs, show the target and expected effect.
---
## When not to use
- **A sentence is enough:** Prefer a normal response when one status, explanation, command, calculation, or short list completes the task. Include source, scope, and observation time when they affect trust. Example: “Is payments-api ready?” merits a sourced text answer. “Compare pods with restarts in payments” may benefit from a sortable table. ([What makes a great ChatGPT app](https://developers.openai.com/blog/what-makes-a-great-chatgpt-app))
- **A full product inside the conversation:** Do not recreate product navigation or a full shell in the view. Choose a regular web app or native product view when conversation context and an inline app do not improve the task. ([MCP Apps overview](https://modelcontextprotocol.io/extensions/apps/overview#when-to-use-mcp-apps))
- **The app adds no value:** Do not open an app only because a tool can return one, hide a simple answer in the view, or require a click to learn the result. Do not use a table or chart when a sentence or short list is clearer. ([MCP Apps - Model Context Protocol](https://modelcontextprotocol.io/extensions/apps/overview#when-to-use-mcp-apps))
- **Stale writes:** Do not execute an action from an older or reopened view against a stale snapshot. If the effect has changed since the person reviewed it, show the difference and request renewed confirmation. ([Confirmation Dialogs Can Prevent User Errors — If Not Overused](https://www.nngroup.com/articles/confirmation-dialog/))
---
## Examples and visualizations
*Screenshots below may not match existing implementations in products.*

*For example, someone starts an OpenShift upgrade review in a supported host, pauses for approval, then resumes in the OpenShift console with the same target, evidence, and pending decision. A text-only host shows the current status, the evidence needed to review the change, and the next action the user is authorized to take.*

*Table, Metrics, and Resource are illustrative examples. Product teams can bring other use cases when an interactive view helps users complete a task. Apply the same accessibility, text fallback, and action review guidance to each use case.*

#### Compact app anatomy
The compact app uses one dedicated card. The header shows the Red Hat logo and an optional check time and circular refresh control, then the task title, optional description, focused content, optional full-width primary action, and optional footnote. Keep the host response useful beside it. These OpenShift reference figures use fixture data. <a href="#assumptions" class="assumption-marker" style="color:#ee0000;font-weight:700;text-decoration:none">*</a>

Compact MCP App card anatomy, with a Red Hat header, task title, content, and optional action

#### Table pattern
Show object type, environment, result count, freshness, and the identifiers needed to tell rows apart. Use an app when the users need to sort, filter, compare fields, inspect a row, or take a row action, and state the main finding in the response text. In a narrow host, use a list if columns would wrap. Reference: compare OpenShift workloads with warnings, or find Red Hat Enterprise Linux hosts that need a patch. <a href="#assumptions" class="assumption-marker" style="color:#ee0000;font-weight:700;text-decoration:none">*</a>

Table pattern MCP App reference in a light theme, using fixture data

#### Table text equivalent
When a short list or small text table shows the relevant rows and fields at a glance, and the user does not need to work with individual rows, return that text equivalent instead of an app. The answer must stand alone when the app is absent or fails. ([MCP Apps Overview](https://apps.extensions.modelcontextprotocol.io/api/documents/overview.html))

Table pattern terminal text equivalent in a dark theme, using fixture data

#### Metrics pattern
Name the metric, unit, scope, time range, source, freshness, and any gaps. In the compact view, name what a percentage is based on, and make the measured and total values inspectable when they affect interpretation. State the trend in words and do not rely on color alone. Reference: inspect OpenShift memory use over the last hour, or compare Ansible Automation Platform job success rates by day. ([Understanding Success Criterion 1.1.1: Non-text Content | WAI | W3C](https://www.w3.org/WAI/WCAG22/Understanding/non-text-content))

#### Metrics text equivalent
Use text when one value, a simple change, or a threshold outcome answers the question. Give the unit, scope, time range, and observation time needed to interpret it. A chart need not repeat a number that the text already states. ([MCP Apps Overview](https://apps.extensions.modelcontextprotocol.io/api/documents/overview.html), [Understanding Success Criterion 1.1.1: Non-text Content | WAI | W3C](https://www.w3.org/WAI/WCAG22/Understanding/non-text-content))

Metrics pattern terminal text equivalent in a dark theme, using fixture data

#### Resource pattern
Show resource kind, name, location, status, source, and last known update, plus product-specific identifiers such as namespace and cluster where they apply. Separate the interpreted summary from source fields or YAML. Offer copy and open-in-product actions when authorized, and explain redaction and permission limits. Reference: inspect an OpenShift deployment, or review a Hybrid Cloud Console recommendation and its affected systems.

Resource pattern MCP App reference in a light theme, using fixture data

#### Resource text equivalent
Use text when one resource status, a specific field, or a direct link resolves the question. Name the resource and environment, and say when its state was observed. Keep the summary useful without the view. ([Build an MCP server – Plugins | OpenAI Developers](https://developers.openai.com/plugins/build/mcp-server#return-useful-results-without-ui))

Resource pattern terminal text equivalent in a dark theme, using fixture data

---
## Recommended components
- **[Message Content](https://www.patternfly.org/extensions/chatbot/messages):** See PatternFly for examples of code, lists, tables, images.
- **[Card](https://www.patternfly.org/components/card/):** Use a card to visually group content or distinguish it from the rest of a page. Used here as the dedicated app container for the Red Hat header, task title, content, and optional action.
- **[Table](https://www.patternfly.org/components/table/):** Organize structured data into columns so the user can scan and compare rows, with sorting and row actions when the task needs them. When columns no longer fit, stack each row as attribute-value pairs.
- **[Area chart](https://www.patternfly.org/components/charts/area-chart/):** An area chart provides metrics for a single series over a continuous scale, usually time, with a fill for emphasis. Used here when the shape of a trend, a comparison, or a gap in the data needs inspection. Pair it with a text summary and do not rely on color alone.
- **[Description list](https://www.patternfly.org/components/description-list/):** Use a description list for a set of terms and definitions about one resource, such as kind, name, location, status, source, and last update.
- **[Code block](https://www.patternfly.org/components/code-block/):** Show a configuration snippet, such as YAML, with a copy action. Used here to separate source fields from the interpreted resource summary.
- **[Label](https://www.patternfly.org/components/label/):** Display a short metadata string. Used here for status and product details such as an OpenShift namespace, with a text cue as well as color.
- **[Empty state](https://www.patternfly.org/components/empty-state/):** Explain that there is nothing to show, or that the person cannot continue, and offer one recovery action. Used here for no results, access denied, and unsupported UI. Do not call a failed tool offline unless the client has evidence of network loss.
- **[Skeleton](https://www.patternfly.org/components/skeleton/):** A skeleton exposes content incrementally and should match the structure of the view that is loading. Used here for Table, Metrics, and Resource loading. Do not shimmer indefinitely.
- **[Button](https://www.patternfly.org/components/button/):** A button communicates and triggers an action. Used here for the optional full-width primary action and the circular refresh control.
- **[Alert](https://www.patternfly.org/components/alert/):** An alert communicates a brief, important message. Used here when a tool fails and the person needs the primary issue plus one recovery action in the content area.
---
## Related standards
---
## Notes for PatternFly
- **No MCP App shell:** PatternFly documents [Card](https://www.patternfly.org/components/card/), but not an in-card Red Hat header with logo, check time, and circular refresh for a view embedded in an external host.
- **Text equivalent sits outside the card:** The useful answer belongs in the host conversation, not as another region inside the card. PatternFly does not document pairing a card with a required standalone text result.
- **Charts need a non-visual equivalent in a narrow host:** [Area chart](https://www.patternfly.org/components/charts/area-chart/) covers trend display. It does not cover a required text summary, an accessible data view, or a narrow editor panel where the chart must still make sense if color or the frame fails.
- **Host theme and iframe boundary:** There is no PatternFly guidance for adapting semantic tokens to an external host theme, or for keyboard and screen-reader behavior across an iframe boundary.
- **Brand accent is not status:** This standard uses a brand-red heading accent that must not be read as health. PatternFly status colors do not document that exception.
- **Menus must stay in the frame:** Narrow-panel column reduction, and actions that must not depend on a menu escaping an iframe, are not documented as a host-embedded pattern.
---
## Assumptions and research questions
<a id="assumptions"></a>
#### Assumptions
Assumptions are indicated with <a href="#assumptions" class="assumption-marker" style="color:#ee0000;font-weight:700;text-decoration:none">*</a> throughout the standard.
- **[Example visualizations](#examples-and-visualizations):** Compact app anatomy, Table pattern, Table text equivalent, Metrics pattern, Metrics text equivalent, Resource pattern, Resource text equivalent
#### Research questions
- When does a view help more than a text answer or native product view?
  - In realistic status, comparison, and resource-review tasks, observe what people choose, whether they find the correct answer, and when interaction changes their decision. Compare the same task across presentation types.
- What must a compact app and its table keep visible so people choose the right result and next step?
  - Use a realistic OpenShift workload or RHEL patch task where selecting the wrong row or environment would matter. In regular and narrow hosts, observe whether people identify the source product, environment, check time, and target row; compare or filter results; and choose the correct next step. Compare a table with a stacked list at narrow width while keeping the host's short text answer available. Note whether the header, refresh control, primary action, and footnote help or obscure the task.
- Can people distinguish a safe write from a stale or unauthorized one?
  - Present a read-only result, a proposed change, and a reopened view whose target state changed. Observe which details people inspect and whether they approve, decline, or move the plan into their own workflow.
- Does the same task remain usable without an app or network access?
  - In a text-only host and an approved disconnected test environment, observe whether people get a valid result, understand the limits, and know what to do after connection, permission, or unsupported-UI failures.
