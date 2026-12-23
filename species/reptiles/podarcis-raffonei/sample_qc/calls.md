# Podarcis raffonei: judgement calls

Fresh review under SPEC 0.2 by v2-a4, 2026-12-20, from the sources only. 21 sheet samples, all individual Illumina
WGS of wild Aeolian wall lizards from two islets: La Canna (10, PRJNA1089471) and Strombolicchio (10 in PRJNA1089471,
1 in PRJNA715201). Every sample passes the rule QC criteria. Decision IDs refer to `decisions.tsv`; source keys to
`sources.tsv`; reading notes are in `papers_notes.md`.

Label key used below: LC01-LC13 = SAMN40540456-SAMN40540465 (LC01 456, LC02 457, LC03 458, LC04 459, LC07 460,
LC08 461, LC10 462, LC11 463, LC12 464, LC13 465); ST01-ST05 = SAMN40540466-SAMN40540470; DB25900 = SAMN40540471,
DB26046 = SAMN40540472, DB26056 = SAMN40540473, DB26087 = SAMN40540474, DB26109 = SAMN40540475; DB26218 = SAMN18355762.

## Sources and BioProjects

Both BioProjects have a direct data statement (`link = data_availability`); no inferred paper links.

- PRJNA1089471 → P1 (Gabrielli et al. 2026, Heredity): "Raw sequencing data are available under NCBI BioProject
  PRJNA1089471." P1 Table S1 names all 20 sheet animals. The project's other 12 runs are the study's Sicilian and
  Italian wall lizards (not on the sheet).
- PRJNA715201 → P2 (Yang et al. 2021, Nat Commun): data statement names PRJNA715201 and Supplementary Table 1 lists
  "DB26218 Podarcis raffonei 38.82 15.25". P4 (MBE 2022) also names the project but does not contain this animal;
  P1 reuses it.
- Missing: P5, the reference-genome paper (bot check). Only its abstract was read. It matters only for the
  chromosome panel, where the NCBI sequence report (D1) already names Z and W. No sample decision depends on it.

## Sample type: all wild (DEC1)

P1 describes field sampling of two natural islet populations with release after tail clipping, and every sheet ID
appears in its Table S1. P3 describes the 31 July 2020 La Canna capture (noose, photographs, tail tip, release at the
capture point), matching the LC collection dates. DB26218 is a field specimen with a Strombolicchio coordinate in P2
and is identified as the Strombolicchio genome by P1. No source mentions a captive stock for any of these animals, and
no plausible competing origin was found. `type_basis = paper` throughout. Confidence high.

## Provenance

### La Canna coordinates (DEC2; SAMN40540456-SAMN40540465)

