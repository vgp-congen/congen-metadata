# *Zosterops lateralis* · Review decisions

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

**11 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC3](#dec3) | Data type | Are these individual whole-genome libraries, and was any DNA pooled? | settled |
| [DEC8](#dec8) | QC or identity | Does the DNA quality review (damage screen, allele balance, heterozygosity, transversion sensitivity) give any bird a concern or failure? | settled |
| [DEC13](#dec13) | QC or identity | Is SE526's coverage pattern a DNA quality problem? | settled |
| [DEC1](#dec1) | Relatedness | How do relationships calibrate in this cohort, and are any pairs related closely enough to matter? | settled |
| [DEC2](#dec2) | Other | Where were these 12 silvereyes born? | settled |
| [DEC5](#dec5) | Other | Which origin do the two Western Australian birds have, given the record says Perth and the study table gives points far from Perth? | settled |
| [DEC9](#dec9) | Relatedness | Which sequences form the primary kinship panel? | settled |
| [DEC10](#dec10) | Other | What populations should analysts use? | settled |
| [DEC11](#dec11) | Relatedness | Which birds form the default cohort, pruned for close relatives? | settled |
| [DEC12](#dec12) | Other | DP196 is recorded from Adelaide but groups genetically with eastern birds: does that change its provenance or population? | settled |
| [DEC4](#dec4) | Metadata | Which paper generated the runs of PRJNA1264480 used here? | settled |

## DEC3

**Are these individual whole-genome libraries, and was any DNA pooled?**

Data type · Settled by an agent · 2026-12-22 · Affects PRJNA1264480

pool_seq no and data_type WGS for all 12: one BioSample and one individually indexed run per bird, whole genome sequencing on NovaSeq 6000 with 150 bp paired reads. The paper's Methods name Novogene while Table S1 labels these birds Ramaciotti; this provider discrepancy leaves the data type unchanged.

**Rationale**  
Paper methods, run records and per-bird BioSamples

**Evidence**  
P1:Methods 2.2; P1:Table S1; runs.tsv; D1  
Policy 11, 31

## DEC8

**Does the DNA quality review (damage screen, allele balance, heterozygosity, transversion sensitivity) give any bird a concern or failure?**

QC or identity · Settled by an agent · 2026-12-22 · Affects species

No: all 12 pass the fixed criteria and the DNA quality review; SE526 passes with a note ([DEC7](#dec7)). Differences in filtered F follow sampled geography (population structure), not DNA quality.

**Rationale**  
All diagnostics within narrow ranges; F differences explained by structure

**Evidence**  
kinship/samples_stats.tsv; kinship/substitutions.tsv; kinship/qc_comparisons.tsv; kinship/hom_bins.tsv; calls.md DNA quality  
Policy 23, 47

## DEC13

**Is SE526's coverage pattern a DNA quality problem?**

QC or identity · Settled by an agent · 2026-12-22 · Affects SAMN48554614

Pass with notes, as [DEC7](#dec7), with the note reworded to say what users need: uneven depth by chromosome class (macrochromosomes below, GC-rich microchromosomes well above its median depth); unfiltered calls under-call heterozygotes (raw F 0.352, pipeline F 0.406 against SE525's 0.273 and 0.337), while depth-filtered calls are ordinary (filtered F 0.257 against 0.280) but fewer (41,931 against 61,377-75,684).

**Rationale**  
Informational finding: genome-wide by chromosome class, filtered genotypes ordinary; independent reviewer concurred and suggested the unfiltered caveat

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; calls.md DNA quality; calls.md Independent review  
Policy 23, 39

<details>
<summary>Earlier decisions · DEC7</summary>

**DEC7** · 2026-12-22 · agent  
Pass with notes: coverage is skewed toward GC-rich microchromosomes (median genotype depth 6 on chromosomes 1-6, 12 on 23-39) so fewer genotypes pass filters (41,931 against 61,377-75,684), but allele balance, homozygote other-allele reads, Ti/Tv and private-site balance are ordinary. Note: DNA quality note on coverage skew.

</details>

## DEC1

**How do relationships calibrate in this cohort, and are any pairs related closely enough to matter?**

Relatedness · Settled by an agent · 2026-12-22 · Affects species

No relationships resolved: every one of the 66 pairs is unrelated or distant. Within-population filtered KING runs from -0.073 to -0.004 and between-population pairs are negative (to -0.413) because of geographic structure; no pair approaches first- or second-degree values, at any depth setting.

**Rationale**  
Filtered KING, IBS0, k0 and DP6/DP10 sensitivity across all pairs, compared within and between sampled states

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/whole/pairs_stats.tsv; plink.king; calls.md Kinship calibration  
Policy 25, 34, 41

## DEC2

**Where were these 12 silvereyes born?**

Other · Settled by an agent · 2026-12-22 · Affects PRJNA1264480

wild, type_basis paper: P1 says the birds were caught in the wild with mist nets or traps, blood-sampled and released at the site of capture, and Table S1 lists each of the 12 by sample name with locality and subspecies.

**Rationale**  
Direct sampling description in the generating paper, matched to each bird by name and date

**Evidence**  
P1:Methods 2.1; P1:Table S1; biosamples.tsv sample name and isolate  
Policy 19

## DEC5

**Which origin do the two Western Australian birds have, given the record says Perth and the study table gives points far from Perth?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN48554613; SAMN48554614

Use the P1 Table S1 coordinates (SE525 -34.0771, 118.3547; SE526 -34.4201, 116.1312) with place Australia: Western Australia, location_basis judgement; record both accounts in location_notes and flag the conflict in attention.

**Rationale**  
Per-bird table points from the generating study outweigh a shared city label with no date; both agree on the state

**Evidence**  
P1:Table S1; biosamples.tsv geo loc name and collection date; calls.md Western Australian localities  
Policy 9

## DEC9

**Which sequences form the primary kinship panel?**

Relatedness · Settled by an agent · 2026-12-22 · Affects species

Primary: chromosomes 1-39 plus unlocalized scaffolds of chromosomes 6 and 35 (autosomal, provisional because the 4A-derived neo-sex segment is located only by the Z/W labels); Z and W sex-linked; MT organellar. Cohort genotypes confirm Z and W behave as sex chromosomes (three birds hemizygous for Z with W reads, nine with diploid Z); these genetic sexes are provisional and used for no decision.

**Rationale**  
Assembly labels, female reference, neo-sex chromosome in white-eyes, and Z/W depth and heterozygosity by bird

**Evidence**  
D2; P1:Methods 2.3; kinship/panel.json; kinship/chromosome_stats.tsv; calls.md Panel  
Policy 25, 44

## DEC10

**What populations should analysts use?**

Other · Settled by an agent · 2026-12-22 · Affects species

Two: Eastern Australia (3 Queensland, 3 Victoria and DP196) and South and Western Australia (3 Adelaide, 2 Western Australia).

**Rationale**  
P1 reports South and Western Australia clustering together and overlapping eastern sites; Hudson FST 0.011 within the east against 0.060-0.115 between east and the southern-western birds

**Evidence**  
P1:Results 3.2; P1:Table S3; investigations/fst_groups.py; plink.eigenvec; calls.md Populations  
Policy 42

## DEC11

**Which birds form the default cohort, pruned for close relatives?**

Relatedness · Settled by an agent · 2026-12-22 · Affects species

All 12: every bird is wild, passes QC, has no DNA quality concern, is not the genome individual or its parent, and has no separate link; no reviewed exclusions.

**Rationale**  
No eligibility restriction applies

**Evidence**  
unrelated.tsv; [DEC1](#dec1); [DEC8](#dec8); calls.md Default cohort  
Policy 14, 41

## DEC12

**DP196 is recorded from Adelaide but groups genetically with eastern birds: does that change its provenance or population?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN48554562

As [DEC6](#dec6), but the published note becomes a flag so users filtering by locality see it: `flag: groups genetically with eastern Australian birds (Queensland, Victoria), not with its Adelaide site-mates, cause unresolved`. Recorded Adelaide provenance kept; Eastern Australia population; QC and cohort eligibility unchanged (a generic flag is not an exclusion).

**Rationale**  
Independent reviewer suggested a flag; the grouping bears on how users group samples

**Evidence**  
calls.md DP196; calls.md Independent review; kinship/pairs_stats.tsv; P1:Table S3  
Policy 9, 10, 42

<details>
<summary>Earlier decisions · DEC6</summary>

**DEC6** · 2026-12-22 · agent  
Keep the recorded Adelaide provenance (record and P1 Table S1 agree); add a note and an attention flag describing the genetic grouping and the inferred match to the one South Australia bird P1 Table S3 assigns to New South Wales; assign it to the Eastern Australia population. QC and cohort eligibility unchanged.

</details>

## DEC4

**Which paper generated the runs of PRJNA1264480 used here?**

Metadata · Settled by an agent · 2026-12-22 · Affects PRJNA1264480

P1 (Estandia et al. 2025, Molecular Ecology), link data_availability: its data statement names PRJNA1264480 and Table S1 lists all 12 sheet birds.

**Rationale**  
Data statement plus sample-table match

**Evidence**  
P1:Data Availability Statement; P1:Table S1; D1; bioprojects.tsv  
Policy 2
