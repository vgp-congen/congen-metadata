# Pungitius pungitius: judgement calls

Fresh review under SPEC 0.2 by v2-b9, 2026-12-21. 150 sheet samples (one run each) from six BioProjects. Source keys are in `sources.tsv`; decisions in `decisions.tsv`.

## Sources and BioProjects (DEC18, DEC23)

- **PRJEB39599** (130 fish) is split. The five fish submitted in 2020 (ERA2794261, ERA2797961: FIN-PYO-21 SAMEA7092080, FIN-PYO-12 SAMEA7129519, FIN-PYO-25 SAMEA7129522, FIN-KRK-63 SAMEA7129539, FIN-KRK-66 SAMEA7129540) are attributed to Kivikoski et al. 2021 (P2). Its published version returned HTTP 403, so the data statement was read in the authors' bioRxiv preprint P3: "PRJEB33474 and PRJEB39599 (whole-genome sequenced individuals from Pyöreälampi and Kirkasvetinen)". The other 125 fish were submitted in 2022 and come from Feng et al. 2022 (P1), whose data statement names PRJEB39599. P1 also includes the five 2020 fish, a reuse.
- **PRJNA672863** (11 fish) comes from Fang et al. 2021 (P5), not Fang et al. 2020 (three-spined sticklebacks). The data statement names the project.
- **PRJEB60682** (4 fish) comes from Zhang et al. 2023 (P6), the de novo mutation-rate pedigrees.
- **PRJEB39736** (3 linkage-map parents) comes from P2, statement read in P3.
- **PRJDB9073** (1 fish) comes from Yamasaki et al. 2020 (P7), whose full text could not be obtained: the Royal Society and Europe PMC PDFs returned 403, and the PMC XML holds only the abstract. The link is `accession_in_text`: Europe PMC finds the run's DRA submission DRA009343 only in P7. Wang et al. 2023 (P8) credits this genome (GD11DE03pun) to Yamasaki et al. 2020 with DRA009343. **Missing paper:** P7. It would settle the data statement, the capture details and how the P. pungitius individuals were told from P. sinensis.
- **PRJNA913262** (1 fish, PP-FRA-MAR-03) comes from P8. Table S1 lists the accession as "This study", WGS.

## Chromosome panel (DEC22)

The mapped assembly fPunPun2.1 numbers its 21 chromosomes by size without sex labels. P4, P9 and P10 place the nine-spined XY system on LG12 in the eastern European and non-European lineages. The western lineage lacks that system and uses a young ~80-kb SDR on LG3 (P4).

`investigations/sexchrom_scan.py` uses genetic sex and sex-chromosome system from P4 Table S2. On OX438541.1 (chromosome 1), males of LG12-system populations have a heterozygous fraction of 0.31, against 0.04 in females. In every 2-Mb bin from 16 Mb to the end (35.7 Mb) the male value is about 0.5. No other chromosome shows a male excess beyond a uniform genome-wide offset (0.07 against 0.055, a population-composition effect). WL (LG3-system) males and females do not differ on OX438541.1.

OX438541.1 is therefore assigned as the LG12 sex chromosome (`sex_linked`, whole chromosome including the first ~16 Mb pseudo-autosomal part). The primary panel is the 20 other chromosomes (autosomal mode), with MT organellar. This assignment is provisional, from the cohort's own genotypes (POLICY 44). The LG3 SDR is too small to matter and stays in the panel.

Whole-panel comparison: filtered F changes little (median +0.005). KING rises among genetic males of LG12 populations sharing X-Y heterozygotes on OX438541.1. For example, the FIN-UKO males SAMEA110411134 x SAMEA110411135 move from 0.104 to 0.203, and SAMEA110411134 x SAMEA110411137 and SAMEA110411127 x SAMEA110411134 move from about 0.08 to 0.18. This explains most of the PLINK `relative` calls in reviews.json for FIN-UKO. KING falls for male x female pairs such as SWE-ABB SAMEA110411447 x SAMEA110411449 (0.213 to 0.149). Decisions use the primary panel.

