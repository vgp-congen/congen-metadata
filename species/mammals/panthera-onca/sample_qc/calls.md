# Panthera onca: judgement calls

Fresh review under SPEC 0.2 by v2-b46, 2026-12-21. Sources are keyed as in `sources.tsv`; decisions as in
`decisions.tsv`. Sheet: 35 samples in five BioProjects. PRJNA348348 holds three batches from three papers.

## BioProject sources

### PRJNA348348: three papers (DEC2)

- **bPon309 (SAMN05907657) comes from P1.** P1's data statement names both the project and this BioSample.
  - The two sheet runs are the 3-kb and 8-kb mate-pair libraries.
  - Their spot counts equal P1 table S1 exactly: 211,010,191 and 183,752,503.
  - The animal's 180-bp library, SRR4444360, is not on the sheet.
- **The ten HiSeq X genomes (SAMN29795429–SAMN29795438) are linked to P2 by `sample_match`.** P2 is Lorenzana et al.
  2022 in J Genet Genomics. It is paywalled and not obtained, and its Authorea preprint (P7) also returned 403. The
  link rests on details independent of P2's text:
  - P4 Table S2 lists each of the ten runs, SRR22298144–SRR22298153, with "Lorenzana et al., 2022" as its source.
  - P4's Methods say these data "were obtained from a previous study [21] (NCBI BioProject: PRJNA348348)", where [21]
    is P2.
  - P2 is a whole-genome study of free-ranging jaguars (title in D4). Its senior author's institution, PUCRS, submitted
    the runs into that group's own Jaguar Genome Project.
  - The collection years in the records match P4's rows.
  - The runs were released in November 2022, a year after P2 appeared. That fits data deposited at or after
    publication.
  - **Alternative:** P3 attributes its 58 reference genomes, which include these animals, to "Sartor et al.,
    unpublished data". So another paper may yet describe these genomes. P2 is still the only published study the
    records and P4 tie to these runs.
  - **Confidence:** moderate. P2's data statement would settle it.
- **The 18 NovaSeq X genomes (SAMN45989854–SAMN45989871) come from P3.** The link is `data_availability`:
  "Raw sequence reads of novel genomes reported here are also deposited in the SRA (BioProject PRJNA348348)".
  - P3 sequenced 18 genomes, and its Table S2 lists them as animals 175–264.
  - The numbers, sexes and places match the records' bPon names.

### PRJNA399411 (BS21) and P6 (DEC3)

- **What P6 gives.** P6 (Zoonomia) has no project-level accession. Its Supplementary Table 1 lists SAMN07678103 with:
  - provider San Diego Zoo (Oliver Ryder);
  - sequencing at the Broad Institute;
  - DISCOVAR-only assembly GCA_004023805.1.
- **The run matches P6's method.** The run is described as a "BS21 library for Discovar de novo assembly", 2×250 reads
  from a ~450 bp insert library.
- **Alternative:** P2 and P4 used the run afterwards; P4 says so explicitly. That is reuse.
- **Link:** `sample_match`, high confidence.

### Other projects

- **PRJNA1105330 → P4.** Data statement.
- **PRJEB86104 → P5.** Data statement.
- **PRJNA512907 (DNA Zoo) → `none found`.** DNA Zoo describes the library DNA512 (D2), but no paper describes
  generating it. P5 reused only this animal's Hi-C runs, which are not on the sheet.

## Sample type

### BS21, SAMN07678103: captive (possible), open (DEC4)

- **Question:** where was this San Diego Zoo Frozen Zoo jaguar (KB17055) born?
- **For a captive birth:**
  - P6 Supplementary Table 3 classes the jaguar's population as "captive".
  - The Fig. 2 legend calls these classes "types of birth population". It also says "individuals sampled from wild and
    captive populations", so the label may describe the sampling context rather than the birthplace.
  - The record is a zoo or biobank accession, which alone gives no origin (POLICY 54).
