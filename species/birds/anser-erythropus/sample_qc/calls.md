# Judgement calls: anser-erythropus (lesser white-fronted goose)

Fresh review under SPEC 0.2, POLICY rulings up to 55, by v2-b59 on 2026-12-22. Source keys as in
`sources.tsv`; decisions in `decisions.tsv`; reading notes and the full run table in `papers_notes.md`.

The sheet holds 24 samples in three BioProjects: 20 blood samples of P1 (PRJEB40857: Swedish, Russian and
Norwegian birds), three Swedish Museum of Natural History (NRM) specimens of P4 (PRJEB35788) and one captive bird
of P2/P3 (PRJEB20373). The mapped assembly bAnsEry1 comes from a captive Wildfowl & Wetlands Trust bird that is not
on the sheet, so no sample is the genome individual.

## Sources and BioProjects

All three projects have a data statement in a paper that describes generating the runs (`data_availability`):
PRJEB40857 (P1), PRJEB35788 (P4; P5 carries the project title but has no Lesser White-fronted Goose) and
PRJEB20373 (P3, with P2 the first publication of the same genomes). Per-sample volumes were checked against each
paper (`bioprojects.tsv`, `papers_notes.md`). Only P1 needed a sample-level correction (next section).

## Sample identity in PRJEB40857 (DEC2, DEC3)

Question: which P1 bird does each BioSample hold? The BioSamples carry only a lab ID (name P7752_xxx), so every
fact about these birds comes from P1 Table 1 through that ID.

The sample sheet reproduces the ENA run-to-BioSample links for all 21 runs. The discordance with
the submitted filenames is already present in the archive metadata. ENA holds 21 runs for 20 BioSamples; there is no BioSample for P7752_122 and SAMEA7456493 (P7752_110) has
two runs. The submitted fastq file names [D1] carry the NGI lab ID of each run: they equal the sample alias for
ERR4691125-ERR4691134 and are one lab ID ahead from ERR4691135 onward (ERR4691135 = file P7752_111 under alias
P7752_110; ERR4691136 = P7752_112 under P7752_111; ... ERR4691145 = P7752_122 under P7752_121). Predictions of the
two readings, tested:

- Depth. Pipeline depth over P1 Table 1 coverage is 0.82-0.90 for all 21 runs by file name (CV 0.024) but
  0.49-1.36 by alias (CV 0.194); the undisputed runs ERR4691125-ERR4691134 give 0.84-0.90
  (`investigations/run_identity.py`, rerun with `python3 -I species/anser-erythropus/investigations/run_identity.py`).
- Relatives. P1's only related Russian pair, RUS13-RUS14, is SAMEA7456495-SAMEA7456496 by file name (filtered KING
  0.315, IBS0 0.0044); by alias it would be SAMEA7456496-SAMEA7456497 (KING -0.007).
- Structure. SAMEA7456495 (alias SWE12, Swedish) lies with SAMEA7456496 at the Russian/Norwegian end of pipeline PC1
  (-0.36 against +0.14 to +0.28 for every Swedish bird); the report PCA agrees.
- Sex. The three NRM specimens with recorded sexes (D4) calibrate the pattern. The two females have
  Z depth 0.52 of autosomal depth and the male 0.95. Using the submitted filenames, the genomic
  assignments in P1 Supplementary Figure S2 agree with our Z-depth groups for all 19 individually
  genotyped birds. Table 1 agrees only for SWE08. Figure S2 assigns both birds in the merged sample
  to the male group, consistent with their combined Z depth. See publication/sex.png.
- Inbreeding. The independent reviewer found filtered F correlates with P1's per-bird FROH (Table S4) at r 0.985
  by file name and 0.926 by alias.
- The merged sample SAMEA7456493 shows a two-genome signature (DNA quality, below).

Call: use the file-name identities (DEC2), high confidence. Labels and sheet IDs are kept; each affected sample's
`attention` names the correction. SAMEA7456493 = SWE10 + SWE11; SAMEA7456494 = SWE12; SAMEA7456495 = RUS13;
SAMEA7456496-SAMEA7456499 = RUS14-RUS17; SAMEA7456500 = NOR19; SAMEA7456501-SAMEA7456503 = NOR20-NOR22.

Provenance (DEC3). The country changes only for SAMEA7456495 (alias Sweden, file Russia: Nenets Autonomous Okrug)
and SAMEA7456500 (alias Russia, file Norway: Finnmark). Both get `location_basis = judgement` with both accounts in
`location_notes`. SAMEA7456495 is corroborated by genetics as well as the file name; SAMEA7456500 rests on the file
name and depth only (P1 and our PCA show Russian and Norwegian birds are genetically indistinguishable, so genetics
cannot test it, and no Russian/Norwegian population is distinguished). Sample type is wild under either reading for
every affected sample; for the others the population and place are the same either way.

