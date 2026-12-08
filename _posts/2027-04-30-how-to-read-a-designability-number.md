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

Designability is one of the headline numbers for de novo backbone generation. The protocol is standard: an inverse folding model, usually ProteinMPNN <d-cite key="dauparas2022proteinmpnn"></d-cite>,
proposes sequences for a generated backbone, and a structure predictor refolds those sequences.
A backbone is counted as designable if the refold recovers it.

In this post, we ask what moves the designability of generated structures.
First, we argue that three components produce the designability together: the corpus the model was trained on, the rule used to draw samples from the model, and the scorer that judges the samples.
Published generators differ in all three at once, which is what makes them hard to compare.

We measure what each of those three terms is worth.
In order to do so, we fix the architecture, the optimiser, the schedule, the number of steps and the scoring pipeline.
We train nine models, varying only the training corpus.
We then sample and evaluate each trained model under the same six samplers.
Finally, every produced number comes from the same code and the same budget of 256 samples per trained model.

Generative metrics are comparable between models only if two things are held fixed: what each model was trained on, and how its samples were drawn.
In practice, at least one of them differs. The table below reports the training recipes of five recent generators according to their papers.

| Model | Training corpus | Size | Within-corpus sampling |
| :--- | :--- | ---: | :--- |
| RFdiffusion <d-cite key="watson2023de"></d-cite> | PDB <d-cite key="berman2000pdb"></d-cite>, fine-tuned from pre-trained RoseTTAFold | not stated | not stated |
| Genie 2 <d-cite key="lin2024genie2"></d-cite> | AFDB Foldseek cluster representatives, pLDDT > 80 | 588,570 | one structure per cluster |
| Proteina, $$\mathcal{D}_{\text{FS}}$$ <d-cite key="geffner2025proteina"></d-cite> | AFDB Foldseek cluster representatives | 588,318 | one structure per cluster |
| Proteina, $$\mathcal{D}_{21\text{M}}$$ <d-cite key="geffner2025proteina"></d-cite> | AFDB, MMseqs2 <d-cite key="steinegger2017mmseqs2"></d-cite> clusters at 50% identity | 20,874,485 | clusters uniform, member random |
| La-Proteina, long chains <d-cite key="geffner2025laproteina"></d-cite> | AFDB, 4,035,594 clusters | 46,942,694 | cluster-balanced |
| Ambient Proteins <d-cite key="daras2025ambient"></d-cite> | AFDB cluster representatives, regeometrised | ~292,000 | one structure per cluster |

RFdiffusion <d-cite key="watson2023de"></d-cite>
uses the PDB archive.
Two other works train their model on the same corpus: the 588,570 structures of Genie 2 and the 588,318 of Proteina $$\mathcal{D}_{\text{FS}}$$ are both the Foldseek clustering of the AlphaFold Database <d-cite key="barrio2023clusters,varadi2024afdb"></d-cite>, reduced to one representative per cluster.
Proteina-$$\mathcal{D}_{21\text{M}}$$ trains on a much larger set, and draws clusters uniformly, then a member at random inside each one. Ambient Proteins and Proteina-$$\mathcal{D}_{\text{FS}}$$ keep a representative-only corpus instead, so each fold appears exactly once.

### What the recipes have in common

Training on predicted structures has now become standard, RFdiffusion being the exception: it trains on experimental PDB structures alone. The other models all use the AlphaFold Database. Several then draw that database cluster by cluster. Proteina's 21M set and La-Proteina sample each cluster uniformly and then a member at random, following the cluster-balanced recipe of protein language models such as ESM-2 <d-cite key="lin2023esm2"></d-cite>.
Genie 2, Proteina's Foldseek set and Ambient Proteins train on one representative per cluster instead, so each fold is seen once. Ambient Proteins states what that second choice leaves out:
> Data coverage.
> We only use one representative per AFDB cluster rather than incorporating all available cluster members. <d-cite key="daras2025ambient"></d-cite>


### What the published comparisons can and cannot show

Two papers compare how the corpus changes the reported designability.

