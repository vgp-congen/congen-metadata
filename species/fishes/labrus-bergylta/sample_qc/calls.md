# Labrus bergylta: judgement calls

Fresh review under SPEC 0.2 by v2-b18, 2026-12-21, from baseline `d429668`. Decisions are logged in `decisions.tsv` (DEC1-DEC18). Paper keys are in `sources.tsv`; reading notes in `papers_notes.md`.

The sheet has 131 samples: 129 fish resequenced by Jansson et al. 2025 [P1] (PRJNA1197174), one barcoded RAD pool of 80 fish from Grant 2016 [P2] (PRJEB6999) and one Danish museum fish from DNAmark [P3] (PRJNA607895). The mapped assembly is the DToL fLabBer1.1 (GCA_963930695.1); its reference fish (SAMEA111562158) is not on the sheet, so no sample is a genome sample.

## Sources and links

- PRJNA1197174 → P1 by its data statement (DEC3). P1 and its dataset D1 match the library names by site code and number. Two of the five collections (Vigo, Concarneau) were earlier used by Casas et al. 2021 [P4]; dates and the site label "Coastal Concarneau" match. P1 says all non-Norwegian samples were used by P4, but P4 has no Barakaldo site, so Barakaldo rests on P1 alone.
- PRJEB6999 → P2 through the project record's thesis link (DEC4). The thesis describes this exact pool (4 × 20 barcoded fish, SbfI RAD, HiSeq 100 bp PE). The record's "Berg" group is the thesis's "Rong" (20 fish each).
- PRJNA607895 → P3 by its data statement (DEC5). P3's specimen table S1 could not be obtained (Wiley bot check). The specimen is matched instead through the museum record D5 by catalogue number P2395577.

## Panel (DEC1)

Ballan wrasse is a monandric protogynous hermaphrodite: all fish mature as females and some later change to males [P1:Introduction]. Sex is therefore not set by a differentiated chromosome pair. The assembly sequence report assigns chromosomes 1-24 and the mitochondrion, with no sex chromosome. The primary panel uses all 24 chromosomes in `autosomal` mode, with no sex-linked sequences and OZ005733.1 as organellar. No BioSample records sex, so the cohort could not test this. The evidence is the species' biology, not a genotype test. There were no panel warnings. The GATK hard filters alone remove 22.3% of QC sites (`kinship/filters.md`). The key pair calls were therefore compared under the `site` and `gatkonly` settings, and they hold (below).

## Kinship calibration (DEC2)

Filtered KING on the primary panel, from `kinship/pairs_stats.tsv` and `kinship/kinship.html`. Medians and 99th percentiles below exclude 047-VGO-S21 and the two same-genome pairs.

| comparison | median KING | 99th pct | max |
|---|---|---|---|
| within Vigo | -0.006 | 0.035 | 0.076 (048-VGO-S30 / 058-VGO-S18) |
| within Barakaldo | -0.023 | 0.014 | 0.020 |
| within Concarneau | -0.004 | 0.031 | 0.048 |
| within Flødevigen | -0.014 | 0.008 | 0.014 |
| within Smøla | -0.017 | 0.011 | 0.024 |
| Flødevigen-Smøla | -0.036 | -0.007 | 0.002 |
| Scandinavia vs south | about -0.16 to -0.22 | | |

- KING-robust falls far below zero between the Scandinavian and southern groups because of the strong north-south structure (P1 FST about 0.1). Within sites, unrelated pairs sit near zero.
- **Same genome.** Two pairs sit at 0.495 and 0.496, with essentially no opposite homozygotes and heterozygote concordance 0.99. The gap to the next pair (0.14) is very large.
- **No first-degree relatives.** No other pair approaches the 0.25 expected for first-degree relatives, and no well-measured pair reaches second degree (0.125). The values above 0.06 all involve libraries with allele-balance distortion: 047-VGO-S21 with 048-VGO-S30 and 058-VGO-S18 (0.13), and 048-VGO-S30 with 058-VGO-S18 (0.076).
- **Whole-row shifts.** 047-VGO-S21 has raised KING with every partner (row median +0.023 against -0.032 in the south) and lowered IBS0 (0.026 against 0.039). 048-VGO-S30, 058-VGO-S18 and 012-CONC-P32 show the same shift more weakly. 137-SMO-S-BG97 has a milder shift towards the south (row median -0.117 against -0.155 in Smøla), with ordinary allele balance. I read it as ancestry rather than a quality problem.
- **Panel agreement.** The whole panel agrees: same pairs, same values to three decimals.
- **Depth.** Depth is 8.4-21.7× for every individual library, so there is no shallow-pair problem.

