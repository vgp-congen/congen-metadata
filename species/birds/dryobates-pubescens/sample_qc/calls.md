# Judgement calls: Dryobates pubescens (downy woodpecker)

Fresh review under SPEC 0.2, 2026-12-22, v2-b64. 21 samples from five BioProjects: 8 museum-vouchered population
samples (PRJNA917637, P1/P3), 10 USNM specimens (PRJNA1264660, P9/P10), the B10K genome female (PRJNA212874, P4/P5/D3),
one KU tissue (PRJNA464344, P6) and the VGP reference individual bDryPub1 on 10x data (PRJNA1462765). Decision IDs refer
to `decisions.tsv`; reading notes and sample tables are in `papers_notes.md`.

## Sources

**PRJNA917637 attribution (DEC7).** Two papers by the same group report sequencing the same 140 genomes (70 downy, 70
hairy): Moreira, Klicka & Smith 2023 Mol Ecol (P2, preprint P3) and Moreira & Smith 2023 Sci Adv (P1). Every BioSample
cites the P3 preprint DOI in `isol_growth_condt`, and P3's Table S1 has the same Sample IDs, so the data were probably
first used for P2. P3's data statement gives the accession as "#" and P2 could not be obtained (Wiley bot check), while
P1's statement names PRJNA917637 and its table S1 lists the eight sheet samples with depths that match the run yields
(1.34-1.36 Gb per x for all eight). I cite P1 with `data_availability` and record P2/P3 as a companion source, not a
reuse. Sure; the choice between the two papers changes nothing about the samples.

**PRJNA1462765 has no source paper.** The BioProject links only Rhie et al. 2021 (P7), which does not describe this
genome; no genome note was found; the BioProject does not say "unpublished", so `none found`.

**Not obtained.** P2 (Mol Ecol, Wiley bot check): would give the published data statement and table; no decision
depends on it. Also not obtained and not needed: the Jarvis et al. 2014 Science supplementary specimen table (bot check;
the specimen is identified by D3 and D4) and P2's Dryad coordinate file (HTTP 401/403; the BioSamples carry coordinates).

## Data type of the reference individual SAMN12629497 (DEC2)

The single sheet run SRR25382985 (library bDryPub1_10X_4) is experiment SRX21121214, whose TITLE reads "Dryobates
pubescens whole genome sequencing with 10X linked reads" (D2). The library name and the BioProject ("10X Genomics
libraries") agree; the ENA library construction protocol is empty and the design description says only "manufacturer's
protocol". The title is run-specific and names the whole-genome linked-read method, as POLICY 11 requires, so
`WGS: 10x` by record. One run only, so the mixed-library rule does not arise. The draft does not read experiment titles
and proposed plain WGS (proposal 1). The independent reviewer agreed (about 90%), noting that the title is not one of the
fields SPEC 6.3 lists.

Effect on QC rule: REV1's manual fail ("aberrant depth vs. missingness  relationship", a missingness-against-depth
reason) and REV1's accepted `qc:het_f<-0.1` flag are not counted on a 10x sample; REV2's "Single sample from a project"
names no QC problem. No criterion is met.

## DNA quality

### SAMN12629497, the 10x genome individual (DEC3): pass with notes

**Observation.** F_MISS 0.192 at 23.6x (all others 0.023-0.057 at 8.9-29.3x); proper pairs 91.3% (others 94.8-97.5%);
on the primary panel (84,742 filtered sites) filtered het rate 0.2276 against a species median of 0.1683, filtered F
-0.318, strict F -0.380, transversion-only het rate 0.228, het_ratio 1.31 on jointly called sites. The missing rate is
0.15-0.21 on every autosome (peers 0.01-0.04) and the per-site het rate is 1.04-1.37x the median of the ten
PRJNA1264660 birds on every autosome with at least 700 sites, so the pattern is sample-wide, not regional.

**My first reading** was an excess of heterozygous calls (about 30%) surviving strict filters on every chromosome, with
a heavier low allele-balance tail and many allele-imbalanced private heterozygotes, and I considered a judgement failure
for widespread distortion.

