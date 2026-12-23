# *Anser anser* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Reviewed by Tim on 2026-12-23** · [Summary](README.md)

**12 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC6](#dec6) | QC or identity | Does the Yili goose YL3 carry recent interspecific ancestry, and is its extreme heterozygosity a DNA quality problem? | settled |
| [DEC1](#dec1) | Relatedness | How do filtered KING, IBS0 and k0 behave in this cohort, and what separates first-degree, weaker and unrelated pairs? | settled |
| [DEC2](#dec2) | Other | Where did the 13 PRJEB35788 greylags come from? | settled |
| [DEC3](#dec3) | Other | What is the origin of the PRJEB20373 greylag? | settled |
| [DEC4](#dec4) | Other | What are the Landes/Landaise, Roman and Yili goose samples? | settled |
| [DEC8](#dec8) | Relatedness | Are Landes geese LD01 and LD05 likely first-degree relatives? | settled |
| [DEC9](#dec9) | Other | How should the second-degree and weaker pairs be treated? | settled |
| [DEC10](#dec10) | Relatedness | Are the two records named AnAn01U02 the same bird? | settled |
| [DEC12](#dec12) | Other | Are the genotypes of the PRJEB35788 greylags with GC-dependent coverage, including SAMEA112262522 now that the reviewer-dependent criterion no longer applies (POLICY 56), usable for ordinary population genomics? | settled |
| [DEC14](#dec14) | Other | Do recorded sexes agree with Z dosage? | settled |
| [DEC15](#dec15) | Other | Should U09 be grouped with the northern or eastern greylags, left unassigned or assigned to Prespa Lakes? | settled |
| [DEC13](#dec13) | Metadata | Which paper generated the PRJNA722049 Roman goose runs? | settled |

## DEC6

**Does the Yili goose YL3 carry recent interspecific ancestry, and is its extreme heterozygosity a DNA quality problem?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMN21928429

flag: hybrid between Anser anser and Anser cygnoides (recent backcross-like Chinese domestic goose ancestry); no DNA quality concern; QC pass with the reviewers' het_f flags below the bar

**Rationale**  
P7 reports individual-level Chinese domestic goose introgression in Yili geese and YL3's heterozygote count at the swan goose level; here filtered F -0.77, 4,224 private sites, ordinary allele balance and chromosome-to-chromosome heterogeneity; independent reviewer agreed (moderate on the named form)

**Evidence**  
P7; kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; calls.md (YL3)  
Policy 28, 48, 23

## DEC1

**How do filtered KING, IBS0 and k0 behave in this cohort, and what separates first-degree, weaker and unrelated pairs?**

Relatedness · Settled by an agent · 2026-12-21 · Affects species

Calibrate within groups: wild greylags (P3) median filtered KING -0.039, IBS0 0.028, k0 1.16; Landes median KING -0.026, IBS0 0.017, k0 0.72; Roman median KING -0.038, IBS0 0.023, k0 0.97; between-group pairs strongly negative (median -0.375). First-degree pairs stand out at KING near 0.23 with k0 about 0.3 of the group median (one pair, LD01-LD05); second-degree at KING 0.10-0.15 with k0 about 0.45-0.5 of the group median; no duplicates (maximum KING 0.233). No whole-row shifts except SAMN21928429 (recent Anser cygnoides ancestry). GC-biased greylags have fewer joint sites but ordinary rows

**Rationale**  
group-wise baselines from the filtered primary panel; ranks and values stable across dp6_gq20 and dp10_gq20

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/comparison_groups.tsv; calls.md (Kinship calibration)  
Policy 25, 34, 41

## DEC2

**Where did the 13 PRJEB35788 greylags come from?**

Other · Settled by an agent · 2026-12-21 · Affects PRJEB35788

wild, type_basis paper, for all 13: P3 Table S1 gives each specimen a field locality (two Swedish Museum of Natural History specimens, eleven from M. Heikkinen) and states all samples came from dead birds or museum samples; P5 and P15 describe Heikkinen's greylags at these localities as wild-collected. Locations from P3 Table S1 at the stated resolution, no coordinates

**Rationale**  
paper sampling table and the collector's own descriptions; no competing captive or feral account

**Evidence**  
P3; P5; P15; D1; D3; calls.md (Sample type)  
Policy 19, 9

## DEC3

**What is the origin of the PRJEB20373 greylag?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA104378306

captive (possible), type_basis judgement, notes captive facility and origin unknown: may be wild-born or captive-bred; no provenance (collection only)

**Rationale**  
P1: all samples except two species from captive birds; greylag from "Collection Brenders"; birthplace unrecorded

**Evidence**  
P1; P2; D3; calls.md (Sample type)  
Policy 19, 49, 54, 9

## DEC4

**What are the Landes/Landaise, Roman and Yili goose samples?**

Other · Settled by an agent · 2026-12-21 · Affects PRJNA678815; PRJNA722049; PRJNA767757; PRJNA817006

bred line, type_basis record (BioSample breed), supported by P6 and P7; provenance fields empty with breed and sampling details in location_notes

**Rationale**  
named domestic breeds in records and papers; no wild alternative

**Evidence**  
P6; P7; BP(PRJNA722049); biosamples.tsv breed; calls.md (Sample type)  
Policy 19, 9

## DEC8

**Are Landes geese LD01 and LD05 likely first-degree relatives?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN26740353; SAMN26740357

close relative, cohort_effect separate, high confidence

**Rationale**  
KING 0.233, IBS0 0.0048, k0 about 0.29 of the Landes median, stable across depth settings ([DEC1](#dec1))

**Evidence**  
pairs.tsv; kinship/pairs_stats.tsv; calls.md (Relationships)  
Policy 41, 25

## DEC9

**How should the second-degree and weaker pairs be treated?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN26740353; SAMN26740354; SAMN26740355; SAMN26740356; SAMN26740357; SAMN26740358; SAMN18744290; SAMN18744292; SAMEA112262530; SAMEA112262531

more distant relative, cohort_effect record, for LD01-LD03, LD03-LD05, LD02-LD06, LD04-LD06, LD02-LD04, RM8-RM10 and the wild pair SAMEA112262530-SAMEA112262531; no family heavily over-sampled among wild candidates

**Rationale**  
KING 0.06-0.15 with k0 0.45-0.65 of group medians ([DEC1](#dec1)); RM8-RM10 leans second-degree over first

**Evidence**  
pairs.tsv; kinship/pairs_stats.tsv; calls.md (Relationships)  
Policy 41, 25

## DEC10

**Are the two records named AnAn01U02 the same bird?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMEA104378306; SAMEA112262520

no: different birds (a captive bird of PRJEB20373 and the Öland museum specimen NRM 20006278 of P3); records kept separate

**Rationale**  
different studies and sources; filtered KING -0.048 and IBS0 0.030, an ordinary unrelated pair

**Evidence**  
P1; P3; pairs.tsv; calls.md (Relationships)  
Policy 13, 22, 25

## DEC12

**Are the genotypes of the PRJEB35788 greylags with GC-dependent coverage, including SAMEA112262522 now that the reviewer-dependent criterion no longer applies (POLICY 56), usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-23 · Affects SAMEA112262521; SAMEA112262522; SAMEA112262523; SAMEA112262524; SAMEA112262526; SAMEA112262527; SAMEA112262528; SAMEA112262529; SAMEA112262530

pass with notes for all nine: a DNA quality note giving the chromosome 1-9 median depth and the share of calls that survive standard depth filters (and, for SAMEA112262522, SAMEA112262523, SAMEA112262526 and SAMEA112262530, that unfiltered F is inflated by heterozygote dropout); no concern and no judgement failure. Unchanged from [DEC5](#dec5) for SAMEA112262521, SAMEA112262523, SAMEA112262524, SAMEA112262526, SAMEA112262527, SAMEA112262528, SAMEA112262529 and SAMEA112262530. SAMEA112262522, formerly a reviewer-dependent rule failure (REV1 fail "high missingness"), now passes both numerical criteria (F_MISS 0.2117, mean depth 21.58) and the DNA quality review: it is the most extreme of the series (chromosome 1-9 median depth 3, 43% of calls at DP &lt;= 3, 5,964 filtered genotypes against 7,539 for SAMEA112262526) but its depth-filtered heterozygosity, allele balance, homozygote other-allele reads and kinship row are ordinary; it joins the default cohort

**Rationale**  
coverage tracks chromosome GC (Spearman 0.79-0.92) across all chromosomes; calls at DP &gt;= 10 and GQ &gt;= 20 have ordinary heterozygosity (SAMEA112262522: 0.166 and 0.159 on chromosomes 1-9 and 10-39), het_ratio and kinship rows; no sign of mixed DNA; REV1 missingness explained by the same dropout; independent reviewers agreed (2026-12-21 for the eight, Fable 2026-12-23 for SAMEA112262522)

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; kinship/hom_bins.tsv; kinship/pairs_stats.tsv; investigations/gc_coverage.py; P3 Table S2; reviews.json; calls.md (DNA quality: GC-dependent coverage; SAMEA112262522: POLICY 56 reassessment)  
Policy 23, 39, 47, 56

<details>
<summary>Earlier decisions · DEC5</summary>

**DEC5** · 2026-12-21 · agent  
pass with notes for eight samples: a DNA quality note giving the chromosome 1-9 median depth and the share of calls that survive standard depth filters (and, for SAMEA112262523, SAMEA112262526 and SAMEA112262530, that unfiltered F is inflated by heterozygote dropout); no concern and no judgement failure. SAMEA112262522 fails by rule criterion 3 and gets the same finding in qc_evidence

</details>

## DEC14

**Do recorded sexes agree with Z dosage?**

Other · Settled by an agent · 2026-12-23 · Affects SAMN18744284-SAMN18744292; SAMN21928429; SAMN21928430; SAMN21928432

Unchanged from [DEC11](#dec11): twelve BioSamples recorded male (nine Roman, SAMN21928429, SAMN21928430, SAMN21928432) show the female ZW pattern; flagged in attention and left as recorded. New support for the nine Roman geese: P8 Table 1a gives its 10 Roman geese (RM1-RM10) as 1 male and 9 female (sexed by down colour in the first week), so at most one of RM2-RM10 can be male and the BioSample value "male" for all nine is a record error at breed level. P8 gives no per-bird sex, so no kinship/sex.tsv is added

**Rationale**  
sex-linked depth and heterozygosity in chromosome_stats; P8 breed-level sex counts; a sex anomaly alone never changes a label

**Evidence**  
kinship/chromosome_stats.tsv; biosamples.tsv sex; P8 Table 1a; calls.md (Chromosome panel and sex)  
Policy 44

<details>
<summary>Earlier decisions · DEC11</summary>

**DEC11** · 2026-12-21 · agent  
Twelve BioSamples recorded male (nine Roman, SAMN21928429, SAMN21928430, SAMN21928432) show the female ZW pattern (Z depth about 0.4-0.47 of the primary panel, few Z heterozygotes, W calls present); flagged in attention and left as recorded

</details>

## DEC15

**Should U09 be grouped with the northern or eastern greylags, left unassigned or assigned to Prespa Lakes?**

Other · Settled by Tim (human) · 2026-12-23 · Affects SAMEA112262526

Assign U09 to Prespa Lakes greylag. Its origin in the resident population is inferred. Keep wild status, pass with notes and default membership. No individual E7 call.

**Rationale**  
Documented resident population at the collection locality and reproducible autosomal differentiation

**Evidence**  
P3 Table S1, D6, P14 Table 2, P16 Results, pca/pca.tsv, calls.md (Prespa Lakes)  
Policy 42

## DEC13

**Which paper generated the PRJNA722049 Roman goose runs?**

Metadata · Settled by an agent · 2026-12-23 · Affects PRJNA722049

P8 (Yang et al. 2022, Gene), link data_availability: P8's data statement deposits its Roman (RM) and four other breeds' re-sequencing reads in PRJNA722049, and its Methods describe sampling and sequencing them (Roman geese "collected from Ningbo Langde Company in Zhejiang province"; whole blood; &#126;10X on Illumina X10). The 47 public runs against 57 birds are explained: the 10 Landes geese went to PRJNA631863. Sample type unchanged (bred line, [DEC4](#dec4))

**Rationale**  
paper data statement and methods, now read in full; supersedes the sample_match call made without the full text

**Evidence**  
P8; BP(PRJNA722049); D4; D1; calls.md (PRJNA722049)  
Policy 2, 12

<details>
<summary>Earlier decisions · DEC7</summary>

**DEC7** · 2026-12-21 · agent  
P8 (Yang et al. 2022, Gene), link sample_match; P8 not obtained

</details>
