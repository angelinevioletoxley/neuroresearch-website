# NeuroResearch Intelligence
## Technical Architecture Document

**Version:** 1.0  
**Date:** December 12, 2026  
**Project:** Atlassian Codegeist 2026  
**Architecture Status:** Proposed — Pending Developer Validation  
**Product Owner:** Product Manager & Research Lead  
**Repository:** https://github.com/angelinevioletoxley/neuroresearch-intelligence

---

# 1. Architecture Overview

## 1.1 Purpose

This document defines the proposed technical architecture for NeuroResearch Intelligence, an AI-powered research intelligence and collaboration application for neuroscience and cancer research teams.

It is intended to guide implementation by the Atlassian Forge Developer, Rovo / AI Engineer, and Frontend Developer.

The architecture must support:

- Scientific literature discovery through PubMed.
- Research knowledge retrieval from Confluence.
- AI-assisted scientific summaries and cross-paper comparisons.
- Evidence traceability and researcher verification.
- Research task proposals and approved Jira task creation.
- Secure access to research information.

## 1.2 Product Architecture Principles

1. **Evidence first:** AI-generated research outputs must be grounded in retrieved sources.
2. **Traceability:** Every scientific claim should link to its supporting source whenever available.
3. **Human approval:** Researchers retain control over decisions and Jira task creation.
4. **Permission awareness:** The application must respect Atlassian user and workspace permissions.
5. **Modular implementation:** PubMed, Confluence, Rovo, Jira, and frontend components should be independently testable.
6. **MVP first:** Prioritize a reliable end-to-end research workflow over advanced features.

---

# 2. Proposed Technology Stack

| Layer | Proposed Technology | Purpose |
|---|---|---|
| Platform | Atlassian Forge | Application hosting and integration |
| Frontend | React + TypeScript | User interface |
| UI integration | Forge Custom UI + Forge Bridge | Frontend-to-Forge communication |
| Backend | Forge Functions | Business logic and API orchestration |
| AI | Atlassian Rovo | AI-assisted research workflows |
| External literature | PubMed / NCBI E-utilities | Scientific literature retrieval |
| Internal knowledge | Confluence REST API | Authorized research knowledge retrieval |
| Task management | Jira REST API | Approved research task creation |
| App storage | Forge Storage | Application-specific metadata and state |
| Testing | Jest / React Testing Library / Forge CLI | Unit, component, and platform testing |

**Technology selection note:** The Forge Developer must confirm package versions, supported modules, API compatibility, and deployment requirements before implementation.

---

# 3. High-Level System Architecture

```text
                    RESEARCHER
                         |
                         v
             NEURORESEARCH FRONTEND
                  React + TypeScript
                         |
                    Forge Bridge
                         |
                         v
                FORGE BACKEND LAYER
                  Forge Functions
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
      PUBMED         CONFLUENCE       ROVO AI
    E-Utilities      REST API       Agent/Actions
          |              |              |
          +--------------+--------------+
                         |
                         v
                EVIDENCE PROCESSING
              Source validation and IDs
              Metadata normalization
              Claim-to-source mapping
                         |
                         v
                 RESEARCH OUTPUT
               Summary and comparison
                 Evidence references
                         |
                         v
               RESEARCHER VERIFICATION
                  Edit / Approve /
                       Reject
                         |
                         v
                  JIRA INTEGRATION
               Create approved tasks
```

This diagram describes the intended workflow. It does not assume that Rovo automatically has access to PubMed or Confluence data. The application must explicitly retrieve and provide the relevant evidence to the AI workflow through a validated integration.

---

# 4. Application Components

## 4.1 Frontend Layer

**Owner:** Frontend Developer

Proposed framework: React + TypeScript using Forge Custom UI.

### Main interface components

**A. Research Dashboard**
- Research question input.
- Recent research queries.
- Research domain selection.
- Research results overview.

**B. Research Assistant**
- Submit a scientific research question.
- Display research progress.
- Display AI-generated research summaries.

**C. Evidence Results**
- Display PubMed article metadata.
- Display available abstracts.
- Display Confluence source references.
- Display PMID, DOI, title, author, publication year, and source links when available.

**D. Paper Comparison**
- Compare findings from multiple papers.
- Display similarities and differences.
- Distinguish research methods and study limitations.
- Identify conflicting findings.

