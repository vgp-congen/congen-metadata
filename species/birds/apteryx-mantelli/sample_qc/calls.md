# Judgement calls: Apteryx mantelli (North Island brown kiwi)

Fresh review by v2-b67, 2026-12-22, under SPEC 0.2 and POLICY rulings 1-55. Nineteen sheet samples: 17 birds of
Bemmels et al. 2021 (P1, PRJNA745563, HiSeq X) and two libraries of one embryo from Le Duc et al. 2015 (P2, PRJEB6383,
Genome Analyzer II). Both projects have explicit data statements in their papers (`bioprojects.tsv`, link
`data_availability`). The mapped assembly is the VGP male bAptMan1.hap1 (GCA_036417845.1, SAMN39257886), which is not
on the sheet, so no sample is a `genome sample`.

## Sample type

### P1 birds sampled alive (DEC3)

Affected: SAMN20169426, SAMN20169428, SAMN20169429, SAMN20169430, SAMN20169431, SAMN20169432, SAMN20169433,
SAMN20169434, SAMN20169435, SAMN20169436, SAMN20169437, SAMN20169438, SAMN20169439, SAMN20169440, SAMN20169442,
SAMN20169443. Call: `wild (possible)`, judgement. Moderate confidence.

- For wild: P1 presents its 52 birds as samples of the 11 natural kiwi lineages and lists each with a field
  "Sampling locality" in Table S1 (forests, reserves, national parks, a farm station, a lake shore; checked against
  every BioSample). Two Coromandel birds (R 32852, R 32860) and one Eastern bird (R 43538) appear at the same named
  forest sites in the group's earlier sample list (P3 Dataset S1). In that list a captive bird ("Bracken") is placed
  at its facility (Westshore Wildlife Reserve, Napier), so a facility-held bird would probably show a facility here.
- Against an unqualified call: P1's ESM says "Blood and pin feather samples were collected from radio-tagged wild kiwi
  and live captive kiwi as part of existing research programs" and never says which birds were captive. The
  alternative comes from the paper itself, not from speculation. A captive bird listed under its source area cannot be
  excluded for any one of these birds.
- Not `unknown` and not `captive (possible)`: nothing places any of these birds in a facility.
- Effect: none on candidacy. `wild (possible)` birds stay candidates for the default cohort.

### KW18, the carcass (DEC4)

SAMN20169441 is `wild`, basis paper. Its title is "kiwi carcass 1", recorded at Mangatiti Valley, Waimarino Forest, in
2001, and it belongs to P1's third category, "tissue samples ... opportunistically sampled from deceased individuals",
not to the live captive birds. SPEC 6.1.1 treats animals found dead in the field (roadkill) as ordinarily wild unless
something suggests release or escape, and nothing does. The independent reviewer would have kept it with the other P1
birds as `wild (possible)` (disagreement recorded below); the difference does not change its candidacy.

### The Le Duc animal, kiwi code 73 (DEC13 supersedes DEC5)

SAMEA2554516 and SAMEA2554517 (one bird): `wild (possible)`, judgement. Moderate confidence.

- P2: "The sequenced individuals originate from the far North (kiwi code 73) ... They were sampled in 1986 (kiwi code
  73) ... in 'operation nest egg' carried out by Rainbow and Fairy Springs, Rotorua", and DNA came from embryos.
  Operation Nest Egg takes eggs from wild nests, so taken at face value the animal is wild (SPEC 6.1, eggs collected
  from the wild).
- Conflict: the DOC report on the programme says it "was started in 1994" (D6), with systematic collection since 1995.
  Rainbow Springs' own account says it joined in 1995 and "Up to that point all the eggs that were incubated at Rainbow
  Springs were from the captive breeding birds" (D7, corroborated by D8). So either P2's year or its programme name is
  wrong. If the year is right, the embryo could come from a captive pair, which would make it `captive`.
- Tim retained `wild (possible)` on the strength of the study's account of kiwi 73. A date error
  or a programme name applied to all three embryos could explain the conflict. The far North may
  describe parental provenance if the egg was laid in captivity. Keep that broad origin without
  coordinates. Rotorua identifies the facility.
