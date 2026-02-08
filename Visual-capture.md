Author: Colin Greenstreet | Wiki entry created: Wednesday, February 4th 2026

## PART ONE: VISUAL CAPTURE SKILL FILES (V3-S Family)

These operate at Stage 1 of the two-stage pipeline. They run on Google Gemini 3 Pro Preview at extreme visual-grounding settings (Temperature 0.2, Media Resolution High, Thinking Low, Top-P 0.15). Their purpose is pure script-to-Unicode conversion with zero semantic interpretation.

---

### 1. V3-S-Minimal (developed first for Ottoman Government Gazette Takvîm-i Vekâyi)


- **Status:** Referenced as parent protocol by all V3-S-Newspaper versions and in multiple analysis JSONs. No standalone file present in project.
- **Scope:** Dual-column/single-page Perso-Arabic script capture.
- **Significance:** The foundational visual capture protocol. Developed first for Ottoman Government Gazette Takvîm-i Vekâyi. Its letter-shape tables (dot patterns → Unicode characters) and "camera metaphor" are inherited by all V3-S-Newspaper versions. The Leipzig B.or.290/01 experiment (Exp. 159) used V3-S-Minimal directly for a manuscript page.
- **Relationship:** Parent of V3-S-Newspaper family. Referenced as the visual capture protocol in all V3-T analysis JSONs.

<p align="center">
  <img src="https://github.com/ottoman-archive/.github/raw/main/images/V3-S_Minimal_Gemini_Image_06022026.png" width="1000" alt="Opening the Ottoman Archive — Generative Lives, January 4th 2026">
</p>

---

### 2. V3-S-Newspaper

**File:** `V3_S_Newspaper_Skill_File_with_User_Notes.md`  
**Name:** V3-S-Newspaper v1.0  
**Date created:** December 30, 2025  
**Created by:** Colin Greenstreet (with Claude)  
**Tested:** Experiment 153 — Peyam newspaper (c. 1919), a Second Constitutional Period–era newspaper. Source: Internet Archive. Result: 5.6s processing time but reversed column order.

**What the skill file does:**  
Extends V3-S-Minimal for multi-column Ottoman newspaper pages. Introduces zone-based processing: a masthead zone (horizontal bands) followed by a column zone (right-to-left, top-to-bottom). Handles non-text elements (photographs, illustrations, advertisements, tables) via flag-and-skip. Outputs nested JSON with per-zone line arrays and visual anomaly flags. Includes a comprehensive 260-line "User Notes" section documenting design decisions, alternatives considered, and known limitations — not passed to Gemini.

**Relationship to other skill files:**
- **Parent:** V3-S-Minimal
- **Downstream pair:** V3-T-Newspaper (planned at time of writing; later created)
- **Superseded by:** v1.1, then v1.2

---

### 3. V3-S-Newspaper v1.1

**File:** `V3_S_Newspaper_Skill_File_v1_1_with_User_Notes.md`  
**Name:** V3-S-Newspaper v1.1  
**Date created:** December 30, 2025  
**Created by:** Colin Greenstreet (with Claude)  
**Tested:** Experiment 154 — same Peyam page. **FAILED CATASTROPHICALLY.** Processing time exploded from 5.6s to 236s. Gemini's thought trace showed massive semantic reasoning about article boundaries, date discrepancies, and content flow — precisely what V3-S-Minimal forbids. Column order still reversed.

**What the skill file does:**  
Attempted to improve v1.0 by adding: operator pre-specification of visual elements ("Visual Element Inventory"), a verification checkpoint for column count, position labels ("rightmost," "center-left"), and enhanced anomaly flagging. All additions proved counterproductive.

**Relationship to other skill files:**
- **Parent:** V3-S-Newspaper v1.0
- **Status:** Deprecated. A critical negative result — the empirical demonstration of the Skill File Paradox. The language "LAYOUT SPECIFICATION (operator-verified)," "inventory," and "VERIFICATION CHECKPOINT" triggered catastrophic semantic processing.
- **Replaced by:** V3-S-Newspaper v1.2

---

### 4. V3-S-Newspaper v1.2

**File:** `V3_S_Newspaper_Skill_File_v1_2_with_User_Notes.md`  
**Name:** V3-S-Newspaper v1.2  
**Date created:** December 30, 2025  
**Created by:** Colin Greenstreet (with Claude)  
**Tested:** Designed post-Experiment 154 to restore V3-S-Minimal's processing efficiency. Target: <10 seconds processing, zero content words in thought trace.

**What the skill file does:**  
Radical simplification responding to v1.1's failure. Returns to V3-S-Minimal's "camera" philosophy with one key innovation: edge-anchored column instructions using the "typewriter model" (start at right edge → scan down → step left → repeat). Bans all relational/semantic language ("rightmost" → "at right edge"; removes "verify," "inventory," "compare," "determine," "article," "headline"). Simplifies non-text elements to generic `[IMAGE]`, `[RULE]`, `[END]`. Removes position labels, verification checkpoints, and the visual element inventory. The Gemini-facing skill file is roughly half the length of v1.1's.

**Relationship to other skill files:**
- **Parent:** V3-S-Newspaper v1.0 (conceptually returns to v1.0's simplicity with edge-anchoring fix)
- **Supersedes:** v1.0 and v1.1
- **Downstream pair:** V3-T-Newspaper
- **Key lesson embodied:** The Skill File Paradox — complex instructions degrade visual capture by triggering semantic processing.

---

### Ghost protocols (V3-S family, not in project)

- **V3-S-Naskh:** Referenced in V3-T-Quranic's workflow ("Receive Arabic Unicode from V3-S-Naskh capture"). Presumably a visual capture variant for Arabic naskh script. Not present as a file.
- **V3-S-Siyakat:** Mentioned in project memory as "in development" for specialized Ottoman financial scripts. Not yet created as a file.

---
