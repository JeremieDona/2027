---
layout: distill
title: How to read a designability number for protein structure generation
description: "Designability is the headline metric for de novo protein backbone generation, and reading it alone is misleading: the training corpus, the sampling rule and the scorer produce it together, and published numbers bundle all three. We built a controlled grid that moves one at a time, nine training corpora and six sampler settings through one fixed scoring pipeline, and we find that the sampler holds most of the leverage. The points it adds come with samples closer to the training set, on its most crowded folds, and with fewer distinct folds in each batch."
date: 2027-04-30
future: true
htmlwidgets: true

# Anonymize when submitting
authors:
  - name: Anonymous

# must be the exact same name as your blogpost
bibliography: 2027-04-30-how-to-read-a-designability-number.bib

toc:
  - name: Five models, five recipes
    subsections:
      - name: What the recipes have in common
      - name: What the published comparisons can and cannot show
  - name: A controlled system
    subsections:
      - name: The frozen tokeniser
      - name: The corpus ladder
  - name: The corpus term
    subsections:
      - name: What the corpus contains
      - name: How often each structure is drawn
      - name: One structure per fold
  - name: The sampler term
  - name: What the sampler's points are made of
    subsections:
      - name: Proximity to the training set
      - name: Abundance of the structures reproduced
      - name: Departure from the native structure distribution
  - name: Conclusion
  - name: Limitations
---

## Five models, five recipes

Designability is one of the headline numbers for de novo backbone generation. The protocol is
standard: an inverse folding model, usually ProteinMPNN <d-cite key="dauparas2022proteinmpnn"></d-cite>,
proposes sequences for a generated backbone, and a structure predictor refolds those sequences.
A backbone counts as designable if the refold recovers it, and most papers report the fraction of
samples that pass.

In this post, we ask what makes that fraction move. First, we argue that a designability score is not a property of a generator on its own. Three things produce it together: the corpus the model was trained on, the rule used to draw samples from the model, and the scorer that judges the samples. 
A published number bundles all three, and a reader cannot separate them, because a published comparison rarely holds all three fixed.

We aim at measuring what each of those three terms is worth. 
In order to do so, we fix the architecture, the optimiser, the schedule, the number of steps and the scoring pipeline, and then vary one thing at a time: nine training corpora. 
We then sample and evaluate each trained model under the same six samplers.
Every number below comes from the same code and the same budget of 256 samples per trained model.

Generative metrics are comparable between models only if two things are held fixed: what each model was trained on, and how its samples were drawn.
In practice at least one of them differs. The table below gives the training recipes of five recent generators, exactly as their own papers state them.

| Model | Training corpus | Size | Within-corpus sampling |
| :--- | :--- | ---: | :--- |
| RFdiffusion <d-cite key="watson2023de"></d-cite> | PDB <d-cite key="berman2000pdb"></d-cite>, fine-tuned from pre-trained RoseTTAFold | not stated | not stated |
| Genie 2 <d-cite key="lin2024genie2"></d-cite> | AFDB Foldseek cluster representatives, pLDDT > 80 | 588,570 | one structure per cluster |
| Proteina, $$\mathcal{D}_{\text{FS}}$$ <d-cite key="geffner2025proteina"></d-cite> | AFDB Foldseek cluster representatives | 588,318 | one structure per cluster |
| Proteina, $$\mathcal{D}_{21\text{M}}$$ <d-cite key="geffner2025proteina"></d-cite> | AFDB, MMseqs2 <d-cite key="steinegger2017mmseqs2"></d-cite> clusters at 50% identity | 20,874,485 | clusters uniform, member random |
| La-Proteina, long chains <d-cite key="geffner2025laproteina"></d-cite> | AFDB, 4,035,594 clusters | 46,942,694 | cluster-balanced |
| Ambient Proteins <d-cite key="daras2025ambient"></d-cite> | AFDB cluster representatives, regeometrised | ~292,000 | one structure per cluster |

