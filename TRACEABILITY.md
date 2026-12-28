<!--
SPDX-FileCopyrightText: 2026 Paolo Ungari and contributors
SPDX-License-Identifier: CC-BY-SA-4.0
-->

# Traceability of the Eiraman Guide v1.0-rc

This table maps every row assigned to the Guide (level G) in the coverage table of the Italian specification 0.3 to the section and paragraph of `EIRAMAN-GUIDE.md` that carries it. Paragraphs are identified by their bold lead-in label; a note in parentheses names the item or sentence. Rows that the coverage table marks as internal duplicates are mapped to the paragraph that consolidates them, and the note says so. Each row appears exactly once.

The coverage table was updated after the Author's ratification of 25 November 2026 (PA-1 C, PA-2 C, PA-6 B). The Digital Seniority catalogue rules, the phase playbooks, the test practices and the requirements per adoption level moved into the Guide (§7.1, §8.1, §9.1, §14.1). Rows that held a value were split: the mechanism is mapped here, and the value went to the Extended Framework as Guidance.

From 1.0.0-rc.2, paragraphs added or changed by an RFC have their own rows, listed after the coverage rows and marked with the RFC number. Their note says whether the paragraph is normative (N) or descriptive (D) and which coverage row it changes. The coverage rows stay as they are; only R002 follows the version label.

