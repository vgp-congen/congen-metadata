# Judgement calls: anser-anser (greylag goose)

Fresh review under SPEC 0.2, POLICY rulings up to 55, by v2-b43 on 2026-12-21. Source keys as in
`sources.tsv`; decisions in `decisions.tsv`. Reading notes in `papers_notes.md`.

The sheet holds 40 samples in six BioProjects: 13 museum and field greylags (PRJEB35788), one captive greylag
(PRJEB20373) and 26 domestic geese of three breeds (Landes/Landaise 15, Roman 9, Yili 2). Only the 13
PRJEB35788 birds are wild.

## Sources and BioProjects

Five BioProjects have a data statement in a paper that describes generating the runs (`data_availability`):
PRJEB20373 (P2, with P1 the first publication of the same genomes), PRJEB35788 (P3), PRJNA678815 (P6),
PRJNA767757 and PRJNA817006 (P7). Details and run-to-paper matches are in `bioprojects.tsv` and
`papers_notes.md`.

### PRJNA722049 (sample_match, DEC7)

Question: which paper generated the nine Roman goose runs?

- For P8 (Yang et al. 2022, Gene): the BioProject's "57 geese were re-sequenced at ~10X depth on Illumina X10
  platform" and its coat-colour aim [BP(PRJNA722049)] match P8's abstract ("genomes from 57 individuals
  belonging to six breeds showing different plumages were sequenced at ∼10X depth", EDNRB2 region) [D5]; the
  project owner, the Shanghai Academy of Agricultural Sciences [D4], is the affiliation of nine of ten
  authors [D5]; the runs were released in July 2021 and P8 appeared in August 2022.
- Against or missing: P8's full text could not be obtained (subscription), so neither its data statement nor
  its sample table was read. Only 47 runs are public in ENA, not 57.
- Other candidates: P7 says it downloaded the Roman and Hortobagy data from this BioProject (reuse); P10
  uses it as a test set (reuse). No other paper from the institute fits.
- Call: P8, `sample_match`. Confidence moderate-high (four independent details agree; the missing full text
  is the gap). The type call (bred line) does not depend on it: it rests on the BioSample breed field.
- Update 2026-12-23 (f-18, DEC13 supersedes DEC7): P8 was obtained and read. Its data statement deposits the
  Roman (RM), Hortobagy, Magang, Lionhead and Zi reads in PRJNA722049 and its Landes geese in PRJNA631863, which
  explains the 47 public runs against 57 birds; its Methods describe sampling the Roman geese ("collected from
  Ningbo Langde Company in Zhejiang province"), DNA from whole blood and ~10X sequencing on the Illumina X10.
  Call: P8, `data_availability`, confidence high. Not consequential (no type, QC or cohort change).

## Sample type (DEC2, DEC3, DEC4)

### PRJEB35788: 13 greylags, `wild` by paper (DEC2)

P3 Table S1 identifies every greylag by name, specimen code, collection and locality; the ENA aliases match
one to one (AnAn01U02 appears as AnAn01U02b) and all 13 runs are in P3's own ENA submission. P3 states that
"All samples in this study were collected from dead birds or museum samples". Two kinds of specimen:

- SAMEA112262519 and SAMEA112262520: Swedish Museum of Natural History (NRM) specimens from Uppland and
  Öland. The same table labels one other museum specimen "Captive Bird" (a Lesser White-fronted Goose), so the
  authors mark captive specimens; these greylags carry field localities instead. Competing reading: a
  museum bird could have been a captive or feral bird; nothing in P3 suggests it and Sweden has a large wild
  population, so it carries no weight. Damage screen: no excess C>T among skewed or private heterozygotes
  (ct_skew_fraction 0.186 and 0.189, the lowest-to-ordinary range) and ordinary Ti/Tv.
- The other eleven: credited to M. Heikkinen, an author of P3. P5 and P15 (the same collector's studies of
  greylag domestication) describe her greylags from exactly these places (Gilan, Fereydunkenar, Kazakhstan,
  Greece, northern and southern Finland) as "wild-collected" and as "specimens of wild greylag geese"
  collected 1993-2011, and keep the domestic geese (from breeders in Denmark, Sweden, the UK and Turkey)
  apart. The link is by collector and locality: the codes IR1, FI9 and so on are not printed in P5 or P15.
- The BioSample common name "Domestic goose" is the ENA taxonomy name of taxon 8843 [D3], not a description.
- Call: `wild`, basis `paper`, for all 13. Confidence high for the field birds, moderate-high for the museum
  birds. The independent reviewer reached the same call.

Locations come from P3 Table S1 at its resolution ("Iran: Gilan", "Finland: Hailuoto" ...). No coordinates
are published and none were geocoded. P5 says the Iranian samples of this collection were taken in the
wintering season, so their `location_notes` say the breeding origin is unknown. P5 assigns its Iranian and
Kazakh birds to the eastern subspecies rubrirostris by locality; that is recorded as a note on
SAMEA112262521-SAMEA112262525 (applied by collector and locality, not from a record field).

Update 2026-12-23 (f-18): the published P14 was obtained. The sample statements relied on from its author
revision (P15) are unchanged, and its Appendix S1 says the collection's Iranian and Norwegian birds were shot
in the hunting season and the Finnish birds collected through the Finnish Game and Research Institute with
hunters; the Greek material was moulted feathers and one carcass. That is more direct support for wild birds;
specimen codes are still not given, so the link stays by collector and locality. DEC2 confirmed unchanged.

### SAMEA104378306: `captive (possible)` (DEC3)

- The only greylag of PRJEB20373 and of P1/P2. P1's appendix: "All samples were collected from captive
  birds, except for Greater White-fronted Goose and Barnacle Goose. All breeders insured us that
  hybridization is avoided at all times." Table S1 gives "Collection Brenders" for the greylag; the
  acknowledgments thank Jurre Brenders for help with blood sampling.
- For `captive`: a collection whose keepers P1 calls breeders. Against an unqualified `captive`: the
  breeders sentence is general, no birthplace is recorded, and a wild-born greylag kept in a collection is
  plausible for this common species, so the established-herd reading of POLICY 49 does not apply cleanly.
- Genetics (not used to set the type): it clusters with the wild greylags but sits slightly toward the
  domestic breeds on report PCA PC1 (-0.18 against -0.21 to -0.24 for the P3 greylags; domestic +0.06 to
  +0.15) and PC2 (-0.02 against +0.02 to +0.06). That is compatible with some domestic ancestry, which wild
  greylags also carry (P5), and settles nothing.
- Call: `captive (possible)`, basis `judgement`, notes `captive facility` and `origin unknown: may be
  wild-born or captive-bred`; no provenance. Confidence moderate. The independent reviewer agreed and
  rejected both unqualified `captive` and identity with the Öland museum bird (see Relationships, DEC10).
- Its SRA strategy is OTHER; P2 describes whole-genome sequencing, so `WGS` by paper (attention notes it).

### Landes/Landaise, Roman and Yili geese: `bred line` (DEC4)

Every one of these BioSamples has a breed field naming a domestic breed (Landes goose, Landaise goose, Landes
geese, Roman, Yili goose), and P6 and P7 describe them as domestic breeds. No wild alternative is plausible,
so `bred line`, basis `record`. Provenance fields are empty: a breed's place of origin (Landes, France; Rome,
Italy; Yili, Xinjiang) is breed history, not a wild founder locality; `location_notes` keep that and, for the
P6 flock, the sampling place (Nanfeng County, Jiangxi). The independent reviewer agreed.

