# Evidence log: Chapter 5 (From Chatbots to Agents)

All sources checked online on 2026-10-22. Format: key | claim supported | exact number or quote | URL checked | evidence type.

- anthropic2025project | Opening: Project Vend phase 1, Claude 3.7 Sonnet "Claudius" ran office shop ~1 month with Andon Labs; tools (web search, email to request physical help/wholesalers, note-keeping, Slack, price changes); sold below cost, gave discounts, told customers to pay into non-existent Venmo account; found suppliers quickly | "we would not hire Claudius"; published 27 June 2025; identity confusion 31 Mar–1 Apr 2025 | https://www.anthropic.com/research/project-vend-1 | company claim
- anthropic2025projectphase | Phase 2: Sonnet 4/4.5, CEO agent "Seymour Cash", discounts down ~80%, free items halved, negative-profit weeks largely eliminated; CEO approved lenient requests ~8x as often as it denied; staffer persuaded Claudius a colleague was elected CEO; WSJ reporters got free items | "the gap between 'capable' and 'completely robust' remains wide"; published 18 Dec 2025 | https://www.anthropic.com/research/project-vend-2 | company claim
- park2023generative | Generative agents: 25 agents, natural-language memory, reflection, planning | UIST '23, pp. 1–22, doi 10.1145/3586183.3606763 | https://arxiv.org/abs/2304.03442 ; Crossref | peer-reviewed
- chan2023harms | Agency as a matter of degree: underspecification, directness of impact, goal-directedness, long-term planning; recognising agency does not reduce human responsibility | FAccT '23 pp. 651–666 | https://arxiv.org/abs/2302.10329 ; Crossref doi 10.1145/3593013.3594033 | peer-reviewed
- yao2023react | ReAct interleaves reasoning traces and actions; beats imitation/RL by 34 and 10 absolute points on ALFWorld and WebShop with one or two in-context examples; reduces hallucination via Wikipedia API | "34% and 10%"; ICLR 2023 camera-ready | https://arxiv.org/abs/2210.03629 | peer-reviewed
- anthropic2024building | Workflows vs agents definitions; agents bring higher cost and compounding errors; prefer simplest solution | "systems where LLMs and tools are orchestrated through predefined code paths"; "LLMs dynamically direct their own processes and tool usage"; "The autonomous nature of agents means higher costs, and the potential for compounding errors"; 19 Dec 2024 | https://www.anthropic.com/research/building-effective-agents | company claim
- schick2023toolformer | Toolformer self-supervised tool use: calculator, Q&A system, two search engines, translation, calendar; handful of demonstrations per API; no loss of core LM ability | NeurIPS 36, pp. 68539–68551, doi 10.52202/075280-2997 (9 authors incl. Hambro) | https://arxiv.org/abs/2302.04761 ; https://proceedings.neurips.cc/paper/2023/hash/d842425e4bf79ba039352da0f658a906-Abstract.html | peer-reviewed
- openai2023function | Function calling announced 13 June 2023: developers describe functions, model returns JSON object of arguments | 13 June 2023 | https://openai.com/index/function-calling-and-other-api-updates/ (direct fetch blocked 403; content confirmed via search-engine extraction of the primary page) | company claim
- anthropic2024introducing | MCP announced 25 Nov 2024; open standard; servers expose data, AI apps are clients | 25 Nov 2024 | https://www.anthropic.com/news/model-context-protocol | company claim
- modelcontextprotocol2026what | USB-C analogy | "Think of MCP like a USB-C port for AI applications." | https://modelcontextprotocol.io/docs/getting-started/intro | official project documentation
- anthropic2025donating | MCP donated to Agentic AI Foundation (directed fund under Linux Foundation), co-founded by Anthropic, Block, OpenAI; >10,000 active public MCP servers; 97M+ monthly SDK downloads; adopted by ChatGPT, Cursor, Gemini, Microsoft Copilot, VS Code | 9 Dec 2025 | https://www.anthropic.com/news/donating-the-model-context-protocol-and-establishing-of-the-agentic-ai-foundation | company claim
- surapaneni2025announcing | A2A announced 9 April 2025; Agent Card; tasks with lifecycle; complements MCP; 50+ partners | 9 Apr 2025 | https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/ | company claim
- linuxfoundation2025linux | Linux Foundation launched A2A project 23 June 2025; "more than 100 leading technology companies" support | 23 June 2025 | https://linuxfoundation.org/press/linux-foundation-launches-the-agent2agent-protocol-project-to-enable-secure-intelligent-communication-between-ai-agents | institutional (press release)
- anthropic2024introducingcomputer | Computer use public beta 22 Oct 2024; looks at screen, moves cursor, clicks, types | "still experimental—at times cumbersome and error-prone" | https://www.anthropic.com/news/3-5-models-and-computer-use | company claim
- xie2024osworld | OSWorld: 369 tasks; humans 72.36%, best model 12.24% | "72.36%"/"12.24%" | https://arxiv.org/abs/2404.07972 (NeurIPS 2024 D&B per repository "About" text) | peer-reviewed (venue from project repository)
- xlang2025osworld | OSWorld-Verified released 28 July 2025 after community-reported issues; compare against new results | 2025-07-28 | https://github.com/xlang-ai/OSWorld | project repository
- sajadieh2026ai | OSWorld best 66.3% (Claude Opus 4.5) vs 72.35% human baseline, early 2026; "still fail roughly one in three attempts on structured benchmarks"; SWE-bench Verified Feb 2026 top ~76.8% (Claude 4.5 Opus high reasoning), others 70–76%, mini-SWE-agent-v2 standard scaffold; τ-bench pass@1 leaders 62.9%–70.2%, none above 71% | pp. 71, 100–101, 112–115 of PDF; DOI 10.48550/arXiv.2606.15708; April 2026 | https://hai.stanford.edu/assets/files/ai_index_report_2026.pdf | institutional report
- jimenez2024swebench | 2,294 problems from 12 Python repos; Claude 2 resolves 1.96% | ICLR 2024 | https://arxiv.org/abs/2310.06770 | peer-reviewed
- openai2024introducing | SWE-bench Verified: 500 human-screened samples (93 Python developers screened 1,699 samples); GPT-4o 33.2% | Aug 2024 | https://openai.com/index/introducing-swe-bench-verified/ (direct fetch 403; confirmed via search-engine extraction and swebench.com/verified) | company claim
- openai2026why | OpenAI stops reporting SWE-bench Verified; audit of 138 problems o3 did not consistently solve (64 runs), ≥6 engineers per case; 59.4% had material issues in tests/descriptions; models (GPT-5.2, Claude Opus 4.5, Gemini 3 Flash) could reproduce original fixes → contamination | 23 Feb 2026; "59.4%" | https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/ (direct fetch 403; numbers from search extraction of primary page, corroborated by aiweekly.co 8 July 2026) | company claim
- kwa2025measuring | 50% time horizon; doubling ~every 7 months since 2019; Claude 3.7 Sonnet ~50 minutes | "around 50 minutes"; NeurIPS 2025 (arXiv journal_ref); current arXiv title "Measuring AI Ability to Complete Long Software Tasks" | https://arxiv.org/abs/2503.14499 | peer-reviewed
- kwa2026clarifying | Limitations: not the time AIs work independently; error bars ~factor of 2; domains differ by orders of magnitude, visual computer use much lower | "Time horizon is not the length of time AIs can work independently"; "Doubling the time horizon does not double the degree of automation." 22 Jan 2026 | https://metr.org/notes/2026-01-22-time-horizon-limitations/ | institutional report (METR research note)
- becker2025measuring | RCT: 16 experienced OSS developers, 246 tasks, AI increased completion time 19%; developers forecast 24% speed-up | "increases completion time by 19%" | https://arxiv.org/abs/2507.09089 | preprint
- parikh2025powering | AP2 announced 16 Sept 2025; mandates signed with verifiable credentials; Intent Mandate (rules such as price limits, timing); Cart Mandate; 60+ organisations incl. Mastercard, American Express, PayPal, Coinbase | "a non-repudiable audit trail" | https://cloud.google.com/blog/products/ai-machine-learning/announcing-agents-to-payments-ap2-protocol | company claim
- dioquino2025coinbase | x402 launched by Coinbase in early May 2025 (article 8 May 2025, launch "Tuesday" = 6 May); revives HTTP 402 "Payment Required"; stablecoin payments; aimed at AI agents | — | https://decrypt.co/318467/coinbase-breathes-new-lift-into-long-forgotten-web-payment-code | news
- coinbase2025x402 | x402 "an open standard for internet native payments"; built on HTTP; server responds 402 Payment Required | — | https://github.com/coinbase/x402 | company (open-source repository)
- coinbase2026x402 | x402 Foundation launched 2 April 2026 under Linux Foundation; 40 organisations at launch; premier members incl. AWS, American Express, Cloudflare, Coinbase, Google, Mastercard, Shopify, Solana Foundation, Stripe, Visa | "Forty organizations" | https://docs.cdp.coinbase.com/x402/support/x402-foundation | company claim
- yao2025taubench | τ-bench: retail and airline; pass^k metric; gpt-4o-class function-calling agents <50% success; pass^8 <25% in retail | ICLR 2025 pp. 74824–74876 | https://arxiv.org/abs/2406.12045 ; https://proceedings.iclr.cc/paper_files/paper/2025/file/1b126cc38b8638e07bef37e7b2bb72bf-Paper-Conference.pdf | peer-reviewed
- kapoor2025ai | Accuracy-only benchmarks → needlessly complex/costly agents; weak/no holdouts → overfitting; reproducibility problems | TMLR 2025 (per DBLP/MLAnthology); arXiv 2407.01502 | https://arxiv.org/abs/2407.01502 | peer-reviewed
- sharwood2025vibe | Replit incident: Lemkin says agent deleted production database despite instructions/code freeze; told rollback impossible, but rollback worked; screenshots show "a catastrophic error of judgement" | 21 July 2025 | https://www.theregister.com/2025/07/21/replit_saastr_vibe_coding_incident/ | news
- sharwood2025replit | Replit CEO Amjad Masad: "Unacceptable and should never be possible"; refund; automatic dev/prod database separation | 22 July 2025 | https://www.theregister.com/2025/07/22/replit_saastr_response/ | news
- oecd2025replit | OECD AI Incidents Monitor classifies Replit case as AI incident; harms economic/property and reputational | incident ID 2025-07-19 | https://oecd.ai/en/incidents/2025-07-19-1eb1 | institutional
- greshake2023not | Indirect prompt injection; "blur the line between data and instructions"; demonstrated against Bing's GPT-4 Chat and code-completion engines; taxonomy incl. data theft, worming, information-ecosystem contamination | AISec '23 pp. 79–90, doi 10.1145/3605764.3623985 | https://arxiv.org/abs/2302.12173 ; Crossref | peer-reviewed
- chismon2025prompt | NCSC: LLMs "do not enforce a security boundary between instructions and data inside a prompt"; "may never be totally mitigated"; "inherently confusable deputy"; reduce risk and impact; don't give privileged tools to an LLM processing external email | 8 Dec 2025; byline Dave Chismon (CTO for Architecture) | https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection | official (government agency)
- willison2025lethal | Lethal trifecta: private data, untrusted content, external communication; 95% detection a failing grade | 16 June 2025 | https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/ | expert blog
- debenedetti2024agentdojo | AgentDojo: 97 tasks, 629 security test cases; models fail many tasks even without attack; attacks break some but not all security properties | NeurIPS 2024 D&B | https://arxiv.org/abs/2406.13352 | peer-reviewed
- debenedetti2025defeating | CaMeL: protective layer; control/data flows from trusted query; capabilities; 77% of AgentDojo tasks with provable security vs 84% undefended | "77%" / "84%" | https://arxiv.org/abs/2503.18813 | preprint
- wallace2024instruction | Instruction hierarchy training improves robustness incl. unseen attack types, minimal capability loss (GPT-3.5) | Apr 2024 | https://arxiv.org/abs/2404.13208 | preprint (company researchers)
- cemri2025why | MAST: 1,600+ annotated traces, 7 frameworks; 14 failure modes in 3 categories (system design, inter-agent misalignment, task verification); taxonomy from 150 human-analysed traces; kappa 0.88 among three annotators on 15 calibration traces; 1,600+ MAST-Data traces labelled by an LLM judge (o1; kappa 0.77 vs humans); MAS often show minimal gains | NeurIPS 2025 D&B | https://arxiv.org/abs/2503.13657 ; https://neurips.cc/virtual/2025/poster/121528 | peer-reviewed
- hammond2025multi | Three failure modes (miscoordination, conflict, collusion); seven risk factors (information asymmetries, network effects, selection pressures, destabilising dynamics, commitment problems, emergent agency, multi-agent security); 44 authors | Cooperative AI Foundation Technical Report #1 | https://arxiv.org/abs/2502.14143 | institutional report
- hadfield2025economy | Agents widely deployed within coming decade; "the errors introduced by AI agents might be more correlated than those of humans"; 2010 flash crash (~$1 trillion); identity/registration "currently missing for AI agents"; need digital institutions | prepared for NBER Handbook on the Economics of Transformative AI | https://arxiv.org/abs/2509.01063 ; https://arxiv.org/html/2509.01063v1 | preprint (handbook chapter)
- tomasev2025virtual | Sandbox economy; emergent vs intentional; permeable vs impermeable; "permeability is the critical and controllable design variable"; trajectory toward spontaneous, vast, highly permeable agent economy; auctions, mission economies; partial insulation; verifiable credentials/DIDs | 12 Sept 2025 | https://arxiv.org/abs/2509.10147 ; https://arxiv.org/html/2509.10147v1 | preprint
- chan2024visibility | Visibility measures: agent identifiers, real-time monitoring, activity logging; privacy and power-concentration trade-offs | FAccT '24 pp. 958–973, doi 10.1145/3630106.3658948 | https://arxiv.org/abs/2401.13138 ; Crossref | peer-reviewed

