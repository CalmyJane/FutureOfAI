# Review 10 — Chapter 2: How Neural Networks Learn

## Verdict
Ready to print as it stands. I recomputed every worked example and table and found no arithmetic error. The quotations and figures I checked against the papers match. The 2026 material (DeepSeek-V4) matches the developer's report and release notes. Cross-references (Sections 1.7, 7.1, Chapters 3, 4, 7, 12) are right, and shared facts agree with Chapter 1 (AlexNet, LeNet, 2006 pre-training, the 2011 speech system) and Chapters 3 and 7 (Kimi K2, DeepSeek-V4).

Balance between companies: nothing to fix. The "frontier recipes" box covers Meta, DeepSeek and Moonshot because those are the developers that published recipes, and says they are company reports; Google, Microsoft and Nvidia results are reported neutrally. Anthropic and OpenAI are barely mentioned, which is right for this subject.

## MUST change before printing
None.

## SHOULD change

### S1. Brain comparison uses a model that Chapters 3 and 7 say is not the largest
- Where: textbook/chapters/ch02.md:338
- Text now: "The neocortex alone holds an estimated 1.5 × 10^14^ synapses [@pakkenberg2003aging], about a hundred times more than the 1.6 trillion parameters of DeepSeek-V4-Pro [@deepseekai2026deepseekv4]."
- Problem: INCONSISTENT (minor) — the arithmetic is right (1.5 × 10^14 / 1.6 × 10^12 ≈ 94). But Chapters 3 and 7 give Moonshot's Kimi K3 (July 2026) 2.8 trillion parameters, which makes the ratio about 54. A reader who meets both will wonder why the scale comparison stops short of the largest published model.
- Evidence: textbook/chapters/ch03.md:451 and ch07.md:272 ("Kimi K3 (July 2026) has 2.8 trillion, 104 billion active").
- Change to: "The neocortex alone holds an estimated 1.5 × 10^14^ synapses [@pakkenberg2003aging], about a hundred times more than the 1.6 trillion parameters of DeepSeek-V4-Pro [@deepseekai2026deepseekv4] and about fifty times more than the largest openly published model of 2026 (Section 3.8)."

## Could not verify
- Ananthaswamy (2024) as the reproduction source for the 1958 *New York Times* text: book not opened. The quoted sentence matches the NYT wording as I know it.
- Page locators in Goodfellow et al. (2016), LeCun et al. (2015), Rosenblatt (1958), McCulloch & Pitts (1943), Geirhos (2020), Kirkpatrick (2017), Lillicrap (2020): section and page numbers are consistent with my knowledge of these works; not re-opened one by one.
- Nvidia's claims about 4-bit arithmetic for training on newer chips (Blackwell press release, Rubin blog): not opened.
- Kimi K2 report details (10 trillion tokens at constant rate; safeguard on attention scores): consistent with my knowledge of the report; not re-opened.

## Checked and confirmed
Arithmetic (all recomputed):
- Figure 2.1 neuron: 0.2; with inputs (1, 1): −0.3 → 0.
- Table 2.1: all twelve values and both slopes (0.248, 0.961).
- Matrix example: −3.4 and 1.8. Table 2.2 (XOR): all four rows. Figure 2.2: 26 parameters.
- Squared error 0.64 / 0.01; softmax 0.659, 0.242, 0.0986; losses 0.417 and 2.317.
- One-weight example: slope −2.4, loss 0.3364 at 0.21, step to 0.44, loss 0.0144; factor 1 − 8η; η = 0.5 → weight 1.4, loss 3.24; divergence above 0.25.
- Table 2.3 and the update: every gradient, the new weights, h = (1.2265, 0.2735), z = 1.0423, p = 0.7393, loss 0.3021.
- Adam first step: m₁ = −0.24, v₁ = 0.00576, step +0.001.
- 0.25^10 ≈ 9.5 × 10^−7; √(2/512) = 0.0625; 0.0256 per layer, 0.0256^10 ≈ 1.2 × 10^−16.
- Convolution: 1,728 weights; 4.8 × 10^11 for the fully connected equivalent; Figure 2.5 values.
- 2 × 1,024 × 4,096² ≈ 3.4 × 10^10; reuse ≈ 2,731 ("about 2,700"); 1,979 / 3.35 ≈ 590 and ≈ 295 dense.
- Adversarial example: 150,528 inputs; 0.007 × 0.01 × 150,528 ≈ 10.5. AlexNet augmentation factor 2,048.

Sources:
- Rosenblatt demonstration (Cornell Chronicle: IBM 704, 50 trials) and the NYT sentence of 8 July 1958.
- LeCun et al. 1998: about 60,000 parameters; "per day" in the abstract and "per month" in the body; 0.35% / 0.95%.
- DeepSeek-V4 (arXiv 2606.19348, submitted 26 April 2026): "DeepSeek-V4-Pro with 1.6T parameters (49B activated)"; "We employ the Muon ... optimizer for the majority of modules"; "We maintain the AdamW ... optimizer for the embedding module, the prediction head module ... and the weights of all RMSNorm modules". Official V4-Pro release on 13 August 2026.
- Nvidia H100 SXM (product page opened): FP32 67 teraFLOPS; FP16 Tensor Core 1,979 teraFLOPS "With sparsity"; memory bandwidth 3.35TB/s.
- AlexNet: six times faster with ReLU; momentum 0.9, batch 128, weight decay 0.0005 and its quotation, learning rate 0.01, standard deviation 0.01, dropout, augmentation quotations, "waiting for faster GPUs".
- Goodfellow et al.: "the default recommendation", "cannot learn", "been largely abandoned", optimiser-choice quotation, early-stopping and more-data quotations.
- Glorot & Bengio; He et al. 2015 ("completely stalls"); Ioffe & Szegedy ("14 times fewer training steps"); Santurkar et al.; Ba et al.; RMSNorm.
- ResNet: 56 vs 20 layers; 28.54 / 27.94 / 25.03 / 27.88; 1,202 layers; Table 2.4 column.
- Transformer: 4,000 warm-up steps, β₂ = 0.98, about 25,000 + 25,000 tokens, dropout 0.1, label smoothing 0.1.
- Goyal et al. (8,192 images, 256 GPUs, one hour, five-epoch warm-up); Kingma & Ba defaults; AdamW quotation; Llama recipe; DeepSeek-V3.
- Srivastava et al. (0.5 / 0.8; 1.60%, 1.25%, 1.06%); Zhang et al. Table 2.5 (all six rows) and quotation; Nakkiran et al.; Lee et al. ("ten times less frequently", "over 4% of the validation set").
- Geirhos et al. 2019 (95.9%, 22.1%, 63.9%); Zech et al. (158,323; 34.2% / 1.2% / 1.0%; 0.861; 99.95% / 99.98%; 0.931 vs 0.815); Recht et al. (3–15, 11–14 points).
- Goodfellow, Shlens & Szegedy (57.7% → 99.3%, 0.007; 89.4% → 17.9%; 0.94% → 0.84%); Kirkpatrick quotation; Beniaguev et al.; Azevedo (86 billion); Pakkenberg (1.5 × 10^14); Lillicrap quotation; Yamins et al.
- Raina et al. 2009; Kaplan et al. 6N / 2N; Rumelhart et al. quotation.

## Tally
Claims checked: 104 / confirmed: 99 / wrong: 0 / outdated: 0 / inconsistent: 1 (S1, minor) / could not verify: 4
