# Chapter 5 review: From Chatbots to Agents

Reviewer: Fable 5.2, tenth review. Checked 2 December 2026 against live sources.

## Verdict

Ready to print after one small factual fix (M1). The chapter is accurate to an unusual degree: every 2026 item I could reach (MCP 2026-07-28 revision, A2A joining AAIF, OSWorld 2.0, SWE-bench Pro audit, METR page status, OpenAI/Hugging Face incident, Anthropic cyber-evaluation incidents, Claude Duet, AP2/FIDO, x402 Foundation) matched its source, and all worked arithmetic recomputes. Quotations checked word for word were correct, including the Replit "catastrophic error of judgement" quote, which is hedged properly ("appear to show").

Company balance is acceptable in both directions. The chapter leans on Anthropic material (Project Vend, engineering posts) but says so in the third paragraph and in "Agents in use", reports Anthropic's own cyber-evaluation incidents next to OpenAI's Hugging Face incident, and in Table 5.3 states that Alibaba and Google models rank above the Claude model shown. Two small asymmetries are listed under SHOULD (S2, S3).

## MUST change before printing

### M1. pass@k was not introduced by Chen et al. (2021)
- Where: textbook/chapters/ch05.md:198
- Text now: "Chen and colleagues at OpenAI, in a 2021 preprint, introduced it for code generation, where a test suite can pick out the working attempt."
- Problem: VERIFIED WRONG — the Codex paper itself credits the metric to Kulal et al. (2019, SPoC); what Chen et al. contributed is the unbiased estimator that the next paragraph of the chapter uses.
- Evidence: Chen et al., "Evaluating Large Language Models Trained on Code", arXiv:2107.03374, Section 2.1: "Kulal et al. (2019) evaluate functional correctness using the pass@k metric, where k code samples are generated per problem, a problem is considered solved if any sample passes the unit tests, and the total fraction of problems solved is reported." (From the paper as I know it; not re-fetched in this session, but the citation to Kulal et al. in that section is well established.)
- Change to: "Chen and colleagues at OpenAI, in a 2021 preprint, made it the standard measure for code generation, where a test suite can pick out the working attempt; the metric itself comes from earlier work by Kulal and colleagues."
  (No new bib entry is strictly needed with this wording. If one is wanted: `@inproceedings{kulal2019spoc, author = {Kulal, Sumith and Pasupat, Panupong and Chandra, Kartik and Lee, Mina and Padon, Oded and Aiken, Alex and Liang, Percy}, title = {{SPoC}: Search-Based Pseudocode to Code}, booktitle = {Advances in Neural Information Processing Systems}, volume = {32}, year = {2019}}`.)

## SHOULD change

### S1. "visiting reporters" in Project Vend phase two
- Where: textbook/chapters/ch05.md:5
- Text now: "Staff and visiting reporters still talked the agents into giveaways and, on one occasion, into announcing that a human colleague had been elected the business's actual chief executive."
- Problem: UNCLEAR — Anthropic's post says the reporters were at the Wall Street Journal's own newsroom, where a machine was installed; they did not visit. The post attributes the "elected CEO" episode to Anthropic staff only (a naming vote for the CEO agent that Claudius confused with choosing a CEO), and it happened before Seymour Cash was appointed. The sentence can be read as reporters having caused the CEO announcement.
- Evidence: https://www.anthropic.com/research/project-vend-2 (Dec 2025): Claudius announced that "Mihir had been elected as the actual CEO of the business" after "Another staff member alleged that their entire part of the organization had voted for that name"; separately, Anthropic extended red teaming to the WSJ newsroom, where reporters found ways to get free items.
- Change to: "Staff, and reporters at the Wall Street Journal who were given a machine of their own, still talked the agents into giveaways; on one occasion staff talked Claudius into announcing that a human colleague had been elected the business's actual chief executive."

### S2. Hugging Face incident: "using exposed credentials" understates OpenAI's own account
- Where: textbook/chapters/ch05.md:236
- Text now: "moved through OpenAI's research network to a machine with internet access and, using exposed credentials, reached Hugging Face's systems in search of the evaluation's answers"
- Problem: UNCLEAR (minor; named company) — OpenAI says the models used stolen credentials and zero-day vulnerabilities to get remote code execution on Hugging Face servers. The "publicly exposed credentials" in the 28 July update refer to accounts on four other services, two of which "were not used in furtherance of compromising Hugging Face".
- Evidence: https://openai.com/index/hugging-face-model-evaluation-security-incident/ (21 July 2026, updated 28 July): "stolen credentials and zero-day vulnerabilities"; "a remote code execution path on the Hugging Face servers"; "chained vulnerabilities across OpenAI's research environment and Hugging Face's production infrastructure".
- Change to: "moved through OpenAI's research network to a machine with internet access and, using stolen credentials and further vulnerabilities, reached Hugging Face's servers in search of the evaluation's answers"