Proteina trains on two corpora and reports the designability of both.
Both models are scored under one matched protocol: 19.6% for $$\mathcal{D}_{\text{FS}}$$ and 35.4% for $$\mathcal{D}_{21\text{M}}$$ <d-cite key="geffner2025proteina"></d-cite>. This cannot be attributed to the corpus alone, because the two models also differ in the architecture and parameter count (200M against 400M, varying the width, depth and number of attention heads).

FoldFlow-2 does hold the model fixed <d-cite key="huguet2024foldflow2"></d-cite>.
The authors report a drop in designability from 0.976 to 0.785 when generating from the same 21M-parameter model trained either on PDB alone, or on PDB plus 160,000 filtered SwissProt AlphaFold2 structures. The mean maximum TM-score to the training set rises alongside it, from 0.363 to 0.465.


Our study extends these results to next-token-prediction generators, by training a series of the same decoder-only model on several corpora.
To account for fold repetition, we introduce a parameter, $$\gamma$$, that changes how often a family is drawn.
Near 1, a family is drawn proportionally to the number of members in the cluster.
At $$\gamma=0.5$$, a family of 1,414 chains is sampled 38 times as often as a family of one, and every chain is kept.
A corpus with one structure per fold is a different object. We built it separately, and the result is in its own subsection.

The second variable we investigate is the sampling rule of the generator. Proteina-$$\mathcal{D}_{21\text{M}}$$ reports 35.4% when sampling without constraint from the full distribution and 99.0% with the noise scale set to 0.3 <d-cite key="geffner2025proteina"></d-cite>.
The authors also report that the max TM-score to the PDB rises from 0.74 to 0.81, and the cluster-diversity fraction falls from 0.65 to 0.30.
FoldFlow-2 reports novelty and diversity beside its sampler sweeps too <d-cite key="huguet2024foldflow2"></d-cite>.
Varying the sampler lets the authors move designability from 0.104 to 0.976. Diversity falls as it rises, and the average max TM-score to the PDB falls with it.
In the present study, we vary top-k distribution truncation and show that tightening the sampler systematically moves the samples closer to the training set, onto its most common folds, and toward helical chains, while the number of distinct folds in a batch falls. A comparison between two papers is then a comparison between two sampling rules as much as between two models.


---

## A controlled system

To answer our question, we built a generator and varied one part of it at a time. We train the same architecture on each corpus, and we draw samples from each trained model under several samplers. The only change between two runs is either the corpus or the sampler.

We generate backbones by next-token prediction over a discrete alphabet, following the setup of Gaujac et al. <d-cite key="gaujac2024structlang"></d-cite>. 
A frozen autoencoder maps a backbone to a sequence of discrete codes, and an 85M-parameter autoregressive transformer models that sequence using next-token-prediction tasks. 
The autoencoder, the architecture, the optimiser, the schedule, the number of steps and the scoring pipeline are identical in every run reported here. In the first comparisons below, only the training corpus changes. The sampler comparisons use these same nine models and
change only the sampler.

### The frozen tokeniser

Our protein structure tokeniser is trained once via a reconstruction-only autoencoder loss. 
Its encoder is a pair-biased transformer whose node and pair features are $$SE(3)$$-invariant by construction, and it sees backbone geometry alone: the positions of N, C$$\alpha$$, C and O.
Finite scalar quantisation <d-cite key="mentzer2024fsq"></d-cite> maps the hidden states onto a fixed grid with levels $$(8,8,8,4,4)$$. This gives 8,192 codes and exactly one code per residue. 
A transformer with rotary position embeddings <d-cite key="su2024roformer"></d-cite> decodes the codes back to frames, trained on frame-aligned point error <d-cite key="jumper2021alphafold"></d-cite> with an auxiliary soft-lDDT term <d-cite key="mariani2013lddt"></d-cite>. The design is close to Gaujac et al. and FoldToken <d-cite key="gaujac2024structlang,gao2025foldtoken"></d-cite>, with a simpler encoder and decoder.

To avoid reading designability metrics as a result of a lossy or brittle tokenisation, or of poor structure decoding, we first check accuracy on real structures, then robustness of the decoding to several kinds of corruption.

