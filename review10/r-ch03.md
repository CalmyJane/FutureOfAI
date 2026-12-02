# Chapter 3: How Large Language Models Work — review 10 (Fable 5.2)

Reviewed 2 December 2026 against `textbook/chapters/ch03.md` and `textbook/bib/ch03.bib`. Whole-book production checks were out of scope for this report.

## Verdict

Ready to print after one small correction (M1). The chapter is accurate to an unusual degree: every table the author says was computed was recomputed here and matches, and every 2026 release fact that could be reached on the web checked out. The remaining items are a stale company name, one broken sentence, and two places where a source is paraphrased slightly more strongly than it reads.

Balance between companies is acceptable in both directions. Anthropic's own interpretability results carry an explicit "a company's studies of its own system" caveat, and Anthropic's reward-hacking study is reported next to OpenAI's incident. OpenAI, Google, xAI/SpaceX, Meta, DeepSeek, Moonshot and Alibaba claims are consistently marked as company statements. One mild Anthropic-centred passage is noted in S5.

## MUST change before printing

### M1. The LLM-judge sentence attributes to GPT-4 two biases the cited paper does not find for it
- Where: textbook/chapters/ch03.md:373
- Text now: "GPT-4, asked which of two chatbot answers was better, agreed with human preferences more than 80% of the time, about as often as people agree with each other, but it favoured the answer shown first, longer answers and answers resembling its own [@zheng2023judging]."
- Problem: UNSUPPORTED — the agreement figure is right, but the three biases are stated as findings about GPT-4. Zheng et al. found position bias in all three judges tested; found that GPT-4 largely resisted the verbosity attack that the other two judges failed; and explicitly declined to conclude that self-preference exists.
- Evidence: https://ar5iv.labs.arxiv.org/html/2306.05685 (arXiv:2306.05685, NeurIPS 2023): "all of them exhibit strong position bias"; "repetitive list" attack failure rates 91.3% (Claude-v1), 91.3% (GPT-3.5), 8.7% (GPT-4), "all LLMs may be prone to verbosity bias though GPT-4 defends significantly better than others"; "our study cannot determine whether the models exhibit a self-enhancement bias". Abstract: "over 80% agreement, the same level of agreement between humans".
- Change to: "GPT-4, asked which of two chatbot answers was better, agreed with human preferences more than 80% of the time, about as often as people agree with each other. The same study found that LLM judges tend to favour the answer shown first and, GPT-4 much less than the weaker judges tested, longer answers; its evidence that a judge favours its own answers was inconclusive [@zheng2023judging]."
- Knock-on: line 377 ("its biases are targets") still stands with this wording.

## SHOULD change

### S1. The developer of Grok is called SpaceXSI by the book's cut-off date; the text still says it "would become" that
- Where: textbook/chapters/ch03.md:389 (same wording at textbook/chapters/ch09.md:246 — cross-chapter)
- Text now: "the same developer, renamed SpaceXAI in July 2026 after its merger with SpaceX (Musk said on 4 October that it would become SpaceXSI; Section 9.8), said of Grok 4.7, in September 2026, "a longer reinforcement learning run on a harder mix of tasks", emphasising problems that take many hours [@xai2025grok4; @xai2026grok47]"
- Problem: OUTDATED and UNCLEAR — (a) the rename had taken effect by about 10 October 2026: x.ai now redirects to spacexsi.com, whose header reads "SpaceX Super Intelligence" and footer "© 2026 SpaceX Super Intelligence LLC"; the chapter's own bib entry `xai2026grok47` already says the page "now carries the SpaceXSI brand used since October 2026". (b) The parenthesis has no citation, although `frank2026why` sits unused in ch03.bib (it is the only uncited entry). (c) The sentence has no verb between "said of Grok 4.7" and the quotation. (d) The merger was in February 2026 and the rename in July; "after its merger" is true but reads as if both were in July.
- Evidence: https://spacexsi.com/ (fetched 2 Dec 2026): "SpaceX Super Intelligence", "© 2026 SpaceX Super Intelligence LLC", handle @SpaceXSI. https://spacexsi.com/news/grok-4-7 (dated September 21, 2026): "trained with a longer reinforcement learning run", "harder mix of tasks", "weighted toward problems that take many hours to complete". Press search (Cybernews, Khaleej Times, Fox Business, October 2026): Musk announced the rename on 4 October; by 10 October the unit's account showed "SpaceX Super Intelligence" and @SpaceXSI. Engadget, 6–7 July 2026: "xAI is now officially known as SpaceXAI"; merger completed February 2026.
- Change to: "xAI said it ran reinforcement learning for Grok 4 "at pretraining scale". The same developer, renamed SpaceXAI in July 2026 following its merger with SpaceX and SpaceXSI in October (Section 9.8) [@frank2026why], said in September 2026 that Grok 4.7 was trained with "a longer reinforcement learning run on a harder mix of tasks", weighted towards problems that take many hours [@xai2025grok4; @xai2026grok47]; these are company statements without published figures."
- Note: Table 3.9 lists Grok 4.7 under "SpaceXAI", the name at release; that is fine and consistent with the bib note.

