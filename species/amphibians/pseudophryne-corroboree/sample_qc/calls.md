# Calls: Pseudophryne corroboree (southern corroboree frog)

Fresh review under SPEC 0.2 by v2-a3, 2026-12-20. Twenty sheet samples, one run each, all in PRJNA1088171.
The source paper is Davidson et al. 2026 (P1); its Table S1 lists all 20 frogs by name. No row of `samples.tsv`
uses basis `judgement`, no pair is `unsure` or `drop both`, and no BioProject link is `sample_match`. The sections
below explain the decisions that set the usable count (DEC1-DEC9) and what an independent reviewer said about them.

## Sample type (DEC2)

**Question.** Were these 20 frogs born in the wild?

**Evidence.** P1 Methods 2.1: "toe clips were sequenced from 20 wild‐caught founding frogs that were likely parents
of the F1 individuals in this study". Table S1 lists exactly the 20 sheet frogs (frog ID = BioSample `isolate` = run
library name) as toe clips sequenced at AGRF, each with "the historical source population from which founders were
collected"; its caption adds "Frogs with unknown locations were wild caught, but their exact origin is no longer known"
(B00699, B40302). The records name the same wild sites in `birth_location`. They were held at Melbourne Zoo or Taronga
when toe-clipped in 2022 (`collection_date` 2022 is the toe-clip year, not the capture year). P3, about other colony
frogs, says colony frogs "were collected as eggs from the wild"; eggs collected in the wild are `wild` too (POLICY 19).
The only captive-bred frog in Table S1 (JCU03CS) is not on the sheet.

**Call.** `wild`, basis `paper`, for all 20. No competing origin is plausible for these animals: the paper that
generated the data describes them individually as wild-caught founders.

**Independent review.** Fable read the same sources and gave `wild`/`paper`, high confidence, having weighed
"captive-bred F1 mislabelled as founders" and rejected it.

## Data type and pooling (DEC3)

**Question.** SRA and ENA give LibrarySelection "Restriction Digest" for every run, and the experiment record says
"Pooled sample libraries were prepared". Are these individual whole-genome data?

**Evidence for WGS.** P1 Methods 2.1: "Whole genome sequence (WGS) data from 23 P. corroboree was generated", sequenced
at AGRF "aimed at achieving approximately 10× coverage"; Table S1 depth is computed over the whole 8.8 Gb genome
(14.1-34.1×). BioProject title and description: "whole genome sequencing". Experiment SRX23955129: "All sample
extraction, preparation, and whole genome sequencing (WGS) was performed at the Australian Genome Research Facility".
The pipeline's mean depth (11.5-27.2×) and covered bases (8.64-8.75 Gb) are what genome-wide shotgun data give; a
restriction-digest reduced-representation library would cover a small fraction of the genome.

**Evidence against.** Only the SRA/ENA selection field, with no library protocol behind it. SPEC 6.3: that field
"never decide[s] the value alone"; the disagreement is in each sample's `attention`.

**Pooling.** Each run carries one frog's library name and BioSample, and Table S1 reports reads per frog. "Pooled
sample libraries" follows "normalised to a total of 150 ng per sample" and describes multiplexing per-frog libraries
on a lane. The article's "The WGS data was pooled and evaluated using FastQC" describes analysis. Per POLICY 31 a lane or
library phrase cannot establish pooling. Genetics are consistent (uniform allele-balance shift, no outlying
heterozygosity, discrete relationship classes) but were not needed.

**Call.** `WGS`, `pool_seq = no`, basis `paper`, high confidence. Fable agreed on both, high confidence.

## Provenance (DEC8)

Place = Table S1 population (identical to the record `birth_location`), written `Australia: New South Wales, <site>`.
New South Wales comes from Figure S1, which maps "the historical Pseudophryne corroboree locations from which founding
frogs for the captive breeding and assurance colony were collected" with Kosciuszko National Park "(NSW, Australia)".
The site markers are vector graphics that could not be read, so no site is placed more precisely than its name. No
coordinates exist in the records or papers, and site names are not geocoded (SPEC 6.5). The two founders of unknown
site get `Australia: New South Wales`, the region shared by every founder site. The holding zoo is in
`location_notes`. Spellings are kept as in the record and Table S1 ("Ogilivies Quarry", "Upper Ogilvies",
"Upper Jugumba"); Figure S1 spells "Oglivies".

