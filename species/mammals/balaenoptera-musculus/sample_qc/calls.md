# Calls: Balaenoptera musculus (blue whale)

Fresh review under SPEC 0.2 by v2-b62, 2026-12-22. Decisions are in `decisions.tsv` (DEC1–DEC14); reading notes and
passages in `papers_notes.md`. Sources: P1 Wolf et al. 2025, P2 Árnason et al. 2018, P3 Bukhman et al. 2024 (genome
paper), P4 Jossey et al. 2024 (reanalysis).

## Overview

22 samples: 14 eastern Pacific and 6 Western Australian skin biopsies (P1, PRJNA955240), one North Atlantic whale
sequenced from a 1970s cell culture (P2, PRJNA389516) and the reference individual mBalMus1 (P3, PRJNA1008646,
10x linked reads from a fibroblast culture). All are wild, individually sequenced WGS of this species. None fails
the fixed QC criteria. One passes with a DNA quality concern (SAMN34171317), four pass with DNA quality notes. No
close relatives. Default cohort: 20 of 20 candidates (the reference individual is never a candidate; SAMN34171317 is
withheld by its concern).

## BioProject sources

**PRJNA955240 → P1** and **PRJNA389516 → P2** by data statements naming the BioProjects; every sheet run is in P1
Table S1 or is P2's only blue whale run (papers_notes.md).

**PRJNA1008646 → P3, `sample_match` (DEC12).** Question: which paper generated SRR25748645? P3 is the genome paper
of mBalMus1, but its data statement points to GenomeArk and names neither PRJNA1008646 nor its parent PRJNA557693.
For the match: the run belongs to the reference BioSample SAMN12287136; library mBalMus1_10x_1 in an experiment
titled "whole genome sequencing with 10X linked reads"; P3 describes 10X Chromium Genome libraries from DNA of the
same animal's fibroblast culture BW-04, "four unique 10X indexes ... run on three Illumina HiSeq 3000 lanes with
paired-end 170 base pair reads"; SRA has three 10x runs with 340-base spots (2 × 170). Against: SRA gives NovaSeq 6000
where P3 says HiSeq 3000; the four indexes in one library pool versus three SRA runs. Neither suggests a different
source: no other paper describes short-read data for this specimen, and the instrument field of VGP submissions is
not always the original instrument. Call: P3 generated these data; confidence high for authorship, moderate for the
exact correspondence of runs to lanes.

## Sample type and cultured cells (DEC3)

**Biopsies (20 samples).** P1: "All samples were collected as biopsies" from the SWFSC MMaSTR collection; each animal
is a Table S1 row matched by its SRA run. Blue whales are not kept or bred in captivity, so `wild`, basis `paper`.

**SAMN07201754 (Bmu_8065, P2).** DNA from a cell culture "established by the first author, 1969 to 1974". A culture
is typed by the animal it came from; P3 and P4 both treat the animal as a North Atlantic blue whale. `wild`, basis
`paper`, note `flag: DNA from cultured cells`. Long-term cell line? P2 gives only the culture's age (POLICY 29: age
alone does not make one) and does not call it immortalised or continuous. Genotypes: autosomal relative depth
0.97–1.03, mean ALT fraction 0.47–0.49 on every chromosome, and the cleanest allele balance in the cohort (ab_shift
0.004, private heterozygotes outside 20–80% ALT 1.3%). No culture damage → `other_problem = none`. The reviewer's flag
("cell culture established in ~1970s") names no QC problem and is not counted. P4 reports for this animal the fin whale
introgression signal it finds in all present-day North Atlantic blue whales (D = 0.017, Table 4); kept as a
descriptive `introgression:` note (POLICY 48), which excludes nothing. Its heterozygosity is ordinary (filtered F
0.04), so there is no sign of recent hybrid ancestry. Sex is not recorded; X depth about half the autosomal depth and
Y-linked sites called, as in recorded males (genetic indication only, no label change).

**SAMN12287136 (mBalMus1, P3).** "The blue whale skin sample was obtained from a photographically identified free
ranging individual off the coast of Santa Barbara, CA"; fibroblasts grown for two weeks, "passaged, banked, and
expanded for Genomic DNA isolation". `wild`, basis `paper`, `flag: DNA from cultured cells`. Primary culture, never
immortalised; autosomal relative depth 0.94–1.00 and mean ALT fraction 0.44–0.47 on every chromosome: not a long-term
cell line. Confidence high for both.

