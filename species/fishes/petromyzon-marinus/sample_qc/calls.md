# Sea lamprey (Petromyzon marinus): judgement calls

Fresh review under SPEC 0.2, 2026-12-22, v2-b78. Keys refer to `sources.tsv`; decision IDs to `decisions.tsv`.
Measurements are the primary filtered setting of `kinship/` (84-chromosome nuclear panel) unless stated.

## Overview

14 samples, one run each, from five BioProjects: a Great Lakes spawning-run male (P1), two larvae from a
cytidine-deaminase study (P2), blood and liver of one Great Lakes male (P3, P4), four Oir river adults and one
Maryland larva with no paper found (PRJNA1024071), and four NOAA/USNM voucher genome skims with no paper found
(PRJNA720393). Four skims fail on depth (2.4-2.9x); the blood copy of Male7219 fails as a duplicate. Nine samples
pass and all nine form the default cohort.

## Chromosome panel (DEC1)

Sea lamprey eliminates germline-specific chromosomes from somatic cells. The mapped assembly GCA_048934315.1 was
built from testis (germline) DNA, but its 84 assembled chromosomes (chr1-chr85, no chr81) match the somatic
karyotype 1N = 84 [P4], and the earlier assembly's chr81 was germline-specific chromosome G1 [P3]. All sheet samples
are somatic tissue or whole larvae. Primary panel: the 84 chromosomes, mode `nuclear`, no sex-linked sequence: no
sex-specific somatic chromosome is known [P4], and the sex-determination mechanism is unknown.

Check (`kinship/chromosome_stats.tsv`): no primary chromosome behaves like eliminated sequence (that would give near
zero somatic depth). Relative depth is 0.85-1.06 on most chromosomes and lower (0.42-0.84) on the small chromosomes
chr60-chr85, uniformly across samples, with ordinary heterozygosity (0.15-0.24); missingness there is 0.08-0.21. This
looks like a coverage bias of the small chromosomes, not a sample problem, and affects all samples alike. Recorded
sexes (7 of 14) were not used to test sex linkage beyond this; no chromosome showed a sex-associated pattern worth
pursuing for the decisions here.

## Kinship calibration (DEC2)

`kinship/kinship.html` and `pairs_stats.tsv` show three genetic groups:

| group | samples | distinct-animal filtered KING | IBS0 |
|---|---|---|---|
| Great Lakes type | SAMN06921184, SAMN08109817, SAMN23067069/SAMN44282437 (one animal) | -0.016 to 0.003 | 0.042-0.043 |
| European | SAMN08109816, SAMN37687925, -27, -29, -31 | -0.028 to -0.001 | 0.031-0.034 |
| native Atlantic | SAMN37687933 (+ three skims, sparse) | n/a | n/a |

Between groups KING is -0.24 to -0.30 (Great Lakes vs Atlantic) and -0.75 to -0.92 (either vs Europe). Within each
group every distinct pair sits in a tight background; a first-degree pair (about 0.25, IBS0 near 0) would stand far
above it, and the two shallower larvae (13x and 19x) still share 63,000-75,000 sites with every deep sample. Ranks and
values are stable at dp6_gq20, dp10_gq20, tv and strict and on the whole panel. No whole-row shifts beyond population
membership. Conclusion: no first- or second-degree relatives among the deep samples; one same-genome pair.

The four genome skims SAMN52826238, SAMN55037059, SAMN55037060 and SAMN57239938 share only 54-2,800 filtered sites
per pair (against 63,000-84,000 among the deeper samples); their relationships cannot be assessed, so each gets
`flag: insufficient kinship information` (DEC12; SAMN55037059 has no scorable partner at all). They fail on depth
anyway, so the flag changes nothing in the cohort.

## Same genome: Male7219 blood and liver (DEC3)

SAMN23067069 ("Blood DNA Male7219") and SAMN44282437 (isolate "Male7219", "Liver DNA Male7219"): same animal ID,
adult male, USA: Great Lakes, strain wild, same BioProject of "different tissues". P4: liver and testes reads "from
the same male individual". Genetics: KING 0.4956, 10 opposite homozygotes in 83,818 sites, hetconc 0.993,
discordance 0.011, stable across settings (0.495-0.498). Both tissues are somatic, so programmed DNA loss does not
differ between them. Records match. Keep SAMN44282437 (mean depth 65.93 vs 57.98; also lower F_MISS); SAMN23067069
fails as duplicate. Both pipeline reviewers accepted the same tool proposal. P3's key resources table swaps the
blood and testes BioSample accessions; the BioSample, library name and the 486 M read count identify SAMN23067069 as
blood. High confidence.

## Larva Pm#1 (SAMN08109817): origin in conflict (DEC4, open)

**Question.** P2 lists Pm#1 as a P. marinus larva from the River Rhine. Where did the sequenced animal come from,
and what type is it?

**Match to the paper.** P2 sequenced "two P. marinus (Pm#1 and Pm#144)"; Table S1 gives #144 blood and Pm#1 whole
body. SAMN08109816 is named Pm144 and is blood; SAMN08109817 is whole body. The match is by elimination and tissue,
fairly secure.