- Kiwi 73 clusters with KW01 and KW03 in Northland. Its filtered heterozygosity (0.105, compared
  with 0.103 and 0.114) gives no clear reason to exclude it as unrepresentative of these wild
  genomes. Genetics alone cannot establish whether the egg came from a wild nest.
- For analyses sensitive to possible captive origin, omit **SAMEA2554516** from the default cohort.
  The other library, SAMEA2554517, is already excluded as a duplicate. This leaves 14 individuals,
  including two from Northland.
- Next check that could change this: a DOC or Rainbow Springs record for kiwi 73, or the P2 authors.

## Identity: SAMEA2554516 and SAMEA2554517 (DEC2)

Same animal, records match, keep SAMEA2554516. High confidence.

- Records: both BioSamples are titled "Kiwi individual 73" (names "240 bp" and "420 bp"), female, "used for genome
  assembly". P2 Additional file 1 Table S1 gives 42.88 Gb (240 bp) and 32.56 Gb (420 bp) for individual 73, matching the
  sheet runs' 42,875,263,358 and 32,568,182,250 bases.
- Genetics: filtered KING 0.4786, 1 opposite homozygote in 21,975 joint sites, 2,338 of 2,410 heterozygotes shared
  (hetconc 0.970), stable at dp6 0.477, dp10 0.484 and transversions 0.437. A parent and offspring could not share 97% of
  heterozygotes; the remaining discordance fits dropout in the 8.4x copy (49% duplicates).
- Kept: SAMEA2554516 (18.36x against 8.40x). SAMEA2554517 fails as its duplicate.

## Chromosome panel and sexes (DEC10)

Primary panel: chromosomes 1-42 and the chromosome 38 unlocalized scaffold (NCBI sequence report, D5); Z (CM071251.1
and three unlocalized Z scaffolds) separate; MT organellar; 361 unplaced scaffolds unassigned. The reference is a male,
so W is absent. The Z label checks out against the cohort: the two recorded females (one animal) have raw Z
heterozygote rates of 0.52 and 0.42, and the other birds split cleanly into a high group (0.49-0.53: KW03, KW06, KW13,
KW16, KW18, KW19, KW20, and KW05 0.57) and a low group (0.03-0.07: KW01, KW09, KW10, KW11, KW12, KW14, KW15, KW17, and
KW04 0.09). This fits female W reads mapping to Z and creating Z/W "heterozygotes"; the high group is provisionally
female. These are genotype-based assignments only, not recorded sexes, and nothing depends on them. No numbered
chromosome shows a comparable sex difference (at most 0.03 in het rate). Chromosomes 11, 20 and 24 and the unplaced
JAYMGQ010000166.1 carry many allele-imbalanced heterozygotes in both sexes alike, an artefact shared by all samples.

## Kinship calibration (DEC1)

Measured on the primary panel, filtered setting, 19 samples, 18 scorable partners each.

- Structure dominates: between-lineage pairs have filtered KING -0.374 to -0.096. Within lineages outside Coromandel,
  -0.182 to 0.019 (IBS0 0.017-0.030), each with hundreds of opposite homozygotes. These are read as unrelated or distant.
- Whole-row lows: SAMN20169429 (KW04) and SAMN20169430 (KW05) from their distorted genotypes (see DNA quality);
  SAMN20169426 (KW01, Northland) and SAMN20169434 (KW11, Eastern, Opotiki) from population structure (each is low with
  its own lineage too; P1 found the Northland lineage not monophyletic). KW01 is also the shallowest passing bird
  (8.4x), but KW11 is 15x, so depth is not the explanation for both.
- KW04 and KW05 dominate private sites (4,345 and 10,573). Dropping the 19,771 QC sites polymorphic only because of
  them (`kinship.py --drop-private-of`, scratch run) left every other pair's filtered KING unchanged to the fourth
  decimal and raised all IBS0 values uniformly, so they do not bias the other comparisons.
- Known pair: the two libraries of kiwi 73 are the only same-genome pair (above).
- No likely first-degree pair. P1 removed three birds as duplicates or parent-offspring before deposit, which fits.

### Coromandel (DEC8)

