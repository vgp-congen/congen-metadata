# Sparus aurata: judgement calls

Fresh review under SPEC 0.2, 2026-12-21, agent v2-b28. Decisions are in `decisions.tsv` (DEC1-DEC10); sources in
`sources.tsv`; reading notes in `papers_notes.md`.

## The dataset in one paragraph

75 sheet samples. 57 are pools and fail as pool-seq: 50 MedFish population pools of PRJEB40423 (20 farmed, 30
wild; P4), 3 hatchery-fry pools of PRJEB33627 (P5, P6) and the 4 PRJNA1050571 WGS samples (DEC2). The other 18
records are three individual genomes: fSpaAur1, the VGP reference individual (SAMEA104384835, 10x, origin unknown);
a mitogynogenetic doubled-haploid larva (SAMN07965931, P1); and one IATS male sequenced as 16 lane files
(SAMN12172394-SAMN12172401, SAMN12172406-SAMN12172413, P2), of which SAMN12172412 is kept and 15 fail as duplicates.
Three samples pass QC and none is wild, so the default cohort is empty: **no wild individual genome exists in this
dataset**; all wild material is pooled.

## Sources

### PRJEB33627: sample_match to P5 and P6 (DEC9)

Question: which papers generated the three PRJEB33627 pools? The BioProject has no publication link and Europe PMC
finds only P7 (2023), which names PRJEB33627 in its data statement.

- For P5 (pigmentation, 2020) and SAMEA6240348, SAMEA6240470: P5's abstract describes exactly two pools, "30
  normally coloured and 21 non-pigmented fish collected among the offspring of the same broodstock nucleus"; the
  BioSamples are "Depigmented fry", 21 fish, and "Normally pigmented fry", 30 fish; the affiliation (DTU National
  Institute of Aquatic Resources) is the ENA submitter; both were released 2020-01-09, as P5 appeared.
- For P6 (lack of operculum, 2021) and SAMEA8065503: P6's abstract describes a lack-of-operculum pool and a control
  pool of "highly related fry"; SAMEA8065503 is "DNA Equimolar pool of 30 individuals with lack of operculum",
  released 2021-03-17. The control is probably SAMEA6240470, already assigned to P5.
- Against P7 as the source: P7 describes five pools (A1-A3, B, C; 30, 20, 30, 30, 30 fish) "newly produced", but ENA
  holds three samples, the depigmented pool has 21 fish rather than 20, and the runs were public in 2020-2021. P7 is
  best read as a later reanalysis that includes the nucleus A pools; it is cited for hatchery context only.
- Limits: neither P5 nor P6 was obtained (Wiley HTTP 403); their data statements are unread. Confidence moderate to
  high; the pools fail QC whatever their source.

## Pool-seq: the four PRJNA1050571 WGS samples (DEC2)

Samples SAMN38739610 (SAFR1), SAMN38739612 (SANF1F), SAMN38739614 (SANF2F), SAMN38739616 (SAPH1F).

Question: individual fish or pools? The accounts conflict.

- **For individuals.** P3, the paper whose data statement names PRJNA1050571, says "four individuals of gilthead
  seabream, one from France and three from Greece", 25x each. The BioSamples read like individuals (isolate names,
  adult, fin clips), and the countries match P3.
- **For pools.** P8, from the same laboratory two years earlier, says "For gilthead sea bream, 24 individuals were
  selected from various European aquaculture farms and were split into four sequencing pools". P9 (same laboratory)
  says its WGS SNP data were "generated in previous works ... (BioProjects ID: PRJNA1050571 ...)" and cites P8 for
  them. The project holds exactly four seabream WGS samples. The companion seabass deposit PRJNA1050410 has four WGS
  samples, matching neither P8 (one pool of five) nor P3 (five individuals), so neither paper's wording can be taken at
  face value.
- **Genotypes (prediction: pooled DNA gives many heterozygous calls at low ALT fraction and kinship to other pools).**
  `investigations/ab_pool_controls.py` (raw calls, DP 20-120, primary chromosomes, no cohort-based site filters) gives
  the share of heterozygous calls with ALT fraction below 0.25: SANF1F 26%, SANF2F 33%, SAPH1F 34%, SAFR1 20%; known
  pools of 13-25 fish 41-45%; individuals (reference 13%, IATS male 14%). The three Greek samples have the monotone
  decline from 10-20% typical of pools, not a peak at 50%. Median PLINK KING with the 53 known pools: 0.215, 0.266,
  0.321, 0.328 (pools with each other 0.29-0.46; the two diploid individuals 0.015-0.037). An individual fish cannot be
  close kin of every pool from two unrelated projects. Pipeline F is -0.14 to -0.37 for the Greek samples (pools -0.52
  to -0.83, individuals +0.26 to +0.32).
