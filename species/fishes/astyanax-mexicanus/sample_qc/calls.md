# Astyanax mexicanus: judgement calls

Fresh review under SPEC 0.2 by v2-b12, 2026-12-21. 149 sheet samples in 8 BioProjects, mapped to the surface-fish
assembly GCA_023375975.1. Decision IDs refer to `decisions.tsv`. Sources: `sources.tsv`; reading notes:
`papers_notes.md`. Custom analyses are in `investigations/` (run each with `python3 <script>` from the repository
root; they read only `kinship/` tables).

## Sources and BioProjects

- PRJNA260715 (P1, data statement), PRJNA339312 (P2, BioProject link), PRJNA606808 (P9, data statement),
  PRJNA533584 (P6, BioProject link), PRJNA734455 (P8, BioProject link), PRJNA89115 (P7, data statement; that
  SAMN08200084 is P7's polishing library of Asty152 is inferred from the fish, project and platform).
- PRJNA558458 splits three ways: 101 samples listed in P3 Supplementary Data 1 (P3 data statement); SAMN13339086
  (Sabinos_T3076_S26), whose generation P2 describes by name although P3 lists it too; and the eight laboratory F0/F1
  fish, for which no source paper was found (DEC22): P4 lists the F0 WGS by SRA sample accession and attributes it to
  "Moran et al. 2023", but P3 does not list these fish, and no paper mentions the F1 WGS.
- **PRJNA899818 (data_availability, DEC27 superseding DEC23).** Update 2026-12-23: P5's supplement Table S2 (the
  per-sample table its data statement calls Data Table S1) lists the five Chica WGS libraries (Chica-1-POG to
  Chica-5-POG) as "This study" under PRJNA899818, so the link is now stated, not inferred. Its sequencing-service
  entry for them (UMGC) conflicts with the BGI run design and methods and is read as a slip. The earlier inference,
  kept for the record: P5's data statement names PRJNA899818 for its RADseq; the WGS BioProjects
  are in Data Table S1, which could not be obtained. The project holds RADseq runs and these five WGS runs, whose
  experiment design repeats P5's BGI sentence ("fin clips fixed in ethanol ... BGI Americas ... X-ten"); the submitter
  is UNAM with CONACYT/PAPIIT grants, P5's senior author is Ornelas-García and the library names end "POG". Two of the
  five genomes are P2's wild-caught Chica fish (DEC9, DEC10), consistent with P5's reuse of the same collections.
  Confident that P5 generated them; Data Table S1 would confirm.
- Obtained 2026-12-23 and filed: P1 supporting information (Tables S1-S3), P5 supporting information (Tables S1-S8)
  and the P2 Dryad read-count table. None changes a QC, type or location call: P1's tables give coverage and BioSample
  names but no per-fish years or localities, P5 Table S1 has localities without coordinates, and the Dryad table
  confirms read counts (R1 = SRA spots) and library preps (Sabinos1 10X). P5 Table S2 also marks the PRJNA558458
  samples "This study"; P3 stays their source (data statement; bioprojects.tsv rejected column).

## Run files under another BioSample (DEC8; SAMN13339115, SAMN13339116, SAMN13339122, SAMN13339123)

The NCBI SRA records of the PRJNA558458 runs SRR10501645-SRR10501659 give the original FASTQ file names. In 14 of 15
runs the files are named for a different fish from the run's BioSample (only SRR10501655, Palmaseca_T5518_S10,
matches). On the sheet:

| BioSample | label (recorded cave) | run | files named for | cave of the data |
|---|---|---|---|---|
| SAMN13339128 | T5805_Yerbaniz_S25 | SRR10501645 | Yerbaniz_T5809_S6 | Yerbaniz |
| SAMN13339127 | T5802_Yerbaniz_S16 | SRR10501646 | Yerbaniz_T5808_S5 | Yerbaniz |
| SAMN13339126 | Yerbaniz_T5809_S6 | SRR10501647 | Yerbaniz_T5806_S4 | Yerbaniz |
| SAMN13339125 | Yerbaniz_T5808_S5 | SRR10501648 | Yerbaniz_T5804_S3 | Yerbaniz |
| SAMN13339124 | Yerbaniz_T5806_S4 | SRR10501649 | Yerbaniz_T5800_S7 | Yerbaniz |
| SAMN13339123 | Yerbaniz_T5804_S3 | SRR10501650 | Tigre_T5893_S2 | **Tigre** |
| SAMN13339122 | Yerbaniz_T5800_S7 | SRR10501651 | Tigre_T5891_S1 | **Tigre** |
| SAMN13339121 | Tigre_T5893_S2 | SRR10501652 | T5890_Tigre_S14 | Tigre |
| SAMN13339120 | Tigre_T5891_S1 | SRR10501653 | T5885_Tigre_S28 | Tigre |
| SAMN13339119 | T5890_Tigre_S14 | SRR10501654 | T5884_Tigre_S26 | Tigre |
| SAMN13339118 | T5885_Tigre_S28 | SRR10501656 | T5883_Tigre_S23 | Tigre |
| SAMN13339116 | T5883_Tigre_S23 | SRR10501658 | T5805_Yerbaniz_S25 | **Yerbaniz** |
| SAMN13339115 | T5881_Tigre_S20 | SRR10501659 | T5802_Yerbaniz_S16 | **Yerbaniz** |

Independent of the file names, P3 Supplementary Data 1 gives each named fish a read count that equals the size of the
run holding its files, not the run P3 lists beside it (e.g. P3 "Tigre_T5893_S2 ... 196,196,562 ... SRR10501652";
SRR10501650 has 2 x 98,098,281 spots). Prediction before looking at genetics: SAMN13339122 and SAMN13339123 should
cluster with El Abra cave fish (Tigre) and SAMN13339115 and SAMN13339116 with Yerbaniz-Japonés; the other block samples
with their recorded cave. The pipeline PCA (PC4: Yerbaniz-Japonés about +0.014, El Abra about -0.055) and the report
PCA both show exactly this. The two accounts are probably not fully independent (one submitter spreadsheet may underlie
both), but the PCA test is a separate check. Call: the data are the fish named by the files; sample IDs and labels
kept; the four cross-cave samples take the cave of the data with `location_basis = judgement` and both accounts in
`location_notes`; within-cave shifts change nothing but are noted in `attention`. Confidence: high for the cave level.
The independent reviewer agreed. The data of SAMN13339121 (files T5890) and SAMN13339122 (files T5891) look alike on
1,804 sparse sites (DEC14); see Kinship.

## Sample type

- Field collections, `wild` by paper: P1 cave and surface fish (Choy, Pachón, Rascón 2013; Molino 2005; Tinaja 2002 and
  2009), P2 Chica and Los Sabinos fish, P5 Chica vouchers, P3 population samples (P3 natural-population sampling under
  collecting permits; P5, the companion study of the same collections, says its WGS fin clips came from wild-caught
  fish; P10 calls the data "field-collected").
- **Gross and Boro samples, `wild (possible)` (DEC15):** SAMN30594053, SAMN30594054, SAMN30594055, SAMN30594071 (Gross)
  and SAMN30594026, SAMN30594051, SAMN30594056, SAMN30594069 (Boro). P3 lists them as population samples, but the name
  suffixes point to the Gross and Borowsky laboratories, which also keep laboratory stocks of these caves, and no source
  states wild capture. The three Pachón Gross fish form a family (one likely parent-offspring pair, one first-degree
  pair), which fits a stock or a field family equally. SAMN30594069's genome is the major genome of P1's
  Borowsky-collected Tinaja_E library (DEC13), which leans it towards wild, but the mixed library cannot carry a firm
  type. Independent reviewer agreed.
- **Texas_Surface SAMN03734634, `captive (possible)` (DEC16):** P1 sequenced the Texas population that "has been the
  focus of many QTL studies" and lists a 1994 Pecos drainage collection; sequencing was about 20 years later.
  Preferred: a laboratory fish of the Texas stock; competing: a stored 1994 field sample. Provenance (Pecos drainage)
  holds under either. Moot for QC (fails, DEC5). The independent reviewer reached the same type; I had first
  considered `wild (possible)`.
- **Aquarium-shop fish SAMN14118023, SAMN14118360, SAMN14118361, `bred line (possible)` (DEC17):** bought from an
  aquarium shop in Brazil, where the species is not native; genetics place them with El Abra cave fish. A wild import
  is implausible; pet-trade line against other captive stock is the open question. No provenance.
