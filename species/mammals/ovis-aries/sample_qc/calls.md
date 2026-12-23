# Judgement calls: ovis-aries (domestic sheep, with European mouflon)

Fresh review under SPEC 0.2, POLICY rulings 1-55, by v2-b55 (2026-12-22). The sheet has 26 samples from 16
BioProjects, mapped to the T2T Hu sheep assembly GCA_040805955.1 (male reference SAMN38029123, not on the sheet).
Twenty-two are domestic animals of named breeds, crosses or farm and village flocks. Four are European mouflon
(*Ovis aries musimon*): three from P1 and one zoo animal from P4. Only the three P1 mouflon can be wild.

## Sources and BioProjects

Eleven of the 19 bioprojects.tsv rows have a source paper; nine are linked by a data statement or table that names
the project or sample (P1, P4, P5, P6, P8, P11, P12, P13, P14). PRJEB30931 and PRJNA523711 are split by sample
because each sample has a different source. No source was found for PRJNA509694, PRJNA647051, PRJNA802268,
PRJNA1159114, PRJNA1186817, PRJNA1250171, PRJNA325682, or for two of the three PRJEB30931 genomes (EXS001 is a
listed control in P9; OAR342 may come from P10, which was not obtained, see `sources.tsv`). Those samples rest on
their BioSample breed fields, which is enough for a domestic `bred line`.

Per-sample volumes were checked where papers give them (POLICY 9): P1 Supplementary Data 2 clean bases equal the
three MUF run bases; P4 Supplementary Table 1 read counts equal the six SAMN06909321 runs; P5 Table S11 clean reads
for X-471 (363,588,886) equal twice the run spots; P13 Table S1 clean reads for D38 and D92 are a little below the
raw reads (272.1 M of 291.0 M; 202.6 M of 216.8 M), as expected after trimming; P6 mapped plus unmapped pairs for
Dmilk11C (259.8 M) are just below the run spots (260.8 M). No mismatch suggests a swapped label.

### PRJNA784366: SFK1 (SAMN23487767), `sample_match` to P15 (DEC13)

The BioProject is NWAFU's Suffolk reference assembly, holding a HiFi run and this Illumina run of one BioSample
(SFK1), and says "These assemblies are used in the ovine pangenome project". P15 is that pangenome paper (NWAFU):
it assembled 15 sheep including a Suffolk, "called SVs from HiFi reads of SFK1", and says all 15 "were additionally
sequenced to an average depth of 24x using Illumina". The sheet run gives 67.4 Gb, about 26x. Against the link:
P15's data statement names a different BioProject (PRJNA945429) and its Table S17 (accessions) could not be
obtained, so P15 may have re-deposited the data or used this earlier deposit (released December 2021, about a year
before P15). Several independent details agree (individual name, breed, institution, design, depth), so P15 is
the source by `sample_match`; moderate confidence. Nothing about the sample's use depends on it.

## Sample type

### The three P1 mouflon (MUF1 SAMN21500175, MUF2-1 SAMN21500176, MUF3-1 SAMN21500177): `wild` (DEC2)

Question: were these animals born in a free-living population, or in a zoo, farm or game enclosure?

Evidence:

- P1 sequenced them ("O. musimon (n = 3)") and its Supplementary Data 1 gives all three the same point,
  Finland 61.477 N 21.352 E, collector Juha Kantanen, category "Wild type". The `Categories` column has only two
  values, "Wild type" for every wild *Ovis* species and "Native breed" for domestic sheep, so it labels the taxon,
  not the birthplace. The BioSample `strain` "Wild sheep" is the same kind of label.
- The point is the island of Säppi off Luvia, Satakunta: a Nominatim search returns the island Säppi with centroid
  61.4777 N 21.3522 E and a bounding box containing P1's point [D4]. (The reverse lookup alone returns only the Luvia
  municipal polygon, which includes sea.)
- The same research group's other papers took their European mouflon "from the Island of Sappi, Finland
  (descendant from the population in the Mediterranean Island of Sardinia)" [P18] and "3 individuals from the
  Island of Sappi, Finland" [P19].
