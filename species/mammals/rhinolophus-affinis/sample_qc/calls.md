# Judgement calls: Rhinolophus affinis

Fresh review under SPEC 0.2 by v2-b61, 2026-12-22.

The sheet has 24 samples, all individual Illumina WGS:
- **PRJNA993631** (Shaanxi Normal University), the data of P1 (Zhao et al. 2024, Zoological Research). It holds P1's genome bat SAMN36405434 and its 21 resequenced bats S1-S21 (SAMN41257752-SAMN41257772).
- **PRJNA740148** (East China Normal University), the data of P2 (Ding et al. 2021, Frontiers in Zoology). It holds 190116 (SAMN19821493) and 190117 (SAMN19821494).

The mapped assembly GCA_043728065.1 is Bat1K's, from SAMN33388345, a bat from Shiwandashan, Guangxi. That animal is not on the sheet, so no sample is a `genome sample`.

## Sources and data types (DEC10)

**PRJNA740148** is P2's. P2's data statement names it, and P2 sequenced two of its ten Anhui bats, Him-16 and Him-17, at "~ 30 Gb" each on HiSeq X Ten. The records tie 190116 to Him-16 and 190117 to Him-17:
- replicate "mitonuclear mismatch" and "mitonuclear match" respectively;
- adult male, muscle;
- the 16/17 in the names.

**PRJNA993631** is P1's for 20 of its 22 sheet samples:
- P1's data statement names the project and the genome assembly JAUKPG01.
- JAUKPG01 is GCA_040057535.1, built from SAMN36405434 [D3].
- The 21 resequenced BioSamples carry the RAF1-RAF21 names of P1's GSA deposit, which links P1 [D4].

**PRJNA993631 S4 and S5 (`sample_match` to P2).** The runs of SAMN41257755 (S4) and SAMN41257756 (S5) are P2's reads re-deposited, not new sequencing:
- Their spot counts are within 0.013% and 0.057% of the PRJNA740148 runs.
- Their read length is 298 against 300, consistent with light trimming.
- The pipeline genotypes of each pair are identical.
- P1's Table S1 gives the original names of its samples 4 and 5 as 190116 and 190117.
- P1 credits X. Mao, P2's corresponding author, with its samples.

P1's methods say "we generated approximately 30 Gb" for every sample, and its data statement covers the deposit. But the evidence shows these two read sets were generated for P2, so P2 is the source and P1 a reuse for these two runs. The alternative reading, P1 as the source with `data_availability`, would change no sample decision. Confidence is high that the reads are P2's.

**Data type.** All 24 are `WGS`, `pool_seq = no`. Every source describes one library per bat. SRA instrument labels disagree with the papers:
- HiSeq 2000 in SRA for P1's resequencing, which P1 says was HiSeq 4000;
- HiSeq 2000 in SRA for P1's genome short reads, which P1 says were NovaSeq 6000;
- SRA `LibrarySelection` PCR for P2's library kit.

None of these bears on data type.

**Not obtained.** The NGDC BioSample records of P1's GSA deposit (empty server replies) and the GSA run pages (browser check) [D5]. They might hold per-sample localities, dates and sexes that the NCBI records lack.

## Matching S1-S21 to P1 Table S1 (DEC6)

The NCBI BioSamples carry only S<n>, RAF<n> and patagium<n>. Their locality and date fields are placeholders. P1's Table S1 lists 21 bats (original name, ZJ name, subspecies, depth) but no S or RAF codes. The question is whether S<n> is row n. The evidence for it:

- **Count.** 21 BioSamples and 21 rows; P1's GSA deposit uses RAF1-RAF21 [D4].
- **Anchors.** Rows 4 and 5 are 190116 and 190117, and S4 and S5 carry exactly those bats' reads.
- **Subspecies blocks.**
  - Rows 6-10 (hainanus) are exactly the five genetically distinct, low-diversity bats S6-S10.
  - Rows 11, 12, 15 and 16 (macrurus) are exactly the second distinct group: S11, S12, S15 and S16.
  - No permutation that moves bats across blocks fits.