The recipes already show a large variation. RFdiffusion <d-cite key="watson2023de"></d-cite>
uses the PDB archive. 
Two other works train on what is effectively the same corpus: the 588,570 structures of Genie 2 and the 588,318 of Proteina $$\mathcal{D}_{\text{FS}}$$ are both the Foldseek clustering of the AlphaFold Database <d-cite key="barrio2023clusters,varadi2024afdb"></d-cite>, reduced to one representative per cluster. 
The remaining corpora differ by more than an order of magnitude in size, and they also differ in kind. 
A representative-only corpus shows each fold exactly once. 
A cluster-balanced corpus shows each fold many times, in slightly different versions.

### What the recipes have in common

Most of these models train on predicted structures, and most of those keep only cluster representatives. 
RFdiffusion is the exception: it trains on experimental structures from the PDB alone. 
Every corpus after it comes from the AlphaFold Database, and three of the five AFDB corpora in the table keep one structure per cluster.
Ambient Proteins states the consequence plainly, in its own limitations section:
> Data coverage. 
> We only use one representative per AFDB cluster rather than incorporating all available cluster members. <d-cite key="daras2025ambient"></d-cite>

The field has therefore moved to training on predicted structures, deduplicated to one structure per cluster. FoldFlow-2, discussed next, measures the addition of predicted structures with the model held fixed. The one-structure-per-fold choice is measured on our own generator, in the subsection of that name.

### What the published comparisons can and cannot show

Two papers do compare how the corpus changes the reported designability.  

Proteina trains on two corpora and reports both. 
Scored under one matched protocol, its Table 3 gives 19.6% for $$\mathcal{D}_{\text{FS}}$$ and 35.4% for $$\mathcal{D}_{21\text{M}}$$ <d-cite key="geffner2025proteina"></d-cite>. This cannot be attributed to the corpus alone, because the two models also differ in the architecture and parameter count (200M against 400M, varying the width, depth and number of attention heads). 
The comparison confounds the corpus with the capacity.

FoldFlow-2 does hold the model fixed <d-cite key="huguet2024foldflow2"></d-cite>. 
The authors report in their Table 14 the results of the same 21M-parameter model trained on PDB alone, and on PDB plus 160,000 filtered SwissProt AlphaFold2 structures. Designability drops from 0.976 to 0.785. The mean maximum TM-score to the training set rises from 0.363 to 0.465. The paper does not state whether those two TM-scores were searched against one common reference or against each model's own training set.

We did not find a published series that holds the model fixed across more than two corpora. The repeat distribution in our grid does not stand in for one structure per fold either. Its parameter, $$\gamma$$, only changes how often a large family is drawn. Near 1, a family is drawn about as often as it occurs. At 0.5, a family of 1,414 chains is drawn about 38 times as often as a family of one, and every chain is kept. One structure per fold throws the other chains away, so we built that corpus separately. The result is in its own subsection.

The second variable is the sampling rule. Proteina, on one model, reports 35.4% when sampling the full distribution and 99.0% with the noise scale set to 0.3 <d-cite key="geffner2025proteina"></d-cite>. The same tables report the accompanying numbers. The max TM-score to the PDB rises from 0.74 to 0.81, and the cluster-diversity fraction falls from 0.65 to 0.30. FoldFlow-2 reports novelty and diversity beside its sweeps too <d-cite key="huguet2024foldflow2"></d-cite>. Annealing designability from 0.104 to 0.976 lowers MaxCluster diversity from 0.571 to 0.348, while the average max TM-score to the PDB falls from 0.427 to 0.363. Raising the number of Euler steps from the 0.480 setting to the 0.980 setting leaves that TM-score near 0.37. The cost is not the same quantity in every sampler. 
For the top-k truncation studied below, we show that tightening the sampler moves the samples closer to the training set, onto its most common folds, and toward helical chains, while the number of distinct folds in a batch falls. A comparison between two papers is then a comparison between two sampling rules as much as between two models.

This post measures both variables inside one system, and then asks what the larger of the two is buying.

---

## A controlled system

To answer our question, we built a generator and varied one part of it at a time. We train the same architecture on each corpus, and we draw samples from each trained model under several samplers. The architecture, the optimiser, the schedule and the scoring pipeline stay fixed, so the thing we change is the corpus or the sampler. Each corpus is a single training run, so run-to-run variation is still in the comparison.

