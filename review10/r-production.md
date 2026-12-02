# Review 10 — Whole-book and production checks

Checked: `textbook/delivery/understanding-ai_6x9_interior.pdf` (built 28 Nov 2026 23:52 UTC, 586 pp, sources hash `27f95f94…`), `understanding-ai_cover_6x9_KDP.pdf` (28 Nov 2026), `textbook/chapters/ch00-preface.md`, `front_matter()` in `textbook/print/build.py`, `print/index.md`, `print/cover.py`, and cross-chapter facts in `ch01.md`–`ch14.md`.

## Verdict
Ready after the fixes. The 28 November interior is clean as a print file: nothing overflows, the gutter is sufficient on every page, all 46 figures and 62 tables render, every index locator is right, and the cover geometry and barcode are correct for 586 pages. Two things block printing. The delivered PDF no longer matches the sources (review-10 fixes were committed on 2 December while this check ran), and the copyright page states a checking window that the bibliography contradicts. Everything else is SHOULD.

All page-level findings below describe the 28 November build. They must be re-run after the rebuild, because pagination can move.

## MUST change before printing

### M1. The delivered interior PDF is stale
- Where: `textbook/delivery/understanding-ai_6x9_interior.pdf`, `textbook/delivery/BUILD-INFO.txt`
- Text now: `sources_sha256: 27f95f9465349373758cbabc961fe5aa08b64d5f07640769694451444821e49f` / `pages: 586`
- Problem: VERIFIED WRONG — `python3 textbook/print/check_build.py` printed "delivery PDF matches the sources" at the start of this check and, after the "Tenth review fixes" commits of 2 Dec 2026 (13:42–13:44 UTC), prints "delivery PDF is stale: rebuild with python3 textbook/print/figures.py && python3 textbook/print/build.py". `git diff f1b6237 HEAD --stat` shows changes to the preface, chapters 1–3, 5–11, 13–14, five bib files and `figures/specs/fig-14-01.md`; `ch07.md` and `ch08.md` also had uncommitted changes. The PDF in `delivery/` is therefore not the text that would be printed.
- Evidence: the two `check_build.py` runs; `git log` (f1b6237 "Rebuild: interior without link annotations (586 pp)", 28 Nov, is the last build commit).
- Change to: after all review-10 fixes are in, run in this order: `figures.py` → `build.py` → `make_index.py` → `build.py` again (the index is generated from the laid-out pages) → `check_build.py`. Then confirm the page count. If it is no longer 586, rebuild the cover with `cover.py --platform kdp --pages N` (spine = N × 0.002252 in) and keep N even. Re-run the margin, blank-page and index checks listed under "Checked and confirmed".

### M2. Copyright page gives a checking window that the bibliography contradicts
- Where: `textbook/print/build.py:163` (PDF p. 4); also `textbook/chapters/ch00-preface.md:48`
- Text now: "Web sources were checked between 20 October and 26 November 2026." / preface: "The evidence in this book was gathered and checked between October and late November 2026."
- Problem: VERIFIED WRONG — the bib files record 50 entries with `urldate = {2026-11-27}` (all 14 chapters except ch04; these are in the 28 November build) and, after the 2 December fixes, 7 with `urldate = {2026-12-02}` (`anthropic2026fable52`, `kulal2019spoc`, `councilofeurope2024framework`, `whitehouse2026accord` ×2, `aljazeera2026how` ×2). No entry is dated before 20 October. The start date is right; the end date is not.
- Evidence: `grep urldate textbook/bib/ch*.bib` — months: 2026-10: 955, 2026-11: 262, 2026-12: 7.
- Change to (build.py:163): "Evidence in this book is current to late November 2026. Web sources were checked between 20 October and 2 December 2026." Change to (preface:48): "The evidence in this book was gathered between October and late November 2026 and checked until early December 2026." Use the date of the last source access actually made before the final build.

## SHOULD change

### S1. No way to reach "the publisher" except by post
- Where: `textbook/chapters/ch00-preface.md:56`; imprint line in `build.py:149` (PDF p. 4)
- Text now: "Corrections are welcome and can be sent through the publisher" / "Publisher: Jan Göbel, Adlzreiterstraße 9, 80337 München, Germany"
- Problem: UNCLEAR — the preface invites corrections but the book gives only a street address. The EU General Product Safety Regulation (2023/988, Art. 9(6)) also asks for a postal and an electronic address on the product; I did not verify how KDP applies it to print-on-demand books.
- Evidence: internal (PDF p. 4 and p. 11).
- Change to: add an e-mail address or web address to the imprint line, for example "Publisher: Jan Göbel, Adlzreiterstraße 9, 80337 München, Germany · <e-mail address>".