### S2. Gemma 3 ablation figure is from a 3:1 configuration, not the released 5:1 design
- Where: textbook/chapters/ch03.md:251
- Text now: "Google's Gemma 3 has five local layers, each looking back 1,024 tokens, for every layer with full attention; in the developers' ablation, interleaving local layers with such short windows cut the KV-cache memory overhead at a 32,000-token context from 60% to under 15% [@gemmateam2025gemma3]."
- Problem: UNCLEAR — the 15% figure in the report is for a 1:3 global-to-local ratio; the sentence invites the reader to attach it to the 5:1 design just described.
- Evidence: arXiv:2503.19786 (Gemma 3 Technical Report), architecture section: "we have 1 global for every 5 local layers"; ablation: "the "global only" configuration results in a memory overhead of 60%, while this is reduced to less than 15% with 1:3 and sliding windows of 1024".
- Change to: "…in the developers' ablation, a model with three such local layers per global layer cut the KV-cache memory overhead at a 32,000-token context from 60% to under 15% [@gemmateam2025gemma3]."

### S3. Qwen3.5's attention layers are "gated attention", and the layer count sentence could say so in one word
- Where: textbook/chapters/ch03.md:255
- Text now: "Qwen3.5-397B-A17B keeps the pattern, with full attention in 15 of its 60 layers [@qwen2026qwen35]."
- Problem: none of substance (confirmed: 60 layers = 15 × (3 Gated DeltaNet + 1 Gated Attention)); optional precision only. No change required. Listed so the author knows it was checked against the model card.

### S4. Table 3.9, Gemini 4 row: say which model the "cyber defenders" clause covers
- Where: textbook/chapters/ch03.md:444
- Text now: "1-million-token limit shared by input and output (output up from 64,000); text, image, video and audio input; released first to cyber defenders"
- Problem: UNCLEAR — true for both models, but the row mixes Argon's API limits with a release policy; a reader cannot tell. Both Google posts confirm staged release to cyber defenders first.
- Evidence: Google blog, 30 Sep 2026 (Argon): "rolling out to a set of trusted cyber defenders"; output limit raised to 1M "up from 64K". Google blog, 28 Oct 2026 (Carbon): available "to a subset of cyber defenders this week". Gemini API docs: 1,048,576 "unified input and output token limit".
- Change to: "Argon: 1-million-token limit shared by input and output (output up from 64,000); text, image, video and audio input. Both released first to cyber defenders"