We generate backbones by next-token prediction over a discrete structure alphabet, following the
setup of Gaujac et al. <d-cite key="gaujac2024structlang"></d-cite>. A frozen autoencoder maps a
backbone to a sequence of discrete codes, and an 85M-parameter autoregressive transformer models
that sequence. The autoencoder, the architecture, the optimiser, the schedule, the number of
steps and the scoring pipeline are identical in every run reported here. In the first comparisons
below, only the training corpus changes. The sampler comparisons use these same nine models and
change only the sampler.

### The frozen tokeniser

The alphabet comes from a reconstruction-only autoencoder that we train once and then freeze.
Its encoder is a pair-biased transformer whose node and pair features are $$SE(3)$$-invariant by
construction, and it sees backbone geometry alone: the positions of N, C$$\alpha$$, C and O.
Finite scalar quantisation <d-cite key="mentzer2024fsq"></d-cite> maps the hidden states onto a
fixed grid with levels $$(8,8,8,4,4)$$. This gives 8,192 codes and exactly one code per residue.
A transformer with rotary position embeddings <d-cite key="su2024roformer"></d-cite> decodes the
codes back to frames, trained on frame-aligned point error <d-cite key="jumper2021alphafold"></d-cite> with an auxiliary soft-lDDT term <d-cite key="mariani2013lddt"></d-cite>. 
The design is close to Gaujac et al. and FoldToken <d-cite key="gaujac2024structlang,gao2025foldtoken"></d-cite>, with a simpler encoder and decoder.

The generator never emits oracle codes, so a designability number below could still be limited
by a lossy or brittle alphabet rather than by the corpus or the sampling rule. We check
accuracy on real structures first, then robustness to the kinds of mistakes the generator makes.

**The alphabet is accurate.** The test is a round trip: take held-out chains, encode them to codes, decode the codes back to coordinates, and score the result through the pipeline described below. 93.8% come back designable, where designable means an scTM above 0.5 between the backbone and the refold of a sequence designed for it. Reconstruction of CASP14 and CASP15 targets is sub-Ångström, on targets whose 50% identity neighbourhoods are excluded from every training split. These are reconstruction rates, not the designability of the structures themselves, which is lower and appears in the corpus section.

**The alphabet is also robust to the errors a generator makes.** A generator never emits oracle codes, so we corrupt a fraction of the true codes of each CASP domain and decode them again, under three laws.

{% include figure.liquid path="assets/img/2027-04-30-how-to-read-a-designability-number/fig7-token-corruption.svg" class="img-fluid" caption="Figure 1. Fold survival as a growing fraction of the codes is corrupted, under three laws." %}

The three laws are (1) a uniform draw from the codebook, (2) a one-level move along a random FSQ axis, and (3) a draw from the generator's own error distribution conditioned on being wrong. 
Solid lines use the 25.5M reconstruction decoder, which produced every sample in this post. Dashed lines use a decoder 4.5 times wider, post-trained in the manner of ESM-3 <d-cite key="hayes2025esm3"></d-cite>, which we include to test whether decoder scale changes the global coherence of the decoded structures. 
Under uniform draws, which is the harshest law and the least realistic, the fold survives until 20% to 25% of the codes are wrong.
Under the generator's own error distribution, that is, sampling from $$p(\cdot \mid z_{<t})$$ conditioned on the prediction being wrong, the fold survives 50% corruption on both CASP sets. Widening the reconstruction decoder 4.5 times moves every curve by at most 0.07 TM, so the robustness is a property of the codes and not of decoder capacity.

The alphabet is therefore not what limits the numbers below. When a generated structure fails the scorer, the limit is the generator, the corpus it was trained on, or the rule used to sample it, not a single bad code.

### The corpus ladder

