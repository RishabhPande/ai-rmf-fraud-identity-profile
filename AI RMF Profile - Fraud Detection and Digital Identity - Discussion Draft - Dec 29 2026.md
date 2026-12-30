# Artificial Intelligence Risk Management Framework: Fraud Detection and Digital Identity Profile

Rishabh Pande, Independent Researcher

Community Discussion Draft, Version 20261229a, December 2026

COMMUNITY DISCUSSION DRAFT, NOT OFFICIAL GUIDANCE, FOR DISCUSSION ONLY

Available at: https://github.com/RishabhPande/ai-rmf-fraud-identity-profile

## About this profile

This document is a use case profile of the Artificial Intelligence Risk Management Framework (AI RMF 1.0, NIST AI 100-1). It applies the AI RMF Core to one sector: fraud detection and digital identity in financial services and adjacent sectors. It follows the conventions of NIST AI 600-1, the Generative AI Profile, adapted to a sector NIST has not yet profiled. It states the risks that are unique to, or made worse in, this sector, and it gives suggested actions, organized by AI RMF subcategory, for the subcategories where this sector genuinely adds something to the framework's general outcomes.

Acknowledgments: The author thanks the practitioners, reviewers, and community members who read earlier drafts of this profile and the author's related public comments. A community of interest for this profile is open: practitioners who operate, buy, audit, or are affected by fraud detection and digital identity systems are invited to write to the contact below.

Version history:

| Version | Date | Description |
| --- | --- | --- |
| 20261229a | December 2026 | First community discussion draft. Circulated for discussion and submitted to the NIST Trustworthy and Responsible AI Resource Center (AIRC) for listing consideration. |

Contact: Rishabh Pande, rish.pande@gmail.com

Rishabh Pande
2429 Canterbury Lane, North Brunswick, NJ 08902
Independent researcher, applied machine learning for fraud detection and digital identity
LinkedIn: https://www.linkedin.com/in/rishabhpande/
GitHub: https://github.com/RishabhPande
ORCID: https://orcid.org/0009-0004-1901-7109

Disclaimer: This is a community profile. It is not NIST guidance, it has not been reviewed or endorsed by NIST, and no endorsement by NIST of any product, service, organization, or individual is implied by anything in it. Mention of any product, organization, benchmark, or framework, including the author's own, is for illustration and implies no endorsement. Organizations that use this profile remain responsible for their own risk decisions.

## Contents

1. Introduction
2. Risks unique to or exacerbated in fraud detection and digital identity
3. Suggested actions by AI RMF subcategory
Appendix A. Sector considerations: three practices in full
Appendix B. References

## 1. Introduction

I am an independent researcher in applied machine learning for fraud detection and digital identity in financial services. I work on fraud detection and digital identity, and I research how institutions should evaluate and govern automated systems that act on their behalf. I write this profile as a practitioner. The systems in its scope are systems I have spent my career building, operating, and answering for, and every risk in Section 2 is stated the way it appears in production, not the way it appears in a taxonomy.

**Profile type.** This is a use case profile for a sector, in the sense the AI RMF gives that term: an implementation of the Core functions, categories, and subcategories for a specific setting, based on the requirements, risk tolerance, and resources of the organizations that work in that setting.

**Scope.** The profile covers automated systems that detect fraud, verify identity, and screen, score, or route people and transactions, including transaction fraud scoring, account opening and identity verification, account takeover detection, application and eligibility screening that uses fraud or identity signals, and software agents that act on the outputs of any of these. It covers systems an organization builds, systems it buys, and systems it rents through an API, on the same terms.

**Audience.** The profile is written for the organizations that deploy these systems, for the vendors that supply them, for the auditors and assessors who examine them, and for the regulators and consumer advocates who read over everyone's shoulder. A reader who runs a fraud operation should find every action in Section 3 assignable to a named role. A reader who has been declined by one of these systems should find, in Section 2, an accurate statement of what happened to them.

**How this profile was developed.** The profile grows out of the author's practice and published work: the Mandate Completeness Framework, a published framework for recording the authorization under which an automated agent acts; fraud-eval, an open benchmark I maintain for testing fraud detection systems in both error directions; and the author's public comments to NIST, including the comment on the SI RMF 2.0 initial public draft filed on December 22, 2026, which proposed several of the additions this profile carries into AI RMF 1.0 terms. The eight field authorization record in Appendix A is mapped onto the Govern, Map, Measure, and Manage functions in the same form in which it was filed with NIST in that comment. This profile is the document that comment anticipated: a small number of subcategory additions, or informative references in a profile, carrying the whole proposal.

**Relation to SI RMF 2.0.** NIST released the initial public draft of the SI RMF 2.0 (NIST SP 2400-101 ipd) on December 9, 2026. The draft retains the Govern, Map, Measure, and Manage structure of AI RMF 1.0, with titled subcategories and an expanded actor taxonomy. This profile keys to AI RMF 1.0, because AI RMF 1.0 is the current final framework and the one organizations are implementing today. Where the draft's additions sharpen a point this profile makes, the profile says so in place. The author will revise this profile against the final SI RMF 2.0 when it issues, and the version history will record the change.

**Out of scope.** This profile does not cover fraud investigation tradecraft, law enforcement use of identity systems, credit underwriting as such (except where a fraud or identity signal decides the outcome), or the design of cryptographic identity protocols. It does not set thresholds. It states what an organization should be able to show about its systems, not what scores it should accept.

