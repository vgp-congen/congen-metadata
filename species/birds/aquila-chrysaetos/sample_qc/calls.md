# aquila-chrysaetos: calls

Fresh review under SPEC 0.2 by v2-a2, 2026-12-20, baseline commit `7a0d082`. Source keys are in `sources.tsv`;
reading notes with quotes and the Table S1 mapping are in `papers_notes.md`. Decision IDs refer to `decisions.tsv`.

The sheet holds 18 birds: 17 resequenced European golden eagles from one study (PRJDB13385; 5 Scottish, 9 Swiss,
1 Italian, 1 Norwegian, 1 Latvian; one NovaSeq run each, 11-20x) and the reference-genome bird bAquChr1
(SAMEA994725, PRJEB22206), represented by one 10x Chromium run. Kinship and DNA-quality statistics use the primary
panel of 26 autosomes (`kinship/panel.json`).

## Sources

### Source of PRJDB13385 (DEC1)

Sato, Humble & Ogden (2023, P1 and accepted manuscript P2) state that the data "are available with given BioSample Accession of SAMD00454443-SAMD00454467 ... or
BioProject Accession of PRJDB13385" [P2:Data accessibility]. That is a direct data statement for the project, so the
link is `data_availability`. Table S1 [P3] lists 15 of the 17 sheet birds by isolate and accession, and its mean
depths track the run yields for every row (ratio of published depth to run gigabases 0.61-0.71; `papers_notes.md`).
P5 (2026) reuses one of these birds and attributes the data to Sato et al. 2023.

GR44 (SAMD00454455, Swiss) and L11 (SAMD00454457, Latvian) are inside the accession range and the same DRA
submission, but are absent from Table S1 and from the paper's counts (8 Swiss, no Latvian). The Supplementary
Methods say Latvian DNA was among the 35 samples sent for sequencing and that 24 passed the sequencing provider's
QC, while the main text says data were "successfully obtained" for 17. The paper does not say why these two were
left out. I attribute them to P1 on the data statement and the shared submission, and take their origin and
location from their records only. The omission alone says nothing about their quality (POLICY 10); I assessed both
on the data (below).

Other discrepancies, none of which changes a call: the manuscript says HiSeq X, the runs say NovaSeq 6000; N-62's
provider is University of Copenhagen in Table S1 but Natural History Museum, Vienna in its BioSample;
SAMD00454443's record title says 060519-01 while its isolate, sample name and Table S1 say 060516-01.

Update 2026-12-23 (f-49): the version of record P1 is now obtained. Its data statement, sample counts, platform
statement (HiSeq X), origin and relatedness statements and providers match the accepted manuscript, and its
supplement is byte-identical to P3 (`papers_notes.md`). DEC1, DEC9 and DEC10 are confirmed; no call changes.

### Source of PRJEB22206 (reference bird)

The genome note P4 lists ERR3316068 among the "10X Genomics Illumina" raw data of bAquChr1 (Table 1) and says raw
data accessions are in Table 1, so the link is `data_availability` on the run accession itself; no project
hierarchy is relied on (P4 cites PRJEB27699 and PRJEB33202, not PRJEB22206).

## Sample type and provenance (DEC9, DEC10)

All 17 DDBJ records say `birth_location` "Wild", name the bird's nationality in the title and description, and
name the provider. The 15 Table S1 birds are analysed by P1 as samples of natural populations, and P1 says the
Swiss birds "were all wild, collected from across their national range". The Scottish birds came from the South
Scotland Golden Eagle project, which carries out conservation translocations; a translocated bird is still
wild-born, and no source mentions captive breeding. I-130 and N-62 are foot-pad samples from the Natural History
Museum, Vienna, which indicates museum specimens of wild birds. The reference bird was found dead of natural causes
about 15 km from Fort Augustus in the Scottish Highlands (P4). No plausible captive or bred origin exists for any
bird, so all 18 are `wild` without `(possible)`; basis `record` for the DDBJ birds and `paper` for the reference.

Location is country level for the DDBJ birds (record titles, corroborated by Table S1); no record or paper gives a
locality, coordinate or date. The Swiss isolate prefixes (BE, FR, GR, SG, SZ, TI) match Swiss canton codes, but no
source says they encode the canton, so no canton is given. The reference bird's place comes from P4 without
coordinates. Nothing is geocoded, so the map figure is not used.

