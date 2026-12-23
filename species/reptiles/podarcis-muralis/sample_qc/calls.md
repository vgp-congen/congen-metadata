# Calls: Podarcis muralis (common wall lizard)

Fresh review under SPEC 0.2 by v2-b3, 2026-12-21, baseline d429668. 312 sheet samples in seven BioProjects, one run
each, all individual whole-genome shotgun data. Sources: P1 Feiner et al. 2024 (and its Zenodo archive D1), P2 Yang
et al. 2021, P3 Yang et al. 2022, P4 Bode et al. 2026, P5 Andrade et al. 2019, P6 Xie et al. 2026; PRJEB63068 has no
paper (pre-publication Sanger release). Reading notes in papers_notes.md.

## Sample type

**PRJEB63068, 114 Swiss animals: `wild (possible)`, judgement (DEC4).** Question: where were they born? Evidence for
wild: a population-genomic resequencing project ("Popgen_study"), 114 animals collected on 11 dates between 13 March
and 6 May 2023 (3-25 per date, the spring activity season), 92 males and 22 females, a species living wild in
Switzerland (native and introduced populations), several distinct genetic clusters and intermediates, and few
relatives (DEC3). Against: no paper, no sampling description, no locality, tissue or capture field in the NCBI record
or the ENA XML (D4); a captive-held or experimental group sampled on fixed dates cannot be excluded from the records.
Call: wild (possible); confidence moderate. The independent reviewer reached the same call and noted that `unknown`
is defensible because the records give only a country; the eligibility effect is nil (both `wild` and `wild
(possible)` are cohort candidates). Samples: SAMEA113594682, SAMEA113594683, SAMEA113594684, SAMEA113594685, SAMEA113594686, SAMEA113594687, SAMEA113594688, SAMEA113594689, SAMEA113594691, SAMEA113594692, SAMEA113594693, SAMEA113594694, SAMEA113594695, SAMEA113594696, SAMEA113594697, SAMEA113594698, SAMEA113594699, SAMEA113594700, SAMEA113594701, SAMEA113594702, SAMEA113594703, SAMEA113594704, SAMEA113594705, SAMEA113594706, SAMEA113594707, SAMEA113594708, SAMEA113594709, SAMEA113594710, SAMEA113594711, SAMEA113594712, SAMEA113594713, SAMEA113594714, SAMEA113594715, SAMEA113594716, SAMEA113594717, SAMEA113594718, SAMEA113594719, SAMEA113594721, SAMEA113594722, SAMEA113594723, SAMEA113594724, SAMEA113594725, SAMEA113594726, SAMEA113594727, SAMEA113594728, SAMEA113594729, SAMEA113594730, SAMEA113594731, SAMEA113594732, SAMEA113594733, SAMEA113594734, SAMEA113594735, SAMEA113594736, SAMEA113594737, SAMEA113594738, SAMEA113594739, SAMEA113594740, SAMEA113594741, SAMEA113594742, SAMEA113594743, SAMEA113594744, SAMEA113594745, SAMEA113594746, SAMEA113594747, SAMEA113594748, SAMEA113594749, SAMEA113594750, SAMEA113594751, SAMEA113594752, SAMEA113594753, SAMEA113594754, SAMEA113594755, SAMEA113594756, SAMEA113594757, SAMEA113594758, SAMEA113594759, SAMEA113594760, SAMEA113594761, SAMEA113594762, SAMEA113594763, SAMEA113594764, SAMEA113594765, SAMEA113594766, SAMEA113594767, SAMEA113594768, SAMEA113594769, SAMEA113594770, SAMEA113594771, SAMEA113594772, SAMEA113594773, SAMEA113594774, SAMEA113594775, SAMEA113594776, SAMEA113594777, SAMEA113594778, SAMEA113594779, SAMEA113594780, SAMEA113594781, SAMEA113594782, SAMEA113594783, SAMEA113594784, SAMEA113594785, SAMEA113594786, SAMEA113594787, SAMEA113594788, SAMEA113594789, SAMEA113594790, SAMEA113594791, SAMEA113594792, SAMEA113594793, SAMEA113594794, SAMEA113594795, SAMEA113594796, SAMEA113594797.

All other types are `wild` from papers or records: P1 captured the Italian males by noosing; the nigriventris genome
male SAMN16078633 was captured at Santa Marinella and later held at Lund (still wild-born); P4 caught the Ohio and
Garda animals by hand or lasso (Ohio animals note `introduced population`); P2/P3 records say `ecotype wild` and the
papers sampled natural sites; the PodMur_1.0 individual SAMN10786390 is recorded `Wild-caught` and P5 says it was
sampled at Llívia; P6 says all its samples came from wild populations.

