<details>
<summary><strong>Metadata</strong></summary>

Author: Claude Opus 4.6 in Claude Ottoman Turkish Project, prompted and edited by Colin Greenstreet | Wiki entry created: Sunday, February 8th 2026

Version: v1.1

Version history:
- v1.0 (8 February 2026): Initial draft.
- v1.1 (8 February 2026): Updated triage protocol designation from V3-Triage to S0-Triage throughout; removed named collaborators pending permission;  added note on genre taxonomy provenance; corrected Diplomatic Note initiative status; added collapsing metadata feature.

Validation: This wiki entry requires validation by Ottoman Turkish scholars

</details>

---

# By Genre

This page classifies Ottoman documents by their **content type and literary/administrative function** — what the text *does* and how it is structured rhetorically. Genre is distinct from [document type](By-document-type) (which addresses physical form) and [script type](By-script-type) (which addresses how the text was written). A chronicle (*târîh*) may survive as a manuscript folio, a printed book, or a newspaper extract. A personal letter may be written in Rik'a or Nesih. Genre determines the **semantic processing strategy** — the vocabulary register, formulaic structures, NER categories, and contextual knowledge that the Stage 2 protocol (Claude) requires.

For the HTR pipeline, genre identification happens at two points: provisionally during [S0-Triage](Document-reconnaissance) (through visual markers alone, without reading content), and definitively during Stage 2 semantic processing when the text itself confirms or revises the triage assessment. Each genre that the initiative processes has — or is planned to have — a dedicated skill file variant optimised for its register, structure, and reference needs.

---

## A Note on Genre Taxonomy

The genre classification used in this wiki and in the initiative's S0-Triage protocol is a **practical HTR processing taxonomy** developed for pipeline decision-making. It does not map directly onto established Ottoman diplomatic taxonomies (such as Kütükoğlu's classification of official documents by administrative function) or onto literary-critical genre categories used in Ottoman literary studies. The families below are organised by what matters for selecting the correct skill file — register, formulaic structure, NER requirements — rather than by Ottoman administrative or literary convention. Scholars may find that documents they would classify differently under diplomatic or literary frameworks fall into the same processing family here, or vice versa.

---

## Genre Families

The S0-Triage protocol organises Ottoman genres into seven families. The table below summarises these; detailed descriptions and initiative status follow.

| Family | Genres | Typical Document Types | Skill File Coverage |
|--------|--------|----------------------|-------------------|
| **Periodical** | Official gazette, news newspaper, political newspaper, literary journal | Newspaper/gazette, periodical | V3-T, V3-T-Newspaper |
| **Historiographical** | Chronicle, campaign narrative, biographical notice, dynastic history | Manuscript folio | V3-T-Chronicle, V3-T-E-5035 |
| **Administrative/Legal** | Imperial decree, petition, court record, survey/register, interrogation record, naval/maritime record | Official document, register page | V3-T-C17 (partial) |
| **Literary** | Poetry collection, prose romance, mirror for princes | Manuscript folio | Planned |
| **Religious/Scholarly** | Quranic text, commentary, legal opinion, treatise | Manuscript folio | Planned |
| **Correspondence** | Official letter, personal letter, diplomatic note | Correspondence | V3-T-C, V3-T-C-Personal |
| **Hybrid** | Combinations of the above | Any | Case-by-case |

---

## Periodical Genres

Periodical genres are the most extensively developed area of the initiative's work, reflecting the focus on Ottoman print culture from 1831 onward.

### Official Gazette (*Takvîm-i Vekâyi* / *Cerîde-i Resmiye*)

The official organ of the Ottoman state, published from 1831. Content includes imperial decrees, official appointments and dismissals, price lists, imperial itineraries, and administrative announcements. The register is formal administrative prose with minimal rhetorical elaboration. Layout features a government masthead, consistent column structure, and issue numbering.

**Distinctive features for HTR:** Absence of punctuation (unlike later newspapers). Formulaic openings and closings for decree texts. Ottoman dating (Hijri, with Rumi introduced later). Specialised NER categories including naval vessels, military units, and bureaucratic offices.

**Initiative status:** Primary corpus. The base V3-T skill file was developed specifically for Takvîm-i Vekâyi (1831–1839), with issues 1, 181, and 185 partially processed. Ongoing processing of further issues planned.

**Skill file:** V3-T (core protocol)