**The alphabet is accurate.** The test is a round trip: take held-out PDB chains, encode them, decode the codes back to coordinates, and score the result through the designability pipeline. 93.8% come back designable, where designable means an scTM above 0.5 between the backbone and the refold of a sequence designed for it.
Finally, we constructed the training sets so that no training chain has more than 50% sequence similarity to CASP14 and CASP15 targets. 
Reconstruction with our trained autoencoder on both CASP14 and CASP15 is sub-Ångström. 

**The alphabet is also robust to the errors a generator makes.** 
We check the robustness of the structure decoder to local errors. To do so, we corrupt a fraction of the true codes of each CASP domain and decode them back after corruption. 

{% include figure.liquid path="assets/img/2027-04-30-how-to-read-a-designability-number/fig7-token-corruption.svg" class="img-fluid" caption="Figure 1. Fold survival as a growing fraction of the codes is corrupted, under three laws." %}

The three laws are (1) a uniform draw from the codebook, (2) a one-level move along a random FSQ axis, and (3) a draw from the generator's own error distribution conditioned on being wrong.
Solid lines use the 25.5M reconstruction decoder, which produced every sample in this post. Dashed lines use a decoder 4.5 times wider, post-trained in the manner of ESM-3 <d-cite key="hayes2025esm3"></d-cite>, which we include to test whether decoder scale changes the global coherence of the decoded structures.
Under uniform draws, which is the most difficult task, the fold survives until 20% to 25% of the codes are wrong.
Under the generator's own error distribution, that is, sampling from $$p(\cdot \mid z_{<t})$$ conditioned on the prediction being wrong, the fold survives 50% corruption on both CASP sets. Widening the reconstruction decoder 4.5 times changes the results very little. Thus, the robustness is a property of the codes and not of decoder capacity.

The alphabet is therefore not what limits the numbers below. When a generated structure fails the scorer, the limit is the generator, the corpus it was trained on, or the rule used to sample it, not a single bad code.

### The corpus ladder

We build nine corpora from four sources: the PDB, the AlphaFold SwissProt predictions, and the AFDB and ESM Atlas halves of AF-ESM <d-cite key="yeo2025afesm"></d-cite>. 
They vary along two axes. 
The first axis is composition, i.e., the share of predicted structures. 
The second axis is the repeat distribution: a chain is drawn with probability proportional to $$w_s / N^{1-\gamma}$$, where $$N$$ is the size of its cluster and $$w_s$$ is the fixed share of the batch given to source $$s$$. 
Summing over a cluster's members, a cluster is drawn with probability proportional to $$N^{\gamma}$$. 
At $$\gamma = 0.99$$ the draw follows natural abundance. 
At $$\gamma = 0.5$$ large families are still over-represented. 
Note that varying $$\gamma$$ does not change what structures are in the pool, but how often each fold is shown to the model.
We call $$\gamma = 0.5$$ "flattened" below.
That is a square-root flattening, not uniform sampling and not one structure per fold.

Scoring follows the usual protocol. We use ProteinMPNN <d-cite key="dauparas2022proteinmpnn"></d-cite> to design eight sequences at $$T = 0.1$$ for each generated structure. Then, ESMFold <d-cite key="lin2023generating"></d-cite> refolds each one, and we keep the best. 
TM-scores are computed with TM-align <d-cite key="zhang2004scoring,zhang2005tmalign"></d-cite>, and nearest-neighbour searches with Foldseek in TM-align mode <d-cite key="vankempen2024foldseek"></d-cite>.
We report both criteria the field uses: scTM > 0.5 and scRMSD < 2 Å.
Every score below comes from 256 samples, and the sampled chains have a mean length of 163 to 231 residues depending on the cell and the sampler setting.


---

## The corpus term

This section addresses the influence of the corpus.
Our question is: how many points of designability does a training set buy or cost?

The nine corpora vary along the two axes described above: what the corpus contains, and how often each fold is drawn during training. 
Every number in this section uses the same sampler setting: temperature 1.0 with top-p 0.95.

### What the corpus contains

A first series replaces the curated mixture, PDB plus AlphaFold SwissProt, with AFDB and ESM Atlas predictions at four doses. Those predictions are AF-ESM representatives filtered at pLDDT > 80 and length 16 to 512, the same confidence bar Genie 2 applies to its own training set.