**E. Task Approval**
- Display AI-proposed research tasks.
- Allow editing, approval, and rejection.
- Create a Jira issue only after explicit approval.

### Frontend requirements

- Responsive interface.
- Loading, empty, and error states.
- Clear distinction between retrieved evidence and AI interpretation.
- Clickable source references.
- No automatic Jira task creation from an unapproved AI suggestion.

---

## 4.2 Forge Backend Layer

**Owner:** Senior Atlassian Forge Developer

Forge Functions will coordinate application logic and external integrations.

Proposed backend modules:

```text
src/backend/
├── research/
│   ├── research.service.ts
│   ├── research.controller.ts
│   └── research.types.ts
│
├── pubmed/
│   ├── pubmed.client.ts
│   ├── pubmed.service.ts
│   └── pubmed.types.ts
│
├── confluence/
│   ├── confluence.client.ts
│   └── confluence.service.ts
│
├── rovo/
│   ├── rovo.service.ts
│   └── rovo.types.ts
│
├── jira/
│   ├── jira.client.ts
│   └── jira.service.ts
│
├── evidence/
│   ├── evidence.normalizer.ts
│   ├── evidence.validator.ts
│   └── evidence.types.ts
│
└── index.ts
```

### Backend responsibilities

1. Validate research requests.
2. Retrieve literature and internal knowledge.
3. Normalize source metadata.
4. Prepare evidence context for AI processing.
5. Validate AI output structure.
6. Return research results to the frontend.
7. Process researcher-approved Jira actions.
8. Handle errors, rate limits, and logging.

The frontend must not directly hold external API credentials or privileged integration secrets.

---

# 5. External Literature Integration — PubMed

**Owner:** Forge Developer + Rovo / AI Engineer

Source: National Center for Biotechnology Information (NCBI), PubMed.

Proposed integration: NCBI E-utilities.

### 5.1 Retrieval workflow

1. Receive a research question.
2. Convert the question into a searchable PubMed query.
3. Use ESearch to retrieve matching PubMed IDs.
4. Use ESummary to retrieve article metadata.
5. Use EFetch when abstracts or additional available record details are required.
6. Normalize the retrieved records.
7. Pass validated evidence into the research processing workflow.

### 5.2 Proposed endpoints

- ESearch: `https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi`
- ESummary: `https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esummary.fcgi`
- EFetch: `https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi`

### 5.3 Evidence metadata

Each retrieved article should preserve:

- PMID.
- DOI, when available.
- Article title.
- Authors, when available.
- Journal.
- Publication date or year.
- Abstract, when available.
- PubMed URL.
- Retrieval timestamp.
- Source type and retrieval status.

### 5.4 Important limitations

- PubMed metadata does not guarantee access to full-text articles.
- Abstract-only evidence must be clearly identified as abstract-only.
- Missing DOI or metadata must not be fabricated.
- Search results should be ranked and limited to relevant records.
- Implement request throttling, error handling, and caching where appropriate.
- Use NCBI's current API policies and rate limits.

---

# 6. Confluence Integration

**Owner:** Senior Atlassian Forge Developer

Purpose: Retrieve authorized internal research documentation and knowledge.

### Proposed workflow

1. Researcher submits a question.
2. Backend retrieves relevant Confluence content.
3. Confluence returns only content available under the integration's effective permissions.
4. Backend extracts relevant text and page metadata.
5. Evidence references are attached to the research context.
6. The results are passed into the AI workflow.

### Source metadata

- Page ID.
- Page title.
- Space key or identifier, when available.
- Page URL.
- Relevant content excerpt.
- Retrieval timestamp.
- Permission or retrieval status where appropriate.

### Permission requirements

The developer must decide when to use user-context versus app-context API access.

Preferred principle: use user-context access when the research result should reflect the individual researcher's Confluence permissions.

App-context access must not be used to expose information that the current researcher is not authorized to see.

The implementation must be tested with users who have different access levels.

---

# 7. Rovo AI Integration

**Owner:** Rovo / AI Engineer + Forge Developer

Purpose: Generate structured research assistance grounded in retrieved evidence.

### Proposed implementation

Use Forge Rovo modules and actions where technically appropriate.

Potential modules:

- `rovo:agent` — define the NeuroResearch research assistant.
- `action` — expose executable backend operations to the Agent.
- `rovo:skill` — optional reusable research workflows, subject to current platform availability.
- `rovo:mcp` — optional future integration if exposing application actions through MCP is valuable and technically feasible.

### Agent responsibilities

The NeuroResearch Agent should:

1. Understand the research question.
2. Work with retrieved PubMed and authorized Confluence evidence.
3. Summarize relevant findings.
4. Compare research findings.
5. Identify limitations and conflicting evidence.
6. Propose possible research follow-up actions.
7. Clearly communicate uncertainty and missing evidence.

### Required AI output structure

```json
{
  "research_question": "Research question",
  "summary": "Evidence-grounded summary",
  "key_findings": [
    {
      "claim": "Scientific finding",
      "supporting_sources": ["PMID or Confluence page ID"],
      "evidence_notes": "Supporting context"
    }
  ],
  "comparison": [
    {
      "topic": "Comparison topic",
      "similarities": [],
      "differences": [],
      "limitations": []
    }
  ],
  "evidence_limitations": [],
  "proposed_actions": [
    {
      "title": "Suggested research task",
      "description": "Task description",
      "reason": "Why this task is proposed"
    }
  ]
}
```

This is a proposed application-level output contract, not a claim that Rovo natively returns this exact JSON structure. The engineering team must implement and validate the structured response handling.

### Scientific integrity rules

The Agent must:

- Never invent citations, PMIDs, DOI numbers, authors, or findings.
- Distinguish retrieved facts from AI-generated interpretations.
- Avoid claiming causation when a source only reports correlation.
- Identify limitations of abstract-only evidence.
- Report conflicting findings rather than hiding them.
- Avoid medical diagnosis and treatment recommendations.
- State when available evidence is insufficient.

### Technical validation

The AI Engineer must demonstrate how retrieved external evidence is securely provided to the Rovo workflow and how source identifiers are preserved in the final answer.

Do not assume that a Rovo Agent automatically accesses external PubMed search results or every Confluence space.

---

# 8. Jira Integration — Human Approval Workflow

**Owner:** Senior Atlassian Forge Developer

Purpose: Convert researcher-approved recommendations into Jira tasks.

### Workflow

```text
AI proposes research action
           |
           v
Researcher reviews proposal
           |
      +----+----+
      |         |
      v         v
    Reject    Approve/Edit
      |         |
      v         v
  No Jira     Validate fields
  issue           |
                  v
             Create Jira issue
                  |
                  v
             Return issue key
                  |
                  v
             Show Jira link
```

### Jira task fields

- Summary.
- Description.
- Issue type.
- Priority, when supported.
- Project key.
- Evidence references.
- Research rationale.

### Critical rule

No Jira issue may be created merely because the AI proposed it.

A researcher must explicitly approve the proposal. The backend must validate the approval before calling the Jira API.

Prevent duplicate submissions using an idempotency mechanism or equivalent duplicate-creation protection.

---

# 9. Data Models

The following are proposed application-level data contracts.

## 9.1 Research Query

```typescript
interface ResearchQuery {
  id: string;
  question: string;
  domain: "neuroscience" | "cancer" | "both";
  createdAt: string;
  status: "pending" | "processing" | "completed" | "failed";
}
```

## 9.2 Evidence Source

```typescript
interface EvidenceSource {
  id: string;
  sourceType: "pubmed" | "confluence";
  title: string;
  url: string;
  pmid?: string;
  doi?: string;
  pageId?: string;
  abstract?: string;
  publicationYear?: number;
  retrievedAt: string;
}
```

## 9.3 Research Result

```typescript
interface ResearchResult {
  queryId: string;
  summary: string;
  keyFindings: Array<{
    claim: string;
    supportingSourceIds: string[];
    evidenceNotes?: string;
  }>;
  limitations: string[];
  generatedAt: string;
}
```

## 9.4 Proposed Research Action

```typescript
interface ProposedAction {
  id: string;
  queryId: string;
  title: string;
  description: string;
  rationale: string;
  status: "pending" | "approved" | "rejected" | "created";
  jiraIssueKey?: string;
  approvedBy?: string;
  approvedAt?: string;
}
```

