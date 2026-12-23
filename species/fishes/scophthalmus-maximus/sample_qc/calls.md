# Judgement calls: *Scophthalmus maximus* (turbot)

Fresh review under SPEC 0.2, 2026-12-22, v2-b74. Baseline commit d429668. Source keys are from `sources.tsv`,
decision IDs from `decisions.tsv`, and verbatim passages from `papers_notes.md`.

**In short.** 15 sheet samples from four studies. None is wild. There are 10 fish plus their combined-read sample
from a Spanish company's breeding programme, 3 fish from a Chinese fisheries institute where turbot is a farmed
introduction, and the 2016 genome fish, whose origin is undescribed. Two samples fail: SAMN15667284 is the ten
farm fish's reads combined (pool-seq), and SAMN11618027 fails by judgement on its DNA quality. The default cohort
is empty because no sample is wild. The mapped reference (fScoMax1, SAMEA110450106) is not on the sheet.

## BioProject sources

**PRJNA649485 → P3 by sample match (DEC1, moderate).** The question is which paper generated the eleven Illumina
sheet runs of PRJNA649485.

- *For P3 (Martínez et al. 2021, Genomics).* The BioProject description is the study plan of P3. It covers
  resequencing "five males (ZZ ...) and five WW females" to find "diagnostic SNP of the Z and W chromosomes", a
  Nanopore reassembly from one ZZ male and one WW female, and 2bRAD genotyping of "1181 fishes pertaining to 36
  full-sib families" for GWAS. It carries a manuscript reference number ("2bRAD-Seq [53]").
  - P3's abstract (D4) reports the same three parts: "a new long-read turbot genome assembly", a GWAS in "the 36
    families analyzed", and "A single SNP showed consistent differences between Z and W chromosomes".
  - Same institution (University of Santiago de Compostela) and authors. P5 cites the long-read assembly
    GCA_013347765.1 to P3.
  - The data were registered in July and August 2020; P3 appeared in April 2021.
- *For P5 (Andersen et al. 2023).* Its data statement names PRJNA649485 and SRX8843737 for "Resequencing data of
  five males and five females". Its methods describe resequencing ten farm fish.
  - But it was received on 2022-11-02, more than two years after the data were deposited.
  - It gives the platform as NovaSeq 6000, while every run is HiSeq 2500.
  - So P5 reads as a later use of the same data by the same group (same senior author).
- *Call.* `source_paper = P3`, `link = sample_match`. P5 is under `rejected`, with its reason, and is cited for
  the fish's origin.
- *Limitation.* P3's full text was not obtained (bot check; repository copy refused). Whether its methods name
  these runs is unverified. If a person supplies P3, re-check this attribution and the WW-female and family
  questions below.

## Pooling

**SAMN15667284 (USC-Turbot-SR) is a pool (DEC2, high).** The sample's single run SRR12344049 holds 320,803,810
spots and 88,478,947,482 bases. These are exactly the sums over the ten individual sheet runs SRR12519218-SRR12519227
(TurbotUSC-M1 to F5); the table is in `papers_notes.md`.

- The BioSample describes it as "5 Turbot Males and 5 Turbot Females".
- P5's data statement points to its experiment, SRX8843737, for all ten fish.
- So ten distinct genomes were called as one genotype sample, and `pool_seq = yes` (SPEC 6.2, POLICY 31). Whether
  the reads were merged in software or the DNA in the tube makes no difference to the count of genomes.
- Its pipeline F of -1.26 and PLINK KING of 0.08-0.13 with each of the ten fit this but were not used to decide.
- It also duplicates the ten individuals. It fails as pool-seq and is excluded from kinship (`kinship/excluded.tsv`).
- The independent reviewer reached the same call (high).

## Data type