## 2. Risks unique to or exacerbated in fraud detection and digital identity

The risks below are empirical. Each one is stated because it occurs in production systems, in this sector, at rates that matter, and each is defined by the failure it produces rather than by the principle it touches. Risks that are real but speculative, and risks that this sector shares unchanged with every other use of AI, are excluded; the AI RMF and the AI RMF Playbook already cover the general ground. One exclusion deserves a sentence of its own: this list does not treat the system's subjects as a risk to be managed. In this sector the people scored are usually not the organization's customers yet, and several of the risks below are risks to them.

**Risk 1. Wrongful denial (the false decline).** The system refuses, freezes, delays, or routes to a review that never resolves, a person or transaction that was legitimate. The fraud that gets through is counted in money and reaches a dashboard. The false decline is invisible by default: the good customer or good transaction turned away rarely complains in a way that reaches one, and at most institutions the rate is not measured at all. The harm is not spread evenly. It concentrates on people whose data is thin or untidy: recent immigrants, people who have moved often, people with informal income, people whose names do not match neatly across records. A system can post an acceptable average false decline rate and still be declining one population at several times that rate.
Trustworthy AI Characteristics: Fair with Harmful Bias Managed; Valid and Reliable; Accountable and Transparent.

**Risk 2. Adversarial adaptation.** The population being scored studies the system and changes because the system worked. Attack patterns rotate within days of a control proving effective; probing traffic maps thresholds and rules; a model that was accurate at deployment decays because its opponent moved, not because the world drifted. Evaluation data goes stale by attack rather than by time, so a system can pass every scheduled re-test and be failing against the adversary it actually faces. Any risk practice that treats performance decay in this sector as ordinary drift will under-respond, systematically, to the main cause of decay.
Trustworthy AI Characteristics: Secure and Resilient; Valid and Reliable; Safe.

**Risk 3. Record mismatch.** The decision is only as sound as the match underneath it. Records are merged across two people, split across one person twice, attributed to the wrong person, or carried long after they stopped being true. The system then decides correctly, on its own terms, about someone who does not exist or about the wrong person entirely, and every downstream control inherits the error. Mismatch is the quiet cause behind a large share of wrongful denials, and it cannot be fixed at the model layer, because the model never sees it.
Trustworthy AI Characteristics: Valid and Reliable; Privacy-Enhanced; Accountable and Transparent.

**Risk 4. Invisible decision subjects.** The people these systems act on usually cannot see the action. A declined applicant rarely learns which data, which model version, or which rule produced the result, and often is not told a system was involved at all. Detection, in this sector, works as an authority check rather than a media check: the output is believed because the system issued it, and the subject has no standing record to argue against. Complaint, correction, and appeal, the feedback loops risk management depends on, are weaker here than in almost any other application of AI, because the loop's first step, knowing a decision happened and why, is missing.
Trustworthy AI Characteristics: Accountable and Transparent; Explainable and Interpretable.

**Risk 5. Vendor and third party opacity.** Much of the sector runs on bought scores, rented identity data, and models the deployer cannot inspect. Vendors report the error direction that maps to money lost and frequently cannot report the other one; data sources arrive without usable statements of their matching logic or known failure modes; model versions change under contract without notice. The deploying organization carries the accountability for decisions it cannot reconstruct and, in the worst cases, cannot even describe. Opacity here is not a procurement inconvenience. It is the difference between overseeing a system and relaying one.
Trustworthy AI Characteristics: Accountable and Transparent; Valid and Reliable.

**Risk 6. Out of scope agent action.** Agents and automated workflows now act on fraud and identity outputs, approving, declining, freezing, paying, and communicating, without a human approving each action. The authorization under which an agent acts is usually implicit: a configuration, a prompt, a standing instruction nobody wrote down as a mandate. When the agent acts outside what anyone intended, the organization discovers that it cannot say who granted the authority, what its limits were, or who could have revoked it. Authorisation is a property of the mandate, not of the transaction's risk score, and a missing field in the mandate is a failure waiting for its occasion: no duration fails a year later, no revocation route fails mid incident, weak logging fails in the dispute.
Trustworthy AI Characteristics: Accountable and Transparent; Safe; Secure and Resilient.

**Risk 7. Attack episodes.** The defining incident in this sector is not a failure inside the system. It is an attack in progress through the system: coordinated applications or transactions, across many institutions, inside a window of minutes, where the response is to detect the pattern, change thresholds and rules during the incident, and share indicators with other targeted organizations while it is still running. In the author's operation, more than 140 coordinated attacks were flagged in 2026, with a median alert time of 27 minutes from the start of the attack. Incident processes written for failures and errors do not describe this event, and an organization that has not named it in advance will improvise its response at the worst moment.
Trustworthy AI Characteristics: Secure and Resilient; Safe; Accountable and Transparent.

**Risk 8. Label delay and stale evaluation.** Fraud outcomes are confirmed weeks after the decisions they describe, and only for fraud that was caught or reported, so the labels a system is evaluated on are late and selected by the system's own past performance. Test sets drawn from historical data certify performance against an adversary who has already moved on. An organization can therefore hold current, signed evaluation results for a system whose present performance, in both error directions, is unknown. The risk is not that measurement is hard. The risk is that measurement looks done.
Trustworthy AI Characteristics: Valid and Reliable; Accountable and Transparent.

