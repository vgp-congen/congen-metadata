# Judgement calls: Vulpes vulpes

Fresh review under SPEC 0.2 by v2-b42, 2026-12-21. 43 sheet samples from five BioProjects; mapped assembly GCA_964106825.2 (mVulVul1, a wild UK fox not in the sheet, so no sample is the genome individual). Sources and passages are in `papers_notes.md`; decisions are DEC1-DEC18 in `decisions.tsv`.

An independent reviewer (Fable, read-only) was given the rules and the evidence files, not these answers, for the consequential questions: sample type of the Rennes, colour-morph and Reef foxes; Reef's data type; the Lassen DNA quality; and the first-degree relationships. Its reading is given under each topic.

## Sample type

**PRJNA1158265, 29 foxes: `wild`, paper (DEC1).** P1 says its 34 foxes "were collected from lived-trapped animals for other studies ..., road strike mortalities, or skins from licensed fur trappers". All three routes are free-living animals, and the isolate codes match P1's populations. Table S1 (P2, not obtained: reCAPTCHA and Cloudflare 403) would say which route applies to each fox; that does not change the type. P1 notes that Rocky Mountain foxes are "of mainly native ... ancestry". Fur-farm introgression, where present, would still leave a wild-born animal wild, and no source calls these particular foxes introduced. Not reviewed independently: no plausible competing origin.

**SAMN34035552 (1092): `wild`, paper (DEC2).** The P4 row for ID 1092 says road-kill in Morocco, 2007-04-22, at 30.765767, -7.28775. ID, date and coordinates all match the BioSample, which also says `isolation_source = wild`.

**Eight Rennes foxes (PRJNA648123): `unknown`, record (DEC3).** The records give only a biobank provider ("The Dog Genome Project, university Rennes"), `breed` = "fox" or "red fox" (a common name), and blood. The Dog10K paper (P6) states that its samples are "listed in Additional file 1: Table S1". That table lists 2075 dogs, wolves and coyotes and none of these foxes; no other paper was found. POLICY 54 allows a `(possible)` type only from documented context, and there is none.

The genetics argue against North American fur-farm stock: the eight sit with the Old World foxes on PC1 of the QC PCA, and pairwise filtered KING is at most 0.009. But they cannot tell wild-caught from rescued or captive-born European foxes, and genetics never sets a type. SAMN19522955 is more homozygous than the other seven (filtered F 0.207 against -0.03 to -0.14) and sits alone on a minor PCA axis; this is noted in its attention field.

- **Fable:** `unknown`, record, confidence moderate-high. Strongest alternative `wild (possible)`, which it rejected because no documented context supports it. Agreement.
- **Effect:** none of the eight is a default-cohort candidate. Asking the Dog Genome Project (Rennes) for the foxes' origin could change this.

**Four colour-morph foxes (PRJNA1222369): `bred line`, record (DEC4).** P5 Table S8 lists each as a 'captive fox ("pearl cross" / "white mark" / "gold" / "marble" color morph)' sequenced in the study, and the BioSample `breed` fields name the same ranch colour lines. Named colour morphs held in captivity are lines bred for human use. No breeder is named.

- **Fable:** `bred line`, record with paper support. Alternatives it weighed: `captive` (P5 says only "captive"), or `bred line (possible)` if a quoted source naming the trade were required. Agreement.
- **Effect:** none is wild; no effect on the cohort.

**SAMN06553695 (Reef): `bred line`, paper, with `flag: deliberate cross` (DEC5).** P3 sequenced "an F1 male produced by cross-breeding a female from the aggressive strain and a male from the tame strain". Both strains were "developed through selection of conventional farm-bred foxes" at the ICG experimental farm, the setting of "the experimental domestication of farm-bred foxes". Under SPEC 6.1.2 rule 1, a deliberate cross whose parents both belong to lines derived from a bred (fur-farm) stock is a `bred line`.

- **Alternative:** `captive` with `lab stock`, reading the two strains as selected research lines. Rejected because they were founded from farm stock, not wild stock, and are kept as farm foxes.
- **Fable:** the same call, rejecting the same alternative.
- **Effect:** none on the cohort, since either type is non-wild.

## Data type