- **SAMN11618027 (P2 male): `WGS: mate pair` (DEC3, high).** His only sheet run, SRR9039890 (DLP-2k, 16,837,811,700
  bases), equals P2 Table 1's male 2 kb row (16.84 Gb). P2 built the male's 2, 5 and 10 kb libraries with the
  Nextera Mate Pair kit.
  - SRA's WGS/PAIRED fields and the ENA design text do not separate libraries, so they neither support nor
    contradict this.
  - His paired-end libraries (DLP-230/500/800) are in SRA but not on the sheet.
  - Reviewer reasons about missingness would be exempt (POLICY 11), but no such reason was recorded. The one
    counted call is a heterozygosity flag, which the exception does not cover.
- **SAMN11618026 (P2 female): `WGS` (DEC4, high).** The sheet mixes paired-end 170 bp (20.33 Gb, exactly Table 1)
  with long-insert mate-pair libraries "10k" (3.78 Gb) and "40" (0.24 Gb), matched to P2's female MP libraries
  by name. Paired-end is 84% of bases, so the POLICY 11 default of WGS holds.

## Sample type

**Ten PRJNA649485 fish and their combined sample: `bred line` (DEC5, high).**

- *Link to P5.* P5's data statement names SRX8843737. That experiment holds exactly these ten fish's reads, so
  its ten fish are M1-M5 and F1-F5.
- *P5 on origin.* "DNA from ten adults (five males and five females) of commercial size (1.5 kg) coming from the
  breeding program of a turbot company", and "this population has been selectively bred for five generations".
- *Records.* They say the same: isolation source "Turbot farm", "Indoor tanks", isolates FarmMale1-5 and
  FarmFemale1-5.
- *BioProject.* It calls the females WW, which also implies managed breeding.
- No account suggests wild-caught fish, and the independent reviewer agreed.
- *No flag on the WW females.*
  - A WW female needs a W-bearing (ZW) sire. In turbot sex is only partly genetic (P2; P3's abstract gives the
    main locus in 69% of families), so ZW males can occur without manipulation.
  - Their heterozygosity is ordinary (filtered F −0.10 to −0.01, like the males), so they are not gynogenetic.
  - No source read describes an experimental cross. They carry the plain note `WW female`.

**SAMN11618026 and SAMN11618027 (P2): `bred line (possible)`, judgement (DEC6, moderate).**

- *Facts.* Two adults, 2 years old, held "in laboratory facilities" at the Yellow Sea Fisheries Research
  Institute and bled in May 2015.
- *Favoured origin.* P2 states that "In the 1990s, turbot was introduced to China where its farming has since
  developed rapidly", so China has no native population. The favoured origin is Chinese farmed stock.
- *Competing account.* The record's note "Wild-type". In aquaculture this usually means an unmodified, unselected
  fish (POLICY 7), but no source excludes a wild-caught fish imported from Europe. Hence `(possible)`.
- `wild` is not credible. `unknown` would ignore the institutional and national context. The independent reviewer
  agreed (moderate).

**SAMN24443466 (P4): `bred line (possible)`, judgement, with a flag (DEC7, moderate).**

- *Facts.* "a super-female (WW) turbot", three years old, held at the same institute. P4 does not say how it was
  produced or where it came from.
- *Why bred line.* Turbot in China is a 1992 aquaculture introduction (P4). A WW female needs a ZW sire or
  gynogenesis, and super-females serve all-female farm production (P2).
- *Why `(possible)`.* An institute research line not derived from farm stock (`captive`) remains possible.
- *Flag.* Its near-total homozygosity (filtered F 0.986 at 75.6×) fits a gynogenetic or doubled-haploid origin.
  Genetics cannot set the type and the method is undocumented. So the flag states only what is recorded and
  measured: `flag: WW super-female, homozygous across the genome (filtered F 0.99), production not described`.
- The independent reviewer agreed. It suggested naming gynogenesis in the flag; I did not, because no source
  states it.

**SAMEA3673148 (P1 genome fish, SMAX1): `unknown` (DEC8, moderate).**

- P1's text and Supplementary File 1 describe libraries and assembly but not the animal: no sex, origin, tissue or
  date. The BioSample says only "Turbot genomic DNA".