- **For a wild origin.** P4, citing P2, lists this run as "MDAZ":
  - a 2009 sample "from Mexico";
  - table country "Guatemala";
  - an assigned point at 31.354, −110.934, near Nogales on the Arizona–Sonora border.
- **Against the wild account:**
  - It is second-hand and internally inconsistent.
  - P4's own genetics contradict it: "MDAZ deviates from its assigned population based on origin, clustering with the
    South American lowland populations".
  - In our report PCA, BS21 and the Houston Zoo animal Cocoy sit together at the far end of PC1, apart from every wild
    South American animal. That fits a shared US zoo stock better than a lone wild borderlands animal. Genetics cannot
    set a type, so this only lowers confidence in the wild account.
  - Filtered F is 0.54, the highest in the cohort, which fits either reading.
- **Call:** captive (possible), with the origin unknown note. A wild-born animal later held at the zoo stays plausible.
- **Fable's independent reading** agreed on captive (possible), with low to moderate confidence.
  - Fable noted from memory that "MDAZ", an adult male, 2009, and a Nogales-area point resemble the wild Arizona jaguar
    "Macho B". That is a lead, not evidence; nothing in the archive tests it.
  - **Why open:** P2 may document the animal. If P2 shows a wild-caught borderlands jaguar, the type becomes wild with
    a borderlands location. The animal would then enter the candidate pool, pending a population check.

### The ten HiSeq X genomes: wild (paper) (DEC12)

- **Field origins.** P3 Table S1 gives each animal a field locality and coordinates as part of a reference panel of
  animals "of known origin". Four have exact points: Mamirauá, Taiamã, Grande Sertão Veredas and Serra da Capivara.
- **P2's framing.** P2's title describes free-ranging populations, and its author list includes the field projects at
  these sites.
- **Wild-caught by name.** P1 lists bPon-342 and bPon-404 among "30 wild-caught jaguars" sampled in field ecology
  studies.
- **The "captive" wording in P3.** P3's phrase "wild and captive animals of known origin" allows that some were later
  held in captivity. An animal georeferenced to its origin is still wild-born.
- **Why not `(possible)`:** no animal has a concrete competing origin. Fable agreed: high confidence, moderate for
  bPon378, which has only county precision.

### The 18 P3 genomes (DEC13)

- **The 7 + 11 split.** P3 says it sequenced "seven captive‐bred and 11 wild‐born animals", and Table S2 labels exactly
  seven "Captive-born": 255, 257 and 259–263. The other eleven are wild.
- **bPon264 is wild.** It was born in Iberá National Park:
  - its mother 262 was born at the Iberá reintroduction centre;
  - its father 249 is wild-born.
  - It gets a reintroduced-population note and an explicit parentage note (POLICY 20).
- **Kind notes for the seven captive-born animals:**
  - 255, 262 and 263: born at the Iberá centre → `captive breeding programme`.
  - 259, 260 and 261: born in zoos → `zoo animal`.
  - 257: born at Criadouro Onça Pintada, a breeding facility → `captive facility`.

### Tango (SAMEA117749119) and Cocoy (SAMN14122073): captive (possible) (DEC14)

- **Both are zoo animals with no recorded birthplace.** The competing origin is a wild-born animal later held in a zoo.
- **Tango:**
  - P5 calls it one of "two captive individuals housed at the ex Buenos Aires Zoo". Its record places it at a Tucumán
    zoo.
  - Its first-degree link to the zoo-born bPon261 (DEC10) favours the Argentine zoo population.
  - The DNA came from primary fibroblast cultures, so it gets `flag: DNA from cultured cells`. No source calls the
    cells immortalised (POLICY 29).
- **Cocoy:**
  - The record gives an exact birth date, 1995-12-06, which favours a captive birth but does not establish it.
  - The ENA design description cites a Hi-C paper. DNA Zoo lists DNA512 as the DNA-seq library, separate from the
    Hi-C libraries, and the proper-pair rate is ordinary. So the data type is WGS.

