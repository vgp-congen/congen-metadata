# Gadus morhua: judgement calls

Fresh review under SPEC 0.2, 2026-12-21, agent v2-b1. 473 sheet fish in seven BioProjects, one run each, all
ordinary whole-genome libraries; no pools, no non-WGS data, no other species. Sources and per-sample matches are in
`papers_notes.md`; decisions in `decisions.tsv` (DEC1-DEC10, all settled, none open).

## Sample type and origin

### Wild collections (paper basis)

Every wild fish is typed `wild` by `paper`: each study describes sampling natural populations at sea or on the
coast (survey or commercial catch, fyke-net or line fishing, juvenile surveys), and every sheet fish matches a
paper row by specimen ID or by record field and read count (`papers_notes.md`). No source suggests release,
escape, hatchery or farm origin, so there is no credible competing origin.

- **PRJNA663624 (P1, 154 fish).** P1 analyses 68 + 71 = 139 fish after a PCA/admixture screen; the sheet holds 154
  (75 south/south-east, 79 Þistilfjörður). The 15 extra fish cannot be identified (no per-fish table) but come from
  the same tissue collection, survey programme, BioProject and sequencing batches, so the same origin applies. The
  locality comes from the BioSample `breed` field (used for place) confirmed by P1.
- **PRJEB83307 (P5).** The BioSample `organism` "Gadus morhua 'NCC'" / "'NEAC'" is the focal species with a quoted
  stock label (the `ecotype` field gives the same), not another taxon; kept as the note `recorded ecotype: ...`.
  Five LOF1106 fish have opposite sexes in the BioSample and P5's workbook (attention only; sex is not used).

### National cod breeding programme, PRJEB12803 (DEC8)

All 104 fish are `bred line` (`paper`): the BioProject description and P3 say they are fish of the National cod
breeding programme (Nofima, Tromsø), year classes 2005-2006, "the second generation of cod produced in captivity".
An aquaculture breeding nucleus is a bred line however recent (SPEC 6.1). The 43 `_CROSS` fish are offspring of
deliberate NEAC x NCC crosses inside the programme, so they carry `flag: NEAC x NCC cross (breeding programme)`
(SPEC 6.1.2 rule 1; all parents are programme fish, so the type stays `bred line`); `_NEAC` and `_NCC` fish carry a
note of their stock origin. Provenance is the country only: the base-population founders were "sampled from
different geographical areas along the Norwegian coast", so no single site, but Norway is shared. Sample_1
(SAMEA3878038, 2016 submission, no group suffix) is a different fish from Sample_1_NEAC (SAMEA104694532): filtered
KING -0.017 (DEC10). The independent reviewer agreed with the type and the cross flag.

## Provenance

- Site coordinates come from the papers' site tables where the sample's site code identifies the row: P4 Table S1
  for TVE, AVE, NOR and ORE (ORE given as "ca." and noted as approximate), P7 Supplementary Table 1 for LIL and RIS.
  PRJEB43149 fish carry their own record coordinates (matching P8 Supplementary Table 4).
- **Event-site coordinates from P8 (DEC9).** P8 Supplementary Table 4 gives one point per sampling event for
  specimens of the CEES series: TWI1307 (Twillingate, July 2013) 49.68, -54.80; LOF1106 (Lofoten, June 2011) 68.07,
  13.69; LOF1103 (Lofoten, March 2011) 68.07, 13.58. Four P8 TWI1307 specimens are sheet fish (same IDs with Z for 0
  and identical read counts), and the event code (site + year-month) ties the other fish to the same event, so the
  point is the event's site: used with basis `paper` and a location note for the 17 TWI1307 fish (PRJEB41431), the
  12 LOF1106 fish and LOF1103016 (PRJEB83307). LOF1403, LOF1408 and GOM0907 events have no published point and keep
  the place only.
- Iceland localities have no coordinates (P1 maps them but gives no table).

## BioProject attribution: PRJEB12803

