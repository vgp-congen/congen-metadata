# Calls: Cyanistes caeruleus (blue tit)

Fresh review under SPEC 0.2 by v2-b26, 2026-12-21, from baseline d429668. Sources, passages and sample links are in
`papers_notes.md`; decisions in `decisions.tsv` (DEC1-DEC8).

## The dataset in one paragraph

76 sheet samples, one run each, all from the Westerholz nestbox forest in Bavaria, southern Germany. 75 (PRJNA759394,
SAMN21168617-SAMN21168691) are adults of the breeding population sampled 2015-2017 and sequenced as individual 10x
Chromium linked-read libraries (P1). One (PRJNA284903, SAMN03734925, BT333_1) is an adult male caught in a nestbox in
spring 2012, the reference bird of the earlier blue tit assembly, sequenced as a conventional 1000-bp-insert TruSeq
library (P2). The mapped assembly is a different bird (DToL bCyaCae1, England), so no sheet sample is the genome sample.
All 76 pass the rule criteria; none fails by judgement. 18 first-degree pairs (31 birds) cost 15 birds; 61 are
selected.

## Sample type (DEC1)

All 76 `wild`, `type_basis = paper`. P1 sampled "75 adult birds (40 males, 35 females) from the breeding population of
Westerholz", a nestbox population monitored since 2007 in which birds are caught at nestboxes, roosting in boxes or
at feeders (P1 2.1; P4 2.1-2.2 describe the same monitoring). P2 caught its ten birds "inside a nestbox at the
beginning of the breeding season" of 2012 "from a wild population in a natural forest reserve". Every PRJNA759394
BioSample has a ring number (`isolate`), `age` adult and `tissue` blood, matching P1. There is no competing origin:
nothing suggests captive breeding, release or translocation in this population. No `(possible)` was needed.

## Data type (DEC2)

`WGS: 10x` for the 75 PRJNA759394 birds: P1 2.2 "Sequencing libraries for each bird were individually prepared using
the linked-read Chromium technology of 10× Genomics", and the abstract describes sequencing and assembling 150
haplotypes by "a linked- read technology"; every one of the 75 ENA experiments (D3, fetched 2026-12-21) has the
design description "linked-read (10x Genomics)". SRA strategy WGS/RANDOM is consistent. Each sample carries the `10x`
note. `pool_seq = no` throughout: P1 prepared and sequenced each bird individually.