### Tango is not the genome sample (DEC16)

- **The shared ToLID.** Tango's record carries ToLID mPanOnc1. The mapped assembly (GCA_046562875.2) carries the same
  ToLID but was built from a different BioSample, SAMN44524170: a young male sampled in Pará, Brazil, in 2022 by
  Instituto Tecnológico Vale.
- **The genotypes agree.** Tango's filtered homozygous-ALT rate is 0.093. That is ordinary; the genome individual
  would be near zero.
- **No sheet sample is the genome individual.** The lowest homozygous-ALT rate in the cohort is 0.064.
- **A disagreement with Fable.** Fable's report called Tango "the reference individual mPanOnc1". That reading is
  wrong for the mapped assembly, for the reasons above.

## Data type: bPon309 is WGS: mate pair (DEC15)

- Both sheet runs are mate-pair libraries, confirmed three ways:
  - ENA designs "Mate-pair 3kb" and "Mate-pair 8kb";
  - P1 methods;
  - library names.
- The mate-pair exception applies to reviewer reasons. Both reviewers' only calls were accepted missingness flags, so
  nothing is counted. The numerical criteria pass: depth 10.36×, F_MISS 0.24.

## DNA quality

### Comparison groups

`kinship/comparison_groups.tsv` defines four groups:

| Group | Members |
|---|---|
| `hiseqx_2022` | the HiSeq X batch (10) |
| `novaseqx_2024` | the NovaSeq X batch (18) |
| `museum_skins` | the museum skins (3) |
| `depth_10_14x` | modern samples at 10–14×: bPon309, bPon249, bPon255, bPon264 |

### SAMN05907657 (bPon309): pass with concern (DEC5)

- **Observation.** The comparison group is the depth-matched modern samples (depth_10_14x), plus the Pantanal animals
  bPon342 and bPon462.

  | Measure | bPon309 | Comparison |
  |---|---|---|
  | Filtered heterozygote rate | 0.1765 | 0.129–0.140 depth-matched; 0.117–0.131 Pantanal |
  | het_ratio against peers | 1.165 | bPon249, at the same depth, is ordinary |
  | dp10_gq20 het rate | 0.171 | 0.130 for bPon249 |
  | ab_shift | 0.059 | species median 0.009; highest modern sample |
  | Private Ti/Tv | 210/320 | every other modern sample has more private transitions than transversions |
  | Filtered calls | 39,606 | 75–84k |

  - The dp10_gq20 comparison shows the excess is not a filter artefact of low depth.
  - Private heterozygotes are mostly allele-imbalanced. Fable counted C>A 86 of 94 and T>A 93 of 100 in
    `substitutions.tsv`.
- **Regional check.** The raw heterozygote rate is above the cohort median on all 18 autosomes
  (`chromosome_stats.tsv`), so no single region drives it.
- **Alternatives considered:**
  - **Low depth.** bPon249, at the same depth, does not show the excess.
  - **Pantanal diversity.** Pantanal animals have filtered F 0.11–0.20, against −0.10 here. Raw heterozygosity alone
    could partly be biology, but the transversion and allele-balance pattern cannot.
  - **The mate-pair protocol.** Plausible, through chimeric or junction reads and 59% duplicates. It cannot be tested
    because this is the only mate-pair sample.
- **Size.** Roughly 1,800 extra heterozygotes, about 20–25% of its heterozygous calls, mostly at shared sites.
- **Why not fail:** the median KING row is ordinary (−0.111), the cause is unresolved, and a usable fraction of calls
  may be fine.
- **Why not pass:** the departure is substantial, genome-wide and corroborated.
- **Call:** pass with concern. The sample is kept out of the default cohort.
- **Next check:** call the panel sites from the animal's 180-bp paired-end library, SRR4444360, and compare
  heterozygote rate and concordance. A cheaper SPEC 3.1 check is whether alt reads at the skewed transversion
  heterozygotes come from clipped or chimeric mate-pair reads.
