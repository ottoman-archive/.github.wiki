# Metadata
Author: Claude Opus 4.6 in Claude Ottoman Turkish Project, prompted and edited by Colin Greenstreet | Wiki entry created: Sunday, February 8th 2026

Version: v1.1

Version history:
- v1.0 (8 February 2026): Initial draft. Compiled from initiative research documents (Ottoman_HTR_OCR_Initiatives_Comprehensive_v1_0_02022026.md, Ottoman_HTR_Expert_Profiles_v1_1_02022026.docx) and web research.
- v1.1 (8 February 2026): Fixed broken SSRN shorthand URL for Broadwell, Patel & Tekgürler (2025); replaced with full SSRN URL and added DOI.

Validation: Links and claims require periodic verification as the field is evolving rapidly

----

# HTR/OCR landscape

This page surveys existing Ottoman Turkish HTR and OCR initiatives, providing context for the Opening the Ottoman Archive initiative's methodology. The field is active and growing, with approximately ten distinct projects operating globally. A notable development in 2025 is the emergence of LLM-based approaches alongside the conventional CNN/RNN/LSTM architectures that have dominated the field to date.

This page is maintained as a reference. The initiative's own methodology is documented in the [Project introduction](Project-introduction) and the Pipeline pages.

---

## Key Observations

Three patterns characterise the current landscape:

**Commercial Turkish initiatives dominate scale.** The four Turkey-based initiatives (Muteferriqa, Wikilala, Osmanlica.com, IRCICA) collectively process over 9 million pages, dwarfing academic projects. This reflects both Turkish government and foundation funding (TÜBİTAK, IRCICA) and diaspora demand from Turkish-speakers seeking access to their heritage.

**Printed Nesih is the only script with working systems.** All initiatives reporting usable accuracy levels (below 10% CER) operate on printed Nesih type. Handwritten manuscripts remain a frontier — the best-reported result on manuscript material is approximately 25% CER (QhoD project on 18th-century Nesih using Transkribus). No initiative has published results on Divani, Nastaliq, or Siyakat scripts.

**LLM-based approaches are emerging.** Until recently, all Ottoman HTR/OCR initiatives used conventional trained-model architectures (CNN, RNN, LSTM, TrOCR). In 2025, researchers began exploring large language model and multi-modal approaches, converging with the methodology this initiative has been developing since late 2025.

---

## Commercial Initiatives

### Muteferriqa (Miletos Inc.)

The largest-scale Ottoman OCR initiative globally. Named after İbrahim Müteferrika, who introduced printing to the Ottoman Empire in 1727.

| | |
|---|---|
| **URL** | https://www.muteferriqa.com |
| **Scale** | 7.5 million pages, 1.66 million visuals |
| **Focus** | Printed Ottoman Turkish (18th–mid-20th century) |
| **Location** | Turkey (commercial) |
| **Technology** | Proprietary deep learning OCR (since 2014) |
| **Subscribers** | British Library, UCL, Cornell, Columbia, İzmir Institute of Technology |

Features include full-text search with wildcard, fuzzy, and proximity search capabilities; trilingual query support (Ottoman, Turkish, English); and automated spelling variation matching.

---

### Wikilala (Hiperlink)

A crowdsourced Ottoman document platform, sometimes described as the "Google of Ottoman Turkish."

| | |
|---|---|
| **URL** | https://www.wikilala.com |
| **Scale** | 109,000+ documents (45,000 newspapers, 32,000 journals, 4,000 books, 26,000 articles) |
| **Focus** | Printed Ottoman Turkish |
| **Location** | Turkey (commercial/crowdsourced) |
| **Technology** | OCR with Arabic/Latin letter input; crowdsourced transcriptions |

Lower barrier to entry than Muteferriqa (free with institutional email). The crowdsourcing model distinguishes it from purely commercial competitors.

---

## Academic Initiatives

### Osmanlica.com (Mina Arge)

The only Turkish initiative with peer-reviewed technical publications in international venues. Operates a three-stage pipeline (OCR → Transliteration → Translation) that parallels aspects of the Opening the Ottoman Archive methodology.

