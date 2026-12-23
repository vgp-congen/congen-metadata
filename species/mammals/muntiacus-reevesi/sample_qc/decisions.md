# *Muntiacus reevesi* · Review decisions

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

**18 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC1](#dec1) | Duplicates | How should kinship be calibrated, and are any first-degree relatives or duplicate genomes present? | settled |
| [DEC7](#dec7) | Data type | What library type is the sheet run of SAMN11611988, and which reviewer calls count? | settled |
| [DEC10](#dec10) | Data type | What library type are the sheet runs of SAMN08714475? | settled |
| [DEC2](#dec2) | Sample type | What is the sample type of the 62 animals of PRJNA1033834? | settled |
| [DEC6](#dec6) | Sample type | What is the sample type of SAMN15339013? | settled |
| [DEC9](#dec9) | Sample type | What is the sample type of SAMN11611988? | settled |
| [DEC11](#dec11) | Sample type | What is the sample type of SAMN08714475? | settled |
| [DEC8](#dec8) | QC or identity | Is SAMN11611988 a long-term cell line, and can its genotypes be used? | settled |
| [DEC12](#dec12) | QC or identity | Are SAMN08714475 and SAMN11611988 genetically divergent beyond population structure? | settled |
| [DEC16](#dec16) | QC or identity | review correction for REV1's flag on WN-1 | settled |
| [DEC5](#dec5) | Other | Are the sheet runs of SAMN15339013 whole-genome shotgun data? | settled |
| [DEC13](#dec13) | Other | Are the genotypes of DB-4 (SAMN38047262) usable for ordinary population genomics? | settled |
| [DEC14](#dec14) | Other | Do the allele-balance excesses of DB-10, DB-2, WN-5, WY-4 and WY-5 call for concern? | settled |
| [DEC15](#dec15) | Other | Does the frequency-dependent other-allele signal of WN-1 (SAMN38047295) call for concern? | settled |
| [DEC18](#dec18) | Relatedness | What is the default cohort, pruned for close relatives? | settled |
| [DEC3](#dec3) | Metadata | Which paper generated the PRJNA1033834 runs? | settled |
| [DEC4](#dec4) | Metadata | Which paper generated the PRJNA438286 runs of SAMN08714475? | settled |
| [DEC17](#dec17) | Metadata | How should the conflicting place and coordinates of WL-1 and WN-1 be recorded? | settled |

## DEC1

**How should kinship be calibrated, and are any first-degree relatives or duplicate genomes present?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN38047282; SAMN38047284; SAMN38047289; SAMN38047292

Calibrate within each of the seven sampling populations: unrelated within-population pairs have filtered KING about -0.08 to +0.01 (population medians -0.075 to -0.015) and k0 0.9-1.1. No pair approaches first degree (highest filtered KING 0.066) and no same-genome pair exists. Qin-5/Qin-7 and WL-3/WL-6 stand out from their populations by KING and k0 and are recorded as more distant relatives; DB-4's raised KING with every partner is a whole-row artefact of its excess heterozygosity; the two inbred non-project samples have extreme KING and IBS0 from long runs of homozygosity.

**Rationale**  
Population structure depresses KING between populations; within-population pairs give the baseline; ranks stable across dp6, filtered and dp10.

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/whole/pairs_stats.tsv; pipeline plink.king  
Policy 25, 34, 41

## DEC7

**What library type is the sheet run of SAMN11611988, and which reviewer calls count?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN11611988

WGS: 10x (data_basis paper). The reviewers' missingness calls (REV1 fail on depth-missingness, accepted f_miss&gt;0.2 proposals of REV1 and REV2) are not counted on 10x data, so it passes the fixed criteria; REV1's suggestion of Hi-C is contradicted by P3 and ENA.

**Rationale**  
Paper methods and yield match the run exactly.

**Evidence**  
P3 Methods and Supplementary Table 2; D6; reviews.json  
Policy 11, 32, 54

## DEC10

**What library type are the sheet runs of SAMN08714475?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN08714475

WGS: mate pair (data_basis record): all five sheet runs are ENA experiments titled mate pair reads, distinct from the BioSample's short-insert runs titled pair end reads, which are not on the sheet.

**Rationale**  
Submitter's experiment titles distinguish the two library kinds; consistent read length and duplicate rate.

**Evidence**  
D4  
Policy 11

## DEC2

**What is the sample type of the 62 animals of PRJNA1033834?**

Sample type · Settled by an agent · 2026-12-21 · Affects PRJNA1033834

wild (type_basis paper): the source paper presents the 62 genomes as samples of natural mountain populations of southern China; per-animal coordinates and dates across seven ranges fit field sampling and no source suggests captivity, farming or purchase. Independent reviewer concurred.

**Rationale**  
Paper identifies a natural-population sample; no plausible competing origin; sampling section unread (P1 not obtained).

**Evidence**  
D1 (P1 abstract); BioSample geo_loc_name, lat_lon, collection_date; BP(PRJNA1033834); P6  
Policy 19

## DEC6

**What is the sample type of SAMN15339013?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMN15339013

captive (possible): a Hefei Wild-life Zoo animal whose birthplace is not recorded; wild birth remains credible.

**Rationale**  
Zoo animal with unrecorded birthplace.

**Evidence**  
P4 Supplementary Notes and Table 1; D7  
Policy 19, 49

## DEC9

**What is the sample type of SAMN11611988?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMN11611988

unknown: a cell line held at the University of Cambridge; the donor animal's origin is unrecorded in the sources read.

**Rationale**  
Collection accession, no origin.

**Evidence**  
P3; BioSample; D9  
Policy 19, 54

## DEC11

**What is the sample type of SAMN08714475?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMN08714475

unknown: the BioSample records no origin and the Ruminant Genome Project sample table was not obtained.

**Rationale**  
No origin recorded in the sources read.

**Evidence**  
BioSample; D5; D9; P2 (not obtained)  
Policy 6, 19

## DEC8

**Is SAMN11611988 a long-term cell line, and can its genotypes be used?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMN11611988

Not a long-term cell line: no source calls it immortalised or continuous and its genotypes do not demonstrate culture damage. Pass with notes: flag DNA from cultured cells and a DNA quality note on long homozygous segments (inbreeding fits; culture-derived loss of heterozygosity not excluded). Independent reviewer concurred.

**Rationale**  
Inbreeding-like mosaic of homozygous and heterozygous segments, also seen in an uncultured sample.

**Evidence**  
P3; P7 (not obtained); investigations/het_windows.py; kinship/chromosome_stats.tsv; kinship/samples_stats.tsv  
Policy 23, 29, 39, 47

## DEC12

**Are SAMN08714475 and SAMN11611988 genetically divergent beyond population structure?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMN08714475; SAMN11611988

Not flagged: both are apart from the mainland samples on pipeline PC1 with extreme KING and IBS0, but long runs of homozygosity account for most of that; in their heterozygous segments IBS0 with mainland controls is near mainland pairs and both have few private sites. A drifted or inbred source population is the likely explanation. Independent reviewer concurred.

**Rationale**  
Divergence not shown beyond population structure once homozygosity is allowed for.

**Evidence**  
investigations/het_windows.py; independent reviewer's window analysis (calls.md); kinship/samples_stats.tsv private_sites; plink.eigenvec  
Policy 27, 48

## DEC16

**review correction for REV1's flag on WN-1**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMN38047295

review correction REV1 flag = none

**Rationale**  
The parser read 'PC cluster' as a PCA-outlier QC problem; the comment concerns a mismatch between the sample's genetic cluster and its recorded coordinates when assigning a population, i.e. provenance, not data quality.

**Evidence**  
reviews.json REV1 flag: "PC cluster and geographic coordinates don't match for pop call"  
Policy 32

## DEC5

**Are the sheet runs of SAMN15339013 whole-genome shotgun data?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN15339013

No: non-WGS: Hi-C/Chicago. The three sheet runs are Hi-C lanes of animal MRE1 by library name and the paper's Hi-C totals; SRA's WGS strategy is wrong. The sample fails QC and is left out of kinship.

**Rationale**  
Library names and source paper agree; SRA strategy unreliable.

**Evidence**  
P4 Supplementary Notes and Table 4; D7; runs.tsv LibraryName  
Policy 24, 26

## DEC13

**Are the genotypes of DB-4 (SAMN38047262) usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN38047262

No: fail by judgement for widespread allele-balance distortion with excess heterozygosity; cause not established. Independent reviewer concurred.

**Rationale**  
Genome-wide distortion on every chromosome that survives standard filters and shifts its kinship with every partner; not explained by region or ancestry.

**Evidence**  
kinship/samples_stats.tsv; kinship/hom_bins.tsv; kinship/chromosome_stats.tsv; kinship/qc_comparisons.tsv; kinship/pairs_stats.tsv; plink.eigenvec  
Policy 23, 47

## DEC14

**Do the allele-balance excesses of DB-10, DB-2, WN-5, WY-4 and WY-5 call for concern?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN38047260; SAMN38047261; SAMN38047299; SAMN38047306; SAMN38047307

No: pass with notes. They share raised missingness, fewer proper pairs, allele-balance tails and stray reads at homozygotes (and extra X heterozygotes in the males) that do not depend on population allele frequency; after standard filters their heterozygosity and kinship stay near their populations. Independent reviewer concurred (lower confidence for WN-5 and WY-5).

**Rationale**  
Frequency-independent technical signature with small filtered effect.

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; kinship/qc_comparisons.tsv; qc_report.tsv  
Policy 23, 39, 47

## DEC15

**Does the frequency-dependent other-allele signal of WN-1 (SAMN38047295) call for concern?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN38047295

No: pass with notes. A smooth but weak rise of other-allele reads at homozygotes with population frequency (about a third of DB-4's slope) with ordinary heterozygosity, missingness and kinship. Independent reviewer concurred (concern the adjacent call).

**Rationale**  
Small signal without genotype consequences.

**Evidence**  
kinship/hom_bins.tsv; kinship/samples_stats.tsv  
Policy 23, 39, 47

## DEC18

**What is the default cohort, pruned for close relatives?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN38047282; SAMN38047284; SAMN38047289; SAMN38047292

All 61 passing wild samples: there are no close relatives, duplicates, DNA quality concerns, haploid-like or insufficient-kinship samples; the two more-distant pairs (Qin-5/Qin-7, WL-3/WL-6) are recorded and cost no samples. The five populations are each represented (Dabieshan 8 after DB-4's failure).

**Rationale**  
No separate links; family structure checked by population.

**Evidence**  
pairs.tsv; unrelated.tsv; [DEC1](#dec1)  
Policy 14, 41

## DEC3

**Which paper generated the PRJNA1033834 runs?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA1033834

P1 (Chen et al. 2024, Diversity and Distributions), link sample_match: 62 genomes, matching population codes, submitting institutions and timing; the data availability statement could not be read because the full text was not obtained.

**Rationale**  
Several independent details agree; no other candidate found.

**Evidence**  
D1; D2; BP(PRJNA1033834); runs.tsv CenterName; BioSample INSDC center name  
Policy 2

## DEC4

**Which paper generated the PRJNA438286 runs of SAMN08714475?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMN08714475

P2 (Chen et al. 2019, Science, Ruminant Genome Project), link sample_match: the BioProject links the paper, which reports de novo genomes of 44 ruminants, and this BioSample is the source of the project's M. reevesi assembly GCA_006408525.1 released three days after the paper; the runs were deposited in 2021 and the paper's text and Table S1 were not obtained.

**Rationale**  
BioProject link plus the assembly record; paper text unread.

**Evidence**  
D5; D9; D4; D10  
Policy 2

## DEC17

**How should the conflicting place and coordinates of WL-1 and WN-1 be recorded?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMN38047287; SAMN38047295

Keep the country only (China) with no place or coordinates; describe both accounts in location_notes.

**Rationale**  
Population label and coordinates conflict by 400-830 km with no identifiable entry error; both agree on China.

**Evidence**  
BioSample geo_loc_name, ecotype, name, lat_lon  
Policy 9