- **Fable's independent reading:** pass with concern, moderate confidence, with the same next check.

### SAMN45989856 (bPon237, Rio Doce): pass with notes (DEC6)

- **Observation.** In `hom_bins.tsv`, the other-allele fraction at homozygous sites rises steadily with cohort allele
  frequency: from 0.0002 at frequency 0.02 to 0.007–0.008 at frequency 0.8–0.9.
  - That is 741 other reads among 1.27 M, with c_hom 0.0054.
  - Other low-diversity animals stay flat at 0.0005–0.0018: bPon261, Tango, BS21 and bPon395.
  - ab_high_tail (0.0195) and ab_shift (0.022) are raised.
  - vis_homref and hom_mixed are ordinary.
- **Prediction.** A within-species mixture of about 1% or less predicts few false heterozygotes at 16× depth.
- **The prediction holds.** The animal has the cohort's lowest heterozygosity among wild animals: filtered F 0.476,
  steady from 0.46 to 0.49 across settings, and low on 16 of 18 autosomes. That fits a small isolated Atlantic Forest
  population.
- **No partner shift.** No partner shows a specific directed shift (xcontam ≤ 0.002).
- **Call:** pass with a DNA quality note. The effect is small and bounded, and filtered genotypes are not inflated.
- **Fable's independent reading:** the same call, moderate confidence.

### SAMN45989857 (bPon249): pass (DEC7)

- **The flag.** Only 57.4% of reads mapped and 55% were properly paired. Both reviewers accepted the mapped<80 flag
  proposal, which counts as two flags but not a failure.
- **The mapped-read genotypes are reliable.** Against its two documented offspring, 255 and 264, it has 3 and 2
  opposite homozygotes in about 58k joint sites. Allele-balance diagnostics are ordinary for 10.7×.
- **Call:** pass, keeping the reviewers' flag as `flag: anomalous pattern in QC review (low mapping rate)`.

### Museum skins (PO05, PO09, PO15): fail by judgement (DEC19, supersedes DEC18)

POLICY 56 reassessment, 2026-12-23, v2-p56-4. The three skins are SAMN41100036 (PO05, Honduras 1953),
SAMN41100040 (PO09, Suriname 1853) and SAMN41100041 (PO15, Costa Rica before 1900).

- **History.** DEC18 failed them by the former reviewer rule (criterion 3): REV1 failed each for "outliers in the
  PCA", REV2 failed each for "zoo samples", and both accepted the missingness flags, the heterozygosity flags for
  PO05 and PO15 and the mapping flag for PO09. Under POLICY 56 those calls no longer set QC. Both numerical
  criteria pass (depth 6.9–8.0×, F_MISS 0.21–0.24), so each needed a judgement.
- **The reviewers' reasons are not relied on.**
  - "Zoo samples" is wrong: these are museum skins of wild-origin animals (DEC18 origin, kept in DEC19).
  - A PCA position can reflect ancestry. Here it is more likely a consequence of the distorted calls.
  - The assignment asked for a test independent of specimen age, provenance and PCA position. Everything below
    uses genotype composition only.