### Site labels and genetics

Genetics do not change any place (SPEC 6.5, POLICY 9), but two observations are recorded in `attention`:

- The two Ogilivies Quarry founders (A80091, A80100) are unrelated to each other (KING -0.021), yet each is a
  second-degree relative of the Far Dargals founder A90355 (0.117, 0.129).
- The two Hell Hole founders sit in different genetic groups: A90359 in the main cluster, 12HH32 set apart on PC2
  (KING between them -0.289).

The sites lie 6-19 km apart (P3), so the relationships across sites could be biological (adult movement, related
breeders at neighbouring sites), or a label could be wrong. P1 itself notes "relatedness among some founding frogs".
Nothing here establishes an error.

## Chromosome panel (DEC9)

**Reassessed:** 2026-12-21 (POLICY 44): unchanged. The basis of the provisional chromosome-8 assignment is in `panel.json` and below; `kinship/sex.tsv` now records the Table S1 sexes, which agree with the BioSample for all 20; see Reassessment.

The assembly (P2) has 12 chromosomes, numbered only. No published sex-determination system was found, and a genome-note
reviewer asked "Is this a ZW species?" without an answer in the version read. The first panel used all 12 chromosomes
in `nuclear` mode. The required by-sex comparison in `chromosome_stats.tsv` then showed one clear signal.

- On chromosome 8 (CM051808.1), heterozygosity relative to each sample's genome-wide rate is 1.06-1.33 in all 16
  recorded males and 0.80-0.96 in all 4 recorded females.
- The other 11 chromosomes show no sex difference: female and male medians are 0.94-1.10 on each.
- A by-sex scan of chromosome 8 in 50 Mb bins (QC VCF, GQ ≥ 20, DP ≥ 8, each sex's rate scaled to its genome-wide
  rate) located the excess. Relative heterozygosity was:

  | bin (Mb) | males | females |
  |---|---|---|
  | 0-50 | 0.98 | 1.00 |
  | 50-100 | 1.43 | 0.97 |
  | 100-150 | 2.43 | 0.44 |
  | 150-200 | 1.15 | 0.67 |
  | 200-500 | 0.94-1.07 | 0.75-1.14 |

- Relative depth on chromosome 8 is 1.00 in both sexes.

This is the pattern of a homomorphic XY sex-linked region: males are heterozygous for X/Y differences that both map
to one chromosome. Chromosome 8 was therefore moved to `sex_linked` as "XY (provisional)" and the whole chromosome,
including any pseudoautosomal part, was left out of the primary panel. All statistics were recomputed on chromosomes
1-7 and 9-12.

The change mattered for kinship. On the 12-chromosome panel, male-male pairs had inflated chromosome-8 KING (for
example the unrelated A80091/A80100 scored 0.21 on chromosome 8 alone). Every pair classification is the same on both
panels. The values quoted below are from the final panel. This rests on genotypes alone and stays provisional; sex
labels were not questioned. `sex_pairs.tsv` holds the chromosome-8 pair counts.

## Population structure (DEC4)

**Reassessed:** 2026-12-21 (POLICY 42): the call stands; the populations are now Manjar and one non-Manjar group of 16, with no founder unassigned (DEC13); see Reassessment.

The four Manjar founders (09MJ31, 11MJA01, B40180, B40185) differ from the other founders in four ways:

- They form their own cluster on PC1 of both the pipeline PCA and the report PCA (16.8% of variance).
- They are near KING 0 with each other but -0.18 to -0.56 with everyone else.
- Their filtered F is negative (-0.08 to -0.13; others 0.14 to 0.35).
- They have three to seven times as many private transition heterozygotes as other founders (656-764 against 103-224).

The expected alternative causes are absent: their depth, missingness, allele balance, homozygote other-allele reads,
substitution spectrum and transversion sensitivity are ordinary (see "DNA quality").

