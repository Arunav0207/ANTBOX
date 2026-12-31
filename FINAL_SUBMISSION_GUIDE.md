# FINAL SUBMISSION GUIDE — PROOFLINE

**Product:** PROOFLINE — Evidence-first AI decision review for customer-support teams  
**Tagline:** Every AI decision should show its proof before asking for your trust.  
**Submission context:** ANTBOX Product Intern take-home assignment  
**Audit date:** 31 December 2026

## 1. Final links

- **Assignment repository:** https://github.com/Arunav0207/ANTBOX
- **Application source repository:** https://github.com/Arunav0207/Proofline
- **Public prototype:** https://proofline-red-eta.vercel.app/
- **Final compliance audit:** [06_final_compliance_audit.md](06_final_compliance_audit.md)

The application repository's default branch is `main`. The Proof Gap feature and fifth exception scenario were merged in PRs #4 and #5.

## 2. Project description

PROOFLINE is an interactive prototype for customer-support teams reviewing AI-assisted refund, complaint and escalation decisions. It addresses a specific trust failure: a recommendation can sound confident while relying on incomplete, conflicting or outdated information.

Its central design principle is to make the proof visible before a human acts. The prototype uses deterministic, synthetic scenarios. It is not a live AI service and does not connect to a real ticketing, billing or policy system.

## 3. Core features

- First-time onboarding into a review workflow.
- Evidence-backed recommendation with source references.
- The Proof Gap: What We Know, What We Cannot Prove, What Conflicts, and What Requires Human Judgement.
- Evidence Trail from recommendation to supporting evidence, proof gap, human action and decision receipt.
- Approval, rejection, correction, manual review and manager escalation paths.
- Decision history and local audit events.
- Five synthetic scenarios: clear evidence, unclear input, conflicting policy, high-value refund, and missing damage-exception policy.

## 4. Differentiating Proof Gap

The Proof Gap prevents a single confidence score from hiding different kinds of uncertainty:

1. **What we know:** claims connected to verified evidence.
2. **What we cannot prove:** missing fields and unsupported claims.
3. **What conflicts:** inconsistent source information that requires resolution.
4. **What requires human judgement:** policy exceptions and actions that need authorised human review.

In the exception scenario, the purchase is 18 days old, damage was reported on day 12, and the applicable exception policy is unavailable. The prototype displays the known facts, exposes the missing policy, blocks approval and routes the case to human review. It does not infer that the customer is eligible.

## 5. Documentation

| File | Purpose |
|---|---|
| [01_user_research.md](01_user_research.md) | Primary response, secondary research, findings and limitations |
| [02_competitive_teardown.md](02_competitive_teardown.md) | Intercom Fin and Zendesk AI Agents research with evidence-status distinctions |
| [03_prd_and_strategy.md](03_prd_and_strategy.md) | Target segment, JTBD, sprint priorities, trade-offs and failure matrix |
| [04_usability_and_iteration.md](04_usability_and_iteration.md) | Automated QA evidence and external usability test protocol/status |
| [05_metrics_and_experiment.md](05_metrics_and_experiment.md) | North Star, activation, retention, guardrails and proposed rollout gates |
| [06_final_compliance_audit.md](06_final_compliance_audit.md) | Requirement-by-requirement status and release assessment |

## 6. Screenshot and assets

- `assets/intercom_refund_test_01.png` — genuine screenshot from the documented Intercom Fin Preview test.
- Additional screenshots of the PROOFLINE interface may be captured from the public prototype for presentation. Do not describe a prototype screenshot as participant research or competitor evidence.

## 7. Technology stack

- Next.js App Router
- React
- TypeScript
- Tailwind CSS
- pnpm
- Playwright with Chromium
- GitHub Actions
- Vercel

The demo's case fixtures and decision logic are deterministic. Review and audit state is stored in browser local storage. There is no shared server database, authentication/role system, live model inference, or production integration.

## 8. What the evaluator should test

1. Open the public prototype and complete the short onboarding.
2. Select the clear-evidence case and inspect its evidence before approval.
3. Select the unclear-input case and observe the blocked approval and manual-review fallback.
4. Select the policy-conflict case. Confirm correction is unavailable until an authoritative source is selected.
5. Select the high-value case and confirm the agent cannot approve it; escalate to a manager.
6. Select the unverified damage-exception case. Inspect the order and damage-report facts, then identify the missing exception policy. Confirm approval is blocked and manual review is available.
7. Open the decision history and inspect the recorded human action.

The browser-local audit state is local to the current browser profile. It is not a shared or server-side audit ledger.

## 9. Research limitations

- One genuine primary survey response is documented. The respondent was a support agent, not the selected Team Lead persona.
- The assignment requires either three genuine interviews of approximately 15 minutes each or 15 genuine survey responses. This threshold has not been met.
- Intercom Fin has one documented hands-on Preview test. Zendesk is supported by official documentation review, not hands-on account testing. The full two-tool/two-task hands-on teardown is incomplete.
- Two-person external usability testing has not been completed.
- No participant findings or quotations have been fabricated.

## 10. Prototype limitations