Remaining inconsistencies inside P1 (not resolved, none changes a call): the SI says "four Russian samples" while
Table 1 and the Methods give five; the SI names Norwegian sample VA4 while the Methods list VA7, VA8, VA12 and VA14;
the SI calls the 2015 bird an adult male and the 2016 bird an adult female, while SAMEA7456494 (the 2016 bird by
file name) has male-like Z depth. P1 Figure S2 also assigns SWE12 to the male group. Table 1's "sequencing effort" (about 79 M reads
for every bird) does not track the ENA read counts and was not used.

## DNA quality

Screen: every cohort member was compared with the species, the Swedish population, the Russian-Norwegian group and
the P1 batch (`kinship/comparison_groups.tsv`, `qc_comparisons.tsv`). All samples are modern blood or muscle; the
damage screen shows no excess C>T among skewed or private heterozygotes outside SAMEA7456493 (ct_skew_fraction
0.18-0.32, higher in the shallower Swedish P1 birds), and transversion-only heterozygosity changes little for anyone
(tv_delta_het_rate -0.007 to 0.004). High filtered F in SAMEA7456492 (0.192) and SAMEA7456491 (0.123) matches the
inbreeding P1 measured for SWE09 and SWE08 (FROH 0.191 and 0.137) and is biological. The primary and whole panels
agree for every sample discussed here.

### SAMEA7456493: fail by judgement (DEC4)

Question: the BioSample carries the runs of two different birds, P7752_110 (SWE10) and P7752_111 (SWE11) [D1],
merged by the pipeline into one genotype sample. What is it?

- Prediction if two diploid genomes are merged at about 54:46 (bases per run): heterozygote excess, allele
  fractions near 25% and 75% at sites where one bird is heterozygous and the other homozygous, depth equal to the
  sum, and inflated KING with many partners. All observed: pipeline F -0.456, filtered F -0.418, central allele
  balance (ab_mid) 0.364 against 0.71-0.82 in every other sample, ab_mid_def 0.516 against at most 0.042, low-tail
  share 0.132, ab_shift 0.175, peaks at 20-30% and 70-80% ALT in `het_hist.tsv`, depth 29.7x = about 16.0x + 13.8x,
  and the top-KING or lowest-IBS0 partner of 17 samples. Chromosome Z depth equals the autosomes, consistent with the two male assignments in P1 Figure S2. The signal is genome-wide (whole panel filtered F -0.386), so no regional explanation applies.
- Alternatives: `pool_seq = yes` (the sample's sheet runs do contain two genomes, SPEC 6.2) or a pass with concern.
  The study did not pool: P1 made one indexed library per bird, and the merge is a submission error, which POLICY 31
  sends to the DNA quality rule; there it is a documented material problem tied to these data, with a demonstrated
  widespread distortion, so a concern would understate it. The outcome (QC fail, out of kinship decisions) is the
  same either way; the sample stays in the diagnostic cohort for comparison.
- Call: `pool_seq = no`, `low_quality = yes`, `qc_basis = judgement`, `qc_problems` "genotypes combine two birds
  (runs of lab IDs P7752_110 and P7752_111 merged)". High confidence. Each run alone is probably a clean bird and
  could be genotyped separately; the P1 first-degree pair SWE07-SWE10 (SAMEA7456490 and run ERR4691134) cannot be
  tested with these genotypes. REV2's accepted het_f proposal is the only counted reviewer call (one flag, below the
  rule bar).

**Read-group check at human review.** ENA records ERR4691134 and ERR4691135 as separate runs of
ERX4612345 and ERX4612346, both assigned to SAMEA7456493. Both runs remain available individually.
The combined GenomeArk BAM has two read groups, SAMEA7456493.u1 and SAMEA7456493.u2. We examined
the first 467 kb of chromosome 1 (OZ256059.1). A control split used a hash of each read name to
keep mates together. We required at least four minor-allele reads overall and 8–32 reads per group
under both splits. At 313 of 681 biallelic sites, one read group had a single allele and the other
had both alleles at 30–70% balance. The control gave 12 such sites. This supports a computational
merge of two genomes. We did not assign individual bird identities to the read groups or evaluate the
runs separately across the genome. See investigations/merge_check.py, split_counts.tsv and figures.py.

### SAMEA7456488 and SAMEA7456487: pass with notes (DEC5)

