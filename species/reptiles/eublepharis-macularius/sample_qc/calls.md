# Judgement calls: Eublepharis macularius (leopard gecko)

Fresh review under SPEC 0.2 by v2-b54, 2026-12-22. Baseline commit `d429668`.

**Summary.** The sheet has 26 samples from four colour-morph or genome projects (P1–P4). Every animal is a
captive-bred pet-trade leopard gecko or a lab-bred descendant of one; none is wild-born.

- **Failures (20)**:
  - 18 libraries pool several animals; three of these are also RAD-seq or RNA-seq.
  - 2 libraries documented as single embryos carry DNA of several animals.
- **Passes (6)**: bred-line adults, each sequenced singly.
- **Default cohort**: empty, because no sample is wild.

## Sample type (DEC2, DEC3)

**The colour-morph projects (DEC2): PRJNA730084, PRJNA983248, PRJNA1225496, 25 samples.**

All are bred line, basis paper.

- **Lemon Frost (P2)**: Mr. Frosty and the founder females came "from a commercial breeder". All other
  Lemon Frost animals are lab-bred descendants of Mr. Frosty's crosses.
- **Mack Super Snow (P3) and the albino families (P4)**: named pet-trade colour morphs, "housed and bred at the
  LANE animal facility". Their offspring were made by deliberate crosses there.
- **Wild-type wording**: "wild-type" and "wildtype" in all three papers name the colour allele or phenotype.
  This includes the P3 "two wild-type females with a heterozygous (mss/+) genotype". The word never describes
  capture.
- **Rule applied**: lab-made offspring of a pet-trade line are bred line (SPEC 6.1.2 rule 1, POLICY 20).
  Offspring carry a deliberate-cross flag.
- **Alternatives**: no source suggests wild capture, so no competing wild origin is plausible. The other
  reading is `captive` (lab stock) for the facility-bred animals. It is less apt, because the parents are
  pet-trade morph animals.

**TG1477, SAMN05601430 (DEC3): bred line (possible), basis judgement.**

- **What P1 says**: the animal "was captive born from 30+ generations of inbreeding of a strain originating
  from animals of Indian origin at the Woodland Park Zoo (Seattle) and imports from Pakistan at the National Zoo
  (Washington, DC)". The source it cites for that history is a herpetoculture book (de Vosjoli, Tremper &
  Klingenberg 2005).
- **Why bred line is preferred**: the cited source places the strain in the captive-bred pet-trade stock, and
  lab-bred descendants of a pet-trade line remain bred line.
- **Competing account**: a laboratory-held inbred strain, which would be `captive` with `lab stock`. P1 does not
  say where the generations were bred. The animal's tissue was taken under University of Minnesota protocols.
- **Effect of the choice**: neither reading makes the animal wild, so it changes no count.
- **Independent reviewer**: preferred `captive` (lab stock), high confidence. It read "30+ generations of
  inbreeding of a strain" as a laboratory strain.
- **Why I kept bred line**: P1's only cited source for the strain is a pet-keeping book co-written by a
  commercial breeder. I used `(possible)` to show the remaining doubt. A human may prefer captive; nothing
  downstream changes.

## Pooling (DEC4, DEC5)

`pool_seq = yes` for 18 samples. In each case the source gives the number of animals per library.

| Project | Samples | Animals per library | Source |
|---|---|---|---|
| PRJNA730084 | SAMN19217405, SAMN19217406, SAMN19217407 (WGS pools) | 63, 25, 71 | P2 Results |
| PRJNA730084 | SAMN19217408 (RAD) | 188 | P2 |
| PRJNA730084 | SAMN19217409, SAMN19217410 (RNA) | several; S5 Fig shows three per genotype | P2 |
| PRJNA983248 | SAMN35723122 (mothers) | 2 | P3 Methods, SI Table S1 |
| PRJNA983248 | SAMN35723123, SAMN35723124 (offspring) | 12, 14 | P3 Methods, SI Table S1 |
| PRJNA1225496 | six offspring pools | 10–20 | P4 Supplementary Table 1 |
| PRJNA1225496 | SAMN46889286, SAMN46889290, SAMN46889294 (parental females) | 4, 3, 4 | P4 Supplementary Table 1 |