- Recommendations and evidence are deterministic synthetic fixtures, not live model outputs.
- No live AI model, customer ticketing, billing, CRM, policy repository or external API is connected.
- State and audit history are browser-local and can be cleared; they are not durable, shared or compliance-grade.
- The five automated Playwright tests cover critical flows, not every control, device, browser or accessibility scenario.
- Proposed product metrics are not observed results.

## 11. Engineering verification

For the merged fifth-scenario release, GitHub Actions passed:
- Dependency installation.
- TypeScript typecheck.
- Production build.
- Playwright browser runner setup.
- Chromium installation.
- Five end-to-end browser tests.

The Vercel status check for the merged application commit reported success. A fresh public-page fetch returned the older four-case interface and did not expose the Proof Gap or fifth scenario, even though Vercel's status check for the latest commit succeeded. Treat the public alias as stale or connected to a different deployment. Do not submit that URL as the final live build until the Vercel project is repointed/redeployed and the Proof Gap plus fifth case are visibly present.

## 12. Local setup (optional)

The `localhost:3000` address is not a public URL. It works only on the computer where the development server is running.

Requirements: Node.js 22+ and pnpm 12.3.4.

```bash
git clone https://github.com/Arunav0207/Proofline.git
cd Proofline
pnpm install --frozen-lockfile
pnpm dev
```

Keep the terminal open and visit `http://localhost:3000` on the same computer. To stop the server, press Ctrl+C in that terminal. For a reviewer, use the public Vercel prototype link instead.

## 13. Exact submission checklist

- [ ] Sign in to the assignment submission form using the required KIIT email account.
- [ ] Paste the ANTBOX repository URL: https://github.com/Arunav0207/ANTBOX
- [ ] Paste the public prototype URL: https://proofline-red-eta.vercel.app/
- [ ] Confirm both links open without requiring the reviewer to sign in.
- [ ] Fix the Vercel alias/deployment mapping so it serves the merged Proofline main branch.
- [ ] Open the public prototype in a private/incognito browser window and verify the latest Proof Gap and exception scenario are present.
- [ ] Ensure the README and all six documentation files are visible in the public repository.
- [ ] Do not claim that the research minimum, full hands-on competitor testing or external usability sessions are complete.
- [ ] Submit before the deadline specified in the selection email.

## 14. Interview demonstration script

### Opening (15 seconds)
“PROOFLINE is an evidence-first AI decision review prototype for customer-support teams. It focuses on a problem beyond answer quality: how can a person tell whether an AI recommendation is actually supported before acting on it?”

### Problem and insight (20 seconds)
“A confident answer can still be wrong. When agents repeatedly verify every recommendation manually, the tool can become extra work. My product insight is that trust needs inspectable evidence, visible uncertainty and a traceable human decision—not just a confidence score.”

### Live demo sequence (60–90 seconds)
“First, this clear case shows a recommendation with supporting evidence. I can inspect the source and then record a human approval.

Now I’ll switch to an unclear case. Required information is missing, so the system blocks approval and offers manual review.

This policy-conflict case requires an explicit source choice before correction is enabled.

The high-value case cannot be approved by an agent and must be escalated.

Finally, this exception case is the key Proof Gap example. The purchase was 18 days ago and damage was reported on day 12, but the applicable exception policy is unavailable. The system shows the facts it can support, exposes what it cannot prove, blocks a definitive refund decision and routes the case to a human.”

### Proof Gap (20 seconds)
“The Proof Gap separates what we know, what we cannot prove, what conflicts and what requires human judgement. The Evidence Trail connects the recommendation to the evidence, unresolved gap, human action and final decision record.”

### Metrics (15 seconds)
“The proposed North Star is Verified AI-Assisted Decisions per Active Support Team per Week. Activation and Week-3 retention measure whether teams reach value and continue using it. Silent Error Rate and Human Override Rate are guardrails. These are proposed metrics; the prototype has no production telemetry.”

### Trade-offs and limitations (20 seconds)
“I prioritised evidence visibility, safe review and correction over autonomous actions and broad integrations. The prototype uses deterministic scenarios and browser-local state rather than a live model or shared backend. Primary research and external usability testing are also incomplete, so I have documented those limits instead of presenting synthetic examples as research.”

### Closing (10 seconds)
“The goal is not to make AI appear more confident. It is to make its limits visible and keep consequential decisions accountable.”

## 15. Remaining manual actions

The following cannot be completed honestly by repository automation:
1. Conduct the required genuine interviews or collect the required genuine survey responses.
2. Complete the remaining hands-on competitor tasks using accessible competitor accounts.
3. Run two external participant usability sessions and document their actual feedback.
4. Correct the Vercel project/production alias mapping (requires access to the connected Vercel project), then personally verify the latest public deployment in a browser before submission.

These are evidence and participant-access requirements, not code tasks. See [06_final_compliance_audit.md](06_final_compliance_audit.md) for the full status.

## 16. Final readiness decision

**NOT READY** until the public deployment alias serves the latest build. After that deployment blocker is fixed, the assignment still requires the manual research and usability evidence listed above. The product implementation and automated engineering checks are substantially complete, but the assignment is not fully rubric-complete. Do not represent it as such.
