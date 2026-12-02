# Chapter 6 review: AI for Science, Mathematics and Engineering

Reviewer: Fable 5.2, tenth review. Checked 2 December 2026 against live sources.

## Verdict

Ready to print after one fix (M1), which is a legal-risk item, not a factual error in the underlying events. The chapter's facts held up very well: every quotation I could reach in the Navier–Stokes case study matched its source (OpenAI's statement, Buckmaster's statement, Clay, EMS, King's College London, the Fields medallists' letter, Quanta, Scientific American), and the 20–25 November Riemann-hypothesis material matches the Lean FRO/Mathlib statement, Tao's blog, Rubinstein's verification page and The Next Web.

Company balance is good in both directions. The chapter says at the start that Google DeepMind dominates the showcase results. OpenAI's contested claims get long treatment, but its denials are quoted in full and Buckmaster's more inflammatory allegations are (prudently) left out. Anthropic is not spared: Claude Opus 4.6's 47% on USAMO 2026 and its self-overrating as a judge are reported, and the Alpöge release is given with Conrad's criticism and the IPO timing. Three places where the text is slightly kinder to Anthropic, or slightly harder on OpenAI, than the sources are listed as S1–S3.

## MUST change before printing

### M1. The "cynical view" is spelled out in the book's words, not the source's
- Where: textbook/chapters/ch06.md:231
- Text now: "The release came one day after Anthropic's record stock-market debut, as its shares were falling; Alpöge rejected what he called the "obvious cynical view" of the timing, namely that the announcement was meant to help the share price [@constantin2026riemann]."
- Problem: LEGALLY SENSITIVE / UNSUPPORTED — neither Alpöge nor the cited article says what the cynical view is. The clause "namely that the announcement was meant to help the share price" is the book's own gloss. It puts into print, about a named person and a listed company, a specific allegation (a scientific announcement timed to support a share price) that the source does not make. The book reports the denial, but it is also the only place the allegation is formulated. The facts on either side of it are confirmed (IPO on Thursday 19 November 2026, release on Friday 20 November, shares fell that Friday).
- Evidence: https://thenextweb.com/news/anthropic-alpoge-claude-riemann-hypothesis-proof-lean (21 Nov 2026): the claim came "one day after Anthropic's record stock market debut"; "There is an obvious cynical view, to do with the timing, but it is false," he wrote. The article "never spells out the view".
- Change to: "The release came one day after Anthropic's record stock-market debut, on a day when its shares fell. Alpöge wrote: "There is an obvious cynical view, to do with the timing, but it is false" [@constantin2026riemann]."

## SHOULD change

### S1. The compact rewrite came from Anthropic staff
- Where: textbook/chapters/ch06.md:231
- Text now: "…found that the Lean proofs of both parts compile and are accepted by several independent checkers, and a compact 76,000-line rewrite appeared on 25 November [@rubinstein2026alpoge]."
- Problem: UNCLEAR / balance — placed inside a sentence about independent checks, the rewrite reads as independent work. Rubinstein's page attributes it to Luke Sernau and colleagues at Anthropic. Also, for the original 17-million-line library Rubinstein reports Lean's kernel plus one independent kernel (nanoda); the "several independent checkers" result is for the compact version (six kernels).
- Evidence: https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/: shorter proof released 25 November by Luke Sernau and colleagues at Anthropic; compact edition "about 76,000 lines"; original: Lean kernel replay and nanoda; compact: "Six kernels accepted it".
- Change to: "…found that the Lean proofs of both parts compile and pass independent kernels. On 25 November Anthropic staff released a compact 76,000-line rewrite, which Rubinstein and Sutherland also checked, with six kernels accepting it [@rubinstein2026alpoge]."