## Provenance

- **Italian P1 sites (147).** Place from the record (`birth_location`), country from P1's Italian permits,
  coordinates from the authors' population table (D1 PopsLocs.csv) via each animal's population code in their WGS
  table. These are population site coordinates (location_notes says so). Site names and codes match one-to-one for
  all 147 sheet samples. Record spellings kept (e.g. "Peccoli", which is at the coordinates of Peccioli).
- **SAMN36866732 (record named RO): Assergi by judgement (DEC5).** P3 lists its WGS site RO at Rome (41.86, 12.54),
  but this record's run is AS18's (same library name and yield as SAMN18354892 and SAMN37118866). AS18 is placed at
  Assergi by P2 (42.41, 13.51), by its PRJNA1008404 record and by P1's dataset (population AS). Three agreeing
  accounts outweigh one site label; the record fails as a duplicate anyway (DEC2).
- **SAMN36866725 (P3 site KOP): no provenance (DEC6).** P3 gives KOP at 42.5488 N 13.724 E (Table S2, Abruzzo, Italy)
  and 45.5488 N 13.727 E (Table S1, Koper area, Slovenia). The identical decimals show a digit error in one of them;
  with no site name it cannot be placed, so place and coordinates are left empty.
- **SAMN36866735 (P3 site TK):** coordinates kept (41.97, 27.42), country not assigned: the point lies on the
  Bulgaria-Turkey border.
- **Other P2/P3 records:** P2's per-animal points for the 2021 records, P3 Table S2 site points for the 2023 records;
  country from the coordinates (unambiguous for all but TK). "Southern Alps" in SAMN18354894's record is the lineage
  name, not a place.
- **Ohio and Garda (P4):** record place, P4 Table 1 site coordinates converted from degrees-minutes-seconds.
- **Swiss (PRJEB63068):** country only; no finer evidence exists.
- **SAMN10786390:** Llívia (42°27'N, 1°58'E, minute precision) from P5; **SAMN53186228:** the record's own place and
  coordinates (Bagni di Salmone, South Tyrol).

## Chromosome panel