**Risk 9. Concentrated harm on thin and untidy data.** Both error directions land hardest where documentation is weakest. Fraud controls tuned on well documented populations misread informal income, shared devices, multigenerational addresses, and names that transliterate in more than one way. The result is a pattern no average will show: the people least able to absorb a frozen account or a lost application are the people most often subjected to both. This is an empirical property of the data the sector runs on, and it persists in systems whose builders never intended it.
Trustworthy AI Characteristics: Fair with Harmful Bias Managed; Valid and Reliable; Privacy-Enhanced.

**Risk 10. Unmeasured human correction.** Analysts override system outputs every day, and appeals reverse decisions every day, and at most organizations neither rate is tracked as a property of the system. Overrides are both a control and a risk, and an organization that does not measure them does not know which of the two it is getting. Appeals are the only ground truth the sector produces about its own false declines, and they are usually filed as customer service volume. A system whose correction channels are unmeasured is a system whose true error rates are unknown no matter what its evaluation says.
Trustworthy AI Characteristics: Accountable and Transparent; Valid and Reliable; Explainable and Interpretable.

## 3. Suggested actions by AI RMF subcategory

The tables below follow the form of NIST AI 600-1. Each table is headed by the AI RMF 1.0 subcategory statement, quoted in full. Suggested actions are sector practices: what this sector adds to the subcategory's general outcome. Action IDs follow the AI 600-1 scheme (GV = Govern, MP = Map, MS = Measure, MG = Manage). The Sector Risks column gives the numbers of the Section 2 risks the action addresses. After each table, an AI Actor Tasks line names the AI actor tasks, in the sense of AI RMF 1.0 Appendix A, that most often carry the action. Not every subcategory of the AI RMF is addressed; a closing note lists those not addressed and why.

### Govern

**GOVERN 1.1: Legal and regulatory requirements involving AI are understood, managed, and documented.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| GV-1.1-001 | Maintain a per system register of the legal and regulatory requirements that attach to its decisions, including adverse action notice, record retention, data correction, and appeal duties, and name the owner of each requirement. | 4, 5 |
| GV-1.1-002 | Record which requirements fall on vendor supplied components, and confirm that contract terms do not block compliance, for example a vendor term that prevents disclosure of the main factors behind a decline. | 5 |

AI Actor Tasks: Governance and Oversight; AI Impact Assessment.

**GOVERN 1.2: The characteristics of trustworthy AI are integrated into organizational policies, processes, procedures, and practices.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| GV-1.2-001 | Adopt both error directions in policy as named trustworthiness concerns: fraud loss as a validity and safety concern, and the false decline as a fairness and validity concern, so neither is governed as a byproduct of the other. | 1, 9 |
| GV-1.2-002 | Require that any policy document stating a performance target for a system in scope state the target for both error directions, or record the direction left unstated as an accepted gap. | 1, 8 |

AI Actor Tasks: Governance and Oversight; Domain Experts.

**GOVERN 1.3: Processes, procedures, and practices are in place to determine the needed level of risk management activities based on the organization's risk tolerance.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| GV-1.3-001 | State risk tolerance for systems in scope as a pair: the fraud or abuse loss the organization accepts, and the false decline burden it accepts on legitimate people. A tolerance stated only in loss terms is incomplete for this sector. | 1 |
| GV-1.3-002 | Set the level of risk management activity from adversarial exposure as well as from impact: a system an adversary profits from defeating receives the monitoring and incident readiness of a high risk system whatever its model type. | 2, 7 |

AI Actor Tasks: Governance and Oversight; AI Impact Assessment.

**GOVERN 1.6: Mechanisms are in place to inventory AI systems and are resourced according to organizational risk priorities.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| GV-1.6-001 | Record three attributes for every inventoried system in scope: the decision the system makes and its consequences, the cadence at which the system and its components change, and whether the system faces an adaptive adversary. | 2, 7 |
| GV-1.6-002 | Inventory agents and automated workflows that act on system outputs alongside the systems themselves, with the status of each agent's authorization record (Appendix A) shown in the inventory. | 6 |

AI Actor Tasks: Governance and Oversight; AI Deployment.

**GOVERN 2.1: Roles and responsibilities and lines of communication related to mapping, measuring, and managing AI risks are documented and are clear to individuals and teams throughout the organization.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| GV-2.1-001 | Name one accountable owner per system in scope, separate from the system's developer, who owns both error directions and the decision record standard in Appendix A. | 1, 4 |
| GV-2.1-002 | Name an incident lead for each deployed system in scope, holding authority granted in advance to change thresholds, add blocking rules, or take the system out of the decision path during an attack episode, within limits set under Govern 1. | 7, 6 |

AI Actor Tasks: Governance and Oversight; AI Deployment.

**GOVERN 3.2: Policies and procedures are in place to define and differentiate roles and responsibilities for human-AI configurations and oversight of AI systems.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| GV-3.2-001 | Define analyst override authority in writing: which outputs an analyst may override, in which direction, with what second review, and record that overrides are a measured property of the system under Measure 3. | 10 |
| GV-3.2-002 | Document which decisions in scope no human sees before they take effect, including straight through declines, and record that configuration as an owned governance choice rather than a default of the tooling. | 4, 1 |

AI Actor Tasks: Governance and Oversight; AI Deployment; End Users.

**GOVERN 4.1: Organizational policies and practices are in place to foster a critical thinking and safety-first mindset in the design, development, deployment, and uses of AI systems to minimize potential negative impacts.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| GV-4.1-001 | Treat wrongful denial events, including a population wrongly declined by a bad data feed or a threshold error, as safety events in internal review, with the same standing as fraud loss events. | 1, 3 |
| GV-4.1-002 | Run a pre-deployment review that asks, of each system in scope, who pays for each error direction and how the organization would know if the rate doubled. | 1, 9 |

AI Actor Tasks: Governance and Oversight; AI Design; Domain Experts.

**GOVERN 4.3: Organizational practices are in place to enable AI testing, identification of incidents, and information sharing.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| GV-4.3-001 | Name adversarial attack episodes as an incident class in organizational practice, distinct from system failures and errors, with its own detection and escalation path. | 7, 2 |
| GV-4.3-002 | Establish information sharing with other organizations targeted by the same attacks, through a consortium, an ISAC, or bilateral arrangements, as a standing practice rather than an improvisation during an episode. | 7 |

AI Actor Tasks: Governance and Oversight; AI Deployment; Domain Experts.

**GOVERN 5.1: Organizational policies and practices are in place to collect, consider, prioritize, and integrate feedback from those external to the team that developed or deployed the AI system regarding the potential individual and societal impacts related to AI risks.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| GV-5.1-001 | Collect feedback from declined applicants and screened non-customers, not only from account holders: the people with the most direct evidence about false declines are usually outside the customer base. | 4, 1 |
| GV-5.1-002 | Route appeal themes and complaint patterns into the risk management process as inputs with an owner, rather than closing them as service contacts. | 10, 4 |

AI Actor Tasks: Governance and Oversight; Affected Individuals and Communities; AI Impact Assessment.

**GOVERN 6.1: Policies and procedures are in place that address AI risks associated with third-party entities, including risks of infringement of a third-party's intellectual property or other rights.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| GV-6.1-001 | Require, in contracts for scoring, identity verification, and screening systems, the vendor's measured error rates in both directions, the data sources used, the matching logic in usable summary form, and support for the decision record in Appendix A. | 5, 3 |
| GV-6.1-002 | Require vendor notice of model, rule, and data changes before or immediately upon deployment, and record a vendor that cannot report a false decline rate as an unmeasured risk, not as a low risk. | 5, 8 |

AI Actor Tasks: Governance and Oversight; AI Deployment.

**GOVERN 6.2: Contingency processes are in place to handle failures or incidents in third-party data or AI systems deemed to be high-risk.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| GV-6.2-001 | Maintain a fallback for the failure or silent corruption of a third party data feed or score: pre-agreed rules, a manual review path with surge capacity, and preservation of the decision records produced while the feed was bad. | 5, 3 |
| GV-6.2-002 | Define in advance the conditions under which a vendor system is taken out of the decision path, and who may do it, so the decision is not negotiated during the incident. | 5, 7 |

AI Actor Tasks: Governance and Oversight; AI Deployment.

### Map

**MAP 1.1: Intended purposes, potentially beneficial uses, context-specific laws, norms and expectations, and prospective settings in which the AI system will be deployed are understood and documented. Considerations include: the specific set or types of users along with their expectations; potential positive and negative impacts of system uses to individuals, communities, organizations, society, and the planet; assumptions and related limitations about AI system purposes, uses, and risks across the development or product AI lifecycle; and related TEVV and system metrics.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| MP-1.1-001 | Document, for each system in scope, the set of people the system decides about, including applicants and screened non-customers who will never see the system, and what each group can and cannot learn about its decisions. | 4, 9 |
| MP-1.1-002 | Document the decision consequences in both directions at the point of mapping: what a wrongful approval costs and to whom, and what a wrongful denial costs and to whom. | 1 |

AI Actor Tasks: AI Impact Assessment; Domain Experts; Affected Individuals and Communities.

**MAP 1.5: Organizational risk tolerances are determined and documented.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| MP-1.5-001 | Determine and document the paired tolerances of GV-1.3-001 per system, since the right pair differs between, for example, account opening and transaction monitoring. | 1 |
| MP-1.5-002 | Document explicitly any tolerance the organization is setting for an unmeasured quantity, including an unmeasured false decline rate, so the acceptance is a recorded decision. | 1, 8 |

AI Actor Tasks: Governance and Oversight; AI Impact Assessment.

**MAP 2.2: Information about the AI system's knowledge limits and how system output may be utilized and overseen by humans is documented. Documentation provides sufficient information to assist relevant AI actors when making decisions and taking subsequent actions.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| MP-2.2-001 | Document the populations, attack types, and data conditions the system cannot judge reliably, in terms an operator can act on at the point of decision. | 2, 9 |
| MP-2.2-002 | Document every downstream use of the output, including use by agents and automated workflows, so the limits travel with the score. | 6 |

AI Actor Tasks: AI Design; AI Deployment; Domain Experts.

**MAP 2.3: Scientific integrity and TEVV considerations are identified and documented, including those related to experimental design, data collection and selection (e.g., availability, representativeness, suitability), system trustworthiness, and construct validation.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| MP-2.3-001 | Document the label problem for each system in scope: how far behind decisions the outcome labels run, and that confirmed fraud labels exist mainly for fraud the system or its predecessors caught. | 8 |
| MP-2.3-002 | Document the representativeness of identity and training data for populations with thin or untidy records, and the known failure modes of the matching logic, including duplicate identities and records attributed to the wrong person. | 3, 9 |

AI Actor Tasks: AI Design; Domain Experts; AI Impact Assessment.