- Turbot is both fished and farmed in Spain and northern Europe. P1's aquaculture framing describes its aims, not
  the fish.
- No origin is better supported than another. The independent reviewer agreed (alternative `bred line
  (possible)`, weak).

## Provenance

**Ten farm fish and their combined sample: founders' origin, `Atlantic Ocean: Northeast Atlantic` (DEC9).**

- P5: "The origin of the founders was the NE Atlantic Ocean". Under SPEC 6.5 a bred line takes its founders' wild
  origin, explained in `location_notes`.
- The record place and coordinates ("Spain: Ribeira", 42.5 N 8.8 W) belong to the farm (env fields "Turbot farm",
  "Indoor tanks") and are not provenance. "North-east atlantic water" describes the tank water.

**Chinese institute fish and the genome fish: no provenance.** Only a holding institute is known (or nothing), so
the provenance fields are empty and `location_notes` explains.

## Kinship panel

- **Panel.** `nuclear` mode, 22 chromosomes OY978252.1-OY978273.1. Mitochondrion OY978274.1 is organellar; nothing
  is sex-linked.
- **Why nuclear.** Turbot is ZZ/ZW with "undifferentiated" sex chromosomes ("barely showed any signs of
  differentiation", P3 abstract), and sex is also environmentally influenced (P2). fScoMax1.1 names no Z or W. The
  SD chromosome (chromosome 12 of the P3 assembly) was not mapped to fScoMax1.1, so it stays in the panel. Its
  effect would be negligible against 22 chromosomes.
- **Reference sex.** Not collected.
- **Recorded sex.** From the BioSamples, BioProject and papers (`kinship/sex.tsv`): five ZZ males, five WW females,
  the P2 female and male, the WW super-female, and the genome fish unknown.
- **Whole panel.** The whole-panel results (`kinship/whole/`) add only 283 sites on unplaced scaffolds and the
  mitochondrion. Sample F and pair KING agree to the third decimal.

## DNA quality

**SAMN11618027 (P2 male, 2 kb mate pair): fail by judgement (DEC10).**

- **Rule result.** Pass: F_MISS 0.19, depth 18.7×. The only counted call is reviewer 2's accepted
  heterozygosity flag; reviewer 1 rejected the same proposal.
- **Observations.**

  | Measure | SAMN11618027 | Other fish | Source |
  |---|---|---|---|
  | Filtered heterozygote rate | 0.324 | 0.253-0.280 | `samples_stats.tsv` |
  | Filtered F | −0.223 (strict −0.258, dp10 −0.218, transversion −0.220) | −0.10 to −0.01 | `samples_stats.tsv` |
  | het_ratio | 1.151 | 0.87-1.02 | `samples_stats.tsv` |
  | Homozygous-ALT rate per called site | 0.141 | 0.114-0.124 | `samples_stats.tsv` |
  | ALT dosage per called site (het + 2 × hom-ALT) | 0.605 | about 0.51 for all 13, including the WW fish | independent reviewer, recomputed |
  | Missing rate per chromosome | 0.18-0.21 on every chromosome | 0.04-0.05 in the farm fish | `chromosome_stats.tsv` |
  | Heterozygosity across chromosomes | raised on 21 of 22 | not regional | `chromosome_stats.tsv` |
  | Allele-balance tails, ab_shift, substitution spectrum, transversion-only heterozygosity | ordinary | — | `samples_stats.tsv` |
  | Kinship row | ordinary (KING about 0 with every fish) | — | `pairs_stats.tsv` |

- **First reading.** A modest, genome-wide heterozygosity excess with normal allele balance, which I first
  read as a pass with a note.
- **Prediction and test.** If reference-homozygous genotypes are lost preferentially, then heterozygote and
  hom-ALT rates per called site rise by the same factor, and his missing rate is highest where the ALT allele is
  rare in the other fish.
  - The first part holds: both rates are about 1.2 times the peers'.
  - For the second, `investigations/missing_by_alt_frequency.py` (reads only the QC VCF and `panel.json`; rerun
    command in its docstring) bins sites by ALT frequency among the other fish, excluding the pool and the
    super-female:

  | Background ALT frequency | Sites | SAMN11618027 missing | SAMN11618026 | SAMN15907219 | SAMEA3673148 |
  |---|---|---|---|---|---|
  | 0-0.1 | 39,823 | **0.220** | 0.024 | 0.025 | 0.030 |
  | 0.1-0.2 | 16,793 | **0.225** | 0.044 | 0.051 | 0.055 |
  | 0.2-0.4 | 19,203 | **0.182** | 0.028 | 0.040 | 0.038 |
  | 0.4-0.6 | 10,678 | **0.117** | 0.021 | 0.027 | 0.030 |
  | 0.6-0.8 | 7,017 | **0.066** | 0.012 | 0.015 | 0.024 |
  | 0.8-1.0 | 4,919 | **0.033** | 0.013 | 0.011 | 0.020 |

- **What the test shows.**
  - His missingness depends on his expected genotype; the controls' does not.
  - Where he is called, his ALT dosage is close to expectation in every bin of 0.1 and above, like the controls'.
    The calls that remain look accurate.
  - The reviewer's arithmetic shows that losing about 22% of hom-ref, 3% of hom-ALT and an intermediate share of
    heterozygotes reproduces his hom-ALT excess (0.137 expected, 0.141 observed) and most of the heterozygote
    excess (0.29 expected, 0.324 observed). So his raised heterozygosity and negative F come mostly from which
    genotypes survived, not from the animal.
- **Alternatives.**
  - *Not depth:* he is deeper than the farm fish.
  - *Not biology:* no biological process makes missingness depend on genotype, and the same-study female is
    ordinary.
  - *Not contamination or damage:* allele balance, ab_shift, other-allele reads and the substitution spectrum are
    ordinary.
  - *Not regional:* the pattern is on every chromosome.
  - *Not mapping to one region:* chromosome breadth rules it out.
  - *A library effect* is plausible but untestable: he is the only mate-pair sample, so there is no
    protocol-matched peer.
- **Decision.** The abnormality is demonstrated, genome-wide and material. Individual heterozygosity, F, runs of
  homozygosity and his contribution to allele frequencies would all be biased by about 20% in ordinary use. Only
  the mechanism is unknown, which SPEC 6.4 says does not justify the middle category. Recalling him from his
  paired-end libraries would produce new calls to be reassessed (POLICY 23), so the current genotypes fail.
- **Published reason.** "genotype-dependent missingness: missing calls concentrated where the alternative allele
  is rare, inflating heterozygosity (f_miss 0.19, F -0.22)". It describes the observation and names no cause.
- **Adjacent outcome.** A pass with concern would fit a reviewer who counts missingness-robust analyses as
  ordinary use. His called genotypes are individually sound (kinship row ordinary).
- **Independent reviewer.** First read a pass with concern. After this test it read a fail by judgement (moderate
  confidence), with the concern as the credible alternative.
- No GenomeArk data beyond the archived QC VCF was used (no SPEC 3.1 fetch).

**Everyone else: pass, no notes (DEC11).** Compared with the species and with the protocol-matched group of the
ten farm fish (`kinship/comparison_groups.tsv`, `qc_comparisons.tsv`).

- **SAMN15907223 (F3).**
  - *Observed.* The least heterozygous farm fish: filtered F −0.013 against a group median of −0.084, het_ratio
    0.94. It also has the group's widest allele-balance tails (0.031 and 0.035, about 3 MADs) and the most
    other-allele reads at homozygotes (c_hom 0.0136 against 0.0086).
  - *Prediction checked.* A low-level mixture would raise, not lower, heterozygote calls.
  - *Reading.* The excesses are small, and its missingness by allele frequency, transversion check and
    substitution spectrum are ordinary. Lower heterozygosity fits a fish less related to the others (median KING
    0.031 against 0.050-0.070).
  - *Decision.* Pass. Standard filters remove the tail calls.
- **SAMN15907225 (F5).**
  - *Observed.* The highest median allele-balance shift (0.047), strongest towards M5, its probable full sibling.
  - *Explanation.* All four sib pairs show their highest shift with each other, in both directions. That fits a
    relatedness effect on the statistic: a relative shares homozygous genotypes, which skews the sample's own
    erroneous heterozygotes in each split. It does not fit cross-contamination, which would not follow every
    sib pair.
  - *Other measures.* Its private-heterozygote imbalance (0.16) rests on only 155 sites at the lowest depth
    (12.2×).
  - *Decision.* Pass.
- **SAMN24443466 (WW super-female).**
  - *Homozygosity is genuine.* Near-total (filtered F 0.986 at 75.6×, strict 0.997), not dropout.
  - *Residual heterozygotes.* Its 400-odd remaining heterozygotes are allele-imbalanced and transversion-rich (Ti/Tv
    0.47), as expected when nearly every heterozygous call is an error.
  - *Hom-ALT rate.* 0.252, twice the cohort's, as a fully homozygous fish should be.
  - *Decision.* Pass. Reviewed under POLICY 43 in DEC14.
- **SAMEA3673148, SAMN11618026 and the other farm fish.** Ordinary on every measure.
- **Damage.** No individual shows excess C>T among private or skewed heterozygotes. Ti/Tv is 1.04-1.08 for every
  diploid sample.

## Kinship

**Calibration (DEC12; `kinship/kinship.html`).** Filtered KING against IBS0, with k0, heterozygote concordance and
dp6_gq20, dp10_gq20 and transversion-only sensitivity.

- **Four likely full-sibling pairs.** Four male-female farm pairs stand apart: KING 0.24-0.30, IBS0 0.006-0.011,
  k0 0.14-0.26. They are stable across every setting (0.23-0.30) and match PLINK (0.22-0.27).
  - Non-zero IBS0 with k0 near 0.25 favours full siblings over parent and offspring (k0 about 0).
  - A ZZ male and a WW female cannot be parent and offspring anyway.
- **Farm background.** The other 41 farm pairs form a continuous background, KING 0.01-0.11 and IBS0
  0.023-0.036, as expected in a closed five-generation breeding stock.
- **Across studies.** Every pair across studies is unrelated: KING −0.05 to 0.03, IBS0 0.038-0.050.
- **No whole-row shifts** apart from SAMN24443466, whose KING-robust is uninterpretable.
- **Pedigree consistency.** The two sibships M1/F2 and M3/F1 are linked by all four cross pairs at 0.096-0.109,
  as if the families shared a parent. M2 is tied to the M5/F5 sibship (0.106 and 0.089). F3 and M2 have no
  sibling here.
- **Contradiction with P5.** P5 says the ten were "checked for parentage using a set of 9 microsatellites to choose
  unrelated individuals". The genotypes contradict that. The BioProject's design (ZZ males and WW females, which
  arise together in ZW × ZW families) fits a male-female sib pair from each family. P3, which may describe the
  families, was not obtained.

