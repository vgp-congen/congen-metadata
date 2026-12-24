# Astatotilapia calliptera: judgement calls

Fresh review under SPEC 0.2 (agent v2-b11, 2026-12-21). 149 sheet samples in five BioProjects: 106 wild Lake
Masoko fish (PRJEB27804), 23 laboratory-stock fish (PRJEB48145), 9 wild Lake Malombe and Lake Kingiri fish
(PRJEB21343), 8 Lake Malawi catchment fish (PRJEB1254) and 3 fish of an unpublished Tanzanian project
(PRJEB48921). Decision IDs refer to `decisions.tsv`.

## Sources

- PRJEB27804: Munby et al. 2021 (P1, bioRxiv preprint; no journal version found) gives every one of the 106
  ERS accessions in Supplementary Table 1 with collection date, capture depth, sex and ecomorph.
- PRJEB21343: Blumer et al. 2025 (P4) gives all nine BioSamples in Table S1 and describes collecting and
  sequencing them.
- PRJEB1254: Malinsky et al. 2015 (P2) lists five of the eight (Mbaka, Songwe, South Rukuru, Kyela, Luwawa)
  in Table S16 and describes each site in Table S6. The Salima offspring SAMEA2661295 and the two Itupi fish
  SAMEA3388877 and SAMEA3388878 appear in no paper (BioProject: pre-publication release) and are
  `unpublished`.
- PRJEB48145 and PRJEB48921: pre-publication releases with no paper for these runs. P4 and P5 (Morris et al.
  2026) describe the interspecific cross that forms another part of PRJEB48145, not these 23 fish.
- Not obtained: nothing needed for a decision. The Science supplement of P2 was read from the Cambridge
  accepted manuscript supplied by a person.

## Sample type

**Lake Masoko (PRJEB27804, 106 wild, basis paper).** P1 Table S1 matches each fish by ERS accession and
gives collection date and capture depth; the methods describe divers chasing fish into block nets and
euthanising them at the surface. No captive alternative.

**Laboratory fish (PRJEB48145, 23 captive, DEC7).** All records give University of Cambridge (Madingley and
central aquaria) or Bangor University aquaria as place and habitat, and the BioProject says the fish derive
from "laboratory stocks established in the UK before 2014". The three "Astcal F0" fish are labelled cross
founders. No record says which of the others are cross progeny, so no individual cross flag is added; the note
`lab stock` covers all 23. Genetics (descriptive only, not provenance): the F0 founders and the nine
DURB_000022 juveniles sit inside the Lake Masoko cluster on every PCA axis, the seven EPEG1 fish of
DURB_000005 form a separate southern-like group beyond Lake Malombe on PC2, the Bangor fish 2.6b
(SAMEA11293788) sits with the two Itupi fish, and the three DURB_000029 fish are full siblings with
heterozygosity about twice that of Lake Masoko fish (below). The stocks' wild origins are not recorded,
so provenance stays empty.

**DURB_000029 siblings: no hybrid flag (POLICY 28, 48).** SAMEA115844141, SAMEA115844152 and SAMEA115844153
have filtered F -0.34 to -0.36, het_ratio 2.04 and KING 0.37-0.41 with one another, a pattern of F1 siblings
from parents of divergent stocks. Because the same BioProject holds interspecific crosses (its hybrid runs are
labelled "Aulonocara stuartgranti x" or "Tropheops sp. 'mauve' x Astatotilapia calliptera"), I tested whether
the heterozygosity needs a parent outside the cohort (`investigations/f1_heterozygosity.py`). The expected F1
heterozygosity of crosses between cohort A. calliptera populations (for example a Lake Masoko fish and an EPEG1
laboratory fish) is 0.24-0.26 on the same sites, above the siblings' observed 0.22-0.23. A cross between
divergent A. calliptera stocks therefore explains it, the records label them A. calliptera, and no comparison
specimen of another species is in the VCF. Allele balance is ordinary (ab_shift 0.026-0.029), so mixed DNA does
not explain it either. No hybrid flag; they are captive and outside the default cohort anyway.

**Salima offspring SAMEA2661295 (captive, DEC8).** The record names a "Salima female offspring"; P2 lists its
Salima fish as "Lab stock" and P3 reared Salima A. calliptera trios. Captive, `lab stock`. Its parents and
their origin are not recorded, so provenance is empty with the stock name in `location_notes`.