**SAMN06553695 (Reef): `WGS: mate pair`, judgement (DEC6).** The ENA experiment designs give the five sheet runs' inserts and read lengths. Four are long-insert mate-pair libraries with 49+49 bp reads (SRR5328101 20 kb, SRR5328102 10 kb, SRR5328104 6 kb, SRR5328107 2 kb), together 63.34 Gb. The fifth, SRR5328112, is a 500 bp library with 100+100 bp reads, 11.76 Gb. That is 84% mate pair by bases, which clearly dominates (POLICY 11), so the note `mate pair` is added.

- **Fable:** `WGS: mate pair`, judgement, high confidence. Its alternative: keep `WGS`, because the short-insert run may carry a disproportionate share of usable depth.
- **Effect on QC:** none. The mate-pair exception removes only reviewer missingness reasons. REV2's flag names proper pairs and duplicates, so it is counted either way, and one flag stays below the bar.

## Source attribution

**PRJNA648123 (8 red foxes): `none found` (DEC7).** See the Rennes paragraph above. P6 is rejected because its data statement covers the project but explicitly lists its samples, and the foxes are not among them. Searches are listed in `bioprojects.tsv`. The other four BioProjects link to their papers by data statements (P1, P3, P4, P5).

## Kinship calibration (DEC8)

**Panel.** The primary panel is the 16 autosomes (OZ067313.1 to OZ067329.1, excluding OZ067323.1). Chromosome X is OZ067323.1, MT is OZ067330.1, and unplaced scaffolds are unassigned. There are 95,824 sites after site filters, 0.7% removed; the GATK filters alone remove none.

**X check (DEC16).** The X splits the cohort into two dosage groups: X depth relative to autosomes about 0.5 or about 1.0, with X heterozygosity correspondingly low or high. 22 of 26 recorded sexes agree. Four disagree:

- SAMN43533624 (AK): recorded female, looks male.
- SAMN43533640 (ORC_S18-2071): recorded male, looks female.
- SAMN47229187 (Fox2): recorded female, looks male.
- SAMN47229188 (Fox3): recorded male, looks female.

The Fox2/Fox3 pair is reciprocal, which would fit a sex-entry or label swap. A sex anomaly alone cannot change a label, so all four are only noted in attention. None of them changes a decision: both colour-morph foxes are non-wild, and AK and ORC_S18-2071 have no relationship calls that depend on sex.

**Calibration.** The cohort holds several populations, so negative KING between populations is structure. Every "highest KING" lead across populations (for example Reef–VT, Rennes–Morocco, AK–RM, SN–ORC) is read as `unrelated or distant`.

Within-population backgrounds of clearly unrelated pairs:

| Group | IBS0 | k0 |
|---|---|---|
| ORC | 0.016-0.027 | 0.6-1.0 |
| LAS | 0.011-0.018 | 0.39-0.65 |
| Colossal | about 0.016 | 0.59-0.63 |
| Rennes | 0.028-0.033 | about 1.1-1.2 (all pairs unrelated) |

Relationship classes:

- **Parent–offspring:** two WAC pairs. WAC_S11-0716 with WAC_S10-0583 has KING 0.217 and 12 opposite homozygotes in 83,374 sites; with WAC_S10-0511, KING 0.206 and 4 in 89,356. So in this cohort PO shows almost no opposite homozygotes.
- **First degree, not PO (full-sibling-like):** KING 0.22-0.30 with IBS0 a fifth to a third of the same-population background.
- **Second degree or weaker:** KING 0.07-0.16 with k0 about half to 0.8 of background.
- **No same-genome pair.** The maximum filtered KING is 0.30.

All calls are stable across the dp6_gq20, dp10_gq20 and transversion-only settings. Whole-row shifts: the median KING rows of the Pacific mountain foxes track their high F (inbreeding against cohort allele frequencies). No row is shifted beyond that.

## Lassen DNA quality (DEC9, DEC10, DEC11)

### What was seen

Four of the five Lassen foxes stand apart from all other 38 samples on allele balance and missingness:

- SAMN43533629 (LAS_F02)
- SAMN43533630 (LAS_F03)
- SAMN43533631 (LAS_F05)
- SAMN43533632 (LAS_M01)

