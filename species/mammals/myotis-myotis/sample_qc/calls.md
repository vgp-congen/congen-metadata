# Calls: Myotis myotis (greater mouse-eared bat)

Fresh review under SPEC 0.2 by v2-b89, baseline d429668. Eleven sheet samples in four BioProjects, all
with a source paper: Zoonomia (P1, one French bat, US100), Bat1K Jebb et al. (P2, the reference bat
MMY2607, Hi-C run only), Foley et al. (P3, two Brittany bats) and Twort et al. (P4, seven bats from one
Czech hibernation site). Reading notes are in `papers_notes.md`. An independent reviewer (Fable) read
the evidence and rules for the consequential calls before seeing mine; its readings are given in each
section and summarized at the end.

## Source links (sample_match): PRJNA399444 and PRJNA1031993

**PRJNA399444 (SAMN07678038, US100).** P1's data statement sends readers to Supplementary Table 1 for
accessions, and that table gives BioSample SAMN07678038 (University College Dublin, Emma Teeling) and
assembly GCA_004026985.1, but no BioProject or run. The run matches P1's DISCOVAR method: one PCR-free
2x250 bp library, "for Discovar de novo assembly" in the ENA title, and 93.7 Gb, exactly the 47.8x of
1.96 Gb that P1 lists. The only difference is P1's "sequencing location" (Uppsala) against the run's
submitting centre (Broad). A sample match, high confidence (DEC11).

**PRJNA1031993 (SAMN37977959 MMY243, SAMN37977960 MMY4).** The project carries P3's title, but P3's
statement names PRJNA1035163, a same-titled project holding only two runs of other species, with no
recorded link between the two. The runs match P3's recombination-map bats by ID (MMY243, MMY4; "for
recombination map" in both experiment titles), year (2013), collectors (Teeling and Puechmaille, P3
co-authors), platform (HiSeq X), PCR libraries and yield (39.4 Gb, about 19x, against "∼20×"). P3 is
the source by sample match, high confidence. P3 and the BioSamples disagree on sex and roost (below).

## Data type: SAMN14734277 is Hi-C (DEC3)

The sheet uses only SRR11732436 of the reference BioSample. Its library name (mMyoMyo1_HIC_Phase), ENA
title ("Hi-C of Myotis myotis") and design description ("HiC from PhaseGenomics") all say Hi-C; P2
outsourced M. myotis Hi-C to Phase Genomics, and P2 Supplementary Table 28 (376.4 M reads, 30.1 Gbp)
matches the run exactly. SRA's strategy "WGS" is wrong. Proper pairs 79.6% against 96% in ordinary
libraries fit chimeric Hi-C pairs. `non-WGS: Hi-C/Chicago`: the sample fails QC and leaves the kinship
cohort. Fable: same call, high confidence.

## Identity of US100 (SAMN07678038) and the reference bat (SAMN14734277) (DEC2)

Question: is the Zoonomia DISCOVAR bat US100 the same animal as MMY2607, the bat the mapped assembly
was built from?

Evidence for:
- PLINK KING 0.452, against -0.022 to -0.094 for every other pair involving either sample.
- A scratch kinship run, the same pipeline with SAMN14734277 treated as WGS (command below). It found
  57,235 jointly called filtered sites and 0 opposite homozygotes. The heterozygote counts were 9,521
  and 9,579, with 9,365 shared (hetconc 0.984). KING was 0.490 and discordance 0.038; unrelated pairs
  give about 0.84. The result was unchanged at DP6 (KING 0.489) and DP10 (0.493), and on transversions
  (0.483, 0 opposite).
- Homozygous-ALT calls against the assembly (POLICY 46). US100 has 33 of 84,599 filtered calls
  (0.0004) and the Hi-C library 26 of 57,974 (0.0004); every other bat has about 0.085. This is an
  independent fingerprint: the assembly came from PacBio and 10x data of MMY2607, not from either of
  these libraries. A parent or offspring shares only one haplotype with the primary assembly. It would
  keep a substantial hom-ALT rate, a KING near 0.25 and about half its heterozygotes unshared.
