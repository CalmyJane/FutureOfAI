# Chapter 13 review: Governing AI: Law, Policy and International Coordination

Reviewed 2 December 2026 against `textbook/chapters/ch13.md` and `textbook/bib/ch13.bib`.

## Verdict

Ready to print after two fixes. The chapter is dense but accurate: almost every date, number and quotation I could check against a source held, including the 2026 material (Digital Omnibus, export-control block, Bartz settlement, Third Circuit, state suits, midterms). Two items must change: a treaty ratification count that was already out of date in November 2026, and one sentence on the Anthropic "supply chain risk" litigation that is framed more favourably to Anthropic than the court record supports. One significant omission should be repaired: the White House Accord on Super Intelligence of 29 September 2026.

Balance between companies: otherwise good in both directions. Anthropic's Bartz piracy facts are stated plainly; OpenAI's and Anthropic's test incidents are given equal weight; the state suits against OpenAI are marked as allegations; the Italian fine against OpenAI is followed by its annulment; Meta and xAI are treated neutrally.

## MUST change before printing

### M1. Council of Europe convention: a second ratification is missing
- Where: textbook/chapters/ch13.md:214
- Text now: "As of November 2026 the convention had 21 signatories, including Canada, Japan and Ukraine, but only one ratification, by the EU on 15 May 2026, so it was not in force"
- Problem: OUTDATED (wrong as of the stated date). Bosnia and Herzegovina ratified on 28 October 2026. The bib entry records the chart "as of 22 October 2026", six days earlier. The treaty is still not in force (it needs five ratifications, three from member states).
- Evidence: Dutch Treaty Database (Netherlands Ministry of Foreign Affairs), https://treatydatabase.overheid.nl/en/Treaty/Details/013947_p, read 2 December 2026: 21 parties listed; ratification column shows "Bosnia and Herzegovina … 28-10-2026 (R)" and "EU (European Union) … 15-05-2026 (R)"; entry-into-force column blank. The Council of Europe's own chart returned HTTP 403 to me, so please confirm on https://www.coe.int/en/web/conventions/full-list?module=signatures-by-treaty&treatynum=225 before changing.
- Change to: "As of November 2026 the convention had 21 signatories, including Canada, Japan and Ukraine, but only two ratifications, by the EU on 15 May 2026 and by Bosnia and Herzegovina on 28 October 2026, so it was not in force". Update the bib `howpublished` to "status as of 2 December 2026" and the `urldate`.

### M2. Anthropic "supply chain risk": the appeals court upheld a designation, not just "an exclusion"
- Where: textbook/chapters/ch13.md:144
- Text now: "Separately, the Defense Department designated Anthropic a "supply chain risk" in 2026; a federal judge ruled the designation unlawful in August, while an appeals court in a separate case upheld an exclusion of Claude from parts of the military supply chain (Section 11.4)"
- Problem: UNCLEAR / misleading, in Anthropic's favour. The sentence reads as if "the designation" was struck down and only a narrower exclusion survived. In fact there were two supply-chain-risk determinations under two statutes. The California court enjoined the one under 10 U.S.C. § 3252. On 25 September 2026 the D.C. Circuit, 2–1, upheld the department's determination that Anthropic is a supply chain risk under the Federal Acquisition Supply Chain Security Act (41 U.S.C. § 4713) and rejected Anthropic's challenges. A petition for rehearing en banc (filed 13 October) was pending in mid-November. Because the book is written by Anthropic's models, this sentence should not be softer than the neutral press and law-firm accounts. (The department is also now styled the Department of War; the case caption the chapter cites uses that name.)
- Evidence: Holland & Knight, 29 September 2026, https://www.hklaw.com/en/insights/publications/2026/09/dc-circuit-upholds-exclusion-of-anthropic-from-dow-supply-chain: the "§ 3252 supply chain risk determination … remains subject to a permanent injunction entered by the NDCA"; the D.C. Circuit "upheld DOW's FASCSA Order on September 25, 2026". ABC News headline: "Federal appeals court upholds Pentagon designation of Anthropic as supply chain risk". Courthouse News headline: "DC Circuit finds Pentagon justified in labeling Anthropic supply chain risk". MLex: "Anthropic asks US appeals court for en banc review of supply chain decision" (petition filed 13 October 2026). The book's own source is The Hill, "D.C. Appeals Court Sides with Pentagon on Blacklisting Anthropic".
- Change to: "Separately, the Defense Department (since renamed the Department of War) designated Anthropic a "supply chain risk" in 2026 under two statutes. In August a federal judge in California ruled the designation under one of them unlawful; in September a federal appeals court in Washington, in a separate case, upheld by two votes to one the designation under the other, which allows the department to exclude Claude from its contracts. Anthropic has asked the full court to rehear that case (Section 11.4)"
- Cross-chapter: ch11.md:161 uses the same softer wording ("upheld by two votes to one the Pentagon's exclusion of Claude from parts of its supply chain"). It at least says "under a different statute", but should also say that what was upheld is a supply-chain-risk determination.