We build nine corpora from four sources: the PDB, the AlphaFold SwissProt predictions, and the
AFDB and ESM Atlas halves of AF-ESM <d-cite key="yeo2025afesm"></d-cite>. They vary along two
axes. The first is composition, that is, the share of predicted structures. The second is the
repeat distribution: a chain is drawn with probability proportional to $$w_s / N^{1-\gamma}$$,
where $$N$$ is the size of its cluster and $$w_s$$ is the fixed share of the batch given to
source $$s$$. Summing over a cluster's members, a cluster is drawn with probability proportional
to $$N^{\gamma}$$. At $$\gamma = 0.99$$ the draw follows natural abundance. At $$\gamma = 0$$
every cluster would count equally; we do not train on that setting. At $$\gamma = 0.5$$ large
families are still overweight, but less so: a 1,414-member cluster is drawn about 38 times as
often as a singleton, not 1,414 times. Every chain remains in the pool; only the weights change.
We call $$\gamma = 0.5$$ "flattened" below. 
That is a square-root flattening, not uniform sampling and not one structure per fold.

Scoring follows the usual protocol. 
ProteinMPNN <d-cite key="dauparas2022proteinmpnn"></d-cite> designs eight sequences at $$T = 0.1$$, ESMFold <d-cite key="lin2023generating"></d-cite> refolds each one, and we keep the best. TM-scores are computed with TM-align <d-cite key="zhang2004scoring,zhang2005tmalign"></d-cite>, and nearest-neighbour searches with Foldseek in TM-align mode <d-cite key="vankempen2024foldseek"></d-cite>. 
We report both bars the field uses: scTM > 0.5 and scRMSD < 2 Å. 
Every score below comes from 256 samples, and the sampled chains have a mean length of 163 to 231 residues depending on the cell and the sampler setting.

We train nine generators from scratch and give each the same budget, so that a difference between them comes from the corpus rather than from how long each one was trained. 
Splitting the compute nine ways leaves each model well short of the training behind the headline numbers, which is why our designability sits below theirs: 11.7% at the strict bar for our best model, against 35.4% for Proteina sampled from its full distribution.

---

## The corpus term

The first term is the corpus. 
The question is narrow and has not, as far as we found, been answered: holding the model, the sampler and the scorer fixed, how many points of designability does a training set buy or cost?

The nine corpora vary along the two axes set out above: what the corpus contains, and how often each structure is drawn during training. Every number in this section uses the same sampler setting, temperature 1.0 with top-p 0.95. The sampler sweep comes in the next section.

### What the corpus contains

The clearest series replaces the curated mixture, PDB plus AlphaFold SwissProt, with AFDB and ESM Atlas predictions at four doses. Those predictions are not junk: they are AF-ESM representatives filtered at pLDDT > 80 and length 16 to 512, the same confidence bar Genie 2 applies to its own training set.

{% include figure.liquid path="assets/img/2027-04-30-how-to-read-a-designability-number/fig6-corpus-bars.svg" class="img-fluid" caption="Figure 2. The corpus axis at temperature 1.0 with top-p 0.95, grouped by experiment." %}

The series asks what happens when high-confidence AF-ESM structures take increasing room that would otherwise go to experimental PDB chains and SwissProt. At temperature 1.0 with top-p 0.95, designability falls as more of the batch comes from AFDB and ESM Atlas: 11.7% at 0% added, then 8.6%, 5.9% and 3.5% at 30%, 60% and 100%. The 0% label marks no *added* AF-ESM share, not a PDB-only corpus: AF-SwissProt stays in the mixture throughout.

The drop is not only a training effect. We ran the same ProteinMPNN and ESMFold pipeline on the training structures themselves. PDB chains pass the strict bar (scRMSD < 2) 68.0% of the time; AF-ESM chains pass it 21.1% of the time. A model trained mainly on the second pool is learning a distribution this scorer rarely rewards. Genie 2 reports the same direction at about a factor of two for AFDB against PDB, and Korbeld et al. reproduce it with the same tools <d-cite key="lin2024genie2,korbeld2025refolding"></d-cite>. Much of that published gap comes from disordered termini in full-length predicted chains; truncating to the deposited PDB length removes it. Our 68% against 21% points the same way.
It does not, by itself, prove that the predicted coordinates are intrinsically worse.

