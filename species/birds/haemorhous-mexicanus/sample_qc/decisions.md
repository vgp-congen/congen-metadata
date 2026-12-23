# *Haemorhous mexicanus* · Review decisions

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

**10 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC6](#dec6) | Duplicates | Do any pairs show close relatives, distant relatives or duplicates? | settled |
| [DEC7](#dec7) | QC or identity | Is the uneven coverage of CAHO1 a DNA quality problem? | settled |
| [DEC8](#dec8) | QC or identity | Does the wider allele balance of the eight NovaSeq transposase libraries affect sample QC? | settled |
| [DEC3](#dec3) | Other | Is every sample a single bird sequenced by whole-genome shotgun? | settled |
| [DEC4](#dec4) | Other | What is the origin of the sequenced birds? | settled |
| [DEC5](#dec5) | Other | Where was MA_358_H caught, given that the BioSample point and the MCZ specimen record disagree? | settled |
| [DEC9](#dec9) | Other | Does the poor fit of P2 Dataset S1 depths for TX_431 and TX_433 to the run yields indicate a label exchange? | settled |
| [DEC10](#dec10) | Other | Which biological populations do the samples form? | settled |
| [DEC1](#dec1) | Metadata | Which paper generated the 24 house finch runs of PRJNA1077913? | settled |
| [DEC2](#dec2) | Metadata | Which paper generated the 8 house finch WGS runs of PRJNA1101522? | settled |

## DEC6

**Do any pairs show close relatives, distant relatives or duplicates?**

Duplicates · Settled by an agent · 2026-12-21 · Affects species

No: all 37 reviewed leads are unrelated or distant (cohort_effect none). Highest filtered KING 0.034 (GUHO1-GUHO5) at the island IBS0 background; within-population calibration, island and mainland separately

**Rationale**  
filtered KING and IBS0 within each population show no outliers; stable across dp6, dp10, transversions and whole panel; independent reviewer agreed

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/whole/pairs_stats.tsv; calls.md Kinship  
Policy 25, 34, 41

## DEC7

**Is the uneven coverage of CAHO1 a DNA quality problem?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMN39984924

Pass with a DNA quality note: microchromosome depth about 1.4x macrochromosome depth, about a fifth fewer genotypes pass filters than depth-matched peers, raw heterozygote deficit (pipeline F 0.129) removed by standard filters; filtered genotypes ordinary

**Rationale**  
genome-wide coverage bias with ordinary filtered genotypes: informational, not a concern; independent reviewer agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; kinship/qc_comparisons.tsv; individuals.het; calls.md DNA quality  
Policy 23, 39

## DEC8

**Does the wider allele balance of the eight NovaSeq transposase libraries affect sample QC?**

QC or identity · Settled by an agent · 2026-12-21 · Affects PRJNA1101522

No sample-level note, concern or failure: the shift is batch-wide and tight, and filtered heterozygosity, het ratios, homozygous-ALT rates and kinship rows are ordinary; recorded in attention for reanalysis

**Rationale**  
protocol-level difference without genotype consequences; no bird stands out within the batch; independent reviewer agreed

**Evidence**  
kinship/qc_comparisons.tsv; kinship/samples_stats.tsv; P2:SI Appendix, Methods; calls.md DNA quality  
Policy 23, 47

## DEC3

**Is every sample a single bird sequenced by whole-genome shotgun?**

Other · Settled by an agent · 2026-12-21 · Affects species

Yes: pool_seq no and data_type WGS for all 32; P1 platform wording (SE50) differs from SRA (HiSeq 3000 2x150) without changing the data type

**Rationale**  
both papers describe individual whole-genome resequencing; one BioSample and one run per bird

**Evidence**  
P1:Methods, Genome resequencing; P1:Table S1; P2:SI Appendix, Methods; P2:Dataset S1; D2; runs.tsv  
Policy 11, 31

## DEC4

**What is the origin of the sequenced birds?**

Other · Settled by an agent · 2026-12-21 · Affects species

wild for all 32: P1 birds mist-netted, bled and released (California, Sierra Juarez, Guadalupe Island); PRJNA1101522 birds mist-netted (Texas) or cage-trapped (Massachusetts) and vouchered at the MCZ. MA_358_H gets the note introduced population (eastern North America)

**Rationale**  
direct sampling descriptions and specimen records linked by BioSample; no captive alternative; independent reviewer agreed

**Evidence**  
P1:Methods, Study area and fieldwork; P1:Table S1; D1 (MCZ 364426-364440, 365358); P2:Dataset S1; P2:SI Appendix, Results; calls.md Sample type  
Policy 19, 6

## DEC5

**Where was MA_358_H caught, given that the BioSample point and the MCZ specimen record disagree?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN41115030

USA: Massachusetts, Concord at 42.4751, -71.3988 from the specimen record; the BioSample and Dataset S1 point (42.3751, -71.0963) is the Somerville capture site of another bird (MCZ 365346) used for all P2 Massachusetts birds

**Rationale**  
specimen-specific record linked to this BioSample outweighs a point shared across birds caught at three different addresses

**Evidence**  
D1 (MCZ 365358, 365346, 364307); P2:Dataset S1; biosamples.tsv lat_lon; calls.md Provenance  
Policy 9

## DEC9

**Does the poor fit of P2 Dataset S1 depths for TX_431 and TX_433 to the run yields indicate a label exchange?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN41115023; SAMN41115027

Keep the sheet identities; exchanged paper depths would fit better, but both are adult males netted at the same ranch on consecutive days, so no field used in review changes

**Rationale**  
weak evidence and no consequence for any recorded fact

**Evidence**  
P2:Dataset S1; runs.tsv; D1 (MCZ 364431, 364433); papers_notes.md  
Policy 9

## DEC10

**Which biological populations do the samples form?**

Other · Settled by an agent · 2026-12-21 · Affects species

Three: Guadalupe Island (12), Western mainland native range (California, Sierra Juarez, Texas; 19), Eastern introduced (1); residual structure described in populations.tsv

**Rationale**  
island population distinct on PC1, filtered F and IBS0; mainland continuous with a geographic gradient; eastern introduced population assigned by P2

**Evidence**  
populations.tsv; pca/pca.tsv; P1:Table S1; P2:Dataset S1; P2:SI Appendix, Results  
Policy 42

## DEC1

**Which paper generated the 24 house finch runs of PRJNA1077913?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA1077913

P1 (Recuerda et al. 2024), link data_availability

**Rationale**  
P1 data statement names PRJNA1077913 and the accession range; Table S1 lists the 24 sheet BioSamples

**Evidence**  
P1:Data availability; P1:Table S1; D2; D3  
Policy 2

## DEC2

**Which paper generated the 8 house finch WGS runs of PRJNA1101522?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA1101522

P2 (Fang &amp; Edwards 2024), link data_availability

**Rationale**  
P2 data statement names PRJNA1101522; SI and Dataset S1 list the nine WGS birds by MCZ voucher, eight on the sheet

**Evidence**  
P2:Data availability; P2:SI Appendix, Methods; P2:Dataset S1; D1; D2  
Policy 2