### S2. "more than 1,200 references" understates the list by about 150
- Where: `textbook/chapters/ch00-preface.md:5`
- Text now: "the numbered list of more than 1,200 references at the end of the book"
- Problem: UNCLEAR (true but imprecise) — the printed list runs to 1,347 (PDF p. 577; 1,347 `csl-entry` items in `book.html`).
- Change to: "the numbered list of more than 1,300 references at the end of the book" (re-count after the rebuild).

### S3. Large blank gaps before boxes and tables (not full-page figures)
- Where: PDF pages below; blank space at the page foot, in inches
- Problem: the accepted exception covers gaps before full-page figures. These gaps come before a box or table that is kept whole (`.box.keep`, `table.keep`) and are 2.5–3.0 in deep:
  - p. 115: 3.0 in before the Case study box "Sizing Llama 3 with a scaling law" (p. 116), which fills only a third of its page
  - p. 393: 3.0 in before Table 13.2; p. 287: 3.0 in before Table 9.3; p. 56: 2.8 in before Table 2.4; p. 174: 2.7 in before Table 6.1
  - pp. 31, 221, 311: 2.5 in before Tables 1.3, 7.5, 10.3; p. 172: 2.5 in before Concept box "Forecast skill"; p. 364: 2.5 in before the Debate box on scheming
  - Gaps before figures that are not full-page: p. 151 (3.5 in, Figure 5.3 is about 40% of p. 152), p. 243 (3.3 in, Figure 8.2), p. 203 (3.3 in, Figure 7.1), p. 427 (2.9 in, Figure 14.2), p. 419 (2.7 in, Figure 14.1), p. 89 (2.8 in, Figure 3.3)
- Change to: let the boxes on pp. 116, 173 and 365 break (remove `keep`), or move a following paragraph up, as the layout pass already does for figures. Re-check after the rebuild, since these positions will shift.

### S4. Four tables break with the first page left partly empty
- Where: Table 7.5 (pp. 222–223, 1.7 in blank on p. 222), Table 8.3 (pp. 239–240, 1.8 in), Table 9.2 (pp. 275–276, 2.9 in blank on p. 275; only three rows on p. 276), Table 14.4 (pp. 431–432, 2.0 in)
- Problem: caused by `tbody tr:nth-last-child(2) { break-before: avoid }` plus tall rows. Headers repeat correctly and no row is cut, so nothing is lost; it looks unfinished, most of all on p. 275.
- Change to: for these four tables allow the break before the second-last row, or start Table 9.2 on a new page.

### S5. Names broken at line ends
- Where: PDF p. 219 "Deep‐Seek-V3", p. 241 "JavaS‐cript", p. 179 "Mat‐terGen", p. 141 "Tool‐former", p. 139 "Mine‐craft", p. 417 "Frontier‐Math", p. 330 "North‐pointe", p. 438 "Aviz‐ienis"
- Problem: `NO_HYPHEN` in `build.py:38` is meant to stop this. "DeepSeek-V3" escapes it because the pattern ends with `(?![\w-])`, which rejects a name followed by a hyphen. The other names are not in the list.
- Change to: change the lookahead to `(?!\w)` and add "JavaScript", "MatterGen", "Toolformer", "Minecraft", "FrontierMath", "Northpointe", "Avizienis", "Hackenburg", "Goodfellow" to `NO_HYPHEN`.

### S6. Index lists only five people
- Where: `textbook/print/index_entities.txt` → PDF pp. 579–585
- Problem: UNCLEAR — the people indexed are Acemoglu, Bengio, Hinton, Kaplan and Narayanan. Absent, with the number of main-text pages that name them: Turing (8), Brynjolfsson (8), LeCun (5), Amodei (4), Minsky (4), Biden (4), Musk (3), Trump (3), Sutskever (3), Sutton (3), Autor (3), Altman (2), Hassabis (2), Tetlock (2).
- Change to: add these names to `index_entities.txt` before the final `make_index.py` run.

### S7. CAISI/CAISSI renaming dated differently in two chapters
- Where: `textbook/chapters/ch12.md:295` and `textbook/chapters/ch14.md:169`
- Text now: ch12: "After an executive order of September 2026 on terminology, NIST's web page styles the centre CAISSI" / ch14: "(CAISSI; until October 2026 the Center for AI Standards and Innovation, CAISI)"
- Problem: INCONSISTENT — a reader meets September in one chapter and October in the other with no link between them. I did not check the dates against NIST.
- Change to (ch14): "(CAISSI; renamed after an executive order of September 2026 from the Center for AI Standards and Innovation, CAISI)", or state both dates in ch12 if the web page changed in October.