The dose ladder swaps sources at a fixed training budget: at 0% added each PDB chain is seen about 18 times over the run, and at 100% none are. We did not test adding AF-ESM on top of an unchanged curated budget.

### How often each structure is drawn

After the dose ladder we held the source mix fixed and changed only how often structures are drawn. 
Two experiments do that separately: reweighting repeated families in the training draw, and deepening the AF-ESM slice at a fixed 30% dose while curated per-chain counts stay fixed.

The first is the draw rule itself. Flattening the repeat distribution, setting $$\gamma=0.5$$, so that a large family is drawn less often relative to a small one, costs designability on both corpora we tried it on: 11.7% to 5.5% on the curated mixture, and 5.9% to 2.7% on the broad one.

The second holds the dose at 30% and varies the depth of the added families. AF-ESM ships one structure per structural cluster, so the members had to be downloaded from its membership table rather than recovered by reclustering. 
Members pass the same pLDDT ≥ 80 bar as the representatives. We drop any member already in the corpus, and drop every family whose representative is held out, since its members are homologs of a structure the model is scored on.
The 30% AF-ESM share of each batch is fixed across the three models; only the contents of that slice change. The shallow end keeps one representative per cluster, the same 1.79M-chain pool as the 30% dose model. The other two add cluster members: 197,969 clusters with about eleven members each on average, or 26,345 clusters with about forty-six. More members per cluster means fewer distinct folds in the added pool and more revisits to the same family. Designability falls in that order: 8.6%, 5.9%, 4.3%.

{% include figure.liquid path="assets/img/2027-04-30-how-to-read-a-designability-number/fig5-spine.svg" class="img-fluid" caption="Figure 3. The 30% dose at three depths, with Wilson 95% intervals." %}

Unlike the dose ladder, this series does not trade PDB or SwissProt for predictions. Each model still sees every PDB chain 12.8 times and every SwissProt chain 19.1 times; only the 30% AF-ESM slice changes. The statistics are weaker than the design. The endpoints, 22 of 256 against 11 of 256, give $$p = 0.048$$ on a two-proportion test, the intervals drawn above overlap, and the middle corpus was built after the two endpoints looked close.

Across all nine corpora the strict-bar range runs from 2.3% on the no-PDB mixture to 11.7% on the curated one. The direction agrees with FoldFlow-2's single controlled pair.


### One structure per fold

Genie 2, Proteina $$\mathcal{D}_{\text{FS}}$$ and Ambient Proteins all train on one structure per
Foldseek cluster. None of the nine corpora above does that, so we built the corpus and trained two
more models on it.

We clustered the four sources with Foldseek in TM-align mode, at TM > 0.5 with 90% coverage of both
chains. 2,516,491 chains fall into 577,346 folds. Keeping one chain per fold, inside the same
16–512 residue window the rest of the grid uses, leaves **566,194 structures**. That count is
near the 588,570 of Genie 2 and the 588,318 of Proteina $$\mathcal{D}_{\text{FS}}$$, but the three
are not the same object. Those two cluster the AlphaFold Database alone. This one clusters four
sources, PDB included, at our own thresholds. The agreement is therefore an agreement of scale only:
a representative-only corpus of this size is not short of data against theirs. We keep the
architecture, the schedule, the tokeniser and the scorer of every other cell, so these two models
stay comparable with the rest of the grid.

One thing forced a second model. Deduplication does not shrink the four sources equally, because
experimental structures are redundant and predicted ones are already diverse:

| Source | chains | representatives | shrink |
| :--- | ---: | ---: | ---: |
| PDB | 391,048 | 13,602 | 29× |
| AlphaFold SwissProt | 319,500 | 7,744 | 41× |
| AFDB | 232,312 | 95,013 | 2.4× |
| ESM Atlas | 1,559,985 | 449,835 | 3.5× |

A corpus that was 40% experimental or SwissProt becomes 3.8% experimental or SwissProt, from
deduplication alone. So we trained two models. **A** holds the source shares at the original 18/22/36/24 and changes only the deduplication. **B** takes the representatives as they come, which is what the published recipes do. 
Both train on the same 509,173 chains; only the sampling weights differ.