**Itupi fish SAMEA3388877 and SAMEA3388878: wild (possible) (DEC5).** Question: were these two fish caught in
the Itupi River? For wild: the records name river sections ("Lower Itupi", "Upper Itupi"), labels that fit field
sampling, and P1 Table S5 lists Itupi River fish with these sublocations among field-sampled populations. Against:
no paper, date or collector exists for them, and the same group keeps "a lab strain established from a
population sourced from the Itupi river in Tanzania" (P4, P5); the laboratory fish 2.6b clusters with them
genetically, which shows the strain is in use but cannot tell the two apart. Wild is favoured but laboratory
birth stays plausible: `wild (possible)`, moderate confidence. A collection record from the Durbin or Turner
group would settle it.

**PRJEB48921 (3 wild, basis record).** The BioProject describes two natural-population sampling frames
("multiple crater lakes" for black/yellow males, and "Lake Rukwa ... plus riverine flowing in"); nothing suggests
captivity.

## Species identity (POLICY 27)

**SAMEA12814437 (DEC4).** P4 Table S1 gives this accession to a Copadichromis mloto (CICHM16429601, Makanjila,
34.09x), and gives other PRJEB48921 accessions to Copadichromis rows at 31-42x. Against that row: the BioSample
is fAstCal61, organism A. calliptera; all 86 runs of PRJEB48921 in ENA are A. calliptera; the project describes
only A. calliptera; and the sheet run holds 16.7 Gb (about 15.8x), not 34x. Genetically it sits with its two
project-mates in one tight PCA cluster (PC3 0.32, PC4 0.28) and its divergence from Lake Masoko (median KING
-0.87) is like that of other non-Masoko A. calliptera populations (Kingiri, Malombe), not beyond it. Neither
POLICY 27 route is met: the only "other species" source is a table row that contradicts the records. Read as an
accession error in P4; `other_problem = none`, high confidence. The independent reviewer agreed and noted that
the project-mates fall in the same accession range P4 assigns to Copadichromis, so their kinship with
SAMEA12814437 is not independent proof; the records, run size and within-species divergence carry the call.

All other samples: organism and ArrayExpress fields name A. calliptera (or its common name "eastern happy";
the Itupi records add the population label 'Itupi'), and no sample is genetically divergent beyond population
structure. No `other species`, divergent or hybrid flags.

## Provenance

**Lake Masoko and Lake Kingiri coordinates (DEC9).** Neither P1 nor P4 gives coordinates. P2 gives Lake Massoko
(the same crater lake; Masoko is the other spelling) at 9°20'0" S 33°45'18" E for its 2011 sampling and Lake
Kingiri at 9°25'08" S 33°51'29" E for its 2011 RAD sampling, and gives their areas as 0.38 and 0.27 km2. Both
lakes are well under 1 km across, so the point identifies the same physical site; basis `paper`, with
`location_notes` saying the point marks the lake. Capture depth (Masoko) and depth zone (Kingiri) are kept in
`location_notes`.

**PRJEB1254 river and dam sites.** Coordinates from P2 Table S6, converted from degrees-minutes-seconds (S and
E): Mbaka River -9.3408, 33.7844; Songwe River -9.5872, 33.7694; South Rukuru -10.7617, 34.1258; Near Kyela
-9.5514, 33.8864; Luwawa Dam -12.1158, 33.7231. Countries are supplied from the coordinates (Mbaka and Kyela in
Tanzania, South Rukuru and Luwawa in Malawi). The Songwe point lies on the river that forms the border, and no
source names the country, so that place has no country.

**PRJEB48921 Tanzania (DEC6; SAMEA12814437, SAMEA12814442, SAMEA12814443).** Question: can a country be given
without a site? The BioProject is titled WGS_from_Tanzania_cichlid_fish, its two sampling frames are crater lakes
and Lake Rukwa, and every record carries a subject ID with the code "TZ" (2021acTZ…). A title alone would not
suffice; the record code agrees with it. Location `Tanzania`, basis `judgement`, no site or coordinates;
moderate confidence. Genetic clustering was not used.

**Laboratory fish.** Record places and coordinates are the holding aquaria and are not used (attention notes it).

## Chromosome panel (DEC10)