The BioProject links P2 (Kirubakaran et al. 2016) and carries its title, and its description reads as P2's methods
(104 fish, TruSeq, 2 x 100 bp, ~10x). P2 itself could not be obtained (bot check), so `source_paper = P2` with
`link = bioproject_link` rests on the BioProject's own link and description. P3 (2019, same group) names the
project for 102 of the fish and lists them with sex, and describes sequencing with partly different details
(HiSeq 2500); it is cited as corroboration, not as the source. P2 is listed for a human; it would also give the
per-fish breeding history.

## Kinship panel (DEC1)

Chromosomes 1-23 are LR633943.1-LR633965.1 (NCBI sequence report). Cod is XX/XY with a 9 kb male-specific region
on chromosome 11 (P3), so chromosome 11 is kept out of the primary panel as the (homomorphic) sex chromosome.
Chromosomes 1, 2, 7 and 12 carry the large supergene inversions that differ between migratory and stationary
ecotypes (P5, P8); the source studies drop them for structure analyses (P4, P6). They are left unassigned
(whole-panel only) so that inversion genotypes do not drive kinship, heterozygosity or the report PCA. Primary
panel: 18 chromosomes, 69,824 filtered sites of 76,220. No sequence warnings. The reference specimen (fGadMor1) is
not on the sheet, and no sheet fish has the near-zero homozygous-ALT rate of a genome individual (lowest
filtered_hom_alt_rate 0.043); P8's remark that LOF1103Z24 has "a genome similar to the gadMor2 genome" concerns
the older assembly, and LOF1103Z24's rate is ordinary.

## DNA quality (DEC3-DEC7)

### Comparisons used

The group and per-chromosome numbers below are reproduced by
`investigations/batch_artefact.py` (reads `kinship/` tables only; run from the folder root).


Comparison groups are study x locality/batch (`kinship/comparison_groups.tsv`, 11 groups). The key comparison is
within P1: the 79 Þistilfjörður fish (Bauer Core libraries with Kapa HyperPrep Plus, NovaSeq S4 at the Broad) and
the 75 south-coast fish (Omega Bioservices, HiSeq 4000/X Ten), same survey programme and country. All other groups
are ordinary and agree with each other (filtered F about 0.06-0.13, ab_shift about 0.03-0.05). The damage screen
shows nothing: Ti/Tv among skewed heterozygotes 1.02-1.10 in every group, and transversion-only F equals filtered F
(Þistilfjörður -0.152 vs -0.147), so transitions are not the source of any excess.

### The Þistilfjörður batch: fail by judgement (DEC3)

Observation. Every one of the 79 fish has filtered F -0.234 to -0.078, against +0.047 to +0.142 for the 75
south-coast fish; heterozygote rate 0.129 vs 0.104; ab_shift 0.153-0.234 and low allele-fraction tail 0.16-0.25,
against at most 0.125 and 0.14 in any other group; other-allele reads at homozygotes rise with cohort allele
frequency (c_hom median 0.011 vs 0.003); homozygous-ALT rate is lower (0.047 vs 0.058). Depth-matched, the gap
persists: at 8-9.5x filtered F -0.167 vs +0.118, at 11-14x -0.127 vs +0.109. Pairwise, filtered KING among the 79 fish
has median 0.126 (2,996 of 3,081 pairs above 0.10; unchanged at dp6, dp10 and transversions only: 0.134, 0.131,
0.126), against -0.022 within the south-coast fish and about -0.02 within other wild groups; KING to the
south-coast fish is about 0 (0.007). Pipeline PLINK F was already below -0.1 for 66 fish and both pipeline reviewers
accepted the tool's het_f<-0.1 flags (flags only, so the rules do not fail them).