- **Per-sample depth** (rows 1-3 and 6-21).
  - P1's mean depth correlates with the pipeline depth at r = 0.90; one-row shifts give r = 0.02 and 0.14.
  - For 17 of 21 rows, P1's depth is 1.11-1.13 times ours.
  - S10, S19 and S20 (ratios 1.05, 0.98, 1.02) and S5 (0.89) deviate. No swap within the table restores the ratio for them.

**Call:** S<n> = row n. The match is secure for S4 and S5 and for the subspecies blocks. Individual assignments within blocks rest on numbering and depth only.

**Used:**
- the subspecies note;
- the populations;
- the Anhui origin of S1-S3 (below).

**Not used:** any individual property from P1, which has none beyond original names and depths.

`attention` marks the match as inferred on every S sample. Reproducible check: `investigations/table_s1_match.py`.

## Sample type (DEC4)

All 24 are `wild` with `type_basis = paper`.

- **SAMN36405434.** P1: "a single adult male R. affinis was captured by mist net in a cave in Yunnan". The record agrees: isolate bianfu-2019, Yunnan, 2019-05, male.
- **S1-S21.** P1 sampled 21 bats "from three subspecies ... using a dermatological punch to take 3-mm wing membrane biopsies". These are field samples of natural populations mapped in Figure 1A, all in China.
- **190116 and 190117, and their copies S4 and S5.** P2: "captured 10 adult males of R. a. himalayanus from one cave in Anhui province, China in 2019".

No source mentions captivity, and the records' "unkonwn" birth_location is a template placeholder. No competing origin is plausible for these bats.

## Provenance (DEC7, DEC8, DEC9)

**SAMN36405434 (DEC9; `paper`)**, China: Yunnan, 25.0546, 103.3813. P1's text gives N25°03'16.7", E103°22'52.5" for the capture cave, and the BioSample says Yunnan. P1's Figure 1A draws the genome-bat star in southern Guangxi near the coast. Neither the text nor the record supports that position, and the Figure 1A star sits roughly where Bat1K's mapped reference bat came from (Shiwandashan). The text coordinates are kept. The figure conflict is stated in `location_notes` and `attention`.

**SAMN19821493 and SAMN19821494 (`paper`)**, China: Anhui, from P2's one Anhui cave. SAMN41257755 and SAMN41257756 are the same animals and take the same place (`paper`); their own records have no geography.

**SAMN41257752, SAMN41257753, SAMN41257754 (S1-S3; DEC7; `judgement`)**, China: Anhui. Their Table S1 original names are 190103, 190108 and 190112. The 1901xx names are P2's Him-xx bats: rows 4-5 (190116, 190117) are proven to be Him-16 and Him-17. Him-03, Him-08 and Him-12 are among P2's ten bats from one Anhui cave, and P1's samples were provided by P2's author.

Two predictions were checked and both hold:
1. All three should be male, as all of P2's bats were. All three have one X and Y-like scaffold coverage, although their BioSamples say female.
2. All three should be genetically closest to the Anhui genomes. Each one's highest-KING partner is 190117, and on PC3 they sit with 190116, 190117 and S13-S14, apart from the Yunnan bats.

No coordinates. Confidence: moderate-high. The alternative is a coincidence of names within the same lab's 2019 sampling, which seems unlikely given three of three hits on P2's ten IDs. The genetic check corroborates the prediction; it does not set the place.

**SAMN41257757, SAMN41257758, SAMN41257759, SAMN41257760, SAMN41257761 (S6-S10; DEC8; `judgement`)**, China: Hainan. These are P1's R. a. hainanus rows. P1 calls hainanus "one island subspecies" and "the insular endemic subspecies", and Figure 1A puts the hainanus dot on Hainan Island. The basis is `judgement` because the bats are matched to the rows by number (DEC6). No coordinates.

**Remaining resequenced bats (`paper`)**, China only: S11-S17, S18-S21 excluding the above. P1's map puts all its sites in China. The himalayanus sites are in Yunnan and the Anhui area; the macrurus site is in southern China near Guangxi.