The baseline is the dose-ladder model at 60% added AF-ESM: all 2.5 million chains in the pool, the same 18/22/36/24 source shares that A targets, and 5.9% at the wide sampler in the corpus section above. Each cell below gives the weak bar, scTM > 0.5, then the strict bar, scRMSD < 2 Å:

| Sampler | 60% dose, all chains | A, one per fold, shares held | B, one per fold, shares as they fall |
| :--- | ---: | ---: | ---: |
| $$k = 100$$ | 20.7 / 8.2 | 16.8 / 6.6 | 5.5 / 1.6 |
| $$k = 50$$ | 25.4 / 8.6 | 18.8 / 8.2 | 3.9 / 0.8 |
| $$k = 20$$ | 34.4 / 12.1 | 16.4 / 6.2 | 13.3 / 2.0 |
| $$k = 10$$ | 49.2 / 12.9 | 25.4 / 7.4 | 19.9 / 5.1 |
| $$k = 5$$ | 59.0 / 17.2 | 33.2 / 12.5 | 21.1 / 5.5 |

Every row ranks the three the same way: the full 2.5-million pool first, **A** second, **B** third. That holds at all five samplers and under both bars. What the bar changes is the price of each step. Deduplication on its own, with the source shares held, costs 3.6 points at the strict bar and 15.6 at the weak one. Letting the mixture follow costs a further 5.2 at the strict bar and a further 9.4 at the weak one. So which of the two edits looks more expensive depends on which bar is quoted. Published recipes are **B**: they take one representative per cluster and let the mixture follow. They state the clustering rule, and rarely the share of experimental structure that survives it.

**A** and **B** train on 509,173 chains after the same cluster-based train/validation/test split and CASP holdout that the baseline uses on 2,502,845 chains. Training lasts 62,000 steps in every case, so each chain in **A** or **B** is sampled about four and a half times as often. With a fixed step budget, a smaller pool also means more passes per chain. That is part of the one-structure-per-fold recipe, not of deduplication alone.

---

## The sampler term

The second term is the sampling rule.
With the trained model, the corpus and the scorer held fixed, how many points of designability does the sampler buy or cost?

We held each trained model fixed and changed only its sampler. Nothing was retrained. The ladder
runs from temperature 1.0 with top-p 0.95, down through top-k truncation at
$$k = 100, 50, 20, 10$$ and $$k = 5$$.

{% include figure.liquid path="assets/img/2027-04-30-how-to-read-a-designability-number/fig1-designability-ladder.svg" class="img-fluid" caption="Figure 4. Designability against sampler width, nine corpora, strict bar." %}

The main conclusion we can draw from figure 4 is that every corpus rises as the sampler narrows. 
However, the order between the corpora is not consistent as the sampler narrows.
Indeed, the Spearman correlation between the designability at the base sampler (top-p 0.95) and at $$k = 5$$ is 0.62.
So corpora are comparable only at the sampler they were measured under.

Figure 4 also shows that the sampler moves designability more than the corpus does. 
At temperature 1.0 with top-p 0.95 the nine corpora span about nine points at the strict bar, on one seed. 
Narrow the best of them to $$k = 5$$ and it gains about thirty-five, from 11.7% to 46.9%. 
Scoring all nine models under all six samplers gives fifty-four numbers from one ProteinMPNN and ESMFold pipeline, and those numbers run from 2.0% to 51.2%.

The top of that range is not the curated corpus. It is the depth-heavy 30% AF-ESM corpus (the one that shows about 46 structures per fold). 
Under the wide sampler it reads 4.3%. At $$k = 5$$ it reads 51.2%, the highest number anywhere in the grid. A corpus that sits well down the ranking under one sampling rule can lead under another, so no corpus ranking holds across samplers.

---

## What the sampler's points are made of

Thirty-five points is a large gain. If it came free, the right conclusion would simply be that everyone should tune their sampler harder. We show that it does not come free: as the sampler narrows and designability rises, the same backbones move closer to the training set, land on the folds the model saw most often, and drift toward extended, helix-rich chains outside the native range.

