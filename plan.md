# Plan: Audit and Fix taocp_slides_20260723.tex

## Status: DONE

## Audit Findings

### Source Material Reviewed
- `assets/fasc8a(1).pdf` and `assets/fasc8a(2).pdf` — Pre-Fascicle 8A: Hamiltonian Paths and Cycles
- `assets/claude-cycles.pdf` — Knuth's "Claude's Cycles" paper (28 Feb 2026, revised 14 Apr 2026)

### Accuracy Errors Found

**Error 1 — Section number (line 472)**
- Current: `"Section 7.2.4: Hamiltonian Paths and Cycles"`
- Correct: `"Section 7.2.2.4: Hamiltonian Paths and Cycles"`
- Source: Fascicle table of contents (p. v) and all page headers in fasc8a.

**Error 2 — Name misspelling (line 495)**
- Current: `"Fillip Stappers"` (two l's)
- Correct: `"Filip Stappers"` (one l)
- Source: claude-cycles.pdf ("My friend Filip Stappers") and fascicle preface (p. iv, "Filip Stappers").

**Error 3 — Relationship descriptor (line 495)**
- Current: `"His associate, Fillip Stappers"`
- Correct: `"His friend, Filip Stappers"`
- Source: claude-cycles.pdf uses "My friend Filip Stappers", never "associate".

### Non-Errors Confirmed
- `knuth-check.png` lives in project root (not assets/), found by LaTeX current-dir search — OK
- Timing estimates (Intro ~4m, Thesis ~9m, Synthesis ~7m ≈ 20m) are light but speaker-paced
- Hamilton "sold it as a puzzle game" — Icosian Game was sold by Jacques & Cie 1857, accurate
- Knuth age 88 in July 2026 — Knuth born Jan 10 1938, accurate
- "The LLM Claude solved one of his problems in 2026" — claude-cycles.pdf dated Feb 28 2026, accurate
- "After ~1 hour" — paper says "exploration number 31, came about one hour after the session began," accurate
- "generalization for odd values of m" — Filip tested odd m=3..101 and confirmed, accurate

### Structure Assessment
- Flow is logical: Intro → What/Who/Isn't TAOCP → Why Read It → Cool Stuff → Cons → Rejoinders → AI Story
- Commented-out Memory Management slide is intentionally excluded — fine
- Transition frames without titles (lines 102, 138, 406) are intentional style
- No slides need reordering

## Actions

### 1. Update plan.md — DONE (this file)

### 2. Fix Error 1: Section number — DONE
Changed "Section 7.2.4" → "Section 7.2.2.4" at line 472.

### 3. Fix Errors 2 & 3: Filip Stappers name and relationship — DONE
Changed frame subtitle "Enter Fillip Stappers" → "Enter Filip Stappers".
Changed "His associate, Fillip Stappers" → "His friend, Filip Stappers" at line 495.

### 4. Compile PDF to verify — DONE
pdflatex + bibtex + pdflatex: clean compile, 46 pages, no errors.

### 5. Final plan.md update — DONE

---

# Plan: Add Introduction Comic Lead-In Slides

## Status: DONE

## Goal
Based on the dialogue in `assets/comic/introduction.tex`, add detailed lead-in slides before a new dramatization frame showing `assets/comic/introduction.pdf`, mirroring the structure used for the "Claude's Cycles" anecdote.

## Comic Dialogue Summary (4 panels)
- Panel 1: "I'm a programmer, I'll read TAOCP! What coding language does it use? MIXAL!"
- Panel 2: "What's MIXAL? Assembly for MIX. Is MIX real? No, but there's a replacement. Is that real? No! And lots of math."
- Panel 3: "Do you like big-O? O-YEAH. This is where it came from! Solving problems? Puzzles are vegetables for your mind."
- Panel 4: "How many books? Three. Cool. Wait—four and a half. What? Well, seven planned. Let's start with one."

## Insertion Point
After `\begin{frame}{Scope of This Talk}` (line 89–94), before `\section{Thesis}` (line 96).

## Slides to Add (6 total)
1. Transition frame — "What's it actually like to open TAOCP for the first time?"
2. Lead-in: MIXAL — what coding language TAOCP uses
3. Lead-in: MIX/MMIX — the fictional computer(s)
4. Lead-in: The Math — Big-O, prerequisites, problem sets
5. Lead-in: Volume Count — 3 → 4.5 → 7 planned
6. Dramatization frame — `comic/introduction.pdf`

## Actions
### 1. Update plan.md — DONE (this entry)
### 2. Add 6 slides to taocp_slides_20260723.tex — DONE
### 3. Compile PDF to verify — DONE
Clean compile, 52 pages (up from 46). No new errors; pre-existing overfull hbox in references unaffected.

### 4. Final plan.md update — DONE

---

# Plan: Replace Broken TAOCP Image Link

## Status: DONE

## Goal
Replace the deleted `assets/taocp-full-set.jpg` references with the new image `assets/The_Art_of_Computer_Programming_(vol._1-4B)-2808.jpg`.

## Actions
### 1. Update plan.md — DONE (this entry)
### 2. Replace both occurrences in taocp_slides_20260723.tex — DONE
Lines 51 and 84: `taocp-full-set.jpg` → `The_Art_of_Computer_Programming_(vol._1-4B)-2808.jpg`

---

# Plan: Add MIX and MMIX Images to MIX/MMIX Slide

## Status: IN PROGRESS

## Goal
Add `assets/MIX.HEIC` and `assets/MMIX.HEIC` to the "On Pencil and Paper Computers / MIX and MMIX" slide (line 120). The slide already has a comment "show the two charts side by side."

## Actions

### 1. Convert HEIC files to JPEG — DONE
`assets/MIX.HEIC` → `assets/MIX.jpg`
`assets/MMIX.HEIC` → `assets/MMIX.jpg`

### 2. Rotate MIX.jpg 90° clockwise — DONE
MIX photo was taken sideways; rotated with `sips -r 90`.

### 3. Update plan.md — DONE (this entry)

### 4. Restructure frame at line 120 with two-column image layout — DONE
The frame had a malformed third `{}` group and stray items (lines 141–164, math prereqs content that drifted from the "Solution 1: A Math-First Approach" frame and was accidentally rendering via LaTeX error recovery). Replaced entire block with a clean two-column frame: MIX image + 3 bullets left, MMIX image + 3 bullets right.

### 5. Compile PDF to verify — DONE
Clean compile, 39 pages. The 7-page reduction from the pre-edit 46-page count is expected: the stray items that were rendering through error recovery have been removed (their proper home is the "Solution 1" frame in the dead zone, which was already not rendering). Only pre-existing error: `vertical-abstraction.drawio.pdf not found` (deleted asset, unrelated to this task).

### 6. Final plan.md update — DONE

---

# Plan: Move MIX Graphic to Left of Text

## Status: DONE

## Goal
On the active MIX slide (lines 100–109), the image is currently centered above the bullet points. Move it to the left of the text using a two-column layout.

## Actions

### 1. Update plan.md — DONE (this entry)

### 2. Restructure MIX frame with two-column layout — DONE
Image (0.45\textwidth) on left, bullet points (0.55\textwidth) on right. Matches the pattern used in other slides.

### 3. Compile PDF to verify — DONE
Clean compile, 40 pages, no errors.

### 4. Final plan.md update — DONE

---

# Plan: Split MIX and MMIX Slide Into Two Slides

## Status: DONE

## Goal
The frame "On Pencil and Paper Computers / MIX and MMIX" (lines 100–126) shows both computers side-by-side in a two-column layout. Split it into two sequential single-focus frames: one for MIX, one for MMIX. The closing note about formal notation goes on the MMIX slide.

## Actions

### 1. Update plan.md — DONE (this entry)

### 2. Edit taocp_slides_20260723.tex — DONE
Replace the combined MIX/MMIX frame with two frames: "MIX" and "MMIX".

### 3. Compile PDF to verify — DONE
Clean compile, 40 pages (up from 39). No new errors.

### 4. Final plan.md update — DONE

---

# Plan: Fix LaTeX Errors

## Status: DONE

## Errors Fixed

### 1. Missing `vertical-abstraction.drawio.pdf` (lines 177, 626)
File was deleted; appeared twice (once in the appendix duplicate of the Vertical Abstraction frame). Removed the `\includegraphics` and `\begin{columns}` layout from both frames, keeping only the text bullet points.

### 2. Undefined citation `\cite{citation needed}` (line 215)
Placeholder citation key `citation needed` is not in the bib file. Removed `\cite{citation needed}` and replaced `...` with `\ldots` for proper LaTeX ellipsis.

## Actions
### 1. Update plan.md — DONE (this entry)
### 2. Replace both broken Vertical Abstraction frames — DONE
### 3. Remove placeholder citation — DONE
### 4. Compile PDF to verify — DONE
Clean compile, 39 pages, no errors.