## Data type (DEC2)

SAMN12287136: `WGS: 10x`, basis paper (library name, experiment title, P3 Chromium Genome Reagent Kit v2). Single sheet
run, so POLICY 11's mixed-library question does not arise. SRA strategy says plain WGS; that is the usual SRA label
and decides nothing. All other samples are ordinary short-insert WGS with one library per animal (P1 NEBNext 350 bp;
P2 300–500 bp inserts). No pools.

## QC reviewer calls

Two reviewers failed SAMN12287136: "aberrant correlation between missingness and coverage" (both). This names
missingness judged against coverage; on `WGS: 10x` data reasons about missingness are not counted (SPEC 6.4), and
"aberrant" does not count separately because the call names a specific metric. REV2 accepted the tool proposal
`qc:het_f<-0.1` (REV1 rejected it); heterozygosity/F reasons are not counted on 10x data either. With F_MISS 0.18 and
depth 29.1× the sample passes by rule. As plain WGS it would have failed on two counted reviewer calls; the data type
is therefore consequential and was checked independently (Fable agreed). The rule result does not end the matter: see
DNA quality.

## DNA quality

Comparison groups (`kinship/comparison_groups.tsv`): the 14 Pacific and 6 Western Australian P1 animals (same library
protocol), and the two FSFP-prefix libraries on flowcell HTTHTDSXY (SAMN34171317, SAMN34171324). Western Australian
animals have filtered F about 0.18–0.21 and median KING about −0.26 because cohort allele frequencies are mostly
Pacific; they are compared with each other. Whole-panel statistics match the primary panel for every sample (filtered F
within 0.016, ab_shift within 0.002).

**Damage screen.** `kinship/substitutions.tsv` shows an excess of private, allele-imbalanced C>A (G>T on the other
strand) heterozygotes in four animals, none elsewhere:

| sample | P1 ID | raw private C>A het | of which outside 35–64% ALT | private C>A after standard filters | filtered het rate | without private C>A |
|---|---|---|---|---|---|---|
| SAMN34171317 | 23982 | 1,632 | 1,595 | 1,019 | 0.1973 | 0.1864 |
| SAMN34171325 | 42284 | 282 | 243 | 224 | 0.1864 | 0.1838 |
| SAMN34171308 | 5810 | 234 | 220 | 216 | 0.2317 | 0.2284 |
| SAMN34171318 | 23984 | 235 | 216 | 153 | 0.1863 | 0.1848 |
| clean Pacific peers | | 43–104 | 17–72 | 36–76 | 0.2228–0.2325 | |
| clean Western Australian peers | | 24–76 | 14–54 | 38–45 | 0.1844–0.1913 | 0.1840–0.1906 |

(Raw columns from substitutions.tsv; filtered columns from `investigations/het_by_class.py`, which reuses the
kinship site and genotype filters.) Other classes are ordinary in these four. A C>A/G>T excess confined to private,
allele-imbalanced calls is the pattern expected from oxidative damage to DNA before or during library preparation; it
is not hybrid ancestry, which would add balanced heterozygotes in all classes, and not a library batch: SAMN34171324,
the other FSFP library on the same flowcell as SAMN34171317, has none (38 filtered), and the three milder cases are on
other flowcells. No region drives it: SAMN34171317's skewed-heterozygote share is 0.41–0.49 on every autosome
(peers 0.29–0.44).

Corroboration from an independent call set: P1 excluded 5810, 23982 and 42284 from heterozygosity for "exceptionally
high level of heterozygosity" (suggesting hybridisation and stating the data quality was ordinary), raised the ROH
threshold for 23984 as "particularly heterozygous", and found 5810 and 23982 genetic-distance outliers. These are
exactly our four animals. Prediction under P1's hybridisation reading: extra heterozygotes balanced and spread over
substitution classes, sharing alleles with an unsampled population. Observed: one class, allele-imbalanced, private.
The prediction fails; the artefact reading fits.