**Pair calls (DEC13).**

- `close relative` (`separate`): M1-F2 (SAMN15907216-SAMN15907222), M3-F1 (SAMN15907218-SAMN15907221), M4-F4
  (SAMN15907219-SAMN15907224) and M5-F5 (SAMN15907220-SAMN15907225). High confidence.
- `more distant relative` (`record`), low confidence, at the top of the background: M1-M3, M1-F1, M3-F2, F1-F2,
  M2-M5 and M2-F5.
- The remaining review leads are unrelated or distant.
- All the fish involved are bred line, so these calls change only the report PCA fit: one of each sib pair is
  projected.
- The reviewers' accepted `king:relative-first` proposals (M1, M3, F4, F5) agree.
- The independent reviewer reached the same four pairs and the same weaker ties.

**SAMN24443466 (DEC14).** With so few heterozygotes, KING-robust is meaningless (−159 to −92).

- Its IBS0 is uniform at 0.130-0.141 against all 13 partners, including the other two institute fish. That rules
  out a duplicate, parent or offspring here but cannot resolve weaker ties, so it carries
  `flag: insufficient kinship information`.
- As a haploid-like animal (filtered F ≥ 0.90) it was reviewed under POLICY 43. It is not wild, so it is not a
  cohort candidate and needs no `selection.tsv` entry. It is projected in the report PCA.

