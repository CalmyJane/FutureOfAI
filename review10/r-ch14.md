# Chapter 14 review: Forecasting the Next Ten Years

Reviewed 2 December 2026 against `textbook/chapters/ch14.md` and `textbook/bib/ch14.bib`.

## Verdict

Ready to print. I found nothing wrong, misquoted or legally risky. All worked arithmetic recomputes. The FRI review, the two AI Impacts surveys, METR's figures, the export rule of 19 November 2026 and the OpenAI and Anthropic events all match their sources. Four small SHOULD items follow; none blocks printing. The author's proposals (14.7–14.8) are clearly labelled as untested and as the author's own.

Balance between companies: fair in both directions. The Regulation paragraph gives OpenAI's pause, the Hugging Face incident and the cancelled GPT-6.1 Astra neutrally and sourced, and sets Anthropic's own test incidents, the Mythos Preview decision and the export-control block beside them. No sentence praises or excuses either company.

## MUST change before printing

None.

## SHOULD change

### S1. Figure 14.1 caption: the recomputed years are stated ambiguously
- Where: textbook/chapters/ch14.md:49
- Text now: "Years for 2022 and 2023 are from @grace2025thousands; the 2024 report recomputes them as 2059 and 2115."
- Problem: UNCLEAR. "Them" covers four numbers (2060 and 2164 for 2022; 2047 and 2116 for 2023), but only two replacements are given, one from each year and each milestone. A reader can take it as 2022 → 2059 and 2023 → 2115, which is wrong. The 2024 report's recomputed values are: 2022 HLMI 2059, 2022 FAOL 2158, 2023 HLMI 2047 (unchanged), 2023 FAOL 2115.
- Evidence: Grace et al. (2026), ESPAI2024.pdf, p. 1: "moved up from 2061 in 2016 to 2059 (2022), 2047 (2023), and 2042 (2024)", footnote "Reported as 2060 in 2023; small changes to code and data cleaning between surveys shifted the aggregate slightly"; Section 3.1: "a 17-year drop from the previous survey a year earlier (2115), itself a 43-year drop from 2158 in the 2022 survey"; Table 1: "FAOL: 50% probability 2115 … 2098".
- Change to: "Years for 2022 and 2023 are from @grace2025thousands; the 2024 report recomputes three of them slightly (2022: 2059 and 2158; 2023 full automation: 2115)."

### S2. Anthropic's test incidents did not all happen "that summer"
- Where: textbook/chapters/ch14.md:167
- Text now: "Anthropic's models had caused similar incidents in tests that summer (Section 11.6, Table 11.3)"
- Problem: INCONSISTENT with ch12.md:251 ("dating back to April") and with the source. The disclosure was in summer (30 July); the incidents began in spring. Since the adjacent OpenAI incident is dated precisely, the Anthropic one should be too.
- Evidence: Anthropic, "Investigating Three Real-World Incidents in Our Cybersecurity Evaluations", 30 July 2026: three incidents, the earliest dating to April 2026; models "gained unauthorized access to the real systems of three different organizations".
- Change to: "Anthropic had disclosed in July that its own models attacked three outside organisations' systems in tests going back to April (Section 11.6, Table 11.3)"

### S3. The Regulation paragraph and Table 14.4 omit the White House Accord
- Where: textbook/chapters/ch14.md:167 and :178
- Text now: "The first restrictions have come mostly from companies: …"
- Problem: Omission, linked to r-ch13 S1. On 29 September 2026 six companies (Anthropic, Google, Meta, Nvidia, OpenAI, xAI) signed a voluntary White House Accord on Super Intelligence. It is the clearest 2026 evidence for this paragraph's point that restraint has been voluntary, not legal, and it sits between the two OpenAI events the paragraph already dates (18 August, 28 September).
- Evidence: Al Jazeera, 30 September 2026, https://www.aljazeera.com/news/2026/9/30/how-does-trumps-white-house-ai-accord-work (voluntary, no penalties, no government enforcement role).
- Change to (insert before "Public opinion constrains the space."): "The next day six developers, among them Anthropic and OpenAI, signed a voluntary White House accord pledging internal controls and independent audits, with no penalties attached (Section 13.3) [@aljazeera2026how]." Add the same bib entry as in r-ch13 S1. In Table 14.4, Regulation row, add "a voluntary White House accord (Sep 2026)".

### S4. Ride-hailing forecast: "during 2027" and the omitted superforecaster figure
- Where: textbook/chapters/ch14.md:23
- Text now: "Experts' median forecast that 7.3% of US ride-hailing trips would be made in autonomous vehicles during 2027 also looked high, against FRI's projection from current trends, made with an AI model, of 2.5%."
- Problem: UNCLEAR (minor). FRI frames the question as the share by the end of 2027, and its superforecasters said 2%, close to the projection. As written, the example suggests that all forecasters overshot, while the paragraph's theme is the expert/generalist contrast.
- Evidence: FRI, "How Accurate Have AI Progress Forecasts Been So Far?", 22 September 2026 (as extracted by my fetch): expert median 7.3% by end of 2027, LLM projection 2.5%, superforecasters 2%.
- Change to: "Experts' median forecast that 7.3% of US ride-hailing trips would be made in autonomous vehicles by the end of 2027 also looked high, against FRI's projection from current trends, made with an AI model, of 2.5%; superforecasters had said 2%."