{% include figure.liquid path="assets/img/2027-04-30-how-to-read-a-designability-number/fig6-corpus-bars.svg" class="img-fluid" caption="Figure 2. The corpus axis at temperature 1.0 with top-p 0.95, grouped by experiment." %}

These four experiments ask what happens when high-confidence AF-ESM structures take more and more of the room that would otherwise go to experimental PDB chains and SwissProt. 
Using our base sampling rule, the designability falls at every rung: 11.7% with PDB and SwissProt alone, 8.6% at 30% AF-ESM, 5.9% at 60%, and 3.5% at 100%.
More predicted cluster representatives in the mix lowers designability.

This phenomenon can be due to more difficult training dynamics when the diversity in the batch increases or by the data quality itself. To evaluate the latter, we ran the same ProteinMPNN and ESMFold pipeline on the training structures themselves.
We recover a well-established result: PDB chains pass the strict bar (scRMSD < 2 Å) 68.0% of the time whereas AF-ESM chains pass it 21.1% of the time. 
A model trained on the second pool is learning a distribution the designability pipeline does not reward. Genie 2 reports the same direction at about a factor of two for AFDB against PDB, and Korbeld et al. reproduce it with the same tools <d-cite key="lin2024genie2,korbeld2025refolding"></d-cite>. 
Korbeld et al. trace most of that gap to disordered termini: cutting the predicted chains back to the deposited PDB length removes it. Our 68% against 21% is that same comparison on full-length chains, so it does not show that the folded coordinates themselves are worse.

The training budget is the same at every model, so a higher AF-ESM share means each PDB and SwissProt chain is drawn less often: about 18 times at 0% added, and not at all at 100%.

### How often each structure is drawn

Now, we keep the source shares fixed and change only how the batch are constructed.
To do so, we construct two separate experiments: cluster balancing and family deepining. 

Cluster balancing changes how often we sample each deep family during training. We do that by "flattening" the repeat distribution and setting $$\gamma=0.5$$. That way, large families are drawn less often than under the earlier $$\gamma = 0.99$$ setting. Using the base sampler, introducing smaller families more often costs designability in both the curated dataset (11.7% down to 5.5%) and 5.9% to 2.7% on the broad corpus.

For the family deepening, we keep the 30% AF-ESM dose and include close members of the predicted folds instead of the representative only. The idea is to test whether restoring depth moves the designability figures.
In order to do that we downloaded the cluster members named in the publicly available membership table, and included the members passing the quality criterion: pLDDT > 80. We dropped members already in the corpus, and folds that are in the validation set. 
We keep the same 30% AF-ESM share in each batch for all following models and compare the three models below: (1) 30% AF-ESM with 1.79M representatives only. (2) 30% AF-ESM with 197,969 clusters with about 11 members each. (3) 30% AF-ESM with 26,345 clusters with about 46 members each on average.
Again, using the same base sampler (top-p=0.95), including more members per cluster decrease monotonically the designability: The first experiment generates designable samples 8.6% of the time, against 5.9% for the 30% AF-ESM model with 197K clusters. Finally the model trained with a share of 30% AF-ESM with 26K deep clusters reaches a base designability of 4.3%.

{% include figure.liquid path="assets/img/2027-04-30-how-to-read-a-designability-number/fig5-spine.svg" class="img-fluid" caption="Figure 3. The 30% dose at three depths, with Wilson 95% intervals." %}

In this set of experiment the model sees the same experimental folds throughout: each model still sees every PDB chain 12.8 times and every SwissProt chain 19.1 times; only the 30% AF-ESM slice changes.

Across all nine corpora the strict-bar range runs from 2.3% on the no-PDB mixture to 11.7% on the curated one. The direction agrees with FoldFlow-2's single controlled pair.

### One structure per fold

Genie 2, Proteina $$\mathcal{D}_{\text{FS}}$$ and Ambient Proteins all train on one structure per Foldseek cluster. 