Hudson FST between the four and the 14 founders of known non-Manjar site is 0.106 (QC VCF, GQ ≥ 20, DP ≥ 8, all 12
chromosomes); random sets of four non-Manjar founders give 0.003-0.010. P3 reports the same structure for other colony
frogs. Manjar was "the most differentiated" of four founder populations, with SNP FST 0.136-0.191 to Cool Plains,
Jagumba and Snakey Plains, against 0.106-0.125 among those three. Manjar also had the highest observed heterozygosity
(0.401) and allelic richness.

**Call.** Documented within-species population structure. The four get no `other species`, hybrid or
`genetically divergent` flag (SPEC 6.1.2, POLICY 27, 28) and stay eligible. They form the "Manjar" population in
`populations.tsv`.

**Independent review.** Fable reached the same call (moderate-high confidence), noting that excess heterozygosity or a
PCA position alone cannot settle ancestry. The P5 abstract reports four allopatric regional groups across both
corroboree species, but P5 was not obtained, so whether Manjar lies in a different region from the other founder sites
is unchecked. Nothing in the sources read suggests hybrid ancestry with P. pengilleyi.

## DNA quality (DEC7)

All 20 pass the fixed criteria: F_MISS 0.087-0.141 and depth 11.5-27.2×. Neither reviewer made a counted call. REV2's
flag on B00699, "double the read depth of the other samples.", names no QC problem, and Table S1 confirms the doubled
yield (1.0 billion read pairs against a median of 0.49 billion).

I checked every cohort member on the primary panel, against the full cohort and against comparison groups (Manjar and
not-Manjar by record site, Melbourne Zoo and Taronga by Table S1). Nothing departs from its peers once depth and
heterozygosity are taken into account:

- `ab_shift` 0.057-0.080.
- `hom_mixed` 0.0006-0.0016 and `vis_homref` 0.006-0.020. B00699 is highest on `vis_homref`, as expected at twice the
  depth.
- C>T skew fraction 0.34-0.45.
- `tv_delta_het_rate` -0.020 to -0.008.
- Ti/Tv of skewed heterozygotes 1.06-1.28.

**09UO05 and 12HH32.** These have the highest F (0.35, 0.30) at ordinary depth (median genotype DP 11). They also have
the highest `het_ab_skew` and `ab_mid_def`. Across all 20, skew falls steadily as heterozygosity rises (09UO05 lowest
heterozygosity, highest skew), which a fixed background of spurious heterozygotes diluted by true ones would produce.
Their other-allele reads at homozygotes are low (`hom_mixed` 0.0008 and 0.0011), so mixed DNA is not indicated. Their
high F reflects their distance from everyone else (median KING -0.40 and -0.30) against pooled allele frequencies.

**Manjar founders.** Their negative F follows population structure (above).

**Call.** Pass, with no concern and no judgement failure.

## Kinship calibration (DEC1)

**Reassessed:** 2026-12-21 (POLICY 41, 45): kinship rerun with the current code and `kinship/sex.tsv`, every pair statistic unchanged; the first-degree standard is calibrated in DEC10; see Reassessment.

`kinship.html`, `pairs_stats.tsv` and `samples_stats.tsv` were reviewed on the primary panel (92,257 SNPs before
filters), with `whole/` alongside. Every sample has 19 scorable partners and 40,000-60,000 jointly called filtered sites
per pair.

- **Baselines are population-specific.** Between-population pairs are strongly negative and say nothing about
  relationships: Manjar to others -0.18 to -0.56, and the four PC2 founders to everyone.
- **Main cluster.** Among the 12 founders of the main cluster (SNP, OQ, JFT, FD, DS, Hell Hole A90359, UJ, both
  unknowns), the median filtered KING is -0.022.
  - The upper tail is continuous up to 0.038 (0.015, 0.021, 0.025, 0.036, 0.038).
  - Then there is a gap to 0.098, and seven pairs lie at 0.098-0.161.
- **Manjar.** The five other Manjar pairs are -0.018 to 0.013, and one pair is 0.080.
- **Filter sensitivity.** DP6, DP10 and transversion-only estimates move every related pair by less than 0.01 and
  leave it above the background.
- **Whole panel.** Values on the whole panel are close to the primary ones. The whole panel includes chromosome 8, which
  inflates male-male pairs slightly.