**Test of that reading.** If the sample carried extra heterozygous calls, its absolute heterozygote count should exceed
its peers'. It does not:

| | SAMN12629497 | ten PRJNA1264660 birds (15.8-29.3x) |
|---|---|---|
| raw calls, primary panel | 73,261 | 88,644-89,124 |
| raw heterozygotes | 15,436 | 15,093-15,439 |
| filtered heterozygotes | 12,781 | 12,983 (15.8x bird) to 13,879 |
| genome-wide heterozygotes, `individuals.het` N_SITES - O(HOM) | 6.13 million of 30.2 million sites | 5.91-6.43 million of 36.6-36.9 million |

The missing genotypes are almost all at homozygous sites, so every per-called-site rate (het rate, F, het_ratio, and
part of the lower median KING) is inflated through the denominator. The independent reviewer found this and also showed
that its shared heterozygotes with each peer (3,970-4,131 raw) are what peers share with each other, not the ~3,300 that
random missingness would leave. I verified the counts above from `samples_stats.tsv` (raw_called x raw_het_rate) and
`individuals.het`.

**Other diagnostics.** Allele balance is unimodal around 50% (het_hist.tsv), c_hom 0.0004 (the lowest; others
0.0012-0.0022) and hom_mixed 0.00019 (low): no sign of mixed DNA. Het Ti/Tv 1.79 (others 1.74-1.91), ct_skew_fraction
0.30 within the depth-matched range, tv_delta_het_rate 0.0007: no damage signal. The independent residue is small:
private_ab_out 0.149 on 988 private heterozygotes (others up to 0.061), about 130 more imbalanced calls than at the peers'
rate, and about 500 more private sites (2,283 against 1,655-1,843), about 4% of its filtered heterozygotes.
Being the genome individual explains filtered_hom_alt = 1 and its role as the lowest-IBS0 partner of most samples; the
missingness itself may come from the 10x library, which cannot be tested with one 10x sample and does not need to be.

**Call.** The called genotypes are ordinary; what is unusual is which genotypes are missing. That does not meet the
judgement-failure standard (POLICY 47: F or missingness alone is not enough, and no distortion of the called genotypes
is shown), and a concern is not needed because the risk is fully described by a note and no further check would change
how a user should treat the calls. Pass with notes, with the DNA quality note on biased per-site heterozygosity and F.
The draft's `flag: anomalous pattern in QC review (missingness high for depth)`, taken from REV1's manual fail, is
dropped: that reason is not counted on a 10x sample and the DNA quality note states the finding more precisely (REV1's
words stay in `reviewer_comments`; proposal 2). The sample is the genome individual, so it is outside the default cohort
whatever the outcome. Fairly sure (pass with notes against pass with concern); what would change it: read support for
heterozygotes at the missing genotypes in the full VCF, or a much larger imbalanced private excess in the full call set.

### The other 20 samples (DEC11): pass

Compared within depth-matched groups (`kinship/comparison_groups.tsv`: the eight HiSeq X birds at 8.9-10.8x and the ten
NovaSeq birds at 15.8-29.3x) and with the species (`qc_comparisons.tsv`):

- **Damage screen.** ct_skew_fraction falls with depth (0.30-0.36 at 7-9x; 0.18-0.26 at 15-27x; 0.17 for the 26.9x BGI
  bird); the oldest tissues (LSUMZ 1998 and 2006: 0.32 and 0.31) match the 2010-2014 HiSeq X birds (0.30-0.36). Het
  Ti/Tv 1.74-1.91 throughout; tv_delta_het_rate between -0.003 and 0.002. No sample shows a C>T excess.
- **SAMN32543619 (PP-SR-17)** is the most homozygous bird: filtered F 0.194 (pipeline F 0.284), het_ratio 0.83, median
  KING -0.197. The deficit is uneven across chromosomes (0.45 of the HiSeq X peers' het rate on CM026006.1, 0.67-0.68 on
  CM025999.1 and CM026020.1, 0.86-0.96 on most others), allele balance is ordinary (ab_shift -0.0005) and depth is
  typical (10.3x), as expected for runs of homozygosity rather than a genotype problem. The other Southern Rockies bird
  has F 0.066. Not a DNA quality finding; it is visible in the heterozygosity figure.
