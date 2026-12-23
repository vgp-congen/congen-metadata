# *Cyclopterus lumpus* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

**17 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC2](#dec2) | Data type | Which paper generated the three sheet 10X runs of the VGP reference fish (PRJNA1462766)? | settled |
| [DEC5](#dec5) | Data type | What library type are the sheet runs of the VGP reference fish, and what does that do to its rule QC? | settled |
| [DEC16](#dec16) | Data type | Do the Norwegian fish pass the DNA quality review, and does the low-input library batch matter? | settled |
| [DEC10](#dec10) | QC or identity | Do the two Canadian fish, strongly separated from the 64 Norwegian fish, warrant another-species or genetically divergent status? | settled |
| [DEC19](#dec19) | QC or identity | How are the two Canadian fish related, now that SAMN23286145 passes QC? | settled |
| [DEC4](#dec4) | Other | Where were the 64 Horaud et al. fish born? | settled |
| [DEC6](#dec6) | Other | Are the current genotypes of the VGP reference fish usable for ordinary work, given excess no-calls and allele-balance tails? | settled |
| [DEC7](#dec7) | Other | Where was the VGP reference fish fCycLum1 born? | settled |
| [DEC8](#dec8) | Other | Where was the Memorial University genome fish Atl_lmp born? | settled |
| [DEC11](#dec11) | Relatedness | How do kinship statistics calibrate in this cohort, and which relationships are resolvable? | settled |
| [DEC15](#dec15) | Other | Which biological populations do the samples represent? | settled |
| [DEC18](#dec18) | Other | With the former reviewer-dependent failure removed (POLICY 56), do the current genotypes of Atl_lmp (SAMN23286145) support ordinary population genomics? | settled |
| [DEC20](#dec20) | Other | What default cohort is recommended? | settled |
| [DEC1](#dec1) | Metadata | Which paper generated the 64 sheet runs of PRJNA1218516? | settled |
| [DEC3](#dec3) | Metadata | Which paper generated sheet run SRR17386253 of the Memorial University genome fish (PRJNA781657)? | settled |
| [DEC13](#dec13) | Metadata | Do the record coordinates of the VGP reference fish give its origin? | settled |
| [DEC14](#dec14) | Metadata | What coordinates describe the Horaud et al. fish? | settled |

## DEC2

**Which paper generated the three sheet 10X runs of the VGP reference fish (PRJNA1462766)?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN12629502

P2 (Holborn et al. 2022, Molecular Ecology Resources), read as accepted manuscript P3; link sample_match. P4 (Rhie et al. 2021), linked from the BioProject, rejected because it does not cover lumpfish

**Rationale**  
P3 reports sequencing this single male (VGP, heart muscle, 10x linked reads) and the assembly built from SAMN12629502; no run accession in the paper

**Evidence**  
P3 (Methods 2.2, Results 3.1, Data accessibility); P4 (text and Supplementary Tables ST8, ST9); D4; D7; D9; calls.md "Sources"  
Policy 2, 12

## DEC5

**What library type are the sheet runs of the VGP reference fish, and what does that do to its rule QC?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN12629502

WGS: 10x (data_basis record). Under the 10x exception the REV1 fail (missingness against coverage) and the accepted qc:f_miss&gt;0.2 proposal of REV2 are not counted; only the REV2 fail for PCA counts, so criterion 3 is not met and low_quality is no (rule)

**Rationale**  
All three sheet runs are ENA experiments titled "whole genome sequencing with 10X linked reads"; BioProject and paper describe 10X linked reads; no other library type on the sheet

**Evidence**  
D4 (TITLE of SRX21121221, SRX21121226, SRX21121228); D2; BP(PRJNA1462766); P3 Methods 2.2; reviews.json  
Policy 11, 32

## DEC16

**Do the Norwegian fish pass the DNA quality review, and does the low-input library batch matter?**

Data type · Settled by an agent · 2026-12-21 · Affects PRJNA1218516

All 64 pass without notes. Low-input libraries (13 fish) are deeper and differ slightly in depth-dependent measures (filtered F, ab_mid_def), within ordinary spread; recorded as a library note, not a DNA quality finding

**Rationale**  
No sample departs from its library group or locality on allele balance, heterozygosity ratio, homozygote mixing or the damage screen

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/substitutions.tsv; P1 Table S2, Results 3.2; calls.md "DNA quality"  
Policy 23, 47

## DEC10

**Do the two Canadian fish, strongly separated from the 64 Norwegian fish, warrant another-species or genetically divergent status?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMN12629502; SAMN23286145

No. Both are recorded Cyclopterus lumpus, one is the species reference individual, and they group with each other; the separation is read as Northwest versus Northeast Atlantic population structure. No other-species call, no divergent flag

**Rationale**  
No independent identification as another species; filtered heterozygosity at the panel sites is in the Norwegian range; the two fish match each other

**Evidence**  
kinship/samples_stats.tsv; kinship/pairs_stats.tsv; archive plink.eigenvec; calls.md "Species identity"  
Policy 27, 48

## DEC19

**How are the two Canadian fish related, now that SAMN23286145 passes QC?**

QC or identity · Settled by an agent · 2026-12-23 · Affects SAMN12629502; SAMN23286145

uncertain, leaning related and possibly first-degree (cohort_effect separate); not the same animal; outcome keep both, as both pass QC. Neither is a default cohort candidate (SAMN12629502 is the genome sample; SAMN23286145 is bred line (possible) and has a DNA quality concern), so no cohort effect

**Rationale**  
Filtered KING 0.23 stable across settings including strict (0.234 on 1,610 sites), IBS0 0.0146 nearer a second-degree level; no within-population baseline and calling artifacts in both fish; different recorded sexes

**Evidence**  
kinship/pairs_stats.tsv; BioSamples; [DEC18](#dec18); calls.md "Kinship"  
Policy 25, 34, 41, 56

<details>
<summary>Earlier decisions · DEC12</summary>

**DEC12** · 2026-12-21 · agent  
uncertain, leaning related and possibly first-degree (cohort_effect separate); not the same animal; outcome not needed because SAMN23286145 fails QC and SAMN12629502 is the genome sample

</details>

## DEC4

**Where were the 64 Horaud et al. fish born?**

Other · Settled by an agent · 2026-12-21 · Affects PRJNA1218516

wild (type_basis paper) for all 64

**Rationale**  
Mature females captured with gillnets on two Norwegian spawning grounds, a sample of the natural spawning populations; producer companies only facilitated the fishing; no credible farmed or hatchery alternative

**Evidence**  
P1 (Methods 2.1, Table 1, Table S1); calls.md "Sample type"  
Policy 6, 19

## DEC6

**Are the current genotypes of the VGP reference fish usable for ordinary work, given excess no-calls and allele-balance tails?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN12629502

Pass with notes: DNA quality note recording 17% of QC sites uncalled despite read support and excess allele-imbalanced raw heterozygotes, with ordinary heterozygosity after standard genotype filters. Not a concern or failure

**Rationale**  
The departures are in raw calls and missingness; standard filters (GQ 20, DP 8, allele balance 0.2-0.8) leave ordinary heterozygosity and no damage signal; cause unresolved (10x library or joint calling of a lone Northwest Atlantic genome); independent reviewer preferred pass with concern (calls.md)

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv (group northwest_atlantic); investigations/nocall_ab.py; calls.md "DNA quality"  
Policy 23, 39, 47

## DEC7

**Where was the VGP reference fish fCycLum1 born?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN12629502

bred line (possible)

**Rationale**  
P3: "A single adult male Lumpfish from the OSC", whose breeding-programme fish the paper treats as domestic; a wild-caught broodstock fish held at the OSC remains plausible

**Evidence**  
P3 (Methods 2.1-2.3); BioSample SAMN12629502; calls.md "Sample type"  
Policy 7, 19

## DEC8

**Where was the Memorial University genome fish Atl_lmp born?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN23286145

bred line (possible)

**Rationale**  
Mature female supplied from Memorial University's Ocean Sciences aquaculture facility (JBARB) for a cleaner-fish project; no paper; a wild-caught broodstock female held there remains plausible

**Evidence**  
BioSample SAMN23286145; BP(PRJNA781657); D9; P3 Methods 2.1; P5; P6; calls.md "Sample type"  
Policy 19, 54

## DEC11

**How do kinship statistics calibrate in this cohort, and which relationships are resolvable?**

Relatedness · Settled by an agent · 2026-12-21 · Affects species

The 64 Norwegian fish form one unrelated background (filtered KING -0.0455 to 0.0261, IBS0 0.0225-0.0318 over 2016 pairs, primary and whole panels agree); no first- or second-degree pair among them. The two Canadian fish cannot be calibrated against a background of their own population

**Rationale**  
Filtered KING against IBS0 shows one cluster for Norwegian pairs, stable at dp6 and dp10 and on the whole panel; Canadian-Norwegian pairs at -0.15 to -0.30 from population structure

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/whole/pairs_stats.tsv; calls.md "Kinship"  
Policy 25, 34

## DEC15

**Which biological populations do the samples represent?**

Other · Settled by an agent · 2026-12-21 · Affects species

Two: Norwegian coast spawners (all 64 Horaud et al. fish, with spring and autumn spawning groups as internal structure) and Northwest Atlantic (the two Canadian fish)

**Rationale**  
P1 finds no significant locality effect and differentiation between spawning seasons concentrated in a few chromosomal regions with likely gene flow; the Canadian fish separate strongly and group together

**Evidence**  
P1 (Results 3.2, Discussion 4); kinship/pairs_stats.tsv; pca/; calls.md "Populations"  
Policy 42

## DEC18

**With the former reviewer-dependent failure removed (POLICY 56), do the current genotypes of Atl_lmp (SAMN23286145) support ordinary population genomics?**

Other · Settled by an agent · 2026-12-23 · Affects SAMN23286145

Pass with concern (low_quality no, qc_basis rule; data type stays WGS by record as in [DEC9](#dec9)). SAMN23286145 passes both numerical criteria; its raw heterozygotes are allele-imbalanced in both directions on every chromosome, heterozygosity stays raised after standard and strict filters and other-allele reads at homozygous calls rise with allele frequency, against depth-matched Norwegian fish and the population-matched SAMN12629502. Cause undetermined (undocumented library with very uneven coverage; low-level foreign DNA not established). Not a failure: filtered summaries are only modestly displaced and no documented or molecular problem exists. Next check: read-level contamination estimate and library structure. Withheld from the default cohort and the report PCA fit

**Rationale**  
Substantial corroborated departures from depth-matched and population-matched peers with no satisfactory explanation; nominal 57x is dominated by 3.8% of sites, typical genotype depth matches a 15x fish; independent Fable reviewer also chose pass with concern

**Evidence**  
kinship/samples_stats.tsv; kinship/hom_bins.tsv; kinship/substitutions.tsv; kinship/chromosome_stats.tsv; investigations/atl_lmp_quality.py; investigations/nocall_ab.py; qc_report.tsv; reviews.json; calls.md "DNA quality"  
Policy 23, 47, 56

<details>
<summary>Earlier decisions · DEC9</summary>

**DEC9** · 2026-12-21 · agent  
WGS (data_basis record). No linked-read or mate-pair evidence; the two counted reviewer fails (REV1 missingness against coverage, REV2 high missingness and PCA) meet criterion 3, so low_quality yes (rule)

</details>

## DEC20

**What default cohort is recommended?**

Other · Settled by an agent · 2026-12-23 · Affects PRJNA1218516; SAMN12629502; SAMN23286145

All 64 passing wild Norwegian fish are candidates and none needs pruning; the two Canadian fish are not candidates (SAMN12629502: genome sample; SAMN23286145: bred line (possible), not wild, and a DNA quality concern)

**Rationale**  
No close relatives, duplicates, concerns, hybrids or haploid-like animals among the Norwegian fish; the POLICY 56 reassessment changes only the reason SAMN23286145 is excluded

**Evidence**  
unrelated.tsv; [DEC11](#dec11); [DEC16](#dec16); [DEC18](#dec18); calls.md "Default cohort"  
Policy 14, 23, 38, 41

<details>
<summary>Earlier decisions · DEC17</summary>

**DEC17** · 2026-12-21 · agent  
All 64 passing wild Norwegian fish are candidates and none needs pruning; the two Canadian fish are not candidates (genome sample; QC failure)

</details>

## DEC1

**Which paper generated the 64 sheet runs of PRJNA1218516?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA1218516

P1 (Horaud et al. 2025, Ecology and Evolution), link data_availability

**Rationale**  
The data statement names PRJNA1218516; all 64 fish match P1 Table S1 by name and Table S2 by read count

**Evidence**  
P1 (Data Availability Statement, Methods 2.1 and 2.3, Tables S1 and S2); D1; D9  
Policy 2

## DEC3

**Which paper generated sheet run SRR17386253 of the Memorial University genome fish (PRJNA781657)?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMN23286145

none found; link none

**Rationale**  
No publication in the BioProject; GenBank assembly record cites an unpublished genome; searches by accession, assembly, isolate and authors found only unrelated papers (P5, P6)

**Evidence**  
D3; D6; D9; P5; P6; search/cyclopterus-lumpus/searches.tsv  
Policy 2

## DEC13

**Do the record coordinates of the VGP reference fish give its origin?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMN12629502

No: they are the coordinates of Dalhousie University, Halifax, the biomaterial provider. Location kept at Canada (Atlantic Ocean) from geo_loc_name (record), coordinates empty, explained in location_notes

**Rationale**  
Record lat lon equals the Dalhousie University point; the paper places the fish at the OSC in St. John's

**Evidence**  
BioSample SAMN12629502; D10; P3 Methods 2.2  
Policy 9

## DEC14

**What coordinates describe the Horaud et al. fish?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA1218516

The paper's sampling-site coordinates for each spawning ground (Namdal 64.5102, 10.7708; Sørøya 70.6619, 22.0002), location_basis paper, noted as site points

**Rationale**  
P1 Table 1 gives one point per spawning ground; each fish is matched to its ground by P1 Table S1 and the record geo_loc_name

**Evidence**  
P1 Table 1, Table S1; BioSamples  
Policy 9