The four himalayanus original names beginning or containing "YN" (YN01jiyinzu, YNTC11, YNYJ14, zhongjuYN03ji; S18-S21) may abbreviate Yunnan, and genetically they group with the Yunnan genome bat. That is not enough to assign a province from a name, so it is not used.

## Species identity and structure (DEC5)

The cohort is three groups that match P1's subspecies.

| Block | Median filtered KING | Range |
|---|---|---|
| himalayanus-hainanus | -1.64 | -1.68 to -1.59 |
| himalayanus-macrurus | -0.93 | |
| hainanus-macrurus | -0.66 | |
| within himalayanus | | -0.08 to 0.00 |
| within hainanus | | -0.02 to 0.00 |
| within macrurus | | -0.06 to -0.01 |

Other measures:
- hainanus bats have filtered F 0.50-0.52 against 0.28-0.32 for all others, and filtered heterozygote rate 0.095 against 0.13-0.14.
- The PCA separates the three (PC1 41%, PC2 11%).
- macrurus has the lowest homozygous-ALT rate against the Guangxi reference (0.06; hainanus 0.11, himalayanus 0.18).

P1 reports the same structure: himalayanus split from the macrurus-hainanus lineage about 0.7-0.9 Ma, macrurus and hainanus about 0.3 Ma, and hainanus bottlenecked after colonising Hainan.

**Call:** no `other species`, no `flag: genetically divergent`, no hybrid flag. The groups are named subspecies of R. affinis documented in the source paper. POLICY 27/48 keeps the divergent flag for divergence beyond population structure that is set apart by genetics alone; here the structure is documented. No source treats hainanus or macrurus as a separate species. Every himalayanus bat has the same KING to each other group (no intermediates), so there is no hybrid signal.

POLICY 48 does not apply to P2's macrurus mitochondrial introgression into Him-16, which is between subspecies. That fact is a plain source-stated note on SAMN19821493 and its copy SAMN41257755.

The record description "Rhinolophus affinis macrurus" on both P2 BioSamples is not a subspecies field, and it contradicts P2's himalayanus nuclear assignment. It is reported in `attention`, with no `recorded subspecies` note.

Confidence: moderate-high. The Fable reviewer agreed at about 70%. It noted that the flag's wording ("a highly structured population") could be read to cover hainanus, and that a source treating hainanus as a species would change the call.

## Sex chromosomes (DEC12)

The panel is chromosomes 1-30 (CM093063.1-CM093092.1) as primary autosomes, X (CM093093.1) as sex-linked, and MT (CM093110.1) as organellar, from the NCBI sequence report [D3]. The QC VCF has no MT SNPs. The reference is male; no Y is assembled.

X depth relative to the autosomes splits the cohort cleanly:
- **One X:** 15 samples at 0.45-0.55.
- **Two X:** 9 samples at 0.85-1.00.

The unplaced scaffold JARCLV010000032.1 (8.1 Mb, 248 QC SNPs) behaves as Y-linked:
- covered in the one-X group (relative depth 0.42-1.08);
- low (0.13-0.39) with no heterozygotes in the two-X group.

It stays unassigned, so it enters the whole panel only.

The three P2/genome-bat males agree with their records. But 9 of the 21 PRJNA993631 resequencing records conflict with the genotypes:
- **Recorded female, but one X and Y-like coverage:** SAMN41257752, SAMN41257753, SAMN41257754, SAMN41257758, SAMN41257769, SAMN41257770.
- **Recorded male, but two X:** SAMN41257757, SAMN41257765, SAMN41257768.

The conflicts do not move bats between subspecies blocks. hainanus has 2 male and 3 female both by records and by genotypes; macrurus records agree. So the sex column itself is unreliable, which is no sign of shuffled runs. For S1-S3, P2's all-male sample agrees with the genotypes, not the records.

Under POLICY 44 and AGENTS, sex labels are not changed and no sample is failed or swapped on this basis. The conflicts are in `attention`. They do not affect the primary panel, which excludes X.

## Kinship calibration (DEC1)

The cohort is all 24 samples: no pools, no non-WGS (`excluded.tsv` is empty). Every sample has 23 scorable partners on about 66,700-89,500 joint filtered sites.