Update 2026-12-23 (f-18): P8 names the Roman flock, "collected from Ningbo Langde Company in Zhejiang province",
one of six domestic breeds it sampled. DEC4 is confirmed unchanged; the farm is added to the Roman geese's
`location_notes` (provenance fields stay empty).

## Chromosome panel and sex (DEC11)

`kinship/panel.json` uses the NCBI sequence report [D2]: chromosomes 1-39 primary (autosomal), Z
(OZ124259.1) and W (OZ124267.1 with eleven W unlocalized scaffolds) sex-linked, MT organellar; chromosome 17
unlocalized and unplaced scaffolds unassigned. Every panel sequence has QC SNPs (chromosome 38: 15).

Z dosage agrees with the ZW system: birds with Z depth about 0.4-0.5 of the primary panel have almost no Z
heterozygotes and W calls present (females); birds near 0.9-1.0 have Z heterozygosity 0.07-0.18 and mostly
missing W (males). Unplaced scaffold CAXOSM010000084.1 carries 1,202 SNPs; it stays unassigned.

Recorded sexes conflict for twelve BioSamples recorded `male`: all nine Roman geese and SAMN21928429,
SAMN21928430 and SAMN21928432 (the four PRJNA767757 birds are all recorded male; only SAMN21928428 shows the
male pattern). The twelve show the female pattern (Z depth 0.38-0.47, Z heterozygosity 0.015-0.032, W
missing 0.16-0.25). Most likely the sex field was filled uniformly at submission, but that is not
established. Under POLICY 44 the records are left as they are and the conflict is in `attention`. No
decision depends on sex.

Update 2026-12-23 (f-18, DEC14 supersedes DEC11, same outcome): P8 Table 1a gives its ten Roman geese (RM1-RM10)
as one male and nine female, sexed by down colour in the first week. The nine sheet birds RM2-RM10 all show the
female pattern, so the BioSample `male` is wrong for at least eight of them, which fits uniform filling at
submission. P8 gives no per-bird sexes, so no `kinship/sex.tsv` is added and the records stay as they are; the
`attention` notes now cite P8.

## DNA quality: GC-dependent coverage (DEC5)

**Observation.** Nine PRJEB35788 birds, all credited to M. Heikkinen, have pipeline mean depth 12.9-30.9x but
median genotype depth 5-13 at the QC SNPs: SAMEA112262521, SAMEA112262522, SAMEA112262523, SAMEA112262524,
SAMEA112262526, SAMEA112262527, SAMEA112262528, SAMEA112262529, SAMEA112262530. Their genotype depth is
extremely uneven (q10 1-3, q99 up to 296; vcftools mean site depth 11-34). The other four P3 greylags
(SAMEA112262519, SAMEA112262520, SAMEA112262525, SAMEA112262531) and all domestic samples are even.

**Test of an explanation (GC-dependent library coverage).** Prediction: if library GC bias causes it, depth
should rise with chromosome GC content across the genome, the low-GC macrochromosomes should carry most of
the loss, and calls that do reach adequate depth should be ordinary. `investigations/gc_coverage.py`
(rerun: `python3 -I species/anser-anser/investigations/gc_coverage.py` from the repository root; reads the
QC VCF, `kinship/panel.json`, `kinship/chromosome_stats.tsv` and the sequence report [D2]) gives:

| sample | median DP chr 1-9 / 10-39 | chr 1-9 calls DP >= 8 | Spearman GC vs chromosome depth | het share DP>=10 GQ>=20, chr 1-9 | filtered genotypes |
|---|---|---|---|---|---|
| SAMEA112262519 (even) | 21 / 21 | 0.98 | -0.65 | 0.158 | 72,401 |
| SAMEA112262531 (even) | 24 / 26 | 0.97 | 0.05 | 0.159 | 72,225 |
| SAMEA112262525 (even) | 12 / 12 | 0.85 | 0.06 | 0.169 | 57,250 |
| SAMEA112262529 | 11 / 20 | 0.65 | 0.79 | 0.162 | 47,757 |
| SAMEA112262528 | 9 / 14 | 0.59 | 0.79 | 0.160 | 43,777 |
| SAMEA112262527 | 10 / 32 | 0.59 | 0.89 | 0.155 | 30,100 |
| SAMEA112262524 | 7 / 17 | 0.50 | 0.92 | 0.155 | 24,820 |
| SAMEA112262521 | 7 / 15 | 0.45 | 0.89 | 0.164 | 19,696 |
| SAMEA112262530 | 6 / 19 | 0.44 | 0.89 | 0.155 | 18,562 |
| SAMEA112262523 | 5 / 14 | 0.37 | 0.89 | 0.164 | 11,994 |
| SAMEA112262526 | 4 / 14 | 0.32 | 0.90 | 0.151 | 7,539 |
| SAMEA112262522 (formerly a rule failure; DEC12) | 3 / 13 | 0.33 | 0.90 | 0.166 | 5,964 |
| shallow domestic birds, 8-10x | 8-11 / 8-11 | 0.58-0.84 | negative | breed-specific | 42,000-61,000 |

Per-chromosome median depth for the most affected birds climbs from 3-12 on chromosomes 1-7 (40-43% GC)
to mostly 30-106 on the GC-richest small chromosomes (28, 30 and 34-39; 57-61% GC); the even birds are
nearly flat. The prediction holds on every count:
the effect follows GC across all 39 primary chromosomes (no single region, §7.1), and at adequate depth the
heterozygous share (0.151-0.166 on chromosomes 1-9) matches the even greylags (0.153-0.169). In
`kinship/samples_stats.tsv` their filtered F (-0.06 to +0.04), het_ratio against comparison peers
(0.94-1.05), median KING and IBS0 lie in the wild greylag range, and dp10_gq20 F matches filtered F.
Unfiltered pipeline F is inflated by heterozygote dropout where most of the genome is shallow
(SAMEA112262526 0.23, SAMEA112262530 0.18, SAMEA112262523 0.11, against 0.02-0.06 for the even birds).

Allele balance: their raw-call tails are wider (ab_low_tail 0.016-0.041 against 0.007-0.009 in the even
greylags) but overlap the shallow domestic birds (0.013-0.029) and rest on few heterozygotes for the worst
(ab_tail_hets 102 for SAMEA112262526, 405 for SAMEA112262523). Homozygote other-allele reads (hom_mixed at
most 0.001, vis_homref in the peer range) and directed shifts give no sign of mixed DNA. Damage screen:
Ti/Tv and C>T skew are ordinary. P3's own mapping rates for these birds are lower (86-95% against 97% for
the museum birds), consistent with weaker libraries; the cause of the GC bias (sample type, degraded DNA,
the PCR-based TruSeq Nano preparation) is not established and not needed.

**Decision.** The genotypes that pass standard filters are ordinary; the loss is in the number of usable
calls, concentrated on the low-GC macrochromosomes, and a user applying ordinary depth filters will get
reliable but fewer genotypes. That meets the `pass` row of SPEC 6.4 (an explained finding with ordinary
residual data) rather than concern (whose standard includes no satisfactory explanation after reasonable
checks) or failure (no demonstrated distortion of filtered calls). Each of the eight passing birds gets a
`DNA quality note:` with its chromosome 1-9 depth and surviving share, and for SAMEA112262523,
SAMEA112262526 and SAMEA112262530 the dropout warning. They stay eligible. SAMEA112262522 fails by rule
(below) and carries the same finding in `qc_evidence`. [2026-12-23, POLICY 56: the rule failure of
SAMEA112262522 no longer applies; DEC12 supersedes DEC5, keeps the eight calls above unchanged and gives
SAMEA112262522 the same pass with notes. See "SAMEA112262522: POLICY 56 reassessment".]

**What I weighed and the reviewer's reading.** I considered `pass with concern` for the most affected birds
(SAMEA112262526, SAMEA112262523, and perhaps SAMEA112262530, SAMEA112262521 and SAMEA112262524, whose
callable share of chromosomes 1-9 is below every evenly covered sample on the sheet), because analyses
sensitive to per-sample coverage, such as runs of homozygosity on unfiltered calls, would be distorted. The
independent reviewer, given the rule and evidence without my answer, called pass with notes for all eight
(high confidence for four, moderate-to-low for SAMEA112262530, SAMEA112262523 and SAMEA112262526), rejecting
concern because the mechanism is explained and the only useful next check, a depth-filtered re-estimate, is
already done and ordinary. I agree; the residual uncertainty is how few calls SAMEA112262526 (7,539
filtered genotypes, about 10% of an even bird) and SAMEA112262523 (11,994) keep. A human who prefers a
stricter default could exclude those two by a `selection.tsv` row; that would leave 10 selected.
The reviewer also suggested a note for SAMEA112262525; it is not GC-biased (Spearman 0.06, flat
per-chromosome depth) and its slightly wider allele-balance tails (ab_low_tail 0.028) are within the
shallow-bird range, so no note.