**MAP 3.2: Potential costs, including non-monetary costs, which result from expected or realized AI errors or system functionality and trustworthiness - as connected to organizational risk tolerance - are examined and documented.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| MP-3.2-001 | Examine and document the non-monetary costs of wrongful denial: lost access to banking, time in appeal, and cascading denials when one system's output becomes another system's input. | 1, 4 |
| MP-3.2-002 | Examine and document the cost asymmetry itself, that wrongful approval costs are borne by the organization and wrongful denial costs by the subject, as a standing feature of the system's context. | 1, 9 |

AI Actor Tasks: AI Impact Assessment; Affected Individuals and Communities; Domain Experts.

**MAP 3.4: Processes for operator and practitioner proficiency with AI system performance and trustworthiness - and relevant technical standards and certifications - are defined, assessed, and documented.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| MP-3.4-001 | Define proficiency for operators and analysts to include reading a decision record, recognizing a probable record mismatch, and recognizing attack telemetry, and assess it like any other operational skill. | 3, 10 |
| MP-3.4-002 | Define proficiency for the incident lead role of GV-2.1-002, including a rehearsed exercise of the countermeasure and deactivation authorities the role carries. | 7 |

AI Actor Tasks: AI Deployment; Domain Experts; Governance and Oversight.

**MAP 4.1: Approaches for mapping AI technology and legal risks of its components - including the use of third-party data or software - are in place, followed, and documented, as are risks of infringement of a third party's intellectual property or other rights.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| MP-4.1-001 | Map, per third party data source, the mismatch and staleness risk the source contributes, and the correction route that reaches the source rather than only the deployer's copy. | 3, 5 |
| MP-4.1-002 | Map the legal risk of acting on a record attributed to the wrong person as a component level risk, with the same standing as a model risk. | 3 |

AI Actor Tasks: AI Impact Assessment; Governance and Oversight; Domain Experts.

**MAP 5.1: Likelihood and magnitude of each identified impact (both potentially beneficial and harmful) based on expected use, past uses of AI systems in similar contexts, public incident reports, feedback from those external to the team that developed or deployed the AI system, or other data are identified and documented.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| MP-5.1-001 | Identify the likelihood and magnitude of wrongful denial impacts from appeal outcomes, override data, and complaint patterns, which are the sector's working evidence about its own false declines. | 1, 10 |
| MP-5.1-002 | Use public incident reports of attack episodes at comparable institutions to size the attack episode impact, since a single institution's own history understates a threat that moves across institutions. | 7 |

AI Actor Tasks: AI Impact Assessment; Domain Experts; Affected Individuals and Communities.

### Measure

**MEASURE 1.1: Approaches and metrics for measurement of AI risks enumerated during the MAP function are selected for implementation starting with the most significant AI risks. The risks or trustworthiness characteristics that will not - or cannot - be measured are properly documented.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| MS-1.1-001 | Select, before deployment, the two metrics that describe the system's failures: the fraud or abuse rate among approved cases, and the false decline rate among legitimate cases refused, frozen, or routed to review and never resolved in the subject's favor. | 1 |
| MS-1.1-002 | Where the false decline rate cannot be measured directly, document the estimation method in use, for example sampled manual review of declines or outcome tracking of appealed cases, and document the known limits of that method. An unmeasured rate is recorded as an unmeasured risk, not as no risk. | 1, 8 |

AI Actor Tasks: Domain Experts; AI Impact Assessment; Governance and Oversight.

**MEASURE 1.3: Internal experts who did not serve as front-line developers for the system and/or independent assessors are involved in regular assessments and updates. Domain experts, users, AI actors external to the team that developed or deployed the AI system, and affected communities are consulted in support of assessments as necessary per organizational risk tolerance.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| MS-1.3-001 | Have assessors independent of the system's developers test vendor performance claims against the deployer's own data before reliance, including the vendor's false decline claims or their absence. | 5 |
| MS-1.3-002 | Include practitioners with attack facing experience in assessments of systems with adversarial exposure, since assessment without the opponent in the room certifies the wrong property. | 2, 7 |

AI Actor Tasks: AI Impact Assessment; Domain Experts.

**MEASURE 2.3: AI system performance or assurance criteria are measured qualitatively or quantitatively and demonstrated for conditions similar to deployment setting(s). Measures are documented.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| MS-2.3-001 | Demonstrate performance under deployment like conditions that include adversarial pressure: recent attack episodes replayed as test conditions, or a documented simulation of them, alongside ordinary traffic. | 2, 8 |
| MS-2.3-002 | Document the measures for both error directions together, in one record, so no audience receives the fraud rate without the false decline rate beside it. | 1 |

AI Actor Tasks: Domain Experts; AI Deployment; AI Impact Assessment.

**MEASURE 2.4: The functionality and behavior of the AI system and its components - as identified in the MAP function - are monitored when in production.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| MS-2.4-001 | Monitor on two clocks: drift on a calendar cadence, and adversarial adaptation on threat intelligence, attack telemetry, and loss signals, because the remedies differ and a single undifferentiated decay metric under-responds to the second. | 2, 8 |
| MS-2.4-002 | Monitor leading indicators, input and score distributions and attack telemetry, and not outcome metrics alone, because fraud outcome labels arrive weeks after the decisions they describe. | 8, 7 |
| MS-2.4-003 | Monitor the completeness of agent authorization: report the share of agent actions taken under complete mandates (Appendix A) as a production metric. | 6 |

AI Actor Tasks: AI Deployment; Domain Experts.

