# Review 10 — Chapter 7: Chips, Data Centres, Energy and Open Models

Reviewed 2 December 2026 against `textbook/chapters/ch07.md` and `textbook/bib/ch07.bib`. Whole-book production checks were out of scope.

## Verdict

Ready to print. I found no statement that is wrong, misquoted or legally risky. Every late-2026 claim I could reach checked out against the primary source, including the ones most likely to raise a reader's eyebrows (Huang's resignation, the Fable 5 / Mythos 5 export-control episode, the 19 November BIS rule, Nvidia's China shipments). All arithmetic recomputes. Five SHOULD items follow; two of them (S1, S2) concern fairness and selective presentation and are worth the few minutes they take.

Balance between companies: good in both directions. Amodei's export-control and DeepSeek quotes carry an explicit conflict-of-interest flag and a note that Anthropic lobbied for tighter controls; Huang's opposing quote carries the matching flag. The export-control action against Anthropic's own models is told plainly. Anthropic appears as the worked example for prompt caching, but the sentence names OpenAI and Google first and reports the figures as the company's claim. The one place a named company is treated less than fully fairly is xAI (S1).

## MUST change before printing

None.

## SHOULD change

### S1. xAI Colossus: the appeal's outcome is omitted
- Where: textbook/chapters/ch07.md:191
- Text now: "the county health department approved 15 in July 2025, a decision the group appealed [@selc2026inside]."
- Problem: UNCLEAR (fairness to a named company) — the sentence ends on a pending challenge, but the cited SELC page itself records that the appeal was dismissed. A reader is left thinking the permit is still contested.
- Evidence: https://www.selc.org/?p=42203 — the appeal of 16 July 2025 was filed by SELC "on behalf of the NAACP and Young, Gifted & Green"; the Air Pollution Control Board dismissed the appeals on 15 December 2025 on grounds of mootness (page as fetched 2 December 2026).
- Change to: "the county health department approved 15 in July 2025; the group appealed, and the local air pollution board dismissed the appeal as moot in December 2025 [@selc2026inside]."

