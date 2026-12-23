# Haliaeetus albicilla (white-tailed eagle): judgement calls

Fresh review under SPEC 0.2 by v2-b22, 2026-12-21, baseline commit `d429668`. 96 sheet samples: 93 Sanger Tree of
Life resequenced juveniles in PRJEB57283 (Illumina NovaSeq X, 2025), one NIES Hokkaido bird (PRJDB7806), one Avian
Phylogenomics Project bird from Greenland (PRJNA212896) and one Korean rescued bird (PRJNA431699). Source keys are
in `sources.tsv`; decisions in `decisions.tsv`.

## 1. Sources and BioProjects (DEC5, DEC6)

- **PRJEB57283** (93 samples, 94 runs): no source paper. No paper or preprint cites the project, its study ERP142252,
  any sheet run or BioSample, or the BioSample `project name` BLAX_000107. The genome note P2 covers only PacBio HiFi
  and Hi-C of the reference bHalAlb1 (umbrella PRJEB57284). Searches are listed in `bioprojects.tsv`. The birds'
  origins are documented instead by the reintroduction programmes that sampled them (P1, D2-D6); none of those
  sources mentions sequencing, so they are used for origin only.
- **PRJDB7806** (SAMD00156790): no paper; the NIES scaffold assembly GCA_004320185.1 from the same BioSample has no
  publication field (D8).
- **PRJNA212896** (SAMN02333670): P3 data note, `data_availability` (Additional file 2 lists PRJNA212896); P3 Table 1
  (26X; 500 and 800 bp libraries) matches the two sheet runs. Specimen from GigaDB D1.
- **PRJNA431699** (SAMN08398476): P5, `data_availability`; Table S11c bases equal the sheet run.

## 2. Sample type and provenance (DEC7-DEC13)

All 96 samples are `wild`. No captive-bred account is plausible for any collection: every British and Irish
reintroduction took nestlings from wild nests, and the other birds are a field sample (NINA), free-living birds
(West Scotland, Hokkaido), a museum specimen caught in Greenland and a rescued Korean bird.

**East Scotland (DEC7, `location_basis = judgement`).** The 36 "East Coast Scotland" juveniles sampled in 2008-2012
by Phillip Whitfield (Natural Research): SAMEA117070532, SAMEA117070533, SAMEA117070534, SAMEA117070538,
SAMEA117070539, SAMEA117070540, SAMEA117070541, SAMEA117070542, SAMEA117070543, SAMEA117070544, SAMEA117070545,
SAMEA117070546, SAMEA117070547, SAMEA117070548, SAMEA117070549, SAMEA117070551, SAMEA117070552, SAMEA117070553,
SAMEA117070554, SAMEA117070555, SAMEA117070556, SAMEA117070557, SAMEA117070558, SAMEA117070559, SAMEA117070560,
SAMEA117070561, SAMEA117070562, SAMEA117070563, SAMEA117070564, SAMEA117070565, SAMEA117070566, SAMEA117070567,
SAMEA117070571, SAMEA117070572, SAMEA117070573, SAMEA117070574.
P1 (Whitfield of Natural Research a co-author) says that every June 2007-2012 nestlings were taken from monitored nests
in Møre og Romsdal, Hordaland and Sogn og Fjordane, kept at a hacking facility in northeast Fife and blood-sampled
there (15, 15, 15, 19, 16 and 6 birds per year 2007-2012; our 11, 9, 8, 3 and 5 for 2008-2012 fit within these).
D2 says the first east-coast breeding attempt was in 2013, so no wild-hatched east-coast juvenile existed in
2008-2012. The match is inferred from collector, region, life stage and years (no accession in P1), so the origin
`Norway: western Norway` is a judgement; confidence high. The record point (56.208, 3.149) lies in the North Sea;
reversing the longitude sign gives Fife, the release site, which is not the origin, so it is not used. Genetics agrees
without being relied on: SAMEA117070539 and SAMEA117070545 have full siblings among the NINA birds of 2021 (DEC15,
DEC16).

**Isle of Wight (DEC8, `judgement`).** Forestry England juveniles of 2019, 2021 and 2023: SAMEA117070483,
SAMEA117070484, SAMEA117070485, SAMEA117070487, SAMEA117070488, SAMEA117070489, SAMEA117070490, SAMEA117070491,
SAMEA117070492, SAMEA117070493, SAMEA117070494, SAMEA117070495, SAMEA117070499, SAMEA117070500, SAMEA117070501,
SAMEA117070502, SAMEA117070503, SAMEA117070504, SAMEA117070505 get `United Kingdom: Scotland` without coordinates.
D4: "All juvenile eagles are collected from wild nests in Scotland ... and then translocated to the Isle of Wight";
D3 says the same of 2019. The only other source of a juvenile there would be a wild-hatched English chick (the first
in 2023, per the programme), also wild. The record point marks the release area. The nest sites are not recorded.

**SAMEA117070486 (DEC9).** Also an Isle of Wight 2021 bird, but it is a full sibling of SAMEA117070512 (County Kerry
2023; Irish programme chicks come from Norway) and SAMEA117070537 (NINA, Norway 2023) (KING 0.26 and 0.25, k0 0.25
and 0.21). Three full siblings in three programmes in two years means either a Norwegian bird reached the Isle of Wight
programme or records were exchanged somewhere. Genetics cannot set a locality but it removes confidence in the
Scottish account for this bird, so its origin is left empty with the conflict in `location_notes`. It remains a wild
passing sample.

**County Kerry (DEC10).** The eight 2023 NPWS birds could be Norwegian donor chicks (D5, D6) or chicks hatched in
Ireland to reintroduced parents (two chicks a year fledged in Killarney National Park, D6). Both are wild; the
countries differ, so no origin is given. Collection dates of 25-30 May are earlier than the June collection of donor
chicks described in D5, which hints that some were Irish-hatched, but nothing records it per bird.

**NINA (DEC11, `record`, country only).** All 22 NINA juveniles of 2021 and 2023 carry the same point and name
(Stjørdal Municipality, 63.542, 10.936). Twenty-two nests cannot share one point; NINA also collected and handled the
Irish donor chicks (D5); and two NINA birds are full siblings of East Scotland birds from western Norway. The country
is the only detail all plausible accounts share.

**Coordinate corrections (DEC12, `judgement`).** SAMEA117070569 and SAMEA117070575 (56.439, 6) and SAMEA117070576
(57.273, 6.215) lie in the North Sea although recorded as West Coast Scotland; with the longitude sign restored they lie
on the west coast of Scotland. No other fix (swapped axes, degrees-minutes) gives a point in the recorded region.

**SAMN08398476 (DEC13, `wild`, `paper`).** The record isolate "captive individual" against P5: all blood samples came
from rescued animals euthanized during wound treatment except three named species from live birds at a rescue centre;
Table S3 gives this bird no live-animal mark. A rescued free-living eagle is wild-born (SPEC 6.1). The independent
reviewer agreed and saw no support for `captive (possible)`. Only the province is kept, because "sampling site Seosan"
may be where the bird was found or treated.

**SAMD00156790 (DEC20).** DNA from cultured skin cells of a free-living bird killed accidentally. No source calls the
culture immortalised; genotypes are ordinary. `flag: DNA from cultured cells`, not a long-term cell line.

## 3. DNA quality (DEC2-DEC4, POLICY 23)

**Observation.** A large part of PRJEB57283 shows genotypes that combine two birds. Ordinary birds (44 without any
signal) have at most 1.9% of deep (DP 15 or more) heterozygotes below 20% ALT and 0.9% above 80% (medians 0.95% and
0.37%), het_ratio up to 1.01, c_hom up to 0.0036 and filtered F 0.06-0.25. The affected birds add mirrored secondary
modes near 10-15% and 85-95% ALT (`kinship/het_hist.tsv`), from traces up to 38% of deep heterozygotes outside 20-80%
in SAMEA117070501, with heterozygote excess (het_ratio up to 1.82, filtered F down to -0.67), other-allele reads at
homozygous calls that rise with the cohort frequency of the other allele (c_hom up to 0.045), and a raised median
allele-balance shift against all partners. All are reproduced by `investigations/mixture_screen.py`.

**Prediction and tests.** If these are mixtures of two eagles, (1) the signal should be genome-wide, (2) a male-female
mixture should show a sex-chromosome dosage that no single bird can have, (3) where the second bird was also
sequenced, its heterozygotes should be almost all contained in the mixture with almost no opposite homozygotes, and
(4) Ti/Tv of the skewed heterozygotes should match ordinary heterozygotes (not damage).
1. Breadth: the share of raw heterozygotes outside 35-64% ALT exceeds the depth-matched cohort median on 26-32 of 32
   autosomes for every judgement failure (birds without any mixture signal: 1-20 of 32, mostly under 12). No region drives it (regional check,
   SPEC 7.1, satisfied).
2. Sex chromosomes: ordinary birds fall cleanly into ZW (Z relative depth about 0.5, W missing 0.08-0.17; 37 birds)
   or ZZ (Z about 1.0, W missing 0.62-0.67; 36 birds). Every bird outside both classes (21) is a judgement failure, a rule failure with the same
   pattern or a concern, except SAMEA117070506 at 1.5x: for example SAMEA117070501 (Z 0.77, W missing 0.11), SAMEA117070574 (0.67,
   0.13), SAMEA117070573 (1.0, 0.17), SAMEA117070546 (1.05, 0.40), SAMEA117070492 (1.0, 0.47). Z near 1.0 with W reads
   present needs DNA from a male and a female.
3. Containment: SAMEA117070549, SAMEA117070546 and SAMEA117070565 carry 99.8, 99.4 and 99.1% of the filtered
   heterozygotes of the ordinary bird SAMEA117070541 with 0-1 opposite homozygotes; SAMEA117070522 carries 99.3% of
   SAMEA117070525; SAMEA117070507 94.8% of SAMEA117070502; SAMEA117070494 95.7% of SAMEA117070483. Real first-degree
   pairs share 56-61%. Several of these cross collections and years (SAMEA117070501, Isle of Wight 2021, carries 92%
   of SAMEA117070541, East Scotland 2008), which points to mixing after collection, probably in DNA handling.
4. Ti/Tv of skewed heterozygotes matches all heterozygotes in the failures (2.27-2.53 against 2.35-2.51), so not damage; all runs share the same
   "Standard" NovaSeq X protocol, so not a library type effect; depth-matched peers are ordinary.
Alternatives: population structure or hybrid ancestry would give balanced heterozygotes, not 10-15% modes, and could
not put W reads into a male; a mapping artefact would be regional. The cause (cross-contamination or index
misassignment) cannot be separated without run or plate identifiers, which were not examined.

**Decisions.**
- Fail by judgement, `mixed DNA (genome-wide allele-balance distortion)` (DEC2), 25 samples: SAMEA117070483,
  SAMEA117070484, SAMEA117070487, SAMEA117070489, SAMEA117070490, SAMEA117070491, SAMEA117070492, SAMEA117070494,
  SAMEA117070498, SAMEA117070499, SAMEA117070501, SAMEA117070502, SAMEA117070503, SAMEA117070507, SAMEA117070517,
  SAMEA117070522, SAMEA117070546, SAMEA117070549, SAMEA117070556, SAMEA117070560, SAMEA117070561, SAMEA117070565,
  SAMEA117070573, SAMEA117070574, SAMEA117070575. In 22 of them 17-38% of deep heterozygotes lie outside 20-80%
  (het_ratio 1.07-1.82); SAMEA117070483 and SAMEA117070502 look ordinary on filtered F only because the 0.2-0.8
  balance filter removes the minority-genome heterozygotes, which the pipeline genotypes keep. SAMEA117070492,
  SAMEA117070503 and SAMEA117070517 are the weakest failures (about 10% outside 20-80%, het_ratio 1.12-1.13, a 10-15%
  ALT mode in kinship/het_hist.tsv, W reads in the male SAMEA117070492, Z heterozygosity 0.14 in the female
  SAMEA117070517): a heterozygote excess of 12-13% that survives the standard filters is a material distortion, so
  they fail rather than pass with concern. Why not the adjacent category: the mechanism is demonstrated, not merely
  suspected, and no further check could make the present genotypes suitable.
- Former rule failures with the same pattern: SAMEA117070495, SAMEA117070557, SAMEA117070558, SAMEA117070570
  failed only on the pipeline reviewer's "low mapping rate"; under POLICY 56 they now fail by judgement for mixed DNA
  (DEC21, section 8). SAMEA117070534 fails the depth criterion and is too shallow to assess.
- Pass with concern (DEC3): SAMEA117070566 (6.7% outside 20-80%, het_ratio 1.05, c_hom 0.015, W reads in a male),
  SAMEA117070488 (5.1%, c_hom 0.020), SAMEA117070525 (4.3%, c_hom 0.013, W missing 0.57 in a male). The admixed
  fraction is smaller and the filtered heterozygote excess 3-5%; a read-based contamination estimate could show the
  genotypes usable after filtering. Left out of the default cohort.
- DNA quality note (DEC4): SAMEA117070500, SAMEA117070511, SAMEA117070520, SAMEA117070553, SAMEA117070555,
  SAMEA117070568: a trace 10-15% / 85-95% mode or other-allele reads at homozygous calls with ordinary heterozygosity.
- Not assessable at depth: SAMEA117070519 and SAMEA117070545 (about 8x; 182 and 255 deep heterozygotes); no concern.
- SAMN02333670 (Greenland): filtered F 0.58 and het_ratio 0.45 with clean allele balance; low diversity of an isolated
  population, not a DNA quality problem. Its F_MISS 0.24 (reviewer flags only) reflects old 100 bp PCR libraries and
  divergence from a European-dominated call set.

**Independent review (Fable, read-only, given the rules and data before any answer).** It independently placed the
same 22 samples in fail (high confidence for 12, lower-fraction mixtures for 10), SAMEA117070492, SAMEA117070503,
SAMEA117070517 in fail at moderate confidence ("concern is defensible"), and SAMEA117070566, SAMEA117070488,
SAMEA117070525 in pass with concern. It supported the term "mixed DNA" on the sex-chromosome, containment and
homozygote-read lines. Differences: it also suggested a DNA quality note for SAMEA117070540 (3.4% outside 20-80%);
I did not add one, because its excess is one-sided (low tail only), it has no other-allele reads at homozygous calls
(c_hom below zero) and at 11x its deep heterozygotes are a selected subset. It noted that the per-chromosome breadth
metric uses the 35-64% window and cannot see the far tails, so breadth is not demonstrated for the trace-note tier,
which is why those birds get notes only.

## 4. Kinship (DEC1, DEC14-DEC17, DEC19)

**Calibration (DEC1).** The mixed samples raise KING and remove opposite homozygotes with every partner (for example
SAMEA117070501 and SAMEA117070487 are the highest-KING partner of most birds), so the reviewers' king `relative` and
`duplicate` calls are artefacts of mixing. Calibration therefore uses the birds without a mixture signal. A background
run (`kinship.py --background`, 55 members: the PRJEB57283 birds other than the DEC2 and DEC3 samples, the five rule
failures with the mixed-DNA pattern and the five birds under 2x; 52,632 sites) gave unrelated KING median -0.045, 99th percentile 0.040, IBS0 median 0.035;
KING-robust of the candidate pairs is unchanged and k0 moves by less than 0.04, so the readings below hold. First
degree shows as KING 0.22-0.26 with k0 0.21-0.33; second degree about 0.10-0.13 with k0 0.45-0.6. No same-genome pair
exists among passing birds.

**Pairs among passing wild birds.**
- SAMEA117070551 and SAMEA117070559 (DEC14): close relative, high; full-sibling pattern; SAMEA117070551 kept by depth.
- SAMEA117070516 and SAMEA117070539 (DEC15): close relative, high; Norway 2021 and East Scotland 2008.
- SAMEA117070519 and SAMEA117070545 (DEC16): close relative, moderate; both about 8x, 11,464 joint sites; dropout adds
  opposite homozygotes, which biases against relatedness, and the dp6 and dp10 settings agree (KING 0.26).
- SAMEA117070544 and SAMEA117070572 (DEC17): uncertain, leans first degree, separated. KING 0.18 and k0 0.33 lie
  between the classes, but both rows sit low (median KING -0.145 and -0.114, filtered F 0.21 and 0.19), so the excess
  over their own background matches the full-sibling pairs. The independent reviewer read it the same way.
- More distant (record): SAMEA117070518 and SAMEA117070532 (second degree), SAMEA117070497 and SAMEA117070520 (third
  degree), SAMEA117070525 and SAMEA117070568 (second degree; SAMEA117070525 is a concern). SAMEA117070511 and
  SAMEA117070566: uncertain, leans weaker (record); SAMEA117070566 carries low-level mixed DNA.
- SAMEA117070486 is a full sibling of SAMEA117070512 and SAMEA117070537 (see DEC9). Since the POLICY 56 reassessment
  (section 8) SAMEA117070537 passes, so the pair with SAMEA117070486 restricts the default cohort (`keep both`,
  `separate`); SAMEA117070512 is a DNA quality concern and out of the default cohort.

**Near-identical mixtures (DEC19).** SAMEA117070546, SAMEA117070549, SAMEA117070565 and SAMEA117070573 (with
SAMEA117070570 slightly less so) have near-identical genotypes (pairwise discordance 0.03-0.11; `same_animal = unsure`
for SAMEA117070546 and SAMEA117070573, SAMEA117070565 and SAMEA117070573, SAMEA117070546 and SAMEA117070549,
SAMEA117070546 and SAMEA117070565, SAMEA117070549 and SAMEA117070573, SAMEA117070549 and SAMEA117070565) although the
records give different juveniles of different years. Each carries the heterozygotes of SAMEA117070541. Either the same
mixed DNA reached several samples or one bird was sampled more than once; it cannot be settled and is not needed,
because all fail. SAMEA117070541 itself is ordinary and keeps no duplicate note.

**Insufficient kinship information.** SAMEA117070506, SAMEA117070513, SAMEA117070514, SAMEA117070529 and
SAMEA117070577 (0.07-1.9x) have no partner with finite filtered KING, so their relationships cannot be assessed; they
carry `flag: insufficient kinship information` and fail QC by the fixed criteria anyway.

The near-identical pairs above are `same_animal = unsure` with `cohort_effect = separate` as SPEC 7.4 requires for a
possible duplicate; the outcome is `not needed` because both members fail.

**Families and coverage.** The four separated pairs are independent (no shared members); no extended family dominates.
The Norway-East Scotland full siblings 12-13 years apart fit long-lived pairs on the same western Norwegian
territories.

## 5. Default cohort

After the POLICY 56 reassessment (section 8): 61 samples pass QC, all wild; 4 are DNA quality concerns (DEC3 and
SAMEA117070512, DEC22), leaving 57 candidates; 5 relatives are left out (SAMEA117070516, SAMEA117070519,
SAMEA117070537, SAMEA117070544, SAMEA117070559), so 52 are selected: 49 Northwest European birds, the two East Asian
birds and the Greenland bird. Before the reassessment the counts were 57 QC pass, 54 candidates and 50 selected;
SAMEA117070552 (East Scotland) and SAMEA117070576 (West Scotland) joined the default cohort. No haploid-like birds
(filtered F at most 0.58). The genome individual (bHalAlb1, Iceland) is not on the sheet. The loss to mixed DNA (29 by
judgement: DEC2 and DEC21) falls on every collection, so collection coverage remains: Isle of Wight 6, County Kerry 3, NINA 14, East
Scotland 22, West Scotland 4 among the selected European birds.

## 6. Populations (DEC18)

Northwest Europe (all 93 PRJEB57283 birds): every British and Irish release derives from Norwegian nestlings (D2, P1,
D4-D6), the report PCA shows one continuous cloud (PC1 4.6% of variance) with collections interleaved, and first-degree
links connect Norway, East Scotland, the Isle of Wight and Kerry. East Asia (SAMD00156790, SAMN08398476): the two birds
separate together on PC3. Greenland (SAMN02333670): recorded as H. a. groenlandicus (D1), alone on PC4. Only two and
one birds, respectively.

## 7. Panel (POLICY 25, 44)

Primary: the 32 autosomes of GCA_947461875.1 (D9, P2). Z (OX381639.1, plus unlocalized CANHOD010000001.1) and W
(OX381644.1) are separate. The labels behave as expected: birds split into Z relative depth about 0.5 with W called and
about 1.0 with W mostly uncalled (section 3); the recorded male SAMN02333670 is in the second group. Inferred sexes are
informational and not entered in `kinship/sex.tsv`. GATK hard filters alone remove 21.7% of sites. Under the `gatkonly` and `site` settings
(no genotype filters) the candidate relatives keep their order (for example SAMEA117070551 and SAMEA117070559 0.250
and 0.241); only the shallow pair SAMEA117070519 and SAMEA117070545 drops (0.19 and 0.18), as dropout predicts.

## 8. POLICY 56 reassessment (DEC21-DEC23)

Targeted update, 2026-12-23, v2-p56-3; no other decision reopened. Eight birds pass both fixed criteria and had
failed only because pipeline reviewer 1 failed them manually for "low mapping rate" (`REV1 fail`, with accepted
mapped<50 / mapped<80 tool proposals). Under POLICY 56 that is supplementary evidence, so each was judged on its
genotypes: SAMEA117070495 (95600), SAMEA117070512 (95617), SAMEA117070537 (95642), SAMEA117070552 (95657),
SAMEA117070557 (95662), SAMEA117070558 (95663), SAMEA117070570 (95675), SAMEA117070576 (95681). Mapping is 32-67%
(nearly all other PRJEB57283 birds 94-99.7%; four clean birds 83-89%); depth 7.0-18.5x; F_MISS 0.15-0.23.

**Disagreement with the reviewer.** Reviewer 1's call was about mapping, not genotypes. Unmapped reads lower effective
depth (already in `mean_depth`) but leave the mapped calls intact: 537, 552 and 576 map 43-59% yet look like clean
birds, while 570 maps best of the eight (67%) and shows the strongest distortion. Mapping rate does not track the
mixed-DNA signal, so the four failures below fail for mixed DNA, not for mapping. Four of the eight still fail, so
the reviewer's practical outcome stands for half of them.

**Comparisons.** Each bird was compared with (a) the ordinary PRJEB57283 birds of section 3 (ab_low_tail at most
0.0188, ab_high_tail at most 0.0094, het_ratio at most 1.01, c_hom at most 0.0036, filtered F 0.06-0.25); (b) clean
depth peers: SAMEA117070519, SAMEA117070545 and SAMEA117070523 at 7-8x for the 6-8x birds (het_ratio 0.93-1.05, ab_low_tail
0.015-0.044, ab_high_tail 0.008-0.033, c_hom 0.0005-0.0020); clean 10-15x birds for the rest (ab_high_tail
0.002-0.007, 0.1-0.4% of deep heterozygotes at 85-95% ALT); (c) the affected tiers: DEC2 failures (weakest 492,
503, 517: het_ratio 1.12-1.13, ab_shift 0.058-0.073, c_hom 0.010-0.023), DEC3 concerns and DEC4 notes. Measurements
are from `kinship/samples_stats.tsv`, `het_hist.tsv`, `hom_bins.tsv`, `chromosome_stats.tsv` and
`substitutions.tsv` and `investigations/mixture_screen.py`; none of these inputs changed, so no kinship rerun.

**Fail by judgement, mixed DNA (DEC21): SAMEA117070495, SAMEA117070557, SAMEA117070558, SAMEA117070570.**
- SAMEA117070570: het_ratio 1.66, filtered F -0.55, ab_shift 0.25; 31/32 autosomes; Z relative depth 0.75 with W
  missing 0.15 (male and female DNA); carries 88.9% of DEC2 bird SAMEA117070573's heterozygotes with 0 opposite
  homozygotes (DEC19 cluster). Indistinguishable from DEC2.
- SAMEA117070557: het_ratio 1.48, filtered F -0.38 (dp10_gq20 -0.40) on 4,589 filtered heterozygotes; 30/32
  autosomes; Z 0.83 with 2,756 W sites called; carries 77.4% of DEC2 bird SAMEA117070560's heterozygotes with 7
  opposite homozygotes at 6x. Only 106 deep heterozygotes and a low c_hom (0.004); at 6x a large minority fraction is
  called heterozygous, so a low homozygote slope does not contradict mixture.
- SAMEA117070495: 10.6% of 983 deep heterozygotes in the 10% ALT bin and 6.4% at 85-95%; het_ratio 1.27, filtered F
  -0.17, ab_shift 0.14; homozygote other-allele reads rise with cohort frequency (184 of 24,346); 29/32 autosomes.
  An ordinary male on the sex chromosomes and no containment, both uninformative for a male or unsequenced
  contributor. Matches DEC2 bird SAMEA117070499 at similar depth (het_ratio 1.24, F -0.156).
- SAMEA117070558 (95663), examined although its ab_shift (0.076) is below the kinship.html 0.10 mark: that mark does
  not separate the tiers here, since the weakest DEC2 failures sit at 0.058-0.073. Prediction if a second eagle's DNA
  is present: mirrored low and high allele-balance modes, other-allele reads at homozygous calls that rise with the
  cohort frequency of that allele, and breadth across chromosomes. All three hold: 8.3% and 3.5% of 1,909 deep
  heterozygotes at 5-15% and 85-95% ALT (clean 7-8x peers 2.0-5.1% and 0.6-2.7%); 384 of 16,461 homozygotes carry
  other reads, rising monotonically over 19 frequency bins from 0.7 to 29 per mille (c_hom 0.014; peers flat,
  0.0005-0.0020); het_ratio 1.185 (above every clean bird and the weakest DEC2 failures); raw skew above the
  depth-matched median on 23 of 32 autosomes. Not supporting: filtered F only -0.064, an ordinary female on the sex
  chromosomes (Z raw het rate 0.095 against 0.053-0.088 in clean females: weak), and containment of DEC2
  SAMEA117070561 is uninformative (48%, 49 opposite).
  Alternatives checked: (i) a separate library anomaly is real (GC-biased coverage: macrochromosome relative depth 0.83,
  microchromosomes 1.16-2.16; at DP 10 or more twice as many C>T-class as T>C-class sites are called, giving het Ti/Tv
  3.08), but the skewed-heterozygote Ti/Tv equals the all-heterozygote Ti/Tv (3.07), the heterozygote fraction at C>T
  sites is not raised (0.189 against 0.214 in SAMEA117070519) so it is not damage, and the imbalanced share of raw
  heterozygotes is the same on macro- and microchromosomes (independent reviewer: 0.570 on the 8 largest autosomes,
  0.572 on the rest), so coverage bias does not produce the skew; nor can it make other-allele reads track eagle
  allele frequencies; (ii) region: `python3 src/kinship.py haliaeetus-albicilla --check-region OX381638.1 --focus
  SAMEA117070558` (the macrochromosome with the highest local excess) gives ab_shift 0.0764 to 0.0739, c_hom 0.0140 to
  0.0137, ab_mid_def 0.191 to 0.189 (species median 0.025), filtered F -0.064 to -0.078; no chromosome is influential;
  (iii) low depth: clean peers at 7-8x are ordinary. Only 22% of panel genotypes survive standard filters, so little
  usable data would remain anyway.
- Why not pass with concern: the distortion is genome-wide, survives the standard filters and equals or exceeds
  settled DEC2 failures; no further check could make these genotypes suitable. `mixed DNA` is supported to the same
  degree as in DEC2 (frequency-tracking other-allele reads, plus sex dosage and containment for 557 and 570).

**Pass with concern (DEC22): SAMEA117070512** (County Kerry 2023, 7.4x). Heterozygote excess: het_ratio 1.11 and
filtered F -0.034 against its full siblings SAMEA117070486 (1.00, 0.078) and SAMEA117070537 (1.03, 0.041) and
clean 7-8x peers (0.93-1.05); at low depth dropout would raise F, not lower it. ab_shift 0.073 (peers
0.018-0.035), 21/32 autosomes. Independently, as a male (Z 1.00) it has 1,824 W sites called at W relative depth
0.67 and W het rate 0.134, against 1,484-1,688, 0.91-1.0 and 0.06-0.10 in every clean male, although lower depth
should give fewer W calls: a minority female contributor would predict this. Against: deep-heterozygote tails (11
and 8 of 265 calls) are within peer noise, and the homozygote other-allele slope is flat (65 of 15,079; c_hom 0.0036)
where SAMEA117070558 at the same depth shows a clear slope, so the test had power and the mixture prediction is only
partly met. A credible risk with conflicting evidence: concern, not failure. Pass with notes fits less well because
the excess relative to full siblings and the W pattern are unexplained in a project where a third of the birds are
mixed. Next check: a read-based contamination estimate against cohort allele frequencies and read depth at
female-specific W positions. Left out of the default cohort; its full-sibling pairs remain recorded.

**Pass (DEC23): SAMEA117070552, SAMEA117070576; pass with notes: SAMEA117070537.**
- SAMEA117070552 (12.2x): het_ratio 0.97, filtered F 0.099, ab_shift 0.008, c_hom 0.0012, tails 0.0187 / 0.0093
  (at the edge of the ordinary range), 8/32 autosomes, ordinary male W pattern.
- SAMEA117070576 (16.7x): het_ratio 0.97, filtered F 0.105, ab_shift 0.021, c_hom 0.0029 (clean bird
  SAMEA117070530 0.0036), 13/32 autosomes, 90% of panel genotypes pass filters.
- SAMEA117070537 (11.9x): ordinary heterozygosity (het_ratio 1.03, filtered F 0.041, ab_shift 0.030, flat c_hom
  0.0027, 7/32 autosomes), but a trace 85-95% ALT mode (1.3% of 2,457 deep heterozygotes; ab_high_tail 0.0154
  against at most 0.0067 in clean 10-15x birds), the DEC4 pattern, so `DNA quality note`.
- Each of the four passing birds keeps `flag: anomalous pattern in QC review (low mapping rate)`, preserving the
  reviewer's observation for anyone reprocessing reads.

**Downstream.** SAMEA117070537 now passes, so its full-sibling pair with SAMEA117070486 (DEC9, KING 0.247, k0
0.21) restricts the default cohort: SAMEA117070486 (25x) is selected and SAMEA117070537 left out. SAMEA117070552 and
SAMEA117070576 have no relative among passing birds (top partners are DEC2 mixtures, whose KING is inflated; the
SAMEA117070575-SAMEA117070576 row stays `uncertain`, `none`, as 575 fails). Pair texts naming the four birds as
rule failures now cite DEC21. The DEC1 background run already contained all eight birds; its
membership was not a QC filter, and the only bird it now contains with a possible mixture is SAMEA117070512 among
55, which cannot move the calibration. Populations (DEC18) are unchanged. The report PCA was refit (36,408 sites;
SAMEA117070537 fitted and SAMEA117070486 projected); the axes are unchanged in meaning. Mechanical refresh:
`draft.py --refresh-qc` removed the obsolete "low mapping rate" phrase from the six fixed-criterion failures
(SAMEA117070506, SAMEA117070513, SAMEA117070514, SAMEA117070529, SAMEA117070534, SAMEA117070577); their QC and DNA
quality classes and default membership are unchanged.

**Independent review (Fable, read-only, given the standard and evidence first without my outcomes).** It recomputed
the packet figures from the source tables and reached the same outcome for all eight: fail for 570 (high
confidence), 557 and 495 (moderate-high), 558 (moderate, "mixed DNA" defensible to the same degree as 503/517/492,
with "genome-wide allele-balance distortion" as the descriptive fallback); pass with concern for 512 (low-moderate;
pass with notes "nearly as defensible"); pass with notes for 537; pass for 552 and 576 (it noted 576's c_hom as a
possible note, within the clean range, so none added). It added the macro- and microchromosome split for 558 cited
above. No disagreement to resolve.

## Sign-off

- Date 2026-12-21; reviewer v2-b22; fresh review under SPEC 0.2 from baseline commit `d429668` (POLICY rulings 1-55).
- Sources checked: ENA/NCBI records for all four BioProjects (D7, D8, D10), sequence report D9, genome note P2, P3 and
  its Additional file 2, P4 text, GigaDB D1, P5 with Additional file 1, P1, D2-D6; Europe PMC, preprint and keyword
  searches listed in `bioprojects.tsv`. No source paper exists for PRJEB57283 or PRJDB7806 (`none found`).
- Gaps: P4 supplementary tables (not needed; D1 gives the specimen); NINA reports and web pages (bot check), Natural
  Research reports, annual Isle of Wight and Irish release numbers; which Kerry birds were Norwegian donor chicks; the
  NINA nest localities; run, lane or plate identifiers that could separate cross-contamination from index
  misassignment in PRJEB57283.
- Independent check: a Fable reviewer (read-only, rules and data first) reviewed the DNA quality categories, the
  candidate relatives and the type of SAMN08398476; agreement on all fail and concern calls, one difference on an
  informational note (SAMEA117070540, section 3). No further review need beyond a human look at DEC2 (25 judgement
  failures) and DEC9 (SAMEA117070486).
- Counts: sequenced 96; QC pass 57; passing wild 57; candidates 54; selected 50.
- Open decision IDs: none.
- Validation: `python3 src/validate.py haliaeetus-albicilla`: 0 errors, 0 warnings.
- Material warnings: none from validation. Substantive caution: 29 of 93 PRJEB57283 samples show mixed DNA (25 failed
  by judgement, 4 also failing the fixed criteria) and 3 more are concerns; anyone reusing this project should screen
  for contamination.
- Report: `report.html` and `papers.md` built and inspected (usable-count trace 96 to 57 to 54 to 50, collection rows,
  QC groups, decisions, heterozygosity, QC, PCA and relatedness figures).
- Reassessed: POLICY 56 (judgement), 2026-12-23, v2-p56-3: the eight former reviewer-dependent "low mapping rate" failures were judged on their genotypes (section 8). SAMEA117070495, SAMEA117070557, SAMEA117070558 (95663, examined although its ab_shift 0.076 misses the plot mark) and SAMEA117070570 are fail by judgement, mixed DNA (DEC21). SAMEA117070512 is pass with concern (DEC22). SAMEA117070537 is pass with notes, and SAMEA117070552 and SAMEA117070576 pass (DEC23). No decision superseded. The SAMEA117070486 pairs with SAMEA117070537 and SAMEA117070512 are now keep both. Six fixed-criterion failures were refreshed mechanically with classes unchanged. Report PCA refit and QC caption updated. Independent check: Fable, given the standard and evidence first, agreed on all eight, so there was no disagreement. Validation: 0 errors, 0 warnings; report inspected. Counts: sequenced 96; QC pass 57 → 61; passing wild 57 → 61; candidates 54 → 57; selected 50 → 52 (adds SAMEA117070552 and SAMEA117070576). Open none.