### S8. Very small lettering in three figures
- Where: Figure 1.3 (p. 36), Figure 13.2 (p. 401), Figure 7.2 (p. 207)
- Problem: figure labels are set at 5.6–6.2 pt in `figs_ch*.py`; Figure 1.3 is then scaled to 0.83 and Figure 13.2 to 0.91 by `max-height: 120mm`, giving about 5 pt. KDP recommends 7 pt as the smallest text. All labels are legible on screen at 130 dpi and none collide; in Figure 7.2 the bold label "AI Diffusion Framework" touches the connector line of the 17 Oct 2023 marker.
- Change to: raise the smallest label size to 6.5 pt in these three figures, or allow Figures 1.3 and 13.2 the full text height.

### S9. Contents: Chapter 14 leader dots on a line of their own
- Where: PDF p. 5
- Text now: "Chapter 14: Forecasting the Next Ten Years: Methods, Scenarios and Open Problems" then a second line of dots and "415"
- Change to: shorten the TOC entry only (for example "Chapter 14: Forecasting the Next Ten Years") or let the title wrap after "Methods,".

### S10. `delivery/README.md` is out of date (not printed)
- Where: `textbook/delivery/README.md`
- Problem: it says the copyright page and back cover carry the AI disclosure (they do not, by decision), that the ISBN comes from BoD, and gives 431 glossary terms, 462 index entries and 1,244 sources (the build has 457 index entries plus 3 cross-references and 1,347 sources). Fix it if the file is given to anyone.

## Could not verify
- The preface's process claims ("about 2,600 statements were checked", "Several such review rounds were run", "every review round found quotations that did not match"): they rest on logs this review was told not to read. The sentence "The errors and out-of-date statements these rounds found were corrected before printing, except where a finding was judged on re-checking to be mistaken or a matter of style" also covers this round, so it is true only once the review-10 MUST items are applied or consciously rejected.
- Whether KDP accepts the supplied barcode without replacing it, and how KDP handles GPSR contact details: not checked against KDP's current help pages.
- Text inside figures is drawn as outlines, so collisions inside figures were checked by eye on all 46 figure pages, not by program.
- The printed proof: trim tolerance, ink density of the hatched bars and grey bands.