## SHOULD change

### S1. The White House Accord on Super Intelligence (29 September 2026) is missing from the book
- Where: textbook/chapters/ch13.md:144 (end of paragraph) and :306
- Text now: "The most recent order, EO 14434 of 29 September 2026, "Inaugurating the Era of Super Intelligence", changed the government's vocabulary rather than anyone's obligations (Section 12.7)"
- Problem: UNSUPPORTED by omission. On the same day as EO 14434, executives of six companies, including Anthropic and OpenAI, signed a voluntary accord with the White House on frontier-model safeguards. It is the main US federal governance instrument of autumn 2026, it fits the paragraph's thesis ("Federal action in 2026 continued to favour voluntary arrangements"), and it bears on the claim at line 306 that "the nearest US analogue was not law". `grep` finds no mention of it in any chapter. A reader in December 2026 will notice.
- Evidence: Al Jazeera, 30 September 2026, https://www.aljazeera.com/news/2026/9/30/how-does-trumps-white-house-ai-accord-work (as summarised by my fetch): the "White House Accord on Super Intelligence" was signed on 29 September by executives from Meta, Nvidia, Google, OpenAI, xAI and Anthropic; commitments include internal controls with "four layers of control", an internal oversight team, independent outside auditors and an independent board committee; it is voluntary, has no penalties, requires no public disclosure of audit results and gives the government no enforcement role; Trump called it "morally binding". Bloomberg Government ("Tech Sector Split Over White House AI Pact") reports that Microsoft and Amazon did not sign. Obernolte and Trahan's statement of 1 October said it aligns with their FRONTIER Act.
- Change to (append after the EO 14434 sentence): "On the same day executives of Anthropic, Google, Meta, Nvidia, OpenAI and xAI signed a voluntary "White House Accord on Super Intelligence". They pledged internal security controls, independent outside audits and review by a board committee; the accord carries no penalties, requires no publication of audit results and gives the government no enforcement role [@aljazeera2026how]."
- New bib entry:
  ```
  @misc{aljazeera2026how,
    author = {{Al Jazeera}},
    title = {How Does {Trump's} {White House} {AI} Accord Work?},
    year = {2026},
    howpublished = {Al Jazeera, 30 September 2026},
    url = {https://www.aljazeera.com/news/2026/9/30/how-does-trumps-white-house-ai-accord-work},
    urldate = {2026-12-02}
  }
  ```
  Please read the article and confirm the author line and the wording of the commitments before adding. Consider adding the accord to Figure 13.2 (US lane) as well.

### S2. Say what a request for information is
- Where: textbook/chapters/ch13.md:124
- Text now: "According to the same report, it had sent requests for information to OpenAI and to Anthropic over incidents in their tests"
- Problem: LEGALLY SENSITIVE (mild). The attribution to Euronews is correct and necessary, because the Commission did not itself name the recipients. A reader may still take an RFI for a finding. One clause removes the risk for both companies.
- Evidence: Euronews, 14 October 2026 (the cited source): requests confirmed "through Virkkunen's public remarks and a Commission official who spoke anonymously"; The Next Web summary: an RFI is "an investigative step, not a penalty or a finding".
- Change to: "According to the same report, it had sent requests for information, an investigative step and not a finding of breach, to OpenAI and to Anthropic over incidents in their tests"

### S3. Bartz payment: optional update
- Where: textbook/chapters/ch13.md:237
- Text now: "a first instalment of about $2,200 per work (roughly 70 per cent of the net amount) was due to be paid in the week of 23 November 2026"
- Problem: Correct as written (Authors Guild page, updated 23 November 2026: "Only approximately 70 percent ($2,203.56) will be paid out now"; payments "expected to go out during the week of November 23"). If the author can confirm before printing that payments went out, "was due to be paid" can become "was paid". No change needed otherwise.

## Could not verify

