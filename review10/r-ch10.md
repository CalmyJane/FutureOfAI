# Chapter 10 (Education, Health and Everyday Life): tenth review

Reviewed 2 December 2026 against `textbook/chapters/ch10.md` and `textbook/bib/ch10.bib`.

## Verdict

Ready to print after one fix. The closing "lesson" of the Epic Sepsis Model case study says something the 2026 paper it cites contradicts, to the disadvantage of a named company. Everything else I could check is accurate, including all arithmetic and the 2026 legal material.

**Balance between companies.** Mostly fair, and self-critical where it should be: the Anthropic consent screen of August 2025 is described unflatteringly (toggle preset to "on" under a prominent "Accept" button). The one place that leans against a competitor is the paragraph on state lawsuits against OpenAI, which gives the allegations of eleven states and no reply from the company (S1). Chapter 12 quotes OpenAI's answer to the California suit, so the omission here is uneven.

## MUST change before printing

### M1. The Epic case study's "lesson" is contradicted by its own 2026 source
- Where: textbook/chapters/ch10.md:126
- Text now: "The lesson that holds across both is the gap between a vendor's claims and independent results. A model can pass external validation and still impose a high cost in staff attention; whether its alerts improve care is a further question that only an impact trial can answer."
- Problem: VERIFIED WRONG and unfair to a named company — the 2021 study found a gap (AUC 0.63 against Epic's 0.76 to 0.83). The 2026 study found the opposite for the updated model: its results matched Epic's own figures. Saying the gap "holds across both" misstates the second paper.
- Evidence: Wong et al., *JAMA Network Open* 2026, https://jamanetwork.com/journals/jamanetworkopen/fullarticle/10.1001/jamanetworkopen.2026.0181 — the encounter-level AUROC of 0.82 to 0.92 "is consistent with the performance independently reported by Epic Systems (AUROC, 0.83-0.86)". Conclusion: "found improved model discrimination but high variability across institutions."
- Change to: "The first evaluation showed a wide gap between a vendor's claims and independent results. In the second, the updated model's discrimination was in line with the figures Epic had reported, but performance still varied between hospitals. The lesson that holds across both is that a model has to be checked where it is used. A model can pass external validation and still impose a high cost in staff attention; whether its alerts improve care is a further question that only an impact trial can answer."

## SHOULD change

### S1. Eleven state suits against OpenAI, with no response from the company
- Where: textbook/chapters/ch10.md:163
- Text now: "alleging that ChatGPT harmed children and that the company misled the public about its safety (California's separate suit ..."
- Problem: LEGALLY SENSITIVE (mild) / balance — the count is right (eight states in October, plus Florida, Texas and Oregon), and "alleging" is used, but a book written by a competitor's models should give the defendant's position and say that nothing has been decided.
- Evidence: coverage of the Oregon filing (17 November 2026), as summarised in search results: OpenAI's spokesperson said the company is committed to working with experts and building more safeguards; no court has ruled. I did not capture the exact words, so take the quotation from the cited OPB article.
- Change to: add after "about its safety": "; OpenAI says it is continuing to add safeguards for younger users, and no court had ruled on any of the suits by late November 2026"

### S2. Cross-reference for California's suit points to the wrong section
- Where: textbook/chapters/ch10.md:163
- Text now: "(California's separate suit of 16 November concerns AI agents; see Section 11.6)"
- Problem: INCONSISTENT — Section 11.6 describes the agent incidents but never mentions the lawsuit. The suit is discussed in Section 12.2 (ch12.md:100).
- Evidence: ch12.md:100, "In November California's attorney general sued OpenAI, alleging among other things that it had lost control of test agents at least 80 times."
- Change to: "(California's separate suit of 16 November concerns AI agents; see Section 12.2)"

### S3. "A few months earlier" is about nine months
- Where: textbook/chapters/ch10.md:5
- Text now: "A few months earlier, in autumn 2023,"
- Problem: UNCLEAR — the Nigerian programme ran in June and July 2024, so autumn 2023 is eight to nine months before.
- Change to: "The previous autumn, in 2023,"

### S4. MASAI final analysis: 105,934 is the number randomised, not analysed
- Where: textbook/chapters/ch10.md:117
- Text now: "The final results, covering 105,934 women followed for two years"
- Problem: INCONSISTENT (minor) — the rates quoted (1.55 and 1.76 per 1,000) are 82 of 53,043 and 93 of 52,872, which sum to 105,915.
- Evidence: AJMC summary of the *Lancet* paper, 29 January 2026 (https://ajmc.com/view/ai-supported-mammography-caught-more-cancers-during-screening), reports 105,915 women screened between 12 April 2021 and 7 December 2022; arm sizes from a second summary in search results. I could not open the *Lancet* paper itself.
- Change to: "The final results, covering 105,915 women followed for two years"

## Could not verify

- **AMIE in *The Lancet* (line 135).** The arXiv preprint (2603.08448) confirms 100 patients, real-time supervision and no stops under predefined criteria; a search summary confirms 98 attended. Not confirmed from here: publication on 8 October 2026, "one hallucination", "five conversations", Alphabet funding.
- **Liu et al. (line 54).** Confirmed as IZA Discussion Paper 18989 (October 2026) with 2,379 students, 30 instructors, −0.37 SD and −0.90 SD. The bib's EdWorkingPaper number 26-1598 and the 15% take-up figure were not checked.
- **New York Article 48.** Signing date, effective date, content and the $25,000 penalty are confirmed (Holland & Knight). "Chapter 368 of 2026" in Table 10.3 is not confirmed by any source I found.
- **California SB 1119.** Law firms disagree on timing: ZwillGen says "most of the new obligations coming into force July 1, 2027" (as the table has it); Fenwick says "Most provisions take effect January 1, 2027". "Annual" risk assessment follows the Governor's office ("annual risk assessments"); ZwillGen and Fenwick describe it as required before release of a new or modified chatbot. The bill text returned 403. Penalties and the under-16 toy ban are confirmed.
- Not opened: De Simone cost figures ($48, $9), Kestin's 142 and 174, Henkel's attrition counts, Folk and Dunn, Zhang et al., Turkle (2026), the FDA discussion paper, the two CHI 2026 studies, the ETS papers, King et al.'s "four appeared to include children's chats", the Tribunal of Rome note.
- FDA list: the total of 1,614 is confirmed by a secondary source and the FDA page's "over 1,600 ... as of September 2026"; the radiology count of 1,230 and the pathway split were not recounted from the spreadsheet.

## Checked and confirmed

- Arithmetic: 0.3 SD to the 62nd percentile and 0.63 SD to the 74th; 334 of 671 and 235 of 657; 0.37 / 0.15 = 2.5; Table 10.2 sums and shares (96.2%, 2.5%, 1.3%); 1,230 / 1,614 = 76%; 6 to 335 is more than fiftyfold; 98.5% specificity on 10,000 gives 150; 0.15% of 800 million is 1.2 million.
- Tutoring literature: Bloom, VanLehn (0.79, 0.76), Kulik (50 evaluations, 0.66), Nickow (0.288), Kraft (747 trials, median 0.10), Cheung and Slavin (645 studies).
- Bastani et al. (48%, 127%, −17%, 57 problems, 51%); Fan (117); Stadler (91); Kosmyna (54, 18); the three "learning modes" and their dates.
- Pew teens (1,458; 25 September to 9 October 2025; 54%, 10%, 12%, 16%); HEPI 2026 from the report PDF (1,054; December 2025; 94%; 3% in 2024 to 12%; 65%).
- New York City moratorium (2 September 2026, one year, through eighth grade, companion chatbots banned in all grades).
- Liang et al.; OpenAI classifier withdrawn July 2023; AI Act Article 5(1)(f) and Annex III(3); amended dates of 2 December 2027 and 2 August 2028, consistent with Chapter 13.
- Liu 2019, Takita, Plana, Han; MASAI interim (80,033; 6.1 against 5.1; 44.3%) and final rates, ratio and sensitivity; Eisemann; Epic 2021 figures; Wong 2026 (227,091 encounters, four systems, AUROC 0.82 to 0.92, PPV 0.13 to 0.26).
- Goh 2024 and 2025; Vaccaro; AMIE simulation studies; Penda Health trial (103 clinical officers, 9,691 patients, 2.2% against 2.0%, 0.77 (0.55 to 1.08)); UCLA scribe trial.
- Common Sense survey; Fang and Phang; Therabot; OpenAI's October 2025 figures; Character.AI and Google settling five suits; FTC 6(b) orders; Character.AI's under-18 change.
- SB 243; Holland & Knight on New York; Illinois, Nevada, Utah; BetterHelp; Replika (€5 million); Character Technologies (€158,000, decision of 3 July 2026).
- California's suit of 16 November 2026 does concern AI agents; Texas suit of 23 October 2026 does concern minors.
- ChatGPT Health; Bean et al.; Anthropic August 2025 change; NYT preservation order and its end on 26 September 2025; Carlini; Mireshghallah; WHO; NLLB; Willett; Card.
- Other cross-references (Chapters 3, 8, 9, 11, 13; Sections 10.5, 13.6; Table 13.1) point where the text says.

## Tally

About 110 claims checked: 95 confirmed, 1 wrong (M1), 0 outdated, 3 minor inaccuracies or inconsistencies (S2 to S4), about 11 not verifiable from here.