fAstCal68.1 (female reference, not in the sheet) has 22 chromosomes named 1-20, 22 and 23. P1 finds three XY
sex-determining alleles on recombining chromosomes 7 and 19 (a gsdf duplication, an insertion upstream of gsdf,
and a 700 bp insertion on chromosome 19), so no chromosome is a differentiated sex chromosome: panel mode
`nuclear` with all 22 chromosomes. Check (POLICY 44): on chromosomes 7 and 19 recorded males (103) and females
(29) differ neither in heterozygosity (0.099 vs 0.103; 0.106 vs 0.106) nor in relative depth (1.00 vs 1.03).
Chromosome 3 (85 Mb) carries 20% of the QC SNPs, with lower relative depth (0.77), more missingness and more
skewed heterozygotes, consistent with a repeat-rich chromosome; site filters keep 40% of its sites (others
50-63%). It is kept: it is not sex-linked, and omitting it leaves the DNA quality signals below unchanged.
Primary and whole panels agree (whole adds 58 unplaced-scaffold sites; KING differences 0).

## Kinship calibration (DEC1)

Inspected `kinship/kinship.html`, `pairs_stats.tsv` and `samples_stats.tsv`. Filtered KING-robust is strongly
shaped by population structure: cohort allele frequencies are mostly Lake Masoko's, so every wild fish outside Lake
Masoko has a strongly negative median KING over all partners (-0.67 to -1.05; laboratory groups not of Masoko
type -0.48 to -1.28) and pairs between populations are negative. Within populations: Lake Masoko median -0.020, 99th percentile 0.052, maximum 0.077 (IBS0 at least
0.0103, median 0.0185; 5,565 pairs); Lake Kingiri 0.00-0.05; Lake Malombe 0.00-0.02; PRJEB48921 0.03-0.05.

All likely first-degree pairs are laboratory fish: the DURB_000029 siblings (0.37-0.41, IBS0 at most 0.0032),
SAMEA114705086 with SAMEA114705088 (0.214, 3 opposite homozygotes of 36,528 sites, so parent and offspring),
SAMEA114705082 with SAMEA114705103 (0.180, IBS0 0.0048) and the EPEG1 family of seven (0.14-0.24). Within
EPEG1 first and second degree overlap: pairs at KING at least 0.177 with IBS0 at most 0.012 are `close relative`,
three pairs with KING 0.18-0.20 but IBS0 0.0136-0.0177 are `uncertain` (kept apart, leaning first-degree on
KING), and pairs at 0.09-0.177 are `more distant relative`. These affect only the PCA fit, because all are
captive. No pair is the same genome: the highest-KING pairs still have discordance 0.23-0.30 and hetconc at
most 0.83.

No wild pair approaches the first-degree range: the highest, 0.0765 (SAMEA4828576 with SAMEA4828604), has IBS0
0.0135, four times the laboratory first-degree values. Rankings of the top pairs are the same at dp6_gq20 and
dp10_gq20. Whole-row shifts: none beyond population structure; within Lake Masoko lower-F fish have higher
median KING, and SAMEA4828455 and SAMEA4828576 (DNA quality concern) are the top partner of 11 and 14 fish, which
the independent reviewer read as mostly a low-F effect (weak corroboration of the DNA quality signal at best).
Every fish has 148 scorable partners; no `insufficient kinship information` flag.

## DNA quality (POLICY 23, 47)

Screen: all 149 pass the fixed criteria (F_MISS at most 0.19, depth at least 10.7x). Damage screen: Ti/Tv of
heterozygotes 1.51-1.77 and of skewed heterozygotes 1.39-1.86, C>T share of skewed heterozygotes 0.16-0.40,
transversion-only heterozygosity changes -0.007 to +0.003: no damage pattern. Library protocols are standard
Illumina WGS for every run (ENA "Standard"), so no library exception applies. Comparison groups are by
BioProject and lake (`kinship/comparison_groups.tsv`).

**Negative pipeline F (DEC11).** Both reviewers accepted the `qc:het_f<-0.1` flag on ten fish (three
laboratory siblings, four Lake Malombe fish, the Salima offspring, Songwe and Kyela). Two flags do not meet
criterion 3. Every non-Masoko wild fish has low or negative F because the expectation is built from Lake
Masoko frequencies, and their allele-balance diagnostics are ordinary; the laboratory siblings are explained
above. No DNA quality issue.