Predictions and checks. (1) A single region: every one of the 18 primary chromosomes (and the excluded ones) shows a
~25% higher raw heterozygote rate and a higher share of allele-imbalanced heterozygotes (0.61-0.64 vs 0.46-0.51), so
the signal is genome-wide. (2) Biology: a more diverse or admixed population would give balanced heterozygotes and
ordinary KING; the south-coast sample of the same study is ordinary, and population structure cannot raise KING among
unrelated fish while lowering IBS0. (3) Depth: other 9-10x groups are ordinary and the gap holds depth-matched.
(4) Kinship: 79 survey-caught spawners cannot all be second-degree relatives. (5) The pattern is shared: fish from
other studies with milder allele-balance distortion (RIS_27, RIS_28, TVE1105170101, LOF1408003, Sample_494_NEAC)
show raised KING to this batch in proportion to their distortion, which fits shared spurious heterozygotes at a
common set of sites. The most likely mechanism is DNA or reads from other cod mixed into the libraries, but this is
not proven and is not published as the cause.

Decision. The current genotypes have batch-wide excess heterozygosity with widespread allele-balance distortion that
survives the standard filters and makes heterozygosity, allele frequencies and kinship unreliable; no further check
would make these calls usable (only new calls could). That meets the failure standard (compelling, widespread,
material distortion after checking regional, biological and technical alternatives), so all 79 fail by judgement;
pass with concern fits less well because the remaining question is the cause, not usability. No fish in the batch
is distinguishable as unaffected (the least affected still have ab_shift >= 0.153 and filtered F <= -0.08). 3819Ice
(SAMN16170909) has pipeline PLINK F -0.66, which the recomputation does not reproduce (raw F -0.095, filtered F
-0.081); it fails with the batch, not as an extreme case. Effect: Iceland's north-east locality leaves the default
subset; P1's own analyses used genotype likelihoods and are not judged here.

The 79 fish: SAMN16170834 (122855Ice), SAMN16170835 (122858Ice), SAMN16170836 (122860Ice), SAMN16170837 (122862Ice), SAMN16170838 (122865Ice), SAMN16170839 (122867Ice), SAMN16170842 (122872Ice), SAMN16170843 (122874Ice), SAMN16170844 (122875Ice), SAMN16170845 (122877Ice), SAMN16170846 (122879Ice), SAMN16170847 (122881Ice), SAMN16170848 (122882Ice), SAMN16170849 (122883Ice), SAMN16170850 (122886Ice), SAMN16170851 (122887Ice), SAMN16170852 (122889Ice), SAMN16170853 (122892Ice), SAMN16170854 (122894Ice), SAMN16170855 (122896Ice), SAMN16170856 (122902Ice), SAMN16170858 (122907Ice), SAMN16170859 (122908Ice), SAMN16170860 (122913Ice), SAMN16170861 (122914Ice), SAMN16170862 (122915Ice), SAMN16170863 (122916Ice), SAMN16170864 (122920Ice), SAMN16170865 (122922Ice), SAMN16170866 (122923Ice), SAMN16170867 (122924Ice), SAMN16170868 (126562Ice), SAMN16170869 (126564Ice), SAMN16170870 (126566Ice), SAMN16170871 (126572Ice), SAMN16170872 (126582Ice), SAMN16170873 (126583Ice), SAMN16170874 (126584Ice), SAMN16170875 (126586Ice), SAMN16170876 (126587Ice), SAMN16170877 (126588Ice), SAMN16170878 (126591Ice), SAMN16170879 (126593Ice), SAMN16170880 (126598Ice), SAMN16170881 (126601Ice), SAMN16170882 (126604Ice), SAMN16170883 (126611Ice), SAMN16170884 (126624Ice), SAMN16170885 (126625Ice), SAMN16170886 (126626Ice), SAMN16170887 (126628Ice), SAMN16170888 (126629Ice), SAMN16170889 (126631Ice), SAMN16170890 (126635Ice), SAMN16170892 (126641Ice), SAMN16170893 (3781Ice), SAMN16170894 (3782Ice), SAMN16170895 (3783Ice), SAMN16170896 (3784Ice), SAMN16170897 (3785Ice), SAMN16170898 (3788Ice), SAMN16170899 (3796Ice), SAMN16170900 (3800Ice), SAMN16170901 (3804Ice), SAMN16170902 (3806Ice), SAMN16170905 (3810Ice), SAMN16170906 (3813Ice), SAMN16170907 (3815Ice), SAMN16170908 (3816Ice), SAMN16170909 (3819Ice), SAMN16170910 (3821Ice), SAMN16170911 (3822Ice), SAMN16170913 (3826Ice), SAMN16170914 (3827Ice), SAMN16170915 (3831Ice), SAMN16170916 (3832Ice), SAMN16170917 (3839Ice), SAMN16170919 (3844Ice), SAMN16170921 (3848Ice).

