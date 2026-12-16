---
layout: post
title: "Notes from NeurIPS 2026 in Sydney"
date: 2026-12-16 09:01:00 +0900
permalink: /2026/12/16/neurips-sydney-en/
description: "A week of talks, posters, and workshops on learning from tables, simulating physical systems, and testing AI-generated hypotheses."
lang: en
---

<div lang="en" class="sydney26" markdown="1">
<style>
.sydney26{line-height:1.75;overflow-wrap:anywhere}.sydney26 img{display:block;margin:1.5em auto .5em;max-width:100%;height:auto}.sydney26 table{display:block;overflow:auto;font-size:.92em;border-collapse:collapse}.sydney26 td,.sydney26 th{padding:.45em .65em;border-bottom:1px solid #9998;min-width:5em}.sydney26 h2,.sydney26 h3{scroll-margin-top:6rem;line-height:1.5;margin-top:2em}.sydney26 summary{cursor:pointer}
</style>

[日本語で読む](/2026/12/16/neurips-sydney/)

I spent December 6–12 at NeurIPS 2026 in Sydney, Australia. The International Convention Centre Sydney, on Darling Harbour, hosted the Expo and tutorials at the start of the week, three days of main conference sessions, and two days of workshops.

The Conference on Neural Information Processing Systems (NeurIPS) is one of the leading conferences in machine learning and artificial intelligence. For its 40th edition, it took place in three cities for the first time. The organizers reported 29,910 participants from 114 countries. Sydney alone drew 18,518 people from 97 countries, including 534 from Japan.

I presented a poster at the AI for Science Workshop entitled “BranchReplay: Certifying the Minimum Feedback Depth for Adaptive Measurement Plans.”

At the posters I kept hearing how much had changed in the six months since the authors wrote their papers. I especially enjoyed hearing what they had tried since submission and where they were still stuck.

<details><summary>Contents</summary><ol><li><a href="#section-1">Three cities and a week in Sydney</a></li><li><a href="#section-2">Submissions, decisions, and an earlier meta-review</a></li><li><a href="#section-3">What changed when reviewers could use AI?</a></li><li><a href="#section-4">Three themes I kept encountering</a></li><li><a href="#section-5">Six invited talks in Sydney</a></li><li><a href="#section-6">Invited talks in Paris and Atlanta</a></li><li><a href="#section-7">Notes from the Expo and tutorials</a></li><li><a href="#section-8">Posters and related papers</a></li><li><a href="#section-9">Predicting from a table with TabPFN</a></li><li><a href="#section-10">From handwritten digits to house prices</a></li><li><a href="#section-11">The bias that survives model averaging</a></li><li><a href="#section-12">DUST transfers the direction of a relationship</a></li><li><a href="#section-13">EmBER and the choice of past experience</a></li><li><a href="#section-14">What counts as unseen data?</a></li><li><a href="#section-15">How wide should a prediction interval be?</a></li><li><a href="#section-16">Evaluation costs and when to stop</a></li><li><a href="#section-17">Comparing representations of neural activity</a></li><li><a href="#section-18">Time series foundation models and physical simulation</a></li><li><a href="#section-19">Rose Yu and the case for multiple weather forecasts</a></li><li><a href="#section-20">What coarse simulations can teach us about extremes</a></li><li><a href="#section-21">Two models that both predict 100</a></li><li><a href="#section-22">Aditi Krishnapriyan on simulation and observation</a></li><li><a href="#section-23">EB-FM and variation hidden in noisy images</a></li><li><a href="#section-24">Anna Scaglione on what changes when a grid is rewired</a></li><li><a href="#section-25">TagBO and the meaning of similar materials</a></li><li><a href="#section-26">Generating, selecting, and reranking candidates</a></li><li><a href="#section-27">What if we all ask the same AI for research ideas?</a></li><li><a href="#section-28">Mario Krenn and machines that design optical experiments</a></li><li><a href="#section-29">Adam Zsolt Wagner on proofs, trust, and stories</a></li><li><a href="#section-30">Charlotte Deane and a mislabeled sample</a></li><li><a href="#section-31">Agents & Simulations and the value of an extra calculation</a></li><li><a href="#section-32">Reading an AI research log with SplatLab and IAB</a></li><li><a href="#section-33">CaMeL-NOVA and instructions on a screen</a></li><li><a href="#section-34">Posters on how agents learn and how we evaluate them</a></li><li><a href="#section-35">The Verification Gap</a></li></ol></details>

<h2 id="section-1">Three cities and a week in Sydney</h2>


| Venue | Local dates in December | Participants |
|---|---|---|
| Sydney | 6–12 | 18,518 |
| Atlanta | 9–13 | 6,765 |
| Paris | 9–13 | 4,627 |

In Sydney, students made up 33.7% of attendees, academics 36.9%, industry participants 24.0%, and exhibitors 5.4%. A walk from one session to another could take ten minutes across the theaters, meeting rooms, and exhibition halls.

| December | Sydney program |
|---|---|
| 6 | Expo demonstrations and talks |
| 7 | Tutorials on fundamentals and recent research |
| 8–10 | Invited talks, oral presentations, and six three-hour poster sessions |
| 11–12 | Workshops and competitions |

With roughly 1,000 posters per session, a tour of every poster would have left about eleven seconds per paper, travel included. I spent most of my time in probabilistic methods, data-centric AI, and learning theory. People were active on the conference app, which made it easy to find others with similar interests and meet during breaks.

<figure style="margin:1.6em 0"><img src="/assets/neurips26/poster-hall.jpg" alt="Poster aisles at ICC Sydney"><figcaption>The aisles at the Sydney poster session. Rows of posters stretched to the far end of the hall.</figcaption></figure>

[Conference dates](https://neurips.cc/Conferences/2026/Dates) · [Program chairs’ report](https://blog.neurips.cc/2026/12/04/reflections-on-the-neurips-2026-main-track-review-process/)

<h2 id="section-2">Submissions, decisions, and an earlier meta-review</h2>


Valid main-track submissions rose about 42% from 21,575 last year. Of the 7,899 accepted papers, 112 earned oral presentations and 292 received spotlights. The other 7,495 went into the poster category.

| Track | Submissions | Accepted | Acceptance rate |
|---|---|---|---|
| Main | 30,709 | 7,899 | 25.7% |
| Evaluations and Datasets | 3,757 | 970 | 25.8% |
| Position Papers | 1,070 | 137 | 23.4% of 586 assessed |

The opening figures add up to 9,006 accepted papers. Position papers make an evidence-based case for a particular view, such as a direction the field should take. Workshops reviewed their own submissions separately.

The main track involved 30,851 reviewers, 3,257 area chairs, and 239 senior area chairs. In double-blind review, authors and reviewers do not see each other’s names. Several reviewers read each paper, an area chair synthesizes their assessments, and authors can respond before the final discussion and decision.

This year, area chairs provided an initial meta-review before the author response. If one reviewer wants an extra baseline and another questions a theoretical assumption, it helps to know which concern is likely to determine the decision. There is only so much space in a rebuttal.

<h2 id="section-3">What changed when reviewers could use AI?</h2>


Volunteers in the organizers’ experiment reviewed papers under three conditions. Median self-reported review time was 240 minutes without a large language model (LLM), 180 with unguided access, and 180 with guidance. Area chairs saw no clear improvement in review quality.

The hour between medians tells us little about how much time each person saved. Nor does the absence of a clear difference establish equivalent quality. I’d like to know where assistance helped reviewers catch a flawed experiment or suggest a change an author could actually try.

Outside the experiment, generative AI use in reviewing was prohibited. Organizers reported violations by 197 reviewers and 35 area chairs. They rejected 550 submissions as a result, 185 of which would otherwise have been accepted.

[Experimental design](https://neurips.cc/Conferences/2026/ai-reviewing-experiment) · [Organizers’ report](https://blog.neurips.cc/2026/12/04/reflections-on-the-neurips-2026-main-track-review-process/)

<h2 id="section-4">Three themes I kept encountering</h2>


The program spanned statistics, optimization, learning theory, language, vision, robotics, and scientific computing. Three topics recurred in the sessions I attended.

### Where to spend the next hour of computation

After pretraining, researchers still have to decide which problems to use for further training, how many solutions to compare at inference time, and which problems merit extra computation. Distillation, where a smaller model learns from a larger model’s outputs, raised a similar question about accuracy on a fixed budget.

### How agents make mistakes

An agent might search for information, run a calculation, and edit a file. An early mistake can affect every subsequent step. Some teams traced errors back through action logs. Others added checks between steps. In robotics, a world model can help a robot anticipate how an action will change its surroundings.

### Which hypotheses to test

Generating a hundred hypotheses is easier than running a hundred experiments. I kept hearing variants of the same discussion across disciplines. Which candidates deserve the first measurements? How far can simulation take us? What evidence should accompany the decision to proceed?

<h2 id="section-5">Six invited talks in Sydney</h2>


There was one talk each morning and afternoon. I’ve included talks I missed, using the program and the organizers’ speaker introductions. Times are local.

### December 8, morning — Tie-Yan Liu

*Scaling Experience in the Wild: Building the Industrial Learning Loop*

A useful record of an experiment includes the constraints and the criteria for success as well as the action taken. Liu described how experts can specify tasks and criteria in words, then let several agents conduct experiments and train further. Where that experience gets recorded becomes a question for the people who design the research infrastructure.

### December 8, afternoon — Barbara E. Engelhardt

*Why and How to Bridge the Growing Divide in the Two Cultures*

The program had no abstract for this talk, so I’ll stick to the statistical modeling background in Engelhardt’s biography. Two biological quantities may rise together. Whether deliberately changing one will move the other is a separate question. The distinction matters whenever we try to infer causes from observations.

### December 9, morning — Satinder Singh

*The Better AIngels of our Future*

In reinforcement learning, an agent learns from rewards for the consequences of its actions. Singh put reward design at the center of the problem of aligning behavior with human intentions. A string of short-term successes can have undesirable long-term effects. Treating people as part of the environment means anticipating how the agent’s choices will affect them.

### December 9, afternoon — Cheng Soon Ong

*To score or not to score*

Sampling an unfamiliar region may improve a prediction model. With one experiment left and the best possible outcome as the goal, I might pick the most promising candidate I already know. Ong discussed how the objective changes the scoring rule, with examples from sequential selection methods known as bandits and their evaluation in genomics.

### December 10, morning — Shannon Vallor

*The Knowledge Box: AI and Epistemic Dispossession*

Vallor considered what happens to people’s opportunities to acquire, use, and pass on knowledge as generative AI takes on more of the work. Think of an expert pointing out an error and a novice returning to the evidence to fix it. I wondered where that exchange will happen when the finished product takes less and less time to produce.

### December 10, afternoon — José Hernández-Orallo

*The Future of AI Evaluation*

A high jumper clears the bar four times in six attempts. How good is the jumper? Without the heights, it’s hard to tell. The same goes for AI accuracy on a test of unknown difficulty.

Vary the number of digits in addition or the number of disks in the Tower of Hanoi. The resulting performance curve can help predict success at untested difficulty levels. Even when we cannot predict the exact wording of a response, we might estimate whether it will be correct or contain a dangerous error. I liked this way of treating evaluation itself as a prediction problem.

[Official program](https://neurips.cc/Conferences/2026/InvitedSpeakers?location=sydney) · [Speaker introductions](https://blog.neurips.cc/2026/10/25/neurips-2026-invited-speaker-topics/) · [Ong’s notes](https://ong-home.my/download/score-NeurIPS2026-notes.pdf) · [Evaluation talk](https://neurips.cc/virtual/2026/loc/sydney/invited-talk/178418)

<h2 id="section-6">Invited talks in Paris and Atlanta</h2>


The two other venues had their own programs. These themes come from the official listings.

| Venue | Speaker | Topic |
|---|---|---|
| Paris | Ulrike von Luxburg | When explanations of machine learning models convey useful information |
| Paris | Timothy Gowers | Mathematical research once AI can solve problems |
| Paris | Claire Monteleoni | Machine learning for climate change research |
| Paris | Pelonomi Moiloa | Data selection and small models under resource constraints |
| Atlanta | Ayanna Howard | Human–robot collaboration, work, and safety |
| Atlanta | Stefanie Jegelka | Learning discrete structures through graphs, geometry, and algorithms |
| Atlanta | Sasha Luccioni | How data centers affect communities, power grids, and the environment |

<h2 id="section-7">Notes from the Expo and tutorials</h2>


### Teaching small models to use tools

Toloka’s session on post-training made me think of rescheduling a meeting. A friendly reply is little comfort if the agent changes the date before resolving an ambiguity. Asking for clarification, choosing the right operation, and checking the resulting calendar entry all belong in training and evaluation.

### Protein sequences and robot vision

The Biohub session covered ESM C, which represents amino acid sequences numerically, and ESMFold2, which predicts structures. A numerical representation makes it practical to search large collections for similar sequences. The function of a predicted structure still needs experimental confirmation.

A robot can locate a cup in a photograph and still miss the handle. It needs depth and surface orientation to reach around an obstacle. A three-dimensional point cloud gives it a way to compute the clearance along a proposed path.

### Competing objectives and limited trials

The multi-objective optimization tutorial covered trade-offs such as accuracy versus computation time. The Pareto frontier consists of options where improving one objective requires sacrificing another. Keeping those options lets you choose later when you know the time budget.

The bandits and reinforcement learning tutorial explored how to try options whose value only becomes clear after use. The time horizon changes when today’s action also changes tomorrow’s available choices.

[Toloka](https://toloka.ai/event-hub) · [Biohub](https://neurips.cc/virtual/2026/180219) · [3D reasoning for robotics](https://neurips.cc/virtual/2026/180204) · [Multi-objective optimization](https://moo-tutorial.github.io/) · [Bandits and reinforcement learning](https://sites.google.com/view/neurips26-tutorial-rl-for-agen/home)

<h2 id="section-8">Posters and related papers</h2>


The following notes bring together posters I saw, papers I read during the conference, and related work I looked up after talks. I’ve grouped them by research question.

<h2 id="section-9">Predicting from a table with TabPFN</h2>


Imagine a table of floor areas, building ages, and sale prices. The last price is missing. TabPFN reads the complete rows alongside the incomplete one. It has already practiced filling gaps in many synthetic tables with different dependencies among variables. Training approximates Bayesian prediction under the prior implicit in those data generators. At prediction time, the examples in the input show the model what to predict. This is in-context learning. The weights can usually stay fixed.

<figure style="margin:1.6em 0"><div style="border-left:4px solid #168487;padding:1em;background:#16848712;font-weight:600">Synthetic tables → Pretraining<br>Observed rows + new row → Predicted value</div><figcaption>During pretraining, synthetic tables supply practice problems. At inference time, completed rows in your own table provide examples for the missing entries.</figcaption></figure>

The Expo team reported that TabPFN 4 took 38 minutes with ten million context rows, 500 synthetic columns, 1,000 queries, and one 96 GB GPU. At one million rows it was 17 times as fast as TabPFN 3.5. The team reduced the earlier quadratic scaling bottleneck. The roughly hundredfold speedup at ten million rows used an extrapolation for the older model.

Alongside the continuously updated TabArena benchmark, BeyondArena expands the range and size of datasets and tests shifts over time and across groups. The presenters also reported that the default TabPFN 4 configuration matched or beat the winning score in 14 of 38 past Kaggle competitions they tested.

“Thinking” lets users spend more computation at prediction time for a possible accuracy gain. The speakers did not disclose the mechanism or describe it as generating a verbal reasoning trace. They also demonstrated caching for repeated queries and displays of feature contributions. In the Q&A, distillation into trees or small neural networks came up as a way to speed up inference and make inspection easier.

[TabPFN Expo session](https://neurips.cc/virtual/2026/loc/sydney/180198)

<h2 id="section-10">From handwritten digits to house prices</h2>


Turn each pixel of a digit image into a column and you have a table. The pixel values tell you nothing about house prices. What a model can practice is inferring relationships among columns from examples. At prediction time it still needs examples of houses.

The researchers pretrained 88 models, each on a single dataset, and evaluated them on 107 unseen datasets. Matching the pretraining domain to the target showed no clear advantage. Some tables made good training material across many domains.

On the US Colleges dataset, removing over 70% of the rows still left performance near that of a random forest. Removing roughly 70% of the columns brought it down toward a linear model.

<figure style="margin:1.6em 0"><img loading="lazy" src="/assets/neurips26/30.png" alt="Tall and wide tables with the same number of cells"><figcaption>Two tables can have the same number of cells and offer very different numbers of prediction tasks. The wider table offers more choices of inputs and targets.</figcaption></figure>

Four columns give four possible targets. Each leaves seven nonempty subsets of inputs, for 28 tasks. With p columns, the count is p × (2<sup>p−1</sup> − 1). Duplicating a column adds no new relationship. In a study of 1,732 datasets, systematically removing narrow tables hurt performance. Width is only a clue to the diversity of relationships.

[Understanding the Surprising Generalization Properties of Tabular Foundation Models](https://arxiv.org/abs/2608.17957)

<h2 id="section-11">The bias that survives model averaging</h2>


Suppose we have 20 observations and 100 coefficients to estimate. Among the many exact fits, the shortest coefficient vector sets every component unsupported by observations to zero. We may still have several such fitted models after the original data become unavailable.

<figure style="margin:1.6em 0"><div style="border-left:4px solid #168487;padding:1em;background:#16848712;font-weight:600">True coefficients = Observed projection + Unseen component<br>Minimum-norm fit = Observed projection</div><figcaption>The blue estimate is the projection of the green coefficient vector onto the plane spanned by the data. The perpendicular component is lost.</figcaption></figure>

Under assumptions that include isotropic inputs, the expected estimate is 20/100 of the true vector. Averaging more models trained under those conditions leaves the shrinkage intact. The authors account for it in the relationship between source and target models. With few models the correction can increase variance. The multiplier from linear regression does not carry over to arbitrary neural networks.

[Transfer Learning of Linear Regression with Multiple Pretrained Models: Benefiting from More Pretrained Models via Overparameterization Debiasing](https://arxiv.org/abs/2602.16531v2)

<h2 id="section-12">DUST transfers the direction of a relationship</h2>


Consider source coefficients (2, 1) and target coefficients (6, 3). In this illustrative example the magnitude triples and the ratio stays at two to one. Borrowing the direction lets the new data determine the scale.

DUST represents uncertainty over directions. One way to get a sample of directions is to draw rows with replacement, fit the regression again, and divide each coefficient vector by its length. Repeating this bootstrap procedure reveals how much the direction varies.

The authors used ten predictors from the US National Health and Nutrition Examination Survey. They transferred from 2009–2010 to 2011–2012. Lower log loss means less penalty for the probabilities assigned to the actual outcomes.

| Method | Mean log loss, hypertension | Mean log loss, diabetes |
|---|---|---|
| No transfer | 0.3553 | 0.3465 |
| Coefficients | 0.3553 | 0.3287 |
| One direction | 0.3552 | 0.3223 |
| Distribution of directions | 0.3201 | 0.3087 |

For hypertension, transferring a single direction barely changed the loss. Transferring the distribution brought it down to 0.3201. Units matter here. Changing meters to centimeters changes a coefficient, so the variables need consistent scales before comparing directions.

[Paper figures](https://arxiv.org/pdf/2611.31948) · [DUST: Directional Uncertainty-aware and Scale-invariant Transfer Learning](https://arxiv.org/abs/2611.31948)

<h2 id="section-13">EmBER and the choice of past experience</h2>


For traffic in a new city, one city might be a good guide at rush hour and another on a holiday afternoon. EmBER assumes that the distribution of hidden states varies across environments while the mechanism that generates observations and outcomes from a state stays fixed.

In the paper’s diagram, e is the environment, x the observation, y the target, and z a hidden state such as the fraction of commuters. During training the model can use the environment and outcome. At prediction time it approximates that information from observations, weights the environments, and mixes their likely states. Estimating the distribution from data is the empirical Bayes part. New traffic restrictions could change the relationship between commuting and congestion itself. Reweighting cities alone cannot fix that.

[Model diagram](https://arxiv.org/pdf/2606.05365) · [Environment-Robust Representation Learning with Empirical Bayes](https://arxiv.org/abs/2606.05365)

<h2 id="section-14">What counts as unseen data?</h2>


### Splitting the same table three ways

Randomly splitting daily sales records might let a model use Monday’s sales at a store to predict Tuesday’s there. For next month’s sales, split by time. For a new store, hold out entire stores. Beyond IID evaluated 11 models on 142 datasets in BeyondArena. Tree ensembles could still be strong when whole groups were held out.

Extrapolation poses a further problem. Two curves that coincide over the observed range can diverge outside it if one levels off and the other keeps rising. A transformation such as a logarithm encodes an assumption about that continuation. An in-range test may tell us little about it.

### Did the explanation help someone decide?

Rethinking XAI Evaluation looks at feature contributions. A bar chart might show that floor area raised a price estimate and age lowered it. A faithful breakdown can still leave a reader unable to spot a bad prediction. We need to measure how the explanation changed the reader’s judgment.

### A faulty sensor can affect another prediction

A joint model of temperature and humidity can propagate an error from one sensor to the other estimate. R-MOGP smoothly reduces the influence of observations far from what the other outputs suggest. When the goal is to find rare events, I’d want to inspect what the model discounted.

[Beyond IID](https://arxiv.org/abs/2606.30410) · [Extrapolation and feature engineering](https://arxiv.org/abs/2605.07483) · [Rethinking XAI Evaluation](https://arxiv.org/abs/2604.22662) · [XAI poster](https://neurips.cc/virtual/2026/loc/sydney/poster/138901) · [Robust multi-output Gaussian processes](https://arxiv.org/abs/2510.26401)

<h2 id="section-15">How wide should a prediction interval be?</h2>


A delivery window of 3–4 p.m. helps someone plan their day. A full-day window covers more arrivals at the cost of usefulness. Both coverage and width matter.

| Study | Approach | Question |
|---|---|---|
| CoCP | Alternate between adjusting center and width | Is the mean a good center when delays are skewed? |
| MCP | Tune several parameters of the prediction set | How should we spend limited calibration data? |
| Branched flow | Link inputs and prediction sets through transformations | Does coverage hold under specific conditions? |

Conformal prediction uses errors on held-out examples to calibrate a set or interval. Overall coverage of 90% can hide poor performance on rainy days. The branched flow work addresses this conditional difference. Its theory with an ideal transformation and its results with a learned one answer different questions.

A related discussion distinguishes variation that persists given the same information from uncertainty due to missing knowledge. A live traffic report might eliminate an error caused by an unknown accident. What seems irreducible depends on what we can observe. The probly library offers components for representing, computing, using, and evaluating uncertainty.

[CoCP](https://arxiv.org/abs/2603.01719) · [MCP](https://arxiv.org/abs/2605.12341) · [Branched flow poster](https://neurips.cc/virtual/2026/poster/149585) · [Branched flow paper](https://openreview.net/forum?id=p0L1xLc9E7) · [Types of uncertainty](https://www.mcml.ai/publications/skp%2B26/) · [probly](https://arxiv.org/abs/2611.29762)

<h2 id="section-16">Evaluation costs and when to stop</h2>


FAQ and PAI use older models’ answers to predict a new language model’s score. The model answers a subset of questions. The procedure corrects prediction errors according to the probability of selecting each question. Otherwise a test concentrated on hard questions could give a misleading estimate of overall accuracy.

Bayes-assisted confidence sequences address stopping. Recomputing a fixed-sample interval after every observation and stopping at the first favorable result can invalidate its error guarantee. A confidence sequence controls error across the sequence of possible inspection times.

[FAQ and PAI](https://arxiv.org/abs/2601.20251) · [Bayes-assisted confidence sequences](https://arxiv.org/abs/2605.07964)

<h2 id="section-17">Comparing representations of neural activity</h2>


Metric Similarity Analysis compares how models respond to a small change in an input. A rotation and a brightness change may move internal signals by very different amounts even if the models’ scatterplots look alike.

Evaluating Neural Data Tokenizers examines how to turn the times at which neurons fire into units a model can learn from. Reconstructing the signal and decoding a movement may require different information to survive compression.

RP-GPdyn seeks a low-dimensional state behind the activity of many neurons and learns how it evolves. The challenge is to infer dynamics when the probability distribution behind the observations is hard to specify.

[Metric Similarity Analysis](https://arxiv.org/abs/2603.28764) · [MSA poster](https://neurips.cc/virtual/2026/poster/150840) · [Evaluating Neural Data Tokenizers](https://arxiv.org/abs/2611.38540) · [Tokenizer poster](https://neurips.cc/virtual/2026/poster/139125) · [RP-GPdyn](https://arxiv.org/abs/2611.17487)

<h2 id="section-18">Time series foundation models and physical simulation</h2>


Michael W. Mahoney and Rose Yu spoke in succession at Foundation Models for Temporal Systems on December 11. Mahoney’s session left me thinking about a detail in comparisons between pretrained models and models fitted to a single series. How much history of the target series did each model see?

One year of observations gives a model a full seasonal cycle. With only a few days, seasonality learned elsewhere may help more. A river forecast illustrates another complication. Upstream rain might affect water levels within hours on one river and only the next day on another. I’d vary the length of the history as well as the amount of pretraining.

DynaBase finds past states close to the current one and uses what happened next to construct a forecast. In a chaotic system, two trajectories eventually diverge. A model can still reproduce how often the system visits certain states or how long its cycles last. Those are distinct from tomorrow’s point forecast.

[Foundation Models for Temporal Systems](https://fmts-workshop.github.io/speakers.html) · [DynaBase](https://arxiv.org/abs/2607.14937)

<h2 id="section-19">Rose Yu and the case for multiple weather forecasts</h2>


Imagine an even chance that a storm passes east or west of town. Averaging the two rainfall maps gives light rain on both sides. In either actual scenario, one side gets a downpour.

Yu’s talk sent me back to DYffusion. A conventional image diffusion model gradually recovers an image from noise. DYffusion uses intermediate states of an evolving system to link the generative process to the passage of physical time.

Forecasts with several possible futures invite a calibration check. Do observations fall inside a nominal 90% range about nine times out of ten? What happens if we look only at approaching typhoons?

Conformal Prediction for Time-series with Change Points (CPTC) addresses a related issue. A quiet spell can leave an interval much too narrow for a sudden storm. Keeping the storm errors around too long leaves the interval too wide when calm returns. CPTC estimates the current regime and updates the width as observations arrive. Its usefulness depends on how well its assumptions describe the changes.

[Temporal systems workshop](https://fmts-workshop.github.io/) · [DYffusion](https://arxiv.org/abs/2306.01984)

<h2 id="section-20">What coarse simulations can teach us about extremes</h2>


Detailed simulations of rare events are scarce. A cheaper model may still tell us which small differences in the initial conditions will grow. In atmospheric and ocean fluid models, the authors reproduced some statistics of extremes more accurately than a baseline trained with 20 times as much high-fidelity data.

Start several runs with slightly different temperatures, pressures, or velocities. The trajectories stay close in stable conditions. In an unstable region they can spread rapidly in a particular direction.

<figure style="margin:1.6em 0"><div style="border-left:4px solid #168487;padding:1em;background:#16848712;font-weight:600">Coarse runs → Nudge toward data → Perturb<br>Measure spread → Adjust network signals</div><figcaption>Nudging pulls the coarse simulation toward observations. The spread of nearby trajectories then informs the prediction model.</figcaption></figure>

Plot the simulations as points. An elongated cloud reveals the direction of amplification. The authors summarize that spread in a covariance matrix and use it to adjust the scale and offset of internal network signals. This is the FiLM component in the paper’s architecture diagram. The approach depends on the coarse model capturing the relevant directions of change.

[Architecture diagram](https://arxiv.org/pdf/2609.30746) · [Mechanism-Aware Ensemble Conditioning for Data-Limited Emulation of Extreme Events](https://arxiv.org/abs/2609.30746)

<h2 id="section-21">Two models that both predict 100</h2>


Suppose a physical equation predicts 80 and a learned correction adds 20. A second model gives 20 and adds 80. Both get full marks if we score only the observed total of 100.

<figure style="margin:1.6em 0"><div style="border-left:4px solid #168487;padding:1em;background:#16848712;font-weight:600">Model A　80 physics + 20 correction = 100<br>Model B　20 physics + 80 correction = 100</div><figcaption>An illustrative decomposition. Agreement on the total leaves the physical contribution unresolved.</figcaption></figure>

A flexible correction can hide an error in the physical parameters. The paper adapts sharpness-aware minimization (SAM) to improve parameter recovery without a custom penalty for each hybrid architecture. SAM examines how bad the loss can become under small perturbations of the fitted weights.

Here the authors perturb only the machine learning component. Flattening the loss along the physical parameters as well might make different physical explanations harder to distinguish. A correction that still works when nudged may help identify the parameters. If several physical equations explain the same observations, extra measurements may still be necessary.

[Sharpness-Aware Hybrid Model Learning for Architecture-Agnostic Parameter Estimation](https://arxiv.org/abs/2602.06837)

<h2 id="section-22">Aditi Krishnapriyan on simulation and observation</h2>


Faster simulation lets us try more conditions. Small errors can also accumulate until the simulated system visits the wrong states too often. I’d check both individual trajectories and their long-run distribution.

Two related lines of work save time at different points. EddyFormer approximates the evolution of turbulent flow to speed up each step. Research on rare transitions generates paths between states directly instead of waiting for a transition to occur. There the challenge is to check whether the intermediate motion is physically plausible.

Adversarial Distribution Alignment (ADA) tackles partial observation. A single shadow cannot determine depth. The method brings the distribution of projections from candidate three-dimensional structures into agreement with observed images. The evaluation included simulated images derived from experimental structures. Real images may introduce errors absent from those simulations.

[ADA project](https://kaityrusnelson.com/ada/) · [ADA paper](https://arxiv.org/abs/2604.01169)

<h2 id="section-23">EB-FM and variation hidden in noisy images</h2>


Individual cryo-electron microscopy images are faint, and particles can have slightly different shapes. An average structure can obscure a moving part.

Empirical Bayes Flow Matching alternates between inferring several plausible shapes for each image under the current model and updating a generator for the distribution of shapes. The aim is to recover the range of structures compatible with the observations.

[Empirical Bayes Flow Matching for Continuous Cryo-EM Heterogeneity](https://arxiv.org/abs/2611.05202)

<h2 id="section-24">Anna Scaglione on what changes when a grid is rewired</h2>


The same electricity demand can produce different voltages when the wiring changes. Scaglione’s talk drew my attention to changes in connectivity itself. Representing junctions as vertices and power lines as edges makes it possible to describe local relationships across grids of different sizes.

In related work, a teacher model has detailed training information and a student model must work with fewer observations. The two learn to represent a grid in a shared space.

Graph Transfer Learning via Shared Latent Geometry compares distributions in that space. Imagine moving one distribution onto the other. How much mass has to move, and how far? Wasserstein distance measures the cost of that move. A small distance can inform an error bound under assumptions. It cannot guarantee accuracy on every new grid.

NOCL asks a related question for neural networks trained to satisfy physical equations. Training can stall on difficult conditions. Starting with simpler ones lets a model learn a relationship between conditions and solutions that can help with the next task.

[Graph transfer learning](https://arxiv.org/abs/2606.00716) · [NOCL](https://openreview.net/forum?id=ciNWXOXC8v)

<h2 id="section-25">TagBO and the meaning of similar materials</h2>


Two materials can share a color and conduct heat very differently. Even a close match in molecular structure may tell us little about a particular property.

Task-aware Graph Bayesian Optimization (TagBO) asks an LLM which factors matter for the target property and how the candidates rank on each factor. For a reaction, these might include basicity and solubility.

<figure style="margin:1.6em 0"><div style="border-left:4px solid #168487;padding:1em;background:#16848712;font-weight:600">LLM rankings + Physical descriptors → Shared coordinates<br>Predict → Select → Measure → Update</div><figcaption>Two graphs describe the same materials. One captures task-specific rankings and the other captures measured or calculated properties.</figcaption></figure>

The method finds positions that preserve neighbors in both graphs and retain the rankings as far as possible. Gaussian process regression uses these positions alongside quantities such as temperature and amount to estimate performance and uncertainty. Bayesian optimization then weighs promising candidates against less explored ones.

In a thermally conductive adhesive study, the team had ten filler slots, 29 possible fillers, and amounts to choose. Each evaluation took about three days. Across 34 evaluations, thermal conductivity went from 0.1823 on the first trial to a best value of 2.995 W/(m·K). That gain reflects the whole search. To isolate the LLM’s contribution I’d compare a property-only search on the same budget.

[TagBO: LLM-Driven Task-Aware Graph Bayesian Optimization for Scientific Discovery](https://arxiv.org/html/2610.14626v1)

<h2 id="section-26">Generating, selecting, and reranking candidates</h2>


### EGBO, JSI, and iGC

In EGBO’s food protein example, experts or a language model shortlist ingredients. Bayesian optimization adjusts the amounts. No amount of tuning can bring back an ingredient excluded at the first step.

Joint Self-Improvement (JSI) trains a single model to generate molecules and predict their properties. Previously evaluated candidates guide generation. Evaluations of new proposals feed back into training. The question is how much improvement a limited number of evaluations buys.

iGC learns patterns of naturally occurring antibody variation and uses reinforcement learning to search for candidates. A likely change in nature and a useful change for a particular objective need not be the same.

### Two numbers on the FoldScope poster

“Can Self-Improving Agents Recover Cofolding Failures?” examined how to rerank structures predicted for molecules in a complex. The success criterion was a root mean square deviation below two angstroms for the ligand’s atomic positions.

| Selection rule | Success rate |
|---|---|
| Top choice of the best individual prediction method | 73.3% |
| At least one of 20 candidates meets the criterion | 87.9% |

The second number assumes we know the answer and can pick the best candidate. The 14.6 percentage point gap measures room for improvement. It does not tell us how much the agent actually recovered.

[EGBO](https://arxiv.org/abs/2611.40257) · [Joint Self-Improvement (JSI)](https://arxiv.org/abs/2602.10984) · [Code](https://github.com/szczurek-lab/jsi) · [iGC](https://arxiv.org/abs/2611.05270)

<h2 id="section-27">What if we all ask the same AI for research ideas?</h2>


The Alien Space of Science approaches novelty through the people likely to think of an idea. Could a combination make scientific sense yet fall outside most researchers’ familiar repertoire?

<figure style="margin:1.6em 0"><div style="border-left:4px solid #168487;padding:1em;background:#16848712;font-weight:600">High coherence + Low accessibility<br>A candidate for closer inspection</div><figcaption>The target region pairs high scientific coherence with low estimated accessibility to researchers.</figcaption></figure>

The team used an LLM to extract techniques, mechanisms, training methods, and evaluation methods from 16,068 papers on language models. They clustered similar descriptions into 273 reusable units called Idea Atoms. A Transformer learned which units tend to occur together as a proxy for coherence.

For roughly 40,000 researchers, the authors collected the units each had used. Contrastive learning estimated how closely researchers matched proposed ideas. The accessibility score used the median similarity among the ten closest researchers.

<figure style="margin:1.6em 0"><div style="border-left:4px solid #168487;padding:1em;background:#16848712;font-weight:600">16,068 papers → 273 Idea Atoms → 3.35 million triples<br>300 shortlisted combinations → Written proposals</div><figcaption>The researchers selected combinations before asking for written proposals. That order limits the influence of polished prose on the initial selection.</figcaption></figure>

Choosing three units from 273 gives roughly 3.35 million combinations. The team shortlisted 300. An attractive gap in the literature might also mark a trail of unpublished failures. I’d still want to find out why the idea was absent.

[The Alien Space of Science: Sampling Coherent but Cognitively Unavailable Research Directions](https://arxiv.org/abs/2603.01092)

<h2 id="section-28">Mario Krenn and machines that design optical experiments</h2>


Light sources, mirrors, and beam splitters can produce a desired quantum state if arranged correctly. Krenn’s talk led me back to Melvin, an early system that tried layouts, computed the resulting states, simplified successful designs, and reused them as components in later searches.

I was particularly drawn to the step where the system takes components away. In the gravitational-wave detector example, a search can produce a highly sensitive arrangement of lasers, mirrors, and light paths long before anyone can explain it. A sharp drop in sensitivity after removing one element points to a path worth investigating.

AI-Mandel spans the proposal of research questions and the design of experiments. Related papers explore multipartite entanglement among photons that never interacted directly and the discovery of nonlocal photonic gates.

[AI-Mandel](https://arxiv.org/abs/2511.11752) · [Multipartite entanglement](https://arxiv.org/abs/2510.10707) · [Nonlocal photonic gates](https://arxiv.org/abs/2511.04648) · [Workshop program](https://neurips.cc/virtual/2026/loc/sydney/workshop/137492) · [Automated Search for new Quantum Experiments](https://arxiv.org/abs/1509.02749)

<h2 id="section-29">Adam Zsolt Wagner on proofs, trust, and stories</h2>


The last word in Wagner’s title stayed with me. What kind of story does a proof need?

Here is my own example. The first n odd numbers sum to n². Adding 2n + 1 gives (n + 1)². Now picture an n-by-n square of tiles. Add n tiles along one side, n across the top, and one in the corner. You can see where the next odd number comes from.

A proof assistant such as Lean can check each step against definitions and inference rules. Someone still needs to check that the formal statement captures the intended question. If an AI supplied a proof, I’d ask which step made the rest easy and whether the trick works elsewhere.

Wagner closed with an odd number of equal disks on a plane. Color the points covered by an odd number of disks. How small can the colored area be?

With three disks, place two exactly on top of one another. That pair changes the count by two wherever it lands, so the colored area equals one disk. Could a slight offset do better? I wanted to move the disks around before hearing an answer. That impulse gave me a sense of what “stories” meant in the title.

[Wagner’s research](https://zawagner22.github.io/)

<h2 id="section-30">Charlotte Deane and a mislabeled sample</h2>


Nuclear magnetic resonance (NMR) reveals the local environment of atoms. Mass spectrometry measures the mass-to-charge ratio of ions. Together they help narrow down the contents of a sample.

Deane presented SpecDeck, which lets a researcher trace a proposed structure back to the signals. The system combines analysis instructions, Python, a record of observations, and an interactive viewer. An agent writes and runs code. When it assigns a peak to an atom, the researcher can inspect the match, question the reasoning, or rerun that part of the analysis. Ambiguous assignments remain visible.

According to the talk, all 593 measurements in the evaluation were unpublished, and 335 were new to this study. That choice reduced the risk that a model had already seen the answers. The collection included purified compounds, crude products, mixtures, and failed reactions.

The structure determination evaluation covered 379 spectra from 66 samples. Examples included analyses without a molecular formula or expected structure. Researchers revisited their understanding of seven samples. They found labeling errors, partial hydrolysis, and mixtures thought to be single compounds.

In one five-compound mixture, spectra taken about eight hours apart differed. The agent compared NMR and liquid chromatography–mass spectrometry data and suggested that a reaction had continued between measurements. A labeling error had introduced an unexpected reactive compound. Changes in the signals offered clues to the products and the solvent’s role.

A second example revisited data from a 2017 thesis. The original interpretation placed a hydroxyl group on carbon 6 of a taxane. The new analysis favored carbon 7. If correct, the researchers may have made the compound they wanted all along.

I’d like the viewer to show the signal that fits the proposed interpretation least well. That might be the most interesting part of the sample.

[Can AI be a chemist?](https://neurips.cc/virtual/2026/loc/sydney/workshop/137525) · [SpecDeck paper](https://arxiv.org/abs/2612.13505)

<h2 id="section-31">Agents & Simulations and the value of an extra calculation</h2>


One proposal at the SIMBIOCHEM panel concerned pockets that appear only when a molecule changes shape. Give the same task to two agents. Both can search structural databases, and one can also run molecular dynamics. Does the second find more pockets?

This was a proposed comparison. I’d also count how many discoveries could be independently confirmed within the same time and cost limits.

A fast emulator can inherit the biases of the simulation it learns from. Agreement with the original calculation tests the approximation. Experimental observations help test whether the calculation describes reality.

[SIMBIOCHEM program](https://simbiochem.com/)

<h2 id="section-32">Reading an AI research log with SplatLab and IAB</h2>


SplatLab takes on the task of rendering a scene from a new viewpoint given several photos. In 3D Gaussian splatting, small ellipsoids with color and opacity represent the scene. Their projections combine to form an image from the chosen camera position.

The system connects reproduction of prior work, implementation of changes, evaluation, and drafting. Peak signal-to-noise ratio (PSNR) rises as pixel errors fall. I’d keep the published baseline and the reproduced baseline side by side. A poor reproduction can make the subsequent improvement look much larger.

Interpreting Agent Behavior (IAB) studies the sequence of actions. Two agents could submit identical code even if one ran the tests and the other could not. Knowing when verification stopped helps decide how much work to delegate.

[SplatLab](https://arxiv.org/abs/2610.30468) · [Interpreting Agent Behavior](https://iab-agents.github.io/)

<h2 id="section-33">CaMeL-NOVA and instructions on a screen</h2>


The same web page can contain an article I want to read and instructions I never asked an agent to follow. CaMeL-NOVA separates the model that plans the task from the model that reads the screen.

In single-shot planning, the planner writes the plan before interacting with the computer. It can include conditions and loops much like a program. At runtime the reader supplies the values needed to choose among the planned actions. Figures 1a and 1b in the paper compare this with sending a fresh screen to the planner after every action.

<figure style="margin:1.6em 0"><div style="border-left:4px solid #168487;padding:1em;background:#16848712;font-weight:600">User goal → Planner (P-LLM) → Fixed plan<br>Screen → Reader (Q-VLM) → Branch selection</div><figcaption>The planner fixes the available branches. The screen reader can still misread a value and send execution down the wrong branch.</figcaption></figure>

This is a good reason to log whether the agent followed the plan and whether it achieved the goal separately.

[Figures 1a and 1b](https://arxiv.org/html/2601.09923v3#S1.F1) · [CaMeLs Can Use Computers Too: System-level Security for Computer Use Agents](https://arxiv.org/html/2601.09923v3)

<h2 id="section-34">Posters on how agents learn and how we evaluate them</h2>


### Choosing experiences worth learning from

Does This Gradient Spark Joy? selects experiences after the forward pass, before the costly weight update. The method considers both improvement over usual outcomes and how unusual the action was for the current model. It aims to reduce repeated training on familiar successes.

Work on curiosity and in-context learning draws a distinction I like. A screen full of random noise is endlessly surprising. Watching it for longer may teach you nothing. One alternative is to measure how much adding an observation to the history improves later predictions.

Effect-Driven Skill Abstractions groups actions by their consequences. Pull a door with the right hand or push it with the left. If either action opens it, the next room becomes accessible.

### How much did the model memorize?

A poster on reference-free privacy evaluation examined the risk that an observer could infer whether a record appeared in training. The method compares error distributions on training and test examples without repeatedly retraining models. It assesses a model-wide tendency and offers no individual privacy guarantee.

### Can a small language model coordinate research tools?

Toward a Locally Deployable Agentic Co-Scientist, from the AI for Drug Discovery Workshop, studied models with three to four billion parameters. They selected from 18 specialist tools and planned the order of execution. The tools did the heavy computation. The language model decided what to investigate first and where to send each result.

Unfamiliar workflows proved harder than familiar ones. Exact matches on unseen workflows ranged from 45.2% to 54.8% across models. Two valid sequences can reach the same result, so exact match can miss a success. Even a perfect match leaves open whether a selected candidate will perform as expected in an experiment.

[Does This Gradient Spark Joy?](https://arxiv.org/abs/2603.20526) · [In-context learning and curiosity](https://arxiv.org/abs/2606.19476) · [Effect-Driven Skill Abstractions](https://arxiv.org/abs/2611.33229) · [Reference-free privacy evaluation](https://arxiv.org/abs/2510.19773) · [Toward a Locally Deployable Agentic Co-Scientist](https://arxiv.org/abs/2610.04740)

<h2 id="section-35">The Verification Gap</h2>


At the Verification in the Age of AI Scientists workshop, the panel “The Verification Gap: Abundant Hypotheses, Scarce Verifiers” discussed what to do when experimental capacity and expert time fall short of the ideas available. A cheap computational screen can produce ten top candidates that all depend on one assumption. One oversight could sink all ten. Keeping candidates that look promising for different reasons can make a failure more informative.

Listening to the panel, I was struck by how much the word “verification” changes across fields. In mathematics, a formal system can check each step. In a physical simulation, even a correct calculation leaves the question of how well it approximates the world. In an experimental study, I’d like to specify what outcome would make us revise the hypothesis before we run the test.

That’s where records of failed experiments become useful. When a similar idea comes up, we can ask how it differs from the one that failed under known conditions. A dataset of successes alone makes that comparison difficult.

A related case study on research agents examined how to connect literature searches and data analyses to the hypotheses they support. When a colleague picks up the work, it helps to see which records the agent consulted and exactly where the inference began.

[Verification in the Age of AI Scientists](https://ai4sciencecommunity.github.io/neurips26.html) · [Grounded hypothesis generation](https://www.amazon.science/publications/harness-design-for-grounded-hypothesis-generation)

</div>