SAMN20169431 (KW06), SAMN20169432 (KW09) and SAMN20169433 (KW10) are the only lineage with elevated within-lineage
kinship: KW06-KW10 0.0518, KW06-KW09 0.0479, KW09-KW10 0.0256 (IBS0 0.013-0.016, k0 0.70-0.85, 339-585 opposite
homozygotes, hetconc 0.34-0.40). None is first-degree: parent-offspring would have near-zero opposites and full
siblings far fewer, with KING near 0.25. The two KW06 pairs are depth-sensitive (dp6 0.067-0.070, dp10 0.034-0.036;
KW06 is 8.6x). They could be second- or third-degree ties or background kinship in a small population; KW07 and KW08,
numbered among P1's Coromandel birds, are missing from Table S1, so family sampling there is likely. Call: the two KW06
pairs `uncertain`, leaning weaker, `record`; KW09-KW10 `unrelated or distant`. KW09 and KW10 were sampled at Kuaotunu
on the same day but are distinct birds (different sample IDs in P1 and P3, 585 opposite homozygotes). No samples lost.

## DNA quality

### KW04 and KW05: failed by judgement (DEC11, POLICY 23 and 56)

SAMN20169429 (KW04) and SAMN20169430 (KW05) fail by judgement, each on its own evidence; one decision covers both
because the reasoning is shared. Cause unknown. High confidence for KW05, fairly high for KW04.

History. Both pass the two numerical rules (F_MISS 0.113 and 0.101; depth 9.40x and 8.52x). They previously failed
only by the former reviewer rule (criterion 3): REV1 manual fail for both, "weird PCA, neg het_f, moderately low
missingness"; REV2 manual fail, "qc:het_f<-0.1, driving PC2" (KW04) and "driving PC1" (KW05); tool proposal
qc:het_f<-0.1 (flag) accepted by REV1 and rejected by REV2 for both. Under POLICY 56 those calls are supplementary
evidence only, so the question was reassessed on the genotypes (2026-12-23, v2-p56-8).

Observation, against Northland peers (KW01 8.4x, KW03 10.3x, SAMEA2554516 18.4x) and the other passing birds
(`kinship/samples_stats.tsv`):

| | KW04 | KW05 | Northland peers | other passing birds |
|---|---|---|---|---|
| het_ratio (joint sites) | 1.83 | 3.28 | 0.84-0.97 | 0.87-1.07 |
| filtered F | -0.335 | -1.445 | 0.234-0.298 | 0.081-0.258 |
| ab_mid / ab_low_tail (DP>=15) | 0.40 / 0.26 | 0.18 / 0.30 | 0.57-0.69 / 0.040-0.124 | 0.55-0.73 / 0.035-0.117 |
| private sites / private_ab_out | 4,345 / 0.30 | 10,573 / 0.30 | 515-1,343 (KW03 0.02) | 869-1,718 / 0.007-0.057 |
| heterozygote Ti/Tv | 2.65 | 2.13 | 3.29-3.80 | 3.35-3.95 |
| tv_delta_het_rate | +0.017 | +0.061 | -0.019 to -0.017 | -0.024 to -0.013 |
| err_hom (homozygote other-read intercept) | 0.00041 | 0.00043 | 0.00005-0.00017 | 0.00006-0.00023 |
| percent mapped / properly paired | 93.01 / 89.41 | 87.79 / 84.31 | | at least 94.33 / 92.27 |

- Shape: heterozygote ALT fractions at DP>=15 pile at 10-30% in KW04 (with a second, normal peak at 40-55%) and peak at
  15-25% in KW05 (only 18% at 35-64%); depth-matched KW01 and KW06 have a small 10-15% bump only (`kinship/het_hist.tsv`).
- Independent prediction: if the excess comes from alleles outside this cohort, homozygous calls should show more
  other-allele reads where that allele is rare in the cohort, without a steeper frequency slope. Observed: rarest-bin
  other-read fraction 0.00055 (73 of 11,945 sites) and 0.00052 (41 of 7,954) against 0.00008-0.00026 in every other
  sample, ordinary higher bins and slopes c_hom 0.0014 and 0.0011 (`kinship/hom_bins.tsv`). Supported. Several of the
  other measures are consequences of the same excess heterozygotes and count as correlated evidence; the more
  independent lines are private-allele balance, Ti/Tv, the homozygote intercept and mapping.