## Data type of the reference bird (DEC2)

The sheet run ERR3316068 belongs to experiment ERX3341578, whose `LIBRARY_CONSTRUCTION_PROTOCOL` is "Chromium
genome" [D3]; P4 lists ERR3316065-68 as "10X Genomics Illumina" read clouds. It is the only sheet run for this bird,
so there is no mixture of preparations. `data_type = WGS: 10x`, basis `record`. Consequence: the REV1 flag ("high
missingness ... also flagged on het"), the REV2 fail ("Aberrant correlation between missingness and coverage") and
REV2's two accepted tool proposals (qc:f_miss>0.2, qc:het_f<-0.1) concern missingness or heterozygosity, which SPEC
6.4 disregards for criterion 3 on 10x data. With F_MISS 0.21 and depth 15.4x the rule result is a pass. Without the
10x call the sample would have failed by criterion 3, so this is consequential; the evidence is direct and the
independent reviewer agreed (high confidence).

## DNA quality

Every cohort member was screened (substitution classes, transversion sensitivity, allele balance, homozygote
other-read rates, per-chromosome measures). Comparison groups are the Scottish birds (5) and the continental birds
(Swiss, Italian, Norwegian, Latvian); depth is similar across the DDBJ birds (11-20x). No C>T excess suggesting
deamination appears in any bird, including the museum foot-pad samples I-130 and N-62 (private C>T share 63-65% of
private transitions, as in the modern liver samples).

### Reference individual SAMEA994725: fail by judgement (DEC3)

Question: are the current genotypes of bAquChr1 usable for ordinary population genomics?

Observations (primary panel):
- On jointly filtered sites it has about 30% more heterozygotes than each Scottish bird (ratio 1.30; 1.40 at
  transversions), including 7,955 against 6,155 with its close relative C17. Every other bird is 0.92-1.04 against
  its own group, apart from GR44 (0.72, below).
- Filtered F is -0.03 and transversion-only F -0.10, against 0.21-0.28 for the five Scottish birds.
  `tv_delta_het_rate` is +0.008, where all 17 other birds are negative.
- F rises steadily with stricter depth filters (-0.31 at gq20, -0.12 dp6, -0.03 filtered, +0.02 strict, +0.08
  dp10), and its heterozygosity falls from 0.265 to 0.212 between dp6 and dp10 while other birds change by at most
  0.006. The excess sits in low-depth calls, the opposite of heterozygote dropout.
- Private heterozygotes at DP >= 10: 1,258, of which 93% are allele-imbalanced (others 38-59%); 847 private
  transversions against 411 transitions (every other bird has more transitions); skewed-heterozygote Ti/Tv 1.36
  against 1.98-2.43. The excess is transversion-rich (T>A 328 private), not deamination-like.
- Allele-balance shift 0.100 (partners 0.094-0.135) against 0.007-0.017 for most birds and 0.037 for L11; highest
  `vis_homref` (0.0037) and `err_hom` (2.1e-4). `c_hom` is ordinary, so the homozygote reads show
  frequency-independent errors rather than a same-species mixture.
- Missingness 0.21 (raw call rate 0.78) on every autosome and on Z and W at 15.4x mean depth; only 44,336 filtered
  calls against 59,909-82,112 for the others.

Region check: the excess heterozygosity and missingness appear on all 26 autosomes (`chromosome_stats.tsv`), so no
single region drives it. Omitting chromosome 1 leaves the sample statistics unchanged (`--check-region`).

Biological alternatives: (1) admixed or immigrant ancestry would raise heterozygosity, but its IBS0 with Scottish
birds (median 0.034) and Swiss birds (0.067) has the same ratio (1.95) as the other Scottish birds (1.7-2.05), and it
has a first-degree-level relative among them; an admixed bird would not carry 93% allele-imbalanced, Tv-rich private
calls. (2) Being the assembly individual changes which allele is labelled REF but not the number of
heterozygotes. (3) Sex: it is female; its Z heterozygote rate (0.098) is ordinary among female-pattern birds.

Technical explanation: the 10x linked-read library is the most likely mechanism (fastp pass rate 0.907, proper
pairs 88%, missingness), but nothing here tests it and there is no other 10x sample for comparison. POLICY 11 tells
us to disregard reviewer comments about missingness and F on 10x data and to screen in full; the failure therefore
rests on the genotype-level demonstration (excess allele-imbalanced, transversion-rich heterozygotes on joint sites
and every autosome), not on F or missingness.

Call: fail by judgement (`qc_basis = judgement`), published as "excess allele-imbalanced heterozygous calls
(transversion-rich, all autosomes)". The distortion is demonstrated, widespread and material (heterozygosity,
F, ROH and kinship for this bird would all be biased), so pass with concern fits less well: no further diagnosis is
needed to decide that these calls are unsuitable. Reprocessing the 10x reads (barcode-aware alignment) or genotyping
from the bird's other data might give usable calls but would need a fresh assessment. The cause stays open; no
mixed-DNA diagnosis is made. Confidence: moderate to high. Independent reviewer: fail by judgement, moderate to high
confidence, with the same caution about resting the call on genotypes rather than on F or missingness.