## Could not verify

- Line 141: the AI Futures Project medians (May 2028 / July 2030 in April; November 2027 / January 2030 in August) and the 65% and 75% pace figures. The August "Q2.5 2026" post exists; I could not open its numbers.
- Line 169: the date of the CAISI → CAISSI restyling ("until October 2026"). NIST's page does now use "Center for Advancing Innovation and Standards for Super Intelligence (CAISSI)", but gives no date. ch12.md:295 ties it only to the September order.
- Line 19 and box at 62: Kučinskas et al. figures (2.3%, 8.6%, 9.7%, 24.6%, 1.82 SD, hydrogen prices). The paper's framing (38 resolved questions, 169 participants, near-identical accuracy, no link to long-run risk views) is confirmed; the specific numbers match my recollection of the paper but were not re-read.
- Line 163: Bick et al. 62% for May 2026 (the 45% August 2024 baseline matches the revised 44.6%).
- Line 135 and 155: IEA figures of 485 TWh, 945/950 TWh, 833–1,008 TWh and $715 billion. IEA confirms capex "exceeded USD 400 billion in 2025" and a 75% rise in 2026, which gives about $700 billion.
- Line 94: that the Frontier Risk Report's "public frontier" figure of about 12 hours (5–61) is Claude Opus 4.6. METR's own post on Opus 4.6 first gave 14.5 hours (6–98) before its March 2026 correction; ch04.md:241 explains this consistently.
- Sections 14.7–14.8: older engineering and legal sources (Ecofys/VDE figures, SysStabV, Buser et al., Pedersen et al.) were not re-opened.

## Checked and confirmed

- Brier example: A = (0.01 + 0.09 + 0.04 + 0.36)/4 = 0.125; B = 0.82/4 = 0.205; (0.023 − 1)² = 0.955; (0.086 − 1)² = 0.835.
- Table 14.2: 1,461/188 = 7.77 doublings → ×219 → 2,620 h; 158 → 9.25 → ×608 → 7,290 h; 129 → 11.33 → ×2,567 → 30,800 h; 104 → 14.05 → ×16,900 → 203,000 h. "Just over one working year" and "about fifteen" at 2,000 h hold.
- 2^(12/8) = 2.83 ("roughly 2.8 per year"); 3.1/17 = 0.18 ("under a fifth", "factor of about five"); 500,000 × 6 kW = 3 GW; 2116 − 2047 = 69; 2098 − 2042 = 56.
- Grace 2023: 20,066 contacted, 2,778 responses, 15%; 2047 and 2116; 2060 and 2164 in 2022; fixed-probabilities 17 years vs fixed-years 34 years (HLMI framing used 10, 20 and 40 years); median 5% (mean 9%); "between 38% and 51%".
- Grace 2026: December 2024, 1,580 respondents, 10%; 2042 and 2098; "a gap of 56 years, the smallest to date"; median 10% on extinction or severe disempowerment; not peer-reviewed; published September 2026.
- FRI review (22 September 2026): every figure in Table 14.1 rows 7–9; both quotations; LEAP's 339 experts; 50% by 2030 on a binding restriction; $140 billion run rate; Metaculus 98%; interim-review bias; ForecastBench remark; Navier–Stokes and GPT-5.6 Sol judgements; Mythos Preview 80% horizon of 3 h 6 min on 8 May.
- METR: "Measurements above 16 hrs are unreliable"; page "no longer actively updated", last updated 8 September 2026; GPT-5.6 Sol 11.3 h vs more than 270 h and METR's refusal to call either robust.
- OpenAI: two-week pause announced 18 August 2026; Fortune: "This is the first time OpenAI has paused aspects of AI development in response to safety concerns"; July Hugging Face incident; GPT-6.1 Astra cancelled, announced Monday 28 September (Al Jazeera, 29 September).
- BIS interim final rule, 19 November 2026: rescinds the AI diffusion rule and its model-weight controls; data-centre licence requirement; five countries (Brazil, Indonesia, Malaysia, Singapore, Thailand).
- NIST: DeepSeek V4 lags the frontier "by about 8 months"; "most capable PRC AI model evaluated by CAISI to date".
- Pew: 52% more concerned than excited, 22–28 June 2026. Census: 18% of firms, 32% employment-weighted.
- Ho et al. (NeurIPS version): 8 months, 90% interval about 2 to 22 months. Narayanan and Kapoor: "Diffusion occurs over decades, not years" (verbatim).
- Cross-references to Chapter 13 (deferral dates, export block, Getty, New York cases) agree with that chapter.

## Tally

Claims checked: about 85. Confirmed: about 72. Wrong: 0. Outdated: 0. Unclear or inconsistent: 3 (S1, S2, S4). Omission: 1 (S3). Could not verify: about 10.