## SAMEA112262522: POLICY 56 reassessment (DEC12)

*Former rule failure (baseline d429668, superseded).* REV1 failed it for "high missingness" and REV2 accepted
the tool proposal `qc:f_miss>0.2` (F_MISS 0.21): one counted fail plus one counted flag met criterion 3,
`QC fail: high missingness (f_miss 0.21)`. The GC-dependent coverage above (chromosome 1-9 median depth 3,
5,964 filtered genotypes) was recorded as the likely reason for the missingness in `qc_evidence` without
changing the rule result.

*Question (2026-12-23, v2-p56-10).* POLICY 56 removed the reviewer criterion. Both numerical criteria pass
(F_MISS 0.2117 <= 0.50, mean depth 21.58 >= 5). Do the current genotypes of SAMEA112262522 (AnAn01U05, Gilan,
Iran; Eastern greylag) support ordinary population genomics? Checked as the worklist asks: GC-linked dropout
and heterozygosity at adequate depth against the worst passing greylags, SAMEA112262526 and SAMEA112262523,
and the evenly covered birds (`investigations/gc_coverage.py`, rerun unchanged; `kinship/samples_stats.tsv`,
`chromosome_stats.tsv`, `hom_bins.tsv`, `pairs_stats.tsv`).

| measure | SAMEA112262522 | SAMEA112262526 | SAMEA112262523 | even greylags (519, 520, 525, 531) |
|---|---|---|---|---|
| primary-panel calls / F_MISS | 73,934 / 0.212 | 83,133 / 0.113 | 85,384 / 0.089 | 86,508-89,472 / 0.044-0.071 |
| median DP chr 1-9 / 10-39; share of calls at DP <= 3 | 3 / 13; 0.434 | 4 / 14; 0.358 | 5 / 14; 0.265 | 12-24 / 12-26; 0.016-0.030 |
| chr 1-9 calls at DP >= 8; Spearman GC vs depth | 0.325; 0.90 | 0.323; 0.90 | 0.368; 0.89 | 0.85-0.98; -0.70 to 0.06 |
| DP >= 10, GQ >= 20 calls (no depth cap), chr 1-9 + 10-39 | 27,467 | 30,145 | 32,684 | 58,187-83,762 |
| het share of those calls, chr 1-9 / 10-39 | 0.166 / 0.159 | 0.151 / 0.143 | 0.164 / 0.155 | 0.153-0.169 / 0.155-0.162 |
| filtered genotypes (DP capped at 3x own median) | 5,964 | 7,539 | 11,994 | 57,250-72,401 |
| unfiltered pipeline F / filtered F / dp10_gq20 F | 0.274 / -0.074 / -0.076 | 0.234 / 0.024 / 0.046 | 0.107 / -0.056 / -0.058 | -0.045-0.055 / -0.073-0.002 |
| het_ratio (12 peers) | 1.089 | 0.942 | 1.047 | 0.966-1.045 |
| ab_tail_hets; low / high tail | 86; 0.047 / 0.023 | 102; 0.029 / 0.078 | 405; 0.040 / 0.017 | 3,293-10,943; 0.007-0.028 / 0.003-0.013 |
| other-allele read fraction at homozygotes, common-allele bins 5-19 / rare bins 0-4 | 0.00142 / 0.00033 | 0.00142 / 0.00030 | 0.00123 / 0.00033 | 0.00068-0.00092 / 0.00023-0.00031 |
| het Ti/Tv; ct_skew_fraction | 2.63; 0.253 | 2.61; 0.253 | 2.42; 0.267 | 2.28-2.48; 0.160-0.317 |

*Prediction and result.* If the missingness and raised unfiltered F are the same GC-linked dropout as in the
passing birds, then (1) the depth deficit should follow chromosome GC across all chromosomes, (2) heterozygosity
should recover at adequate depth to the level of comparable greylags, and (3) mixture or damage indicators
should stay at the level of the GC-biased peers. All three hold. (1) Spearman 0.90; per-chromosome median depth
rises from 3-4 on chromosomes 1-7 to 17-64 on chromosomes 17-31, as in SAMEA112262526, and no single chromosome
carries the effect (raw het rate 0.10-0.12 on chromosomes 1-7, 0.13-0.18 on the GC-rich chromosomes). (2) At
DP >= 10, GQ >= 20 the heterozygous share is ordinary on both chromosome classes, and filtered F -0.074 matches the
evenly covered eastern bird SAMEA112262525 (-0.073) and the other Iranian birds (-0.055, -0.058); its het_ratio
1.089 is the highest among the greylags but tracks that eastern F, rests on few joint calls and is corroborated by
nothing else. (3) Homozygote other-allele reads equal SAMEA112262526's; allele-balance tails rest on 86
heterozygotes (4 low, 2 high), too few to weigh; Ti/Tv and C>T skew are in the peer range; the whole kinship row
is ordinary (KING with the 12 wild greylags -0.090 to +0.036 on 2,051-5,787 joint sites; top directed shift
0.025). It is therefore the most extreme member of the same GC-dropout series, not a different failure mode:
about 10% fewer adequate-depth calls than SAMEA112262526 and twice its missingness, with ordinary calls where
depth is adequate.