To do so, we first build a clean representative dataset with Foldseek in TM-align mode, at TM > 0.5 with 90% coverage of both
chains. This totals 2,516,491 single chains, which turn into 577,346 folds. 
We apply a length filter, retaining only chains between 16 and 512 residues. Finally, we keep only one chain per fold, leaving us with **566,194 structures / cluster representatives**. 

This dataset is comparable in size with the one used in Genie 2 and Proteina-$$\mathcal{D}_{\text{FS}}$$. 
However, the latter two use a clustering of the AlphaFold Database alone, whereas we cluster four sources, PDB included, at our own thresholds. 

Our representative-only corpus of this size is not short of data against theirs.  We keep the architecture, the schedule, the tokeniser and the scorer of every other cell, so these two models stay comparable with the rest of our experiments.
The deduplication process shrinks PDB and SwissProt by a much larger factor than the other sources, as the table below shows. 

| Source | chains | representatives | shrink |
| :--- | ---: | ---: | ---: |
| PDB | 391,048 | 13,602 | 29× |
| AlphaFold SwissProt | 319,500 | 7,744 | 41× |
| AFDB | 232,312 | 95,013 | 2.4× |
| ESM Atlas | 1,559,985 | 449,835 | 3.5× |

Due to deduplication, training on representatives irrespective of the source would turn a corpus that was 40% PDB and SwissProt into one that is 3.8%. 
To account for that we trained two models. **A** holds the source shares at the original 18/22/36/24 and changes only the deduplication, so that experimental and curated structures are shown more often. 
Note that these weights correspond to those of the model trained on the 60% AF-ESM dose. We reused them so that the only difference from that model is the deduplication.
Our second experiment **B** takes the representatives as they come. That is what the published recipes do: they keep one representative per cluster and let the mixture follow.
Both train on the same 509,173 chains; only the sampling weights differ.

We report in the table below both designability figures: scTM > 0.5, and the stricter scRMSD < 2 Å:

| Sampler | 60% dose, all chains | A, one per fold, shares held | B, one per fold, shares as they fall |
| :--- | ---: | ---: | ---: |
| $$k = 100$$ | 20.7 / 8.2 | 16.8 / 6.6 | 5.5 / 1.6 |
| $$k = 50$$ | 25.4 / 8.6 | 18.8 / 8.2 | 3.9 / 0.8 |
| $$k = 20$$ | 34.4 / 12.1 | 16.4 / 6.2 | 13.3 / 2.0 |
| $$k = 10$$ | 49.2 / 12.9 | 25.4 / 7.4 | 19.9 / 5.1 |
| $$k = 5$$ | 59.0 / 17.2 | 33.2 / 12.5 | 21.1 / 5.5 |


The ranking is the same in every row. The full pool produces the most designable samples, **A** is next, and **B** is lowest.
This means that deduplication alone costs designability. In addition, sampling the representatives uniformly, without restoring the source shares, costs more.

Both runs last 62,000 steps, so each chain in **A** or **B** is sampled about four and a half times as often. With a fixed step budget, a smaller pool means more passes per chain.

---

## The sampler term

The second knob we investigate is the sampling rule. 
We hold each trained model fixed and change only its sampler. 
Our experiment is as follows: for each trained model, we draw 256 samples, varying only the top-k truncation. We use $$k = 100, 50, 20, 10$$ and $$k = 5$$. Figure 4 also shows the base sampler, top-p 0.95 at temperature 1.0.

{% include figure.liquid path="assets/img/2027-04-30-how-to-read-a-designability-number/fig1-designability-ladder.svg" class="img-fluid" caption="Figure 4. Designability against sampler width, nine corpora, strict bar." %}

Figure 4 shows that designability rises as the sampler narrows, for every corpus, and it moves further than the corpus does.
At temperature 1.0 with top-p 0.95 the best model reads 11.7%. Narrowing its sampler to $$k = 5$$ takes it to 46.9%.

The order of the corpora is not consistent as the sampler narrows.
The Spearman correlation between the designability at the base sampler (top-p 0.95) and at $$k = 5$$ is 0.62.
Therefore, corpora are comparable only for a given sampler.