**Against the Rhine.** SAMN08109817 scores filtered KING -0.011 to -0.016 with all three Great Lakes samples (the
same as Great Lakes animals with each other), -0.84 to -0.92 with all five European samples including #144 (also
listed from the Rhine), and -0.30 with the Maryland larva (Great Lakes vs Maryland: -0.24 to -0.27). It is
specifically Great Lakes-like. It shares library type, sequencer and similar depth with #144, which sits with Europe,
so a protocol artifact does not explain it; values are stable across depth settings. In the report PCA it sits with
the Great Lakes samples. P2 notes that Pm#1 carries the canonical PmCDA1 gene of the published Great Lakes reference
while #144 does not, which fits but cannot establish a North American origin.

**Reading.** The paper's River column was probably filled in for a larva obtained from a North American (likely
Great Lakes) source, or the run carries another larva than the one the table describes. Neither can be checked
without the authors. Genetics cannot supply a locality (POLICY 9), and the paper's locality is doubtful for this
genome, so no place is given; both accounts are in `location_notes`. A lamprey larva of this size is most likely a
field-caught ammocoete wherever it came from, which favours wild, but nothing describes how this larva was obtained
and a lab-reared larva remains plausible: `wild (possible)`, basis judgement. It stays a default-cohort candidate,
which `unknown` would not; the evidence favours wild enough to keep it. Population: placed in the Great Lakes genetic
group by genotype only.

**Interim and what would settle it:** wild (possible), no location, in the cohort. The authors' sample records for
Pm#1 (supplier or river) would settle it. Independent review agreed with each part (below).

## Larva #144 (SAMN08109816) (DEC9)

Table S1 "#144 | Petromyzon marinus | Larva | Rhine | B", matched by name and tissue. Genotypes sit with the Oir
adults (KING -0.018 to -0.028; Oir-Oir -0.001 to -0.022), consistent with a European river. `wild`, basis paper;
location "Rhine River" without country or coordinates, basis paper. The same table column fails for Pm#1, which
lowers confidence somewhat; the independent reviewer noted a human might prefer `wild (possible)` or a note. I kept
`wild`: the row matches by name, the river is consistent with the genetics, and a river-listed larva in a study whose
animals were "sampled from different locations" is a field sample.

## Maryland larva (SAMN37687933): type (DEC5) and pooling (DEC6)

**Type.** The record gives "USA: Leonardtown, MD", tissue "larvae", provider Thomas M Evans, and no collection date,
stage or method; no paper was found. Genotypes fit the native Atlantic population (distinct from the Great Lakes and
European groups; the three Atlantic skims score closest to it). A larva from a native-range Maryland locality is most
likely a stream-caught ammocoete, but no source describes how it was obtained; a lab-reared larva from captive
spawning remains plausible. `wild (possible)`, basis judgement. Location from the record (normalized to USA:
Maryland, Leonardtown), basis record; Leonardtown could in principle be the provider's location rather than the
collection site, but geo_loc_name is the field for origin and nothing suggests otherwise.

**Pooling.** "larvae" (plural) in the tissue field could hint at several larvae combined. Against: one named
BioSample and one library; no pooling statement; and at 104x median genotype depth its allele balance looks like a
single animal: ab_mid 0.864 (single Great Lakes adults 0.876-0.879, Oir adults 0.82-0.84), ab_low_tail 0.031,
ab_high_tail 0.009, private heterozygotes outside 20-80% 0.044, homozygotes with other-allele reads 0.0007. A mixture
of several animals would push heterozygote allele fractions off 50% and show other-allele reads at homozygotes. Its
high heterozygosity (filtered F -0.145, het_ratio 1.93, 7,409 private sites) fits the only deep sample of the more
diverse native Atlantic population in a cohort dominated by two drifted groups. `pool_seq = no`, data_basis
judgement. Moderate-high confidence.

## Oir river adults (DEC7) and Great Lakes adults (DEC8)

Oir: adults fin-clipped at a named river on 16 and 18 June 2020; no account of captivity and no paper. `wild`,
basis record; location France: Oir river. Great Lakes: strain Wild/wild, ecotype Great Lakes, "Male sea lamprey from
the 2015 Great Lakes spawning run" (D2), Male7219 adult wild-strain male from USA: Great Lakes. `wild`, basis record,
with `introduced population (Great Lakes)` from P3 ("having invaded the system in the 1930s"). Male1.2015's record
names no country (the Great Lakes are binational), so its location is "Great Lakes".

## USNM voucher skims (DEC12, DEC17)

Field-collected museum vouchers (two NOAA trawl stations off the northeastern US in April 2024, two Maryland stream
collections by R. Aguilar in 2012-2013): `wild`, basis record, with record coordinates. All four fail on depth (rule).

## Liver run data type (DEC10)

SRA gives strategy "WCS" for SRR30991392. P4 used these reads as genome-wide somatic reads for depth comparison; the
library is GENOMIC/RANDOM, 162 Gb (about 66x), and genotype-identical to the blood WGS. `WGS`; the disagreement is in
`attention`.

## DNA quality review (DEC11)