Because between-subspecies KING is meaningless for relatedness, readings are calibrated within groups:
- **Primary-panel ranges for unrelated pairs:** himalayanus -0.081 to 0.002, hainanus -0.024 to -0.003, macrurus -0.058 to -0.014.
- **Within himalayanus, mild east-west structure:** Anhui-area against Yunnan-area bats -0.08 to -0.05; within each side -0.04 to 0.00. This is the PC3 split.

**Group-only background runs** (`kinship.py --background`, members as in `comparison_groups.tsv`, the duplicate copies left out of the himalayanus background) give k0 0.98-1.08 for the closest pair of each group:
- hainanus SAMN41257758-SAMN41257761 (KING -0.003, k0 1.01);
- himalayanus SAMN19821493-SAMN19821494 (0.002, 0.99);
- macrurus SAMN41257766-SAMN41257767 (-0.014, 1.04).

These are the expectations for unrelated bats.

**Result.** Apart from two pairs at KING 0.5000 with zero opposite homozygotes (below), no pair approaches any first- or second-degree pattern. The highest other value is 0.002. P2's Him-16 and Him-17, from one cave, are unrelated (0.0019; k0 0.99 on the himalayanus background). There are no whole-row shifts; median KING tracks group membership. Primary and whole panels agree: max non-duplicate KING 0.002 primary, -0.005 whole. The dp6, dp10 and transversion-only settings agree.

The 24 lead pairs drafted from highest-KING and lowest-IBS0 flags are all `unrelated or distant`, `none`.

## Duplicates (DEC2, DEC3)

**SAMN19821493 and SAMN41257755** (190116 / S4), and **SAMN19821494 and SAMN41257756** (190117 / S5): `same genome`, `same_animal = yes`, `records = compatible`.

The evidence for identity:
- filtered KING 0.5000;
- 0 opposite homozygotes over 88,053 and 89,405 joint sites;
- 11,923 of 11,924 heterozygotes shared (first pair);
- discordance 0.0000 and 0.0001;
- identical at every setting and on the whole panel;
- run spot counts within 0.013% and 0.057%;
- duplicate rates 12.82/12.82% and 19.09/19.08%.

No relative or technical artefact explains this: it is the same read set.

The records describe one animal each. P1's Table S1 maps rows 4-5 to 190116 and 190117, and sex agrees (male by records and X dosage). The tissue differs ("patagium4/5" on the re-deposit against "muscle" on P2's records). P2 sequenced muscle, so the re-deposit's tissue is a template value. That makes the records `compatible`, not `conflict`; tissue feeds no provenance, type or QC call.

The keep rule takes the higher mean depth: SAMN19821493 (15.29 against 15.25) and SAMN19821494 (17.78 against 17.73). No exception is needed: the kept records are the original deposits with the correct tissue and instrument.

Reviewer records:
- REV1 accepted the `king:duplicate` proposals.
- REV2 rejected the proposals but entered manual duplicate calls with the same keeps. Its reason for SAMN41257756 names SAMN19821493 where SAMN19821494 is meant, a copy slip.

The Fable reviewer agreed: same genome, very high confidence; `compatible`, with `match` defensible; the same keeps.

## DNA quality (DEC11)

All 24 pass the fixed criteria: F_MISS 0.021-0.035, mean depth 10.7-20.1×, no counted reviewer calls.

The genotype-level screen is ordinary within every comparison group:
- ab_shift -0.007 to 0.012;
- het_ratio 0.98-1.04;
- ab_low_tail 1.2-2.2% and ab_high_tail 0.6-1.3%;
- hom_mixed under 0.06%;
- private allele-balance outliers in line with shared ones, except in the duplicate copies, which have almost no private sites.

No damage signal:
- C>T skew fraction 0.22-0.33, with the lowest in the P2 HiSeq X library and its copy;
- Ti/Tv of all and skewed heterozygotes about 2.1-2.5;
- transversion-only heterozygosity changes of -0.006 to 0.002.