- **Comparison.** The 31 modern genomes (10–66×). No modern sample is below 10×, so there is no depth-matched
  control. bPon309 is left out of modern ranges because of its own concern (DEC5).

  | Measure | PO05 | PO09 | PO15 | Modern |
  |---|---|---|---|---|
  | Median genotype depth | 6 | 4 | 6 | 9–51 |
  | Raw heterozygote rate | 0.191 | 0.129 | 0.182 | 0.066–0.150 |
  | Filtered calls | 23,261 | 11,554 | 21,230 | 75,793–84,218 |
  | Filtered heterozygote rate / F | 0.274 / −1.01 | 0.264 / −0.85 | 0.299 / −1.17 | 0.067–0.140 / −0.04 to 0.54 |
  | Transversion-only heterozygote rate | 0.297 | 0.174 | 0.351 | 0.062–0.129 |
  | Private sites | 10,621 | 4,889 | 9,533 | 91–865 |
  | Private share of DP ≥ 10 heterozygotes | 72% (of 6,644) | 48% (of 2,350) | 70% (of 5,727) | about 4–5% |
  | Private C>T : T>C | 10.9 | 13.8 | 15.2 | 0.7–2.4 |
  | Private C>A : T>G | 19.5 | 4.6 | 35.5 | 0.4–1.6 |
  | Private C>T per 1000 C>T calls (DP ≥ 10) | 220 | 184 | 227 | 0.3–9.1 |
  | Median filtered KING | −0.65 | −0.42 | −0.66 | mostly −0.07 to −0.2 |

  Sources: `kinship/samples_stats.tsv`, `kinship/substitutions.tsv` (C>T includes G>A, C>A includes G>T), and the
  script below for the ratios and per-autosome rates.
- **Prediction.** REF is not the ancestral allele, so genuine variation, including private alleles from
  unsampled ancestry, should give similar private counts for C>T and T>C, and for C>A and T>G. Modern samples do.
  An error process acting on particular bases would instead give a one-directional excess. All three skins show
  it, strongly. PO05 and PO15 also show it for C>A. The excess heterozygotes are mostly allele-skewed: C>T skew
  fraction is 0.78–0.85 at DP ≥ 10, against the 0.35–0.40 expected from binomial sampling at that depth.
- **Breadth (regional check, AGENTS).** Each skin's private C>T rate exceeds every modern sample on all 18
  autosomes:
  - PO05: 190–248 per 1000.
  - PO09: 150–221 per 1000.
  - PO15: 190–278 per 1000.
  - Modern per-autosome maxima: 8–13.
  - The raw heterozygote rate of PO05 and PO15 also exceeds the modern maximum on all 18 autosomes
    (`chromosome_stats.tsv`). No region drives the result.
- **Alternatives:**
  - **Low depth.** It predicts heterozygote dropout, not excess, and acts on every substitution class equally.
    PO09's raw rate looks ordinary (0.129) because dropout at genotype depth 4 offsets the excess. Its composition
    is still abnormal. Low depth does explain much of the raw allele-balance skew and `ab_shift`, so those carry
    little weight here.
  - **Central American ancestry.** P4 gives Central versus lowland Fst 0.065. Divergence would be class-symmetric.
    PO09, from Suriname within the modern samples' South American range, shows the same pattern. Real signal does
    survive in the homozygous calls: the two Central American skins are closer to each other (raw KING −0.21)
    than to PO09 (−0.61 and −0.66).
  - **Mixture.** It would add shared, class-neutral alleles. Other-allele reads at homozygotes show no
    frequency-dependent slope beyond the modern range (c_hom 0.0011–0.0039). No partner stands out (shift gap
    ≤ 0.014).
  - **Reference mismatch or paralogy.** It would be class-symmetric and concentrated in regions.
- **Paper context (P4).**
  - Median inserts were 43–44 bp (Table S2).
  - mapDamage showed "only low levels of terminal C→T and G→A substitutions". That measure does not capture
    C>A/G>T changes.
  - P4 analysed historical samples only through genotype likelihoods, with MAF ≥ 0.02 and strict depth
    filtering, which removes singletons. It reported positive inbreeding (0.019–0.227) for historical samples.
    Its treatment does not vouch for these pipeline hard calls.
- **Usable residual data.** Filtering does not remove the problem.
  - Filtered and transversion-only heterozygote rates are 1.3–2.7× the modern maximum.
  - PO09 keeps only 11,554 filtered and 3,575 transversion calls.
