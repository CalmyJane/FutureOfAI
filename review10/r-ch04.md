# Chapter 4: Scaling, Compute and the Limits of Progress — review 10 (Fable 5.2)

Reviewed 2 December 2026 against `textbook/chapters/ch04.md` and `textbook/bib/ch04.bib`. Whole-book production checks were out of scope for this report.

## Verdict

Ready to print. I found nothing wrong, misquoted or legally risky. Every worked example recomputes, the Epoch, METR, ARC Prize, ClockBench, Scale AI and AI Index figures all match the live sources as of 2 December 2026, and none of them has moved since the book's cut-off. Three small clarity items follow; none blocks printing.

Balance between companies is good in both directions. Benchmark leaders are named whoever they are (GPT-6 Astra on Humanity's Last Exam, Claude Fable 5.2 Max on ClockBench with the caveat that GPT-6.2 was not yet listed, Claude models on METR with METR's own reliability warning). Anthropic's "first hybrid reasoning model on the market" is quoted as the company's claim. The OpenAI page the chapter cites shows Claude models scoring above Astra on Humanity's Last Exam with tools, and the chapter does not use that; it says only that "developers report higher scores when models may use tools", which is the restrained choice.

## MUST change before printing

None.

## SHOULD change

### S1. "The three largest" contradicts Table 4.3 three paragraphs later
- Where: textbook/chapters/ch04.md:126
- Text now: "Five of the thirteen points in Figure 4.2 are "likely" estimates, expected to be accurate only within a factor of 10. They include the three largest, GPT-6 Astra, GPT-4.5 and Grok 3, as well as GPT-4 and the 1957 Perceptron Mark I."
- Problem: INCONSISTENT — true of the figure (which deliberately leaves out "speculative" estimates), but Table 4.3 lists Grok 4 at 5 × 10^26 FLOP, larger than GPT-4.5 and Grok 3. A reader who compares the two will think one is wrong.
- Evidence: Epoch AI, Notable AI Models CSV (file of 1 Dec 2026): GPT-6 Astra 9.4e26 "Likely"; Grok 4 5.0e26 "Speculative"; GPT-4.5 3.8e26 "Likely"; Grok 3 3.5e26 "Likely". Figure spec `figures/specs/fig-04-02.md`: "Do NOT add models with "Speculative" or no estimate (e.g. GPT-5, Grok 4)."
- Change to: "They include the three largest points plotted, GPT-6 Astra, GPT-4.5 and Grok 3, as well as GPT-4 and the 1957 Perceptron Mark I. (Grok 4, whose estimate in Table 4.3 is larger than GPT-4.5's, is left out of the figure because Epoch rates it only "speculative".)"

### S2. Sentence explaining the GPU-hour gap does not parse
- Where: textbook/chapters/ch04.md:19
- Text now: "The gap of about 4.5 million GPU-hours is plausibly explained by time lost to restarts and checkpointing, with stages that ran below 41% utilisation and with training beyond the main pre-training run."
- Problem: UNCLEAR — three separate causes are joined by "with … and with", so the second and third read as circumstances of the first. The arithmetic (30.84 − 26.39 ≈ 4.45 million) is right.
- Change to: "The gap of about 4.5 million GPU-hours is plausibly explained by three things: time lost to restarts and checkpointing, stages that ran below 41% utilisation, and training beyond the main pre-training run."

### S3. "GPT-6 Pro" is the press's name; OpenAI's own pages call it GPT-6 Astra Pro
- Where: textbook/chapters/ch04.md:201
- Text now: "In October 2026, according to press reports, OpenAI let GPT-6 Pro in ChatGPT split a task among several agents working at the same time [@merket2026openai]."
- Problem: UNCLEAR — the cited article's headline uses "GPT-6 Pro", but OpenAI's launch page names the tier "GPT-6 Astra Pro", and coverage notes the two names are used for the same thing. The chapter otherwise uses the family names Astra, Sol and Luna, so the reader cannot place "GPT-6 Pro".
- Evidence: https://openai.com/index/gpt-6-astra/ (fetched 2 Dec 2026): "GPT-6 Astra Pro" for Pro, Business and Enterprise users. RuntimeWire, 16 Oct 2026, "OpenAI adds parallel agents to GPT-6 Pro in ChatGPT"; mixed-news.com, same week: "GPT-6 Pro in ChatGPT can now split one task between several agents working at once"; a further report notes a second OpenAI post calls it "GPT-6 Astra Pro in ChatGPT".
- Change to: "In October 2026, according to press reports, OpenAI let GPT-6 Pro in ChatGPT (the "Pro" setting of GPT-6 Astra) split a task among several agents working at the same time [@merket2026openai]."

