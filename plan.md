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
