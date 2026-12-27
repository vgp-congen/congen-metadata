# *Catharus ustulatus* · Review decisions

Prepared by AI review agents on 2026-12-27 · **Reviewed by Tim on 2026-12-27** · [Summary](README.md)

**15 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC19](#dec19) | Duplicates | Are the 2015 genome bird and PRJNA979932 KF01K01 the same animal, and which sample is kept? | settled |
| [DEC1](#dec1) | Data type | Are the four PRJNA275819 population samples pools of several birds? | settled |
| [DEC3](#dec3) | Data type | Which library type do the sheet runs of the 2015 genome bird use? | settled |
| [DEC4](#dec4) | Data type | Are the reference bird's sheet runs 10x linked reads? | settled |
| [DEC14](#dec14) | Sample type | Which wild passing birds form the default cohort, and should hybrid-zone birds stay in it? | settled |
| [DEC2](#dec2) | Other | What kind of data are the two PRJNA321499 lane samples? | settled |
| [DEC5](#dec5) | Relatedness | How do relationships read in this cohort and which can be resolved? | settled |
| [DEC7](#dec7) | Other | Are the current genotypes of KF08K03 usable for ordinary population genomics? | settled |
| [DEC8](#dec8) | Other | Are the current genotypes of KF16K01 and KF14K01 usable without further checks? | settled |
| [DEC9](#dec9) | Other | Do the weaker homozygote-read signals in KF09K01 and LF09K01 affect use? | settled |
| [DEC10](#dec10) | Other | Where did the birds recorded as "Canada: Washington" or "Canada: Alaska" come from? | settled |
| [DEC15](#dec15) | Other | Which biological populations can be assigned? | settled |
| [DEC17](#dec17) | Other | What provenance can be given for PRJNA979932 birds without record localities? | settled |
| [DEC16](#dec16) | Metadata | Which paper generated the PRJNA1024534 sheet runs? | settled |
| [DEC18](#dec18) | Metadata | Which papers generated the two runs of SAMN42203754? | settled |

## DEC19

**Are the 2015 genome bird and PRJNA979932 KF01K01 the same animal, and which sample is kept?**

Duplicates · Settled by Tim (human) · 2026-12-27 · Affects SAMN03353681; SAMN35616344

Same genome, records match. Keep SAMN03353681 (mate-pair libraries) for broader usable coverage. SAMN35616344 fails as its duplicate.

**Rationale**  
Matching band ID and high-confidence genetic identity. SPEC 7.4 depth exception after comparing shared calls, chromosome coverage and retention among peers.

**Evidence**  
pairs.tsv and calls.md, KF01K01 comparison. kinship/samples_stats.tsv, kinship/pairs_stats.tsv and kinship/chromosome_stats.tsv. P1 Methods and Table S1, P6 SWTH_trait_data.  
Policy 13, 22, 34

<details>
<summary>Earlier decisions · DEC6</summary>

**DEC6** · 2026-12-21 · agent  
Same genome, records match (band ID KF01K01, male, Vancouver): keep SAMN35616344 (higher depth); SAMN03353681 fails as its duplicate.

</details>

## DEC1

**Are the four PRJNA275819 population samples pools of several birds?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN03353677-SAMN03353680

pool_seq = yes for all four: each is DNA pooled from 10 males of one population; they fail QC as pools and are excluded from kinship.

**Rationale**  
P1 Methods states 10 males per pool and describes the pooling

**Evidence**  
P1 (Methods, Table S1); BioSample description "wgs of pool"; BioProject PRJNA275819 description; D1  
Policy 31

## DEC3

**Which library type do the sheet runs of the 2015 genome bird use?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN03353681

WGS: mate pair: both sheet runs are the 2-kb and 4-kb mate-pair libraries (read counts equal P1 Table S1); the fragment library run SRR1812116 is not on the sheet.

**Rationale**  
library names and read counts match P1 Table S1

**Evidence**  
P1 (Methods, Table S1); runs.tsv; D1  
Policy 11

## DEC4

**Are the reference bird's sheet runs 10x linked reads?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN12618602

WGS: 10x: both experiment titles read "whole genome sequencing with 10X linked reads".

**Rationale**  
experiment records of both runs

**Evidence**  
D3; D4; runs.tsv LibraryName bCatUst1_10X_2, bCatUst1_10X_3  
Policy 11

## DEC14

**Which wild passing birds form the default cohort, and should hybrid-zone birds stay in it?**

Sample type · Settled by an agent · 2026-12-21 · Affects PRJNA979932; PRJNA1024534; SAMN21302709; SAMN21302710; SAMN42203754

All 33 candidates: no first-degree relatives or extended families are supported ([DEC5](#dec5)). Hybrid-zone birds stay in with the note "hybrid zone": they are admixed between subspecies groups of one species, which carries no restriction. Excluded from candidacy: the reference bird SAMN12618602 and the two DNA quality concerns.

**Rationale**  
no separate links; within-species admixture

**Evidence**  
unrelated.tsv; pairs.tsv; [DEC5](#dec5); [DEC8](#dec8); P3; P6  
Policy 14, 28, 41

## DEC2

**What kind of data are the two PRJNA321499 lane samples?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN04998769; SAMN04998770

non-WGS: RAD/GBS and pool_seq = yes: each sample is a whole GBS lane of many birds, recorded as pooled; both fail QC (also by depth and missingness).

**Rationale**  
BioSample and run names, P2 data statement

**Evidence**  
P2 (Results, Accession numbers); BioSamples (age and sex "pooled"); runs.tsv LibraryName  
Policy 31

## DEC5

**How do relationships read in this cohort and which can be resolved?**

Relatedness · Settled by an agent · 2026-12-21 · Affects species

One same-genome pair (SAMN03353681 and SAMN35616344: filtered KING 0.4865, 0 opposite homozygotes in 10,634 joint sites) stands apart; every other pair has filtered KING at most 0.0604 against a cohort median of -0.076, so no first- or second-degree relative is supported. Coastal-inland structure lowers between-group KING; three high-depth birds with allele-balance artefacts (KF08K03, KF16K01, KF14K01) have raised KING rows and supply several of the highest background pairs. Low-coverage hybrid juveniles (3-9x) have few filtered calls, so distant relationships among them cannot be resolved.

**Rationale**  
kinship calibration

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/whole/; calls.md (Kinship)  
Policy 25, 34

## DEC7

**Are the current genotypes of KF08K03 usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN35616346

Fail by judgement: widespread allele-balance distortion with about 20% excess heterozygotes remaining after standard filters, other-allele reads at homozygotes rising with population frequency, and a raised kinship row; admixture does not explain it. Cause not established.

**Rationale**  
compelling widespread genotype distortion after checks

**Evidence**  
kinship/samples_stats.tsv; kinship/hom_bins.tsv; kinship/het_hist.tsv; kinship/chromosome_stats.tsv; qc_report.tsv; P6 SWTH_trait_data; calls.md (DNA quality)  
Policy 23, 47

## DEC8

**Are the current genotypes of KF16K01 and KF14K01 usable without further checks?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN35616348; SAMN35616351

Pass with concern for both: the same allele-balance and homozygote-read signature as KF08K03 (strong in KF16K01, moderate in KF14K01) with raised kinship rows; KF16K01's excess heterozygosity is partly compatible with its admixture. Check a read-based contamination estimate on the BAMs; withheld from the default cohort.

**Rationale**  
credible unresolved risk with corroboration

**Evidence**  
kinship/samples_stats.tsv; kinship/hom_bins.tsv; kinship/het_hist.tsv; kinship/chromosome_stats.tsv; qc_report.tsv; P6 SWTH_trait_data; calls.md (DNA quality)  
Policy 23, 47

## DEC9

**Do the weaker homozygote-read signals in KF09K01 and LF09K01 affect use?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN35616347; SAMN35616355

Pass with a DNA quality note: other-allele reads at homozygotes rise with population frequency, but filtered heterozygosity and kinship rows are ordinary. Other high-depth birds pass.

**Rationale**  
informational finding only

**Evidence**  
kinship/samples_stats.tsv; kinship/hom_bins.tsv; kinship/het_hist.tsv; calls.md (DNA quality)  
Policy 23, 39, 47

## DEC10

**Where did the birds recorded as "Canada: Washington" or "Canada: Alaska" come from?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN37694567; SAMN37694572; SAMN37694577; SAMN37694578; SAMN37694642; SAMN37694654; SAMN35616143

USA: Washington and USA: Alaska with the record coordinates (P6 lists each bird in that population; P3 places Cle Elum and Hyder in the USA); BF24H02 (no record locality) takes P6 coordinates at Hyder, Alaska.

**Rationale**  
record country is an entry error; paper rows agree with coordinates

**Evidence**  
BioSamples geo_loc_name and lat_lon; P6 Table S1 and SWTH_trait_data; P3 Methods  
Policy 9

## DEC15

**Which biological populations can be assigned?**

Other · Settled by an agent · 2026-12-21 · Affects coastal subspecies group; inland subspecies group; Coast Mountains hybrid zone (admixed)

Three: coastal subspecies group, inland subspecies group, and the Coast Mountains hybrid zone (admixed, defined by sampling); GBS lanes unassigned.

**Rationale**  
published subspecies groups and PC1 structure

**Evidence**  
P1; P3; P6; P7; pca/pca.tsv; populations.tsv  
Policy 42

## DEC17

**What provenance can be given for PRJNA979932 birds without record localities?**

Other · Settled by an agent · 2026-12-23 · Affects SAMN35616070; SAMN35616229; SAMN35616267; SAMN35616268; SAMN35616269; SAMN35616303; SAMN35616306; SAMN35616311; SAMN35616313; SAMN35616316; SAMN35616355

Juveniles: Canada: British Columbia, Pemberton, with P4 Table S1 release coordinates (tagging site; natal site unknown). LF09K01: Canada: British Columbia, Hope, with P4 Table S1 coordinates. Parental adults and LF11K02 keep P6 release sites and coordinates (unchanged).

**Rationale**  
per-bird release site in the paper table

**Evidence**  
P4 Table S1 and Methods; P3 Methods and sd03; P6 SWTH_trait_data and Table S1  
Policy 9

<details>
<summary>Earlier decisions · DEC11</summary>

**DEC11** · 2026-12-21 · agent  
Juveniles: Canada: British Columbia (P3 tagged juveniles only at Pemberton, Tatlayoko and Bella Coola), no coordinates. Parental adults and LF11K02: P6 release sites and coordinates. LF09K01: no place (tagging sites span three jurisdictions).

</details>

## DEC16

**Which paper generated the PRJNA1024534 sheet runs?**

Metadata · Settled by an agent · 2026-12-23 · Affects PRJNA1024534

P4 (Blain et al. 2024): its data statement names the project, the BioProject description is the P4 abstract, and P4 Table S1 lists all 17 sheet birds under PRJNA1024534 (including the Washington birds bird_Y and bird_Z_plus), so per-bird membership is now checked.

**Rationale**  
data statement plus per-bird table

**Evidence**  
P4 (Data availability statement, Table S1); P6 Table S1; BioProject PRJNA1024534  
Policy 2

<details>
<summary>Earlier decisions · DEC12</summary>

**DEC12** · 2026-12-21 · agent  
P4 (Blain et al. 2024), by its data statement and the BioProject description (the P4 abstract); P4 Table S1 not obtained, so per-bird membership is unchecked and some Washington birds may have been added for P6.

</details>

## DEC18

**Which papers generated the two runs of SAMN42203754?**

Metadata · Settled by an agent · 2026-12-23 · Affects SAMN42203754

Both runs are P10 (Pegan et al. 2025): its data statement names PRJNA1130443; SRR29663737 (HiSeq 4000) matches the Dataset S1 yield, and SRR32479977 (NovaSeq X) is the high-coverage genome of specimen 72718 listed in Extended Data Table 2 (9.93x), resequenced from the leftover library.

**Rationale**  
data statement plus per-specimen table

**Evidence**  
P10 (Data availability, Methods, Extended Data Table 2); P11 Dataset S1; P12 Data S1; runs.tsv  
Policy 2

<details>
<summary>Earlier decisions · DEC13</summary>

**DEC13** · 2026-12-21 · agent  
SRR29663737 (HiSeq 4000): P10 (Pegan et al. 2025) via the BioProject link to its preprint and the matching Dataset S1 yield. SRR32479977 (NovaSeq X): no source found.

</details>