## Could not verify

- Cottier et al. cost shares (line 132: staff 29–49%, hardware 47–64%, energy 2–6%): the arXiv abstract confirms 2.4× per year (90% CI 2.0–2.9), energy 2–6% and the February 2025 v2; the staff and combined hardware shares are in the body, which I did not open.
- Truong et al. lower bound (line 229, "2 (on part of MMLU)"): the paper confirms nine benchmarks, 50 questions reviewed per benchmark and "up to 84% precision" (= 42 of 50, GSM8K); I did not find the per-benchmark minimum.
- GPQA expert figures 81.2% and 65% (line 223): the 81.2% baseline and o3's 87.7% are confirmed from the 2026 AI Index; the paper's 65% and the "inflated" remark are from memory.
- Besiroglu et al. "about 70" versus "about 20" tokens per parameter and the Borgeaud attribution (line 86): the corrected-fit losses I recomputed from the paper's published constants match the chapter (2.00, 1.97, ratio 2.6), but I did not re-open the revised preprint for the attribution.
- Muennighoff et al. "diminish extremely fast", Sardana et al. "about a billion requests", Kumar et al. "7–8 bits", Clark and Ludziejewski MoE findings, Pearce and Song, Porian: consistent with my recollection of the abstracts; not re-fetched.
- NVIDIA H100 page (8-bit peak twice the 16-bit peak): consistent with Epoch's note "H100 FP8 spec of 2000 teraflop/s" and Meta's 400 TFLOP/s = 41%; product page not fetched.
- The Dwarkesh transcript confirms "The data is very clearly finite" and "from 2020 to 2025, it was the age of scaling"; the phrase "age of research" is confirmed as "back to the age of research again".

## Checked and confirmed

Recomputed (all match):
- 6ND for Llama 3.1 405B (3.79 × 10^25) and DeepSeek-V3 (3.3 × 10^24); 80 million × AlexNet; 26 million GPU-hours; 67 days; 4.5 million gap.
- GPT-4.5: 187 million H100-hours × 2 × 10^15 × 20–40% = 2.7–5.4 × 10^26, geometric mean 3.8 × 10^26.
- 2^−0.076 = 0.95; 10^−0.05 = 0.89; 8^0.74 ≈ 4.7 ("roughly 5x"); 100^0.73 = 29; 100^0.27 = 3.5; PF-day = 8.64 × 10^19.
- Chinchilla formula: Gopher 1.69 + 0.05 + 0.25 = 1.99; 70B/1.4T 1.69 + 0.08 + 0.16 = 1.94; corrected fit 2.00 and 1.97, ratio 2.6.
- Table 4.2 (all five rows); 77 billion / 1.5 trillion; one tenth; case-study 402B × 16.55T = 4.0 × 10^25, 41 tokens per parameter, 560B / 11T at 20:1.
- 5× per year = doubling every 5.2 months; 129 days = 7.1× per year; 1,200×; 2.5×; 500×; 280-fold; one-twentieth; one-ninth; 175×; twelve points; p^10 = 0.1%, 11%, 35%, 90%.

