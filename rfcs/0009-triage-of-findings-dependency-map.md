<!--
SPDX-FileCopyrightText: 2026 Paolo Ungari and contributors
SPDX-License-Identifier: CC-BY-SA-4.0
-->

# RFC 0009: Triage of review findings by the AI Manager, and the dependency map with the completeness and consistency check

- **Author(s):** the Author, by request; text drafted by the AI Coordinator of change requests CR-057 and CR-058
- **Accountable human:** Paolo Ungari (Author)
- **AI-Use:** substantial (CONTRIBUTING.md §3)
- **Assisted-by:** Claude (Claude Code)
- **Conflicts of interest:** none
- **Owner of the decision:** Author (Guide)
- **Affected artifacts:** Guide §4, §6, §8, §8.1, §9, §12, §14.1; `TRACEABILITY.md`; the Italian translation. In separate releases: the Role Profiles of the AI Manager, the AI Coordinator and the reviewers, and the Tools that build the report and the work orders
- **State:** accepted
- **Dates:** opened 2026-12-10 · comment period ends 2026-12-24 · accepted 2026-12-18, before the end of the comment period (deviation, see Decision)
- **Change requests:** CR-057 (decisions D-057-1, D-057-2, D-057-3, D-057-5) and CR-058 (decisions D-058-1 to D-058-4) of the project "Eiraman Open Framework"; and, as two refinements of the same candidate, lessons L7 and L9 of CR-059
- **Replaces in part:** nothing; it adds to RFC 0008 (the AI Manager, its four laws and its derogations)

## Summary

Two changes to how a candidate is reviewed and closed. First (CR-057), every review finding reaches the AI Manager in one report, classified in three classes of severity, and the AI Manager sorts each finding, under its laws, into one of four choices: bring it to the Human Manager, have it executed now, defer it to the next version, or ignore it. Deferred findings go into a list visible to the Human Manager. The closing rules of §9 and §6 gain an explicit exception: the AI Manager may have a package closed with a deferred or ignored finding, a mandatory check not passed included, by recording the choice. A new round of correction starts only for the findings chosen to be executed. Second (CR-058), the project keeps a dependency map, produced in Design and updated with the code; from it the AI Coordinator derives, before a Work Package that changes something, the list of impacts, and before closing it runs a completeness and consistency check that the independent reviewer controls. Two refinements from CR-059 follow in the same candidate: a message that fails the format check keeps its content and only the form is redone (§12), and the maximum number of correction rounds is the last safeguard, raised only after a check (§9).

## Motivation

**What the Human Manager asked (CR-057).** To reach the first version of a product early and improve it afterwards, and to avoid days of work on findings before the Human Manager has seen the product. The AI Manager already decides in the Human Manager's stead within the delegation (§4, RFC 0008); this change gives it the same role for the findings of reviews. Closing a package with a known finding of little weight lets the first version arrive early; the choice is recorded and the finding stays visible. Asked whether the closing rules should allow this, the Human Manager decided: «Sì, con registrazione» (*"Yes, with a record"*). The Human Manager excluded a fixed moment at which the product must be shown: asked whether to add one, the answer was «No, solo il triage» (*"No, only the triage"*). The text therefore adds no such rule.

**Motivation of CR-058.** A change should reach everything that depends on it, and a candidate should be complete and coherent before it is closed. Without a record of what uses what, the AI Coordinator and the builder find the dependents by search at the end of the work, and a reference to the old form can remain in a document, a test or a data file. A map of the dependencies, kept with the code, makes the impacts a list known before the work starts and checkable when it ends.

**Gap in the Guide.** Before this RFC the Guide says that a review has an outcome and that dissent or missing proof keeps a package open (§9), and that the AI Manager has verified work not redone (§4), but it has no common scale for the weight of a finding, no rule on who may defer or ignore one, no list of what was deferred, and no artifact that records dependencies.

## Proposal