### RIS_27 (SAMN17207308): fail by judgement (DEC4)

A Risør juvenile (P7, Norwegian Sequencing Centre) with 35% more heterozygotes than its 17 ordinary group peers on
jointly called sites (het_ratio 1.345), filtered F -0.240 (group 0.03-0.10), ab_shift 0.206, low tail 0.193, on every
primary chromosome, and KING 0.130 to the Þistilfjörður fish of another lab (0.035 to its own group). Its distortion
is as large as the failed batch's, so it fails on the same standard. The other 17 Skagerrak juveniles are ordinary.

### Pass with concern: RIS_28 (SAMN17207307), TVE1105170101 (SAMEA4984633) and GOM0907020 (SAMEA117628968) (DEC5, DEC6)

- RIS_28 and TVE1105170101 show the same signature at about half strength: het_ratio 1.148 and 1.142, ab_shift 0.133
  and 0.125 (peers about 0.04), raised c_hom (0.009, 0.012), excess on every chromosome, KING 0.07-0.09 to the failed
  batch. Filtered heterozygosity is less distorted (filtered F -0.063 and -0.031 vs group medians 0.068 and 0.087),
  so a read-level check of allele fractions at confidently homozygous sites (SPEC 3.1) could settle use. Concern,
  out of the default subset.
- GOM0907020: 60% proper pairs (other Gulf of Maine fish about 93%), median genotype depth 4 at a reported mean
  depth of 9.2, 6,845 filtered genotypes against about 45,000 for peers, and F that moves with the filter (0.18
  filtered). The thin, unevenly supported calls make ordinary comparisons unreliable without a check of read
  pairing and insert sizes; P5 retained 14 of its 15 GOM fish (which one was dropped is not stated). Concern rather
  than fail because the genotypes that are called look ordinary in allele balance at depth.

### DNA quality notes (DEC7) and plain passes

Sample_494_NEAC (SAMEA104694560), LOF1408003 (SAMEA117628929), TWI1307007 (SAMEA7588001) and 3080Ice (SAMN16170974)
have an allele-balance shift about twice their group (0.07-0.10) with heterozygote counts within 10% of peers and
filtered F inside the group range: pass with the note "mild excess of allele-imbalanced heterozygotes relative to
peers, heterozygosity ordinary after filters". TWI1307007 is the closest to a concern and drives the Newfoundland
group's highest KING values, which are read as artefact. Sample_164_NEAC (SAMEA104694531) is markedly homozygous
(filtered F 0.22, het_ratio 0.83) at 19x with ordinary allele balance: a biological pattern in a bred fish
(inbreeding), a plain pass; its negative KING row is a consequence. Low-depth south-coast fish with wider allele-
balance tails (3525Ice, 3284Ice, 8.2x) sit at the end of the depth continuum with ordinary heterozygosity: no action.

## Kinship calibration (DEC2)