Filtered F 0.50-0.52 for the hainanus bats reflects that population's low diversity against cohort allele frequencies; filtered F is 0.28-0.32 elsewhere at the same depths. It is not a sample problem. The two P2 libraries and their copies have higher duplication (13-19%), from their PCR library kit, which is not a QC failure.

No concerns, no notes.

## Default cohort (DEC13)

22 selected: every passing wild sample. The only exclusions are the duplicate copies SAMN41257755 and SAMN41257756, which fail QC.
- No `separate` links remain among passing bats.
- No sample is the mapped assembly's animal or its parent.
- No flags.

The set spans three subspecies (himalayanus 13, hainanus 5, macrurus 4) and must be analysed by population. macrurus has only four bats from at least two sites (PC4 pairs S11-S12 against S15-S16).

## Populations (DEC14)

Three populations, matching P1's subspecies:
- **himalayanus:** 15 samples, including the two duplicate copies and P1's genome bat. P1 does not assign the genome bat to a subspecies; it groups genetically with himalayanus, and Yunnan lies inside P1's mapped himalayanus range.
- **hainanus:** 5 samples.
- **macrurus:** 4 samples.

P1 supports independent histories: different split times, a hainanus bottleneck, and K=2 grouping macrurus with hainanus. Our genetics agree: between-group KING -0.66 to -1.64, against at most -0.08 within. hainanus and macrurus are kept apart despite P1's K=2 because they are as differentiated from each other as the KING ranges show, and hainanus has its own bottleneck history.

Residual structure inside himalayanus (Anhui area against Yunnan, PC3 4%) is treated as isolation by distance within one population, as P1 does.

## Independent review

A Fable reviewer, read-only, was given the evidence and rules but not my calls. It answered three questions: the duplicates, divergence or species, and sample type. It agreed on all three:
- **Duplicates:** same genome, `compatible`, the same keeps.
- **Divergence:** no flag, at moderate confidence.
- **Sample type:** all `wild` by `paper`.

It independently found:
- the sex-record conflicts (the same nine samples);
- the Figure 1A star position;
- REV2's copy slip;
- the covered-bases gradient by subspecies.

There was no disagreement. Its one reservation, on DEC5, is recorded above.

## Figures

- **Map** by population: provenance at country, province or point level.
- **PCA (1-2, 1-3)** by population: the three subspecies and the himalayanus east-west split.
- **Relatedness:** only the duplicate pairs stand out.
- **Heterozygosity (compare)** by population: the hainanus F offset is a population effect.

## Sign-off

- **Date and reviewer:** 2026-12-22, v2-b61. Baseline commit `d429668`.
- **Sources checked:**
  - P1 (full text, PDF, Tables S1-S24, Supplementary Materials, Figure 1);
  - P2 (full text and Additional files 1-9);
  - P3 (read, rejected);
  - ENA reports, BioProject XML and NCBI assembly reports [D1-D3];
  - NGDC PRJCA026695 [D4];
  - Science Data Bank metadata;
  - GitHub GanglabSnnu/rafproj.
- **Gaps:**
  - NGDC BioSample and GSA records of P1's deposit not obtained [D5]; they might give per-bat localities and sexes.
  - No per-bat sites for 16 of P1's 21 bats.
  - Within-block S-to-row assignment is inferred.
- **Independent check:** Fable reviewer on DEC2-DEC5; agreed. No outstanding review need beyond a human look at DEC5 if desired.
- **Counts:** sequenced 24; QC pass 22; passing wild 22; candidates 22; selected 22.
- **Open decisions:** none.
- **Validation:** `validate.py` reports 0 errors and 0 warnings.
- **Report:** `report.html` and `papers.md` inspected. Checked:
  - the usable count, 24 to 22 (the only loss is the 2 duplicate copies);
  - six collection rows by source paper, BioProject and group (the two himalayanus place rows of P1 shown as one);
  - 14 settled decisions, none open;
  - QC failures: the two duplicates;
  - map, PCA, relatedness and heterozygosity figures with captions;
  - three populations;
  - grouped notes for reanalysis: the inferred Table S1 match, the sex conflicts and record oddities.
