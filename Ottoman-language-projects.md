<details>
<summary><strong>Metadata</strong></summary>

Author: Claude Opus 4.6 in Claude Ottoman Turkish Project, prompted and edited by Colin Greenstreet | Wiki entry created: Sunday, February 8th 2026

Version: v1.1

Version history:
- v1.0 (8 February 2026): Initial draft
- v1.1 (8 February 2026): Added collapsing metadata feature

Validation: This wiki entry requires validation by Ottoman Turkish scholars

</details>

---

# Ottoman language projects

The **Opening the Ottoman Archive** initiative spans six active language projects and one planned seventh. Each project operates as a separate Claude Project workspace with its own skill files and processing protocols, but they share a common two-stage pipeline architecture, a single GitHub repository, and cross-project methodology documentation.

This wiki focuses on the **Ottoman Turkish** project, which is the most extensively developed. This page situates that work within the broader portfolio and explains the relationships between the language projects.

---

## Why Multiple Languages?

The Ottoman Empire was a multilingual polity. Government documents were routinely translated into Greek, Armenian, Bulgarian, and Arabic, particularly before the Tanzimat reforms of the 1830s–1870s. The Takvîm-i Vekâyi itself was published in Ottoman Turkish, French, Armenian, Greek, and Arabic editions. Court records, commercial correspondence, and community archives survive in all of these languages and more. A comprehensive approach to Ottoman archival materials requires processing capability across the languages that the empire's subjects actually used.

The six current projects also reflect a geographic focus on the **Balkans and Eastern Mediterranean** during the period c. 1830–1920, encompassing the final century of Ottoman rule, the emergence of successor nation-states, and the documentary record of these transformations.

---

## Portfolio Overview

| Project | Script | Direction | Period Focus | Resource Level | Pipeline Status |
|---------|--------|-----------|-------------|----------------|-----------------|
| **Ottoman Turkish** | Perso-Arabic | RTL | 1831–1920s | Low | Two-stage (active) |
| **Albanian** | Roman | LTR | TBD | Low | Not yet developed |
| **Modern Turkish** | Roman | LTR | Post-1928 | Medium | Not yet developed |
| **Bulgarian** | Cyrillic | LTR | TBD | Low–Medium | Two-stage (early) |
| **Greek** | Greek | LTR | TBD | Medium | Two-stage (early) |
| **Armenian** | Armenian | LTR | TBD | Low–Medium | Not yet developed |
| **Egyptian Arabic** (planned) | Arabic | RTL | TBD | Medium | Not yet developed |

The "Resource Level" column reflects the availability of digital training data and existing HTR/OCR tools for that language's historical materials. Ottoman Turkish is classified as "Low" despite being the empire's administrative language because its Perso-Arabic script, trilingual vocabulary, and historical orthographic variability mean that conventional HTR tools trained on modern Arabic or Persian do not transfer well.

---

## Script Families

The portfolio deliberately spans five distinct script families and both right-to-left (RTL) and left-to-right (LTR) writing systems:

| Script Family | Direction | Projects | Notes |
|--------------|-----------|----------|-------|
| **Perso-Arabic** | RTL | Ottoman Turkish, Egyptian Arabic (planned) | Multiple calligraphic styles; see [By script type](By-script-type) |
| **Cyrillic** | LTR | Bulgarian | Historical vs. modern letterforms; Church Slavonic influences |
| **Greek** | LTR | Greek | Polytonic vs. monotonic orthography; Katharevousa vs. Demotic registers |
| **Roman** | LTR | Albanian, Modern Turkish | Albanian standardisation post-1908; Turkish script reform 1928 |
| **Armenian** | LTR | Armenian | Eastern vs. Western Armenian conventions; 38 classical letters |

RTL scripts present specific challenges for AI processing, including line-breaking and text-flow assumptions in model training data, bidirectional text handling when Arabic or Persian vocabulary appears within Turkish syntax, and the possibility that visual grounding models are trained predominantly on LTR materials.

---

## The Language Projects

### Ottoman Turkish [PRIMARY]

**Status:** Most developed — the focus of this wiki.