Observation. SAMEA7456488 (SWE05, 11.8x) has the highest allele-balance shift outside SAMEA7456493 (ab_shift 0.0254
against a Swedish median 0.0083; raised against all 23 partners, 0.019-0.046, highest with SAMEA7456490 and
SAMEA112262534, both its relatives) and the highest other-allele slope at homozygous sites (c_hom 0.0063 against
0.0024; `hom_bins.tsv` shows the rise across all frequency bins, not one). SAMEA7456487 (SWE04, 10.9x) shows the same
pattern more weakly (ab_shift 0.0185, c_hom 0.0041; highest shift with the merged sample, 0.051).

Prediction under low-level foreign DNA: other-allele reads at homozygotes in proportion to population frequency
(seen) and, at a level that could distort calls, excess and off-centre heterozygotes. Not seen: het_ratio 0.940 and
0.936 against a Swedish median 0.94, ab_mid_def 0.027 and 0.042 (ordinary for 11x), hom_mixed ordinary, filtered F
in line with P1's FROH. The allele-balance skew is above the Swedish median on 25 of 29 and 24 of 28 well-covered
chromosomes, so it is broad, not regional. The homozygote slope puts the foreign fraction at about 1% or less; ab_shift
and c_hom are one correlated read-level line of evidence. Other lane-mates show nothing, so a lane-wide index-hopping
effect is not supported; the source is unknown.

Call: pass with a `DNA quality note:` for both, moderate confidence. A concern would need a credible risk to ordinary
use; with ordinary genotype-level diagnostics at these depths there is none. A read-level contamination estimate that
came out at several percent, or a raised het_ratio at higher depth, would change it. The shift toward SAMEA7456490
could inflate the SAMEA7456488-SAMEA7456490 KING slightly (below).

## Sample type (DEC6-DEC10)

### P1 birds, PRJEB40857: wild by paper (DEC6)

- Swedish birds (SAMEA7456484-SAMEA7456494): ringed at Hudiksvall during moult or spring migration and analysed by
  P1 as the wild Swedish population. Competing origin: a captive-bred bird from the 1981-1999 releases. P1 presents
  the birds as the wild population, a 2010 bird would be at least 11 years old if released, and none is described as
  a release; P1 also states that none had ancestry from the second (post-2010) releases. `wild`, paper, with the note
  `reinforced population (Sweden: captive-bred birds released 1981-1999)`. No `captive-bred parents` note: no source
  says so of any bird.
- Russian birds (SAMEA7456495-SAMEA7456499 by file name): captured as goslings on the breeding grounds, later held at
  Moscow Zoo and in Sweden as captive-breeding founders; young collected from the wild are `wild` (POLICY 19).
  Location is the capture area; holding goes in `location_notes`.
- Norwegian birds (SAMEA7456500-SAMEA7456503): BirdLife Norway collection, Finnmark, 2000, described as local nesting
  birds (one at a spring stopover). `wild`, paper.

### SAMEA112262534 (NRM 20106538): wild by record (DEC7)

An adult male collected at Hudiksvall, Hälsingland, on 2010-07-11 [D4], the place and month of P1's moult ringing of
the wild Swedish population; no captive history. `wild`, record, location `Sweden: Hälsingland, Hudiksvall`, with
the reinforced-population note. It is not a duplicate of any P1 bird (maximum filtered KING 0.136, with
SAMEA7456490).

### SAMEA112262532 (NRM 20036732): unknown (DEC16)

Evidence: P4 Table S1 gives location "NA", country Sweden; GBIF gives an adult female, Sweden, no date or locality
[D4]. For a wild origin: the same museum series labels a captive bird "Captive" (NRM 996391) and P4 marks it "Captive
Bird", while this one has no such label. Against: Swedish Lesser White-fronted Geese of the period include released
captive-bred birds and captive-programme birds [P1:Introduction], and a missing label is weak evidence; genetically it
sits between the two populations, near the two captive birds, which neither supports nor excludes a wild origin. Call:
`unknown`, out of the default cohort and unassigned to population. The independent reviewer preferred
`wild (possible)` at low confidence. Tim confirmed `unknown` at review (DEC16 supersedes DEC8).
The bird passes QC. A museum history documenting collection in the wild could change this assessment.

### SAMEA112262533 (NRM 996391) and SAMEA104378304 (Collection Müskens): captive (possible) (DEC9, DEC10)