## Checked and confirmed
- **Disclosure (preface, "How the book was made").** Clear and sufficient. It states that most of the book was AI-generated, names the models and maker, says the same models checked it, says the author "did not write most of the sentences", and says "no independent human expert has reviewed the book". The limits are stated (unreadable sources recorded as unverified; checks "do not remove" the risk). I found no statement that overclaims human review. The copyright line "(selection, arrangement, editing and human-authored contributions)" is consistent with it.
- **Front matter.** p. 1 half-title, p. 2 blank, p. 3 title page (title, subtitle, author, logo), p. 4 copyright page on the verso, p. 5 contents, p. 6 blank, p. 7 preface. Title, subtitle and author agree across title page, cover front, spine and PDF metadata. ISBN 9798146717722 has a valid check digit and matches the cover.
- **Contents.** All 18 page numbers (preface, 14 chapters, glossary 445, references 475, index 579) match the pages.
- **Page numbers.** The printed folio equals the physical page on all 558 numbered pages; unnumbered pages are 1, 3, 4, 5 and the five part titles (13, 133, 229, 319, 413); 19 blank pages, all versos or the final page.
- **Trim and margins.** 432 × 648 pt (6 × 9 in), no bleed. Measured over every object on every page: smallest inner margin 56.56 pt = 0.786 in (requirement 0.75 in); smallest outer margin 45.2 pt = 0.63 in; running head 0.31 in from the top edge, folio 0.31 in from the bottom edge (KDP minimum 0.25 in). No object crosses the text block horizontally on any page.
- **Text collisions.** No overlapping words on any page (one false positive, a subscript on p. 83).
- **Fonts and images.** All fonts embedded and subset; no raster images (all figures vector); no colour on any page.
- **Figures and tables.** 46 figure captions and 62 table captions in the PDF, equal to the counts in the chapter sources; all 46 figure pages inspected, none broken or clipped. No table row or figure is cut across a page.
- **Cross-references.** Every "Section", "Figure" and "Table" number mentioned in the text exists (113 numbered sections, 0 unresolved). 26 cross-chapter section references sampled: all point to a section on the stated topic.
- **Source lines.** Sampled on pp. 15, 116, 244, 277, 431: the numbers match the references cited on the page (for example p. 15: 132, 175, 408 (art. 113), 534, 776, 946, 1248 are the seven keys cited in ch01.md lines 3–7).
- **Index.** The printed index equals `index.md` (457 entries, 3 "see" references, 1,792 locators, highest page 443). Every locator was tested against the page text with line-end U+2010 hyphens rejoined: 1,771 match directly; the other 21 were read by hand and are correct through the entry's alias (for example "Alibaba" p. 120 = "Qwen", "International Mathematical Olympiad" pp. 181–182 = "IMO", "European Commission" pp. 391–393, 403 = "the Commission", in each case the EU body). Random sample of 30 (seed 10), all correct: Model Context Protocol 145, AI companion 311, high-level machine intelligence 420, ironies of automation 440, multi-agent system 156, Adam 62, correlated failure 338, initialisation 67, synthetic media 288, JSON-RPC 143, taxonomy (of risks) 340, early fusion 88, prediction market 422, synthetic data 439, code of practice 392, AI control 371, lethal trifecta 157, Japan 205, fair use 404, area under the curve (AUC) 263, deskilling 254, saturation 130, function calling 142, AI tutor 295, heuristic 183, uncertainty fan 428, chain rule 50, N-version programming 438, frontier safety framework 374, GPT-3 113.
- **Cover.** Sheet 977.017 × 666 pt = 13.5697 × 9.25 in = 0.125 + 6 + 1.3197 + 6 + 0.125 by 0.125 + 9 + 0.125. Spine 33.52 mm = 1.3197 in = 586 × 0.002252 in. Fonts embedded, artwork vector. Back-cover text, spine text and front text sit inside the safe zones.
- **Barcode area.** White box 2.00 × 1.20 in, 0.25 in from the spine fold and 0.25 in from the bottom trim. The EAN-13 bars decode to 9798146717722. Module width 0.42 mm (128% magnification); quiet zones 18 modules left and 7.1 right (7 is the minimum on the right, so there is no spare); bars pure black on white.
- **Cross-chapter facts (same in every place they appear).** ChatGPT 1.2 billion weekly users, 29 Sep 2026 (ch1, ch3, Figure 1.3) and 800 million "at the time" (ch10); GPT-6 Astra released Sep 2026, rated Critical, 9.4 × 10^26 FLOP, and the ratios 3,000× GPT-3 and 2.5× GPT-4.5 (ch1, ch3, ch4, ch12); Opus 5.5 (Sep), Fable 5.2 (9 Nov), GPT-6.2 (17 Nov) (ch1, ch3, ch4); METR horizons: 12 hours for Opus 4.6 with 5–61 hour interval, "at least 16 hours" and 17 for Mythos Preview, doubling 129 days (104–158) and 188 days (ch4, ch5, ch14); IEA 485 TWh in 2025, 945/"about 950" in 2030, 833–1,008 across cases (ch7, ch14, Figures 7.3–7.4); AI capacity 3.3× a year, 17.1 million H100-equivalents, chip sales 2.5× (ch4, ch7, ch14); AI Act dates 2 Aug 2026 → 2 Dec 2027 and 2 Aug 2028, omnibus in force 27 Jul 2026 (ch8, ch9, ch10, ch13, ch14, Figure 13.2); DeepSeek-V3 671/37 billion and V4-Pro 1.6 trillion/49 billion (ch2, ch3, ch4, ch7); diffusion rule rescinded 19 Nov 2026, H200 case-by-case Jan 2026 (ch7, ch14); Commerce licence for Fable 5/Mythos 5 on 12, 26 and 30 June 2026 (ch7, ch13); OpenAI pause announced 18 Aug 2026, GPT-6.1 withheld 28 Sep (ch12, ch14); Hugging Face incident disclosed 16 and 21 July (ch11, ch12); Mythos 5 package run on 15 real systems (ch11, ch12); 2,778 survey respondents and HLMI 2047 (ch11, ch14); Acemoglu TFP 0.66% (ch8, ch14); *Bartz* $1.5 billion approved 20 Jul 2026 and *Getty* 4 Nov 2025 (ch13, ch14). One inconsistency found (S7).

## Tally
Checks made: 63 / confirmed: 51 / wrong: 2 (M1, M2) / inconsistent or unclear: 6 (S1, S2, S5, S6, S7, S9) / layout findings: 3 (S3, S4, S8) / could not verify: 4. (S10 concerns an unprinted file.)
