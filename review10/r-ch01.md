# Review 10 — Chapter 1: What We Mean by "AI"

## Verdict
Ready to print after one small fix (M1). The chapter reads well, its arithmetic is right, and every quotation I could open matches its source word for word. The 2026 material (model releases, DevDay figure, ClockBench, adoption surveys) is correct and still current on 2 December 2026. Cross-references to Sections 2.6, 3.5, 3.7, 3.8, 4.7 and 7.6 point to the right sections, and facts shared with Chapters 2, 3, 4, 5 and 8 agree.

Balance between companies: fair in both directions. OpenAI's user figure is labelled a company figure; its GPT-4 bar-exam claim is paired with the independent re-analysis; Anthropic's claim about MCP adoption is attributed ("according to Anthropic"); Meta's and DeepSeek's benchmark claims are reported as theirs. The ClockBench sentence does not name the current leader (an Anthropic model) and notes that the newest OpenAI models are not yet listed, which is fair to OpenAI. The one asymmetry is in sourcing, not tone (S2).

## MUST change before printing

### M1. Microsoft's diffusion figure is described as counting users of Microsoft's tools
- Where: textbook/chapters/ch01.md:236
- Text now: "Microsoft's own usage telemetry, which counts users of its tools rather than survey answers, put the share of Americans aged 15 to 64 using AI at 31.3% in the first quarter of 2026, which ranked the United States only 21st"
- Problem: VERIFIED WRONG (misleading) — the source defines the measure as the share of people who used any generative AI product, estimated from Microsoft telemetry and then adjusted. It is not a count of users of Microsoft's own tools. As written, a reader will take 31.3% to be the share of Americans using Microsoft's AI products, and will misread the comparison with the 62% survey figure.
- Evidence: https://blogs.microsoft.com/on-the-issues/2026/05/07/the-state-of-global-ai-diffusion-in-2026/ (7 May 2026): the metric is "the share of people worldwide between ages 15 and 64 who have used a generative AI product during the reported period"; it "is derived from aggregated and anonymized Microsoft telemetry" and adjusted for "differences in OS and device-market share, internet penetration, and country population"; "The United States finally started to move up the national rankings, albeit only from 24th to 21st based on a 31.3% usage rate".
- Change to: "Microsoft's estimate, which is derived from the company's own device telemetry rather than from survey answers and counts use of any generative AI product, put the share of Americans aged 15 to 64 using AI at 31.3% in the first quarter of 2026, which ranked the United States only 21st"

## SHOULD change

### S1. SEC "AI washing" case stated as established fact; it was a settlement without admission
- Where: textbook/chapters/ch01.md:274
- Text now: "In March 2024 the US Securities and Exchange Commission (SEC) fined two investment advisers, Delphia and Global Predictions, a total of $400,000 for telling clients that they used AI in ways that they did not;"
- Problem: LEGALLY SENSITIVE (low risk) — the two named firms settled "without admitting or denying" the SEC's findings. The sentence states the misconduct in the book's own voice. The amounts and names are correct ($225,000 + $175,000).
- Evidence: https://www.sec.gov/newsroom/press-releases/2024-36 (18 March 2024): settled charges; firms consented "without admitting or denying" the findings; Gensler: "Such AI washing hurts investors."
- Change to: "In March 2024 two investment advisers, Delphia and Global Predictions, agreed to pay a total of $400,000 to settle charges by the US Securities and Exchange Commission (SEC) that they had told clients they used AI in ways that they did not; neither firm admitted or denied the findings, and the SEC's chair called the practice "AI washing" [@sec2024sec]."

