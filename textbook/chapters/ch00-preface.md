# Preface {.unnumbered}

This book reports what is known about artificial intelligence as it stands in November 2026, how it is known, and how well. It covers how the technology works, what has driven its progress, what it is already doing to jobs, science, media and public life, how it fails, and how governments are trying to control it. No programming is assumed, but the book does not avoid technical detail. Where an equation is the clearest way to explain a mechanism, the equation is given, together with a plain-language explanation and a worked number.

Much public discussion of AI rests on anecdotes, company announcements and forecasts presented as facts. This book tries instead to show the evidence behind each claim and how strong it is. In the chapters, every paragraph that states a fact cites its sources. To keep the text readable, sources are not cited inside the sentences. A line at the foot of each page lists the numbers of the sources used on that page, and the numbered list of more than 1,200 references at the end of the book gives the full details. Tables and figures name their sources by the same numbers in their captions. Where the evidence is clear, the book says so plainly. Where informed people disagree, it sets out the strongest evidence on each side.

## How the book is organised

The fourteen chapters fall into five parts.

**Part I, How AI Works (Chapters 1–4),** builds the technical foundation. Chapter 1 traces the history of the field from the 1950s and the competing definitions of "AI". Chapter 2 explains how neural networks learn, from a single artificial neuron to deep networks, with worked examples of backpropagation and convolution. Chapter 3 does the same for large language models: tokenisation, embeddings, attention, the transformer, pre-training, and the later stages of training that turn a text predictor into an assistant or a reasoning model. Chapter 4 examines the scaling laws that have driven most recent progress, and the evidence on where their limits lie.

**Part II, The Frontier (Chapters 5–7),** follows the main technology trends. Chapter 5 covers agents: systems that use tools and act over many steps. Chapter 6 looks at AI in science, mathematics, protein design and engineering, and at contested claims of discovery. Chapter 7 turns to the physical and economic side of AI: chips, supply chains and export controls, data centres, electricity and water, the concentration of costs, openly released models, and attempts to govern AI through its computing power.

**Part III, Society and Economy (Chapters 8–10),** examines effects on people. Chapter 8 reviews the evidence on work, productivity and the labour market, including the hidden human labour behind AI systems. Chapter 9 covers information, media and democracy. Chapter 10 looks at education, health and everyday life.

**Part IV, Risk, Safety and Governance (Chapters 11–13),** asks what can go wrong and what is being done about it: the main categories of risk and the evidence for each (Chapter 11), the technical work on alignment, interpretability and evaluation (Chapter 12), and law and policy in the European Union, the United States, China, the United Kingdom and international bodies, including the disputes over copyright and personal data (Chapter 13).

**Part V, The Decade Ahead (Chapter 14),** examines how AI forecasts are made and how good they have been, sets out the main uncertainties for the next ten years, and proposes ten research programmes on problems that current forecasts and evaluations leave out. These proposals, and the bottom line that ends the book, are where the author argues most directly for a position, and they are labelled as such.

Four kinds of box appear in the text. **Concept** boxes define an idea precisely. **Case study** boxes examine a real event in detail. **Debate** boxes set out a contested question with the best evidence on each side. **Going deeper** boxes give additional technical detail. Each chapter ends with annotated suggestions for further reading, and technical terms are collected in the glossary.

## How to read this book

The chapters can be read in order or on their own; cross-references point to where a concept is first explained. Chapters 2 to 4 are the most technical. Their equations and *Going deeper* boxes can be skipped without losing the thread, because the main text states each result in words.

Where a source is long, the source line at the foot of the page gives the exact place in brackets after the reference number, such as an article of a law or the pages of a book.

## How evidence is labelled

Claims about AI vary enormously in how well they are supported, and the text signals the kind of source in the sentence itself:

- **Peer-reviewed research** and **official statistics or legal texts** are cited without a label. This is the strongest evidence available, though not infallible.
- **Preprints and working papers**, posted publicly before (or without) peer review, are labelled as such where they are first mentioned in a chapter. In AI and in economics, many important results first appear this way.
- **Reports from research institutions** such as Epoch AI, METR, the International Energy Agency or the Stanford AI Index are named, so that readers can judge their methods.
- **Company claims**, such as benchmark results in a product announcement or a company's account of its own safety testing, are attributed to the company ("according to the company", "OpenAI reports"). They may be accurate, but they have not been checked independently. Companies' accounts of their own failures are reported as fully as their accounts of success.
- **Company usage data and leaderboards**, such as a developer's figures for weekly users or a public ranking of models, are named as such: they measure what their owners choose to measure.
- **Company technical reports**, even when posted on arXiv, are treated as company claims where they report performance, and as the company's own account of its methods, which outsiders usually cannot check.
- **Commentary**, such as magazine columns, editorials and essays, is identified as such.
- **News reports** are named ("according to Reuters") where they are the only available source for an event; where a primary document exists, the book cites it instead.
- **Research by banks and consultancies** is labelled as such, for the same reason.
- **Opinions and forecasts** are attributed to the people who hold them, and where a person has a stake in the question, such as the head of a company that would gain from a policy, the stake is stated.

Where a figure redraws published data, its caption names the source; where a diagram is schematic, the caption says so. Numbers marked as computed by the author (for example the tokenisation and probability tables in Chapter 3) were produced with publicly available models and software, and the settings are given. Worked examples, calculations and tables that name no source are the author's own; they apply sourced figures or standard methods and are not separately labelled in the text. Throughout, "the author" means the book as directed and approved by Calmy Jane: calculations so labelled were carried out by the AI agents described below and recomputed in review, and opinions so labelled are positions the author has adopted. Where the book gives an opinion rather than a finding, the sentence says so.

## What "as of November 2026" means

The evidence in this book was gathered and checked between October and early December 2026. Some of it will date quickly: the names of the leading models, benchmark scores, the details of export controls, and which provisions of new laws are in force. Other parts will last much longer: how neural networks learn, why scaling works, how to read a randomised trial, what makes a risk hard to govern. Time-sensitive numbers are given with the year they refer to, so that readers can look for newer figures and compare. Dollar amounts are US dollars.

## How the book was made

**Most of this book was generated by AI.** The chapters were researched, drafted and revised by large language models, chiefly Claude Opus 5.5 and Claude Fable 5.2, made by Anthropic, working as a set of software agents under the author's direction. The figures, tables, index and cover were produced by the same agents. The same models also checked the result: separate instances, which had not seen the earlier work, read each chapter as a reader would, checked its statements against the cited sources wherever those sources could be read online, and recomputed its worked examples. Several such review rounds were run. In one of them about 2,600 statements were checked against their sources; the later rounds, run as final checks before printing, re-examined the facts in every chapter again. The errors and out-of-date statements these rounds found were corrected before printing, except where a finding was judged on re-checking to be mistaken or a matter of style. Books, paywalled articles and some websites could not always be opened; claims that rest on them were recorded as unverified in the project's working logs, which are not published.

The author chose the subject and the scope, set the rules for how evidence is used and labelled (described above), made the editorial decisions, and approved the text for publication. The author did not write most of the sentences in it. At the time of printing, no independent human expert has reviewed the book.

Readers should know what this means. The models that wrote this book are among those it describes, and Anthropic, which made the models that did most of the writing, is among its subjects; the text tries to treat them as it treats every other company, and readers can judge whether it succeeds. AI-written text can be fluent and wrong at the same time. The checks reduce that risk but do not remove it: every review round found quotations that did not match their sources and figures that had been overtaken by events. Every source is listed, so that readers can look up the evidence behind any statement, although some sources are books or paywalled articles. Corrections are welcome and can be sent through the publisher; responsibility for the published text, including its errors, lies with the author.

Calmy Jane, November 2026