- Breadth: among the 33 autosomes with at least 300 QC sites, the skewed share of heterozygotes is above all 17 other
  samples on 27 (KW04) and 29 (KW05), and raw heterozygosity on 19 and 25; the exceptions are small chromosomes and
  chromosomes 11, 20 and 24, where every sample carries shared imbalanced artefact heterozygotes
  (`kinship/chromosome_stats.tsv`). Against all 18 other samples (each focal bird compared with the other too) KW04 is
  top on only 2 and 5 autosomes because KW05 exceeds it everywhere. No region drives either result.

Alternatives checked.

- Lineage or admixture: genuine extra ancestry gives balanced heterozygotes and an ordinary Ti/Tv. Here the excess is
  allele-imbalanced, mostly unshared with the cohort (private sites 3-6 times the peers) and transversion-rich. The
  other Northland birds are ordinary, and P1 picked KW04 as its Northland SNAPPER/HyPhy bird for "low admixture
  proportion with other lineages" (P1, quoted in `papers_notes.md`). Not explained.
- Sex: the panel is autosomal. By Z heterozygosity KW04 groups with the provisional males (0.092) and KW05 with the
  provisional and recorded females (0.572); the other females' autosomes are ordinary, so female W reads do not create
  autosomal excess. KW04's Z is skewed too (skew 0.66, mean ALT 0.36, against 0.34-0.53 and 0.47-0.51 in all other
  samples), as expected of the same genome-wide distortion in a male. Not explained.
- Depth: low depth hides heterozygotes rather than creating them; KW01 (8.4x), KW06 (8.6x), KW09 (9.7x) and KW03
  (10.3x) are ordinary. Not explained.
- Reference or protocol: same reference, project and HiSeq X protocol as 15 ordinary birds. Sampling years (1991, 1988)
  carry no weight; KW14 (1984) and KW20 (1990) are ordinary.
- Pairwise: KW04-KW05 is each bird's least negative partner (filtered KING -0.121, hetconc 0.33, 330 opposite
  homozygotes in 12,731 sites), and about 4,850 of the 19,771 sites that only these two make polymorphic are carried
  by both. That hints at a shared extra source or handling artefact; it is suggestive only and does not change the
  call. Their KING with ordinary Northland birds (-0.20 to -0.79) is no better than between-lineage pairs.

Call. Fail by judgement under the third ground of SPEC 6.4: compelling, genome-wide, material distortion that survives
the biological, regional and technical alternatives. Roughly 45% (KW04) and two thirds (KW05) of filtered
heterozygous calls are excess, which makes the present calls unsuitable for heterozygosity, ROH, kinship, PCA and
allele-frequency work. Published problem: `widespread excess of allele-imbalanced heterozygous calls`. The pattern
suggests reads from a second, divergent DNA source, but no donor is identified and mis-mapped or paralogous reads
would also fit, so `mixed DNA` is not claimed.

Nearest alternative: pass with concern, most arguable for KW04 at about half KW05's magnitude. Rejected because the
distortion is already demonstrated across most autosomes by several partly independent measures; no further check
could make the present calls usable, only explain them. A SPEC 3.1 read-level check was not run for the same reason:
it could identify a source but not change the call. The reviewers' PCA and het_f observations are consequences of the
same calls and get no separate flag on a failed sample. P1 analysed both birds with genotype likelihoods and reports
no quality problem; that does not bear on these hard calls. Effect: none on the default cohort (both were already
outside it); the sensitivity run without their private sites (DEC1) still applies.

### KW16 (DEC12 supersedes DEC6)

SAMN20169439 passes with concern after human review. Against the four Taranaki peers (SAMN20169440-SAMN20169443): ab_shift 0.055
(0.020-0.031), low tail 0.068 (0.034-0.058), shared heterozygotes outside 20-80% 0.084 (0.042-0.076), heterozygote
ratio 1.07 (1.00-1.01), filtered F 0.081 (0.146-0.181), heterozygote rate at DP>=10 0.152 (0.122-0.135), mapping 98.35%
(99.6-99.8%, except KW20 at 94.3% with ordinary genotypes). About two thirds of the extra heterozygotes are
allele-imbalanced.

