# Calls: Rhamphochromis sp. 'chilingali'

Fresh review under SPEC 0.2 by v2-b90, 2026-12-22, baseline d429668. Source keys are in `sources.tsv`;
reading notes and exact passages in `papers_notes.md`.

The species is undescribed and known only from satellite Lake Chilingali, west of Nkhotakota, Malawi.
It has not been collected in the wild since 12 January 2011 and is believed extinct in the wild after
the lake's dam collapsed in 2014 [P3:MC858] [P4]. All ten wild samples below were caught before that
(July 2004 and June 2009), so "extinct in the wild" is no reason to doubt their wild origin.

## Sources and attribution

- **PRJEB21343 (9 samples) → P2, Blumer et al. 2025, `data_availability` (DEC7).** The data statement
  sends readers to Table S1 for accessions, and Table S1 lists all nine BioSamples with sequence IDs equal to
  their BioSample titles. PRJEB21343 is a long-running umbrella project (1016 runs), so membership alone
  would not attribute them; the Table S1 rows do. All nine runs are one ENA submission released 2025-03-14.
- **PRJNA1241418 (2 samples) → P1, Yang et al. 2026, `data_availability` (DEC8).** The data statement
  names the project; Table S3 rows BR_6A and BR_6C match the isolates and the raw read counts exactly
  (68849738 and 64804816, twice the run spots and identical to the pipeline's read counts). The third
  batch-mate BR_6B (SAMN47584602) is in the project but not on the sheet.
- P1 was the `papers_consulted` lead for both projects in congen-metadata; it is the source of
  PRJNA1241418 only and is rejected for PRJEB21343 (its Table S3 lists none of the nine).

## Sample types

### SAMEA117806297 (specimen "aqm"): captive, lab stock (DEC1)

Question: wild, captive or bred line?

Evidence for an aquarium-strain fish. P3, written by the team that sampled Lake Chilingali, says one of the
Blumer et al. specimens came "from an aquarium strain". No source names which, but only one of the nine fits
every detail: its specimen ID is "aqm" where the others are field batch codes (A3A ... C6); it is the only
one with collection date "not provided" where the others carry 2009-06-01; and genetically it alone stands
apart from all ten wild fish (filtered KING -0.054 to -0.079 with every partner, k0 1.05-1.15, more
opposite homozygotes than expected) with a real heterozygosity deficit (filtered F 0.074, heterozygote
ratio 0.89 against batch peers) at the same depth and in the same sequencing batch. That is what a drifted
captive stock of the same species should look like; its private-site count is not raised (3013 against
3055-3552), so neither another species nor recent hybrid ancestry (for example with R. longiceps, which
mated with it in aquarium trials [P4]) is indicated. The match is an inference, stated as such in
`type_evidence` and `attention`.

Competing origins. Wild-born and later kept: not credible, since P3 calls it a strain and no wild fish has
been caught since January 2011. Ornamental (pet-trade) line, which would be `bred line`: the species has
"become established as an ornamental (pet) aquarium species" [P4], and P2 bought four samples "through the
aquarium trade". Against it: the same passage says the species is "maintained in a number of research
facilities"; the authors' own work used research stocks (Cambridge aquarium stocks for Hi-C [P2], a captive
strain at Bangor [P6]); and Table S1 has a four-fish series D16-A01-A04 with trade-style localities that fits
"four samples ... through the aquarium trade" better than aqm. I favour a research stock and publish
`captive` with `type_basis = paper` and the note `lab stock`. The holding facility is not named, so the
kind note is the least certain part; the choice between `captive` and `bred line` does not change any count
because neither is a default-cohort candidate. How sure: high that it is captive-born, moderate on the kind.

### SAMEA117806289-SAMEA117806296 (A3A-C6): wild (DEC2)

These eight carry collection date 2009-06-01 and the Lake Chilingali description in their records. G. Turner
visited the lake in June 2009 [P4], fish were bought from fishermen there on 22-24 June 2009 [P6], and P3
says the Blumer et al. specimens were "7 collected from the wild and one from an aquarium strain", with
tissue "collected in batches" (matching the batch codes A3, F7, G3, C6). P2 itself does not establish their
origin (blank location in Table S1, "(mostly) wild-caught", field trips 2016-2017), so it is cited only for
the specimen IDs.

The one discrepancy: P3 counts eight Blumer genomes (7 wild) where Table S1 lists nine, and its total of 11
(8 + 3 Yang) is one short of the 12 published (9 in P2, 3 in P1 Table S3). The Blumer count is the one in
error. Nothing singles out any of the eight dated fish as non-wild: all share the 2009 date and field codes,
and genetically they are homogeneous with each other and with the 2004 wild fish (filtered KING -0.015 to
0.036), whereas the known captive fish is clearly apart. A second captive fish among them would be expected
to look like aqm. The alternative is hypothetical, so `wild` stays unqualified (`type_basis = paper`).
How sure: high.

### SAMN47584600, SAMN47584601 (BR_6A, BR_6C): wild