- P2, which reuses these three genomes, says they "were sampled from a population in Finland transported from
  Sardinia/Corsica" and found exceptionally high runs of homozygosity, which it attributes to founder effects.
- Against: P1 thanks "the owners of the sheep for donating samples (Supplementary Data 1)", a blanket
  acknowledgement for all its samples (including North American bighorn and thinhorn). P19's "knowledge from
  local herdsmen and pedigree information" is boilerplate covering 998 Chinese breed sheep. No source says in so
  many words that the Säppi mouflon range free.
- Not linked: P3 (same groups) took ovaries from three Finnish mouflon ewes "killed by hunters in autumn of 2013
  ... and 2014". Its BioSample (SAMN08965226, D6) gives only "Finland" and shares no name with MUF1-MUF3-1. P19's
  table gives the tissue of its three Säppi mouflon as "Ovary", which hints that the hunted ewes came from Säppi,
  but none of these records is tied to the sheet animals. These animals are context only.

Call: `wild` by `paper`, with the note `introduced population (Säppi, Finland)`; place `Finland: Satakunta,
Säppi` at P1's point (`location_basis = paper`; the place name comes from the point and P18/P19). An introduced
island population is `wild` under SPEC 6.1; the competing origin (an owned herd bred in a pen or enclosure) has no
source behind it and is hypothetical under SPEC 6.1.1. The link from these three animals to Säppi rests on P1's
coordinate, not on an identifier; it is strong because the point falls on the island and the same group and
collector sampled mouflon there. Confidence: moderate to high. What would change it: a source describing the
Säppi herd as penned or managed for breeding, or showing that P1's point marks something other than the
sampling site.

The independent reviewer first read the case, without the Säppi evidence, as `wild (possible)` by judgement with
`introduced population (Finland)`, settled rather than open; given P18, P19 and the island lookup it changed to
`wild` by paper with `introduced population (Säppi, Finland)`, and noted that a source saying "free-ranging"
would remove the last gap (see Independent review).

### SAMN06909321, Daqingshan Wild Animal Park mouflon: `captive (possible)` (DEC3)

P4 took "the venous blood of a single (sex unknown) European mouflon (Daqingshan Wild Animal Park, Hohhot, Inner
Mongolia, China)"; a park employee is a co-author. European mouflon are not native to China, so the animal is
either captive-bred or an import; P4 does not say which. Under the zoo rule (AGENTS, "Judgement guidance") an
animal of unrecorded birthplace in a zoo is `captive (possible)` with `zoo animal` and `origin unknown: may be
wild-born or captive-bred`; `type_basis = judgement`. No provenance. The sample fails QC on missingness (0.60), so
the call changes no count.

### X-471 (SAMN28099837): Tibetan sheep, not an argali hybrid (DEC7)

The BioProject is titled "Raw illumina sequence reads for hybrids of Marco Polo sheep and Tibetan sheep", which
could suggest a hybrid. P5's Table S11 puts X-471 in the block "Tibetan sheep (Ovis aries)" (rows of 89 Tibetan
sheep), not in the block "Descendants of F1 hybrids (Ovis ammon polii x Ovis aries ...)" that begins at X-107, and
its clean read count matches this run exactly. The record strain is "Tibetan sheep". Its kinship row is ordinary
for a domestic sheep (filtered KING -0.04 to -0.08 with the Hu, Ujimqin, Duolang, Tianhua and Red Karaman sheep, its closest partners) and it sits among the Asian domestic
sheep on the report PCA. No argali is in the cohort, so argali ancestry could not be tested directly. Call:
`bred line` by paper, no hybrid flag; it would be `captive` with a hybrid flag only if it were a hybrid
descendant, and neither type enters the default cohort.

### The domestic animals: `bred line` (DEC12, DEC17)

All 22 domestic animals are `bred line`: named breeds (Valais Blacknose, North Country Cheviot, Coopworth,
Border Leicester, Hu, Suffolk, Yunnan, Ujimqin, Tibetan, Kharadi, Red Karaman, Duolang, Tianhua, Assaf), the
Cameroon and Ethiopian village sheep of P11 and P12, a New Zealand "Composite" and one crossbred lamb. Breed
fields and papers give the farm, village or country of sampling; these go in `location_notes` and the provenance
fields stay empty, because a domestic breed has no wild founding population (SPEC 6.5).