- **SAMN09081280 (KU 15939)**, 9.1x with 40,288 filtered calls: ab_low_tail 0.034 and ab_mid_def 0.075 are at the top
  of the range but in line with the other low-depth birds (ab_low_tail 0.019-0.028 at 8.9-10.8x); private_ab_out 0.061.
  Ordinary for its depth.
- **SAMN48575287 (652991)**: P9's table gives it 10.1 million filtered SNPs against 7.6-7.9 million for the other nine.
  Prediction if its DNA were mixed or its calls inflated: higher het_ratio, allele-balance shift, private sites or
  c_hom. Observed: het_ratio 1.011, ab_shift 0.0060, private sites 1,695, c_hom 0.0016, all ordinary. The difference is
  in the authors' call set, not in these genotypes; noted in `attention`.

## Sample type of SAMN09081280, KU tissue 15939 (DEC4): wild (possible)

The run is P6's "Downy Woodpecker Dryobates pubescens KU 15939" (read count equal to the run's spots). P6 names only the
provider ("All tissue samples were provided by the University of Kansas Biodiversity Institute") and studies
transposable elements. No specimen record was found: KU Ornithology catalogue 15939 is a different bird (Poecile
carolinensis, Oklahoma, 1927), so 15939 is a tissue number, and none of 565 KU downy woodpecker records carries it;
GenBank MK414324 has the voucher but no locality. A museum tissue of a native, unbred woodpecker favours wild origin,
but under POLICY 54 a collection accession alone gives no origin and its context supports at most a `(possible)` type;
nothing documents the collection event. The competing account (captive or otherwise undocumented) has no support; the
`(possible)` reflects the missing record, not a credible alternative. `unknown` would understate the evidence. The
independent reviewer agreed (about 60% for wild (possible), 35% for unqualified wild). Effect: the bird stays a
candidate either way. A KU tissue record with a locality would make it `wild` by record (proposal 3).

## Provenance

**SAMN02314405, B10K genome female (DEC5).** D3 (the GigaDB description of this genome, linked to PRJNA212874 and
SRP028625) gives LSU tissue "B-21955", "a female caught in Marcum Mountain, Cowell County, Montana". The LSUMZ record for
"tissue no.: 21955" (catalogue 213028) is a female from "Marcum Mountain", Powell County, Montana, 1992-08-24, collected
by B. W. Tobalske, tissue only. Tissue number, locality name, sex and museum agree; Montana has no Cowell County, so
D3's county is a slip and the record's Powell County is used. Basis `record`; no coordinates. Sure.

**SAMN32543625 and SAMN32543631, Burke Museum birds (DEC8).** The BioSample points are the museum's georeference of
Seattle (the UWBM record gives the same point with 13,453 m uncertainty) and a point at the town of Buckley named by the
second UWBM record (whose own coordinates are a 0, 0 placeholder). They are not capture points but agree with the
recorded places and are precise enough for population work; kept, with `location_notes` saying what they mark. The
second bird's BioSample date (2014-05-31) differs from the museum's (2014-06-16); both put it at Buckley.

**LSUMZ birds (SAMN32543654, SAMN32543658).** The isolates are LSUMZ tissue numbers (the papers write B45652 and B57578);
the specimen records give street addresses in Lafayette and Baton Rouge, which are not repeated in the tables; the
BioSample points fall in those cities.

**SAMN48575282.** The USNM locality is "Patuxent Wildlife Research Center, Gabrielson Building". Nothing suggests the
bird was held there; the county is the place and the locality text is in `location_notes`.

## Sex chromosomes and recorded sex (DEC6)