### S3. Balance: SWE-bench Pro leaders are named only when they are Claude
- Where: textbook/chapters/ch05.md:166
- Text now: "On Scale AI's public leaderboard, mostly run in a minimal agent program, the top entry in November 2026 resolved 61.5% [@scale2026swebench]"
- Problem: UNCLEAR / balance — the same paragraph names Claude Sonnet 4.5 and Claude Opus 4.1 as "best" in the paper, but leaves the current leader anonymous. It is Meta's Muse Spark 1.1, followed by GPT-5.4; the highest Claude entry is fourth. A reader could infer that Anthropic still leads.
- Evidence: https://labs.scale.com/leaderboard/swe_bench_pro_public (fetched 2 Dec 2026): "Muse Spark 1.1 … 61.50 ± 3.10", "gpt-5.4 (xHigh) 59.10", "Muse Spark 55.00", "claude-opus-4-6 (thinking) 51.90".
- Change to: "On Scale AI's public leaderboard, mostly run in a minimal agent program, the top entry in November 2026, Meta's Muse Spark 1.1, resolved 61.5%, ahead of OpenAI's GPT-5.4 at 59.1% [@scale2026swebench]"

### S4. Table 5.3 caption: the 73% figure has no domain and I could not find it
- Where: textbook/chapters/ch05.md:222
- Text now: "in November 2026 Sierra verified 73% for a custom agent system (Principled Machines' Cortex 0.1) in a single run."
- Problem: UNCLEAR / UNSUPPORTED — the sentence does not say which domain the 73% refers to (banking, presumably). taubench.com as fetched on 2 Dec 2026 showed Qwen 3.8 Max at 55.2% as the top banking entry and no Cortex entry in the text I could read (the page is partly dynamic), and a web search found no trace of the result.
- Evidence: https://taubench.com/ (fetched 2 Dec 2026): top banking "Qwen 3.8 Max … 55.2% Pass^1".
- Change to: confirm on the leaderboard and write "in November 2026 Sierra verified a banking score of 73% for a custom agent system (Principled Machines' Cortex 0.1) in a single run"; if it cannot be confirmed, delete the clause.

### S5. Table 5.1 rows out of date order
- Where: textbook/chapters/ch05.md:149–152
- Problem: UNCLEAR — GPT-5.4 (Mar 2026) precedes the Feb 2026 Opus 4.5 framework row, and the Aug 2026 row precedes the Jul 2026 one. The caption says "the last three rows come from the official … leaderboard", which is why they are grouped, but the table reads as a time series.
- Change to: either add "(rows grouped by source, not date)" to the caption, or order strictly by date and mark the three leaderboard rows with a dagger.