**SAMEA4828455 and SAMEA4828576: pass with concern (DEC2).** Observation: among the 106 Lake Masoko fish they
are highest on the homozygote slope c_hom (0.0163 and 0.0118; Masoko median 0.0040, scaled MAD 0.0012), on raw
heterozygotes with ALT above 80% (0.059 and 0.045; median 0.0175), on shared_ab_out (0.149, 0.120; median 0.076)
and on ab_shift (0.098, 0.100; median 0.063). Prediction for low-level DNA from another Lake Masoko fish: reads of
the other allele at homozygous calls rising in proportion to that allele's population frequency. In
`hom_bins.tsv` the other-allele fraction rises smoothly across all 20 frequency bins (SAMEA4828455: 0.0004 at
frequency 0.02, 0.0087 at 0.52, 0.0154 at 0.72) while clean controls stay at 0.001-0.004. The signal is
genome-wide: without chromosome 3 SAMEA4828455 keeps c_hom 0.0168 and ab_shift 0.099 (region check), and its
off-centre heterozygote share is above the Masoko median on 17 of 22 chromosomes (SAMEA4828576: 11 of 22). Both
are wells of library plate DN536390J, whose median c_hom is ordinary, so no plate-wide artifact. Alternatives:
low-F population structure explains their higher heterozygosity and KING (clean low-F fish match those) but not
the read-level pattern; sequencing error would not track population frequency. Decision: the read-level evidence
is a credible, unresolved risk; the filtered genotypes are not shown to be materially distorted (raw F 0.13
against filtered 0.27 for SAMEA4828455: filters absorb most of it), so not a failure. Pass with concern, out of the
default cohort. Next check: a read-level contamination estimate from the BAM against Lake Masoko allele
frequencies with clean low-F controls (for example SAMEA4828604, SAMEA4828638). Not run here: it would refine,
not change, the concern. Confidence moderate (SAMEA4828455), low to moderate (SAMEA4828576).

**SAMEA4828436 passes with concern (DEC14, superseding DEC3).** The original review gave this fish
a note because its c_hom (0.0089) was close to the next values (0.0081 and 0.0079), filtered F (0.367)
and het_ratio (0.93) were ordinary and kinship was unremarkable. During human review we tested whether
particular other Masoko fish carry the alleles observed in unexpected reads.

Run `python3 species/astatotilapia-calliptera/investigations/masoko_matches.py` from the evidence root.
For each focal fish compare the other 105 Masoko fish at sites with at least 80 standard filtered
Masoko genotypes and 10–25 allele reads in the focal fish. Require standard site filters throughout.

- At rare SNPs (Masoko minor allele frequency below 10%), compare the rate of minor-allele reads at
  major-allele homozygotes where the comparison fish carries the minor allele. SAMEA4828435 ranks first
  for SAMEA4828436 (34/7,340 reads, 4.63 per thousand versus a median of 0.77). It also ranks first in
  both alternating sets of chromosomes. The reverse comparison ranks 21st.
- At disjoint common SNPs outside chromosome 3, SAMEA4828435 again ranks first. The score relates
  excess other-allele reads to the comparison fish's allele dosage, adjusting for Masoko allele frequency
  and focal genotype. It does not estimate a mixture fraction.
- Of rare heterozygotes in SAMEA4828436 with under 20% support for the minor allele, SAMEA4828435
  carries that allele at 23/84 callable sites (27.4% versus a comparison median of 5.5%). The excess
  disappears among balanced calls (15/225) and standard filtered heterozygotes (20/306).
