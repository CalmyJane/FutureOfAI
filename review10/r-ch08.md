# Review 10 — Chapter 8: Work, Productivity and the Economy

Reviewed 2 December 2026 against `textbook/chapters/ch08.md` and `textbook/bib/ch08.bib`. Whole-book production checks were out of scope.

## Verdict

Ready to print. I found nothing wrong, misquoted or legally risky. Every figure I could reach matched its source, including the versions the chapter says it uses (the August 2026 "Canaries" paper, the published Otis et al. abstract, the QJE text of Brynjolfsson et al., the April 2024 Acemoglu working paper). The arithmetic in the Acemoglu box and Table 8.4 recomputes. Four SHOULD items follow; only S1 affects how a reader interprets a number.

Balance between companies: good in both directions. Amodei's unemployment forecast is flagged as coming from a company "which sells AI tools to businesses" and is set against evidence that does not yet support it. Anthropic's Economic Index is described as company data whose labels are assigned by a model, with its sampling skew stated. The Anthropic-authored skills experiment is labelled a preprint by company researchers. The Goldman Sachs and Anthropic productivity estimates are placed together as un-peer-reviewed upper-end figures. The one imbalance is mild and runs against OpenAI (S2).

## MUST change before printing

None.

## SHOULD change

### S1. BTOS "do not know" sentence: unclear which wording change it refers to, and the figure is nearer 14%
- Where: textbook/chapters/ch08.md:65, and the note to Table 8.2
- Text now: "In the first periods with the new wording, the share answering \"do not know\" rose from about 10% to about 13% [@census2026business]."
- Problem: UNCLEAR — the paragraph describes two wording changes (November 2025, "any business function"; autumn 2026, "Super Intelligence"). The sentence follows a parenthesis, so it reads as if it were about the November 2025 change. The data show the jump came with the "Super Intelligence" wording: "do not know" was 9.6–9.8% in the four periods before and 13.9% then 13.3% in the two periods after, while "No" fell from 65.8% to 61.9% and 61.6%. That makes the 25.0% headline figure less comparable with the earlier series than the text suggests, which the reader should be told directly.
- Evidence: https://www.census.gov/hfp/btos/downloads/National.xlsx (downloaded 2 December 2026), question 7, "In the last two weeks, did this business use Super Intelligence or SI (formerly referred to as Artificial Intelligence or AI) in any of its business functions?": Yes 25.0%, 24.2%, 24.6%, 23.8% …; Do not know 13.3%, 13.9%, 9.6%, 9.8%, 9.7%, 9.6% … (most recent period first).
- Change to: "In the first two periods with the \"Super Intelligence\" wording, the share answering \"do not know\" rose from about 10% to between 13% and 14% and the share answering \"no\" fell by four points, so the latest figures are not strictly comparable with earlier ones [@census2026business]." In the note to Table 8.2, change "The BTOS question changed in November 2025, so the two BTOS rows are not directly comparable." to "The BTOS question changed in November 2025, so the two BTOS rows are not directly comparable; its wording changed again in October 2026."