*Reviewer disagreement.* REV1's explicit fail ("high missingness") is accurate as an observation (0.21 is the
highest in the cohort) but does not meet the ruling-23 standard: it is well below the 0.50 criterion and the
missing calls are explained by low-GC dropout, with ordinary genotypes where depth is adequate. REV1 itself
rejected the `qc:f_miss>0.2` proposal for this bird. REV2's "missing bioproject" (given to every PRJEB35788
bird) names no DNA quality problem; PRJEB35788 is traced to P3. Both comments stay in `reviewer_comments` and
`qc_evidence`.

*Decision.* Pass with notes (DEC12, superseding DEC5 and restating it unchanged for the other eight birds): a
`DNA quality note:` with its chromosome 1-9 depth, the surviving share, dropout-inflated F and missingness, and
that it keeps the fewest usable calls of the greylags. Nearest alternative, pass with concern: its residual data
are the thinnest of the series, but the concern row needs a credible risk without a satisfactory explanation,
and here the mechanism is explained and tested, the depth-filtered calls are ordinary, and no further check
could change use (a read-level or BAM check would only confirm the mechanism, so no SPEC 3.1 check was run).
Failure by judgement would need demonstrated distortion of the usable calls; there is none. Confidence:
moderately high. As for SAMEA112262526 and SAMEA112262523, a human preferring a stricter default could exclude
it through `selection.tsv`.

*Kinship and cohort consequences.* No `flag: insufficient kinship information`: it has finite filtered KING
with all 39 partners on 2,051-5,801 joint sites, enough to see a first-degree relative (KING about 0.23 here),
as for SAMEA112262526. Its two reviewed pairs change outcome from `not needed` to `keep both`.
SAMEA112262521-SAMEA112262522 (both Gilan, both GC-biased) is the top lead for each: KING 0.036, IBS0 0.0196,
k0 0.80 on 2,606 joint sites (dp6_gq20 0.055, dp10_gq20 0.048), below the weak recorded pair
SAMEA112262530-SAMEA112262531 (0.064 on 18,008 sites) and the second-degree range (0.10-0.15, DEC1). It stays
`unrelated or distant`, low confidence; a weak tie between two birds from one wintering site cannot be
excluded on so few sites, but as a `record` link it would cost no samples. SAMEA112262522-SAMEA112262523 is
background. SAMEA112262522 is already in the Eastern greylag population. It enters the default cohort (13
selected) and the report PCA fit.

*Independent check.* A Fable reviewer, given SPEC 6.4, POLICY 23, 47 and 56 and the evidence above without my
answer, called pass with notes (moderately high confidence, about 80%), with pass with concern as the strongest
alternative, rejected because the departure is one of degree from the passing GC-biased birds, the mechanism is
explained and the extreme values rest on small denominators. It judged REV1's fail factually accurate but
insufficient, saw no kinship consequence and no warranted SPEC 3.1 check, and suggested noting the PCA position
after refitting. Agreement on every point; no disagreement to resolve. Its suggested note wording (median
genotype depth against mean depth, F inflation, ordinary heterozygosity at depth >= 10, use depth-aware
filters) is covered by the adopted note and its evidence.

## YL3, SAMN21928429: hybrid flag (DEC6)

Question: does the Yili goose YL3 carry recent interspecific ancestry, and is its extreme heterozygosity a
DNA quality problem? Both reviewers accepted the tool flag `qc:het_f<-0.1` (pipeline F -0.48); two flags do
not meet criterion 3, so it is `below bar: excess heterozygosity (F -0.48)`.

- Evidence for recent Anser cygnoides ancestry: P7 reports introgression from Chinese domestic geese (swan
  goose origin) into Yili geese, "individual Yili geese were subjected to different degrees of
  introgression", with YL3 alone in its F_ST group "YL pop1" and lacking a greylag-type IGF-1 allele; P7
  Table S3 gives YL3 4,876,997 heterozygous SNPs, twice YL2 (2,344,289) and at the level of its swan geese
  (4.85-5.09 million). Here: filtered F -0.77, het_ratio 2.19, 4,224 private sites (next highest 1,562),
  median IBS0 0.077 against about 0.03 for other domestic birds, and it defines pipeline PC1 alone (0.92).
- Prediction for recent crossing: ancestry in chromosome-scale blocks. YL3's heterozygosity is about 2-3.5
  times YL2's on most primary chromosomes (chromosome 3: 0.282 against 0.099) and about equal on others
  (chromosomes 10, 22, 25, 27, 28, 31), as expected for a backcross rather than a uniform F1.
- Alternatives: mixed DNA would add heterozygotes with skewed allele balance and would not raise opposite
  homozygotes; YL3's allele balance is ordinary (ab_mid 0.702 against 0.706 for YL2, low tails 0.013/0.011)
  and its IBS0 with others is raised, so mixture is not supported. A within-species cross of domestic breeds
  would not give heterozygosity at the swan goose level. Limitation: no Anser cygnoides sample is in this
  VCF, so the donor is inferred from P7, not tested.