Panel: autosomes 1-44 (CM025994.1-CM026037.1) and their four unlocalized scaffolds are primary; Z (CM026039.1,
JACNMV010000125.1) and W (CM026038.1, JACNMV010000123.1, JACNMV010000124.1) are sex-linked; MT organellar (D5). The
labels behave as expected for ZW: recorded females have Z depth 0.55-0.71 of the primary panel (0.75 for the genome individual) and Z het rate
0.07-0.084, recorded males 0.88-1.0 and 0.17-0.21; W depth is higher in females. Female Z heterozygosity is not near
zero and female Z depth is above 0.5, so part of the assembled Z is probably present in two copies in females (a
pseudoautosomal or recently sex-linked part); this was not investigated and does not affect the autosomal panel.

**SAMN32543607 (PP-MW-11, FMNH 485368)** is recorded female in the BioSample and P3 Table S1 (the FMNH record gives no
sex), but its Z depth (0.89) and Z het rate (0.197) match the males and its W depth is low. A sex-associated anomaly
alone cannot change a label or declare a swap (SPEC 7.1). A swap with a bird from another population would move it in
the PCA; it sits with the Midwest and East birds and its closest kin values are with eastern birds, so a swap with a
western bird is excluded, while a sexing error or a swap within the East cannot be told apart. Record provenance kept,
discrepancy in `attention`. Not consequential for type, QC or the cohort.

## Kinship calibration (DEC1)

`kinship.html` and `pairs_stats.tsv` (primary panel, 210 pairs): filtered KING ranges from -0.220 to 0.0026 and k0 from
0.82 to 1.58. No pair approaches the values of first- or second-degree relatives; the highest pair (SAMN48575287 and
SAMN48575288, a female and a male collected the same day in Dorchester County, Maryland) has KING 0.0026 and k0 0.96 on
77,515 joint sites. Negative values follow population structure (pairs between the East and the Rocky Mountains -0.12
to -0.16; with the Pacific Northwest -0.05 to -0.09) and the low heterozygosity of SAMN32543619 (median KING -0.197).
SAMN12629497 is the lowest-IBS0 partner of most samples because, as the genome individual, it is never hom-ALT against
its own assembly and misses many homozygous calls; its KING is depressed by the same denominator effect (DEC3).
Sensitivity: maximum KING 0.0175 at dp6_gq20 and 0.006 at dp10_gq20; the whole panel gives a maximum of 0.0005. No
relationship appears on only one panel. All 34 rank leads are `unrelated or distant`, high confidence. Consistent with
P10, which excluded first- and second-degree relatives and kept all ten PRJNA1264660 downy woodpeckers. No individual
lacks kinship information (all have 20 scorable partners).

## Populations (DEC9)

P3 recovers four downy woodpecker clusters: East (NE, SE, MW), Pacific Northwest, Rocky Mountains (SR and NR) and Alaska,
with low FST within the East and within the Rocky Mountains (0.03-0.06) and separate demographic analyses per cluster.
The report PCA (42,477 sites, 21 fitted) reproduces the three sampled clusters: PC1 (7.2%) separates the western birds
(Rocky Mountains -0.46 and -0.63, Montana -0.34, Pacific Northwest -0.16 and -0.18) from the East (0.01 to 0.17); PC2
(5.8%) separates the Pacific Northwest (-0.63, -0.65). Assignments: P3's MW, SE, SR and NW birds directly; the Virginia
and Maryland birds, the North Carolina genome individual and the KU tissue to the East by genetics (PC1 and PC2, and
median KING with MW/SE birds -0.009 to -0.038 against -0.12 to -0.16 with the Rocky Mountains). I keep the Pacific
Northwest separate rather than merging it with the East: P3 treats it as a distinct cluster and it is the main axis of
PC2 here. **SAMN02314405 (Montana)** is left unassigned: it sits on the western side of PC1 but between the Rocky
Mountain and Pacific Northwest birds, its KING does not single out either group (-0.049 with the Pacific Northwest,
-0.065 with the Southern Rockies), it is a different sequencing batch, and P3 has no Montana sample; assigning it to the
Rocky Mountains would rest on geography. Residual structure within the East: PC3 runs from the Dorchester County birds
to the Midwest birds and the KU tissue, PC4 separates Louisiana. Rocky Mountains and Pacific Northwest have two birds each.