## Default cohort, PCA and populations

- **Default cohort (DEC15).** Empty: no sample is wild or possibly wild (11 bred line, 3 bred line (possible),
  1 unknown). "No wild samples identified" is the reason, not QC or relatedness. Turbot does have wild
  populations; P5 genotyped 13 wild collections by MassARRAY, but no wild turbot genomes are on this sheet.
- **Report PCA.**
  - *Fit.* Eight fish: the genome fish, the P2 female, M2 and F1-F5.
  - *Projected.* One of each sib pair (M1, M3, M4, M5) and the super-female. Failed: the pool and the P2 male.
  - *Axes.* 50,064 sites. PC1 and PC2 (18% and 17%) each pull out one singleton fish (the genome fish and the
    Chinese female) from the farm cluster; PC3 and PC4 separate farm families.
  - The super-female projects near the centre, as a homozygous fish unrelated to the fit would.
- **Population.** One: "Spanish breeding stock", the ten farm fish (P5's selectively bred population, one genetic
  cluster with elevated background kinship). The other four fish are singletons from different studies and stay
  unassigned; the pool is not an individual.

## Independent review

A Fable reviewer read the rules and primary evidence without seeing my tables and answered five questions. It
agreed on:

- pooling (yes, high);
- both data types (high);
- every sample type: bred line (high); bred line (possible) for the three institute fish (moderate); unknown for
  the genome fish (moderate);