- **Re-estimation against a justified background** (`--background`, SPEC 7.1):
  - (a) The 12 main-cluster founders. This is the non-Manjar group without the Upper Cool Plains siblings, 09UO05 and
    12HH32, which sit apart on PC2. Members' F falls to -0.011 to 0.111. Pair k0 (observed over expected opposite
    homozygotes) is 0.33 for the SNP and DS pairs, 0.42-0.56 for the five family-cluster pairs, and 0.83-0.92 for the
    next pairs down (A90359/B10735, A90359/B40303, B00699/B40303, 11SP60/A90359).
  - (b) The four Manjar founders. B40180/B40185 KING 0.080, IBS0 0.0369, k0 0.70. With only four animals k0f (1.01)
    is unreliable, so KING-robust and the raw opposite count carry the call.
- **Chromosome breadth** (SPEC 7.1, POLICY 23). Per-chromosome KING-robust was computed for every related pair from
  the QC VCF with approximate genotype filters (GQ ≥ 20, 8 ≤ DP ≤ 60, heterozygote allele balance 0.2-0.8, no site
  filters; values run about 0.01-0.02 above the primary ones). Each relationship is positive on most chromosomes, and
  leaving out any one chromosome moves the genome-wide value by at most 0.03:

  | pair | leave-one-out range |
  |---|---|
  | 08UCPB10/08UCPB11 | 0.24-0.29 |
  | B40303/B40307 | 0.16-0.20 |
  | 11SP60/B10735 | 0.15-0.18 |
  | A90359/B00699 | 0.15-0.17 |
  | A80100/A90355 | 0.12-0.17 |
  | A80091/A90355 | 0.12-0.15 |
  | A80100/B00699 | 0.11-0.14 |
  | A90355/B00699 | 0.09-0.13 |
  | B40180/B40185 | 0.07-0.11 |

  No relationship rests on one region.
- **Whole-row shifts.** No row is shifted beyond population structure. 09UO05 (median KING -0.40), 12HH32 (-0.30) and
  the Manjar founders (-0.25 to -0.31) are shifted by structure, and their leads are background.
- **Identity.** No pair approaches identity: the highest KING is 0.250 with 548 opposite homozygotes. Pedigree records
  were not available, so no relationship could be checked against a documented link.

## Relatives (DEC5, DEC6)

**Reassessed:** Superseded 2026-12-21 by DEC10 and DEC11 (POLICY 41): only 08UCPB10/08UCPB11 (full siblings) stay `close relative` (`separate`); the Snakey Plain and Dargals Saddle pairs and the five family ties are second degree, `more distant relative` (`record`), and the Manjar pair is `record`; the family is not thinned (DEC12); see Reassessment.

The pairs are classed against the calibration above (`pairs.tsv`). None is the same genome, and all keep both for QC.

**`close relative`, cohort_effect `separate`:**

- **08UCPB10/08UCPB11** (Upper Cool Plains, Taronga, consecutive IDs): KING 0.250, IBS0 0.011, k0 0.22. First
  degree, most likely full siblings: 548 opposite homozygotes on 49,488 sites is too many for parent and offspring.
  High confidence.
- **B40303/B40307** (Dargals Saddle) and **11SP60/B10735** (Snakey Plain): KING 0.161 and 0.158, IBS0 0.014, k0
  against the main background 0.33. Between first and second degree. High confidence.
- **A five-founder family cluster**, all second-degree-like, moderate confidence:
  - A90359/B00699 0.146
  - A80100/A90355 0.129
  - A80091/A90355 0.117
  - A80100/B00699 0.110
  - A90355/B00699 0.098

  A80100, A90355 and B00699 form a triangle. A80091 ties only to A90355, and A90359 only to B00699. The cross pairs
  A80091/A80100, A80091/B00699, A80100/A90359 and A90355/A90359 are at background (-0.029 to 0.012). The family
  pattern is coherent. A90355/B00699 is the weakest. Classing it as `more distant relative` would not change the subset,
  because both members are already tied to A80100 by `separate` links.

**`more distant relative`, `prefer separate`:**

- **B40180/B40185** (Manjar): KING 0.080 against a Manjar baseline near 0, with 1,885 opposite homozygotes against
  2,569-2,949 for the other Manjar pairs. Second to third degree, moderate confidence. The alternatives are
  `close relative` and `uncertain`. Both would also keep the two apart in a subset of 14.