## Default cohort (DEC10)

Candidates are the 20 passing wild or possibly wild birds; SAMN12629497 is excluded as the genome individual (POLICY
38). There are no `separate` or `record` links, no possible duplicates, no divergent or hybrid flags, no DNA quality
concerns and no filtered F at or above 0.90, so all 20 are selected: East 15, Rocky Mountains 2, Pacific Northwest 2,
unassigned 1 (Montana). Limitation: the western populations are represented by two birds each and the East by 15, ten
of them from Virginia and Maryland. Some members can still be related below the second degree; none was detected.

## Independent review

A Fable reviewer, given the evidence and rules first, read the tables independently (read-only) on three questions:

1. **SAMN12629497 DNA quality.** Its reading: pass with notes (about 65%; concern 30%; fail under 5%), because the
   heterozygote count is ordinary and the missing genotypes fall at homozygous sites. This **disagreed with my initial
   inclination** toward a judgement failure for excess heterozygosity; I checked its counts against `samples_stats.tsv`
   and `individuals.het`, found them correct, and adopted pass with notes. It also advised dropping the reviewer-derived
   flag note (adopted; proposal 2) and corrected several ranges in my brief (SAMN09081280 has filtered F -0.045 and the
   highest ab_mid_def; SAMN48575286 shares the top vis_homref), which do not change the call.
2. **SAMN09081280 sample type.** Its reading: wild (possible), judgement (about 60%), agreeing with mine; it suggested a
   proposal on museum tissues without locality (proposal 3).
3. **SAMN12629497 data type.** Its reading: WGS: 10x by record (about 90%), agreeing, with the caveat that the
   experiment title is not a field SPEC 6.3 lists.

## Sign-off

- **Date and reviewer:** 2026-12-22, v2-b64. **Baseline commit:** d429668 (SPEC 0.2; POLICY rulings to 55).
- **Sources checked:** P1 (Sci Adv, full text and table S1), P3 (preprint of P2, full text and Table S1), P4 and P5
  (B10K genome papers, data note Additional file 2), D3 (GigaDB description of the genome specimen), P6 (GBE, full text
  and Table 1), P7 (Rhie et al., rejected for PRJNA1462765), P8 (context for the reference collection), P9 and P10
  (Nat Ecol Evol and preprint, Supplementary Tables 1-2), ENA run reports and experiment XML (D1, D2), GBIF specimen
  records of all museum vouchers (D4), GenBank MK414324 (D6), NCBI BioProject records (D7), assembly sequence report (D5).
- **Gaps:** P2 (Mol Ecol) not obtained (bot check); no decision depends on it. PRJNA1462765 has no source paper
  (`none found`). No locality for KU tissue 15939. Jarvis et al. 2014 supplementary specimen table and P2's Dryad
  coordinate file not obtained and not needed.
- **Independent check:** a Fable reviewer read the evidence for the three consequential calls (reference DNA quality,
  reference data type, KU tissue sample type). It changed my initial inclination on DNA quality (from judgement failure
  to pass with notes, which I verified); it agreed on the other two. No outstanding review need.
- **Counts:** sequenced 21; individual WGS of this species 21; QC pass 21 (one pass with notes, SAMN12629497); passing
  wild or possibly wild 21 (20 wild, 1 wild (possible)); candidates 20 (the genome individual is excluded by rule);
  selected 20 (East 15, Rocky Mountains 2, Pacific Northwest 2, unassigned 1).
- **Open decisions:** none.
- **Validation:** `python3 src/validate.py dryobates-pubescens`: 0 errors, 0 warnings. No material warnings.
- **Report:** `report.html` and `papers.md` generated and inspected (counts, collections and source links, decisions,
  QC and flags, map, PCA, heterozygosity and relatedness figures, populations, reanalysis notes, per-sample evidence).