OAR0496 (SAMEA112775188) is a crossbred Charollais x (Lleyn x Romney) lamb, aborted and diagnosed with
osteogenesis imperfecta, heterozygous for a pathogenic COL1A1 variant thought to come from a mosaic sire (P8). It
gets `flag: crossbred lamb (...)` under SPEC 6.1.2 (a deliberate cross of bred lines stays `bred line`) and a
disease-case note. Its two paternal half-sibs (cases 12, 13) are not on the sheet.

## Data type

### SAMEA112160742 (Dmilk11C): `non-WGS: methylation` (DEC5)

P6 subjected milk somatic cell DNA to whole-genome bisulfite sequencing and lists Dmilk11C in its WGBS mapping
table (%mCG 71.9). The library name says "WGBS amplicon DmC_hf_1"; the SRA strategy says WGS (wrong). The draft
read the library name as "amplicon, methylation"; there is no separate amplicon assay, so the value is
`non-WGS: methylation`. It fails QC and is out of kinship; its bisulfite-converted reads explain the 72% mapping
rate, negative F and KING below -1 with everyone.

### SAMN06909321: `WGS` from mixed libraries (DEC4)

Five sheet runs are short-insert paired-end libraries (334-472 bp; 72.48 Gb) and one, SRR5521436, is a 15 kb
mate-pair library (16.08 Gb, 18% of bases), from P4 Supplementary Table 1. ENA records cannot show this (all runs
share one experiment with no library detail). Mate pair does not dominate, so `WGS` by POLICY 11. The low proper
pair rate (68.6%) fits the mate-pair run. No reviewer reason is affected.

### SAMN44773879 (TH-5): `WGS` despite "Reduced Representation" (DEC6)

The SRA selection field says "Reduced Representation" for all 90 runs of the project, but the BioProject says
"Whole genome resequencing data for 90 sheep samples", the experiment design says "WGS of ovis aries", and the
pipeline found genome-wide coverage (2.79 Gb covered, missingness 0.020) like the other WGS samples. A reduced
representation library would cover a small fraction of the genome. `WGS`, with the disagreement in `attention`.

## Chromosome panel and sex (DEC11)

The mapped assembly has 26 autosomes (CP162240.1-CP162265.1), X (CP162266.1) and Y (CP162267.1), with no
mitochondrion [D1]; the reference animal is male. The primary panel is the 26 autosomes; X and Y are `sex_linked`.
X behaves as expected: ten females recorded in the BioSample or a paper have relative X depth 0.93-1.00 and X
heterozygote rates 0.047-0.068; eight recorded males 0.44-0.52 and 0.003-0.008. Y holds only 85 SNPs, with calls in females, so it is not
used. Unrecorded animals sort cleanly: the three mouflon as female; OAR342, ETARBU, 96_clean and SAMN06909321 as
male (the last where P4 says "sex unknown").

EXS001 (SAMEA5239890) is titled "Female sheep - Valais Blacknose" in ENA, but P9, from the group that generated
it, lists EXS001 as `m`, and its X depth (0.52) and X heterozygosity (0.0048) are male. Taken as a wrong title;
`kinship/sex.tsv` records male from P9 and the conflict is flagged in `attention`. Sex from papers is recorded in
`kinship/sex.tsv` for six cohort animals; P1's "female" for the mouflon is PLINK sex-check output, not a recorded
sex, and is left out.

## DNA quality (DEC10)

Three samples fail by rule: SAMN05285148 (depth 4.0x, all three reviewers), SAMN06909321 (missingness 0.60, all
three reviewers) and SAMEA112160742 (non-WGS; criterion 3 also met). The other 23 were screened with
`kinship/samples_stats.tsv` and `qc_comparisons.tsv` against three comparison groups: domestic breeds (21), the
8-13x depth group (10) and the European mouflon (4).