- Laboratory fish (DEC18), `captive`: F0 parents SAMN13339077, SAMN13339078, SAMN13339079 (P4 lab-reared; `lab stock`,
  provenance of the colony founders); F1 crosses SAMN13339080, SAMN13339081, SAMN13339083, SAMN13339084, SAMN13339085
  (flag lab cross, no provenance); SAMN08200084 (Río Sabinas x Río Valles cross per its BioProject, flag lab cross);
  Pachón genome fish SAMN01780245/SAMN01780250 (P6: laboratory offspring of two wild-caught Pachón parents). The
  Surface F0 female has half the homozygous-ALT rate of other surface fish (0.042 against about 0.08), so it may be
  related to the laboratory Río Choy female of the mapped assembly, but it is not that animal (rate not near zero)
  and no source documents a relationship; no `genome sample` note anywhere.
- Pools SAMN18310658, SAMN18310659: `captive` lab stock (P8; pools of 91 and 81 exceed the 40 wild fish P8 had).

## Data type

13 samples are `WGS: 10x`: P3 Supplementary Data 1 gives "Chromium 10X" and every sheet run's SRA design is "10X
Chromium Genome Prep" (D1). All other runs are ordinary WGS (TruSeq Nano, BGI, HiSeq fragment libraries; the Pachón
genome-project runs are short-insert fragment libraries, not mate pairs). Pools: SAMN18310658 and SAMN18310659 (DEC19).

## DNA quality

Comparison groups: populations (by the fish in the data), library protocol (10x, Herman HiSeq 2000, BGI X Ten, UMGC
TruSeq Nano) and the low-genotype-depth Tigre set (`kinship/comparison_groups.tsv`). Region checks: per-chromosome
het rate, depth and skew from `kinship/chromosome_stats.tsv`.

### 10x libraries fail (DEC2)

SAMN13911671, SAMN13911672, SAMN13911673, SAMN13911674, SAMN13911675, SAMN13911677, SAMN13911679, SAMN13911681,
SAMN13911682, SAMN13911687, SAMN13911689, SAMN13911691, SAMN13911694.

- Observation: missingness 0.24-0.28 against 0.13-0.15; median genotype depth about half the mean depth; raw
  allele-balance tails 0.11-0.29 / 0.07-0.34 against about 0.04-0.15 / 0.01-0.09; heterozygote Ti/Tv 0.86-0.98 against
  1.01-1.10; more filtered heterozygotes than standard libraries of the same population (paired ratios from
  `investigations/het_ratio_by_population.py`: Molino1B 1.87, Molino2B 1.61, Molino4B 1.44, Tigre2 2.06, Vanquez3 1.35,
  Escondido2 1.26, Japones3B 1.19, Pachon2B 1.18, Rascon2 1.16, Rascon3B 1.15; Tinaja2B and Tinaja3 1.0 against mixed
  9x and 24x peers but 1.4-1.6 in filtered het rate against the 24x BGI Tinaja fish; Japlin1 has no peers). Filtered F
  drops accordingly (Molino 0.83-0.87 against 0.91-0.94; Escondido2 0.88 against 0.91-0.93).
- Prediction and test: a technical cause predicts the excess in the same fish's 10x library but not its standard one.
  Escondido2 (10x) and Escon_3 (SAMN30594036, BGI) are one genome (DEC12): on the same 43,854 sites Escondido2 has
  685 heterozygotes against 597, 133 of them absent from Escon_3, filtered F 0.881 against 0.920, tails 0.245/0.269
  against 0.148/0.070, missingness 0.262 against 0.143. Regional check: heterozygote excess on all 25 chromosomes
  (e.g. Molino1B 0.054-0.073 per chromosome against Molinos_D3POG 0.020-0.045). PCA placement ordinary.
- Call: fail by judgement, `excess heterozygous calls with widespread allele-balance distortion`. The defect is
  protocol-wide and genome-wide; in these low-diversity populations (heterozygosity about 1-5%) it inflates
  heterozygosity by 15-90% after standard filters, which makes ordinary use (diversity, kinship, demography)
  unreliable. Adjacent outcome (concern) fits less well because the same-fish comparison already shows the defect is
  in the genotypes. Cause unresolved; a linked-read library processed as ordinary WGS (barcodes untrimmed) is one
  possibility, and special processing might recover the data, which would need a new assessment. Least material in
  Japlin1, Rascon2 and Rascon3B (independent reviewer would accept concern for those); kept in one decision because
  the defect is shared. Tigre2 also has raised heterozygosity on four chromosomes beyond the 10x excess (possible
  introgression, not pursued because the sample fails).
