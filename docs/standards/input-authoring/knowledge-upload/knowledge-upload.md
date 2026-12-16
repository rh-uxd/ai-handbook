---
title: "Knowledge Upload (BYOK)"
description: "User-provided knowledge base upload with organization, indexing, search, and clear retention policies"
category: "Input & Authoring"
status: "Recommended"
date: 2026-12-07
last_updated: 2026-12-14
contributors:
  - "Lisa Lyman"
  - "Jingfu Tan"
  - "Applied AI UX"
---

<p>🚧 <strong><em style="color:#c86500">Work in progress</em></strong> <em>(remove when ‘done’)</em></p>

# Knowledge Upload (BYOK)

## Overview
Knowledge upload (BYOK) is a persistent library of user-provided documents, with organization, indexing, search, and a clear retention policy. It appears in troubleshooting and onboard or install flows when an assistant must answer from internal runbooks, customer docs, or product knowledge. Unlike a one-time file attachment, uploaded knowledge stays available across conversations, and the product shows when the assistant uses it.

---
## Purpose and value
- **Proprietary answers:** Corporate knowledge-base Q&A is the leading evaluated use case. Internal assistants query large sets of proprietary information from Confluence and internal docs.
- **Red Hat docs plus customer docs:** Customers keep their own documentation and want the assistant to combine it with Red Hat docs, including cross-references to Confluence and ServiceNow.
- **Knowledge quality is the experience:** An agent's results depend on the quality of its knowledge base, so a large part of the UX is building, curating, governing, and maintaining that base.
- **Latest internal knowledge:** Assistants and MCPs should use the latest internal knowledge along with public documentation.
- **A pipeline people can stand up:** Business users need a way to put their own data into a retrieval pipeline without a custom integration for every source.
- **A library people can see:** Show what is indexed and which scope can use it, so uploaded knowledge is not a hidden side effect. <a href="#assumptions" class="assumption-marker" style="color:#ee0000;font-weight:700;text-decoration:none">*</a>
- **Retention people can understand:** State how long uploaded knowledge is kept, and how to refresh or remove it. <a href="#assumptions" class="assumption-marker" style="color:#ee0000;font-weight:700;text-decoration:none">*</a>
---
## When to use
- **Corporate knowledge-base Q&A:** Use knowledge upload when the job is answering from internal docs, Confluence, or other proprietary sources.
- **Cross-reference Red Hat and internal sources:** Use it when people want the assistant to combine Red Hat documentation with Confluence, ServiceNow, or other customer docs.
- **Secure or disconnected sites:** Use it when people must carry curated documents, such as HTML exports, into a secure site that cannot stay connected to the original system. Savannah River (OKP2) did this by hand.
- **Self-serve knowledge pipelines:** Use it when business users need to stand up a retrieval pipeline with their own data.
- **Knowledge that must stay current:** Use it when the assistant or MCP should refresh internal knowledge along with public docs.
- **Folders, tags, and in-library search:** Use it when the library is large enough that people need folders, tags, and search to find what was uploaded. <a href="#assumptions" class="assumption-marker" style="color:#ee0000;font-weight:700;text-decoration:none">*</a>
- **Visible indexing and retention:** Use it when the product must show what is indexed and accessible, support document refresh, and state how long knowledge is kept. <a href="#assumptions" class="assumption-marker" style="color:#ee0000;font-weight:700;text-decoration:none">*</a>
---
## When not to use
- **Silent use:** Do not answer from uploaded knowledge without indicating that those sources were used. Pair the answer with source attribution. <a href="#assumptions" class="assumption-marker" style="color:#ee0000;font-weight:700;text-decoration:none">*</a>
- **Mixed scopes:** Do not blend personal, team, and organization knowledge without a visible scope. <a href="#assumptions" class="assumption-marker" style="color:#ee0000;font-weight:700;text-decoration:none">*</a>
- **Data loss:** Do not accept uploads the product cannot store reliably or restore. <a href="#assumptions" class="assumption-marker" style="color:#ee0000;font-weight:700;text-decoration:none">*</a>
- **Secrets without a warning:** Do not index credentials, tokens, or other secrets without warning people and giving them a way to leave those files out. <a href="#assumptions" class="assumption-marker" style="color:#ee0000;font-weight:700;text-decoration:none">*</a>
---
## Examples and visualizations
*Screenshots below may not match existing implementations in products.*

#### Developer Hub Lightspeed notebooks
*Here is a unique example that Developer Hub generated for end-user knowledge upload and organization. This is not the only solution, but an example of a solution.*