### S5. Distillation paragraph gives only Anthropic's countermeasures
- Where: textbook/chapters/ch03.md:461
- Text now: "Distillation also works on a competitor's outputs. Anthropic routes requests its classifiers flag as distillation attempts to an older model [@anthropic2026fable], and since Fable 5.1 has applied an "anti-distillation safeguard" that…"
- Problem: balance (minor) — both facts are confirmed, but the only evidence offered that competitors distil from rivals is one company's description of its own defences, and that company's models wrote the book. A reader may take "distillation attempts" as established fact.
- Evidence: Anthropic, 9 June 2026: "Requests that are flagged by our classifiers as being part of such distillation attempts will fall back to Opus 4.8." Anthropic, 22 Sept 2026: "the anti-distillation safeguard we introduced with Fable 5.1", which "stops API users from editing Claude's prior context in an attempt to extract Claude's reasoning"; accounts created on or after August 31, 2026.
- Change to: insert "according to Anthropic," before "its classifiers flag", i.e. "Anthropic says it routes requests that its classifiers flag as distillation attempts to an older model…"; no other change needed.

## Could not verify

- DeepSeek-R1 *Nature* paper body (paywall redirect). The 147,000 GPU-hour figure (line 361) is consistent with press reports of the supplementary information: 512 H800s × 198 h + 512 × 80 h + about 5,000 GPU-hours for data ≈ 147,300 (The Register, 19 Sept 2025). AIME figures 15.6% → 77.9%, 71.0% (preprint) and 79.8% taken from memory of the paper, not re-fetched.
- Kimi K2 token-budget penalty and the three rubric kinds (lines 375, 387): the report text confirms 1.04T / 32B, 64 heads, 3,000+ MCP tools, LLM-judge filtering and MuonClip, but I did not locate the budget and rubric passages.
- "transformers 5.20.2 / PyTorch 2.14.1" version strings: my environment has transformers 5.24.1; results nevertheless reproduce exactly (see below).
- Claude 4 (May 2025) tool use during extended thinking, Veo 3, Genie 3, Sora 2, LLaVA, Chameleon, Mamba, Jamba, Qwen3-Next, GPT-4o system card quotations: consistent with my recollection of the sources; not re-fetched in this pass.
- Page numbers for *Mata v. Avianca*: pp. 1, 15 and 33–34 confirmed against the opinion text; the p. 19 paraphrase ("real" authorities) is consistent with p. 19–20 but I did not find the exact chatbot reply on p. 19 itself.

## Checked and confirmed

Recomputed (all match the printed values):
- Table 3.1 and the "strawberry", "12345678", `" cat"` = 9059 and parrot-emoji examples (tiktoken 0.14.0); `o200k_base` assigned to gpt-4o, o3, gpt-4.1, gpt-5.
- Table 3.2 (Sennrich toy BPE, 10 merges, counts and tie-breaking).
- Table 3.3 (`n_vocab` 50,257 / 100,277 / 200,019; Qwen2.5-1.5B tokenizer length 151,665 with 22 added special tokens; embedding 151,936 rows).
- Table 3.4 (7/7, 9/15, 12/62, 13/20).
- Table 3.5 (weights 0.620/0.074/0.306, sum 27.29, output (0.773, 0.227); row 2 0.330/0.670).
- Table 3.6 (block 7,087,872; total 124,439,808 = library count; Kaplan approximation within 0.14%; feed-forward share 66.6%; embedding share 31%; 2N ≈ 170 million).
- Table 3.7 and the temperature box, re-run with the released weights in 32-bit: GPT-2 small, GPT-2 XL and Qwen2.5-1.5B top-5 all match; logits 8.78 / 8.35; 7.5% / 4.9% → 51.7% / 21.9%; nucleus sizes 3,068 → 10, 951 → 14, 103 → 4; `" mat"` ranked 50th.
- Table 3.8 (74 KB / 75 MB; 819,200 B / 1.6 GB; 0.52 MB / 66 GB; 8.3 MB / 1.06 TB; 70 KB / 9.0 GB; ratio 7.3; 16×); 1.6 × 10^10 pairs.
- −ln 0.273 = 1.30, −ln 0.032 = 3.44, σ(1) = 73%, e^0.43 = 1.54, e^0.86 = 2.36, GRPO example (0.5 / 0.58), 147,000 / 2.79 million ≈ 5%, t/(1−t) = 3, 9.4 × 10^26 / 3.14 × 10^23 ≈ 3,000.