- Reviewer calls: one REV2 missingness proposal each is uncounted under the 10x exception (listed in `qc_evidence`).

### Six low-genotype-depth Tigre libraries fail (DEC3)

SAMN12478792, SAMN12478793, SAMN13339118, SAMN13339119, SAMN13339120, SAMN13339121. Pipeline mean depth 11.2-15.1x
passes criterion 2, but median genotype depth at the QC SNPs is 2-4x on every chromosome, only 0-5,742 of 95,591 sites
pass genotype filters (about 64,000 for the standard Tigre and Yerbaniz fish of the same batch), properly paired
reads 68-86% and covered bases 1.17-1.22 Gb against about 1.30 Gb. Current genotypes are unusable whatever the cause
of the gap between read depth and genotype depth (unknown). Phrase avoids the table's `low depth` wording, which
would print the misleading mean depth. SAMN12478792 has no scorable kinship partner and carries `flag: insufficient
kinship information`. Independent reviewer agreed.

### Tinaja_E SAMN03421323 fails as mixed DNA (DEC4)

- P1 calls Tinaja E a recent hybrid (ADMIXTURE). Prediction for a true hybrid: balanced heterozygotes and at most half
  of any sampled relative's heterozygotes. Observed: 1,242 of Tinaja_1Boro's (SAMN30594069) 1,275 heterozygotes are
  heterozygous in E, with 2 opposite homozygotes in 37,170 sites (dp10 1 in 23,945), while E has 2,788
  heterozygotes; E's heterozygote reads lean towards 1Boro's homozygous alleles (directed shift 0.619, n = 1,177/1,163)
  and towards the homozygous alleles of every El Abra cave fish (0.48-0.51); the allele-balance histogram has modes
  near 10-15% and 80-90% with no 50% peak, on all chromosomes, whereas the laboratory F1 cave x surface hybrids of
  this cohort have tails of about 0.02/0.005 and peaked histograms; filtered heterozygosity 0.078 against
  0.029-0.045 for Tinaja peers; PCA displaced towards Rascón-Gallinas.
- Call: fail by judgement, `mixed DNA`: the library holds 1Boro's genome plus a minor, more surface-like component
  (allele fraction roughly 20%), which also explains P1's hybrid signal. High confidence. Independent reviewer agreed.
- Update 2026-12-23 (P1 supplement): the Figure S2 legend gives Tinaja_E's ADMIXTURE split; its text says 22% Tinaja /
  78% Rascón, but its own formula and divergences imply about 78% Tinaja / 22% Rascón, the proportion the mixed-library
  reading predicts. The P1 tables add only coverage (Tinaja_E 9.7x, duplicate rate 0.050, like its peers). DEC4 stands.

### Texas_Surface SAMN03734634 fails (DEC5)

At 37x median genotype depth its 4,583 heterozygotes with depth of at least 15 are spread evenly from 10% to 90% ALT
(`kinship/het_hist.tsv`), whereas other deep surface fish (SAMN08200084, SAMN13339079, SAMN13339097) peak at 45-55%;
mid-range deficit 0.558 against 0.03-0.07, skewed share 0.60-0.72 on every chromosome. No partner-directed shift
(only fish of its lineage). A single diploid genome cannot give this distribution; the cause (mixture, pooled
tissue, contamination) is not established, so the phrase is `widespread allele-balance distortion`. P1's "barcoded,
pooled" describes multiplexing, not DNA pooling. Moderately high confidence; independent reviewer agreed.

### Rascon_15 SAMN03421325, pass with concern (DEC6)

Against the two Rascón fish sequenced in the same Herman batch at similar depth (SAMN03024503, SAMN03421324):
allele-balance tails 0.172/0.079 against 0.058-0.071/0.011-0.019, shift 0.125 against 0.046-0.073 (strongest, about
0.20, with its own Rascón-Gallinas population and no single partner), paired heterozygote ratio 1.32, filtered
heterozygosity 0.0696 against 0.061-0.062, histogram with a 10-15% mode the peers lack; PCA ordinary. A minor
same-population second component is credible; heterozygosity is only modestly raised and the comparison rests on two
8-11x peers, so failure is not established. Check: read-level allele balance and a contamination estimate against
Rascon_04 and Rascon_13. Independent reviewer leaned the same way (low-moderate confidence).

### Notes and observations (DEC7)