**Script:** Perso-Arabic (RTL), with multiple calligraphic styles (Nesih, Rik'a, Divani, Nastaliq, Siyakat, Sülüs). See [By script type](By-script-type) for full classification.

**Period:** 1831–1920s (with extension to c. 1500 for classical imperial documents via V3-T-C17).

**Corpus:** Takvîm-i Vekâyi (issues 1, 181, 185 partially processed); Second Constitutional Period newspapers (Tanin, Peyâm); İSAM archive correspondence (administrative and personal); manuscript chronicles (Şanizade Tarihi, E.5035); 17th-century imperial document (Leipzig B. or. 290.01); Ottoman Map Inventory (Balkans 1890).

**Skill files developed:** S0-Triage, V3-S-Minimal, V3-S-Newspaper, V3-T, V3-T-Newspaper, V3-T-C, V3-T-C-Personal, V3-T-C17, V3-T-E-5035-Chronicle-Variant, V3-T-Quranic Semantic Processing.

**Key challenges:** Perso-Arabic script ambiguity (underdotted letters, ligatures); triple linguistic layer (Turkish grammar with Arabic/Persian vocabulary); multiple calligraphic styles with varying HTR tractability; triple calendar systems (Hijri/Rumi/Gregorian); no established ground-truth datasets for most document types.

**Historical significance:** Ottoman Turkish served as the bureaucratic lingua franca of the empire, but the linguistic reality was complex. Low literacy rates (estimated 2–3% in the early 19th century, rising to approximately 15% by century's end) meant that high-register Ottoman Turkish was accessible only to educated elites. The concept of a single "official language" is itself a 19th-century invention associated with nationalism — in practice, Ottoman bureaucracy functioned multilingually, with dragomans (official translators) holding positions of significant power.

The rest of this wiki documents the Ottoman Turkish project in detail. The sections below describe the other five active projects and the planned seventh.

---

### Albanian

**Status:** Early development. Separate Claude Project workspace established; no skill files yet.

**Script:** Roman alphabet (modern standard, post-Congress of Monastir 1908). Historical Albanian materials also survive in Arabic script (Aljamiado tradition) and Greek script, though the modern Roman alphabet is the primary focus.

**Period:** To be confirmed. Likely focus on late Ottoman and early independence-era materials.

**Key challenges:** Albanian was not standardised in writing until 1908, meaning earlier materials exhibit significant orthographic variation. The Gheg (northern) and Tosk (southern) dialect division affects vocabulary and morphology. The existence of Albanian-language materials in multiple scripts (Roman, Arabic, Greek) parallels the cross-script types found in Ottoman Turkish (Karamanlidika, Armeno-Turkish).

**Creation order:** Second Claude Project established (after Ottoman Turkish).

---

### Modern Turkish

**Status:** Early development. Separate Claude Project workspace established; no skill files yet.

**Script:** Roman alphabet (post-1928 script reform).

**Period:** Post-1928, with particular interest in the transition era (1920s–1930s) when mixed-script documents were common.

**Key challenges:** The 1928 script reform created a sharp discontinuity in the written record. Atatürk-era language reforms also purged much Arabic and Persian vocabulary, creating distinct registers between pre- and post-reform texts. Transition-era documents are especially challenging because they may contain both Perso-Arabic and Roman script on the same page. Modern Turkish materials after the reform period are relatively tractable for conventional OCR, placing them at a higher resource level than Ottoman Turkish.

**Relationship to Ottoman Turkish:** The two projects address the same language across the 1928 script boundary. Reading pre-reform Ottoman materials requires the Ottoman Turkish skill set; post-reform materials require Modern Turkish processing. Documents from the transition period (roughly 1920–1935) may require both.

**Creation order:** Third Claude Project established.

---

### Bulgarian

**Status:** Early development. Two-stage pipeline architecture confirmed; no published skill files yet.

**Script:** Cyrillic (LTR).

**Period:** To be confirmed. Materials of interest span the late Ottoman period, the post-independence era (after 1878), and the early 20th century including World War I.

**Key challenges:** Historical Cyrillic letterforms differ from modern standardised forms. Church Slavonic influences appear in ecclesiastical documents. Script reforms following national independence (1878) created pre-reform and post-reform orthographic conventions that must be handled separately.

**Key resources:** Bulgarian National Library digital collections (newspapers 1844–1944); Europeana Newspapers Project (Bulgarian serials 1878–1944); Ivan Vazov Library, Plovdiv (200+ Bulgarian periodicals).

**Historical context:** Bulgaria achieved independence from Ottoman rule in 1878, followed by significant script and language standardisation efforts. Bulgarian-language documents from the Ottoman period reflect the complex relationship between subject populations and imperial administration.

**Creation order:** Fourth Claude Project established.

---

### Greek

**Status:** Early development. Two-stage pipeline architecture confirmed; no published skill files yet.

**Script:** Greek (LTR).

**Period:** To be confirmed. Materials of interest span the late Ottoman period and the early Greek state.

**Key challenges:** The polytonic vs. monotonic orthography distinction affects both visual capture and transliteration. The Katharevousa (formal/archaising) vs. Demotic (spoken/colloquial) register distinction creates two substantially different written forms of Greek coexisting in the same period — official documents and high-register journalism used Katharevousa, while literary and popular texts used Demotic. Greek-language Ottoman administrative documents represent a further special category.

**Cross-script connection:** Karamanlidika (Turkish written in Greek script) represents a direct bridge between the Greek and Ottoman Turkish projects. A planned V3-T-Greek-Karamanlı protocol would need input from both projects.

**Historical context:** Greek served as a significant administrative language within the Ottoman Empire, particularly for the Phanariot class who held important governmental positions. Greek-language newspapers operated within the Empire — the *Anatolikos Astēr* (Eastern Star) was established in 1861, followed by *Kōnstantinoupolis* in 1867.

**Creation order:** Fifth Claude Project established.

---

### Armenian

**Status:** Early development. Separate Claude Project workspace established; no skill files yet.

**Script:** Armenian (LTR, 38 classical letters).

**Period:** To be confirmed. Materials of interest include Ottoman Armenian community documents, newspapers, and correspondence.

**Key challenges:** The Eastern vs. Western Armenian orthographic conventions create two parallel systems. Armenian script is unrelated to Latin, Greek, Cyrillic, or Arabic scripts, requiring entirely separate visual capture approaches. Early observations suggest that Claude has difficulties with Armenian Unicode rendering, which reinforces the need for the two-stage pipeline (Gemini for visual capture, Claude for semantic processing).

**Cross-script connection:** Armeno-Turkish (Turkish written in Armenian script) represents a direct bridge between the Armenian and Ottoman Turkish projects. A planned V3-T-Armenian-Armeno-Turkish protocol would need input from both projects.

**Creation order:** Sixth Claude Project established.

---

### Egyptian Arabic [PLANNED]

**Status:** Planned. No Claude Project workspace yet established.

**Script:** Arabic (RTL).

**Period:** To be determined.

**Key challenges:** While Arabic OCR/HTR is better resourced than Ottoman Turkish, Egyptian Arabic documents from the Ottoman and khedival periods present specific challenges including local administrative vocabulary, bilingual Arabic-Ottoman Turkish documents, and the Egyptian Arabic dialect's divergence from Modern Standard Arabic.

**Relationship to Ottoman Turkish:** The Arabic script family is shared, and much administrative vocabulary overlaps between Ottoman Turkish and Egyptian Arabic — both drawing on the Arabic lexical stock. Visual capture protocols developed for Ottoman Turkish may transfer partially to Egyptian Arabic, though script-specific adjustments will be needed.

---

## Further Reading

- [Project introduction](Project-introduction) — The initiative's mission, pipeline, and methodology
- [By document type](By-document-type) — Document classification (Ottoman Turkish focus)
- [By genre](By-genre) — Genre classification (Ottoman Turkish focus)
- [By script type](By-script-type) — Script classification (Ottoman Turkish focus)
- [Demonstration skill files](Demonstration-Skill-Files) — Published protocol examples

---

*Last updated: 8 February 2026 · v1.1*