---

### News Newspaper (*Gazete*)

Independent or semi-official newspapers proliferating from the Tanzimat period (1839 onward) and especially during the Second Constitutional Period (1908–1918). Content spans news reporting, editorial commentary, foreign affairs coverage, advertisements, feuilletons, and serialised fiction. The register shifts between factual reportage and argumentative editorial voice — sometimes within a single article.

**Distinctive features for HTR:** Punctuation present (unlike Takvîm-i Vekâyi). Triple-calendar dating (Hijri/Rumi/Gregorian) in active simultaneous use. Political vocabulary requiring period-specific contextual knowledge. Constitutional article citations. Editorial voice shifts between reportage, commentary, and direct address.

**Initiative status:** The V3-T-Newspaper skill file was developed from analysis of the Tanin newspaper and adapted for the Peyâm. The skill file extends V3-T with constitutional vocabulary guidance, political party NER categories, and rhetorical analysis.

**Skill file:** V3-T-Newspaper (v1.1)

---

### Literary / Cultural Journal (*Mecmû'a*)

Periodical publications carrying serialised literary content, poetry, essays, critical reviews, and illustrations. These journals were central to Ottoman literary modernisation from the mid-19th century. Content may span Ottoman Turkish, Persian, Arabic, and (increasingly) French.

**Initiative status:** No dedicated processing. Planned future development.

---

## Historiographical Genres

Historiographical writing is the second major area of initiative development, driven by the E.5035 manuscript and the Şanizade Tarihi analysis.

### Chronicle (*Târîh*)

Annalistic or narrative history, typically organised by year or reign. Visual markers include year headings, reign markers, and formulae such as "in this year..." (*bu sene...*). The register is literary-historiographical prose with higher Arabic and Persian lexical density than administrative texts. Chronicles frequently embed verse passages (Ottoman Turkish, Persian, or Arabic), biographical notices, and documentary quotations.

**Distinctive features for HTR:** Year headings provide structural anchors for verification. Embedded verse requires distinct processing (metre identification, language identification). High Persian/Arabic density increases transliteration complexity. Pre-Tanzimat vocabulary and orthographic conventions may differ significantly from 19th-century material.

**Initiative status:** Active development. The Şanizade Tarihi (Page 9) was processed through V3-T to test chronicle handling, generating recommendations that informed the V3-T-E-5035-Chronicle-Variant skill file.

**Skill file:** V3-T-E-5035-Chronicle-Variant (v1.1)

---

### Campaign Narrative (*Gazavâtnâme*)

Military campaign accounts characterised by itineraries (sequences of place names tracing army movements), battle descriptions, commander identifications, and military terminology. Campaign narratives may exist as standalone works or as embedded sections within chronicles.

**Distinctive features for HTR:** Dense sequences of place names requiring geographic NER. Military terminology and unit designations. Itinerary structure provides verification opportunities (place-name sequences can be checked against known geography).

**Initiative status:** Encountered within E.5035 (which proved to be an interrogation record containing campaign testimony — a hybrid genre). No standalone campaign narrative skill file yet.

---

### Biographical Notice (*Tercüme-i Hâl*)

Accounts of individual lives, typically following a career-progression structure: birth, education, appointments held, notable achievements, death. Biographical notices appear within chronicles, as standalone documents, and in biographical dictionaries (*tezkire*).

**Initiative status:** No dedicated processing. Encountered as embedded content within other genres.

---

### Dynastic History (*Silsilenâme*)

Genealogical and succession-focused histories, organised by lineage rather than chronology. Visual markers include genealogical tree structures and succession lists.

**Initiative status:** Not yet encountered in initiative work.

---

## Administrative and Legal Genres

These genres reflect the bureaucratic machinery of the Ottoman state. They are among the most challenging for HTR due to specialised scripts (Divani, Siyakat), formulaic abbreviations, and the assumption that the reader shares administrative context.

### Interrogation Record (*İkrâr* / *Ṣorgu*)

Depositions and confessions, characterised by a question-answer structure. Visual markers include repeated short phrases at regular intervals (the *diyicek* — "when asked" — markers), opening legal formulae, and name lists. The register is legal/administrative prose, though the content of testimony may contain narrative material from other genres (campaign accounts, personal history).