### S2. Hidden labour: OpenAI is the only AI company named, although the cited source names others
- Where: textbook/chapters/ch08.md:245 (and the section beginning at line 229)
- Text now: "In May 2023 more than 150 content moderators and data workers met in Nairobi and voted to form a union [@perrigo2023african]."
- Problem: UNCLEAR (balance) — Section 8.6 illustrates hidden labour only with OpenAI's Sama contract. The account is accurate and carefully attributed, but the practice is industry-wide, and the cited *TIME* report on the Nairobi meeting says so in its first line. Naming the other firms costs a few words and removes the impression that one company is singled out.
- Evidence: *TIME*, 1 May 2023 (https://time.com/6275995/chatgpt-facebook-african-workers-union/): the workers' labour "underpins the AI systems of Facebook, TikTok and ChatGPT" (quoted from memory of the article's opening sentence; please confirm the wording before using it as a quotation, or use the paraphrase below).
- Change to: "In May 2023 more than 150 content moderators and data workers, who had worked through outsourcing firms on systems for Facebook, TikTok and ChatGPT, met in Nairobi and voted to form a union [@perrigo2023african]."

### S3. Guaranteed-income trial: the article is cited but the numbers are taken from the working paper
- Where: textbook/chapters/ch08.md:277
- Text now: "In a large US experiment, 1,000 low-income people received $1,000 a month for three years and 2,000 received $50 a month [@vivalt2026employment]. According to the August 2026 revision of the working paper, the larger payments reduced labour-market participation by 4.2 percentage points and working hours by one to two hours a week [@vivalt2026employmentwp]."
- Problem: UNCLEAR — the bibliography gives the study as published (*QJE* 141(4), 2026), yet the results are attributed to a working-paper revision. A reader will wonder whether the published figures differ. The August 2026 NBER abstract does say "a 4.2 percentage point decrease in labor market participation" and "1-2 hours/week". Earlier versions gave 2.0 and then 3.9 points, so the version matters.
- Evidence: https://www.nber.org/papers/w32719 (revision date August 2026).
- Change to: if the *QJE* abstract gives the same figures (I could not open it), cite the article alone: "The larger payments reduced labour-market participation by 4.2 percentage points and working hours by one to two hours a week [@vivalt2026employment]." Otherwise keep the text and add "(earlier versions reported smaller effects)".

### S4. Aghion and Bunel's 0.68 is their median, not only a "baseline"
- Where: textbook/chapters/ch08.md:205
- Text now: "Their baseline is 0.68 percentage points of additional TFP growth *a year*, ten times Acemoglu's figure, and the range across plausible inputs runs from 0.07 to 1.24 points."
- Problem: UNCLEAR (minor) — the note calls 0.68 the "median estimate" of that range.
- Evidence: https://www.frbsf.org/wp-content/uploads/AI-and-Growth-Aghion-Bunel.pdf: "between 0.07pp and 1.24pp, with a median estimate of 0.68pp".
- Change to: "Their central (median) estimate is 0.68 percentage points of additional TFP growth *a year*, ten times Acemoglu's figure, and the range across plausible inputs runs from 0.07 to 1.24 points."

## Could not verify

- Federal Register full text of EO 14434 (site blocks automated access). The API record confirms the title "Inaugurating the Era of Super Intelligence", number 14434, signed 29 September 2026; the BTOS and BLS pages confirm the change of term. I did not read the order's operative wording.
- Start month (August 2026) of the BLS exposure categories page; the page shows only a last-modified date.
- Paywalled or blocked: published *QJE* abstract of Vivalt et al.; *Management Science* page for Otis et al. (figures confirmed through a search excerpt of the published abstract); EUR-Lex page for Regulation (EU) 2026/1744 (returned empty; the 2 December 2027 date matches ch13.md:3 and :306); Fairwork Cloudwork 2023 PDF (too large to fetch); Yale Budget Lab pages (truncated); Humlum and Vestergaard's sample counts and the 12-point switcher figure (the abstract confirms the 2% bound and the occupational switching only); Bonney et al. Census working paper; Minneapolis Fed article; Rodgers et al. St. Louis Fed post; Pedersen et al. full text (existence, journal, 13 endoscopists confirmed at second hand).
- Older literature not re-fetched (Eloundou, Felten, ILO–NASK, IMF, Noy and Zhang, Peng, Dell'Acqua, Cui, Hui, Demirci, Budzyń, Bainbridge, *TIME* on Sama, Pew, Goldman Sachs, Penn Wharton): the figures match my knowledge of these sources.

## Checked and confirmed

- Arithmetic: 0.199 × 0.23 ≈ 4.6%; (40 + 14) / 2 = 27; 0.27 × 0.57 ≈ 15.4%; 0.046 × 0.154 ≈ 0.71%; 0.60 × 0.50 × 0.40 × 0.57 ≈ 6.8%; (40 + 55.8 + 25) / 3 ≈ 40; 121,401 / 617,189 ≈ 20%; 0.89 / 1.10 gives the 19% gap.
- Acemoglu, April 2024 working paper: "no more than a 0.71% increase", "less than 0.55%", 19.9%, 0.57, 0.154, hard-task saving 7%, GDP "0.9% − 1.1%" and "1.6% − 1.8%".
- Aghion and Bunel: 60%, 50% with a 22% annual decline in computing costs, 40%, 0.57, 0.68, 0.07–1.24, 0.8–1.3; the customer-support figure of about 25%; ideas caveat.
- Brynjolfsson, Li and Raymond (arXiv v2 = QJE text): 5,172 agents; 15%; "36% increase in resolutions per hour" for the lowest skill quintile; 89% outside the United States; two months against six months.
- Otis et al., published abstract: "over 0.20-standard-deviations lower", "nearly 10% worse", "over 15%"; the advice-implementation mechanism.
- Brynjolfsson, Chandar and Chen, August 2026: data to June 2026; "over 26 million U.S. workers"; 3.5 to 5 million; about −11% and +10%; 19%; "early, descriptive indicators"; attenuation with the education control.
- Hosseini Maasoum and Lichtinger, May 2026: "65 million workers at more than 280,000 firms".
- St. Louis Fed: 62% by May 2026 (Bick, Blandin, Deming and Schumacher); 39.2%, 6.3%, 2.2%.
- Census BTOS workbook: 25.0% in the latest period; first-half 2026 values of roughly 18–21%; "Super Intelligence" wording.
- BLS exposure categories: 831 occupations; three theoretical indices plus Anthropic and Microsoft usage data; "Exposure does not imply job loss"; no distinction between automation and augmentation. BLS productivity release of 5 November 2026 (preliminary): 3.6%, 2.1%, 2.2%, 1.5%, 2.2%.
- Challenger report, October 2026: Market/Economic Conditions overtakes AI; 121,401 AI cuts, "approximately 20%"; 1,265 in October; total down 44%. Beige Book, October 2026: five Districts.
- Fairlie and Wu, NBER w35796. EIG: 0.30 against 0.94 points, five measures, CPS. PwC 2026: "more than one billion", "seven times more likely". Anthropic January 2026 report: one million plus one million, 13–20 November 2025; 52% / 45%; "three-quarters"; 1.8 reduced to 1.0–1.2. Anthropic June 2026 report: about 9,700; roughly 30% against 4%. MIT statement of 16 May 2025: quotation and arXiv request. Journal du Net: Cormann, "une baisse généralisée de la demande de main-d'œuvre"; youth difficulty predates generative AI.
- WGA 2026 MBA: 2 May 2026 to 1 May 2030; "preserves all of the protections negotiated in 2023"; written notice and talks. SAG-AFTRA: four years, more than 90%, voted 4 June 2026; "significant additional value". NBER w32719 (August 2026): 4.2 points, 1–2 hours. NBER w33777 (March 2026): effects larger than 2% ruled out.
- Internal consistency: METR figures match ch05.md:182, ch14.md:82 and :161; 0.66% and 0.68 match ch14.md:165; EO 14434 matches ch12.md:295 and ch13.md:144; Sections 13.2 and 14.4 exist under those numbers.

## Tally

Claims checked: about 120. Confirmed: about 120. Wrong: 0. Outdated: 0. Unclear or incomplete: 4 (S1–S4). Could not reach the source: about 14.