SAMN03734925: plain `WGS`. The sheet uses only SRR2040605 (LIB1000, insert 904, ENA design "Illumina Truseq2 whole
genome shotgun library preparation / Pippin Prep size selection"), the 1000-bp-insert paired-end library P2 describes.
It is not mate pair (P2 calls both libraries paired-end) and not linked reads. The 500-bp library of the same BioSample
(SRR2040607) is not on the sheet.

## QC rules and reviewer comments

All 76 pass the three criteria: depth 13.8-50.2× (minimum SAMN21168690), F_MISS 0.12-0.28. No reviewer call counts:

- REV2 flagged all 75 linked-read birds "10x linked read resequencing project, needs consideration": a data-type remark
  naming no QC problem.
- REV1 on SAMN21168625: "even at high sequencing depth, the missingness is comparable to other samples": benign
  ("comparable to the others") and, on a `WGS: 10x` sample, a missingness reason is not counted anyway. The
  observation itself is right and is part of DEC5: 10x missingness stays near 0.25 even at 50×.
- REV1 on SAMN03734925: "Even at low sequencing depth, the completeness is too good. That's not a bad thing, but this
  sample requires further inspection." SPEC 6.4 names this wording as naming no specific QC problem. The requested
  inspection is DEC4.

No parser correction was needed.

## DNA quality

Comparison groups (`kinship/comparison_groups.tsv`): the 75 linked-read birds; NGI library batch from the library-name
prefix (P11159, 8 birds; P11557, 57; P14757, 10); P1 sampling category from the BioSample description (random 35,
highHL 21, lowHL 19). SAMN03734925 is a protocol of one and is compared with the 10x group, with that limit in mind.

### SAMN03734925 (BT333_1), the only conventional library (DEC4): pass with a note

Observation: against the 75 linked-read birds it has pipeline F 0.25 (10x -0.06 to 0.09), filtered F 0.1465 (10x
median -0.057), F_MISS 0.12 (10x 0.24-0.28), raw call rate 0.967 (10x 0.79-0.83), het_ratio 0.83 against 10x peers,
median filtered KING -0.032 against the 10x birds (10x birds among themselves 0.053), and almost no allele-balance skew
(ab_shift 0.0003, het_ab_skew 0.074; 10x 0.013-0.076 and 0.09-0.27).

Competing readings: (a) the bird is genuinely more homozygous (inbreeding) or loses heterozygotes; (b) the difference
is carried by the linked-read libraries (extra allele-imbalanced heterozygote calls, genotype-dependent missingness),
so that per-call heterozygosity and the KING background of the 10x birds are inflated relative to a conventional
library.

Predictions and checks:

- Inbreeding concentrates the deficit in long homozygous stretches. Observed: the heterozygote rate is a uniform
  0.72-0.81 of the 10x median on every chromosome with at least 1,000 calls (`kinship/chromosome_stats.tsv`), quite
  unlike SAMN21168690 below. Against (a).
- Heterozygote loss would lower the absolute heterozygote count and raise hom-ALT calls. Observed: raw heterozygotes
  13,257 against 13,200-15,016 in the 10x birds (within range, 9 % below their median); filtered heterozygotes 12,105
  against a 10x median of 11,532; hom-ALT rate lower (0.077 against 0.095). The per-call deficit arises because the
  10x birds have ~20 % uncalled genotypes that are not a random sample of genotypes (the independent reviewer's
  reading; an inference, not a direct test). Against (a).
- If the 10x libraries add allele-imbalanced heterozygotes, the excess should sit in imbalanced classes. Custom check
  `investigations/protocol_het_balance.py` (88,130 sites passing approximate standard site filters; genotypes at DP
  15-40 with AD): at matched median genotype depth (19-21), balanced heterozygotes (ALT 35-65 %) per call are 0.1305 in
  SAMN03734925 and 0.131-0.148 in the six depth-matched 10x birds, moderate (20-35/65-80 %) 0.024 against 0.033-0.039,
  extreme (<20/>80 %) 0.0012 against 0.0065-0.010. Supports (b). Limitation: per-call rates in a DP window depend on how
  the caller assigns depth to reference calls, so only depth-matched comparisons are informative (the shallow 10x birds
  give much lower rates in this window).
- Damage is not in question (modern blood; skewed-heterozygote Ti/Tv 2.11, ordinary C>T counts).

Conclusion: (b). The sample's genotypes are ordinary for a conventional library; its F, missingness and KING are not
comparable with the linked-read birds. Pass, with the `DNA quality note:` so users see why it stands out and treat
protocol as a batch variable if they include it. Concern was considered and rejected: no unresolved risk to this
sample's genotypes remains. The independent reviewer reached the same reading (moderate confidence) and noted that
mildly higher true homozygosity cannot be excluded; it would not change the outcome.

### The 75 linked-read birds (DEC5): pass, no per-sample note

Every linked-read bird has missingness near 0.25 whatever its depth, raised allele-balance tails, negative F (median
-0.057) and positive background KING (median 0.053). Within the group these track depth smoothly (ab_shift 0.076 at
14× down to 0.013 at 50×; het_ab_skew 0.27 to 0.09), filtered heterozygote rates are flat (0.19-0.21), hom-ALT
0.089-0.099, and no NGI batch or sampling category stands out (`kinship/qc_comparisons.tsv`). This is a property of the
protocol, not of individuals, so no bird gets a concern or failure. I first considered a `DNA quality note:` on each of
the 75; the independent reviewer argued that 75 identical notes would add nothing a user could filter on beyond the
existing `10x` note. I agree: the effect is stated once here, in DEC5, and in the report captions. Users should not
compare F, heterozygosity or KING of these birds directly with conventional-library data without accounting for it.

### SAMN21168690 (DEC6): pass with a note

The shallowest bird (13.8×, median genotype depth 10, 25 % duplicates; highHL category) has the highest 10x F
(filtered 0.0628 against -0.057; dp10_gq20 0.128 against 0.050 and -0.006 for the two depth-matched birds) and a
shifted kinship row (median KING -0.015). Heterozygote dropout at low depth would lower heterozygosity evenly; instead
the deficit is concentrated: 0.28 of depth-matched peers on OZ310528.1 (chromosome 11), 0.52 on OZ310527.1
(chromosome 10), 0.83-0.90 on OZ310519.1-OZ310520.1, about 1 on most others. Regional check
(`python3 src/kinship.py cyanistes-caeruleus --check-region OZ310528.1 --focus SAMN21168690`, baselines refitted,
88,130 → 86,210 passing sites): filtered F 0.0628 → 0.0475, median KING -0.0146 → -0.0024; group medians unchanged.
Allele-balance diagnostics are ordinary for its depth. Reading: long homozygous stretches (consistent with related
parents), a genuine biological pattern, not a genotype defect. Pass, with a `DNA quality note:` describing the
pattern. It keeps 75 scorable partners on 22-32 thousand joint sites, so no insufficient-kinship flag; the
independent reviewer agreed.

## Kinship

### Panel and sex chromosomes

`kinship/panel.json`: GCA_971803275.1 (male reference), primary = chromosomes 1-39 (OZ310518.1-OZ310556.1), Z =
OZ310557.1, MT = OZ310558.1, unplaced scaffolds unassigned (D5). Every panel sequence has SNPs. The Z label behaves as
expected for ZW birds (POLICY 44): the 35 recorded females have Z heterozygosity 0.040-0.053 and relative depth
0.50-0.62, the 41 males 0.13-0.20 and 1.0-1.1; no recorded sex conflicts with the genotypes. The whole panel gives
the same 18 top pairs (whole 18th 0.262, 19th 0.193), KING about 0.014 lower overall.

### Calibration (DEC3)

Unrelated linked-read pairs sit at filtered KING about 0.053 (IQR 0.047-0.059) and k0 about 0.80, not at 0 and 1: the
shift is shared by the protocol (SAMN03734925 sits at -0.032 against the same birds) and possibly by the background
kinship of a local population. I therefore read each pair as excess KING over the mean of the two birds' own median
KING, with k0 relative to their median k0; unrelated pairs fall at excess ±0.02 and k0 ratio 0.92-1.06.

- **First-degree (18 pairs, `close relative`, `separate`, high).** Filtered KING 0.271-0.322 (excess 0.21-0.27), with
  nothing between 0.197 and 0.271, at dp6_gq20, dp10_gq20 and on transversions alike. 13 show the parent-offspring
  pattern (IBS0 ≤ 0.0005, k0 ≤ 0.015, 6-20 opposite homozygotes in 30-45 thousand joint sites); 5 the full-sibling
  pattern (k0 0.12-0.23, 123-320 opposites): SAMN21168621/SAMN21168626, SAMN21168629/SAMN21168669,
  SAMN21168647/SAMN21168685, SAMN21168617/SAMN21168623, SAMN21168673/SAMN21168686. None is a duplicate: KING at most
  0.32 against 0.5 for one genome, heterozygote concordance 0.55-0.69, and every bird has its own ring number. No
  shared record identifiers.
- **More distant relatives (73 pairs, `record`).** Excess ≥ 0.04 with k0 ≤ 0.86 of baseline; 24 with excess ≥ 0.095
  and k0 0.29-0.47 read as likely second-degree (KING 0.15-0.20), the rest as third-degree or weaker. They cost no
  samples (POLICY 41). Includes SAMN03734925/SAMN21168654 (KING 0.057 but +0.09 over SAMN03734925's own baseline, k0
  0.72 of baseline: a likely ancestor-descendant tie between the 2012 bird and a 2015-2017 bird) and
  SAMN21168679/SAMN21168690 (k0 0.58 against SAMN21168690's median 0.94: likely second-degree).
- **19 other review leads** (each bird's highest KING or lowest IBS0) are background: `unrelated or distant`.

Second- and third-degree ties are frequent (59 birds have at least one with excess ≥ 0.05). This is a densely sampled
local population: P4 describes 60-170 breeding pairs a year in a 40-ha forest with ringed nestlings recruiting
locally. P1 does not mention relatives among its 75 birds.

### Family consistency

- SAMN21168621/SAMN21168625/SAMN21168626/SAMN21168678: SAMN21168625 is parent-offspring with SAMN21168621 and
  SAMN21168678, which are unrelated to each other (0.050), so SAMN21168625 is their offspring; SAMN21168626 is the full
  sibling of SAMN21168621 and second-degree to SAMN21168625 (0.163, avuncular) and unrelated to SAMN21168678 (0.045).
  Consistent.
- SAMN21168658/SAMN21168672/SAMN21168683/SAMN21168689: parent-offspring chain 658-683-689-672 with second-degree
  658/689 (0.187) and 672/683 (0.150) and third-degree 658/672 (0.116). SAMN21168689's ordinary F argues against it
  being the offspring of the related pair 672 × 683; a reading with SAMN21168689 as parent of 683 and 672 (half-sibs)
  and 683 as parent of 658 fits all values. Consistent.
- SAMN21168640/SAMN21168661/SAMN21168675: SAMN21168675 is parent-offspring with both, which are second-degree to each
  other (0.138): half-sibs through SAMN21168675, or grandparent-grandchild. Consistent. The independent reviewer noted
  that SAMN21168635 (parent-offspring with SAMN21168648) is second-degree to SAMN21168675 (0.197) and SAMN21168640
  (0.172) but only background-to-weak with SAMN21168661 (0.065), which no simple pedigree fits; it affects only
  `record` pairs and needs no action.
- SAMN21168673 (with full sibling SAMN21168686) is second-degree to two groups that are unrelated to each other:
  SAMN21168622/SAMN21168684 (second-degree to each other, 0.187) and SAMN21168663/SAMN21168679 (0.165). Two half-sib
  lines through the two parents of the sibling pair; no single parent with many sampled offspring.

## Default cohort (DEC7)

Candidates: all 76 (wild, passing, none divergent, none haploid-like, none the genome sample or its parent).
`derive.py` keeps the largest independent set of the 18 `separate` links within each of the 13 families: 16 of the 31
family birds kept, 15 set aside (SAMN21168617, SAMN21168619, SAMN21168621, SAMN21168629, SAMN21168633, SAMN21168642,
SAMN21168647, SAMN21168648, SAMN21168672, SAMN21168675, SAMN21168678, SAMN21168680, SAMN21168683, SAMN21168686,
SAMN21168691). Selected: 61. No extended family was thinned: the largest clique of second-degree-or-closer ties has
four birds (a full-sib pair with two half-sibs), and the largest cluster (SAMN21168673's family) puts about five
birds in the cohort of 61. The cohort is pruned for close relatives only; many second- and third-degree ties remain
(recorded in `pairs.tsv`). It includes SAMN03734925, whose protocol differs (DEC4), and SAMN21168690.

## Sampling design (DEC8)

P1 chose 35 birds at random from 635 microsatellite-genotyped adults and selected 40 for extreme
homozygosity-by-locus at 83 microsatellites (P1 used only the random 35 for demography and sweeps). Genome-wide
heterozygosity does not differ by category (median filtered F: random -0.057, highHL -0.059, lowHL -0.057; filtered
heterozygote rate 0.199 in each), so the selection leaves no measurable genome-wide bias and all 75 stay eligible.
Each bird carries its category as a note, and `groups.tsv` splits the report's collections by category so users can
restrict to the random 35. The BioSample labels give 21 highHL and 19 lowHL where P1's text says 20 and 20; Table S1
(P3) was not obtained, so the labels are used as recorded and the 40 selected birds carry an attention note.

## Provenance

All 76: `Germany: Westerholz`, 48.1406, 10.8914, `location_basis = paper`. For the 75, the coordinates are P1's own
site coordinates (48°08′26″N, 10°53′29″E). For SAMN03734925 the place is its BioSample `geo loc name` and P2 gives
"Westerholz, 48°08′N, 10°53′E"; P1 and P4 (same research group, same nestbox forest of 277 boxes) give the more
precise point used. `location_notes` says the point marks the study forest, not the capture point.

## Populations

One population, all 76 (`populations.tsv`): P4 found a single genetic cluster among 1,355 birds of this population;
in the report PCA each of PC1-PC4 explains 2.3-2.7 % and the axis extremes are families of second-degree relatives
(PC1: SAMN21168686, SAMN21168684, SAMN21168622; PC2: SAMN21168654, SAMN21168623, SAMN21168668), not batches or
places. SAMN03734925 falls inside the cloud, so the protocol difference does not separate it on the PCA.

## Independent review

A Fable reviewer, given the rules and the evidence files before any of my answers, reviewed data type, the DNA
quality of SAMN03734925, the 10x group and SAMN21168690, the kinship calibration and families, and the sampling design.
It agreed on every outcome: `WGS: 10x` and `WGS`; SAMN03734925 pass with a note (moderate confidence; mostly a 10x-side
difference, mildly higher true homozygosity not excluded); no individual 10x concern; SAMN21168690 genuine
autozygosity, pass, no kinship flag; 18 first-degree pairs (13 parent-offspring, 5 full-sib), boundary between 0.20
and 0.27 with no overlap, no duplicates, 61 of 76 after pruning; no extended-family thinning. It changed one call:
I dropped a planned per-sample `DNA quality note:` on all 75 linked-read birds in favour of a species-level statement
(DEC5). Its additional points (absolute heterozygote counts and call rates for SAMN03734925; the SAMN21168635
inconsistency; HL categories not differing in F) are incorporated above. It did not check sex or ring-year records
against parent-offspring directions; no record supplies years for the 2015-2017 birds.

## Gaps

- P1 Table S1 (P3) not obtained (Wiley bot check): per-bird year, category and coverage. It would settle the 21/19
  category labels; no QC, type, provenance or kinship decision depends on it.
- No published pedigree for the 75 birds; relationships rest on genetics alone.

## Sign-off

- Date 2026-12-21; reviewer v2-b26; baseline commit d429668; SPEC 0.2, POLICY rulings to 55.
- Sources checked: P1 (full text; data statement names PRJNA759394), P2 (full text; data statement names
  PRJNA284903), P4 (population context), ENA run reports (D1, D2), all 76 ENA experiment records (D3), BioProject
  records (D4), assembly sequence report (D5), congen-metadata inputs, QC VCF. Not obtained: P3 (P1 Table S1).
- Independent check: Fable reviewer, as above; no outstanding disagreement.
- Counts: sequenced 76; QC pass 76; passing wild 76; candidates 76; selected 61.
- Open decisions: none.
- Validation: 0 errors, 0 warnings. Report built and inspected (counts 76 → 61, eight settled decisions, figures and captions, notes for reanalysis, papers.md source sections).