The proposed text is in `EIRAMAN-GUIDE.md` 1.0.0-rc.9. The paragraphs below give the change as Old / New for the passages that existed; new paragraphs are shown in full.

**§4, AI Manager, list of what it does.** Old: no item on findings. New, after the item on accepting a positive outcome: "sorts the findings of the reviews into four choices and records each one, under its laws, so that a finding of less weight does not hold back the version (Triage of findings);".

**§4, new paragraph before Derogations of the AI Manager.**

> **Triage of findings.** When a package is reviewed, the report of the independent reviewer gives every finding one of three classes of severity (§6, Classes of severity). For each candidate the AI Coordinator MUST deliver to the AI Manager one report only, with the findings so classified and the outcome of the completeness and consistency check (§9, Dependency map). The AI Manager MUST sort every finding, under its laws, into one of four choices: bring it to the Human Manager; have it executed now, which it does for the findings it confirms as blocking and for the mandatory findings of low cost; defer it to the next version; or ignore it. For a mandatory finding of high cost the AI Manager MUST estimate the cost, in spending, context and the Human Manager's time (third law), and choose among executing it, deferring it and bringing it to the Human Manager. Each choice MUST be recorded with the law applied and the reason. A new round of correction MUST start only for the findings chosen to be executed, and a report MUST NOT start one on its own. The limits of the first law stay: the AI Manager MUST NOT defer or ignore a finding that changes what was asked, the spending cap or the security chosen by the Human Manager, and MUST bring it to the Human Manager; a wrong outcome of a security control is repeated, not left out (Derogations of the AI Manager). The findings deferred enter the list of deferred findings (§9, Deferred findings). The reports of the AI Reviewer and of the Security Officer stay attached to the Manager View unchanged. Closing a package with a finding deferred or ignored is allowed only as §9 sets (Definition of done).

**§4, AI Coordinator.** Old: the list ends with "MUST execute and record every derogation of the AI Manager." New: the item ends with a semicolon and a new item follows: "MUST, before opening a Work Package that changes something, derive from the dependency map the list of impacts and put it in the work order of the builder, and MUST, before closing the package, run the completeness and consistency check (§9, Dependency map)."

**§6, new paragraph after Review by samples.**

> **Classes of severity.** The report of an independent review MUST give every finding one of three classes of severity: *blocking*, when the candidate cannot be accepted as it is; *mandatory*, when a criterion fixed before construction is not met but the candidate can be used; *optional*, when the finding is an improvement beyond those criteria. The class is the severity of the finding, not the type of the defect. The AI Manager confirms the class blocking in the triage (§4, Triage of findings). When the package is reviewed, the reviewer MUST also check the outcome of the completeness and consistency check that the AI Coordinator runs before closing a package (§9, Dependency map).

**§8, Phases and decisions, Design and planning, and §8.1, Design and planning.** Old: "yields the architectural views, contracts, backlog, …" and "produce the architectural design, the Product Backlog and its workstreams, …". New: "…contracts, the dependency map (§9), backlog, …" and "…the architectural design, the dependency map (§9), the Product Backlog and its workstreams, …".

**§9, Definition of done.** Old ends: "A change to the candidate MUST reopen the affected checks." New adds: "As an exception, the AI Manager MAY have a package closed with a finding that it defers or ignores in the triage (§4, Triage of findings), a mandatory check not passed included, but only by recording the choice with the law applied and the reason. A choice so recorded is not dissent under Dissent or missing proof, and the finding stays readable: in the report attached to the Manager View and, for a deferred finding, in the list of deferred findings (§9, Deferred findings). The exception does not lift the limits of the triage: what changes what was asked, the spending cap or the security chosen goes to the Human Manager, and a wrong outcome of a security control is repeated; in the blocking mode (§14) the rules of §14 cannot be waived this way."

**§9, Dissent or missing proof.** Old: "The package MUST stay open." New: "The package MUST stay open, except for a choice recorded under the exception of Definition of done, which is not dissent."