*SAMN34171317 (23982): pass with concern (DEC5).* About 1,000 suspect calls survive standard filters (about 7% of its
filtered heterozygotes), raising filtered heterozygosity about 6% above its Western Australian peers; without private
C>A sites it is ordinary (0.1864 against 0.1838–0.1906 for its peers treated the same way). Common-variant genotypes look ordinary (het rate by allele
frequency matches peers outside the private class), so PCA and kinship are little affected, but heterozygosity, ROH,
SFS and distance analyses are, as P1's results show. Why not a pass with note: the residual effect on filtered
genotypes is material and is what made P1 drop the animal. Why not a failure: the damage is confined to one class of
private calls, the remaining data are ordinary and adequate, and a standard orientation-bias filter or removal of
private C>A/G>T calls would make it usable. Next check: read-orientation bias of the C>A/G>T alleles in the BAM, or
remove private C>A/G>T calls before heterozygosity, ROH or rare-variant work. A §3.1 BAM check would confirm the
mechanism but would not change the call, so it was not run. Confidence moderate.

*SAMN34171308 (5810), SAMN34171318 (23984), SAMN34171325 (42284): pass with notes (DEC6).* 153–224 suspect calls
survive filters (1.0–1.8% of filtered heterozygotes, of which about 60 would be expected anyway); filtered heterozygosity stays within each population's range. The
note tells users that unfiltered analyses (as in P1) will see inflated heterozygosity. Confidence moderate. 5810 is
also the shallowest Pacific animal (11.6×), which explains its broader allele balance (ab_mid_def 0.137) without
further concern.

*SAMN34171324 (42274): pass.* Lowest depth (9.8×, 55% duplicates, median genotype depth 8); its elevated allele-balance
tails come from the few heterozygotes deep enough (DP ≥ 15) to measure, about twice its median depth. No C>A excess,
skew uniform across classes, filtered F in line with its peers. Ordinary low-depth effects.