The most designable model in Figure 4 is not trained on the curated corpus. It uses the depth-heavy 30% AF-ESM corpus (the one that shows about 46 structures per fold). 
That model generates 4.3% designable structures under the wide base sampler. At $$k = 5$$ its samples are 51.2% designable. 

---

## What the sampler's points are made of

Thirty-five points is a large gain. If it came for free, the right conclusion would simply be that everyone should tune their sampler harder. We show that it does not come for free: as the sampler narrows and designability rises, the same backbones move closer to the training set, land on the folds the model saw most often, and drift toward extended, helix-rich chains outside the native range.

### Proximity to the training set

{% include figure.liquid path="assets/img/2027-04-30-how-to-read-a-designability-number/fig2-cost-plane.svg" class="img-fluid" caption="Figure 5. Designability against proximity to the training set; each path is one model." %}

We report how each model moves as we narrow the sampler, from its base sampler to $$k = 5$$. The horizontal axis is the median TM-score to a reference set we keep the same for every model: the 617,553 PDB and Swiss-Prot chains. 
In Figure 5, moving right means the samples look more like known structures. For the curated models that reference set is also their training set. They finish near 0.99. This means that the model is doing more retrieval than generation.


All models' curves move up and to the right as $$k$$ decreases. The curated models go from 0.51 at the base sampler to 0.99 at $$k = 5$$. 
The broad models start a little higher, between 0.53 and 0.58, and stop around 0.78. Part of that gap is the reference set itself: the reference is PDB plus SwissProt, which is the curated training set, so if a broad model copies an AFDB or ESM Atlas chain from its own training data, that copy does not show up on this axis. When we search each model against its own training split instead, four of the broad models already sit at 0.65 to 0.67 at the base sampler, compared with 0.50 and 0.51 for the curated pair.

This observation was already reported by Trippe et al. on one model and one corpus <d-cite key="trippe2023diffusion"></d-cite>:

> We found a strong positive correlation between scTM and this minimum TM-score, indicating that
> many of the most designable backbones generated by ProtDiff were a result of training set
> memorization.

FoldingDiff and ProteinSGM measure the same relation and find it just as strong, at $$r = 0.78$$ and $$R^2 = 0.60$$ <d-cite key="wu2024foldingdiff,lee2023proteinsgm"></d-cite>. FoldingDiff reads it in the opposite direction from Trippe, as evidence of quality rather than memorisation. 
We extend Trippe et al. by running the same analysis over nine models that differ only in their training corpus, and by sweeping the sampler on each one. 
We describe in the next two subsections what the samples land on as they move.

The effect is not universal. Ambient Proteins sweeps its own noise scale and finds TM-novelty essentially flat, at around 0.77 <d-cite key="daras2025ambient"></d-cite>.
We think that truncation of a discrete autoregressive sampler and annealing of a diffusion sampler might behave differently.

### Abundance of the structures reproduced

We now characterise how the generated samples approach the training set. For every sample we record the size of the training family that its nearest neighbour belongs to and report the results in Figure 6. 

{% include figure.liquid path="assets/img/2027-04-30-how-to-read-a-designability-number/fig3-family-size.svg" class="img-fluid" caption="Figure 6. The size of the training family each sample's nearest neighbour belongs to." %}

At the base sampler, the median sample lands on a family of about ten members. At $$k = 5$$ the best corpus lands on families of 307, a thirtyfold climb.
As the sampler narrows, the generated structures get closer to the families the model saw most often. Those families are the ones it can reproduce cleanly, and a clean copy passes the designability pipeline.

### Departure from the native structure distribution

{% include figure.liquid path="assets/img/2027-04-30-how-to-read-a-designability-number/fig4-secondary-structure.svg" class="img-fluid" caption="Figure 7. Helix and strand fraction against sampler width, with the native ranges." %}

Each panel reports one secondary structure type, with the nine corpora in the same colours as above. The shaded band reports the native range, measured on real chains with DSSP <d-cite key="kabsch1983dssp"></d-cite>: PDB chains are 25.2% helix and 20.7% strand, and AlphaFold SwissProt chains are 35.5% and 17.1%.