**The RAD and RNA runs.**

- **RAD (SAMN19217408)**: the libraries were barcoded individually (Adapterama III), but the submitters put all
  188 animals in one BioSample and one run. The pipeline genotyped that run as one sample, so it combines
  distinct genomes.
- **RNA (SAMN19217409, SAMN19217410)**: each record's sex is "male and female", which shows several animals.
- **Data type** (DEC6): SAMN19217408 is RAD/GBS, and SAMN19217409 and SAMN19217410 are RNA-seq. SRA calls all
  three WGS, which is wrong. They fail on data type as well.

**Parental female libraries (DEC5).**

- **Conflict**: the PRJNA1225496 description lists "two parents" per cross, and the BioSamples carry single
  sexes.
- **Why the P4 table is followed**: it is specific to each library and lists 3–4 pooled females. Its read
  counts equal the SRA runs, which ties the table rows to these runs.
- **Genetics agrees**: these three libraries have heterozygote allele balance and heterozygosity like the
  offspring pools, unlike the single males (investigation below).

## DNA quality: SAMN46889289 and SAMN46889298 fail by judgement (DEC7)

**Question.** Two libraries are documented as single animals. P4 Supplementary Table 1 lists "Homozygous
offspring (1)", and the BioProject lists an "individual homozygous offspring":

- SAMN46889289, Tremp_offspring_Hom
- SAMN46889298, Bell_offspring_Hom

Both are embryos dated 2024. Both pass the three rule criteria, and only REV2 accepted the het flag on each.

**Observation (primary panel, kinship/samples_stats.tsv).** Both libraries lie far outside the six singly
sequenced adults (SAMN05601430, SAMN19217404, SAMN35723121, SAMN46889285, SAMN46889291, SAMN46889295) at
similar depth.

| Measure | SAMN46889289 | SAMN46889298 | Six adults |
|---|---|---|---|
| Median genotype depth | 22 | 17 | 15–38 |
| filtered F | −0.618 | −0.559 | 0.00 to 0.10 |
| het_ratio | 1.56 | 1.51 | 0.80–1.02 |
| ab_mid | 0.36 | 0.35 | 0.74–0.84 |
| ab_low_tail | 0.18 | 0.17 | 0.02–0.03 |
| vis_homref | 0.036 | 0.032 | 0.003–0.008 |
| hom_mixed | 0.0011 | 0.0014 | 0.0003–0.0007 |
| ab_shift | 0.17 | 0.17 | 0.015–0.023 |

Their heterozygote allele-balance histograms are flat from 10% to 90% ALT. The adults show the usual single
peak at 50%.

**Prediction and test.** If these were single diploid animals, their allele-fraction profile would match the
single males. If they hold DNA of several animals, it would match the documented pools.
`investigations/allele_balance_all_samples.py` reads the QC VCF for all 26 samples, pools included: raw calls,
DP ≥ 15, primary panel. Rerun it from the repository root; it prints a TSV.

| Libraries | het rate | hets at 35–64% ALT | hets below 20% ALT | homozygotes with other-allele reads |
|---|---|---|---|---|
| SAMN46889289 | 0.535 | 0.372 | 0.175 | 0.061 |
| SAMN46889298 | 0.515 | 0.361 | 0.167 | 0.073 |
| Six single adults | 0.29–0.33 | 0.73–0.84 | 0.02–0.03 | 0.006–0.015 |
| Six P4 offspring pools (10–20 animals) | 0.49–0.53 | 0.35–0.39 | 0.14–0.18 | 0.058–0.076 |
| Three P4 parental female pools (3–4) | 0.50–0.55 | 0.36–0.39 | 0.16–0.18 | 0.036–0.059 |
| P3 two-female pool SAMN35723122 | 0.499 | 0.377 | 0.126 | 0.030 |

The prediction for mixed DNA holds on every measure. The two libraries are indistinguishable from the offspring
pools of their own project.

**A second, independent line.** The documented fathers can be compared with each library (kinship/pairs_stats.tsv).