- Not regional: higher heterozygosity and skew on nearly every well-supported chromosome; omitting chromosome 1 left F
  0.074, ab_shift 0.054 and vis_homref 0.0056 (`kinship.py --check-region CM071209.1 --focus SAMN20169439`, 73,933 of
  84,674 SNPs kept).
- Homozygote ALT-read measures (c_hom 0.0026 and vis_homref 0.0053) and private-allele diagnostics
  are within the peer range. No individual donor stands out. Within-Taranaki KING is −0.016 to −0.030.
  Admixture could contribute to the excess heterozygosity but leaves the allele imbalance unexplained.

#### Targeted check of KW16, KW04 and KW05

The original review gave KW16 a note. We tested whether its imbalanced heterozygotes share a
distinctive sequence with KW04 and KW05. Shared low-frequency reads inconsistent with ordinary
diploid inheritance would support a concern. Ordinary balanced haplotypes would favour keeping the note.

Run `gzip -dc archive/genomeark/GCA_036417845.1/plink_input.vcf.gz | python3 species/apteryx-mantelli/investigations/shared_alleles.py`
from the evidence root for counts and indexed BAM target coordinates. At 1,507 autosomal sites KW04
and KW05 were both heterozygous (GQ ≥20, alternate fraction >0 and ≤30%) while at least eight of nine
background birds were called and all calls were homozygous reference. Seven birds were held out of site
selection. Restricting each to 6–14 allele reads, KW16 had alternate support at 55/1,068 sites compared
with 15/6,783 pooled observations in KW01, KW03 and KW17–20. Requiring two alternate reads gave 12 and
four respectively. Only four KW16 heterozygotes among all 1,507 sites survive standard kinship filters.

We queried GenomeArk GCA_036417845.1 indexed `bams/<BioSample>.bam` files for KW04 (SAMN20169429),
KW05 (SAMN20169430) and KW16 (SAMN20169439). Targets were all 69 sites with KW16 alternate support
at any depth plus 35 randomly chosen others (NumPy seed 31257). For KW03 (SAMN20169428) and KW17
(SAMN20169440) we checked the first 15 and five of the respective shuffled lists. Counting primary,
nonduplicate, QC-passing alignments with MQ and focal BQ ≥20 once per fragment (higher BQ for overlapping
mates), alternate fragments in KW04, KW05 and KW16 had median 8, 7 and 7 additional mismatches at BQ ≥20
versus zero in reference fragments. Of 480 alternate fragments, 130 had an unmapped mate, compared with
zero of 2,397 reference fragments in those three birds. The two controls had no alternate fragments at
the 20 targeted sites under these filters.

At CM071220.1:22,817,451–22,817,484, outside the selected SNPs, proper fragments with MQ ≥50 and
BQ ≥25 throughout the 34 bases show two ordinary haplotypes in KW16 (5 and 4 fragments) and KW04 (2 and 2).
A third haplotype differing from the common one at four other positions recurs in KW04, KW05 and KW16
(1, 3 and 1 fragments). A divergent DNA source or a misaligned duplication could explain this pattern.
Target selection precludes estimating a genome-wide mixture fraction. The BAMs lack flow-cell IDs.
No source species or batch is established.

Tim confirmed both failures (DEC11) and elevated KW16 to a concern (DEC12). The shared evidence warrants
checking sensitivity to allele-balance filters and to omitting KW16. Its much smaller residual signal
and ordinary kinship support a QC pass. KW16 retains its Taranaki assignment outside the default cohort
and report PCA.

### SAMEA2554516 (DEC7)

Passes with a DNA quality note. Private C>A heterozygotes 105, of which 101 are allele-imbalanced (passing HiSeq X
birds 17-74 private, 8-25 imbalanced); C>A skew fraction 0.53 (0.30-0.47). The 420 bp library of the same animal shows
the same (59 private, 58 imbalanced), so the excess is library-specific, as expected of damage in sonicated older
libraries; no cause is claimed. Ordinary otherwise: filtered heterozygosity 0.105 (Northland KW01 0.103, KW03 0.114),
heterozygote ratio 0.97, transversion heterozygosity shift -0.018 (cohort -0.013 to -0.024), ab_shift 0.035, low tail
0.043. About 100 raw calls cannot move ordinary analyses; the note warns private-allele users.

