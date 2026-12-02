# Review 10 — Preface (ch00-preface.md)

## Verdict
Ready to print. The preface is clear and the AI-authorship disclosure is honest: it says who wrote the sentences, who checked them, that no independent human expert reviewed the book, and that checks reduce but do not remove error. Nothing overclaims human review. Every structural promise I tested against the built PDF and chapters holds (source lines at page foot, four box types, glossary, further reading, ten proposals in Chapter 14, more than 1,200 references). No MUST items; one small SHOULD.

Balance: the preface names Anthropic as both tool-maker and subject and invites the reader to judge. The only company used as a sample attribution phrase is OpenAI ("OpenAI reports", line 36); this is an example, not a slight, and needs no change.

## MUST change before printing
None.

## SHOULD change

### S1. "the companies that made them" implies unnamed model makers
- Where: textbook/chapters/ch00-preface.md:56
- Text now: "The models that wrote this book are among those it describes, and the companies that made them, Anthropic among them, are among its subjects;"
- Problem: UNCLEAR — line 52 names only Anthropic models ("chiefly Claude Opus 5.5 and Claude Fable 5.2, made by Anthropic"). The plural "companies ... Anthropic among them" tells the reader that other companies' models also wrote text, without saying which. The accepted wording "chiefly" already covers minor use of other models; this second sentence is where the conflict of interest is declared, so it should point at the company the reader has just been told about.
- Evidence: internal (lines 52 and 56).
- Change to: "The models that wrote this book are among those it describes, and Anthropic, which made the models that did most of the writing, is among its subjects;"

## Could not verify
- "In one of them about 2,600 statements were checked against their sources" (line 52): rests on the project logs, which reviewers are told not to read.
- "Several such review rounds were run" / "every review round found quotations that did not match their sources": same reason. (This round found none misquoted in the preface, Chapter 1 or Chapter 2.)

## Checked and confirmed
- "more than 1,200 references": 1,350 unique keys across bib/ch01–ch14.bib.
- Source line at the foot of each page, with locators in brackets (e.g. PDF p. 25: "116 · 196 (p. 673; pp. 698–699, 701–702; p. 702) · 534 · 832 · 1323").
- "every paragraph that states a fact cites its sources": in Chapters 1–2 the only uncited paragraphs are the author's worked examples and the closing paragraphs of two Debate boxes, which the preface covers ("Worked examples ... that name no source are the author's own").
- Four kinds of box exist in the chapters (concept 14, case 18, debate 17, deeper 20).
- Part/chapter descriptions match Chapters 1 and 2 as written; Chapter 14 contains exactly ten numbered proposals (14.1–14.10) labelled as the author's own.
- Glossary present in the PDF; each of Chapters 1–2 ends with annotated further reading.
- Model names and maker: Claude Opus 5.5 (Anthropic, 22 Sep 2026) and Claude Fable 5.2 (Anthropic, 9 Nov 2026) exist and the dates fit "between October and late November 2026".
- Evidence-label rules are followed in Chapters 1–2 (preprints labelled at first mention; company reports attributed), with one lapse noted in r-ch01.md S2 (a news source used where the primary announcement exists).

## Tally
Claims checked: 14 / confirmed: 11 / wrong: 0 / outdated: 0 / unclear: 1 / could not verify: 2