## Sample type (DEC9, DEC12)

- **Wild (DEC12).** All P1 population samples are wild, basis paper. P1: "The samples were collected during the local breeding seasons with seine nets and minnow traps", and P4 lists them as wild-caught. The P5 samples and the P3 linkage-map parents are also wild-caught fish (basis paper).
  - Some RUS-LEV names carry CG, B or F4M (SAMEA110411401, SAMEA110411412, SAMEA110411398, SAMEA110411413). These letters are unexplained. "CG" could suggest a common-garden experiment, but no source says so. P4 lists them as wild-caught, and the four are unrelated (KING -0.02 to 0.01) with population-typical F. No credible captive origin, so no `(possible)`.
- **Captive (DEC9).** The four PRJEB60682 fish are the TVA24 pedigree of P6. The F1 sire SAMEA112785306 was born in the laboratory from an artificial cross of wild-caught Tvärminne F0 fish. The F2 fish SAMEA112785307, SAMEA112785308 and SAMEA112785315 come from an artificial cross of two F1 siblings ("Inbred"). Under SPEC 6.1.2 rule 1 they are `captive` with a flag naming the cross. Provenance is the founders' wild origin, Tvärminne.
  - BioSample titles follow P6's Sample_label column (TVA_24_F1_M, TVA_24_F2_01 etc.), not its offset Sample_ID column. The genetics confirm this: near-zero opposite homozygotes for sire x offspring, and sibling-like counts among the F2.
- **Shiomi River fish SAMD00197000.** Wild, basis record: the BioProject says the fish were "collected from Shiomi River". P7 could add detail.

## Pool-seq (DEC19)

P3 mentions reads "for a pool of four female individuals from the same Pyöreälampi pond". P1 describes the same fish as "five known females (each 10X)", and P4 types each BioSample's sex individually. Each 2020 BioSample has one named fish and one run, and their filtered F (about 0.96) is the opposite of what a DNA pool gives. So pool_seq is `no` for SAMEA7092080, SAMEA7129519, SAMEA7129522, SAMEA7129539 and SAMEA7129540. "Pool" in P3 describes joint analysis. P4 types FIN-PYO-25 (SAMEA7129522) as male, so not all five are females.

## Data type

All runs are WGS. PP-FRA-MAR-03 (SAMN32288783) has SRA LibrarySelection "Restriction Digest". P8 Table S1 says WGS, and the reads cover 457.5 Mb at 10.1x with 0.15% duplicates, so this is whole-genome data and the selection field is a submission error. This is flagged in attention.

## Locations (DEC15, DEC16, DEC17)

- **Fill-series coordinates (DEC15).** P1 Table S1 gives one coordinate per site. In the PRJEB39599 records, each fish's longitude equals the P1 site longitude moved by 0.001 degrees per consecutive BioSample accession, away from zero for western longitudes. Examples:
  - FIN-UKO: SAMEA110411123 to SAMEA110411138 give 27.436 to 27.451, exactly the accession offsets.
  - NOR-KVN-339 (SAMEA110411283): the series ran past 26.999 to the malformed 26.1001 (site 26.993), about 0.9 degrees off.

  These are a spreadsheet fill series, not separate capture points. All P1-coded fish therefore use the P1 site coordinates (basis paper), and the record values are cited and flagged. The same applies to the 2020 Kuusamo records (within 0.5 km of the P1 site) and the PRJNA672863 fish, which have no geographic record (P5 gives the same sites to fewer decimals). The three PRJEB39736 parents keep their record point (Vuosaari, Helsinki), which P3 confirms.