### L11 SAMD00454457 — pass with notes (DEC13 supersedes DEC7)

**Human review, 2026-12-23.** Tim retains this Latvian feather sample. Sato et al. did not include L11 in their
reported analysis. Its mean depth is 15.0×, F_MISS 0.041, filtered F 0.049 and filtered heterozygosity 0.215.
On jointly filtered sites its heterozygote count is 1.03 times that of continental partners (N-62 1.04).
The independent reviewer originally favoured pass with concern at low to moderate confidence and proposed a
read-level check. We retain the warning for analyses sensitive to rare or individual-specific variants.

**Genotype evidence.** Of 3,126 private heterozygotes at DP ≥10 on the site-filtered autosomal panel, 59% have
imbalanced allele depths, compared with 41% in N-62 and 38–43% in depth-matched BE13, C19 and GR43.
Among 543 private C>A/G>T calls, 392 have rounded alternate fraction below 35% and 30 have at least 65%.
Of those 422, GQ ≥20 alone retains 418, a 20–80% allele-balance filter alone retains 219 and standard filters
retain 218 (N-62 retains 83 of 116). The excess persists. At other substitution classes L11 also has 1,059
low-alternate calls compared with 319 in N-62. After standard filtering and excluding all C>A/G>T sites,
the two northern birds remain together on continental PC1 (14,356 markers versus 48,879 originally, DEC12).

**Alternative explanations.** The allele-balance shift is 0.037 across partners (0.029–0.044), with no distinct
donor. The hom_mixed rate is 0.0020, c_hom 0.0021 and vis_homref 0.0026 (I-130 0.0024). These diagnostics cannot
estimate or bound a mixture fraction. A substantial mixture has little support. Low-level mixing remains possible.
Z heterozygosity is 0.139 versus 0.089–0.121 in the other ZW-like birds. Mapping is 97.8% and proper pairs 97.0%.