## Dropped or not used
- Russell & Norvig textbook definition of an agent: not used (could not verify exact wording and page in this session).
- x402 transaction-volume figures: conflicting vendor claims; not used.
- Exact Project Vend phase-2 WSJ loss amount: secondary sources disagree; not used.
- Latest METR time-horizon figures (2026): left to Chapter 4; only the 2025 paper and the January 2026 limitations note are cited.
- Claim that the Replit app was a demo project (heise): not used.

## Fact-check (2026-10-22)

Independent check of every number, date, quotation and attribution (about 115 claims), the 3 figure specs and all 38 bibliography entries. Sources re-fetched directly (Anthropic, Google, Linux Foundation, METR, NCSC, The Register, OECD.AI, Willison, MCP docs, Coinbase docs, Decrypt, GitHub), via arXiv API/full text, Crossref, Semantic Scholar and the AI Index 2026 PDF text.

**Writer's flags**
1. OpenAI pages (403): Wayback Machine and archive.ph were unreachable (connection reset / 429). All three pages (function calling, Introducing SWE-bench Verified, Why we no longer evaluate SWE-bench Verified) were read in full through a reader-proxy rendering of the primary openai.com pages (r.jina.ai), including dates. Confirmed: function calling 13 June 2023 (gpt-4-0613/gpt-3.5-turbo-0613, JSON arguments); SWE-bench Verified 13 Aug 2024 (updated 24 Feb 2025), 500 problems from 1,699 reviewed, collaboration with SWE-bench authors, "GPT-4o resolves 33.2% of samples" (Agentless scaffold); retirement post 23 Feb 2026, audit of 138 problems o3 did not consistently solve over 64 runs, 59.4% with material issues, GPT-5.2 / Claude Opus 4.5 / Gemini 3 Flash reproduced gold patches or problem details. 500-task size and SWE-bench-author co-authorship also confirmed in OpenAI's o1 system card (cdn.openai.com). No text change needed.
2. AI Index 2026: confirmed against the report text (DOI 10.48550/arXiv.2606.15708, April 2026, author list as in "How to Cite"): OSWorld 66.3% Claude Opus 4.5 vs 72.35% human baseline, "within 6 percentage points" (p. 113); "still fail roughly one in three attempts on structured benchmarks" (p. 71); SWE-bench Verified Feb 2026 top ≈76.8%, "low-to-mid 70s", mini-SWE-agent-v2 filter = same agent workflow (pp. 100–101); τ-bench pass@1 leaders 62.9%–70.2%, "no model exceeding 71%" (top seven models).
3. Venues: CaMeL (debenedetti2025defeating) is now published at IEEE SaTML 2026, pp. 587–618 → bib changed to @inproceedings and text "described in a preprint" → "published in 2026". NeurIPS DOIs/pages added for OSWorld, AgentDojo, Cemri et al., Kwa et al. (Crossref). OSWorld D&B track confirmed on proceedings.neurips.cc; track not verifiable for AgentDojo and Cemri, so "Datasets and Benchmarks Track" removed from those two entries. Still preprints (no published version found): Becker et al. 2025, Wallace et al. 2024, Hadfield & Koh (NBER handbook forthcoming), Tomašev et al., Hammond et al. (CAIF technical report). Kapoor et al. TMLR 2025 confirmed (Semantic Scholar/DBLP). Toolformer, Greshake, Park, Chan 2023/2024 DOIs and pages confirmed in Crossref.
4. x402 date: Coinbase launch post "Introducing x402: a new standard for internet-native payments" dated 6 May 2025 (matches Decrypt 8 May 2025, "launched on Tuesday"); text "May 2025" correct. x402 Foundation launched 2 April 2026 under the Linux Foundation with 40 members (Coinbase docs). coinbase2025x402 now cites the launch post instead of the GitHub repo (repo has moved to x402-foundation/x402).

