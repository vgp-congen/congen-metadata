# *Geothlypis trichas* · Review decisions

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

**11 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC2](#dec2) | Data type | Are the eight 2021 PRJNA734331 WGS samples pools of several birds? | settled |
| [DEC3](#dec3) | Data type | Are the five 2024 PRJNA734331 BAM submissions pools of several birds? | settled |
| [DEC10](#dec10) | Sample type | Which passing wild individuals form the default cohort? | settled |
| [DEC4](#dec4) | Other | What kind of WGS are the nine sheet runs of the reference individual, and does its reviewer fail count? | settled |
| [DEC5](#dec5) | Other | Is the reference DNA usable for ordinary population genomics? | settled |
| [DEC6](#dec6) | Other | Where was the reference female collected? | settled |
| [DEC7](#dec7) | Other | What is the origin of the 11 migration-study birds? | settled |
| [DEC11](#dec11) | Other | Which broad populations are supported? | settled |
| [DEC12](#dec12) | Relatedness | How do relationships calibrate in this cohort, and can relatives be resolved? | settled |
| [DEC9](#dec9) | Metadata | Which paper generated the 11 sheet birds of PRJNA1424374? | settled |
| [DEC13](#dec13) | Metadata | Which paper generated the five 2024 PRJNA734331 BAM submissions? | settled |

## DEC2

**Are the eight 2021 PRJNA734331 WGS samples pools of several birds?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN19678190-SAMN19678197

pool_seq = yes for all eight: each is DNA pooled from 35-47 wild males of one population and ornament class; they fail QC as pools and are excluded from kinship.

**Rationale**  
P1 methods describe eight pools; ENA experiment titles say Pool-seq

**Evidence**  
P1 (Data availability); P2 (SI Appendix, DNA extraction and pooled sequencing; Table S1); D2 experiment titles  
Policy 31

## DEC3

**Are the five 2024 PRJNA734331 BAM submissions pools of several birds?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN43438091; SAMN43438092; SAMN43438094; SAMN43438095; SAMN43438096

pool_seq = yes for all five: each record describes one alignment of 36-40 pooled birds; they fail QC as pools and are excluded from kinship.

**Rationale**  
BioSample titles and ENA experiment titles state the pooling; P3 methods not obtained

**Evidence**  
biosamples.tsv titles; D2 experiment titles  
Policy 31

## DEC10

**Which passing wild individuals form the default cohort?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMN55383022; SAMN55383031; SAMN55383032; SAMN55383037; SAMN55383039; SAMN55383042; SAMN55383043; SAMN55383044; SAMN55383046; SAMN55383075; SAMN55383117; SAMN12631222

All 11 PRJNA1424374 birds: no close relatives, no DNA quality concerns, no flags. bGeoTri1 is excluded as the genome sample; the 13 pools fail. Nine western and two eastern birds, so eastern ancestry is thinly represented.

**Rationale**  
derive.py result reviewed against [DEC1](#dec1) and [DEC5](#dec5)

**Evidence**  
unrelated.tsv; [DEC1](#dec1); [DEC5](#dec5)  
Policy 14, 38, 41

## DEC4

**What kind of WGS are the nine sheet runs of the reference individual, and does its reviewer fail count?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN12631222

data_type = WGS: 10x (note 10x): all nine sheet runs are 10x linked-read libraries. Under the 10x exception REV1's fail ("abnormal missing by depth") is not counted and REV2's flag counts only for its PCA clause, so criterion 3 is not met and the sample passes QC (below bar: PCA outlier; flag: PCA outlier).

**Rationale**  
SRA experiment titles "whole genome sequencing with 10X linked reads" for every sheet run; independent reviewer agreed

**Evidence**  
D4; D1 experiment titles; runs.tsv library names; reviews.json  
Policy 11, 32

## DEC5

**Is the reference DNA usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN12631222

Pass with a DNA quality note: the 10x data show more allele-imbalanced heterozygotes than the conventional WGS birds (ab_mid_def 0.085, the cohort maximum; ab_low_tail 0.037) on few sites, a broad rather than partner-specific shift, heterozygosity in line with the eastern birds and no damage signal. Not a concern: the departures are modest, uncorroborated by excess heterozygosity, hom_mixed or transitions, and plausibly protocol effects that one 10x sample cannot calibrate. Independent reviewer agreed. It stays out of the default cohort as the genome sample (POLICY 38).

**Rationale**  
allele-balance and heterozygosity diagnostics against eastern peers, low-depth birds and the cohort

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/substitutions.tsv; calls.md DNA quality  
Policy 23, 47, 39

## DEC6

**Where was the reference female collected?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN12631222

USA: Wisconsin, Saukville (UW-Milwaukee Field Station), 43.3833, -88.0167: the record coordinates 43.23 N 88.01 W are the field station's 43°23'N 88°01'W written as decimal degrees; corrected by judgement.

**Rationale**  
record digits equal P1's study-site degrees and minutes; P1 says the reference female came from the WI study site; the 2013 date fits the field-station years

**Evidence**  
BioSample SAMN12631222 lat lon; P2 (SI Appendix); BioSample SAMN43438095 lat_lon  
Policy 9

## DEC7

**What is the origin of the 11 migration-study birds?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN55383022; SAMN55383031; SAMN55383032; SAMN55383037; SAMN55383039; SAMN55383042; SAMN55383043; SAMN55383044; SAMN55383046; SAMN55383075; SAMN55383117

sample_type = wild (basis paper) for all 11: P4 sampled breeding populations at 22 localities and lists each ID by locality in Table S1; no source suggests captivity. Independent reviewer agreed.

**Rationale**  
P4 sampling description and Table S1 match each record

**Evidence**  
P4 (Methods, Sampling and DNA extraction); P5 (Table S1); biosamples.tsv  
Policy 19

## DEC11

**Which broad populations are supported?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN55383022; SAMN55383031; SAMN55383032; SAMN55383037; SAMN55383039; SAMN55383042; SAMN55383043; SAMN55383044; SAMN55383046; SAMN55383075; SAMN55383117; SAMN12631222

Two: West (nine western breeding birds of P4) and East (two eastern P4 birds plus the Wisconsin reference, by extrapolation), following P4's primary East-West division of polyphyletic origin, which the kinship cohort reproduces.

**Rationale**  
P4 population structure results; primary-panel KING and report PCA

**Evidence**  
P4 (Results, Population structure; Discussion); P5 (Table S1); kinship/pairs_stats.tsv; pca/pca.tsv  
Policy 42

## DEC12

**How do relationships calibrate in this cohort, and can relatives be resolved?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN12631222; SAMN55383022; SAMN55383031; SAMN55383032; SAMN55383037; SAMN55383039; SAMN55383042; SAMN55383043; SAMN55383044; SAMN55383046; SAMN55383075; SAMN55383117

No pair is related: filtered KING tops out at 0.0057 and every pair has 354 or more opposite homozygotes. The distribution splits by East-West ancestry (within West median -0.045, within East -0.027, East-West -0.53), and same-locality pairs head the western list as expected from locality structure. No whole-row shifts beyond ancestry; relationships to second degree are resolvable at 13521-58769 joint sites. The 13 pools are outside the cohort. Supersedes [DEC1](#dec1) only to list the 12 cohort individuals in affects instead of the whole species (the pools are outside the cohort).

**Rationale**  
primary-panel KING, IBS0 and heterozygote sharing at three depth settings; whole panel agrees

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/whole/pairs_stats.tsv; kinship/samples_stats.tsv; P5 Table S1  
Policy 25, 34

<details>
<summary>Earlier decisions · DEC1</summary>

**DEC1** · 2026-12-22 · agent  
No pair is related: filtered KING tops out at 0.0057 and every pair has 354 or more opposite homozygotes. The distribution splits by East-West ancestry (within West median -0.045, within East -0.027, East-West -0.53), and same-locality pairs head the western list as expected from locality structure. No whole-row shifts beyond ancestry; relationships to second degree are resolvable at 13521-58769 joint sites. The 13 pools are outside the cohort.

</details>

## DEC9

**Which paper generated the 11 sheet birds of PRJNA1424374?**

Metadata · Settled by an agent · 2026-12-22 · Affects PRJNA1424374

P4 (Zamudio-Beltrán et al. 2024 Evolution Letters), link sample_match, high confidence: the project description summarises P4, its grants are P4's, and all 11 IDs appear in P4 Table S1 with matching localities and phenotypes; P4's data statement names only Dryad.

**Rationale**  
IDs, localities, grants, methods and project-wide yields match

**Evidence**  
P4; P5 (Table S1); D3; D6  
Policy 2

## DEC13

**Which paper generated the five 2024 PRJNA734331 BAM submissions?**

Metadata · Settled by an agent · 2026-12-22 · Affects SAMN43438091; SAMN43438092; SAMN43438094; SAMN43438095; SAMN43438096

P3 (Dunn et al. 2024 Molecular Ecology), link sample_match, moderate confidence: same group, release a week before P3, P3's Dryad data include pool-seq VCFs, and P3 studies NY versus WI and east versus west of the Appalachians. P3 not obtained; its methods would confirm. Supersedes [DEC8](#dec8) only to name the five samples in affects instead of the whole BioProject.

**Rationale**  
authorship, timing, Dryad file list and abstract agree; full text unavailable

**Evidence**  
D2; D7; P3 (Abstract); runs.tsv CenterName and ReleaseDate  
Policy 2, 12

<details>
<summary>Earlier decisions · DEC8</summary>

**DEC8** · 2026-12-22 · agent  
P3 (Dunn et al. 2024 Molecular Ecology), link sample_match, moderate confidence: same group, release a week before P3, P3's Dryad data include pool-seq VCFs, and P3 studies NY versus WI and east versus west of the Appalachians. P3 not obtained; its methods would confirm.

</details>