**BAM evidence.** GenomeArk GCA_900496995.4, DRR361060 (L11) and DRR361061 (N-62), indexed byte ranges.
Per bird we randomly sampled 64 low-alternate private C>A/G>T sites, 32 balanced sites of that class and 36
low-alternate sites of other classes among accessible intervals (seed 59243, singleton ALT, DP ≥10). We grouped
concordant observations by fragment, using primary proper pairs, no duplicates, MAPQ ≥30, BQ ≥20. The orientation
predicted for oxidative damage is read 1 forward/read 2 reverse for G>T and the reverse for C>A
([Costello et al.](https://doi.org/10.1093/nar/gks1443)). Among low-alternate C>A/G>T calls, the predicted
orientation occurs in 65/92 alternate versus 173/375 reference fragments in L11, and 116/137 versus 240/466 in
N-62. Balanced alternate fragments give 70/138 and 83/155. Both libraries show an oxidation-like component.
Its timing and source are unknown. N-62 has far fewer candidate sites (89 versus 392) and remains an ordinary pass.

Of 100 low-alternate sites per bird, 50 in L11 and five in N-62 had VCF AD_ALT=2 with both retained observations
from one overlapping mate pair. This includes 18/36 other substitutions in L11. After standard filters, the
corresponding counts are 7/50 and 0/78 across all low-alternate classes. Two reads can come from a single fragment.
We cannot infer how the caller weighted the mates or extrapolate these rates to the genome.

Run `python3 species/aquila-chrysaetos/investigations/eagle_checks.py` from the evidence root using the archived
QC VCF. Add `--bam` for the targeted orientation and overlap checks. The GR44 comparison uses 5 Mb windows,
DP ≥5 and ≤3 times the individual median, GQ ≥20. Heatmap windows require ≥100 calls in the focal bird and
medians of ≥100 calls and ≥20 heterozygotes among the other Swiss birds. Values are relative to their median
heterozygous fraction.

### GR44 SAMD00454455: pass (DEC8)

Filtered F 0.333 is the highest in the cohort (Scottish birds 0.21-0.28, other Swiss 0.04-0.11) and stable across
settings (dp10 0.322, strict 0.342, transversions 0.343), so not heterozygote dropout at 11x (depth-matched BE9 and
BE10 have F 0.04 and 0.07). Allele-level measures are ordinary (allele-balance shift 0.009, `hom_mixed` 0.00035,
423 private heterozygotes 46% imbalanced, Ti/Tv 2.29), and heterozygosity varies strongly between chromosomes, as
expected with long runs of homozygosity. Its very negative KING row follows from the low heterozygote count. It is a
Swiss bird by record and sits with the Swiss birds genetically. Call: ordinary pass; high homozygosity is
biological. P1's omission of GR44 is unexplained and is noted in `attention`. Independent reviewer agreed (high).

## Chromosome panel and sex

`panel.json` uses the NCBI sequence report (D5) and P4: autosomes 1-26 (LR606181.1-LR606206.1) as primary; Z
(LR606180.1), W (HG999777.1) and the nine W_unloc scaffolds as sex-linked; the mitochondrion as organellar; 98
unplaced scaffolds unassigned. Birds are ZW; only the reference's sex is recorded (female). Z relative depth and W
call rates split the cohort into 10 female-pattern birds (Z depth about 0.6, W called: 060516-01, BE9, BE10, BE13,
GE083-19, GR43, GR44, L11, SZ1, reference) and 8 male-pattern birds (Z depth about 1.0, W mostly missing). This is
informational only; recorded sex is left as "not collected". Z-linked pair counts (`sex_pairs.tsv`) are too sparse
to resolve the pedigree of the close pair below.

**Reassessed:** 2026-12-21 (POLICY 44): roles unchanged. The Z and W labels were checked against the cohort and the
one recorded female; the basis is now in `panel.json`, and `kinship/sex.tsv` holds only the reference bird's stated
sex; see Reassessment.

## Kinship

### Calibration (DEC4)

Filtered KING-robust is strongly negative between populations (Scottish-continental -0.2 to -0.6) because the
Scottish birds are far less heterozygous; within groups it ranges -0.114 to -0.014 among Scottish pairs (IBS0
0.030-0.044, 13 pairs) and -0.095 to -0.020 among Swiss pairs without GR44 (IBS0 0.038-0.047, 28 pairs). P1's
NgsRelate values are uniformly high in Scotland (0.31-0.40) and uniform in Switzerland (0.09-0.14), and the authors
read the Scottish values as population inbreeding, with no pair above the population average. Whole-row shifts:
GR44 (homozygosity: KING -0.31 to -0.62, IBS0 0.056-0.098) and the reference bird (excess heterozygous calls).
060516-01 has the highest Scottish row. Every bird has 17 scorable partners, so no `insufficient kinship
information` flag is needed. Singletons (Italy, Norway, Latvia) can only be compared across populations; a close
relative of them in this cohort is not expected geographically and none appears. Whole-panel results agree
(C17-reference KING 0.21).

### C17 (SAMD00454450) and the reference bird: close relative (DEC5)

KING 0.219 and IBS0 0.0068 (227 opposite homozygotes of 33,350 joint sites), stable under every setting (raw 0.17,
dp6 0.224, dp10 0.233, transversions 0.199, strict 0.239; IBS0 0.006-0.007), against a Scottish background with
KING at most 0.018 and IBS0 at least 0.024. Heterozygote concordance 0.66 against 0.33-0.44. Omitting chromosome 1
(the largest) gives KING 0.213 and 224 opposite homozygotes, so no one region drives it. Not the same genome
(discordance 0.61, 227 opposite). The reference bird's excess heterozygotes are private and allele-imbalanced,
which lowers KING rather than creating it; the allele-balance shift with C17 (0.135) is only slightly above its
shift with every other partner (0.094-0.110), so it reflects the reference bird's general error pattern plus
genuine kinship, not a C17-specific mixture. Opposite homozygotes do not shrink at dp10 (0.0063), so the pair looks
more like full siblings than parent and offspring, but the reference bird's genotype errors leave this unresolved
and no pedigree is asserted. Relationship `close relative`, confidence high, `separate`; outcome `not needed`
because the reference bird already fails QC. Independent reviewer agreed (high).

### 060516-01 (SAMD00454443) and the reference bird: uncertain (DEC6)

IBS0 0.0237 is the lowest Scottish value after the close pair (next 0.0296, 060516-01 with C17), KING 0.018 (0.002
to 0.034 across settings) sits about 0.08 above the Scottish median, and k0 is 0.61 against 0.80-1.19. Against this,
060516-01's whole row is the highest among the Scots and the background is inbred. The elevated values with both C17
and the reference bird fit 060516-01 being a more distant relative of that family. Relationship `uncertain`,
leaning more distant relative, confidence low, `prefer separate`; no effect on the subset because the reference
bird fails QC. Independent reviewer: the same reading.

**Reassessed:** 2026-12-21 (POLICY 41): the reading stands; the cohort effect is now `record` (DEC11); see
Reassessment.

### Other leads

The remaining 18 leads are each bird's highest KING or lowest IBS0 partner and all sit inside their group's
background with no gap from the next partner (`pairs.tsv`): `unrelated or distant`, no restriction. L11-N-62 is
their shared northern ancestry; GR44's leads (GR43, TI4) reflect its shifted row.

## Default subset

17 birds pass QC, all wild; all 17 are candidates and all 17 are selected (`unrelated.tsv`): 5 Scottish, 9 Swiss,
1 Italian, 1 Norwegian, 1 Latvian. The only separate link (C17-reference) and the uncertain link (060516-01 to the
reference) both involve the failed reference bird, so no passing bird is excluded for relatedness. Limitations: the
Scottish birds are a small, inbred population with high background relatedness (P1), so population-level
statistics for Scotland rest on five birds that are not close kin but share much ancestry; Italy, Norway and Latvia
are single birds; GR44 is unusually homozygous; L11's raw calls carry an excess of allele-imbalanced private
heterozygotes (note). No `selection.tsv` changes were needed.

## Populations and figures

The selected birds comprise Scotland (5), Central/South Europe (9 Swiss and I-130) and Northern Europe
(N-62 and L11, extrapolated for L11 under DEC12). In the report PCA (55,394 sites, 17 fitted birds), PC1
separates Scotland from continental Europe (15.6%), PC2 distinguishes the two northern birds together (8.0%),
PC3 reflects GR44 (6.9%) and PC4 separates the northern birds (6.2%). No map is shown because no bird has
coordinates. See the reassessment for assignment uncertainty.

## Independent review

A separate reviewer (Fable) was given the evidence paths and the SPEC/POLICY rules, without my answers, for five
questions. Its readings: reference data type `WGS: 10x` (high; agrees); reference DNA quality fail by judgement
(moderate to high; agrees, suggested resting the call on genotype evidence, which I adopted); L11 pass with concern
(low to moderate; disagrees with my pass, see DEC7); C17-reference close relative, separate (high; agrees);
060516-01-reference uncertain leaning more distant, prefer separate (low; agrees); GR44 ordinary biology, pass
(high; agrees).


## Reassessment (POLICY 38-55, 2026-12-21, v2-r8)

Update within the current review, from baseline `d429668`. Tim's calls stand: L11 is a pass with notes (POLICY 39,
done) and DEC7 stays a pass, not a pass with concern; its DNA quality outcome was not revisited.

**Kinship rerun.** `kinship.py` was rerun with the current code and a new `kinship/sex.tsv`. Every earlier sample and
pair statistic is unchanged (all 153 pairs, all existing `samples_stats.tsv` columns); the new columns add the ruling
46/47 diagnostics. No panel sequence lacks QC SNPs, so `filters.md` carries no panel warning. The new diagnostics agree
with DEC3: the reference bird has `private_ab_out` 0.51 against 0.03-0.06 for every other bird,
`het_ratio` 1.17 against the species, and `filtered_hom_alt_rate` 0.0005 (the genome individual).

**POLICY 41.** Re-derived: C17-reference stays `close relative`, `separate` (DEC5). KING 0.22 and IBS0 0.0068 against
a Scottish background of KING at most 0.018 and IBS0 at least 0.024, with k0 0.17, so first degree is the reading the
evidence favours in this population. The outcome is still `not needed`: the reference bird fails QC and, as the
genome individual, is never a candidate (POLICY 38). 060516-01-reference stays `uncertain`, leaning more distant,
and now `record` (DEC11). No extended family among passing birds: 060516-01 with C17 is KING -0.015, inside the
Scottish background, and the other Scottish pairs are -0.114 to -0.014. P1 reads the uniformly high Scottish
relatedness as population inbreeding. No cohort change.

**POLICY 42.** Under one standard for direct and extrapolated assignments:
- Scotland: P1 assigns the five Scottish DDBJ birds directly; the reference bird is extrapolated from its origin
  and kinship. This is unchanged.
- Central/South Europe: P1 assigns 9 of our 10 birds directly (its n = 11 includes two Spanish birds we lack); GR44
  is extrapolated from its record and genetics. This is unchanged.
- Northern Europe: P1 assigns N-62 alone, on PCA, admixture and trees. Kept as a published group even though one
  bird cannot recover it.
- L11: the earlier text said it "forms its own pipeline PCA axis", which understates the evidence.
  - In the report PCA, L11 and N-62 together define PC2 (8.0%; -0.78 and -0.49, all 15 others 0.00 to +0.27), and
    only PC4 separates them.
  - In a continental-only sensitivity PCA (`python3 src/pca.py aquila-chrysaetos --exclude
    SAMD00454443,SAMD00454446,SAMD00454450,SAMD00454451,SAMD00454453 --out <scratch>`; 48,879 sites), the two
    share PC1 (12.8%; -0.72 and -0.53 against +0.05 to +0.31 for the ten Central/South birds), and PC3 (9.2%)
    separates them.
  - L11's nearest bird by filtered KING is N-62 (-0.113; transversions -0.110, so not its C>A excess), against -0.154
    to -0.192 with Central/South birds (within that group the median is -0.068).
  - Against: there are only two birds, from distant localities. N-62 is about as close to BE9 (-0.119) as to L11.
    P1 cites a Baltic gene-flow hub (Introduction), so L11 may be intermediate. P1 never analysed L11.
  - Call: L11 joins Northern Europe as an extrapolation, with low to moderate confidence (DEC12). Leaving it
    unassigned is the fallback; a broader continental group would merge a split P1 supports with three analyses.
  - The independent reviewer (Fable), given the rule and evidence without my answer, reached the same call
    (moderate confidence, about 60%) and the same fallback. It asked that the `populations.tsv` wording separate
    direct assignments from extrapolations and name which PCA each axis refers to; both are done. Membership does
    not affect QC or the cohort.

**POLICY 43.** No change: the highest filtered F is GR44's 0.333; no bird reaches 0.90.

**POLICY 44.** No source states sex for the 17 DDBJ birds. Their BioSamples read "not collected", Table S1's M/H
column is the mtDNA lineage, and P1 gives no sex. `kinship/sex.tsv` therefore holds only the reference bird (female;
BioSample and P4 Table 1). The assembly's Z and W behave as labelled:
- Z relative depth is 0.55-0.64 in ten birds and 1.00-1.10 in eight.
- The same ten call HG999777.1 at 436-519 of 557 QC SNPs, against 105-158 in the other eight.
- The recorded female is among the ten.
- Z heterozygosity overlaps between the two groups (0.09-0.14 against 0.10-0.28), as expected if W reads map to Z.
- Four small unplaced scaffolds with Z-like depth ratios stay unassigned.

The inferred ten ZW and eight ZZ birds are informational and are not entered as recorded sex. The basis is in
`panel.json`.

**POLICY 45 and 55.** No change. There are no pools (0% of the joint VCF). Private sites are 369-4,313 per bird:
L11 has 4,313 of 25,025 (17%), N-62 2,747 and the reference bird 2,249. These are its own lineage plus its noted raw
allele-imbalanced calls. No sample or group dominates, so no sensitivity run. The GATK hard filters alone remove 1.6%
of sites.

**POLICY 48.** No change: no hybrid flag, no introgression note, and no source suggests interspecific crossing.

**POLICY 49.** No change. There is no market or herd origin. The Scottish birds come from a translocation
project but are wild-born, and the museum foot pads are of wild birds.

**POLICY 52.** No change: no record or paper gives coordinates or an "unknown" locality.

Counts: sequenced 18, QC pass 17, passing wild 17, candidates 17, selected 17 → 17. By population, Scotland 5 (+ the
failed reference), Central/South Europe 10, Northern Europe 1 → 2, unassigned 1 → 0.

## Sign-off

- Date 2026-12-20; reviewer v2-a2; baseline commit `7a0d082` (SPEC 0.2). Fresh review: no earlier judgements read.
- Sources checked: congen-metadata inputs (sheet, runs, BioSamples, BioProjects, reference BioSample, reviews.json,
  GenomeArk QC files, checksums); P2 accepted manuscript and P3 supplement of Sato, Humble & Ogden 2023 (P1); P4
  genome note; P5 (reuse); ENA run reports D1, D2, experiment XML D3; BioProject XML D4; NCBI sequence report D5
  (the only new web request of this review, cached under archive/api/ncbi/); the earlier search log in
  search/aquila-chrysaetos/.
- Remaining gaps after human review: the reasons for omitting GR44 and L11, localities below country for
  the 17 DDBJ birds and coordinates for all birds. P1 is now available and the L11 BAM check is above.
- Independent check: Fable reviewed the five consequential questions (reference data type, reference DNA quality,
  L11 DNA quality, the two reference pairs, GR44). It agreed on all but L11, where it leaned to pass with concern;
  Tim resolved the disagreement after review of the new evidence (DEC13).
- Counts: sequenced 18; individual WGS of this species 18; QC pass 17 (SAMEA994725 fails by judgement); passing
  wild 17; candidates 17; selected 17 (5 Scotland, 9 Switzerland, 1 Italy, 1 Norway, 1 Latvia).
- Open decisions: none.
- Validation: `python3 src/validate.py aquila-chrysaetos` gives 0 errors, 0 warnings.
- Report: `report.html` and `papers.md` rebuilt and inspected (headline counts, collections by paper, decisions,
  QC failure, flags, figure captions and per-sample notes match the tables).
- Reassessed: POLICY 39 (judgement), 2026-12-21, coordinator at Tim's direction: L11's two DNA quality findings take the `DNA quality note:` prefix (dna_quality pass with notes); the bird's other notes and DEC7 unchanged; no other sample carries an informational DNA quality note; counts unchanged.
- Coordinator, 2026-12-21 (after release): re-derived under POLICY 41 and 43, mechanical part only. 1 legacy `prefer separate` pair row(s) now read `record`: weaker ties no longer cost samples. Candidates 17; selected 17 → 17. The judgement parts of POLICY 39 and 41–49 are pending (`python3 src/reassess.py`).
- Reassessed: POLICY 41, 42, 43, 45, 48, 49, 52, 55 (judgement), 2026-12-21, v2-r8: kinship rerun with current code and a new `kinship/sex.tsv` (reference bird only), all earlier statistics unchanged; POLICY 41: no cohort change, C17-reference stays first-degree `separate` (outcome not needed, reference fails QC and is the genome individual), 060516-01-reference `uncertain` now `record` (DEC11), no extended family; POLICY 42: L11 moves from unassigned to Northern Europe by extrapolation (DEC12; Fable agreed, moderate), and the `populations.tsv` evidence now separates P1's direct assignments from extrapolations; POLICY 43: no change (max filtered F 0.333); POLICY 44: Z/W labels confirmed against the cohort and the recorded female, basis in `panel.json`, inferred sexes not recorded; POLICY 45, 55: no change (no pools, no dominant private sites); POLICY 48, 49, 52: no change; L11 DNA quality (Tim's call) not revisited; validation 0 errors, 0 warnings; report rebuilt; counts selected 17 → 17 (Northern Europe 1 → 2, unassigned 1 → 0; QC pass, passing wild and candidates 17 unchanged).
- Updated: new papers (P1), 2026-12-23, f-49: filed the version of record of Sato, Humble & Ogden 2023 and its supplement ZIP (identical to P3); the statements the calls rest on are unchanged, so DEC1, DEC9 and DEC10 are confirmed and the 2026-12-20 gap 'version of record not obtained' is closed; the HiSeq X vs NovaSeq 6000 discrepancy remains (the version of record repeats HiSeq X); no change to calls; counts unchanged.
- 2026-12-23 — Tim approved DEC13, the population and kinship decisions and four publication figures. All 17 selected birds remain in the cohort.