- **Breeding programme (bred line).** Filtered KING has a distinct first-degree mode at 0.20-0.34 with IBS0
  0.0014-0.0055 (opposite homozygotes 78-273 of ~50,000 sites, against ~800 for unrelated programme pairs) and
  heterozygote concordance 0.50-0.70, stable at dp10 and transversions only; a dip at 0.16-0.20; a second-degree tail
  at 0.10-0.16 (IBS0 0.005-0.009); and a broad background at 0.04-0.10 typical of a closed breeding population. Calls:
  73 `close relative` (separate), 4 `uncertain` at 0.16-0.20 leaning first-degree (separate; Sample_152_NEAC x
  Sample_164_NEAC at 0.179 leans first-degree because Sample_164's homozygosity lowers its KING-robust values), 39
  `more distant relative` (record), the rest background. Most first-degree pairs are within one label (CROSS x
  CROSS, NEAC x NEAC), consistent with full-sib families. These restrictions affect only the PCA fit, not the default
  subset (bred line).
- **Wild fish.** No relatives. Clean wild groups reach at most about 0.03 (Tvedestrand 0.032, Lofoten coastal 0.032,
  south Iceland 0.022, Gulf of Maine 0.009); every wild pair above 0.05 involves a fish with allele-balance
  distortion (RIS_27, RIS_28, TVE1105170101, LOF1408003, TWI1307007) or is between such fish from different
  localities and studies, so these are artefacts (`unrelated or distant`). The Newfoundland group's median KING
  (0.023) rises with its members' allele-balance shift; its highest pair (0.089) is far below the first-degree mode.
  Western Atlantic groups read lower against eastern fish because of structure.
- **Þistilfjörður batch.** Not assessable: the uniform 0.126 is the batch artefact, and real relatives could be
  hidden under it. Lead pairs inside the batch are `uncertain` (leaning unrelated, no restriction); all fail QC.
- **Whole rows.** Shifted rows: the Þistilfjörður batch (up), GOM0907020 (down, low genotype depth), Sample_164_NEAC
  (down, homozygosity). No same-genome pair anywhere (maximum filtered KING 0.336). The whole panel gives the same
  picture.

## Default subset

`derive.py` selects all 286 candidates: QC-passing wild fish (289) less the three DNA quality concerns; no
`separate` link joins two wild candidates, and no fish has filtered F >= 0.90. Coverage: Northeast Atlantic 253
(south Iceland 75, Tvedestrand 65, Lofoten coastal and strays 37, North Sea/Averøya/Øresund 32, Lofoten 2014 March 20,
Skagerrak juveniles 17, P8 specimens 7) and Northwest Atlantic 33 (Newfoundland 17, Gulf of Maine 14 without
GOM0907020, Labrador 2). Limitations: Iceland's north-east locality is absent (failed batch); four retained fish
carry DNA quality notes; the Newfoundland fish share a mild allele-balance shift that slightly inflates their
pairwise KING; ecotype (NEAC vs NCC) and fjord/North Sea/Baltic types are mixed inside the Lofoten and Tvedestrand
collections (notes and P4/P5 tables).

## Populations

Two broad populations (POLICY 42): Northwest Atlantic (34 wild fish) and Northeast Atlantic (335 wild fish, the 79
failed Þistilfjörður fish included by locality). The primary split is published (P8; P5 ADMIXTURE) and is PC1
(3.7%) of the report PCA. Within the east, PC2 (1.0%) is a gradient from Iceland and Lofoten migratory cod to
Skagerrak coastal and fjord cod, with mixed types inside Tvedestrand (P4) and ecotypes that differ mainly at the
excluded inversions; under POLICY 42 a gradient stays one group, and the evidence column describes the structure
analysts may want to split on. Bred-line fish are left unassigned.

## Report PCA

19,883 sites at >= 5 kb spacing on the primary panel. 346 fish fitted (wild and bred), 44 breeding-programme fish
projected as relatives, 80 failures and 3 concerns excluded. PC1 3.7% (west vs east), PC2 1.0% (east gradient), PC3
0.8% and PC4 0.5% pick out breeding-programme families. The Gulf of Maine, Newfoundland and two Labrador fish
overlap on PC1-PC4.

## Independent review (Fable)

A Fable reviewer read the rules first, then the evidence tables and the underlying kinship and pipeline files,
without my answers. Its readings: (1) Þistilfjörður batch: fail by judgement, whole batch, moderate-high
confidence, no member distinguishable as unaffected, wording without a cause; (2) RIS_27 fail; RIS_28 and
TVE1105170101 pass with concern with a read-level allele-fraction check; GOM0907020 pass with concern (it also
suggested considering `flag: insufficient kinship information`); (3) Sample_494_NEAC, LOF1408003, TWI1307007,
3080Ice pass with a DNA quality note; Sample_164_NEAC a plain pass, its homozygosity biological; (4) PRJEB12803
`bred line` with a cross flag on the NEAC x NCC offspring; (5) the breeding-programme calibration as used, no wild
relatives, Þistilfjörður pairs not assessable. All calls follow these readings. One difference: GOM0907020 does not
get the insufficient-kinship flag, because it still has about 5,000 joint sites per pair (1,409-6,631), enough to exclude a
first-degree relative, and it is already out of the default subset as a concern.

## Sign-off

**Review.** 2026-12-21, v2-b1, baseline commit `d429668`, SPEC 0.2 (POLICY rulings 1-55).

### Sources checked

- **Papers read in full, with supplements:** P1 Árnason et al. 2023 (eLife); P3 Kirubakaran et al. 2019 (Sci Rep,
  Supplementary File 8); P4 Barth et al. 2019 (Tables S1-S2); P5 Helmerson et al. 2025 (SM, Figshare data and
  coverage workbooks); P6 Pinsky et al. 2021 (SI Tables S1-S2); P7 Sodeland et al. 2022 (SI Table 1); P8 Matschiner
  et al. 2022 (Supplementary Tables 4 and 18).
- **Records:** ENA run reports for all seven projects and sibling PRJEB80359 [D1] (every sheet run maps to its
  BioSample); NCBI BioProject XML [D2]; the gadMor3 sequence report. Per-sample volumes match P6 Table S2 (37/37),
  P8 Supplementary Table 4 (8/8) and P5's coverage workbook.
- **Searches:** Europe PMC by project, study, run and BioSample accession, title searches, Crossref, bioRxiv,
  Figshare, Zenodo, Dryad (listed in `bioprojects.tsv`).

### Remaining gaps

- **P2 (Kirubakaran et al. 2016, Mol Ecol, 10.1111/mec.13592) not obtained** (Wiley bot check). It is the linked
  source of PRJEB12803; it would confirm the data statement and give the breeding history of the 104 fish. No call
  depends on it (bred line rests on the BioProject and P3).
- Dryad datasets of P4 and P7 not obtained (token required); not needed.
- PRJNA663624: 15 sheet fish are not in P1's analysed 139 and cannot be identified individually.
- The cause of the Þistilfjörður batch artefact is unresolved (not needed for the failure).

### Independent check

Fable reviewer on the DNA quality failures and concerns, the breeding-programme type and cross flag, and the
kinship calibration (section above): agreed with every call; one suggestion (insufficient-kinship flag for
GOM0907020) not adopted, with the reason given. No outstanding review need beyond the human acceptance.

### Counts

Sequenced 473; QC pass 393 (80 fail: 79 Þistilfjörður batch, RIS_27, all by judgement); passing wild 289; candidates
286 (3 DNA quality concerns withheld); selected 286 (Northeast Atlantic 253, Northwest Atlantic 33). Bred line 104
(all pass QC, not candidates).

### Result

Open decisions: none (DEC1-DEC10 settled). `validate.py`: 0 errors, 0 warnings. I inspected the generated
`report.html` (usable-count cascade 473 → 473 → 393 → 289 → 286 → 286, decisions, QC failure groups, flags, notes
for reanalysis, map, PCA, heterozygosity and relatedness figures) and `papers.md`.
