---
title: "Integration Connectors"
description: "Connect external data sources and services to AI systems with secure OAuth authentication, visible permissions, and explicit user authorization — not silent auto-connect."
category: "Input & Authoring"
status: "Experimental"
date: 2026-12-07
last_updated: 2026-12-17
contributors:
  - "Anh Nguyen"
  - "Lisa Lyman"
  - "Applied AI UX"
---

# Integration Connectors

---

## Overview

Integration Connectors are how users link external data sources and services into an AI experience — CRMs, observability backends, Git providers, ticketing systems, MCP servers, and other APIs. The pattern covers discovering what can be connected, understanding why each integration matters, authorizing with OAuth (or equivalent), seeing which permissions are granted, managing active connections, and disconnecting cleanly. Connections are never silent; credentials stay in token-based flows rather than users pasting secrets into prompts.

This standard covers both admin-provisioned (shared/org) and user-consented (personal) connectors, including gateway or hub setups where one connection exposes multiple upstream tools. Connecting authorizes capability; it does not replace run-time approval when the agent acts.


---

## Purpose and value

- **Enables bring-your-own context** - Customers expect AI to work with systems they already use. ([UIEUX-410](https://redhat.atlassian.net/browse/UIEUX-410))
- **Makes permissions negotiable** - Governance and security are top MCP adoption barriers.
- **Supports a unified auth mental model** - One authentication model across services rather than per-integration password sprawl.
- **Unlocks agentic tool use safely** - Tool calling only works when APIs are reachable and policy allows; connectors make that legible at connect time.
- **Reduces integration stitching fatigue** - Avoid separate manual hookups for security, governance, and infra.

---

## When to use

- **AI needs data or actions outside the product** - The assistant should read tickets, repos, metrics, or third-party APIs to answer or act.
- **OAuth or SSO is supported** - Prefer OAuth 2.0 / OIDC over pasting long-lived secrets in chat.
- **Users manage a catalog of integrations** - Settings, admin, or in-context Connect flows.
- **Permission scope and upgrades** - When a connector gains capabilities or the agent needs write (or other expanded) access mid-workflow, request incremental re-consent for the new scope; don’t force a full reconnect that breaks the active session. ([UIEUX-617](https://redhat.atlassian.net/browse/UIEUX-617))
- **MCP or plugin models** - Connect servers, skills, or extensions with education on what each adds.
- **Disconnect and rotate are required** - Revoke, reconnect, and token refresh without support tickets. ([Security and Privacy Perceptions of Third-Party Application Access for Google Accounts](https://www.usenix.org/conference/usenixsecurity22/presentation/balash))
- **Granular tool or skill toggles at connect** - Let users enable only the MCP tools/skills they need so unused schemas don’t inflate the context window.

---

## When not to use

- **Do not auto-connect without explicit authorization** - Pre-checked “connect everything” violates trust and policy.
- **Do not hide permissions** - OAuth consent must be understandable; burying scope in legal text fails the pattern.
- **Do not store raw credentials or pass unscoped tokens** - Prefer OAuth / token exchange and short-lived workload identity. Do not encourage static super-user API keys, long-lived secrets in the UI, or unscoped token passthrough into prompts or agents.
- **Do not request excessive scope** - Minimal permissions at first connect; expand with new consent. ([NIST's Security and Privacy Controls for Information Systems and Organizations](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf#page=63), [MCP Authorization Specifications](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization), ) *****
- **Do not duplicate Discovery & Onboarding** - Discovery explains *that* AI exists; this standard is *wiring* external systems.
- **Legacy systems with no API path** - Surface the limitation honestly rather than a broken connector UI.
- **Air-gapped or custom PKI environments** - For self-hosted endpoints or custom CA certificates, document how trust is established (and what fails closed) instead of assuming public OAuth or default trust stores.

---

## Examples and visualizations

*Screenshots below may not match existing implementations in products.*

### Settings bundle — integrations and notifications

Hybrid Cloud Console settings give admins a durable place to see what is connected and how alerts flow — a model for AI connector management outside chat. ([Hybrid Cloud Console](https://console.redhat.com/))

Settings bundle — integrations and notifications

### MCP server connection and capability disclosure

Pair connect/auth with a short capability summary and link to deeper docs after MCP server connect.

*No product screenshot attached yet.*

### OAuth consent with plain-language scope

Restate what the AI will be able to do before saving a connection; offer Connect / Cancel with limited scope. ([Google third-party access study](https://www.usenix.org/conference/usenixsecurity22/presentation/balash), [Usable smartphone permissions study](https://www.usenix.org/conference/usenixsecurity21/presentation/shen-bingyu)) *****

*No product screenshot attached yet.*

### Mid-session failure and disconnect impact

Beyond first connect, show what happens when a dependency fails mid-work and what disconnect affects:

- **Token expiry or MCP outage** - Preserve chat/run context, fall back to read-only diagnostics when possible, and offer an inline Reconnect (Alert with action link).
- **Partial access** - Prefer status Label / helper text (for example “Connected — Read-only in GitHub; write needs maintainer access”) over a generic 403.
- **Disconnect blast radius** - In the disconnect Modal, name what pauses or breaks (for example “Disconnecting GitOps will pause 2 active remediation workflows”).

*No product screenshot attached yet — add expired/degraded and disconnect-impact captures when available.*

---

## Recommended components

**[Wizard](https://www.patternfly.org/components/wizard):** Multi-step connect flows.

**[Modal](https://www.patternfly.org/components/modal):** OAuth consent and disconnect confirmation.

**[Form](https://www.patternfly.org/components/forms/form) / [Description list](https://www.patternfly.org/components/description-list):** Integrations, scopes, and status.

**[Card](https://www.patternfly.org/components/card) / Gallery:** End-user connector discovery catalogs (browse available integrations + short value summaries). Prefer Card/Gallery for browsing; use Table for dense admin lists.

**[Table](https://www.patternfly.org/components/table):** Admin views of many connectors.

**[Toolbar](https://www.patternfly.org/components/toolbar) / Search:** Filter and find connectors once an org scales to many MCP servers or integrations (about 10+).

**[Button](https://www.patternfly.org/components/button) / [Dropdown](https://www.patternfly.org/components/menus/dropdown) (kebab):** Connect, Disconnect, and Rotate. Do not use Switch for these — Switch implies an immediate on/off without a confirmation dialog, which conflicts with OAuth redirects on connect and a confirmation Modal on disconnect.

**[Switch](https://www.patternfly.org/components/switch) / [Checkbox](https://www.patternfly.org/components/forms/checkbox):** Enable or disable individual MCP tools or scopes *after* the connection exists.

**[Popover](https://www.patternfly.org/components/popover) / [Tooltip](https://www.patternfly.org/components/tooltip):** Inline plain-language permission explanations without cluttering forms or tables.

**[Alert](https://www.patternfly.org/components/alert):** Auth errors, expired tokens, and inline Reconnect actions.

**[Label](https://www.patternfly.org/components/label):** Connected / disconnected / error / partial-access states.

**[Empty state](https://www.patternfly.org/components/empty-state):** No integrations yet — value and primary connect action.

---

## Related standards


---

## Notes for PatternFly

- **AI integration catalog is not a PatternFly pattern yet** - Wizard, Table, and Form cover pieces, but there is no documented recipe for OAuth connect + scope disclosure + active integration management in AI settings.
- **Unified auth across connectors** - Consistent “connected as …” and token refresh messaging across surfaces.
- **MCP-specific connect education** - Short in-flow explanation of client vs server roles until MCP mental models mature.

---

## Assumptions and research questions

### Assumptions

Assumptions are indicated with ***** throughout the standard.

- **When to use:** Disconnect and rotate are required.
- **When not to use:** Do not request excessive scope.
- **Examples:** Settings bundle integrations pattern.
- **Notes for PatternFly:** Unified auth across connectors.

### Research questions

- What permission granularity do users expect at connect time vs at first agent use?
- Does a single “Red Hat AI identity” model reduce connector abandonment vs per-service OAuth?
- How should token/cost visibility for MCP integrations appear at connect vs runtime?
- What disconnect affordances do admins require (org-wide revoke vs user-level)?

### Metrics to track

1. Connect completion rate
2. Scope expansion acceptance
3. Active integration count vs auth-related support tickets

---

## AIA/PIA policy dependency and consultation

- **Consultation:** Potential consultation: Data & AI Governance, Security. Potential consultation: No automatic review. Consultation is triggered only if the actual standard/use case introduces the relevant condition—sensitive data, third-party access, privacy implications, elevated security risk, etc.
- **Why it intersects:** Consultation depends on whether the connector provides data access, introduces a third party, or establishes a new data pathway.