### S2. OpenAI's "cannot rule out" drops its qualifier
- Where: textbook/chapters/ch06.md:227
- Text now: "Its first statement conceded that it "cannot rule out" that de-identified data from the pair's use of its products had improved its models generally."
- Problem: UNCLEAR (named company) — contemporaneous reports of the first statement give it as "while unlikely, it cannot rule out". Leaving out "unlikely" makes the concession sound larger than it was. The first statement is no longer on OpenAI's page (replaced by the 10 September update), so the secondary sources are the only record.
- Evidence: VentureBeat, 8 Sept 2026, https://venturebeat.com/technology/openai-solves-longstanding-math-problem-with-10-000-agent-swarm-but-cant-rule-out-benefitting-from-a-researchers-private-codex-data — OpenAI said that "while unlikely, it cannot rule out" that de-identified data derived from their usage helped improve its models; OfficeChai (8 Sept 2026) gives the same paraphrase with "cannot rule out".
- Change to: "Its first statement said that, while unlikely, it "cannot rule out" that de-identified data from the pair's use of its products had improved its models generally."

### S3. "AI models from several companies" were from two, one of them OpenAI
- Where: textbook/chapters/ch06.md:225
- Text now: "working in a personal capacity with AI models from several companies"
- Problem: UNCLEAR — Buckmaster's statement names two: Anthropic's Claude and OpenAI's Codex (GPT-5.6 Sol and Astra). Saying so is more exact and explains why the question of OpenAI seeing their Codex sessions arises at all in the next paragraph.
- Evidence: https://cims.nyu.edu/~tristanb/statement.pdf: "We used several LLMs throughout: Anthropic's Claude, OpenAI's Codex, especially with GPT-5.6 Sol and, more recently, Astra."
- Change to: "working in a personal capacity with AI models from Anthropic and OpenAI"

### S4. The Riemann-hypothesis claim is buried in the Navier–Stokes box
- Where: textbook/chapters/ch06.md:231
- Problem: UNCLEAR — the paragraph headed "*What would settle it.*" runs to about 400 words. Halfway through it leaves Navier–Stokes and reports a claimed proof of the Riemann hypothesis, its certification, the IPO timing and three expert reactions. A reader looking for the most important mathematical claim in the chapter will not find it under that heading, and "By late November no complete human-readable proof…" is ambiguous about which result it means.
- Change to: end the "What would settle it" paragraph after "…and no independent expert had confirmed it [@hall2026ai; @thenextweb2026navierstokes]." Start a new paragraph labelled "*A larger claim the same day.*" with "The same day Alpöge released…", and change "That is machine certification, not mathematical acceptance. By late November no complete human-readable proof or peer review existed" to "…By late November no complete human-readable proof of the Riemann hypothesis claim, and no peer review, existed".

### S5. Lamzouri "published" a proof
- Where: textbook/chapters/ch06.md:214
- Text now: "in September the number theorist Youness Lamzouri published a new and, in his words, conceptually simpler proof of the same bound"
- Problem: UNCLEAR — it is an arXiv preprint (v1 2 Sept 2026, v2 8 Sept), and the chapter elsewhere distinguishes preprints from publications carefully.
- Evidence: https://arxiv.org/abs/2609.02882.
- Change to: "in September the number theorist Youness Lamzouri posted a preprint with a new and, in his words, conceptually simpler proof of the same bound"

### S6. Single quotation marks around "digested"
- Where: textbook/chapters/ch06.md:231
- Text now: "in order of how far they had been 'digested'"
- Problem: style — the book uses double quotation marks for quotations everywhere else; this one is not nested.
- Evidence: https://terrytao.wordpress.com/2026/11/20/…: "in decreasing order of how "digested" the results currently are".
- Change to: "in order of how far they had been "digested""

## Could not verify

- Szymanski et al. author correction (January 2026): existence, date (19 January 2026; Nature 650, 5 February 2026) and subject confirmed, but I could not read the text for "not necessarily new to science" or the 36 confirmed / 4 inconclusive / 1 removed counts.
- NHC 2025 verification report: PDF returned 403. Secondary coverage quotes it as saying the Google DeepMind model "slightly outperformed" official track forecasts from 12 to 72 hours and had intensity skill comparable to the official forecast, which matches the chapter.
- Petrov et al. v6 (25 November 2026 confirmed as the version date): the per-model scores (19–30%) and the list of four models are not in the abstract.
- Scientific American, 13 October 2026: date and substance confirmed; the exact words "may have been overblown" were reported by the fetch as being in the subtitle but I did not see them directly.
- Co-Scientist in *Nature* (May 2026), WeatherNext Cyclones in *Nature* (August 2026), Georgiev et al. in *PNAS* (2026), Hao et al. figures, Sawin's exponent 1.014, the exact wording of the Erdős #728 preprint: not reached; nothing found against them.
- Whether any other chapter mentions Anthropic's 19 November 2026 stock-market listing: a grep finds it only here. Worth a check by whoever compiles the cross-chapter list, since Chapters 7, 8 and 14 discuss the companies' finances and scale.