- **Call: fail by judgement for each of SAMN41100036, SAMN41100040 and SAMN41100041.**
  - **Route.** The third route of SPEC 6.4: compelling genetic evidence of widespread, material distortion that
    survives checks for biological, regional and technical alternatives. Half to three-quarters of their deeper
    heterozygous calls are spurious-looking, so heterozygosity, F, kinship and PCA from these calls would be wrong.
  - **Cause.** The pattern fits post-mortem damage (deamination and oxidation) in short-insert museum DNA, but no
    read-level test was run, so the published reason names the abnormality, not a cause.
  - **Published reason.** `qc_problems`: "widespread excess of sample-private heterozygous calls (mostly C>T/G>A
    and C>A/G>T changes, all autosomes)". For PO09 it says "mostly C>T/G>A changes".
- **Why not pass with concern.** No pending check could make the current calls usable. A SPEC 3.1 read-end
  mismatch test would only name the mechanism, so it was skipped (§3.1: an outcome that would only explain a settled
  call). Recovering the specimens needs damage-aware or transversion-only recalling, which would be new calls
  needing a fresh assessment (POLICY 23).
  - PO09 is the closest case: its transversion distortion is milder (C>A:T>G 4.6). Its transversion panel is small
    (3,575 calls) and still above the modern maximum (0.174 against 0.129).
- **Reproduce:** `python3 species/panthera-onca/investigations/skin_private_classes.py`, run from the project folder.
  - It reads the local QC VCF and `kinship/panel.json`.
  - It uses raw calls at DP ≥ 10 on the 18 primary autosomes, with no site filters, so counts differ slightly from
    `substitutions.tsv`.
  - "Private" means a single copy of an allele across the cohort's raw calls.
  - It prints the whole-panel and per-autosome tables quoted above.
- **Independent review (Fable).** Fable read the standard and the evidence first, without this section, and gave
  the same outcome for all three.
  - **Confidence:** high for PO05 and PO15, moderate-high for PO09.
  - **Grounds:** the class asymmetry, the breadth across autosomes and the failure of filtering to rescue the calls.
    It did not rely on the molecular-evidence route.
  - **Strongest alternative:** pass with concern for PO09, since a transversion-only recall might recover it. It
    rejected that for the reasons above.
  - **Two cautions, both accepted:**
    - PO09's DP ≥ 10 subset is depth-selected, at over 2.5× its median depth.
    - The cause of the C>A excess is unknown.
  - **Only check it thought could move PO09:** recalling a modern sample downsampled to about 7×. That would be a
    new analysis outside this review. Recorded as a limitation; no disagreement remains.
- **Effect.** All three still fail QC, now by judgement, so the default cohort and counts are unchanged.
  - The DEC18 origin call (wild, paper) and the DEC17 population assignment are kept.
  - Kinship eligibility is unaffected: their pairs were already not interpreted.
  - The reviewers' `flag: PCA outlier` note is preserved.

### Others

- No sample has filtered F ≥ 0.90. The highest is BS21 at 0.54.
- Every passing modern sample other than bPon309 has ordinary allele-balance and substitution diagnostics for its
  depth group.

## Kinship

### Calibration (DEC1, POLICY 25)

- **Panel.** 18 assembled autosomes; X and Y and the Y-unlocalized scaffolds are separate (`panel.json`). Filtered
  setting: 85,137 sites.
- **Documented pairs from the P3 pedigree (Figure S2):**

  | Relationship | n | KING | IBS0 |
  |---|---|---|---|
  | Parent–offspring | 9 | 0.23–0.25 | ≤ 0.0001 (2–10 opposite homozygotes in 58–80k joint sites) |
  | Full siblings | 1 | 0.149 | 0.0078 |
  | Second degree | 4 | 0.11–0.14 | 0.009–0.011 |
  | Undocumented modern pairs (median) | — | −0.159 | 0.0316 |

  - One parent–offspring pair is the exception for KING: 260–261 has KING 0.082, because 261 is inbred.
