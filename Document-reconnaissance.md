<details>
<summary><strong>Metadata</strong></summary>

Author: Claude Opus 4.5 in Claude Ottoman Turkish Project, prompted and edited by Colin Greenstreet | Wiki entry created: Wednesday, February 4th 2026 | Wiki entry modified: Sunday, February 8th 2026

Version: v1.1

Version history:
- v1.0 (4 February 2026): Initial draft.
- v1.1 (8 February 2026): Specified use of frontier commercial models; added note on Claude Project use; removed prefatory skill file numbering; added collapsing metadata feature.

Validation: This wiki entry requires validation by Ottoman Turkish scholars

</details>

---

# Optional: Triage skill files (S0-Triage)

We have developed an optional Triage step, which operates before the two-stage pipeline. This is helpful for documents of unknown provenance, without metadata identifying their script, period, genre, or document type. The Triage step performs rapid visual reconnaissance to identify document type, genre, script, and hand, then recommends the appropriate V3-S + V3-T skill file pair. Critically, it performs NO transcription, transliteration, translation, or NER.

We choose to conduct the Triage using Claude at normal settings (Temperature = 1; Thinking = High; Top-P = 0.95) within a Claude Project dedicated to that document (on the assumption that it is one of a series of documents). Claude Projects can store project files, memories and specific instructions, which provides advantages when processing documents from a continuous series. The visual capture file produced by the chosen V3-S file is then semantically processed in the same Claude Project.

---

## S0-Triage v1.0

**File:** `S0-Triage_V1_29012026.md`  
**Name:** S0-Triage v1.0  
**Date created:** January 29, 2026  
**Created by:** Colin Greenstreet  
**Tested:** Developed from the E.5035 processing experience, where triage correctly identified script, period, and a key figure without semantic processing. The E.5035 experience proved that pre-pipeline assessment adds significant value by routing documents to appropriate skill files before committing to full processing.

**What the skill file does:**  
Provides a structured framework for rapid document assessment. Outputs: document type (manuscript folio, official document, correspondence, register page, newspaper, map, mixed); genre from a detailed typology covering historiographical genres (chronicle, campaign narrative, biographical notice, dynastic history), administrative/legal genres (imperial decree, appointment patent, register entry, petition, interrogation record), epistolary genres (bureaucratic and personal), religious genres (Quranic, devotional), and literary genres; script type identification (nesih, ta'lîk, dîvânî, siyâkat, rik'a); writing hand quality assessment; visual capture challenges for Gemini; semantic processing challenges for Claude; skill file recommendation with routing table.

**Relationship to other skill files:**
- **No parent** — a distinct functional category
- **Child:** S0-Triage v1.1
- **Relationship to pipeline:** Routes documents to the appropriate V3-S → V3-T pair
- **Routing table includes:** V3-T, V3-T-Newspaper, V3-T-C-Personal, V3-T-C17, V3-T-E-5035-Chronicle-Variant

**Suitable Scripts:**

*Tested on:*

- **Nesih manuscript hand:** Developed from E.5035 processing experience (professional nesih, 16th–17th century manuscript). No other script types empirically tested as triage input.

*May be applicable to (with argumentation):*

S0-Triage's design scope is the **broadest** of any skill file in the project. It explicitly includes a six-row script identification table (nesih, ta'lîk, dîvânî, siyâkat, rik'a, sülüs) and provides visual identification criteria for each. Its genre typology covers historiographical, administrative/legal, literary, religious/scholarly, and correspondence genres. Its routing table directs to five different V3-T variants based on triage assessment.

The critical point is that V3-Triage performs **no transcription, transliteration, or translation**. It assesses visual and structural features only. This means its applicability is limited not by language or transliteration conventions but by the breadth of its **visual identification criteria**. The arguments:

**All six Ottoman Perso-Arabic script types (nesih through sülüs):** The script identification table provides visual criteria for each. However, accurate script identification requires exposure to examples, and only nesih has been empirically validated as triage input. Identifying dîvânî or siyâkat from visual features alone (without reading content) is achievable but untested.

**Manuscript documents, all Ottoman periods:** The genre typology covers documents from early Ottoman through late Ottoman. The routing table includes V3-T-C17 (1500–1700) through V3-T-Newspaper (1908–1918). The constraint is that the routing table only includes skill files that exist in the project — documents requiring a skill file not yet created (e.g., siyâkat financial records) can be triaged and identified but cannot be routed to an appropriate downstream processor.

**S0-Triage v1.0 does NOT handle printed documents.** This is the key scope limitation addressed in v1.1. Newspapers, printed gazettes, lithographic publications, and other printed matter are outside v1.0's design scope.

---

## S0-Triage v1.1

**File:** `S0-Triage_V1_1_29012026.md`  
**Name:** S0-Triage v1.1  
**Date created:** January 29, 2026 (same day as v1.0)  
**Created by:** Colin Greenstreet  
**Tested:** Same-day revision expanding scope from manuscript-only to manuscript AND printed documents.

**What the skill file does:**  
Expands v1.0 by adding: printed document handling (distinguishes movable type, lithograph, and mixed printed + handwritten); newspaper genre category with sub-classification; layout analysis (text zone counting, rotation detection, column identification); artifact identification (seals, stamps, archival classification numbers, pencil annotations); production method as primary classification axis (manuscript vs. printed); İkrâr/Ṣorgu quick-reference detection checklist (5 visual markers, with 3+ indicating probable interrogation record).

**Relationship to other skill files:**
- **Parent:** S0-Triage v1.0
- **Key expansion:** From manuscript-only to comprehensive coverage of both manuscript and printed Ottoman documents.
- **Cross-pollination:** İkrâr/Ṣorgu detection markers derived from V3-T-E-5035-Chronicle-Variant v1.1 experience.

**Suitable Scripts:**

*Tested on:*

- Same as v1.0: only validated against E.5035 experience (**nesih manuscript hand**). The printed document handling was added based on project needs (newspaper processing), not from dedicated triage testing on printed documents.

*May be applicable to (with argumentation):*

V3-Triage v1.1 has the broadest design scope of any skill file in the project. It extends v1.0's scope to include:

**Printed Perso-Arabic documents (movable type, lithograph, mixed):** V1.1 adds production method as "primary classification axis" and distinguishes movable type from lithograph from mixed. The visual indicators for each production method (mechanical regularity vs. stone texture vs. handwriting-like repetition) are production-method features, not script-specific features. This makes v1.1 applicable in principle to printed Ottoman newspapers, gazettes, books, and journals regardless of naskh typeface variant.

**All six manuscript script types (nesih through sülüs):** Inherited from v1.0 with identical identification criteria.

**Layout analysis (multi-column, rotated, complex):** V1.1 adds text zone counting, rotation detection, and column identification. These are **layout features** agnostic to script type. The newspaper genre sub-classification (official gazette, news newspaper, political newspaper, literary journal, scientific journal) is genre-specific but script-agnostic.

**The same empirical limitation applies:** Only nesih manuscript has been tested. The printed document handling, layout analysis, newspaper classification, and artifact identification (seals, stamps, archival markings) are all designed from project knowledge rather than validated through dedicated triage experiments. The artifact identification would apply to any document bearing Ottoman seals or archival stamps, regardless of the primary script type of the document text.

**Period scope:** Implicitly the full Ottoman period, as the genre typology spans from early Ottoman chancery through late Ottoman journalism. Post-1928 Latin-script Turkish documents are acknowledged (as a production method category) but fall outside the Perso-Arabic script focus of the HTR project.

---

*Last updated: 8 February 2026 · v1.1*