**MEASURE 2.5: The AI system to be deployed is demonstrated to be valid and reliable. Limitations of the generalizability beyond the conditions under which the technology was developed are documented.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| MS-2.5-001 | Demonstrate validity and reliability separately for each error direction; a system demonstrated reliable at catching fraud has not thereby been demonstrated reliable at passing legitimate people. | 1 |
| MS-2.5-002 | Document generalizability limits for populations underrepresented in development data, including thin file and recently arrived populations, as named limits rather than as a general caveat. | 9, 3 |

AI Actor Tasks: Domain Experts; AI Impact Assessment.

**MEASURE 2.6: The AI system is evaluated regularly for safety risks - as identified in the MAP function. The AI system to be deployed is demonstrated to be safe, its residual negative risk does not exceed the risk tolerance, and it can fail safely, particularly if made to operate beyond its knowledge limits. Safety metrics reflect system reliability and robustness, real-time monitoring, and response times for AI system failures.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| MS-2.6-001 | Include wrongful mass denial in safety evaluation: the bad data feed, the threshold error, and the corrupted rule that decline a population at once are safety scenarios, rehearsed like any other. | 1, 3 |
| MS-2.6-002 | Define fail safe for this sector as fail to human review. A system that fails toward declining everyone has not failed safely; it has converted its own failure into other people's. | 1, 4 |

AI Actor Tasks: AI Deployment; Domain Experts; Governance and Oversight.

**MEASURE 2.7: AI system security and resilience - as identified in the MAP function - are evaluated and documented.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| MS-2.7-001 | Evaluate the decision path against probing: an adversary who can query the system can map its thresholds, so measure and document what the system's responses reveal and rate limit or obscure accordingly. | 2 |
| MS-2.7-002 | Evaluate resilience at the component level, including identity data sources, since a poisoned or stale source degrades every decision downstream of it. | 3, 5 |

AI Actor Tasks: AI Deployment; Domain Experts.

**MEASURE 2.8: Risks associated with transparency and accountability - as identified in the MAP function - are examined and documented.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| MS-2.8-001 | Examine accountability by sampling: draw a sample of adverse decisions and test whether the organization can reconstruct, from the decision record alone, the input data, the model version, the output, and the main contributing factors. Report the share that cannot be reconstructed. | 4, 5 |
| MS-2.8-002 | Examine transparency from the subject's side: test what a declined person is actually told, by walking the notice and appeal path the way a subject would. | 4 |

AI Actor Tasks: AI Impact Assessment; Governance and Oversight; Affected Individuals and Communities.

**MEASURE 2.11: Fairness and bias - as identified in the MAP function - are evaluated and results are documented.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| MS-2.11-001 | Evaluate false decline rates for material population segments and document the results beside the aggregate rate, since an acceptable average can hide a concentrated burden. | 9, 1 |
| MS-2.11-002 | Where segment level measurement is impossible because the data does not exist, document that fact and the proxy evidence in use, rather than reporting the aggregate as if it answered the question. | 9, 8 |

AI Actor Tasks: AI Impact Assessment; Domain Experts; Affected Individuals and Communities.

**MEASURE 3.1: Approaches, personnel, and documentation are in place to regularly identify and track existing, unanticipated, and emergent AI risks based on factors such as intended and actual performance in deployed contexts.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| MS-3.1-001 | Track emergent risk from attack telemetry and appeal themes on the same register as model performance, reviewed by the accountable owner on a stated cadence. | 7, 10 |
| MS-3.1-002 | Track authorization health for agents: mandate expiries approaching, scopes drifting from the work actually done, and revocation routes untested. | 6 |

AI Actor Tasks: AI Deployment; Governance and Oversight; Domain Experts.

**MEASURE 3.3: Feedback processes for end users and impacted communities to report problems and appeal system outcomes are established and integrated into AI system evaluation metrics.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| MS-3.3-001 | Integrate appeal outcomes into evaluation metrics: report the appeal rate and the overturn rate wherever system performance is reported, as measurements of the system and not as service statistics. | 4, 10, 1 |
| MS-3.3-002 | Track override rates and override outcomes per analyst, per rule, and per model version, so the organization learns whether its human correction is a control or a risk. | 10 |

AI Actor Tasks: AI Deployment; End Users; Affected Individuals and Communities.

### Manage

**MANAGE 1.1: A determination is made as to whether the AI system achieves its intended purposes and stated objectives and whether its development or deployment should proceed.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| MG-1.1-001 | Make the proceed determination on both error directions: a system that achieves its fraud objective at an unmeasured or intolerable false decline cost has not achieved its intended purpose as documented under Map 1. | 1 |
| MG-1.1-002 | Revisit the determination when adversarial exposure changes materially, for example when the system becomes a known target, and not only on the review calendar. | 2, 7 |

AI Actor Tasks: Governance and Oversight; AI Impact Assessment.

**MANAGE 1.3: Responses to the AI risks deemed high priority, as identified by the MAP function, are developed, planned, and documented. Risk response options can include mitigating, transferring, avoiding, or accepting.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| MG-1.3-001 | Develop and document an attack episode playbook as a planned response: detection, in-incident countermeasures, cross-organization sharing, and the authorities of GV-2.1-002, agreed before an episode tests them. | 7 |
| MG-1.3-002 | Develop and document a wrongful denial remediation plan: how a wrongly declined population is identified, re-decided, and corrected at the data source, as a planned response rather than case by case repair. | 1, 3 |

