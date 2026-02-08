Author: Claude Opus 4.6 in Claude Ottoman Turkish Project and Claude Tech Stuff Project, prompted and edited by Colin Greenstreet | Wiki entry created: Sunday, February 8th 2026

Version: v1.2

Validation: This wiki entry requires validation by Otoman Turkish scholars

#  By Script Type

This page catalogues the script types addressed by the Ottoman Turkish component of the **Opening the Ottoman Archive** initiative. Ottoman Turkish was written in multiple scripts across different administrative, literary, and confessional contexts. Each script presents distinct challenges for handwritten text recognition (HTR) and optical character recognition (OCR).

The table below provides an overview; detailed descriptions follow.

---

## Overview Table

| Script | Direction | Medium | Primary Period | Typical Genres | HTR Difficulty |
|--------|-----------|--------|----------------|----------------|----------------|
| **Nesih (Naskh)** — printed | RTL | Letterpress / lithograph | c. 1729–1928 | Newspapers, books, official gazettes, dictionaries | Moderate |
| **Nesih (Naskh)** — handwritten | RTL | Manuscript | 14th–20th c. | Correspondence, chronicles, poetry, court records | High |
| **Nastaliq (Ta'liq)** | RTL | Manuscript | 15th–19th c. | Persian-influenced literary and diplomatic texts | Very high |
| **Divani (Dîvânî)** | RTL | Manuscript | 15th–19th c. | Imperial decrees (fermans), berats | Very high |
| **Siyakat** | RTL | Manuscript | 15th–19th c. | Financial registers, treasury records | Extreme |
| **Rik'a (Rık'a)** | RTL | Manuscript | 19th–20th c. | Everyday correspondence, bureaucratic notes | High |
| **Karamanlidika** | LTR | Print / manuscript | 18th–early 20th c. | Religious texts, newspapers, community literature | Moderate–High |
| **Armeno-Turkish** | LTR | Print / manuscript | 18th–early 20th c. | Newspapers, literary works, community documents | High |

---

## Perso-Arabic Script Family

The first six script types below all use the Perso-Arabic writing system (right-to-left, with connected letterforms). They share a common alphabet but differ dramatically in their visual execution, the degree of abbreviation, and the administrative or literary contexts in which they appear. A critical point for HTR work is that **Ottoman specialists typically develop reading fluency in only one or two of these scripts**, making cross-script expertise rare.

### 1. Nesih (Naskh) — Printed

**Physical characteristics:** Nesih in its printed form appears as regular, upright letterforms with clear separation between words and consistent baseline spacing. Ottoman printing began with İbrahim Müteferrika's press (1729) and expanded dramatically from the mid-nineteenth century. Letterpress and lithographic technologies produced relatively uniform characters, though ligature conventions and typographic style varied across printing houses and periods.

**Genres and document types:**
- Official gazettes (*Takvîm-i Vekâyi*, from 1831)
- Newspapers and periodicals (proliferating after the Tanzimat, 1839)
- Books: literary, scientific, religious, legal
- Dictionaries and reference works

**Period:** c. 1729–1928 (end of Ottoman Arabic-script usage in Turkey)

**HTR status:** The most tractable Ottoman script for automated recognition. The Digital Ottoman Corpora project achieved 7.20% CER with their `OttomanTurkish_Print_1` model (June 2023). The Osmanlica.com project (Dölek & Kurt, Istanbul University-Cerrahpaşa; TÜBİTAK-supported) reports approximately 96% character recognition accuracy using a CRNN deep learning model trained specifically on printed Nesih; their OCR service is currently limited to this script. The regularity of typeset characters and consistent layout make printed Nesih the natural starting point for HTR pipeline development.

---

### 2. Nesih (Naskh) — Handwritten

**Physical characteristics:** Handwritten Nesih retains the upright, rounded letterforms of its printed counterpart but introduces significant variability through individual scribal hands. Letters are fully connected within words. Diacritical dots (distinguishing letters like ب/ت/ث) may be displaced, merged, or omitted. Short vowels are typically unwritten, as in all Ottoman Arabic-script writing. Line spacing, word spacing, and baseline regularity vary with the formality of the document and the skill of the scribe.