- Call: `flag: hybrid between Anser anser and Anser cygnoides`, no DNA quality concern, `bred line` kept.
  Confidence moderate-high for recent crossing, moderate for naming the donor. The independent reviewer made
  the same call and named `flag: possible hybrid` as the fallback if the paper-based donor is judged
  insufficient. Effect: projected in the report PCA; no cohort effect (bred line).

## Kinship calibration (DEC1)

`kinship/kinship.html`, `pairs_stats.tsv` and `samples_stats.tsv` (primary panel, filtered setting).
Population structure dominates KING-robust: between-group pairs have median KING -0.375. Within groups:
wild greylags (78 pairs) median KING -0.039, IBS0 0.028, k0 1.16, the east-west split making it negative;
Landes (105 pairs, three projects) median KING -0.026, IBS0 0.017, k0 0.72 (a closed breed); Roman (36)
median KING -0.038, IBS0 0.023, k0 0.97. Relationship classes are read against these medians:

- one first-degree pair, LD01-LD05 (KING 0.233, IBS0 0.0048, k0 0.29 of the Landes median);
- second-degree pairs at KING 0.10-0.15 with k0 about 0.45-0.5 of the group median (LD01-LD03, LD03-LD05,
  LD02-LD06, RM8-RM10), and weaker ties at 0.06-0.08 (LD04-LD06, LD02-LD04, SAMEA112262530-SAMEA112262531);
- no duplicates: the highest KING in the cohort is 0.233.

Whole-row shifts: only SAMN21928429 (YL3), from its hybrid ancestry. The GC-biased greylags have fewer joint
sites (as few as 2,051 in a pair) but ordinary rows; SAMEA112262521-SAMEA112262522 (2,606 sites) is the
thinnest comparison and is left unresolved below first degree. Rankings and values are stable at dp6_gq20
and dp10_gq20, and the whole panel (adding Z, W and unplaced scaffolds) gives the same top pairs in the same
order (largest change 0.058, no relationship class changes). Documented links: none (no paper gives
pedigrees); P6 removed LD33 (SAMN16814049) for PI_HAT > 0.5 with another bird, which is not on this sheet
(its highest KING here is 0.0041). Testable: first versus second degree within each breed and among wild
greylags; parent-offspring versus full siblings is not distinguished.

## Relationships (DEC8, DEC9, DEC10)

- SAMN26740353-SAMN26740357 (Landes LD01-LD05): `close relative`, `separate`, high confidence (DEC8). KING
  0.233 is twice the second-degree pairs of the same family, k0 sits near the full-sibling expectation, and
  REV1 accepted the tool's first-degree proposal. Both are bred line, so the default cohort is unaffected;
  the report PCA projects one (SAMN26740353).
- SAMN18744290-SAMN18744292 (Roman RM8-RM10): KING 0.147 lies between the second- and first-degree
  expectations, but IBS0 and k0 are about 0.46 of the Roman medians, the second-degree level (full siblings
  would sit near 0.25, parent-offspring near zero). `more distant relative`, `record`, moderate (DEC9).
- The other Landes ties and the wild pair SAMEA112262530-SAMEA112262531 (Lumijoki and Mustasaari, Finland;
  KING 0.064, k0 0.65 of the wild median): `more distant relative`, `record` (DEC9). They cost no samples.
- SAMEA104378306-SAMEA112262520 share the name AnAn01U02 (DEC10): a captive bird sequenced for P1/P2 and P3's
  Öland museum specimen NRM 20006278, from different projects; filtered KING -0.048, IBS0 0.030, an ordinary
  unrelated pair. Different birds; records kept apart.
- All other leads (highest KING or lowest IBS0 per bird) are within their group's background and resolve as
  `unrelated or distant`; pairs with SAMEA112262522 were `not needed` while it failed QC and are `keep both`
  since its POLICY 56 reassessment (DEC12).

## Default cohort

Candidates are the 13 passing wild greylags (SAMEA104378306 is captive (possible); the 26 domestic birds
are bred line). Until the POLICY 56 reassessment (DEC12, 2026-12-23) SAMEA112262522 failed QC and there were 12.
No `separate` link touches them, the one recorded tie (SAMEA112262530-SAMEA112262531) costs nothing, the weak
lead SAMEA112262521-SAMEA112262522 carries no restriction, and there is no over-sampled family, so all 13 are
selected: 7 from Sweden and Finland, 5 from Iran and Kazakhstan, 1 from Greece. No filtered F is near 0.90 and
no `selection.tsv` is needed. Limitations: nine of the thirteen carry the GC-coverage note, three of them
(SAMEA112262522, SAMEA112262526, SAMEA112262523) with few usable calls; the Iranian birds were sampled in
winter; there are no coordinates.

## PCA and populations