**§6, Review by samples, permanent check.** Old ends: "…which MUST run at every later review of the same area." New adds: "A deferred defect becomes a permanent check when it is corrected, an ignored one does not (§9, Definition of done)."

**§9, two new paragraphs before Deterministic anchors.**

> **Dependency map.** The project MUST keep a dependency map, a versioned artifact of the project: for each component (a module, a file or group of files, a datum, an interface, a document or a test), what it uses and what uses it. Design and planning MUST produce it (§8). In construction the map MUST be updated together with the code, in the same candidate as the Work Package that changes a dependency. Before opening a Work Package that changes something, the AI Coordinator MUST derive from the map the list of impacts, that is everything that depends on what the package touches, and MUST put it in the work order of the builder. Before closing the package, the AI Coordinator MUST run the completeness and consistency check: every item of the list of impacts MUST have been treated, that is changed, or checked and left unchanged with the reason recorded, and a reference to the old form MUST NOT remain. The outcome MUST go into the report for the AI Manager (§4, Triage of findings) and, when the package is reviewed (§6, Review by samples), the independent reviewer MUST check it (§6, Classes of severity). This check is distinct from the completeness check of documents (§12).
>
> **Deferred findings.** The findings that the AI Manager defers (§4, Triage of findings) MUST enter a list for the next version, each with its class of severity, the law applied and the reason. The list MUST be visible to the Human Manager in the Manager View.

**§9, Work Package record (CR-059, lesson L9).** Old ends: "…when the rounds are exhausted, the AI Coordinator MUST send an open choice to the AI Manager." New adds: "The maximum number of correction rounds is the last safeguard; the check comes first, and the AI Manager MAY raise it only if whoever decides sees what happened in the previous rounds, the register reports what really happened, and the stop works and has been tried, and MUST record it."

**§12, Messages between agents (CR-059, lesson L7).** Old: "…a message that fails it is not delivered." New: "…a message that fails it is not delivered as a message: its content is kept and only the form is redone."

**§9, Manager View.** Old: "…the AI Manager's own decisions with their reasons, and the Human Manager's decisions in their words." New: "…the AI Manager's own decisions with their reasons, the list of deferred findings, and the Human Manager's decisions in their words."

**§12, Three layers of documentation, Operational; §14.1, Operational documents.** The dependency map is added to the operational list and to the operational documents required at every level.

**Not changed, on purpose.** The reports of the AI Reviewer and of the Security Officer stay attached to the Manager View unchanged (§4). The class of severity is not the type of defect that the Role Profiles may record. The limits of the first law and of §14 are not touched by the exception. No rule makes the Human Manager see the product at a fixed moment.

## Reversibility

Obligations are added (MINOR in the sense of VERSIONING), and one is weakened by decision: a package may close with a deferred or ignored finding, a mandatory check not passed included, if the choice is recorded. Projects must keep the dependency map and deliver one classified report per candidate. While the Guide is a release candidate, rolling back costs a new candidate from 1.0.0-rc.8 (tag `v1.0.0-rc.8`). After a 1.0.0 release, removing the map would be a change of obligations and would need a new RFC.

## Impact

- **Normative.** RFC 2119 key words in `EIRAMAN-GUIDE.md`, per section, as MUST NOT / MUST / SHOULD NOT / SHOULD / MAY:

  | Section | 1.0.0-rc.8 | 1.0.0-rc.9 |
  |---|---|---|
  | §4 | 2 / 31 / 0 / 1 / 1 | 4 / 39 / 0 / 1 / 1 |
  | §6 | 2 / 30 / 0 / 3 / 1 | 2 / 32 / 0 / 3 / 1 |
  | §9 | 8 / 37 / 0 / 0 / 5 | 9 / 49 / 0 / 0 / 7 |
  | Total | 77 / 428 / 3 / 7 / 37 | 80 / 450 / 3 / 7 / 39 |

  The other sections are unchanged in count. No key word is removed; the exception in Definition of done weakens the rule on closing and is recorded in the changelog under Changed.