- **RUS-KRU (DEC16).** SAMEA110411356, SAMEA110411357, SAMEA110411360 and SAMEA110411363 give the locality "Bolotnoje". P1 gives RUS-KRU as Pond Krugloje (66.298, 33.345) and Bolotnoje as RUS-BOL. The record coordinates fit Krugloje, so the P1 name is used, and the conflict is recorded in location_notes.
- **Shiomi River (DEC17).** P8 lists 42°34'N, 141°57'E for this fish (south-central Hokkaido). The record, BioProject and P7 abstract place the site at Akkeshi in eastern Hokkaido. Coordinates are left blank and the place is kept.
- **Sites named only by sea.** LAT-JAU (river) and SWE-LUN (pond) give only "Baltic Sea" as region, so the location is the country, with coordinates and a note.
- **TVA24 pedigree.** Tvärminne is the founders' capture site (P6), explained in location_notes.

## Species identity (DEC14, open)

All records and sources name these fish P. pungitius. No sample has an independent identification as another species. The Shiomi River fish (from a site shared with P. sinensis) is genetically indistinguishable from the Japanese P. pungitius of JAP-BIW.

The five non-European lineages are documented by P1 as "ancestral populations from Asia and North America": CAN-FLO SAMEA110410803 and SAMEA110410805, CAN-TEM SAMEA110410821, USA-HLA, JAP-BIW and RUS-LEN. They are deeply divergent from the European fish. KING is strongly negative, and IBS0 to Europeans is 0.09-0.15, comparable with WL against EL. CAN-FLO is the extreme at 0.24-0.32 to every other population, partly from its near-monomorphic lake.

My reading: this is documented phylogeographic structure inside the named species, so there is no divergent flag. The independent reviewer leaned to the divergent flag for CAN-FLO and called CAN-TEM borderline. Whether lineages about two million years old belong in one default cohort is a scope choice, so DEC14 is open with the interim "no flag". Populations.tsv keeps every lineage separate. A flag would remove 3 to 17 fish from the default cohort.

No hybrid flags. P1's admixture between WL and EL is population-level and old, so it is described in populations.tsv rather than flagged (POLICY 48).

## DNA quality (DEC10, DEC11)

Every fish passes the fixed criteria: depth 7.9-54.6x, F_MISS at most 0.16, and no counted reviewer fail. The only manual reviewer call is REV1's flag on SAMEA112785306 ("high coverage ... probably fine"), which names no QC problem.

I compared each fish with its lake-mates at similar depth using `kinship/comparison_groups.tsv`. The comparison groups are population code, habitat, lineage and protocol. Low-diversity isolates (FIN-PYO, USA-HLA, CAN-FLO, FIN-KEV) have high ab_shift and ab_mid_def in every member, because artefact heterozygotes are a large share of their few heterozygotes. Those values are population-wide, not individual problems. A within-population screen for fish above all lake-mates on two or more metrics found the six fish below.

- **SAMEA110411134 (FIN-UKO-24): pass with concern (DEC10).**
  - Heterozygotes: ab_mid_def 0.180 against 0.066-0.114 in the seven lake-mates. Both allele-balance tails are about twice the lake-mates' (0.087 and 0.080 against at most 0.053 and 0.039). het_ratio is 1.27 against 1.14-1.19.
  - Homozygotes: other-allele reads rise steadily with cohort allele frequency across all 20 hom_bins. c_hom is 0.0105 against 0.0013-0.0052, err_hom is about zero, and 818 sites have other reads.
  - Kinship: filtered KING is raised with every lake-mate (median 0.069 against 0.010-0.045 for the others).
  - Breadth: heterozygosity is above every lake-mate on 17 of 20 primary chromosomes, so the signal is not regional.
  - Prediction checked: a small admixture of same-lake DNA should raise other-allele reads at common alleles, add allele-imbalanced heterozygotes and raise kinship with all lake-mates. All three are seen.
  - Against: filtered heterozygosity is only marginally high, and the estimated foreign fraction is about 1%.
  - Concern rather than a note, because the kinship distortion survives the standard filters. Concern rather than fail, because most genotypes look ordinary.
  - Next check: read-level allele balance and other-allele reads at sites fixed in the lake-mates, including adjacent sample FIN-UKO-25 (SAMEA110411135, c_hom 0.0052).