- **SAFR1** differs: a central heterozygote peak (40-60%) plus excess at 10-20% and 80-100% and F near 0, which fits
  one dominant genome with minor contributors (an uneven pool or a contaminated individual), not a clean diploid.
- **Limit.** No individual genome in this VCF is as deep as these samples (25-38x against 10-16x), so the allele
  fraction comparison is not depth-matched; the KING contrast does not depend on that.

Call: `pool_seq = yes` for all four, `data_basis = judgement`. P8's statement covers all four together and the
genotypes contradict single diploid genomes, most clearly for the three Greek samples. Had pooling been left
unresolved, the same genotypes would have failed them by judgement as widespread allele-balance distortion; either way
they fail QC. Confidence: high for SANF1F, SANF2F and SAPH1F; moderate for SAFR1.

Sources of the runs: P3 carries the data statement and is the `source_paper` (`data_availability`); P8 is cited for
design and origin only, so the runs are not assigned twice.

## Sample types

### PRJNA1050571: bred line (possible) (DEC3)

SAMN38739610, SAMN38739612, SAMN38739614, SAMN38739616. P8 selected the fish "from various European aquaculture
farms"; P3 gives countries only; the project was funded by the aquaculture project PerformFISH. Farm origin is
favoured but rests on the inferred P8 link (DEC2); if P8 describes other material, the origin is undocumented. Hence
`(possible)` with `judgement`. The independent reviewer preferred unqualified `bred line` with `paper` basis on the same
link (see "Independent review"); I kept `(possible)` because the link is inferred, not stated. No effect on QC or the
cohort: these are pools.

### PRJNA551969 male: bred line (possible) (DEC5)