- **Low-diversity animals.** Animals from small or captive populations have strongly negative KING rows: BS21 −0.95,
  bPon237 −0.58, bPon261 −0.51, Tango −0.47, bPon395 −0.38. Inbreeding lowers KING even for true parent–offspring
  pairs, so IBS0 (opposite homozygotes) is the more reliable first-degree signal here.
- **Sensitivity.** Results are stable across dp6_gq20, dp10_gq20, strict and transversion-only settings.
- **Museum skins.** Their pairs rest on 3–23k joint sites with distorted genotypes and are not interpreted.

### Pairs

- **bPon048 × bPon052 (DEC8): close relative, separate.** Both are from Morro do Diabo, with no documented link.
  - They have 8 opposite homozygotes in 79,776 joint sites: 3 at dp10, 2 strict, 6 transversion-only.
  - That is the parent–offspring signature, against 615 for documented full siblings.
  - KING 0.172 is depressed by bPon052's inbreeding.
  - Fable agreed, high confidence. The tie-break keeps bPon052 (28.2×).
- **Documented P3 pedigree (DEC9).**
  - Parent–offspring and full-sibling pairs are close relatives (separate).
  - Half siblings, grandparents and the half-aunt are more distant relatives (record).
  - 261–262 and 261–263 (grandmother) show little genetic signal because 261 is inbred and of different ancestry. Both
    parent–offspring links on that path are confirmed by near-zero IBS0, so the pedigree is accepted.
  - 263–264 (half-aunt and nephew, KING 0.055) is recorded as third degree.
- **Tango × bPon261 (DEC10): close relative, separate.** No documented link.
  - KING 0.289 and IBS0 0.0015, with 118 opposite homozygotes.
  - That is above parent–offspring and far below anything else, in two inbred animals linked to Tucumán zoos: most
    likely full siblings.
  - They have different sexes, so they are not the same animal.
  - Neither is a candidate.
- **All other leads** are unrelated or distant.

### Default cohort (DEC11 open)

- **Candidates:** 21 passing wild animals.
  - bPon309 is excluded for its DNA concern.
  - The museum skins fail QC.
- **Three `separate` links bind among the candidates.** Each keeps one animal:

  | Link | Kept | Reason |
  |---|---|---|
  | bPon048 × bPon052 | bPon052 | higher depth |
  | bPon250 × bPon252 | bPon250 | higher depth |
  | bPon249 × bPon264 | bPon264 | higher depth, 13.0× vs 10.7× |

- **Result:** 18 selected.
- **Open question (DEC11).** bPon264 was born in the reintroduced Iberá population. Its mother 262 descends from
  zoo-born 260 and 261, of unrecorded origin. bPon249 is a wild-born Pantanal animal.
  - Keeping bPon249 instead would better represent a natural population at the same count.
  - Fable judged that defensible, but noted that SPEC 7.5's reviewed exclusions are framed around family over-sampling
    and advised leaving the choice to Tim.
  - The interim keeps the deterministic result. If Tim prefers bPon249, add a `selection.tsv` include for
    SAMN45989857 under a settled POLICY 41 decision.
- **No extended family is over-sampled among candidates.** The P3 pedigree's wild members are 175, 249, 250, 252, 254,
  258 and 264. After pruning they contribute 175, 250, 254, 258 and 264, linked only by second-degree ties such as
  258–264. Most of the pedigree's weight is in captive animals, which are not candidates.

## Populations (DEC17)

- **Two populations, following P4's Central/South America split:**
  - **South America:** all wild South American animals, plus captive-born bPon255 (both parents wild South American)
    and bPon257 ("Amazonian grandparents").
  - **Central America:** the Honduras and Costa Rica museum skins.
- **Internal structure.** In our PCA the South American animals form a gradient: Chaco animals (Paraguay, Argentina) at
  one end of PC2, Atlantic Forest, Cerrado and Caatinga at the other, Amazon animals apart on PC3. That is one
  population with internal structure (POLICY 42).
  - bPon257 sits with the Amazon animals on PC3, which agrees with P3's note. It is not used for provenance.
