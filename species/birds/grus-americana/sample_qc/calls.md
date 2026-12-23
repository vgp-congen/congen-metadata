# Whooping crane (Grus americana): judgement calls

Fresh review under SPEC 0.2 by v2-b38, 2026-12-21. 57 sheet samples: 53 from PRJEB80530 (P1, Fontsere et al. 2025:
37 modern birds and 16 museum specimens), the B10K genome (PRJNA545868, P2) and the VGP trio (PRJNA1008089,
PRJNA1219299, PRJNA1219300). Labels below use the P1 sample names (EB… for modern birds); accessions are given at
first use in each section.

Independent review: a Fable reviewer read the evidence and the rules (not these calls) for sample type, the museum
specimens' DNA quality, EB31's DNA quality, the two same-genome pairs and the close-relative calls. Its reading is
given in each section, with any disagreement.

## Sample type

**P1 Wild birds (DEC1).** 19 birds of the Aransas–Wood Buffalo population (AWBP), captured on the wintering grounds at
Aransas NWR (15) or on the breeding grounds in Wood Buffalo NP (4, 2010). P1 Table S2 gives Type "Wild", band IDs and
dates; P1 says the AWBP has grown "without captive supplementation". `wild`, basis paper. Fable: same (high).

**Founders hatched from wild eggs (DEC2).** SAMEA116096707 (EB25), SAMEA116096710 (EB28), SAMEA116096713 (EB30),
SAMEA116096714 (EB31), SAMEA116096715 (EB32), SAMEA116096718 (EB35) are P1 "Founders_wildborn": "birds of wild origin
which founded the captive breeding population (eggs were collected from wild individuals of the AWBP population)", and
the Figure 1 legend says "the eggs were hatched in captivity". Their BioSamples say "Captive", which describes where
they lived. SPEC 6.1 makes eggs collected from the wild `wild` (POLICY 19). SAMN32775745 (bGruAme3) is recorded as
"originally collected as eggs in Wood Buffalo National Park" and hatched at ICF in 1985; it is the same genome as EB28
(DEC13), which corroborates the record. `wild`, basis paper (founders) or record (bGruAme3). Fable: same (high).

**bGruAme2, SAMN32775744 (DEC3).** Record: collected as an egg in WBNP, hatched at ICF in 1996. Against it, kinship
shows SAMEA116096725 (EB42) is the offspring of bGruAme2 and bGruAme3 (filtered KING 0.21 with each and one opposite
homozygote each; full-sibling profile with the reference bird bGruAme1), and P1 classes EB42 as Late_captive,
"captive‐born birds after at least three generations in captivity", which fits a captive-bred mother rather than a
wild-egg founder. Her closest non-offspring kin are wild AWBP birds (SAMEA116096694 0.15, SAMEA116096722 0.13), which
fits either origin because the captive flock descends from AWBP eggs. Call: `wild (possible)`, judgement. Fable:
`wild` at moderate confidence, raising the same tension; a studbook entry would settle it. She is a trio parent and
never a cohort candidate, so the difference changes no count.

