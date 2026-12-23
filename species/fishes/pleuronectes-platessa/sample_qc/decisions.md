# *Pleuronectes platessa* · Review decisions

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

**12 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC5](#dec5) | QC or identity | What biological provenance is supported for each sample? | settled |
| [DEC8](#dec8) | QC or identity | Does the highest allele-balance shift in the cohort make SAMEA6519843 a DNA quality concern? | settled |
| [DEC9](#dec9) | QC or identity | How should kinship be read in this species (calibration)? | settled |
| [DEC11](#dec11) | QC or identity | Which biological populations are supported? | settled |
| [DEC12](#dec12) | QC or identity | Which fish form the default cohort, pruned for close relatives? | settled |
| [DEC3](#dec3) | Other | Where did the 13 continental-shelf fish come from? | settled |
| [DEC4](#dec4) | Other | Where did the 9 Iceland fish come from? | settled |
| [DEC6](#dec6) | Other | Is SAMEA6517822, the "reference individual" in its BioSample title, the genome sample of the mapped assembly? | settled |
| [DEC10](#dec10) | Other | What are the 30 lead pairs? | settled |
| [DEC1](#dec1) | Metadata | Which paper generated the 21 sheet samples of PRJEB36564? | settled |
| [DEC2](#dec2) | Metadata | Which paper generated the two sheet runs of PRJEB36560? | settled |
| [DEC7](#dec7) | Metadata | Are the genotypes of SAMEA6519833 (Sample_30) usable, given its read-filtering loss, low mapping in the source and pipeline F 0.29? | settled |

## DEC5

**What biological provenance is supported for each sample?**

QC or identity · Settled by an agent · 2026-12-22 · Affects species

Shelf fish: BioSample coordinates and basin name (record), identical to P1 Table S1. Iceland fish: country only (record); no site or coordinates exist in the record or the paper

**Rationale**  
Direct record statements of the capture point, corroborated by the source table; coordinates checked to lie at sea in the named basin

**Evidence**  
BioSample geographic location fields; P1 Table S1  
Policy 9

## DEC8

**Does the highest allele-balance shift in the cohort make SAMEA6519843 a DNA quality concern?**

QC or identity · Settled by an agent · 2026-12-22 · Affects SAMEA6519843

Pass, no note

**Rationale**  
The shift is modest (0.063 vs 0.040-0.048 in North Sea peers) and uniform across partners; the mixed-DNA predictions (other-allele reads at homozygotes, heterozygote excess against peers, partner specificity) are not met and no chromosome drives it; independent reviewer agreed (pass, a note at most)

**Evidence**  
kinship/samples_stats.tsv, pairs_stats.tsv, chromosome_stats.tsv, qc_comparisons.tsv; calls.md DNA quality  
Policy 23, 47

## DEC9

**How should kinship be read in this species (calibration)?**

QC or identity · Settled by an agent · 2026-12-22 · Affects species

No pair in the cohort reaches a first- or second-degree level: filtered KING tops out at 0.032 (SAMEA6519835-SAMEA6519843) with IBS0 at least 0.0226; structure lowers Iceland-shelf pairs (median -0.053) against within-group pairs (-0.020 Iceland, -0.005 shelf); SAMEA6519843 and to a lesser degree SAMEA6519835 and SAMEA6519828 have mildly raised rows; every sample has 21 scorable partners; no documented links

**Rationale**  
Inspection of kinship.html and the full pair tables on both panels, depth sensitivity (dp6, dp10), transversions and a shelf-only background

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/whole/pairs_stats.tsv; calls.md Kinship  
Policy 25, 34

## DEC11

**Which biological populations are supported?**

QC or identity · Settled by an agent · 2026-12-22 · Affects species

Two: Iceland (9 fish) and Continental shelf (North Sea to Baltic, 13 fish, including the P1 assembly individual)

**Rationale**  
P1 separates all Iceland fish from the shelf by PCA, ADMIXTURE (k = 2) and FST 0.02 and finds no clear North Sea-Baltic split; our PCA agrees, and the within-shelf PC2 follows depth, not place

**Evidence**  
P1 (Results); P3; pca/pca.tsv; populations.tsv; calls.md Populations  
Policy 42

## DEC12

**Which fish form the default cohort, pruned for close relatives?**

QC or identity · Settled by an agent · 2026-12-22 · Affects species

All 22: every sample passes QC, is wild, is not the mapped genome individual or its parent, and has no separate link; no reviewed changes (no selection.tsv)

**Rationale**  
No close relatives, duplicates, concerns, hybrids or divergent fish; SAMEA6517822 is another assembly's individual and stays eligible ([DEC6](#dec6))

**Evidence**  
unrelated.tsv; [DEC6](#dec6); [DEC9](#dec9); [DEC10](#dec10)  
Policy 14, 41

## DEC3

**Where did the 13 continental-shelf fish come from?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA6517822; SAMEA6519818; SAMEA6519822; SAMEA6519827; SAMEA6519828; SAMEA6519829; SAMEA6519833; SAMEA6519835; SAMEA6519836; SAMEA6519839; SAMEA6519841; SAMEA6519843; SAMEA6519853

wild (type_basis paper)

**Rationale**  
Adult fish caught at sea on scientific surveys or by commercial fishing, each matched to a Table S1 row with date, site, length and maturity; plaice is a capture-fishery species and no source suggests farming, hatchery or release; independent reviewer agreed

**Evidence**  
P1 (Sampling and sequencing, Table S1); calls.md Sample type  
Policy 19, 49

## DEC4

**Where did the 9 Iceland fish come from?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA6519857; SAMEA6519858; SAMEA6519860-SAMEA6519866

wild (type_basis paper)

**Rationale**  
P1 includes them as a sample of the natural Icelandic population known to be divergent from shelf plaice and analyses them as that population; adult fish with length, sex and maturity recorded; capture method unstated but no source suggests captivity, farming or release; independent reviewer agreed

**Evidence**  
P1 (Sampling and sequencing, Results, Table S1); calls.md Sample type  
Policy 19

## DEC6

**Is SAMEA6517822, the "reference individual" in its BioSample title, the genome sample of the mapped assembly?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA6517822

No. It is the individual of the Weist et al. 2022 draft assembly; the mapped assembly GCA_947347685.1 was built from DToL specimen SAMEA13853390. It gets a plain note, no genome-sample note, and stays a default-cohort candidate

**Rationale**  
Different specimen, assembly and project (Belt Sea 2016 vs Looe Ground, Cornwall 2021); KING with every sheet sample at or below 0.005

**Evidence**  
P1 (Sequencing and de novo assembly of a reference genome, Table S1); P2; reference_biosample.tsv; kinship/pairs_stats.tsv  
Policy 38

## DEC10

**What are the 30 lead pairs?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA6517822; SAMEA6519818; SAMEA6519822; SAMEA6519827; SAMEA6519828; SAMEA6519829; SAMEA6519833; SAMEA6519835; SAMEA6519836; SAMEA6519839; SAMEA6519841; SAMEA6519843; SAMEA6519853; SAMEA6519857; SAMEA6519858; SAMEA6519860; SAMEA6519861; SAMEA6519862; SAMEA6519863; SAMEA6519864; SAMEA6519865; SAMEA6519866

All unrelated or distant, keep both, no cohort effect; SAMEA6519835-SAMEA6519843 at moderate confidence (a distant tie or a shared technical similarity cannot be excluded)

**Rationale**  
Every lead is far below first- or second-degree values under the calibration; no identity question arises

**Evidence**  
pairs.tsv; [DEC9](#dec9)  
Policy 25, 41

## DEC1

**Which paper generated the 21 sheet samples of PRJEB36564?**

Metadata · Settled by an agent · 2026-12-22 · Affects PRJEB36564

P1 (Weist et al. 2022), link data_availability

**Rationale**  
Data statement names umbrella PRJEB36682; ENA confirms PRJEB36564 is its child; Table S1 lists every sheet sample by name and ERS accession; methods and per-sample depth match

**Evidence**  
P1 (Data availability statement, Sampling and sequencing, Table S1, Table S5); D1; D3; papers_notes.md  
Policy 2

## DEC2

**Which paper generated the two sheet runs of PRJEB36560?**

Metadata · Settled by an agent · 2026-12-22 · Affects SAMEA6517822

P1 (Weist et al. 2022), link data_availability

**Rationale**  
Same umbrella data statement; Table S1 lists the assembly individual Pp450_416 with its ERS accession; the 550 bp PCR-free 2x250 HiSeq 2500 library and 73 Gb yield match the runs

**Evidence**  
P1 (Data availability statement, Sequencing and de novo assembly of a reference genome, Results, Table S1); D2; D3  
Policy 2

## DEC7

**Are the genotypes of SAMEA6519833 (Sample_30) usable, given its read-filtering loss, low mapping in the source and pipeline F 0.29?**

Metadata · Settled by an agent · 2026-12-22 · Affects SAMEA6519833

Pass with a DNA quality note (no concern)

**Rationale**  
A quarter of reads were lost to filtering and the authors mapped only 79%, but retained reads map normally; pipeline F is depth-driven dropout (filtered F 0.015); allele balance, homozygote other-allele reads and the substitution spectrum are ordinary; few filtered calls limit the tests; independent reviewer agreed

**Evidence**  
qc_report.tsv; P1 Table S5; kinship/samples_stats.tsv, substitutions.tsv, qc_comparisons.tsv; calls.md DNA quality  
Policy 23, 39, 47