### Other observations, no note

- SAMN20169443 (KW20): lowest passing mapping rate (94.33%, proper pairs 92.27%) with ordinary genotype diagnostics:
  the unmapped reads do not reach the genotypes.
- SAMN20169426 (KW01) and SAMN20169431 (KW06): high low-tail shares (0.12) rest on 202 and 325 heterozygotes at DP>=15,
  the deep tail of 8.4-8.6x samples; their other diagnostics are ordinary.
- Damage screen: apart from the C>A excess above and the failed KW04 and KW05 (excess in every class), no sample shows
  a transition-specific excess of private or allele-imbalanced heterozygotes; transversion-only heterozygosity moves
  uniformly (tv_delta_het_rate -0.024 to -0.013 among passing birds).

## Location

All 17 P1 birds keep their record coordinates, which match P1 Table S1 to two decimals, and their record places,
reordered largest to smallest where needed (original quoted in `location_evidence`). For SAMN20169432 and SAMN20169433
the words "Individual 1/2" in `geo loc name` were dropped from the place. SAMN20169431's coordinates are marked
approximate in P1 Table S1 and say so in `location_notes`. The P1 birds' type is `wild (possible)`; if any were a
captive bird, its listed locality would still be the only stated origin. The Le Duc animal: see sample type.

## Populations (DEC9)

Four populations, P1's A. mantelli lineages (FST 0.11-0.16 between them, separate demographic histories, separated in
P1's PCA and in ours on PC1-PC3). The Le Duc animal joins Northland by its stated origin and its genotypes (with KW01
and KW03 on PC3). Internal structure noted for Northland (KW01) and Eastern (KW11). A single A. mantelli population was
considered and rejected: the lineages are substantially differentiated with independent demographic histories, even
though P1 found admixture among them.

## Default cohort

15 candidates, all selected. The default includes SAMEA2554516 and 14 birds from P1. SAMEA2554517
is a duplicate. KW04 and KW05 fail DNA quality. KW16 passes with concern and is omitted (DEC12).
Coverage is Northland 3, Coromandel 3, Eastern 5 and Taranaki 4. The three Coromandel birds have elevated
mutual kinship without evidence of a first-degree pair. P1 does not identify the captive birds.

## Independent review (Fable)

An independent reviewer read the evidence and rules before seeing any answer (read-only, 2026-12-22).

| Question | Reviewer | This review | Difference |
|---|---|---|---|
| SAMEA2554516/SAMEA2554517 identity | same genome, records match, keep SAMEA2554516, high confidence | same | none |
| P1 birds' type | `wild (possible)` for all 17, moderate; `wild` (paper) the adjacent call | `wild (possible)` for 16; SAMN20169441 `wild` (paper) | Reviewer would not split the carcass off. Kept split: the carcass falls in P1's deceased-bird category and SPEC 6.1.1 treats birds found dead in the field as wild. Candidacy unchanged |
| Kiwi 73 type | `wild` (paper) on the archived text, but `wild (possible)` if the date conflict with Operation Nest Egg could be sourced | `wild (possible)` after sourcing the conflict (D6, D7, D8) | none once sourced |
| KW16 | pass with a DNA quality note, moderate; concern the adjacent call | same | none |
| SAMEA2554516 DNA | pass with a note, fairly high | same | none |
| Coromandel | no first-degree pair, high; label `unrelated or distant` for all three, with `uncertain`/`record` defensible for the two KW06 pairs | `uncertain`/`record` for the two KW06 pairs, `unrelated or distant` for KW09-KW10 | label only, no effect on the cohort |

## Independent review, POLICY 56 reassessment (Fable, 2026-12-23)

A read-only Fable reviewer received the standard (POLICY 23, 47 and 56; SPEC 6.4, 6.6 and 7.1; REASSESS_POLICY_56.md)
and then the evidence packet for SAMN20169429 and SAMN20169430, without this review's answer or calls.md, and
recomputed from the kinship tables.

