# Judgement calls: *Amblyraja radiata* (thorny skate)

Fresh review under SPEC 0.2 by v2-a1, 2026-12-20. 50 sheet samples: 49 Illumina WGS individuals from
Lesturgie et al. 2025 (P1, PRJNA1189519) and the reference individual sAmbRad1 (SAMN09948523, six 10x runs in
PRJNA1008113, P2). Reading notes, quotes and the row-by-row matching are in `papers_notes.md`.

## Publication review, 2026-12-23 (DEC14 and DEC15)

**Autosome filtering.** On GCA_010909765.2, exclude chromosome 46 (CM021411.1) as X. The assembly-labelled X (CM021409.1, SUPER_44) is autosomal. Niwa et al. [P5:Results and SI Appendix Fig. S2] resolve the uncertainty in the earlier review below. See D5 for accessions and the 47 recorded-sex comparisons below for support. P5 reused some of the same GenomeArk skates. The kinship panel and its description record the original analysis, which conservatively excluded both sequences. No sample call or analysis panel changed.

**Supergene.** The strong Northwest PC2 split tracks the chromosome 2 interval in P1. The local PCA and sensitivity checks are in the publication notes. All 50 inferred genotypes are confined to that note. P1 Methods identify GN19146 as well as GN19147, correcting the earlier count of named Northwest examples. This common polymorphism supports neither a recent hybrid flag nor a finer population split.

Run `python3 species/amblyraja-radiata/investigations/skate_chromosomes.py` with NumPy and Matplotlib. The script reproduces report PC1 and PC2 on the same 47 animals and projects the other three for display only. For the 21 Northwest study skates it centers and scales local genotypes using their allele frequencies and imputes missing values to their means. It orients local PC1 toward GN19258 and splits at −0.10 and +0.10, within the gaps between the observed groups (−0.235 to −0.159, −0.003 to +0.006 and +0.224 to +0.261 including projections). The 179 and 221 SNP halves split at 32.5 Mb, and a separate 713 SNP analysis removes report thinning and global frequency and call filters. All three checks retained the local polymorphism and 90% call criteria.

## Original chromosome panel (DEC1, interpretation updated by DEC14)

The NCBI sequence report (D5) names 49 chromosomes; chromosome "X" is CM021409.1 (SUPER_44), chromosome 46 is
CM021411.1, MT is CM021416.1. P2 says the thorny skate X was assembled; no Y is. The reference is male.

A first kinship run with only CM021409.1 set aside was used to test the labels against recorded sex. Sexes: the
reference BioSample (male) and GenBank mitogenome `/sex` for the 46 GN isolates (D1; 25 male, 21 female; P1
Supplementary Data 1 gives the same sex for the 16 of them it lists). `chromosome_stats.tsv` reads BioSample sex only,
so its `recorded_sex` column says "unknown" for the Illumina samples; the comparison was made outside `kinship.py`.

- **CM021409.1 (labelled X):** heterozygous rate 0.09–0.14 and relative depth about 1.0 in males and females
  alike, including the male reference (0.100 against 0.106 on autosomes). No sign of a male-hemizygous X.
- **CM021411.1 (chromosome 46, 8.7 Mb, 235 QC SNPs):** in all 26 recorded males relative depth 0.42–0.60 and
  heterozygous rate 0.005–0.03; in all 21 recorded females 0.88–1.06 and 0.08–0.16. No overlap. This is the
  pattern of a male-hemizygous X.
- No other sequence with at least 100 SNPs showed a male/female ratio outside 0.89–1.09.

Call: both are kept out of the primary panel and analysed separately; the primary panel is the other 47
chromosomes. Which assembled sequence carries the true X, and whether CM021409.1 is mislabelled or largely
pseudoautosomal, is not resolved here; it does not affect any sample call. Confidence high that CM021411.1 behaves
as X-linked in this cohort. As a by-product, CM021411.1 depth gives GN21821 and GN21823 a male pattern and GN21822
a female one; these three have no recorded sex, and nothing here uses the inference.

**Reassessed:** 2026-12-21 (POLICY 44): unchanged. `kinship/sex.tsv` now gives `kinship.py` the recorded sexes, and `chromosome_stats.tsv` reproduces the comparison; the X-like role of CM021411.1 is a provisional cohort-based assignment whose basis is in `panel.json`; see Reassessment.

## Source of the reference 10x runs (PRJNA1008113, DEC9)

PRJNA1008113 has no linked paper. P2 (Rhie et al. 2021) describes generating 10X Chromium linked-read libraries
for SAMN09948523 ("Chromium (95.20x)", Supplementary Table 9; Methods), and its data statement names the VGP
umbrella PRJNA489243. The BioProject records (D4) verify PRJNA1008113 → PRJNA593039 (the sAmbRad1 project P2's
Supplementary Table 10 gives) → PRJNA489243.