Leads are recorded in `pairs.tsv`. Of the 145 rows, 140 are `unrelated or distant`. 76 of these involve 047-VGO-S21, which is the top KING partner of many fish because of its shifted row.

## DNA quality

### Comparison

- **Groups.** The comparison groups are the five sites, `south` (VGO, BRK, CONC; n = 81), `norway` (FLO, SMO; n = 48) and the two Spanish morphs (`kinship/comparison_groups.tsv`). Norwegian fish have higher F and lower heterozygosity than southern fish (filtered F about 0.16-0.20 against 0.0-0.04), as P1 reports for these populations. Each sample was therefore judged within its region.
- **Indicators.** These are genotype-level measures from `kinship/samples_stats.tsv` and `qc_comparisons.tsv`. All values are robust z-scores against the southern median.
- **Damage.** The damage screen shows no C>T excess in any fish (`kinship/substitutions.tsv`). The highest heterozygote Ti/Tv is the Danish fish (1.59, see below).

| sample | ab_shift | ab_low_tail | ab_high_tail | ab_mid_def | het_ratio | median KING | het ALT 10-14% bin |
|---|---|---|---|---|---|---|---|
| 047-VGO-S21 (SAMN45926582) | 0.109 (+15.8) | 0.124 (+14.8) | 0.073 (+15.8) | 0.253 (+12.2) | 1.21 (+8.9) | +0.023 (+6.2) | 7.4% |
| 048-VGO-S30 (SAMN45926583) | 0.068 (+8.3) | 0.068 (+6.3) | 0.038 (+6.6) | 0.130 (+4.0) | 1.06 (+2.4) | -0.000 (+3.6) | 4.2% |
| 012-CONC-P32 (SAMN45926547) | 0.064 (+7.6) | 0.050 (+3.4) | 0.035 (+5.9) | 0.114 (+2.9) | 1.08 (+3.5) | -0.012 (+2.3) | 3.9% |
| 058-VGO-S18 (SAMN45926593) | 0.060 (+6.9) | 0.061 (+5.2) | 0.022 (+2.5) | 0.110 (+2.7) | 1.05 (+2.1) | -0.003 (+3.2) | 4.0% |
| 025-CONC-S28 (SAMN45926560) | 0.042 (+3.6) | 0.034 (+1.0) | 0.023 (+2.7) | 0.078 (+0.6) | 1.06 (+2.5) | -0.007 (+2.8) | 2.0% |
| 040-VGO-P23 (SAMN45926575) | 0.037 (+2.6) | 0.034 (+1.0) | 0.027 (+3.7) | 0.087 (+1.2) | 1.08 (+3.3) | -0.019 (+1.5) | n/a |
| southern median | 0.022 | 0.028 | 0.012 | 0.069 | 1.00 | -0.032 | 1.5% (cohort) |

After 047-VGO-S21, the allele-balance shift ranks fall in two tiers. The first is 048-VGO-S30, 012-CONC-P32 and 058-VGO-S18, at +6.9 to +8.3. The next value is +3.6, and from there the values form a continuum: 025, 057, 069, 040, 006, 027 and others.

### 047-VGO-S21 (SAMN45926582): fail by judgement (DEC10)

- **Question.** It passes the fixed criteria: depth 15.4×, F_MISS 0.096, and one accepted tool flag for `het_f` from REV2, which is below the reviewer bar. Are its genotypes usable?
- **Evidence for failure.**
  - Every genotype-level measure of a second genome departs strongly from the southern sites (table above).
  - The allele-balance tails are 4-6 times the regional median.
  - The heterozygote allele-fraction histogram has an extra component at 10-14% and 85-89% ALT (7.4% and 3.9% of heterozygotes, against cohort medians 1.5% and 0.4%; `kinship/het_hist.tsv`).
  - The directed allele-balance shift is raised against all 129 partners (median 0.109, top 0.155 with 048-VGO-S30, gap to the next 0.011), so no single donor stands out.
  - Other-allele reads at homozygous calls rise with cohort allele frequency: c_hom 0.018 against a southern median of 0.002.
  - Filtered F is -0.176 and the heterozygote ratio on jointly called sites is 1.21.