**Reviewed and resolved as background (`unrelated or distant`, `none`):**

- The next main-cluster pairs: A90359/B10735 0.038, A90359/B40303 0.036, B00699/B40303 0.025. They head a continuous
  tail, with background k0 0.83-0.91.
- The top-partner leads of the structurally shifted founders.
- The Manjar leads with 09MJ31 and 11MJA01.

**Reviewer records.** REV1 accepted the tool proposal king:relative-first on 08UCPB11. REV2 accepted
king:relative-second on 08UCPB11, 11SP60, A80100, A90359 and B40307. These are cited in `pairs.tsv`. Each matches one
of the relationships above, and none bears on QC.

**Independent review.** Fable classified all eleven pairs it was given exactly as above. Its confidence matched mine
except for A90355/B00699, which it called "low-moderate" and I recorded as moderate. It suggested adding
B00699/B40303 as reviewed background, which is done.

## Default unrelated subset

**Reassessed:** Superseded 2026-12-21: 19 of 20 candidates, only 08UCPB11 left out; see Reassessment.

`derive.py` selects 14 of 20 candidates (all wild, all passing). The six left out:

| left out | reason | kept relative |
|---|---|---|
| 08UCPB11 | full sibling | 08UCPB10, higher depth |
| B40307 | close relative | B40303 |
| 11SP60 | close relative | B10735 |
| A90355 | family cluster | A80091 and A80100 kept instead |
| B00699 | family cluster | A80100 and A90359 kept instead |
| B40185 | prefer separate | B40180 |

**Coverage.** All 10 named founder sites in the data are represented except Far Dargals: A90355, its only founder, is
the hub of the family cluster. One of the two unknown-site founders is retained (B40302). Keeping A90355 would cost
both Ogilivies Quarry founders, giving 13 instead of 14.

**Composition.** The subset holds three Manjar founders, nine of the main-cluster or nearby founders, and the
structurally distinct 08UCPB10, 09UO05 and 12HH32.

**Limitations.**

- The default subset mixes a strongly differentiated population (Manjar) with the rest. Analyses that assume one
  panmictic population should treat the populations separately.
- Founders from neighbouring sites can be second-degree relatives, so relatedness below KING 0.04 (third degree and
  beyond) is not resolved and may remain among the 14.

No `selection.tsv` change was needed.

## Independent checks

Fable (independent reviewer) was given the original sources, the governing SPEC and POLICY sections and the extra
computations, without my answers. It agreed on:

- sample type (`wild`/`paper`, high);
- pool-seq (`no`, high);
- data type (`WGS`, high);
- Manjar as ordinary population structure (moderate-high);
- every pair class.

It asked that site-label oddities be noted in `attention`, which is done. It also asked that the main-cluster
background be described precisely: it omits 09UO05 and 12HH32 as well as Manjar and the Upper Cool Plains siblings.
That is now stated above.

The chromosome-8 panel change was made after Fable's review. It changed no classification and was not separately
reviewed. Fable's pair figures (12-chromosome panel) differ from the final ones by at most 0.009.

## Reassessment 2026-12-21

Update within the current review (POLICY 40) by v2-r6 under the rulings to POLICY 55 (code at `d429668`). The
coordinator's mechanical re-derive had already read the Manjar pair's legacy `prefer separate` as `record` (14 → 15).

### Kinship rerun and recorded sex (POLICY 44, 45, 46, 47)

`kinship.py` was rerun with the current code and a new `kinship/sex.tsv` (Table S1 sexes, which agree with the
BioSample for all 20; `filters.md` lists no conflict and no panel warning). Every pair statistic and every earlier
sample column is unchanged, on both panels; the rerun adds the private-site, homozygous-ALT and genotype-level columns.
The provisional chromosome-8 assignment keeps its basis in `panel.json` (`sex_system`) and "Chromosome panel".

### POLICY 41: the first-degree standard (DEC10, DEC11)

The cohort holds one pair that is first degree on any reading, the Upper Cool Plains siblings (KING 0.250). It
calibrates the other ties. `investigations/first_degree_check.py` uses two measures that need no pedigree:

- **Sharing of both alleles (IBD2).** Full siblings share both alleles over about a quarter of the genome; parent and
  offspring and every second-degree relationship share at most one. Heterozygote concordance is h0 k0 + 0.5 k1 + k2
  (one shared allele gives exactly 0.5 at any allele frequency), so with h0 = 0.385 from the 38 untied main-cluster
  pairs, k2 follows from concordance and k0.
- **IBD0 windows.** In 50 Mb windows of the primary panel, the opposite-homozygote rate against the untied median
  marks windows sharing no allele (parent and offspring have none).

| pair | KING | k0 | concordance | k2 | IBD0-like windows | IBD2-like windows |
|---|---|---|---|---|---|---|
| 08UCPB10/08UCPB11 | 0.250 | 0.26 | 0.600 | 0.26 | 16% | 32% |
| 11SP60/B10735 | 0.158 | 0.33 | 0.452 | -0.02 | 26% | 4% |
| B40303/B40307 | 0.161 | 0.33 | 0.465 | 0.01 | 23% | 5% |
| A90359/B00699 | 0.146 | 0.41 | 0.465 | 0.02 | 31% | 3% |
| A80100/A90355 | 0.129 | 0.42 | 0.453 | 0.00 | 30% | 3% |
| A80091/A90355 | 0.117 | 0.50 | 0.433 | -0.02 | 38% | 2% |
| A80100/B00699 | 0.110 | 0.49 | 0.457 | 0.03 | 41% | 3% |
| A90355/B00699 | 0.098 | 0.56 | 0.422 | -0.03 | 43% | 2% |
| B40180/B40185 (Manjar) | 0.080 | - | 0.416 | - | - | 0% |
| four untied controls | -0.03 to 0.04 | 1.00-1.18 | 0.363-0.403 | -0.01 to 0.04 | 73-81% | 0-1% |

The sibling pair behaves as full siblings should (k0 and k2 both about 0.25). Every other tie shares both alleles
almost nowhere, which rules out full siblings, and has 23% or more of its windows IBD0-like, which rules out
parent and offspring. The Snakey Plain and Dargals Saddle pairs (KING 0.16) lie where KING overlaps first and second
degree. The evidence favours second degree with more than the usual half of the genome sharing one allele (k0 0.33),
for example half-siblings whose other parents were related. Both are isolated pairs, so each is `more distant
relative` with `record` and both members stay (11SP60 and B40307 enter the cohort). The five family ties are second
degree as before and now `record`. The Manjar pair stays `more distant relative`, now `record` (DEC11).

### POLICY 41: the five-founder family (DEC12)

A80091, A80100, A90355, A90359 and B00699 carry five second-degree ties: a triangle (A80100, A90355, B00699) with
A80091 tied only to A90355 and A90359 only to B00699. The other five pairs are at background, including the two
Ogilivies Quarry founders (-0.021). I do not count this as heavy over-sampling:

- It is a chain around a triangle, not a sibship of one parent.
- The animals come from three recorded sites and one unknown site.
- The source paper reports an effective size of about 30 and relatedness among founders [P1], so ties like these are
  the background kinship of a small population, which ruling 41 says is not enough on its own.

Thinning would cost Far Dargals (A90355 is its only founder) or the deepest genome (B00699, 27x). The minimum cut, if
Tim wants one, is B00699: it is of unknown site and carries three of the five ties, and the cohort would be 18.

### Default subset

`derive.py` selects 19 of 20. Only 08UCPB11 is left out, as the full sibling of 08UCPB10, which has higher depth.
Every named founder site and both unknown-site founders are now represented, Far Dargals included. The subset is
pruned for close relatives only. It keeps eight recorded second-degree or weaker ties: the Snakey Plain pair, the
Dargals Saddle pair, the five family ties and the Manjar pair. For stricter pruning, the `record` rows of `pairs.tsv`
list them; leaving out 11SP60, B40307, A90355, B00699 and B40185 removes all eight and gives the earlier 14.

### POLICY 42: populations (DEC13)

Manjar stays separate:

- It is alone on PC1 (16%).
- Hudson F_ST against the ten core founders is 0.152.
- It is the most differentiated and most heterozygous of the founder populations in P3.

The six founders left unassigned before now join the other 15 non-Manjar founders in one group of 16
(`investigations/group_fst.py`):