**Distinctive features for HTR:** The "diyicek" markers provide structural anchors visible even at the triage stage (repeated similar short word-groups at 3–5 line intervals). Legal formulae are highly standardised but require period-specific knowledge. Content may be hybrid — E.5035 proved to be an interrogation record containing campaign testimony, requiring combined handling.

**Initiative status:** Successfully identified and processed in the E.5035 analysis, leading to the addition of interrogation-specific guidance in V3-T-E-5035-Chronicle-Variant v1.1.

**Skill file:** V3-T-E-5035-Chronicle-Variant (v1.1, with interrogation genre handling)

---

### Imperial Decree (*Fermân*)

Sultanic commands identified by the tuğra (sultan's cipher) at the top, formal *invocatio*, wide margins, and typically Divani script. The structure follows diplomatic conventions: *invocatio*, *inscriptio* (addressee), *narratio* (background), *dispositio* (command), *sanctio* (enforcement clause).

**Initiative status:** The V3-T-C17 skill file covers classical Ottoman imperial documents (c. 1500–1700) including fermans. The Leipzig B. or. 290.01 analysis tested 17th-century material of this class.

**Skill file:** V3-T-C17

---

### Petition (*'Arżuḥâl*)

Requests addressed to authority, characterised by supplicatory openings and petitioner self-identification. Common in court records and administrative archives.

**Initiative status:** Not yet processed as a standalone genre.

---

### Court Record (*Sicil*)

Records from kadı (Islamic judge) courts, organised case-by-case with witness lists and date stamps. Court registers (*kadı sicilleri / şer'iyye sicilleri*) are among the most important Ottoman archival sources for social history.

**Initiative status:** No dedicated processing. A high-priority future development given the scholarly importance of sicil material.

---

### Survey / Register (*Defter*)

Systematically organised administrative records in tabular format: tax surveys (*tahrir defterleri*), treasury accounts (*muhasebe defterleri*), important affairs registers (*mühimme defterleri*). May use Siyakat script for financial content.

**Initiative status:** No dedicated processing. Siyakat-script registers represent the most challenging frontier for future HTR development.

---

### Naval / Maritime Record (*Bahriye Defteri*)

Records relating to the Ottoman navy: ship inventories, port records, and maritime administrative documents. Characterised by ship names, port references, and nautical terminology patterns. The Leipzig B. or. 290.01 analysis (a 17th-century Dîvân-ı Hümâyûn document) contained substantial maritime commercial terminology including customs duties (*gümrük*), trade goods (*metâ'*), and port references (*iskele*).

**Initiative status:** Maritime terminology is handled within the V3-T-C17 skill file. The initiative lead's broader research programme in 17th-century maritime history makes this a natural area for future dedicated development.

---

## Literary Genres

Literary genres are not yet within the initiative's active processing scope but are included for completeness and future planning.

### Poetry Collection (*Dîvân*)

Collections of poems by a single author, laid out with hemistichs (half-lines) in a distinctive verse format. Rhyme patterns are visually evident. Often written in Nastaliq script, especially for Persian-influenced poetry.

### Prose Romance (*Ḥikâye*)

Narrative fiction with dialogue markers and story structure. Register varies from elevated literary prose to more colloquial storytelling.

### Mirror for Princes (*Naṣîḥatnâme*)

Didactic works offering political and ethical advice, structured with exempla (illustrative anecdotes) and advisory tone.

**Initiative status:** No dedicated processing for any literary genre. Literary texts present particular challenges due to Nastaliq script (for poetry), elevated Persian/Arabic density, and the need for metre and prosody analysis.

---

## Religious and Scholarly Genres

### Quranic Text (*Muṣḥaf*)

Distinctive layout with verse markers and often illumination. Quranic text processing requires specialised handling due to the sacred status of the text and the existence of established critical editions for verification. The initiative's V3-T-Quranic Semantic Processing protocol addresses this genre.

### Commentary (*Şerḥ* / *Tefsîr*)

Texts with a hierarchical layout: a base text surrounded by commentary. The spatial relationship between text layers is significant and must be captured.

### Legal Opinion (*Fetvâ*)

Brief question-and-answer format documents from the office of the Şeyhülislam or provincial muftis.

### Treatise (*Risâle*)

Systematic scholarly works with section headings and scholarly apparatus.

**Initiative status:** The V3-T-Quranic Semantic Processing skill file addresses Quranic text specifically. Other religious/scholarly genres await future development.

---

## Correspondence Genres

Correspondence processing is the initiative's third most developed area, reflecting the İSAM Hüseyin Hilmi Paşa collection.

### Official Letter (*Mektûb — Resmî*)

Formal administrative correspondence with institutional sender identification, formal salutation, and often a seal. Structure follows bureaucratic epistolary conventions: printed letterhead (in late Ottoman examples), formal address, *narratio*, *dispositio*, and official closing.

**Initiative status:** Extensively processed. The Letter 1904 (İSAM HHR 164a-b) from the Sadâret to the Inspector-General of Rumelia is the demonstration case, processed through V3-T-C with Stage 3 visual verification.

**Skill file:** V3-T-C (Administrative Correspondence)

---

### Personal Letter (*Mektûb — Ḫuṣûṣî*)

Private correspondence characterised by informal layout, personal address, emotional language, and family-specific conventions. Late Ottoman personal letters use Rik'a script with less formal execution than administrative correspondence. Distinctive features include kinship terminology (*vâlide*, *peder*, *birâder*), personal endearments ("İki gözüm..."), and closing formulae (*duâlarımla*, *gözlerinden öperim*).

**Initiative status:** The Hüseyin Hilmi Paşa family letter (HHP 1716.1, Page 9) is the demonstration case, processed through V3-T-C-Personal. This analysis produced significant corrections to Stage 1 capture, demonstrating the importance of the two-stage pipeline for personal correspondence where intimate register can confuse visual capture models.

**Skill file:** V3-T-C-Personal

---

### Diplomatic Note (*Nâme*)

Formal communications between sovereigns or states, characterised by elaborate protocol, royal titles, and highly structured format.

**Initiative status:** Not yet processed as a standalone genre, though we are in discussion with an Ottoman Turkish scholar about examining early 16th-century diplomatic correspondence.

---

## Hybrid Genres

Ottoman documents frequently combine features of multiple genres. The S0-Triage protocol instructs the operator to note all applicable genres when hybrid features are detected. Known hybrids encountered in initiative work include:

- **İkrâr + Gazavâtnâme:** Interrogation record containing campaign testimony (E.5035)
- **Târîh + Tercüme-i Hâl:** Chronicle with embedded biographical notices (common in Ottoman historiography; the Şanizade Tarihi contains examples)
- **Gazete + Resmî İ'lân:** Newspaper reprinting official announcements (Takvîm-i Vekâyi is essentially this hybrid — an official gazette that is also a newspaper)

Hybrid genre identification is one of the areas where the two-stage pipeline proves especially valuable: visual triage may identify one genre based on physical markers, while semantic processing reveals a second genre embedded in the content.

---

## Genre and the Skill File Architecture

The initiative's skill file family reflects genre boundaries:

| Skill File | Primary Genre(s) | Status |
|-----------|------------------|--------|
| V3-T | Official gazette (Takvîm-i Vekâyi) | Draft, in use |
| V3-T-Newspaper | News/political newspaper (Constitutional era) | Draft, in use |
| V3-T-E-5035-Chronicle-Variant | Chronicle, campaign narrative, interrogation record | Draft, in use |
| V3-T-C | Administrative correspondence | Draft, in use |
| V3-T-C-Personal | Personal correspondence | Draft, in use |
| V3-T-C17 | Classical imperial documents (fermans, berats) | Draft, in use |
| V3-T-Quranic | Quranic text | Draft |
| V3-T-Register | Survey/register (*defter*) | Planned |
| V3-T-Literary | Poetry, prose fiction | Planned |
| V3-T-Sicil | Court records | Planned |

Each skill file inherits the core V3-T transliteration conventions, three-layer translation methodology, and NER extraction framework, then adapts vocabulary guidance, structural expectations, register calibration, and specialised NER categories for its target genre.

---

## Further Reading

- [By document type](By-document-type) — Classification by physical form and production method
- [By script type](By-script-type) — Classification by writing system and calligraphic style
- [Document reconnaissance](Document-reconnaissance) — The S0-Triage protocol for preliminary assessment
- [Semantic processing](Semantic-Processing) — Stage 2 processing protocols where genre-specific handling occurs
- [Demonstration skill files](Demonstration-Skill-Files) — Published protocol examples

---

*Last updated: 8 February 2026 · v1.1*