- **Regional check.** Skewed heterozygotes and the excess heterozygote rate are raised on all 24 chromosomes: skew fraction 0.50-0.59 against a southern median of 0.43-0.49 per chromosome, and het rate 0.18-0.22 against 0.15-0.18 (`kinship/chromosome_stats.tsv`). No region drives the signal.
- **Alternatives tested.**
  - *Plain × spotty hybrid.* A hybrid would raise heterozygosity but keep allele balance near 50%, and it would sit between the morphs on the PCA. This fish sits inside the Vigo spotty cluster of the pipeline PCA, has distorted allele balance, and has raised KING even to Norwegian fish.
  - *Population structure.* Structure cannot create skewed heterozygotes.
  - *Depth.* Depth is ordinary, and the het-rate excess is present at all depths in the histogram.
  - *Triploidy or ploidy.* The histogram has no 33/67% modes.
  - *Damage.* Ti/Tv is ordinary (1.46).
- **Corroboration.** P1 removed "one fish with exceptionally high heterozygosity" [P1:Data Selection]. 047-VGO-S21 is the only Vigo library absent from the authors' 145-fish file [D1], and the circled high-heterozygosity point in P1 Figure S1 is a Vigo fish. That match is inferred from site and count. It is noted in `attention` and is not used as independent evidence of the abnormality.
- **Call.** Fail by judgement, high confidence. Published problem: "widespread allele-balance distortion with excess heterozygosity". The pattern is that of a second genome in the library, about 10-15% by the histogram. I kept "mixed DNA" out of the published reason because the source of the extra DNA is not identified. The independent reviewer thought "mixed DNA" was supported (see below).
- **Why not concern.** The measures are 6-17 robust SD out on several independent views of the genotypes (heterozygote count, both allele-balance tails, homozygote reads) across the whole genome. Ordinary use would be unreliable without new calls.

### 048-VGO-S30, 058-VGO-S18 and 012-CONC-P32 (SAMN45926583, SAMN45926593, SAMN45926547): pass with concern (DEC11)

- **Evidence.** These three show the same signature as 047-VGO-S21 at lower strength:
  - broad allele-balance shift (+6.9 to +8.3 robust SD) against all partners;
  - both allele-balance tails raised;
  - the 10-14% ALT component at about 4% against 1.5%;
  - heterozygote ratio 1.05-1.08 and IBS0 lowered.
  - Their skew fraction is raised on most of the 24 chromosomes (`chromosome_stats.tsv`), so no single region explains it.
- **Alternatives.** None sits between the morph clusters, and depth is 9.2-11.1×.
- **Corroboration.** P1 kept all three.
- **Call.** A credible low-level mixture would bias heterozygosity and kinship, so these three are a pass with concern. The note asks for a read-level check of allele fractions at cohort-homozygous sites against same-site peers.
- **Why not fail.** The genotype-level distortion is a third to a half of 047-VGO-S21's, and most calls are probably sound. A read-level check could clear them.
- **Why not a note.** The allele-balance shift and both tails are well beyond the continuum of other fish. Confidence is moderate.

### Notes and the mild tier (DEC15)

- **Danish fish SAMN14333373.** It has a wide heterozygote allele balance (ab_mid deficit 0.160 against species 0.067). There is no allele-balance shift (0.028), c_hom and hom_mixed are ordinary, and C>T is not raised relative to other classes. It is the only sample from its library protocol (BEST, HiSeq 4000) and region, so this reads as a protocol effect. Pass with a `DNA quality note:`.
- **025-CONC-S28 and 040-VGO-P23 (SAMN45926560, SAMN45926575).** Heterozygote ratio 1.06 and 1.08 and median IBS0 0.034 are mildly raised. Heterozygote allele balance (low tail, 10-14% bin) is ordinary. Their raised other-allele reads at homozygotes go with their high depth (16.1×, 18.0×; c_hom and vis_homref correlate with depth in the south). Pass with a `DNA quality note:`. The independent reviewer suggested the same.
- **Mild tier without notes.** 057-VGO-S17, 069-BRK-P13, 027-CONC-S31, 006-CONC-P10 and 137-SMO-S-BG97 (SAMN45926672) sit at +2 to +3 SD on a single measure and pass without a note. 137-SMO-S-BG97 has the lowest F in Smøla and a KING row leaning south, which reads as ancestry.