**SAMN12287136, the reference individual: pass with notes (DEC4).** Observations: filtered F −0.23, filtered het rate
0.30 against 0.22–0.23 in Pacific peers, het_ratio 1.29 on jointly called sites, F_MISS 0.18 at 29× mean depth
(median genotype depth 18), ab_mid 0.69 against 0.75, private heterozygotes outside 20–80% ALT 41% against 2–5%.
Prediction for the reference individual (POLICY 38): it is homozygous ALT almost nowhere (filtered hom-ALT rate
0.0003), so at sites where the assembly carries the population's rarer allele it is heterozygous where other animals
are homozygous ALT, and its own rare alleles split between REF and ALT sides. `investigations/het_by_frequency.py`
(filtered het rate by ALT frequency among 12–13 Pacific animals) confirms this: 0.820 at 0.7–0.9 and 0.935 at 0.9–1.0
against 0.33–0.37 and 0.13–0.17 in peers; below peers at low frequency (0.077 against 0.105–0.110 in Pacific peers at 0–0.1); like peers
at 0.3–0.5 (0.46 against 0.43–0.45). The F signal is therefore mainly the reference construction, aggravated by a
called-site set that under-represents rare-ALT sites (uneven linked-read coverage). Separately, raw calls carry excess
allele-imbalanced private heterozygotes of every substitution class (T>A 316 of 344 skewed), a uniform spectrum
pointing to library noise rather than damage; after standard filters 1,031 private heterozygotes remain against about
500–760 in peers (some hundreds of excess calls, about 2% of its filtered heterozygotes). Every autosome shows the same
missingness (0.17–0.19) and allele balance, so no region drives it. Why not fail: POLICY 47 allows failing a 10x
sample on demonstrated genotype-level distortion, but the main distortion is explained by its role as the reference
and the residual noise is largely filtered; it is usable for ordinary work when read as the reference individual.
Why not concern: the risk is understood rather than unresolved, and the animal never enters the default cohort.
Notes record the 10x library, the cultured cells, the reviewers' flag (`flag: anomalous pattern in QC review
(missingness high for depth)`) and the DNA quality note. There is no protocol-matched comparison (the only 10x sample),
which limits how far library effects can be separated from culture effects. Confidence moderate.

## Provenance

**Published versus record coordinates.** P1 Table S1 gives each biopsy's point to about 0.0001°; the BioSample
`lat_lon` values are the same points rounded to 0.1°. The published points are used (basis paper) and the attention
column says so.

**Hemisphere (DEC7): SAMN34171310 (11896), SAMN34171311 (12001), SAMN34171312 (12026).** Records give 7.1 N 80.6 W,
1.3 N 92.3 W and 1.8 N 86.1 W; P1 Table S1 gives negative latitudes and Fig. S1 plots three Pacific points below the
equator. For 11896 the record point lies off Panama while its record country is Peru; the southern point lies about
60 km off northern Peru. The record dropped the S for all three. Published points used; record discrepancy in
attention and location_notes. Confidence high.

**Offshore "Mexico" (DEC8): SAMN34171313 (16166), SAMN34171314 (16227).** Record and P1 agree on points at 8.35 N
93.95 W and 9.88 N 96.02 W, about 690 and 640 km from the nearest mainland coast (Natural Earth 1:110m), far outside
Mexican waters. The record country cannot describe these points; place given as Pacific Ocean, the record country kept
in location_notes. 38139 (13.17 N, about 345 km off southern Mexico) keeps Mexico. Confidence high that the points are
offshore; the label is a presentation choice.

**Reference individual's coordinates (DEC9).** The record point 34.41938 N 119.69905 W is the centre of the city of
Santa Barbara, about 1.5 km inland; the whale was biopsied "off the coast". A geocoded town is not the biopsy position
(SPEC 6.5), so coordinates are omitted and the place kept as "USA: California, off Santa Barbara" from the record.

**SAMN07201754 (DEC10).** P2, its BioSample and the mitogenome record give no place. P3 calls the reads "Atlantic blue
whale reads"; P4 lists the run as a Northeast Atlantic sample from "Iceland" (collection date "Unknown"), without a
source. Árnason's cultures came from North Atlantic whaling material (P4 lists P2's sei whales as "North Atlantic
1969–1974"), which makes Iceland plausible, but only P4 says it. Location "North Atlantic Ocean" (paper, P3 and P4);
Iceland kept in location_notes. Fable recommended the same. Confidence moderate for the ocean, low for Iceland.

**SAMN34171318 (23984)** has no coordinates in P1 ("NULL") or the record; place "Australia: Western Australia" from
P1's description of its six Australian animals.

## Kinship (DEC1, DEC11)

**Panel.** Primary: chromosomes 1–21 (CM020941.2–CM020961.2); X CM020962.2 and partial Y CM020963.2 excluded in
full; MT CM018075.1 is in the VCF header but has no records in the QC VCF (correct ID, nothing to analyse). Recorded
sexes fit: males show X depth about half the autosomal depth (0.50–0.61) and called Y-linked sites; females X depth
about 1 and Y sites mostly missing. SAMN07201754 (sex not determined) looks male; SAMN34171327 (sex missing) looks
female. Male X heterozygosity about 0.11 reflects the PAR and X-linked paralogs; the Y sequence behaves like a PAR in
males (called heterozygous), consistent with P3's description of where it was split off.

**Calibration (DEC1).** 231 pairs, all scorable (21 partners each). Within the Pacific (91 pairs) filtered KING median
−0.017, range −0.043 to 0.053; within Western Australia (15 pairs) median −0.010, range −0.038 to 0.024; between
oceans −0.085 to −0.31. The pipeline's PLINK KING agrees (recomputed raw KING within 0.016). No pair is anywhere near
first degree (which would sit about 0.25 above background with k0 near 0 or 0.25) or identity. Whole-panel values
match the primary panel (top pairs 0.0535 and 0.0393). Leads involving the reference individual reflect its inflated
heterozygosity (fewer opposite homozygotes with everyone, median IBS0 0.039 against 0.042), not relatedness; its
highest pair (SAMN34171323, 0.016) is 0.032 above its own median and is kept as unrelated or distant, low confidence.
SAMN07201754 has no within-ocean partner, so its leads are between-ocean pairs by construction.

**Distant relatives (DEC11).** SAMN34171319 × SAMN34171323 (25437, Oregon 2001 ♀; 38139, southern Mexico 2003 ♀):
KING 0.053, 0.07 above the Pacific median, IBS0 0.0305 and k0 0.75 about 27% below the Pacific medians, stable at
dp6_gq20 (0.054), dp10_gq20 (0.056) and on transversions (0.051) — second or third degree; `more distant relative`,
`record`, confidence moderate. SAMN34171315 × SAMN34171326 (17958 and 66681, both biopsied off Baja California in July,
2000 and 2006, ♀): KING 0.041, k0 0.79 — third degree or a little closer; `more distant relative`, `record`, low
confidence. These two pairs also drive PC4 of the report PCA. Neither costs a sample.

**Other reviewed pairs.** SAMN34171321 × SAMN34171324 (WA, 0.024; SAMN34171324 shallow) is comparable to Pacific
background pairs (0.021, 0.018): unrelated or distant. SAMN34171315 × SAMN34171316 (17958, 17960) were biopsied the
same day at the same point; KING −0.012, k0 1.02: unrelated. No shared identifiers between records.

## Default cohort (DEC14)

Candidates: 20 passing wild animals (the reference individual excluded under POLICY 38; SAMN34171317 withheld by its
DNA quality concern). No `separate` links, no filtered F ≥ 0.90, no insufficient-kinship flags, so all 20 are selected:
14 Pacific (including 5810), 5 Western Australian and 1 North Atlantic. Family structure: two record
pairs only; no over-sampled family. The North Atlantic population is represented by one animal from a cell culture;
users should not treat it as a population sample. Some members are distantly related (DEC11); the set is pruned for
close relatives only.

## Populations (DEC13)

Eastern Pacific (15, including the reference individual), Western Australia (6), North Atlantic (1). P1's LEA (K = 3)
and PCoA give exactly these clusters and nothing finer; our report PCA agrees (PC1 14% Western Australia; PC2/PC3 the
North Atlantic animal). Residual structure: the three Peru/Ecuador biopsies sit at one edge of the Pacific cloud on
PC2/PC3, axes of about 5% each, no stronger than PC4 (two distant-relative pairs). They may carry eastern South
Pacific ancestry; three animals and no published split do not support a separate population.

## Report PCA

Fit 21 animals (all passing samples except SAMN34171317, excluded by its concern), 61,094 sites after MAF/call-rate
filters and 5 kb thinning. PC1 14.0%, PC2 5.6%, PC3 5.4%, PC4 5.2%. The reference individual fits within the Pacific
cloud.

## Independent review

Fable (read-only, given the evidence and rules before any answer) agreed with each call: `WGS: 10x` and no counted
reviewer calls for SAMN12287136, which passes with a DNA quality note (it noted the counter-argument for concern: a
lone 10x sample has no protocol-matched comparison); pass with concern for SAMN34171317 ("A large share would move it
to fail; nothing plausible moves it to plain pass"); DNA quality notes for 5810, 23984 and 42284; plain pass for
42274; both cultured-cell genomes `wild` with `flag: DNA from cultured cells` and neither a long-term cell line. It
pointed out the match between our four C>A animals and P1's heterozygosity exclusions, now used above. On provenance it
advised "North Atlantic" rather than Iceland for SAMN07201754; adopted. No remaining disagreement.

## Sign-off

- 2026-12-22, v2-b62. Fresh review under SPEC 0.2 from baseline commit d429668; POLICY rulings 1–55 applied.
- Sources checked: P1 full text and supporting information (Tables S1–S5, Fig. S1), P2 full text and supplementary
  materials, P3 full text and supplementary methods, P4 full text; reuse papers Westbury et al. 2019 and
  Nigenda-Morales et al. 2023; ENA run reports and experiments for all three BioProjects (D1–D5); BioProject record
  PRJNA1008646 (D6); NCBI assembly sequence report (D7, fetched 2026-12-22); GenBank MF409242/X72204 (D8). No paper was
  unobtainable; no missing papers.
- Remaining gaps: P2 gives no locality, date or sex for its cell-culture whale (Iceland only from P4, unsourced);
  P3's instrument (HiSeq 3000) differs from SRA (NovaSeq 6000); no BAM-level read-orientation test for the C>A
  artefact (it would not change DEC5); the reference individual is the only 10x sample, so library and culture effects
  cannot be separated by a protocol-matched comparison.
- Independent check: Fable reviewed the consequential DNA quality, data type, sample type and provenance questions
  read-only and agreed with every call; its provenance advice for SAMN07201754 was adopted. No outstanding review need.
- Counts: sequenced 22; QC pass 22; passing wild 22; candidates 20; selected 20 (14 Eastern Pacific, 5 Western
  Australia, 1 North Atlantic). DNA quality: 1 pass with concern (SAMN34171317), 4 pass with notes.
- Open decisions: none.
- Validation: `python3 src/validate.py balaenoptera-musculus` 0 errors, 0 warnings. Material notes: the reference
  individual passes only because the 10x exception removes two reviewer fails (DEC2, DEC4); three records carry a
  hemisphere error and two a wrong country (DEC7, DEC8).
- Report: `report.html` and `papers.md` rebuilt and inspected (headline 20 usable in 3 groups of 22 sequenced; sources,
  decisions, QC flags, map, PCA with the North Atlantic animal pinned at the PC2 edge, heterozygosity, QC and
  relatedness figures, and per-sample notes checked).