- **Unassigned:** the zoo animals and the Iberá captive-born animals with zoo ancestry.

## Independent review

- **Reviewer.** Fable reviewed the evidence packet (a temporary packet, not kept) and the data files.
  Its numbers reproduced ours.
- **Agreement.** It agreed on:
  - Q1, BS21 captive (possible);
  - Q2, bPon309 pass with concern;
  - Q3, bPon237 pass with notes;
  - Q4, the three close-relative pairs;
  - Q5, the ten HiSeq X animals wild (paper).
- **Disagreements and additions:**
  1. Fable called Tango the reference individual. That is wrong for the mapped assembly (see DEC16).
  2. On DEC11, Fable would put the bPon249/bPon264 choice to Tim. That is done: it is open.
  3. Fable suggested the "Macho B" lead for BS21, from memory only.
- **POLICY 56 reassessment (2026-12-23).** A separate Fable reviewer, given the standard and the evidence packet
  but not our conclusion, independently called all three museum skins fail by judgement (DEC19). There is no
  disagreement; its cautions are recorded under "Museum skins".

## Sign-off

- **Date and reviewer:** 2026-12-21, v2-b46, baseline commit d429668.
- **Sources checked:**

  | Key | Paper | Status |
  |---|---|---|
  | P1 | Figueiró 2017 Sci Adv | full text and supplement |
  | P3 | Zenato Lazzari 2025 Ecol Evol | full text and supplement, including the Figure S2 pedigree |
  | P4 | Meißner 2025 Genome Biol | full text and Table S2 |
  | P5 | Cruz 2026 BMC Genomic Data | full text and supplement |
  | P6 | Zoonomia 2020 Nature | Supplementary Tables 1 and 3 |

  Also checked: ENA run reports and experiment XML (D1), the DNA Zoo README (D2), the NCBI assembly reports (D3) and
  Europe PMC accession searches (D5).
- **Gaps:**
  - P2 (Lorenzana 2022) is paywalled; its preprint P7 returned 403. It would settle the source of the ten HiSeq X
    genomes and BS21's origin (DEC4).
  - P3's correction notice was not read.
- **Independent check:** Fable reviewed the consequential calls; see above.
- **Outstanding review need:** DEC4 and DEC11, for Tim.
- **Counts:** sequenced 35, QC pass 32, passing wild 22, candidates 21, selected 18.
- **Open decisions:** DEC4, DEC11.
- **Validation:** `validate.py` reports 0 errors and 0 warnings.
- **Report:** `report.html` and `papers.md` rebuilt and inspected. They show 18 usable of 35 sequenced, with losses traced: 3 QC failures, 10 non-wild, 1 DNA concern, 3 kinship separations. Open questions DEC4 and DEC11 are listed first. Also checked: QC failures and flags, the map (17 samples with coordinates), PCA (23 fitted, 8 projected), relatedness, heterozygosity and populations.
- **Material warnings:** none.
- **Proposals:** `proposals.md` (provenance preference within a separate link; KING calibration with inbred parents).
- Reassessed: POLICY 56 (judgement), 2026-12-23, v2-p56-4: the three former reviewer-dependent failures, SAMN41100036 (PO05), SAMN41100040 (PO09) and SAMN41100041 (PO15), are now each fail by judgement for a widespread excess of sample-private heterozygous calls with a directional C>T/G>A bias (plus C>A/G>T in PO05 and PO15) on all 18 autosomes, tested independently of specimen age, provenance and PCA position (DEC19, supersedes DEC18; origin unchanged); independent check: Fable reviewed the standard and the evidence and agreed for all three (no disagreement); counts unchanged (sequenced 35, QC pass 32, passing wild 22, candidates 21, selected 18); open DEC4, DEC11; validate 0 errors, 0 warnings.