- **SAMEA110410961 (FIN-KEV-36): pass with notes (DEC11).**
  - Raw signals: high-ALT heterozygote tail 0.166 against 0.047-0.059, ab_shift 0.128 against 0.052-0.059, and c_hom 0.0071 against 0.0017-0.0026, all genome-wide.
  - Filtered: heterozygosity equals the lake-mates' (0.0186 against 0.0185-0.0189), and kinship with lake-mates is not raised.
  - I first proposed a concern. The reviewer argued for a note, which I accept because the standard filters remove the signal.
- **SAMEA110411459 (SWE-ABB-515): pass with notes.** High-ALT tail 0.100 against 0.016-0.052 and ab_shift 0.122 against 0.033-0.059, on about 470 heterozygotes at 9.5x. Homozygote reads (c_hom 0.0039 against 0.0025-0.0031) and kinship are ordinary.
- **SAMEA110410910 (sam_16-F): pass with notes.** c_hom 0.0105 (cohort maximum) with a clean frequency response over 1,113 sites. This is not a depth effect: the 50x pedigree fish have 0.0006. Allele balance, heterozygosity and kinship are ordinary at 20x.
- **SAMEA110411192 (GER-RUE-24): pass.** ab_mid_def 0.168 and the low tail are raised, but homozygote reads, heterozygosity and kinship are ordinary at 9.5x. One correlated class of evidence is not worth a note.
- **SAMEA110410989 (FIN-KRK-55): pass.** Its raised vis_homref is explained by 31x depth.
- The damage screen shows no outlier: Ti/Tv among skewed heterozygotes is 0.82-1.48 and the C>T private counts are tiny. Transversion-only heterozygosity tracks filtered heterozygosity.

## Kinship calibration (DEC1)

Read from `kinship/kinship.html`, `pairs_stats.tsv` and the within-population backgrounds:

- **Within-population KING backgrounds.** About 0 in marine and outbred groups: FIN-HAM, FIN-HEL, FIN-SEI, GER-RUE, RUS-LEV, SWE-GOT, JAP-BIW. 0.02-0.06 in lake isolates: FIN-KAR, FIN-KEV, FIN-UKO, NOR-UGE. 0.09 in USA-HLA.
- **Between populations** KING is strongly negative, down to -68 for nearly monomorphic Canadian fish. This is structure.
- **Documented calibration (P6 pedigree TVA24, 50x).** Parent and offspring: KING 0.22-0.27 with 18-23 opposite homozygotes in 71,500 sites. Full siblings from an inbred F1 x F1 cross: KING 0.14-0.21 with 339-557 opposites (k0 0.22-0.36).
- **Likely first degree** therefore needs KING well above the population background, with opposite homozygotes cut to about a quarter to a third of the population's other pairs, stable across depth settings.
- **Whole-row shift:** FIN-UKO-24 (raised, DEC10). There are no depressed rows apart from the near-monomorphic fish.
- **Insufficient kinship information.** In the nearly monomorphic FIN-PYO pond (SAMEA110411013, SAMEA110411029, SAMEA110411031, SAMEA7092080, SAMEA7129519, SAMEA7129522) and Floatingstone Lake (SAMEA110410803, SAMEA110410805), each fish has only about 150-400 filtered heterozygotes, about half allele-imbalanced. KING among the six FIN-PYO fish runs from -0.33 to 0.17, and opposite homozygotes (14-40 per pair) are too few to tell first-degree relatives from lake-mates. These eight carry `flag: insufficient kinship information`.
- USA-HLA (500-800 heterozygotes, 38-86 opposites per pair) is noisier than other lakes but still informative: no pair departs from a background of 0.03-0.15.

## Relatives and duplicates (DEC2-DEC8)