| Father | Library | Father's heterozygous sites where the library is heterozygous | Opposite homozygotes |
|---|---|---|---|
| SAMN46889285 | SAMN46889289 | 21,067 of 21,388 (hetconc 0.985) | 2 of 71,928 |
| SAMN46889295 | SAMN46889298 | 19,184 of 20,339 (0.943) | 0 of 67,305 |

- **What a single offspring would show**: it carries one paternal haplotype, so it would be heterozygous at
  roughly half of the father's heterozygous sites.
- **What unrelated adult pairs show here**: 0.34–0.38.
- **Reading**: the libraries carry both of the father's haplotypes almost everywhere. That requires several of
  his offspring, or his own DNA, in the library.

**Regional check (SPEC 7.1).** The excess is genome-wide. In kinship/chromosome_stats.tsv, all 19 chromosomes
show it for both libraries.

| Measure | Two libraries | Single adults |
|---|---|---|
| Heterozygote rate | 0.29–0.58 | 0.15–0.37 |
| Share of heterozygotes outside 35–64% ALT | 0.52–0.73 | 0.22–0.33 |

**Alternatives considered.**

- **Outbred or divergent ancestry**: this raises heterozygosity but keeps heterozygotes centred at 50%. It does
  not put other-allele reads on homozygotes, so it does not fit.
- **Library protocol and depth**: the same TruSeq PCR-free protocol and similar depth give ordinary results for
  the single males of this project (SAMN46889285, SAMN46889291, SAMN46889295). So protocol and depth do not
  explain it.
- **One region**: excluded above.
- **Sample swap with a documented pool**: not supported. KING of each library against its family's pools
  (0.43–0.44, PLINK) equals pool-to-pool KING, not the much higher value of a repeated library.
- **What cannot be distinguished**: the three causes below give the same genotypes. The call does not depend on
  which is true.
  - Accidental mixture.
  - Contamination.
  - A pooled library deposited under this name.

**Call.** Fail by judgement, `qc_problems` "mixed DNA: pool-like allele balance and heterozygosity on all
chromosomes".

- **Standard met**: compelling genetic evidence of widespread, material distortion that survives checks for
  regional, biological and technical alternatives (SPEC 6.4). The genotypes are not those of one animal.
- **"Mixed DNA" is supported**: two independent lines show more than one genome.
  - The allele-fraction spectrum, together with the other-allele reads at homozygotes.
  - Both paternal haplotypes present against the documented father.
- **Why not pass with concern**: no further check could make these genotypes usable as one animal.
- **pool_seq stays no**: every source documents one animal, and genetics alone cannot establish pooling
  (SPEC 6.2).
- **Confidence**: high.
- **Independent reviewer**: reached the same answer independently. It gave high confidence on the failure and
  moderate on the causal phrase. It proposed the wording "mixed DNA: carries both paternal haplotypes; allele
  balance and heterozygosity as in the pooled libraries". I kept a shorter published phrase and put the paternal
  test in `qc_evidence`.

## DNA quality of the six passing adults

All six singly sequenced adults are ordinary on the full screen (kinship/samples_stats.tsv,
kinship/substitutions.tsv). They pass with no DNA quality note.

| Measure | Range across the six |
|---|---|
| ab_mid | 0.74–0.84 |
| ab_shift | 0.015–0.023 |
| Ti/Tv among heterozygotes | 2.15–2.22 |
| Ti/Tv among skewed heterozygotes | 1.99–2.29 |
| C>T skew fraction | 0.16–0.29 |
| tv_delta_het_rate | about −0.003 to −0.007 |

**Two father outliers explained.** SAMN46889285 and SAMN46889295 show high private_ab_out (0.44 and 0.37) and
a high top directed shift, both with their family's mixed library as partner.

- **Cause**: the mixed libraries carry these fathers' alleles, so few of the fathers' sites remain private (357
  and 635). The ones left are enriched for allele-imbalanced artefacts.
- **Check**: I reran kinship in a scratch folder without SAMN46889289 and SAMN46889298 (pools still excluded;
  `kinship.py --out <scratch> --exclude <scratch>/excluded.tsv`). Values returned to the adult range:

  | Father | private_ab_out | top shift | private sites |
  |---|---|---|---|
  | SAMN46889285 | 0.049 | 0.016 | 2,663 |
  | SAMN46889295 | 0.057 | 0.019 | 3,248 |

- **Result**: no concern.

## Kinship (DEC8, DEC9, DEC10)

**Panel (DEC8).** The panel is autosomal: chromosomes 1–19 (CM053277.1–CM053295.1).

- **Sex determination**: leopard geckos have temperature-dependent sex determination. P6 calls the species
  "an animal with low overall heterozygosity and no sex chromosomes", and P3 mentions TSD.
- **Assembly**: it labels no sequence as sex-linked or mitochondrial.
- **Whole panel**: the 56 unplaced scaffolds hold about 40 QC SNPs. They stay in the whole panel, where every
  statistic matches the primary panel to three decimals.
- **Limitation**: no single female is in the diagnostic cohort, because all recorded females are in pools. A
  sex-linked sequence could therefore not be checked against sexes in this cohort.

**Cohort and calibration (DEC9).** The diagnostic cohort holds 8 samples. The 18 pools and non-WGS runs are
excluded (`kinship/excluded.tsv`). Every sample has 7 scorable partners.

- **The six adults**: they come from four breeders or facilities and are mutually unrelated. Over their 15
  pairs:
  - filtered KING −0.110 to 0.002
  - IBS0 0.048 to 0.070
  - hetconc 0.34 to 0.38
  - 4,000–6,100 opposite homozygotes in 80,000–88,000 joint sites
- **Sensitivity**: the dp6_gq20, dp10_gq20 and transversion-only settings keep the same ranking and ranges, and
  so does the whole panel. Negative KING is the usual effect of a tiny, structured cohort.
- **Row shifts**: none among the adults. The two mixed-DNA libraries shift every comparison they enter and are
  not interpretable.
- **Reference individual**: absent. filtered_hom_alt_rate is 0.15–0.16 in all six adults, so none is the
  reference individual TG4126, which is not on the sheet.

**Leads.**

- **The mixed library as everyone's top partner**: SAMN46889289 is the highest-KING and lowest-IBS0 partner of
  SAMN05601430, SAMN19217404, SAMN35723121 and SAMN46889291. This comes from its excess heterozygotes; its values
  against all adults are similar. These four rows are `unrelated or distant`, `not needed`.
- **SAMN05601430 and SAMN46889285** are the closest adult pair.
  - Values: KING 0.0023, IBS0 0.048, k0 0.82 against 0.99–1.19 for the others; stable at every depth setting.
  - Reading: far from first-degree. Thousands of opposite homozygotes, and heterozygote sharing at the unrelated
    level.
  - Recorded as `more distant relative`, low confidence, `record`. The likely cause is shared ancestry within
    the US captive stock. No record links them.
- **SAMN46889289 and SAMN46889298**: KING 0.29. Both are mixed, so this is reviewed as uninterpretable
  background.

**Documented family links (DEC10).**

| Pair | Joint sites | Opposite homozygotes |
|---|---|---|
| SAMN46889285 (Tremper homozygous father) and SAMN46889289 | 71,928 | 2 |
| SAMN46889295 (Bell heterozygous father) and SAMN46889298 | 67,305 | 0 |

- **What fits**: near-zero opposite homozygotes fit descent from these fathers.
- **Why no single relationship can be read**: the libraries are mixed DNA. Each could be several offspring of
  the father, or include the father's own DNA. P4 also does not say the 2024 embryos came from these crosses.
- **Call**: relationship `uncertain`, leaning first-degree (`separate`), basis judgement, low confidence. The
  outcome is `not needed`, because both offspring libraries fail.

## Biological provenance (DEC11)

No sample has a supported wild origin.

- **PRJNA1225496 records**: "Switzerland: Geneva" is the LANE holding facility (P4 Methods).
- **TG1477's "Pakistan"**: it covers only part of a strain founded from Indian and Pakistani animals (P1), so
  the founders do not share one origin.
- **Other projects**: they give no place, or placeholders.
- **Recorded instead**: holding and purchase details are in `location_notes`, with `location_basis = none`.

## Default cohort and populations (DEC12, DEC13)

