# *Tautogolabrus adspersus* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

**12 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC6](#dec6) | Duplicates | How do kinship statistics calibrate in this species, and which pairs are related or duplicated? | settled |
| [DEC9](#dec9) | QC or identity | Do BVA2019-5 and RKHU2019_17 need more than an informational DNA quality note? | settled |
| [DEC2](#dec2) | Other | Where were the sequenced fish born? | settled |
| [DEC3](#dec3) | Other | What is each fish's biological provenance? | settled |
| [DEC4](#dec4) | Other | Which site does the label TTUK2012-3-216-1 denote? | settled |
| [DEC5](#dec5) | Other | Are the samples individual whole-genome shotgun data? | settled |
| [DEC7](#dec7) | Other | Are the genotypes of ARN2019_14, RKHM2019_14 and ARN2019_18 usable for ordinary population genomics? | settled |
| [DEC8](#dec8) | Other | Are the genotypes of WHI2019_24 and RKHM2019_21 usable for ordinary population genomics? | settled |
| [DEC10](#dec10) | Relatedness | Can the Tuckerton larvae and ALD2019-28 be assessed for kinship, and does the Tuckerton mapping anomaly change any call? | settled |
| [DEC11](#dec11) | Other | Is the genome individual (fTauAds1, collected at Alderney Landing on 2019-08-12) among the sheet fish? | settled |
| [DEC12](#dec12) | Other | Which biological populations should the fish be assigned to? | settled |
| [DEC1](#dec1) | Metadata | Which paper generated the PRJNA982083 runs on the sheet? | settled |

## DEC6

**How do kinship statistics calibrate in this species, and which pairs are related or duplicated?**

Duplicates · Settled by an agent · 2026-12-21 · Affects PRJNA982083

No first- or second-degree relatives or duplicate genomes among Atlantic Canada fish: the 7875 pairs of passing fish without a DNA quality concern reach filtered KING 0.028 at most (99th percentile 0.011, median -0.017; IBS0 at least 0.027 on at least 10939 joint sites); the 168 leads come from whole-row shifts of SAMN35437291 and SAMN35437851 (excess unbalanced heterozygotes) or from TUK and ALD2019-28 estimates on too few sites; no separate links, so the default cohort loses no fish to kinship

**Rationale**  
Filtered KING-IBS0 distribution of Atlantic Canada pairs, both panels, depth sensitivity; P2 found no duplicates beyond two unnamed ALD fish

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/whole/; P2:Results  
Policy 25, 34, 41

## DEC9

**Do BVA2019-5 and RKHU2019_17 need more than an informational DNA quality note?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMN35437451; SAMN35437879

Pass with notes: BVA2019-5 has the highest allele-balance tails at its depth, RKHU2019_17 low-level other-allele reads at homozygous sites; genotypes, F and kinship ordinary in both

**Rationale**  
Single indicators without corroboration from heterozygosity or sharing with other fish

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; calls.md (DNA quality)  
Policy 23, 39, 47

## DEC2

**Where were the sequenced fish born?**

Other · Settled by an agent · 2026-12-21 · Affects PRJNA982083

wild (paper) for all 150: Atlantic Canada fish caught by angling and traps in 2019, Tuckerton fish caught as pelagic larvae in 2012

**Rationale**  
P2 describes field sampling of natural populations and calls all 805 analysed fish wild; no hatchery, farmed or captive fish described

**Evidence**  
P2:Sample and tissue collection; P2:Results; R:strain  
Policy 19, 6

## DEC3

**What is each fish's biological provenance?**

Other · Settled by an agent · 2026-12-21 · Affects PRJNA982083

The P2 Table 1 site and site coordinates matched by the site code in the BioSample name; sub-codes PICU, RKHM/RKHU, RODM/RODU and VALF/VALM belong to sites PIC, RKH, ROD and VAL; points are site-level

**Rationale**  
BioSample names carry the Table 1 site IDs; ENA counts per sub-code sum to the Table 1 site counts; the records have no locality fields; all site points checked against the named places

**Evidence**  
P2:Table 1; D1; R:name  
Policy 9

## DEC4

**Which site does the label TTUK2012-3-216-1 denote?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN35437716

Tuckerton, New Jersey (TUK), location_basis judgement

**Rationale**  
TTUK is not a study code; the library sits among the TUK2012 libraries of batch NS.1725.004 and the ENA TUK total exceeds Table 1 by this one alias

**Evidence**  
R:name; D1; P2:Table 1  
Policy 9

## DEC5

**Are the samples individual whole-genome shotgun data?**

Other · Settled by an agent · 2026-12-21 · Affects PRJNA982083

pool_seq no and data_type WGS for all 150

**Rationale**  
P2 extracted DNA per fish and sequenced paired-end WGS on NovaSeq 6000 S4; one individually indexed run per BioSample; no linked-read or mate-pair library

**Evidence**  
P2:Whole genome resequencing; RUN:LibraryStrategy; R:name  
Policy 11, 31

## DEC7

**Are the genotypes of ARN2019_14, RKHM2019_14 and ARN2019_18 usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN35437291; SAMN35437851; SAMN35437295

Fail by judgement: widespread allele-balance distortion with excess heterozygosity

**Rationale**  
Heterozygote excess of 15-40% over depth-matched peers on all 24 chromosomes, both allele-balance tails raised, other-allele reads at homozygous calls rising with allele frequency, sharing raised with every partner; damage, depth, mapping and divergent ancestry do not fit; independent reviewer agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/chromosome_stats.tsv; kinship/het_hist.tsv; kinship/hom_bins.tsv; calls.md (DNA quality)  
Policy 23, 47

## DEC8

**Are the genotypes of WHI2019_24 and RKHM2019_21 usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN35438037; SAMN35437859

Pass with concern: the same pattern as [DEC7](#dec7) at about a fifth of the size; check read-level other-allele fractions at homozygous sites against same-site controls

**Rationale**  
Top of their depth band for allele-balance tails, shift, other-allele reads and kinship with every partner, spread over most chromosomes, while F and heterozygote ratio stay inside the band; material distortion not shown

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/chromosome_stats.tsv; kinship/hom_bins.tsv; calls.md (DNA quality)  
Policy 23, 47

## DEC10

**Can the Tuckerton larvae and ALD2019-28 be assessed for kinship, and does the Tuckerton mapping anomaly change any call?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN35437671; SAMN35437676; SAMN35437677; SAMN35437680; SAMN35437682; SAMN35437683; SAMN35437689; SAMN35437690; SAMN35437693; SAMN35437697; SAMN35437707; SAMN35437708; SAMN35437711; SAMN35437712; SAMN35437714; SAMN35437716; SAMN35437718; SAMN35437261

flag: insufficient kinship information on all 17 TUK fish and ALD2019-28; TUK low mapping (31-40%) and narrow coverage recorded in attention without a diagnosis; no other-species call (no independent identification); all already fail the fixed criteria

**Rationale**  
0-537 filtered calls per TUK fish, at most 72 joint sites among TUK pairs; ALD2019-28 has 178-1049 joint sites; QC failures on depth and missingness stand regardless

**Evidence**  
kinship/samples_stats.tsv; kinship/pairs_stats.tsv; qc_report.tsv; P2:Results  
Policy 14, 25, 27

## DEC11

**Is the genome individual (fTauAds1, collected at Alderney Landing on 2019-08-12) among the sheet fish?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN35437244; SAMN35437246; SAMN35437248; SAMN35437249; SAMN35437253; SAMN35437257; SAMN35437261; SAMN35437265; SAMN35437268; SAMN35437280; SAMN35437281; SAMN35437283

No: no sheet fish has the near-absence of homozygous-ALT calls expected of the reference animal, and no record links one; no genome sample note

**Rationale**  
Lowest filtered hom-ALT rate among sheet fish is 0.062 (median 0.096); the ALD fish range normally

**Evidence**  
kinship/samples_stats.tsv; reference_biosample.tsv; P2:Genome sequencing and assembly  
Policy 38, 46

## DEC12

**Which biological populations should the fish be assigned to?**

Other · Settled by an agent · 2026-12-21 · Affects PRJNA982083

Two: Atlantic Canada (all 133 Canadian fish, with the study's four regional clusters as internal structure) and New Jersey (Tuckerton, 17 larvae)

**Rationale**  
Low genome-wide differentiation among the Canadian clusters (FST 3.2e-3), a PC1 gradient here, pelagic larvae and no evidence of independent histories; NJ published as highly divergent

**Evidence**  
P2:Results; P2:Table S2; P2:Discussion; pca/pca.tsv; populations.tsv  
Policy 42

## DEC1

**Which paper generated the PRJNA982083 runs on the sheet?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA982083

P1 (Nugent et al. 2023, Molecular Ecology), read through its author preprint P2; link bioproject_link

**Rationale**  
The BioProject links P2; its title and description are P1's; P2 describes sampling and NovaSeq sequencing of these fish; site codes and per-site counts match

**Evidence**  
D2; BP(PRJNA982083); D3; P2:Sample and tissue collection; P2:Whole genome resequencing; P2:Table 1; D1  
Policy 2, 12