- X-chromosome depth of US100 is 1.03 of autosomal and its X heterozygosity is 0.146. Both fit the
  female reference. Both bats came from the Teeling lab (University College Dublin), both are adults,
  and US100's record has no sex, date or place to conflict.

Evidence against:
- The labels differ (US100 against mMyoMyo1 / MMY2607), and no record documents the link.
- P3 used this run (SRS3678524) as "an additional M. myotis individual" to test reference bias. That
  is the authors' assumption, not a specimen record. Their finding of "negligible differences" fits
  identity.

Call: same genome, high confidence. `same_animal = yes`. `records = compatible` (POLICY 51): every field
used agrees, and the link is undocumented. `outcome = not needed`, because SAMN14734277 already fails
as non-WGS, so neither copy is dropped and SAMN07678038 keeps its QC pass. SAMN07678038 takes the note
`genome sample`, which keeps it out of the default cohort (POLICY 38). It inherits the reference bat's
type and provenance. Its location `France: Limerzel` (47.6333, -2.3500) has `location_basis =
judgement` because it rests on this identity. Pair basis `judgement`: the cohort tables cannot measure
the pair.

Fable, independently: same animal, high confidence. Fable gave the same three outcomes and the genome
sample note. It excluded a parent or offspring for the same reason, and only an undocumented
monozygotic twin would mimic the pattern. It notes the missing piece is a documented MMY2607 = US100
link.

Reproduce the scratch run: copy `samples.tsv` to a scratch folder with `data_type` of SAMN14734277
set to `WGS`, copy `kinship/panel.json` to `<scratch>/kinship/`, then run `python3 src/kinship.py
myotis-myotis --out <scratch>/kinship --no-html`. Read the SAMN07678038/SAMN14734277 row of
`<scratch>/kinship/pairs_stats.tsv` and both rows of `samples_stats.tsv`. The QC VCF and panel are
unchanged; nothing is written to the review folder.

## Sample type and provenance (DEC7, DEC8, DEC9)

All eleven samples are `wild` with `type_basis = paper`.
- **Reference bat (SAMN14734277, and SAMN07678038 by identity).** P2 says it was a female from
  Limerzel, euthanized at a bat rescue centre in 2015 for wing injuries. The BioProject says "wild
  caught in Limerzel, France", and P1 independently lists the US100 genome as from a wild population. A
  rescue-centre stay does not make a bat captive-born. Provenance is Limerzel with the record's
  coordinates, matching P2 Supplementary Table 19.
- **Brittany bats (P3).** Caught in harp traps leaving maternity roosts in 2013, biopsied and
  released.
- **Czech bats (P4).** P4 Table S1 lists each bat by code and run, with collection location "Simon a
  Juda Mine, Moravia, Czech Republic". The records give a wing punch taken at the mine on 2018-03-20.
  P4's "existing collections" are tissue archives, not captive stock. There are no coordinates, and
  none were geocoded.

## Brittany bats: sex, roost and the M. blythii titles (DEC6)

P3 names "two males MMY78 (LRB) and MMY243 (BEG) and one female (MMY4)". The BioSamples give MMY243
(SAMN37977959) as female from Ferel and MMY4 (SAMN37977960) as male from Beganne. Both accounts contain
a male from Beganne and a female, but they attach those to opposite IDs.

The X chromosome of SAMN37977959 has 0.93 of autosomal depth, i.e. two X copies. That agrees with its
BioSample and not with P3. Its X heterozygosity, 0.295, is inflated by the distortion described below.
SAMN37977960 is too shallow to read: chromosomes 20 and 21 also sit at 0.60 of its median depth.

Either P3's text exchanged the IDs or the records exchanged sex and roost, and a sex signal alone may
not settle a label (POLICY 44). I therefore kept labels and recorded sexes. Both bats get only the
region common to both accounts, `France: Brittany`, with the two roost accounts in `location_notes` and
the conflict in `attention`. Neither bat passes QC, so no eligibility depends on this.

