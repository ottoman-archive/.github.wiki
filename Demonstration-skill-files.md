<details>
<summary><strong>Metadata</strong></summary>

Author: Claude Opus 4.5 in Claude Ottoman Turkish Project, prompted and edited by Colin Greenstreet | Wiki entry created: Wednesday, February 4th 2026 | Wiki entry modified: Sunday, February 8th 2026

Version: v1.1

Version history:
- v1.0 (4 February 2026): Initial draft.
- v1.1 (8 February 2026): Rewrite of S0-Triage v1.0 text; added collapsing metadata feature.

Validation: This wiki entry requires review by Colin Greenstreet

</details>

----

# Opening the Ottoman Archive — Demonstration Skill Files

Three skill files from the **Opening the Ottoman Archive** Ottoman Turkish HTR (handwritten text recognition) project, demonstrating a two-stage pipeline for transcribing Ottoman Turkish documents and optional preparatory document reconaissance, using large language models (LLMs).

## Core Pipeline

1. **V3-S-Minimal** — Visual capture protocol for use with Google Gemini. Pure script-to-Unicode conversion with zero semantic interpretation. Designed for Perso-Arabic script documents.

2. **V3-T-Government-Gazette** — Semantic processing protocol for use with Claude. Takes the visual capture output and performs transcription, transliteration, translation, and named entity recognition.

## Optional Preparatory Step

3. **S0-Triage v1.0** — [Document reconnaissance](Document-reconnaissance) protocol for use with Claude. Classifies a document through visual inspection alone — without reading its content — by document type, genre, and script type. Results inform which variant of the V3-S and V3-T files to use or how to adapt them.

## Other Skill Files

Additional skill files are under development in collaboration with Ottoman Turkish scholars. Once they have been tested and validated they will be made publicly available with full documentation. These skill files will cover a wide range of script, document type, and genre from the C16th to the early C20th.

For research purposes, skill files under development can be requested by contacting Colin Greenstreet at [email].

## Project

Part of the [Opening the Ottoman Archive](https://github.com/ottoman-archive) initiative. For methodology and documentation, see the [project wiki](https://github.com/ottoman-archive/.github/wiki).

---

*Last updated: 8 February 2026 · v1.1*