P1's field-sampling methods (gill nets, scuba or fishermen, 2004-2011) and Table S3 (Lake Chilingali,
8 July 2004) cover these two by isolate and exact read counts. Not a judgement call; listed for completeness.

## Provenance

- **SAMN47584600, SAMN47584601 (DEC3).** The records read "Tanzania: Lake Chilingali". Lake Chilingali lies
  in the Malawian part of the Lake Malawi catchment, west of Nkhotakota [P4], and the species is known only
  from there [P3]; there is no second candidate, so the country is a record error and the place comes from
  P1 Table S3 (`location_basis = paper`). Coordinates -12.9400, 34.2100 are the published position of the
  lake, "Lake Chilingali (12.94°S, 34.21°E)" [P6], from the same research group; the lake is about 5 km long
  [P1 Fig. 1 legend], and `location_notes` says the exact capture point is unknown. The record date of
  SAMN47584600 (2004-07-14) differs from P1 (8 July 2004); both fall in the documented July 2004 visit and
  neither type nor place depends on it (flagged in `attention`).
- **SAMEA117806289-296.** The record's own point (-12.94, 34.21) agrees with P6's lake position.
- **SAMEA117806297.** Captive-bred, so the record's Lake Chilingali point is read as the founders' origin:
  the species "is not known from any other location" [P3]. `location_notes` says so and that facility,
  founding date and generation are unrecorded. No facility coordinates are used, and nothing from the
  reference animal's Cambridge record is transferred.

## Data type and pooling

All eleven are individual WGS: Sanger NEB Ultra II 450 bp libraries on HiSeq X Ten [P2], or Novogene
150 bp paired-end on NovaSeq 6000 [P1]. "Batch" in both studies means tissue from several fish collected
together: P1 states "Individuals were sequenced as individuals, there was no data pooling among
individuals", and P2 gives each fish its own specimen ID and BioSample. The batch-mates were recorded as
documented links (`kinship/known_pairs.tsv`) to check for duplicated or mixed tissue; all are distinct,
unrelated fish with ordinary allele balance (see Kinship).

## Panel

`kinship/panel.json`: nuclear mode, chromosomes 1-22 (OZ017715.1-OZ017736.1) primary, mitogenome
OZ017737.1 organellar, no sex-linked sequence. The fRhaChi2.1 assembly labels no sex chromosome; Lake Malawi
haplochromines use several sex systems that vary within species, none is documented for this one, and no
sheet sample has a recorded sex (BioSample missing or absent; P2 Table S1 "U"), so sex linkage could not be
checked. Any undetected sex linkage on one chromosome is unresolved; it does not affect any call here (no
relationship or quality question hinges on one chromosome). The whole panel (plus unplaced scaffolds) gives
the same ranking (top pairs 0.0358, 0.0306, 0.0275).

## DNA quality (DEC5, restated as DEC9)

No sample fails a fixed criterion (depth 8.7-16.0×, F_MISS 0.058-0.093) and the reviewers made no calls
and no proposals (`reviews.json`). Comparison groups (`kinship/comparison_groups.tsv`): the eight June 2009
field samples, the PRJEB21343 HiSeq X batch (nine) and the PRJNA1241418 NovaSeq batch (two).

- **SAMN47584600, SAMN47584601.** Pipeline F is 0.097 and 0.118 at about 9×; after the DP ≥ 8 filter it is
  -0.099 and -0.071 and the heterozygote count on jointly called sites matches peers (het_ratio 1.02, 0.98),
  so the raw deficit is heterozygote dropout. Their allele-balance tails are wider than the HiSeq batch
  (ab_low_tail 0.12 and 0.10 against 0.053-0.064; ab_mid 0.55 and 0.53 against 0.67-0.70; ab_shift 0.076 and
  0.071 against 0.035-0.057), but those measures rest on only 875 and 784 heterozygotes at DP ≥ 15, about
  twice their median depth, a small selected set likely enriched for collapsed repeats. Predictions that
  would support a sample problem fail: heterozygote Ti/Tv is ordinary (1.68, 1.71 against 1.68-1.77); the
  share of private C>T heterozygotes that are allele-skewed is higher (0.38, 0.40 against 0.31-0.33), but
  skewed heterozygotes are not enriched for transitions (Ti fraction 0.59, 0.61 against 0.61-0.62) and
  private Ti/Tv is lower, not higher (1.45, 1.60 against 1.71-1.88), so the wider skew is binomial noise at
  low depth, not damage; and their filtered kinship with the 2009 fish is like that among 2009 fish
  (median filtered KING 0.001 and 0.005). Batch (different library, platform, 15-17% duplicates) and depth
  explain the rest. Pass, no note.
- **SAMEA117806297.** Filtered F 0.074 at 16× in the same batch as its peers; lower heterozygosity, more
  opposite homozygotes with everyone, ordinary allele balance (ab_shift 0.035, among the lowest), no excess
  private variants. A mixture would raise heterozygosity and sharing instead. Read as captive-stock drift
  (DEC1). Pass, no note.
