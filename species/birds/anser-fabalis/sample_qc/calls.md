# Calls: Anser fabalis (Taiga Bean Goose)

Fresh review under SPEC 0.2 by v2-b92, 2026-12-22, baseline d429668. Ten samples: two from PRJEB20373 (2016
library, P2/P3) and eight from PRJEB35788 (2020 library, P1). Decision IDs refer to `decisions.tsv`; source keys
to `sources.tsv`. Reviewer records (`reviews.json`) hold no calls and no proposals for any sample, so QC criterion 3
is unmet everywhere.

## Sources (DEC1, DEC2)

- PRJEB35788: P1's data statement names the project; Table S1 SampleNames equal the BioSample names
  (AnFa01U02-U09); Table S2 read counts are 3-9% above the sheet counts for every bird with the same largest and
  smallest samples and the same lowest-mapping bird (AnFa01U04). `data_availability`.
- PRJEB20373: the BioProject links P2 (2016) and P3 (2017). Both describe the same 19 blood-sample genomes with
  identical Tables S1/S2; P2 first reports sequencing them, P3 carries the data statement. P2 is the source
  (`bioproject_link`), P3 corroborates. P2's Table S2 read counts are 84.5% of the sheet counts for both bean geese.
- P4 (2023) and P6 (2022) reuse these projects. P5 (abstract only) is population context.

## AnFa01U01, SAMEA104378308: which animal, and its origin (DEC3)

**Question.** Two accounts attach to this BioSample. P2/P3, which generated our sheet runs (ERR2193528-30, 2016,
100 bp), say the Taiga Bean Goose was a blood sample from a captive bird ("All samples were collected from captive
birds, except for Greater White-fronted Goose and Barnacle Goose. All breeders insured us that hybridization is
avoided at all times"; Table S1 "Collection Müskens"). P1/P4 list AnFa01U01 as NRM 20006276 (Museum Stockholm,
Kristianstad, Trolle-Ljungby, Sweden); GBIF (D4) dates that specimen to 1986-11-21, a male kept as skeleton and
muscle.

**Evidence that the two accounts describe different birds.**
- ENA (D1) files a 2020 run, ERR3849979 (45.9 Gb, 350 bp insert), under the same BioSample. P1 Table S2 gives
  AnFa01U01 312 M reads at 38.3×, which fits that run and not our 2016 runs (277.6 M reads, ~17×). Our sheet and
  the pipeline use only the 2016 runs, so nothing was combined.