- **Adopters.** The AI Manager sorts the findings of every candidate and keeps the list of deferred findings in the Manager View; the AI Coordinator derives the list of impacts and runs the completeness and consistency check; the project keeps a dependency map. The cost is the upkeep of the map; the saving is the rounds of correction that the triage does not start.
- **Role Profiles.** The profiles of the AI Manager, the AI Coordinator and the reviewers need to carry the classes of severity, the four choices and the check; the registry follows this release.
- **Tools.** The Tools that build the work order and the report need a field for the list of impacts and one for the classes of severity; the Guide asks no more of them than that.
- **Translations.** The Italian translation is aligned in the same candidate (`1.0.0-rc.9+it.1`) with the same key words section by section.

## Alternatives

- **Do nothing.** Every finding keeps starting a round of correction, and the cost of a finding of little weight equals that of a blocking one. Not chosen.
- **A fixed moment at which the Human Manager sees the product.** Excluded by the Human Manager («No, solo il triage»).
- **The AI Coordinator sorts the findings.** Not chosen: the AI Coordinator is at the base of the pyramid and cannot take the decisions that the first three laws give to the AI Manager.
- **Two reports, one from the reviewer and one from the AI Coordinator.** Not chosen (D-057-1): one report per candidate, so that the AI Manager reads once.
- **No limits on what may be deferred.** Not chosen: the limits of the first law (what was asked, the spending cap, the security chosen) were already in force and stay.
- **A dependency map only when the project asks for it.** Not chosen (D-058-1, D-058-2): the list of impacts and the check depend on it, and a map not kept with the code goes stale.

## Acceptance evidence

- `TRACEABILITY.md`: all earlier rows kept; rows CR057-01 to CR057-08 and CR058-01 to CR058-05.
- Key words of the English and the Italian text equal section by section (80 MUST NOT, 450 MUST, 3 SHOULD NOT, 7 SHOULD, 39 MAY).
- No provider, model or tool named in the new text of the Guide; no local path.
- Independent review of the diff against 1.0.0-rc.8: every changed line maps to this RFC or to the changelog.
- **Not measured.** The rules have not been tried in a real pilot; their effect on cost and on rounds of correction is to be measured, as §15 asks.

## Open questions

1. **The kit.** The Role Profiles and the Tools do not yet carry the classes of severity, the four choices, the list of deferred findings or the dependency map; until they do, a project run on the kit of 1.0.0-rc.8 cannot follow these rules fully.
2. **Cost threshold.** The Guide does not say what a mandatory finding of "low cost" is; the AI Manager judges it from its estimate (third law). Whether the mandate should set a figure is left open.
3. **Granularity of the map.** The Guide names the kinds of component but not the level of detail; the Extended Framework may give a template.
4. **Classes and the Security Officer.** The Security Officer's report is attached unchanged; whether its findings use the same three classes is left to its Role Profile.

## Decision

**Accepted**, on 2026-12-18, by the Author: the decisions of CR-057 (D-057-1, D-057-2, D-057-3, D-057-5) and of CR-058 (D-058-1 to D-058-4), and the two refinements of CR-059 (lessons L7 and L9), as written in this RFC.

Written reasons: the first version of a product should reach the Human Manager early and be improved afterwards, so a finding of less weight must not hold a version back, and each choice on a finding is recorded with the law applied and the reason. A change must reach everything that depends on it before a package is closed, and a map kept with the code makes that check possible. The two refinements keep work from being lost for a matter of form, and put control before a cap is lifted.

**Deviation from the comment period.** The decision was taken before the end of the comment period (2026-12-24), as for RFC 0006, RFC 0007 and RFC 0008. The deviation is recorded here and in the changelog; it does not change the process for later RFCs, and the founding contributors may reopen any point with a new RFC.

**Implementation.** Applied in candidate 1.0.0-rc.9 of the Guide, which is not measured.
