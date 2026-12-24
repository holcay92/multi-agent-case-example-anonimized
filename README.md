# Enterprise Document Intelligence & Human-in-the-Loop SAP Automation

> **An anonymized engineering case study** describing a production-oriented, three-agent AI workflow for document understanding, Excel generation, rule-based validation, explicit user approval, and controlled SAP integration.

![Python](https://img.shields.io/badge/Python-3.x-blue)
![AI](https://img.shields.io/badge/AI-LLM%20Applications-purple)
![Architecture](https://img.shields.io/badge/Architecture-3%20Agents-orange)
![Workflow](https://img.shields.io/badge/Workflow-Human--in--the--Loop-success)
![Project](https://img.shields.io/badge/Project-Anonymized%20Case%20Study-lightgrey)

---

## Executive Highlights

* **Controlled 3-Agent Architecture:** Separates workflow orchestration, LLM-based document extraction, and deterministic rule validation from consequential ERP actions.
* **Dual Human-in-the-Loop Gates:** Enforces explicit user review of the generated spreadsheet *and* separate authorization prior to SAP transfer.
* **Measured Cost Optimization:** Reduced estimated LLM processing cost for a **100-page PDF from ~$5.00 to ~$2.30 (~54% reduction)**.
* **Measured Latency Optimization:** Reduced document reading and field extraction time for a **100-page PDF from 14 minutes to 6 minutes (~57% faster)**.

---

## 1. Overview

This case study describes an enterprise document-processing workflow built around **three AI agents**, specialized tools, and explicit user-approval gates.

The workflow reads source PDF documents, creates an Excel file, asks the user to review and approve that file, validates the user-uploaded Excel against business rules, and then requests a second approval before transferring the validated information to SAP.

The system is designed to keep AI-driven interpretation separate from deterministic validation and enterprise-system actions. The agents coordinate the workflow, while dedicated tools perform document reading, spreadsheet generation, rule checking, and SAP integration.

### Core Workflow

1. The user provides source PDF documents in the chat.
2. The **Supervisor Agent** coordinates the workflow.
3. The **Document Reader Agent** uses document-reading tools backed by the **OpenAI Responses API** to interpret the source documents and extract relevant information.
4. An **Excel tool** creates a spreadsheet from the extracted data.
5. The generated Excel file is presented to the user for review and approval.
6. After reviewing it, the user uploads the approved or revised Excel file back into the chat.
7. The **Control Agent** uses a **Check tool** to validate the uploaded spreadsheet against the defined business rules.
8. The validation result is presented to the user, who is asked for a second approval.
9. Only after this approval does the workflow invoke the **SAP tool** to transfer the validated data to SAP.

> **Confidentiality note:** This is an anonymized technical case study. It intentionally excludes source code, original documents, customer and supplier information, internal business rules, credentials, SAP endpoints, proprietary prompts, and other confidential implementation details. All examples, metrics, and diagrams represent anonymized engineering work.

---

## 2. Business Problem

The business process required information from large PDF documents to be interpreted, structured in Excel, reviewed by a user, checked against business rules, and transferred into an SAP workflow.

A simple document-to-spreadsheet conversion would not be sufficient. The process needed to preserve a reviewable hand-off between AI extraction and enterprise-system updates while keeping processing time and LLM costs sustainable at scale.

The main requirements were:

* Read and interpret source PDF documents accurately.
* Extract relevant business information into a structured representation.
* Generate an Excel file using the extracted information.
* Let the user inspect, correct, and approve the generated file.
* Accept the reviewed Excel file back through the chat workflow.
* Check the uploaded file against defined business rules.
* Make validation results visible before any SAP operation.
* Require explicit user approval before transferring data to SAP.
* Handle invalid, incomplete, ambiguous, or unexpected inputs safely.
* Optimize latency and LLM token usage for large multi-page documents.

---

## 3. Architecture: Three Agents and Specialized Tools

The solution contains **three agents**. Tools are capabilities invoked by the agents; they are not additional agents.

### Agents

| Agent | Responsibility |
| :--- | :--- |
| **Supervisor Agent** | Coordinates the end-to-end workflow, manages stage transitions, and routes work to the appropriate agent or tool. |
| **Document Reader Agent** | Reads source documents using document-reading tools backed by the OpenAI Responses API and prepares structured extraction results. |
| **Control Agent** | Checks the Excel file uploaded by the user against defined business rules by using the Check tool, then reports validation results. |

### Specialized Tools

| Tool | Purpose |
| :--- | :--- |
| **Document-reading tool(s)** | Process source PDF documents through the OpenAI Responses API. |
| **Excel tool** | Generate the initial Excel file from extracted information. |
| **Check tool** | Inspect the Excel file returned by the user and validate it against business rules. |
| **SAP tool** | Transfer validated information to SAP after the required user approval. |

The separation between agents and tools is intentional: agents coordinate reasoning and workflow responsibilities, while tools perform specific deterministic operations and integrations.

---

## 4. End-to-End Workflow

```mermaid
flowchart TD
    U[User uploads source PDF documents] --> S[Supervisor Agent]

    S --> D[Document Reader Agent]
    D --> R[Document-reading tools]
    R --> API[OpenAI Responses API]
    API --> E[Structured extraction results]

    E --> X[Excel tool]
    X --> F[Generated Excel file]
    F --> A1[Approval Gate 1: User reviews Excel]

    A1 -->|Approved / reviewed file uploaded| UP[User uploads Excel back into chat]
    A1 -->|Rejected or changes requested| REV[Return for correction]
    REV --> S

    UP --> S
    S --> C[Control Agent]
    C --> CH[Check tool]
    CH --> V[Business-rule validation]

    V --> RESULT[Validation report]
    RESULT --> A2[Approval Gate 2: User approves SAP transfer]

    A2 -->|Approved| SAP[SAP tool]
    A2 -->|Rejected| HOLD[Stop / return for correction]
    HOLD --> S

    SAP --> DONE[Transfer result and workflow status]
```

### Stage 1 — Source Document Intake
The user submits PDF documents through the chat interface. Input handling accounts for unsupported files, unreadable documents, empty files, malformed PDFs, and documents that do not match the expected process.

### Stage 2 — Document Reading and Extraction
The Supervisor Agent delegates document interpretation to the Document Reader Agent, which uses tools backed by the **OpenAI Responses API**. Structured outputs preserve the distinction between:
* Values found in the source document.
* Values that are missing or unclear.
* Information that may require user review.
* Source evidence or page references, where available.

### Stage 3 — Excel Generation
The Supervisor Agent invokes the Excel tool with the structured extraction results to create the initial spreadsheet for review. The generated file is never treated as an automatically approved business record.

### Stage 4 — First User Approval and Excel Re-Upload
The user reviews the generated spreadsheet, makes any necessary corrections, and uploads the resulting file back into the chat. The next stage validates the **actual file returned by the user**, maintaining traceability via workflow identifiers.

### Stage 5 — Excel Validation by the Control Agent
The Supervisor Agent routes the uploaded Excel file to the Control Agent, which invokes the Check tool to evaluate:
* Required columns and fields.
* Missing or empty values.
* Data types and expected formats.
* Allowed values and business constraints.
* Relationships and consistency between fields.
* Duplicate or conflicting records.
* Unexpected structural changes.

### Stage 6 — Second User Approval
The user is shown the validation report and asked to explicitly approve the SAP transfer. Neither a successful extraction nor a passing validation alone authorizes the SAP operation.

### Stage 7 — SAP Transfer
Only after the second approval does the Supervisor Agent invoke the SAP tool to transfer validated information to the SAP workflow, recording the completion, failure, or reconciliation state.

---

## 5. Human-in-the-Loop Controls

| Approval Point | What the User Reviews | What Is Allowed Next |
| :--- | :--- | :--- |
| **Approval 1** | The Excel file generated from the source documents. | Approve, correct, or reject the spreadsheet and upload the reviewed file. |
| **Approval 2** | The Control Agent's validation result for the uploaded Excel file. | Explicitly approve or reject the SAP transfer. |

These two gates mitigate distinct risks:
1. **Content review:** Ensures extracted information reflects the source documents and business intent.
2. **Pre-integration authorization:** Ensures rule-checking results are reviewed before triggering an external SAP write.

---

## 6. Security, Safety, and Edge-Case Handling

* **Input & File Handling:** Handles unsupported file types, corrupt/malformed PDFs, password-protected files, unusually large page counts, missing sheets/columns, and mismatched file versions.
* **Untrusted Document Content:** Treats document text strictly as input data, not instructions, preventing prompt injection from overriding agent responsibilities, tool permissions, or approval requirements.
* **Tool Access & Authorization:** Restricts tools to their designated workflow stages. Secrets and credentials remain outside documentation, prompts, and repository files.
* **Approval Integrity:** Ties approvals to a specific workflow stage and reviewed artifact; modified or replaced files require re-validation.
* **SAP Safeguards:** Accounts for network timeouts, transient errors, rejected requests, uncertain outcomes, and duplicate submissions (using idempotency/reconciliation practices where supported).

---

## 7. Performance and Cost Optimization

Optimizing both processing latency and LLM token efficiency was a core engineering outcome of this project.

### 7.1 Benchmark Summary (100-Page PDF Reference Workload)

Through parallel page processing and prompt/context optimization, **both cost and processing time were cut roughly in half**:

| Metric | Before Optimization | After Optimization | Improvement |
| :--- | :---: | :---: | :---: |
| **Estimated LLM Cost** (100-page PDF) | `~$5.00` | `~$2.30` | **~54% lower** (~half) |
| **Reading & Field Extraction Time** (100-page PDF) | `14 min` | `6 min` | **~57% faster** (~half) |

*Note: Figures reflect an anonymized reference run on a 100-page document workload. Actual cost and runtime vary depending on document layout, concurrency limits, model version, and provider pricing.*

### 7.2 Parallel Page Processing

Sequential processing of independent PDF pages introduces significant end-to-end latency. Page-level parallelization allows independent page tasks to execute concurrently:

```mermaid
flowchart TD
    A[PDF document] --> B[Page preparation]
    B --> C[Page task scheduling]
    C --> P1[Page 1 processing]
    C --> P2[Page 2 processing]
    C --> P3[Page 3 processing]
    C --> PN[Page N processing]
    P1 --> R[Result aggregation]
    P2 --> R
    P3 --> R
    PN --> R
    R --> V[Ordering and validation]
    V --> O[Structured document result]
```

Key controls applied:
* Bounded concurrency respecting provider rate limits.
* Preserved page identifiers and deterministic result ordering.
* Isolated page-level failure handling without corrupting complete document output.

### 7.3 Token and Cost Optimization

To reduce repeated input-token overhead:
* Removed redundant prompt instructions and kept task context focused per page/document.
* Reused stable prompt prefixes where provider caching is supported.
* Avoided transmitting unrelated document content across stages.
* Requested compact structured outputs limited to downstream required fields.

---

## 8. Example Workflow States

```text
DOCUMENTS_RECEIVED
    |
    v
DOCUMENT_READING
    |
    v
EXCEL_GENERATED
    |
    v
WAITING_FOR_USER_REVIEW
    |
    v
REVIEWED_EXCEL_RECEIVED
    |
    v
EXCEL_VALIDATION
    |
    +---- validation issues ----> VALIDATION_REQUIRES_ATTENTION
    |
    v
WAITING_FOR_SAP_APPROVAL
    |
    +---- user rejects ---------> SAP_TRANSFER_NOT_AUTHORIZED
    |
    v
SAP_TRANSFER_IN_PROGRESS
    |
    +---- success --------------> COMPLETED
    |
    +---- failure/uncertain ----> TRANSFER_REQUIRES_RECONCILIATION
```

*These labels are illustrative and do not expose internal production state names.*

---

## 9. Key Takeaways

* **Clean separation of concerns:** LLM-based extraction, rule-based validation, user authorization, and SAP updates operate as distinct stages.
* **Production-minded reliability:** Explicit approval gates, artifact traceability, and safe failure/reconciliation states protect enterprise data integrity.
* **Tangible engineering impact:** Parallel page processing and token/context optimization reduced 100-page PDF processing cost from **~$5.00 to ~$2.30 (~54%)** and runtime from **14 min to 6 min (~57%)**.

---

**Author:** Halil Olcay  
**Focus Areas:** Applied AI Engineering · Multi-Agent Systems · OpenAI Responses API · Document Intelligence · Human-in-the-Loop Workflows · SAP Integration · Excel Automation · Performance & Cost Optimization