### S2. Claude Fable 5.2 is cited to a trade news site although Anthropic's announcement exists
- Where: textbook/chapters/ch01.md:244 (key `sdtimes2026fable52`; the same key is used in Chapter 3)
- Text now: "In November Anthropic also released Claude Fable 5.2 (9 November) ..." cited to SD Times.
- Problem: INCONSISTENT — the preface says "where a primary document exists, the book cites it instead". Every other release in this sentence (OpenAI, Google, Alibaba, DeepSeek, and Anthropic's own Opus 5.5) is cited to the developer's page. The one model that wrote much of the book is the only one cited second-hand. The fact itself is correct.
- Evidence: https://www.anthropic.com/claude-fable-and-mythos-5-2 — page title "Introducing Claude Fable 5.2 and Claude Mythos 5.2", dated November 9, 2026 (opened 2 December 2026).
- Change to: keep the sentence; replace or supplement the citation with:
  ```
  @misc{anthropic2026fable52,
    author       = {{Anthropic}},
    title        = {Introducing {Claude} {Fable} 5.2 and {Claude} {Mythos} 5.2},
    year         = {2026},
    howpublished = {Company announcement, 9 November 2026 (company source)},
    url          = {https://www.anthropic.com/claude-fable-and-mythos-5-2},
    urldate      = {2026-12-02}
  }
  ```

## Could not verify
- Buchanan & Shortliffe (1984) page locators and quotations (pp. 71, 81, 211, 215–216, 255–256, 260, 672–673, 698–702): book not opened. The worked numbers in Table 1.2 and the 0.999/0.8/0.199 example recompute correctly.
- OECD explanatory memorandum page numbers (pp. 4, 6, 7, 9) and the short quotations from it; the definition text itself is correct.
- Huang, Baker & Reddy (2014) quotations and the Microsoft/IBM Switchboard sentence (CACM returned 403).
- Campbell et al. (2002) pp. 60, 76 (30 processors, 480 chess chips, automated tuning of one group of weights): consistent with my knowledge of the paper, not re-opened.
- Line 135 calls Drew McDermott "one panellist"; my recollection is that he chaired the AAAI-84 panel and that the "deep unease" words are his. Not checked against the AI Magazine text; harmless either way.
- "in March 2026 the best model read analogue clocks correctly only about half the time": the AI Index figure (50.1%) is confirmed; the month is not stated on the pages I could open.
- OSWorld-Verified "about 86%" by August 2026: the official page loads its table by script. Aggregator copies show the top general model at 86.0%; date not confirmed.
- Saniger (Nate) case status after June 2026: a not-guilty plea is confirmed (MLex, 17 December 2025); I found no report of a trial, plea change or dismissal up to 2 December 2026, so "he has pleaded not guilty" stands.
- Whether any new frontier model was released between 27 November and 2 December 2026: search found none.

## Checked and confirmed
- Dartmouth proposal: date, four authors and affiliations, "2 month, 10 man study", $13,500, all five quotations, seven topics.
- Workshop dates 18 June–17 August 1956, "a few dozen", "Early in the summer" Logic Theorist talk (IEEE Spectrum, G. Solomonoff).
- Turing (1950): opening sentence, 10^9 storage, 70%, five minutes. Shannon (1950): 30 moves, 10^3, 10^120, 10^90 years.
- Legg & Hutter, Nilsson/AI100, OpenAI Charter, Morris et al. quotations and dates.
- EU AI Act arts. 3(1), 3(63)–(65), 51, 113, recital 12. Commission guidelines C(2025) 5053 final of 29 July 2025: paras 7, 9, 39, 41, 42, 46, 48, 49–50, 62, 63 all say what the chapter says; every quoted phrase matches.
- OECD 2019 and 2023 definitions; US statute (15 U.S.C. 9401(3)), enacted 1 January 2021; Table 1.1.
- Samuel 1959, LeCun et al. 2015, Bommasani et al. 2021, Wooldridge & Jennings 1995 quotations.
- Mitchell (2021): all six quotations and the Simon/Minsky attributions (arXiv PDF opened).
- Lighthill quotations and dates. Haigh (2024): "never happened", 480 rules, "$40 million a year", 59 staff by 1989, end of 1987, 2,000 person-years, 30 million rules, "proved unsustainable", "less controversial alternative", "flipped to refer primarily to deep learning and generative systems" (full text opened).
- Yu et al. 1979 (65%; 42.5%–62.5%; ten cases; eight evaluators). Brown et al. 1990 (48%, 5%, 73 sentences, "hear"→"bravo"). Banko & Brill; Halevy et al.; Bahl et al. quotations.
- Deep Blue: 1996 4–2, 1997 3.5–2.5, IBM's "brute force" and "simulate human thinking" wording, 32 processors, 200 million positions, "first computer system to defeat a reigning world champion under standard tournament time controls" (IBM page opened).
- Seide et al. (27.4%→18.5%, 33%: recomputed 32.5%); AlexNet 15.3/26.2/16.4, 60 million parameters, two GTX 580s; ILSVRC 28.2%→6.7%; ResNet 3.57%; human 5.1% of 1,500, second annotator 258; He et al. 4.94% quotation.
- AlphaGo 5–0 and 4–1; transformer 28.4 BLEU and quotation; Table 1.4 figures; 175 billion / 117 million ≈ 1,500.
- InstructGPT 1.3 vs 175 billion; ChatGPT 700 million weekly (July 2025); GPT-4 bar exam and Martinez re-analysis (62nd / 48th); LLaMA-13B; DeepSeek-V3.
- Turing Award 2018 and Nobel 2024 wording.
- Bick, Blandin & Deming in Management Science (DOI 10.1287/mnsc.2025.02523); St. Louis Fed blog of 1 September 2026: "the share of adults using AI rose from 45% to 62%" between August 2024 and May 2026.
- o1 system card and DeepSeek-R1 quotations; MCP (November 2024) and its transfer on 9 December 2025 to the Agentic AI Foundation, "a directed fund under the Linux Foundation", "co-founded by Anthropic, Block and OpenAI", adopted by ChatGPT and Gemini; METR "seven months" quotation; OSWorld 72%/12%; OSWorld 2.0 dated 26 June 2026.
- 2026 releases: GPT-6 Astra system card (3 Sep), Claude Opus 5.5 (22 Sep), Gemini 4 Argon (30 Sep, cyber defenders first), DevDay 29 Sep with 1.2 billion weekly users, Gemini 4 Carbon (28 Oct; developers 10 Nov), Claude Fable 5.2 (9 Nov), GPT-6.2 Astra and Sol (17 Nov), Kimi K3 (July; weights 27 July), DeepSeek-V4-Pro official release (13 Aug), Qwen4-Max (16 Nov, closed-weight).
- ClockBench on 2 December 2026: leader 87.8%, Gemini 4 Argon High 83.3%, average human 90.7%, no GPT-6.2 models listed — the sentence is still accurate.
- Sutton, Marcus, Tesler (own website: "What I actually said was: 'Intelligence is whatever machines haven't done yet'"), AI100 quotations.
- FTC September 2024 sweep (five actions, "seized on the hype surrounding AI", DoNotPay, "no AI exemption"); SEC Presto (January 2025); DOJ charges against Nate's founder (April 2025), stated as allegations with the plea noted.
- Microsoft diffusion report: 31.3%, 21st, ages 15–64, Q1 2026 (numbers right; description wrong, see M1).
- Cross-chapter: 1.2 billion (Ch. 3), 62% (Ch. 8), ClockBench figures (Ch. 4), Kimi K3 and DeepSeek-V4-Pro dates (Chs. 2, 3, 7) all agree.

## Tally
Claims checked: 118 / confirmed: 107 / wrong: 1 (M1) / outdated: 0 / imprecise or inconsistent: 2 (S1, S2) / could not verify: 8