The report PCA, refitted on 2026-12-23 after the POLICY 56 reassessment with SAMEA112262522 in the fit (33,706
sites, 38 fitted; previously 33,410 sites, 37 fitted, with SAMEA112262522 excluded as a QC fail), separates wild
from domestic on PC1 (17.5%), Roman from Landes on PC2 (6.3%), and eastern from northern European greylags on
PC3 (3.7%; Iran and Kazakhstan -0.19 to -0.35, Greece -0.35, Sweden and Finland +0.08 to +0.46; the axis sign
flipped relative to the earlier fit). PC4 (3.4%) separates the Greek greylag (+0.87) from the eastern birds
(-0.11 to -0.33). See the Prespa Lakes follow-up below. SAMEA112262522 sits with the Eastern birds on PC3 (-0.31); on PC1 it is
the least negative greylag (-0.17 against -0.20 to -0.23), as expected for the bird with the most missing PCA
genotypes (27,838 called of 33,706, against 31,371 or more for every other bird), so its PC1 offset is not read
as ancestry. SAMN21928429 is projected (hybrid) and SAMN26740353 projected (separate from SAMN26740357). The archived pipeline PCA shows the same
east-west split on its PC3, including the evenly covered Kazakh bird, so the split is not a coverage artifact.

Populations (`populations.tsv`): Northern European greylag (Sweden and Finland, 7) and Eastern greylag
(rubrirostris; Iran and Kazakhstan, 5) are separated because the split is the main structure within the wild
birds and matches the subspecies assignment in P5; the Swedish-Finnish gradient stays within one group. The third wild population is Prespa Lakes greylag (U09, DEC15).
Domestic breeds are their own groups (Landes 15 across three projects in one tight cluster; Roman 9;
Yili, YL2 only, with the hybrid YL3 unassigned). SAMEA104378306 is unassigned (captive, unknown origin).

### Prespa Lakes (U09, SAMEA112262526, DEC15)

The initial review left U09 unassigned. Tim assigned it to Prespa Lakes greylag on 2026-12-23.
P3 Table S1 links U09 to GR1, collected at Miliónas near Little Prespa (D6). Bounas et al. (P16)
document a small, resident population there with evidence of a bottleneck. Their 51 mitochondrial
samples shared E7, also reported in the six Greek birds in P14 Table 2. We cannot identify U09
among those specimens. A visiting bird remains possible. We infer local membership from the
collection locality, the published population history and the autosomal evidence.

U09 overlaps the eastern birds on PC3 but separates on PC4. Uneven coverage could distort the fit.
To check this, we repeated PCA with the 13 wild birds alone, starting with the 74,733 site-filtered
autosomal SNPs. We kept 7,539 sites called in every bird at DP ≥8, GQ ≥20 and heterozygote allele
balance 20–80%, omitting the upper depth cap. Of these, 3,173 had at least two copies of the minor
allele. After centering and scaling by the expected genotype standard deviation, U09 had the largest
absolute score on the second axis. That held when omitting each autosome in turn. Shared sites
preferentially sample well-covered regions, so this check addresses missing genotypes and single
chromosomes without resolving all coverage bias. The PCA alone could not establish residency.

**Mitochondrial check.** We checked the U09 BAM read-group sample, then used its CSI index to
read the control region on OZ124297.1 (D7, D8). We counted one base per template, retaining the
higher-quality observation in overlapping mates, using primary, nonduplicate, QC-passing proper
pairs with mapping quality ≥30 and base quality ≥25. The consensus between the P14 primer sites
was unchanged on relaxing the alignment filters. A cytosine run around 15,614 had variable length
and lies outside the shorter marker comparison below.

We reconstructed the 204 positions of the P17 Fig. 3 comparison from the two sequenced blocks
of MH491824.1, checking the D4/D5 sequence (MH491823.1) against all 30 variable positions in
Table S2. U09 matched the ANS10 sequence (KT276342.1), equivalent to E6 on those 204 bases,
at 203 positions. At marker position 102 (OZ124297.1:15806), 15,017 of 15,059 templates carried
T instead of C, with support on both strands. E7 and E8 are each one step from E6 in Fig. 3.
The network gives distances without identifying the substitutions, and we found no labelled
E7 reference sequence in the sources checked. E7 is plausible given the population evidence.
The BAM does not establish that label. The assignment does not depend on it.

## Human review of coverage and publication notes

The nine DNA quality notes now give the fraction of 74,733 autosomal sites retaining
a genotype under the complete kinship filters. Earlier percentages above describe
the fraction of existing calls on chromosomes 1–9 reaching depth eight. Those two
quantities have different denominators. U05 retained 5,964 genotypes (8.0%).
At least 11 of 13 wild birds passed at 3,587 sites. Removing only the sample-specific
upper depth cutoff raised that count to 19,327 (investigations/overlap.tsv).

We compared U05 to U01 in 16 prespecified intervals on chromosomes 1, 2, 9 and 24.
An increasing function of GC content in 1,024 bp neighborhoods explained 69% of
U05 log-transformed depth variation when predicting each chromosome from the other
three. At high-depth SNPs supported by other birds, independent sets of eight
fragments repeated both alleles in 983 of 1,035 U05 tests. The contrast between
the two chromosome 9 intervals shows that this result depends on mapping quality.
The test measures repeatability within a library. It cannot establish a genome-wide
error rate or justify accepting every high-depth call. See investigations/local-depth/report.md
and inputs.tsv for the methods, GenomeArk alignments, variant calls and assembly sequence.

Tim retained the existing QC decisions and all 13 wild birds. The publication notes
describe the coverage limitation, the twelve recorded-sex discrepancies (DEC14) and
the independent evidence for Prespa (DEC15). We preserved the original sex records.

## Independent review