- `DNA quality note` for Tinaja_11 SAMN03421314 (tails about 0.19/0.20, shift 0.235, normal filtered heterozygosity)
  and Arroyo_1Boro SAMN30594026 (high tail 0.18, shift 0.13 against cave-like Arroyo peers).
- No individual note for the raised high tails (0.22-0.26) of Escon_8, Jineo_1, Jineo_2, Molinos_2Boro and
  Molinos_D3POG: high tail only, shift at most 0.07, normal filtered heterozygosity, in populations with about 1%
  heterozygosity where artefactual heterozygotes dominate the raw tails (AGENTS: do not over-read).
- Tinaja_5 SAMN03421322: mapping 67%, median genotype depth 6x, 17,878 filtered sites; too few tail heterozygotes to
  judge; pass, noted in `attention`.
- Mante_T6156 SAMN12478775 has filtered F 0.34 against about 0.01-0.03 for other Mante fish with ordinary allele
  balance: a biological homozygosity (inbreeding or ancestry) rather than a quality problem; no note.
- Pachon2B SAMN13911679: the SRA run holds 253.9 million reads, P3 reports 565.3 million (fails anyway, DEC2).
- High pipeline F prompts (cave fish 0.7-0.9) are population-wide low diversity, not dropout: depth-matched peers
  agree.

## Kinship

### Panel and calibration (DEC1)

Nuclear panel of chromosomes 1-25 (CM041909.1-CM041933.1): no differentiated sex chromosome is known, the Pachón
B-sex chromosome is supernumerary and absent from the female surface assembly, and BioSamples mostly lack sex. Primary
and whole panels agree on every lead. Calibration (`kinship/kinship.html`, `investigations/within_population_ibs0.py`):
clean within-population medians range from KING -0.10 (Pachón, mixed sources and inbreeding) to 0.14 (Jineo); IBS0 is
read as a fraction of the population median. Whole-row shifts: the 10x libraries, the six low-depth Tigre libraries,
Tinaja_E and Texas_Surface. Documented laboratory pairs (known_pairs.tsv: F0 mother with five F1, cave fathers with
their F1, F1 full and half siblings) behave as expected by opposite-homozygote counts; KING-robust fails for an inbred
cave father with its F1 (KING -1 to -5 with 22-59 opposite homozygotes). The Arroyo median mixes cave-like and
surface-like fish.

### Same genome and possible duplicates

- SAMN05589762 / SAMN32912814 and SAMN05589766 / SAMN32912817 (DEC9, DEC10): P2 wild-caught Chica fish re-sequenced
  by P5 from vouchered fin clips. KING 0.493, 1 opposite homozygote in about 48,000 sites, 98.8% heterozygote
  sharing, unchanged at dp10 and in transversions. Records compatible (same cave, same research group, no conflicting
  field; link undocumented, POLICY 51). Keep the deeper P2 samples SAMN05589762 and SAMN05589766.
- SAMN01780245 / SAMN01780250 (DEC11): KING 0.474, 4 opposite in 46,419; one project whose DNA came from a single
  female (P6), so records match. Keep SAMN01780245 (higher depth).
- SAMN13911671 / SAMN30594036 (DEC12): 3 opposite in 43,854 against about 48 expected at the Escondido median; the
  lower KING (0.42) and heterozygote sharing (0.925) are explained by the 10x excess. Same genome; SAMN13911671 fails
  anyway, SAMN30594036 kept.
- SAMN03421323 / SAMN30594069 (DEC13): uncertain, possible duplicate: E's major genome is 1Boro's, but a mixed library
  cannot meet the same-genome standard (independent reviewer's reading, adopted over my first inclination to call it
  same genome). E fails; 1Boro unaffected.
