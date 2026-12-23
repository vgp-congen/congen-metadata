# Calls: Sprattus sprattus (European sprat)

Fresh review under SPEC 0.2 by v2-b69, 2026-12-22. Baseline commit d429668. Rulings up to POLICY 55 applied.

**Result in one line.** All 19 sheet samples are Pool-seq libraries of 22–50 wild fish each (Pettersson et al. 2024, P1). All fail QC as `pool-seq`. The kinship cohort is empty and the default cohort is empty: no individual genome is available for this species from this sheet.

## Source attribution (DEC1)

One BioProject, PRJNA1023385 (Uppsala University). P1's data statement and Pooled WGS methods name PRJNA1023385 for the Illumina reads of "pooled genomic DNA from the 19 populations". The 19 run library names are exactly the 19 PoolSeq = Y codes of supplementary table S1. Every BioSample's coordinates equal S1's. The ENA totals for the 19 runs (3.21 × 10^9 read pairs, 9.69 × 10^11 bases, 169 ± 38 M pairs per run) match the paper's (3.2 × 10^9; 9.7 × 10^11; 1.69 ± 0.38 × 10^8 per pool). Link `data_availability`; high confidence.

The only other Europe PMC full-text hit, P2 (Jamsandekar et al. 2024), cites PRJNA1023385 only for the sprat PacBio reads, a project run not on the sheet. It is not a source of the pool runs. The bioRxiv preprint is P1's preprint. Searches are recorded in `bioprojects.tsv`.

## Pooling (DEC2): pool_seq = yes for all 19

**Question.** Did each sheet sample combine DNA from distinct individuals for genotype calling (SPEC 6.2, POLICY 31)?

**Evidence for pooling.**
- P1, Methods, Pooled WGS: "Genomic DNA was extracted individually and then pooled in equimolar quantities. Illumina short-read sequencing of pooled genomic DNA from the 19 populations ...". P1 later used read-ratio allele frequencies, not genotypes.
- S1: every sheet code has PoolSeq = Y. "No ind PoolSeq" is 50, except BBS 42 and BS 22.
- Every BioSample records `sample_type = pool` and `sex = not applicable`. The BioProject description reads "A collection for pool-seq reads".
- Each sheet sample has a single run whose library name is its population code. The design is one library per population pool, not individually indexed fish demultiplexed later.

**Evidence against.** None. No sample is described as an individual.

**Discrepancy.** The Results text says "16 to 24" individuals per pool. That range is S1's SNP-chip column ("No ind SNPchip"), so the text probably quotes the wrong column. Either way each pool holds many fish, and the call does not depend on the exact count.

**Supporting genetics, not relied on.** Pipeline F runs from −0.22 to −1.25 for all 19 (`individuals.het`). PLINK KING between pools is 0.075–0.360. Both fit pooled DNA called as diploid genotypes. Under SPEC 6.2, genetics alone cannot establish pooling, and the call rests on the methods and records.

**Call.** `pool_seq = yes` and `data_type = WGS` (paired 150 bp shotgun of pooled DNA; `data_basis = paper`) for all 19, high confidence. All fail QC with reason `pool-seq`, and `kinship/excluded.tsv` lists all 19. The pipeline QC criteria are not met (low_quality = no, rule). REV1's manual "pool seq" fails name no counted QC problem (SPEC 6.4), and both reviewers' accepted `qc:het_f<-0.1` flags are two flags, below the criterion-3 bar. They appear as `below bar: excess heterozygosity`. A DNA-quality review of individual genotypes does not apply to pools.

**Attention notes (moot for QC).** The following pools stand apart from the other pools on pipeline metrics. None was investigated, because each sample fails as a pool regardless.
- NS1 (SAMN37653113) has F −1.25 and HAN (SAMN37653110) has F −1.00.
- BoB (SAMN37653115) has the lowest mapping rate (93.38%), the lowest proper-pair rate and F −0.71.