| | |
|---|---|
| **URL** | https://www.osmanlica.com |
| **Scale** | User-uploaded documents (no fixed corpus) |
| **Focus** | End-to-end Ottoman → Modern Turkish pipeline |
| **Location** | Turkey (academic/commercial, Istanbul University-Cerrahpaşa) |
| **Technology** | CNN/LSTM/CRNN deep learning models |
| **Funding** | TÜBİTAK (Turkish Scientific Research Council); KOSGEB |
| **Accuracy** | ~96% character accuracy claimed on printed Nesih |

**Publications:**
- Dölek & Kurt (2021) "Ottoman OCR: Printed Naskh Font" — IEEE INISTA
- Dölek & Kurt (2022) "A deep learning model for Ottoman OCR" — *Concurrency and Computation: Practice and Experience* (Wiley)
- Dölek & Kurt (2023) "Ottoman Optical Character Recognition with deep neural networks" — *Journal of the Faculty of Engineering and Architecture of Gazi University*
- Uzan & Dölek (2025) — *Fırat University Journal of Social Sciences* — [EBSCOhost link](https://openurl.ebsco.com/EPDB%3Agcd%3A6%3A2198742/detailv2?sid=ebsco%3Aplink%3Acrawler&id=ebsco%3Adoi%3A10.18069%2Ffiratsbed.1570398)

---

### Digital Ottoman Corpora

An academic HTR project focused on 19th-century Ottoman periodicals, affiliated with NYU Abu Dhabi.

| | |
|---|---|
| **URL** | https://www.digitalottomancorpora.org |
| **Scale** | 386 pages trained for Transkribus model |
| **Focus** | Printed Ottoman Turkish periodicals |
| **Location** | USA/International (academic) |
| **Technology** | Transkribus (HTR) |
| **Public model** | OttomanTurkish_Print_1 — 7.20% CER (June 2023) |

The OttomanTurkish_Print_1 model is publicly available on the Transkribus platform and represents the most accessible entry point for researchers wanting to experiment with Ottoman print HTR.

**Publications:**
- Kırmızıaltın et al. (2022) "Challenges of Transcribing Ottoman Turkish" — *Digital Humanities Quarterly* 16:2 — [PDF](https://dhq-static.digitalhumanities.org/pdf/000577.pdf)

**Related:**
- Elif Derin (2025) "Digitalisation of Ottoman Turkish with Transkribus" — [Digital Ottoman Studies](https://www.digitalottomanstudies.com/post/digitalisation-ottoman-turkish-with-transkribus) — a practical tutorial for using the OttomanTurkish_Print_1 model.

---

### QhoD (Quellen zur habsburgisch-osmanischen Diplomatie)

An Austrian Academy of Sciences project focused on 18th-century Habsburg-Ottoman diplomatic sources, providing the most substantial published results on handwritten Ottoman manuscript recognition.

| | |
|---|---|
| **URL** | https://qhod.net |
| **Scale** | Diplomatic corpus (Passarowitz embassy materials) |
| **Focus** | 18th-century manuscript Nesih |
| **Location** | Austria (academic, Austrian Academy of Sciences) |
| **Technology** | Transkribus (HTR) |
| **Accuracy** | ~25% CER on handwritten Nesih |

The QhoD project's results on handwritten material illustrate the scale of the challenge: 25% CER means roughly one character in four is wrong, making automated output unusable without extensive manual correction. Their experience with Nastaliq (layout analysis fails entirely) and Divani (requires manual baseline annotation) underscores why handwritten scripts remain a frontier.

---

### MultiHTR (Multilinguale Handschriftenerkennung)

A University of Freiburg project developing multilingual HTR models across German, Russian, Serbian, and Ottoman Turkish, with a focus on making historical handwritten materials accessible to diaspora communities.

| | |
|---|---|
| **URL** | https://www.multihtr.uni-freiburg.de |
| **Scale** | Multiple trained models across four languages |
| **Focus** | Multilingual HTR models (German, Russian, Serbian, Ottoman Turkish) |
| **Location** | Germany (academic, University of Freiburg) |
| **Technology** | Transkribus |

**Publications:**
- Tikhonov, Loew, Matić-Chalkitis, Meindl & Rabus (2022) "Multilingual Handwritten Text Recognition (MultiHTR) or Reading Your Grandma's Old Letters in German, Russian, Serbian, and Ottoman Turkish with Artificial Intelligence" — in *The Palgrave Handbook of Digital and Public Humanities*, Palgrave Macmillan/Springer — [SpringerLink](https://link.springer.com/chapter/10.1007/978-3-031-11886-9_12)
- Rabus (2019) "Recognizing Handwritten Text in Slavic Manuscripts: A Neural-Network Approach Using Transkribus" — *Scripta & e-Scripta* 19: 9–32

---

## Networks and Coordination

### OTRN (Ottoman Text Recognition Network)

A coordination network connecting researchers and students working on Ottoman HTR, with a particular focus on Transkribus. Founded in 2021 following the "HTRising Ottoman Manuscripts" workshop at the University of Vienna (February 2021). The network's membership includes individuals from several other initiatives on this page, functioning as a connecting node across the field.

| | |
|---|---|
| **URL** | https://otrn.univie.ac.at |
| **Focus** | Network and coordination; transcription standards development; annual workshops |
| **Location** | Austria (University of Vienna, Department of Near Eastern Studies) |
| **Founded** | 2021 |
| **Contact** | aysu.akcan@univie.ac.at |

Activities include developing transcription standards for Ottoman text recognition, testing page segmentation and layout analysis across different writing styles, creating models for Ottoman handwritten and printed texts, and organising annual online workshops.

---

## Institutional Initiatives

### IRCICA Farabi Digital Library

The Organisation of Islamic Cooperation's research centre, which produced the historically first dedicated Ottoman OCR system in 2011.

| | |
|---|---|
| **URL** | https://library.ircica.org |
| **Scale** | ~2 million scanned pages + 70,000 photographs |
| **Focus** | Islamic heritage including Ottoman Turkish |
| **Location** | Turkey (institutional) |
| **Key holdings** | Complete Takvîm-i Vekâyi collection (1831–1921, except Issue 18); Ottoman salnames; Yıldız Photograph Albums |
| **Technology** | In-house OCR (2011, trademarked by Turkish Patent Institute) |

IRCICA's complete Takvîm-i Vekâyi digitisation is directly relevant to the Opening the Ottoman Archive initiative's primary corpus. Their 2011 OCR may be outdated by current standards but was pioneering work and provides a searchable baseline.

---

## Emerging LLM-Based Approaches

The conventional HTR/OCR landscape described above relies on CNN/RNN/LSTM architectures trained on ground-truth data. In 2025, researchers began exploring large language model and multi-modal approaches:

### Broadwell, Patel & Tekgürler (2025)

A Stanford-affiliated project applying multilingual TrOCR-based models to Arabic-script languages including Ottoman Turkish.

- "Multilingual Handwritten Text Recognition (HTR) Models for Large-scale Processing of Archival Documents in Low-Resourced Arabic-Script Languages" (March 2025)
- SSRN: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5190984
- DOI: http://dx.doi.org/10.2139/ssrn.5190984

### Stanford CS231n Project (2025)

A course project exploring multi-modal large language models for historical Ottoman handwritten text recognition. Not peer-reviewed.

- Paper: https://cs231n.stanford.edu/2025/papers/text_file_840590127-CS231n_final_project%20(2).pdf

These developments suggest growing academic interest in the LLM-based approaches that the Opening the Ottoman Archive initiative has been developing since late 2025.

---

## Reference Tools

### LexiQamus

An Ottoman Turkish dictionary tool (not HTR/OCR) that is useful as a reference resource for semantic processing.

| | |
|---|---|
| **URL** | https://www.lexiqamus.com |
| **Focus** | Ottoman Turkish–Modern Turkish dictionary |

---

## Transkribus Ottoman Models

For researchers wanting to experiment with conventional HTR tools, two publicly available Transkribus models exist for Ottoman Turkish:

- **OttomanTurkish_Print_1** (Digital Ottoman Corpora) — 7.20% CER on printed periodicals
- **Ottoman-Turkish Generic** — a general-purpose model with less published performance data

Transkribus is free to register (500 initial credits; printed models cost approximately 1 credit per 6 pages). The Elif Derin tutorial linked under Digital Ottoman Corpora above provides a step-by-step guide.

---

## Further Reading

- [Project introduction](Project-introduction) — The initiative's own methodology
- [By script type](By-script-type) — How external initiative performance varies by script
- [Demonstration skill files](Demonstration-Skill-Files) — Published examples of the initiative's approach

---

*Last updated: 8 February 2026 · v1.1*