## Same-genome pairs

### 065-BRK-P6 / 066-BRK-P7 (SAMN45926600, SAMN45926601; DEC12)

- **Genetics.** Filtered KING 0.4949, 1 opposite homozygote in 38,997 joint sites, heterozygote concordance 0.992, discordance 0.013.
  - The values are the same at dp6_gq20, dp10_gq20, tv and strict (KING 0.494-0.499, 0-1 opposite) and in the whole panel.
  - Without genotype filters (site and gatkonly settings) KING is 0.454-0.457 with 50-72 opposites among about 65,000 sites. Unrelated pairs run near 0 with 1,000-1,800 opposites.
- **P1's reading.** P1 read the pair as "likely 1st degree relatives" from an IBD heatmap [P1:Figure S2] and removed one. Parent and offspring would give KING near 0.25 and heterozygote concordance near 0.5-0.6, and full siblings would also give opposite homozygotes. The data fit one genome, high confidence.
- **Records.** Both records give Barakaldo, 2015-10, ecotype Plain and finclip. Only the specimen numbers (P6, P7) differ, and they are consecutive. The fish were "killed upon catch" [P1:Sampling], so recapture is impossible. The likeliest history is a duplicated tissue or DNA sample, but nothing documents it. Every field used in provenance, type and QC agrees, so the records are `compatible` (POLICY 51).
- **Call.** Keep SAMN45926601 (12.64× against 11.64×). SAMN45926600 fails as a duplicate.

### 118-FLO-S-BG52 / 119-FLO-P-BG56 (SAMN45926653, SAMN45926654; DEC13)

- **Genetics.** Filtered KING 0.4964, 1 opposite in 40,300, heterozygote concordance 0.994, discordance 0.008. The values are stable under all settings, and the whole panel agrees. The next Flødevigen pair is 0.014. Same genome, high confidence. P1 did not report this pair and kept both.
- **Records.** Place (Flødevigen), date (2018-07) and tissue agree. The specimen numbers (BG52, BG56) differ, and so do the recorded morphs: Spotty against Plain. The library numbers are consecutive. Morph is not used for provenance, type or QC here. P1 also says Norwegian morph differences are weak ("marbled" fish) and not a genetic group. I therefore treated the records as `compatible` under POLICY 51 rather than `conflict`.
- **Call.** Keep SAMN45926653 (14.66× against 10.55×), with a note and attention that its recorded morph is uncertain. SAMN45926654 fails as a duplicate.
- **Alternative.** Counting morph as a conflicting field would make the records irreconcilable and drop both. That would remove one more Flødevigen fish from the default cohort without changing any provenance. The independent reviewer agreed with `compatible` at moderate confidence.

## Uncertain pairs (DEC18)

- **The pairs.** 047-VGO-S21 / 048-VGO-S30 (SAMN45926582, SAMN45926583; KING 0.132), 047-VGO-S21 / 058-VGO-S18 (SAMN45926582, SAMN45926593; KING 0.126) and 048-VGO-S30 / 058-VGO-S18 (SAMN45926583, SAMN45926593; KING 0.076).
- **Readings.** On these numbers alone the pairs could be second- or third-degree relatives. But all three libraries carry the allele-balance distortion. Shared foreign alleles raise KING and lower IBS0 between affected libraries, and 047-VGO-S21's row is raised everywhere.
- **Call.** I recorded the pairs as `uncertain`, leaning away from a close tie, with `cohort_effect = record`. They cost no samples, because 047-VGO-S21 fails and the other two are already outside the default cohort for DNA quality. If a later check clears 048-VGO-S30 and 058-VGO-S18, their pair should be re-measured on clean calls.

## Sample type and data type

