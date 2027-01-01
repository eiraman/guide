<!--
SPDX-FileCopyrightText: 2026 Paolo Ungari and contributors
SPDX-License-Identifier: CC-BY-SA-4.0
-->

# Changelog

All notable changes to the Eiraman Guide are documented in this file. The format is based on
[Keep a Changelog 1.1](https://keepachangelog.com/en/1.1.0/), and versions follow the rules for normative
texts in [community/VERSIONING.md](https://github.com/eiraman/community/blob/main/VERSIONING.md): MAJOR when
an obligation is removed or reversed, MINOR when one is added or broadened, PATCH for editorial changes
with no change of meaning. [HISTORY.md](HISTORY.md) keeps the narrative history of the method.

## [Unreleased]

### Added

- `translations/it/`: the Italian curated translation of the Guide 1.0.0-rc.5, `EIRAMAN-GUIDE.it.md`, with its
  glossary `GLOSSARY.it.md`, the notes on the source `SOURCE-NOTES.md` and its own `CHANGELOG.md`; version of the translation `1.0.0-rc.5+it.1` (the
  source version plus the translation revision as SemVer build metadata). From change request CR-029 and the
  Human Manager's decision D-IT-1. The English text stays canonical and prevails in case of difference; it is
  not changed, so the Guide version is not changed and nothing is tagged (VERSIONING §1, notes). The
  translation keeps every normative key word of the source, rendered in capitals as DEVE, NON DEVE, DOVREBBE,
  NON DOVREBBE and PUÒ, with the same counts section by section; it adds, removes and changes no obligation.
  Row for the translation in `README.md`.

### Changed

- `translations/it/`: the Italian translation is updated to the Guide 1.0.0-rc.7 (commit `47b3021`), version of
  the translation `1.0.0-rc.7+it.1`: it translates the texts of RFC 0007 and RFC 0008, with «Manager AI» for
  the AI Manager in place of the Interpreter, and the same key words as the source section by section (in the
  whole text 414 DEVE/DEVONO, 75 NON DEVE/NON DEVONO, 7 DOVREBBE, 3 NON DOVREBBE, 38 PUÒ/POSSONO). The notice at
  the top of the Italian text and the note "Pending update to 1.0.0-rc.7+it.1" are replaced by the entry of
  that version in `translations/it/CHANGELOG.md`; glossary and notes on the source updated. The English text
  is not changed.
- RFC 0008, key words: the cap on promotions is recorded as coming from RFC 0007 before it was released, not
  from 1.0.0-rc.6 (CR-041).
- `translations/it/`: the Italian translation is updated to the Guide 1.0.0-rc.6, version of the translation
  `1.0.0-rc.6+it.1` (CR-031, decisions D-031 and D-031-B). It translates the three sentences added to "Why
  Eiraman exists" and the paragraph "The method applies to itself" (§2), the paragraph "Measuring the method"
  (§15), with the same key words as the source (in §15: 28 DEVE/DEVONO, 4 NON DEVE/NON DEVONO, 1 NON
  DOVREBBERO, 3 PUÒ/POSSONO), and the Status "not measured"; glossary and notes on the source updated; the
  note "Pending update" of `translations/it/CHANGELOG.md` is replaced by the entry of that version. The English
  text is not changed.
- `translations/it/CHANGELOG.md`, `[Unreleased]`: records the Author's native-speaker review of the Italian translation `1.0.0-rc.6+it.1` on
  2026-11-27, with no change to the text; the "Not verified" point is closed under D-IT-1 (CR-032). The Guide version and the
  translation version are unchanged, and nothing is tagged (VERSIONING §1, notes).

## [1.0.0-rc.10] - 2027-01-01

Tenth release candidate. Not yet in force and **not measured**. It implements CR-061 of the method project,
described in [RFC 0010](rfcs/0010-what-always-reaches-the-human-manager.md) (accepted). It is a more restrictive
rule for the AI Manager, wanted by the Human Manager: the approval of the first mandate, the matters that the
mandate reserves to the Human Manager, and the acceptance or rejection of the result always reach the Human
Manager, and the AI Manager does not decide them in their stead. The other rules on what reaches the Human
Manager are unchanged. An obligation is added; the change is MINOR in the sense of VERSIONING. RFC 2119 key words
in the whole Guide, from 1.0.0-rc.9: MUST 450 → 451, MUST NOT 80 → 81, SHOULD 7 → 7, SHOULD NOT 3 → 3, MAY 39 → 39
(§4 +1 MUST and +1 MUST NOT).

### Added

- §4, *Approvals in the Human Manager's stead* (decision D-061-1): three items that MUST always reach the Human
  Manager and that the AI Manager MUST NOT decide in their stead: the approval of the first mandate of the project;
  the matters that the mandate reserves to the Human Manager; the acceptance or rejection of the result. The
  declared exception of the informative mode stays: personal data and third parties do not reach the Human Manager
  as a Do on that ground alone (§5).
- `rfcs/0010-what-always-reaches-the-human-manager.md`, state accepted, and its row in `rfcs/README.md`. The Author
  accepted it on 28 December 2026, before the end of its comment period (11 January 2027): a recorded deviation, as
  for RFC 0006 to RFC 0009. Known limit, by decision of the Author: only the first mandate is reserved, so a later
  revision of the mandate decided by the AI Manager can change the delegation or the reserved matters; it remains
  visible in the Manager View.
- `TRACEABILITY.md`: rows CR061-01 to CR061-05.
- `translations/it/`: the Italian text carries the same rules, version `1.0.0-rc.10+it.1`.

### Changed

- §4, *Approvals in the Human Manager's stead* (decisions D-061-2 and D-061-3): the paragraph now holds the complete
  list of what always reaches the Human Manager. The list has six items, all under the MUST and MUST NOT of the
  paragraph. Three of them were already in force as text without a key word (a higher spending cap and any change of
  what was asked or of the security chosen; the Vision when the judge of Discovery is not «convergent»; critical
  information that cannot be assumed): they are now normative. Every other decision, one-way
  doors included, is still decided by the AI Manager within the delegation of the mandate and recorded.
- §4, *Human Manager*: the Human Manager accepts or rejects the result themselves; the AI Manager never decides it
  in their stead, even when the request reaches them through it.
- §4, *AI Manager*: the sentence that its only rules are the four laws now names the one exception, the list of what
  it does not decide; before, it would have contradicted the new rule.
- §5, *Do through the AI Manager*, and §8, *Phases and decisions*: they refer to the list; before, they could be read
  as letting the AI Manager decide a reserved matter or accept the result.
- Title block, `README.md` and `TRACEABILITY.md` (R002): version 1.0.0-rc.10.
- Link block at the foot: `[1.0.0-rc.10]` is added and `[Unreleased]` compares from v1.0.0-rc.10.

### Removed

- The reading by which the AI Manager could approve the first mandate, decide a reserved matter or accept the result
  in the Human Manager's stead (by the decision of the Human Manager). No paragraph is removed.

## [1.0.0-rc.9] - 2026-12-18

Ninth release candidate. Not yet in force and **not measured**. It
implements change requests CR-057 (triage of review findings by the AI Manager) and CR-058 (dependency map and
completeness and consistency check), described in [RFC 0009](rfcs/0009-triage-of-findings-dependency-map.md), and
two refinements of CR-059 (a message that fails the format check keeps its content; check before the cap on correction rounds), described in the same RFC.
Obligations are added, and the closing rules of §9 and §6 gain an explicit exception (see Changed), by decision of the Human Manager («Sì, con registrazione»); the change is MINOR in the sense of VERSIONING. RFC 2119
key words in the whole Guide, from 1.0.0-rc.8: MUST 428 → 450, MUST NOT 77 → 80, SHOULD 7 → 7, SHOULD NOT 3 → 3,
MAY 37 → 39 (§4 +8 MUST and +2 MUST NOT, §6 +2 MUST, §9 +12 MUST, +1 MUST NOT and +2 MAY).

### Added

- §4, *Triage of findings* (new paragraph, CR-057, decisions D-057-1, D-057-2, D-057-5): for each candidate the AI
  Coordinator MUST deliver to the AI Manager one report only, with the findings classified in three classes of
  severity; the AI Manager MUST sort every finding, under its laws, into one of four choices (bring it to the Human
  Manager, have it executed now, defer it to the next version, ignore it); for a costly mandatory finding it MUST
  estimate the cost and choose among executing, deferring and bringing it to the Human Manager; every choice MUST be
  recorded with the law applied and the reason; a new round of correction MUST start only for the findings chosen
  to be executed. The limits of the first law stay: what was asked, the spending cap and the security chosen are
  not deferred or ignored, and a wrong outcome of a security control is repeated. No rule makes the Human Manager
  see the product at a fixed moment: the Human Manager excluded it.
- §6, *Classes of severity* (new paragraph, CR-057, D-057-1): the report of an independent review MUST give every
  finding one of the classes blocking, mandatory and optional; the class is the severity of the finding, not the
  type of the defect; when the package is reviewed, the reviewer MUST also check the outcome of the completeness and consistency check.
- §9, *Deferred findings* (new paragraph, CR-057, D-057-3): the findings the AI Manager defers MUST enter a list for
  the next version, with class, law applied and reason, visible to the Human Manager in the Manager View.
- §9, *Dependency map* (new paragraph, CR-058, D-058-1 to D-058-4): the project MUST keep a versioned map of what
  each component uses and what uses it; Design and planning MUST produce it; construction MUST update it with the
  code, in the same candidate as the package that changes a dependency; before opening a package that changes
  something the AI Coordinator MUST derive from it the list of impacts and put it in the work order of the builder,
  and before closing it MUST run the completeness and consistency check (every item treated, none left in the old
  form); the outcome goes into the report for the AI Manager and, when the package is reviewed, the reviewer MUST check it.
- §9, *Work Package record* (CR-059, lesson L9): the maximum number of correction rounds is the last safeguard and the
  check comes first; the AI Manager MAY raise the maximum only if whoever decides sees what happened in the previous
  rounds, the register reports what really happened, and the stop works and has been tried, and MUST record
  the decision.
- §4, *AI Coordinator*: the new duty on the list of impacts and the check, and the report of the candidate; §4, *AI
  Manager*: the new item on sorting the findings.
- `rfcs/0009-triage-of-findings-dependency-map.md`, state accepted, and its row in `rfcs/README.md`. The Author accepted it on
  18 December 2026, before the end of its comment period (24 December 2026): a recorded deviation, as for RFC 0006,
  RFC 0007 and RFC 0008.
- `TRACEABILITY.md`: rows CR057-01 to CR057-08 and CR058-01 to CR058-05.
- `translations/it/`: the Italian text carries the same rules, version `1.0.0-rc.9+it.1`.

### Changed

- Title block, `README.md` and `TRACEABILITY.md` (R002): version 1.0.0-rc.9, December 2026.
- §9, *Definition of done*, *Dissent or missing proof* and §6, *Review by samples* (permanent check): the closing rules
  have an explicit exception (CR-057, decision «Sì, con registrazione»). The AI Manager MAY have a package closed
  with a finding it defers or ignores in the triage, a mandatory check not passed included, only by recording the
  choice with the law applied and the reason; the choice is not dissent, and the finding stays readable (attached
  report; list of deferred findings). The limits stay: what changes what was asked, the spending cap or the
  security chosen goes to the Human Manager, a wrong outcome of a security control is repeated, and in the blocking
  mode the rules of §14 cannot be waived this way. A deferred defect becomes a permanent check when corrected, an
  ignored one does not. This weakens the rule that a package closes only with the mandatory checks passed, by
  decision; *Dissent or missing proof* keeps its rule for every other case.
- §9, *Manager View*: it also carries the list of deferred findings (CR-057, D-057-3).
- §8, *Phases and decisions* (Design and planning) and §8.1, *Design and planning*: the dependency map is among
  the products of Design and planning (CR-058, D-058-1).
- §12, *Three layers of documentation* (operational layer) and §14.1, *Operational documents*: the dependency map
  joins the operational documents (CR-058).
- §12, *Messages between agents* (CR-059, lesson L7): a message that fails the format check is not delivered as a
  message, but its content is kept and only the form is redone; before, it was not delivered. No key word is added or
  removed.
- Link block at the foot: `[1.0.0-rc.9]` is added and `[Unreleased]` compares from v1.0.0-rc.9.

### Removed

- Nothing.

## [1.0.0-rc.8] - 2026-12-05

Eighth release candidate. Not yet in force and **not measured**. It
implements change request CR-047, approved by the Human Manager on 5 December 2026, from evidence of a real
project run on the kit of 1.0.0-rc.7: the context that a closing agent leaves must reach the agents that
continue, and the build and review loop must converge. Eleven of the twelve rules of CR-047 extend existing
paragraphs and rule 8 adds the paragraph Test isolation (§11); none is removed or weakened. Change request
CR-048, an editorial review of the whole Guide for typos and repetitions, is applied to the same candidate. RFC
2119 key words in the whole Guide, from 1.0.0-rc.7: MUST 414 → 428, MUST NOT 75 → 77, SHOULD 7 → 7, SHOULD NOT 3
→ 3, MAY 38 → 37 (the figures of the twelve rules of CR-047 alone were 438, 78, 7, 3 and 39, the 438 counting the
MUST of the staffing check of rule 11, made normative at the independent review).

### Added

- §7, *A new agent for every Work Package*: the Tools MUST add to the order of a Work Package the handover
  abstract of every package it depends on; to the roles that do not receive the lessons register they give
  instead only the product files that those abstracts cite among their artifacts (CR-047, rule 1; role-profiles registry 0.13.0, decision D1).
- §9, *Work Package record*: a Work Package MUST declare its dependencies when it is opened, and declaring none is
  explicit; a package without the declaration is not ready; for the phase packages that the environment opens,
  the dependency of the phase counts as declared (CR-047, rule 2).
- §7, *A new agent for every Work Package*: the abstract is a message in the agent dialect with fixed fields, each
  once, and the Tools MUST check that every field is present and not empty (CR-047, rule 3).
- §8, *Phases and decisions*: Discovery, proof of concept and Design and planning MUST each also close with a
  handover abstract (CR-047, rule 4).
- §7, *A new agent for every Work Package*: the project MUST keep a lessons register, with one line per closed
  package; the Tools MUST add it to the order of every role that does not work under hard blinding or in an
  independent context and MUST NOT give it to those roles (reviewers, testers acting as verifiers, the K1 judge,
  the AI Reviewer, the Security Officer, the Design Thinking Facilitator and, on Discovery packages, the members
  of the Discovery group), because of Context Consistency and Independence (CR-047, rule 5, decision D1).
- §6, *Review by samples*: review criteria, with one or two example cases, MUST be fixed before construction and
  enter the order of the builder and of the reviewer; the other cases stay with the reviewer, which MUST add
  undisclosed cases and run at least one negative control; the builder MUST NOT see the test set and MUST
  receive the cause of a rejection recorded by the reviewer, not the list of cases (CR-047, rule 6).
- §6, *Review by samples*: every defect a review rejects MUST become a permanent check of the project, run at
  every later review of the same area (CR-047, rule 7, regression set).
- §9, *Work Package record*: the mandate MUST set the maximum number of correction rounds per Work Package, and
  when they are exhausted the AI Coordinator MUST send an open choice to the AI Manager; the Guide gives no
  value (CR-047, rule 7, round limit).
- §11, *Test isolation* (new paragraph): before any start of a trial build, a positive and a negative proof that
  test data and settings are separate from the Human Manager's real ones MUST be run and recorded among the
  evidence with a passed outcome; the Tools MUST check the recorded proof and its outcome, and without it the
  environment MUST Deny the start (CR-047, rule 8; role-profiles registry 0.13.0, decision D3).
- §9.1, *Test types*, Acceptance testing: when an acceptance criterion is a use judgment of the Human Manager, the
  first delivery MUST be a short trial for them; a substitute indicator MAY support it and MUST NOT replace it
  (CR-047, rule 9).
- §12, *Messages between agents*: a review order of a construction Work Package MUST carry a fixed field with
  the object under review, the claim to verify and the file against which to verify it; review orders that the
  Tools build around a fixed object name it in the order (CR-047, rule 10; role-profiles registry 0.13.0, decision D4).
- §8, *Phases and decisions*, Design and planning: it closes with a staffing check of the roles that construction
  needs and those missing from the registry, with the decision on how to cover each (CR-047, rule 11, made normative at the independent review).
- §9, *Manager View*: outside it, the AI Manager writes to the Human Manager only on a decision reserved to them,
  at a phase closure or on an incident; every other matter MUST go to the Manager View (CR-047, rule 12).
- `TRACEABILITY.md`: rows CR047-01 to CR047-12; `README.md` and the title block follow the version.
- `translations/it/`: the Italian text carries the same twelve rules, version `1.0.0-rc.8+it.1`.

### Changed

- Title block and `README.md`: version 1.0.0-rc.8, December 2026.
- CR-048, typos and wording, no change of meaning: §2 and §7, the *Applicability gate* and the *Business Analyst*
  take the capitals they have elsewhere; §7, the cross-reference to *Promotion and reduction* loses the
  guillemets; §15, *Measuring the method*, "do not make up with their own ability for what is missing" becomes
  "do not make up for what is missing with their own ability". The Italian text is aligned.
- CR-048, after the independent review, wording of CR-047 rules that no longer left a gap: §9 *Manager View*,
  every other matter MUST go to the Manager View (see the alignment below), and the AI Manager writes elsewhere only under its second
  law on a decision reserved to the Human Manager (§4, *Approvals in the Human Manager's stead*), at a phase
  closure or on an incident; §6 *Review by samples*, the undisclosed cases of the reviewer are
  the hidden part that K5 requires, and after a rejection the builder MUST receive the cause recorded by the reviewer
  (see the alignment below); §7.1 and §9, the attempts of Promotion and the correction rounds are two counters, "maximum correction rounds" joins the Work
  Package record, and the outcome of exhausted attempts stays as in rc.7 (a decision point); §7 *A new
  agent for every Work Package*, "including" in place of "that is" for the roles that do not receive the lessons
  register, which the AI Coordinator passes by reference without being a recipient of its content, and
  "artifacts" spelled as in §9; §8 *Phases and decisions*, Design and planning MUST close with a staffing check
  (CR-047 rule 11, made normative here; its MUST is counted with the rules); §11 *Test isolation* (Italian), the environment applies a Deny.
- CR-047, alignment with the role-profiles registry after its independent review, decisions taken by the AI
  Coordinator (D3 confirmed by the Human Manager on 5 December 2026); no key word added or removed: rule 1, the
  roles that do not receive the lessons register get only the product files cited among the artifacts of the
  abstracts (CR-047, decision D1); rule 5, the register goes to every role not under hard blinding or in an
  independent context, and the Design Thinking Facilitator and, on Discovery packages, the members of the
  Discovery group join the roles that do not receive it (CR-047, decision D1); rule 8, the two proofs are run and
  recorded with a passed outcome and the Tools check the recorded proof instead of proving (CR-047, decision D3);
  rule 12, "the Tools MUST route every other matter" becomes "every other matter MUST go" to the Manager View;
  rule 10, the review order of a construction Work Package carries one fixed field, and orders the Tools build
  around a fixed object name it (CR-047, decision D4); rule 2, the dependency of the phase counts as declared for
  the phase packages that the environment opens; rule 6, the criteria enter the order of the reviewer too, "the
  other cases" stay with the reviewer, and after a rejection the builder MUST receive the cause recorded by the
  reviewer. The Italian text is aligned, and «cicli di correzione» becomes «giri di correzione» (in the Italian
  Guide «ciclo» is the governance cycle). `translations/it/GLOSSARY.it.md`: lessons register, correction rounds,
  regression set, staffing check, test isolation. `TRACEABILITY.md`: rows CR047-01, -02, -05, -06, -08, -10, -12.
- CR-048, after the independent review, references: §7 *A new agent for every Work Package* refers to *Hard
  blinding* by paragraph name, as the other references inside the section do; §7.1 *Promotion*, the attempts are
  those of the Work Package record and the only reference to §9 is to the correction rounds; `TRACEABILITY.md`
  RFC0005-20 reads as R202 (E5 and the Do list of §5).
- `README.md`: the status names CR-048 and says the Italian translation is aligned to this candidate.
  `TRACEABILITY.md`: R011 says twelve transpositions, the number of the list; the notes of the rows whose paragraph
  lost a sentence to another place carry CR-048 (R026 not changed: its paragraph was not touched).
- Link block at the foot: `[Unreleased]` compares from v1.0.0-rc.8, and links are added for `[1.0.0-rc.8]` and
  `[1.0.0-rc.7]` (CR-047).
- CR-048, a rule stated twice is now stated once, and the other place refers to it. The key word stays where the
  rule belongs: §4 *AI Reviewer* and §8 (*Discovery executors and reviewers*, *Convergence*) refer to *Hard
  blinding* of §7; §7 *The AI Coordinator as Scrum of Scrums* refers to *Wave* of §8; §9 *High Level
  Architectural View* refers to the Do of §5; §11 *Untrusted tasks* refers to the Agents section; §12
  *Third-party evidence pack* refers to §14.1; §14 *Principle* refers to *Project classes* and *Project classes* to
  *Out of scope in the informative mode*; §14 *Applicability gate* refers to *Questions for the organisation*;
  §14.2 *Class change* refers to E5 and the Do list of §5; §15 *Changing the method* refers to §0.

### Removed

- CR-048, repetitions only; the obligation of each passage remains in the place named: §4 *Liability towards
  third parties*, the clause that the Human Manager answers for proceeding in the informative mode (it is in
  *Internal accountability*); §6 *Security and personal data*, the sentence that the level of independence is
  recorded in every case (it is in *Independence of verification*); §7 *Omniscience*, the sentence that it
  belongs to the AI Manager only (stated in *Agent blinding*); §10 *Component contract*, the sentence on the
  first usable path (it is in *Backbone*); §12 *Messages between agents*, the clause "towards people only human
  language is used" (it follows from the sentence before it).
- CR-048, key words that went with the passages above, section by section: §6 MUST −1; §8 MUST −2; §9 MUST −1;
  §11 MUST −1; §12 MUST −1; §14 MUST −2 and MAY −1; §14.2 MUST −2 and MUST NOT −1; §15 MAY −1. In the whole Guide
  MUST −10, MUST NOT −1, MAY −2 (438, 78, 39 become 428, 77, 37). `TRACEABILITY.md`: the notes of five rows
  (RFC0003-23, RFC0004-08, RFC0005-12, RFC0005-20, RFC0005-23) say what moved.

## [1.0.0-rc.7] - 2026-11-28

Seventh release candidate. Not yet in force and **not measured**: no measurement campaign of the method has been
completed. It implements [RFC 0007](rfcs/0007-digital-seniority-pyramid.md) (CR-033: D11–D23, PR-11, PR-12) and
[RFC 0008](rfcs/0008-ai-manager-proportionate-discovery.md) (CR-035 to CR-040: D24–D43; CR-041: D-041-A, D-041-B,
D-041-D to D-041-I). RFC 0008 replaces the Interpreter of RFC 0007 with the AI Manager before release, so no
released Guide has had the Interpreter. Under D-041-H the AI Manager is bound only by its four laws: its behaviour
is described, not prescribed. Under D-041-I the Guide describes the behaviour tried in the pilots with the
registry candidate `5818b13`; what was decided and is not in that kit, the closure by derogation of D-041-A and
D-041-F among it, is an open question of RFC 0008 and not a rule. One rule is ahead of the kit by decision of the
Human Manager («Guida senza minimo»), a declared exception to D-041-I: the Discovery group with no minimum; the
kit `5818b13` still keeps the roles of rc.6 in the first iteration and does not let the functional analyst be left
out, and is behind the Guide until it is aligned. Both RFCs were accepted by the Author before the
end of their thirty-day comment period, and §7.1 without the proposal of its working groups, which are not yet
formed: recorded deviations. Contrary evidence, stated in RFC 0008: in a single informal comparison the baseline
of §15 reached a similar result at about one twentieth of the cost; it is not a campaign and does not trigger
§15. RFC 2119 key words in the whole Guide, from 1.0.0-rc.6: MUST 366 → 414, MUST NOT 68 → 75, SHOULD 7 → 7,
SHOULD NOT 3 → 3, MAY 38 → 38 (per section in RFC 0007 and RFC 0008).

### Added

- §2, **The laws of the AI Manager** (MUST): four laws in order of priority, how they weigh, the question before
  every action (RFC 0008, D24, D28).
- §2, two differences between people and machines: agents' time is not people's time; communication between
  agents is not human communication, agents MUST write in the agent dialect and what a person reads MUST be in
  human language and follow §12 (RFC 0007, RFC 0008).
- §2, *Acceptance sampling* among the transposed practices (RFC 0007).
- §4, **AI Manager**: representative of the Human Manager and only channel to the agents, under omniscience,
  bound only by the four laws in its decisions; its behaviour is described as a consequence of the laws; the Tools
  MUST attach the reports of the AI Reviewer and the Security Officer to the Manager View unchanged (RFC 0008, D24,
  D27, D34, D-041-H).
- §4, **Approvals in the Human Manager's stead**: the AI Coordinator MUST send approvals, Do escalations and
  questions to the AI Manager, which decides what it can assume and, under the first law, brings to the Human
  Manager a higher spending cap, any change of what was asked or of the security chosen, and the Vision without
  convergence; other decisions, one-way doors included, it decides within the delegation (RFC 0008, D26,
  D-041-D, D-041-E, D-041-H).
- §4, **Derogations of the AI Manager**, descriptive: no change to the kit under the fourth law; bring forward,
  postpone, repeat or leave out an action, with law and reason (RFC 0008, D31, D32, D-041-H).
- §4, AI Coordinator: keeps the state for the agents; MUST NOT ask for approvals or review costs and MUST send
  open choices; MUST execute and record derogations; runs at the base (RFC 0007, RFC 0008, D13, D26).
- §5, **Do through the AI Manager** (MUST): every Do, one-way doors included, reaches the AI Manager, which
  decides it or brings it to the Human Manager; the same channel applies to every rule of the Guide that sends a
  decision, a Do or a question to the Human Manager, §8, §14, §14.1 and §14.2 included (RFC 0008, D-041-E).
- §6, **Review by samples** (MUST, MAY) (RFC 0007).
- §7, **Omniscience**, descriptive, for the AI Manager only (RFC 0008, D24).
- §7.1, **Cost of errors** (MUST) in tokens and **Raising the level of a role** (MUST for the open choice of the
  AI Coordinator; the raise is the AI Manager's) (RFC 0007, RFC 0008).
- §8, **Iterations** (MUST, MUST NOT): proportionate and iterative Discovery and Design and planning; no automatic
  round of correction; no stop for confirmations of form; an iteration of Discovery closes on its own and the AI
  Manager reopens it after the fact; at the end of an iteration of Design and planning, and after a negative proof
  of concept, the AI Manager decides (RFC 0008, D29, D30, D33).
- §8, **Complete design** (MUST): the Tools check the administration and data section and the user-verifiable
  acceptance criteria and report what is missing to the AI Manager; backlog review by the security and privacy
  reviewers once per iteration (RFC 0008, D38, D39).
- §8, **A real proof of concept** (MUST, MUST NOT, MAY): a minimal script executed; never skipped (RFC 0008, D40).
- §12, **Messages between agents** (MUST, MUST NOT): the agent dialect, a symbol only after a measurement,
  obligations and prohibitions in words, a format check before delivery, never in anything a person reads
  (RFC 0007, RFC 0008, D19).
- §13: the Role Profile of the AI Manager MAY state the four laws in place of the lists of actions (RFC 0008).

### Changed

- Title block: version 1.0.0-rc.7.
- §1, Planning and many models: the AI Manager among the roles (RFC 0008).
- §2, Management applied to AI: *Organisation and seniority* staffed as a pyramid; *Delegation* with the AI
  Manager; *Design Thinking* proportionate and iterative (RFC 0007, RFC 0008).
- §3, Human as a Manager acts up front: the AI Manager represents the Human Manager (RFC 0008).
- §4, Human Manager: approvals and Do escalations directly or through the AI Manager (RFC 0008).
- §4, Process reviewer: escalations reach the Human Manager through the AI Manager (RFC 0008).
- §4, AI Reviewer: no longer «in parallel» in «continuous monitoring»; the AI Coordinator MUST start it before
  the phase it watches, and it runs at the events and on the samples the Extended Framework suggests. An
  obligation is narrowed (RFC 0007, decision 4 of the review of the profiles).
- §4, Internal accountability: the AI Manager answers to the Human Manager through the Manager View, descriptively;
  the Human Manager remains accountable; the sentence with MUST binds the AI Coordinator and the AI roles
  (RFC 0008, D-041-H).
- §5, E4 · Classifier: it decides whether a decision is a Do; a Do reaches the AI Manager (RFC 0008, D-041-E).
- §5, Do: the list goes to the Human Manager through the AI Manager (RFC 0008, D-041-E).
- §6, Seniority of the verifier: one SD level above the executor (was: at least the same level); the highest
  level in use verified by the Human Manager or another provider (RFC 0007, D15).
- §7, Role tiers as a pyramid with the AI Manager at the top; SD table by role, SD4 the AI Manager, SD5 «only
  after a Do with a stated budget» (was: «by exception and with a recorded reason», RFC 0007, D11); Unit Cost
  includes review; Agent blinding with three positions; Retrospective through open choices to the AI Manager;
  Tolerance decided by the AI Manager (RFC 0007, RFC 0008).
- §7.1, Catalogue per role with type, oracle and risk class per task, and the ladder of promotion; Fallback at the
  level of the role; Team participation per run; Promotion and reduction: rare, from the recorded cause; depth,
  capability and the risk class are open choices decided by the AI Manager in the order the third law normally
  gives; the cap on promotions is a value of the mandate; Cost per level with machine hours (RFC 0007, RFC 0008).
- §8, Phases and decisions: decisions directly or through the AI Manager; Proof of concept "real"; Design and
  planning yields user-verifiable acceptance criteria (RFC 0008).
- §8, Discovery group: no minimum; the AI Manager decides the roles and their number case by case; roles left
  out recorded; reviewers and judge unchanged (RFC 0008, D-041-B, D-041-G).
- §8, Question round: through the AI Coordinator and the AI Manager (RFC 0008, D29).
- §8, Convergence: Decisions proposed by the group and confirmed; iterations; content criteria; the judge's
  inputs, its question and three outcomes; on «convergent» Discovery goes on and the AI Manager answers for the
  Vision; «convergent with reservations» and «not convergent» go to the Human Manager (RFC 0008, D35–D37,
  D-041-D).
- §8.1, Discovery procedure (Iterate, Review, Judge) and Proof of concept and MVP, descriptive (RFC 0008).
- §9, Product Backlog: acceptance criteria become the tester's tests (RFC 0008, D41).
- §9, Manager View: written by the AI Manager; the state for the agents does not replace it (RFC 0008).
- §12, Three layers: the strategic layer approved directly or through the AI Manager; Writing rules: documents
  reach the Human Manager through the AI Manager (RFC 0008).
- §14, Dialogue with the Human Manager: through the AI Manager, which answers for the form; the Tools attach the
  original risk profile unchanged (was: the AI Coordinator) (RFC 0007, RFC 0008).

### Removed

- §7.1, Team participation: the obligation to join the team at the highest SD level of its tasks, and the MAY that
  let the AI Coordinator give tasks of different levels to different agents when the saving exceeds the cost of
  handing over the context (RFC 0007, D12).
- §8, Discovery group: the obligation to include at least the Facilitator, the functional analyst, the Business
  Analyst, the UX-UI designer and the User Personas (RFC 0008, D-041-B, D-041-G; the kit is behind, see above).
- §7.1, Fallback at the level that the mandate sets, replaced by the level of the role (RFC 0007).
- §4, AI Reviewer: «in parallel» and «continuous monitoring» (RFC 0007).
- §7.1, the AI Coordinator's own choices on promotion, on lowering a task and on raising a role (RFC 0008, D26).
- Key words that bound the actor who is now the AI Manager become descriptive (RFC 0008, D-041-H): §7 Tolerance
  (MAY); §7.1 the cap on promotions (MUST NOT, added by RFC 0007 and never released; now a value of the mandate, context of the first law) and the
  lowering of a task or of a raised level (MAY); §14 Dialogue with the Human Manager (MUST NOT alter the content).

## [1.0.0-rc.6] - 2026-11-27

Sixth release candidate. Not yet in force and **not measured**: no measurement campaign of the method has been
completed. It implements [RFC 0006](rfcs/0006-security-measurement-self-feeding.md), from change request CR-031.
The Author approved its direction on 27 November 2026 (D-031, extended by D-031-B), before the end of its
thirty-day comment period: a recorded deviation; the Author approves the final text at the publication Do.
D-031-B replaces the decision of 26 November 2026 that kept the rules on measuring the method out of the Guide
until a campaign was completed (RFC 0003, "Not included"). Obligations are added for those who maintain the
method, none for adopters; the RFC 2119 key words change only in §15: MUST 350 → 366, MUST NOT 66 → 68,
SHOULD NOT 2 → 3, MAY 37 → 38 in the whole Guide.

### Added

- **§15, Measuring the method** (MUST, MUST NOT, SHOULD NOT, MAY), binding the Author and the Maintainers (§4),
  not adopters: each version of the Guide, with the Extended Framework, Role Profiles and Tools released with
  it, MUST be measured on a test bench against a declared baseline, the simplest configuration without the
  method (two agents, a designer at a Digital Seniority suited to design and an implementer at a lower one, no
  AI Coordinator, no reviewer, a single candidate; levels and models in the Extended Framework); a release
  that does not change the Guide is covered by the campaign of its version; a version MAY be released before
  its campaign is completed and MUST then declare itself "not measured"; equal conditions (request, files and
  tools, simulated Human Manager, limits) and isolated runs MUST apply, and a run beyond the limits counts as
  failed; the baseline MUST be run again at every change of model and comparisons MUST be made only between
  the same models; bench testing MUST take the delivery as it is and record every fault, defined; testers MUST
  be independent of the developers and SHOULD NOT use models more capable than those measured, and Seniority of
  the verifier (§6) does not apply to them; requests, briefs and expected results MUST be written by others
  than the maintainers and frozen before the campaign, the measured agents MUST NOT see briefs or expected
  results, and judged indicators MUST follow K1; bench testing is distinct from the acceptance testing of
  §9.1; hypotheses, with indicator, margin and repetitions, MUST be recorded before a campaign and MUST NOT
  change after it, and every result MUST be kept and counted; when a test that removes a rule excludes a
  benefit above the margin, a proposal to reduce or remove it MUST go to the Human Manager; when the baseline
  is demonstrated to obtain the same result at lower cost for a class, the Author MUST state it in the Guide
  and indicate the baseline; "not demonstrated" is enough for neither. Indicators, applications, repetitions,
  limits and the models of the baseline are Guidance of the Extended Framework (`guidance/BENCH.md`, in
  preparation in the framework candidate 0.3.0).
- **§2, The method applies to itself** (descriptive, new paragraph): each rule is a hypothesis measured against
  a baseline, the same tasks without the method; the method feeds itself: the Human Manager gives the
  direction, the agents translate it by the principles of the method into change requests, specific choices
  and suggestions, and the Human Manager decides through Do escalations.
- `rfcs/0006-security-measurement-self-feeding.md`, accepted (D-031, D-031-B), and its row in `rfcs/README.md`.

### Changed

- **§2, Why Eiraman exists** (descriptive): a second reason for the method. Vibe coding sharply increases the
  data people handle, often without the competence needed to see the risks; in Eiraman the managerial role
  extends to security, and a Human Manager who delegates a task knows what it implies for security, privacy
  and regulatory compliance, through the classification and the Security Officer (§14). For one's own use this
  is, by default, information, recorded in the Security Report (§12); in work and organisational contexts it is
  blocking by default: the adoption levels and the Applicability gate stop what the qualified level does not
  allow, except what the Human Manager decides to run above it under the conditions of §14.2 (§14,
  Classification mode). The earlier text of the paragraph is kept whole.
- **Title block, Status** (descriptive): "not measured (§15, Measuring the method)"; the same in `README.md`.
- Title block, `README.md` and row R002 of `TRACEABILITY.md`: version 1.0.0-rc.6; `README.md` lists RFC 0006.
- `TRACEABILITY.md`: four rows marked "RFC 0006" (RFC0006-03 normative; RFC0006-01, -02 and -04 descriptive);
  all earlier rows kept; in the Count check, a line for the rows added by RFC 0006 (4 rows, 1 normative and 3
  descriptive).
- `translations/it/CHANGELOG.md`: note under [Unreleased] that the Italian translation, which still declares
  1.0.0-rc.5, must be updated to `1.0.0-rc.6+it.1`, with the texts to translate. The text of the translation is
  not changed.

## [1.0.0-rc.5] - 2026-11-27

Fifth release candidate. Not yet in force. It implements
[RFC 0005](rfcs/0005-classification-modes.md), from change requests CR-022 and CR-023 and the Human Manager's
decisions recorded in them. The Author accepted RFC 0005 on 27 November 2026 (Do-S29), before the end of its
comment period and for the community-maintained sections §14 and §14.2: two recorded deviations. No run of the
test bench has used either classification mode or the question round.

### Added

- **§14, Classification mode** (MUST, MUST NOT, MAY): the classification works in a blocking or an informative
  mode. In the informative mode the same rules stop nothing; the Security Officer records the class and every
  finding in the Security Report and the Human Manager answers for proceeding. The Human Manager may choose
  the mode at the opening; the mandate records it. Without a choice, informative MUST apply for personal use
  and blocking in every other case, doubt included. An organisation may impose the blocking mode on the
  projects opened and versions approved while its rules are in force. The mode MUST NOT change during a
  project, except for a new version under such rules.
- **§14, Classification mode, informative mode** — **relaxed rules**: the classification MUST NOT stop or
  reduce any action; the rules of §14.2 that stop a project or limit its data or releases do not, except that
  the environment MUST Deny the work depending on a lapsed requirement set by another rule; a requirement of
  §14.1 other than Error budget that no other rule sets MAY be left unmet and MUST be listed in the report.
  Error budget MUST apply in both modes. Evidence of a project in the informative mode MUST NOT count towards
  a higher level.
- **§14, Classification mode, refusals** (both modes; MUST, MUST NOT): an action a model refuses MUST NOT be
  performed by the same model with another request, nor by another model, candidate or Digital Seniority level;
  the output of every competing candidate for it MUST be discarded; the refusal is recorded in the Security
  Report in the informative mode, and in the Log Tracker and the cycle review in the blocking mode; it MUST NOT
  count as a failure for lack of capability (§7.1); the Work Package is closed without the action when its
  mandatory checks pass, or re-planned; in doubt between refusal and incapacity it is a refusal. **Changed
  rule** of §9 Dissent or missing proof: a refused mandatory check keeps the package open, MUST NOT be repeated
  or assigned to another verifier, and goes to the Human Manager as a Do.
- **§14, Out of scope in the informative mode** — **relaxed rule**: the excluded cases, AI systems that the law
  prohibits included, MUST NOT stop the project and MUST be recorded; a case that fits no class MUST be recorded
  as out of scope; the project record states it in place of the class.
- **§14, Security Officer in the informative mode** (MUST, MUST NOT, MAY) — **relaxed rules**: silent, it MUST
  NOT start an exchange with the Human Manager or write to them outside the Security Report and the answers
  under Dialogue with the Human Manager; the scope MUST NOT be reduced on grounds of the classification; what it
  cannot determine is recorded as not determined; reversible protections MAY be applied by delegation and are
  recorded; Risk profile, Treatments and Questions for the organisation apply in the blocking mode only, so the
  limit to test data while the organisation answers does not apply; in the Manager View the Security Report is
  attached in place of the risk profile; the findings of security, privacy and legal and compliance reviewers on
  class, presence of personal data and exclusions are recorded in the report and MUST NOT keep a package open or
  stop or reopen a phase; their other findings follow §9.
- **§14, Local engines in the informative mode** (MUST, MUST NOT): the mandate states the local engines that run
  the agents or are part of the product; none is used before the Human Manager approves it, with the mandate
  or by a Do; adding one later is a Do; the report names the engines.
- **§12, Security Report** (MUST, MUST NOT): shipped with every release in the informative mode, with fixed
  contents, updated at every Wave and release.
- **§8, Question round** (MUST, MUST NOT): before divergence every executor says what is not known and who
  should be asked; the User Personas answer with source and confidence; the least certain questions, up to the
  number the mandate sets (before its approval, the number communicated at the start of Discovery), reach the
  Human Manager with the answer supposed; the others become visible assumptions.
- **§8.1, Discovery procedure**: step *Questions*, once, before the first round.
- `rfcs/0005-classification-modes.md`, accepted (Do-S29), and its row in `rfcs/README.md`.

### Changed

- **§14, Principle** — **relaxed rule**: the prohibition to run above the qualified level holds in the blocking
  mode; every project MUST have a class or, in the informative mode, the record that it fits none.
- **§14, Deliverables** — **relaxed rule**: the example holds in the blocking mode; in the informative mode the
  class of the deliverables MUST be recorded.
- **§14, Out of scope at any level** — **relaxed rule**: the MUST NOT holds in the blocking mode.
- **§14, Project classes** — **relaxed rule**: exception for a case that fits no class.
- **§14, Applicability gate** — **relaxed rule**: out-of-scope treatment in the blocking mode only; in the
  informative mode the gate MUST NOT stop the project and MUST record its findings; a repeated gate with
  unchanged scope MAY be recorded by reference to the last run.
- **§3, Some uses are excluded** — **relaxed rule**, a context principle: the exclusion holds in the blocking
  mode.
- **§2, Management applied to AI**: adoption levels limit risk up front or make it known.
- **§4, Internal accountability** and **Liability towards third parties**: the Human Manager answers for
  proceeding in the informative mode.
- **§4, Human Manager** — **relaxed rule**: approval of the project class in the blocking mode only; the same in
  **§8, Phases and decisions**, Discovery.
- **§5, Deny** — **relaxed rule**: Deny for the adoption level in the blocking mode.
- **§5, Do** — **relaxed rules**: in the informative mode personal data, third parties and changes of class MUST
  NOT go to the Human Manager as a Do on that ground alone, even where the mandate reserves the first two.
- **§5, E5 · Drift budget** — **relaxed rule**: in the informative mode a change of class MUST NOT count towards
  the drift budget or be reported as an item of its own, and is recorded in the Security Report; the spending
  and time it causes count as any deviation.
- **§14.2, Class change** — **relaxed rule**: the Do and the four options in the blocking mode only.
- **§8, Gates**: one gate MUST follow the question round.
- **§8.1, Roles in the Discovery group**: the User Personas give first answers to the question round.
- **§9, Project record** (MUST broadened): it names the classification mode.
- **§9, Shape of control artifacts** — **relaxed rule**: in the informative mode content that only §14.1
  requires MAY be left out; the documents §12 lists are kept.
- **§12, Three layers of documentation** and **Third-party evidence pack** (MUST broadened): the managerial
  layer includes the Security Report in the informative mode; the pack names the classification mode and, in the
  informative mode, MUST include the Security Report.
- **§13, Minimum content** — **relaxed rule**: in the informative mode a limit of the Security Officer or of a
  security, privacy or legal and compliance profile is recorded instead of taking the project out of the method.
- Title block, `README.md` and row R002 of `TRACEABILITY.md`: version 1.0.0-rc.5; `README.md` lists RFC 0005.
- `TRACEABILITY.md`: twenty-nine rows marked "RFC 0005"; all earlier rows kept.

## [1.0.0-rc.4] - 2026-11-26

Fourth release candidate. Not yet in force. It implements
[RFC 0004](rfcs/0004-running-above-qualified-level.md), proposed by the Steward on behalf of the working
groups not yet formed, from change requests CR-013 and CR-014 and the decisions of the Human Manager recorded
there. The Author accepted RFC 0004 on 26 November 2026 (Do-S26), before the end of its thirty-day comment
period and for the community-maintained sections §14, §14.1 and §14.2: two recorded deviations.
Two rules are relaxed (the §14 Principle and the doubtful cases of the Applicability gate) and obligations
are added. Relaxing a rule would be a MAJOR change for a
version in force (VERSIONING §2.1); the Guide is not in force, so the change is released as the next candidate.

### Added

- **§14.2, Running above the qualified level** (MAY, MUST, MUST NOT): by an explicit and recorded decision,
  taken on the risk profile of the Security Officer, the Human Manager may let a project of class 1 run in an
  adoption qualified at level 0, and no other class or level. Each project has its own decision. The Do
  states the risk accepted and how each requirement will be met; the decision is recorded in the project
  record with a declaration that the project runs above the qualified level, and the third-party evidence
  pack MUST carry that declaration. All the
  Method requirements of level 1 are due before the first release, and a preview is not a release. Personal
  data of colleagues are not processed until all the Method and Organisation requirements of level 1 are met,
  the formal mandate included; until then the project works on test or masked data. In doubt between class 1
  and a higher class, the higher class is assumed, also when the doubt depends on a question for the
  organisation; the exception for the work on test data does not apply to that doubt. A case the gate treats as out of scope, or that leaves the scope of the method under §13, is
  not admitted by decision, except that, while the only doubt is a question for the organisation not yet
  answered, the decision may cover the work on test data alone; once the organisation answers, the gate
  MUST run again and going beyond that work MUST have a new decision. An overdue or lapsed requirement of level 1 brings the
  permitted class back to the one of the qualified level until it is met, and Automatic downgrade applies.
  The AI Coordinator reports the state at every cycle review and proposes moving up once the evidence exists;
  the experience counts as experience at level 0 for moving up. The decision waives only the Evidence of
  experience at level 0 required for moving up and does not qualify the adopter for level 1.
- **§14, Risk profile, Treatments, Questions for the organisation, Dialogue with the Human Manager,
  Independence of the Security Officer** (MUST, MUST NOT, MAY, SHOULD): the Security Officer delivers a risk
  profile with the treatments it proposes when the class exceeds the level or an exclusion is triggered, and
  the profile MUST also say when the decision of §14.2 is available and what it requires; no treatment
  passes a case out of scope at any level, and a reduced scope is a new scope that MUST pass the gate again;
  for the questions that belong to the organisation it says who can answer and prepares the question, an
  answer by the Human Manager alone does not resolve them, until the organisation answers the case MUST be
  treated as in doubt, and in the meantime, if no exclusion criterion is triggered, work may go on only on
  test data, with no real data and no release; the Human Manager may question it through the AI Coordinator,
  which does not alter the content, and the original risk profile MUST be attached unchanged in the Manager
  View; it does not act as a reviewer, the roles of security reviewer and privacy reviewer MUST NOT be held
  on the same project by it or by an agent instantiated from its Role Profile, and it SHOULD run on a model
  different from the AI Coordinator's where one is available.
- `rfcs/0004-running-above-qualified-level.md`, accepted (Do-S26), and its row in `rfcs/README.md`.

### Changed

- **§14, Principle**: **relaxed rule**. A project MUST NOT run if its class exceeds the qualified level,
  except by the decision of the Human Manager that §14.2 allows.
- **§14, Applicability gate** (MUST, MUST NOT, MAY): the Security Officer, an AI compliance role under its
  own qualified Role Profile, assigns the class; the AI Coordinator invokes it and MUST NOT assign the class
  itself. **Relaxed rule** for doubtful cases: a doubtful case stays out of scope, but when the only doubt is
  a question for the organisation not yet answered the work on test data may go on (see Questions for the
  organisation), also for a project within the qualified level.
- **§14.2, Class change** (exception tied to §14.2 Running above the qualified level): a fourth option, to let the project run by decision where §14.2 allows it.
- **§14.1, Level 0 · Organisation** (exception tied to §14.2): a project that runs above the qualified level under a mandate of the
  organisation is owned, with what it produces, by that organisation.
- **§4, Liability towards third parties**: for such a project, liability lies with that organisation.
- **§5, Deny** (MUST broadened, with an exception tied to §14.2): for an admitted project class 1 takes the place of the adoption level,
  unless a requirement of level 1 is due and not met; while work goes on only on test data, the environment
  also blocks any other data and every release.
- **§5, Do**: the decision to run a project above the qualified level is in the list.
- **§7, Hard blinding** (MUST broadened): it applies to the Security Officer too.
- Title block, `README.md` and row R002 of `TRACEABILITY.md`: version 1.0.0-rc.4; `README.md` lists RFC 0004.
- `TRACEABILITY.md`: fourteen rows marked "RFC 0004" for the new or changed paragraphs; all earlier rows kept.

## [1.0.0-rc.3] - 2026-11-26

Third release candidate. Not yet in force. It implements [RFC 0003](rfcs/0003-critical-review-corrections.md),
proposed by the Steward, also on behalf of the working groups not yet formed, from change request CR-009 and
the Human Manager's decisions D0 to D10 on the findings of the critical review of specification 0.3, with the
later decisions recorded in CR-009. The Author accepted RFC 0003 on 26 November 2026 (Do-S19), before the end
of its comment period and for the community-maintained sections §7.1, §9.1 and §14 with §14.1: two recorded
deviations.
Obligations are added or broadened, and two rules are replaced (see RFC 0003, "Rules replaced"). Replacing
a rule would be a MAJOR change for a version in force (VERSIONING §2.1); the Guide is not in force, so the
change is released as the next candidate. The release also carries RFC 0002, which does
not change the Guide text, and the CI fix that waited under `[Unreleased]`.

### Added

- **§2, two transpositions**: internal control and segregation of duties; bills of materials and
  supply-chain traceability. The list has eleven items.
- **§5, Do**: changes that add an external service or move data outside the organisation are in the general
  list (MUST), as already required by §9 High Level Architectural View, which now refers to §5.
- **§5, E6 Measurement** (MUST): under-escalation and over-escalation are estimates over a sample, reported
  with the number of decisions examined and their confidence interval; a threshold is met only if the
  unfavourable bound stays within it. This makes the evidence for level 1 (§14.1) stricter.
- **§6, K6** (MUST): the mandate sets the type of package, the minimum number of packages and the minimum
  margin over a single executor.
- **§7, Hard blinding** (MUST broadened): it applies to the Discovery judge too.
- **§7.1, Catalogue** (descriptive): the map is the maintainers' assessment; untested configurations are
  marked.
- **§7.1, Fallback** (MUST broadened): the cycle review reports the share of tasks run outside the catalogue.
- **§7.1, Team participation** (MAY): tasks of different levels may go to different agents, when the saving
  exceeds the cost of handing over the context.
- **§7.1, Promotion and reduction** (MUST): a task outside the catalogue is promoted at the first failure
  for lack of capability; "unchanged quality" means no increase in defects after closure or in rework.
- **§8, Convergence** (MUST): Discovery convergence follows K1. Criteria are fixed before divergence; after
  the Discovery reviewers a judge on a model different from those of the group, distinct from the reviewers
  and under hard blinding, assesses the result before it reaches the Human Manager. When no such model is
  available the choice goes to the Human Manager as a Do. Amends the convergence of RFC 0001.
- **§8, Governance cycle** (MUST broadened): the management review reports the governance share, that is the
  cost of governance roles, the applicability gate and managerial documents over the total cost of the
  cycle, and the share of tasks run outside the catalogue.
- **§8.1, Discovery procedure** (descriptive): step Judge.
- **§9, Risk Log and Manager View** (descriptive): new paragraphs that define the two terms.
- **§9.1, Test levels** (descriptive): security and performance testing is proportionate to the risk. The
  sentence was in specification 0.2 and had been dropped without a changelog entry.
- **§10, Brain** (MUST): the mandate sets the criteria by which a Brain task is trusted or untrusted, and
  the role that applies them.
- **§11, Run traceability** (MUST broadened): each run records the role of the agent, labelled as
  governance or production.
- **§14.1, Operational documents** (MUST): at every level, the Product Backlog, the Work Package records,
  the run records and, for each team, the staffing plan and the Log Tracker.
- `rfcs/0003-critical-review-corrections.md`, accepted (Do-S19), and its row in `rfcs/README.md`.
- `rfcs/0002-governo-family.md` (CR-007): regularises the Role Profile family `governo/`, created in Wave
  DT-01 without an RFC and without a family group (Do-S16). Three alternatives are kept for the record; the
  Author, who is also the Steward in Stage 1, accepted alternative B on 2026-11-26 (Do-S18): a new working
  group "Governance & Assurance" owns the family, and the reviewers of record of each domain co-review its
  reviewer profile. Accepted before the end of the thirty-day comment period, a recorded deviation as for
  RFC 0001. The implementation (community, role-profiles, site) is left to a separate release wave.
  The RFC does not change the Guide text.
- `rfcs/README.md`: RFC 0002 in the index.
- `HISTORY.md`: table of the changes from 0.2 to 0.3 that the narrative did not list.

### Changed

- **§9.1, scripted functional tests**: **replaced rule**. The test agent MUST NOT fix on its own either the
  candidate or its own test script; it reports every error to the AI Coordinator, which assigns the fix
  (MUST NOT, MUST, MAY). The sentence that let the agent fix gross errors on its own is removed.
- **§10, Backbone**: **replaced rule**. The first usable path runs through the Backbone in minimal form,
  together with the Brain and the essential interfaces; the Backbone is then completed before the other
  components are extended (MUST). "Built before all other components" is removed. Component contract refers
  to it.
- **§5, E5 Drift budget** (MUST broadened): expressed in spending and in time; class changes are also
  reported as an item of their own.
- **§7, Retrospective**: a model can be changed only among those the Role Profile enables and the mandate
  admits; operational decisions are the micro-decisions that touch neither approved Decisions nor reserved
  matters.
- **§8, Gates**: the AI Coordinator sets the gates and communicates them at the start of Discovery.
- **§14.1, Level 0 and Level 1 · Method** (MUST broadened): at level 0 the documents for the Human Manager
  include the milestone plan within the project record, the business risks within the cycle review, the High
  Level Architectural View and the progress dashboard; at level 1 the milestone plan and the business risks
  of the Risk Log become documents of their own.
- **§1 and §14**: "business owner" becomes "Human Manager" in three places.
- Title block, `README.md` and row R002 of `TRACEABILITY.md`: version 1.0.0-rc.3.
- `TRACEABILITY.md`: thirty rows marked "RFC 0003" for the new or changed paragraphs; all earlier rows kept.

### Fixed

- CI, `compliance.yml`: the local-path check removes http(s) URLs from the matched lines and matches
  again, so a path segment inside a URL (such as `/home/` in an official ISO URL) is no longer flagged.
  The block is the one of `role-profiles` v0.4.1 (the whole workflow file is now identical to that one).
  Change Requests CR-005 and CR-006 of the method project.

## [1.0.0-rc.2] - 2026-11-26

Second release candidate. Not yet in force. It implements [RFC 0001](rfcs/0001-context-blinding-discovery.md),
proposed by the Steward on behalf of the working groups not yet formed, from change request CR-003 and
the Human Manager's decisions Do-S03 to Do-S06. The Author accepted RFC 0001 on 26 November 2026, before
the end of its comment period (Do-S07, a recorded deviation), and decided its open points (Do-S08,
Do-S09).
Obligations are added or broadened, and one rule is replaced: convergence passes from a single model as
functional analyst to the Design Thinking Facilitator (see RFC 0001, "Rules replaced"). The Guide is not in
force, so the change is released as the next candidate.

### Added

- **§3, new principle "Context Consistency and Independence"** (MUST): agents that work on the same
  information share context; agents whose role needs divergence or independence work in independent
  contexts; the AI Coordinator applies it when it forms AI Squads and Discovery groups, and throughout
  execution.
- **§4, AI Reviewer** (MUST, SHOULD): extends the process reviewer to continuous monitoring of the framework
  and project KPIs, in parallel with the AI Coordinator and under hard blinding; a different model SHOULD
  be used where available (PA-6 B). It reports deviations to the AI Coordinator, which evaluates them
  and answers; critical or unaccepted deviations also go to the Human Manager in the Manager View
  (Do-S08). Its suggestions are data, not commands (MUST, MUST NOT).
- **§7, agent blinding**: hard blinding (MUST, MAY: environment, binding prompt, optional local model
  without retrieval) for the AI Coordinator, the AI Reviewer, the Design Thinking Facilitator and the
  Discovery reviewers; soft blinding with a context RACI (R, C, I) handed to each agent of an AI Squad.
  Blinding concerns project information, not the model's general knowledge (Do-S06).
- **§7, a new agent for every Work Package** (MUST), with a Work Package handover abstract at closing.
- **§8, Discovery as Design Thinking AI** (MUST): Discovery at the start of every project, tracked in the
  activity tree; the Discovery group, not an AI Squad, with independent contexts; Business Analyst and
  User Personas as project instances of qualified templates (Do-S04, PA-7 kept); executors under soft
  blinding and reviewers under hard blinding; the Discovery reviewers are the reviewer profiles of the
  governance domains the project touches, security and privacy always present (Do-S09); the Discovery
  report for the Human Manager.
- **§8, Design and planning as a Work Package** (MUST, MUST NOT): a dedicated Work Package that the AI
  Coordinator assigns and does not perform.
- **§8.1, Roles in the Discovery group and Discovery procedure** (descriptive): the functional analyst
  links business needs to the solutions of UX-UI designer and architects (Do-S05); the Facilitator's
  rounds; MOC means mock-up.
- `rfcs/0001-context-blinding-discovery.md`, with the audit of the principle in its appendix.

### Changed

- **§8, Convergence**: led by the Design Thinking Facilitator instead of a single model as functional
  analyst. Replaced rule, listed in RFC 0001. The first draft of Scope Management holds Vision,
  Principles, Decisions, success criteria and open points; the Human Manager approves the Vision at the
  end of Discovery, as in 1.0.0-rc.1.
- **§8, Phases and decisions**: Discovery yields the first draft of Scope Management; Design and planning
  refines its Principles and Decisions. The approvals, and the freezing of the Principles at the end of
  planning, are unchanged.
- **§7, Shared context, except for the unit tester**: a team shares one context within a Work Package.
  The unit tester rule is unchanged.
- **§8.1, Who works in each phase**: Discovery by the Discovery group; Design and planning by the team of a
  dedicated Work Package, without the AI Coordinator.
- **§9, Work Package record**: adds the context RACI and the Work Package handover abstracts (MUST
  broadened).
- **§9.1, Test types**: simulated-user functional tests are run by the User Personas (Do-S03). "Who
  supervises tests" keeps the PA-8 wording.
- **§3**: "Three principles" becomes "Four principles". Title block, `README.md` and row R002 of
  `TRACEABILITY.md`: version 1.0.0-rc.2.
- `TRACEABILITY.md`: twenty-one rows marked "RFC 0001" for the new or changed paragraphs; all earlier rows kept.
- `rfcs/README.md`: RFC 0001 in the index, accepted.
- **Verification note (D-VER-1).** The "Count check" of `TRACEABILITY.md` declares that key words in the
  boxed community-maintained notes, the §0 note on community-maintained sections and §15 Changing the
  method are not counted, since they carry RFC-process rules with no coverage row. It documents how the
  traceability check counts; no rule changes.

### Removed

- No rule without a replacement. The ten Guide lines that changed are quoted, old and new, in RFC 0001,
  "Rules replaced"; the only replaced rule is the convergence rule.

### Fixed

- **1.0.0-rc.1 entry, "Community-maintained sections"**: it listed the phase playbooks (§8.1) among the
  community-maintained sections. Under the Author's ratification (PA-1 × D-OPEN-4) only the adoption
  levels, the Digital Seniority catalogue and the test practices are community-maintained; §8.1 is
  maintained by the Author. The Guide text was already correct.

## [1.0.0-rc.1] - 2026-11-26

First release candidate of the Eiraman Guide. Not yet in force. It supersedes the Italian specification
0.3, which stays in `history/` as a non-normative copy.

The same normative content was published on 25 November 2026, during the restricted launch, under the
label "1.0-rc" (commit `f824888` of `github.com/eiraman/guide`, not tagged). This release adds only the
version label and the release files below; the tag `v1.0.0-rc.1` goes on the release commit of
26 November 2026, not retroactively on `f824888`.

Release changes against `f824888`:

- Version label normalised to Semantic Versioning: "1.0-rc" is now `1.0.0-rc.1` in the title block, in
  `README.md` and in row R002 of `TRACEABILITY.md`. No rule changes. Earlier records that say "v1.0-rc"
  (`AUTHOR-RATIFICATION.md`, the title of `TRACEABILITY.md`) refer to the same version.
- This changelog, and the CI workflow `changelog.yml`.

The main changes from the Italian specification 0.3, in summary. The row-by-row mapping is in
[TRACEABILITY.md](TRACEABILITY.md) (189 rows, each mapped to exactly one Guide paragraph), and the
editorial choices with their reasons are in [AUTHOR-RATIFICATION.md](AUTHOR-RATIFICATION.md) (PA-1 to PA-15).

### Changed

- **Language and licence.** Canonical English, under CC BY-SA 4.0; an Italian translation will follow.
  Copies of the specification distributed earlier keep CC BY-NC-ND 4.0.
- **Split of the method.** The specification 0.3 is split into this Guide (the stable core, changed only
  by RFC decided by the Author), the Extended Framework, the Tools and the Cases.
- **Normative language (PA-12).** Every normative rule carries an RFC 2119 / RFC 8174 key word in capitals
  (MUST, MUST NOT, SHOULD, SHOULD NOT, MAY); descriptive text carries none.
- **No numbers (PA-2).** The Guide describes each mechanism without its value. The mandate sets the values;
  the Extended Framework publishes indicative values (Guidance). This covers, among others, the Wave cost
  thresholds and the default number of candidates.
- **Definition (PA-10).** "Eiraman is a management method for governed vibe coding: AI-built software
  directed by a Human Manager."
- **Different model for security and personal data (PA-6).** A recommendation at every adoption level
  (SHOULD), with the level of independence achieved recorded (MUST).
- **Vendor neutrality (PA-3).** No model or tool names; Digital Seniority levels SD1–SD5 are described by
  task, and the mapping to providers lives in the Tools.
- **Legal anchoring (PA-11).** Exclusions and requirements by category, neutral to jurisdiction; the EU
  legal profile moves to the Extended Framework.
- **Examples (PA-13).** Generic examples only, with no project names; internal references of the
  specification were removed.
- **Terminology (PA-9).** Human Manager, AI Coordinator, tier, SD level, adoption level.

### Added

- **Broad Guide (PA-1 C).** The Digital Seniority catalogue rules (§7.1), the phase playbooks (§8.1), the
  test practices (§9.1) and the requirements per adoption level (§14.1, §14.2) are in the Guide. All but
  the phase playbooks are community-maintained sections, kept by the working groups and accepted by the
  Author by RFC; the phase playbooks are maintained by the Author (corrected in 1.0.0-rc.2).
- **Changing the method.** Maintainers and working groups for the Extended Framework, and the RFC process
  for the Guide (§4, §15).
- `history/`: the Italian specification 0.3, non-normative, under CC BY-SA 4.0; `rfcs/` with the RFC
  template.

### Removed

- The DCO rule (PA-5): it lives only in `CONTRIBUTING.md` of the organisation.
- "The method as an Eiraman project" (PA-4) as a Guide rule: it stays a practice of the Author.
- Citations in the Guide body (PA-15): sources go to the body of knowledge of the Extended Framework.

## Before 1.0.0-rc.1

The method was published before as an Italian specification, numbered 0.1, 0.2 and 0.3 (November 2026),
which are not versions of this Guide and were not released from this repository. Their content is
summarised in [HISTORY.md](HISTORY.md); the text of 0.3 is in [history/](history/).

[Unreleased]: https://github.com/eiraman/guide/compare/v1.0.0-rc.10...main
[1.0.0-rc.10]: https://github.com/eiraman/guide/compare/v1.0.0-rc.9...v1.0.0-rc.10
[1.0.0-rc.9]: https://github.com/eiraman/guide/compare/v1.0.0-rc.8...v1.0.0-rc.9
[1.0.0-rc.8]: https://github.com/eiraman/guide/compare/v1.0.0-rc.7...v1.0.0-rc.8
[1.0.0-rc.7]: https://github.com/eiraman/guide/compare/v1.0.0-rc.6...v1.0.0-rc.7
[1.0.0-rc.6]: https://github.com/eiraman/guide/compare/v1.0.0-rc.5...v1.0.0-rc.6
[1.0.0-rc.5]: https://github.com/eiraman/guide/compare/v1.0.0-rc.4...v1.0.0-rc.5
[1.0.0-rc.4]: https://github.com/eiraman/guide/compare/v1.0.0-rc.3...v1.0.0-rc.4
[1.0.0-rc.3]: https://github.com/eiraman/guide/compare/v1.0.0-rc.2...v1.0.0-rc.3
[1.0.0-rc.2]: https://github.com/eiraman/guide/compare/v1.0.0-rc.1...v1.0.0-rc.2
[1.0.0-rc.1]: https://github.com/eiraman/guide/releases/tag/v1.0.0-rc.1
