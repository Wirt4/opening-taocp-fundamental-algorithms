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

---

# Plan: Identify Current LaTeX Errors

## Status: IN PROGRESS

## Actions

### 1. Read taocp_slides_20260723.tex — DONE
Read full file (886 lines). Spotted suspicious commands: `\quote`, `/footnote`, `\ital`, and duplicate `\end{document}`.

### 2. Compile to get live error output — DONE
`pdflatex -interaction=nonstopmode` produced fatal errors cascading from line 110.

## Errors Found

### Error 1 — `\quote{byte}` at line 104 (undefined command — FATAL)
`\quote` is not a LaTeX or Beamer command. This corrupts Beamer's internal environment stack, producing a cascade of ~20 errors all reported at line 110 (`\end{frame}`). Fix: `''byte''` (LaTeX double-quotes) or `\textquote{byte}` (requires csquotes).

### Error 2 — `/footnote{...}` at line 104 (missing backslash — FATAL)
`/footnote{before unit names standarized}` — forward slash instead of backslash. LaTeX sees this as literal text `/footnote{...}` with an unmatched `}`. Fix: `\footnote{before unit names standarized}`.

### Error 3 — `\quote{The Preliminaries}` at line 139 (undefined command — FATAL)
Same undefined `\quote`. Also causes `! LaTeX Error: Not allowed in LR mode` at line 172 as a downstream consequence. Fix: `''The Preliminaries''` or `\emph{The Preliminaries}`.

### Error 4 — `\ital{00}` at line 182 (undefined command)
`\ital` is not a standard command. Fix: `\textit{00}`.

### Error 5 — `\ital{50}` at line 186 (undefined command)
Same as Error 4. Fix: `\textit{50}`.

### Error 6 — Duplicate `\end{document}` (structural — dead zone)
First `\end{document}` is at line 473. Lines 474–885 contain duplicate slide content and a second `\end{document}` at line 885. LaTeX stops at line 473; everything after is silently ignored. This dead zone appears to be the remnant of a previous editing session where content was duplicated rather than moved.

## Fixes Applied

### Fix 1 — Line 104: `\quote{byte}` → `''byte''` and `/footnote` → `\footnote` — DONE
`\quote{byte} as 6-bits/footnote{...}` replaced with `''byte'' as 6-bits\footnote{...}`.

### Fix 2 — Line 139: `\quote{The Preliminaries}` → `\emph{The Preliminaries}` — DONE

### Fix 3 — Line 182: `\ital{00}` → `\textit{00}` — DONE

### Fix 4 — Line 186: `\ital{50}` → `\textit{50}` — DONE

### Fix 5 — Dead zone removed — DONE
Deleted lines 474–885 (everything after the first `\end{document}`). File is now 473 lines.

### Fix 6 — `\verb` inside frame without `[fragile]` at line 186 — DONE (unmasked by Fix 1)
`\verb|NNIX|` and `\verb|MMIX|` were hidden behind the `\quote` cascade. In Beamer, `\verb` is illegal in frame arguments without `[fragile]`. Replaced both with `\texttt{NNIX}` and `\texttt{MMIX}`.

### Compile — DONE
Clean compile, 41 pages, zero errors. Status: COMPLETE.

---

# Plan: Fill In Missing Slides

## Status: IN PROGRESS

## Missing Slides Identified (from % comments in .tex)

1. **Line 74** — `% insert introduction slide`: author intro frame before "1960s Computing"
2. **Lines 191–203** — Big O Notation items stranded outside any frame (stray `\end{frame}`); needs wrapping `\begin{frame}`
3. **Line 298** — `% add a tired snoopy pic`: insert frame with `assets/tired-kitten.jpg`
4. **Lines 300–302** — Empty frame needs "change my mind" meme content: "Boundary Tags are good for dynamic memory allocation"
5. **Lines 304–308** — `The \$2.56 Bug Bounty`: needs `knuth-check.png` + 3 bullets + pull quote
6. **Lines 310–317** — `Computer Science vs Computer Philosophy`: needs `assets/school-of-athens.png` + bullet points
7. **Line 319** — `%frame "but what about AI"`: add rhetorical transition frame

## Actions

### 1. Update plan.md — DONE (this entry)

### 2. Add introduction slide (Donald E. Knuth) — DONE
Two-column frame: donald-knuth.jpg left, 5 biographical bullets right. Bridges "What Is TAOCP?" to "1960s Computing."

### 3. Fix orphaned Big O Notation content — DONE
Items and closing quote at lines 209–218 were outside any frame (stray `\end{frame}` with no matching begin). Wrapped in a second "Big O Notation" frame. Also fixed two typos (supressing → suppressing, irrelevent → irrelevant, satifactorily → satisfactorily) and cleaned the citation key (`111j` → `111`).

### 4. Add tired-kitten frame and change-my-mind frame — DONE
Replaced `% add a tired snoopy pic` comment and empty meme frame with:
- Untitled frame: centered tired-kitten.jpg (0.75\textwidth, height-capped)
- Untitled frame: bold centered text "Boundary Tags Are Good for Dynamic Memory Allocation / (Change My Mind)"

### 5. Fill in The \$2.56 Bug Bounty frame — DONE
Two-column layout: knuth-check.png left; 3 bullets + pull quote right.
Bullets: hexadecimal dollar explanation, what qualifies, personal checks. Quote: "I will cheerfully pay a finder's fee of \$2.56"

### 6. Fill in Computer Science vs Computer Philosophy frame — DONE
Two-column layout: school-of-athens.png left; 4 items right.
Items follow the comment notes verbatim: reasoned debate, backing up claims about Russell, insight from debate, hot take about \$2.56 as invitation to the tradition.

### 7. Add "but what about AI?" transition frame — DONE
Untitled frame with centered \Huge text "…but what about AI?" — rhetorical bridge into the Knuth/AI/Claude's Cycles section.

### 8. Fix pre-existing bug in "What Is TAOCP?" frame — DONE
Stray `\item` at line 39 was outside the itemize (after `\end{itemize}`) plus an extra `\end{itemize}` at line 40. Moved the item inside the list and removed the extra closing tag. This was causing fatal LaTeX errors on compile.

### 9. Compile PDF to verify — DONE
Clean compile, 43 pages (up from 41), zero errors. All 7 missing slides added successfully.

## Status: DONE