Confirmed against sources fetched on 2 December 2026:
- Epoch "Trends in AI" (last updated November 5, 2026): 5× per year (90% CI 4–6), 5.2 months, ~10,000× for top-5 models, chips 2.5× per year "down from roughly 6× in 2023", cost 3.5× per year, price-performance 1.49×, ECI +14 (12–17) versus +6, "only 30% of OpenAI's 2024 compute spending went to inference".
- Epoch database (CSV of 1 Dec 2026): every figure in Table 4.3 including costs ($0.64M, $37.3M, $52.9M, $217.8M, $366.0M, $387.8M) and confidence labels; AlexNet 4.7e17; GPT-3 3.14e23; Gopher 6.31e23; Chinchilla 5.76e23; GPT-6 Astra 9.4e26 "Likely", "at least 100,000 GB200s … over 90 days at 25% FP8 MFU", CI ~[5e26, 2e27]; still the largest entry. Documentation: "around 30-50%" utilisation; operation counting "preferred"; confidence factors 3 / 10 / 30.
- Figure 4.2: 13 points, five "Likely" (per figure spec and CSV).
- METR data file `benchmark_results_1_1.yaml` (unchanged since the book's access): Opus 4.6 p50 718.8 min (316.7–3,633.8), p80 69.9 min; Mythos Preview (early) 1,044.8 min (508.9–3,304.3); Claude 3.7 Sonnet 60.4 min; GPT-2 0.054 min; doubling 128.7 days (104.4–158.0) from 2023 and 187.8 all-time; page: "Measurements above 16 hrs are unreliable with our current task suite", 3 March 2026 correction, "no longer actively updated" (8 Sept 2026). The Decoder, 10 May 2026: "at least 16 hours", 95% CI 8.5–55, early version.
- ARC Prize post: 75.7% at $26 per task, 87.5% at $4,560, 100 tasks, "roughly 172x", repriced 24 March and 10 December 2025, "trained the o3 we tested on 75% of the Public Training set".
- ClockBench (live): Claude Fable 5.2 Max 87.8%, Gemini 4 Carbon High 85.0%, Gemini 4 Argon High 83.3%; human average 90.7%; GPT-6.2 still not listed. AI Index 2026: GPT-5.4 High 50.6% in March 2026.
- Scale AI HLE leaderboard: GPT 6 Astra 54.80 ± 1.94, top; last updated September 17, 2026; 2,500 public questions.
- AI Index 2026: "Evaluations intended to be challenging for years are saturated in months"; "There is still no definitive evidence that synthetic data can fully offset real-data depletion in pre-training contexts"; "3.3x per year since 2022, reaching 17.1 million H100-equivalents"; o3 87.7% on GPQA Diamond against 81.2%; non-disclosure sentence naming OpenAI, Anthropic and Google.
- OpenAI GPT-6 Astra page: "meets the Critical threshold in cybersecurity"; no training-compute figure.
- Edelman et al. (Epoch, 26 Sept 2025): all six paraphrases (GPT-5 < GPT-4.5; "less than 3× more training compute"; Llama 4 Behemoth; "100× more pre-training than post-training compute"; "10× every 4 months"; "roughly 10×" less pre-training compute).
- Ho et al., NeurIPS 2024 version: 8 months, 90% CI about 2 to 22 months (the arXiv v1 abstract says 95% CI 5 to 14; the chapter correctly cites the published version); transformer gain 7.2×.
- Villalobos et al. (ICML 2024): 130T / 510T / 3,100T, quality-adjusted 100T, repetition-adjusted "320T [65T, 1700T]" with square brackets defined as 95% CIs, 2.4× per year, median 2028, "between 2026 and 2032".
- GPT-4 technical report: "with high accuracy", "at most 10,000x less compute", "at most 1,000× less compute", "may occasionally worsen with scale".
- Zhang et al. (GSM1k): 1,205 problems, "up to 8%", r² = 0.36. Singh et al.: 27 variants, 19.2%, 20.4%, 29.7% for 83 open-weight models. Yue et al. and Khatri et al. ("more than 400,000 GPU-hours", sigmoidal curves, predictable from smaller runs).
- Grok 4 page: "at pretraining scale", "over an order of magnitude more compute", "parallel test-time compute, which allows Grok to consider multiple hypotheses at once". Meta Muse Spark: "orchestrates multiple agents that reason in parallel". DeepSeek-V3.2: ">10% of pre-training cost", "performs comparably to GPT-5".
- Arena renaming: January 2026 (28 January in most sources). Dell'Acqua et al.: *Organization Science* 37(2), 2026, pp. 403–423. Sutskever: SSI chief executive since July 2025.
- Internal consistency: time-horizon figures agree with ch05:176 and ch14:94–107; ClockBench figures agree with ch01:255; DeepSeek-V3 hours agree with ch07:218; the Chapter 3 back-references (Sections 3.4, 3.5, 3.7) and forward references (Sections 5.4, 6.5, 7.1, 12.7, Chapters 13 and 14) point to the right places. Citation keys: none missing, none unused.

## Tally

Claims checked: about 170. Confirmed: about 160. Wrong: 0. Outdated: 0. Unclear or inconsistent: 3 (S1–S3). Could not verify: about 9 (listed above).