### S2. Energy per query: the table leaves out the much higher figures for reasoning models that the same source reports
- Where: textbook/chapters/ch07.md:166–183 (Table 7.3 and the paragraph beginning "Other kinds of output cost far more")
- Text now: "Table 7.3 collects the main published per-query numbers" (all rows are 0.05–0.42 Wh except Epoch's range to 4 Wh), and "| Short GPT-4o query | AI Index, from outside estimates | Short (not stated) | ≈ 0.42 Wh | Modelled |"
- Problem: UNCLEAR / selective — the chapter takes 0.42 Wh from the AI Index but not the figures two pages earlier in the same section, which are 10 to 50 times higher for 2025 models on medium-length prompts. The text says images and video cost more but never says that reasoning models and longer prompts do. A reader in late 2026, when reasoning models are the default, will take away roughly 0.3 Wh as the cost of a chatbot query.
- Evidence: 2026 AI Index, ch. 1, sec. 1.4 (https://hai.stanford.edu/assets/files/ai_index_report_2026_chapter_1_research_development.pdf): "Recent benchmarking by Jegham et al. (2025) provides per model estimates of inference energy consumption ... for medium-length prompts (defined as approximately 1,000 input tokens and 1,000 output tokens). Among the top 15 models by energy consumption in 2025, DeepSeek V3.2 Exp and DeepSeek V3.2 consumed the most per query (23 Wh), followed by GPT-5 (high) at 21.9 Wh ... Models such as Claude 4 Opus and GPT-5 min (medium) sit at the lower end, consuming between 5 and 6 Wh."
- Change to: add after the Luccioni sentence at line 183: "Longer prompts and reasoning models also cost far more than the short queries in Table 7.3. For prompts of about 1,000 input and 1,000 output tokens, outside estimates reported by the AI Index for the most energy-hungry models of 2025 range from 5 to 6 Wh (Claude 4 Opus, GPT-5 at medium reasoning effort) to about 22 Wh (GPT-5 at high effort) and 23 Wh (DeepSeek V3.2); these are modelled, not measured [@sajadieh2026ai, ch. 1]." Optionally add a matching row to Table 7.3: "| Medium-length prompt, 2025 models | AI Index, from Jegham et al. | ≈ 1,000 tokens | 5–23 Wh (top 15 models) | Modelled |".

### S3. "Later estimates bear this out" rests on an estimate the book's own Table 4.3 marks "Speculative"
- Where: textbook/chapters/ch07.md:209
- Text now: "Later estimates bear this out. Epoch's database puts the amortised cost of xAI's Grok 4 run in 2025 at about $388 million (Table 4.3) [@epochai2026data]"
- Problem: INCONSISTENT (strength of claim) — ch04.md:141 gives Epoch's confidence in the Grok 4 compute figure as "Speculative". "Bear this out" is stronger than that supports.
- Evidence: textbook/chapters/ch04.md:141, "| Grok 4 (Jul 2025) | 5 × 10^26^ | Speculative | 388 million |".
- Change to: "Later estimates point the same way. Epoch's database puts the amortised cost of xAI's Grok 4 run in 2025 at about $388 million, an estimate Epoch itself rates as speculative (Table 4.3) [@epochai2026data]"

### S4. Muse Spark sentence: the attribution to *The Batch* is misplaced
- Where: textbook/chapters/ch07.md:272
- Text now: "After Llama 4 it released its new Muse Spark models in spring 2026 as proprietary services [@meta2026muse], according to *The Batch*, before publishing on 15 October 2026 the weights of Muse Spark Open"
- Problem: UNCLEAR — "according to *The Batch*" sits after a citation to Meta's own post, so the reader cannot tell which fact *The Batch* is vouching for. *The Batch* does support the proprietary-release statement ("In Spring 2026, Meta released a series of low-cost, proprietary Muse Spark models"), but it gives no release date for Muse Spark Open.
- Evidence: https://www.deeplearning.ai/the-batch/meta-releases-wonder-opens-spark/ (23 October 2026).
- Change to: "After Llama 4 it released its new Muse Spark models in spring 2026 only as proprietary services [@meta2026muse; @deeplearningai2026meta]. On 15 October 2026 it published the weights of Muse Spark Open, with 816 billion parameters, 42 billion active [@meta2026museopen; @deeplearningai2026meta]."

### S5. Kimi K3 display condition in Table 7.5 is vaguer than the licence
- Where: textbook/chapters/ch07.md, Table 7.5, Kimi K3 row
- Text now: "very large products must display \"Kimi K3\""
- Problem: UNCLEAR — the licence gives exact thresholds, and the book gives exact thresholds for the comparable Llama row.
- Evidence: https://huggingface.co/moonshotai/Kimi-K3/blob/main/LICENSE, section 3: products with more than 100 million monthly active users or more than 20 million US dollars in monthly revenue; the name "must be prominently displayed on the user interface of such product or service".
- Change to: "products with over 100 million monthly users or $20 million monthly revenue must display \"Kimi K3\""

## Could not verify

- Federal Register full texts (site blocks automated access). I verified the 19 November 2026 rule from the Federal Register API abstract and law-firm summaries, and EO-related and earlier rules from govinfo; I did not read the full text of `bis2026enhanced` (UAE rule, July 2026), `bis2026extension` (9 November 2026) or `bis2026guidance` (May 2026).
- Nasdaq transcript of Nvidia's Q3 FY2027 call (HTTP 503). The "stopped shipping licensed Hopper products" statement is supported by secondary reports of Kress's remarks and is consistent with the CFO commentary.
- Qwen3.8 licence terms and the claim that it is "the first Qwen flagship released under a licence with a revenue threshold" (the model card shows only "License: qwen3.8-max").
- Meta's Muse Spark Open blog post (release date 15 October 2026; 16-bit version). *The Batch* confirms the parameters, the licence terms and the 4-bit version.
- IEA *Key Questions* section-level figures beyond the executive summary (485 TWh, 17%, 950 TWh confirmed); IEA *Powering Artificial Intelligence* page references; Google TPU7x documentation (2,307 TFLOPS 16-bit figure); Reuters/Malay Mail Huang "a failure" article (HTTP 403; the quote matches my recollection of the May 2025 Computex reports); Bloomberg items on Huawei output; Wallace et al. venue (ICLR 2026).

## Checked and confirmed

- Arithmetic: DeepSeek-V3 compute (6 × 37e9 × 14.8e12 ≈ 3.3e24); 528 tensor cores; ≈300 ops/byte; 140 GB, 42 ms and 21 ms; Table 7.1 largest values; 35 GB at 4 bits; Table 7.2 per-GPU derivations; TPP ≈ 15,800 and density ≈ 19; LBNL 14% gap; PUE saving of a quarter; Table 7.4 percentages; $5.576 million; 9.6e9 GPU-seconds and ≈340 trillion ops/s; $294,000; 57% from a 49-point gap; one-third of the 10^25 threshold.
- Nvidia FY2026 10-K: revenue $215,938m; data centre $193,737m and $47,525m (FY2024); China $19,677m and $25,048m on the customer-headquarters basis; H20 $4.5bn charge, "approximately $60 million", "15% or more", and the "memory bandwidth, interconnect bandwidth, or combination thereof" quotation; two direct customers at 22% and 14%; CoWoS.
- Nvidia 8-K of 11 November 2026: Huang's resignation as President, CEO and director, effective immediately. Nvidia 8-K of October 2023: chip list quoted exactly. Q2 FY2027 10-Q: "a fraction of the allowed shipments", Chinese government discouraging purchases. Q3 FY2027 CFO commentary: "$2.4 billion" of Hopper shipments to China; outlook assumes none. Q2 press release: Vera Rubin "now in full production".
- Nvidia Hopper blog: both quotations word for word; 132 SMs; 5 HBM3 stacks and ten 512-bit controllers; 900 GB/s and 7×; 700 W against 400 W.
- October 2022 rule (govinfo): 4800 and "600 Gbyte/s or more"; October 2023 rule: 4800 / 1600 with 5.92, second tier, dense not sparse.
- BIS rule of 19 November 2026: rescinds the diffusion rule; data-centre remote-access control for companies headquartered in Country Group D:5 or Macau; new licence requirement for Indonesia, Malaysia, Singapore, Thailand and Brazil.
- Fable 5 / Mythos 5: Fortune (12 June directive, both models switched off for all users), Mayer Brown (licence requirement reaching foreign persons inside the US; 26 June letter on Mythos 5), Al Jazeera (lifted with conditions, announced 30 June), Greenberg Traurig ("the first known U.S. use of export control authorities to regulate a particular AI frontier model").
- ASML 20-F: sole EUV maker quotation; Zeiss quotation; 48 EUV of 327 systems; 29.1% and 36.1%. TSMC 20-F: HPC 58% and 43%; top ten 78%; largest 19%.
- Microsoft 10-K: $115,948m and $64,551m; $329.1bn leases, fiscal 2027–2033. Amazon, Alphabet and Meta 10-Qs: $175.7bn, $132.0bn, $83.1bn.
- 2026 AI Index: 17.1 million H100-equivalents and 3.3× a year; 91.2%; OpenAI, Google, Alibaba; 5,427 data centres; 0.01, 72,816 and 597 tonnes; 1.3–1.6 million m³ and 1.2 million people; TSMC quotation; HBM makers; 174 points and 49 points (Claude Opus 4.6 1,503, GLM-5 1,454); 0.42 Wh.
- Epoch (29 May 2026): "Since January 2026 ... an average of four months". LBNL *2025 Update*: 649 TWh, 11.8%, 521–843 TWh, 9.5–15.3%. CSO Ireland: 23% in 2025, 5% in 2015. Google 2026 report: +37%, −3% market-based, 15.1 Mt location-based, +34% water. SELC: 35 turbines, 15 applied for, approved 2 July 2025. AP: Bessent, truce to 10 January. VOA: gallium/germanium suspension extended on 24 November 2026 to 27 January 2027; general licensing remains. EuroHPC: call for tenders, up to seven, early 2027. Kimi K3 card: 2.8T / 104B, MXFP4 from the SFT stage. Qwen3.5 card: 397B / 17B, three linear-attention layers in four, Apache 2.0. Qwen3.8 card: 2.4T / 95B. Aghion–Bunel and other items shared with Chapter 8 are in that report.
- Internal consistency: Section 2.6, 4.1, 4.4, Table 4.3, Chapter 12, 13 and 14 cross-references point to the right places; the Fable/Mythos dates match ch13.md:144 and :306; the 19 November rule matches ch14.md:169; 485 and 950 TWh match ch14.md:135.

## Tally

Claims checked: about 150. Confirmed: about 150. Wrong: 0. Outdated: 0. Incomplete or unclear: 5 (S1–S5). Could not reach the source: about 12.
