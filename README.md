# PROOFLINE
### Evidence-first AI decision review for customer support teams

**KIIT 2028 Batch — Product Intern Take-Home Assignment**

PROOFLINE is a prototype of an AI workflow copilot designed to help customer support teams review AI-generated recommendations before taking operational decisions.

The product addresses a central trust problem: teams lose confidence in AI when recommendations are difficult to verify, evidence is unclear, or mistakes are difficult to correct. Its signature interaction is **The Proof Gap**: a four-part view of what is supported, what cannot be proven, what conflicts, and what requires human judgement. An Evidence Trail connects the recommendation to its sources, unresolved gap, human action, and final Decision Receipt.

## Live Prototype

[Open PROOFLINE](https://proofline-red-eta.vercel.app/)

**Deployment warning (31 Dec 2026):** The latest Proofline main commit passed its Vercel status check, but a fresh fetch of this public alias still returned the older four-case interface without the Proof Gap or fifth exception scenario. The alias is not yet verified as serving the latest build. See [FINAL_SUBMISSION_GUIDE.md](FINAL_SUBMISSION_GUIDE.md) and [06_final_compliance_audit.md](06_final_compliance_audit.md).

## Product Approach

PROOFLINE is built around three principles:

1. **Evidence before action:** Show the supporting information behind an AI recommendation.
2. **Uncertainty must be visible:** Flag unclear inputs and conflicting policies instead of presenting unsupported certainty.
3. **Human decisions must be traceable:** Allow users to override recommendations and record the reason in an audit trail.

## Deliverables

| File | Contents |
|---|---|
| [01 — User Research](01_user_research.md) | Research approach, findings, assumptions and limitations |
| [02 — Competitive Teardown](02_competitive_teardown.md) | Competitive analysis of AI customer-support products |
| [03 — PRD and Strategy](03_prd_and_strategy.md) | Product requirements, prioritisation and AI failure handling |
| [04 — Usability and Iteration](04_usability_and_iteration.md) | Usability evaluation and iteration plan |
| [05 — Metrics and Experiment](05_metrics_and_experiment.md) | Success metrics, guardrails and experiment design |
| [06 — Final Compliance Audit](06_final_compliance_audit.md) | Requirement-by-requirement status and evidence-based release assessment |
| [Final Submission Guide](FINAL_SUBMISSION_GUIDE.md) | Submission links, evaluator test sequence, limitations and interview demo script |

## Competitive Test Evidence

An Intercom Fin Preview test was conducted using a synthetic refund policy.

[View Intercom refund test screenshot](assets/intercom_refund_test_01.png)

The test examined how Fin handles missing refund information and whether its proposed procedure prevents premature eligibility confirmation.

## Signature Experience — The Proof Gap

The case-review screen separates four evidence states: **What we know**, **What we cannot prove**, **What conflicts**, and **What requires human judgement**. Source references jump to the supporting evidence panel. An Evidence Trail makes the decision path legible from recommendation to final human outcome. This is deterministic demonstration logic over synthetic cases, not live model inference.

## Prototype Scope

The prototype demonstrates five decision scenarios:

- Clear supporting evidence
- Unclear or incomplete input
- Conflicting policy information
- High-value refund requiring escalation
- Unverified damage exception (purchase 18 days ago; damage reported day 12; exception policy unavailable)

It also demonstrates human review, correction and decision logging.

## Technical Limitations

This is a prototype, not a production-ready AI system.

- Demo scenarios and figures are illustrative, not live customer data.
- Decision and audit information is stored locally in the browser.
- Records are not synchronised across users or devices.
- AI recommendations and evidence are simulated for demonstration purposes.

## Research and Evaluation Limitations

- Primary research includes one genuine respondent. Additional illustrative scenarios are clearly distinguished from actual participant responses.
- Competitive research includes public documentation and one hands-on Intercom Preview test. Full hands-on testing of both competitors was not completed.
- The usability testing framework is documented, but two-person external usability testing has not been completed.
- Metrics and experiment thresholds are proposed targets, not measured product results.

## Prototype Engineering Verification

The linked prototype source is maintained in [the PROOFLINE application repository](https://github.com/Arunav0207/Proofline). The Proof Gap and Evidence Trail are implemented in merged [PR #4](https://github.com/Arunav0207/Proofline/pull/4), with a fifth missing-exception-policy scenario and dedicated browser test in merged [PR #5](https://github.com/Arunav0207/Proofline/pull/5). Its GitHub Actions checks passed on the merged `main` branch, including TypeScript typecheck, production build, and five Playwright browser interaction tests covering approval, manual review, policy conflict correction, high-value escalation, and the missing damage-exception policy fallback.

These are automated checks of the demo application. They do not replace external user research or usability testing, and they do not imply a production AI backend.

## Repository Structure

```text
PROOFLINE/
├── assets/
│   └── intercom_refund_test_01.png
├── 01_user_research.md
├── 02_competitive_teardown.md
├── 03_prd_and_strategy.md
├── 04_usability_and_iteration.md
├── 05_metrics_and_experiment.md
├── 06_final_compliance_audit.md
├── FINAL_SUBMISSION_GUIDE.md
└── README.md
```