## Checked and confirmed

- Navier–Stokes case: OpenAI page (all five quotations; effort began 1 September; 10 September update), Buckmaster statement (15 August, Córdoba and Martínez-Zoroa, "not accusing anyone of anything", OpenAI's account of when the first prompt was sent), Bubeck quotation, Quanta (about 10,000 agents, 88 hours, 17 hours), Clay statement of 11 September ("apparently been settled", "deliberately unhurried"), EMS statement, King's College London (three authors; "have not shown that OpenAI's original proof is wrong"), Fields medallists' letter (three quotations; 25 initial signatories including Tao, Scholze and Viazovska; 28 on mathandai.org now).
- 20–25 November: unforced Navier–Stokes preprint and Buckmaster's "unpolished and heavily LLM-assisted"; missing certificate; 17 million lines and four-page note; Lean FRO and Mathlib Initiative statement of 21 November (RH only; two comparison tools; several checkers); Tao's ordering of the three results; Maynard and Conrad quotations as reported from *The New York Times*; Anthropic's IPO on 19 November.
- Anthropic zeta-zeros post (10 August 2026; 41.6% to 67.2%; Alpöge and Furman; Conrey and Goldston "on short notice"; no route to RH expected); Lamzouri preprint and its two additional estimates.
- OpenAI quasi-Riemann preprints as reported by Quanta (19 October 2026): both strips, Lean status, "largely agree", Sarnak.
- Unit-distance result: Litt and Gowers quotations, the 10^2,000,000 remark and its hedged attribution; DeepMind's 9 of 353 Erdős problems (arXiv:2605.22763, 21 May 2026).
- USAMO 2026 (95.2 / 74.4 / 47.0 / 44.6; three-model jury checked by hand; self-overrating; Google grant); AFP on IMO 2026.
- Weather: NOAA release of 17 December 2025 (99.7%, 9%, 18–24 hours, "comparable", intensity degradation, hybrid ensemble); AIGFS v1.1 notice of 27 July 2026; AIFS v2 live 12 May 2026 with its quotation.
- Materials: Juelsholt in *Materials Horizons* 2026 (phase first described in 1971, in the training data); Terwilliger et al. (102 structures, 0.6 Å, 10% over 2 Å, about twice the crystal-to-crystal difference, "exceptionally useful hypotheses").
- Mathlib: 298,131 theorems on 2 December 2026, so "more than 290,000" holds.
- Kosmos: 79.4%, 42,000 lines, 12 hours; "four to six months" matches the developers' 4.1 and the seven collaborators' 6.14.
- AI Scientist in *Nature* (25 March 2026).
- From my own knowledge, not re-fetched: AlphaFold 2 and 3 figures and quotations, CASP14, GraphCast and GenCast figures (5 + 6 × 37 = 227 checks), GNoME, A-Lab, MatterGen, AlphaGeometry, IMO 2024 and 2025 accounts, FunSearch, AlphaEvolve, AlphaDev, the chip-design dispute, Si et al., Beel et al., Kapoor and Narayanan, Hao et al., Messeri and Crockett, Zittrain. I found no discrepancies.
- Cross-chapter: Chapter 14's reference to the Navier–Stokes claim agrees with Section 6.6.

## Tally

Claims checked: about 110. Confirmed: 96. Wrong: 0. Unsupported and legally sensitive: 1 (M1). Imprecise or unclear: 5 (S1–S5). Outdated: 0. Could not verify: about 8, none contradicted.