All identifiers and relationships must be validated by the backend. User identity and approval records must come from trusted platform context, not values supplied by the frontend alone.

---

# 10. Storage and Data Management

Proposed initial storage:

- Forge Storage for application-specific metadata and state.
- Atlassian product storage for research documentation and Jira work items.
- PubMed remains the external literature source.

Potential stored records:

- Research query metadata.
- Evidence identifiers and source URLs.
- Research result metadata.
- User-approved action status.
- Jira issue references.
- Creation and update timestamps.

### Data minimization

Do not store complete article full text unless access rights, licensing, and technical requirements have been verified.

Avoid storing unnecessary personal or sensitive research data.

Define retention and deletion behavior before production release.

The Forge Developer must validate storage limits, query patterns, and whether the proposed storage approach is suitable for the MVP.

---

# 11. Security and Permissions

Security is a core implementation requirement.

### Forge permissions

The developer must define the minimum required scopes in `manifest.yml`.

Potential permission areas include:

- Confluence read access.
- Jira read and write access.
- Forge platform storage.
- External network access for NCBI E-utilities.

Exact scopes must be selected based on the REST operations actually used.

### External egress

The Forge app must declare the permitted external domain for PubMed / NCBI requests using the current Forge external egress configuration.

### Security requirements

1. Never expose API credentials in frontend code.
2. Use least-privilege permissions.
3. Validate all frontend inputs on the backend.
4. Respect user permissions when retrieving Atlassian content.
5. Do not log confidential research content unnecessarily.
6. Protect researcher approval operations against unauthorized requests.
7. Handle API errors without leaking sensitive data.
8. Validate external API responses before passing them to AI.
9. Treat retrieved documents as untrusted content, not executable instructions.
10. Test access boundaries before the competition demo.

---

# 12. Error Handling and Reliability

The application must handle:

| Scenario | Expected behavior |
|---|---|
| PubMed unavailable | Display retrieval error and allow retry |
| No literature found | Explain that no matching records were retrieved |
| Confluence access denied | Display permission-related status |
| Rovo response unavailable | Display AI processing error |
| Missing citation | Flag the unsupported claim |
| Jira creation fails | Preserve the approved proposal and show retry status |
| Duplicate Jira request | Prevent duplicate issue creation |
| Invalid research question | Ask the researcher to revise the query |

No error should silently produce fabricated research evidence.

---

# 13. Proposed Repository Structure

```text
neuroresearch-intelligence/
│
├── manifest.yml
├── package.json
├── README.md
│
├── docs/
│   ├── PRD-v1.2.md
│   ├── architecture.md
│   ├── setup.md
│   └── testing.md
│
├── src/
│   ├── frontend/
│   │   ├── components/
│   │   │   ├── Dashboard/
│   │   │   ├── ResearchAssistant/
│   │   │   ├── EvidenceResults/
│   │   │   ├── PaperComparison/
│   │   │   └── TaskApproval/
│   │   ├── services/
│   │   └── App.tsx
│   │
│   ├── backend/
│   │   ├── pubmed/
│   │   ├── confluence/
│   │   ├── rovo/
│   │   ├── jira/
│   │   ├── evidence/
│   │   ├── research/
│   │   └── index.ts
│   │
│   └── shared/
│       └── types.ts
│
└── tests/
    ├── unit/
    ├── integration/
    └── fixtures/
```

This is a proposed structure. Developers may adjust it to match Forge CLI templates and the actual implementation without changing agreed product behavior.

---

# 14. MVP Development Sequence

## Phase 1 — Technical Foundation

- Create Forge app.
- Configure Custom UI.
- Configure backend functions.
- Establish local development and deployment workflow.
- Validate permissions and environment.

## Phase 2 — PubMed Integration

- Implement ESearch.
- Implement ESummary / EFetch as needed.
- Normalize metadata.
- Display evidence references.

## Phase 3 — Confluence Integration

- Configure required scopes.
- Retrieve authorized research content.
- Normalize Confluence references.
- Test user permission boundaries.

## Phase 4 — Rovo AI

- Define research assistant behavior.
- Implement the evidence handoff.
- Generate structured summaries.
- Validate source references.
- Implement comparison output.

## Phase 5 — Researcher Review

- Display findings and evidence.
- Enable review and editing.
- Enable approval and rejection.

