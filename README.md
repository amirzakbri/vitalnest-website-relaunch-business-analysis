# VitalNest Wellness Website Relaunch — Business Analysis

An end-to-end business analysis case study for a simulated wellness e-commerce website relaunch. The project converts a narrative brief into an auditable stakeholder, requirements, communications, and risk-management framework.

![Executive summary](assets/Executive_Summary.png)

## Business challenge

VitalNest Wellness had an outdated website with poor usability, slow performance, and limited e-commerce functionality. The relaunch needed to improve product discovery, retention, customer trust, and self-service while protecting data integrity and delivery timelines.

## My role

I acted as the Business Analyst responsible for:

- stakeholder identification and engagement planning;
- requirements definition, prioritization, and traceability;
- acceptance criteria and verification planning;
- lifecycle communications planning;
- risk identification, scoring, ownership, and mitigation;
- scope assurance across the feature list and working registers.

## Portfolio results

| Area | Result |
|---|---:|
| Stakeholders analyzed | 6 |
| Requirements traced | 5 |
| High-priority requirements | 4 |
| Communications planned | 6 |
| Risks scored | 5 |
| Total risk exposure | 63 |
| Highest individual risk | 20 |

The original feature scope named **Customer Reviews Integration**, but the supplied solution traceability matrix omitted it. I added `REQ-005`, its acceptance criteria, dependencies, verification approach, ownership, and related risks.

## Key findings

1. **Data migration is the launch-critical risk.** It scored 20/25 and also affects dashboard accuracy and customer trust.
2. **Feature dependencies require end-to-end testing.** Catalog, subscriptions, migrated data, and dashboard behavior cannot be validated only in isolation.
3. **Customer reviews require controlled moderation.** Display, product association, and moderation are explicit acceptance criteria.
4. **Marketing–IT trade-offs need timely governance.** The Project Manager should escalate unresolved decisions using documented criteria.
5. **SEO continuity is a launch requirement.** Redirect mapping, pre-launch QA, and traffic monitoring reduce commercial risk.

## Repository contents

```text
vitalnest-website-relaunch-business-analysis/
├── README.md
├── LICENSE
├── assets/
│   ├── Executive_Summary.png
│   ├── Stakeholder_Register.png
│   ├── Traceability_Matrix.png
│   ├── Communications_Plan.png
│   └── Risk_Register.png
├── deliverables/
│   └── VitalNest_Website_Relaunch_Business_Analysis.xlsx
├── documentation/
│   ├── Executive_Summary.pdf
│   ├── VitalNest_Business_Analysis_Case_Study.pdf
│   ├── VitalNest_Business_Analysis_Case_Study.docx
│   └── Assessment_Answers.md
└── sources/
    └── Source_Notes.md
```

## Workbook structure

- **Executive Summary** — project objective, scope, portfolio coverage, key metrics, and scope-gap note.
- **Stakeholder Register** — roles, attitudes, interests, influence, impact, communication preferences, and success criteria.
- **Traceability Matrix** — requirements linked to objectives, owners, priorities, dependencies, acceptance criteria, tests, and risks.
- **Communications Plan** — six communications from kickoff to post-launch review.
- **Risk Register** — formula-driven probability × impact scores, triggers, mitigations, owners, total exposure, and highest score.

## Tools and methods

Microsoft Excel; requirements traceability; stakeholder analysis; acceptance criteria; UAT planning; risk assessment; communications planning; dependency analysis; executive reporting.

## Important note

This is a **simulated portfolio case study**, not a live VitalNest engagement. Outcomes are analytical recommendations, not measured post-launch business results. See [Source Notes](sources/Source_Notes.md) for assumptions and limitations.

## Author

**Amirreza Akbari** — Business Intelligence / Data Analyst and Business Analysis portfolio.