| Sample | Depth | ab_shift | Low / high AB tail | Private hets outside 35-64% | F_MISS | Filtered call rate |
|---|---|---|---|---|---|---|
| LAS_M01 | 12.6x | 0.100 | 0.060 / 0.030 | 360/367 | 0.118 | 0.64 |
| LAS_F02 | 27.5x | 0.050 | 0.037 / 0.021 | 233/244 | 0.095 | 0.83 |
| LAS_F05 | 15.5x | 0.048 | 0.028 / 0.015 | 247/258 | 0.093 | 0.77 |
| LAS_F03 | 14.6x | 0.047 | 0.027 / 0.017 | 188/210 | 0.091 | 0.76 |
| LAS_F01 | 27.8x | 0.019 | 0.018 / 0.010 | 40/50 | 0.055 | 0.92 |
| SN_S11-0008 (least diverse fox) | 27.3x | 0.009 | 0.015 / 0.005 | 56/225 | 0.030 | 0.97 |
| ORC_S13-2559 | 28.5x | 0.005 | 0.011 / 0.005 | 28/158 | 0.028 | 0.98 |
| WAC_S20-1700 | 12.9x | 0.011 | 0.014 / 0.007 | 53/133 | 0.043 | 0.86 |
| RM_S18-2063 | 11.6x | 0.008 | 0.013 / 0.010 | 58/155 | 0.043 | 0.79 |

Cohort reference values: species median ab_shift 0.0084; highest outside Lassen 0.026 (Reef, mate pair), then 0.022 (ECAN_S14-0407 at 7.9x). Species median low tail 0.013; private-het skew 9-54% in the other wild foxes, 86% for ORC_S18-2062 at 9.4x, but on 14 hets.

The shift is broad. In each affected sample the median directed shift is raised against every partner group: Old World, Moroccan, farm and every North American population, only slightly more against other Lassen foxes. The pattern is that of many artefact heterozygotes, allele-imbalanced and concentrated where the sample alone carries the minor allele. Such calls weigh most in a low-diversity fox, but low diversity alone does not produce them.

### Alternatives checked

- **Low diversity:** SN_S11-0008 and LAS_F01 are as homozygous or more so, and they are clean or nearly clean.
- **Depth:** LAS_F02 is at 27.5x; peers at 11-13x have shifts of 0.008-0.011.
- **Relatives:** the related ORC and WAC foxes have shifts of at most 0.016, and the shift is broad rather than tied to one partner.
- **Library batch:** SN_S11-0008 and LAS_F01 have the same lib1SI (HiSeq 4000) + lib2DI (NovaSeq) design, while LAS_F02 has no SI library.
- **One region:** the skewed-heterozygote fraction is raised on all 16 autosomes for LAS_M01 (0.42-0.68 per chromosome against 0.22-0.33 for LAS_F01). For LAS_F02, chromosome 1 (OZ067313.1) is the most affected. `kinship.py --check-region OZ067313.1 --focus SAMN43533629` lowers its shift only from 0.0499 to 0.0458 and its low tail from 0.037 to 0.033, so the effect is genome-wide.

### Predictions tested

- **Mixture.** A mixture would predict extra other-allele reads at homozygous calls. This is weakly supported at most. LAS_F02 has the highest c_hom (0.0026) and vis_homref (0.0084) in the cohort, but LAS_M01's are ordinary (0.0014, 0.0030). This test has little power: a caller can call such sites heterozygous, which is where the tails come from.
- **Male X.** In a male, mixture would also predict extra X heterozygotes. LAS_M01's X heterozygosity relative to its autosomes is 0.58, the highest of 24 male-dosage samples (next 0.45). In absolute terms (0.053) it is at the top of the male range, on about 160 X heterozygotes. Fable read this as not corroborating; it is at most weak support.
- **Records.** The Lassen tissues are the oldest in the project (collected 2000/2002). The Lassen samples also have the lowest proper-pair rates among the P1 foxes (88-95% against 96-99%), and LAS_F02 the lowest read pass rate (0.86). This fits a sample or library problem in this batch, but does not identify its cause. No cause (mixture, degradation, other) is claimed.

### Calls