- P2 used blood; the NRM specimen is skeleton and muscle.
- In 2023 the same group filed re-used sample names for new animals under new BioSamples with a "b" suffix (D1),
  and P4's provenance for those names differs from P2's (Greylag AnAn01U02: "Collection Brenders" in 2016, "NRM
  20006278, Öland" in 2023). The 2020 "AnFa01U01" looks like the same practice filed under the old BioSample.
- Genotypes of our runs (prediction: a wild migrant from a large flyway population should look like the eight wild
  birds; a bird from small captive stock may be inbred and may share recent ancestry with other captive birds):
  - filtered F 0.263 at median genotype depth 17× (others -0.064 to -0.019); stable across settings (dp10 0.258,
    strict 0.257, transversions 0.256), so not depth dropout. Its 2016 batch-mate AnSe01U01 at the same depth has
    -0.046, so not the library.
  - Heterozygosity is uneven along the genome: `investigations/ref_haplotype_scan.py` (10-Mb windows, GQ ≥ 20,
    DP ≥ 8) finds 18 of 117 windows with heterozygosity below 0.10 (0 of 468 windows in four depth-matched peers),
    including about 40 Mb of chromosome 1 (50-90 Mb, heterozygosity 0.000-0.004). Long runs of homozygosity mean
    closely related parents.
  - 24 of 117 windows have homozygous-ALT rate below 0.02 while heterozygosity stays normal (median 0.20); peers 1
    of 468. Whole chromosomes 9, 15, 20 and 22 are near zero (per-chromosome rates 0.006-0.021 against about 0.11 in
    peers). One haplotype there is identical to the reference assembly, built from SAMEA113398846 (a male sampled
    at the Wildfowl & Wetlands Trust, Gloucestershire, in August 2022): recent shared ancestry with the reference
    individual. Genome-wide homozygous-ALT rate 0.067 against 0.108-0.122.
  - A wild bird shot in Sweden in 1986 is not expected to carry 40-Mb runs of homozygosity or chromosome-length
    haplotypes shared with a bird sampled 36 years later in England. A bird from European captive stock is.

**Call.** Our runs are the P2/P3 captive bird. `captive`, `type_basis = paper`: the generating paper says captive
birds supplied by breeders, and the genotypes remove the wild-born-but-held alternative that would otherwise call
for `(possible)` (genetics support the paper's account, they do not set it). Note `captive facility` (private
collection). No provenance: the collection is a holder, and the Kristianstad locality belongs to the other animal.
DNA quality note on the inbreeding and reference-identical haplotypes (DEC9): users comparing reference bias or
homozygosity should know. Not a candidate for the default cohort. Confidence: high that the NRM account does not
describe our runs; moderate-high on `captive` over `captive (possible)`. My first draft was `captive (possible)`;
I changed it after the independent review (below), which argued POLICY 49 (breeder stock, nothing suggesting a
wild import) plus the genetic evidence of captive breeding.

## AnSe01U01, SAMEA104378310: origin (DEC4) and species (DEC5)

**Origin.** Same P2/P3 statement: a captive Tundra Bean Goose from Collection Müskens, birthplace not recorded.
Unlike AnFa01U01 the genotypes show no inbreeding (filtered F -0.046), so nothing beyond the breeder context
favours captive birth over a wild-born bird taken into the collection. `captive (possible)`, judgement, notes
`captive facility` and `origin unknown: may be wild-born or captive-bred`. No provenance. Confidence moderate;
plain `captive` would also be defensible.

**Species.** The record's organism is *Anser fabalis* but its title is "Tundra Bean Goose" and its name AnSe01U01;
P2 identifies it as *Anser serrirostris* (subspecies *rossicus* sampled). NCBI Taxonomy treats *A. serrirostris* as
a species (D6). POLICY 27 needs genetics that clearly separate it from the focal species' observed range.
- Filtered KING with the eight PRJEB35788 Taiga birds -0.036 to -0.054; among those eight -0.002 to -0.040
  (touching at -0.036/-0.040). IBS0 0.041-0.044 against 0.035-0.041; k0 1.08-1.17 against 0.92-1.10. Every value
  sits at or just past the edge of the Taiga range.
- private_sites 5397, the most (Taiga 2323-4320; AnFa01U02 4320 at a higher call rate); homozygous-ALT rate 0.122
  against 0.108-0.117.
- Pipeline PCA PC1 isolates it, but eigenvalues are flat (1.28, 1.24, 1.18): each axis isolates one bird in a
  cohort of ten. With U03 restored, the report PCA separates AnSe01U01 on PC1 (12.7%) and AnFa01U01 on PC2 (12.3%).
- Confounds: it is the only normal bird of the 2016 library (100 bp reads, opposite GC bias), its batch-mate is the
  inbred AnFa01U01, and it is captive. P1 measured genome-wide FST 0.033 between the taxa and argues for subspecies.

**Call.** The shift is consistent and in the direction expected, but small and confounded; it does not "clearly
separate" the bird. `other_problem = none`, note `recorded as Anser serrirostris`. It is not a default-cohort
candidate anyway (captive). Users treating Taiga and Tundra Bean Goose as separate species should drop it.
Confidence moderate-high.

## AnFa01U02, SAMEA6505024: origin and provenance (DEC6)

P1 says its samples were "legally hunted geese during their migration" collected "in years 2010–2013", but its
Table S1 gives AnFa01U02 as NRM 20006268, Museum Stockholm, Location "NA", Country Sweden, and GBIF (D4) dates the
specimen to December 1996 with no country or locality. The methods statement therefore does not demonstrably cover
this bird. The tissue collection dates could refer to retrieval of archived material. Both museum
specimens in Table S1 predate that interval [D4]. The study's description of the nine Taiga Bean Geese
as hunted migrants gives some support for wild origin, but no record ties this specimen to a hunt.
Its December date and lack of a captive label carry little weight on their own. Its genotypes fit
the Finnish migrant group (filtered F −0.064, KING −0.002 with AnFa01U05), which informs population
assignment but cannot establish wild birth.

Tim confirmed `wild (possible)` at review (DEC6). Keep locality and country empty. Sweden in the study
table could refer to the museum. The catalogue gives no collection locality or country (POLICY 9).
The specimen remains eligible for the default cohort.

## Finnish birds, SAMEA6505025-SAMEA6505031 (DEC7)

P1 Table S1 rows match by name; collected by J. Honka/University of Oulu from legally hunted birds on migration,
species by mtDNA. `wild` by paper. Location is the Table S1 hunting locality with country, no coordinates (none
given, none geocoded). `location_notes` says the breeding origin is unknown, as P1 itself states.

## DNA quality

**Comparison groups.** `library_2016` (2), `library_2020` (8), `finland_hunted` (7) in
`kinship/comparison_groups.tsv`. The 2020 libraries share a GC-related coverage bias: per-chromosome median depth
rises with chromosome GC content (Spearman ρ +0.95 to +0.98 over the 30 primary chromosomes longer than 4 Mb, using
`chromosome_stats.tsv` median_dp and GC% from D5; the independent reviewer, using all 37 autosomes, got +0.47 for
AnFa01U02 and +0.71 to +0.91 for the others). The 2016 libraries show the opposite, mild trend (ρ -0.98 on my
measure, -0.93 on the reviewer's). The severity varies: chromosomes 1-7 (most of the genome; 1-9 are 74% of the
panel) are at 22-24× in AnFa01U02, 15-21× in U05/U07, 10-15× in U06/U08, 7-10× in U04, 6-8× in U09 and 3-5× in U03.

**AnFa01U03, SAMEA6505025. Pass with notes (DEC14 supersedes DEC8).** The original review failed
the bird because of heterozygote dropout across most of the genome. Tim restored it after comparing
the evidence with two greylags that passed with similar coverage limitations.

- Mean depth is 27.05× and the median called genotype has depth 6×. Chromosomes 1–7 have median depths
  of 3–5×, while some GC-rich microchromosomes reach 84×. Raw F is 0.258 and filtered F is −0.047.
  The standard kinship filters retain 10.9% of QC genotypes, compared with 8.0% and 10.1% in
  AnAn01U05 and AnAn01U09. Kinship estimates after filtering fall within the Taiga background.
- The original review conflated two balance summaries. The tail statistic uses 486 heterozygotes at
  15–18× after site filtering (the upper cutoff is three times median depth). The central balance
  deficit of 0.190 uses 1,909 heterozygotes at depth ≥15 after site filtering. Neither describes
  the balance of calls across all deeply covered regions.
- We stratified called autosomal heterozygotes with GQ ≥20 by total allele depth before the standard
  site and allele-balance filters. At 61–120 allele reads, 95.4% of 2,091 U03 heterozygotes have
  30–70% alternate support, compared with 91.5% and 89.5% for the two greylags. This is consistent
  with useful calls in well-covered regions. It cannot assess missed heterozygotes or establish
  accuracy in repetitive regions. See investigations/coverage_balance.py and investigations/balance.tsv.
- Check regional callability and sensitivity to excluding U03. The aggregate depth is misleading.
  The default cohort includes this bird. A stricter DNA quality subset can omit it.

**Other notes, no concerns (DEC15).**
- AnFa01U09 (SAMEA6505031): chromosomes 1-7 at 6-8×, median 9×, filtered call rate 0.31, raw F 0.12 vs filtered
  -0.026. Above the 5× line everywhere and ordinary once depth-filtered: pass with a DNA quality note. A concern
  was considered (reviewer: "arguable"), but no follow-up check could change use; the depth is what it is.
- AnFa01U04 (SAMEA6505026): chromosomes 1-7 at 7-10×, filtered call rate 0.43, lowest mapping (90.4%, properly
  paired 85.1%; P1 also lowest at 83.7%). Filtered statistics ordinary: note.
- AnFa01U06 and U08: chromosomes 1-7 at 10-15×; flagged in `attention` only.
- AnFa01U01: inbreeding and reference-identical haplotypes (above); allele-balance and substitution measures
  ordinary (ab_mid_def 0.005, skew fraction 0.20): note, not concern.
- Damage screen: Ti/Tv of heterozygotes 2.23-2.48 and skewed Ti fraction 0.68-0.72 in all birds; no excess C>T
  among private or skewed heterozygotes beyond the general allele-balance dispersion of the GC-skewed libraries.
  Transversion-only heterozygosity changes by less than 0.01 for every bird.

## Panel and sex chromosomes (DEC17 supersedes DEC13)

Primary panel: chromosomes 1-37 (OZ252466.1-OZ252502.1) and the chromosome 5 unlocalized scaffold; Z (OZ252503.1
and two unlocalized scaffolds) sex-linked; MT organellar (D5). The reference is male (ZZ), and no W is assembled.
The museum records AnFa01U02 as male. This is the sole documented assignment in `kinship/sex.tsv`.
The original whole-Z comparison missed a regional reversal in heterozygosity.

AnFa01U03, AnFa01U04 and AnFa01U06 likely carry ZW. The other seven birds are consistent with ZZ.
On Z beyond 15 Mb, heterozygosity among called sites is 6.1–6.8% in the three birds, compared with
9.7–25.4% in the others. Their median called depth relative to chromosomes 1–7 is 0.75, 0.50 and
0.55 respectively, compared with 0.86–1.00 in the other seven. GC bias and genotype dropout complicate
depth comparisons, especially for U03.

At 221 of 1,532 SNPs from 2.4 to 15 Mb the same three birds are heterozygous and all seven others
are homozygous reference. This includes 113 SNPs with GQ ≥20 in every bird. The pattern occurs at
0 of 325 SNPs before 2.4 Mb and 17 of 3,238 from 15 Mb onward. W reads mapping to homologous Z sequence
could explain this excess on a male assembly. Neither the mechanism nor a recombination boundary can
be inferred with confidence. These are provisional genomic assignments only. See
`investigations/z_regions.py`, `investigations/z_regions.tsv` and `publication/z.png`.

## Kinship calibration (DEC10)

Filtered KING among the eight PRJEB35788 birds -0.002 to -0.040 (IBS0 0.035-0.041, k0 0.92-1.10); no pair stands
apart, none near first-degree values (KING about 0.25, IBS0 near zero). Rankings are stable at dp6/dp10 (the top
pair AnFa01U02-U05 is -0.0014 at dp10). Whole-row shifts: AnFa01U01 (-0.344 to -0.377, IBS0 0.063-0.069) from its
low heterozygosity, not kinship; AnSe01U01 (-0.036 to -0.054) from taxon and library. AnFa01U03 has 4,000-7,300 joint
filtered sites per pair, enough to exclude close kinship. No known pairs or shared identifiers among sheet
samples; the BioSample reuse of AnFa01U01 involves a run outside the sheet. All 14 lead pairs are `unrelated or
distant`, `none`. The reference individual is not in the cohort; AnFa01U01's haplotype sharing with it is recorded
above, not as a pair.

## Default cohort (DEC16) and populations (DEC12)

The eight passing wild or possibly wild birds (AnFa01U02–U09) have no close-relative exclusions.
All eight are selected. The two captive 2016 birds remain outside the default cohort.

The Taiga Bean Goose, Fennoscandian migrants group takes its name from the seven birds sampled on
migration in Finland (AnFa01U03–U09). AnFa01U02 groups with them genetically. Its collection locality
and migratory status are unknown. Breeding origins are unknown for all eight. We see no clear genetic
subdivision, consistent with P1's weak within-taxon structure and P5's homogeneous nuclear markers
across the Central flyway.

## Independent review before human adjudication

A Fable reviewer, given the rules and evidence but not my answers, read the same files (read-only). Its readings:
1. AnFa01U01: `captive`, paper basis, no provenance (about 80%): our runs are the 2016 captive bird; the NRM
   account belongs to ERR3849979; genetics remove the wild-born alternative. I had drafted `captive (possible)`
   and adopted its reading (reasons above).
2. AnSe01U01: `recorded as Anser serrirostris`, pass (about 80%); type `captive (possible)` (about 60%). Agreed.
3. AnFa01U03: fail by judgement (about 65%); suggested wording on low depth across most of the genome with
   heterozygote dropout. Agreed; I left out its suggested "missingness high for its depth" phrase because the
   missingness is a consequence of the same low depth. U09 note (concern arguable), U04 note at most. Agreed.
4. AnFa01U02: `wild (possible)`; "Sweden" not supportable as provenance (about 60% each). I had drafted Sweden with
   paper basis and changed it after the review.
Disagreement on a measurement only: its GC-depth correlations over all 37 autosomes are weaker than mine over
chromosomes longer than 4 Mb (above). The direction agrees and no call depends on the exact value.

## Original agent sign-off

- 2026-12-22, v2-b92. Fresh review under SPEC 0.2 from baseline d429668 (POLICY rulings through 55).
- Sources checked: P1 (data statement, methods, Tables S1-S2), P2 and P3 (methods, Table 1, Appendix A/Tables
  S1-S2), P4 (Table S1), P5 (abstract only), P6 (data mention); ENA run reports, experiment and project records
  (D1-D3, D7); GBIF NRM specimen records (D4); NCBI Datasets assembly reports (D5); NCBI Taxonomy (D6). Every paper
  needed was obtained; none is listed as not obtained.
- Remaining gaps: Collection Müskens is not located or described beyond P2/P3; the two captive 2016 birds have no
  birthplace; NRM 20006268 has no locality; all wild birds were sampled on migration or in winter, so breeding
  origins are unknown; P5 was read as an abstract only; no recorded females, so the Z label could not be tested
  against one.
- Independent check: a Fable reviewer read the evidence for AnFa01U01, AnSe01U01, AnFa01U03 and AnFa01U02 (section
  above); I adopted its readings for AnFa01U01 (`captive`) and AnFa01U02 (no provenance). No targeted GenomeArk
  check was needed. No outstanding review need beyond Tim's acceptance.
- Counts: sequenced 10; QC pass 9 (AnFa01U03 failed by judgement); passing wild 7 (all `wild` or
  `wild (possible)`); candidates 7; selected 7.
- Open decisions: none.
- Validation: `python3 src/validate.py anser-fabalis` 0 errors, 0 warnings. Material notes: three DNA quality notes
  (AnFa01U01, AnFa01U04, AnFa01U09), one `recorded as Anser serrirostris`.
- Report: `report.html` and `papers.md` regenerated and inspected (counts 10 → 9 → 7 → 7 → 7, collections, the
  QC failure, decisions, heterozygosity, PCA and relatedness figures, population, reanalysis notes).

## Human review and sign-off

Tim approved restoring AnFa01U03 with a DNA quality note (DEC14–DEC16), confirmed AnFa01U02 as
wild (possible) with unknown collection locality (DEC6), and accepted the revised Z interpretation
(DEC17). The original sign-off above records the earlier assessment. The current review has 10 QC passes,
four DNA quality notes, eight candidates and eight selected. No decisions remain open.
Publication notes include figures on coverage, regional Z patterns and AnFa01U01.