## Sample type (DEC3): wild, paper

**Question.** Where were the fish in the pools born (SPEC 6.1, POLICY 19)?

**Evidence.**
- P1 presents the samples as "pooled whole genome sequencing of 19 population samples covering most of the species’ distribution range" of a species that "is the target of a major fishery".
- Each pool is tied to a named sea, basin or fjord with coordinates, year and month (S1).
- All pools except HAN came from earlier management-boundary studies (ICES 2018; Quintela et al. 2020). HAN "was collected in the Oslofjorden area in 2018".
- Landvikvannet is a lake that sprat colonized naturally about 150 years ago through a timber canal (P1 Introduction, Discussion). That is a wild population in a modified habitat, not a stocking.
- P1 mentions no captive, hatchery, farm or market source.

**Alternatives.** I found no credible competing origin for these animals. Sprat are a capture-fishery species, and nothing in the sources mentions culture or release. Capture gear is not stated; the Quintela papers would give it but were not read. That gap does not create a plausible non-wild origin.

**Call.** `wild`, `type_basis = paper`, for all 19, high confidence. The type is moot for the usable count, since every sample fails as a pool.

## Provenance

Place and coordinates come from each BioSample's `geo_loc_name` and `lat_lon` (`location_basis = record`). They agree with S1 for every code and mark the pooled fish's sampling site. The `ecotype` field holds S1's genetic-cluster label, not a place. Points to look at, all kept as recorded:
- **HAN (SAMN37653110).** Record and S1 give 10.8 E; the Methods text gives 10.9°E, about 6 km apart.
- **CEL (SAMN37653116).** The point lies off County Clare, west of Ireland, rather than in the Celtic Sea proper. The paper uses the name "Celtic Sea".
- **SK1 (SAMN37653117).** The point appears to lie north of the usual Kattegat boundary, off the Swedish coast, while the record says "Denmark: Kattegat". I did not check maritime boundaries.

No coordinates were changed. None of this affects QC.

## Kinship calibration (DEC4)

**Panel.** `kinship/panel.json` is a nuclear panel of chromosomes 1–21 (OY735285.1–OY735305.1) from the NCBI sequence report (D3), with the mitochondrion OY735306.1 as organellar. No sex chromosome is named in the assembly. P1 is silent on sex determination, and the reference sex is not collected. The panel is unused because the cohort is empty.

**Cohort.** `kinship.py` excluded all 19 samples as pool-seq. The diagnostic cohort, pair matrices and sample statistics are empty; see `kinship.html` and `filters.md`. The run recorded that ExcessHet is not applied, because the VCF is 100% pools.

**Calibration.** No relationship or identity can be assessed from these data. PLINK KING among pools (plink.king, 171 pairs) runs from 0.075 to 0.360, with median 0.306. Nordfjord or fjord pools against the Black Sea pool still score 0.26–0.29. These values follow the pools' allele frequencies, not individual kinship. They are used for no relationship or identity call.

## Duplicate leads from REV2 (DEC5)

REV2 accepted `king:duplicate` tool proposals for:
- SAMN37653107 (NOR3) and SAMN37653108 (SOG2), in a cluster of three with SAMN37653109 (HAR1), which REV2 kept;
- SAMN37653112 (LAND19), with SAMN37653111 (LAND15) kept.

The leads rest on PLINK KING 0.354–0.360, the top of the pool-pool continuum. SK1/SK5 and GD/GOTB are just below at 0.351.

The records rule out identity:
- NOR3, SOG2 and HAR1 are pools from three different fjords, sampled in different months of 2015.
- LAND15 and LAND19 were sampled in 2015 and 2019 from Landvikvannet.

Two pools of different fish share no individual genome. The four pairs are recorded in `pairs.tsv` as `unrelated or distant`, same_animal `no`, outcome `not needed` (both fail as pools), basis `paper`, moderate confidence. Moderate, because a pool-to-pool "relationship" is not defined at the individual level. REV2's many `king:relative-first` calls rest on the same pool-pool KING values. They need no pair rows, because no individual relationship exists to record.