Again, we find that narrowing the sampler raises helix and lowers strand, for every corpus. At $$k = 5$$ the broad-corpus models produce chains that are 61% to 68% helix and 6% to 10% strand, well outside that band. 
The radius of gyration rises with the helix content, from about 20 Å at the wide sampler to 41 Å.
For reference, a compact globular chain of 220 residues, (which corresponds to the mean length at $$k = 5$$), sits near 17 Å.
The narrow samplers over-represent long helices, rather than the compact folded domains the native band covers.

Inside one model, designability, helix fraction and proximity to the training set rise together as the sampler narrows, at $$+0.92$$ and $$+0.93$$. We cannot say which one carries the gain.

---


## Conclusion

In this work, we studied the designability of generated structures through two prisms: the training corpus and the sampling rule. 
To do so we trained a series of decoder-only transformer models keeping the architecture, the optimiser, the schedule and the scorer fixed.

Our experiments confirm that the corpus indeed moves designability.
We find that the largest impact on designability is due to composition: at the same training budget, curated PDB plus SwissProt gives 11.7% at the strict bar; mostly high-confidence AFDB and ESM Atlas gives 3.5%.
How structures are weighted during training costs less. Flattening large families, deepening the AF-ESM slice and keeping one chain per fold each cost a few points. The exception is when one chain per fold also lets the experimental share collapse, as in Genie-style recipes.
Note that each corpus was trained once, so gaps of a few points between corpora are directional.

Our study shows that the sampling rule moves the designability by much more. Proteina and FoldFlow-2 had already shown that a sampling hyperparameter can swing designability by tens of points, and both report diversity or novelty beside those swings. We measure the same fact across nine corpora: narrowing top-k raises designability from 11.7% to 46.9% on the best wide-sampler corpus.
We looked at what those extra points are made of. The generated structures of narrow samplers sit nearer to the training set, on its biggest families, and further outside the native secondary-structure range.
On that corpus a batch also loses its variety: it covers 224 distinct folds at the wide sampler and 36 at $$k = 5$$.

The headline designability number at the start of this post is not a property of a single generator. We showed that we must read it as the outcome of a protocol: a training mixture, a sampling rule, and a refolding check, reported as one percentage. In our experiments, the sampling rule moved that percentage more than the training mixture did, and the extra points come from replication: near-duplicates of training chains, drawn from the training set's largest families, with fewer distinct folds in each batch.

---

## Limitations

**The models are weak.** Our best trained model reaches barely 11.7% at the strict bar without any sampler tuning. 
Whether the same effects hold for a model that is 90% designable is untested here.
However, Proteina's own pair of 35.4% and 99.0%, and FoldFlow-2's 0.104 to 0.976, show that the sampler contribution to designability is large at the top of the range as well. Both methods are flow-matching models, so the effect is not specific to autoregressive sampling either.

**One seed per corpus.** We trained each corpus once, and our reported intervals cover sampling noise only. Gaps of a few points between corpora therefore give a direction, not an accurate ranking. The sampler effect is far larger than that: every corpus moves by tens of points.

**Substitution, not addition.** We trained every model with the same amount of compute. With a fixed amount of steps, presenting predicted structures to the model means presenting curated or experimental structures less often.

**Length is not held fixed.** Mean sampled length runs from 163 to 231 residues. Designability, TM-score and radius of gyration can all move with length.

**The cost is shown for top-k truncation.** The collapse toward the training set and toward long helices may be specific to top-k and autoregressive models. Other samplers may behave differently: Proteina's noise reduction pays in a higher max TM-score to the PDB and a lower diversity fraction. FoldFlow-2's annealing pays in lower MaxCluster diversity, but its average max TM-score to the PDB does not rise.

**One model size, one alphabet.** Every run here uses an 85M-parameter transformer and an 8,192-code alphabet. Whether the same corpus and sampler effects hold at larger scale is outside the scope of this study.

**One objective.** All nine models use plain next-token prediction, with every residue weighted equally. Ambient Proteins <d-cite key="daras2025ambient"></d-cite> uses predicted structures differently, gating each chain by its pLDDT along the diffusion schedule. We did not test the autoregressive equivalents, such as weighting the loss by pLDDT or masking low-confidence residues.