The BioSamples and P1 Table S1 give La Canna as 38.345613, 14.311661. P1 Methods gives the site as
38°34’56.13”N 14°31’16.61”E = 38.5823, 14.5213. The decimals are exactly the DMS digits with the separators removed
(38|34|56.13, 14|31|16.61), and as decimals they would put the site about 32 km south-west of the DMS point, whereas
P1 Fig. 1 describes the stack as 1.6 km from Filicudi. The published DMS point is used with `location_basis = paper`
(it is the paper's own statement of where these ten animals were sampled; nothing is inferred beyond reading it), and
the record values are cited and flagged in `attention`. The Strombolicchio record decimals (38.817154, 15.251854)
agree with P1's DMS (38.8172, 15.2519) and are kept with `location_basis = record`. Confidence high.

### DB26218 (DEC3; SAMN18355762)

The BioSample has no geographic field (ecotype "wild" only). P2 Supplementary Table 1 gives 38.82, 15.25, and P1
calls this genome "one Aeolian wall lizard from Strombolicchio" and lists its run in the ST population (Table S5).
Place "Italy: Stromboli, Strombolicchio islet", coordinates 38.8200, 15.2500 as published to two decimals
(`location_basis = paper`). Genetically it groups with Strombolicchio (positive KING with all ST animals). Confidence
high.

### Reference specimen

The mapped assembly comes from rPodRaf1 (SAMN28455423, voucher LC15, a La Canna female whose record also says
"Italy: Stromboli Island"). LC15 is not on the sheet and no sheet record names it, so no sample gets a `genome sample`
note. The reference's own location conflict affects no row.

## Data type and pooling

Each sheet sample has one run, one library named for the animal. P1: PCR-free libraries, NovaSeq 6000, one tail tip
per individual. P2: short-insert libraries on HiSeq X. No pooling, linked reads or mate pairs anywhere. `pool_seq = no`,
`data_type = WGS`, basis paper. The diagnostic cohort is all 21 (`kinship/excluded.tsv` empty).

## Chromosome panel

Primary panel: the 18 autosomes CM049750.1-CM049767.1 (D1 sequence report chr 1-18), `mode = autosomal`. Z
(CM049769.1) and W (CM049768.1) are analysed separately; no mitochondrial sequence in the assembly. Lacertids are ZW;
P5's abstract says the assembly includes Z and W, and P1 also restricts to the 18 autosomes. Z/W depth behaves as
expected for recorded sex in 20 of 21 animals (females Z about 0.5 relative depth with W present; males Z about 1.0
with few W reads). Exceptions: LC02 (below) and DB26218 (sex "not determined", male-like pattern). Z "heterozygote"
rates are similar in both sexes (7-12%), so most Z heterozygotes in this panel are gametolog or mapping artefacts;
Z is not used for any decision.

## DNA quality (POLICY 23)

### Species-wide observations (no sample action)

- **La Canna** pipeline F 0.956-0.960 and filtered F 0.992-0.995 reflect the population's biology, not dropout:
  depth 12.7-27.9×, and P1 reports FROH about 0.98 and one polymorphic site per 300 kb. The 70-180 heterozygotes per
  La Canna animal in the panel are mostly artefacts (84-90% allele-imbalanced, Ti/Tv 0.22-0.30).
- **Strombolicchio** pipeline F (0.67-0.76) is measured against frequencies pooled over two highly differentiated
  islets. With a Strombolicchio-only background (`kinship.py --background`, 78,812 sites) filtered F is −0.14 to 0.13
  for ten animals and −0.49 for ST03.
- **Allele balance**: every Strombolicchio animal shows a large raw-heterozygote allele-balance shift (0.13-0.33) and
  `ab_mid_def` 0.20-0.33, highest in the four ~10× 2020 samples. This is a species-wide pattern: in populations this
  homozygous, artefact heterozygotes are a large share of all heterozygote calls. It is read as a population and depth
  effect, not a sample problem. The La Canna samples have too few heterozygotes for a shift.
- **Mixture check**: in `hom_bins.tsv` bin 9 (cohort other-allele frequency ~0.475, mostly sites fixed for different
  alleles on the two islets; 27,000-49,000 homozygotes per Strombolicchio animal) the other-allele read fraction is
  0.0008-0.0013 in every Strombolicchio animal. This rules out cross-islet contamination at any level that could
  create heterozygote calls. No sample has a positive `c_hom`.
- **Damage**: no excess C>T among private or skewed heterozygotes in any animal relative to peers (ST03 is raised in
  every class; see below).
- **Chromosome 10**: five Strombolicchio animals (DB26218, ST02, ST03, DB26056, DB26087) have a raw heterozygote rate
  of about 0.24 on CM049759.1 against 0.08-0.10 in the other six. Depth there is ordinary (0.88-1.0 relative) and the
  mean ALT fraction is more balanced (0.44-0.45), so this looks like a genuinely heterozygous haplotype (for example
  an inversion or old introgressed segment), not a duplication. It is regional biology. It inflates KING among
  carriers (see Kinship) and does not reflect on any sample.

### SAMN40540468 (ST03): pass with concern (DEC7)

**Observation.** ST03 (9.71×, F_MISS 0.107, the lowest-depth sample) departs from its Strombolicchio peers on several
measures:
- **Heterozygosity.** The filtered heterozygote rate is 0.101 against a Strombolicchio median of 0.069 (+4.9 scaled
  MAD) and 0.069-0.076 in its ~10× peers ST01, ST04 and ST05. Against those three peers the excess holds at every
  filter setting: raw 12.9% vs 9.7-11.0%, dp10_gq20 9.8% vs 7.1-7.6%, strict 8.1% vs 6.0-6.3%, transversions only
  10.3% vs 6.8-7.9%. Filtered F
  against the Strombolicchio background is −0.49.
- **Private heterozygotes.** It has 663 raw private heterozygotes, against 146-269 in Strombolicchio peers other
  than ST04 (434). Of these, 90% are allele-imbalanced. They are spread over all six substitution classes (C>A 83,
  C>G 66, C>T 152, T>A 81, T>C 170, T>G 111, against roughly 25-50, 10-20, 45-70, 15-25, 30-50 and 35-65 in
  high-depth peers).
- **Supporting measures.** `vis_homref` is 0.045 (Strombolicchio median 0.027) and `hom_mixed` 0.0024 (median
  0.0014).

**Prediction tested and checks made.**
1. **One region?** Chromosome 10 is ST03's most heterozygous chromosome, but it is shared by four other animals. The
   regional check (`kinship.py --check-region CM049759.1 --focus SAMN40540468`) brings ST03's filtered heterozygote
   rate from 0.1014 to 0.0911 (Strombolicchio median 0.0691 → 0.0663) and filtered F from 0.768 to 0.791 (median
   0.849). The excess persists genome-wide. Per-chromosome raw rates exceed ST05's by 1.0-1.5× on most autosomes.
2. **Mixture from the other islet?** Ruled out by the bin-9 check above: ST03 0.0013 against peers 0.0008-0.0012, and
   `c_hom` −0.0027, the most negative. Mixture with a Strombolicchio animal would not create private alleles. A
   contaminant from another species should have raised bin-9 other-allele reads at roughly half of the
   islet-differentiating sites, and it did not.
3. **Artefact-prone regions?** This is a targeted check under SPEC 3.1 (POLICY 37):
   - Provisional call: pass with concern. Competing explanation: the excess lies in regions the pipeline itself marks
     as not callable, in which case the call would become a plain pass.
   - Data: GenomeArk `callable_sites/callable_sites.bed` for GCA_027172205.1 (D5; 8,620,412 bytes, md5
     91092d128aea7b57c2c4f60eb351d62d; cohort coverage 8-35× plus mappability), held in temporary storage only.
   - Method: 91.1% of the 97,094 primary QC SNPs lie inside the mask. On the primary autosomes I recomputed genotype
     calls under an approximation of the filtered setting (GQ ≥ 20, DP 8 to 3× sample median, heterozygote AB
     0.2-0.8, no site filters), split inside and outside the mask.
   - Result: inside the mask ST03's heterozygote rate is 0.1088 (38,366 calls), against ST01 0.0712, ST04 0.0826,
     ST05 0.0733, ST02 0.0623 and DB samples 0.060-0.075. Private heterozygotes inside the mask are 634, against
     112-206 except ST04 (385).
   - Effect: the excess is inside callable regions, so the concern stands. Limitation: approximate filters, and only
     thinned QC SNPs.
4. **Where are the private heterozygotes?** Under the same approximate filter there are 653 private heterozygotes
   with AB 0.2-0.8. They are spread over all 18 autosomes roughly in proportion to size, with no 10-Mb bin above 12.
   Median ALT fraction is 0.25 and Ti/Tv 1.01, against ST01 174 (Ti/Tv 0.57), ST05 215 (0.76) and ST04 397 (0.61).
   That rules out an introgressed block. The spectrum is neither deamination nor clean real variation.
5. **The source study's own calls.** P1 Table S5 (coding sites, a different caller and stricter filters, with repeats
   and high-heterozygosity regions removed) shows ST03 with an ordinary heterozygote count (836 synonymous, ST range
   715-1,018) but fewer called homozygous sites (36,725 vs about 40,000-41,300). P1 also dropped ST03 and ST04 from
   one ROHan analysis because the chains "did not reach convergence".