## Populations (DEC6)

The groups come from P1's pool-seq tree and SNP-chip analyses (POLICY 42, 11.2):
- **Oceanic:** NS1, NS3, BoB, CEL, SK1, SK5.
- **Coastal Norwegian fjords:** NOR2, NOR3, SOG2, HAR1.
- **Baltic:** AB, BBS, GD, GOTB.
- **Black Sea:** BS.
- **Landvikvannet:** LAND15, LAND19.

The paper's "Brackish" clade (Baltic, Black Sea, Landvikvannet) shares six putative inversions. The three are disjunct water bodies with separate histories (Landvikvannet colonized about 150 years ago), and they form separate SNP-chip clusters, so they stay separate. HAN (Oslofjorden) and UV (Uddevalla fjord) "were placed between the Oceanic and Coastal groups, suggesting they may represent admixed populations", so they are left unassigned. The SNP-chip STRUCTURE run calls Coastal sprat admixed, so Coastal may grade into Oceanic. These are study assignments of pools; membership changes no QC or cohort result.

## Default cohort

There are no passing samples, so `unrelated.tsv` has 0 candidates and 0 selected. This is a completed empty set, and the reason is the data type: every sample is a pool. No wild individual genome of sprat is on this sheet.

## Figures

`figures.tsv` shows only the map, coloured by population. PCA, relatedness, QC and heterozygosity figures would show no individual genomes: the PCA fit would be empty and the relatedness plot has no pairs.

## Independent review

A Fable reviewer, reading only the inputs and the rules (not this folder), was asked for its own reading of pooling, data type, sample type, the REV2 duplicate leads and anything missed. Its findings:
- **Pooling.** pool_seq = yes for all 19, high confidence; the run-to-pool link is secure (19 library names = 19 S1 codes, coordinates identical).
- **Data type.** WGS.
- **Sample type.** wild, basis paper, no `(possible)`.
- **Duplicate leads.** No pair is the same genome or close relatives: KING on pools is not kinship, the leads sit on a continuum, and records differ by fjord or year. The outcome is "not needed" because all fail as pools.
- **Pool headcount.** It also read the 16–24 figure as the SNP-chip column.
- **Points I had missed.** It flagged the HAN, NS1 and BoB pipeline-metric outliers (now in attention, moot), the collection-month mismatches (papers_notes) and metadata slips in the BioProject table.

There was no disagreement.

## Sign-off

- **Date and reviewer.** 2026-12-22, v2-b69. Baseline commit **d429668**.
- **Sources checked.** P1 full text and supplementary table S1 (read); P2 data statement (read, rejected); BioProject XML (D1); ENA run report (D2); assembly sequence report (D3); Europe PMC searches (D4).
- **Gaps.** P1 gives no per-pool sequencing volumes, only totals (these agree). Quintela et al. 2020 and 2021, which describe the original sampling, were not read; they could add capture method but would not change any call. No sprat sex-determination source was read; the panel is unused.
- **Independent check.** Fable review of pooling, data type, sample type and duplicate leads: agreed throughout. No outstanding review need.
- **Counts.** Sequenced 19; QC pass 0; passing wild 0; candidates 0; selected 0.
- **Open decisions:** none.
- **Validation.** `validate.py`: 0 errors, 0 warnings.
- **Report.** `report.html` and `papers.md` were generated and inspected. The funnel reads 19 sequenced, 0 individual WGS (19 pools), 0 usable. QC lists 19 `pool-seq` failures. The map shows all 19 sites coloured by population, with failures drawn as crosses. Decisions show 6 settled, 0 open. Notes for reanalysis group the attention clauses by sample.
- **Proposals.** Two, in `proposals.md`: reviewer KING leads between pools, and wording of attention clauses.