Against a plain data-statement link: PRJNA1008113 was registered on 2023-08-22, two years after P2, and also holds
Hi-C runs that P2 does not list for sAmbRad1, so it is a later deposit that includes data P2 did not describe. For
the 10x runs specifically: 13 libraries `sAmbRad1_10X_1`–`_13`, 219.9 Gb in SRA (D2), against GenomeArk's
"196.36 Gbp, 94.73x" (D6, "approximate") and P2's 95.20x; NovaSeq, as P2 states. The same specimen, method,
platform and roughly the same volume. Call: P2 is the source of these runs, link `sample_match`. Confidence
moderate-high; the residual doubt is whether some 10x libraries were added after P2 (the sheet uses 6 of 13).

## Reference individual: data type and QC counting (DEC3)

SAMN09948523's six sheet runs are libraries `sAmbRad1_10X_1, _2, _4, _5, _6, _12`, each with an ENA experiment
titled "Amblyraja radiata Whole genome sequencing with 10X linked reads" (D3), and P2 describes Chromium linked
reads for this BioSample. ENA records no library construction protocol (DESIGN_DESCRIPTION "manufacturer's
protocol"), so the evidence is the titles, library names and paper. All six runs are one preparation: `WGS: 10x`,
not a mixed case.

This decides QC. Reviews: REV1 fail "10X Genomics data" (a data-type reason, never counted); REV2 fail "high
missingness"; both reviewers accepted the tool proposal `qc:f_miss>0.2`. On 10x data missingness reasons are not
counted (SPEC 6.4, POLICY 11), so criterion 3 is not met and the sample passes the rules (F_MISS 0.21, mean depth
16.47). As plain WGS it would fail (one counted fail plus counted flags). The reviewers' concern is taken up as a
DNA quality question below rather than through the missingness rule.

## DNA quality

Comparisons use the primary-panel `samples_stats.tsv` for the 50-sample cohort, with the region groups in
`comparison_groups.tsv` (from record ecotype) and the batch groups (46 FLMNH GN samples; the three VGP
sAmbRad samples). Cohort medians (q90; max): directed allele-balance shift `ab_shift` 0.0215 (0.032; 0.110),
other-allele slope at homozygous calls `c_hom` 0.0023 (0.005; 0.0228), mixed homozygotes `hom_mixed` 0.00031
(0.00041; 0.00134), reads at homozygous-reference calls `vis_homref` 0.0053 (0.0077; 0.0169), balanced-heterozygote
deficit `ab_mid_def` 0.090 (0.125; 0.250). Filtered F is region-dependent against pooled frequencies: NEA
0.12–0.19, NWA 0.05–0.11. Whole-panel values match the primary ones for every sample discussed (e.g. GN17945
`ab_shift` 0.112 whole against 0.110 primary).

**Damage screen.** No sample shows a C>T/G>A excess among private or skewed heterozygotes. The C>T share of
heterozygotes is 0.36–0.37 in every Illumina sample examined; skew fractions are flat across the six classes
within each sample (for GN17945 0.44–0.50, for GN19258 0.35–0.36). Transversion-only heterozygosity changes by
-0.004 to +0.003 across samples (`tv_delta_het_rate`), with no outlier. The panel was not built for damage and
all samples are modern tissues, so this is a screen, not a test.

### Reference individual SAMN09948523 (DEC4): pass with concern

Observation. Mean depth 16.47, but depth at called sites 6.7 (GenomeArk dataset values) and median genotype depth
5 at the QC SNPs; proper pairs 74.7% (others 87.9–94.4%); 18,154 filtered calls against 68,700–88,260 for every
other sample. F depends on the genotype filter, not on the animal: raw 0.14, GQ≥20 -0.78, DP≥8 0.18, filtered
0.22, DP≥10+GQ≥20 0.35; its NWA peers are 0.05–0.11 filtered. Its KING row is low against both regions (median
-0.094 with NWA partners, where NWA pairs are typically -0.023; -0.268 with NEA, typically -0.21) with ordinary
IBS0 against NWA (0.017), and the shift itself changes with the depth setting. `ab_mid_def` 0.25 rests on only 44
heterozygotes at DP≥15 and `ab_shift` 0.065 on a selected tail of DP≥10 heterozygotes in a median-DP-5 sample.
Other-allele reads at homozygous calls are the lowest in the cohort (35 reads in all), so there is no mixture signal,
though at this depth that test has little power.

Prediction checked. If the only problem were low depth, the instability should track the genotype filters (it
does) and there should be no foreign-read signal (there is none). Library type is a plausible contributor (the
pipeline counts 25% duplicates; linked-read barcodes may be in the reads) but with one linked-read sample there is
no protocol-matched comparison. Allele-balance skew is above every NWA peer on 38 of 47 chromosomes: broad, not
regional.

Call: **pass with concern**. A failure is not supported: nothing shows distortion beyond low information, the
fixed depth and missingness criteria pass, and failing it on these grounds would reinstate the missingness reasons
that the 10x rule sets aside. A plain pass understates the risk: ordinary GQ/DP filters give heterozygosity and
kinship for this animal that move with the filter. Next check: re-call after trimming linked-read barcodes, or
compare against peers downsampled to the same depth at called sites. It stays out of the default subset.
Confidence moderate; the strongest point against is that it may behave like any 5–7x sample, which the rules pass.

### GN17945, SAMN44979951 (DEC5): fail by judgement

Observation (East Greenland, female, mean depth 23.8, mapping 99.56%):
- Directed allele-balance shift 0.110 over 48 partners, the cohort maximum (median 0.0215). It is uniform across
  partners (0.103–0.122 with NEA, 0.090–0.112 with NWA; gap to the second highest 0.0003), so no donor in the
  cohort is identified.
- Other-allele reads at homozygous calls rise smoothly with cohort allele frequency across all 20 bins, from
  0.0005 to about 0.03 (slope 0.0228, ten times the median; 1,592 of 73,083 sites with other reads). Peers are
  flat near 0.001.
- `ab_mid_def` 0.249 (median 0.090): a shoulder of heterozygotes at low and high ALT fractions.
- Heterozygous rate above the NEA peer median on 42 of 47 chromosomes (median ratio 1.20), allele-balance skew
  above every NEA peer on 34 of 47. Filtered F 0.059 against NEA 0.12–0.19, stable across DP6, DP10 and strict
  settings; pipeline F -0.078.
- KING raised with every partner: it is the highest-KING partner of all 27 other NEA-cluster samples (median +0.013
  with NEA against -0.023 typical) and -0.11 with NWA against -0.21 typical.

Alternatives. (1) A genuine NEA × NWA admixed animal would carry real, balanced heterozygotes and no reads at
homozygous calls, and would sit lower, not higher, in KING with NEA. Observed: imbalanced heterozygotes and reads at
homozygous calls. (2) Hybrid ancestry with *A. hyperborea*, or contamination by it, predicts an excess of private
variants; private counts are ordinary (363 transition, 223 transversion). (3) DNA damage: skew is uniform across all
six substitution classes, Ti/Tv 1.61. (4) Depth, mapping and batch: ordinary for the FLMNH batch. (5) Region: the
signal is on most chromosomes. The prediction of a within-species mixture (reads at homozygous calls rising with the
other allele's frequency) is met. Several of these statistics come from the same call set and are correlated; the
homozygote read counts are the most independent line, and there is no read-level or mitochondrial confirmation.

Call: **fail by judgement**, `qc_problems` "widespread allele-balance distortion with other-allele reads at
homozygous calls; excess heterozygosity (F -0.08)". The genotypes overstate heterozygosity by about a fifth and
inflate kinship with every partner; ordinary use would be biased without further diagnosis. The pattern is
consistent with DNA from a second thorny skate, but "mixed DNA" is not written into the published reason because no
read-level test was made. P1 did not exclude this animal or report a problem with it. Confidence high that the
genotypes are unsuitable; moderate-high on the cause.

### GN19413, SAMN44979980 (DEC6): pass with concern

Observation (Gulf of Maine, female, mean depth 24.35, mapping 98.12%, third lowest): the same signature as GN17945,
weaker. `c_hom` 0.0125 (second highest), with the same smooth rise across frequency bins (bins 5–9 at 0.004–0.007
against about 0.0007 in peers); `hom_mixed` 0.00134 (cohort maximum); `vis_homref` 0.0135; `ab_shift` 0.044 (NWA
peers about 0.017). Its KING row is mildly raised: it is the highest-KING partner of 15 samples (median -0.005 with
NWA against -0.023 typical). The genotype-level effect is small: filtered F 0.070 is inside the NWA range, the
heterozygous rate is 1.03 times peers per chromosome, and skew is above every NWA peer on only 2 of 47 chromosomes.

Call: **pass with concern**. There is a corroborated, unresolved risk of foreign reads, but no demonstrated material
distortion of the genotypes. Next check: read-level minor-allele fractions at deep homozygous sites, or a second
mitochondrial haplotype at low fraction. The strongest argument against: the shared mechanism with GN17945 argues
for consistency, while the small effect argues for a plain pass. Confidence moderate.

### Others checked, no concern

- **GN19258 (SAMN44979972):** F_MISS 0.104 (twice the cohort), duplicates 28.8%, lowest filtered-call count of
  the Illumina samples (68,700), Ti/Tv 1.77 among heterozygotes with few transversions. Allele-balance shift
  (0.021), homozygote reads, KING row and private C>T are ordinary; skew is flat across classes. It sits at the high
  end of PC2 in the report PCA together with GN19262, both HB/HB at the chromosome 2 supergene in
  P1 Supplementary Data 1 (see the PCA note). Pass, no note.
- **GN21165 (SAMN44979985):** `c_hom` 0.0087 and `vis_homref` 0.0089 are elevated and its KING row is slightly
  raised (median -0.009 with NEA), but `hom_mixed`, `ab_mid_def`, per-chromosome skew and filtered F (0.130) are
  within NEA. Its 0.036 KING with GN17945 is the sum of two raised rows. Pass.
- **GN19357 (SAMN44979978):** duplicates 29.6% and F_MISS 0.082; other diagnostics ordinary. Pass.
- The Iceland samples GN21134 and GN21218 have `c_hom` 0.005–0.006, within q90. Pass.

## GN21821–GN21823 and the Western Norway animal (DEC7, DEC8)

SAMN44979991 (GN21821), SAMN44979992 (GN21822) and SAMN44979993 (GN21823) carry one identical metadata block:
ecotype "Gulf of Maine", 42.4343 N 70.4812 W, collection date "missing". None of the three names appears in P1, its
supplements or the GenBank mitogenome set.

**Which P1 animals they are.** P1 Table S1 lists 49 individuals: the 46 other sheet samples by GN name, and
sAmbRad2, sAmbRad3, sAmbRad5. GenomeArk (D6) lists Illumina data for sAmbRad2 127.25, sAmbRad3 127.80, sAmbRad4
121.52 and sAmbRad5 158.25 Gbp; the three runs are 127.61, 128.27 and 158.42 Gb. GN21823 = sAmbRad5 is secure (unique
volume; largest of the three in Table S1). GN21821 and GN21822 are sAmbRad2 and sAmbRad3, but their order rests on
differences of 0.4–0.5 Gb in approximate values, so it is tentative. P1's Table S1 depths for the three (24.1, 24.1,
30.7) are about 60% of what the runs give, against a ratio of 0.66–1.12 for the 46 GN rows; P1 may have used a
subset or downsample (its stated target is ~24x), but says nothing. This weakens the volume match only for the
pair order, not for the set: the three unnamed rows and the three unnamed runs are the only ones left on each side.

**Where they are from.** P1 sequenced GoM 16, CAN 5, SW-G 2, SE-G 3, E-GR 2, W-IC 5, E-IC 5, W-NW 1, S-NW 1,
N-NW 9. The 46 named animals have independent regions: their BioSamples, their GenBank mitogenome `/isolation_source`
(D1), and for 16 of them P1's own Supplementary Data 1 (which agrees to two decimals of latitude and longitude).
They account for N-NW 9 (GN17937 at 66.25 N is "N-NW" in Supplementary Data 1), S-NW 1, E-GR 2, SE-G 3, SW-G 2,
CAN 5, W-IC 5, E-IC 5 and GoM 14. That leaves **two Gulf of Maine animals and one Western Norway animal** for
the three sAmbRad individuals. W-NW appears only in the WGS set (Table 1: none screened; the Reporting Summary marks
W-NW "only Illumina"), so it is not one of P3's GN specimens.

P1 also reports that the genome-wide PCA and sNMF split NEA and NWA with ancestry "perfectly matching" the regions,
and that its NWA dataset of 21 "only included individuals from CAN and GoM". In our data the split is unambiguous:
within-region KING median -0.023, between -0.21, no overlap; PC1 (14.1%) separates the two with no sample between.
GN21821 and GN21822 fall in NWA (median KING -0.028 and -0.037 with NWA; -0.22 and -0.21 with NEA). GN21823 falls in
NEA (median -0.034 with the 27 NEA records, -0.228 with NWA; filtered F 0.167, an NEA value). Only with GN21823 in
NEA do our clusters reproduce P1's 21/28 split.

Alternatives. (a) The record is right and GN21823 is a Gulf of Maine animal: then P1's counts (GoM 16, W-NW 1)
cannot both hold, and a GoM animal would have to sit wholly inside the NEA cluster, which P1 says does not happen.
(b) A tissue or label swap placed Norwegian DNA under a Gulf of Maine label: the DNA would then still be from a
Norwegian animal, so the biological provenance is the same. (c) GN21821 or GN21822 is the Norwegian animal: both
are NWA-typical. Under POLICY 10 the reported count, the sampling frame and P1's reported cluster–region concordance
together identify a unique animal, with every candidate present; this is not a geography assigned from clustering
alone.

Calls:
- **GN21823 (SAMN44979993):** location "Norway: Western Norway" (P1's region name), no coordinates (P1 gives none
  for W-NW; no geocoding), `location_basis = judgement`, with the record's Gulf of Maine account in
  `location_notes` and the inference flagged in `attention`. Population: Northeast Atlantic. Sample type wild
  either way. Confidence moderate-high.
- **GN21821, GN21822 (SAMN44979991, SAMN44979992):** keep "USA: Gulf of Maine" (record; P1's residual count of two
  agrees) and leave the coordinates empty. The point was block-filled across three records and is wrong for one of
  them, so it cannot be trusted for the others; no correction stands out. Keeping it with a caveat would also be
  defensible. Confidence moderate.

## Sample type (DEC10)

All 50 are `wild`. P1 presents its 49 as samples of natural populations across the range (Methods; Reporting
Summary: tissues "previously collected", from P3). For the 46 GN samples the mitogenome `/isolate` links each to P3,
where "All tissue samples were collected during fisheries surveys". The three sAmbRad animals have no P3 record; P1's
sampling description still covers them. The reference was caught at sea (offshore point, date, collector; P2
Supplementary Table 8). Its isolate name refers to the Anderson Cabot Center at the New England Aquarium, the
collector's institution; nothing says it was held or bred in captivity. Thorny skate is not farmed. No `(possible)`.

## Kinship calibration (DEC2)

Inspected: `kinship.html` (filtered KING against IBS0), both panels' `pairs_stats.tsv`, every individual's row, and
the DP6 and DP10 settings.

- **Structure.** Two clusters. Within NEA (325 pairs among ordinary rows) filtered KING median -0.0225 (range -0.076
  to 0.005), IBS0 0.015; within NWA (136 pairs) -0.023 (-0.044 to -0.002), IBS0 0.017; between regions (442 pairs)
  -0.21 (-0.27 to -0.165), IBS0 0.029. Negative values within regions reflect pooled-frequency structure, not
  relatedness.
- **Relatives.** None. The highest filtered KING anywhere is 0.036 (GN17945–GN21165); excluding the three shifted
  rows the maximum is 0.005 (filtered), 0.004 (DP6), 0.013 (DP10), 0.003 (transversions only). PLINK's maximum is
  0.029. A first-degree pair (expected near 0.25) or a duplicate (near 0.5) would stand far above this background
  for every sample, including the reference despite its low row.
- **Shifted rows.** GN17945 up (DNA quality, DEC5); GN19413 mildly up (DEC6); GN21165 slightly up; the reference
  down and filter-dependent (DEC4); GN17923 and GN18018 slightly down (median -0.061 and -0.066, with the highest
  F among NEA, 0.19), which looks biological. GN21823's row is NEA, not GoM (see above).
- **Leads.** All 53 rank leads in `pairs.tsv` are recorded as "unrelated or distant", cohort effect none: 48 come
  from GN17945's or GN19413's raised rows or the reference's lowered row; the other 5 are ordinary within-region
  background (-0.025 to -0.008, e.g. GN19242–GN19244 -0.012, GN19258–GN19357 -0.021). Pairs involving GN17945 have outcome
  "not needed" (it fails independently).
- **Documented links and shared identifiers.** None in records or papers. GN21821–GN21823 share a metadata block, not
  an identifier; their pairwise KING (GN21821–GN21822 -0.049, each with GN21823 -0.24 and -0.23) shows three
  distinct animals, and none is the reference (-0.12, -0.09 and -0.28 with it).
- **Limits.** No pedigree is known, so calibration rests on the background distribution alone.

## Populations (DEC11)

Two populations: Northeast Atlantic (28) and Northwest Atlantic (22), as in P1 (two clusters, FST 0.17–0.19 between
and 0.002–0.004 within, K = 1 within each) and in our KING and PCA. GN21823 is placed by its genetic cluster (and
its identification as P1's Western Norway animal); the reference by its record and its closer cluster. Fine-scale
structure (GoM against Newfoundland; clines within NEA) is not resolved.

**Reassessed:** 2026-12-21 (POLICY 42): unchanged. P3's mitogenomic splits and the chromosome 2 supergene were weighed and do not support a finer grouping; both are now described in `populations.tsv`; see Reassessment.

## Report PCA

Fitted: the 47 QC-passing samples without a DNA concern; 31,898 sites. PC1 14.1%, PC2 2.4%, PC3 2.2%. PC1 separates
NEA (about -0.12) from NWA (0.15 to 0.18) with nothing between; GN21823 is with NEA. PC2 splits NWA samples; the two
with a published HB/HB supergene genotype (GN19258, GN19262; P1 Supplementary Data 1) are at its positive end and
the HB/HS animal GN19147 near zero. The follow-up above (DEC15) tested this association. PC3 spreads NEA samples.

## Default subset (DEC12)

Candidates: 47 passing wild samples (50 minus GN17945's failure, minus the reference's and GN19413's DNA quality
concerns). No kinship restriction applies, so all 47 are selected: Northeast Atlantic 27 (the population's 28 minus GN17945;
every NEA sampling region keeps at least one animal) and Northwest Atlantic 20 (Gulf of Maine 15, of which GN21821
and GN21822 have no coordinates, and Newfoundland 5). Both populations are well covered; no family
structure. Users interested in the chromosome 2 supergene should note that NWA genotypes at it differ by morph (P1).

## Independent review

A Fable reviewer read the rules first and then the evidence (inputs, kinship tables, papers, records), without the
lead's answers, for the data type and QC counting of SAMN09948523, DNA quality of SAMN09948523, SAMN44979951,
SAMN44979980, SAMN44979972 and SAMN44979985, the GN21821–GN21823 provenance, and relationships. Its readings:

- SAMN09948523: `WGS: 10x` (high); criterion 3 not met; DNA quality pass with concern (moderate). Agrees.
- SAMN44979951 (GN17945): fail by judgement (high on unusable genotypes, moderate-high on cause); suggested
  wording "widespread allele-balance distortion; excess heterozygosity (F -0.08)", keeping "mixed DNA" out. Agrees;
  the published wording adds "with other-allele reads at homozygous calls".
- SAMN44979980 (GN19413): pass with concern (moderate). Agrees.
- SAMN44979972, SAMN44979985: no concern. Agrees.
- GN21823: "Norway" with Western Norway in the notes, no coordinates, judgement (moderate-high). Agrees; the
  published place keeps P1's region, "Norway: Western Norway".
- GN21821, GN21822: keep Gulf of Maine; it leaned to leaving coordinates blank (low-moderate), keeping them
  defensible. Agrees with blank.
- Relationships: none; same shifted rows. Agrees.

It corrected two statements in the lead's brief (GN19258 has the second-highest, not the highest, duplicate rate;
GN19413's mapping rate is third, not second, lowest) and pointed out that `chromosome_stats.tsv` does not carry the
GenBank sexes; the panel description now says the sex comparison was made outside `kinship.py`. No disagreement
remains.

## Work method

Helpers: one Sonnet helper fetched the five missing ENA experiment XMLs, the GenomeArk species page and listings,
the three BioSample records and two Europe PMC searches (all cached in `archive/api/`); its facts were checked
against the files before use. It reported once running a script from another agent's temporary directory by mistake
(no request made, nothing written). The lead fetched the assembly sequence report (D5).

## Reassessment 2026-12-21

Update within the current review (POLICY 40) by v2-r7 under the rulings to POLICY 55 (code at `d429668`). The
coordinator's mechanical re-derive (POLICY 38, 41, 43, 53) had changed nothing: candidates 47, selected 47.

### Kinship rerun and recorded sex (POLICY 44, 45, 46, 47)

`kinship.py` was rerun with the current code and a new `kinship/sex.tsv`:

- the reference: BioSample sex male, also "M" in P2 Supplementary Table 8;
- the 46 GN samples: the `/sex` of their GenBank mitogenomes (D1; 25 male, 21 female). P1 Supplementary Data 1
  gives the same sex for the 16 it lists;
- GN21821-GN21823 have no recorded sex and no row. `filters.md` lists no conflict with a BioSample.

Every pair statistic and every earlier sample column is unchanged on both panels. The rerun adds the private-site,
homozygous-ALT and genotype-level columns. `draft.py` changed nothing in `samples.tsv` or `pairs.tsv`. The PCA refit is
the same: 47 fitted, 31,898 sites.

**POLICY 44: the X.** With the sexes inside `kinship.py`, `chromosome_stats.tsv` reproduces the first comparison:

| sequence | recorded males (26) | recorded females (21) |
|---|---|---|
| CM021411.1, chromosome 46 | relative depth 0.42-0.60, heterozygous rate 0.005-0.032 | 0.88-1.06, 0.083-0.164 |
| CM021409.1, labelled X | 0.89-1.07, 0.071-0.135 | 0.88-1.06, 0.101-0.133 |

The cohort's genotypes overturn the assembly's X label. CM021411.1's X-like role is therefore a provisional
cohort-based assignment under ruling 44, and its basis is now recorded in `panel.json` (`sex_system`). Whether the
label is wrong or CM021409.1 is largely pseudoautosomal stays open; neither changes a sample call, and DEC1 stands.

**Panel warning.** `kinship.py` now warns that the organellar CM021416.1 (MT) has no QC SNP. The ID is right: the QC
VCF header declares it with length 16,785, the mitogenome, but the pipeline's QC set has no records on it. Nothing in
this review uses the organellar role. The check is recorded in `panel.json`.

### POLICY 41 and 43: no change

There is still no relative. The highest filtered KING is 0.036, from two raised rows (DEC2). No pair is `close
relative`, `uncertain` or `more distant relative`, so ruling 41 has nothing to separate, record or thin. All 53 rank
leads stay `unrelated or distant` with cohort effect `none`. The highest filtered F is 0.22 (the reference); no animal
reaches 0.90.

### POLICY 45 and 55: no change

The joint VCF holds no pools (0 of 50), so INFO/ExcessHet stays and ruling 55's depth rule does not apply. Private
sites are spread evenly: 33,099 in all, 521-752 per sample (largest share 2.3%, GN21218), and 57% in Northeast and
43% in Northwest Atlantic samples (28 and 22 samples). No sample or group dominates them, so no sensitivity run is
needed.

### POLICY 39: no change

No passing sample carries an informational note to reclassify. The reference's notes `10x` and `genome sample` are
kind notes. Its DNA quality concern and GN19413's are already flags (`pass with concern`).

The new genotype-level diagnostics (ruling 47) agree with the existing calls and add no finding. Ranges are for the
other 48 samples:

| sample | low tail | high tail | `shared_ab_out` | reading |
|---|---|---|---|---|
| GN17945 (fail, DEC5) | 0.133 | 0.059 | 0.201 | far outside the cohort on each |
| GN19413 (concern, DEC6) | 0.050 | 0.025 | 0.076 | highest of the 48 on each |
| GN21165 | 0.033 | 0.017 | 0.051 | inside the range; high tail among four at 0.016-0.017 |
| other 48, range | 0.024-0.050 | 0.007-0.025 | 0.035-0.076 | |

- GN19258 and GN19357, checked before with no concern, are inside the range too (`shared_ab_out` 0.055 and 0.049).
  GN21165, GN19258 and GN19357 stay `pass` with no note.
- `het_ratio` follows region: 0.93-1.01 in the other Northeast and 0.98-1.10 in the other Northwest Atlantic samples. GN21823's 0.90 is
  measured against its record group (Gulf of Maine); it reflects its Northeast Atlantic ancestry (DEC7), not DNA
  quality.
- The reference has 0.00033 homozygous-ALT calls per filtered callable site, against 0.049-0.070 in the others. This
  is the expected pattern of the genome individual (ruling 46). It stays out of the cohort under ruling 38 as well as
  for its concern.

### POLICY 42: populations unchanged

The two clusters are the broadest defensible grouping. They differ strongly (FST 0.17-0.19 against 0.002-0.004
within, no animal between) and, P1 finds, have separate demographic histories since migration between them stopped.
P1 finds one cluster within each (K = 1) [P1:Results]. Merging them is not defensible.

Published groups were held to the same standard:

- **Gulf of Maine and Newfoundland.** P3's mitogenomes separate them significantly, but at FST 0.056, with reciprocal
  gene flow, and P1's nuclear data find one cluster (K = 1, FST 0.002-0.004). They are not separated.
- **South Greenland and Newfoundland.** P3's mitogenomes do not separate them, but P1's nuclear clusters and our KING
  place every Greenland sample in the Northeast Atlantic. No change.

The evidence column of `populations.tsv` now gives both points and the supergene below as residual structure.
Membership is unchanged (28 and 22).

### POLICY 48: the chromosome 2 supergene (DEC13)

There is no hybrid or possible-hybrid flag here. P1's subject is a different kind of introgression: a 31 Mb size
supergene on chromosome 2 (about 17-48 Mb) whose HB allele came from another species within about 160,000 years and
now segregates only in the Northwest Atlantic. Among P1's 21 NWA genomes, 9 are HB/HB, 2 HB/HS and 10 HS/HS.

I read this as historical introgression at one locus, a polymorphism of the population, not recent crossing by any
animal. So it gets no flag (DEC13). I also give no per-sample `introgression:` note:

- P1's 21 NWA genomes are our 21 Northwest Atlantic samples other than the reference (which P1 says is HS/HS), so 11
  of ours carry HB. P1 names genotypes for only three (GN19258 and GN19262 HB/HB, GN19147 HB/HS; Supplementary
  Data 1). Notes would mark 3 of the 11 carriers.
- The fact matters at population level (genome-wide PC2 within NWA may follow it; untested). It is described in
  `populations.tsv`.

No genome shows signs of another species. Private sites are even (above), and DEC5 found no private-variant excess
for GN17945, which argued against *A. hyperborea* there.

Genotyping every NWA animal at the supergene would be possible (a local PCA of 17-48 Mb, calibrated by the three
published genotypes). It is not needed for any call, and whether ruling 48 wants per-sample notes for an introgressed
polymorphism is put as a proposal.

### POLICY 49 and 52: no change

- **49.** All 50 are `wild`, from fisheries surveys or caught at sea (DEC10). None is a market or herd animal, and
  none is `(possible)`.
- **52.** No record or paper gives a locality "unknown". Every BioSample names a region. GN21821 and GN21822 keep
  their record place but not the record point, for a different reason (DEC8): the identical point, with date
  "missing", was submitted for all three sAmbRad animals and is demonstrably wrong for GN21823. That is the kind of
  oddity ruling 52 says to check for, so DEC8 stands.

### Sources

P3's online supporting information is now its own source, P4, marked `not obtained:` (Wiley bot check, 2026-12-20).
There is still no copy in `archive/` (papers, inbox, paper-pickup). Its Table S1 would show whether GN21821-GN21823
are among P3's 527 specimens and, if so, where and when each was caught. That would test DEC7 and DEC8. It would also
give full capture data for the 46 GN samples. No current call depends on it.

### Report and independent review

Validation gives 0 errors. The report counts are unchanged. No call changed whether or how a sample is usable, so no
independent review was requested.

## Sign-off

- **Date and reviewer:** 2026-12-20, v2-a1 (lead, Opus). Baseline commit `7a0d082`.
- **Sources checked:** P1 Lesturgie et al. 2025 (article, Supplementary Information Tables S1–S4, Supplementary
  Data 1, Reporting Summary); P2 Rhie et al. 2021 (article, Supplementary Tables 8–10); P3 Denton et al. 2024
  (article); D1 GenBank mitogenomes OR812525–OR813050; D2/D7 ENA run reports for both BioProjects; D3 ENA experiment
  XML for all six reference runs; D4 BioProject records (PRJNA1008113, PRJNA593039, PRJNA1189519); D5 assembly
  sequence report; D6 GenomeArk species page and listings; D8 BioSample records of GN21821–GN21823; the
  congen-metadata inputs including `reviews.json`.
- **Remaining gaps:** P3's online supporting information (Table S1, full sample information) not obtained (Wiley bot
  check); not needed for any call, as D1 and P1 cover the same specimens. No paper names the Western Norway animal or
  gives its point; GN21823's identity rests on the count and cluster inference (DEC7). The pairing of GN21821/GN21822
  with sAmbRad2/sAmbRad3 is tentative and changes nothing. The X assignment was resolved later (DEC14).
  No §3.1 GenomeArk read-level check was made: GN17945's failure does not depend on one, and the concerns for the
  reference and GN19413 name the read-level check that could settle them.
- **Independent check:** Fable reviewed every consequential call (reference data type and DNA quality, GN17945,
  GN19413, GN19258, GN21165, GN21821–GN21823 provenance, relationships); it agreed on all, and its two factual
  corrections are applied. Nothing awaits further review.
- **Counts:** sequenced 50; individual WGS of this species 50; QC pass 49 (GN17945 fails by judgement); passing
  wild 49; candidates 47 (reference and GN19413 withheld as DNA quality concerns); selected 47 (Northeast Atlantic
  27, Northwest Atlantic 20).
- **Open decisions:** none.
- **Validation:** `python3 src/validate.py amblyraja-radiata`: 0 errors, 0 warnings.
- **Report:** `report.html` and `papers.md` rebuilt and read (text extracted; no browser): usable count 47 with
  the 50 → 49 → 47 path, collections by place, 12 settled decisions with no open questions, the failure and two
  concerns under QC with their next checks, map (3 samples without coordinates), PCA, depth/missingness and
  heterozygosity panels, populations, and the reanalysis notes A1–A7.
- Coordinator, 2026-12-21 (after release): re-derived under POLICY 41 and 43, mechanical part only. No weaker-tie restriction applied here. Candidates 47; selected 47 → 47. The judgement parts of POLICY 39 and 41–49 are pending (`python3 src/reassess.py`).
- Reassessed: POLICY 39, 41, 42, 43, 45, 48, 49, 52, 55 (judgement), 2026-12-21, v2-r7: kinship rerun with the current code and a new `kinship/sex.tsv` (GenBank mitogenome sex for the 46 GN samples, BioSample sex for the reference), every pair and earlier sample statistic unchanged; POLICY 44: the labelled X (CM021409.1) shows no sex pattern and CM021411.1 is X-like, now a provisional cohort-based assignment with its basis in `panel.json`, DEC1 stands, and the MT panel warning is resolved (in the VCF header, no QC records); POLICY 39: no change (no informational note to reclassify; the ruling-47 diagnostics agree with DEC5 and DEC6, and GN21165, GN19258 and GN19357 stay pass); POLICY 41: no change (no relatives, all 53 leads unrelated or distant, no family to thin); POLICY 42: no change, Northeast and Northwest Atlantic kept, with P3's mitogenomic splits and the chromosome 2 supergene added to the evidence; POLICY 43: no change (highest filtered F 0.22); POLICY 45 and 55: no change (no pools, private sites even, at most 2.3% in one sample); POLICY 48: no flag, and the supergene's introgressed HB allele is described at population level with no per-sample note (DEC13); POLICY 49: no change (all wild, survey-caught); POLICY 52: no change (no "unknown" locality; DEC8 stands); P3's supporting information added as P4, not obtained; no independent review needed (no usability change); validation 0 errors, 0 warnings; report rebuilt (PCA 47 fitted); counts selected 47 → 47 (sequenced 50, QC pass 49, passing wild 49, candidates 47 unchanged).