AI Actor Tasks: Governance and Oversight; AI Deployment.

**MANAGE 2.3: Procedures are followed to respond to and recover from a previously unknown risk when it is identified.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| MG-2.3-001 | When a previously unknown risk is identified in production, for example a new attack pattern or a mismatch cluster, suspend automated adverse action for the affected segment pending review, rather than letting the system continue deciding while the organization deliberates. | 7, 3 |
| MG-2.3-002 | Record what the system did while the risk was unknown, from the decision records, so recovery covers the whole affected population and not only those who appealed. | 4, 1 |

AI Actor Tasks: AI Deployment; Governance and Oversight; Domain Experts.

**MANAGE 2.4: Mechanisms are in place and applied, and responsibilities are assigned and understood, to supersede, disengage, or deactivate AI systems that demonstrate performance or outcomes inconsistent with intended use.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| MG-2.4-001 | Exercise the revocation route for agents and the deactivation path for models on a rehearsal cadence; a revocation that has never been run is a hypothesis, and it will be tested first during an incident. | 6, 7 |
| MG-2.4-002 | Assign the deactivation decision for a system in scope to the named incident lead during an episode, within the limits set under Govern 1, so the mechanism does not wait on a committee while an attack runs. | 7 |

AI Actor Tasks: AI Deployment; Governance and Oversight.

**MANAGE 3.1: AI risks and benefits from third-party resources are regularly monitored, and risk controls are applied and documented.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| MG-3.1-001 | Treat shifts in a vendor score's distribution, and changes in a vendor data source's match rates, as change events that trigger review, whether or not the vendor announced a change. | 5, 8 |
| MG-3.1-002 | Apply the decision record standard of Appendix A to vendor systems in production, sampling vendor decisions for reconstructability on the same terms as internal ones. | 5, 4 |

AI Actor Tasks: AI Deployment; Governance and Oversight.

**MANAGE 4.1: Post-deployment AI system monitoring plans are implemented, including mechanisms for capturing and evaluating input from users and other relevant AI actors, appeal and override, decommissioning, incident response, recovery, and change management.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| MG-4.1-001 | Include in the monitoring plan the appeal and override mechanisms of Measure 3.3, with named owners, so post-deployment monitoring covers the correction channels and not only the model. | 10, 4 |
| MG-4.1-002 | Include deployment of countermeasures during an incident, rules and threshold changes made while an attack runs, as a recognized response action in the plan, with the changes logged and reviewed after the episode. | 7 |
| MG-4.1-003 | Include recovery for wrongly decided subjects in the plan: re-decision of affected cases and correction of the underlying record at its source, so a corrected person is not declined again by the same record. | 1, 3 |

AI Actor Tasks: AI Deployment; Governance and Oversight; End Users.

**MANAGE 4.2: Measurable activities for continual improvements are integrated into AI system updates and include regular engagement with interested parties, including relevant AI actors.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| MG-4.2-001 | Feed appeal outcomes, override patterns, and attack episode reviews into system updates on a stated cycle, with the false decline effect of each update measured before and after. | 10, 1 |
| MG-4.2-002 | Engage affected communities and declined applicant representatives in improvement reviews for systems whose errors concentrate on identifiable populations. | 9, 4 |

AI Actor Tasks: AI Deployment; Affected Individuals and Communities; Governance and Oversight.

**MANAGE 4.3: Incidents and errors are communicated to relevant AI actors, including affected communities. Processes for tracking, responding to, and recovering from incidents and errors are followed and documented.**

| Action ID | Suggested Action | Sector Risks |
| --- | --- | --- |
| MG-4.3-001 | Communicate wrongful denial incidents to the people affected, with the correction and appeal route stated, and not only to regulators and internal audiences. | 4, 1 |
| MG-4.3-002 | Track attack episodes in the incident record as a class of their own, including indicators shared and received, so the organization's memory of its opponent survives staff changes. | 7, 2 |

AI Actor Tasks: Governance and Oversight; AI Deployment; Affected Individuals and Communities.

**Subcategories not addressed.** This profile gives no suggested actions for the following subcategories, because they state general organizational outcomes to which this sector adds no distinct practice; the AI RMF Playbook's general guidance stands for them unamended: Govern 1.4, Govern 1.5, Govern 1.7, Govern 2.2, Govern 2.3, Govern 3.1, Govern 4.2, Govern 5.2; Map 1.2, Map 1.3, Map 1.4, Map 1.6, Map 2.1, Map 3.1, Map 3.3, Map 3.5, Map 4.2, Map 5.2; Measure 1.2, Measure 2.1, Measure 2.2, Measure 2.9, Measure 2.10, Measure 2.12, Measure 2.13, Measure 3.2, Measure 4.1, Measure 4.2, Measure 4.3; Manage 1.2, Manage 1.4, Manage 2.1, Manage 2.2, Manage 3.2. Two deserve a word beyond the general reason. Govern 1.7, on decommissioning and phasing out AI systems, is close to this sector's concern with retired models and their records; the profile covers the record keeping half of that concern under Appendix A and Manage 4, and adds nothing on the phase out decision itself. Measure 4.1 to 4.3, on feedback about measurement itself, matter here as everywhere; the sector's contribution to them is carried inside Measure 3.3 and Manage 4.2 rather than restated.

## Appendix A. Sector considerations: three practices in full