- **LAS_F02, LAS_F03, LAS_F05: pass with concern (DEC9).** Each is a substantial, genome-wide departure from every comparison group, corroborated by an independent measure (missingness high for depth). No satisfactory explanation remains, and a per-library check could settle usability. Their filtered heterozygosity and kinship rows remain plausible, so failure is not established. Next check: estimate contamination and allele balance per library (read group) in the BAMs.
- **LAS_M01: pass with concern (DEC10).** It shows the strongest form of the same signature, with 6% of DP ≥ 15 heterozygotes below 20% ALT and the cohort's lowest heterozygote Ti/Tv (1.93). I did not fail it by judgement, for three reasons:
  - After standard filters its genotypes behave coherently: filtered F 0.516 and heterozygosity 0.082 lie within the Lassen range, and its KING rows are stable across depth settings.
  - Its call rate (0.64) is close to that of the 10.5x RM_S13-1169 (0.69).
  - So the evidence does not yet establish that ordinary filtered use is unreliable, and a per-library check could change the answer.
- **LAS_F01: pass with notes (DEC11).** Its shift (0.019) and tails lie within the non-Lassen range, so it stays eligible. Its missingness at 27.8x (0.055, against 0.028-0.030 for others above 25x) and its 40 skewed private hets of 50 are recorded as a DNA quality note.

### Independent reviewer's reading

- **LAS_F02, F03, F05:** pass with concern, high confidence. Agreement.
- **LAS_F01:** DNA quality note, low-moderate confidence; alternative concern. Agreement.
- **LAS_M01:** **fail by judgement, moderate confidence**; alternative concern, citing the coherent filtered heterozygosity and KING rows. **Disagreement, recorded here.** Both outcomes keep LAS_M01 out of the default cohort and the PCA fit; the difference is whether `sample_qc.tsv` publishes a QC pass with concern or a failure. A human may prefer the failure.

**Effect.** Only LAS_F01 of the Lassen population stays in the default cohort. Lassen is P1's focal population for genetic rescue, so users working on it should run the next check before discarding these foxes.

## Reef DNA quality (DEC15)

REV2 flagged SAMN06553695 "low prop paired; high percentage duplicates". This is one counted flag, below the bar. The flag, the missingness high for depth (F_MISS 0.111 at 10.6x) and a modest allele-balance shift (0.026) are what long-insert mate-pair libraries produce: improper pairs, duplicates and chimeric junctions. Recorded as a DNA quality note: pass with notes. Non-wild, so there is no cohort effect.

## Relationships and the default cohort (DEC12-DEC14)

**WAC: SAMN43533653 (WAC_S10-0511), SAMN43533654 (WAC_S10-0583), SAMN43533656 (WAC_S11-0716) are one family.**

- 0716 is parent–offspring with both 0511 and 0583.
- 0511 and 0583 are full-sibling-like: KING 0.300, IBS0 0.0030, 255 opposites.
- No exact pedigree is asserted. P1 suspected "a family group" in WAC.
- WAC_S20-1700 is second degree or weaker to all three (`record`).
- Fable agrees on all four calls.

**ORC: SAMN43533637 (ORC_S18-2062) and SAMN43533639 (ORC_S18-2069) are full-sibling-like (DEC13).** KING 0.223 and IBS0 0.0056, against an ORC background of 0.016-0.027. The 325 opposites exclude parent–offspring. ORC_S18-2062 is the shallow member (9.4x), and shallow depth inflates rather than hides opposites. ORC_S17-2543/ORC_S18-2062 and ORC_S17-2544/ORC_S18-2068 are weaker (`record`). ORC_S18-2062/ORC_S18-2071 share coordinates and year but are distinct, unrelated genomes (KING 0.037). Fable agrees.

**Lassen (DEC14).**

- SAMN43533630/SAMN43533631 (F03/F05) are first degree.
- F01/F02, F01/M01 and F02/M01 are weaker (`record`).
- F02/F05 has a first-degree-like IBS0 (0.0038) but KING 0.125. First degree is impossible here: F03/F05 are full-sibling-like, F02/F03 are unrelated (KING -0.001, IBS0 0.012) and all three are female (records and X dosage). So this pair is `record`, low confidence, with IBS0 probably depressed by artefact heterozygotes.
- F01/M01 (KING 0.155, IBS0 near background) is `record`, low confidence, because M01's allele-balance shift toward F01 can inflate shared heterozygosity.
- Fable reached the same readings, including the F02/F05 argument.

**Default cohort: 23 of 26 candidates.**