| Row | Guide section | Paragraph |
|---|---|---|
| R001 | Title block | The Eiraman Guide |
| R002 | Title block | Version 1.0.0-rc.10 |
| R003 | Title block | Status |
| R004 | §0 About this Guide | Normative language |
| R005 | §0 About this Guide | Values and Guidance |
| R006 | §0 About this Guide | Implementation |
| R007 | §1 Eiraman definition | Definition |
| R008 | §2 Eiraman theory | Why Eiraman exists |
| R009 | §1 Eiraman definition | Planning and many models |
| R010 | §2 Eiraman theory | Management applied to AI |
| R011 | §2 Eiraman theory | Management applied to AI (list of twelve transpositions; CR-048 checked the count against the Guide) |
| R012 | §1 Eiraman definition | Method |
| R013a | §1 Eiraman definition | Development Environment |
| R013b | §1 Eiraman definition | Local and external boundary |
| R014 | §1 Eiraman definition | Projects |
| R015 | §15 Conformance, partial application and feedback | Conformance |
| R016 | §3 Context principles | Specialist competence lives in Role Profiles, not in every project |
| R017 | §3 Context principles | Human as a Manager acts up front |
| R018 | §3 Context principles | Some uses are excluded |
| R020 | §2 Eiraman theory | Two differences between people and machines |
| R021a | §9 Commitments and artifacts | Two results, accepted separately |
| R022 | §4 Accountabilities | Human Manager (opening sentence) |
| R023 | §4 Accountabilities | Human Manager (list of duties) |
| R024 | §4 Accountabilities | AI Coordinator |
| R025 | §4 Accountabilities | Specialist AI roles |
| R026 | §4 Accountabilities | Process reviewer |
| R027 | §4 Accountabilities | Maintainers |
| R028 | §4 Accountabilities | Internal accountability |
| R029 | §4 Accountabilities | Liability towards third parties |
| R031 | §5 3D escalation: Deny, Delegate, Do | Deny |
| R032 | §5 3D escalation: Deny, Delegate, Do | Delegate |
| R034 | §5 3D escalation: Deny, Delegate, Do | Do |
| R035 | §14.2 Moving between levels and classes | Automatic downgrade (consolidated with R201; §5 Do cross-refers) |
| R036 | §5 3D escalation: Deny, Delegate, Do | In doubt, one-way |
| R037 | §5 3D escalation: Deny, Delegate, Do | Content of a Do |
| R038 | §5 3D escalation: Deny, Delegate, Do | Changing a Decision |
| R039 | §5 3D escalation: Deny, Delegate, Do | E1 · Reserved matters |
| R040 | §5 3D escalation: Deny, Delegate, Do | E2 · Reversibility |
| R041 | §5 3D escalation: Deny, Delegate, Do | E3 · Micro-decisions |
| R042 | §5 3D escalation: Deny, Delegate, Do | E4 · Classifier |
| R043 | §5 3D escalation: Deny, Delegate, Do | E5 · Drift budget |
| R044a | §5 3D escalation: Deny, Delegate, Do | E6 · Measurement |
| R044b | §5 3D escalation: Deny, Delegate, Do | E6 · Calibration |
| R045 | §5 3D escalation: Deny, Delegate, Do | Silence never approves a Do |
| R046 | §5 3D escalation: Deny, Delegate, Do | Urgent containment |
| R048 | §6 Competition and independent verification | Rationale |
| R049 | §6 Competition and independent verification | Generate and select |
| R050 | §6 Competition and independent verification | K1 · Reliable selector |
| R051 | §6 Competition and independent verification | K2 · Diversity |
| R052a | §6 Competition and independent verification | K3 · Number of candidates |
| R053 | §6 Competition and independent verification | K4 · Learn from the losers |
| R054 | §6 Competition and independent verification | K5 · Hidden criteria |
| R055 | §6 Competition and independent verification | K6 · Measure the mechanism |
| R056 | §6 Competition and independent verification | K7 · Lowest rollback cost |
| R057 | §6 Competition and independent verification | K8 · High divergence |
| R058 | §6 Competition and independent verification | K9 · Recurring divergence |
| R059 | §6 Competition and independent verification | Independence of verification |
| R060 | §6 Competition and independent verification | Security and personal data (PA-6 B; CR-048: the sentence that the level of independence is recorded in every case removed; it is in Independence of verification) |
| R061 | §7 AI Squads and Digital Seniority | Role tiers |
| R062 | §7 AI Squads and Digital Seniority | Role tiers (High, Middle, Low tier items) |
| R064 | §6 Competition and independent verification | Independence of verification (SHOULD sentence; consolidated with R059) |
| R066a | §7 AI Squads and Digital Seniority | Unit Cost |
| R067 | §7 AI Squads and Digital Seniority | Digital Seniority |
| R068a | §7 AI Squads and Digital Seniority | Digital Seniority (SD1–SD5 table) |
| R069a | §7.1 Digital Seniority catalogue | Catalogue |
| R070a | §7.1 Digital Seniority catalogue | Fallback |
| R071 | §7.1 Digital Seniority catalogue | Team participation |
| R072 | §6 Competition and independent verification | Seniority of the verifier |
| R073a | §7.1 Digital Seniority catalogue | Promotion and reduction |
| R074 | §7.1 Digital Seniority catalogue | Cost per level |
| R075 | §7 AI Squads and Digital Seniority | No Sprints or human timeboxes |
| R076 | §7 AI Squads and Digital Seniority | One team per Work Package; One AI Scrum Master per team; Shared context, except for the unit tester |
| R077a | §7 AI Squads and Digital Seniority | Competing teams |
| R078 | §7 AI Squads and Digital Seniority | The AI Coordinator as Scrum of Scrums (CR-048: the closure of a Wave refers to §8 Wave, where the rule is stated) |
| R079 | §7 AI Squads and Digital Seniority | Retrospective |
| R080 | §7 AI Squads and Digital Seniority | Tolerance (Decision change consolidated with R038) |
| R081 | §7 AI Squads and Digital Seniority | Flexible Decisions |
| R082 | §9 Commitments and artifacts | Vision |
| R083 | §9 Commitments and artifacts | Principles |
| R084 | §9 Commitments and artifacts | Success criteria |
| R085 | §9 Commitments and artifacts | Decisions |
| R086 | §9 Commitments and artifacts | Decision record |
| R087 | §9 Commitments and artifacts | Open points |
| R088 | §9 Commitments and artifacts | Stop criteria |
| R089 | §8 Lifecycle and events | Five phases, one set of rules |
| R090a | §8 Lifecycle and events | Phases and decisions |
| R090b | §8.1 Phase playbooks | Who works in each phase |
| R091b | §8 Lifecycle and events | Parallelism |
| R092 | §14.1 Requirements per adoption level | Level 2 · Method (operation item; consolidated with R197a) |
| R093 | §14.1 Requirements per adoption level | Error budget |
| R094 | §8 Lifecycle and events | Discovery as Design Thinking between models |
| R095 | §8 Lifecycle and events | Divergence |
| R096 | §8 Lifecycle and events | Gates |
| R097 | §8 Lifecycle and events | Convergence |
| R098 | §8 Lifecycle and events | Convergence (last sentence; consolidated with R090a) |
| R099 | §8.1 Phase playbooks | Proof of concept and MVP |
| R100 | §8.1 Phase playbooks | Design and planning |
| R101a | §8 Lifecycle and events | Phases and decisions (Design and planning item; consolidated with R083) |
| R101b | §8.1 Phase playbooks | Design and planning (last sentence) |
| R102a | §8 Lifecycle and events | Wave |
| R103 | §8 Lifecycle and events | Governance cycle |
| R104 | §8 Lifecycle and events | Expired cycle |
| R105a | §8 Lifecycle and events | Escalation load |
| R106b | §8 Lifecycle and events | Declared and observed values |
| R107 | §10 Composable architecture | Component contract |
| R108 | §9 Commitments and artifacts | Work Package record |
| R109 | §9 Commitments and artifacts | Final account |
| R110 | §9 Commitments and artifacts | Definition of ready |
| R111 | §9 Commitments and artifacts | Definition of done |
| R112a | §9 Commitments and artifacts | Dissent or missing proof |
| R112b | §9.1 Test practices | Test levels |
| R113a | §9 Commitments and artifacts | Deterministic anchors |
| R113b | §14.1 Requirements per adoption level | Level 2 · Method (dynamic scanning item; consolidated with R197a) |
| R114 | §9.1 Test practices | DevSecOps practices |
| R115 | §9.1 Test practices | Test types |
| R116 | §9.1 Test practices | Who supervises tests |
| R117 | §10 Composable architecture | Order of construction |
| R118 | §10 Composable architecture | Backbone |
| R119 | §10 Composable architecture | Brain |
| R120 | §10 Composable architecture | Limbs and Senses |
| R121 | §10 Composable architecture | Hairs |
| R122 | §9 Commitments and artifacts | Product Backlog |
| R124 | §11 Environment, execution and agent security | Project opening |
| R125 | §11 Environment, execution and agent security | Executions |
| R126 | §11 Environment, execution and agent security | Resumption |
| R127a | §11 Environment, execution and agent security | Security Risk Posture |
| R128 | §11 Environment, execution and agent security | Agents section |
| R129 | §11 Environment, execution and agent security | Untrusted tasks (CR-048: the Do for an irreversible action is stated in the Agents section, which this paragraph refers to) |
| R130 | §11 Environment, execution and agent security | Hostile-input test |
| R131 | §11 Environment, execution and agent security | Run traceability |
| R132 | §11 Environment, execution and agent security | Data classes per provider |
| R133 | §11 Environment, execution and agent security | Delegation of data |
| R134 | §12 Writing for the Human Manager | Three layers of documentation |
| R135 | §12 Writing for the Human Manager | Business language |
| R136 | §12 Writing for the Human Manager | Four questions first |
| R137 | §12 Writing for the Human Manager | Changes first |
| R138a | §12 Writing for the Human Manager | Length limits |
| R139 | §12 Writing for the Human Manager | Outcomes, not procedures |
| R140 | §12 Writing for the Human Manager | Evidence |
| R141a | §12 Writing for the Human Manager | Comprehension test |
| R142 | §14.1 Requirements per adoption level | Release documents (last sentence) |
| R143 | §12 Writing for the Human Manager | Bad news first |
| R144 | §12 Writing for the Human Manager | Completeness check |
| R145 | §12 Writing for the Human Manager | Third-party evidence pack (CR-048: the pack at level 2 is required in §14.1 Level 2 · Method, which §12 refers to) |
| R146 | §12 Writing for the Human Manager | Qualified templates |
| R147 | §14.1 Requirements per adoption level | Release documents |
| R149 | §12 Writing for the Human Manager | Cost report |
| R150 | §12 Writing for the Human Manager | Percentages |
| R152a | §9 Commitments and artifacts | High Level Architectural View (CR-048: the Do for a change that adds an external service is stated in §5 Do, which §9 refers to) |
| R155 | §9 Commitments and artifacts | Product Backlog (consolidated with R122) |
| R157 | §9 Commitments and artifacts | Log Tracker |
| R159 | §9 Commitments and artifacts | Shape of control artifacts |
| R161 | §13 Role Profiles | Minimum content (item 1) |
| R162 | §13 Role Profiles | Minimum content (item 2) |
| R163 | §13 Role Profiles | Minimum content (item 3) |
| R164 | §13 Role Profiles | Minimum content (item 4) |
| R166 | §13 Role Profiles | Minimum content (item 5) |
| R167 | §13 Role Profiles | Minimum content (item 6) |
| R175 | §13 Role Profiles | Publication |
| R184 | §14 Applicability: classes, levels and the gate | Principle (CR-048: every project has a class: the rule is stated in Project classes, which this paragraph refers to) |
| R185 | §14 Applicability: classes, levels and the gate | Project classes |
| R186a | §14 Applicability: classes, levels and the gate | Out of scope at any level |
| R187 | §14 Applicability: classes, levels and the gate | Applicability gate |
| R189 | §14 Applicability: classes, levels and the gate | Legal advice |
| R190 | §14.1 Requirements per adoption level | Cumulative requirements |
| R191 | §14.1 Requirements per adoption level | Level 0 · Method |
| R192 | §14.1 Requirements per adoption level | Level 0 · Organisation |
| R193 | §14.1 Requirements per adoption level | Level 0 · Evidence |
| R194a | §14.1 Requirements per adoption level | Level 1 · Method |
| R195 | §14.1 Requirements per adoption level | Level 1 · Organisation |
| R196 | §14.1 Requirements per adoption level | Level 1 · Evidence |
| R197a | §14.1 Requirements per adoption level | Level 2 · Method |
| R198a | §14.1 Requirements per adoption level | Level 2 · Organisation |
| R199 | §14.1 Requirements per adoption level | Level 2 · Evidence |
| R200 | §14.2 Moving between levels and classes | Moving up |
| R201 | §14.2 Moving between levels and classes | Automatic downgrade |
| R202 | §14.2 Moving between levels and classes | Class change (CR-048: the informative mode refers to E5 and the Do list of §5, where it is stated once) |
| R207 | §9 Commitments and artifacts | Project record |
| R208 | §9 Commitments and artifacts | Two links |
| R209 | §15 Conformance, partial application and feedback | Partial application |
| R210a | §14 Applicability: classes, levels and the gate | Deliverables (consolidated with R184) |
| R211 | §15 Conformance, partial application and feedback | Incorporable components |
| R212 | §15 Conformance, partial application and feedback | Observation |
| R213 | §15 Conformance, partial application and feedback | Proposal |
| R214 | §15 Conformance, partial application and feedback | Adoption |
| R219 | §16 End note | Version history |
| R220 | §16 End note | Version history |
| R221 | §16 End note | Version history |
| R222 | §16 End note | Acknowledgements |

