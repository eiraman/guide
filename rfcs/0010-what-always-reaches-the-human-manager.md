<!--
SPDX-FileCopyrightText: 2026 Paolo Ungari and contributors
SPDX-License-Identifier: CC-BY-SA-4.0
-->

# RFC 0010: What always reaches the Human Manager

- **Author(s):** the Author, by request; text drafted by the AI Coordinator of change request CR-061
- **Accountable human:** Paolo Ungari (Author)
- **AI-Use:** substantial (CONTRIBUTING.md §3)
- **Assisted-by:** Claude (Claude Code)
- **Conflicts of interest:** none
- **Owner of the decision:** Author (Guide)
- **Affected artifacts:** Guide §4, §5, §8; `TRACEABILITY.md`; the Italian translation. In a separate release: the Role Profiles and Tools of the AI Manager and the AI Coordinator
- **State:** draft
- **Dates:** opened 2026-12-28 · comment period ends 2027-01-11
- **Change requests:** CR-061 (decisions D-061-1, D-061-2, D-061-3) of the project "Eiraman Open Framework"
- **Replaces in part:** RFC 0008, on the approvals that the AI Manager decides in the Human Manager's stead

## Summary

The approval of the first mandate, the matters that the mandate reserves to the Human Manager, and the acceptance or rejection of the result always reach the Human Manager; the AI Manager does not decide them in their stead. §4 holds, in one place, the complete list of what always reaches the Human Manager, and the other paragraphs refer to it.

## Motivation

A reader of 1.0.0-rc.9 cannot tell which decisions will always reach the person who directs the project. §4 gives the acceptance of the result to the Human Manager, while §8 (Phases and decisions) lets the decisions of each phase be taken through the AI Manager; §5 sends every Do, reserved matters included, through the AI Manager, which may decide it; §4 and §8 can be read as letting the AI Manager approve the mandate. Asked whether reserved matters, acceptance and the first mandate always reach the person, the Human Manager decided: «Sì, tutte e tre» (*"Yes, all three"*).

## Proposal

The proposed text is in `EIRAMAN-GUIDE.md` 1.0.0-rc.10.

**§4, Approvals in the Human Manager's stead**, new text:

> **Approvals in the Human Manager's stead.** The AI Coordinator MUST send to the AI Manager the approvals, Do escalations and questions that this Guide gives to the Human Manager. The AI Manager decides them in the Human Manager's stead when it can assume the answer from the information received, within the delegation that the mandate records (second law), and brings them to the Human Manager when the information is critical to proceed and cannot be assumed (first law). Under the first law, the context is what the Human Manager gave: what was asked, the information supplied, the security chosen and the budget. A result obtained by changing that context is not the task completed in the best way, it is another task. The following MUST always reach the Human Manager, and the AI Manager MUST NOT decide them in their stead; this is the complete list, to which the other paragraphs of this Guide refer:
> - the approval of the first mandate of the project;
> - the matters that the mandate reserves to the Human Manager (§5, E1), except that in the informative mode (§14) personal data and third parties do not reach them as a Do on that ground alone (§5, Do);
> - the acceptance or rejection of the result;
> - a higher spending cap and any change of what was asked or of the security chosen;
> - the Vision, when the outcome of the judge of Discovery is not «convergent», that is «convergent with reservations» or «not convergent» (§8, Convergence);
> - information that is critical to proceed and cannot be assumed.
>
> Other decisions, one-way doors included, it decides itself within the delegation of the mandate. Its decisions are recorded as its own, with the law it applied, and the Human Manager's decisions with their words; both are visible in the Manager View, because the Human Manager's time and accountability (§4) require it.

**§4, AI Manager.** The sentence "what follows describes how the laws lead it to act, not limits beside them" adds: "except the list of what it does not decide (Approvals in the Human Manager's stead)".

**§4, Human Manager, second item.** Old: "…and MUST accept or reject the result;". New: "…and MUST accept or reject the result themselves: the AI Manager never decides it in their stead, even when the request reaches them through it (Approvals in the Human Manager's stead);".

**§5, Do through the AI Manager.** The reference to §4 adds: "which lists what it does not decide, the mandate's reserved matters among it".

**§8, Phases and decisions.** The reference to §4 adds: "which lists what only the Human Manager decides".

**Not changed, on purpose.** Reserved matters are those that the mandate reserves (§5, E1). The exception of the informative mode on personal data and third parties stays. The approval of the design, the other one-way doors and every decision not in the list stay with the AI Manager within the delegation of the mandate. Silence never approves a Do (§5).

## Reversibility

The rule restricts what the AI Manager may decide (MINOR in the sense of VERSIONING). While the Guide is a release candidate, rolling back costs a new candidate from 1.0.0-rc.9 (tag `v1.0.0-rc.9`). After a 1.0.0 release, giving these decisions back to the AI Manager would reverse an obligation and would need a new RFC.

## Impact

- **Adopters:** a project in progress brings these decisions to the Human Manager; work that needs them waits for the answer (§5, Silence never approves a Do). Applicability levels are unchanged.
- **Role Profiles:** the AI Manager and, where it records or routes these decisions, the AI Coordinator.
- **Tools:** those that record the approval of the mandate, a reserved matter or the acceptance as a decision of the AI Manager.
- **Translations:** the Italian translation is aligned in the same candidate (`1.0.0-rc.10+it.1`).
- **Key words:** MUST 450 → 451, MUST NOT 80 → 81; the others are unchanged.

## Alternatives

- **Do nothing.** The reader cannot tell which decisions reach the person. Not chosen.
- **The AI Manager decides them when it can assume the answer, and records it.** The rule of 1.0.0-rc.9 for reserved matters. Not chosen by the Human Manager.
- **Repeat the rule in each paragraph.** Not chosen (D-061-3): one list, referred to.

## Acceptance evidence

- `TRACEABILITY.md`: all earlier rows kept; rows CR061-01 to CR061-05.
- Key words of the English and the Italian text equal section by section.
- Independent review of the diff against 1.0.0-rc.9 before release.
- **Not measured.** The rule has not been tried in a real project.

## Open questions

1. **Later changes of the mandate.** The list names the approval of the first mandate. A later change of what was asked, of the spending cap or of the security chosen reaches the Human Manager; whether other later changes, such as a change of the delegation or of the reserved matters, also always reach them is not stated.
2. **Running above the qualified level.** §14.2 asks an explicit decision of the Human Manager, which the AI Manager can take in their stead under §4, unless the mandate reserves the matter or the decision changes the security chosen.
3. **Principles at the end of Design.** When the mandate reserves «impact on Vision, Principles or success criteria», whether the approval of the proposed Principles at the end of Design and planning (§8) always reaches the Human Manager is not stated.
4. **New version of a project.** Whether the mandate of a new version of a project counts as a first mandate is not stated.

## Decision

*Filled in by the owner.* Accepted | Rejected | Postponed, on <date>, by <role>.

Written reasons:
