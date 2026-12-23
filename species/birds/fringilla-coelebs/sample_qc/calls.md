# Judgement calls: Fringilla coelebs

Fresh review under SPEC 0.2 by v2-b57, 2026-12-22, from baseline d429668. 25 sheet samples: 24 blood-sampled wild
birds resequenced by Leroy et al. 2021 (P1; 15 on La Palma, 9 at Segovia) and the Chicago library of the Recuerda et
al. 2021 assembly specimen (P4). The mapped assembly bFriCoe1.1 (GCA_963513975.1) is from another bird (SAMEA9359753,
P6), not on the sheet.

## Sources and data types

**PRJNA661201 → P1** by its data statement (`data_availability`); the authors' Table S3 (read in the preprint
supplement P2, because the Cell Press supplement sits behind a bot check) lists every sheet run as "This study". P3
(2024) also names SAMN16094451-SAMN16094459 in its data statement but reuses them three years after P1 published
them; it is cited for field IDs and sampling only. **PRJNA674347 → P4** by its data statement (SRR12998620–22).

**SAMN16636146 is `non-WGS: Hi-C/Chicago` (DEC5).** Its only sheet run, SRR12998621, is the Dovetail Chicago library
(library name "Chicago", design "Chicago library by Dovetail (Putnam et al. 2016)", P4 supplementary methods:
chromatin reconstituted in vitro, DpnII digestion, proximity ligation). Chicago pairs span long distances by design,
which is what REV1 saw ("only 50 % or so properly paired"; proper pairs 55.5% against 97.5-98.2% for the others). The
sample fails QC and is left out of kinship. The same BioSample has a 120 Gb shotgun run (SRR12998622) that the
pipeline did not use; rerunning with that run would give a usable genome of a wild Torreiglesias female. Fable agreed
(high confidence). This was the only REV2 manual fail ("HiC"), which names a data type, not a counted QC problem.

All 24 PRJNA661201 samples are ordinary individual WGS (one Novogene PE150 library per bird, P1).

## Sample type (DEC6)

All 25 are `wild`, basis `paper`. P1: "All Zosterops and Fringilla individuals were captured using mist nets" and blood
was taken by brachial venipuncture; the records say breed "wild", dev stage "Flying", tissue blood; P3 adds that the
Segovia birds were banded and "released unharmed at the site of capture". P4's specimen was "a common chaffinch female
captured in Torreiglesias". No captive alternative is plausible for mist-netted songbirds at field sites.

## Species identity of the La Palma birds (DEC2, open)

**Question.** The 15 La Palma birds (SAMN16094436-SAMN16094450) are recorded as *Fringilla coelebs palmae*. Should
they be another species (*F. canariensis*), flagged as genetically divergent, or treated as an ordinary F. coelebs
population?

**Evidence for treating them as F. coelebs.** NCBI Taxonomy (the SPEC's naming authority) keeps palmae as a subspecies
of F. coelebs (taxid 1930195, synonym *Fringilla palmae*); NCBI does have *F. canariensis* (taxid 3122610, created
2024) but has placed no subspecies under it. The records and the source paper P1 call them F. coelebs palmae.

**Evidence against.** P3 follows Birds of the World (2022) in raising "the Common Chaffinch lineage in the Canary
Islands ... to species status" as *F. canariensis*, and P5 lists palmae as the La Palma subspecies of *F.
canariensis*, part of "a species-level radiation" that colonised the Canaries about 0.83 million years ago. Our
genetics separate the populations completely: filtered heterozygosity at panel sites 0.034-0.040 on La Palma against
0.216-0.219 at Segovia; homozygous-ALT rate about 0.20 against 0.09; every between-population filtered KING is -3.8 to
-4.8 (within-population pairs -0.09 to 0.50). P3 reports mean Fst 0.44 between the same Segovia birds and 12 other La
Palma chaffinches.

**Reading.** This is beyond ordinary population structure, but whether the project follows NCBI or Birds of the World
for Macaronesian chaffinches is a naming policy only a human can set (it will recur for other split taxa, e.g. P3's
*Junco insularis*). **Interim:** not another species (`other_problem = none`, `recorded subspecies: palmae`), with
`flag: genetically divergent (another species or a highly structured population)`, which keeps the 15 birds passing
QC but out of the default cohort. If Tim adopts *F. canariensis*, the 15 fail as `other species: Fringilla
canariensis` (the direct route of SPEC 6.1.2: a record identifying the subspecies, a published classification placing
it in that species, and decisive genetic separation). If he keeps F. coelebs sensu lato, the flag goes and up to 13
La Palma birds (all but CHAFU9, see DEC4) join the cohort. Confidence in the interim: moderate.

**Independent check.** My first reading was to keep the La Palma birds unflagged as a separate population, on the
grounds that the divergence matches a recorded subspecies and the divergent flag is described for divergence seen by
"genetics alone". Fable, given the evidence and rules without my answer, read the separation as far beyond ordinary
population structure and favoured the divergent flag as interim (about 60%), with `other species: Fringilla
canariensis` as the main alternative (about 35%) and an unflagged population as unlikely (under 5%); it agreed that a
human must decide. I adopted Fable's interim: it fits the SPEC's description of the flag ("another species or a highly
structured population"), it is the middle course between the two human outcomes, and it keeps a contested species out
of a default F. coelebs cohort without failing 15 samples. The disagreement is recorded here; DEC2 stays open.

## DNA quality (DEC7)

All 24 WGS birds pass with no notes. Every diagnostic was compared within its population group
(`comparison_groups.tsv`), because the two populations differ in diversity by a factor of six at these SNPs:

- Pipeline F (0.71-0.73 La Palma, -0.21 to -0.28 Segovia) and filtered F (0.74-0.78, -0.39 to -0.41) are population
  effects: F is measured against allele frequencies pooled across both groups. In the La Palma background run below,
  filtered F on La Palma frequencies is -0.10 to 0.07. CHASE9 (SAMN16094459, the only recorded female) has slightly
  higher pipeline F (-0.21), consistent with her hemizygous Z (no Z heterozygotes) entering the pipeline's
  genome-wide F: on the autosomal panel she matches the others (-0.41).
- Allele balance: ab_shift 0.006-0.029 on La Palma (higher in the 14× birds, as expected when artefact heterozygotes
  are a larger share of few true ones) and 0.002-0.005 at Segovia; tails, private and shared heterozygote balance
  ordinary.
- The largest La Palma value, CHAFU12 (SAMN16094447: ab_shift 0.0285, c_hom 0.0030 against a group median 0.0012),
  rests on the high-frequency `hom_bins` with 3-16 other-allele reads each (319 other reads in total, against 239-492
  in other La Palma birds) and has no specific partner (shift gap 0.0002). It matches the other 14× birds; no note.
- Damage screen: Ti/Tv among all heterozygotes (1.80-2.09) and skewed heterozygotes (1.64-2.03) and C>T skew fractions (0.19-0.31) are ordinary
  within groups; C>T private counts are small on La Palma (7-31) and 1,240-1,432 per Segovia bird except the two
  copies of one genome (17 and 6, see DEC3). Transversion-only heterozygosity changes by under 0.008 for every bird.
- Proper pairs 97.5-98.2%, mapping 99.6-99.8%, missingness 0.033-0.048 throughout.

No regional check was needed: nothing approached a concern.

## Kinship panel and calibration (DEC1)

Panel: autosomal, chromosomes 1-39 of bFriCoe1.1 (OY740724.1-OY740763.1 without OY740727.1); Z (OY740727.1) analysed
separately; MT organellar; unplaced scaffolds unassigned (D4, P6). The reference is male (ZZ) and has no W. Recorded
sexes check out on Z: the 23 recorded males have Z depth ratio 1.0 and Z heterozygosity like their autosomes; CHASE9,
recorded female, has Z depth ratio 0.5 and few, skewed Z heterozygotes. No `sex.tsv` was needed.

The cohort is two strongly differentiated populations, so readings are calibrated within each. To put La Palma IBS0 on
its own scale I ran `kinship.py --background` with the 15 La Palma birds as background (85,496 sites; scratch output,
not kept): k0 for unrelated La Palma pairs has median 1.003 (105 pairs; fifth lowest 0.603), so k0 there reads
directly as the share of unrelated opposite homozygotes. KING is unaffected by the background.

- La Palma: unrelated pairs at filtered KING -0.09 to 0.041 (median -0.017). Above that: a tier at 0.076-0.090 (k0
  0.59-0.75), two pairs at 0.151-0.157 (k0 0.36-0.46), and two pairs at 0.228-0.258 with 3 and 8 opposite homozygotes
  (k0 0.006-0.016), the parent-offspring signature.
- Segovia: -0.015 to 0.010 (median -0.006), plus one same-genome pair at 0.4987.
- Between populations: -3.8 to -4.8, uninterpretable as kinship.
- Sensitivity: all key pairs keep their KING within about 0.01 and their ranks at dp6, dp10 and strict settings and on the
  whole panel; transversion-only KING moves by at most 0.05 (CHAFU3-CHAFU6, 0.081 to 0.035, on fewer sites). No whole-row
  shifts; every bird has 23 scorable partners and depths are 13.9-23.3×, so shallow-pair dropout is not a concern.

REV2's rule-based `king:relative-second` proposals (accepted) used PLINK KING ≥ 0.0884; they flagged CHASE10-CHASE12
(PLINK 0.091, filtered 0.0385, k0 0.83), which sits inside the La Palma background here.

## La Palma relationships (DEC4)

All three birds involved below are male (records and Z), which constrains the family.

- **CHAFU6-CHAFU9 (SAMN16094441, SAMN16094444) and CHAFU3-CHAFU9 (SAMN16094438, SAMN16094444): `close relative`,
  separate, high.** KING 0.258 and 0.228 with 8 and 3 opposite homozygotes among about 79,000 joint sites (k0 0.016 and
  0.006); full siblings would keep about a quarter of the unrelated count (over 100). Three males cannot share an
  offspring, so CHAFU9 is the father of both, or the middle of a three-generation line.
- **CHAFU3-CHAFU6: `more distant relative`.** Given the above they are paternal half-brothers or grandfather and
  grandson; KING 0.081, k0 0.603.
- **CHAFU4-CHAFU12 (SAMN16094439, SAMN16094447): `more distant relative`, record, moderate.** KING 0.157 sits between
  the tiers, but 222 opposite homozygotes (k0 0.462) match the second-degree expectation (0.5) and not full siblings
  (0.25). The alternative, full siblings with k0 depressed by island background relatedness, is the main risk; it
  would cost one bird of the pair if La Palma rejoins the cohort.
- **CHAFU8-CHAFU9 (SAMN16094443, SAMN16094444): `uncertain`, leans second-degree, record, low.** KING 0.151 is nearer
  half siblings, k0 0.356 lies between full and half siblings. The family check favours half siblings: CHAFU8's ties to
  CHAFU9's relatives CHAFU3 and CHAFU6 (k0 0.752 and 0.674) fit a half-uncle (expected 0.75) better than a full uncle
  (0.5). The call does not change the cohort: CHAFU9 is already the hub of two `separate` links.
- **Weaker tier recorded** (`more distant relative`, low): CHAFU3-CHAFU8, CHAFU6-CHAFU8, CHAFU4-CHAFU7, CHAFU7-CHAFU12
  (KING 0.076-0.090), a step above the unrelated range (≤ 0.041).

Fable's independent reading matched on every pair (parent-offspring for the two IBS0-zero pairs; second-degree for
CHAFU4-CHAFU12; uncertain leaning second-degree for CHAFU8-CHAFU9; the 0.076-0.090 tier as weaker ties). It suggested
IBD-segment sharing as the test that could settle CHAFU8-CHAFU9; the thinned panel is too sparse for that, and the
call cannot change the cohort.

The family is one sire (CHAFU9) with two sons or a three-generation line, plus a few second-degree ties, among 15 birds
from one site: not an over-sampled extended family that would need thinning beyond dropping CHAFU9, should the La Palma
birds rejoin the cohort.

## CHASE3 and CHASE8: one genome (DEC3)

**Question.** Are SAMN16094453 (CHASE3) and SAMN16094458 (CHASE8) the same bird, and which is kept?

**Genetics.** Filtered KING 0.4987, 1 opposite homozygote in 78,266 joint sites (0 at dp10 and on Z), 16,867 shared
heterozygotes of 16,914 and 16,906 (hetconc 0.998), discordance 0.0036 against about 0.76 for other Segovia pairs. Each
has about 100 private sites against about 4,000 for every other Segovia bird. In this outbred population (heterozygosity
0.22 at panel sites) a parent or sibling would differ at thousands of sites; neither depth (16.5× and 15.7×) nor any
technical artefact can produce this concordance. Same genome, high confidence. REV2's tool proposal king:duplicate on
SAMN16094458 was accepted.

**Records.** Both male, both from the Segovia point (40.81017 N 4.26463 W, 971 m), same collector, same study and
blood. They differ in sampling event: CHASE3 has field ID 16-100 (P3) and year 2016 (P2), MNCN 1112273; CHASE8 has
field ID 18-816, 2018 (BioSample 2018-04-28), MNCN 1112343. Two histories fit: a banded bird recaptured at the same
site two years later and sampled again, or a laboratory duplication of one extract under two labels. No source
documents either. Every field used in provenance, type and QC agrees, so under POLICY 51 the records are
`compatible`, with the label difference stated in both samples' `attention`.

**Call.** `same genome`, `same_animal = yes`, `records = compatible`, keep SAMN16094453 (higher depth 16.48× against
15.67×, lower F_MISS 0.0329 against 0.0349); SAMN16094458 fails as `duplicate of SAMN16094453`. Fable agreed (high on
same genome, moderate-high on `compatible`) and noted the argument for `conflict`: if it was a laboratory duplication,
one record describes a bird that was never sequenced. That would matter only if the two records disagreed on something
used; they do not, so dropping both would lose a good genome for no gain.

## Default cohort (DEC8)

Passing wild birds: 23 (all but SAMN16094458, duplicate, and SAMN16636146, non-WGS). The 15 La Palma birds are
withheld by the divergence flag while DEC2 is open. Candidates: the 8 distinct Segovia genomes, none related beyond
background. **Selected: 8** (SAMN16094451-SAMN16094457, SAMN16094459). No `selection.tsv` changes.

Limitations: one site and two sampling years, so the cohort covers only one central Iberian locality; it is small but
unrelated. If DEC2 is decided for F. coelebs sensu lato, the cohort would add the La Palma birds except CHAFU9, as a
separate population.

## Populations (DEC9)

Two: **La Palma** (15) and **Iberian mainland (Segovia)** (10, including the Torreiglesias assembly specimen by locality
and subspecies record; it is not in the genetic panel). The split is the island-continent contrast P1 sampled for,
with mean Fst 0.44 (P3) and no genetic overlap here. Neither is split further: each comes from one site and shows no
internal structure beyond the La Palma family.

## Figures

Map, relatedness and heterozygosity. The report PCA was run and dropped: fitted on the 8 Segovia genomes it has no
structure (four axes of 14.3-14.6% each), and the 15 La Palma birds, projected because they are flagged divergent,
collapse to the centre because the fitted sites are almost all monomorphic for them. That picture would suggest La
Palma birds resemble average Segovia birds, the opposite of the truth. The GenomeArk PCA (archive) separates the two
populations on PC1 (eigenvalue 8.3 against about 2 for later axes).

## Sign-off

- Date: 2026-12-22. Reviewer: v2-b57. Baseline commit: d429668. Fresh review under SPEC 0.2, POLICY rulings 1-55.
- Sources checked: P1 (published version via HAL; Cell Press supplements blocked by a bot check, Table S3 read from the
  authors' preprint P2), P2, P3 (with Table S1), P4 (with supplementary methods), P5, P6; NCBI Taxonomy (D1), ENA run
  reports and experiment XML (D2), BioProject records (D3), assembly sequence report (D4), Europe PMC searches (D5).
- Remaining gaps: the published P1 supplement (same table as P2's; not needed for any call); no source on whether
  CHASE3 and CHASE8 were a recapture or a laboratory duplicate.
- Independent check: Fable reviewed DEC2, DEC3, DEC4 and DEC5 from the evidence and rules. It agreed on DEC3, DEC4 and
  DEC5; on DEC2 it favoured the divergence flag over my initial unflagged reading, and I adopted it (above).
- Counts: sequenced 25; QC pass 23; passing wild 23; candidates 8; selected 8.
- Open decisions: DEC2 (species status of the La Palma birds; interim flagged divergent, out of the default cohort).
- Validation: `validate.py` 0 errors, 0 warnings. No material warnings.
- Report: generated and inspected: usable count 25 → 24 individual WGS → 23 pass → 23 wild → 8 eligible → 8 selected; collections, open DEC2 shown first, QC failures (duplicate, non-WGS), divergence flags, map, relatedness, heterozygosity, populations and reanalysis notes checked.