- **PRJNA1197174 fish: `wild`, paper (DEC7).**
  - P1: "All fish were caught ... Fish were killed upon catch", from five named coastal sites, studied as natural populations.
  - For Vigo and Concarneau, P4 adds that the fish "were collected from local fishers" and "sampled from seven commercial fishing vessels".
  - Ballan wrasse is farmed as a cleaner fish in Norway. However, no source mentions a hatchery or farm for these fish. The Norwegian samples were acquired with the help of a wild-fishery researcher. The genetics show no hatchery family clusters (no pair above 0.024 within Smøla or Flødevigen apart from the duplicate) and clear site structure. That alternative is hypothetical for these animals.
  - Barakaldo has no second source, but P1's "caught" covers it.
- **SAMN14333373: `wild`, record (DEC8).** The museum record gives a field collection at Køge Bugt, Mosede, 2014-10-12, with a named collector and identifier [D5]. The BioSample point lies there. No source suggests captivity.
- **SAMEA2707596 (DEC6, DEC9).**
  - `pool_seq = yes`: about 80 barcoded fish sequenced in one run that the sheet genotypes as one sample.
  - `non-WGS: RAD/GBS`: SbfI RAD.
  - `wild` by paper: the thesis's fish were "landed live using modified creel pots and gillnets".
  - The pool fails QC on all three grounds. It has no location, because its fish come from four sites.
- **Data type.** All 128 PRJNA1197174 samples and the Danish fish are individual WGS. P1 used per-fish Illumina DNA prep libraries, and P3 used shotgun genome skims. Nothing suggests 10x or mate-pair data.
- **Species (DEC14).** All records say Labrus bergylta. The Spanish morphs are strongly divergent in islands, and P4 suggests incipient speciation. Still, no source names a second species, and P1 calls them colour morphs "suggested to represent subspecies". `other_problem = none` throughout. The morph split is handled as population structure.

## Provenance (DEC16)

- **Place names.** The record places (`geo loc name`) are normalized: "Coastal Concarneau" → France: Concarneau; "Flodevigen" → Flødevigen; "Smola" → Smøla.
- **No coordinates.** Neither the records nor P1 give coordinates. P5 gives coordinates for its own Smøla and Flødevigen samples. P1 and P5 share authors, and P5 sampled Flødevigen in 2018. But no specimen ID or statement ties these fish to P5's samples, and Smøla is an island municipality, so I left coordinates blank.
- **Barakaldo.** Barakaldo lies on the Nervión estuary, and the fish may have been landed or collected there rather than caught exactly there. The record names it as the place, and P1 treats it as the sampling site, so it is kept.
- **Danish fish.** It keeps its record point and the museum locality.

## Populations (DEC17)

- **Assignment.** Five populations follow P1's own genetic groups ("sites in Norway and ... morphs in Spain", Table 1), with France separate at the third LEA split. Our report PCA confirms each split:
  - PC1 (8.5%): Scandinavia against the south.
  - PC2 (1.9%): Spanish plain against spotty, with French fish spread between them.
  - PC3 (1.1%): Smøla against Flødevigen.
  - PC4 (1.0%): France against Spain.
- **Smøla and Flødevigen** are kept apart. P1 and P5 describe them as isolated groups from separate post-glacial recolonisation branches, and they differ by genome-wide FST of about 0.03.
- **Spanish morphs.** These are split because P1 finds morph, not site, to be the genetic unit in Spain, with assortative mating. Pruned FST between them is small (0.005-0.008) and the divergence sits in islands. Analysts wanting one southern group can combine Spain plain, Spain spotty and Brittany.
- **Danish fish.** It is assigned to the Skagerrak group by genetics: it sits with Flødevigen on PC3, and its KING with Flødevigen fish is near the within-Flødevigen level. That rests on one specimen.
- **Unassigned.** The RAD pool is not assigned.

## Default cohort

- **Counts.** 131 sequenced; 127 pass QC; all 127 passing are wild; 124 candidates after removing the three DNA quality concerns; 124 selected.
- **Kinship pruning.** No close relatives remain, and no `separate` link touches a candidate. The two duplicates were resolved by QC.
- **Selection.** No candidate has filtered F ≥ 0.90 or insufficient kinship information, so there is no `selection.tsv`.
- **By population.** The selected set covers:
  - Smøla 21
  - Skagerrak 27 (26 Flødevigen + the Danish fish)
  - Spain plain 28
  - Spain spotty 23
  - Brittany 25
- **Background kinship.** Relatedness within the Norwegian sites is low despite their high F.

