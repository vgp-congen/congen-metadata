# Judgement calls: Serinus canaria (canary)

Fresh review under SPEC 0.2 by v2-b75, 2026-12-22. Decisions are in `decisions.tsv` (DEC1-DEC11); source keys
in `sources.tsv`; passages in `papers_notes.md`.

**In one line:** fifteen sheet samples; nine are pooled DNA (fail), the six individually sequenced birds are all
domestic (bred line), and the only wild sample is a pool, so the default cohort is empty.

## Source of PRJNA591356 (sample_match, DEC1)

- Question: which paper generated the two mosaic canary WGS pools (SAMN13380175, SAMN13380176)?
- For P5 (Gazda et al. 2020 Science): the BioProject title is P5's title word for word; the submitter (CIBIO) is
  the first and last authors' institution; the BioProject's design ("two pools of mosaic canary", "allelic
  imbalance in BCO2", RNA-seq of "wild type canary, European Serin and House Finch") is the study P5's abstract
  describes (trans-regulation of BCO2 in mosaic canaries and related species), and the ENA project holds exactly
  those data types [D1]; runs released 2020-11, five months after P5.
- Against: P5 was not obtained (HTTP 403, not in PMC, no preprint), so no data statement or pool size was read.
- No competing candidate: Europe PMC finds no paper citing PRJNA591356 or SRP233044.
- Call: P5, `sample_match`, moderate-to-high confidence. P5 is listed as not obtained for a human.

## Source of PRJNA602931 (sample_match, DEC2)

- Question: which paper generated the Belgian Waterslager (BW) runs (SAMN13911125-SAMN13911128)?
- For P7 (Madison et al. 2025 JASA): authors at the University of Maryland, College Park, the submitting centre;
  P7's abstract describes "whole-genome Illumina ... sequencing in three canary strains" with the American Singer
  as a control strain, and the BioProject lists the same design ("three canary strains: Border ..., American
  Singer ..., and BW") and a Z-linked hypothesis that matches P7's "male-specific" variants; HiSeq 2000 data
  released 2021-01, P7 published 2025-04.
- Against: P7 not obtained (HTTP 403), no accession seen in its abstract, so the data statement and per-bird
  table could not be checked; the 4-year gap leaves room for another report from the same lab, but Europe PMC
  searches (41 BW papers, 74 canary hearing/WGS papers) found no other sequencing study.
- Call: P7, `sample_match`, moderate confidence.

## Pooled samples (DEC3)

Nine samples are pools of several birds' DNA, so `pool_seq = yes` and they fail QC (SPEC 6.2, POLICY 31):

| sample | label | evidence | birds |
|---|---|---|---|
| SAMN04225732 | RED | P1 "whole-genome sequencing of pooled DNA samples", record sex "pooled male and female"; P4 Table S4 | 16 |
| SAMN04225733 | WILD | P1, record "pooled male and female" | Table S1 (not obtained) |
| SAMN04225734 | BRI | same | Table S1 |
| SAMN04225736 | GIB | same | Table S1 |
| SAMN04225737 | WR | same | Table S1 |
| SAMN12532845 | Urucum_pool_wgs | P4 "DNA pool of urucum individuals (n=20)"; library Uruc_wgs_pool_seq | 20 |
| SAMN13380175 | WGS_MosaicRed | BioProject "we sequenced the two pools of mosaic canary: yellow and red" | not read (P5) |
| SAMN13380176 | WGS_MosaicYellow | same | not read (P5) |
| SAMN40544623 | SerCan_Pearl | record "Pooled data of 10 Pearl breed canaries"; library PoolPearl | 10 |

**Mosaic pools.** BioProject text alone ordinarily only prompts review (SPEC 6.2). Here it is a direct
description of these two samples: the project's only two WGS runs are WGS_MosaicRed and WGS_MosaicYellow [D1],
so "the two pools of mosaic canary: yellow and red" maps one-to-one. Supporting only (genetics never establishes
pooling): pipeline F -0.40 and -0.48 lies in the range of the documented pools (-0.15 to -0.84), while the six
individuals have +0.26 to +0.42. Call: yes, basis record, high confidence; pool size unread. The reviewer's
"probable poolseq" fail [REV2] is not a counted QC call and plays no part in the decision.

The pools' negative pipeline F (one REV1 flag on SAMN04225734 asking whether it is "expected or due to some data
quality issues") is the expected signature of many birds' DNA called as one diploid genotype; the samples are
outside the kinship cohort and fail on pool-seq, not on DNA quality.

## Sample types (DEC4)

- Domestic-breed pools (RED, BRI, GIB, WR, urucum, mosaic red and yellow, Pearl): `bred line`. Each record names
  a domestic canary breed or variety, and P1 and P4 describe them as fanciers' breeds (red factor canaries were
  made by crossing with the red siskin and backcrossing). No wild alternative is credible. The RED pool carries
  the note `introgression: ...` because P1 maps red siskin segments in red factor canaries; it is descriptive and
  the sample fails anyway.
- Belgian Waterslager birds: `bred line`, record. Strain "Belgian Waterslager", a song breed "bred for several
  hundred years". Whether the four birds came from a breeder or from a laboratory colony of the breed is not
  stated (P7 not obtained); either way they are a domestic breed, so the type is unaffected.
- VGP trio parents: `bred line`, record. "The origin of the animals is Stewarts Bird Farms, Harleysville, PA":
  canaries from a US bird farm are domestic pet-trade stock. A wild-caught canary is not a credible alternative,
  so no `(possible)`.
- Facilities and collection places are kept in `location_notes` only (Pearl pool collected in Coimbra; trio
  parents' farm and the Rockefeller field station). Domestic stocks have no documented wild founding population,
  so no provenance is given for any bred-line sample.

## Wild pool origin (SAMN04225733, DEC5)

- Type: `wild`, basis paper. P1 pooled "common canaries (both domestic and wild)", the record breed is "Wild",
  and P1 thanks a "local collecting license (Cabildo de La Palma, ...)" for the "Wild canary samples": birds
  collected under a field licence on an island in the native range are a sample of a natural population.
- Location: `Spain: Canary Islands, La Palma`, basis **judgement**, no coordinates. The licence is issued by La
  Palma's island government, so it covers collecting on La Palma; it is the only locality in the text. Table S1
  (P2, not obtained) might list sites, possibly on more than one island. Confidence moderate.
- Consequence: none for the usable count. The sample is a pool and fails, so no wild individual is available.

## Trio parents (SAMN55378694, SAMN55378695, DEC8)

- Records: titles "Animal sample from father bSerCaa3 ..." and "... from mother bSerCaa2 ...", descriptions
  "(female offspring bSerCaa1, mother bSerCaa2, father bSerCaa3)", libraries bSerCaa3_Illumina_1 and
  bSerCaa2_Illumina_1, sexes male and female; the reference BioSample SAMN55378693 (bSerCaa1, female) is a
  separate record. Conflict: SAMN55378694's isolate is "bSerCaa1", the offspring's ToLID. The label rule makes
  that value the sample's label, so `attention` explains it.
- Prediction and test: the mapped assembly bSerCaa1.mat is the female offspring's maternal haplotype and
  includes Z, which in a ZW female comes from her father. So the mother should have almost no homozygous-ALT calls
  on autosomes, the father almost none on Z, and the reference itself almost none on autosomes, a hemizygous Z and
  W coverage.
- Result: the mother has 11 homozygous-ALT calls among 77,125 filtered autosomal calls (others 11.9-13.9%), W
  coverage and 661 of 3,900 on Z (her Z is not the assembled one). The father has an ordinary autosomal rate
  (0.1185), **0 of 3,970 on Z** with 744 heterozygotes at relative depth 0.82 (ZZ male), and W relative depth 0.07.
  SAMN55378694 is therefore the father who passed the assembled Z to bSerCaa1, not bSerCaa1 itself. The isolate
  value is a record error.
- Call: both get `genome sample (trio parent)`, high confidence; never candidates (POLICY 38). They are also
  bred line.

## Panel and sex chromosomes

`kinship/panel.json`: autosomal panel of chromosomes 1-39 (CM147221.1-CM147261.1 without W CM147251.1 and Z
CM147253.1), Z and W sex-linked, MT organellar, from the NCBI sequence report [D3]. Recorded sexes (BW sexes from
the isolate field, in `kinship/sex.tsv`) agree with the data: females have Z relative depth 0.45-0.61 and Z
heterozygote rates 0.017-0.043, males 0.82-1.0 and 0.12-0.15; W is covered in females and nearly absent in males
(relative depth 0.07-0.10). No sex conflict. The father shows a long run of homozygosity on chromosome 2
(CM147222.1 heterozygote rate 0.057 against 0.17 on chromosome 1): ordinary for a domestic bird, noted in
`attention`.

## Kinship calibration (DEC6)

- Cohort: six individuals (pools excluded, `kinship/excluded.tsv`), in two groups that never mix: four BW birds
  at 9.9-11.6x and two VGP trio parents at 47-63x. Pools are 60% of the joint VCF, so ExcessHet is not applied and
  the site depth filter uses the cohort's summed FORMAT/DP (POLICY 45, 55; `filters.md`). GATK hard filters alone
  remove 8.5% of sites.
- Pattern (`kinship/kinship.html`, `pairs_stats.tsv`): within BW, filtered KING 0.048, 0.063, 0.070, 0.110, 0.125
  and 0.206; IBS0 0.0088-0.026. Between BW and the trio parents KING -0.165 to -0.362, and between the two parents
  -0.197: KING-robust goes negative across breeds in a two-group cohort. No pair approaches identity
  (lowest disc 0.45).
- Whole rows: each group's members shift together (BW median KING 0.048-0.070, trio parents -0.32 and -0.20),
  which is group structure, not an individual problem. Sensitivity: dp6_gq20, dp10_gq20 and transversion-only KING
  keep every rank. With only four birds of a closed breed at about 10x, k0 and k0n are compressed for all BW pairs
  (allele frequencies come from six birds of two groups), so relationship degrees are read coarsely.
- Records: no BW pedigree is documented; the only recorded link is the trio parents as mates.

## SAMN13911126 and SAMN13911128 (DEC7)

- Question: are W85-4 and W41-10 likely first-degree relatives?
- For first degree: highest KING (0.206) and lowest IBS0 (0.0088) for both, 0.08 above the next BW pair;
  heterozygote concordance 0.53 against 0.41-0.46; k0 0.27 near the full-sibling expectation; stable at dp6 0.215,
  dp10 0.205, transversions 0.208, and 0.213 with chromosome 1 omitted (`kinship.py --check-region CM147221.1
  --focus SAMN13911126 SAMN13911128`: 40,235 joint sites remain, IBS0 0.0081), so no single chromosome drives it.
  Reviewer 2 accepted the tool's first-degree proposal (PLINK 0.178).
- Against: other BW pairs already sit at 0.048-0.125, so full siblings on this background would be expected
  above 0.25; strict-setting KING is 0.158; IBS0 is barely below the 0.010-0.012 of pairs at KING 0.11-0.125,
  which argues against parent and offspring; no record links them.
- Call: `uncertain`, leaning second-degree, `cohort_effect = record`, low confidence. I first leaned first-degree;
  the independent reviewer argued for the weaker reading on the background argument, which I accept (below).
  The choice changes nothing: both birds are bred line and not candidates.

## Reviewer duplicate lead between pools (SAMN04225732, SAMN12532845, DEC10)

Reviewer 2 accepted a tool duplicate proposal from PLINK KING 0.361 between the red lipochrome pool and the
urucum pool. They are different pools of different birds (16 red lipochrome, 20 urucum; P4 Table S4), and P4
reused the red pool's reads rather than resequencing it. All 36 pool pairs have PLINK KING 0.10-0.36 because
pooled genotypes are mostly heterozygous. Not the same genome; outcome `not needed` (both fail as pools).

## DNA quality (DEC9)

All six individuals pass the fixed criteria (F_MISS 0.026-0.083, depth 9.9-62.7x, no counted reviewer calls) and
the DNA quality review; no notes. Comparison groups: `belgian_waterslager_10x` and `vgp_trio_parents`
(`kinship/comparison_groups.tsv`).

- Damage: within every bird the skew fraction is flat across substitution classes (BW C>T 0.28-0.31 against
  0.28-0.33 for transversions; trio parents 0.05-0.09), the Ti fraction among skewed heterozygotes equals the
  overall one (BW 0.60 vs 0.61), and transversion-only heterozygosity moves alike in all six (-0.004 to -0.009).
  No damage signal.
- Allele balance: low tails 0.012-0.018 and high tails up to 0.009 within each depth group; shared-site
  out-of-range shares 0.013-0.023. W85-4's private out-of-range share (0.128) rests on 78 private heterozygotes
  and is not corroborated by its shared-site share (0.021).
- Homozygote other-allele reads: hom_mixed 0.0007-0.0010 and c_hom 0.0025-0.0032 in all four BW birds alike,
  against 0.00006-0.0002 and 0.00004-0.0008 at 47-63x. Uniform across a depth group, this fits heterozygotes
  called homozygous at about 10x, not a mixture in one bird.
- Heterozygosity: the mother is more heterozygous than the father (filtered F -0.16 vs 0.065, heterozygote ratio
  1.24 vs 0.89) with the cleanest allele balance and homozygotes in the cohort; the father has a chromosome-2 run
  of homozygosity. Biological variation between two farm birds, not a quality problem.
- Prediction checked: a mixed or contaminated sample would show raised high-tail and shared out-of-range shares
  and other-allele reads beyond its depth group; none does.

## Default cohort (DEC11)

`unrelated.tsv`: 0 candidates. The nine pools fail (one of them, SAMN04225733, is the only wild sample), and the
six passing individuals are bred line; the trio parents would be barred by POLICY 38 in any case. This is a
completed empty set, not a pending selection. The report PCA fits the six passing bred-line birds (38,496 sites):
PC1 (37%) separates the BW breed from the trio parents and PC2 (25%) the two parents.

## Populations

Only the four BW birds are assigned, as one breed population (one strain, positive within-group KING, negative
with the trio parents). The trio parents (one farm, breed unrecorded) and the pools are left unassigned.

## Independent review

An independent Fable reviewer was given the inputs, papers, kinship tables and the rules, without my tables or
answers. Its readings:

- Pools (DEC3): yes for all nine; mosaic pools "yes, moderate, record + judgement", resolved by the one-to-one
  mapping of the BioProject statement to the two WGS runs. Agrees; I keep basis record because the statement is a
  direct description of these samples.
- Types (DEC4, DEC5): WILD pool `wild` (paper + record, high; La Palma moderate); BW, trio parents and domestic
  pools `bred line`, high, no `(possible)`. It suggested the red siskin introgression note for red factor pools.
  Agrees.
- Trio parents (DEC8): both confirmed by records and the autosomal and Z homozygous-ALT pattern; SAMN55378694 is
  not the reference (W relative depth 0.07). Agrees.
- SAMN13911126/SAMN13911128 (DEC7): `uncertain`, leaning second-degree, low-to-moderate. **Disagreed** with my
  initial first-degree lean; I adopted its reading (cohort effect `record`). No effect on the cohort.
- Candidates: 0. Agrees.

## Missing papers and gaps

Not obtained (listed in `sources.tsv` for a human): P2 (Lopes 2016 supplement, Table S1: pool sizes, wild
sampling sites), P3 (Gazda 2020 MBE; preprint P4 read), P5 (Gazda 2020 Science), P6 (Guimarães-Moreira 2024
Animal Genetics), P7 (Madison 2025 JASA). None could change the usable count: every pool fails on documented
pooling and every individual is a documented domestic bird. P7 could confirm the BW source link and colony; P2
could refine the wild pool's locality. No paper was found for the VGP trio projects.

## Sign-off

- Date 2026-12-22; reviewer v2-b75; baseline commit `d429668` (as given by the coordinator).
- Sources checked: congen-metadata inputs, P1 (author manuscript), P4 (preprint and supplement), Crossref and
  Europe PMC records for P3, P5, P6, P7, ENA run reports for all seven BioProjects [D1], ENA experiments for the
  trio runs [D2], NCBI sequence report [D3], GenomeArk QC VCF and PCA (fetch.py).
- Gaps: P2, P3, P5, P6, P7 not obtained; no paper for PRJNA1435549/PRJNA1435550; BW colony source unknown.
- Independent check: Fable reviewer on pools, types, trio parents, the closest BW pair and the candidate count;
  one disagreement (DEC7 lean), resolved in its favour. No outstanding review need.
- Counts: sequenced 15; QC pass 6; passing wild 0; candidates 0; selected 0.
- Open decisions: none.
- Validation: `python3 src/validate.py serinus-canaria` gives 0 errors, 0 warnings. Material notes: five source
  papers not obtained (listed above); the father's record isolate value is wrong (attention, DEC8).
- Report: `report.html` and `papers.md` built and inspected: usable 0 of 15 (9 pools fail; 6 pass, all bred
  line), "All wild or possibly wild samples failed QC", 11 agent decisions and 0 open, QC, relatedness and PCA
  figures with captions, one population (Belgian Waterslager, 0 usable).