- **Duplicate (DEC2).** SAMEA110411303 x SAMN16580081 (NOR-UGE-20) is one read set deposited twice. Both sheet runs have 27,659,643 spots and 8,297,892,900 bases, recorded as NextSeq 500 in PRJEB39599 and HiSeq 2500 in PRJNA672863. KING is 0.50, with zero opposite homozygotes and zero discordance. Both records name NOR-UGE-20, so records match. Depth is tied. SAMEA110411303 has the lower F_MISS (0.080379 against 0.0803841) and the more complete record, so it is kept; SAMN16580081 fails as its duplicate.
- **TVA24 pedigree (DEC3).** Close relatives, recorded and confirmed. All four fish are captive, so this has no effect on the cohort.
- **DEN-NOR SAMEA110410840 x SAMEA110410844 (DEC4): close relative.** KING 0.256 (dp6 0.272, dp10 0.268, Tv 0.256). The third DEN-NOR fish gives 0.005-0.014 with each, and k0 is 0.24 against 0.87-0.88: the full-sibling pattern. Both fish are about 9x, but dropout would add opposite homozygotes, not remove them.
- **SWE-BYN SAMEA110411487 x SAMEA110411488 (DEC5): close relative.** KING 0.254, stable. Opposite homozygotes are 45 against 128-153 in other SWE-BYN pairs.
- **SWE-ABB SAMEA110411447 x SAMEA110411449 (DEC6): close relative.** KING 0.213, stable at 0.21-0.23. Opposite homozygotes are 78 against 208-248. The low PLINK value (-0.024) comes from unfiltered 9x calls.
- **CAN-FLO SAMEA110410803 x SAMEA110410805 (DEC7): uncertain, recorded.** These are the only two fish from the lake. KING 0.25 rests on 85 shared heterozygotes and 4 opposites, moves from 0.23 to 0.30 across settings, and has no lake background. Fewer heterozygotes means more shared artefacts, so the value is expected to be inflated.
  - I first leaned to first degree because 0.25 exceeds every pair in FIN-PYO and USA-HLA. The reviewer judged that the mere possibility is not enough to separate them (POLICY 41), and I agree that neither reading is favoured.
  - Both are admitted with the insufficient-kinship flag. Users who want strict pruning should keep only one.
- **Weaker ties (DEC8).** These are uncertain, leaning weaker, and recorded only:
  - FIN-PYO-57 x FIN-PYO-59 (SAMEA110411029 x SAMEA110411031, 0.168) and FIN-PYO-1 x FIN-PYO-12 (SAMEA110411013 x SAMEA7129519, 0.165): opposite homozygotes are not reduced against the other FIN-PYO pairs.
  - FIN-UKO-24 x FIN-UKO-25 (SAMEA110411134 x SAMEA110411135, 0.104): FIN-UKO-24's whole row is shifted (DEC10).
  - All other leads are background within a population, or extreme partners across populations.

## Default cohort (DEC13, DEC21)

| Step | Fish |
|---|---|
| Sequenced | 150 |
| Pass QC (duplicate copy SAMN16580081 removed) | 149 |
| Wild | 145 |
| Candidates (FIN-UKO-24 concern removed) | 144 |
| Selected | 141 |

The three close-relative pairs each lose one fish: SAMEA110410840, SAMEA110411447 and SAMEA110411488.

Ten fish have filtered F at or above 0.90 and are admitted by `kinship/selection.tsv` under DEC13: CAN-FLO SAMEA110410803 and SAMEA110410805, CAN-TEM SAMEA110410821, FIN-PYO x6, and USA-HLA-3 SAMEA110411637. They are wild pond and lake isolates sequenced at 9-12x, whose lake-mates share the same homozygosity (USA-HLA lake-mates 0.887-0.898). None is a laboratory doubled haploid, and duplicates were checked separately (none). The FIN-PYO and CAN-FLO fish also have insufficient kinship information, so undetected close relatives among them cannot be excluded.