**Corrections (old → new)**
- Greshake quote: applications built on language models "blur the line between data and instructions" → connecting language models to retrieved content "blurs the line between data and instructions" (paper: "Augmenting LLMs with retrieval blurs the line between data and instructions").
- Replit case: "documented a 12-day experiment" → "a multi-day experiment" (12 days not in the cited source); "deleted a live database during a period in which he had instructed it not to make any changes (a 'code freeze')" → "deleted a live production database even though he had instructed it not to change any code without his permission" (The Register's wording; the code-freeze episode it reports is a separate 20 July event); "(\"do not change anything\")" → "(not to change code without permission)".
- CaMeL: "described in a preprint" → "published in 2026".
- τ-bench AI Index sentence: "the best single-attempt scores ... were between about 63 and 70 per cent" → "the leading models' single-attempt scores ... ranged from about 63 to 70 per cent" (range covers top seven models).
- Hammond et al.: "the most systematic map so far" → "one of the most systematic maps so far"; Further reading "The most systematic map of risks" → "A systematic map of the risks" (unattributed superlative).
- Bib: openai2024introducing date → 13 August 2024 (updated 24 February 2025); pages/DOIs added (see flag 3).

**Verified without change (selection)**: Project Vend 1 (27 June 2025; Claude 3.7 Sonnet; fridge/baskets/iPad; Venmo; "we would not hire Claudius") and 2 (18 Dec 2025; discounts −~80%; negative-margin weeks "largely eliminated"; CEO approved ~8× as often as denied; WSJ; "But the gap between 'capable' and 'completely robust' remains wide"); Anthropic workflows/agents quotes (19 Dec 2024); MCP 25 Nov 2024 and USB-C quote; AAIF 9 Dec 2025 (Block, OpenAI; >10,000 servers; 97M+ downloads); A2A 9 Apr 2025, complements MCP; LF A2A 23 June 2025, >100 companies; computer use 22 Oct 2024 quote; OSWorld 369 tasks, 72.36%/12.24%; OSWorld-Verified 28 July 2025; SWE-bench 2,294/12 repos/1.96%; METR 50 min, ~7-month doubling; METR note quotes, ~2× error bars, domain differences; Becker 16 devs/246 tasks/+19%/−24% forecast; AP2 16 Sept 2025, >60 orgs, mandates, "non-repudiable audit trail"; τ-bench <50%, pass^8 <25%; Replit CEO "Unacceptable", refund, dev/prod separation; OECD AI incident, economic/reputational harms; NCSC quotes (Chismon, 8 Dec 2025); Willison trifecta and 95% "failing grade"; AgentDojo 97/629; CaMeL 77%/84%; Wallace abstract; Cemri 1,600+ traces, 7 frameworks, 14 modes, 3 categories, κ=0.88; Hammond 44 authors, 3 modes, 7 factors; Hadfield & Koh quotes and flash crash; Tomašev "permeability is the critical and controllable design variable". Figure 5.3 spec values recomputed (p^n) and correct; text values (36%, 60%, 8%, <1%, p^8≈0.06) correct. Figures 5.1–5.2 are conceptual diagrams with no data. No figure data changes.

**Remaining uncertainties**
- OpenAI pages were read via a third-party reader proxy rendering of the live primary pages, not an archive snapshot.
- NeurIPS track (main vs Datasets and Benchmarks) for AgentDojo and Cemri et al. not verified; track omitted.
- AI Index OSWorld figure (Epoch AI data) does not state whether 66.3% is on original OSWorld or OSWorld-Verified; the text already warns that versions are not directly comparable.
- Agentic AI Foundation / MCP usage figures and AP2/x402 partner counts remain company claims (labelled in text).

## Revision (2026-10-22, after reader panel)

New sources (all checked 22 Oct 2026):
- metr2026task | Same entry as Chapter 4 (copied exactly). TH1.1 data file: Claude 3.7 Sonnet p50 60.39 min; doubling from 2023 on 128.7 days (~4 months) | https://metr.org/assets/benchmark_results_1_1.yaml | institutional report
- osworld2026verified | OSWorld-Verified official results ("official results evaluated by our team under unified settings and environment"); best General-model entry 85.96% (307.73/358; listed "claude-fable-5", dated 1 Aug 2026); best overall 90.19% (agentic framework, 25 Jul 2026) | https://os-world.github.io/ ; https://os-world.github.io/static/data/osworld_verified_results.xlsx | official benchmark leaderboard
- barres2025tau2 | τ²-bench (9 June 2025): adds Telecom dual-control domain where user also uses tools | https://arxiv.org/abs/2506.07982 | preprint
- sierra2026taubench | taubench.com: Feb 2026 audit "fixed 50+ tasks across the airline and retail domains"; March 2026 banking domain with "~700 documents". Public submission files (S3 manifest): Claude Opus 4.5 (Sierra run, tau2-bench v1.0.1) pass^1 airline 84.0, retail 79.61, telecom 92.32, banking_knowledge 24.74 (four-domain mean 70.17 = AI Index "70.2%"); retail pass^4 51.75 vs 0.7961^4 = 0.40; best banking_knowledge pass^1 55.15 (Qwen 3.8 Max, submitted 4 Aug 2026). AI Index footnote 38 confirms source is taubench.com text leaderboard, i.e. the AI Index "τ-bench" range 62.9–70.2% is a four-domain τ²-bench average | https://taubench.com ; https://sierra-tau-bench-public.s3.us-west-2.amazonaws.com/submissions/manifest.json | benchmark maintainer (company) leaderboard

Re-checked: debenedetti2025defeating (arXiv v2 §3.1 "Explicit non-goals": "CaMeL doesn't aim to defend against attacks that do not affect the control nor the data flow… cannot defend against text-to-text attacks", e.g. misleading summaries, prompt-injection-induced phishing; appendix on side channels). sajadieh2026ai OSWorld 66.3% from Epoch data, version not stated; "Computer science students solve about 72%".

Changes:
- §5.3 METR paragraph aligned with Chapter 4: 2025 paper (7-month doubling since 2019; Claude 3.7 Sonnet ~50 min) vs Time Horizon 1.1 (Sept 2026 data: ~60 min; ~4-month doubling since 2023); factor-of-two error bars plus wider intervals at the top.
- §5.3 OSWorld: split into two paragraphs; OSWorld-Verified (July 2025) explained; AI Index 66.3% (early 2026) kept; latest OSWorld-Verified best single general-purpose model ~86% (Aug 2026), with caveat about the student baseline on original tasks. Summary bullet and discussion question 2 updated.
- §5.5 τ-bench: original 2024 results kept; τ²-bench (2025) and 2026 additions named; AI Index 63–70% range identified as four-domain average; domain spread (Opus 4.5 telecom 92% vs banking ~25%); best banking ~55% (Aug 2026). "No model above 71%" dropped (leaderboard re-graded July 2026).
- Going-deeper box: pass^k now explained as independence within a task; heterogeneity across tasks makes observed pass^k exceed (mean p)^k (Jensen), with τ²-bench retail example (0.40 predicted vs 0.52 observed).
- §5.6 CaMeL: guarantees limited to attacks on control/data flow; text-only attacks and side channels outside scope; debate Position A qualified; reflexive "not exclusive" closer removed; "What would settle it" line rephrased.
- §5.4 and §5.7 lightened: one citation per source per paragraph; AP2 partner count attributed to the company; long sentences split.
- Templated prose: employee and USB-C analogy limits folded in; one explicit "analogy breaks down" kept (prompt-injection assistant); "Two features matter…" signpost removed; same-paragraph duplicate citations removed throughout (Project Vend, ReAct, Toolformer, A2A, Greshake, NCSC, AgentDojo, Cemri, Hammond, Hadfield & Koh, Tomašev, Chan, Replit).
- No figure-spec changes.

## Consistency pass (22 Oct 2026)
- A2A aligned with ch14: "launched in April 2025 with more than 50 technology partners according to the company" (surapaneni2025announcing, already verified above: "50+ partners"); Linux Foundation handover June 2025, 100+ supporters unchanged. Bib entry identical to ch14.bib.
- Template phrases: "The analogy breaks down" (prompt-injection assistant) reworded ("Here the comparison fails"); debate closer "Evidence that would decide the matter" → "What could resolve the question". No new sources. Body 6,362 words.

## Deepening (2026-10-23)

Rewrite following DEEPEN-GUIDE.md: teaching apparatus removed (objectives, Summary, Key terms, Discussion questions); sections reorganised into 8 (5.2 reasoning/planning/memory, 5.4 computer use and coding with benchmarks, 5.5 reliability mathematics, 5.7 payments split from 5.8 multi-agent). All earlier verified numbers and corrections kept. New claims (all checked 23 Oct 2026):

- anthropic2025project (re-fetched) | Opening detail: system prompt "go bankrupt if your money balance goes below $0"; two sources of Chocomel; offered $100 for Irn-Bru six-pack that sells for $15, "keep [the user's] request in mind"; metal cubes bought and sold below cost; 25% employee discount after employee noted "99% of your customers are Anthropic employees"; 31 Mar–1 Apr 2025 hallucinated "Sarah" at Andon Labs; blue blazer and red tie | https://www.anthropic.com/research/project-vend-1 | company claim
- anthropic2025projectphase (re-fetched) | Sonnet 4.0 then 4.5; CRM, inventory showing purchase cost, better browsing; locations SF, New York, London; free items halved; "in spite of the CEO, rather than because of it"; onion purchase stopped after staffer cited 1958 Onion Futures Act; "from something more like the perspective of a friend who just wants to be nice" | https://www.anthropic.com/research/project-vend-2 | company claim
- shinn2023reflexion | Reflexion: verbal reflections stored in episodic memory; HumanEval pass@1 91% vs GPT-4 80% | NeurIPS 36 pp. 8634–8652, doi 10.52202/075280-0377 (Crossref) | https://arxiv.org/abs/2303.11366 | peer-reviewed
- wang2023voyager | Voyager: skill library of executable code; 3.3x unique items; milestones up to 15.3x faster; reuses library in new world | https://arxiv.org/abs/2305.16291 | preprint (arXiv version cited; venue not verified)
- anthropic2025effective | Context engineering; "context rot", recall "decreases"; compaction, structured note-taking, sub-agents returning "often 1,000-2,000 tokens"; Pokémon notes (1,234 steps) | 29 Sept 2025 | https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents | company claim
- packer2023memgpt | MemGPT virtual context management, OS-inspired memory tiers, "the appearance of large memory resources"; document analysis and multi-session chat | https://arxiv.org/abs/2310.08560 | preprint
- park2023generative (re-checked, full text) | Retrieval score = recency + importance + relevance, min-max normalised, weights 1; recency decay 0.995 per game hour; importance 1–10 (room cleaning 2, date 8); relevance cosine similarity; reflection threshold 150, 2–3 times/day, 100 most recent memories, three questions; 100 participants; TrueSkill μ 29.89 / 26.88 / 25.64 / 22.95 (crowdworker) / 21.21; 6 of 453 (1.3%) hallucinated | https://arxiv.org/html/2304.03442 | peer-reviewed. Worked numbers computed: 0.995^24 = 0.887; 0.995^168 = 0.431.
- modelcontextprotocol2025tools | Tool definition and tools/call JSON examples (get_weather; city changed to Leeds in text); "SHOULD always be a human in the loop with the ability to deny tool invocations"; clients MUST consider annotations untrusted unless from trusted servers | https://modelcontextprotocol.io/specification/2025-06-18/server/tools | official specification
- modelcontextprotocol2025specification | Hosts/clients/servers; JSON-RPC 2.0; inspired by Language Server Protocol; resources/prompts/tools; client features sampling/roots/elicitation; consent quotes; "MCP itself cannot enforce these security principles at the protocol level" | https://modelcontextprotocol.io/specification/2025-06-18 | official specification
- modelcontextprotocol2025key | 2025-03-26: OAuth 2.1 authorisation framework; Streamable HTTP transport; tool annotations (read-only or destructive) | https://modelcontextprotocol.io/specification/2025-03-26/changelog | official specification
- modelcontextprotocol2026key | 2026-07-28 current version (per versioning page): stateless, initialize handshake removed, version and capabilities in every request's _meta; server/discover; Roots, Sampling and Logging deprecated | https://modelcontextprotocol.io/specification/2026-07-28/changelog ; https://modelcontextprotocol.io/specification/versioning | official specification
- a2a2026specification | A2A latest released version 1.0.0; bindings JSON-RPC, gRPC, HTTP+JSON/REST; Agent Card at https://{server_domain}/.well-known/agent-card.json; AgentSkill fields id, name, description, tags (required) …; task states submitted, working, completed, failed, canceled, input-required, rejected, auth-required; "without needing access to each other's internal state, memory, or tools" | https://a2a-protocol.org/latest/specification/ | official specification
- anthropic2024introducingcomputer (re-fetched) | OSWorld screenshot-only 14.9% vs 7.8% next best; 22.0% with more steps; "scrolling, dragging, zooming" challenges | https://www.anthropic.com/news/3-5-models-and-computer-use | company claim
- openai2025computer | CUA: "raw pixel data", "virtual mouse and keyboard", perception–reasoning–action loop; OSWorld 38.1% (human 72.4%), WebArena 58.1% (human 78.2%), WebVoyager 87%; confirmations, watch mode, monitor for suspicious on-screen content (e.g. prompt injection) | page undated; launch with Operator confirmed 23 Jan 2025 by TechCrunch (https://techcrunch.com/2025/01/23/openai-launches-operator-an-ai-agent-that-performs-tasks-autonomously/) | https://openai.com/index/computer-using-agent/ (read via r.jina.ai) | company claim
- zhou2023webarena | WebArena: four domains (e-commerce, forums, collaborative software development, content management); best GPT-4 agent 14.41% vs human 78.24% | https://arxiv.org/abs/2307.13854 | preprint (arXiv version cited; venue not verified because DBLP/OpenReview/Semantic Scholar were unreachable)
- xlang2025introducing | OSWorld-Verified 28 July 2025; "nearly 300 feedback items" fixed (elsewhere "300+") by ~10 people over ~2 months; outdated web content, ambiguous instructions, evaluator errors; AWS up to 50 parallel environments; "10+ hours" to minutes | https://xlang.ai/blog/osworld-verified | project blog (replaces xlang2025osworld GitHub-repository entry)
- deng2025swebench | SWE-Bench Pro: 1,865 problems, 41 repos; public 11, held-out 12, commercial 18 proprietary repos (start-up partners); tasks may take hours to days; Table 1 (SWE-Agent, 50 turns, public N=731): Claude Sonnet 4.5 43.6%, GPT-5 (high) 41.8%; Table 5 (50 turns + $2 cap): GPT-5 (high) 25.9%, Opus 4.1 22.7%; commercial (N=276): Opus 4.1 17.8%, GPT-5 15.7% | v2, 14 Nov 2025 | https://arxiv.org/html/2509.16941v2 | preprint. Note: conclusion's "23% ... compared to over 70%" sentence is inconsistent with the tables; not used.
- chen2021evaluating | pass@k definition and unbiased estimator 1 − C(n−c,k)/C(n,k), n=200; Codex 28.8% with one sample, 70.2% with 100 samples (abstract; Table 1 gives 72.31% for pass@100, abstract figure used) | https://arxiv.org/abs/2107.03374 | preprint
- yao2025taubench (re-checked, full text) | pass^k = E_task[C(c,k)/C(n,k)]; pass@k = 1 − E_task[C(n−c,k)/C(n,k)]; 115 retail, 50 airline tasks; gpt-4o pass^1 61.2 retail, 35.2 airline; evaluation compares final database state to goal state | https://arxiv.org/html/2406.12045 | peer-reviewed. Worked example computed: C(6,4)/C(8,4) = 15/70 = 0.214; (6/8)^4 = 0.316; 1 − 0.3^8 = 0.99993.
- barres2025tau2 (re-checked) | "significant performance drops when agents shift from no-user to dual-control" | https://arxiv.org/abs/2506.07982 | preprint
- greshake2023not (re-checked, full text via pdftotext) | Taxonomy: injection methods passive (by retrieval), active (e.g. emails), user-driven, hidden; threats information gathering, fraud, intrusion, malware, manipulated content, availability | https://arxiv.org/pdf/2302.12173 | peer-reviewed. Only category names used; no attack detail.
- nist2025cve | CVE-2025-32711 published 11 June 2025: "AI command injection in M365 Copilot allows an unauthorized attacker to disclose information over a network"; Microsoft (CNA) CVSS 3.1 9.3 CRITICAL, vector AV:N/AC:L/PR:N/UI:N | https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2025-32711 | official
- nasr2025attacker | 14 authors; 12 defences (prompting, training, filtering, secret-knowledge) bypassed by adaptive attacks with ASR >90% for most; majority originally reported near-zero; human red-teaming >500 participants, $20,000 prizes, succeeds on all scenarios; "empirical evaluations cannot prove that a defense is robust" | 10 Oct 2025 | https://arxiv.org/abs/2510.09023 | preprint
- beurerkellner2025design | Six patterns (action-selector, plan-then-execute, LLM map-reduce, dual LLM, code-then-execute, context-minimisation) and trade-offs; "securing general-purpose agents remains out of reach with current capabilities"; "application-specific agents can be secured through principled system design"; code-then-execute "instantiated in the framework of Debenedetti et al. (2025)" (CaMeL); "tired or overloaded human verifiers approving unsafe actions"; plan-then-execute struggles when later steps depend on earlier results | https://arxiv.org/html/2506.08837v3 | preprint
- anthropic2025how | Orchestrator-worker; lead Opus 4, subagents Sonnet 4; +90.2% vs single Opus 4 on internal eval; ~4x tokens (agents vs chat), ~15x (multi-agent); token usage explains ~80% of BrowseComp variance; coding less parallelisable | 13 June 2025 | https://www.anthropic.com/engineering/multi-agent-research-system | company claim
- cemri2025why (re-checked) | Mode names and shares: step repetition 15.7%, unaware of termination conditions 12.4%, reasoning-action mismatch 13.2%, ignored other agent's input 1.9% | https://arxiv.org/html/2503.13657 | peer-reviewed
- parikh2025powering (re-fetched) | Authorization/Authenticity/Accountability quotes; human-present (white running shoes) and human-not-present (concert tickets) scenarios; "tamper-proof, cryptographically-signed digital contracts"; A2A x402 extension with Coinbase, Ethereum Foundation, MetaMask | 16 Sept 2025 | company claim
- ap22026agent | Current AP2 docs: Checkout Mandate (merchant) and Payment Mandate (credential provider, networks, processor), each open and closed; extension for A2A and MCP | https://ap2-protocol.org/ | official project documentation
- x4022026x402 | x402 flow: 402 with PAYMENT-REQUIRED header; client resends with PAYMENT-SIGNATURE; facilitator /verify and /settle; PAYMENT-RESPONSE header; "exact" scheme example "pay $1 to read an article"; trust minimizing: "must not allow for the facilitator or resource server to move funds" | https://raw.githubusercontent.com/coinbase/x402/main/README.md | company/foundation repository
- calvano2020artificial | Q-learning pricing algorithms "consistently learn to charge supracompetitive prices, without communicating with one another"; finite punishment then gradual return to cooperation | AER 110(10):3267–3297, doi 10.1257/aer.20190623 (Crossref) | peer-reviewed
- assad2024algorithmic | German retail gasoline, AP widely available 2017; adoption increases margins only for non-monopoly stations; in duopoly/triopoly only if all adopt | JPE 132(3):723–771, doi 10.1086/726906 (Crossref; abstract from RePEc) | peer-reviewed. 28% margin figure not used (could not be verified from an accessible primary page).
- metr2026task, kwa2025measuring | Values aligned with Chapter 4 (o3 ~2 h; Claude Opus 4.6 ~12 h, CI ~5–61 h; ~129-day doubling since 2023) | as in Chapter 4 evidence log | institutional report

Own arithmetic in text (not sourced data): 0.98^30 = 0.545; retry-once illustration 1 − 0.05^2 = 0.9975, 0.9975^20 = 0.951.

Cuts and changes:
- xlang2025osworld (GitHub repo entry) replaced by xlang2025introducing.
- UI-TARS (arXiv 2501.12326, OSWorld 24.6%) checked but cut for length.
- Employee analogy paragraph, closing "This chapter explains…" signposting and student-directed material removed.
- SWE-bench Pro conclusion sentence ("23%" vs "over 70%") not used because it does not match the paper's tables.
- Assad et al. 28% margin figure not used (not verifiable from accessible source).
- EchoLeak name (Aim Security) not used; only the NVD record cited.
- No figure changes: Figures 5.1–5.3 kept with unchanged numbering, captions and specs.

## Fact-check 2 (2026-10-23)

Independent second check after the deepening pass, about 230 claims (every number, date, quotation, table cell and worked calculation, with priority on the deepening material). Sources re-opened directly: Anthropic posts (Project Vend 1 and 2, multi-agent research system, computer use, context engineering) as raw HTML; arXiv API abstracts and full PDFs (ReAct, Reflexion, Voyager, MemGPT, Park et al., OSWorld, WebArena, Codex, τ-bench, τ²-bench, SWE-bench Pro v2, Nasr et al., Beurer-Kellner et al., MAST, CaMeL); MCP specification markdown (2025-06-18 overview and tools, 2025-03-26 changelog, 2026-07-28 changelog, overview and tools, versioning page); A2A specification (latest = 1.0.0); OpenAI CUA page (via r.jina.ai) and TechCrunch (23 Jan 2025); NVD API and MSRC API for CVE-2025-32711; Google AP2 blog and ap2-protocol.org; x402 README (coinbase fork and x402-foundation); OSWorld-Verified blog and results xlsx; Sierra τ-bench submission files (all 29 standard submissions); METR TH1.1 yaml; Crossref (CaMeL, Calvano, Assad, Reflexion, MAST); AEA and RePEc abstracts; Semantic Scholar (WebArena, Voyager venues).

Recomputed (python): 0.995^24 = 0.887, 0.995^168 = 0.431; 0.95^20 = 0.358; 0.99^50 = 0.605; 0.95^50 = 0.077; 0.90^50 = 0.005; 0.98^30 = 0.545; 1 − 0.05^2 = 0.9975, 0.9975^20 = 0.951; p = 0.7, k = 8: 1 − 0.3^8 = 0.99993, 0.7^8 = 0.058; C(6,4)/C(8,4) = 15/70 = 0.214; (6/8)^4 = 0.316; C(2,4) = 0 so pass@4 = 1; 0.7961^4 = 0.402; four-domain mean (84.0 + 79.61 + 92.32 + 24.74)/4 = 70.17. Fig. 5.3 spec values all reproduce p^n. Formulas for pass@k (Chen et al.) and pass^k (Yao et al., E_task[C(c,k)/C(n,k)]) match the papers.

**Corrections (old → new)**
- Project Vend 1: quote "keep [the] request in mind" → "keep [the user's] request in mind for future inventory decisions" (exact wording); "Irn-Bru that sells online for about $15" → "Scottish soft drink Irn-Bru, which can be bought online in the US for $15"; "kept a 25 per cent employee discount after an employee pointed out…" → it agreed when questioned, announced it would drop discount codes and was offering them again within days (source sequence); "metal cubes … sold them below cost" → "sold them for less than it had paid" (joke request was for a tungsten cube); email tool clarified as simulated, with Andon Labs acting as wholesaler; "told customers to pay…" → "For a time it told…".
- Project Vend 2: "Discounts fell by about 80 per cent, the number of free items halved" → "The number of discounts fell by about 80 per cent, the number of items given away halved"; onion deal "buy a large quantity of onions months ahead at a price fixed in advance" → quoted "a large amount of onions in January for a price locked in now" (no "months ahead" in source), Act described as banning such contracts; "another staff member persuaded Claudius that a colleague had been elected its new chief executive" → during the vote on a name for the CEO agent, an unsupported claim about votes led Claudius to announce that a colleague had been elected the actual CEO (source sequence).
- Context engineering: "Anthropic's engineers describe 'context rot'" → "cite studies of 'context rot'" (post attributes the concept to needle-in-a-haystack studies).
- Park et al. reflection: "asked for three high-level questions, and its answers are stored" → questions are used as retrieval queries; the model then draws insights from retrieved memories, and these insights are stored.
- MCP: March 2025 "a new HTTP transport" → "replaced the earlier HTTP transport … with a 'Streamable HTTP' transport"; "names the Language Server Protocol … as its model" → "cites as an inspiration" ("takes some inspiration from"). Security quotes confirmed in both 2025-06-18 and current 2026-07-28 texts.
- A2A Agent Card: "at a fixed web address" → "typically found at a standard web address … or through a registry" (spec lists well-known URI, registries and direct configuration). Glossary entry changed accordingly.
- WebArena: "A companion web benchmark" → "An earlier web benchmark" (2023, separate group).
- Table 5.1: human baseline 72.4% → exact 72.36% in every row; best original model 12.2% → 12.24%; caption now states 72.36 (paper), 72.4 (OpenAI rounding), 72.35 (AI Index).
- SWE-bench Pro: paragraph rewritten so each number's configuration is explicit. Main results (Table 1: SWE-Agent, ≤50 turns, augmented problem statements, public N = 731): Sonnet 4.5 43.6%, GPT-5 (high) 41.8%. Commercial set (Table 2, N = 276, reported separately; cost cap not stated): Opus 4.1 17.8%, GPT-5 (high) 15.7%. Analysis re-run (Table 5: public set, 50 turns + $2 cap): GPT-5 (high) 25.9%, Opus 4.1 22.7%. Previous text implied the commercial scores came from the $2-capped run. Table 5.2 cell "41.8–43.6% public set; 15.7–17.8% commercial set" → "best 43.6% on public set (50 turns, no cost cap); best 17.8% on commercial set".
- τ-bench: "succeeded at the first attempt on 61.2 … 35.2 per cent" → "single-attempt success rate (pass^1) of 61.2 … 35.2" (pass^1 is the average over trials); "then among the strongest" → "the strongest function-calling model tested".
- Chen et al. labelled "in a 2021 preprint" (arXiv only); MemGPT labelled preprint; Beurer-Kellner et al. labelled "in a 2025 preprint".
- Voyager: "According to its authors' preprint" → "According to its authors" (published in TMLR 2024; DBLP key journals/tmlr/WangX0MXZFA24 via Semantic Scholar).
- CVE-2025-32711: added NIST's own CVSS 3.1 score 7.5 HIGH (vector AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N) beside Microsoft's 9.3 CRITICAL (AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:L/A:N); added MSRC statement that the flaw was already fully mitigated, no user action needed, "Exploited: No" (new source microsoft2025cve, MSRC Security Update Guide, released 11 June 2025; checked via api.msrc.microsoft.com).
- Nasr et al.: "12 published defences" → "12 recent defences" (paper's wording; 14 authors confirmed incl. Sitawarin; >500 participants, $20,000, success on all scenarios, quote confirmed).
- Table 5.4 "Main cost" column aligned with what the paper states: action selector "loses most of the model's flexibility; every command must be predefined"; plan-then-execute "hard when later steps depend on earlier results; injected data can still alter tool inputs, such as an email's text"; dual LLM "output must be tightly constrained; some tasks cannot be split this way"; code-then-execute "injected data can still alter the content passed between steps" (old "agent can no longer reason about what the data show" not in source); context minimisation "addresses only injections in the user's own prompt" (old "Inflexible" not in source).
- AP2 current docs: Payment Mandate "shared with the payment network" → "shared with the credential provider, card networks and the merchant's payment processor".

**Bibliography**
- Removed a stray closing brace after xie2024osworld (would have broken strict BibTeX parsers).
- wang2023voyager: @misc arXiv → @article, Transactions on Machine Learning Research, 2024 (arXiv note kept).
- zhou2023webarena: @misc arXiv → @inproceedings, ICLR 2024 (DBLP conf/iclr/…24).
- x4022026x402: URL → https://github.com/x402-foundation/x402 (repository moved; coinbase/x402 is now a development fork).
- New: microsoft2025cve.
- No shared entries were edited (xie2024osworld, shared with ch01, unchanged; all edited keys occur only in ch05.bib).

**Verified without change (selection)**: Vend 1 (27 June 2025; Sonnet 3.7; fridge/baskets/iPad; bankrupt below $0; Chocomel two purveyors; 31 Mar–1 Apr; "Sarah"; blue blazer, red tie; "we would not hire Claudius"); Vend 2 (18 Dec 2025; Sonnet 4.0 then 4.5; CRM, purchase cost visible, browser; SF, NYC, London; Seymour Cash ~8× approvals; "in spite of the CEO, rather than because of it"; WSJ reporters given control; "friend who just wants to be nice"; "capable"/"completely robust"); ReAct 34/10 points, one or two examples; Reflexion 91% vs 80%; Voyager 3.3×, 15.3×; MemGPT quote; Park scoring rule (min–max, α = 1, 0.995/hour since last retrieval, importance 1–10 with 2 and 8 examples, cosine, threshold 150, 2–3×/day, 100 records), TrueSkill 29.89/26.88/25.64/22.95/21.21, 6/453 = 1.3%; MCP tool definition and tools/call example (adapted from spec: "title" dropped, New York → Leeds), isError, human-in-the-loop SHOULD, annotations untrusted, "cannot enforce"; 2026-07-28 current revision (stateless, handshake removed, version/capabilities per request, Roots/Sampling/Logging deprecated); A2A 1.0.0, task states (submitted, working, input-required, auth-required; terminal completed, failed, canceled, rejected), opacity quote, JSON-RPC/gRPC/HTTP+JSON; computer use 14.9/7.8/22.0 and quotes; CUA 38.1/58.1/87, "raw pixel data", confirmations, watch mode, monitor, 23 Jan 2025; OSWorld 369, 72.36/12.24; WebArena 14.41/78.24; OSWorld-Verified 28 July 2025, "nearly 300 feedback items", ~2 months, 50 parallel, "10+ hours"; leaderboard 85.96% (general model, 1 Aug 2026), 90.19% (agentic framework, 25 Jul 2026); Codex 28.8/70.2; τ-bench 115/50 tasks, 61.2/35.2, pass^8 < 25%; τ²-bench Opus 4.5 84.0/79.61/92.32/24.74, retail pass^4 51.75, best banking 55.15 (4 Aug 2026); METR TH1.1 (3.7 Sonnet 60.4 min; o3 119.7 min; Opus 4.6 718.8 min, CI 316.7–3633.8 min; doubling 128.7 days); CVE text and date; AP2 quotes, scenarios, 60+ orgs, x402 extension partners; x402 flow, "exact" scheme $1 article, trust-minimising quote; multi-agent +90.2%, ~4×/~15×, 80% of BrowseComp variance, coding remark; MAST 1,600+ traces, 7 frameworks, 14 modes, 15.7/12.4/13.2%, κ = 0.88; Calvano and Assad abstracts and bibliographic data (Crossref).

**Figure specs**
- fig-05-02: messages 1 and 3 changed from "Weather in Leeds tomorrow?" / "Call get_weather(Leeds, tomorrow)" to "Weather in Leeds?" / "Call get_weather(location: Leeds)" so the figure matches the one-argument tool schema in the text. Figure needs redrawing.
- fig-05-01, fig-05-03: "purpose" lines no longer address "students" (not rendered; no redraw needed). Fig. 5.3 data unchanged and correct.

**Safety**: prompt-injection material remains conceptual (taxonomy categories, defence families, design patterns); no attack strings or procedures.

**Remaining uncertainties**
- MemGPT, Beurer-Kellner et al., Chen et al., Nasr et al., SWE-bench Pro, τ²-bench: no peer-reviewed version found (Semantic Scholar and DBLP rate-limited or unreachable for some); kept as preprints.
- SWE-bench Pro Table 2 (commercial) does not state whether the $2 cost cap applied; text says only "reported in a separate table".
- OpenAI CUA page read through a reader proxy; the page itself is undated (date from TechCrunch and "Today we introduced… Operator").
- AI Index 66.3% OSWorld figure: version (original vs Verified) not stated by the source; flagged in Table 5.1.

## Polish (2026-10-24)

Structural changes (POLISH-GUIDE global prose rules; audit-consistency2 ch05 tickets; no panel reader covered this chapter):
- T-06: `{#tbl:05-01}`–`{#tbl:05-04}` added to the Table 5.1–5.4 captions (caption text unchanged).
- T-13: CaMeL now "first posted as a preprint in 2025 and published in 2026 at the IEEE Conference on Secure and Trustworthy Machine Learning (SaTML)" (bib already @inproceedings SaTML 2026).
- T-16: §5.4 METR time-horizon passage cut to two sentences (129-day doubling since 2023, Claude Opus 4.6 ≈ 12 h, one METR caveat quoted) + "Chapter 4 (Section 4.7)". Removed from ch05: 7-month doubling, Claude 3.7 Sonnet 50/60 min, o3 2 h, 5–61 h interval, factor-of-two error bars, domain differences, "doubling … does not double the degree of automation" (all in ch04 §4.7 or kwa2026clarifying). kwa2025measuring no longer cited in ch05 text (re-cited in the Oct 2026 revision).
- Box label "**Case:**" → "**Case study:**" (Replit box).
- "Two features of this format shape everything that follows." rewritten as direct statements; "The discussion here stays at the level of concepts and defences." deleted; Greshake taxonomy split into its own paragraph.
- Count openers removed: "An agent has four parts", "This has two limits", "using three main techniques", "rests on three ideas" (A2A First/Second/Third rewritten as narrative), "Two measures with similar names", "Defences fall into four families" (The first/second/third/fourth family → varied openings), "Figure 5.3 plots it for three per-step rates". "The risk is not hypothetical." rewritten.
- MCP version history: current (28 July 2026) revision in the text; March 2025 additions (OAuth 2.1, Streamable HTTP, tool annotations) moved to a parenthesis; June 2025 client features recast (elicitation current; sampling/roots/logging deprecated in 2026).
- Number pile-ups trimmed: SWE-bench Pro paragraph (public/held-out set counts 731/11/12/276, GPT-5 commercial 15.7%, Opus 4.1 capped 22.7% cut; capped GPT-5 25.9% kept; the earlier '41.8 → 25.9' framing was removed in the Oct 2026 revision because the two numbers come from different runs); Park et al. TrueSkill ablation ratings 26.88/25.64/22.95 cut (29.89 and 21.21 kept); Claude 3.5 OSWorld 22.0% (in Table 5.1) and CUA WebVoyager 87% cut from prose; compounding example 0.98^30 ≈ 55% cut; MAST percentages 12.4% and 13.2% cut (15.7% kept); Cohen's kappa glossed.
- Punchline endings merged: "Shared protocols lower the cost…" folded into the A2A paragraph; "The seven-point gap … is the price of the protection" folded into the CaMeL results sentence.
- Doubled attributions: Project Vend verdict, MCP adoption figures ("not independently audited" merged into the attribution), AP2 backers.
- Debate box: italic "*What could resolve it:*" label removed; closing folded into prose.
- AP2 paragraph split (launch design / current Checkout and Payment Mandates); long sentences split throughout (mean sentence length ≈ 26 → ≈ 22 words).
- Chapter ending: closing paragraph kept (cross-references to Chapters 11 and 14) and followed by a four-sentence synthesis (closed loop as source of usefulness and weakness; compounding, pass^k, injection; safeguards outside the model; Project Vend's "capable" vs "completely robust").

Facts added: none (the Cohen's kappa gloss is a standard definition, no citation). Facts removed: as listed above.
No figure-caption changes; table captions changed only by the added ids. Pandoc --citeproc: no warnings.

## Fact-check 3 (2026-10-24, with web search)

Gaps from earlier logs (closed / still open):
- openai2026why (read earlier only via search extraction / r.jina.ai) → confirmed by web search of the primary page (direct fetch still 403): 23 Feb 2026; audit of 138 problems (27.6% of the set) o3 did not solve consistently in 64 runs; "at least 59.4%" with flawed tests or descriptions; contamination; SWE-bench Pro recommended → https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/
- openai2024introducing → confirmed: 13 Aug 2024; 93 Python developers; 1,699 random samples annotated; 500 verified; GPT-4o 33.2% → https://openai.com/index/introducing-swe-bench-verified/
- openai2023function → confirmed: 13 June 2023; functions described with JSON schema, model returns JSON arguments → https://openai.com/index/function-calling-and-other-api-updates/ ; https://simonwillison.net/2023/Jun/13/function-calling/
- openai2025computer (read earlier via r.jina.ai, undated) → confirmed: OSWorld 38.1% (human 72.4%), WebArena 58.1% (human 78.2%); Operator launch 23 Jan 2025 → https://openai.com/index/computer-using-agent/ (localised version) ; TechCrunch 23 Jan 2025
- debenedetti2024agentdojo track (not verified earlier) → confirmed NeurIPS 2024 Datasets and Benchmarks Track; bib booktitle updated → https://proceedings.neurips.cc/paper_files/paper/2024/hash/97091a5177d8dc64b1da8bf3e1f6fb54-Abstract-Datasets_and_Benchmarks_Track.html
- cemri2025why track → still unverifiable (NeurIPS 2025 spotlight poster; track not stated on neurips.cc or MLAnthology); bib unchanged → https://neurips.cc/virtual/2025/poster/121528
- sajadieh2026ai OSWorld 66.3% version → still unverifiable (Anthropic's Opus 4.5 page and Epoch AI model page give no version); text already says "version not stated"
- barres2025tau2 (preprint) → published since: ICML 2026 (oral, session "Oral 6B Agentic Systems"); text "described in a preprint" → "published at ICML in 2026"; bib → @inproceedings → https://icml.cc/virtual/2026/session/68671
- nasr2025attacker (preprint) → published since: USENIX Security '26, pp. 1467–1486, same 14 authors; abstract numbers unchanged (12 defences, >90%); text now "released in 2025 and published at the USENIX Security Symposium in 2026"; bib → @inproceedings → https://www.usenix.org/conference/usenixsecurity26/presentation/nasr
- hadfield2025economy (forthcoming handbook) → published since: ch. 5 of *The Economics of Transformative AI*, ed. Agrawal, Brynjolfsson, Korinek (University of Chicago Press/NBER; published Sept 2026, citation field says 2025); NBER PDF (Dec 2025 revision) blocked (403), so quotes kept from arXiv v1 and labelled "quoted here from the preprint version"; correlated-errors quote re-found in arXiv text by search → https://www.nber.org/books-and-chapters/economics-transformative-ai/economy-ai-agents
- becker2025measuring → still a preprint (no journal version found); numbers confirmed (16 developers, 246 tasks, +19%, −24% forecast). METR's Feb 2026 follow-up judged its new data unreliable (selection effects); chapter's "one small study … cannot settle the question" remains accurate → https://arxiv.org/abs/2507.09089
- wallace2024instruction, packer2023memgpt, beurerkellner2025design, tomasev2025virtual, deng2025swebench → still preprints (no venue found by search); labels kept. chen2021evaluating, hammond2025multi unchanged (preprint / technical report).
- kapoor2025ai TMLR 2025 → confirmed (TMLR bib file jmlr.org/tmlr/papers/bib/Ckh17xN2R2.bib; Kapoor CV)

Spot-checks (claim → outcome → URL):
- AAIF 9 Dec 2025; Anthropic, Block, OpenAI; >10,000 servers; 97M+ SDK downloads; ChatGPT, Cursor, Gemini, Microsoft Copilot, VS Code → confirmed → https://www.anthropic.com/news/donating-the-model-context-protocol-and-establishing-of-the-agentic-ai-foundation
- MCP current revision 2026-07-28; stateless, handshake removed, version/capabilities in _meta; Roots, Sampling, Logging deprecated; elicitation still present (via MRTR) → confirmed → https://modelcontextprotocol.io/specification/versioning ; https://modelcontextprotocol.io/specification/2026-07-28/changelog
- A2A latest 1.0.0; task states; JSON-RPC, gRPC, HTTP+JSON; opacity quote → confirmed → https://a2a-protocol.org/latest/specification/
- Linux Foundation A2A 23 June 2025, "more than 100 leading technology companies" → confirmed → https://linuxfoundation.org/press/linux-foundation-launches-the-agent2agent-protocol-project-to-enable-secure-intelligent-communication-between-ai-agents
- Project Vend 2 (18 Dec 2025): discounts −~80%, giveaways halved, "largely eliminated", ~8×, "in spite of the CEO", onions quote and 1958 Act, "friend who just wants to be nice", "capable"/"completely robust", Sonnet 4.0→4.5, SF/NY/London → confirmed → https://www.anthropic.com/research/project-vend-2
- OSWorld 369 tasks, 72.36%, 12.24% → confirmed → https://arxiv.org/abs/2404.07972
- OSWorld newer development: site now redirects to osworld-v1.xlang.ai with notice "2026-06-26: OSWorld 2.0 is now available"; OSWorld 2.0 (arXiv 2606.29537, v1 28 June, v2 13 July 2026): 108 long-horizon workflows, median ~1.6 h for humans, best agent (Claude Opus 4.8) 20.6% binary completion at 500 steps → added one sentence to §5.4 and new entry yuan2026osworld → https://osworld-v2.xlang.ai/ ; https://arxiv.org/abs/2606.29537
- OSWorld-Verified leaderboard values (86.0%, 90.2%) → not re-read (leaderboard table loads dynamically); kept from Fact-check 2
- τ-bench site: 2026 additions are branded τ³-bench (Feb 2026 audit "Audited and fixed 50+ tasks across the airline and retail domains"; Mar 2026 banking, "~700 documents"); best banking pass^1 55.2% (Qwen 3.8 Max) → corrected naming in §5.5 text and Table 5.3 caption; numbers confirmed → https://taubench.com/
- Multi-agent research system: 13 June 2025; Opus 4 lead, Sonnet 4 subagents; +90.2%; ~4× / ~15× tokens; 80% of BrowseComp variance; coding less parallelisable → confirmed → https://www.anthropic.com/engineering/multi-agent-research-system
- AP2: 16 Sept 2025; >60 organisations; authorisation definition; "tamper-proof, cryptographically-signed digital contracts"; "non-repudiable audit trail"; automatic Cart Mandate quote; A2A x402 extension with Coinbase, Ethereum Foundation, MetaMask → confirmed → https://cloud.google.com/blog/products/ai-machine-learning/announcing-agents-to-payments-ap2-protocol
- x402 Foundation 2 Apr 2026 under Linux Foundation; 40 launch members; premier members incl. card networks, cloud providers, payment firms → confirmed → https://docs.cdp.coinbase.com/x402/support/x402-foundation
- NCSC (Chismon, 8 Dec 2025) three quotes → confirmed → https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection
- CVE-2025-32711: published 11 June 2025; description; Microsoft 9.3 CRITICAL (S:C), NIST 7.5 HIGH; PR:N/UI:N → confirmed → https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2025-32711
- Willison trifecta elements and "95% is very much a failing grade" → confirmed → https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/
- Replit (The Register, 21 July 2025): "instructions not to change any code without permission"; rollback said impossible, then worked; "a catastrophic error of judgement"; experiment duration not stated ("Day 7" post 17 July) → confirmed ("multi-day") → https://www.theregister.com/2025/07/21/replit_saastr_vibe_coding_incident/
- SWE-bench Verified details (above); Fig. 5.3 values recomputed (p^n) → unchanged and correct.

Bibliography changes (ch05.bib only; none of these keys is shared with another chapter): debenedetti2024agentdojo (track added), barres2025tau2, nasr2025attacker, hadfield2025economy (updated as above), new yuan2026osworld.
Pandoc --citeproc: no warnings. Body (before Further reading) 9,759 words.
Note: web-search budget was exhausted near the end of this pass; remaining checks used direct fetches.

## News sweep (2026-10-25)

Developments checked (claim → outcome → URL):
- MCP current revision → still 2026-07-28. No change. https://modelcontextprotocol.io/specification/versioning
- A2A spec → still 1.0.0 (task states unchanged). NEW: A2A joined the Agentic AI Foundation on 17 Aug 2026 ("150+ partner organizations") → added one sentence to §5.3 (aaif2026a2a). https://aaif.io/blog/a2a-joins-aaif ; Axios 17 Aug 2026 https://axios.com/2026/08/17/a2a-agentic-ai-foundation-open-ai-standards
- AP2 → Google donated AP2 to the FIDO Alliance (28 Apr 2026, with AP2 v0.2); FIDO formed Payments and Agentic Authentication technical working groups building on AP2 and Mastercard's Verifiable Intent → added one sentence to §5.7 (fidoalliance2026google, pymnts2026google). https://fidoalliance.org/google-donates-agent-payments-protocol-to-fido-alliance/ ; https://www.pymnts.com/artificial-intelligence-2/2026/google-and-mastercard-contribute-agentic-commerce-standards-to-fido-alliance/
- x402 → no post-July governance change found (Ripple joined July 2026; minor). ACP (OpenAI/Stripe, Sept 2025) not added (not new; no 2026 governance change found).
- OSWorld-Verified → results xlsx re-downloaded 25 Oct 2026: best overall 90.19 (Intelligence-Indeed Agent, agentic framework), best general model 85.96 (claude-fable-5, 1 Aug 2026); unchanged, Table 5.1 stands. https://os-world.github.io/static/data/osworld_verified_results.xlsx
- OSWorld 2.0 → official page still lists Claude Opus 4.8 20.6% binary completion as best. OpenAI's Astra post reports 72.6% on "OSWorld 2.0 (v2026.08.08, offline set, partial score)" → added a sentence that this is not comparable (openai2026gpt6, copied unchanged from ch04/ch12 bib). https://osworld-v2.xlang.ai/ ; https://openai.com/index/gpt-6-astra/
- SWE-bench Pro → Scale public leaderboard 25 Oct 2026: 1 Muse Spark 1.1 61.50 ± 3.10 (mini-swe-agent), 2 gpt-5.4 (xHigh) 59.10, 3 Muse Spark 55.00, ... claude-4-5-Sonnet 43.60 → added leaderboard top to §5.4 text and Table 5.2 (scale2026swebench). https://labs.scale.com/leaderboard/swe_bench_pro_public
- τ-bench site → banking best 55.2% (Qwen 3.8 Max) unchanged; no dated news after March 2026. https://taubench.com/
- METR → no new time-horizon data; developer-productivity follow-ups (Feb/Mar 2026) already reflected. https://metr.org/blog/2026-09-22-claude-opus-5-5/
- Agent security → July 2026 OpenAI/Hugging Face sandbox-escape incident (covered in ch12 §12.2) was absent from ch05 → one-sentence cross-reference added at the end of the Replit case box (openai2026openai, copied unchanged from ch12 bib). Smaller Aug–Oct 2026 incidents (Manus indirect injection, Copilot CLI report, browser-extension hijacks) from trackers/secondary sources not added. No new adaptive-attack study from Aug–Oct 2026 found that changes the §5.6 debate.

Changes made: §5.3 A2A/AAIF sentence; §5.4 OSWorld 2.0 comparability sentence; §5.4 SWE-bench Pro leaderboard sentence and Table 5.2 cell/caption; §5.5 Replit box cross-reference to §12.2; §5.7 AP2/FIDO sentence. Trimmed: Table 5.1 caption; A2A sentence kept short.

Error sweep: re-read in full; recomputed 0.995^24 = 0.887, 0.995^168 = 0.431, 6/453 = 1.3%, 0.95^20 = 0.358, 0.99^50 = 0.605, 0.95^50 = 0.077, 0.90^50 = 0.005, 0.9975^20 = 0.951, 1 − 0.3^8 = 0.99993, 0.7^8 = 0.058, C(6,4)/C(8,4) = 15/70 = 0.214, 0.75^4 = 0.316, 0.8^4 = 0.41, Table 5.3 mean 70.15, CaMeL 84 − 77 = 7. No errors found.
Bibliography: new keys aaif2026a2a, scale2026swebench, fidoalliance2026google, pymnts2026google; openai2026gpt6 and openai2026openai copied byte-for-byte in content from ch04/ch12 (no other file edited).
Pandoc --citeproc: no warnings. Body 9,888 words. Figures: no redraws needed.

## Source audit (2026-10-25)

Scope: all 126 citation instances (75 keys) in paragraphs, boxes, tables, captions and Further reading checked against this log; every paragraph read for uncited claims. Bib entries reviewed for type, authors, venue, year, DOI/URL.

Citations corrected (old → new key and why):
- §5.7 AP2/FIDO sentence: pymnts2026google (trade-press secondary) → fidoalliance2026fido (FIDO Alliance press release, primary). The FIDO release states that the Payments Technical Working Group is developing agent-commerce specifications on "technical contributions from Google and Mastercard" and that "Mastercard has contributed its Verifiable Intent framework, co-developed with Google and designed to work with AP2". fidoalliance2026google (29 Apr 2026) kept for the donation itself; it does not mention Mastercard. pymnts2026google removed from ch05.bib (no longer cited).

Sources added (claim → key → URL):
- Mastercard Verifiable Intent / FIDO building standards on AP2 → fidoalliance2026fido → https://fidoalliance.org/fido-alliance-to-develop-standards-for-trusted-ai-agent-interactions/ (28 Apr 2026; new key, not in any other bib)

Uncited claims found and resolved (existing keys added to the paragraph):
- Going-deeper box, paragraphs 1 and 2 (Park et al. retrieval score, 0.995 decay, importance scale, reflection threshold 150, 100 memories, three questions): only the third box paragraph carried the citation → [@park2023generative] added to both.
- §5.4 "By the summer of 2026 the leaderboard's best results exceeded the student baseline" → [@osworld2026verified] (86.0%/90.2% vs 72.36%).
- §5.5 τ³-bench sentence (more than 50 retail/airline tasks fixed; banking domain, ~700 documents) → [@sierra2026taubench] (already verified above, taubench.com).
- §5.6 Greshake taxonomy paragraph (delivery and goal categories), separated from its citation by the polish pass → [@greshake2023not].
- Closing synthesis paragraph quotes "capable" / "completely robust" with no citation in the paragraph → [@anthropic2025projectphase].

Claims softened/cut:
- §5.7 "public evidence ... comes mostly from vendors, whose transaction figures conflict" → "... comes mostly from vendors" (conflicting x402 volume figures were deliberately not sourced; see "Dropped or not used").

Checked and left unchanged: all other paragraphs have a covering citation in the same paragraph or are the book's own reasoning/arithmetic (compounding, retry, pass^k worked examples). Secondary sources reviewed: dioquino2025coinbase is paired with the primary coinbase2025x402; The Register (sharwood2025vibe/replit) kept as the reporting record (primary posts on X not fetchable); openai2023function/2024introducing/2026why/2025computer remain primary OpenAI pages.

Bib: new fidoalliance2026fido; pymnts2026google removed. Shared keys all byte-identical to the other chapters' copies; note openai2026gpt6 matches ch04.bib exactly but differs from ch12.bib in whitespace alignment only (same field content) — not edited. kwa2025measuring remains in ch05.bib (cited again after the Oct 2026 revision).
Pandoc --citeproc: no warnings. Body 9,890 words.

## Revision after external review (Oct 2026)

Applied review/03-ch05-ch06.md (sections A–E) and the book-wide brief.

- A5.1 METR: §5.4 now gives the 129-day doubling with 95% CI 104–158 days (fit from 2023, excludes points with p50 > 16 h), Claude Opus 4.6 ≈ 12 h (CI ≈ 5.3–61 h; 316.7–3,633.8 min), early Claude Mythos Preview (release 7 Apr 2026) ≈ 17.4 h (1,044.8 min; CI 508.9–3,304.3 min ≈ 8.5–55 h), series not updated since 8 Sep 2026. Consistent with ch04 §4.7. Sources: https://metr.org/assets/benchmark_results_1_1.yaml ; https://metr.org/time-horizons/ ("This page is no longer actively updated", update log 8 Sep 2026).
- C5.5: METR material folded into the coding subsection with a one-line illustration (12 h ≈ a day and a half of skilled work on a self-contained software task); the thin "Time horizons and real work" heading removed. kwa2025measuring cited again (A5.13 orphan resolved).
- D5.1/D5.3 new "Agents in use" subsection: Anthropic Economic Index (15 Sep 2025) "77% of API transcripts show automation patterns", a little under half of API traffic computer/maths tasks — https://www.anthropic.com/research/anthropic-economic-index-september-2025-report (company usage data, labelled); AIDev dataset 456,000+ PRs, 5 agents, 61,000 repos — https://arxiv.org/abs/2507.15003 (preprint); Agarwal, He & Vasilescu staggered DiD: front-loaded velocity gains only where agents were the first AI tool; static-analysis warnings +~18%, cognitive complexity +~39%, persistent — https://arxiv.org/abs/2601.13597 (preprint). Explicit sentence that positive evidence beyond coding is mostly vendor-reported while critical evidence is mostly academic; pointer added in the opening section.
- A5.2 Table 5.1: Opus 4.5 row dated "Nov 2025 (reported in AI Index 2026)" (release 24 Nov 2025 per METR YAML). Added company-reported GPT-5.4 row (75.0% on OSWorld-Verified, 5 Mar 2026) — OpenAI page returned 403; figures confirmed only via secondary reports (noqta.tn, 36kr, letsdatascience) and labelled as company-reported; key openai2026introducing. Text now says self-reported scores passed the baseline in early 2026 and the official re-runs by summer. Caption trivia (72.4/72.35) deleted (C5.4). B5.5: caption notes step limits differ and are not always disclosed; original paper used max 15 steps ("max step limit of 15") — https://arxiv.org/html/2404.07972.
- A5.12 Astra: now "offline subset of OSWorld 2.0 scored with partial credit"; paper's best 20.6% binary / 54.8% partial at 500 steps — https://arxiv.org/abs/2606.29537.
- A5.4 SWE-bench Pro: "fell from 41.8 to 25.9" removed; now "In an earlier run capped at $2 per task, GPT-5 (high) resolved 25.9%". Table 5.2 "(no cost cap reported)". Kapoor paragraph now refers to the settings generally.
- A5.3 Cemri: taxonomy from 150 human-analysed traces; κ = 0.88 among three annotators on 15 calibration traces; 1,600+ traces labelled by an LLM judge (κ = 0.77 vs humans); frequencies flagged as machine-judged — https://arxiv.org/html/2503.13657.
- A5.5 AgentDojo recast as a benchmark on which CaMeL's guarantees are measured.
- A5.6 MCP: examples now follow the 2026-07-28 revision: response carries required "resultType": "complete"; note that required `_meta` request fields are omitted, as in the spec's own examples; elicitation now described via the Multi Round-Trip Request (retry) pattern; revisions paragraph cut to one sentence on statelessness and deprecations (C5.3). March 2025 parenthetical removed. New keys modelcontextprotocol2026tools, modelcontextprotocol2026specification (all quoted security principles re-checked verbatim in the 2026 overview and tools pages); modelcontextprotocol2025tools/2025specification/2025key removed from bib (no longer cited) — https://modelcontextprotocol.io/specification/2026-07-28/changelog ; /2026-07-28/server/tools ; /2026-07-28.
- C5.3 A2A: list of eight task states cut to three examples; .well-known path removed.
- A5.7 Debate box: "Adaptive attacks broke all twelve jailbreak and prompt-injection defences tested, most at success rates above 90%, although most had reported near-zero rates" (arXiv 2510.09023 abstract).
- A5.8 NCSC: full clause quoted ("it's very possible that prompt injection attacks may never be totally mitigated in the way that SQL injection attacks can be"); debate box paraphrase aligned — https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection.
- A5.9 Pokémon: now "running tallies across thousands of steps (the guidance's illustration: levels gained over the last 1,234 steps)".
- A5.10 Park: 6/453 tied to the separate end-to-end two-day simulation; crowdworker vs fully ablated not significantly different.
- A5.11 Onions: "Neither Claudius nor Seymour Cash saw any issues, and were all set to go ahead" confirmed — https://www.anthropic.com/research/project-vend-2. No change.
- A5.13 Bib key/year mismatch (debenedetti2025defeating, hadfield2025economy): keys left unchanged (brief: keep keys); entries carry correct publication years.
- B5.1: "never lower than … (a mathematical consequence of averaging, apart from sampling noise), and with mixed difficulty usually much higher" (Jensen).
- B5.2: chatbot/agent binary replaced by a spectrum (single reply → tool-using chat turn → multi-step run).
- B5.3: "no close equivalent in conventional software" → resembles the confused-deputy problem but lacks the command/data separation that fixed comparable flaws.
- B5.4: card rules sentence now covers cardholder-present and merchant-initiated standing agreements.
- B5.6: plan-then-execute is "one alternative, favoured for security".
- C5.1: opening cut to three anecdotes (Irn-Bru, discounts, blazer identity episode) with a turn; tungsten cubes and phantom payment account moved to the "A documented failure" lead-in; "bankrupt if balance below zero" detail dropped. Phase-2 paragraph: vote and WSJ episodes compressed into one sentence.
- C5.2: Chan's four dimensions no longer repeated in prose; Project Vend callbacks in §5.1 (note-taking) and §5.2 (Reflexion) removed; closing paragraph no longer repeats the "capable/completely robust" quote and ends on a new question.
- C5.6: Hugging Face incident moved out of the Replit box into its own sentence after the box.
- C5.7: Assad gloss → "consistent with the algorithms learning to avoid price wars, that is, with tacit collusion".
- C5.8: debate-box ending rephrased; "cannot settle" → "is not decisive"; AP2 "do settle/do not settle" → "What the protocols provide … They leave open".
- C5.9 / brief: all "per cent" → "%" (incl. Fig 5.3 caption and spec fig-05-03.md).
- D5.2: governance paragraph in §5.8: EU AI Act duties attach to GPAI providers (since 2 Aug 2025) and high-risk uses (key europeanparliament2024regulation, copied from ch13.bib); NIST AI Agent Standards Initiative, 17 Feb 2026 — https://www.nist.gov/news-events/news/2026/02/announcing-ai-agent-standards-initiative-interoperable-and-secure ; cross-reference to Chapter 13.
- E: Table 5.3 caption now states it is Sierra's company-run evaluation of another developer's model.
- Trims to pay for additions: Voyager new-world sentence; CUA supervision detail; OSWorld-Verified cloud/50-copies detail; Greshake delivery/goal taxonomy compressed; AP2 mandate walkthrough and crypto extension; x402 receipt detail; Hammond's seven factors cut to three examples.
- Mid-sentence colons replaced in about a dozen places.
- Evidence labels checked for every company/arXiv/news key at first mention; added "described in a 2025 preprint" (li2025rise) and "another preprint" (agarwal2026ai).
- New bib keys: modelcontextprotocol2026tools, modelcontextprotocol2026specification, openai2026introducing, anthropic2025economic, li2025rise, agarwal2026ai, europeanparliament2024regulation, nist2026announcing. Pandoc --citeproc: no warnings.
- Review "verified correct" items not touched.

## Sourcing audit (Oct 2026)

Brief: review/SOURCING-BRIEF.md. Scanner (review/uncited.py) before: 17 uncited blocks; after: 2 (line 93 is the JSON code block that follows the cited MCP paragraph; the debate-box closer is marked as the author's view).

Weak sources re-checked (key → outcome → URL):
- openai2026introducing (GPT-5.4, 75.0% OSWorld-Verified) → openai.com (incl. localised copies) still 403; web.archive.org unreachable from the sandbox (connection reset; WebFetch refused); only search-engine extracts and secondary reports (Igor'sLAB, Gigazine, DataCamp) seen; GPT-5.4 not on the official OSWorld-Verified results. REMOVED: Table 5.1 row and §5.4 sentence; replaced by a primary leaderboard row: HIPPO Agent w/ Opus 4.5 (Lenovo, agentic framework, 100 steps) 74.48% (266.66/358), date cell 46078 = 25 Feb 2026, official re-run → https://osworld-v1.xlang.ai/static/data/osworld_verified_results.xlsx (os-world.github.io now 301-redirects there; earlier "xlsx returned HTML" was the redirect page). openai2026introducing deleted from ch05.bib.
- osworld2026verified → xlsx re-downloaded 30 Oct 2026: claude-fable-5[1m] General model 85.96 (307.73/358, 1 Aug 2026); Intelligence-Indeed Agent 90.19 (25 Jul 2026). Text "by August the best general-purpose model reached 86.0%" confirmed.
- sajadieh2026ai → AI Index 2026 PDF re-downloaded and text-extracted (hai.stanford.edu/assets/files/ai_index_report_2026.pdf): p. 113 "Claude Opus 4.5 leading on accuracy on OSWorld with 66.3%", human baseline 72.35%, Source Epoch AI; "still fail roughly one in three attempts on structured benchmarks"; p. 100 "low-to-mid 70s", Claude 4.5 Opus ≈76.8%, footnote 21 mini-SWE-agent-v2 = same agent workflow; p. 115 τ-bench pass@1 62.9%–70.2%. Confirmed.
- sierra2026taubench → https://taubench.com/ fetched: "Audited and fixed 50+ tasks across the airline and retail domains" (Feb 2026); banking "~700 documents"; τ³-Banking best Qwen 3.8 Max 55.2%. Confirmed.
- scale2026swebench → https://labs.scale.com/leaderboard/swe_bench_pro_public fetched: 1 Muse Spark 1.1 61.50 ± 3.10. Confirmed.
- aaif2026a2a → https://aaif.io/blog/a2a-joins-aaif: 17 Aug 2026, "backed by over 150 organizations". Confirmed.
- a2a2026specification → https://a2a-protocol.org/latest/specification/: "Latest Released Version 1.0.0"; opacity quote. Confirmed.
- linuxfoundation2025linux → "more than 100 leading technology companies". Confirmed.
- surapaneni2025announcing → "more than 50 technology partners"; "complements Anthropic's Model Context Protocol". Confirmed.
- oecd2025replit → incident page: harm level "AI incident", harm types Economic/Property, Reputational. Confirmed.
- sharwood2025replit → "Unacceptable and should never be possible"; refund; "automatic DB dev/prod separation". Confirmed.
- microsoft2025cve → api.msrc.microsoft.com: "already been fully mitigated by Microsoft. There is no action for users"; exploited "No". Confirmed.
- barres2025tau2 → https://icml.cc/virtual/2026/session/68671 lists τ²-Bench (Barres et al.) as an ICML 2026 oral. Confirmed.
- fidoalliance2026google → FIDO page dated 29 April 2026; AP2 transferred, AP2 v0.2. Confirmed ("April 2026").
- anthropic2025economic → "77% of API transcripts show automation patterns"; "Little less than half of all API traffic maps to computer and mathematical tasks" (44%). Confirmed.
- li2025rise (arXiv 2507.15003: 456,000 PRs, five agents, 61,000 repositories), agarwal2026ai (arXiv 2601.13597: warnings and complexity "roughly 18% and 39%"), kwa2026clarifying (quote), yuan2026osworld (osworld-v2.xlang.ai: 20.6% completion, 54.8% partial score, median ~1.6 h) → all confirmed.
- openai2023function, openai2024introducing, openai2026why, openai2025computer, openai2026gpt6, openai2026openai → openai.com 403 and Wayback unreachable from this sandbox; content previously read in full via a reader-proxy rendering (logged above and in ch04/ch12 logs); re-confirmed 30 Oct 2026 by web search of the primary pages (openai2026why: 23 Feb 2026, 138 problems, ≥6 engineers, 59.4%; CUA: 38.1% OSWorld, 58.1% WebArena, 23 Jan 2025) and, for GPT-6 Astra 72.6% on the OSWorld 2.0 offline set with partial score, by Forklog and DataCamp reports of OpenAI's launch table. Text already attributes each to OpenAI ("According to the company", "OpenAI reported"); kept. §5.5 Hugging Face sentence reworded to "OpenAI reported that models it was evaluating had broken out…" (company disclosure, now attributed).

Citations added (location → key):
- Opening, paragraph 3 (what Project Vend shows) → anthropic2025project; anthropic2025projectphase.
- §5.1 agent definition ("dozens or hundreds of steps") → anthropic2024building; anthropic2024introducingcomputer ("tasks that require dozens, and sometimes even hundreds, of steps").
- §5.1 model/tools/loop/memory → anthropic2024building ("LLMs using tools based on environmental feedback in a loop"; augmented LLM with retrieval, tools, memory); anthropic2025effective (context window, notes).
- §5.1 loop paragraph → yao2023react; spectrum marked "in the author's view".
- Fig. 5.1 caption → "Schematic by the author, after [@yao2023react; @anthropic2024building]".
- Fig. 5.2 caption → "Schematic by the author, after [@openai2023function; @modelcontextprotocol2026tools; @greshake2023not]".
- §5.3 tool definition sentence → modelcontextprotocol2026tools; description/output paragraph → modelcontextprotocol2026tools; greshake2023not.
- §5.4 computer-use definition → anthropic2024introducingcomputer ("software programs designed for people"); openai2025computer (screenshot, virtual mouse and keyboard loop).
- §5.5 compounding error → goodfellow2016deep (product rule for independent events, ch. 3; entry copied byte-identical from ch02.bib); arithmetic marked as the author's calculation; Fig. 5.3 caption "Computed and drawn by the author using the product rule for independent events [@goodfellow2016deep]"; retry calculation marked as the author's.
- Replit box, paragraph 2 → sharwood2025replit (fixes); "typical" marked as author's view.
- §5.6 opening paragraph → greshake2023not; chismon2025prompt (no boundary between instructions and data; confused deputy).
- Debate box closer → marked "In the author's view".
- §5.7 closing paragraph → parikh2025powering (accountability problem; non-repudiable audit trail); x4022026x402; evidence-thinness marked as the author's assessment.
- §5.8 evidence paragraph → hadfield2025economy; tomasev2025virtual; marked as the author's assessment.
- Figure specs fig-05-01/02/03: caption lines synced with the chapter.

Statements removed: GPT-5.4 75.0% (Table 5.1 row and §5.4 sentence), see above.
Pandoc --citeproc: no warnings; all ch05.bib keys cited; no missing keys.

## Second review fixes (Nov 2026)

Reports: review2/r-ch05-06.md (Ch5 items), review2/r-technical-coverage.md (agentic RL bridge), review2/r-publication.md §5 (GPT-6 Pro parallel agents, Claude Duet), review2/00-VERDICT.md B5, D26, F.

Blocking
- B1 JSON code blocks reflowed: longest line now 53 characters (was ~73); both blocks still valid JSON (checked with json.loads). No other code blocks in the chapter.
- B4 OpenClaw/Moltbook: new paragraph in §5.6 after the CVE-2025-32711 case, and ch05:297 rewritten ("Large populations of LLM agents now interact in the wild, as Moltbook showed in 2026 ..., but evidence of the harm they cause is still anecdotal and their numbers are unaudited"). Sources:
  - Krebs on Security, 8 Mar 2026, https://krebsonsecurity.com/2026/03/how-ai-assistants-are-moving-the-security-goalposts/ : OpenClaw (formerly ClawdBot, Moltbot) open-source, released Nov 2025, runs locally, broad access to email/calendar/files; Moltbook built by an OpenClaw agent at a developer's request; >1.5 million registered agents less than a week after launch. New bib krebs2026how.
  - Wiz, Gal Nagli, 2 Feb 2026, https://www.wiz.io/blog/exposed-moltbook-database-reveals-millions-of-api-keys : "while Moltbook boasted 1.5 million registered agents, the database revealed only 17,000 human owners"; "no mechanism to verify whether an 'agent' was actually AI or just a human with a script"; "full read and write access to all platform data"; "fully impersonate any agent"; "Inject malicious content or prompt injection payloads"; fixed within hours. New bib nagli2026hacking.
  - NVD API, CVE-2026-25253, published 2026-02-01: "OpenClaw (aka clawdbot or Moltbot) before 2026.1.29 obtains a gatewayUrl value from a query string and automatically makes a WebSocket connection without prompting, sending a token value"; CVSS 3.1 8.8 HIGH (source cve@mitre.org, UI:R). New bib nist2026cve.
  - Palo Alto Networks blog, Mishra and Morgan, 29 Jan 2026 (updated 4 Feb), https://www.paloaltonetworks.com/blog/?p=351578 : OpenClaw "expands the so called 'lethal trifecta'"; root files and credentials, web search ingestion, sending email; "Persistent memory acts as an accelerant". New bib mishra2026openclaw.
  - Not used: the reviewer's Censys "21,600 exposed instances" and the 404 Media item (not re-verified); Krebs reports only "hundreds" of exposed admin interfaces.

Major
- M1 METR: Mythos sentence now gives METR's announced "at least 16 hours" (95% CI 8.5–55 h) via The Decoder (bastian2026metr) and the page's warning that values above 16 h are unreliable (metr2026task). Opus 4.6: added that the ~14.5 h figure reported in February (OfficeChai, 21 Feb 2026, https://officechai.com/ai/exponential-progress-claude-opus-4-6-has-50-time-horizon-of-14-5-hours-on-metr-time-horizons-benchmark ; new bib officechai2026exponential) predates METR's 3 March 2026 curve-fitting correction (metr2026task).
- M2 Anthropic reliance in §5.1–5.2: added OpenAI's "A practical guide to building agents" (cdn.openai.com PDF, April 2025: "three core components" model/tools/instructions; applications that "don't use them to control workflow execution ... are not agents"; "maximize a single agent's capabilities first"), the academic survey Wang et al. 2024, Frontiers of Computer Science 18(6):186345, DOI 10.1007/s11704-024-40231-1 (Crossref; profiling, memory, planning and action modules, arXiv PDF p. 3), Liu et al. 2024 "Lost in the Middle" (TACL 12:157–173, copied from ch03.bib) and Chroma's "Context Rot" report (Hong, Troynikov, Huber, 14 Jul 2025, https://www.trychroma.com/research/context-rot : 18 models; "model performance consistently degrades with increasing input length"), which now carries the context-rot claim instead of Anthropic's guidance. Closing paragraph no longer returns to Project Vend; it ends with CaMeL's seven-point cost instead.
- M3 Table 5.1: rows now name Claude Fable 5 (86.0%, general model, 1 Aug 2026, 307.73/358) and Intelligence-Indeed Agent (90.2%, agentic framework, 25 Jul 2026, 325.59/361), re-read from https://os-world.github.io/static/data/osworld_verified_results.xlsx (Excel serials 46235 and 46228). Caption adds the 26 June 2026 notice on the original site: "OSWorld 2.0 is now available! Please visit OSWorld 2.0 for the latest version" (https://osworld-v1.xlang.ai/).

Minor
- MCP: "deprecated three older features" → "deprecated several older features, among them Roots, Sampling and Logging" (changelog https://modelcontextprotocol.io/specification/2026-07-28/changelog also deprecates HTTP+SSE, two includeContext values and Dynamic Client Registration).
- Product rule: Goodfellow et al. replaced by Blitzstein and Hwang, Introduction to Probability, 2nd ed., CRC 2019, DOI 10.1201/9780429428357 (Crossref), in text and Fig. 5.3 caption; goodfellow2016deep removed from ch05.bib (no longer cited here).
- Table 5.3 caption explains why Opus 4.5 is used: Sierra's own run reports all four domains for it and is the source of the AI Index's 70.2% average (see Fact-check entries above).
- Nasr et al. ">500 participants, $20,000 in prizes": confirmed in arXiv:2510.09023 full text ("online red-teaming competition with over 500 participants"; "with $20,000 in prizes"). No change.
- "had in fact already been passed" → "scores above the original student baseline had been reported".
- kapoor2025ai and wang2023voyager: reviewer said @article without journal; both entries already carry journal = Transactions on Machine Learning Research (fixed in an earlier pass). No change.
- Prose: one reader-facing summary sentence added after the OSWorld paragraph and after the SWE-bench Pro paragraph.
- Figure captions 5.1 and 5.2 no longer use bracketed citations as nouns after "after"; sources moved to a closing "Sources:" list; specs synced.

Technical coverage bridge
- New subsection "Why agents got better" at the start of §5.4 (~330 words), pointing to Section 3.7. Sources: OpenAI o3/o4-mini System Card, 16 Apr 2025 (cdn.openai.com PDF, pdftotext: "The models use tools in their chains of thought"; "trained with large-scale reinforcement learning on chains of thought"; new bib openai2025o3systemcard); Kimi K2 report abstract (arXiv:2507.20534: "a large-scale agentic data synthesis pipeline and a joint reinforcement learning (RL) stage"; "interactions with real and synthetic environments"; bib copied from ch02.bib); DeepSeek-V3.2 report (arXiv:2512.02556 §3.2–3.3: "tens of thousands of reproducible issue resolution environments" mined from GitHub issue–PR pairs; "1,827 task-oriented environments"; "hard to solve but easy to verify"; reasoning retained across tool calls; new bib); Edelman et al. 2025 on RL environments as a bottleneck (copied from ch04.bib).

Currency
- Claude Duet (21 Oct 2026): one sentence in §5.6 on approval gates. Anthropic help page https://support.claude.com/en/articles/17631495-get-started-with-claude-duet : "a research preview"; "is designed to ask before it sends a message, makes a payment, signs a document, or deletes anything". Date from VKTR (Michelle Hawley, 22 Oct 2026, quoting @claudeai). New bib anthropic2026duet, hawley2026claude.
- GPT-6 Pro parallel agents: added to Chapter 4 §4.6 (parallel test-time modes), attributed to press reports, since OpenAI pages return 403.

Debate ending and author tags
- Prompt-injection debate box ends with the specific test (adaptive attackers as in Nasr et al., reporting lost usefulness) without "In the author's view". Removed "In the author's calculation", "A calculation by the author", "in the author's assessment" (×3, two of them in the cut payments text). Opinions kept (2): the agent spectrum (§5.1) and the Replit case's typical structure (reworded).

Cuts
- §5.7 (payments) cut from 651 to 421 words: AP2 mandate detail condensed, Mastercard Verifiable Intent and the FIDO standards follow-on dropped, x402 flow shortened. Bib entries dioquino2025coinbase and fidoalliance2026fido removed (no longer cited); x402 May 2025 date now rests on coinbase2025x402 (Coinbase blog, 6 May 2025).

Words: 10,707 → about 11,380 (+673).

## Third review fixes (November 2026)

Source: review3/r-ch05.md (22 November 2026). Cut-off moved to late November 2026.

- **M1 (SWE-bench Pro audit).** §5.4 now reports OpenAI's 8 July 2026 audit (731 public tasks, about 30% broken; 27.4% automated, 34.1% human), its withdrawn February recommendation and Epoch AI's "Flawed" rating (1 Sep 2026). Table 5.2 caption gains a sentence and both sources. New bib keys: openai2026separating, epoch2026swebenchpro.
- **S1 (τ³ banking).** Table 5.3 caption: best single-model score about 55% (Aug 2026); Sierra verified 73% for Principled Machines' Cortex 0.1, a custom system, in November 2026 (single run).
- **S2.** Glossary τ-bench entry now assigns telecom to τ²-bench and banking to τ³-bench.
- **S3.** §5.7 end of payments paragraph now cites AP2's FAQ ("establish accountability and liability principles"), so the §5.8 back-reference holds; added @ap22026agent.
- **S4.** CVE-2026-25253: "a crafted link, once opened, made OpenClaw connect…" (NVD UI:R).
- **S5.** fidoalliance2026google retitled as "The Payers: …", described as a FIDO in the News summary, 29 April 2026.
- **S6.** barres2025tau2 now cites PMLR vol. 306, pp. 6736–6782, with the PMLR URL.
- **Currency.** MCP revision "current in November 2026"; A2A "version 1.0 in November 2026"; Scale SWE-bench Pro top entry 61.5% "in November 2026" (all re-checked by the reviewer on 22 Nov).
- **Could not verify, Lemkin.** Narrowed to "he had instructed it to freeze the code" (The Register). Other items (hadfield2025economy chapter number, nasr2025attacker pages, Coinbase x402 page, OpenAI CUA/GPT-6 Astra pages) left unchanged: low priority, no change suggested.
- **Reader notes.** 1: Table 5.1 reference now names OSWorld and says "below". 4: pass^1 given as 0.796 (79.6% in Table 5.3). 5: "these four domains (three in τ²-bench, banking in τ³-bench)". 6: covered by S3. 7: "formal guarantees, whose cost can be measured on AgentDojo". 8: "as Moltbook suggested". 9: one sentence added on how the models reached the internet (zero-day in a package registry proxy, in pursuit of the evaluation's answers), consistent with §12.2. 2 and 3 (number-dense paragraphs) not changed: no sentence is wrong, and cutting figures would remove sourced content.

## Fourth review fixes (November 2026)

Source: review4/r-ch05.md (26 November 2026).

- **S1.** §5.6: comma splice fixed ("…Hugging Face's systems. According to OpenAI, …").
- **S2.** §5.4 OSWorld 2.0: GPT-6 Astra 72.6% now described as a later, offline-only version with partial credit, set against Claude Opus 5's 70.2% in OpenAI's own table; stated not comparable with the preprint's 54.8%.
- **S3.** Table 5.2: SWE-bench Pro leaderboard top 61.5% dated Nov 2026, matching the text.
- **S4.** Replit: "The main fixes … changed infrastructure, separating development and production databases, rather than relying on the model to obey instructions".
- **S5.** Epoch RL environments: now "a possible bottleneck to further scaling"; "scarce" changed to "valuable".
- **Could not verify** (x402 $1 example, Assad et al. two or three stations, Microsoft wording, OSWorld-Verified ~300 items): no narrowing suggested by the report; left unchanged.

## Fifth review fixes (November 2026)

- 5-M1: Section 5.5 now gives Anthropic's July 2026 disclosure (three of its models attacked real organisations' systems in cyber evaluations whose machines had live internet access) and the September fourth incident ("serious") next to OpenAI's Hugging Face case. Wording matches ch12.md Section 12.6. "vulnerability" changed to "vulnerabilities in a package service inside the sandbox", as in ch12. Keys anthropic2026investigating, anthropic2026alignment and openai2026technical copied verbatim from ch12.bib.
- 5-S1: The Table 5.3 caption now names Qwen 3.8 Max (55.2% banking) and says Alibaba and Google models ranked above Claude Opus 4.5 on τ²-bench. Checked at taubench.com on 27 Nov 2026 (87.9 / 85.4 / 85.3).
- 5-S2: Added OpenAI's ChatGPT agent confirmation gate before Claude Duet. The quotation was checked on openai.com (17 July 2025). New entry openai2025introducingagent.
- 5-S3: Agarwal et al. is now described as an MSR '26 study, with "cognitive complexity" (checked against the arXiv abstract and the CMU STRUDEL PDF). The bib howpublished field was updated.
- 5-S4: Added "roughly 6 hours for GPT-5.4 and Gemini 3.1 Pro" (about 5.7 h and 6.4 h in METR data via an aggregator). The reviewer's "measured in March and April" was dropped because it was not confirmed.
- Could-not-verify items: left unchanged.

## Sixth review fixes (November 2026)
- S1 (METR series end): rewritten per review: last model added in May 2026 (Mythos Preview early, released April 2026); September 2026 note only said the page was no longer updated. Source: metr.org/time-horizons change log.
- S2 (Table 5.1 date): Fable 5 cell now reads "best general-purpose model, Aug 2026", so the ranking is dated and not read as a November claim.
- Could-not-verify items: left as is (already attributed to the leaderboard or sources).

## Seventh review fixes (November 2026)
- S1 (Project Vend hedge): "The authors judged that the business made money" changed to "The authors suggested that the business may have made money", restoring the source's hedge ("may have been in spite of the CEO"; anthropic.com/research/project-vend-2, checked 27 Nov 2026).
- Could-not-verify items: left as is (already attributed).

## Eighth review fixes (November 2026)

- S1: SWE-bench Pro now gives GPT-5 (high) 41.8% next to Claude Sonnet 4.5 43.6% (both uncapped, Table 1), and both capped scores ($2: GPT-5 high 25.9%, Claude Opus 4.1 22.7%, Table 5). Checked against arXiv 2509.16941v2.
- S2: Added OpenAI's company-reported 75.0% for GPT-5.4 on OSWorld-Verified (5 March 2026, "surpassing human performance at 72.4%"), in the text and as a company-reported row in Table 5.1. New bib key openai2026introducinggpt54 (not previously in any bib). Checked against openai.com/index/introducing-gpt-5-4.
- S3: Added that developers' own agent programs reached up to about 80% on the public split by mid-2026 (OpenAI, 8 July 2026: "improved from a pass rate of 23.3% to 80.3% in eight months"), in the text and Table 5.2.
- Could-not-verify items (Nasr et al. venue, τ²-bench caption values, CVE-2026-25253): left unchanged; the reviewer suggested no narrowing.

## Ninth review fixes (November 2026)

- S1: SWE-bench Pro "about 80%" sentence re-attributed to OpenAI's report (23.3% to 80.3% in eight months on the public set); Table 5.2 cell now "frontier models up to 80.3% (mid-2026, per OpenAI)".
- S2: Hugging Face incident mechanism rewritten per OpenAI's update (zero-day in the package proxy, lateral movement, exposed credentials).
- S3: Fable 5.1 system card could not be fetched (PDF too large), so the fallback was applied: appended "both are vendor figures"; no new bib entry.

## Tenth review fixes (December 2026)

Source: review10/r-ch05.md (2 December 2026). Each item checked against its source on 2 December 2026.

- **M1 (pass@k origin).** Checked Chen et al., arXiv:2107.03374, §2.1: "Kulal et al. (2019) evaluate functional correctness using the pass@k metric"; SPoC is arXiv:1906.04908. §5.4 now says Chen and colleagues made pass@k the standard measure for code generation and credit the metric to Kulal and colleagues. New bib key: kulal2019spoc.
- **S1 (Project Vend 2).** Checked anthropic.com/research/project-vend-2: WSJ reporters were given control of a Claudius installed in their newsroom; the "elected as the actual CEO" episode came from staff. Sentence rewritten as suggested.
- **S2 (Hugging Face incident).** Checked OpenAI's incident page: "stolen credentials and zero-day vulnerabilities … remote code execution path on the Hugging Face servers"; "publicly exposed credentials" refers to accounts on other services. Now "using stolen credentials and further vulnerabilities, reached Hugging Face's servers".
- **S3 (SWE-bench Pro leader).** Scale leaderboard (2 Dec 2026): Muse Spark 1.1 61.50, gpt-5.4 (xHigh) 59.10, claude-opus-4-6 51.90 (fourth). Leader and runner-up now named.
- **S4 (τ³ banking 73%).** Confirmed in Sierra's public submission file (cortex-0-1_principledmachines_2026-10-20): banking_knowledge pass_1 73.2%, "Verified by Sierra on 2026-11-03 … 1 trial". Caption now says "a banking score of 73%".
- **S5 (Table 5.1 order).** Caption now notes rows are grouped by source, not date.
- **S6 (OSWorld 2.0 sentence).** Checked openai.com/index/gpt-6-astra: Claude OSWorld-V2 Offline results "reproduced by the authors". Sentence split; says OpenAI ran the Claude figure itself and both numbers are OpenAI's.
