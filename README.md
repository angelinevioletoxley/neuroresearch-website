# NeuroResearch Intelligence

**AI-Powered Research Intelligence & Collaboration Platform**

NeuroResearch Intelligence is an AI-powered research collaboration platform designed to help neuroscience and cancer researchers discover scientific literature, understand research findings, compare evidence, and organize research follow-up activities.

Built around the Atlassian ecosystem, the project aims to connect scientific literature discovery, AI-assisted analysis, internal research knowledge, and collaborative task management in one workflow.

> AI helps researchers work with evidence. Researchers remain responsible for scientific decisions.

---

## The Problem

Scientific research workflows are often fragmented across literature databases, internal documentation, and project management tools.

Researchers frequently spend significant time:

- Finding relevant scientific publications.
- Understanding complex research findings.
- Comparing results across multiple studies.
- Connecting external literature with internal research knowledge.
- Turning research insights into organized follow-up activities.

NeuroResearch Intelligence aims to make this workflow more connected, transparent, and actionable.

## Our Solution

The platform is designed around an integrated research workflow:

1. Submit a scientific research question.
2. Retrieve relevant scientific literature from PubMed.
3. Search authorized internal research documentation in Confluence.
4. Generate structured AI-assisted research summaries.
5. Compare findings across scientific publications.
6. Review evidence and source references.
7. Approve, edit, or reject proposed research actions.
8. Create approved follow-up tasks in Jira.

Researchers remain in control of the final decisions.

## Key Features

### 1. Scientific Literature Discovery
Retrieve relevant scientific publications from PubMed using NCBI E-utilities.

### 2. Internal Research Knowledge
Connect authorized research documentation stored in Atlassian Confluence.

### 3. AI-Assisted Research Analysis
Use Atlassian Rovo to assist with structured research summaries and evidence organization.

### 4. Cross-Paper Comparison
Help researchers examine similarities, differences, findings, and limitations across multiple publications.

### 5. Research-to-Action Workflow
Convert researcher-approved follow-up activities into trackable Jira tasks.

### 6. Evidence Transparency
Keep scientific source references visible and distinguish retrieved evidence from AI-generated interpretation.

---

## Research Focus

The initial product direction focuses on:

**Neuroscience**
- Neuroinflammation
- Neuronal damage
- Neurodegenerative processes
- Neural mechanisms

**Cancer Research**
- Glioblastoma
- Tumor microenvironment
- Cancer-related neural interactions
- Experimental research questions

These domains serve as initial use cases for demonstrating the platform.

---

## Technology Stack

| Component | Technology |
|---|---|
| Application Platform | Atlassian Forge |
| Frontend | React + TypeScript |
| AI Assistance | Atlassian Rovo |
| Internal Knowledge | Confluence |
| Task Management | Jira |
| Scientific Literature | PubMed / NCBI E-utilities |
| Source Control | GitHub |

---

## Architecture Overview

The proposed application workflow:

```text
Researcher
    |
    v
Research Question
    |
    v
Atlassian Forge Application
    |
    +--------------------+
    |                    |
    v                    v
  PubMed             Confluence
    |                    |
    +---------+----------+
              |
              v
       Evidence Processing
              |
              v
        Atlassian Rovo
              |
              v
     Structured Research
          Analysis
              |
              v
     Researcher Verification
              |
              v
      Approval / Edit / Reject
              |
              v
            Jira
       Research Tasks
```

This is the proposed architecture. Integration feasibility and implementation details are subject to developer validation.

---

## Scientific Integrity

Scientific reliability is a core design principle.

The application is intended to:

- Preserve traceable scientific references.
- Avoid fabricated citations and publication metadata.
- Communicate missing information and evidence limitations.
- Distinguish scientific findings from AI interpretation.
- Avoid treating correlation as proof of causation.
- Require researcher approval before creating Jira tasks.

NeuroResearch Intelligence is a research-support tool. It does not replace scientific peer review, experimental validation, or expert judgment, and it is not intended for medical diagnosis or treatment recommendations.

---

## Project Status

**Current stage: Product specification and team formation.**

Completed:
- Product concept and direction.
- Product Requirements Document (PRD) v1.2.
- Initial GitHub repository.
- Initial product architecture proposal.

In progress:
- International developer recruitment.
- Technical feasibility validation.
- Atlassian Forge and Rovo integration planning.

Planned:
- Forge application foundation.
- PubMed integration.
- Confluence integration.
- AI-assisted research analysis.
- Jira task creation.
- End-to-end testing and demonstration.

Features described in this repository represent the intended product scope and should not be considered implemented until verified in the working application.

---

## Repository Structure

```text
neuroresearch-intelligence/
│
├── README.md
├── manifest.yml
├── package.json
│
├── docs/
│   ├── PRD-v1.2.md
│   ├── architecture.md
│   └── setup.md
│
├── src/
│   ├── frontend/
│   ├── backend/
│   └── shared/
│
└── tests/
```

The structure is a proposal and may evolve during implementation.

---

## Competition

**Atlassian Codegeist 2026**

This project is being developed for Atlassian Codegeist 2026, with a focus on applying Atlassian technologies to improve specialized research workflows.

---

## Documentation

- [Product Requirements Document — PRD v1.2](docs/PRD-v1.2.md)

Additional architecture and setup documentation will be added as development progresses.

---

## Team

NeuroResearch Intelligence is being developed as an international collaborative project.

The intended team roles are:

- Product Manager & Research Lead
- Senior Atlassian Forge Developer
- Rovo / AI Engineer
- Frontend Developer

---

## License

No open-source license has been assigned yet. Project licensing and intellectual property arrangements will be determined by the project team.

---

**NeuroResearch Intelligence**  
*Connecting scientific evidence with collaborative research action.*