SAMN12172394, SAMN12172395, SAMN12172396, SAMN12172397, SAMN12172398, SAMN12172399, SAMN12172400, SAMN12172401,
SAMN12172406, SAMN12172407, SAMN12172408, SAMN12172409, SAMN12172410, SAMN12172411, SAMN12172412, SAMN12172413.
P2: "Fish were reared from early life stages ... at the experimental facilities of IATS". The source of the early life
stages is not given. Captive birth or hatchery rearing is near certain; aquaculture stock is the likely source, as only
the institute's aquaculture setting and the species' farming (BioProject: "highly cultured throughout the Mediterranean
area") point that way. Competing origins: offspring of a research broodstock of wild origin (`captive`) or
wild-collected juveniles. `bred line (possible)`, `judgement`. Location empty: the facility is not provenance.

### SAMN07965931, doubled-haploid larva: bred line (possible) (DEC6)

A laboratory manipulation (SPEC 6.1.2 rule 1), so captive-born; bred line if the mother belongs to the farm's stock.
P1: gametes from "sea bream breeders induced to spawn ... for fingerling commercial production" at the Valle Cà Zuliani
hatchery, i.e. a commercial broodstock. But P1 also says that farm's broodstock "included fish obtained from the wild
(Western Mediterranean and Adriatic sea)"; a wild-caught mother would make the larva `captive`. `bred line (possible)`
with `flag: mitogynogenetic doubled haploid`. The ENA experiment title "Truseq library of sea bream double haploid
larva" and Supplementary Data 9 confirm the sheet run belongs to the larva, not the mother.

### SAMEA104384835, fSpaAur1: unknown (DEC7)

Provider Byrappa Venkatesh; no capture, farm or birth record in the BioSample, ENA, the GenomeArk species page or any
paper. POLICY 54: a provider gives no origin. `unknown`, `record`. It is the genome individual (note `genome sample`),
never a cohort candidate (POLICY 38).

### Pools (record basis)

PRJEB40423: `origin = farm` pools are `bred line` (P4 defines farmed populations as fish "originating from the same
commercial hatchery or established farm"); `origin = wild` pools are `wild`, with P4's remark that a few wild-sampled
fish "likely representing escapees" noted in the evidence. PRJEB33627: hatchery fry of one broodstock nucleus,
`bred line`. Farm and hatchery places are not provenance; wild pools carry `Country (Sea)` from the record.

## Data types

- SAMEA104384835: `WGS: 10x` from the ENA protocol "Chromium genome" for its only run ERR3332423. Notes `10x`,
  `genome sample`.
- SAMN07965931: `WGS`. "Long insert" in the library name is the >500 bp TruSeq shotgun library on MiSeq 300PE (P1,
  ENA design text), not a mate pair; the mate-pair library was the mother's and is not on the sheet.
- PRJNA551969: `WGS`, TruSeq PE libraries (P2); the mate-pair BioSamples are not on the sheet.

## Identity: the 16 PRJNA551969 records are one male (DEC4)

SAMN12172394, SAMN12172395, SAMN12172396, SAMN12172397, SAMN12172398, SAMN12172399, SAMN12172400, SAMN12172401,
SAMN12172406, SAMN12172407, SAMN12172408, SAMN12172409, SAMN12172410, SAMN12172411, SAMN12172412, SAMN12172413.

- Documentation: P2 sequenced "one single male" as two TruSeq PE libraries; its data statement covers
  SAMN12172390-SAMN12172427. The BioSample names are lane files (`_L001`-`_L004`) of `Dorada-G`/`Dorada-G_3` and
  `Dorada_P`/`Dorada_P_3`, and every non-identifier attribute is identical (male, mature, blood). Recorded as known
  pairs (`kinship/known_pairs.tsv`).
- Genetics: 0-3 opposite homozygotes among 36,616-53,835 jointly called sites for every one of the 120 pairs (IBS0
  ≤ 0.0001), against 955-1,219 for the reference individual with each copy; PLINK KING 0.434-0.464. Filtered KING is
  only 0.11-0.39 because heterozygote dropout at 10-15x and the cohort het-fraction filter (sites with >75%
  heterozygous calls are removed, and 16 of 18 cohort members are this one genome) strip most shared heterozygous
  sites. A close relative would leave hundreds of opposite homozygotes; dropout cannot remove them.
- Records `match`, `same_animal = yes`. Kept: SAMN12172412 (highest mean depth, 15.59x); each pair keeps its
  higher-depth member and every chain ends at SAMN12172412. The other 15 fail as duplicates of it.
- Confidence high. The independent reviewer reached the same call and the same representative.

## QC

### REV1's flag on SAMN12172394 (DEC8)

"looks like duplicates, all have low depth and also falls on each other on PCA space," was parsed as depth and PCA.
The PCA clause describes duplicates overlapping, a duplicate reason that SPEC 6.4 does not count; "all have low depth"
names depth. Corrected to `REV1 flag = depth`: one counted flag, below the bar. The sample fails as a duplicate anyway.

### DNA quality of the three passing genomes (DEC10)

SAMEA104384835, SAMN12172412 and SAMN07965931 pass all three criteria. Their primary-panel statistics are dominated by
the cohort composition: allele frequencies come from 18 samples of which 16 are one genome, and the het-fraction
filter removes the IATS male's true heterozygous sites, leaving it 1,102 filtered heterozygotes, mostly
allele-imbalanced (`ab_low_tail` 0.43), a filtered F of 0.54 and a reference individual with filtered F of -3.06.
A background run with one copy per genome (`kinship.py --background`, members SAMEA104384835, SAMN07965931,
SAMN12172412) keeps the primary site masks and reproduces the same distortion (IATS male filtered F 0.84, reference
-0.54), confirming that the shifts come from the site set, not the samples.

Check without cohort-based filters (`investigations/ab_pool_controls.py`): heterozygous ALT fractions at DP 20-120 are
centred on 40-60% for the reference individual and the IATS male, with 13-14% below 0.25, like ordinary diploids.
Substitution classes (`kinship/substitutions.tsv`): skew fractions are similar across all six classes for each
sample (reference 0.37-0.40; IATS male 0.67-0.81, all classes, on the few retained heterozygotes), with no C>T or T>C
excess, so no damage signal. The doubled haploid is homozygous by design (filtered heterozygote rate 0.009); its few
heterozygous calls are expected paralog or error calls. No regional check was needed as no genetic concern was
raised. Outcome: plain pass for all three; their whole-genome usefulness is limited only by origin, not quality.

The doubled haploid's filtered F (0.80) falls below the haploid-like prompt of 0.90 only because of the skewed
allele frequencies; it is not a cohort candidate in any case (non-wild).

## Kinship calibration (DEC1)

Inspected `kinship/kinship.html`, `pairs_stats.tsv` and the whole-panel tables (unplaced scaffolds change nothing:
IATS pairs 0-3 opposite in both panels, reference-IATS 955-1,219 and 962-1,230). After excluding the 57 pools the
cohort is 18 records but three genomes, one a doubled haploid. What can be tested: identity (decisive, above). What
cannot: any relationship short of identity, since there is no second diploid pair to calibrate against; KING-robust
with a doubled haploid is meaningless (values below -16). Pairs of the reference individual with the IATS male and
with the larva are recorded as `unrelated or distant` with moderate confidence on PLINK KING near zero and many
opposite homozygotes; a second-degree tie cannot be excluded but would change nothing. No whole-row shifts beyond those
explained by composition. Sex: the species is a protandrous hermaphrodite; the panel is the 24 chromosomes as a
nuclear panel with no sex-linked set (`kinship/panel.json`).

## Default cohort

`unrelated.tsv` is empty with 0 candidates: the three passing samples are the genome individual (type unknown), the
IATS male and the doubled haploid (both bred line (possible)). The 30 wild samples are all pools. Nothing to select,
no `selection.tsv`. The count is zero because no wild individual was sequenced, not because of QC or kinship.

## Populations

`populations.tsv` assigns the 30 wild pools to P4's two wild clusters, "closely bound" Atlantic (6 pools, Sbr_wild_1-3)
and Mediterranean (24 pools, Sbr_wild_4-15), by the study's population, not by our genotypes. Low differentiation; an
analyst may combine them. Farmed pools and the individual genomes are unassigned.

## Figures

`qc` (coloured by type) shows the pools against the 18 individual-genome records; `relatedness` shows the duplicate
cluster. The map is omitted (no coordinates anywhere in the dataset) and the PCA is omitted (three distinct genomes
would fit it, one a doubled haploid).

## Independent review

An independent Fable reviewer read the evidence and the rules before seeing my answers (reading only). Its readings:

- PRJNA1050571 pooling: `pool_seq = yes` for all four (about 80% for the Greek samples, 60-65% for SAFR1), on P8 + P9
  and KING to the known pools; fallback for SAFR1 would be pass with concern or fail by judgement. Agrees with DEC2.
  Source attribution: P3 by data statement, P8 for design; agrees.
- PRJNA551969: one animal, records `match`, keep SAMN12172412. Agrees with DEC4.
- Types: IATS male `bred line (possible)`, doubled haploid `bred line (possible)`, fSpaAur1 `unknown`, PRJEB33627 pools
  `bred line`, PRJEB40423 pools `bred line`/`wild`: agree. **Disagreement:** PRJNA1050571 `bred line` (paper) rather
  than `bred line (possible)`; I kept `(possible)` (DEC3) because the P8 link is inferred. No effect on any count.
- Its suggested checks: a depth-matched individual control is not available in this VCF (noted as a limit in DEC2);
  the seabass PRJNA1050410 genotypes and P8's GitHub pipeline were not consulted (no VCF here; no web access in this
  review step); the larva/mother question was checked against the ENA experiment title and Supplementary Data 9.

## Sign-off

- 2026-12-21, v2-b28, fresh review under SPEC 0.2 at baseline commit `d429668` (POLICY rulings 1-55).
- Sources checked: ENA run reports for all six BioProjects and the companion seabass project PRJNA1050410; ENA/NCBI
  experiment records for the reference, the larva, two PRJNA551969 libraries and SAFR1; NCBI BioProject XML; Europe
  PMC accession and keyword searches; full texts of P1, P2 (PDF), P3, P4, P7, P8, P9, P10, P11; GenomeArk species
  page; NCBI sequence report for GCA_900880675.2.
- Gaps: P5 and P6 (Bertolini et al. 2020, 2021, Animal Genetics) not obtained (Wiley HTTP 403; abstracts only), so
  the PRJEB33627 attribution is a sample match (DEC9); P2 Supplementary Tables S1-S12 not obtained (not needed).
  No paper defines the PRJNA1050571 sample codes. No depth-matched individual control for the pooling test.
- Independent check: Fable reviewer on pooling, the duplicate set and all sample types; agreement except PRJNA1050571
  type (`bred line` vs my `bred line (possible)`), recorded above. No outstanding review need beyond that.
- Counts: sequenced 75; individual WGS of this species 18; QC pass 3; passing wild 0; candidates 0; selected 0.
  Zero because no wild individual was sequenced: all 30 wild samples are population pools.
- Open decisions: none. Validation: 0 errors, 0 warnings. Report (`report.html`, `papers.md`) generated and
  inspected: usable-sample funnel, collections by source paper, decisions, QC groups, both figures and the
  notes for reanalysis read through.