## Rows added by RFC 0001

Paragraphs added or changed by [RFC 0001](rfcs/0001-context-blinding-discovery.md) in 1.0.0-rc.2.

| Row | Guide section | Paragraph |
|---|---|---|
| RFC0001-01 | §3 Context principles | Context Consistency and Independence (RFC 0001, N; with the opening sentence, now "Four principles") |
| RFC0001-02 | §4 Accountabilities | AI Reviewer (RFC 0001, N; extends R026, which is unchanged; CR-048: hard blinding of the AI Reviewer is stated in §7 Hard blinding, which §4 refers to) |
| RFC0001-03 | §4 Accountabilities | Suggestions of the AI Reviewer (RFC 0001, N) |
| RFC0001-04 | §7 AI Squads and Digital Seniority | A new agent for every Work Package (RFC 0001, N; Work Package handover abstract) |
| RFC0001-05 | §7 AI Squads and Digital Seniority | Shared context, except for the unit tester (RFC 0001, N; changes R076: shared context within one Work Package) |
| RFC0001-06 | §7 AI Squads and Digital Seniority | Agent blinding (RFC 0001, D) |
| RFC0001-07 | §7 AI Squads and Digital Seniority | Hard blinding (RFC 0001, N) |
| RFC0001-08 | §7 AI Squads and Digital Seniority | Soft blinding (RFC 0001, N; context RACI) |
| RFC0001-09 | §8 Lifecycle and events | Discovery at every start (RFC 0001, N) |
| RFC0001-10 | §8 Lifecycle and events | Discovery group (RFC 0001, N) |
| RFC0001-11 | §8 Lifecycle and events | Business Analyst and User Personas (RFC 0001, N; PA-7 kept) |
| RFC0001-12 | §8 Lifecycle and events | Discovery executors and reviewers (RFC 0001, N; CR-048: the hard-blinding requirement of the reviewers is stated in §7 Hard blinding, which §8 refers to) |
| RFC0001-13 | §8 Lifecycle and events | Convergence (RFC 0001, N; replaces the rule of R097, keeps R098; CR-048: the judge's hard blinding is stated in §7 Hard blinding, which §8 refers to) |
| RFC0001-14 | §8 Lifecycle and events | Discovery report (RFC 0001, N) |
| RFC0001-15 | §8 Lifecycle and events | Design and planning as a Work Package (RFC 0001, N) |
| RFC0001-16 | §8.1 Phase playbooks | Who works in each phase (RFC 0001, D; changes R090b: Discovery and Design and planning items) |
| RFC0001-17 | §8.1 Phase playbooks | Roles in the Discovery group (RFC 0001, D) |
| RFC0001-18 | §8.1 Phase playbooks | Discovery procedure (RFC 0001, D) |
| RFC0001-19 | §9 Commitments and artifacts | Work Package record (RFC 0001, N; changes R108: context RACI and handover abstract) |
| RFC0001-20 | §9.1 Test practices | Test types (RFC 0001, D; changes R115: simulated-user tests by User Personas; R116 unchanged) |
| RFC0001-21 | §8 Lifecycle and events | Phases and decisions (RFC 0001, N; changes R090a and R101a: first draft of Scope Management, refined in Design and planning; approvals unchanged) |

## Rows added by RFC 0003

Paragraphs added or changed by [RFC 0003](rfcs/0003-critical-review-corrections.md) in 1.0.0-rc.3. The coverage rows and the rows of RFC 0001 stay as they are. Where a paragraph already has a row of RFC 0001, the note names it; the row RFC0003-20 supersedes the note of RFC0001-20, since Test types now carries key words. The coverage rows of the other paragraphs are not named here.

| Row | Guide section | Paragraph |
|---|---|---|
| RFC0003-01 | §2 Eiraman theory | Management applied to AI (RFC 0003, D; changes R011: the list has eleven transpositions) |
| RFC0003-02 | §5 3D escalation: Deny, Delegate, Do | Do (RFC 0003, N; new item on external services and data leaving the organisation) |
| RFC0003-03 | §5 3D escalation: Deny, Delegate, Do | E5 · Drift budget (RFC 0003, N; unit of the budget, class changes as an item of their own) |
| RFC0003-04 | §5 3D escalation: Deny, Delegate, Do | E6 · Measurement (RFC 0003, N; estimates reported with sample and confidence interval) |
| RFC0003-05 | §6 Competition and independent verification | K6 · Measure the mechanism (RFC 0003, N; values the mandate sets) |
| RFC0003-06 | §7 AI Squads and Digital Seniority | Retrospective (RFC 0003, N; limits on model changes and operational decisions) |
| RFC0003-07 | §7 AI Squads and Digital Seniority | Hard blinding (RFC 0003, N; changes RFC0001-07: the Discovery judge) |
| RFC0003-08 | §7.1 Digital Seniority catalogue | Catalogue (RFC 0003, N; the map as the maintainers' assessment) |
| RFC0003-09 | §7.1 Digital Seniority catalogue | Fallback (RFC 0003, N; share of tasks outside the catalogue reported) |
| RFC0003-10 | §7.1 Digital Seniority catalogue | Team participation (RFC 0003, N; tasks of different levels to different agents) |
| RFC0003-11 | §7.1 Digital Seniority catalogue | Promotion and reduction (RFC 0003, N; promotion at the first failure outside the catalogue; unchanged quality defined) |
| RFC0003-12 | §8 Lifecycle and events | Gates (RFC 0003, N; set by the AI Coordinator) |
| RFC0003-13 | §8 Lifecycle and events | Convergence (RFC 0003, N; changes RFC0001-13: K1 judge after the Discovery reviewers; CR-048: the judge's hard blinding is stated in §7 Hard blinding, which §8 refers to) |
| RFC0003-14 | §8 Lifecycle and events | Governance cycle (RFC 0003, N; governance share and share of tasks outside the catalogue) |
| RFC0003-15 | §8.1 Phase playbooks | Discovery procedure (RFC 0003, D; changes RFC0001-18: step Judge) |
| RFC0003-16 | §9 Commitments and artifacts | Risk Log (RFC 0003, D; new paragraph) |
| RFC0003-17 | §9 Commitments and artifacts | Manager View (RFC 0003, D; new paragraph) |
| RFC0003-18 | §9 Commitments and artifacts | High Level Architectural View (RFC 0003, N; reference to §5; CR-048: the Do for a change that adds an external service is stated in §5 Do, which §9 refers to) |
| RFC0003-19 | §9.1 Test practices | Test levels (RFC 0003, D; security and performance testing proportionate to the risk) |
| RFC0003-20 | §9.1 Test practices | Test types (RFC 0003, N; changes RFC0001-20: the test agent fixes nothing on its own, replaced rule) |
| RFC0003-21 | §10 Composable architecture | Backbone (RFC 0003, N; replaced rule: first usable path, then the whole Backbone) |
| RFC0003-22 | §10 Composable architecture | Brain (RFC 0003, N; criteria for trusted and untrusted tasks set by the mandate) |
| RFC0003-23 | §10 Composable architecture | Component contract (RFC 0003, N; reference to Backbone; CR-048: the closing sentence on the first usable path removed, it is stated in Backbone) |
| RFC0003-24 | §11 Environment, execution and agent security | Run traceability (RFC 0003, N; role of the agent) |
| RFC0003-25 | §1 Eiraman definition | Development Environment (RFC 0003, D; Human Manager in place of business owner) |
| RFC0003-26 | §14 Applicability: classes, levels and the gate | Principle (RFC 0003, N; Human Manager in place of business owner) |
| RFC0003-27 | §14 Applicability: classes, levels and the gate | Applicability gate (RFC 0003, N; Human Manager in place of business owner) |
| RFC0003-28 | §14.1 Requirements per adoption level | Level 0 · Method (RFC 0003, N; documents due at level 0) |
| RFC0003-29 | §14.1 Requirements per adoption level | Level 1 · Method (RFC 0003, N; milestone plan and Risk Log register) |
| RFC0003-30 | §14.1 Requirements per adoption level | Operational documents (RFC 0003, N; new paragraph) |

## Rows added by RFC 0004

Paragraphs added or changed by [RFC 0004](rfcs/0004-running-above-qualified-level.md) in 1.0.0-rc.4. The earlier rows stay as they are. Where a paragraph already has a row of RFC 0003, the note names it; the coverage rows of the other paragraphs are not named here.

| Row | Guide section | Paragraph |
|---|---|---|
| RFC0004-01 | §14 Applicability: classes, levels and the gate | Principle (RFC 0004, N; changes RFC0003-26: exception by decision of the Human Manager) |
| RFC0004-02 | §14.2 Moving between levels and classes | Running above the qualified level (RFC 0004, N; new paragraph) |
| RFC0004-03 | §14.2 Moving between levels and classes | Class change (RFC 0004, N; fourth option) |
| RFC0004-04 | §14.1 Requirements per adoption level | Level 0 · Organisation (RFC 0004, N; ownership of a project run under the organisation's mandate) |
| RFC0004-05 | §4 Accountabilities | Liability towards third parties (RFC 0004, N; liability for a project run under the organisation's mandate) |
| RFC0004-06 | §5 3D escalation: Deny, Delegate, Do | Deny (RFC 0004, N; limit for an admitted project and during the wait for the organisation) |
| RFC0004-07 | §5 3D escalation: Deny, Delegate, Do | Do (RFC 0004, N; changes RFC0003-02: the decision to run above the qualified level) |
| RFC0004-08 | §14 Applicability: classes, levels and the gate | Applicability gate (RFC 0004, N; changes RFC0003-27: the Security Officer assigns the class; work on test data while the organisation answers; CR-048: the gate refers to Questions for the organisation, where the permission is stated once) |
| RFC0004-09 | §14 Applicability: classes, levels and the gate | Risk profile (RFC 0004, N; new paragraph) |
| RFC0004-10 | §14 Applicability: classes, levels and the gate | Treatments (RFC 0004, N; new paragraph) |
| RFC0004-11 | §14 Applicability: classes, levels and the gate | Questions for the organisation (RFC 0004, N; new paragraph) |
| RFC0004-12 | §14 Applicability: classes, levels and the gate | Dialogue with the Human Manager (RFC 0004, N; new paragraph) |
| RFC0004-13 | §14 Applicability: classes, levels and the gate | Independence of the Security Officer (RFC 0004, N; new paragraph) |
| RFC0004-14 | §7 AI Squads and Digital Seniority | Hard blinding (RFC 0004, N; changes RFC0003-07: the Security Officer) |

Paragraphs added or changed by [RFC 0005](rfcs/0005-classification-modes.md) in 1.0.0-rc.5. The earlier rows stay as they are. Where a paragraph already has a row of RFC 0001, 0003 or 0004, the note names the latest one; the coverage rows of the other paragraphs are not named here.

| Row | Guide section | Paragraph |
|---|---|---|
| RFC0005-01 | §14 Applicability: classes, levels and the gate | Classification mode (RFC 0005, N; new paragraph) |
| RFC0005-02 | §14 Applicability: classes, levels and the gate | Principle (RFC 0005, N; changes RFC0004-01: the class stops a project in the blocking mode only; CR-048: every project has a class: the rule is stated in Project classes, which this paragraph refers to) |
| RFC0005-03 | §14 Applicability: classes, levels and the gate | Deliverables (RFC 0005, N; the example holds in the blocking mode; class recorded in the informative mode) |
| RFC0005-04 | §14 Applicability: classes, levels and the gate | Out of scope at any level (RFC 0005, N; the exclusion holds in the blocking mode) |
| RFC0005-05 | §14 Applicability: classes, levels and the gate | Out of scope in the informative mode (RFC 0005, N; new paragraph) |
| RFC0005-06 | §14 Applicability: classes, levels and the gate | Applicability gate (RFC 0005, N; changes RFC0004-08: the gate stops a project in the blocking mode only) |
| RFC0005-07 | §14 Applicability: classes, levels and the gate | Security Officer in the informative mode (RFC 0005, N; new paragraph) |
| RFC0005-08 | §14 Applicability: classes, levels and the gate | Local engines in the informative mode (RFC 0005, N; new paragraph) |
| RFC0005-09 | §3 Context principles | Some uses are excluded (RFC 0005, N; in the blocking mode only) |
| RFC0005-10 | §2 Eiraman theory | Management applied to AI (item Scope and risk management) (RFC 0005, D; changes RFC0003-01: levels limit risk or make it known) |
| RFC0005-11 | §4 Accountabilities | Internal accountability (RFC 0005, N; answer for proceeding in the informative mode) |
| RFC0005-12 | §4 Accountabilities | Liability towards third parties (RFC 0005, N; changes RFC0004-05: sentence on the informative mode; CR-048: its first clause, repeated from Internal accountability, removed) |
| RFC0005-13 | §5 3D escalation: Deny, Delegate, Do | Deny (RFC 0005, N; changes RFC0004-06: the adoption level is enforced in the blocking mode) |
| RFC0005-14 | §5 3D escalation: Deny, Delegate, Do | Do (RFC 0005, N; changes RFC0004-07: personal data, third parties and class changes in the informative mode) |
| RFC0005-15 | §9 Commitments and artifacts | Project record (RFC 0005, N; names the classification mode) |
| RFC0005-16 | §12 Writing for the Human Manager | Three layers of documentation (item Managerial) (RFC 0005, N; the Security Report in the informative mode) |
| RFC0005-17 | §12 Writing for the Human Manager | Third-party evidence pack (RFC 0005, N; mode and Security Report; CR-048: the pack at level 2 is required in §14.1 Level 2 · Method, which §12 refers to) |
| RFC0005-18 | §12 Writing for the Human Manager | Security Report (RFC 0005, N; new paragraph) |
| RFC0005-19 | §13 Role Profiles | Minimum content (item on declared limits) (RFC 0005, N; limits recorded in the informative mode) |
| RFC0005-20 | §14.2 Moving between levels and classes | Class change (RFC 0005, N; changes RFC0004-03: the Do and the drift budget in the blocking mode only; CR-048: the informative mode refers to E5 and the Do list of §5, where it is stated once) |
| RFC0005-21 | §4 Accountabilities | Human Manager (item on approvals) (RFC 0005, N; class approved in the blocking mode only) |
| RFC0005-22 | §8 Lifecycle and events | Phases and decisions (Discovery item) (RFC 0005, N; changes RFC0001-21: class approved in the blocking mode only) |
| RFC0005-23 | §14 Applicability: classes, levels and the gate | Project classes (RFC 0005, N; a case that fits no class; CR-048: it refers to Out of scope in the informative mode, where the rule is stated once) |
| RFC0005-24 | §5 3D escalation: Deny, Delegate, Do | E5 · Drift budget (RFC 0005, N; changes RFC0003-03: class changes in the informative mode) |
| RFC0005-25 | §8 Lifecycle and events | Question round (RFC 0005, N; new paragraph) |
| RFC0005-26 | §8 Lifecycle and events | Gates (RFC 0005, N; changes RFC0003-12: a gate after the question round) |
| RFC0005-27 | §8.1 Phase playbooks | Roles in the Discovery group (item User Personas) (RFC 0005, D; changes RFC0001-17: first answers in the question round) |
| RFC0005-28 | §8.1 Phase playbooks | Discovery procedure (step Questions) (RFC 0005, D; changes RFC0003-15: new step) |
| RFC0005-29 | §9 Commitments and artifacts | Shape of control artifacts (RFC 0005, N; minimum content of the level in the blocking mode) |

Paragraphs added or changed by [RFC 0006](rfcs/0006-security-measurement-self-feeding.md) in 1.0.0-rc.6. The earlier rows stay as they are.

| Row | Guide section | Paragraph |
|---|---|---|
| RFC0006-01 | §2 Eiraman theory | Why Eiraman exists (RFC 0006, D; changes R008: the managerial role extends to security; information for one's own use, blocking by default in work and organisations) |
| RFC0006-02 | §2 Eiraman theory | The method applies to itself (RFC 0006, D; new paragraph: measurement against a baseline, a method that feeds itself) |
| RFC0006-03 | §15 Conformance, partial application and feedback | Measuring the method (RFC 0006, N; new paragraph, binding those who maintain the method: baseline and equal conditions, delivery taken as it is, independence and confidentiality, hypotheses fixed before, consequences under B11) |
| RFC0006-04 | Title block | Status (RFC 0006, D; changes R003: not measured) |

Paragraphs added or changed by [RFC 0007](rfcs/0007-digital-seniority-pyramid.md) in 1.0.0-rc.7. The earlier rows stay as they are.

| Row | Guide section | Paragraph |
|---|---|---|
| RFC0007-01 | §2 Eiraman theory | Management applied to AI (items Organisation and seniority, Acceptance sampling) (RFC 0007, D; pyramid; review by samples among the practices) |
| RFC0007-02 | §2 Eiraman theory | Four differences between people and machines (items Agents' time, Communication between agents) (RFC 0007, N; two new differences; agents write in the dialect) |
| RFC0007-03 | §4 Accountabilities | AI Coordinator (RFC 0007, N; runs at the base; coordination is a procedure computed by the Tools) |
| RFC0007-04 | §4 Accountabilities | AI Reviewer (RFC 0007, N; started before the phase it watches, at events and on samples; an obligation narrowed; CR-048: hard blinding of the AI Reviewer is stated in §7 Hard blinding, which §4 refers to) |
| RFC0007-05 | §6 Competition and independent verification | Seniority of the verifier (RFC 0007, N; one SD level above; the highest level verified by the Human Manager or another provider) |
| RFC0007-06 | §6 Competition and independent verification | Review by samples (RFC 0007, N; new paragraph) |
| RFC0007-07 | §7 AI Squads and Digital Seniority | Role tiers (RFC 0007, N; pyramid; reviewers one level above) |
| RFC0007-08 | §7 AI Squads and Digital Seniority | Unit Cost (RFC 0007, N; review included) |
| RFC0007-09 | §7 AI Squads and Digital Seniority | Digital Seniority (SD table) (RFC 0007, D; levels restated by role) |
| RFC0007-10 | §7.1 Digital Seniority catalogue | Catalogue (RFC 0007, N; level of the role; type, oracle and risk class per task; ladder of promotion) |
| RFC0007-11 | §7.1 Digital Seniority catalogue | Fallback (RFC 0007, N; level of the role) |
| RFC0007-12 | §7.1 Digital Seniority catalogue | Team participation (RFC 0007, N; per run; the obligation to join at the highest level removed) |
| RFC0007-13 | §7.1 Digital Seniority catalogue | Promotion and reduction (RFC 0007, N; rare, from the recorded cause; order of action; cap) |
| RFC0007-14 | §7.1 Digital Seniority catalogue | Cost per level (RFC 0007, N; machine hours of a local engine) |
| RFC0007-15 | §7.1 Digital Seniority catalogue | Cost of errors (RFC 0007, N; new paragraph, in tokens) |
| RFC0007-16 | §7.1 Digital Seniority catalogue | Raising the level of a role (RFC 0007, N; new paragraph) |
| RFC0007-17 | §12 Writing for the Human Manager | Messages between agents (RFC 0007, N; new paragraph: the agent dialect) |
| RFC0007-18 | §14 Applicability: classes, levels and the gate | Dialogue with the Human Manager (RFC 0007, N; through the channel to the Human Manager; the AI Manager under RFC 0008) |

Paragraphs added or changed by [RFC 0008](rfcs/0008-ai-manager-proportionate-discovery.md) in 1.0.0-rc.7. The earlier rows stay as they are; where a paragraph already has a row of RFC 0007, the note names it.

| Row | Guide section | Paragraph |
|---|---|---|
| RFC0008-01 | §1 Eiraman definition | Planning and many models (RFC 0008, D; the AI Manager among the roles) |
| RFC0008-02 | §2 Eiraman theory | Management applied to AI (items Delegation, Design Thinking) (RFC 0008, D; changes RFC0007-01: the AI Manager, iterations) |
| RFC0008-03 | §2 Eiraman theory | Four differences between people and machines (item Communication between agents) (RFC 0008, N; changes RFC0007-02: human language towards people) |
| RFC0008-04 | §2 Eiraman theory | The laws of the AI Manager (RFC 0008, N; new paragraph) |
| RFC0008-05 | §3 Context principles | Human as a Manager acts up front (RFC 0008, N; the AI Manager represents the Human Manager) |
| RFC0008-06 | §4 Accountabilities | Human Manager (RFC 0008, N; approvals and Do escalations directly or through the AI Manager) |
| RFC0008-07 | §4 Accountabilities | AI Manager (RFC 0008, D; new paragraph; replaces the Interpreter of the RFC 0007 text; behaviour descriptive under D-041-H; its closing sentence, normative, binds the Tools: they attach the reports of the AI Reviewer and the Security Officer unchanged) |
| RFC0008-08 | §4 Accountabilities | Approvals in the Human Manager's stead (RFC 0008, N; new paragraph; the AI Coordinator sends; reserved items as consequences of the first law; one-way doors, D-041-E) |
| RFC0008-09 | §4 Accountabilities | Derogations of the AI Manager (RFC 0008, D; new paragraph, descriptive under D-041-H) |
| RFC0008-10 | §4 Accountabilities | AI Coordinator (RFC 0008, N; changes RFC0007-03: state for the agents, open choices, derogations) |
| RFC0008-11 | §4 Accountabilities | Process reviewer (RFC 0008, N; escalations through the AI Manager) |
| RFC0008-12 | §4 Accountabilities | Internal accountability (RFC 0008, N; changes RFC0005-11: the AI Manager answers, descriptively; the Human Manager remains accountable) |
| RFC0008-13 | §5 3D escalation: Deny, Delegate, Do | E4 · Classifier (RFC 0008, N; a Do reaches the AI Manager, D-041-E) |
| RFC0008-14 | §5 3D escalation: Deny, Delegate, Do | Do through the AI Manager (RFC 0008, N; new paragraph; one-way doors, D-041-E) |
| RFC0008-15 | §7 AI Squads and Digital Seniority | Role tiers (item Top) (RFC 0008, N; changes RFC0007-07: the AI Manager) |
| RFC0008-16 | §7 AI Squads and Digital Seniority | Digital Seniority (SD table, SD4) (RFC 0008, D; changes RFC0007-09: the AI Manager) |
| RFC0008-17 | §7 AI Squads and Digital Seniority | Agent blinding (RFC 0008, D; three positions) |
| RFC0008-18 | §7 AI Squads and Digital Seniority | Omniscience (RFC 0008, D; new paragraph, descriptive under D-041-H; CR-048: the sentence that omniscience belongs to the AI Manager only removed; it is in Agent blinding) |
| RFC0008-19 | §7 AI Squads and Digital Seniority | Retrospective (RFC 0008, N; proposals to the AI Manager as open choices) |
| RFC0008-20 | §7 AI Squads and Digital Seniority | Tolerance (RFC 0008, N; decided by the AI Manager; its key word becomes descriptive) |
| RFC0008-21 | §7.1 Digital Seniority catalogue | Promotion and reduction (RFC 0008, N; changes RFC0007-13: open choices decided by the AI Manager; the cap a value of the mandate) |
| RFC0008-22 | §7.1 Digital Seniority catalogue | Raising the level of a role (RFC 0008, N; changes RFC0007-16: decided by the AI Manager) |
| RFC0008-23 | §8 Lifecycle and events | Phases and decisions (RFC 0008, N; changes RFC0005-22: through the AI Manager; a real proof of concept; acceptance criteria) |
| RFC0008-24 | §8 Lifecycle and events | Iterations (RFC 0008, N; new paragraph; Discovery reopened after the fact, Design and proof of concept decided at the end of an iteration) |
| RFC0008-25 | §8 Lifecycle and events | Discovery group (RFC 0008, N; no minimum, roles decided by the AI Manager (D-041-B, D-041-G)) |
| RFC0008-26 | §8 Lifecycle and events | Question round (RFC 0008, N; changes RFC0005-25: through the AI Manager) |
| RFC0008-27 | §8 Lifecycle and events | Convergence (RFC 0008, N; proposed Decisions; content criteria; inputs and three outcomes of the judge; the Vision, D-041-D; «convergent with reservations» to the Human Manager) |
| RFC0008-28 | §8 Lifecycle and events | Complete design (RFC 0008, N; new paragraph: the Tools check and report; backlog review) |
| RFC0008-29 | §8 Lifecycle and events | A real proof of concept (RFC 0008, N; new paragraph) |
| RFC0008-30 | §8.1 Phase playbooks | Discovery procedure (steps Iterate, Review, Judge) (RFC 0008, D; iterations) |
| RFC0008-31 | §8.1 Phase playbooks | Proof of concept and MVP (RFC 0008, D; a minimal script that really runs) |
| RFC0008-32 | §9 Commitments and artifacts | Product Backlog (RFC 0008, N; acceptance criteria become tests) |
| RFC0008-33 | §9 Commitments and artifacts | Manager View (RFC 0008, N; written by the AI Manager) |
| RFC0008-34 | §12 Writing for the Human Manager | Three layers of documentation (item Strategic) (RFC 0008, N; approved directly or through the AI Manager) |
| RFC0008-35 | §12 Writing for the Human Manager | Messages between agents (RFC 0008, N; changes RFC0007-17: measured symbols, obligations in words) |
| RFC0008-36 | §12 Writing for the Human Manager | Writing rules (RFC 0008, N; through the AI Manager) |
| RFC0008-37 | §13 Role Profiles | Minimum content (RFC 0008, N; changes RFC0005-19: the laws of the AI Manager) |
| RFC0008-38 | §14 Applicability: classes, levels and the gate | Dialogue with the Human Manager (RFC 0008, N; changes RFC0007-18: through the AI Manager; the Tools attach the risk profile) |
| RFC0008-39 | §5 3D escalation: Deny, Delegate, Do | Do (RFC 0008, N; changes RFC0005-14: the list goes to the Human Manager through the AI Manager) |

## Rows added by CR-047

Paragraphs added or changed by change request CR-047 in 1.0.0-rc.8. The earlier rows stay as they are. Rows are numbered by the rule of CR-047; each is normative (N).

| Row | Guide section | Paragraph |
|---|---|---|
| CR047-01 | §7 AI Squads and Digital Seniority | A new agent for every Work Package (CR-047 rule 1, N; the Tools add to the order the abstracts of the packages it depends on; to the roles that do not receive the lessons register only the product files cited among the artifacts, CR-047 decision D1) |
| CR047-02 | §9 Commitments and artifacts | Work Package record (CR-047 rule 2, N; dependencies declared, or none declared explicitly; the dependency of the phase counts as declared for the phase packages the environment opens) |
| CR047-03 | §7 AI Squads and Digital Seniority | A new agent for every Work Package (CR-047 rule 3, N; abstract with fixed fields, checked by the Tools) |
| CR047-04 | §8 Lifecycle and events | Phases and decisions (CR-047 rule 4, N; abstract at every phase closure) |
| CR047-05 | §7 AI Squads and Digital Seniority | A new agent for every Work Package (CR-047 rule 5, N; lessons register, given to every role not under hard blinding or independent context and not to those roles, the Design Thinking Facilitator and the Discovery group on Discovery packages included, CR-047 decision D1) |
| CR047-06 | §6 Competition and independent verification | Review by samples (CR-047 rule 6, N; criteria before construction in the order of the builder and of the reviewer, other cases with the reviewer, undisclosed cases, negative control, the builder receives the cause recorded by the reviewer) |
| CR047-07 | §6 Competition and independent verification / §9 Commitments and artifacts | Review by samples; Work Package record (CR-047 rule 7, N; regression set and round limit) |
| CR047-08 | §11 Environment, execution and agent security | Test isolation (CR-047 rule 8, N; new paragraph; proofs run and recorded with a passed outcome, checked by the Tools, CR-047 decision D3) |
| CR047-09 | §9.1 Test practices | Test types, item Acceptance testing (CR-047 rule 9, N; use judgment goes to the Human Manager early) |
| CR047-10 | §12 Writing for the Human Manager | Messages between agents (CR-047 rule 10, N; review order of a construction Work Package with a fixed field; orders built around a fixed object name it, CR-047 decision D4) |
| CR047-11 | §8 Lifecycle and events | Phases and decisions, item Design and planning (CR-047 rule 11, N; staffing check at closure) |
| CR047-12 | §9 Commitments and artifacts | Manager View (CR-047 rule 12, N; when the AI Manager writes; every other matter goes to the Manager View) |

## Rows added by CR-057 and CR-058

Paragraphs added or changed by change requests CR-057 and CR-058 in 1.0.0-rc.9 ([RFC 0009](rfcs/0009-triage-of-findings-dependency-map.md)). The earlier rows stay as they are. Rows are numbered by change request; each is normative (N) unless marked descriptive (D).

| Row | Guide section | Paragraph |
|---|---|---|
| CR057-01 | §4 Accountabilities | Triage of findings (CR-057, N; new paragraph: one report, four choices, record, no automatic correction round, limits of the first law) |
| CR057-02 | §6 Competition and independent verification | Classes of severity (CR-057, N; new paragraph) |
| CR057-03 | §9 Commitments and artifacts | Deferred findings (CR-057, N; new paragraph; the list is visible in the Manager View) |
| CR057-04 | §9 Commitments and artifacts | Definition of done (CR-057, N; explicit exception: the AI Manager MAY have a package closed with a deferred or ignored finding, a mandatory check not passed included, by recording the choice; limits of the first law and §14 stay) |
| CR057-05 | §4 Accountabilities | AI Manager, list of what it does (CR-057, D; new item on sorting the findings) |
| CR057-06 | §9 Commitments and artifacts | Manager View (CR-057, D; carries the list of deferred findings) |
| CR057-07 | §9 Commitments and artifacts | Dissent or missing proof (CR-057, D; a choice recorded under the exception is not dissent) |
| CR057-08 | §6 Competition and independent verification | Review by samples (CR-057, D; a deferred defect becomes a permanent check when corrected, an ignored one does not) |
| CR058-01 | §9 Commitments and artifacts | Dependency map (CR-058, N; new paragraph: map, update with the code, list of impacts, completeness and consistency check) |
| CR058-02 | §4 Accountabilities | AI Coordinator (CR-058, N; two new duties: list of impacts before opening, check before closing) |
| CR058-03 | §8 Lifecycle and events / §8.1 Phase playbooks | Phases and decisions, item Design and planning; Design and planning (CR-058, D; the dependency map is among the products of Design and planning) |
| CR058-04 | §12 Writing for the Human Manager | Three layers of documentation, item Operational (CR-058, D; dependency map added) |
| CR058-05 | §14.1 Requirements per adoption level | Operational documents (CR-058, N; dependency map added to what the operational layer MUST include) |

## Rows added by CR-059

Paragraphs changed by change request CR-059 in 1.0.0-rc.9 ([RFC 0009](rfcs/0009-triage-of-findings-dependency-map.md)). The earlier rows stay as they are. Each row is normative (N) unless marked descriptive (D).

| Row | Guide section | Paragraph |
|---|---|---|
| CR059-01 | §12 Writing for the Human Manager | Messages between agents (CR-059 L7, D; a message that fails the format check is not delivered as a message: its content is kept and only the form is redone) |
| CR059-02 | §9 Commitments and artifacts | Work Package record (CR-059 L9, N; the maximum number of correction rounds is the last safeguard; the AI Manager MAY raise it only under three conditions and MUST record it) |

## Rows added by CR-061

Paragraphs changed by change request CR-061 in 1.0.0-rc.10 ([RFC 0010](rfcs/0010-what-always-reaches-the-human-manager.md)). The earlier rows stay as they are. Each row is normative (N) unless marked descriptive (D).

| Row | Guide section | Paragraph |
|---|---|---|
| CR061-01 | §4 Accountabilities | Approvals in the Human Manager's stead (CR-061, N; complete list of what always reaches the Human Manager and that the AI Manager MUST NOT decide in their stead) |
| CR061-02 | §4 Accountabilities | Human Manager, item on Do escalations and the result (CR-061, N; the Human Manager accepts or rejects the result themselves) |
| CR061-03 | §5 3D escalation: Deny, Delegate, Do | Do through the AI Manager (CR-061, D; refers to the list) |
| CR061-04 | §8 Lifecycle and events | Phases and decisions (CR-061, D; refers to the list) |
| CR061-05 | §4 Accountabilities | AI Manager (CR-061, D; the list of what it does not decide is the exception to the four laws being its only rules) |

## Count check

- G rows in the coverage table: **189** (160 in the first draft; 29 rows moved from the Extended Framework by PA-1 C and PA-6 B)
- Rows mapped above: **189**
- G rows not mapped: **0**
- Mapped rows that are not G rows: **0**
- Rows mapped more than once: **0**
- Normative (N) G rows whose paragraph lacks an RFC 2119 key word in capitals: **0** (158 N rows)
- Paragraphs with a key word that carry no normative row: **0**, besides the community-maintained notes and the paragraph Changing the method of §15, which carry RFC-process rules with no coverage row
- Rows added by RFC 0001: **21** (16 normative, 5 descriptive); every normative one has a key word in capitals
- Rows added by RFC 0003: **30** (24 normative, 6 descriptive); every normative one has a key word in capitals. The check of these rows was run for 1.0.0-rc.3 by a script written for the release, which finds each paragraph by its label and tests the key words
- Rows added by RFC 0004: **14** (14 normative, 0 descriptive); every one has a key word in capitals. The check of these rows was run for 1.0.0-rc.4 by a script written for the release, which finds each paragraph by its label and tests the key words. The full coverage check behind the result below was last run for 1.0.0-rc.2 and was not re-run for 1.0.0-rc.3 or 1.0.0-rc.4
- Rows added by RFC 0005: **29** (26 normative, 3 descriptive); every normative one has a key word in capitals. The check of these rows was run for 1.0.0-rc.5 by a script written for the release, which finds each paragraph or item by its label and tests the key words. The full coverage check behind the result below was last run for 1.0.0-rc.2 and was not re-run for 1.0.0-rc.3, 1.0.0-rc.4 or 1.0.0-rc.5
- Rows added by RFC 0006: **4** (1 normative, 3 descriptive); the normative one has key words in capitals and the descriptive ones have none. Checked for 1.0.0-rc.6 by finding each paragraph by its label and testing the key words. The full coverage check behind the result below was last run for 1.0.0-rc.2 and was not re-run for 1.0.0-rc.3 to 1.0.0-rc.6
- Rows added by RFC 0007: **18** (16 normative, 2 descriptive) and by RFC 0008: **39** (30 normative, 9 descriptive; the descriptive row of the AI Manager carries one normative closing sentence that binds the Tools); every normative one has a key word in capitals and the descriptive ones have none. Checked for 1.0.0-rc.7 by finding each paragraph by its label and testing the key words. The full coverage check was not re-run for 1.0.0-rc.7

- Rows added by CR-047: **12** (12 normative, 0 descriptive); every one has a key word in capitals in its paragraph. Checked for 1.0.0-rc.8 by reading each paragraph; the full coverage check below was not re-run.

- Rows added by CR-057 and CR-058: **13** (7 normative, 6 descriptive); every normative one has a key word in capitals in its paragraph, and the descriptive ones add no key word to their paragraph. Checked for 1.0.0-rc.9 by reading each paragraph; the full coverage check below was not re-run.

- Rows added by CR-059: **2** (1 normative, 1 descriptive); the normative one has key words in capitals in its paragraph, and the descriptive one adds none. Checked for 1.0.0-rc.9 by reading each paragraph; the full coverage check below was not re-run.

- Rows added by CR-061: **5** (2 normative, 3 descriptive); the normative ones have a key word in capitals in their paragraph or item, and the descriptive ones add none. Checked for 1.0.0-rc.10 by reading each paragraph; the full coverage check below was not re-run.

Result: **PASS**. G rows in the coverage table equal rows mapped (189 = 189), and every RFC row maps to a paragraph of the Guide. The check is run by a script that reads the coverage table, this table and the Guide, finds each paragraph by its label, and tests the key words.
