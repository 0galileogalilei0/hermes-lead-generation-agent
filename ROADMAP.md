# Hermes Lead Generation Agent — Project Roadmap

**Project:** Hermes Lead Generation Agent  
**Framework:** Hermes Agent by Nous Research  
**Deployment:** Hostinger Cloud VPS  
**Model:** External LLM API (reduced-refusal model)  
**Interface:** Telegram Bot  
**Application:** B2B Lead Generation  
**Status:** Planning

---

## 1. Project Objective

Build a self-hosted AI agent capable of automating B2B lead-generation workflows.

The system will use Hermes Agent as its central reasoning and orchestration layer, an external LLM API for model inference, and Telegram as the primary user interface.

The agent should be able to:

- Understand an Ideal Customer Profile (ICP).
- Discover matching businesses.
- Research company websites.
- Identify relevant business decision-makers.
- Enrich business contact information through authorized data providers.
- Qualify and score leads.
- Store and export qualified prospects.

## 2. Proposed Architecture

```text
                  TELEGRAM
                      |
                      v
                HERMES AGENT
                 (VPS HOST)
                      |
             EXTERNAL MODEL API
                      |
               AGENT SKILLS
                      |
        +-------------+-------------+
        |             |             |
      Search       Research      Enrichment
        |             |             |
        +-------------+-------------+
                      |
               LEAD QUALIFICATION
                      |
                      v
                LEAD DATABASE
                      |
                      v
               TELEGRAM REPORTS
```

## 3. Development Phases

### Phase 0 — Research and Planning
- Research Hermes Agent architecture.
- Understand its provider and API integrations.
- Compare available reduced-refusal models.
- Define the B2B lead-generation use case.
- Design the system architecture.

**Deliverable:** Research documentation and architecture diagram.

### Phase 1 — VPS Infrastructure
- Inspect Hostinger VPS specifications.
- Verify operating system.
- Configure SSH security.
- Configure firewall.
- Install required dependencies.
- Install Hermes Agent.
- Verify deployment.

**Deliverable:** Operational Hermes installation.

### Phase 2 — External Model API
- Research model providers.
- Evaluate API compatibility.
- Compare tool-calling capabilities.
- Configure model credentials.
- Test inference and tool calling.
- Measure latency and cost.

**Deliverable:** Working model integration.

### Phase 3 — Telegram Integration
- Create Telegram bot.
- Configure Hermes messaging gateway.
- Restrict bot access.
- Test messaging.
- Test commands and responses.

**Deliverable:** Private Telegram interface.

### Phase 4 — Custom Hermes Skills

Develop five core skills:

1. ICP Builder
2. Business Discovery
3. Website Research
4. Contact Enrichment
5. Lead Qualification

**Deliverable:** Five tested custom skills.

### Phase 5 — External Integrations
- Business discovery APIs.
- Website research tools.
- Contact enrichment providers.
- Database integration.
- Export functionality.

**Deliverable:** Connected lead-generation infrastructure.

### Phase 6 — End-to-End Testing
- Submit an ICP.
- Discover matching businesses.
- Research companies.
- Enrich business contacts.
- Score prospects.
- Export qualified leads.

**Deliverable:** Complete working workflow.

### Phase 7 — Performance and Optimization
- Measure discovery accuracy.
- Measure contact validity.
- Evaluate qualification quality.
- Measure API costs.
- Analyze failures.
- Optimize agent skills.

**Deliverable:** Performance evaluation.

### Phase 8 — Final Documentation
- Consolidate installation instructions.
- Publish architecture.
- Document all experiments.
- Include test results.
- Record limitations.
- Publish final report.

**Deliverable:** Reproducible technical project.

## 4. Success Criteria

The project will be considered successful when:

- Hermes runs reliably on the VPS.
- External model API integration works.
- Telegram communication works securely.
- All five skills perform their intended tasks.
- The agent discovers and researches relevant companies.
- Lead qualification produces evidence-based results.
- The system generates useful, verifiable prospect reports.

## 5. Project Principles

- Document every experiment.
- Preserve actual terminal output.
- Never invent test results.
- Verify all integrations.
- Protect credentials and personal data.
- Prefer reproducible configurations.
- Record failures as well as successes.

## 6. Current Progress

| Phase | Status |
|---|---|
| Research and planning | In progress |
| VPS infrastructure | Not started |
| Model API | Not started |
| Telegram integration | Not started |
| Custom skills | Not started |
| External integrations | Not started |
| Testing | Not started |
| Optimization | Not started |
| Final report | Not started |

---

**Note:** This roadmap describes the intended architecture. Actual implementation decisions and results will be documented as experiments progress.