A Fable reviewer, given SPEC 6.1, 6.4, 7.1 and the POLICY rulings with the evidence and no answers, read the
five consequential questions. It agreed with every final call here: `wild` by paper for all 13 PRJEB35788
birds; `captive (possible)` with `captive facility` and `origin unknown` for SAMEA104378306;
`bred line` for the domestic breeds; the named hybrid flag for SAMN21928429 (moderate on naming the donor);
and pass with notes, not concern or failure, for the eight GC-biased greylags (moderate-to-low confidence
for SAMEA112262530, SAMEA112262523 and SAMEA112262526). Disagreement: my initial inclination toward concern
for the most affected birds, recorded above and withdrawn; its suggestion of a note for SAMEA112262525, not
adopted (reason above).

## Sign-off

- Date: 2026-12-21. Reviewer: v2-b43. Baseline commit: d429668. Fresh review under SPEC 0.2 with POLICY
  rulings 1-55.
- Sources checked: P1-P7 read in full with supplements (P3 Tables S1-S2, P6 Supplementary Data 3, P7 Tables
  S1-S3, P1 Appendix A, P5 Supplementary File 1); P15 (author revision of P14) read; P9-P13 read for the
  accession context only; ENA run reports for all six BioProjects [D1], NCBI sequence report [D2], ENA
  taxonomy [D3], BioProject record PRJNA722049 [D4], Europe PMC record of P8 [D5]. Downloads this session:
  the NCBI sequence report (api/ncbi) and P15 (papers/10.1111_age.12319/).
- Remaining gaps: P8 (Yang et al. 2022, Gene; source of PRJNA722049, `sample_match`) not obtained
  (subscription); P14 published version not obtained (author revision read; low priority). P3's individual
  codes are not traceable in P5/P15, so the Heikkinen collection link is by collector and locality. No
  coordinates exist for any wild bird. P1's read count for the PRJEB20373 greylag differs from the runs
  (unexplained, identity not in doubt). Twelve recorded male BioSamples show the female ZW pattern (left as
  recorded).
- Independent check: a Fable reviewer read Q1-Q5 (sample type of the P3 greylags, of SAMEA104378306 and of the
  domestic breeds; DNA quality of the GC-biased greylags; the YL3 hybrid flag) from rules and evidence first
  and agreed with every final call (see Independent review). Outstanding review need: a human may prefer a
  stricter default excluding the two most data-poor greylags (SAMEA112262526, SAMEA112262523; 10 selected).
- Counts: sequenced 40; QC pass 39 (SAMEA112262522 fails, rule criterion 3); passing wild 12; candidates 12;
  selected 12 (7 Northern European, 4 Eastern, 1 Greek). DNA quality: 8 pass with notes, 31 pass, 1 fail.
- Open decisions: none (DEC1-DEC11 settled by agent).
- Validation: `python3 src/validate.py anser-anser` 0 errors, 0 warnings. No material warnings.
- Report: `report.html` and `papers.md` rebuilt and inspected (usable-count trace 40 > 40 > 39 > 12 > 12 > 12;
  collections, decisions, QC failure and hybrid flag, PCA, heterozygosity, QC and relatedness figures,
  populations, grouped notes for reanalysis, per-sample evidence).
- Reassessed: POLICY 56 (judgement), 2026-12-23, v2-p56-10: SAMEA112262522 (AnAn01U05), a former reviewer-dependent rule failure (REV1 "high missingness"), is pass with notes: the most extreme of the GC-dependent coverage series (chromosome 1-9 median depth 3, F_MISS 0.21, 5,964 filtered genotypes against 7,539 for SAMEA112262526) with ordinary heterozygosity, allele balance, homozygote other-allele reads and kinship row at adequate depth; DEC12 supersedes DEC5 (other eight birds unchanged); its two pairs `not needed` -> `keep both`, no restriction; PCA refitted (38 fitted, 33,706 sites); independent Fable reviewer agreed (pass with notes, alternative concern rejected); validation 0 errors, 0 warnings; report rebuilt and inspected; counts QC pass 39 -> 40, passing wild 12 -> 13, candidates 12 -> 13, selected 12 -> 13 (Eastern greylag 4 -> 5); DNA quality 8 -> 9 pass with notes, 31 pass, 1 -> 0 fail; open decisions none.
- Updated: new papers (P8, P14), 2026-12-23, f-18: P8 (Yang et al. 2022, full text) read: PRJNA722049 link `sample_match` -> `data_availability` (DEC13 supersedes DEC7); Roman flock (Ningbo Langde Company, Zhejiang) added to location_notes, DEC4 confirmed; P8 Table 1a (Roman 1 male, 9 female) supports the recorded-sex conflict, records unchanged (DEC14 supersedes DEC11). P14 published version and supplements filed (P15 author revision agrees; Appendix S1 adds hunting/field collection modes): DEC2 confirmed. No consequential change, so no independent reviewer was needed (none run in this filing run). Kinship inputs unchanged, not rerun. Open decisions none; counts unchanged (sequenced 40, QC pass 40, passing wild 13, candidates 13, selected 13).
- Human review, 2026-12-23. Tim approved Prespa Lakes greylag for U09 (DEC15). Updated the northern and eastern PCA ranges. All 13 wild birds remain in the default cohort.
- 2026-12-23. Tim approved the final review with the nine revised DNA quality notes, PC3–PC4 view and three publication sections. No QC, kinship or cohort changes.