- the four sib pairs and the weaker ties, and SAMN24443466's unassessable kinship.

Points of difference:

1. **SAMN11618027.** It first read a pass with concern, while I first leaned to a pass with a note. Its own
   ALT-dosage observation prompted my missingness-by-frequency test. On the test result it moved to fail by
   judgement (moderate), which I adopted.
2. **Super-female flag.** It suggested a flag naming a probable gynogenetic or doubled-haploid origin. I kept the
   flag to recorded and measured facts.

Caveat it noted: `papers_notes.md` mentioned the first-degree pairs before it checked them.

## Sign-off

- **Date, reviewer, baseline.** 2026-12-22, v2-b74, baseline commit d429668. Fresh review under SPEC 0.2 with
  POLICY rulings through 55.
- **Sources checked.**
  - P1 (full text and Supplementary File 1), P2, P4 and P5 (full text and supplements).
  - P3: abstract only (D4).
  - ENA run reports and experiment XML for all four projects (D1), NCBI BioProject XML (D2) and the fScoMax1.1
    sequence report (D3).
  - Europe PMC accession searches for every project, study, a run and a BioSample per project, and author/year
    searches.
- **Gap.** P3 (10.1016/j.ygeno.2021.04.007) was not obtained (ScienceDirect bot check; repository copy at
  https://hdl.handle.net/11250/2787052 refused automated requests). It would confirm DEC1 and may explain the WW
  females and the families.
- **Independent check.** Fable reviewer, as above. No outstanding review need beyond P3.
- **Counts.**

  | Stage | Count |
  |---|---|
  | Sequenced | 15 |
  | QC pass | 13 |
  | Passing wild (or possibly wild) | 0 |
  | Candidates | 0 |
  | Selected | 0 |

- **Open decisions.** None.
- **Validation.** `validate.py`: 0 errors, 0 warnings. No material warnings.
- **Report.** `report.html` and `papers.md` built and inspected as extracted text:
  - counts trace 15 sequenced → 14 individual WGS → 13 pass QC → 0 wild → 0 selected;
  - both failures grouped with their reasons;
  - flags, figure captions, the four source rows and all 15 decisions are present;
  - proposals for the coordinator are in `proposals.md`.
