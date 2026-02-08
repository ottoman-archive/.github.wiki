<details>
<summary><strong>Metadata</strong></summary>

Author: Claude Opus 4.6 in Claude Ottoman Turkish Project, prompted and edited by Colin Greenstreet | Wiki entry created: Sunday, February 8th 2026

Version: v1.1

Version history:
- v1.0 (8 February 2026): Initial draft.
- v1.1 (8 February 2026): Updated triage protocol designation from V3-Triage to S0-Triage throughout; added collapsing metadata feature.

Validation: This wiki entry requires validation by Ottoman Turkish scholars

</details>

---

# By Document Type

This page classifies documents by their **physical form and production method** — what a researcher encounters materially when they open an archival box or navigate a digital collection. Document type is distinct from [genre](By-genre) (which addresses content) and [script type](By-script-type) (which addresses how the text was written or set). A single document type can contain multiple genres: a manuscript folio might carry a chronicle, a legal opinion, or a poem. Conversely, a single genre can appear across document types: official correspondence survives as loose letters, bound register copies, and newspaper reprints.

For the HTR pipeline, document type matters because it determines **visual capture strategy** — the structural features, layout patterns, and physical challenges that the Stage 1 protocol (Gemini) must handle before semantic processing (Claude) begins. The [S0-Triage](https://github.com/ottoman-archive/.github/wiki/Document-reconnaissance) protocol uses document type as its primary classification step.

---

## Production Method

The most fundamental distinction for HTR processing is how the text was produced. This determines letterform consistency, baseline behaviour, and the range of scripts that may be encountered.

| Method | Visual Indicators | Period | HTR Implications |
|--------|-------------------|--------|------------------|
| **Manuscript (handwritten)** | Variable letterforms; pen strokes visible; individual character variation | Entire Ottoman period (14th–20th c.) | Highest variability; scribal hand identification essential |
| **Printed — Movable type** | Consistent letterforms; mechanical regularity; possible slight misalignment between letters | c. 1729 onward (Müteferrika press) | Most tractable for automated recognition |
| **Printed — Lithograph** | Handwriting-like appearance but identical repetition; stone texture sometimes visible | 19th c. onward | Can mislead HTR tools into treating as manuscript |
| **Mixed** | Printed base with manuscript annotations, or vice versa | Common in 19th–20th c. bureaucratic contexts | Requires separate processing passes for each layer |

---

## Document Type Classification

The following types are those encountered in the initiative's current and planned work. The classification follows the S0-Triage protocol's typology, which assesses physical and administrative nature through visual inspection alone.

### Manuscript Folio

Part of a bound codex (a *kitâb* or *mecmû'a*). Visual indicators include consistent margins, catchwords (*rakabe*) at the bottom of pages linking to the next folio, and binding marks. Manuscript folios carry the widest range of genres — chronicles, poetry collections, religious texts, legal compilations — and may be encountered in any of the Perso-Arabic manuscript scripts (Nesih, Nastaliq, Divani, Siyakat, Rik'a).

**HTR challenges:** Binding gutters obscure inner margins. Marginal annotations (often in a different hand or period) create multiple text zones requiring separate capture. Catchwords provide useful verification points for page sequence.

**Initiative status:** Active processing. The Şanizade Tarihi and E.5035 manuscript analyses both involve manuscript folios, processed through V3-T-Chronicle and V3-T-E-5035-Chronicle-Variant skill files.

---

### Official Document

Imperial and administrative documents identifiable by formal apparatus: the *tuğra* (sultan's cipher) on decrees, seal impressions, formal heading structures, and wide margins. This type encompasses *fermâns* (imperial edicts), *berâts* (letters of appointment), *hükms* (judicial commands), and *nâme-i hümâyûns* (imperial letters). The physical form is typically a single sheet or scroll, often of high-quality paper, with calligraphic execution appropriate to the document's authority.

**HTR challenges:** Divani and Celi Divani scripts — used deliberately for their resistance to forgery — present extreme difficulties for automated recognition. The S0-Triage protocol flags tuğra identification as a visual task only (it does not attempt to read them). Seal impressions may obscure text.

**Initiative status:** The V3-T-C17 skill file (Classical Ottoman Imperial Documents) is designed for this type, covering the period c. 1500–1700. The Leipzig B. or. 290.01 analysis processed a 17th-century document of this class.

---

### Correspondence

Letters in their original form: a salutation visible at the top, informal (or formally structured) layout, and often a seal or signature at the close. Ottoman correspondence ranges from highly formal administrative communications (*tezkire*, *tahrîrât*) to intimate personal letters. The physical form is typically loose sheets, though copies often survive in registers.

**HTR challenges:** Script varies dramatically with the formality of the correspondence. Administrative letters from the late Ottoman period typically use Rik'a; personal letters may use a less careful variant of the same. Mixed scripts within a single letter (e.g., a printed letterhead with a handwritten body) require separate processing.

**Initiative examples:**
- **Administrative:** The İSAM Hüseyin Hilmi Paşa correspondence (Letter 1904, HHR 164a-b), a Sadâret communication to the Inspector-General of Rumelia, processed through V3-T-C.
- **Personal:** The family letter from Hüseyin Hilmi Paşa to his children (HHP 1716.1, Page 9), processed through V3-T-C-Personal. This document exemplifies intimate register with endearments ("İki gözüm pek kıymetlü pek hakîkatlü pek sevdiğim evlâdlarım").

---

### Register Page

Pages from bound administrative volumes (*defter*) characterised by tabular layout, columns, numbered entries, and systematic organisation. Ottoman registers include tax surveys (*tahrir defterleri*), treasury records (*muhasebe defterleri*), important affairs registers (*mühimme defterleri*), census records, and court registers (*kadı sicilleri*). The physical form is a bound volume, often large-format, with consistent internal structure across pages.

**HTR challenges:** Tabular layout requires column segmentation before line-by-line processing. Financial registers may use Siyakat script — the most challenging Ottoman script for any form of recognition. Systematic abbreviations in registers assume the reader knows the administrative formulae.

**Initiative status:** No register processing protocols have been published yet. The planned document-type guides include register-specific processing notes. Siyakat registers represent the most distant frontier for HTR development.

---

### Newspaper / Gazette

Printed periodicals with mastheads, multiple columns, issue numbering, and (in later periods) advertisements. The initiative distinguishes between two sub-types:

**Official gazette (*Takvîm-i Vekâyi* / *Cerîde-i Resmiye*):** Government-published organs containing decrees, appointments, imperial itineraries, and official announcements. The Takvîm-i Vekâyi (from 1831) is the initiative's primary corpus, with issues 1, 181, and 185 partially processed and further issues planned. Layout is relatively formal with consistent column structure. Printed in Nesih type.

**News and political newspapers:** Independent or party-affiliated press, proliferating after the Tanzimat (1839) and especially during the Second Constitutional Period (1908–1918). The initiative's V3-T-Newspaper skill file was developed for the Tanin newspaper and adapted for the Peyâm. These publications feature political commentary, editorial voice shifts, constitutional article citations, and triple-calendar dating (Hijri/Rumi/Gregorian).

**HTR challenges:** Multi-column layout requires manual or automated column segmentation. Mastheads and section headers often use a different typeface from body text. Advertisements and notices may interrupt article flow. Damaged or foxed copies are common. The initiative's V3-S-Newspaper and V3-S-Minimal visual capture protocols address these challenges at Stage 1.

**Initiative status:** Most extensively developed document type. Published skill files include V3-S-Newspaper (visual capture), V3-T (Takvîm-i Vekâyi semantic processing), and V3-T-Newspaper (constitutional-era journalism).

---

### Periodical / Journal

Regular publications with volume and issue numbers but distinguished from newspapers by their content (literary, scientific, cultural) and publication frequency (typically monthly or quarterly). Ottoman literary journals (*mecmû'a*) carried serialised fiction, poetry, essays, and illustrations. Scientific and technical journals contained diagrams and specialised vocabulary.

**HTR challenges:** Similar to newspapers in layout terms. Content may span multiple registers and vocabulary domains within a single issue.

**Initiative status:** No dedicated skill files yet. Processing would draw on V3-T-Newspaper with adaptations for literary or technical register.

---

### Map / Chart

Documents where geographic features dominate, with text labels scattered across the image rather than arranged in lines. Ottoman maps (*harita*) include military campaign maps, provincial surveys, and nautical charts. The Ottoman Map Inventory (Balkans, 1890) in the project files represents this type.

**HTR challenges:** Text does not follow linear baselines. Labels appear at various orientations and sizes. Script identification must work at the level of individual labels rather than page-wide assessment. Map processing is fundamentally different from text-document processing and falls outside the current pipeline architecture.

**Initiative status:** The Ottoman Map Inventory (Balkans, 1890) has been processed as a V3 analysis, but no dedicated map-processing skill file exists. Map labels represent a distinct HTR challenge that may require a purpose-built protocol.

---

### Mixed / Composite

Documents combining multiple types on a single page — for example, a printed form with handwritten entries, a manuscript page with a pasted newspaper clipping, or an official document with later archival annotations in a different script and language. Mixed documents are common in 19th- and 20th-century bureaucratic contexts.

**HTR challenges:** Each layer requires separate processing with potentially different skill files. The S0-Triage protocol flags mixed documents and recommends processing each component separately.

**Initiative status:** Encountered frequently in practice. The Letter 1904 analysis (İSAM HHR 164a) features a printed letterhead with a handwritten body — a common mixed type that the V3-T-C skill file handles by processing each zone independently.

---

## Relationship to Other Classifications

Document type intersects with but does not determine [genre](By-genre) or [script type](By-script-type):

| Document Type | Possible Genres | Possible Scripts |
|---------------|----------------|-----------------|
| Manuscript folio | Chronicle, poetry, commentary, legal opinion, treatise | Nesih, Nastaliq, Divani, Rik'a |
| Official document | Imperial decree, appointment, treaty | Divani, Celi Divani, Nesih |
| Correspondence | Administrative, personal, diplomatic | Rik'a, Nesih |
| Register page | Tax survey, court record, treasury account | Nesih, Siyakat, Rik'a |
| Newspaper/gazette | Official gazette, political journalism, literary serialisation | Nesih (printed) |
| Map/chart | Military, administrative, nautical | Various (label-level) |

The [S0-Triage](Document-reconnaissance) protocol uses document type as its **first** classification step, before assessing genre, script, or quality — because production method and physical form determine which visual capture strategy to apply.

---

## Further Reading

- [By genre](By-genre) — Classification by content type
- [By script type](By-script-type) — Classification by writing system and calligraphic style
- [Document reconnaissance](Document-reconnaissance) — The S0-Triage protocol for preliminary assessment
- [Visual capture](Visual-Capture) — Stage 1 processing protocols
- [Semantic processing](Semantic-Processing) — Stage 2 processing protocols
- [Demonstration skill files](Demonstration-Skill-Files) — Published protocol examples

---

*Last updated: 8 February 2026 · v1.1*
