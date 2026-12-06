# Rumford Organic Data Center

Project delivery system for evaluating a grant-funded biological-computing
pilot in Rumford, Maine. It organizes feasibility, design, funding, safety,
procurement, commissioning, operations, and closeout into gated work with
traceable requirements and evidence.

## Status at a glance

**Concept-stage / feasibility not established.** No site, funding award,
nonprofit status, academic partnership, vendor contract, permit, or operating
revenue is represented here as secured. Statements attributed to the supplied
documents are not independent verification. The project should not be
presented as approved or financially viable until the open gates in
[`docs/implementation/stage-gates.md`](docs/implementation/stage-gates.md)
have been passed.

## Start here

1. [Executive summary](docs/00-executive-summary.md)
2. [Project charter](docs/project-charter.md)
3. [Source register and claim status](docs/source-register.md)
4. [Assumptions and questions to resolve](docs/assumptions-and-open-questions.md)
5. [24-month roadmap](docs/implementation/roadmap.md)
6. [Risk register](docs/implementation/risk-register.csv)
7. [Project management plan](docs/management/project-management-plan.md)
8. [Work breakdown structure](docs/management/work-breakdown-structure.csv)
9. [Requirements traceability](docs/requirements/traceability.csv)
10. [Commissioning plan](docs/commissioning/commissioning-plan.md)

## Dossier map

| Area | Contents |
|---|---|
| Project controls | [Charter](docs/project-charter.md), [stage gates](docs/implementation/stage-gates.md), [decision log](docs/governance/decision-log.md) |
| Technical concept | [System architecture](docs/technical/system-architecture.md), [facility program](docs/technical/facility-program.md), [power and utilities](docs/technical/power-and-utilities.md), [Industry 5.0 power system](docs/technical/industry-5.0-power-system.md) |
| Research and service | [Service concept](docs/research/compute-service.md), [validation plan](docs/implementation/validation-plan.md) |
| Safety and compliance | [Regulatory pathway](docs/safety/regulatory-pathway.md), [biosafety governance](docs/safety/biosafety-governance.md), [waste and environmental controls](docs/safety/waste-and-environmental-controls.md) |
| Funding and economics | [Funding strategy](docs/funding/funding-strategy.md), [planning budget](docs/funding/planning-budget.md), [funding pipeline](docs/funding/funding-pipeline.csv) |
| People and community | [Rumford stewardship and renewal framework](docs/community/rumford-stewardship-and-renewal.md), [staffing plan](docs/workforce/staffing-plan.md), [local workforce transition program](docs/workforce/local-workforce-transition-program.md), [partnership pipeline](docs/workforce/partnership-pipeline.md), [community engagement](docs/community/engagement-plan.md), [public FAQ](docs/community/public-faq.md) |
| Delivery and operations | [Roadmap](docs/implementation/roadmap.md), [site due diligence](docs/implementation/site-due-diligence.md), [operating model](docs/operations/operating-model.md), [continuity plan](docs/operations/continuity-plan.md) |
| Project controls | [Management plan](docs/management/project-management-plan.md), [work breakdown structure](docs/management/work-breakdown-structure.csv), [RACI](docs/management/responsibility-matrix.csv), [deliverables register](docs/management/deliverables-register.csv), [change control](docs/management/change-control.md) |
| Requirements and quality | [Requirements traceability](docs/requirements/traceability.csv), [verification strategy](docs/requirements/verification-strategy.md), [quality plan](docs/quality/quality-management-plan.md), [document control](docs/quality/document-control.md) |
| Procurement and finance | [Procurement strategy](docs/procurement/procurement-strategy.md), [vendor evaluation](docs/procurement/vendor-evaluation.md), [financial controls](docs/finance/financial-controls.md), [scenario model](docs/finance/scenario-model.md) |
| Data and security | [Data governance](docs/security/data-governance.md), [security plan](docs/security/security-plan.md), [access matrix](docs/security/access-control-matrix.csv), [incident response](docs/security/incident-response.md) |
| Design and commissioning | [Basis of design](docs/technical/basis-of-design.md), [site scoring](docs/technical/site-selection-scorecard.csv), [commissioning plan](docs/commissioning/commissioning-plan.md), [test register](docs/commissioning/test-register.csv) |
| People and public accountability | [Training matrix](docs/workforce/training-matrix.csv), [stakeholder register](docs/community/stakeholder-register.csv), [communications calendar](docs/community/communications-calendar.csv), [benefits evaluation](docs/management/benefits-measurement.md) |

## How to use this repository

- Treat dollar figures, performance values, schedules, and agency names as
  planning inputs until confirmed against current program guidance, vendor
  quotations, engineering, and professional advice.
- Keep evidence and decisions current in the
  [source register](docs/source-register.md) and
  [decision log](docs/governance/decision-log.md).
- Do not imply Town endorsement, grant eligibility, biosafety approval, or
  guaranteed savings or revenue without written evidence.
- The source PDFs and initial concept note remain at the repository root and
  are preserved as supplied.

## Repository structure

```text
docs/
  community/       public communications and engagement
  commissioning/   verification, readiness, and handover
  finance/         financial controls and scenario modelling
  funding/         grant strategy, planning budget, pipeline
  governance/      decisions and project controls
  implementation/  schedule, gates, risks, evidence plan, site review
  management/      WBS, accountability, reporting, change, benefits
  operations/      operating and continuity concepts
  procurement/     sourcing, evaluation, and contract controls
  quality/         document control and quality assurance
  requirements/    traceability and verification
  research/        proposed research service
  safety/          biosafety, regulatory, waste/environment
  security/         data governance and security controls
  technical/       facility, architecture, utilities
  workforce/       staffing and potential partners
  environment/     climate and resource management
```

The WBS and linked registers are planning instruments. Owners, dates, status,
and approvals remain unassigned until authorized project governance is
established.

## Source documents

See [Source register](docs/source-register.md) for a document inventory,
provenance notes, and how source statements are handled.