- Wells D7 and C7 on library plate DN536390J are adjacent [D1]. The submitted ENA filenames
  [ERR3584751](https://www.ebi.ac.uk/ena/browser/view/ERR3584751) (`27056_4#4.cram`) and
  [ERR3584750](https://www.ebi.ac.uk/ena/browser/view/ERR3584750) (`27056_4#3.cram`) suggest a shared
  sequencing run and lane. Only the first CRAM header was independently verified.

Tim upgraded SAMEA4828436 because the specific, asymmetric match concentrated among imbalanced calls
makes cross-sample contamination credible even with normal aggregate heterozygosity. The source and
mechanism remain uncertain. Ordinary filtered genotypes and the loss of excess matching after filtering
argue against failure. Check BAM support and residual rare-allele sharing before reuse. SAMEA4828435
retains its pass.

**Other Masoko concerns (DEC2).** SAMEA4828455 similarly matches SAMEA4828410 in both SNP sets and
at 31/98 imbalanced heterozygotes, with no enrichment after standard filtering. SAMEA4828576 has no
comparable single match. Only 36 of 96 fish on DN536390J occur in this panel [D1]. Absence of a match
does not resolve the concern. Neither decision changes.

**SAMEA12814442 remains pass with notes (DEC14).** At 26.5x it exceeds comparable or deeper samples
on ALT-skewed heterozygotes (0.042 versus 0.005–0.024) and has the highest vis_homref (0.012).
The signal persists without chromosome 3. However, the other-allele fraction is flat (0.0015–0.0030)
below frequency 0.8, and its filtered heterozygosity is lower than in the two project peers.
This small comparison group limits calibration. The Masoko findings do not apply to this fish.

## Default cohort (DEC15, superseding DEC12)

122 of 149 are selected. Of 125 wild or possibly wild fish, SAMEA4828436, SAMEA4828455 and SAMEA4828576
are withheld for DNA quality concerns. The 24 captive fish (23 laboratory fish and the Salima offspring)
are also excluded. No wild first-degree relatives, no
filtered F at or above 0.90 (maximum 0.61, a laboratory fish), no family over-sampled (largest wild KING 0.077),
so no `selection.tsv`. The set is pruned for close relatives; within Lake Masoko, background kinship is that of a
small crater-lake population. Coverage: Lake Masoko 103, Lake Malawi catchment 11 (Lake Malombe 4, five river or
dam fish, two Itupi fish of possible wild origin), Lake Kingiri 5, PRJEB48921 3. Lake Masoko dominates; analyses
across populations should account for that, and the catchment fish are mostly one per site.

## Populations (DEC13)

Four assignments, documented in `populations.tsv`. Lake Masoko (106) is one tight cluster with internal ecomorph
structure (benthic, littoral, admixed: P1), kept as one population because P1 describes ongoing admixture.
The refit after DEC14 uses 139 fish at 24,184 SNPs and projects seven relatives. The three concerns
are omitted. The main structure is stable (absolute correlations above 0.99 for each of the first four
axes across the 146 fish shared with the original PCA). BioSample ecomorph labels describe recorded
phenotypes. Of the 30 labelled Intermediate, 19 fall in the low PC1 group and 11 in the middle group
of the study's own genetic PCA [P1:Methods, Table S1]. Do not infer ancestry classes from these labels.
Lake Kingiri (5) and the PRJEB48921 group (3) are separate crater-lake or unrecorded-site clusters with their own
PCA axes. The remaining wild fish (Lake Malombe, Luwawa, South Rukuru, Kyela, Songwe, Mbaka, Itupi) and the Salima
offspring form a continuous north-south gradient on PC2 with no clear gap at one fish per site, so they are one
broad Lake Malawi catchment group, as P3 treats them. The laboratory fish are not assigned: their ancestry is
unrecorded and partly crossed.

## Original independent review (before DEC14)

A Fable reviewer, given the evidence and rules before any conclusion, read SAMEA4828455 as pass with concern
(moderate), SAMEA4828576 as pass with concern (low to moderate; a note defensible), SAMEA4828436 and
SAMEA12814442 as pass with a DNA quality note, and SAMEA12814437 as A. calliptera with `other_problem = none`.
It judged the top-partner kinship counts and the shared plate weak corroboration, and noted that the
project-mates of SAMEA12814437 fall in P4's Copadichromis accession range. I adopted its reading on all five; my
initial leaning toward concern for SAMEA4828436 and SAMEA12814442 is recorded above.

## Review status

- Date: 2026-12-21. Reviewer: v2-b11. Baseline commit: d429668.
- Sources checked: P1 (preprint and Supplementary Tables 1 and 5), P2 (accepted manuscript with supplement),
  P3 (with Supplementary Information), P4 (manuscript, supplementary material and tables), P5 (with Zenodo data),
  P6 and P7 (rejected as reuse); ENA run reports and library protocols for all five projects; EBI BioSamples
  specimen records for five PRJEB48145 fish; NCBI sequence report for fAstCal68.1; Europe PMC, NCBI PMC and
  PubMed searches (bioprojects.tsv).
- Remaining gaps: no paper for PRJEB48145, PRJEB48921 or three PRJEB1254 samples; PRJEB48921 sites unrecorded;
  Itupi fish's origin (wild or laboratory strain) unrecorded; laboratory stocks' wild origins unrecorded; the
  18 other PRJEB48145 specimen records were not fetched (ENA endpoint timed out; the five fetched add nothing).
- Independent check: Fable reviewer on DNA quality and species identity (above). Follow-up before reuse includes read-level checks for all three Masoko concerns.
- Counts: sequenced 149; QC pass 149; passing wild (including wild (possible)) 125; candidates 122; selected 122.
- Open decisions: none.
- Human review, 2026-12-24. Tim revised SAMEA4828436 (DEC14) and the cohort (DEC15).
  The three concerns and 24 captive fish account for all 27 omissions. Tim approved the species notes and three figures (publication/notes.md).