Both were held in captivity with no recorded birthplace: NRM 996391 is recorded at locality "Captive" in 1999, and
P2 says all its samples came from captive birds, this one from "Collection Müskens", a private collection (note
`captive facility`, POLICY 54). Captive-born is the likely origin in each case, but a wild-caught bird cannot be
excluded (the Swedish captive stock included wild-caught birds), so `captive (possible)` with `origin unknown: may be
wild-born or captive-bred` (SPEC 6.1.1). The independent reviewer preferred plain `captive`; the difference does not
change eligibility (neither type is a candidate). SAMEA112262533 has the most negative filtered F apart from
SAMEA7456493 (-0.081), het_ratio 1.11 and the most private sites (1967), with ordinary allele balance: noted in
`attention`; its ancestry was not tested (no other goose species is in the cohort).

## Location judgements

- SAMEA7456495: `Russia: Nenets Autonomous Okrug`, judgement (DEC3): by alias the Swedish bird SWE12, by file name
  the Russian gosling RUS13; the file name, depth, P1's RUS13-RUS14 relationship and the PCA all point to RUS13.
- SAMEA7456500: `Norway: Finnmark`, judgement (DEC3): by alias the Russian bird RUS17, by file name the Norwegian
  bird NOR19; the file name and depth support NOR19, genetics cannot separate the two.

No coordinates are published for any sample and none were geocoded.

## Panel and sex

The panel is chromosomes 1-39 (OZ256059.1-OZ256097.1), with Z (OZ256099.1) and W (OZ256098.1) separate and the
mitochondrion organellar [D5]. The reference BioSample records sex MALE, but the genome note says the specimen is an
adult female and the assembly has a W chromosome [P6]; the panel follows P6 (reference_sex female). Genotype sexes
(Z depth relative to autosomes about 0.5 with W calls present = female, about 1.0 = male) agree with all three NRM
records (`kinship/sex.tsv`). P1's sex column is not used (see Sample identity).

## Kinship calibration (DEC1)

Measures: filtered KING, IBS0, k0, hetconc and depth sensitivity on the primary panel. The merged sample
SAMEA7456493 shifts every row it is in (top-KING lead of 17 samples) and is excluded from interpretation.

- Russian and Norwegian birds: median KING -0.009, k0 0.98; one outlier pair, SAMEA7456495-SAMEA7456496 (KING 0.315,
  IBS0 0.0044, k0 0.13, hetconc 0.67), P1's RUS13-RUS14 "siblings" (DEC12, close relative).
- Swedish birds: a small (about 110 birds in 2010), inbred population. Against a Swedish-only background
  (`kinship.py --background` with SAMEA7456484-SAMEA7456492, SAMEA7456494 and SAMEA112262534; values unchanged in
  KING, k0 within 0.03 of the primary run) the median KING is -0.002 and k0 0.95. The documented first-degree pair
  SAMEA7456484-SAMEA7456489 (P1's SWE1-SWE6) stands at KING 0.221, k0 0.27, hetconc 0.55 (DEC11). Below it lies a
  continuous band: SAMEA7456488-SAMEA7456490 0.164, SAMEA7456486-SAMEA7456487 0.152, SAMEA112262534-SAMEA7456490
  0.136, SAMEA112262534-SAMEA7456488 0.124, SAMEA7456486-SAMEA7456494 0.116, SAMEA7456487-SAMEA7456490 0.116, then
  0.06-0.09 for several more, with k0 0.31-0.75 and hetconc 0.39-0.45.
- Depth sensitivity: ranks and values hold at dp6_gq20 and dp10_gq20 except for pairs with the shallow SAMEA7456492
  (8.6x), whose KING moves by up to 0.03.
- No duplicates: no pair outside the merged sample has IBS0 near zero; SAMEA104378304 and SAMEA112262532 share a name
  stem (AnEr01U01, AnEr01U01b) but are unrelated (KING 0.026).

### SAMEA7456488-SAMEA7456490 (DEC13)

Question: first degree (separate) or weaker? For first degree: KING 0.164 is the second highest Swedish value and
k0 0.31 is nearer the full-sibling expectation (0.25) than the second-degree one (0.5). Against: KING lies closer to
the second-degree band than to the calibrator (0.221); hetconc 0.44 is within the second-degree range (0.39-0.45),
well below the calibrator's 0.55; P1, analysing the same birds, found only SWE1-SWE6 and SWE7-SWE10 first degree;
in an inbred population a half-sib or avuncular pair carries extra background sharing; and the foreign-DNA signal of
SAMEA7456488 is strongest toward SAMEA7456490, which would raise KING and lower k0. Call: `uncertain`, leaning
second degree, `cohort_effect = record`, moderate confidence; both stay in the default cohort. The independent
reviewer reached the same call. SAMEA7456486-SAMEA7456487 (KING 0.152, k0 0.36, hetconc 0.45) reads as second degree
and is recorded as `more distant relative`.

## Default cohort (DEC14)

Candidates: 20 passing wild birds (10 Swedish P1 birds, SAMEA112262534 and 9 Russian/Norwegian birds). Two close
pairs cost one sample each: SAMEA7456489 (kept SAMEA7456484, higher depth) and SAMEA7456495 (kept SAMEA7456496).
SAMEA7456490 keeps its place because its first-degree relative SWE10 is only in the failed merged sample. Selected:
18 (10 Swedish, 8 Russian-Norwegian). Extended family: the Swedish birds form a
web of second- and third-degree ties (P1: "most pairs of the Swedish LWfG analyzed have some degree of kinship"),
with no single bird linked to most others and no evidence of one parent dominating; in a population of about 110
birds this is background kinship, so no further thinning (POLICY 41). Users needing a stricter Swedish set can drop
the `record` ties in `pairs.tsv`. The Swedish part of the cohort is small and related; treat Swedish diversity
estimates with that in mind.

## Populations and PCA (DEC15)

Two populations: Swedish (11) and Russian-Norwegian (9), following P1's FST results and the report PCA (PC1 10.7%,
Swedish -0.34 to -0.15, Russian-Norwegian +0.18 to +0.25). The first-degree pair SAMEA7456484-SAMEA7456489 sits
between the two on PC1, as P1 found for SWE06; the captive and unknown-origin birds sit between them too and are
unassigned. The PCA fits 21 birds and projects SAMEA7456484 and SAMEA7456495 (close relatives of fitted birds);
SAMEA7456493 is excluded as a QC failure.