### Proximity to the training set

{% include figure.liquid path="assets/img/2027-04-30-how-to-read-a-designability-number/fig2-cost-plane.svg" class="img-fluid" caption="Figure 5. Designability against proximity to the training set; each path is one model." %}

We report how each model moves as we narrow the sampler, from its base sampler to $$k = 5$$. The horizontal axis is the median TM-score to one common reference, the 617,553 PDB and Swiss-Prot chains, so moving right means the samples look more like known structures. For the curated models that reference is also their training set. They finish near 0.99: at that point the outputs are copies of training structures, and that is where their designability is highest.

The paths separate the corpora in a way one designability number cannot. The models that gain the most from narrowing are the ones that converge hardest onto the reference: the curated corpora travel from 0.51 to 0.99. The broad corpora start closer, at about 0.58, and stop near 0.78. They never reach reproduction, and they never reach the highest designability either.

This observation is not new in kind. Trippe et al. reported it first, on one model and one
corpus <d-cite key="trippe2023diffusion"></d-cite>:

> We found a strong positive correlation between scTM and this minimum TM-score, indicating that
> many of the most designable backbones generated by ProtDiff were a result of training set
> memorization.

FoldingDiff and ProteinSGM measure the same relation and find it just as strong, at $$r = 0.78$$ and $$R^2 = 0.60$$ <d-cite key="wu2024foldingdiff,lee2023proteinsgm"></d-cite>. FoldingDiff reads it in the opposite direction from Trippe, as evidence of quality rather than memorisation. We run the same analysis over nine models that differ only in their training corpus, and we sweep the sampler on each one. We find that the corpus sets where a model starts and how far it can travel. Narrowing the sampler is what moves it. The next two subsections say what the samples land on as they move.

The effect is not universal.
Ambient Proteins sweeps its own noise scale and finds TM-novelty essentially flat, at around 0.77 <d-cite key="daras2025ambient"></d-cite>. 
We think that truncation of a discrete autoregressive sampler and annealing of a diffusion sampler might behave differently.

### Abundance of the structures reproduced

The generated samples do not only approach the training set. They approach its most crowded regions.

{% include figure.liquid path="assets/img/2027-04-30-how-to-read-a-designability-number/fig3-family-size.svg" class="img-fluid" caption="Figure 6. The size of the training family each sample's nearest neighbour belongs to." %}

For every sample we record the size of the training family that its nearest neighbour belongs to.
At the base sampler, the median sample lands on a family of about ten members. At $$k = 5$$ the
best corpus lands on families of 307, a thirtyfold climb.

Narrowing the sampler walks the samples toward the families the model saw most often. Those families are the ones it can reproduce cleanly, and a clean copy of a real protein passes the designability pipeline.

### Departure from the native structure distribution

{% include figure.liquid path="assets/img/2027-04-30-how-to-read-a-designability-number/fig4-secondary-structure.svg" class="img-fluid" caption="Figure 7. Helix and strand fraction against sampler width, with the native ranges." %}

Each panel reports one quantity, with the nine corpora in the same colours as above. The shaded band is the native range, measured on real chains with DSSP <d-cite key="kabsch1983dssp"></d-cite>: PDB chains are 25.2% helix and 20.7% strand, and AlphaFold SwissProt chains are 35.5% and 17.1%.

We find that narrowing the sampler raises helix and lowers strand, for every corpus. At $$k = 5$$ the broad-corpus models produce chains that are 61% to 68% helix and 6% to 10% strand, well outside that band. The radius of gyration rises with them, from about 20 Å at the wide sampler to 41 Å. For reference, a compact globular chain of 220 residues, the mean length at $$k = 5$$, sits near 17 Å. 
What the sampler gains in designability it spends on extended helical chains rather than compact folded domains.