The BioSample titles "631D_Myotis_blythii_S63/S64" are a spreadsheet fill. All 59 BioSamples of the
project run from "631D_Myotis_blythii_S14" to "_S74", whatever their species, and 631D is a Swiss M.
blythii specimen. P3 chose these bats from outside M. blythii's range. The titles are not species
records. Fable agreed on all three points: the X reading, the Brittany-only locality, and the titles
as autofill.

## MMY243 (SAMN37977959): DNA quality (DEC4)

The rule criteria pass: depth 16.4x, F_MISS 0.078 and one counted reviewer flag ("outlier in
missingness given depth, heterozygosity, inbreeding", REV1). The DNA quality screen sets it far apart.

**Comparison.** The comparison group is the six Czech bats at 12-17x (`depth_12_to_17x`), which have
the same depth, a different protocol and a different population.

| Measure | MMY243 | Six depth-matched peers |
|---|---|---|
| Allele-balance shift | 0.146 | 0.018-0.030 |
| Share of heterozygotes below 20% ALT | 0.169 | 0.032-0.046 |
| Share at 35-64% | 0.51 | 0.67-0.71 |
| Private sites | 6,156 | 1,775-1,940 |
| Private heterozygotes outside 20-80% | 45% | 5-9% |
| Shared heterozygotes outside 20-80% | 8% | 5% |
| Filtered heterozygote rate | 0.203 | 0.160-0.165 |
| Heterozygote ratio on jointly called sites | 1.18 | 0.985-1.002 |
| Filtered F | 0.135 | 0.28-0.30 |
| Filtered F without the SAMN37977960-private sites | -0.17 | 0.02-0.04 |
| Filtered call rate | 0.72 | 0.79-0.90 |

The heterozygote histogram has a second mode at 10-20% ALT: 2,088 of 7,032 heterozygotes lie at
10-30% ALT, against 734 of 7,877 in SAMN38777301.

**Region.** Every autosome is affected (heterozygote rate 0.21-0.29 against 0.16-0.28, skewed share
0.45-0.61 against 0.38-0.46), so no single region explains it. The excess persists at DP10 (0.197
against 0.160), at the strict setting and on transversions only (0.198 against 0.146).

**Alternatives.**
- Population: the other Brittany bat, US100, is ordinary (heterozygote rate 0.159, 2,002 private
  sites).
- Hybrid M. blythii ancestry: this predicts real, balanced heterozygotes. The excess here is
  low-fraction and private. P3 also sampled outside M. blythii's range.
- Damage: all six substitution classes are raised, and C>T least. Skewed heterozygotes are depleted of
  transitions (Ti/Tv 1.37 against about 1.9), and private ones have Ti/Tv near 1.
- Library and batch: PCR libraries on HiSeq X. MMY243 is the only usable library of its batch, so a
  batch effect cannot be separated from a sample effect. That does not make the present calls usable.
- Mixture. Other-allele reads at homozygotes rise with cohort allele frequency, from 0.0005 to
  0.007-0.009 across many bins (`hom_bins.tsv`); peers are flat at about 0.001. That pattern was
  predicted for a minority contributor from the same population. But the shared heterozygotes are
  only mildly skewed, and a 10-25% contributor would leave thousands of low-fraction shared
  heterozygotes. Alleles private to the divergent SAMN37977960 appear at 1.2% of MMY243's 13,546
  covered sites (controls 0.2%), which excludes DNA like SAMN37977960's at the needed fraction
  (`investigations/divergent_allele_sharing.py`). A mixture is therefore not established.

**Call: fail by judgement**, `widespread allele-balance distortion with excess low-fraction private
heterozygotes`, cause unknown.
- The distortion is genome-wide, large, and survives every filter setting. About one in five filtered
  heterozygotes is surplus to depth-matched peers.
- Heterozygosity, site-frequency and relatedness analyses would all inherit it. Ordinary use is
  therefore unreliable now, whatever the mechanism.
- Pass with concern fits less well. A read-level check (base quality, strand, read position of the
  ALT-supporting reads) could explain the cause, but could not make these genotypes ordinary.

**Fable, independently:** fail by judgement at moderate confidence (about 70%), with pass with concern
as the defensible alternative. Fable proposed nearly the same wording and judged "mixed DNA" not
justified.

**Disagreement:** my first reading leaned to "consistent with mixed DNA" on the strength of the
homozygote slope. Fable weighed the missing shared-heterozygote excess more heavily. I adopted the
cause-neutral wording; the slope is recorded above as unexplained.

## MMY4 (SAMN37977960): divergence and kinship (DEC5)

It fails the fixed criteria: depth 3.7x, F_MISS 0.52, and mapping 75% from accepted tool proposals.
The genotypes are not those of an ordinary M. myotis:
- It is homozygous ALT at 8,126 of 9,256 filtered calls (0.88, against 0.085 in every other bat).
- IBS0 with every partner is 0.87.
- 34,332 of the 95,880 panel SNPs (36%) are polymorphic only because of it.
- Heterozygote calls pile up at 85-95% ALT, and only 0.88 Gb of the assembly is covered from 46 Gb of
  reads.

No source identifies it as another species. Its organism is M. myotis, and the M. blythii title is
the project-wide fill. P3 used it as a female M. myotis, so `other species` cannot be named (POLICY
27) and `recorded as` does not apply. I added `flag: genetically divergent (another species or a
highly structured population)`.

Its relationships cannot be read: KING is -36 to -62 against every partner, from divergence and
shallow calls. It therefore also gets `flag: insufficient kinship information`. The run may contain
another species' DNA or come from a submission mix-up; comparing it with the other species of
PRJNA1031993, or reading its mitochondrial reads, could tell. Neither flag changes the outcome.

Fable: same flag, high confidence that it is not an ordinary M. myotis genome, and no name
supportable.

## Myomyo_12 (SAMN38777296): sex record (DEC10)

Myomyo_12 is recorded female in both its BioSample and P4 Table S1. Its X depth (0.50 of autosomal),
X heterozygosity (0.073) and X hom-ALT rate (0.098) match the recorded male Myomyo09 (0.50, 0.077,
0.084). The five other recorded females have X depth 0.92-1.07 and X heterozygosity 0.13-0.16.

A single X is strongly indicated, but a sex-associated signal alone never changes a label or declares
a swap (POLICY 44). It is recorded in `attention` only. Its autosomal statistics are ordinary, and it
stays in the default cohort. Fable agreed on the weight.

## Chromosome panel and sex check

The mapped assembly is GCA_014108235.2. The NCBI sequence report assigns chromosomes 1-21 to
CM138244.1-CM138264.1, X to CM138265.1 and the unlocalized scaffold JABWUV020000035.1, and the
mitochondrion to CM024383.2.
- The primary panel is the 21 autosomes. X is sex-linked, and the mitochondrion is organellar.
- Unlocalized autosomal and unplaced scaffolds stay unassigned.
- The reference is female, so there is no Y target.

The X label behaves as an X. The recorded male Myomyo09 has half depth and low heterozygosity there,
and recorded females have full depth, apart from Myomyo_12 above. All panel IDs have SNPs, and
`filters.md` raises no warnings.

## Kinship calibration (DEC1)

Measured cohort: ten bats (the Hi-C library is excluded); 45 pairs.

- **Within the Czech site** (seven bats, 21 pairs): filtered KING -0.043 to -0.024, IBS0 0.029-0.032,
  hetconc about 0.32. No pair stands apart, and the ranks hold at DP6 and DP10. PLINK KING is -0.020
  to 0.016.
- **France-Czech** (US100): -0.059 to -0.072.
- **MMY243 pairs:** -0.059 to -0.089, lowered by its heterozygote excess.
- **MMY4 pairs:** uninterpretable.

There are no whole-row shifts other than MMY243 (allele balance) and MMY4 (divergence). The draft leads
are the top-ranked partners only, and all resolve as unrelated or distant. The one same-genome pair
lies outside the cohort (DEC2). No relatives are left out of the default cohort.

**Private-site sensitivity (POLICY 45).** SAMN37977960 dominates private sites. Rerunning with
`--drop-private-of SAMN37977960 --out <scratch>` removed 35,844 of 100,264 QC SNPs.
- KING, allele-balance measures and private counts of the other bats were unchanged.
- Filtered F of ordinary bats fell from 0.26-0.31 to 0.00-0.07, and MMY243 fell to -0.17.
- Cohort IBS0 rose from 0.031 to about 0.050.

The pipeline F of about 0.3 shared by ordinary bats is therefore an artefact of the divergent sample's
alleles in the panel, not inbreeding. The heterozygosity figure's caption says so.

## Default cohort

The default cohort holds seven of seven candidates, all of them the Czech bats.
- US100 passes QC and is wild, but it is the genome individual (DEC2, POLICY 38).
- MMY243 fails by judgement (DEC4).
- MMY4 and the Hi-C library fail independently.

No relatives were found, so no `selection.tsv` is needed. The set covers only one site in Moravia. No
French bat is eligible; the only passing one is the genome individual.

## Populations (DEC12)

The report PCA fits eight passing bats on 46,146 sites. PC1 (14.7%) separates the single French bat
from the Czech bats. PC2-PC4 (14.3-14.5% each) each isolate one Czech bat, so the Czech sample has no
internal structure.

The seven Czech bats form one population, "Moravia (Czech Republic)". The basis is one sampling site,
no structure, and uniform KING. The French bats are unassigned: one passing animal cannot show
whether Brittany and Moravia differ enough to separate, and no source here gives a published grouping.

## Figures

- **Heterozygosity (with pipeline F):** shows MMY243's deficit-free F and the panel artefact.
- **QC:** shows MMY4's rule failure and MMY243's missingness for depth.
- **PCA:** shows the single-site structure.
- **No map:** only the reference bat has coordinates, and the Czech site has none.
- **No relatedness plot:** no relatives are left out, and MMY4's KING values (-36 to -62) would
  swamp its scale.

## Independent review

Fable read the rules and evidence for the identity of US100, the Hi-C data type, MMY243's DNA quality,
MMY4's divergence and the sex records. It reached the same calls on all five. The one difference is
MMY243's mechanism (above), where its cause-neutral wording was adopted. Its residual uncertainty is
MMY243 fail against pass with concern, at about 70% for fail.

## Sign-off

- Date and reviewer: 2026-12-22, v2-b89. Baseline d429668 (SPEC 0.2, POLICY rulings to 55).
- Sources checked:
  - P1 Zoonomia 2020: main text, Supplementary Tables 1 and 3, MOESM3.
  - P2 Jebb et al. 2020: SI 1.1, 1.2.6, 2.1.4, Tables 19 and 28, Reporting Summary.
  - P3 Foley et al. 2024: methods, key resources, data statement, Tables S1-S2.
  - P4 Twort et al. 2024: methods, data statement, Tables S1 and S6.
  - ENA run reports, experiment and project XML (D1-D3); NCBI assembly sequence report; all
    BioSamples and `reviews.json`.
- Remaining gaps:
  - No document links US100 to MMY2607; the link rests on genotypes.
  - The roost and sex of the two Brittany bats remain unresolved between P3 and the records.
  - MMY4's DNA is unidentified.
  - Myomyo_12's recorded sex disagrees with its X signal.
  - No preprint of P3 was found.
  - P2 Supplementary Table 1 is an image and was not read.
  - Not obtained: the Jebb et al. 2017 mitogenome paper (metadata only; not needed).
- Independent check: Fable reviewed DEC2-DEC6 and DEC10 (see above). No outstanding review need,
  beyond a human's view of MMY243 fail against concern if wanted.
- Counts: 11 sequenced; 8 pass QC; 8 passing wild; 7 candidates; 7 selected.
- Open decisions: none.
- Validation: `validate.py` gives 0 errors and 0 warnings. I inspected the generated report
  (`report.html` text, figure captions, counts, decisions, notes; `papers.md`). Usable count traced: 11
  sequenced, 10 individual WGS (Hi-C library out), 8 pass QC, 8 wild, 7 eligible (genome individual
  withheld), 7 selected.