**Birds from Eastern Migratory Population eggs (DEC4).** SAMEA116096720 (EB38), SAMEA116096721 (EB39),
SAMEA116096723 (EB40), SAMEA116096724 (EB41) are P1 Late_captive birds born in 2019 and sampled at ICF in September
2019, but unlike the ICF-bred Late_captive birds (LocationParents "Captive: ICF") their parents are at "Necedah NWR, WI
USA" with popSource "EMP", the reintroduced Eastern Migratory Population. P3 (Thompson et al. 2025) describes, at
Necedah NWR, forced renesting in 2014–2024 ("preemptively collecting their first clutch of eggs ... brought into
captivity for captive-rearing and release") and partial clutch collection in 2018–2024. The likeliest history is an
egg laid by free-living EMP parents, collected and hatched at ICF: wild under SPEC 6.1, with the POLICY 20 notes
(reintroduced population; captive-bred parents). Competing account: P1 calls them "captive‐born" Late_captive and no
source documents the collection of these particular eggs. Call: `wild (possible)`, judgement, place Necedah NWR by
judgement. Fable: `wild` (moderate), or `wild (possible)` if P1's wording counts as a competing account. Kept
`(possible)` because the per-bird link is inferred. These four are in the default cohort; a human with ICF records
could confirm or reverse (the notes make the reversal mechanical).

**Captive-bred ICF birds (DEC5).** SAMEA116096706, SAMEA116096708, SAMEA116096709, SAMEA116096711, SAMEA116096716,
SAMEA116096717 (Early_captive) and SAMEA116096719, SAMEA116096725 (Late_captive with captive parents), plus the
reference bird SAMN32775697 (bGruAme1, bred at ICF in 2012): `captive`, note `captive breeding programme`.

**B10K Florida bird, SAMN12253918 (DEC6).** The BioSample voucher LSUMZ B49100 matches P2 Supplementary Table 1
("Tissue LSUMZ:B-49100, voucher FLMNH:43054", Winter Haven, Polk Co., 26-Mar-02). The UF 43054 record (D2) has the
same date and locality, a USFWS band, "FOUND DEAD, SEVERELY EMACIATED; POSSIBLE LIGHTNING STRIKE" and "RELEASED 21
FEBRUARY IN POLK CO.". A released whooping crane in central Florida was a captive-reared bird of the reintroduction;
no source suggests a wild-collected egg. `captive`, basis record; place empty (only the release and death site are
known). Fable: `captive` (moderate). Side note: its chromosome Z depth (1.0 of autosomes) and Z heterozygosity
(0.015) match this cohort's males (females about 0.57 and 0.18, from W reads mapping to Z), although the BioSample and
P2 say female. A sexing or label problem is possible; it changes no call here and is in `attention`.

**Museum specimens (DEC7).** SAMEA116096730–SAMEA116096745, KU and MCZ toe pads of 1867–1893 that P1 describes as
"representing the pre‐20th‐century bottleneck population"; records say "Museum specimen; Wild". `wild`, basis paper.
Places and coordinates are P1 Table S2's; five rows give locality "NA" with coordinates inside the stated state, which
POLICY 52 allows (nothing about the points is odd), so the place is the state alone.

## Provenance

**Captive-bred birds take the founders' origin (DEC16).** P1 documents that the captive flock was founded from eggs
collected from the AWBP, and the founders' LocationParents is "WBNP, NWT Canada (unknown locale)". The eight
captive-bred ICF birds therefore take "Canada: Northwest Territories, Wood Buffalo National Park" without coordinates,
with a note. The B10K bird is left without provenance because its own rearing history is unrecorded.

**Breeding-ground birds (DEC17).** SAMEA116096701, SAMEA116096703, SAMEA116096704, SAMEA116096705 were sampled in WBNP
in August 2010 (P1 Locality "WBNP, NWT Canada", with Klewi, Nyarling and Sass basins), but the BioSample country is
"USA" for every PRJEB80530 sample. The paper is specific to each bird; it is used and the conflict is in `attention`.

**VGP trio.** The parents' records give "Canada: Wood Buffalo National Park, Alberta" and 59.4395 N 112.8764 W; the
point lies in the Alberta part of the park, south of the NWT nesting area P1 names for EB28, and reads as park-level.
Kept as recorded (basis record) with a note. bGruAme1 takes its parents' origin; its own point is ICF and is not used.

## DNA quality: museum specimens

SAMEA116096730, SAMEA116096731, SAMEA116096732, SAMEA116096733, SAMEA116096734, SAMEA116096735, SAMEA116096736,
SAMEA116096737, SAMEA116096738, SAMEA116096739, SAMEA116096740, SAMEA116096741, SAMEA116096742, SAMEA116096743,
SAMEA116096744, SAMEA116096745 (DEC8, POLICY 23).

All pass the fixed criteria (pipeline depth 6.9–22x, F_MISS 0.10–0.20; reviewers only flagged them). Comparison: the
37 modern PRJEB80530 birds (FTA blood) and the high-depth trio.

| measure (kinship/samples_stats.tsv) | museum (16) | modern blood (37) |
|---|---|---|
| het Ti/Tv | 9.2–34.2 | 2.5–3.1 |
| C>T/G>A share of allele-skewed hets | 0.84–0.89 | 0.22–0.39 |
| hets with ALT below 20% | 0.36–0.45 | 0.01–0.09 |
| filtered het rate | 0.055–0.31 | about 0.04 |
| filtered F | −2.7 to 0.33 | about 0.5 |
| homozygotes with mixed reads (hom_mixed) | 0.005–0.024 | below 0.0005 |

Prediction if the excess heterozygotes are genuine pre-bottleneck diversity (P1 reports transversion heterozygosity
about 3x modern): Ti/Tv near the modern value and a balanced allele ratio. Observed instead: transitions only, at low
ALT fractions, which is the damage signature. Transversion heterozygote counts are not in excess (median 277 at DP≥10
against about 565 in modern birds, which have more calls). The excess is genome-wide: the raw heterozygote rate is
1.7–9.1 times the modern median on every one of the 27 autosomes with at least 500 QC sites
(kinship/chromosome_stats.tsv), so no region explains it. Even the deepest specimens are affected (MCZ-42511, 22x: Ti/Tv
10.1; MCZ-220028, 17.7x: 9.2). P1 reports "deamination patterns (< 10%) typically observed in ancient DNA samples"
(Figure S3), called genotypes with snpAD and "removed transitions to account for DNA damage" when comparing
heterozygosity (Methods 2.8); the pipeline QC VCF is plain GATK. Roughly 64–90% of each specimen's heterozygous calls are spurious (from the Ti/Tv excess). Outcome: fail by
judgement, "pervasive spurious transition heterozygotes consistent with DNA damage". A read-end check (SPEC 3.1) was
skipped: P1 already documents the deamination, and the result could only explain a settled call. Damage-aware or
transversion-only calls might be usable and would need a fresh assessment.

Fable: fail by judgement for all 16 (same reasoning; "nothing short of new calls" would change it). The museum
specimens make about 81% of the QC SNPs polymorphic (see Kinship calibration); the modern kinship results are unchanged
without those sites.

## DNA quality: EB31_S103

SAMEA116096714 (EB31, Founders_wildborn, 20x; DEC9, POLICY 23).

- Other-allele reads at homozygous calls rise with the cohort frequency of the other allele: other-read fraction 0.00003
  at frequency 0.02, 0.006 at 0.27, 0.012 at 0.52, 0.03–0.05 above 0.75 (kinship/hom_bins.tsv); slope c_hom 0.021
  against at most 0.0025 in every other modern bird.
- investigations/hom_other_reads.py: 182 of 1,351 homozygous calls at sites with a common other allele (modern-cohort
  frequency ≥ 0.25) carry other reads (13.5%), against 0.5–1.3% in four controls (EB11, EB30, EB35 and EB33 at 21x).
  The share is 12–16% in every chromosome group (1–5, 6–12, 13–20, 21–39), so it is sample-wide, not regional.
- Hets with ALT above 80%: 0.051 (others at most 0.020). Median filtered KING 0.039, the highest of the modern birds;
  median IBS0 0.0050, the lowest; it is the lowest-IBS0 partner of 22 birds (10 modern, 12 museum). A second genome in the library predicts
  all of these.
- Against a material distortion: filtered het rate 0.040, F 0.47, Ti/Tv 2.89 and the low allele-balance tail are
  ordinary.

Alternatives: depth (excluded, controls at 18–21x are clean); a region or paralog (excluded, genome-wide and
frequency-dependent); a founder with many descendants could raise its KING row (EB30 and bGruAme3 also rank high) but
cannot put other-allele reads at homozygous sites; a lane-wide index bleed would touch all 37 birds sequenced on the
same lane. Outcome: pass with concern, out of the default cohort. Next check: a read-based contamination estimate on the
BAM (for example from mtDNA or allele-depth mixture models); a negligible estimate with stable genotypes would move it
to a pass with a note. Fable: pass with concern, same reasons and alternatives.

## DNA quality: bGruAme1

SAMN32775697 (reference bird, 10x linked reads; DEC10). Library type: the run's experiment is titled "whole genome
sequencing with 10X linked reads" and P1 Table S1 lists the 10X Genomics kits, so `WGS: 10x`; REV2's accepted
f_miss>0.2 proposal is left out of criterion 3 by the 10x exception. F_MISS is 0.32 and filtered F 0.27 against
0.46–0.49 for its parents. Prediction if the extra heterozygotes were spurious: excess Mendelian-impossible
heterozygotes. investigations/trio_mendel.py at the 45,722 sites called in both parents and both children: bGruAme1
has 2,193 hets of which 99 (4.5%) are impossible given its parents; its Illumina-sequenced full sibling EB42
(SAMEA116096725) has 1,754 hets, 127 (7.2%) impossible. The extra heterozygotes are Mendelian-compatible, so the
prediction fails. Outcome: pass with a DNA quality note. It is the genome individual and never a cohort candidate.

## Kinship calibration

DEC11 (POLICY 25), from kinship/kinship.html and kinship/pairs_stats.tsv (primary autosomal panel, filtered setting).

- Parent–offspring: the recorded trio (bGruAme1 with bGruAme2 0.266, with bGruAme3 0.268; 0 and 4 opposite
  homozygotes) and captive families inferred from 0–2 opposite homozygotes among 35,000–50,000 joint sites with birth
  years in the right order: EB24 (SAMEA116096706) and EB26 (SAMEA116096708) with EB34 (SAMEA116096717), EB25
  (SAMEA116096707) with EB27 (SAMEA116096709), EB30 (SAMEA116096713) with EB29 (SAMEA116096711), and EB42
  (SAMEA116096725) with bGruAme2 and bGruAme3 (0.21). Range 0.21–0.27.
- Full siblings: EB42 and bGruAme1 (both offspring of the trio parents): 0.238, 83 opposite, k0 0.26.
- A pair that cannot be first-degree: EB29 (captive-born 1985 at PWRC) and EB39 (2019, EMP parents): 83 opposite
  homozygotes exclude parent–offspring and the records exclude full siblings, yet KING is 0.185 and k0 0.196. In this
  inbred pedigree second-degree ties reach the high 0.1s, and k0 does not separate first from second degree.
- Background: 820 modern pairs, median KING −0.006, 95th percentile about 0.07–0.10; median k0 about 0.83.
- Museum specimens: damage makes their KING strongly negative; their relationships cannot be assessed and all fail
  anyway.
- No whole-row shift among the modern birds except SAMEA116096714 (DNA quality concern, above).
- Sensitivity (POLICY 45): 81,830 of 100,617 QC SNPs are polymorphic only because of the 16 museum specimens. Rerunning
  without them (`kinship.py --drop-private-of <16 museum IDs>`, scratch) leaves every modern pair's KING and opposite
  count unchanged (for example EB13/EB7 0.4984, 0; EB16/EB18 0.2424→0.2420, 76; EB30/EB31 0.1798, 60); only the joint
  site counts and IBS0 rates change with the denominator. EB31's c_hom stays at 0.022.
- `dp6_gq20` and `dp10_gq20` give the same ranking for all close pairs (within 0.01–0.02 KING).

## Identity

**EB13 and EB7 (DEC12).** SAMEA116096695 (EB13_S86, band 7C, Aransas NWR 2018-01-10) and SAMEA116096727 (EB7_S118,
band 8F, Aransas NWR 2020-02-14): filtered KING 0.498, 0 opposite homozygotes of 51,386 joint sites, heterozygote
concordance 0.998, discordance 0.004 (parent–offspring pairs here: about 0.6); the transversion and strict settings
agree, both are male by the Z pattern, and both have identical kinship to third birds. Same genome, high confidence.
Records: same population, type and locality; bands and sampling dates differ and nothing links them. A recapture with a
new band code, or a tube or library mix-up, would explain it; both leave the fields used in review intact, so the
records are compatible (POLICY 51), not irreconcilable. Kept SAMEA116096695 (20.0x vs 17.3x); SAMEA116096727 fails as
its duplicate. Fable: same genome, compatible, same keep; it would become a conflict only if band records showed 7C
and 8F alive at once.

**EB28 and bGruAme3 (DEC13).** SAMEA116096710 (EB28_S100) and SAMN32775745 (bGruAme3): KING 0.497, 0 opposite of
50,816, discordance 0.009; EB28 has the same parent–offspring tie to bGruAme1 (0.268) as bGruAme3. Both hatched in 1985
from WBNP eggs and both were sampled at ICF on 2019-12-03 (P1 Table S2; BioSample collection_date). No identifier links
studbook 1138 to "Woody", so compatible rather than match. Kept SAMN32775745 (61.8x); SAMEA116096710 fails as its
duplicate. The province differs (P1 NWT, BioSample Alberta) for a park that spans both. Fable: same, "match is
arguable".

## Relatives

**EB16 and EB18 (DEC14).** SAMEA116096698 and SAMEA116096700, both wild: KING 0.242, 76 opposite homozygotes, IBS0
0.0024, k0 0.27, heterozygote concordance 0.64. Opposite homozygotes exclude parent–offspring; the values match the
full-sibling pair (0.238, k0 0.26) and stand clear of the known non-first-degree pair (0.185). Transversion (0.248),
strict (0.240) and depth settings agree, and both birds have enough calls (31,043 joint sites). Wild full siblings
sampled ten years apart (2009, 2019) fit a long-lived pair. `close relative`, moderate confidence, `separate`; the
cohort keeps SAMEA116096698 (14.4x) over SAMEA116096700 (10.5x). Fable: same.

**EB30 and EB31 (DEC15).** SAMEA116096713 (egg collected 1969) and SAMEA116096714 (egg collected 1989): KING 0.180, 60
opposite, k0 0.20. Alternatives: full siblings from one wild pair twenty years apart, or a second-degree tie in this
inbred pedigree. KING sits with the known non-first-degree pair (0.185) rather than the full siblings (0.24), EB31's
kinship row is inflated by its DNA problem (DEC9), and EB31 also shows 0.129 with EB30's offspring EB29, which fits
either reading. `uncertain`, leaning weaker, `record`, low confidence. The same applies to EB31 with EB28
(SAMEA116096710) and bGruAme3 (SAMN32775745), both 0.18. EB31 is out of the default cohort for its DNA concern, so these
calls cost no sample. Fable: `more distant relative` or `uncertain` leaning weaker, `record`.

**Other pairs.** Ties at KING 0.10–0.16 (for example wild EB14 with EB3, bGruAme2 with EB12 and EB3, bGruAme3 with EB2
and EB37) are `more distant relative` (`record`). Remaining leads are background. Leads involving museum specimens are
`not needed`.

## Default cohort

derive.py: 26 candidates (18 passing wild AWBP birds, 4 founders, 4 EMP birds), 25 selected; SAMEA116096700 is left
out as EB16's full sibling. Out of the candidates already: EB31 (concern), EB7 and EB28 (duplicates), the trio
(genome individual and parents), captive-bred birds and the B10K bird (captive), and the 16 museum specimens (fail).
The remaining recorded ties are second-degree or weaker and scattered; no single family dominates (EB30's ties to
other candidates are all 0.12 or below). The set mixes the wild AWBP birds with founders (wild AWBP eggs, 1968–1994) and the four EMP birds
(captive-derived lineage, `wild (possible)`); analysts who want only free-living AWBP birds can filter on the groups.
No `selection.tsv` changes. PCA: no axis explains more than 6% of variance and groups intermix.

## Populations

DEC19 (POLICY 42). One modern population for all birds sampled 2002–2020: every modern whooping crane descends from the
AWBP remnant (P1), and in the report PCA wild, founder, captive-bred and EMP birds intermix. P1 reports private
variation in wild and captive groups, mentioned in the evidence. The 16 museum specimens form a historical
pre-bottleneck population as P1 treats them; it rests on the study's grouping, not on our genetics.

## Source papers

PRJEB80530: P1's data statement names it. PRJNA545868: P2's data statement and Supplementary Table 1 row. The three
VGP trio projects, PRJNA1008089, PRJNA1219299 and PRJNA1219300, are `sample_match` to P1 (DEC18): P1 Methods 2.1
describes generating a trio reference genome "from two parents and a male offspring collected at the International
Crane Foundation (ICF) in 2019", with 10x data for the offspring and Illumina PE 150 bp for each parent, and gives the
assembly GCA_028858705.1, built from SAMN32775697; the BioProject descriptions name the same trio, ICF and the P1
authors Morales and Gilbert. P1's data statement names only PRJEB80530. Stated depths differ from the runs (10x 111x
vs about 85x in the one sheet run; parents 88x vs about 69x), which may reflect a different genome size or runs not on
the sheet; no other paper describes these data (Europe PMC accession searches found none).