Helix fraction and proximity to the training set move together. 
Within a corpus their correlations with designability are $$+0.92$$ and $$+0.93$$, and our six sampler settings cannot separate them, so we read them as one movement seen two ways. However, the sign flips across corpora: the most helical corpus at the wide sampler is the worst performing. Note that mean length also runs from 163 to 231 residues along the grid. We record that under Limitations, and we do not adjust designability for it.

---


## Conclusion

We held the architecture, the optimiser, the schedule and the scorer fixed, and we moved two terms: the training corpus and the sampling rule.

The corpus moves designability, but its two axes are not the same size. We find the largest move to be composition: at the same training budget, curated PDB plus SwissProt gives 11.7% at the strict bar; mostly high-confidence AFDB and ESM Atlas gives 3.5%. 
How structures are weighted during training costs less. Flattening large families, deepening the AF-ESM slice and keeping one chain per fold each cost a few points. The exception is when one chain per fold also lets the experimental share collapse, as in Genie-style recipes. 
Each corpus was trained once, so gaps of a few points between corpora are directional, not a settled ranking. 

Our study shows that the sampling rule moves the designability by much more. Proteina and FoldFlow-2 had already shown that a sampling hyperparameter can swing designability by tens of points, and both report diversity or novelty beside those swings. We measure the same fact across nine corpora: narrowing top-k raises designability from 11.7% to 46.9% on the best wide-sampler corpus.
However, those extra points come from samples that sit nearer the training set, on its biggest families, and further outside the native secondary-structure range. 
On that corpus the number of distinct folds, counted as single-linkage clusters at TM 0.5, falls from 224 at the wide sampler to 36 at $$k = 5$$, and the median sample goes from TM 0.40 to TM 0.99 from its nearest sibling in the same batch.

The fraction at the start of this post is not a property of a generator. It is the outcome of a protocol: a training mixture, a sampling rule, and a refolding check, reported as one percentage. In our experiments, the sampling rule moved that percentage more than the training mixture did, and the extra points come from replication: near-duplicates of training chains, drawn from the training set's largest families, with fewer distinct folds in each batch.

---

## Limitations

**The models are weak.** The best reaches 11.7% at the strict bar. Whether the same effects hold
for a model that is 90% designable is untested here. The evidence against that worry is external. Proteina's own pair of 35.4% and 99.0%, and FoldFlow-2's 0.104 to 0.976, show that the sampler term is large at the top of the range as well. Both are flow-matching models, so the effect is not specific to autoregressive sampling either.

**One seed per corpus.** We trained each corpus once, and our intervals cover sampling noise only. Gaps of a few points between corpora therefore give a direction, not a ranking. The sampler effect is far larger than that: every corpus moves by tens of points.

**Substitution, not addition.** We held every model to the same compute. Adding predicted structures therefore meant taking draws away from curated ones, and we chose that over training for longer. At the 0% rung the model sees each PDB chain about 18 times. At 100% it sees none. So we cannot tell whether predicted structures are worse, or whether they only displace better ones. Separating the two needs extra compute, not reallocated compute.

**Length is not held fixed.** Mean sampled length runs from 163 to 231 residues. Designability, TM-score and radius of gyration can all move with length.

**The cost is shown for top-k truncation.** Other samplers pay in a different currency. Proteina's noise reduction pays in a higher max TM-score to the PDB and a lower diversity fraction. FoldFlow-2's annealing pays in lower MaxCluster diversity, but its average max TM-score to the PDB does not rise. Do not copy the top-k cost in this grid onto every sampler.

**One model size, one alphabet.** 85M parameters and 8,192 codes. A single larger next-token model would not separate scale from the corpus, so we did not train one. Corpus effects may well depend on capacity, which is the same confound we identify in Proteina's own comparison.

**One objective.** All nine models use uniform-weight next-token prediction. Ambient Proteins
shows that a different objective can extract value from exactly the low-quality structures we
found harmful, by admitting each structure only at diffusion times above a threshold set by its
pLDDT <d-cite key="daras2025ambient"></d-cite>. That method needs a noise axis on which to place
a structure. Next-token prediction over discrete codes has no such axis. Equivalents such as per-residue loss weighting by confidence, or masking low-pLDDT
regions, are untried here.