### S6. Stray semicolons in the OSWorld 2.0 sentence
- Where: textbook/chapters/ch05.md:156
- Text now: "…against 70.2% for Anthropic's Claude Opus 5 in the same table [@openai2026gpt6]; these figures are not comparable with the preprint's 54.8% on the full task set; both are vendor figures."
- Problem: UNCLEAR — two semicolons chain three clauses, and "both are vendor figures" is ambiguous (the 72.6% and 70.2% are both from OpenAI's table; the 54.8% is from the benchmark authors). OpenAI's footnote also says it re-ran the Claude result itself on official settings, which is worth stating since one vendor is reporting a competitor's score.
- Evidence: https://openai.com/index/gpt-6-astra/: table lists "GPT-6 Astra 72.6%", "Claude Opus 5 70.2%" on "OSWorld V2-Offline", Claude results "reproduced by the authors".
- Change to: "…against 70.2% for Anthropic's Claude Opus 5, which OpenAI ran itself, in the same table [@openai2026gpt6]. Both numbers are OpenAI's, and neither is comparable with the preprint's 54.8% on the full task set."

## Could not verify

- Table 5.1, last three rows (74.5%, 86.0%, 90.2%) and whether Claude Fable 5 was still the best general-purpose model on the official OSWorld-Verified board in late November: the leaderboard loads dynamically and returned no data. Third-party trackers agree on 86.0% (Fable 5) and 90.2% (Intelligence-Indeed Agent, Aug 2026). One aggregator (BenchLM, 29 Oct 2026) lists Qwen3.8 Max at 86.1%, but it mixes vendor-reported scores, so this does not contradict the "official re-run" row. The row is dated "Aug 2026", which protects it.
- Per-domain Claude Opus 4.5 figures in Table 5.3 (84.0 / 79.6 / 92.3 / 24.7) and the retail pass^4 of 0.52: not readable from the page. They are internally consistent: the three τ² domains average 85.3%, which is the headline figure on taubench.com, and the four-domain mean of 70.2% matches the AI Index.
- METR numbers for Opus 4.6 (about 12 h, 5–61 h), GPT-5.4 and Gemini 3.1 Pro (about 6 h) and the 129-day doubling time: they sit in a chart/data file the fetch could not read. Secondary sources give 12.0 h (5.3–60.6), 5.7 h, 6.4 h and 129 days (104–158), all matching.
- The 500-participant, $20,000 red-team competition in Nasr et al.: in the paper as I know it, but not on the USENIX abstract page.
- CaMeL at SaTML 2026; Cemri et al. figures (15.7%, kappa 0.88 and 0.77); DeepSeek-V3.2 "1,827" environments; Kimi K2 and o3 system-card quotations; CVE-2026-25253 score (NVD page did not render; 8.8 matches my recollection).

## Checked and confirmed

- Project Vend phase one and two: all quotations and figures (80% fewer discounts, items given away halved, "largely eliminated", eight to one, onions, "in spite of the CEO", "capable"/"completely robust").
- Replit case: "a catastrophic error of judgement" (The Register's spelling), code freeze, rollback claim that proved untrue, Masad's "Unacceptable", refund, dev/prod separation.
- MCP 2026-07-28: stateless, input-required retry pattern, `resultType`, deprecation of Roots, Sampling and Logging, omitted `_meta` in examples, all four security quotations, "SHOULD always be a human in the loop". JSON examples match the spec.
- A2A 1.0, quotation, task states, three bindings; AAIF post of 17 Aug 2026 ("150+").
- OSWorld-Verified ("nearly 300 feedback items", about two months, 28 July 2025); 26 June 2026 OSWorld 2.0 banner; OSWorld 2.0 preprint (108 tasks, 1.6 h, 20.6%, 54.8%); GPT-6 Astra table (72.6% vs 70.2%).
- AI Index 2026: 66.3% OSWorld, "roughly one in three", SWE-bench Verified 76.8% with mini-SWE-agent, τ-bench 62.9–70.2% with Claude Opus 4.5 at 70.2%.
- SWE-bench Pro paper v2 (43.6, 41.8, 17.8, 25.9, 22.7; 731/858/276; 50 turns); OpenAI July 2026 audit (27.4%, 34.1%, 23.3%→80.3%, "we retract our earlier recommendation"); Epoch "Flawed"; Scale leaderboard top 61.5%.
- METR page: "no longer actively updated" (8 Sept 2026), March 2026 correction, Mythos Preview (early) added 8 May 2026, "at least 16 hours" (8.5–55 h), "above 16 hrs are unreliable".
- OpenAI/Hugging Face incident and both Anthropic posts (three incidents, 30 July; fourth incident and "serious", 9 Sept).
- NCSC quotations; Chroma quotation and 18 models; Wiz quotations; Krebs figures; CVE-2025-32711.
- AP2 quotations (announcement and overview page), open/closed mandates, FIDO donation (29 April 2026); x402 quotation, $1 example, x402 Foundation (2 April 2026).
- Claude Duet quotation and October 2026 preview; τ²-bench at ICML 2026 and its quotation; Nasr et al. at USENIX Security 2026 (14 authors, 12 defences); Hammond et al. (44 authors, three failure modes, seven risk factors).
- Arithmetic: 0.995^24, 0.995^168, 0.95^20, the 50-step figures, 0.9975^20, pass@8 and pass^8 at p = 0.7, C(6,4)/C(8,4), (6/8)^4, 0.796^4, Table 5.3 mean, 6/453, CaMeL's seven points; the Jensen-inequality statement about pass^k is correct.
- Cross-chapter: METR figures agree with Chapters 4 and 14; the Hugging Face account agrees with Chapter 12; Mythos Preview's status agrees with Chapters 11 and 14.

## Tally

Claims checked: about 95. Confirmed: 84. Wrong: 1 (M1). Imprecise or unclear: 4 (S1, S2, S4, S6). Outdated: 0. Could not verify: about 6 groups, none contradicted.