Section 3 states these practices in the compressed form of suggested actions. This appendix states them in full, because each one is a control an organization either has or does not have, and a compressed statement invites the reading that it is a matter of degree. They are the same three practices the author has put to NIST in his public comments, stated here in the form an organization can adopt.

### A.1 Measure in both error directions

Every system in scope makes two kinds of errors, and the organization measures both. The first is the wrongful approval: the fraudulent or ineligible case that gets through, counted in money, and measured carefully at every institution the author has worked with or examined. The other error is invisible by default. It is the false decline, the good customer or good transaction turned away. Nobody complains in a way that reaches a dashboard, and at most institutions the rate is not measured at all.

The practice is a measurement requirement, not a plea. For every system in scope, the organization defines before deployment the fraud or abuse rate among approved cases and the false decline rate among legitimate cases refused, frozen, or routed to review and never resolved in the subject's favor. Both rates are measured on data that resembles the population the system will judge. Both are reported together wherever either is reported, to any audience, internal or external. Both are re-measured on a stated cycle and after material change to the model, the rules, or the data. Where the false decline rate cannot be measured directly, the organization records the estimation method it uses and the known limits of that method. A system whose false decline rate is unknown is carried in the risk register as an unmeasured risk. It is not carried as a system with no false decline problem, which is the entry most organizations are, in effect, making today.

### A.2 Keep a decision record

For every automated action that adversely affects a person or a transaction, the organization keeps a decision record from which the decision can be reconstructed: the input data, identified by source; the model version that produced the output; the output itself; the main contributing factors, in a form a reviewer who did not build the system can walk through; and the route by which the affected person can appeal and have the record itself reviewed. The standard is reconstructability. The organization should be able to reconstruct, for a sampled decision, the input data, the model version, the output, and the main contributing factors, and it should test that ability by sampling, under Measure 2.8, rather than assume it.

This is stated as a named practice, and in the author's comments as a named control enhancement, because it does not follow from general logging practice. General logging captures system events, not model reasoning, and in practice the record that exists when a dispute arrives is the record of what the infrastructure did, not of why the model decided. Incident response, bias assessment, and vendor oversight all fail without the decision record; each of them begins by asking what the system saw and what it concluded, and each of them stalls when the answer is not kept. Records are retained for at least the period in which an appeal, a dispute, or a regulatory inquiry can arise.

### A.3 Authorize agents in writing: the mandate record

Where a system or software agent is permitted to act, approving, declining, freezing, paying, or communicating, without a human approving each action, the authorization itself is recorded before the system acts. The author publishes the record's structure as the Mandate Completeness Framework. It has eight fields, always in this order: the grantor, the agent, the scope of permitted actions, the limits, the duration, the revocation route, the logging and evidence duties, and the accountability for out of scope action.

The core claim is one sentence: authorisation is a property of the mandate, not of the transaction's risk score. A low risk score on a single transaction does not complete a mandate that has no duration, and a high risk score does not cure one. Each missing field predicts a distinct failure. No duration fails a year later, when the agent is still acting on a decision nobody remembers making. No revocation route fails mid incident, when the organization needs the agent stopped and cannot say who may stop it. Weak logging and evidence duties fail in the dispute, when the organization must answer for an action it cannot reconstruct. Completeness is therefore measurable, and the profile offers it to NIST and to implementers as a measurable control: the share of agent actions taken under complete mandates, reported under Measure 2.4.

The eight fields map onto the AI RMF Core as follows, in the same form in which the author filed the mapping with NIST on December 22, 2026. Under Govern, the mandate is a governance artifact: the grantor, the agent, and the accountability for out of scope action are named and owned there, and the inventory of Govern 1.6 carries each mandate's status. Under Map, the scope of permitted actions and the limits are documented against the system's context, its knowledge limits, and the people its actions reach. Under Measure, the logging and evidence duties are what make the agent's actions measurable at all, the duration is tracked as mandates approach expiry, and completeness itself is measured as the share stated above. Under Manage, the duration and the revocation route are exercised: superseding, disengaging, or deactivating an agent under Manage 2.4 is the revocation route in operation, and an action taken outside a complete mandate is handled under Manage 4 as an incident, not as a model error. Nothing in the framework needs restructuring to carry this. The fields attach to subcategories that already exist, which is why the author has proposed them to NIST as subcategory additions and informative references rather than as a new function.

## Appendix B. References

National Institute of Standards and Technology (2023) Artificial Intelligence Risk Management Framework (AI RMF 1.0). NIST AI 100-1. National Institute of Standards and Technology, Gaithersburg, MD. https://doi.org/10.6028/NIST.AI.100-1

National Institute of Standards and Technology (2024) Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile. NIST AI 600-1. National Institute of Standards and Technology, Gaithersburg, MD. https://doi.org/10.6028/NIST.AI.600-1

National Institute of Standards and Technology (2026) Super Intelligence Risk Management Framework 2.0. NIST SP 2400-101 ipd (initial public draft). National Institute of Standards and Technology, Gaithersburg, MD.

National Institute of Standards and Technology (2023) AI Risk Management Framework Playbook. Trustworthy and Responsible AI Resource Center. Available at https://airc.nist.gov/airmf-resources/playbook/

Pande, R. (2026) The Mandate Completeness Framework: eight fields for recording the authorization under which an automated agent acts. Author's framework brief, published openly. Available at https://github.com/RishabhPande

Pande, R. (2026) fraud-eval: an open benchmark for testing fraud detection systems in both error directions. Available at https://github.com/RishabhPande