**Decision.** Pass with concern.
- *Why not fail by judgement:* about 84% of ST03's heterozygotes behave like its peers' (Ti/Tv 1.91, median AB 0.46
  at sites shared with other animals, per the independent reviewer's split). No mixture is shown. The authors'
  filtered coding-site calls look ordinary. So "ordinary use would be unreliable" is not established, and the cause
  is unknown.
- *Why not a plain pass:* a fivefold excess of private, low-fraction heterozygotes, together with a genome-wide
  heterozygosity excess inside callable regions, is a credible risk. It matters for the analyses these data were
  produced for: individual heterozygosity, ROH, singleton and load counts in a species whose true heterozygosity is
  about 1e-4.
- *Next check that could change use:* base quality, mapping quality, read position and strand of the ALT reads at
  ST03's private sites, against ST01 and ST05 BAMs.
  - If the ALT reads are low quality, the excess is removable sequencing error and ST03 becomes a pass.
  - Optionally, test whether its private alleles match the P. waglerianus / P. siculus animals co-sequenced in
    PRJNA1089471. If so, carry-over would keep or escalate the concern.

Concern note on SAMN40540468. ST03 is left out of the default subset and the report PCA. Confidence moderate. The
independent reviewer reached the same call.

### SAMN40540469 (ST04): pass (DEC8)

ST04 (10.07×) has about twice the private, imbalanced heterozygotes of ST01 and ST05 (434 raw; 397 under the
approximate filter). Their spectrum is error-like (Ti/Tv 0.61). Everything else is ordinary:
- heterozygote rate 0.076, and 0.0826 inside the callable mask against 0.071-0.073 for its depth peers;
- bin-9 other-allele fraction 0.0009;
- `hom_mixed` 0.0018;
- P1 Table S5 heterozygote ratios ordinary.

It shares the ROHan non-convergence with ST03, but both are about 10×, so depth is an adequate explanation. A modest
departure without corroboration falls short of a concern. Pass with no note; mentioned in `attention`. Confidence
moderate. The independent reviewer agreed.

**Reassessed:** Superseded 2026-12-21 by DEC15 (POLICY 39): pass with notes (`DNA quality note:`); see Reassessment.

### Other samples

The other 19 cohort members pass, with nothing beyond the species-wide patterns above.
- PC1, PC2 and PC3 of the report PCA are each carried by one low-depth 2020 animal (ST04, ST05, ST01). With no
  population structure among ten animals, this is expected from genotype noise and is not read as a sample problem.
- DB26218 comes from a different study and library: HiSeq X, 23.9% duplicates against about 11%. It looks ordinary
  in this panel (filtered heterozygote rate 0.065, private heterozygotes 179).
- The independent reviewer noticed that P1 Table S5 gives DB26218 1.4-2× the heterozygotes of other Strombolicchio
  animals at missense, nonsense and high-GERP sites, but not at synonymous sites. This is the authors' processing of
  this genome. It is recorded as an observation for users of constrained-site counts and does not change the call.
- Reviewer calls:
  - REV2 flagged ST01 (SAMN40540466) and ST03 (SAMN40540468) "depth < 10x". These count as low-depth calls but
    there is only one reviewer, so they are below the bar.
  - REV2's flag on DB26218, "single individual per bio project", names no QC problem.
  - Both reviewers accepted the tool's relative proposal for DB26046. That is a kinship lead (see Kinship), not QC.

## Kinship calibration (DEC4, POLICY 25)

Read from `kinship/kinship.html`, `kinship/pairs_stats.tsv`, the whole-panel run and a Strombolicchio-only
background. Cross-islet pairs have KING far below zero: two clearly separate populations, consistent with P1. All
relationship calls are made within each islet.

**Strombolicchio (11 animals, 55 pairs).**
- Filtered KING is a continuum: median 0.10, IQR 0.07-0.16, maximum 0.22. k0 against Strombolicchio frequencies has
  a median of 0.71. This is a small, inbred islet population (P1: FROH about 0.48, census 500-700), where every
  animal is related to every other at roughly second- to third-degree levels.
- There is substructure: a core group (DB25900, DB26046, DB26056, ST01, ST03, ST04, ST05) sits mutually at about
  0.15-0.22, while ST02, DB26218, DB26087 and DB26109 are lower with everyone.
- Against a core background of about 0.16, a first-degree pair should exceed about 0.30, and parent-offspring should
  have near-zero opposite homozygotes. No pair does: the maximum is 0.229 at the DP settings (dp6_gq20, filtered,
  dp10_gq20), and the lowest k0 is 0.24. No first-degree class and no duplicate can be resolved.
- No shifted rows apart from ST03, whose excess heterozygotes lower its opposite counts across its row.

Leads among chromosome-10 carriers are inflated by that one region. Omitting CM049759.1 (`--check-region`, pair
focus):

| Pair | KING | KING without chr 10 |
|---|---|---|
| ST03-DB26056 | 0.182 | 0.132 |
| ST03-DB26087 | 0.166 | 0.097 |
| DB26218-ST02 | 0.125 | 0.042 |
| ST03-ST04 | 0.194 | 0.235 |
| DB25900-DB26046 | 0.220 | 0.227 |
| ST01-DB25900 | 0.208 | 0.216 |

**Three uncertain pairs (DEC9), relationship `uncertain`, confidence low, `cohort_effect = prefer separate`:**
- **ST03-ST04** (SAMN40540468, SAMN40540469). Leans relative.
  - For: the lowest IBS0 of both rows (0.0027, 74 opposites in 27,538 sites, about half the next value); k0 0.24;
    KING 0.190-0.223 across DP settings and 0.235 without chromosome 10.
  - Against: both animals are about 10× with the fewest joint sites of any pair, and ST03's excess heterozygotes.
  - Moot for the default subset while ST03 has a concern.
- **DB25900-DB26046** (SAMN40540471, SAMN40540472). The best-supported pair: both 15-20×, 63,693 sites, KING 0.190
  (strict) to 0.226, k0 0.44. Still only about +0.06 above the core background, with no gap below it. Both reviewers
  accepted the tool's relative proposal for SAMN40540472.
- **ST01-DB25900** (SAMN40540466, SAMN40540471). KING 0.187-0.229, k0 0.49, collected five years apart. k0 is not
  near zero, so parent-offspring is not supported.

All other Strombolicchio leads (DB26218-ST02, DB26218-DB26046, ST02-DB25900, ST03-ST05, ST03-DB26056, ST03-DB26087,
ST03-DB26109, ST04-ST05, DB26046-DB26109) are resolved as islet background: `unrelated or distant`, confidence
moderate, no restriction. No Strombolicchio pair is a possible duplicate (maximum KING 0.22, 74-862 opposites,
discordance 0.06-0.10).

My provisional reading of ST03-ST04 had been `close relative`. The independent reviewer argued that nothing in this
population reaches first-degree expectations against the islet background, and I adopted `uncertain` /
`prefer separate`.

**Reassessed:** Superseded 2026-12-21 by DEC14 and DEC13 (POLICY 41): the three uncertain pairs are recorded at no cost; no extended family to thin; see Reassessment.

### La Canna: insufficient kinship information, no duplicates (DEC5)

All ten La Canna animals carry `flag: insufficient kinship information`: SAMN40540456, SAMN40540457, SAMN40540458,
SAMN40540459, SAMN40540460, SAMN40540461, SAMN40540462, SAMN40540463, SAMN40540464 and SAMN40540465.
- Every within-La Canna pair has about 70,000 joint sites but only 70-180 heterozygotes per animal, 13-31 shared, and
  0-16 opposite homozygotes.
- Filtered KING ranges from −0.43 to +0.08, driven by heterozygote-count imbalance. LC07, at 12.7×, is −0.13 to
  −0.43 with everyone.
- The genomes are nearly identical (P1: "wild and almost clonal"). The statistics cannot distinguish close kin from
  the islet background, so the 15 lead pairs are recorded as `uncertain`, low confidence, no restriction.

**Identity.** No La Canna pair is the same animal (`same_animal = no`, keep both). Confidence moderate.
- *Records:* distinct field IDs from one capture session of 16 separately photographed animals (P3).
- *Genetic sex* differs in several lead pairs (e.g. LC03 male-like vs LC13 female-like, the pair with 0 opposite
  homozygotes).
- *Direct concordance test* (approximate filtered calls, heterozygote AB 0.3-0.7): at 183 sites variable within
  La Canna (minor allele count ≥ 2 among the ten), genotype concordance is 0.35-0.61 for every pair (best: LC03-LC13
  75/122, LC08-LC11 80/136).
- *Expected scale:* P1 reports 10,810 La Canna SNPs genome-wide, which predicts about 110 genuine variable sites in
  this thinned panel. A repeated genome should therefore match well above the best observed pair, while unrelated
  carriers of low-frequency variants match at about 0.5.
- *Limitation:* artefact sites lower the concordance of a true duplicate too. The independent reviewer's version of
  this test gave the same picture.

**LC02 sex (DEC10).** LC02 (SAMN40540457) is recorded female (also F in P1 Table S1), but its Z relative depth is 0.958
with almost no W reads, like the three La Canna males. A sex-associated anomaly alone changes no label and declares no
swap. Within La Canna its sharing with the males is ordinary, so it is not a copy of any of them. The record is kept
and the discrepancy noted in `attention`. No QC effect.

**Reassessed:** Superseded 2026-12-21 by DEC11 (POLICY 41, 43): flag and identity stand (duplicates re-tested); at the sites that segregate within La Canna, LC03-LC13 is a likely first-degree pair and LC08-LC11 leans first-degree; see Reassessment.

## Default subset (POLICY 14) and the open La Canna question (DEC6, open)

`derive.py` selects 10 of 10 candidates, all from Strombolicchio:
- the ten Strombolicchio animals other than ST03 (concern): DB26218, ST01, ST02, ST04, ST05, DB25900, DB26046,
  DB26056, DB26087, DB26109.
- The graph step first leaves out DB25900 (two `prefer separate` ties). Because the set is below ten it is then added
  back, which no binding rule prevents.
- I kept this default. The ties are low-confidence relationships within a population where all animals are related
  at a background of about 0.1. Removing DB25900 would cost a well-sequenced 2015 animal for little gain.
- Users should treat the Strombolicchio set as a sample of a small inbred population, not as unrelated individuals in
  the outbred sense.

**La Canna** is excluded entirely, by SPEC 7.5 as written:
- all ten are haploid-like (filtered F 0.992-0.995 ≥ 0.90);
- they are also withheld for insufficient kinship information;
- the haploid-like rule cannot be overridden through `selection.tsv`.

This F is real biology plus pooling against two-islet frequencies, not haploidy, dropout or a sample defect. La Canna is
a distinct wild population, the most homozygous on record. Whether the default subset should carry at least one La
Canna representative (for example LC08, SAMN40540461, the deepest at 27.85×) is a policy question for a human: it is
open as DEC6 with the interim answer "excluded", and in `proposals.md`. If admitted, it would change the usable count
from 10 to 11 and the represented populations from one to two.

**Reassessed:** Superseded 2026-12-21 by DEC12 (POLICY 43): eight La Canna animals included by reviewed decision, 18 selected; see Reassessment.

## Populations

Two populations (`populations.tsv`), supported by P1's PCA, ADMIXTURE and phylogeny and by the cross-islet KING:
- La Canna: 10 animals;
- Strombolicchio: 11 animals, with DB26218 placed there by P1 Table S5.

The report PCA shows no structure within Strombolicchio.

**Reassessed:** 2026-12-21 (POLICY 42): the two islets stay the broadest defensible populations; residual structure added to `populations.tsv`; see Reassessment. The report PCA now fits eight La Canna animals.

## Independent review

One independent review (Fable) of the consequential calls. It was given the rules, the file paths and the temporary
measurements, but not my answers.

- **ST03.** Pass with concern, moderate. It agreed, and added the split of shared-site versus private heterozygotes
  that I cite above.
- **ST04.** Pass with an informational note, moderate. It agreed. I put the note in `attention` rather than `notes`.
- **Strombolicchio kinship.** It found no resolvable first-degree pair against a core background of about 0.16, and
  assigned ST03-ST04, DB25900-DB26046 and ST01-DB25900 `uncertain` / `prefer separate`. This changed my provisional
  `close relative` for ST03-ST04 (adopted).
- **Chromosome 10.** It corrected my count of carriers from three to five. I verified this in
  `chromosome_stats.tsv` and reproduced its KING values without chromosome 10.
- **Duplicates.** None in either islet, `same_animal = no`, high (Strombolicchio) / moderate-high (La Canna). It ran
  its own concordance test, which I reproduced.
- **La Canna flags.** Insufficient kinship information for all ten, high. Haploid-like exclusion applies as written,
  high; whether that matches the rule's intent is for Tim. It agreed.
- **LC02 sex.** Record note only. It agreed.

Remaining disagreement: none.

## Reassessment under POLICY 38-55 (v2-r3, 2026-12-21)

An update within the current review (POLICY 40), baseline 7a0d082, after the coordinator's mechanical
re-derivations (POLICY 38, 41, 43, 53). Only what each ruling touches was reread; every other call stands. The kinship
tables are the coordinator's POLICY 53 rerun, so no kinship rerun was needed. New analysis is in
`investigations/lacanna_kinship.py` (POLICY 50; about 15 s, prints tables only).

### POLICY 43: the ten La Canna animals (DEC11, DEC12)

All ten have filtered F 0.992-0.995, so each was reviewed.
- **Coverage.** 12.7-27.9×, F_MISS 0.031-0.057, filtered call rate 0.83-0.96 (LC07, at 12.7×, lowest).
- **Genotype evidence.** These are diploid genomes, not haploid calls or dropout.
  - At the sites that segregate within La Canna, each animal carries 16-30 heterozygotes with balanced reads (for example 13/13 and 19/19) alongside clean homozygotes of both alleles.
  - Z relative depth is 0.50-0.52 with W reads in the six females and 0.95-1.00 without in the four males, as expected for ZW diploids.
  - The F reflects the population's near-clonality (P1: FROH about 0.98, 10,810 SNPs genome-wide) plus frequencies pooled over two islets.
- **History.** Wild adults noosed on the stack on 31 July 2020, sampled and released at the capture point (P3). No laboratory manipulation, so the doubled-haploid type rule does not apply.
- **Genome individual (POLICY 38).** None of the ten is the reference animal (voucher LC15, a distinct field ID). Filtered homozygous-ALT calls are 15-28 per animal, so no animal stands out as sharing the reference haplotypes.

**Duplicates, checked separately.** None; `same_animal = no` for every pair, high confidence.
- Genotype concordance at 211 sites variable within La Canna is 0.40-0.58 for every pair (the first review found 0.35-0.61 at 183 sites with a narrower allele-balance band).
- At the 66 sites where some La Canna animals are homozygous for each allele (16 autosomes), every pair of the same genetic sex has at least 2 opposite homozygotes.
- The only pair with none, LC03-LC13, is male × female (Z 0.95 with 6 W calls; Z 0.50 with 1,471).
- Records: distinct field IDs from one capture of 16 separately photographed adults (P3).

**Close relatives at the segregating sites (POLICY 41).** The panel statistics are dominated by artefact heterozygotes
(DEC5), but at the 66 homozygous-informative sites a parent and offspring cannot have opposite homozygotes. The
expectation below is for two independently drawn animals; ascertainment lowers both measures for every pair, so each pair
is calibrated on the 45-pair distribution (median 0.79 of expectation; median KING −0.24).

| Pair | Opposite / both homozygous | Expectation | Ratio | KING at these sites | Range over strict, DP ≥ 6 and thinned (one site per 2 Mb) |
|---|---|---|---|---|---|
| LC03-LC13 | 0 / 21 | 9.9 | 0.00 | 0.231 | 0 / 18-21; KING 0.217-0.231 |
| LC08-LC11 | 2 / 25 | 11.5 | 0.17 | 0.089 | 2 / 19-26; KING 0.026-0.095 |
| LC03-LC10 | 4 / 25 | 11.5 | 0.35 | −0.049 | 3-4 / 21-25; KING −0.118-0.000 |
| next pairs | 5-7 / 22-26 | | 0.46-0.53 | −0.21 to −0.02 | |

- **LC03-LC13: `close relative`, `separate`, moderate confidence.**
  - No opposite homozygote at all, where LC03 has 4-12 and LC13 5-10 with every other partner. A second-degree pair would expect about 4-5 against this background.
  - KING stands far above every other pair; it was already the top pair for KING and IBS0 in the panel (0.079, 0 opposites in 72,454 sites).
  - Parent-offspring is favoured; full siblings are not excluded, and need not be told apart. Male and female, both adults.
  - LC03 is kept on depth (22.09× against 21.56×).
- **LC08-LC11: `uncertain`, leaning first-degree, `separate`, low confidence.**
  - Its two opposite homozygotes are clean (0/25 against 21/0 reads; 0/23 against 21/0), which excludes parent-offspring.
  - Its ratio (0.16-0.22) is about a quarter of the background ratio, the full-sibling expectation, rather than half (second degree). The likelihood ratio is only about 2-4, and KING sits midway between background and LC03-LC13.
  - `record` (second degree or weaker) is the alternative. It would return LC11 and make 19 selected.
  - LC08 is kept on depth (27.85× against 22.41×).
- **LC03-LC10:** within the spread of the background (one such pair is expected by chance among 45). It stays `uncertain` with no restriction.
- **Extended families.** LC03, LC13, LC10 and LC04 form a loose cluster (ratios 0.35-0.59 for five of its six pairs), but nothing shows one heavily over-sampled family. High background relatedness is the nature of this islet, which is not enough to thin (POLICY 41).

**Limits on kinship inference.** These are stated for users, and the `flag: insufficient kinship information` stays
on all ten.
- The standard panel cannot assess these animals.
- The segregating-site comparison rests on about 60 sites and 16-35 homozygous comparisons per pair. It detects parent-offspring-like ties and barely separates first from second degree. Second-degree and weaker relationships are invisible.
- The eight selected animals are a sample of an almost clonal population, not unrelated individuals in the outbred sense.

**Selection (DEC12).** `kinship/selection.tsv` includes LC01, LC02, LC03, LC04, LC07, LC08, LC10 and LC12. It lists LC11
and LC13 as reviewed exclusions. Their derived reason still opens with the code's generic "haploid-like … withheld until
reviewed" (proposal 4).

**PCA.** The rerun fits 18 animals: 10 Strombolicchio and the 8 included La Canna animals. ST03 is left out for its
concern. LC11 and LC13 are projected: they have no inclusion, and each has a `separate` link.
- PC1 (92% of variance) is the islet split. The fitted and projected La Canna animals coincide (PC1 −0.262 to −0.264), so the fit suits them.
- PC2-PC4 (at most 1.1% each) lie within Strombolicchio. PC2 places the chromosome-10 carriers DB26218, ST02, DB26087 and DB26056 opposite the ~10× animals ST04 and ST05.

### POLICY 41: Strombolicchio relationships (DEC13, DEC14)

Strombolicchio had no `close relative` or `separate` pair. Since the coordinator's re-derivation, the three former
`prefer separate` pairs (DEC9) read `record`. Reread against the first-degree standard, none reaches it:
- against a core background of about 0.16, a first-degree pair should exceed about 0.30;
- k0 is 0.24-0.49, not near zero.

They stay `uncertain`, low, `record`, at no cost to the default cohort.

Extended families: the core of seven animals at mutual KING 0.15-0.22 (DB25900, DB26046, DB26056, ST01, ST03, ST04,
ST05) includes both 2015 and 2020 animals. It is read as the background of a small inbred islet (census 500-700, FROH
0.48), not one over-sampled family; nothing is thinned. Selection for Strombolicchio is unchanged (10 of 10 candidates).

### POLICY 42: populations

The two islets stay the populations.
- They are distinct clades with no mixed ancestry [P1:Results], and cross-islet KING is far below zero.
- They lie about 70 km apart and have independent demographic histories (FROH about 0.98 against 0.48). Merging them would join distinct groups.
- Within Strombolicchio, the core group and the chromosome-10 haplotype are within-population structure: both span the two collections and the second is one region. They are not grounds for a split.
- DB26218 is a direct assignment by P1 Table S5, which the genetics agree with.

Residual structure was added to `populations.tsv`; membership is unchanged.

### POLICY 39: DNA quality notes (DEC15)

ST04 becomes pass with notes. The first review found about twice the private, allele-imbalanced heterozygotes of its
depth peers, short of a concern, and recorded it in `attention`; the first independent reviewer had already favoured
an informational note. It is a finding of our own DNA quality review and is worth a user's attention, so it now carries
the `DNA quality note:` prefix.
- The note quotes raw counts from `samples_stats.tsv` / `substitutions.tsv`: 434 against 187 (ST01) and 269 (ST05), raw private Ti/Tv 0.83.
- The DEC8 text above quotes the approximate-filter counts (397 against 174 and 215; Ti/Tv 0.61). The independent reviewer noticed the difference, which is one of filters, not of data.

ST03 stays a concern. No other sample has an informational DNA quality finding:
- La Canna homozygosity and the Strombolicchio allele-balance shift are population biology;
- DB26218's duplicate rate is a library fact, and its constrained-site counts are the authors' processing.

### POLICY 45 and 55: no change

There are no pools (0 of 21), so ExcessHet stays and the cohort depth filter does not apply. Sites polymorphic only
because of one sample total 9,872:
- ST03 holds the most (1,568, 16%), then ST04 (955);
- each La Canna animal holds 234-373.

No sample or group dominates, so no sensitivity run is needed. The GATK hard filters alone remove 14,321 sites (14.7%);
nothing pool-related bears on comparing the `gatkonly` and `site` settings.

### POLICY 48, 49 and 52: no change

- **48.** No hybrid or possible-hybrid flag, and no sign of interspecific ancestry (P1: no mixed ancestry).
- **49.** No market, herd or captive origin; all animals are field-caught.
- **52.** No record pairs coordinates with an "unknown" locality: every geo_loc_name names the islet. DB26218's record has no geography.

### Independent review

Fable read the rules and evidence without my answers.
- Agreed: no duplicate (high); LC03-LC13 `close relative` / `separate` (about 85%); admit the La Canna animals (high); ST04 pass with notes (moderate).
- LC08-LC11: leaned first-degree / `separate` at about 55%, with `record` defensible. Adopted.
- LC03-LC10: suggested `record` or `none`; `none` kept.
- It reproduced the pair counts from the site patterns, and it flagged the ST04 count difference explained above.

### Counts

Sequenced 21; QC pass 21; passing wild 21. Candidates 10 → 18. Selected 10 → 18: 10 Strombolicchio and 8 La Canna, with
the two separate partners LC11 and LC13 left out. Open decisions: none.

## Sign-off

- **Date and reviewer:** 2026-12-20, v2-a4. Baseline commit `7a0d082`.
- **Sources checked:**
  - P1 Heredity 2026, full text and SI;
  - P2 Nat Commun 2021, full text and SI;
  - P3 Animals 2023;
  - P4 MBE 2022 (rejected);
  - NCBI sequence report, ENA run reports and BioProject XML for both projects;
  - Europe PMC accession searches;
  - GenomeArk QC VCF, plus `callable_sites.bed` for one SPEC 3.1 check.
- **Gaps:**
  - P5 (reference-genome paper) not obtained: bot check, abstract only. Not decision-relevant.
  - P1's bioRxiv preprint and P4's preprint not read (HTTP 429). Not needed.
  - No paper gives collection dates. These come from the BioSamples.
- **Independent check:** Fable reviewed the ST03/ST04 DNA quality, Strombolicchio kinship and the La Canna
  flags/identity. Its readings are recorded above.
- **Outstanding review need:** DEC6 (La Canna eligibility) for Tim. The ST03 read-level check is a follow-up, not a
  blocker.
- **Counts:**
  - sequenced 21;
  - QC pass 21;
  - passing wild 21;
  - candidates for the default subset 10 (all Strombolicchio; 10 La Canna haploid-like, ST03 concern);
  - selected 10.
- **Open decisions:** DEC6.
- **Validation:** `validate.py` 0 errors, 0 warnings.
- **Report:** generated and inspected (`report.html`, `papers.md`).
- Coordinator, 2026-12-21 (after release): re-derived under POLICY 41 and 43, mechanical part only. 3 legacy `prefer separate` pair row(s) now read `record`: weaker ties no longer cost samples. Candidates 10; selected 10 → 10. The judgement parts of POLICY 39 and 41–49 are pending (`python3 src/reassess.py`).
- Coordinator, 2026-12-21 (after release): kinship rerun under POLICY 53 ("not determined" counts as blank). SAMN18355762's record completeness drops from 1 to 0 (its sex reads "not determined"); `samples_stats.tsv` and `chromosome_stats.tsv` gain the new diagnostic columns (POLICY 45-47); every other value unchanged; selection unchanged (10).
- Reassessed: POLICY 39, 41, 42, 43, 45, 48, 49, 52, 55 (judgement), 2026-12-21, v2-r3: POLICY 43: La Canna reviewed (wild diploids, natural near-clonality), duplicates re-tested at segregating sites (none), flag kept, eight included by selection.tsv (DEC12, settles DEC6); POLICY 41: at the 66 sites segregating within La Canna, LC03-LC13 close relative and LC08-LC11 uncertain leaning first-degree, both separate (LC13, LC11 left out on depth; DEC11), Strombolicchio pairs stay recorded with no extended family (DEC13, DEC14); POLICY 39: ST04 pass → pass with notes (DEC15); POLICY 42: two islets kept, residual structure added; no change for POLICY 45, 48, 49, 52, 55; Fable independent, agreeing (LC08-LC11 at about 55%); validation 0 errors, 0 warnings; report rebuilt (PCA 18 fitted); counts candidates 10 → 18, selected 10 → 18 (21 sequenced, 21 pass, 21 passing wild unchanged).