| Accession | Reviewer | This review | Difference |
|---|---|---|---|
| SAMN20169429 (KW04) | fail by judgement; cause unstated; pass with concern the strongest alternative, rejected because the distortion is already demonstrated genome-wide; a GenomeArk check would not change the call | fail by judgement (DEC11) | none |
| SAMN20169430 (KW05) | fail by judgement; cause unstated (`mixed DNA` not supported); pass with concern rejected; no GenomeArk check needed | fail by judgement (DEC11) | none |

The reviewer corrected two packet statements about breadth: "above every other sample" held only with both focal
birds left out of the comparison, and the skew denominators were 33 autosomes, not 36 and 34. Both are corrected
above. It also pointed out the KW04-KW05 shared-site hint, now recorded as suggestive only. Its suggested published
phrase added "cause unknown"; the table keeps the shorter phrase because the cause is stated in `qc_evidence`.

## Original agent sign-off

- Date: 2026-12-22. Reviewer: v2-b67. Baseline commit: d429668.
- Sources checked: P1 (main text and ESM, Table S1), P2 (full text and Additional file 1), P3 Dataset S1, ENA run
  reports and BioProject records (D1-D4), NCBI assembly report (D5), Operation Nest Egg history (D6-D8, fetched this
  review by a helper and checked against the cached files). All papers obtained; none missing.
- Remaining gaps: P1 does not identify which birds were captive; P2's 1986 Operation Nest Egg date conflicts with the
  programme's start; KW02 (SAMN20169427) is in P1 and the project but not on the sample sheet (not investigated
  further, outside the sheet).
- Independent check: Fable reviewer on identity, sample type, DNA quality of KW16 and SAMEA2554516, and Coromandel
  kinship (table above). No outstanding review need.
- Counts: 19 sequenced, 16 QC pass, 16 passing wild (15 `wild (possible)`, 1 `wild`), 16 candidates, 16 selected.
- Open decisions: none.
- Validation: `python3 src/validate.py apteryx-mantelli` reports 0 errors and 0 warnings.
- Report: `report.html` and `papers.md` rebuilt after the final derive and PCA and inspected (as extracted text; no browser):
  headline 16 usable of 19 sequenced (3 QC failures), four lineage populations, collections by lineage with sources
  linked to papers.md, 10 settled agent decisions and no open questions, KW16 and SAMEA2554516 shown as pass with
  notes, and the map, PCA, heterozygosity and relatedness figures with their captions.
- Reassessed: POLICY 56 (judgement), 2026-12-23, v2-p56-8: SAMN20169429 (KW04) and SAMN20169430 (KW05), former reviewer-rule failures, now fail by judgement (DEC11; widespread excess of allele-imbalanced heterozygous calls, cause unknown; lineage, sex, depth and region checked); comparison group renamed "HiSeq X, passing QC"; independent Fable review agreed for both; counts unchanged (19 sequenced, 16 QC pass, 16 passing wild, 16 candidates, 16 selected; open decisions none; validation 0 errors, 0 warnings).


## Human review and sign-off

Tim confirmed KW04 and KW05 as failures and KW16 as pass with concern (DEC11–12). Current counts
are 19 sequenced samples, 16 passing QC and 15 selected. The earlier counts document the original review.
Tim retained kiwi 73 as wild (possible) with the uncertainty documented (DEC13). Tim approved the review on 2026-12-23.

The regional Z comparison uses one library per individual (SAMEA2554516 for kiwi 73). Using the two
whole-Z groups above, at 1,726 of 5,263 sites between 25 and 70 Mb on CM071251.1 all nine higher-
heterozygosity birds are heterozygous and all nine others homozygous reference. Of these, 265 have
GQ ≥20 in every bird. The corresponding counts for that genotype pattern are 12 of 1,398 before
25 Mb and 0 of 1,427 beyond 70 Mb. The same chromosome defined the groups. Only kiwi 73 has a
recorded sex. These intervals describe the plotted signal and do not establish recombination boundaries.

The KW16 filter comparison uses the background in `investigations/shared_alleles.py`. Applying the
skew criterion to KW05 alone with that background gives 8,606 sites. KW16 has 285 called heterozygotes
there, of which 184 have GQ ≥20 and 66 pass the 20–80% rounded allele-balance filter alone.
Publication notes and three figures cover the allele imbalance, BAM evidence and Z chromosome.