## Independent review

A Fable reviewer, given the evidence and rules but not my answers, read the identity question, the merged sample,
the DNA quality of SAMEA7456488/SAMEA7456487, the four relationship questions and all sample types. Agreement: file-
name identities with high confidence and the same two provenance changes; SAMEA7456493 a judgement failure with
`pool_seq = no`; pass with notes for SAMEA7456488 and SAMEA7456487; SAMEA7456484-SAMEA7456489 and
SAMEA7456495-SAMEA7456496 close relatives; SAMEA7456488-SAMEA7456490 uncertain leaning weaker; SAMEA7456486-
SAMEA7456487 more distant; P1 birds and SAMEA112262534 wild. Disagreements: SAMEA112262532 (reviewer: wild
(possible), low confidence; Tim confirmed unknown, DEC16); SAMEA112262533 and SAMEA104378304 (reviewer: captive;
kept captive (possible) under SPEC 6.1.1, no effect on counts). The reviewer's additional points (the SWE12 field-sex
conflict, the useless sequencing-effort column, the four-versus-five Russian count, the FROH correlation) are
recorded above.

## Sign-off

- Date and reviewer: 2026-12-22, v2-b59. Baseline commit d429668. Fresh review under SPEC 0.2, POLICY rulings up to 55.
- Sources checked: P1 (full text and Supplementary Information), P2 (repository PDF and Appendix A), P3, P4 (full
  text and Additional file 1), P5, P6 (genome note); D1 ENA run reports of PRJEB40857 including submitted file names;
  D2, D3 ENA reports and project XML; D4 GBIF records of the three NRM specimens; D5 NCBI sequence report. Every
  source was obtained; no paper is missing.
- Remaining gaps: wild or captive origin of NRM 20036732 (SAMEA112262532, DEC16); birthplaces of the two captive
  birds; P1's internal inconsistencies (four vs five Russian birds, VA IDs, field sex of the 2016 bird, inverted sex
  column), none of which changes a call. A subsequent read-group check supported the merged-sample failure.
- Independent check: a Fable reviewer read the consequential calls (identity correction, the merged-sample failure,
  DNA quality of SAMEA7456488 and SAMEA7456487, four relationships, all sample types); agreement and disagreements
  are recorded under Independent review. Tim settled the remaining origin question in DEC16.
- Counts: sequenced 24; individual WGS 24; QC pass 23 (SAMEA7456493 fails); passing wild 20; candidates 20;
  selected 18 (10 Swedish, 8 Russian-Norwegian).
- Human review on 2026-12-23. Tim approved the sample decisions and publication notes, including
  the archive crosswalk, BAM read-group check and comparison with P1 Figure S2.
- Open decisions: none.
- Validation: `python3 src/validate.py anser-erythropus` reports 0 errors, 0 warnings.
- Report: `report.html` and `papers.md` rebuilt and inspected (text of every section read: usable-count funnel,
  collections, open and settled decisions, QC failure, PCA, relatedness and heterozygosity figure captions and
  summaries, populations, notes for reanalysis, sample rows); counts trace from 24 sequenced to 18 selected.
