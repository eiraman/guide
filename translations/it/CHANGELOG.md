<!--
SPDX-FileCopyrightText: 2026 Paolo Ungari and contributors
SPDX-License-Identifier: CC-BY-SA-4.0
-->

# Changelog of the Italian translation

All notable changes to the Italian translation of the Eiraman Guide,
[EIRAMAN-GUIDE.it.md](EIRAMAN-GUIDE.it.md), and to its glossary, [GLOSSARY.it.md](GLOSSARY.it.md), are
documented in this file. The format is based on [Keep a Changelog 1.1](https://keepachangelog.com/en/1.1.0/).
The English Guide, [EIRAMAN-GUIDE.md](../../EIRAMAN-GUIDE.md), is canonical and prevails in case of
difference; its changes are in the repository [CHANGELOG.md](../../CHANGELOG.md).

**Version scheme.** The version of the translation is the version of the English Guide it translates,
followed by the build metadata `+it.N`, where `N` is the revision of the translation of that source version,
numbered from 1: `1.0.0-rc.7+it.1`. In [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html) build
metadata does not change precedence, so the translation never ranks above or below its source; the order of the revisions `+it.N` is set by `N` by
convention, not by SemVer precedence. A fix to the
translation of the same source increments `N`; a translation of a new Guide version starts again at `+it.1`.
The version source is the "Nota alla traduzione" at the top of `EIRAMAN-GUIDE.it.md`. The glossary and the notes on the
source are part of the translation and share its version. The translation is not tagged on its own: it is released with a tag of
the `guide` repository.

## [Unreleased]

## [1.0.0-rc.10+it.1] - 2027-01-01

Translation of The Eiraman Guide 1.0.0-rc.10 (commit `c551d61`), which implements CR-061 of the method project
([RFC 0010](../../rfcs/0010-what-always-reaches-the-human-manager.md), accepted). It starts from
`1.0.0-rc.9+it.1`, whose text is kept wherever the source is unchanged. Key words as in the source: the totals are
451 DEVE/DEVONO, 81 NON DEVE/NON DEVONO, 7 DOVREBBE/DOVREBBERO, 3 NON DOVREBBE/NON DOVREBBERO and 39 PUÒ/POSSONO,
the same as the English text section by section (§4: +1 DEVE and +1 NON DEVE).

### Changed

- **§4**: «Approvazioni in vece del Manager umano» holds the complete list of what always reaches the Human Manager;
  in the item on the Human Manager, the person accepts or rejects the result themselves and the Manager AI never decides
  it in their stead; the sentence on the four laws of the
  Manager AI names the list as its one exception.
- **§5** «Do attraverso il Manager AI» and **§8** «Fasi e decisioni»: they refer to the list.
- Title block and «Nota alla traduzione»: version 1.0.0-rc.10; the note cites the commit of the source (`c551d61`).
- `SOURCE-NOTES.md`: the source is 1.0.0-rc.10, point 18 included; the quotations of the points were checked again
  by script in the English text and are unchanged.

## [1.0.0-rc.9+it.1] - 2026-12-18

Translation of The Eiraman Guide 1.0.0-rc.9 (commit `0825a1f`), which implements change requests
CR-057 and CR-058, with two refinements of CR-059 ([RFC 0009](../../rfcs/0009-triage-of-findings-dependency-map.md)). It starts from
`1.0.0-rc.8+it.1`, whose text is kept wherever the source is unchanged.
Key words as in the source: the totals are 450 DEVE/DEVONO, 80 NON DEVE/NON DEVONO, 7 DOVREBBE/DOVREBBERO, 3 NON
DOVREBBE/NON DOVREBBERO and 39 PUÒ/POSSONO, the same as the English text section by section (§4, §6 and §9 change:
+8 DEVE and +2 NON DEVE, +2 DEVE, +12 DEVE, +1 NON DEVE and +2 PUÒ).

### Changed

- **§4**: the new paragraph «Triage dei rilievi», the new item on the Manager AI («smista i rilievi…») and the new
  item on the Coordinatore AI (elenco degli impatti e verifica di completezza e coerenza).
- **§6**: the new paragraph «Classi di gravità».
- **§8, §8.1**: «la mappa delle dipendenze (§9)» among the products of Design e planning.
- **§9**: the new paragraphs «Mappa delle dipendenze» and «Rilievi rimandati»; «Definizione di completato» (the
  explicit exception of the Manager AI, by decision of the Human Manager), «Dissenso o prova mancante» and «Vista del
  Manager» extended; §6 «Revisione a campione»: deferred and ignored defects and the permanent check; «Scheda del Work
  Package» (CR-059, L9): the maximum number of correction rounds is the last safeguard, and the Manager AI PUÒ raise it
  only under three conditions (the last: «la fermata funziona ed è stata provata») and DEVE record it (+1 DEVE, +1 PUÒ).
- **§12, §14.1**: the mappa delle dipendenze joins the operational layer and the operational documents; §12 «Messaggi tra
  agenti» (CR-059, L7): a message that fails the format check is not delivered as a message, its content is kept and
  only the form is redone (no key word added).
- Title block and «Nota alla traduzione»: version 1.0.0-rc.9, December 2026; the note cites the commit of the source
  (`0825a1f`), as the one of rc.8 did.
- `GLOSSARY.it.md`: severity classes (blocking, mandatory, optional: bloccante, mandatorio, facoltativo), triage of
  findings, deferred findings, dependency map, list of impacts, completeness and consistency check.
- `SOURCE-NOTES.md`: the source is 1.0.0-rc.9; the quotations of the 37 points in force were checked again in both
  texts and are unchanged. `SOURCE-NOTES.md` names the commit of the last change of the English text.

## [1.0.0-rc.8+it.1] - 2026-12-05

Translation of The Eiraman Guide 1.0.0-rc.8 (commit `e626132`), which implements
change request CR-047. It starts from `1.0.0-rc.7+it.1`, whose text is kept wherever the source is unchanged.
Key words as in the source: the twelve rules add 24 DEVE/DEVONO, 3 NON
DEVE/NON DEVONO and 1 PUÒ/POSSONO, as the English text adds 24 MUST, 3 MUST NOT and 1 MAY (the 24th is the staffing check of rule 11, made normative at the independent review). With CR-048 (editorial review of the Guide, same
candidate) the totals are 428 DEVE/DEVONO, 77 NON DEVE/NON DEVONO, 7 DOVREBBE/DOVREBBERO, 3 NON DOVREBBE/NON
DOVREBBERO and 37 PUÒ/POSSONO, the same as the source section by section.

### Changed

- **§7, §8, §9, §6, §11, §9.1, §12**: the twelve rules of CR-047 translated in the paragraphs where the source
  puts them: «Un nuovo agente per ogni Work Package» (rules 1, 3, 5), «Fasi e decisioni» (rules 4, 11), «Scheda del
  Work Package» (rules 2, 7), «Revisione a campione» (rules 6, 7), «Vista del Manager» (rule 12), «Collaudo di
  accettazione» (rule 9), «Messaggi tra agenti» (rule 10) and the new paragraph «Isolamento dei test» (rule 8).
- Title block and «Nota alla traduzione»: version 1.0.0-rc.8, December 2026.
- `SOURCE-NOTES.md`, checked row by row against the rc.8 English and Italian texts after CR-047 and CR-048: the
  source is 1.0.0-rc.8, commit `e626132`, the last commit that changes the English text (was 1.0.0-rc.7, commit
  `47b3021`); point 18 names 1.0.0-rc.8; point 2 is withdrawn, kept with its number, because §15 «Misurare il
  metodo» has used SHOULD NOT since 1.0.0-rc.6 (commit `d39ce03`), so the key word is not in the definition
  only. The quotations of the other 37 points are still verbatim in the sections they name, in both texts,
  point 4 (§4, the two nearly identical sentences on liability) included; no point is removed or added.
- **CR-048, after the independent review**: the rewordings of the source are translated (§9 Vista del Manager (the Manager AI scrive fuori dalla Vista solo su una decisione riservata al Manager umano, alla chiusura di una fase o in caso di incidente; ogni altra questione DEVE andare alla Vista),
  §6 Revisione a campione, §7.1 and §9 on attempts and correction rounds, §7 registro delle lezioni, §8 Design e
  planning, §11 Isolamento dei test with «applicare un Deny all'avvio»); «Design e planning DEVE chiudersi» is the DEVE of rule 11, counted in the 24. The note «Nota alla traduzione» and this changelog no longer name the branch.
- **CR-047, alignment with the role-profiles registry** (role-profiles registry 0.13.0, decisions D1, D3, D4 of
  the AI Coordinator; D3 confirmed by the Human Manager on 5 December 2026), translated as in the source, with
  no key word added or removed:
  rule 1, «Ai ruoli che non ricevono il registro delle lezioni, gli Strumenti danno invece solo i file di prodotto
  che quegli abstract citano tra i loro artefatti» (D1); rule 5, the register goes to «ogni ruolo che non lavora
  in hard blinding o in un contesto indipendente», and the Design Thinking Facilitator and, «nei pacchetti di
  Scoperta», «i membri del gruppo di Scoperta» join the roles that do not receive it (D1); rule 8, the two proofs
  «DEVONO essere eseguite e registrate [...] con esito superato» and «Gli Strumenti DEVONO controllare la prova
  registrata e il suo esito» (D3); rule 12, «ogni altra questione DEVE andare alla Vista del Manager»; rule 10,
  «Un ordine di revisione di un Work Package di costruzione DEVE portare un campo fisso», and the orders the
  Tools build around a fixed object name it (D4); rule 2, «Per i pacchetti di fase che l'ambiente apre, la
  dipendenza della fase vale come dichiarata»; rule 6, the criteria enter «l'ordine di chi costruisce e del
  revisore», «Gli altri casi restano al revisore», and «chi costruisce DEVE ricevere la causa registrata dal
  revisore».
- **Terms**: «cicli di correzione» becomes «giri di correzione» in §7.1 and §9 (in this translation «ciclo» is the
  governance cycle; «giro» is already the term for *round*). `GLOSSARY.it.md` adds the terms of CR-047: registro
  delle lezioni, giri di correzione, insieme di regressione, controllo degli organici, isolamento dei test.
- **CR-048, aligned with the source**: the repetitions removed and the typos fixed in the English text are removed
  and fixed in the same places, with the same key words (§4, §6, §7, §8, §9, §10, §11, §12, §14, §14.2, §15); the
  Italian text takes the capitals of «gate di applicabilità» in §2.
- **CR-048, references**: «Hard blinding» by paragraph name in §7 «Un nuovo agente per ogni Work Package», and in §7.1 the only reference to §9 is to the correction rounds («giri di correzione»), as in the source. The version of the translation is not changed.

## [1.0.0-rc.7+it.1] - 2026-11-28

Translation of The Eiraman Guide 1.0.0-rc.7 (commit `47b3021`, not tagged), which implements
[RFC 0007](../../rfcs/0007-digital-seniority-pyramid.md) and
[RFC 0008](../../rfcs/0008-ai-manager-proportionate-discovery.md). It starts from `1.0.0-rc.6+it.1`, whose text
is kept wherever the source is unchanged. The translation was decided by the Human Manager (D-IT-1). Local
candidate: not tagged, not pushed.

Key words as in the source, section by section: in the whole text 414 DEVE/DEVONO, 75 NON DEVE/NON DEVONO, 7
DOVREBBE/DOVREBBERO, 3 NON DOVREBBE/NON DOVREBBERO and 38 PUÒ/POSSONO. The four laws of the AI Manager (§2) are
introduced by DEVE; the other sentences on the AI Manager are descriptive in the source and are rendered
without DEVE, NON DEVE or PUÒ.

### Added

- **§2**: the paragraph «Le leggi del Manager AI», with the four laws and how they work together.
- **§4**: the paragraphs «Approvazioni in vece del Manager umano» and «Deroghe del Manager AI»; three items of
  «Coordinatore AI» (state for the agents, open choices, derogations).
- **§5**: the paragraph «Do attraverso il Manager AI».
- **§7**: the paragraph «Onniscienza».
- **§8**: the paragraphs «Iterazioni», «Design completo» and «Un proof of concept reale».
- **§13**: the sentence on the Role Profile of the AI Manager.
- `GLOSSARY.it.md`: the terms of RFC 0008 (Manager AI, leggi, in vece del Manager umano, deroga, onniscienza,
  scelta aperta, stato del progetto per gli agenti, iterazione, the three outcomes of the judge, Design
  completo and the others), taken from the Role Profile of the AI Manager in the registry where it has them;
  two notes on the choices (Manager AI; Deroga e tralasciare).
- `SOURCE-NOTES.md`: points 26 to 39, on the texts of 1.0.0-rc.7; points 32 and 35 to 39 assessed against the decisions of CR-041
  (D-041-D, D-041-E, D-041-H) and marked resolved, with no change to the source or to the translation (WP-41A2).

### Changed

- **«Manager AI» in place of «Interprete»** everywhere: §4 (the paragraph is rewritten as in the source: the
  five rules of the Interpreter leave, the description of how the laws lead the AI Manager to act enters; the
  Tools attach the reports of the AI Reviewer and of the Security Officer), §7 (top of the pyramid, row SD4),
  §12 (writing rules), §14 (Dialogue with the Human Manager).
- **§1** «Pianificazione e più modelli»; **§2** *delega*, *Design Thinking* and the difference on communication
  (human language); **§3** «Human as a Manager agisce in anticipo».
- **§4** «Manager umano» (first two items), «Coordinatore AI» (opening), «Revisore di processo»,
  «Accountability interna». **§5** «Do» (opening) and «E4 · Classificatore».
- **§7** «Blinding degli agenti», «Retrospettiva», «Tolleranza». **§7.1** «Promozioni e riduzioni» (the first
  item of the list becomes part of the paragraph), «Alzare il livello di un ruolo».
- **§8** «Fasi e decisioni» (opening, Proof of concept, Design e planning), «Gruppo di Scoperta», «Giro di
  domande», «Convergenza». **§8.1** «Procedura di Scoperta» (Iterare, Revisione, Giudizio), «Proof of concept e
  MVP». **§9** «Product Backlog», «Vista del Manager». **§12** «Tre strati di documentazione» (Strategico),
  «Messaggi tra agenti».
- "Nota alla traduzione": source commit `47b3021`; the words on the proposed version and its branch leave.
- `SOURCE-NOTES.md`: the source version in the heading and in point 18.
- 2026-11-27, earlier step of this version: translation of the changes of RFC 0007 (CR-033) to the English
  Guide: pyramid of roles, review by samples, promotion rules, cost of errors, agent dialect, the AI Reviewer
  started before the phase it watches, at events and on samples. New terms added to the glossary. That step
  rendered the role then called Interpreter («Interprete»), which RFC 0008 replaces with the AI Manager.

### Removed

- The notice «Avviso: traduzione da aggiornare» at the top of `EIRAMAN-GUIDE.it.md`, and the note "Pending
  update to 1.0.0-rc.7+it.1" of this changelog with the three lines on the RFC 0007 step that followed it: the
  update they announced is this entry.
- The term «Interprete», from the text and from the glossary.

**Not verified.** No independent review of this version of the translation and no native-speaker review by a
second person have taken place; the translation was prepared with AI assistance (see the commit trailers).

**Record on the earlier version, kept from [Unreleased].**

- 2026-11-27: records the Author's native-speaker review of the curated translation `1.0.0-rc.6+it.1`; the
  "Not verified" point is closed under D-IT-1. The text is not changed: the version stays `1.0.0-rc.6+it.1` and
  nothing is tagged. The entry `[1.0.0-rc.6+it.1]` below is a released entry and is kept as published (CR-032, follow-up of the release Do-S35). The English text stays canonical and prevails in case
  of difference.

## [1.0.0-rc.6+it.1] - 2026-11-27

Translation of The Eiraman Guide 1.0.0-rc.6 (commit `d39ce03`, not tagged), which implements
[RFC 0006](../../rfcs/0006-security-measurement-self-feeding.md), from change request CR-031 and the Human
Manager's decisions D-031 and D-031-B. It starts from `1.0.0-rc.5+it.1`, whose text is kept whole: only the
texts that the source adds or changes are translated. Local candidate: not tagged, not pushed.

### Added

- **§2, "Perché esiste Eiraman"**: the three sentences that the source adds at the end of the paragraph, on the
  data people handle, the managerial role extended to security and the two defaults of the classification.
- **§2, "Il metodo si applica a sé stesso"**: the new descriptive paragraph.
- **§15, "Misurare il metodo"**: the new normative paragraph, with the key words of the source one for one. In
  §15 the translation now carries 28 DEVE/DEVONO (was 12), 4 NON DEVE/NON DEVONO (was 2), 1 NON DOVREBBERO
  (was 0), 3 PUÒ/POSSONO (was 2) and no DOVREBBE, as the source; in the whole text 366, 68, 7 DOVREBBE, 3 NON
  DOVREBBE and 38.
- `GLOSSARY.it.md`, new section 9 "Misura del metodo": banco di prova (test bench), collaudo al banco (bench
  testing), collaudatori (testers), Fault, campagna di misura, baseline (kept in English), Manager umano
  simulato, brief, «non misurata», «non dimostrato», indicatore primario, costo di riallineamento, applicazioni
  di prova and the other terms of the new texts; three notes on the choices (Collaudo, Baseline, Fault). The
  section "Note sulle scelte" keeps its text and becomes section 10.
- `SOURCE-NOTES.md`: points 19 to 25, on the texts added by 1.0.0-rc.6.

### Changed

- Title block: version label 1.0.0-rc.6; Status with «non misurata (§15, Misurare il metodo)».
- "Nota alla traduzione": source version 1.0.0-rc.6, commit `d39ce03`; version of the translation
  `1.0.0-rc.6+it.1`. The mention of the tag is dropped, because the source is not tagged.
- `SOURCE-NOTES.md`: the source version in the heading and in point 18.
- This changelog: the note "Pending update", written with the source, is replaced by this entry.

**Review.** An independent AI review of the candidate (commit `e2355f5`) gave PASS with one minor correction
and two refinements, applied in this version: «sé stesso» with the accent in §2 (was «se stesso»), «non pone
alcun obbligo a carico di chi adotta» in §15, and point 25 of `SOURCE-NOTES.md`. **Not verified.** No
native-speaker review by a second person has taken place; the translation was prepared with AI assistance (see the commit trailers).

## [1.0.0-rc.5+it.1] - 2026-11-27

First Italian translation, of The Eiraman Guide 1.0.0-rc.5 (commit `2635a69`, tag `v1.0.0-rc.5`). Local
candidate: not tagged, not pushed. From change request CR-029 and the Human Manager's decision D-IT-1: the
Italian text is the curated translation foreseen by the principle that English is canonical and Italian a
curated translation, and is taken as valid without a further approval of the text.

### Added

- `EIRAMAN-GUIDE.it.md`: complete translation of the Guide, sections 0 to 16, with the same section numbers,
  paragraphs, lists, tables and cross-references as the source, line for line. A "Nota alla traduzione" at the
  top names the source version and commit, states that the English text is canonical and prevails, and gives
  the mapping of the normative key words: MUST = DEVE (DEVONO), MUST NOT = NON DEVE (NON DEVONO), SHOULD =
  DOVREBBE (DOVREBBERO), SHOULD NOT = NON DOVREBBE (NON DOVREBBERO), MAY = PUÒ (POSSONO), always in capitals.
  The translation carries 350 DEVE/DEVONO, 66 NON DEVE/NON DEVONO, 7 DOVREBBE/DOVREBBERO, 2 NON DOVREBBE and
  37 PUÒ/POSSONO, the same counts as the source key words, section by section.
- `GLOSSARY.it.md`: English–Italian glossary of the terms used, with the source of each Italian term
  (specification 0.3, Role Profiles, website, or new for this translation).
- `SOURCE-NOTES.md`: the points of the English source found ambiguous or odd while translating, each with
  its section, a short quotation and how it is rendered. They are translated faithfully and not corrected;
  correcting the source needs an RFC.

### Changed

Corrections of the independent AI review of the first candidate (commit `f2ba990`), applied before this version
was fixed (commit `4b4a4cc`) and listed here as part of its history:

- §3: «NON DEVE sostituirsi ai ruoli AI» (was «sostituire i ruoli AI»; the one blocking finding).
- §0: «sono scritte interamente in maiuscolo»; «PUÒ restituire una proposta» here and in the notes of §7.1,
  §9.1 and §14 and in §15 (was «rinviare»).
- §1: «i log» for *logs*, twice (was «i registri»).
- §7: «figure con un profilo professionale umano» (was «personas»); «DEVE delimitarne il comportamento».
- §8: «template qualificabili», «template qualificato» for the Business Analyst and the User Personas (was
  «modelli»); «Le risposte alle domande non chieste»; «nuovi input» (was «spunti»).
- §8.1: «che richiedono un Do»; «la capacità di calcolo»; «dei fornitori» (was «dei vendor»).
- §10: «i test di regressione». §11: «orientano questa sezione»; «Classi di dati per fornitore» (was
  «provider»).
- §12 and §14.1: *layer* is «strato» (was «livello»); §14.1: «l'insieme minimo» (was «il set minimo»).
- §14: «alle domande che il Manager umano pone in base a Dialogo con il Manager umano».
- "Nota alla traduzione": the translation is curated and approved by the Author (decision D-IT-1); the key
  words «rendono le parole chiave inglesi con lo stesso significato».
- Glossary rows and notes aligned with these choices; `SOURCE-NOTES.md` added with 18 points; in the version
  scheme, the sentence on the order of the revisions `+it.N`.

**Review.** An independent AI review of the candidate against the source gave PASS with corrections; all of
them are applied in this version. **Not verified.** No native-speaker review by a second person has taken
place; the translation was prepared with AI assistance (see the commit trailers).