- **Default cohort**: no sample is wild or possibly wild, so there are no candidates and the cohort is empty.
  The six passing animals are all bred line: SAMN05601430, SAMN19217404, SAMN35723121, SAMN46889285,
  SAMN46889291 and SAMN46889295. They can still serve as captive reference genomes, but they are not a
  population sample.
- **Populations**: none assigned, because no wild origin or population sampling exists.

## Reviewer records

`reviews.json` holds two reviewers.

- **REV1**: four manual flags read "project on color morphs and lab crosses; might not be appropriate for
  standard popgen". These name no QC problem and are quoted in `reviewer_comments`.
- **Tool duplicate and relative calls**: both reviewers made many, from pipeline KING among pools (for example
  REV2 put 14 samples in one "duplicate" cluster). These are pool artefacts, not same-genome evidence, and play
  no part here.
- **Criterion 3**: met only for SAMN19217408, SAMN19217409 and SAMN19217410, which also fail the numerical
  criteria.

## Independent review

A Fable reviewer read the evidence and rules before seeing any answer of mine, read-only. It answered four
questions; full report summarised here.

| Question | Reviewer's answer | Confidence | Agrees? |
|---|---|---|---|
| (1) SAMN46889289, SAMN46889298 | pool_seq no; fail by judgement; "mixed DNA" supportable as "more than one genome" | high on fail, moderate on wording | yes |
| (2) Four female and parental libraries | pool_seq yes; noted the BioProject "two parents" conflict | high | yes |
| (3) Colour-morph projects | bred line | high for PRJNA730084, moderate against captive for P3/P4 | yes |
| (3) TG1477 | captive, lab stock | high | **no** (see DEC3) |
| (4) SAMN19217408 | non-WGS RAD/GBS, pool yes | high | yes |
| (4) SAMN19217409, SAMN19217410 | non-WGS RNA-seq, pool yes | moderate on pooling | yes |

The reviewer also confirmed that no sample is plausibly wild-born.

## Sign-off

- **Date and reviewer**: 2026-12-22, v2-b54.
- **Baseline commit**: `d429668`. Fresh review under SPEC 0.2; POLICY rulings 1–55 applied.
- **Sources checked**: all four BioProjects have source papers linked by data statements, all read in full
  text with supplements.
  - P1 Xiong et al. 2016
  - P2 Guo et al. 2021
  - P3 Ullate-Agote & Tzika 2024
  - P4 Beaudier et al. 2026
  - The reference-assembly preprint P6 was read in place of the J Hered version P5. P5 is not obtained (abstract
    only) and no decision depends on it.
  - ENA run reports and experiment records, NCBI SRA experiment packages, and the NCBI assembly sequence report.
- **Remaining gaps**:
  - P5 full text.
  - The P2 S2 Fig pedigree image, which was not needed.
  - Where TG1477's strain was bred (DEC3).
  - Why the two "single offspring" libraries contain several genomes (DEC7). The cause is unknown, but the
    outcome does not depend on it.
  - The panel's sex-chromosome assumption could not be tested in this cohort, because no single female was
    sequenced.
- **Independent check**: a Fable reviewer read the evidence for pooling, data type, sample type and the DNA
  quality failure. It agreed on all calls except TG1477's type: it preferred captive (lab stock), and I kept bred
  line (possible). Recorded above.
- **Outstanding review need**: a human may wish to settle TG1477's type (bred line versus captive); it changes no
  count.
- **Counts**:

  | Stage | Count |
  |---|---|
  | Sequenced | 26 |
  | QC pass | 6 |
  | Passing wild | 0 |
  | Candidates | 0 |
  | Selected | 0 |

- **QC failures (20)**:
  - 15 WGS pools.
  - 3 runs that are both pools and non-WGS (1 RAD/GBS, 2 RNA-seq).
  - 2 libraries failed by judgement for mixed DNA.
- **Passing samples**: the six passing animals are bred-line adults.
- **Open decisions**: none.
- **Validation**: `src/validate.py` reports 0 errors and 0 warnings.
- **Report**: `report.html` and `papers.md` were generated and inspected. I checked the usable-count funnel
  (26 → 8 → 6 → 0), collections, decisions, the QC failure groups, both figures and the per-sample rows.
