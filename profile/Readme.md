# FG-TIDA WG5: Implementation Conditions and Adoption Pathways for Trusted Agentic AI (ICAP)

## Charter Information

| Field | Content |
|---|---|
| **Charter version** | 0.2 |
| **Date** | 2026-11-20 |
| **Status** | Proposal for discussion with FG-TIDA management |

## 1. Group information

| Field | Content |
|---|---|
| Working Group | WG5 - Implementation Conditions and Adoption Pathways for Trusted Agentic AI (ICAP) |
| Parent | ITU-T Focus Group FG-TIDA, established by Study Group 17 in June 2026 |
| Originating theme | [Theme] Implementation Conditions and Adoption Pathways for Trusted Agentic AI (working group proposal; joins #41, links #47, #50, #16) |
| Proposed chair | Richard St-Pierre, Levio (Canada) |
| Proposed co-chair | TBD |
| Repository | https://github.com/fg-tida-wg5 (proposed), charter in `wg5-icap-charter` |
| Mailing list | fgtida@lists.itu.int |

## 2. Background and problem statement

Agentic AI capability is advancing faster than organisations can adopt it. The constraint is rarely the AI stack itself. It is the decision layer above it: executives, public officials, risk owners and regulators who must authorise deployments without visibility into how agents are identified, attested and controlled.

FG-TIDA is producing the technical building blocks of trust - shared use cases and terminology (WG0), continuous remote attestation (WG1), and identity, behaviour and enforcement (WG2). Its theme repository holds about fifty further proposals on identity, delegation, attestation, discovery, runtime enforcement and governance. None asks under what conditions those building blocks will actually be implemented, by whom, in what sequence, and how quickly. Without that analysis, recommendations risk being sound but unadopted, particularly in countries and sectors with legacy systems and limited capacity.

### Key terms

- **Implementation condition** - a technical, organisational, regulatory or geopolitical requirement that must hold before an agentic system is authorised for deployment.
- **Adoption barrier** - an obstacle that prevents an implementation condition from being met.
- **Decision layer** - the people and processes that authorise, procure, govern and oversee a deployment.
- **Implementation likelihood** - an assessed probability and timing that a given recommendation is implemented in a given context.

## 3. Goals

The group will **describe and recommend**. It will not specify protocols or formats.

1. Describe the implementation conditions and adoption barriers for trusted agentic AI across the technical, organisational, policy and cross-border levels.
2. Assess the implementation likelihood and timing of FG-TIDA recommendations across sectors and regions, including migration from legacy systems.
3. Recommend, in language the decision layer can act on, what must be in place to deploy agentic AI with confidence - including identity, transparency, multilingual operation and human oversight.

The group reuses the WG0 use-case register and terminology rather than defining its own use cases.

## 4. Scope and non-goals

### In scope

- Conditions of implementation for agentic AI in high-impact domains: public services, finance, health, education, cross-border trade.
- The gap between the AI stack and the decision layer, and the trust signals that close it.
- Readiness and timing across economies at different stages, including digital public infrastructure contexts.
- Combined human-agent operating models and the oversight they require.
- A structured survey of organisations on the conditions they would require before adopting agents.

### Out of scope

- Defining or registering use cases (WG0); the group annotates WG0 use cases with deployment context.
- Attestation mechanisms (WG1) and identity, behaviour or enforcement specifications (WG2); the group assesses their deployability only.
- Whether governance and regulatory frameworks are adequate (theme #41) and the mapping of standardisation gaps (theme #50); the group builds on both rather than repeating them.
- Investment analysis, market sizing or vendor comparison.
- Certification schemes or conformity assessment.
- Long-horizon forecasting beyond the Focus Group's horizon. A forward-looking companion report may draw on this group's outputs but sits outside the Working Group and is not an FG-TIDA deliverable.

## 5. Programme of work and deliverables

| # | Type | Deliverable | Description |
|---|---|---|---|
| D1 | [TR] | Adoption Barriers Map | Technical report mapping implementation conditions and barriers at four levels: technical, organisational, policy and regulatory, cross-border. |
| D2 | [UC] | Deployment-context annotations | Contribution to the WG0 register adding deployment context (sector, jurisdiction, decision owner, readiness) to selected use cases. |
| D3 | [TR] | Adoption Conditions Survey | Results of a structured survey of public and private organisations on the conditions they require before deploying agents. |
| D4 | [TR] | Implementation Pathways and Likelihood | Assessment of how, where and how quickly FG-TIDA recommendations are likely to be implemented, including legacy migration patterns. |
| D5 | [GL] | Decision-Layer Guidelines for Trusted Agentic Deployment | Guidelines that translate TIDA's trust building blocks into readiness criteria for boards, ministries and regulators. |

Each deliverable ends at group agreement and plenary submission. No deliverable commits the group to adopt a specific contribution.

## 6. Milestones

FG-TIDA was established by SG17 in June 2026. Under Recommendation ITU-T A.7, a focus group typically completes its work within 9-12 months of its formation, and only the parent group can extend it. D1, D2, D3 and D5 are therefore scheduled within an initial term ending around mid-2027; D4 depends on SG17 extending FG-TIDA's lifetime.

| Date | Milestone |
|---|---|
| 30 Nov - 1 Dec 2026 | Theme presented at the Paris kick-off |
| 26-27 Jan 2027 | Charter adopted at the Geneva meeting |
| Feb 2027 | Working Group kick-off; survey design agreed (D3) |
| Apr 2027 | First drafts of D1, D2 and D5 |
| Jun 2027 | D3 survey results; D1 and D2 agreed by the group |
| Mid-2027 | D1, D2, D3 and D5 submitted to plenary |
| If extended | D4 drafted, agreed and submitted to plenary |

## 7. Coordination, dependencies and liaisons

- **WG0 (Use Cases and Terminology)** - source of use cases and terms; receives D2 annotations.
- **WG1 (Continuous and Dynamic Remote Attestation)** - its mechanisms are assessed for deployability in D4.
- **WG2 (Identity, Behaviour and Enforcement)** - its outputs are translated into decision-layer criteria in D5.
- **Theme #41 (Governance and Regulatory Frameworks)** - its regulatory mapping feeds the policy level of D1.
- **Theme #47 (Information to support risk assessment)** - the information a deployer needs becomes readiness criteria in D5.
- **Theme #50 (Completeness and Coordination)** - its gap analysis is the input list for the likelihood assessment in D4.
- **Theme #16 (Operational Human Oversight)** - the oversight mechanisms D5 requires.
- **ITU-T SG17** - relevant Questions on identity management and AI security, to be confirmed with SG17 management.
- **ISO/IEC JTC 1/SC 42** - AI management and governance standards that deployers already use.
- **ITU-D and digital public infrastructure initiatives** - readiness in developing economies.

## 8. Terminology

The group uses FG-TIDA terminology from WG0 and adds the four terms defined in section 2.

## 9. Working methods

The group runs in a light format: contributions are invited and coordinated, with a committed core of contributors drafting. The survey (D3) is run with participating member organisations and published in aggregate only.

## 10. Security and privacy considerations

Survey responses and deployment context may reveal sensitive information about an organisation's systems and risk posture. D2 and D3 publish only anonymised, aggregated findings, and no deliverable discloses specific vulnerabilities.

## 11. Success criteria and conclusion

The group succeeds when each FG-TIDA recommendation carries an assessment of its implementation conditions and likelihood, and when decision-layer readers can use D5 to authorise or decline a deployment. Its outputs feed the Focus Group's final report to SG17.

## 12. Revision history

| Version | Date | Change |
|---|---|---|
| 0.1 | 2026-11-16 | First draft |
| 0.2 | 2026-11-20 | Originating theme and related themes added; milestones aligned to FG-TIDA term |