## Phase 6 — Jira Integration

- Implement approved task creation.
- Validate required fields.
- Prevent duplicate creation.
- Display Jira issue references.

## Phase 7 — Testing and Submission

- End-to-end testing.
- Permission testing.
- AI evidence validation.
- UI refinement.
- Forge deployment.
- Installation and judge testing.
- Demo video preparation.

---

# 15. Testing Strategy

### Unit tests

- PubMed query construction.
- Evidence normalization.
- Metadata validation.
- AI output validation.
- Jira payload validation.
- Approval state transitions.

### Integration tests

- PubMed retrieval.
- Confluence permission-aware retrieval.
- Rovo action execution.
- Jira issue creation.

### End-to-end acceptance test

A researcher submits:

"What are the current research findings on neuroinflammation and neuronal damage?"

The application must:

1. Retrieve relevant PubMed records.
2. Retrieve authorized Confluence material, if available.
3. Display the retrieved sources.
4. Generate a structured summary.
5. Link claims to evidence.
6. Identify evidence limitations.
7. Propose a follow-up research task.
8. Wait for researcher approval.
9. Create a Jira task only after approval.
10. Display the resulting Jira issue key and link.

---

# 16. Technical Risks and Required Validation

The following questions must be answered before the architecture is considered implementation-ready.

| Risk / Question | Responsible Role |
|---|---|
| Can the proposed Forge modules support the intended app experience? | Forge Developer |
| What is the correct secure handoff from Forge evidence retrieval to Rovo? | Rovo / AI Engineer |
| Can Confluence retrieval reliably respect the researcher's permissions? | Forge Developer |
| Are NCBI requests compatible with Forge egress and runtime constraints? | Forge Developer |
| Can AI outputs preserve source-level evidence references? | Rovo / AI Engineer |
| Can the frontend display complex evidence and comparisons clearly? | Frontend Developer |
| Can approved Jira creation be protected from duplicate or unauthorized requests? | Forge Developer |

No technical assumption in this table should be treated as validated until tested and documented.

---

# 17. Definition of Done

The MVP is ready for submission only when:

- [ ] Forge application can be installed in a test Atlassian environment.
- [ ] Researcher can submit a research question.
- [ ] PubMed literature retrieval works.
- [ ] Retrieved sources are visible and inspectable.
- [ ] Confluence retrieval works with verified access controls, if included in the final scope.
- [ ] Rovo generates a structured evidence-grounded response.
- [ ] The application identifies limitations and unsupported claims.
- [ ] Researcher can approve, edit, or reject proposed actions.
- [ ] Jira task creation works only after approval.
- [ ] Error handling and duplicate protection are tested.
- [ ] Installation instructions are complete.
- [ ] Demo video accurately represents the working application.

---

# 18. Official Technical References

Developers should consult the current Atlassian and NCBI documentation before implementation.

- Forge documentation: https://developer.atlassian.com/platform/forge/
- Forge Custom UI: https://developer.atlassian.com/platform/forge/custom-ui/
- Forge manifest reference: https://developer.atlassian.com/platform/forge/manifest-reference/
- Forge permissions: https://developer.atlassian.com/platform/forge/manifest-reference/permissions/
- Rovo Agent module: https://developer.atlassian.com/platform/forge/manifest-reference/modules/rovo-agent/
- Rovo modules: https://developer.atlassian.com/platform/forge/manifest-reference/modules/rovo-index/
- Forge Action module: https://developer.atlassian.com/platform/forge/manifest-reference/modules/rovo-action/
- Jira REST API: https://developer.atlassian.com/cloud/jira/platform/rest/v3/
- Confluence REST API: https://developer.atlassian.com/cloud/confluence/rest/v2/
- NCBI E-utilities: https://www.ncbi.nlm.nih.gov/books/NBK25501/

---

# 19. Final Architecture Decision

The proposed MVP architecture is:

**React + TypeScript (Forge Custom UI) → Forge Functions → PubMed / Confluence → Evidence Processing → Rovo AI → Researcher Approval → Jira.**

The product's defining feature is not simply AI-generated research summaries. It is the integration of scientific evidence, transparent source traceability, human verification, and actionable research collaboration within Atlassian.

**Document status:** Proposed Technical Architecture — awaiting review and validation by the development team.