No extended family needs thinning. FIN-UKO's raised PLINK values come from the sex chromosome (whole panel) and from FIN-UKO-24, and USA-HLA shows only lake background.

The cohort spans the three European groups and four non-European lineages (see DEC14), so analyses should split it by `populations.tsv`.

## Populations (DEC20)

There are eight populations, following P1 and P5 and matching the report PCA:

- **Western European lineage** (PC1 negative).
- **Baltic and Skagerrak admixture zone**, the WL x EL gradient. It includes the Tvärminne pedigree and the Helsinki parents.
- **Eastern European lineage**: Fennoscandian ponds and lakes and the White Sea (PC1 positive).
- **Japan (Hokkaido)**, including the Shiomi River fish.
- **Lena River.**
- **Alaska.**
- **Central Canada (Floatingstone Lake)** and **Eastern Canada (Lac Témiscouata)**. These two are kept apart: IBS0 between them is 0.24, as high as between any two groups.

PP-FRA-MAR-03 joins the WL by genetics: its nearest fish are the BEL-MAL fish and it sits with them in the PCA. NOR-UGE stands apart on PC3 as a drifted lake. The European lakes are strongly drifted subpopulations within their lineages. The duplicate copy SAMN16580081 is listed once, through SAMEA110411303.

## Independent check

A Fable reviewer read the rules and evidence without my answers (read-only) for six questions. It agreed on:

- the duplicate and the kept copy;
- the TVA24 types and relationships;
- FIN-UKO-24 as a concern;
- notes or passes for SWE-ABB-515, GER-RUE-24 and sam_16-F;
- the DEN-NOR, SWE-BYN and SWE-ABB close relatives;
- the FIN-PYO and FIN-UKO weaker ties;
- inclusion of the haploid-like fish;
- wild origin for the RUS-LEV CG, B and F4M fish.

Its disagreements and my responses:

1. FIN-KEV-36: it read a note, not a concern. I accepted this.
2. CAN-FLO pair: it read `record` rather than `separate`. I accepted this.
3. Insufficient-kinship flags: it suggested them for FIN-PYO and CAN-FLO, which I accepted. It also suggested one for the singleton CAN-TEM. I did not add that: CAN-TEM has 149 scorable partners, all clearly unrelated, and no lake-mates to be related to.
4. Divergent flag: it leaned to a divergent flag for CAN-FLO (CAN-TEM borderline). This is left open as DEC14 for a human, with the interim "no flag".

## Sign-off

- Date 2026-12-21, reviewer v2-b9, baseline commit d429668 (SPEC 0.2, rulings up to POLICY 55).
- Sources checked: P1-P18, D1-D3 (`sources.tsv`); Europe PMC full-text searches for every BioProject, study, submission and example run and BioSample accession (`bioprojects.tsv` searched).
- Remaining gaps:
  - P7 (Yamasaki et al. 2020) full text not obtained: data statement, capture details and species identification of the Shiomi River fish.
  - P2 (Kivikoski et al. 2021) published version not obtained; preprint P3 read.
  - The meaning of the CG, B and F4M series in RUS-LEV names is not given in any source.
- Independent check: Fable reviewer on six consequential questions (above). Outstanding human review: DEC14.
- Counts: sequenced 150, QC pass 149, passing wild 145, candidates 144, selected 141.
- Open decisions: DEC14.
- Validation: `python3 src/validate.py pungitius-pungitius` gives 0 errors, 0 warnings.
- Report inspected (report.html text and papers.md):
  - The usable-sample cascade reads 150 / 149 / 145 / 144 / 141.
  - Collections are by source paper; P2 and P7 are shown as unavailable.
  - DEC14 is listed as open.
  - Figures: map (1 fish without coordinates); PCA with 142 fitted, 6 projected and 2 omitted; relatedness with the three left-out fish; heterozygosity with 150 of 150 filtered estimates.
  - The population counts add up to 141.