- Line 183 and Table of the Colorado case: "As of late November 2026 no dismissal had been reported and the federal case remained open". The bib entry records the docket only "as of 23 October 2026"; I found no later reporting either way.
- Line 240: status of the Kadrey torrenting claim (source is a June 2026 case-management statement).
- Line 158, Table 13.3: RAISE Act penalty figures ($1 million / $3 million) and the 1 January 2027 date. The 19 December 2025 and 27 March 2026 signing dates, the 72-hour deadline and the DFS office are confirmed.
- Lines 66–76: article numbers introduced by the omnibus (5(1)(ba)–(bb), 75a–75c, 99(6a), 4a) and the 5% periodic-penalty figure. EUR-Lex text not opened.
- Line 250: word-for-word check of the three Getty judgment quotations and the IPKat quotation (substance matches my knowledge of the judgment).
- Line 192: China's April 2026 "anthropomorphic" measures and May 2026 AI-agent guidelines (official-media sources not opened).
- Line 194: King's Speech date (13 May 2026) and the IAPP report; line 196: Cooley's "grace period" summary.
- Line 124: FLI tracker count (nine of 27, June 2026).
- Line 288: Garcia settlement in principle (Decrypt); line 292: NBC report on OpenAI's Section 230 defence.
- Line 290: Texas AG press release (HTTP 402); the 23 October filing, defendants and claims are confirmed from Texas Tribune, Courthouse News and Fox 4 coverage.
- Whether the D.C. Circuit or the Third Circuit ruled on the en banc petitions after mid-November 2026. I found no report of a ruling.

## Checked and confirmed

- Digital Omnibus: Regulation (EU) 2026/1744, published 24 July 2026, in force 27 July 2026; new prohibitions from 2 December 2026 (White & Case, Cuatrecasas, Lewis Silkin).
- AI Act quotations (Recital 26, Arts 2(1), 10(3), 51–55, 52 two-week notice), the eight Article 5 prohibitions, Annex III areas, Article 27 scope, fine tiers, 15-day incident deadline.
- GPAI guidelines (18 July 2025; 10^23 and one-third thresholds); Code of Practice (10 July 2025); signatories, xAI safety chapter only, Meta declined.
- Worked example: 6 × 10^11 × 1.5 × 10^13 = 9 × 10^24; with 2 × 10^13 tokens, 1.2 × 10^25. Deferral lengths 16 and 12 months.
- EO 14110, its revocation, EO 14179, EO 14319 (quotations), EO 14365, AI Litigation Task Force (9 January 2026), Senate 99–1 vote (1 July 2025).
- EO 14409 (2 June 2026; classified cyber benchmark; no mandatory licensing); EO 14434 (29 September 2026; terminology only, per Wiley).
- Export-control block: 12 June order, 26 June partial return of Mythos 5, 30 June withdrawal with a reserved right to re-impose (TechCrunch, Al Jazeera, Axios, Bloomberg).
- FRONTIER Act: H.R. 9925, 23 July 2026, Obernolte plus five co-sponsors from both parties, referred to committee. Midterms: Democrats won both chambers.
- SB 53, Texas HB 149, Colorado timeline (9 April suit, 24 April DOJ, 14 May SB 26-189); SB 813 and AB 1405 signed 9 September 2026.
- AI Office: Virkkunen at the Dublin summit, 14 October 2026, "Our AI Office has started enforcing these rules"; Scannell's view; Anthropic's "three different organizations" (Anthropic's own post).
- Paris statement: 63 countries plus EU and AU Commission on the Élysée list; US and UK absent.
- UN Global Dialogue, Geneva, 6–7 July 2026, 163 countries, Panel's preliminary report.
- Bartz: ruling quotations, $1.5 billion, final approval 20 July 2026 by Judge Martínez-Olguín, 482,460 works, $2,203.56 first instalment.
- Thomson Reuters v. Ross: 29 September 2026, 2,243 headnotes, "minimally transformative, at best", non-generative distinction; rehearing sought.
- DOJ statement of interest, 1 September 2026, in the OpenAI MDL. Getty appeal heard November 2026, judgment reserved. GEMA v. Suno, 31 July 2026, six works, not final.
- State suits: Florida (June), eight states (14 October), Texas (23 October), Oregon (17 November) = eleven; California v. OpenAI, 16 November, over the Hugging Face and other agent incidents.
- OpenAI GPT-5.6 Sol: limited preview 26 June "At their request", general availability 9 July.
- German product-liability law adopted 8 October 2026. Demirer et al.: 25%, 21%, 0.1–0.6% match the October 2026 NBER revision. AI Index: US $285.9 billion.
- CoE convention opened 5 September 2024; 21 signatories; EU ratified 15 May 2026.

## Tally

Claims checked: about 110. Confirmed: about 95. Wrong or outdated: 1 (M1). Misleading: 1 (M2). Omission: 1 (S1). Could not verify: about 12.