Primary panel: the 18 autosomes of rPodMur119 (GCA_964188315.1, D5); Z (OZ076968.1) and W (OZ076972.1) kept apart;
lacertids are ZZ/ZW (P5 SI: "Lacertid lizards such as P. muralis are known to possess genetic sex determination
(ZZ/ZW)"). Check against recorded sex (BioSample sex, Swiss ArrayExpress-SEX in kinship/sex.tsv): Z depth relative to
the autosomes is bimodal, about 1.0 (270 animals) or 0.5 (42). The 23 recorded females have Z 0.46-0.50 except two,
Z heterozygosity median 0.010 and W relative depth 0.64-0.80; the 247 recorded males have Z median 1.0, Z heterozygosity
median 0.111 and W depth median 0.40 (W reads in males come from regions shared with Z or autosomes). The labels
therefore behave as Z and W. Eight animals disagree with their recorded sex on both Z and W depth: recorded males
SAMEA113594692, SAMEA113594770, SAMEA113594782, SAMEA113594783, SAMEA113594794 and SAMN37118871 (DS28, one of P1's
"149 male individuals") look ZW; recorded females SAMEA113594717 and SAMEA113594769 look ZZ. 769 and 770 are adjacent
accessions with opposite discrepancies, as a swap of their labels would give. Under AGENTS ("never use a
sex-associated anomaly alone to change a sex label, declare a swap or fail a sample") the labels stay and the
discrepancies are in `attention`; nothing else depends on them.

## Kinship calibration (DEC1)

kinship/kinship.html, pairs_stats.tsv and comparison groups (P1 lineage regions, P4 populations, Swiss collection
dates). KING-robust and k0 are dominated by lineage structure: the species median filtered KING is -0.52 and
between-lineage pairs reach -15; the panel is ascertained in a mostly Italian and Swiss cohort, so divergent lineages
(western Swiss, French, Spanish, eastern) have few heterozygous calls, high filtered F and very negative KING with
everyone (e.g. SAMN10786390, the only Pyrenean animal, median KING -2.5: its PLINK KING below -1 with all is the same
effect). Calibration is therefore within groups:

- Within the P1 regions (49 animals each) filtered KING medians are -0.045 to -0.048 and q99 -0.006 to 0.005; k0
  medians 0.91-1.00. Cincinnati 2022: other pairs at most 0.030, k0 0.82; Cincinnati 2007 at most 0.009.
- Positive controls: the six duplicate sets give KING 0.5000, IBS0 0, het concordance 1.
- Outside the reviewed relatives no pair exceeds filtered KING 0.08. Second-degree ties have KING 0.10-0.16 and k0
  about 0.4-0.5 of the local unrelated level; first-degree pairs have KING 0.17-0.29 (0.2-0.35 above their group) and
  k0 at or below about 0.3 of it (near 0 for parent-offspring).
- The most homozygous western Swiss demes (filtered F 0.8-0.9: 765/768/769/770 and 726/727/749/752/753) have k0
  0.09-0.13 for every pair: small-population background, so k0 cannot mark relatives there; KING still can.
- Rankings and values are stable at dp6_gq20 and dp10_gq20 for every reviewed pair (e.g. 757-759: 0.212 / 0.220).
- No samples have shifted whole rows beyond the lineage effect; pairs among shallow animals behave like deeper ones.

## Duplicate submissions (DEC2; DEC10 open)

Six genomes were submitted two or three times: the runs of each set carry the same library name and the same yield,
and every pair gives KING 0.5000, no opposite homozygotes and identical pipeline metrics. All copies otherwise pass,
so the rule keeps one: depth and missingness tie (to five or six digits), then record completeness (sex recorded in
the PRJNA1008404 records), then the lower accession. Pairs (both samples named):

- SAMN18354891 and SAMN36866724 (M151; P2 record "Greece", P3 site GRC): keep SAMN36866724, by its lower F_MISS
  (0.111019 against 0.111021; a trivial difference, but the rule's order). Records match (library M151 in both; P3's
  GRC point equals P2's M151 point).
- SAMN18354892 and SAMN37118866 (AS18): keep SAMN37118866. Records match ("Central Italy" contains Assergi).
- SAMN18354892 and SAMN36866732: keep SAMN18354892 on the way to SAMN37118866. Records compatible (below).
- SAMN36866732 and SAMN37118866: keep SAMN37118866. Records compatible (below).
- SAMN18354893 and SAMN36866730 (DB13473; Spain / P3 site PEN): keep SAMN18354893 (lower accession). Records match.
- SAMN18354894 and SAMN37118889 (NL24): keep SAMN37118889. Records match.
- SAMN18354894 and SAMN36866727: keep SAMN18354894 on the way to SAMN37118889. Records match.
- SAMN36866727 and SAMN37118889: keep SAMN37118889. Records match (P3 site NL = Noli point).
- SAMN36866726 and SAMN37118886 (LE42): keep SAMN37118886. Records match (P3 site LE = P1's Levanto point).
- SAMN36866736 and SAMN37118920 (PE54): keep SAMN37118920. Records match (P3 site TU = P1's Peccoli point).

**AS18's RO-labelled copy (DEC10, open).** SAMN36866732 is named after P3's site RO (Rome), while the other two
records and P2 place AS18 at Assergi. My reading: compatible, with a specific history — P3 resubmitted AS18's 2021
run in 2023 under its own site code, and its table assigns this genome to a Rome site; only that site label differs.
The independent reviewer read the place as a conflict, but would not drop both copies (POLICY 22: two records and two
sources agree), and left to a human whether one mislabelled third copy taints the set. A literal "conflict" would drop
every copy of the AS18 genome, including SAMN37118866 (P1's Assergi male). Interim: compatible, keep SAMN37118866.

## Relatives (DEC3, DEC9)

Separated (cohort_effect `separate`):
- **SAMEA113594773 and SAMEA113594778** (collected 5 and 6 May): KING 0.257, 50 opposite homozygotes in 75,687 joint
  sites, k0 0.024: parent-offspring level. High confidence.
- **SAMN49742218 and SAMN49742219** (Pm8406, Pm8407, Cincinnati 2022): KING 0.285 where the other 44 Cincinnati 2022
  pairs reach 0.030, k0 0.097 against 0.82. First-degree; high confidence.
- **SAMEA113594757, SAMEA113594759, SAMEA113594760** (collected 4 May): mutual KING 0.19-0.22, k0 0.17-0.20 against
  0.6-0.98 for their nearest unrelated animals, i.e. about a quarter: full siblings. Moderate-high confidence.
- **SAMEA113594764 and SAMEA113594774**: `uncertain`, leans first-degree. KING 0.166; against same-day neighbours
  755 and 756 (KING -0.07 to 0.00, k0 0.33-0.45) the excess is about 0.2 and k0 0.104 is a quarter to a third of the
  background (full-sibling level); against the 2 May animals 732-737 (k0 0.19-0.28) it would read second-degree. I
  first read it as leaning second-degree on the second baseline; the independent reviewer used the same-day baseline
  and read first-degree, which I accept as the better comparison. Low-moderate confidence.

Recorded only (`record`, no cost): SAMEA113594757 and SAMEA113594762 (`uncertain`, leans weaker: k0 0.186 looks
sibling-like, but if 762 were a first-degree relative of 757 it would be one of 759 and 760 as well, and those links
are 0.066 and 0.087; KING 0.116 and het concordance 0.386 fit second-degree); SAMEA113594769 and SAMEA113594770
(`uncertain`, leans weaker: KING 0.089 against at most 0.015 for the other pairs of their homozygous deme, whose k0 is
uniformly 0.09-0.11); second-degree ties SAMEA113594689-SAMEA113594691 (KING 0.156, k0 about half the local level),
SAMEA113594792-SAMEA113594797 (0.119), SAMN37118824-SAMN37118832 (PGM36-PGM48, 0.121), SAMN37118883-SAMN37118885
(RO10-RO15, 0.119), SAMN49742223-SAMN49742226 (Columbus, KING 0.047 but k0 0.28 against 0.47-0.56 for the other
Columbus pairs: a young founder population); and the weaker links of the 757-763 family (757-758, 758-759, 758-760,
759-762, 759-763, 760-762, 760-763) and of 764/766/774.

**Extended family (DEC9).** 757, 758, 759, 760, 762 and 763 are one kin group among 20 animals collected on 4 May
(761 and the rest are unrelated to it). After one trio member is kept, three family members remain with
second-degree or weaker ties. Not thinned: the ties are few, the site is unknown, and POLICY 41 says background
kinship alone is insufficient. The independent reviewer agreed.

## Haploid-like review (DEC7)

Only SAMN36866735 (P3 site TK, the easternmost animal) has filtered F >= 0.90 (0.946). Checks: F is stable across
settings (raw 0.92, gq20 0.91, dp10 0.94, tv 0.95), so it is not depth dropout at 9.6x; it continues the gradient of
divergence from the Italian/Swiss core that the panel's ascertainment predicts (AQF 0.56, SLOVK 0.73, GRC 0.77,
PDT 0.83, NM 0.84, PEN 0.86, TK 0.95); homozygote measures are ordinary (hom_mixed 0.00034, c_hom 0.00027). It is
wild, has no relative or duplicate, and P3 treats it as a P. muralis lineage, so no divergent flag. Included by
selection.tsv; kinship inference for it is weak (very negative KING with everyone), but no relative is plausible in
this cohort.

## DNA quality

Fixed criteria: no failures (depth 9.2-81.6x, F_MISS 0.05-0.12). Reviewer calls: REV1's manual fails of SAMN10786390,
SAMN16078633 and SAMN53186228 name the reference or outgroup role, not a QC problem; REV3's "depth < 10x" flags on ten
samples are one counted flag each (below the bar); REV3's flag of SAMN16078633 names high depth. Accepted
king:duplicate and king:relative-first proposals are kinship matters (above).

Screen (all 312, primary panel, comparison groups): no damage signal (Ti/Tv of heterozygotes 2.1-2.3 in every group;
private-heterozygote counts are 0 for all samples because the QC VCF keeps only AF >= 0.01, so that test is
uninformative). Allele-balance measures follow two benign patterns: (1) low heterozygosity on this panel (divergent
lineages, the homozygous western Swiss demes) raises ab_shift and ab_mid_def because artefact heterozygotes are a
larger share of few true ones; the Swiss SAMEA113594702 and SAMEA113594705 stand out in their collection-date group
only because they belong genetically to the homozygous western demes, where their values are ordinary;
SAMEA113594775's high values come with the lowest Swiss depth (9x; 841 deep heterozygotes against 5,700-10,000);
(2) P4's NovaSeq/TruSeq samples have ab_mid_def about 0.13-0.16 against 0.06 for P1's HiSeq X samples at the same
depth, a project-wide difference, not an individual one.

- **SAMN36866735 (TK): pass with a DNA quality note (DEC7).** Allele-balance (ab_mid_def 0.39, tails 0.13/0.08) and
  heterozygote Ti/Tv (2.91) are the cohort extremes, but rest on about 100 deep and 530 total heterozygotes and track
  the divergence gradient (NM next). The independent reviewer agreed, noting that a concern is arguable because the
  extremes cannot be tested further on this panel.
- **SAMN37118921 (PE60): pass with a DNA quality note (DEC8).** ab_high_tail 0.051, shared_ab_out 0.098, c_hom 0.0037
  and hom_mixed 0.0010 against Tuscany medians 0.010, 0.035, 0.00047 and 0.00031. Five of six Peccoli samples sit at or
  above the Tuscany q90 on the same measures (a site or batch pattern, PE60 at its top); tails are symmetric;
  heterozygosity, F, Ti/Tv and missingness are ordinary; the directed shift has no single partner (gap 0.004). A
  mixture would predict more heterozygotes and a donor; neither is seen. Not a concern: standard allele-balance filters
  remove the skewed calls. The other Peccoli samples (SAMN37118920 PE54, SAMN37118922, SAMN37118923, SAMN37118924,
  SAMN37118925) pass without notes. The independent reviewer agreed and noted that low-level contamination of the
  batch is not excluded without read-level checks.

No region check was needed: no concern or judgement failure was assigned.

## Default cohort

312 sequenced; 304 pass (8 duplicate copies fail); all 304 are wild or wild (possible) and candidates (TK admitted by
selection.tsv); 299 selected after separating the relatives above (SAMEA113594757, SAMEA113594760, SAMEA113594773,
SAMEA113594774 and SAMN49742218 left out). No genome individual of the mapped assembly is on the sheet (rPodMur119's
BioSample SAMEA115336776 is not sequenced here); SAMN10786390 and SAMN16078633 are reference individuals of other
assemblies and stay candidates. Limitations: the Swiss animals have no locality and unknown sampling design; the
Ohio animals are an introduced, inbred population; several groups are single-site samples of one sampling event.

## Populations (DEC11)

Seven populations (populations.tsv). P1's lineage assignment gives the central Italian (Rome to Tuscany, 99 with the
SMA genome male) and Southern Alps (Liguria and Piedmont, 49) populations; they separate on report PC2 and P1
describes a hybrid zone between them (San Terenzo, labelled Hybrid, and the introgressed Levanto population sit with
the SA animals). P4 gives the Ohio introduced population (Cincinnati 2007 and 2022 with Columbus 2021: one
introduction from Garda, a separate cluster on PC3) and the Garda source sample. The Swiss animals have no locality,
so three clusters are assigned from genetics alone: western lineage (54, a continuous gradient of homozygosity
treated as one group), Italian lineage (16, near but not merged with the Italian populations since their Swiss
origin is unknown) and Alpine (18, collected 28 April). 26 admixed Swiss animals and the single-site lineage animals
of P2/P3 stay unassigned.

## Independent review

A Fable reviewer read the evidence and rules before my answers (calls above note its reading). Agreements: same
genome for all six sets and the representatives (it would keep SAMN18354891 for M151, overlooking the F_MISS
difference); first-degree pairs 773-778, Cincinnati 218-219 and the 757/759/760 trio; 757-762 and 769-770 lean
weaker; second-degree ties; no thinning of the 757-763 family; Swiss `wild (possible)`; TK and PE60 pass with notes
and TK included. Disagreements: 764-774 (it read first-degree; I changed my call to its reading, above) and the
records label of the RO-labelled AS18 copy (open as DEC10).

## Sign-off

- 2026-12-21, v2-b3, fresh review under SPEC 0.2; baseline commit d429668 (POLICY rulings to 55).
- Sources checked: all seven BioProjects (NCBI XML, ENA run reports, Europe PMC accession searches); papers P1-P6
  read in full with supplements, P1's Zenodo dataset D1 (per-individual population codes and site coordinates).
  Gaps: PRJEB63068 (114 Swiss animals) has no paper, locality or sampling description; Uller et al. 2026 Science
  (10.1126/science.adx3708) not obtained (bot check), not needed for any decision; P6 Table S1 not obtained, not
  needed (the outgroup's record gives its locality); P3 site KOP has conflicting latitudes.
- Independent check: Fable reviewer on duplicates, relatives, Swiss sample type, the haploid-like TK animal and PE60
  (section "Independent review"); one disagreement adopted (764-774), one left open (DEC10).
- Counts: sequenced 312; QC pass 304; passing wild (wild or wild (possible)) 304; candidates 304; selected 299.
- Open decisions: DEC10 (records label of the RO-labelled AS18 copy; interim compatible, keep SAMN37118866).
- Validation: 0 errors, 0 warnings. Material notes: 114 Swiss animals typed wild (possible) with country-only
  provenance; 8 animals whose Z/W depth disagrees with recorded sex (labels kept).
- Generated report inspected (report.html: counts, collections, decisions, QC, PCA, map, heterozygosity and
  relatedness figures, notes for reanalysis) and papers.md.