- No damage signal: among passing samples C>T private counts are small (15-186), skewed-heterozygote Ti/Tv
  1.9-2.7, and the C>T skew
  fraction tracks depth (0.10 at 41x, 0.43 at 9x), as allele-balance sampling noise does.
- High F in the mouflon (filtered F 0.62-0.67, against 0.02-0.31 in domestic animals) is population history: they
  are scored against mostly domestic allele frequencies, P2 reports exceptional runs of homozygosity in these
  genomes, and their median genotype depth is 17-19x, so dropout cannot explain it. Within the mouflon group their
  allele balance (ab_shift 0.014-0.020), homozygote diagnostics and heterozygote ratios (0.87-1.11) are ordinary.
- EXS001, the Border Leicester and the Cameroon sheep have filtered F about 0.29-0.31 and heterozygote ratios
  about 0.76: breed-level diversity, at ordinary depth and allele balance.
- YNS_88 (SAMN25524982) has the most dispersed heterozygote allele balance of the passing samples (ab_shift 0.037,
  3.9 scaled MAD above the 8-13x median of 0.013; ab_mid_def 0.20 against 0.08; tails 0.067/0.038). The
  prediction for a second genome in the library, extra other-allele reads at homozygous calls rising with the
  other allele's frequency, is not met: c_hom 0.00077 equals the depth-group median and vis_homref is ordinary.
  The other Yunnan sheep (YNS_54) and WZMQ_10, at similar depth, are milder (ab_shift 0.020 and 0.023). This is
  worth a user's attention but does not make the genotypes unsuitable, and the sample is a bred line outside the
  default cohort, so it is a pass with `DNA quality note:`, not a concern. No regional check was needed for a note.
- SAMN06909321, already failing, also shows ab_shift 0.063 and a homozygous-ALT rate of 0.20 against 0.05-0.10,
  consistent with poor genotype calls; recorded in its `qc_evidence` without further work.

## Kinship (DEC1, DEC8, DEC9)

Calibration (DEC1, `kinship/kinship.html`): KING-robust falls with population divergence, so unrelated pairs of
different breeds give filtered KING down to -0.50 and mouflon-domestic pairs -1.34 to -1.98. Pairs of the same
breed or region (Hu H36-H54 0.005; Duolang D38-D92 -0.024; Tianhua TH-5-96_clean -0.016; Yunnan -0.039) have
IBS0 0.017-0.020, the unrelated within-breed baseline. No domestic pair approaches first degree and none of the
25 reviewed pairs is a possible duplicate. The Duolang pair shares the record isolate "D", which is the
population code on every Duolang sample; P13 lists them as separate animals and their collection dates differ.
Low-power pairs: SAMN05285148 (4x, about 5,000 joint sites) and SAMN06909321 (838 joint sites with SAMN05285148);
both already fail, so their pairs are `not needed`.