- **SAMEA117806289-296.** Ordinary on every diagnostic; tight within their group.

No chromosome-level check was needed: no concern or failure was proposed on genetic grounds.

## Kinship (DEC4)

Calibration (`kinship/kinship.html`, primary `filtered` setting). Among the ten wild fish, filtered KING
runs -0.015 to 0.036 and IBS0 0.026-0.033 (k0 0.76-0.97) over about 57,000 joint sites per HiSeq pair and
20,000-35,000 with the 9× fish. No pair approaches second degree (about 0.125), let alone first degree or a
same-genome pattern (every pair has hundreds to thousands of opposite homozygotes). Ranks hold at dp6,
dp10 and on transversions; the strict setting pulls every pair down together. The highest pair, F7A-G3A
(SAMEA117806291, SAMEA117806293, 0.0358), crosses batches; the shallow pair SAMN47584600-SAMN47584601 is
0.026 filtered and 0.046 on the 6,908 sites at DP ≥ 10, still far below second degree. Whole-row shifts:
SAMEA117806297 is negative with all partners (population differentiation, DEC1); SAMEA117806293 has the
highest median KING (0.020), within the spread. PLINK's unfiltered KING puts the two 9× fish at -0.05 to
-0.09 with everyone; that is dropout, gone after filtering. Batch-mates (A3A/A3B, F7A/F7B, G3A/G3B/G3C,
BR_6A/BR_6C) are distinct, unrelated fish, so no duplicated or mixed tissue. All 15 reviewed pairs:
`unrelated or distant`, `cohort_effect none`. Limits: ten wild fish from one small lake, so background
kinship is the only reference, and third-degree ties cannot be excluded for the top pairs.

## Default cohort

Candidates: the ten wild, passing fish (SAMEA117806297 is captive). No `separate` links, no haploid-like
or insufficient-kinship animals, no genome sample or trio parent on the sheet. Selected: all ten. No
`selection.tsv` changes; no family is over-represented.

## Populations (DEC6)

One population, Lake Chilingali, for the ten wild fish: one small lake, the species' only locality, and the
2004 and 2009 fish are genetically one group. The report PCA is nearly flat (PC1-PC4 each 10-11% of
variance); PC1 puts the captive fish at one end and the two 2004 fish together at the other, consistent with
a drifted captive stock and a separate shallower batch rather than a population split. The aquarium-strain
fish is left unassigned: a captive, drifted unit represented by one animal.

## Independent review

A Fable reviewer read the sources and rules (not my answers) and answered five questions:

- Q1 SAMEA117806297: captive-born well supported; leaned `captive` with `type_basis = paper`, calling
  `captive (possible)` also defensible; no `origin unknown` note; `lab stock` the closest kind note but not
  stated for this animal (or `research colony`). It suggested the D16-A01-A04 series as the likelier four
  aquarium-trade samples, which I checked in Table S1 and adopted as supporting reasoning. Agreed.
- Q2 the eight 2009 fish: `wild`, unqualified, basis P3 and P4 with the record date as link; P3's count
  creates no credible competing origin. Agreed.
- Q3 the two 2004 fish: `wild`/`paper`; location Malawi: Lake Chilingali, `paper`; coordinates optional,
  acceptable as the published lake position from P6 with a note. Agreed and used.
- Q4 SAMEA117806297 location: Lake Chilingali point with `record` basis and a founders' note. Agreed.
- Q5 genetics: all three unusual samples pass, no concern; no relatives or duplicates; it judged a DNA
  quality note for the 9× fish harmless but redundant. Agreed (no note).
- One disagreement on a fact: the reviewer said P3's counts are off "in both halves" (8 + 3 stated, 9 + 2
  archived). P1 Table S3 lists three chilingali genomes (BR_6B is in the project but not on our sheet), so
  P3's Yang count is right and only its Blumer count is wrong. This does not change any call.

## Sign-off

- Date and reviewer: 2026-12-22, v2-b90. Baseline commit d429668. Fresh review under SPEC 0.2, POLICY rulings
  1-55.
- Sources checked: P1 (full text and all supplements), P2 (full text, Supplementary Materials, Table S1),
  P3, P4, P6 (preprint of P5); D1, D2 ENA run reports; NCBI BioProject and BioSample XML; ENA sample XML;
  assembly reports. Remaining gaps: P5 (Zootaxa) paywalled, read as preprint P6; Genner et al. 2007 not
  obtained (bot checks) and not needed; no source names the facility of the aquarium-strain fish or maps
  "aqm" to it explicitly.
- Independent check: Fable reviewer on sample types, provenance and DNA quality (above); agreed on every
  call. No outstanding review need.
- Counts: sequenced 11; QC pass 11; passing wild 10; candidates 10; selected 10.
- Open decisions: none.
- Validation: `validate.py` 0 errors, 0 warnings. Report (`report.html`, `papers.md`) built and inspected:
  usable 10 of 11, one population, no open decisions, four figures (PCA, relatedness, heterozygosity
  compare, map) render with their captions.