- **Candidates:** the 26 wild, QC-passing foxes without a DNA quality concern: 25 from P1 plus 1092.
- **Excluded relatives:** WAC_S10-0583 and WAC_S11-0716 (WAC_S10-0511 is kept, the deepest at 25.3x) and ORC_S18-2062 (ORC_S18-2069 is kept, 18.5x against 9.4x).
- **Coverage:** montane lineage 16 (LAS 1, SN 1, ORC 6, WAC 2, RM 5, SV 1), eastern lineage 4, Alaska 1, Yamal 1, Morocco 1.
- **Remaining links:** the two kept WAC foxes are second-degree-linked (`record`), as are ORC_S17-2544 and ORC_S18-2068. P1 itself notes that Pacific mountain foxes are "unavoidably inbred and closely related".
- **Not included:** the 8 Rennes foxes (origin unknown) and the 5 farm or colour-morph foxes. These are excluded by type, not by kinship.
- No `selection.tsv` changes were needed.

## Populations (DEC17)

Six groups are proposed:

- **Western North American montane lineage (23):** one group, following P1's finding that its substructure reflects recent drift, not long-term divergence. Residual structure is strong: Lassen and the other Pacific isolates are small inbred populations, so diversity work should keep LAS, ORC, WAC and SN apart.
- **Eastern North American lineage (4).**
- **Alaska (1):** P1's third northern lineage.
- **Eurasia (9):** Yamal plus the Rennes foxes. The Rennes foxes are placed by genetics alone and their provenance stays empty.
- **North Africa (1):** P4's North African cluster.
- **North American farm-bred stock (5):** Reef and the colour-morph foxes. P3 traces the conventional farm stock to Eastern Canada, and these five cluster near the eastern lineage in the PCA, but they have a separate breeding history.

## Locations

- **Coordinates and places** are record values for all 29 P1 foxes and for 1092, reordered to Country: Region, Locality. SAMN43533624's "Prudhoc Bay" is read as Prudhoe Bay, which matches its coordinates.
- **SAMN43533625 (DEC18):** P1 counts the eastern samples as "Newfoundland = 3", but the record says Anticosti Island, Quebec. The more specific record is used.
- **SAMN43533652 (VT):** its point (44.23 N, 72.6 W) lies near Montpelier and may be a town reference rather than a capture point. It is kept as a record value, since nothing shows it is wrong.
- **No wild provenance:** the Rennes, colour-morph and Reef foxes have only facility or provider places, recorded in `location_notes`.

## Sign-off

- **Date and reviewer:** 2026-12-21, v2-b42. Fresh review under SPEC 0.2; baseline commit **d429668**; rulings up to POLICY 55 applied.
- **Sources checked:**
  - P1, Quinn et al. 2024 (PRJNA1158265): text from PMC. Supplementary table S1 (P2) **not obtained** (reCAPTCHA and Cloudflare 403). It would give per-sample collection route and coverage; no call depends on it.
  - P3, Kukekova et al. 2018 (PRJNA378561): Supplementary Table 1 (library statistics) is not among the deposited supplements; insert sizes were taken from ENA instead (D1).
  - P4, Rocha et al. 2023 (PRJNA951250) and P5, Gedman et al. 2026 (PRJNA1222369): complete.
  - P6, Meadows et al. 2023 (Dog10K): read and rejected for PRJNA648123, for which no source paper was found.
  - Also used: ENA run reports and experiment records (D1), Europe PMC searches (`bioprojects.tsv`), and the NCBI sequence report for the panel.
- **Independent check:** Fable (read-only) on the sample types of the Rennes, colour-morph and Reef foxes, Reef's data type, Lassen DNA quality and the first-degree relationships.
  - It agreed on everything except SAMN43533632 (LAS_M01), which it would fail by judgement; I kept it as pass with concern (DEC10). That dissent is the main item for human review.
  - Next checks: per-library contamination and allele balance for the four Lassen concern samples, and the origin of the eight Rennes foxes from the Dog Genome Project.
- **Counts:**

  | Stage | Count | Notes |
  |---|---|---|
  | Sequenced | 43 | |
  | QC pass | 43 | 4 pass with concern, 2 pass with notes |
  | Passing wild | 30 | |
  | Candidates | 26 | |
  | Selected | 23 | |

- **Open decisions:** none.
- **Validation:** `validate.py` reports 0 errors and 0 warnings. Material notes: four recorded sexes disagree with X dosage (DEC16), and one place spelling was corrected.
- **Report:** `report.html` and `papers.md` regenerated and inspected: the count waterfall, collections, decisions, QC flags, figure captions, populations and per-sample notes.