## Independent review

A Fable reviewer read the rules and the statistics without seeing my answers, apart from `kinship/excluded.tsv`, so its pool and data-type answer was not blind.

- **047-VGO-S21: fail by judgement, high confidence.** It found the same departures and added the per-chromosome het ratio (1.09-1.33 on 23 of 24 chromosomes) and the 10-14% histogram peak. It judged "mixed DNA" supported at moderate-high confidence. I kept the cause out of the published reason, and that is the only disagreement on this sample.
- **048-VGO-S30, 058-VGO-S18 and 012-CONC-P32: pass with concern, moderate confidence.** It drew the line where I did: distorted heterozygote allele balance together with the het/IBS0 shift, across chromosomes.
- **025-CONC-S28 and 040-VGO-P23: pass with a DNA quality note.** It reached this before I did. I had first left them without notes, and adopted its reading.
- **137-SMO-S-BG97: pass, ancestry.**
- **Duplicate pairs.** Both are the same genome at high confidence. It agreed with `compatible` for 065/066 and with `compatible` at moderate confidence for 118/119, and agreed which copy to keep.
- **SAMEA2707596.** Pool, non-WGS RAD/GBS, wild, no location.
- **PRJNA1197174 fish and the Danish fish.** Wild by paper for all five sites, and wild by record for the Danish fish. It flagged the Barakaldo caveat noted above.
- **Danish fish DNA quality.** Pass with a note (batch/protocol).
- **Other points.** It raised P4's mention of one admixed spotted Vigo fish. P4 IDs cannot be matched to P1 libraries, so this was not linked to 047-VGO-S21.

## Gaps

- P3 Table S1 (DNAmark specimen list) was not obtained (Wiley bot check). It would confirm the DM350 specimen row. The museum record already identifies the specimen.
- P5's Dryad genotype file was not downloaded (HTTP 401/403). It is not needed.
- P1 gives no per-fish sequencing volumes, so no per-row volume check was possible.
- The DToL genome note for fLabBer1 (doi:10.12688/wellcomeopenres.28145.1) was not read. The panel rests on P1's account of hermaphroditism and the assembly report.
- No GenomeArk follow-up was made. The DNA quality calls rest on the QC VCF. A read-level check of the three concern samples is the recommended next step.

## Sign-off

- 2026-12-21, v2-b18. Fresh review under SPEC 0.2, POLICY rulings up to 55, baseline commit `d429668`.
- **Sources checked.** All papers were read from the archive, and their quoted passages and tables were checked by hand.
  - P1 Jansson et al. 2025, with its supplements and dataset D1.
  - P2 Grant 2016 thesis.
  - P3 Margaryan et al. 2021.
  - P4 Casas et al. 2021, with Table S1.
  - P5 Seljestad et al. 2020.
  - Records: ENA reports and XML (D2-D4), NCBI BioProject XML (D6), GBIF museum record (D5), and the NCBI assembly sequence report.
- **Remaining gaps.**
  - P3 Table S1 (specimen row DM350) and the P5 Dryad genotypes were not obtained.
  - The fLabBer1 genome note was not read.
  - P1 gives no per-fish sequencing volumes.
  - No GenomeArk read-level checks were made.
- **Independent check.** A Fable reviewer, given the rules and statistics first, agreed on every consequential call. The only differences were wording: it would publish "mixed DNA" for 047-VGO-S21, and it suggested the notes on 025-CONC-S28 and 040-VGO-P23, which I adopted. Its reading is recorded above.
- **Outstanding review need.** A read-level allele-fraction check of the three DNA-quality-concern samples (SAMN45926583, SAMN45926593, SAMN45926547) could clear or fail them.
- **Counts.** 131 sequenced; 127 pass QC; 127 passing wild; 124 candidates; 124 selected.
- **Open decisions.** None.
- **Validation.** `src/validate.py`: 0 errors, 0 warnings.
- **Report.** The report was built and inspected (`report.html`, `papers.md`). It shows:
  - the usable-count funnel 131 → 130 → 127 → 127 → 124 → 124;
  - five populations;
  - four QC failures, grouped by reason;
  - the three concern flags;
  - PCA, relatedness, heterozygosity and depth/missingness figures;
  - 18 settled decisions.