- SAMN13339121 / SAMN13339122 (DEC14): KING 0.41, 0 opposite, 50 of 52 heterozygotes shared on only 1,804 sites
  (SAMN13339121 at 3x). The files are named T5890 and T5891, so either a duplicate (one fish's DNA in two libraries) or
  close kin; too sparse to settle. SAMN13339121 fails; no effect on SAMN13339122.

### Relatives

- Close relatives, separate (DEC20): Jineo_2 SAMN30594046 / Jineo_5 SAMN30594049 (7 opposite, 0.11 of median, KING
  0.33 against 0.14); Pachon_1Gross SAMN30594053 with Pachon_2Gross SAMN30594054 (3 opposite, likely parent and
  offspring) and with Pachon_3Gross SAMN30594055 (KING 0.32, 0.10 of median); aquarium 1B/2B SAMN14118360 /
  SAMN14118361; documented laboratory parent-offspring and full sibling pairs.
- Recorded weaker or uncertain ties (DEC21): the Herman Tinaja trio SAMN03421314, SAMN03421319, SAMN03421322 (KING
  0.16-0.18, IBS0 0.34-0.66 of median, thin 6-10x data and Tinaja_11's allele-balance excess; one group, uncertain
  leaning second degree); Molino_7a SAMN03024494 with SAMN03024496 and SAMN30594052 (uncertain leaning weaker; both
  9x); Peroles_2 SAMN12478783 / Peroles_7 SAMN12478787 (second degree); Subter_1POG SAMN30594061 / Subter_7POG
  SAMN30594067 (uncertain; admixed cave, ancestry can mimic kinship); Pachon_3Gross SAMN30594055 / Pachon_F2POG
  SAMN30594058 (uncertain); Pachon_2Gross SAMN30594054 / Pachon_3Gross SAMN30594055 (second degree, consistent with
  the Gross family).
- All other leads are population background. In the inbred Guatemala-region caves every pair has KING about 0.1-0.17.

## Default cohort

- Haploid-like wild fish (filtered F 0.91-0.94) of Escondido, Jineo, Molino and Vasquez are admitted by DEC24: every
  member of these populations shares the homozygosity, depth is adequate, PCA positions are ordinary and the only
  duplicate (Escon_3 with the failing Escondido2) is resolved; kinship inference there rests on few heterozygotes.
  Jineo_2 is excluded in `kinship/selection.tsv` (DEC20) so that its first-degree partner Jineo_5 (deeper) is kept.
- Pruning: Pachon_1Gross is dropped for its two first-degree ties. No extended family dominates any population;
  background kinship in small inbred caves is not a reason to thin (DEC25). Result: 107 of 108 candidates, from 12
  population groups; pruned for close relatives, some members may still be related (DEC21 ties).
- Not in the cohort: 26 QC failures, 10 captive fish, Texas (fails), 3 aquarium fish, Rascon_15 (concern).

## Populations (DEC31, superseding DEC30)

The twelve assignments in `populations.tsv` describe major contemporary ancestry groups. The default cohort
has 107 fish. F1 crosses, Texas, Japlin1, aquarium fish, pools and Tinaja_E remain unassigned. The local
comparisons below inform study-specific sampling. DEC31 restores the Chica and Toro split from DEC28.
The four cave-like Arroyo fish remain in Central El Abra (DEC30). See `publication/notes.md`.

### Local comparisons

PCAs used the default fish in each comparison, centred genotypes and mean imputation at variable sites
passing the kinship filters in at least 80% of fish. See `investigations/population_splits.py`.

- **Central El Abra caves (27).** Regional ancestry and the Los Sabinos system [P3:Supplementary Note 1,
  P5:Table S1 and Discussion] support a broad grouping. Four cave-like Arroyo fish separate on local PC1
  and the two Tigre fish on PC2. Tinaja and Palma Seca show finer structure. Jos and Montecillos overlap.
  Including Arroyo raises mean squared dosage correlation between chromosomes above the random-pairing
  baseline from 0.00444 to 0.00752 on 1,870 shared SNPs. The corresponding estimates without Tigre are
  0.00425 and 0.00819. This sensitivity check cannot establish demographic isolation or effective population size.
- **Lineage 1 surface (11).** P5 assigns Arroyo A2POG and B2POG to clade 2C and C4POG, D4POG and E4POG to
  clade 1B. ARROYO3_S13 and Arroyo_1Boro group with A2POG and B2POG in Central El Abra. The three surface-like
  fish group together within Lineage 1 surface, alongside Mante and Río Choy. Location and ancestry both matter.
- **Chica (14) and Toro (3).** The local PCA separates the two caves on PC1 (18.4%, 22,943 SNPs),
  including on the 8,389 fully called SNPs (18.7%). Between-cave divergence exceeds mean within-cave
  diversity on all 25 chromosomes in this panel. The corresponding whole-genome difference in the source
  study is about 20% [P3:Supplementary Data 9]. Both P3 and P5 recognize shared southern El Abra ancestry.
  Across all 107 fish, each Toro fish has the other two as its closest neighbours by root mean squared
  genotype difference, standardized by expected genotype variance at each SNP (at least 80% called,
  minor allele frequency at least 5%, pairwise complete calls). No Toro pair has filtered KING above 0.038
  and each has at least 890 opposing homozygotes. Chica spans two projects. All three Toro fish come
  from one project, so sequencing effects remain possible. Separate the caves while retaining the
  variation within Toro, especially TORO1's greater affinity to central El Abra (DEC31).
- **Escondido (7) and Molino-Jineo (9).** The Escondido split (DEC28) persists on complete calls from the
  BGI subset. PC1 explains 54% of variation across all 16 fish (2,440 SNPs). Mean sequence divergence between
  Escondido and either neighbour is about 50% above mean within-cave diversity, compared with about 1% for Molino
  and Jineo [P3:Supplementary Data 9]. This supports retaining the split despite shared Lineage 1 ancestry.
- Japonés-Yerbaniz and Rascón-Gallinas show little differentiation between localities [P3:Supplementary Data 9].
  Small samples limit resolution. Pachón, Vasquez, Los Peroles and Subterráneo each represent one collection
  locality in the default cohort.

## Report PCA

28,245 sites; 114 fitted, 7 projected (Jineo_2 and the Molino F0 male as haploid-like without inclusion, relatives
set aside), failures and the concern excluded. PC1 25%, PC2 13%. The Tigre/Yerbaniz correction (DEC8) is borne out on
PC4.

## Independent review

A Fable reviewer read the evidence and rules for nine questions without my answers. It agreed on the 10x failure
(moderate, ~65%; would accept concern for Japlin1, Rascon2, Rascon3B), the low-depth Tigre failure, mixed DNA for
Tinaja_E, the Texas failure, Rascon_15 concern (~55%), the DEC8 identity correction, all same-genome calls and the
type calls. Adopted from it: Tinaja_E/Tinaja_1Boro recorded as an uncertain possible duplicate rather than same
genome; Texas typed captive (possible) rather than wild (possible); notes only for Tinaja_11 and Arroyo_1Boro; the
Tinaja trio treated as one uncertain group. It flagged the sparse SAMN13339121/SAMN13339122 match (DEC14) and Tigre2's
four high-heterozygosity chromosomes, both recorded above.

## Sign-off

- Date and reviewer: 2026-12-21, v2-b12. Baseline commit d429668. Fresh review under SPEC 0.2, POLICY rulings 1-55.
- Sources checked: P1-P11 (all eight source BioProjects traced; full texts read; P3 Supplementary Data 1, P4 File S4,
  P2 Table S3), NCBI SRA run packages for 49 sheet runs (D1), ENA reports and experiments (D2, D3), BioProject records
  (D4), assembly report (D5), pipeline PCA (D6), `reviews.json` (2 reviewers).
- Gaps: P1 supplementary tables (reCAPTCHA / HTTP 500), P5 Table S1 and Data Table S1 (Wiley bot check), P2 Dryad
  read-count table (401/403) not obtained; no coordinates for any sample; source of the laboratory F0/F1 WGS not found;
  "Japlin" and "Vanquez" population names unidentified; Gross/Boro provenance unresolved (wild possible).
- Independent check: Fable reviewer on nine consequential questions (see Independent review); its corrections adopted.
  Outstanding review needs: a read-level check of Rascon_15 (concern); confirmation of the 10x failure mechanism would
  only matter if the libraries were reprocessed.
- Counts: sequenced 149; individual WGS 147; QC pass 123; passing wild (wild or wild possible) 110; candidates 108;
  selected 107.
- Open decision IDs: none.
- Validation: `python3 src/validate.py astyanax-mexicanus` 0 errors, 0 warnings.
- Report: `report.html` and `papers.md` built and inspected (usable-count waterfall, collections by source paper,
  26 decisions, QC failures by reason, flags, PCA, relatedness and heterozygosity figures).
- Updated: new papers (P1, P2, P5), 2026-12-23, f-14: filed the P1 supporting information (Tables S1-S3), the P2 Dryad sequencing table and the P5 supporting information (Tables S1-S8); P5 Table S2 states that P5 generated the five Chica WGS runs, so PRJNA899818 is now `data_availability` (DEC27 supersedes DEC23, same paper); no change to QC, type, location or relationship calls; no consequential change, so no independent reviewer was needed; counts unchanged (sequenced 149, QC pass 123, passing wild 110, candidates 108, selected 107); open decisions none.