- **09UJ12 and B40302** sit at the edge of the core. Their F_ST to it is 0.058 and 0.084, against 0.122 and 0.158 to
  Manjar, and their F_ST to each other is -0.001. Each core founder against the other nine is -0.074 to 0.002.
- **08UCPB10/11, 09UO05 and 12HH32** are set apart on PC2 and PC4, but they do not form a group (09UO05 against 12HH32
  0.230). Their single-animal F_ST is inflated by their own homozygosity (09UO05 F 0.35, 12HH32 0.30), so I compared
  mean allele differences instead. These cancel an animal's own drift. Each of the four is as far from Manjar as any
  core founder is (0.387-0.394, against 0.389-0.394) and nearer the core (0.335-0.343).
- **Site evidence.** Their branches are single animals or one sibling pair, and a second Hell Hole founder (A90359)
  sits in the core.
- **Published view.** P1 describes low differentiation within and between subpopulations, managed as one unit.

The published split of Cool Plains, Jagumba and Snakey Plains (P3, F_ST 0.106-0.125) is not used. It was assigned to
other colony frogs collected as eggs, and our Jugumba and Snakey Plain founders are not separated (F_ST 0.045). The
evidence column in `populations.tsv` describes the internal structure.

The four outer founders are the least certain members of the group. The alternative is to leave them unassigned;
Fable judged that defensible too.

### POLICY 45 and 55 (DEC14)

The joint VCF holds no pools, so POLICY 55 changes nothing. The four Manjar founders hold 42% of the 19,923 privately
polymorphic sites; the largest single sample holds 11%. A scratch run without the 14,366 sites only they make
polymorphic (`kinship.py --drop-private-of`) changes no call:

- Non-Manjar pair KING moves by at most 0.001, Manjar pairs by at most 0.006 (B40180/B40185 0.080 → 0.084), and the
  order of related pairs is unchanged.
- Manjar-to-other pairs become less negative by up to 0.12.
- Manjar filtered F rises from -0.08 to -0.13 to between 0.01 and 0.06; the others fall by about 0.04.

Manjar's negative F therefore partly reflects its private variation against pooled frequencies, as DEC4 and DEC7
already read it.

### POLICY 39, 43, 48, 49, 52: no change

- **39.** No sample carries an informational note, and DEC7 found no DNA quality finding to record. The new
  genotype-level diagnostics (ruling 47) change nothing:
  - `het_ratio` follows population (Manjar 1.28-1.36; 09UO05 and 12HH32 0.79 and 0.85).
  - The allele-balance tails are uniform (low 0.089-0.121, high 0.005-0.011), as is `shared_ab_out` (0.095-0.126).
  - `private_ab_out` is higher in non-Manjar founders (0.23-0.54) than in Manjar (0.11-0.16), but it rests on only
    43-153 private heterozygotes each.

  All 20 stay `pass`.
- **43.** The highest filtered F is 0.35 (09UO05); no animal reaches 0.90.
- **48.** There is no hybrid or possible-hybrid flag and no introgression evidence; DEC4 stands.
- **49.** All 20 are `wild`, basis paper, with no market, herd or `(possible)` origin.
- **52.** No record or paper gives coordinates, so none were dropped.

### Report and independent review

The PCA was refit: 19 fitted, 1 projected (08UCPB10, a full sibling), 54,269 SNPs, PC1 16% and PC2 8%. Validation
gives 0 errors and 0 warnings. The report shows Manjar with 4 usable founders and the non-Manjar group with 15.

Fable received the evidence and rulings without my answers.

- **Pair classes.** It agreed on every class: high confidence for the full siblings and the family ties, medium-high
  for the Snakey Plain, Dargals Saddle and A90359/B00699 pairs, and medium that the Manjar tie is real (about third
  degree).
- **Family.** It judged the family not heavily over-sampled (medium confidence) and named B00699 as the minimum cut.
  I had leaned towards excluding B00699, and changed on its argument and on ruling 41's text on small populations.
- **Populations.** It agreed on two groups and no unassigned animals: high confidence for 09UJ12 and B40302,
  low-medium for the four outer founders.

## Open questions

None. No decision needs a human to settle it.

## Sign-off