**Genres and document types:**
- Diplomatic and official correspondence
- Historical chronicles and narrative texts
- Poetry collections (*divans*)
- Court records (*sicils / şer'iyye sicilleri*)
- Manuscript copies of literary and religious works

**Period:** 14th–20th century (the standard book and correspondence hand throughout Ottoman history)

**HTR status:** Substantially harder than printed Nesih. The QhoD project reports approximately 25% CER using the Tekgürler Transkribus model trained on 18th-century Passarowitz embassy materials. Performance varies considerably across periods, individual hands, and document conditions.

---

### 3. Nastaliq (Ta'liq)

**Physical characteristics:** Nastaliq is visually distinguished by its sweeping, diagonal flow. Where Nesih sits relatively upright on the baseline, Nastaliq letters slope downward from right to left within each word, with dramatic vertical extensions on certain letter combinations. The script has a strong calligraphic tradition and was the prestige hand for Persian literary culture. Individual letterforms are more elongated and curved than in Nesih, and the spacing between words is often less distinct, with letter groups cascading across the line.

**Genres and document types:**
- Persian-language literary texts composed within the Ottoman sphere
- Bilingual Ottoman-Persian documents
- Poetry manuscripts, especially Persian-influenced genres
- Some diplomatic correspondence with Persian-speaking courts

**Period:** 15th–19th century (declining in administrative use but persistent in literary contexts)

**HTR status:** Existing HTR tools fail entirely. The QhoD project reports that Transkribus layout analysis cannot segment Nastaliq documents. The diagonal flow and cascading letter groups defeat baseline-detection algorithms designed for horizontal text. This represents a major gap in the field and a potential area where LLM-based visual capture (Gemini) may offer advantages over conventional HTR approaches.

---

### 4. Divani (Dîvânî)

**Physical characteristics:** Divani is the script of imperial authority. Its letterforms are rounded and compressed, with exaggerated horizontal extensions and swooping curves that create a dense, ornamental texture on the page. The most elaborate variant, *Divani-i Humâyûn* (also called *celi divani*), fills interlinear spaces with decorative flourishes, making individual letters nearly impossible to isolate visually. Baselines in Divani are not horizontal — they curve and undulate following the calligrapher's compositional design. The script was deliberately difficult to read as a security measure against forgery.

**Genres and document types:**
- Imperial decrees (*fermans*)
- Letters of appointment (*berats*)
- Sultanic correspondence
- Treaties and diplomatic instruments

**Period:** 15th–19th century (formalised under the Ottoman *divan* chancellery system)

**HTR status:** Like Nastaliq, Divani defeats conventional HTR layout analysis. The QhoD project notes the impossibility of drawing automated baselines, with researchers resorting to manual baseline annotation — a process described (with some irony) as "drawing baselines manually" on a 1682 ferman. The decorative density and non-linear layout make Divani among the most challenging scripts for any form of automated recognition.

---

### 5. Siyakat

**Physical characteristics:** Siyakat is a radically abbreviated administrative script in which standard Arabic letterforms are reduced to minimal strokes. Many letters that are visually distinct in other scripts become identical in Siyakat; meaning is recovered through context, position, and the reader's knowledge of the bureaucratic formulae being recorded. Diacritical dots are almost entirely absent. The script was used specifically for financial and accounting purposes, and its opacity was functional — it prevented tampering with fiscal records by anyone outside the trained bureaucratic cadre.

**Genres and document types:**
- Treasury registers (*defter*)
- Tax records and fiscal surveys
- Accounting ledgers
- Budget documents

**Period:** 15th–19th century (gradually displaced by Rik'a and eventually Latin script in the reform period)

**HTR status:** Not tested by any current HTR project. The extreme abbreviation and the absence of diacritical marks place Siyakat beyond the reach of existing automated approaches. Even human readers require specialised training in Ottoman fiscal palaeography to decipher Siyakat documents. This script represents the most challenging frontier for any future HTR development.

---

### 6. Rik'a (Rık'a)

**Physical characteristics:** Rik'a is a simplified cursive hand developed for speed and everyday use. Letterforms are compact and rounded, with minimal ornamentation. Compared to Nesih, Rik'a sacrifices clarity for velocity — letters are often reduced to quick strokes, and connections between letters may be simplified or abbreviated. The script was the standard hand for everyday writing in the late Ottoman period, much as cursive handwriting served in the Latin-script world. It is more legible than Divani or Siyakat but less regular than formal Nesih.

**Genres and document types:**
- Everyday personal and bureaucratic correspondence
- Administrative notes and memoranda
- Late Ottoman bureaucratic records
- Personal notebooks and diaries

**Period:** 19th–early 20th century (became the dominant everyday hand during the reform period)

**HTR status:** The Digital Ottoman Corpora project lists Rik'a as a planned target, but no published results exist. The Osmanlica.com project has identified Rik'a HTR as an active development priority (as of 2022), though no public model or accuracy metrics have been released. The variability of individual hands and the speed-driven abbreviations make Rik'a moderately challenging, though its relative regularity compared to Nastaliq or Divani suggests it may be more tractable than those scripts.

---

## Cross-Script Types

The following two script types are linguistically Ottoman Turkish but use non-Arabic writing systems. They arose from the confessional and communal diversity of the Ottoman Empire, where Greek Orthodox and Armenian communities sometimes wrote Turkish in their own scripts. These cross-script types require specialised processing because the *language* is Turkish while the *script* is not.

### 7. Karamanlidika (Turkish in Greek Script)

**Physical characteristics:** Karamanlidika uses the Greek alphabet — including polytonic diacritical marks in earlier materials — to represent Turkish-language content. The letterforms follow Greek typographic and scribal conventions (left-to-right, uncial or minuscule forms depending on period and formality). Printed Karamanlidika uses standard Greek typography of the period, while manuscripts follow Greek scribal hands. The principal challenge is that Greek orthographic conventions must be "decoded" to recover the underlying Turkish phonology — a mapping that was not fully standardised across communities.

**Genres and document types:**
- Religious texts for Greek Orthodox Turkish-speaking communities
- Newspapers and periodicals
- Community literature and almanacs
- Translations of Ottoman official documents for non-Arabic-script-reading populations

**Period:** 18th–early 20th century (principally associated with Karamanlı communities of central Anatolia, but also produced in Constantinople and other centres)

**HTR status:** Karamanlidika represents a distinct cross-linguistic HTR challenge. The initiative has developed a dedicated Stage 2 semantic processing protocol (`V3-T-Greek-Karamanli`) for handling the Turkish-to-Greek script mapping. Türesay has selected Karamanlidika texts as part of the initiative's testing corpus, making this an active area of development. The script's regularity (especially in print) is comparable to standard Greek, but the semantic processing layer must handle cross-linguistic phonological mapping.

---

### 8. Armeno-Turkish (Turkish in Armenian Script)

**Physical characteristics:** Armeno-Turkish uses the Armenian alphabet (left-to-right, with distinctive letterforms unrelated to either Latin or Arabic scripts) to write Turkish-language content. Armenian script has 38 letters in its classical form, providing a phonetically richer character set than Greek for representing Turkish sounds. Both printed (using Armenian moveable type, established early in Armenian publishing history) and manuscript forms exist. As with Karamanlidika, the mapping between script and language was not fully standardised.

**Genres and document types:**
- Newspapers and periodicals for Armenian Turkish-speaking communities
- Literary works and translations
- Community and ecclesiastical documents
- Commercial correspondence

**Period:** 18th–early 20th century (associated with Armenian communities across the Ottoman Empire, especially Constantinople)

**HTR status:** Foundational research stage. Claude's documented difficulties with Armenian Unicode suggest that a two-stage pipeline (Gemini for visual capture, Claude for semantic processing) will be necessary, paralleling the approach used for Ottoman Turkish in Arabic script. No dedicated protocols have been published yet, but the repository architecture includes a planned `V3-T-Armenian-Armeno-Turkish` protocol.

---

## Handwritten vs. Printed: Summary

| Characteristic | Printed Documents | Handwritten Manuscripts |
|---------------|-------------------|------------------------|
| **Letterform consistency** | High (typeset or lithographed) | Variable (individual scribal hands) |
| **Baseline regularity** | Horizontal, uniform | Ranges from regular (Nesih) to curved (Divani) |
| **Layout predictability** | Columns, headers, mastheads | Variable; marginal annotations common |
| **Diacritical marks** | Generally present and positioned | Often displaced, merged, or omitted |
| **Period** | c. 1729 onward (Ottoman printing) | Entire Ottoman period (14th–20th c.) |
| **Scripts encountered** | Nesih only | Nesih, Nastaliq, Divani, Siyakat, Rik'a |

---

## Further Reading

- [Visual Capture](https://github.com/ottoman-archive/.github/wiki/Visual-Capture) — Stage 1 protocols for document image processing
- [Semantic Processing](https://github.com/ottoman-archive/.github/wiki/Semantic-Processing) — Stage 2 protocols for transliteration and translation
- [Demonstration Skill Files](https://github.com/ottoman-archive/.github/wiki/Demonstration-Skill-Files) — Published protocol examples
- [By document type](https://github.com/ottoman-archive/.github/wiki/By-document-type) — Classification by administrative and literary genre
- [By genre](https://github.com/ottoman-archive/.github/wiki/By-genre) — Classification by scholarly genre

---

*Last updated: 8 February 2026 · v1.2*