Mouflon trio (DEC8, DEC9): MUF1-MUF2-1 KING 0.071 (strict 0.062, transversions 0.085, whole panel 0.064; DP6 0.070,
DP10 0.072), MUF2-1-MUF3-1 0.026 (whole panel 0.021), MUF1-MUF3-1 -0.028. The last is the only within-population
baseline available. First-degree relatives would give KING near 0.25, and a parent and offspring almost no
opposite homozygotes; MUF1-MUF2-1 has 471 opposite homozygotes (0.64 of the baseline pair's 732). Both positive
pairs lean second degree or weaker; on a small island founded from few animals some background kinship is
expected. Recorded as `more distant relative` with `cohort_effect record` (MUF1-MUF2-1 moderate, MUF2-1-MUF3-1 low
confidence); they cost no samples (POLICY 41). Limits: three animals cannot define a population baseline, and
the cohort allele frequencies are dominated by domestic sheep, so `k0` and `k0n` are not interpretable for the
mouflon pairs.

## Species identity (DEC14)

The organism field of all four mouflon is *Ovis aries musimon*, a subspecies of *Ovis aries* in NCBI Taxonomy;
P1 writes *Ovis musimon* and P4 *Ovis orientalis musimon*. P1 and P2 describe European mouflon as feral
descendants of early domestic sheep. The three Säppi mouflon form their own cluster on PC1, but that is a
distinct population, not evidence beyond population structure, so no `other species` call and no divergence
flag; the note `recorded subspecies: musimon` keeps the record name.

## Default cohort (DEC16)

Counts: 26 sequenced; 23 pass QC; 3 passing wild (the Säppi mouflon); 3 candidates; 3 selected. All 20 other
passing animals are `bred line`. The three are one introduced island population with two recorded weaker ties;
no `separate` link, filtered F below 0.90, no `selection.tsv` needed. Limits: three females from a single point
on one island, so the set describes only that bottlenecked introduced population.

## PCA and populations (DEC15)

Report PCA: 23 fitted samples, 28,368 sites; PC1 (16.7%) separates the three mouflon from every domestic animal;
PC2 (6.9%) separates European and Australasian breeds from Asian ones; PC3-PC4 pick out the Cameroon, Ethiopian and
Yunnan animals. X-471 sits with the Asian domestic sheep. Populations: `European mouflon (Säppi)` (3) and
`Domestic sheep` (22, including failing domestic animals; breed structure explained in the evidence). The zoo
mouflon SAMN06909321 is left unassigned: its ancestry is undocumented and its genotypes are too poor to place.

## Independent review

A Fable reviewer, given the evidence and SPEC 6.1 before any answer, read the P1 mouflon origin (DEC2) twice. First
reading (before the Säppi sources were found): `wild (possible)` by judgement, note `introduced population
(Finland)`, settled not open; "Wild type", "owners" and the hunted ewes of P3 given low weight, P2 moderate; it
pointed out that P1's coordinate might be Säppi island and that two Europe PMC hits for "Sappi" had not been read.
After P18, P19 and the island lookup: `wild` by paper with `introduced population (Säppi, Finland)`, settled;
the enclosure alternative "is now hypothetical". It flagged that P1's "female" is PLINK output (adopted: left out
of `sex.tsv`) and that the M1/M2/M3 versus MUF numbering is a weak parallel only (adopted: no link claimed). No
disagreement remains. Other consequential calls (DEC3, DEC7) change no count and were not sent for review.

## Sign-off

- Date: 2026-12-22. Reviewer: v2-b55. Baseline commit: d429668. Fresh review under SPEC 0.2 with POLICY rulings
  1-55.
- Sources checked: P1, P4, P5, P6, P8, P11, P12, P13 and P14 read with the supplementary tables used (P1
  Supplementary Data 1-2, P4 Supplementary Table 1, P5 Tables S11 and S14, P6 Supplementary Table 2, P8 Table S1,
  P11 Tables S1 and S14, P13 Table S1); P15 text (tables not obtained); P2, P3, P18, P19 for the mouflon origin;
  P7, P9, P16, P17 read as candidates; ENA run reports for all 16 projects [D2], ENA XML for the unclear runs [D3],
  NCBI BioProject records [D5], the assembly sequence report [D1], two Nominatim lookups [D4] and the P3 BioSample
  [D6]. Downloads this session were made by a helper and v2-b55 under `archive/` (papers by DOI; `api/` caches
  with `oviari_`/`oviAri_` prefixes and plain `filereport_<PRJ>.tsv`).
- Remaining gaps: P10 (TMCO6 North Country Cheviot paper) not obtained, possibly the source of OAR342; P15 Table S17
  not obtained; Linnell & Zachos 2011 (status of the Finnish mouflon) not obtained; no source states in words
  that the Säppi herd is free-ranging. Seven projects have no paper.
- Independent check: Fable reviewer on DEC2 (agrees with the final call). No outstanding review need.
- Counts: sequenced 26; QC pass 23; passing wild 3; candidates 3; selected 3.
- Open decisions: none.
- Validation: `python3 src/validate.py ovis-aries` gives 0 errors and 0 warnings (2026-12-22).
- Report: `report.html` and `papers.md` rebuilt and inspected: usable-count chain 26 sequenced, 25 individual
  WGS, 23 pass QC, 3 wild, 3 eligible, 3 selected; 17 settled decisions, none open; PCA, heterozygosity, QC and
  map figures render with their captions; notes for reanalysis list the attention items.