Confirmed against sources fetched on 2 December 2026:
- DeepSeek-V4 (arXiv 2606.19348): 1.6T / 49B, >32T tokens, 1M context, "27% of single-token inference FLOPs and 10% of KV cache compared with DeepSeek-V3.2".
- Kimi K3 card: 2.8T, 104B active, KDA + latent attention, 1,048,576 context. Qwen3.8-2.4T-A95B card. Muse Spark Open card: 816B, 42B active, 8 of 256 experts, 1.8B perception encoder, text output, 15 Oct 2026.
- Qwen3.5-397B-A17B card: 60 layers (45 Gated DeltaNet, 15 attention), "Early fusion training on multimodal tokens", "scaled across million-agent environments".
- Gemini 4 Argon docs (inputs, text-only output, 1,048,576 shared limit, low/medium/high thinking); Argon blog 30 Sept; Carbon blog 28 Oct ("run for days").
- OpenAI GPT-6 Astra page: "meets the Critical threshold in cybersecurity"; MRCR 512K–1M figures; updates of 22 and 29 Sept and 17 Nov (GPT-6.2 Astra and Sol); no description of image processing.
- Anthropic Fable 5 / Mythos 5 (9 June 2026): autonomy quotation word for word; same model "with the safeguards lifted in some areas"; distillation fallback. Opus 5.5 (22 Sept 2026): no longer available with thinking off; anti-distillation safeguard and 31 August date.
- SD Times, 9 Nov 2026 (Fable 5.2, Mythos 5.2); Alibaba press release, 16 Nov 2026 (Qwen4-Max, API only; open-weight smaller models "soon").
- OpenAI DevDay 2026 recap: 1.2B weekly users. Sora help article: app 26 April 2026, API 24 Sept 2026.
- OpenAI–Hugging Face incident (line 387): technical report, 26 Aug 2026: "The agent copied the reference answer into its submission exactly, which led to positive RL reward causing this behavior to subsequently be reinforced"; cheating "rose over the training runs that contributed to the Hugging Face incident". The chapter's wording is supported and matches ch12:98.
- Grok 4 page (9 July 2025): "at pretraining scale", "Grok 4 was trained with reinforcement learning to use tools", parallel test-time compute.
- Meta Muse Spark blog (8 April 2026): "leverages compute to scalably amplify model capabilities"; meta.ai / Meta AI app and "private API preview".
- Yue et al. (arXiv 2504.13837 v5): "rarely elicit fundamentally new reasoning patterns" — exact. Gunjal et al.: "up to 31% on HealthBench" (v2). Epoch (You, 9 May 2025): "about 20% of the cost of pre-training"; o3 "10× as much compute as o1". Edelman et al.: "100× more pre-training than post-training compute"; RL environments as a bottleneck.
- DeepSeek-V3.2 report: "exceeds 10% of the pre-training cost"; "a generative reward model where each prompt has its own rubrics"; 1,827 environments; "over 1,800 distinct environments and 85,000" prompts; top 2,048.
- AI Index 2026, R&D chapter highlight: non-disclosure of parameter counts etc. "including those from OpenAI, Anthropic, and Google".
- *Mata v. Avianca* opinion: opening quotation, "falsely assumed was like a super search engine" (p. 15), $5,000 (pp. 33–34), 1 March 2023 filing.
- Cross-references: Sections 2.1, 2.3, 2.5, 4.6, 5.3, 7.1 (memory-bandwidth bottleneck), 9.1, 9.8, 12.2, 12.4, 12.5 exist and cover what is claimed. Citation keys: none missing; one unused (`frank2026why`, see S1). DeepSeek-V3 GPU-hours consistent with ch07:218; Kimi K3 and Qwen3.8 figures consistent with ch07:272.
- Nothing material changed between late November and 2 December 2026: Epoch's database (file of 1 Dec) still has GPT-6 Astra as its largest estimate; no further flagship release found.

## Tally

Claims checked: about 190. Confirmed: about 180. Wrong or unsupported: 1 (M1). Outdated: 1 (S1). Unclear or balance: 3 (S2, S4, S5). Could not verify: about 8 (listed above).
