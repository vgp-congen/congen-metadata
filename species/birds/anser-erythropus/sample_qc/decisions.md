# *Anser erythropus* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Reviewed by Tim on 2026-12-23** · [Summary](README.md)

**15 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC9](#dec9) | Sample type | What is the origin of NRM 996391 (AnEr01U02), recorded as a captive bird in 1999? | settled |
| [DEC16](#dec16) | Sample type | Is NRM 20036732 (AnEr01U01b), a Swedish museum specimen with no locality, date or captive label, a wild bird? | settled |
| [DEC1](#dec1) | Other | How do filtered KING, IBS0 and k0 behave in this cohort, and what separates first-degree from weaker pairs? | settled |
| [DEC2](#dec2) | Other | Which P1 bird does each PRJEB40857 BioSample hold, given that sample aliases and submitted fastq file names disagree? | settled |
| [DEC3](#dec3) | Other | Where do SAMEA7456495 and SAMEA7456500 come from, given that the identity correction changes their P1 row to another country? | settled |
| [DEC4](#dec4) | Other | How should SAMEA7456493, whose two runs are two different birds, be treated? | settled |
| [DEC5](#dec5) | Other | Do the raised allele-balance shift and homozygote other-read slope of SAMEA7456488 and, more weakly, SAMEA7456487 make their genotypes unsuitable or warrant a concern? | settled |
| [DEC6](#dec6) | Other | What is the origin of the 20 PRJEB40857 BioSamples (Swedish, Russian and Norwegian birds of P1)? | settled |
| [DEC7](#dec7) | Other | What is the origin of the museum specimen NRM 20106538 (AnEr01U03)? | settled |
| [DEC10](#dec10) | Other | What is the origin of the PRJEB20373 bird (Collection Müskens)? | settled |
| [DEC11](#dec11) | Relatedness | Are SAMEA7456484 (SWE01) and SAMEA7456489 (SWE06) first-degree relatives? | settled |
| [DEC12](#dec12) | Relatedness | Are SAMEA7456495 (RUS13) and SAMEA7456496 (RUS14) first-degree relatives? | settled |
| [DEC13](#dec13) | Relatedness | Are SAMEA7456488 (SWE05) and SAMEA7456490 (SWE07) first-degree relatives? | settled |
| [DEC14](#dec14) | Other | Is one extended family over-sampled among the Swedish birds, warranting thinning beyond first-degree pairs? | settled |
| [DEC15](#dec15) | Other | Which biological populations are supported? | settled |

## DEC9

**What is the origin of NRM 996391 (AnEr01U02), recorded as a captive bird in 1999?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMEA112262533

captive (possible), type_basis judgement, note origin unknown: may be wild-born or captive-bred; no location

**Rationale**  
held in captivity, birthplace not recorded (SPEC 6.1.1); independent reviewer preferred captive; no effect on eligibility either way

**Evidence**  
P4:Additional file 1 Table S1; D4; P1:Introduction; calls.md (Sample type)  
Policy 19, 54

## DEC16

**Is NRM 20036732 (AnEr01U01b), a Swedish museum specimen with no locality, date or captive label, a wild bird?**

Sample type · Settled by Tim (human) · 2026-12-23 · Affects SAMEA112262532

Keep NRM 20036732 as unknown. It passes QC, with no assigned population, published location or default cohort membership.

**Rationale**  
The record lacks collection date, locality and wild or captive history. Captive breeding and releases are plausible alternatives. Neither the absence of a captive label nor intermediate genetic affinities establish the bird’s origin.

**Evidence**  
P4:Additional file 1 Table S1; D4; P1:Introduction; calls.md (Sample type)  
Policy 19, 54

<details>
<summary>Earlier decisions · DEC8</summary>

**DEC8** · 2026-12-22 · agent  
interim: unknown (type_basis paper), no location; out of the default cohort. Alternative: wild (possible), which would add one Swedish candidate. An enquiry to the Swedish Museum of Natural History about the specimen history could settle it

</details>

## DEC1

**How do filtered KING, IBS0 and k0 behave in this cohort, and what separates first-degree from weaker pairs?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA7456484-SAMEA7456503; SAMEA112262534

Calibrate within populations. Russian and Norwegian birds: median filtered KING -0.009, k0 0.98, one first-degree pair (SAMEA7456495-SAMEA7456496, KING 0.315, k0 0.13). Swedish birds (small, inbred population): median KING -0.002 and k0 0.95 against a Swedish background; the documented first-degree pair SAMEA7456484-SAMEA7456489 sits at KING 0.221, k0 0.27, hetconc 0.55; a continuous band of second- to third-degree ties at KING 0.06-0.16, k0 0.31-0.75, hetconc 0.39-0.45. Ranks and values stable at dp6_gq20 and dp10_gq20 except pairs with the shallow SAMEA7456492. No duplicates (no pair with IBS0 near 0 outside the merged sample). Whole-row shift only in SAMEA7456493, which combines two birds ([DEC4](#dec4)) and is the top-KING lead of 17 samples; its pairs are not interpretable

**Rationale**  
filtered primary panel; Swedish-only background run (--background, 11 birds, calls.md); P1 kinship results

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/comparison_groups.tsv; P1; calls.md (Kinship calibration)  
Policy 25, 34, 41

## DEC2

**Which P1 bird does each PRJEB40857 BioSample hold, given that sample aliases and submitted fastq file names disagree?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA7456493-SAMEA7456503

Use the lab ID in the submitted file name: SAMEA7456493 = P7752_110 and P7752_111 (SWE10 and SWE11, two birds); SAMEA7456494 = SWE12; SAMEA7456495 = RUS13; SAMEA7456496-SAMEA7456499 = RUS14-RUS17; SAMEA7456500 = NOR19; SAMEA7456501-SAMEA7456503 = NOR20-NOR22. Labels and sheet IDs kept; corrections in attention

**Rationale**  
record (file names) corroborated by depth vs P1 Table 1 (CV 0.024 vs 0.194), P1 relatives (RUS13-RUS14 = KING 0.315), PCA, sex and FROH; independent reviewer agreed

**Evidence**  
D1; P1:Table 1; P1:Supplementary Information 2.1.2; investigations/run_identity.py; archive/genomeark/GCA_965277985.1/plink.eigenvec; kinship/chromosome_stats.tsv; calls.md (Sample identity)  
Policy 9

## DEC3

**Where do SAMEA7456495 and SAMEA7456500 come from, given that the identity correction changes their P1 row to another country?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA7456495; SAMEA7456500

SAMEA7456495: Russia: Nenets Autonomous Okrug (RUS13; alias SWE12, Sweden). SAMEA7456500: Norway: Finnmark (NOR19; alias RUS17, Russia). location_basis judgement, both accounts in location_notes and evidence. Wild under either reading

**Rationale**  
[DEC2](#dec2) identity; SAMEA7456495 clusters with SAMEA7456496 at the Russian/Norwegian end of PC1; SAMEA7456500 rests on the file name and depth only (Russian and Norwegian birds are genetically indistinguishable)

**Evidence**  
[DEC2](#dec2); D1; P1:Table 1; P1:Supplementary Information 1.1.2; P1:Supplementary Information 1.1.3; calls.md (Sample identity)  
Policy 9

## DEC4

**How should SAMEA7456493, whose two runs are two different birds, be treated?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA7456493

pool_seq no (the study sequenced individuals; the BioSample merges two individually indexed libraries); low_quality yes by judgement: "genotypes combine two birds (runs of lab IDs P7752_110 and P7752_111 merged)"

**Rationale**  
documented material problem: the run files are two birds (D1); genome-wide two-genome signature (filtered F -0.418, ab_mid 0.36, ab_mid_def 0.52, peaks near 25% and 75%); independent reviewer agreed

**Evidence**  
D1; P1:Table 1; kinship/samples_stats.tsv; kinship/het_hist.tsv; kinship/qc_comparisons.tsv; calls.md (DNA quality)  
Policy 23, 31

## DEC5

**Do the raised allele-balance shift and homozygote other-read slope of SAMEA7456488 and, more weakly, SAMEA7456487 make their genotypes unsuitable or warrant a concern?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA7456487; SAMEA7456488

Pass with notes for both (DNA quality note): signal consistent with a low level of foreign DNA, with ordinary heterozygosity, mid-range allele balance and mixed-homozygote rate; not a concern

**Rationale**  
ab_shift and c_hom are one correlated read-level signal; genotype-level diagnostics ordinary at 11-12x; magnitude below 1% by the homozygote slope; independent reviewer agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/pairs_stats.tsv; kinship/hom_bins.tsv; kinship/qc_comparisons.tsv; calls.md (DNA quality)  
Policy 23, 39, 47

## DEC6

**What is the origin of the 20 PRJEB40857 BioSamples (Swedish, Russian and Norwegian birds of P1)?**

Other · Settled by an agent · 2026-12-22 · Affects PRJEB40857

wild, type_basis paper, for all: Swedish birds ringed at Hudiksvall as members of the wild Swedish population, with the note reinforced population (Sweden: captive-bred birds released 1981-1999); Russian birds captured as goslings on the breeding grounds (Nenets Autonomous Okrug) and later held in captivity; Norwegian birds from Finnmark (BirdLife Norway collection, 2000). Locations at P1 resolution, no coordinates

**Rationale**  
P1 sampling descriptions; young collected from the wild are wild; same type under either identity reading

**Evidence**  
P1:Supplementary Information 1.1; P1:Methods; P1:Introduction; D1; calls.md (Sample type)  
Policy 19, 9

## DEC7

**What is the origin of the museum specimen NRM 20106538 (AnEr01U03)?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA112262534

wild, type_basis record; location Sweden: Hälsingland, Hudiksvall (GBIF record); note reinforced population (Sweden)

**Rationale**  
adult male collected at Hudiksvall on 2010-07-11, the Swedish population moulting site of P1 2010 ringing; no captive history recorded; independent reviewer agreed

**Evidence**  
D4; P4:Additional file 1 Table S1; P1:Supplementary Information 1.1.1; calls.md (Sample type)  
Policy 19, 9

## DEC10

**What is the origin of the PRJEB20373 bird (Collection Müskens)?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA104378304

captive (possible), type_basis judgement, notes captive facility and origin unknown: may be wild-born or captive-bred; no location

**Rationale**  
P2: all samples from captive birds except two other species; private collection, birthplace not recorded; independent reviewer preferred captive; no effect on eligibility either way

**Evidence**  
P2; P3; D3; calls.md (Sample type)  
Policy 19, 54

## DEC11

**Are SAMEA7456484 (SWE01) and SAMEA7456489 (SWE06) first-degree relatives?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMEA7456484; SAMEA7456489

close relative, high confidence, cohort_effect separate; SAMEA7456484 kept (higher depth)

**Rationale**  
KING 0.221, IBS0 0.0093, k0 0.27, hetconc 0.55, stable at dp6/dp10; P1 calls SWE1-SWE6 first degree

**Evidence**  
[DEC1](#dec1); kinship/pairs_stats.tsv; P1:Supplementary Information 2.1.2  
Policy 41

## DEC12

**Are SAMEA7456495 (RUS13) and SAMEA7456496 (RUS14) first-degree relatives?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMEA7456495; SAMEA7456496

close relative, high confidence, cohort_effect separate; SAMEA7456496 kept (higher depth)

**Rationale**  
KING 0.315, IBS0 0.0044, k0 0.13, hetconc 0.67; P1: RUS13-RUS14 related, siblings; at most two goslings per family captured

**Evidence**  
[DEC1](#dec1); [DEC2](#dec2); kinship/pairs_stats.tsv; P1:Supplementary Information 2.1.2; P1:Supplementary Information 1.1.2  
Policy 41

## DEC13

**Are SAMEA7456488 (SWE05) and SAMEA7456490 (SWE07) first-degree relatives?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMEA7456488; SAMEA7456490

uncertain, leaning second degree: cohort_effect record (no sample removed)

**Rationale**  
KING 0.164 between the first-degree calibrator (0.221) and the second-degree band; k0 0.31-0.33 nearer full sibs, but hetconc 0.44 in the second-degree range; P1 did not find it first degree; any read-level foreign DNA in SAMEA7456488 ([DEC5](#dec5)) would bias KING upward; independent reviewer agreed

**Evidence**  
[DEC1](#dec1); [DEC5](#dec5); kinship/pairs_stats.tsv; P1:Supplementary Information 2.1.2; calls.md (Kinship)  
Policy 41

## DEC14

**Is one extended family over-sampled among the Swedish birds, warranting thinning beyond first-degree pairs?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA7456484-SAMEA7456492; SAMEA7456494; SAMEA112262534

No thinning. Most Swedish birds share second- or third-degree ties (KING 0.06-0.16) in a continuous web without one dominant family; P1 reports that most Swedish pairs are related, in a population of about 110 birds in 2010. Weaker ties recorded in pairs.tsv (cohort_effect record)

**Rationale**  
elevated background kinship in a very small population; no evidence of one parent dominating (POLICY 41)

**Evidence**  
[DEC1](#dec1); kinship/pairs_stats.tsv; P1:Supplementary Information 2.1.2; P1:Supplementary Information 1.1.1; calls.md (Default cohort)  
Policy 41, 14

## DEC15

**Which biological populations are supported?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA7456484-SAMEA7456492; SAMEA7456494-SAMEA7456503; SAMEA112262534

Two: Swedish (11 birds) and Russian-Norwegian (9 birds). Captive, unknown-origin and merged samples unassigned

**Rationale**  
P1 FST 0.068-0.069 Swedish vs Russian/Norwegian, 0 between Russian and Norwegian; same split on pipeline and report PCA

**Evidence**  
P1:Supplementary Information 2.1.4; P1:Results; pca/pca.tsv; populations.tsv  
Policy 42