All nine passing samples screened (`samples_stats.tsv`, `qc_comparisons.tsv`, `substitutions.tsv`) against the
species and against comparison groups (genetic cluster; project/protocol). No concern or judgement failure.
- Oir adults: allele-balance tails slightly wider than the Great Lakes adults (ab_low_tail 0.046-0.048 vs 0.030-0.033;
  ab_high_tail 0.016-0.017 vs 0.005), identical across the four animals, and their heterozygosity is low (filtered F
  about 0.40). With fewer true heterozygotes, the fixed number of artefactual ones is a larger share; the Maryland
  larva from the same project and protocol has the narrowest tails. A group-level population effect, not an
  individual problem; no note.
- Larvae #144 and Pm#1 (13x, 19x): wider spread (ab_mid 0.63, 0.69; C>T skew fraction 0.39, 0.33) as expected at
  their depth; Ti/Tv among skewed heterozygotes (1.21, 1.28) and the transversion-only heterozygosity change (0.005,
  0.003) are within the cohort range. No damage signal.
- Maryland larva: see pooling above. Great Lakes samples: ordinary.
- Regional check not needed: no genetic concern was raised.

## Default cohort (DEC13)

Candidates: the nine passing wild or wild (possible) samples. No genome sample on the sheet (the reference animal
PM22_M1 is not sequenced here; every sample has filtered hom-ALT rate 0.10-0.23), no haploid-like animal (filtered F
at most 0.42), all have 12 scorable partners, no close relatives. `unrelated.tsv`: 9 of 9 selected. Composition:
three Great Lakes-type (one of them, Pm#1, of disputed origin), five European (two river systems), one native
Atlantic. Users wanting a single population should subset by `populations.tsv`.

## Populations (DEC14)

Three groups from the major genetic structure (tight within-group background, deep between-group differentiation,
PC1 35% Europe vs North America, PC2 21% Atlantic vs Great Lakes): Great Lakes landlocked (introduced in the 20th
century, independent recent history; P3), Europe (Oir and Rhine samples, one coherent group), native North American
Atlantic (Maryland larva plus three skims placed by sparse genotypes). The Atlantic group is kept separate from the
Great Lakes group because of their differentiation (KING -0.24 to -0.30) and the Great Lakes population's
founder history. SAMN55037059 is unassigned (no scorable partner).

## Sources

PRJNA385973 → P1 (data availability). PRJNA420358 → P2 (data statement gives the BioSample range
SAMN08109814-SAMN08109820; DEC16). PRJNA779416 split: blood run → P3 (data availability), liver run → P4
(accession in text; DEC15). PRJNA1024071 and PRJNA720393: none found (searches in `bioprojects.tsv`). No paper was
unobtainable.

## Independent review

A separate reviewer (Fable), given the evidence and rules but not my answers, read five questions. It agreed on every
call: Male7219 same genome, records match, keep SAMN44282437 (high confidence); Pm#1 = Table S1 row by elimination,
`wild (possible)`, location empty, conflict noted, with the hypothesis that "Rhine" was filled in for a larva of North
American origin; #144 `wild`, paper, location Rhine (moderate confidence; a human might prefer `wild (possible)`);
Maryland larva `pool_seq = no` (moderate-high) and `wild (possible)`, location from the record; Oir adults `wild`,
record (high); liver run `WGS`. Its only flags for a human: whether to ask P2's authors about Pm#1, whether #144
should be qualified, and whether geo_loc_name alone would suffice for plain `wild` for the Maryland larva.

## Sign-off

- Date 2026-12-22; reviewer v2-b78; fresh review under SPEC 0.2 from baseline commit `d429668` (POLICY rulings to 55).
- Sources checked: P1-P4 read in full with available supplements (P1 xlsx tables 3-14, P3 xlsx 2-6 and P4 Dataset S1
  not downloaded; none needed for these samples); P5-P9 read and rejected; ENA run reports, BioProject XML, assembly
  sequence report (D1-D4); Europe PMC, Crossref and GBIF searches as listed in `bioprojects.tsv`. No paper was
  found for PRJNA1024071 (Oir river adults, Maryland larva) or PRJNA720393 (USNM skims); no candidate paper was
  unobtainable. Remaining gaps: the source of larva Pm#1 (DEC4); collection details of the Maryland larva; no
  published description of the mapped assembly.
- Independent check: Fable reviewer, given evidence and rules first, agreed with all consequential calls (duplicate,
  Pm#1, #144, Maryland larva type and pooling, Oir adults, liver data type); see "Independent review". Its points for
  a human: ask P2's authors about Pm#1; whether #144 should be `wild (possible)`.
- Counts: sequenced 14; QC pass 9 (4 fail on depth, 1 duplicate copy); passing wild or possibly wild 9; candidates 9;
  selected 9 (3 Great Lakes-type, 5 European, 1 native Atlantic).
- Open decisions: DEC4.
- Validation: `python3 src/validate.py petromyzon-marinus` 0 errors, 0 warnings. Generated `report.html` and
  `papers.md` inspected (counts, collections, decisions, QC, figures, populations and per-sample evidence).