Developers keep uploaded files in a private notebook and ask questions from those files. The [Notebooks](https://docs.redhat.com/en/documentation/red_hat_developer_hub/2.1/get_started-con_build_a_private_knowledge_base_with_lightspeed_notebooks) tab sits beside Chat and is marked Developer preview. My Notebooks lists each notebook with a document count. Add a document opens a file upload for Markdown, text, PDF, JSON, YAML, and logs. After upload, the notebook lists each file and answers from those documents. This preview does not share notebooks with a team, and files are kept only when storage is persistent. Platform engineers can also register organization documents as a retrieval source without this upload screen, so [Intelligent Assistant](https://docs.redhat.com/en/documentation/red_hat_developer_hub/2.1/integrate-bring_your_own_knowledge__byok__for_intelligent_assistant) searches that knowledge beside Developer Hub product documentation. <a href="#assumptions" class="assumption-marker" style="color:#ee0000;font-weight:700;text-decoration:none">*</a>

My Notebooks lists each notebook and how many documents it holds

Add a document to a notebook with drag and drop or file upload

A notebook lists uploaded files and answers from those documents

#### Curated HTML for a secure site
Savannah River (OKP2) manually curated HTML documents to carry into a secure site. They were shown [Red Hat Offline Knowledge Portal](https://docs.redhat.com/en/documentation/red_hat_offline_knowledge_portal/1/html-single/what_is_the_red_hat_offline_knowledge_portal/index), which packages Red Hat documentation for browse and search without a connection to the original site. Show those exports in a tree view of folders, with search across the uploaded set, a label for index status on each file, and helper text for how long the copies are retained.

#### Self-serve retrieval pipeline
GIC let business users put up a pipeline with their own data. Use file upload for the documents, a progress bar while they index, and a getting-started empty state before the first upload that explains scope and retention.

---
## Recommended components
- **[File upload](https://www.patternfly.org/components/file-upload/simple-file-upload/design-guidelines/):** Use a single file upload when only one file can be uploaded. People drag a file into the drop zone or browse for it. Used here to add or refresh documents in the knowledge library.
- **[Search input](https://www.patternfly.org/components/search-input/design-guidelines/):** Use a search input to filter or locate values in a dataset that match what someone types. Used here to search within uploaded knowledge.
- **[Tree view](https://www.patternfly.org/components/tree-view/design-guidelines/):** A tree view shows parent and child items, such as folders and documents, that expand and collapse. Used here to organize uploaded knowledge with folders.
- **[Data list](https://www.patternfly.org/components/data-list/design-guidelines/):** A data list displays large data sets when the content is not a simple table and rows need a flexible layout. Used here to list indexed documents with status and actions.
- **[Label](https://www.patternfly.org/components/label/design-guidelines/):** Status labels combine color and an icon to communicate status. Used here for index state and for personal, team, or organization scope.
- **[Alert](https://www.patternfly.org/components/alert/design-guidelines/):** Use an alert to give essential information in a prominent way. Used here to warn before secrets are indexed and to confirm that indexing finished.
- **[Progress](https://www.patternfly.org/components/progress/design-guidelines/):** Use a progress bar to show how much effort or time an ongoing process will take. Used here while documents are indexing.
- **[Empty state](https://www.patternfly.org/components/empty-state/design-guidelines/):** A getting-started empty state explains why a feature helps and offers a next step before anyone has used it. Used here before the first upload, including scope and retention.
- **[Tabs](https://www.patternfly.org/components/tabs/design-guidelines/):** Use tabs to organize information into a scannable display. Used here when a product keeps a knowledge or RAG library beside other assistant settings.
- **[Helper text](https://www.patternfly.org/components/helper-text/design-guidelines/):** Helper text gives visible hints for a form element, including why information is requested. Used here to state the retention policy next to upload.
---
## Related standards
---
## Notes for PatternFly
- **No knowledge-library pattern:** PatternFly documents file upload, tree view, search input, and data list separately. It does not document a knowledge-upload pattern that combines indexing status, scope, search, and retention.
- **Multiple file upload is a separate page:** [Multiple file upload](https://www.patternfly.org/components/file-upload/multiple-file-upload/design-guidelines/) covers adding more than one file, including per-file progress. It does not cover an indexed knowledge library, scope, or retention.
- **Upload is not a library:** File upload selects a file and can show its contents. It does not document index status, folder organization of an existing library, or a retention policy.
- **No secrets-indexing guidance:** Alert can carry a warning, but PatternFly does not describe warning people before credentials or other secrets are indexed.
- **Scope is not specified:** Label can show status, but PatternFly does not document a control for personal, team, and organization knowledge scope.
---
## Assumptions and research questions
<a id="assumptions"></a>
#### Assumptions
Assumptions are indicated with <a href="#assumptions" class="assumption-marker" style="color:#ee0000;font-weight:700;text-decoration:none">*</a> throughout the standard.
- **[Purpose and value](#purpose-and-value):** A library people can see, Retention people can understand
- **[When to use](#when-to-use):** Folders, tags, and in-library search, Visible indexing and retention
- **[When not to use](#when-not-to-use):** Silent use, Mixed scopes, Data loss, Secrets without a warning
- **[Example visualizations](#examples-and-visualizations):** Developer Hub Lightspeed notebooks
#### Research questions
- <mark>Research team to add assumptions or further research questions.</mark>
---
## AIA/PIA policy dependency and consultation
- **Consultation:** Potential consultation: Data & AI Governance, Privacy, Security. Potential consultation: No automatic review. Consultation is triggered only if the actual standard/use case introduces the relevant condition—sensitive data, third-party access, privacy implications, elevated security risk, etc.
- **Why it intersects:** Whether consultation is necessary depends on what data can be uploaded, where it goes, how it's processed, and whether customer/sensitive data is involved.