- **Date and reviewer:** 2026-12-20, v2-a3 (lead, Opus). Baseline commit `7a0d082`.
- **Sources checked:**
  - P1 full text and Supplemental Information (Table S1, Figure S1), the source paper by data statement.
  - P2 genome note.
  - P3 bioRxiv preprint of P4.
  - ENA run report and experiment XML (D1), BioProject XML (D2), Dryad metadata (D3).
  - Europe PMC searches for the BioProject, the SRA study, two runs, two BioSamples and two text queries.
- **Gaps:**
  - P4 (Animal Conservation version of P3) and P5 (Morgan et al. 2008) were not obtained: Wiley served a bot check. P5
    would show the regional assignment of founder sites.
  - The Dryad README and data were not obtained: a token is required.
  - No published sex-determination system; the chromosome-8 assignment is provisional.
  - No coordinates for any founder site.
- **Independent check:** Fable reviewed the type, pooling, data type, Manjar and kinship calls and agreed (above). No
  further review is needed.
- **Counts:** sequenced 20; QC pass 20; passing wild 20; candidates 20; selected 14.
- **Open decisions:** none.
- **Validation:** `python3 src/validate.py pseudophryne-corroboree`, 0 errors and 0 warnings at release (see the
  report check below).
- **Report:** `report.html` and `papers.md` were generated and inspected (see "Report check").

### Report check

See the final section appended after the report was built.
- Coordinator, 2026-12-21 (after release): re-derived under POLICY 41 and 43, mechanical part only. 1 legacy `prefer separate` pair row(s) now read `record`: weaker ties no longer cost samples. Candidates 20; selected 14 → 15 (now in: B40185 (SAMN40463432)). The judgement parts of POLICY 39 and 41–49 are pending (`python3 src/reassess.py`).
- Reassessed: POLICY 39, 41, 42, 43, 45, 48, 49, 52, 55 (judgement), 2026-12-21, v2-r6: POLICY 41: 11SP60-B10735 and B40303-B40307 close relative/separate → more distant relative/record (sharing of both alleles about 0 against 0.26 for the full-sibling pair, IBD0 windows present: second degree favoured), the five family ties → record (second degree), the family of five is not heavily over-sampled and nothing is thinned, 08UCPB10-08UCPB11 stay full siblings/separate, the Manjar pair stays record (DEC10-DEC12); POLICY 42: Manjar kept, the main cluster and all six unassigned founders become one Non-Manjar group of 16 (DEC13); POLICY 45: kinship rerun, no pools, Manjar holds 42% of private sites and a run without them changes no call (DEC14); POLICY 44: `kinship/sex.tsv` from Table S1, no conflict, panel unchanged; no change for POLICY 39 (no informational DNA quality note), 43 (highest F 0.35), 48 (no hybrid evidence), 49 (all wild, paper), 52 (no coordinates) or 55 (no pools); Fable independent, agreeing on every pair class, the family and the populations; validation 0 errors, 0 warnings; report rebuilt (PCA 19 fitted); counts sequenced 20, pass 20, passing wild 20, candidates 20 unchanged; selected 14 → 15 (coordinator) → 19.

## Report check (2026-12-20)

`report.html` and `papers.md` were built after validation (0 errors, 0 warnings) and read in full as text.

- **Counts.** The header and "Usable samples" show 20 sequenced, 20 individual WGS, 20 passing QC, 20 wild and 20
  eligible. 14 are in the default subset (-6 for kinship), in one group. Population counts are Manjar 3 usable and
  main founder cluster 6 usable, plus 5 unassigned.
- **Decisions.** All nine decisions are shown as settled by the agent, with none open.
- **Collections.** Rows are by place under P1, linked by data availability.
- **Exclusions.** The six left-out founders and their reasons match `unrelated.tsv`.
- **Figures.** Relatedness, PCA (15 fitted, 5 projected, 54,430 SNPs, PC1 17%, PC2 9%), heterozygosity (20 of 20
  with filtered F, pipeline F alongside) and depth against missingness are all present, with the captions above. No
  map is shown, because no coordinates exist.
- **Per-sample checks.** The LibrarySelection conflict and the site-label observations appear under "Notes for
  reanalysis".
- **papers.md.** One section for PRJNA1088171 with its justification, rejections and searches.