## Sign-off

- 2026-12-21, v2-b38. Fresh review under SPEC 0.2 from baseline commit d429668; POLICY rulings 1–55 applied.
- Sources checked: P1 Fontsere et al. 2025 (full text, Tables S1–S6, figure captions); P2 Feng et al. 2020
  (data statement, Supplementary Table 1); P3 Thompson et al. 2025 (EMP egg collection); D1 ENA run reports and
  experiment XML for all five projects; D2 GBIF record UF 43054; BioSamples, BioProjects, runs and reviews.json;
  Europe PMC accession searches for every project, study, trio BioSample and assembly (no other source paper).
- Remaining gaps: no per-bird record that the four EMP birds hatched from wild-laid Necedah eggs (DEC4); no studbook
  entry for bGruAme2's origin (DEC3); no LSUMZ catalogue record for B-49100 online and no release year for UF 43054;
  EB31's contamination is not quantified from reads (DEC9). Two PDFs returned 403 (Folk et al. 2008 NACW; Szyszkoski
  et al. 2025 NACW); neither is cited or needed for a call.
- Independent check: a Fable reviewer read the evidence and rules for sample types, both DNA-quality calls, both
  same-genome pairs and the close-relative calls. It agreed on every outcome; it would type the EMP birds and bGruAme2
  `wild` rather than `wild (possible)` (DEC3, DEC4), and called EB30/EB31 `more distant relative` or `uncertain`
  leaning weaker (DEC15). Outstanding human checks: ICF records for the EMP eggs and bGruAme2; a BAM contamination
  estimate for EB31.
- Counts: sequenced 57; QC pass 39 (16 museum specimens fail on DNA damage, 2 duplicates); passing wild or possibly
  wild 29; candidates 26; selected 25.
- Open decisions: none.
- Validation: `validate.py` 0 errors, 0 warnings. Report built with `report.py` and inspected through its extracted
  text (counts, collections, decisions, QC reasons, notes, populations, figure captions); no browser was used.
