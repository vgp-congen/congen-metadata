# Judgement calls: Lateolabrax maculatus (spotted sea bass)

Fresh review under SPEC 0.2 by v2-b20, 2026-12-21, from baseline `d429668`. Decision IDs refer to `decisions.tsv`.
Source keys refer to `sources.tsv`. Reading notes with exact passages are in `papers_notes.md`.

The sheet has 105 samples from five BioProjects: 100 coastal fish resequenced by Chen et al. 2023 (P1, PRJNA701455),
the genome fish of Chen et al. 2019 (P2) as two mate-pair libraries (PRJNA407434) and a Hi-C library (PRJNA506801), two
BSA pools (PRJNA625614) and one testis genome survey (PRJNA320912). The mapped assembly (GCA_031216445.1, Sun et al.
2024, P4) was built from a male not on the sheet, so no sample is a `genome sample`.

## Sources

### Source of PRJNA701455 (DEC1)

Data availability: P1 names PRJNA701455 and SRP305917. All 100 sheet samples match Table S2 by name and by base count
(every run's SRA bases equal the row's clean bases), so the sample-to-row mapping is certain and needs no inference.

### Source of PRJNA407434 and PRJNA506801 (DEC2, DEC3)

Question: which paper generated the genome fish's WGS libraries (PRJNA407434) and the Hi-C run (PRJNA506801)? Neither
project links a paper, and P2's PMC text has no data statement or accession (the publisher PDF was not checked), so both
are `sample_match`.

- PRJNA407434 for P2. The paper's one fish is "A wild adult female Chinese seabass ... collected in the Xiamen Bay" and
  sampled for blood; SAMN07654063 is female, blood, adult, ecotype "Xiamen Bay". The BioProject owners (Shenzhen
  research institute; College of Ocean and Earth Sciences, Xiamen University) and grants (JCYJ20170818142601870,
  20720160110) are the paper's. Platform and read length agree (HiSeq 2500, 2 x 150). The 10 Kbp library's 11.66 Gb
  equals lib_05 (SRR6040929, a sheet run) and the 5 Kbp 19.69 Gb equals lib_03. The project's RNA libraries ("a mixture
  of 12 tissues from one female fish") match the paper's pooled 12-tissue cDNA library from the genome fish. Against:
  ENA has eight WGS libraries for four insert sizes and lib_06 matches no stated volume; libraries may have been split
  across runs or resequenced. Confidence high that the project is the paper's genome fish.
- PRJNA506801 for P2. BioSample SAMN10473954 `store_cond` repeats the paper's Hi-C storage wording almost verbatim; the
  Hi-C experiment was submitted from the same SRA account (namespace `pda|cbh524674418`) as the genome libraries and the
  first author's later PRJNA701455; Ocean University of China (owner) is a paper affiliation; HiSeq 2500 2 x 150;
  163.30 Gb raw against 159.54 Gb of Hi-C reads. Against: the BioProject title says liver (experiment, record and paper
  say muscle). Confidence high for the study link; whether the Hi-C fish is the WGS fish is a separate question (below).
- An independent reviewer (Fable) found the shared submitter namespace and agreed with both links.

### No paper for PRJNA625614 or PRJNA320912 (DEC4)

Searches in `bioprojects.tsv`. Neither BioProject says unpublished, so both are `none found`.

## Sample type and provenance

### Sample type of the resequenced fish (DEC5)

Question: are the 95 fish from the 13 sites other than Shenzhen `wild`? P1 samples "100 spotted sea bass collected from
14 sites ... along the coastline of China", gives per-site coordinates and treats each site as a natural population
(Table S1 "14 populations", population-genetic parameters, climate adaptation). It does not say how fish were obtained,
which SPEC 6.1.1 allows. The only competing origin the authors raise is aquaculture escape, and only for Shenzhen; they
contrast those fish with "wild populations". The genetics agree: each site falls in its regional cluster and no family
groups appear. Wild-caught fry raised on farms would also count as wild. Call: `wild`, `type_basis = paper`, located at
the Table S1 site point (`paper`). One Lianyungang fish (LY14, SAMN17882381) sits in the Bohai cluster unlike its four
site-mates; Lianyungang is the northernmost intermediate site and adjoins the Bohai range, so this is not enough to
doubt its origin (noted in `attention`). Independent reviewer: wild by paper, moderate-high confidence.

### Shenzhen fish (DEC6)

Samples SAMN17882390, SAMN17882391, SAMN17882392, SAMN17882393, SAMN17882394 (SZ3, SZ4, SZ5, SZ22, SZ23).

- For wild: collected at a coastal site like the others; P1 says farms in south China stock "naturally spawned fry
  from the Bohai Gulf and the north Yellow Sea", and a wild-caught fry raised on a farm is wild (SPEC 6.1); offspring of
  escapees born at sea are wild.
- Against: P1 says "all fishes sampled there might be escaped fishes" and that their ancestry is "very similar to that
  of the BH individuals". Our report PCA places all five in the Bohai cluster, 1,500 km from it. P3 says farmed seed has
  come mainly from artificial propagation since the 1990s, so an escaped hatchery-bred fish (bred line) is credible.
- Call: `wild (possible)` (judgement). The birthplace is uncertain between Shenzhen waters, the north (fry) and a
  hatchery; all are in China, so `location = China` (judgement), with the Shenzhen point in `location_notes`. They stay
  candidates under SPEC 7.5 (all five selected). Independent reviewer: same call, moderate confidence, and the same
  location treatment.

### Origin of the Xiamen Bay genome fish (DEC9)

SAMN07654063. P2 calls it "A wild adult female ... collected in the Xiamen Bay". On the pipeline PCA (PC1, the
Beibu-intermediate-Bohai axis) it lies at 0.073, inside the Bohai cluster (0.061 to 0.081), while wild fish from the
nearby Dongshan, Shantou and Wenzhou sites lie at -0.016 to 0.023. This is the pattern P1's authors (the same group)
read as possible escape at Shenzhen. Its calls are distorted (DEC8), but uncalled reference homozygotes with mean
imputation pull a sample toward the centre, not to the Bohai end, so the position is not obviously an artefact. Raised by
the independent reviewer; I agree. Call: `wild (possible)` (judgement; a wild-born escapee or farmed wild fry is still
wild, a hatchery-bred escapee is not), `location = China` (judgement) with Xiamen Bay kept as the collection place in
`location_notes`. No effect on counts: the sample fails QC.

### Hi-C sample (DEC14)

SAMN10473954. Non-WGS (Hi-C library by name, ENA design text and paper), so it fails. Type: the paper's only described
fish is the wild Xiamen Bay female and the isolate is "isowild00001", but the paper never says the Hi-C muscle came from
that fish, the record has no sex or place, and Hi-C genotypes cannot test identity (PLINK KING about -0.6 with every
sample). Call: `wild (possible)` (judgement), no provenance, with the probable link in `location_notes`. Independent
reviewer: same.

### BSA pools (DEC12, DEC19)

SAMN14603947 (LN_1) and SAMN14603948 (LY_1).

- Pooling: the ENA design text for each says the genomic DNA of 24 juveniles "were extracted and mixed as a pool for
  BSA analysis". Full siblings are distinct genomes, so `pool_seq = yes`; both fail and are outside the kinship cohort.
- Type: juveniles of "a full-sib family" of 600 from `breeding_method` "artificial breeding" are captive-born from a
  deliberate cross (SPEC 6.1.2 rule 1). The parents are not described. An aquaculture trait study at a mariculture
  university, in a species supplied mainly by hatchery seed (P3), favours farm broodstock, hence `bred line (possible)`
  (judgement); `captive` (wild-caught parents) is the alternative. Note `flag: deliberate cross`. No provenance: the
  Shandong birth location is the hatchery. The record and ENA disagree on which pool is the tolerant group (noted in
  `attention`).
- Reviewer duplicate proposal: both reviewers accepted `king:duplicate` on SAMN14603947 (PLINK KING 0.470). The two
  pools hold different fish (first 24 to faint, last 24 remaining) of one family, so no genome is repeated; the high
  KING is what two pools of one family give. Pair recorded as `close relative` of contents, `not needed`.
- Reviewer "lab strain" comments name no QC problem (not counted). Independent reviewer: same calls.

### Origin of the Shanghai Ocean University testis fish (DEC13)

SAMN04959071: a 1-year-old male, testis, "genome survey", strain "China", no paper. My first reading was `unknown`
(nothing names a source). The independent reviewer argued `bred line (possible)`: an exactly known age suggests a
reared fish, the submitter is a fisheries university, the species is mostly farmed and supplied by hatchery seed (P1,
P3), and AGENTS allows `bred line (possible)` when only an aquaculture setting points that way. It also has Bohai-like
ancestry in the report PCA although Shanghai lies in the intermediate population's range, as farm stock from northern
seed would. I accept `bred line (possible)` (judgement); wild capture, or farmed wild fry (wild), remain plausible.
`strain = China` fills a required field and names no capture or founding population, so no provenance. Not a candidate
either way; the change from `unknown` does not change the count.

## Library type and DNA quality

### Library type of SAMN07654063 (DEC7)

Question: are the two sheet runs (SRR6040928 lib_06, SRR6040929 lib_05) ordinary WGS or mate pair? It decides the QC
rule: under `WGS`, REV2's fail "high missingness" plus REV1's accepted flags meet criterion 3; under `WGS: mate pair`
missingness reasons are not counted and only REV1's accepted `qc:het_f<-0.1` flag counts, so the rule passes.

Evidence: P2 made one 250 bp library and three mate-pair libraries; lib_05's 11.66 Gb equals the 10 Kbp library; both
runs have `LibrarySelection` "size fractionation" while ENA's design text says only "Paired-end sequencing".

Targeted check (SPEC 3.1, POLICY 37). Provisional call: mate pair. Test: insert orientation and size by read group in
the pipeline alignment; a 250 bp library would show almost only short inward (FR) pairs, which would make the sample
mixed or WGS and fail it by rule.
- Object: GenomeArk `bams/SAMN07654063.bam` and control `bams/SAMN17882350.bam` (DS1, a 250 bp library of P1), assembly
  GCA_031216445.1, prefix `downstream_analyses/conservation_genomics/variant_calling/GCA_031216445.1` (D4).
- Bytes 0-5,999,999 of each by HTTP range request (status 206 and Content-Range verified), BGZF blocks decompressed,
  the header read for read groups (u1, u2, one per sheet run; `bwa mem -M`) and records parsed. The reads cover the first
  266 kb (SAMN07654063) and 890 kb (control) of CM062196.1.
- Pairs counted: first-in-pair, both mates mapped, MAPQ >= 20, not secondary, supplementary or duplicate, mate on the
  same sequence; orientation from the leftmost read's strand.
- Result. u1: 4,747 outward (RF) pairs, |TLEN| median 8,224 bp (q10 4,599, q90 9,505), and 3,934 inward (FR) pairs,
  median 217 bp. u2: 2,436 RF pairs (median 8,678 bp) and 3,023 FR pairs (median 202 bp). Control: 144 RF against
  47,198 FR pairs (FR median 320 bp).
- Interpretation: both read groups are long-insert mate-pair libraries of about 8-10 kb with the usual share of short
  paired-end contaminants.
- Limitations: one region only, and the read group to run assignment is by sheet order, but both groups agree, so the
  assignment does not matter. Temporary files were discarded.

Call: `WGS: mate pair`, `data_basis = judgement` (the run-to-library link is inferred). Not a mixed case (POLICY 11).
Independent reviewer: same (high on type, moderate on basis).

### DNA quality of SAMN07654063 (DEC8)

Observation: F_MISS 0.264 (cohort median 0.035), filtered F -0.199, het_ratio 1.23, excess heterozygosity on all 24
chromosomes (z 4-12 against intermediate-population peers), the lowest KING row and highest IBS0 of the cohort, and the
highest hom-ALT rate (0.117 against 0.091). Allele-balance tails and other-allele reads are ordinary, so mixed DNA does
not fit.

The independent reviewer found that the missingness depends on genotype. I reproduced it with
`investigations/missing_by_af.py`, run from the repository root: `python3
species/lateolabrax-maculatus/investigations/missing_by_af.py SAMN07654063 SAMN17882350 SAMN17882437 SAMN04959071`.
It reads the QC VCF and bins sites by the other PRJNA701455 fish's ALT frequency.

| Measure | SAMN07654063 | Control DS1 |
|---|---|---|
| Missing rate, ALT frequency < 0.1 | 0.297 | 0.029 |
| Missing rate, ALT frequency 0.4-0.5 | 0.122 | 0.012 |
| Missing rate, ALT frequency > 0.9 | 0.016 | 0.003 |
| Missing calls with DP >= 12 | 14,429 | 549 |
| Called 0/0 | 51,975 | 73,034 |
| Hets per site | 0.161 | 0.166 |

Testis 0.165 and YT15 0.179 hets per site.

So about 30% of its reference homozygotes are uncalled although reads are present. Its heterozygotes per site are
ordinary. The "excess heterozygosity" is a lost denominator. The same loss explains the IBS0, KING and hom-ALT shifts,
and their uniformity across chromosomes; no region drives it.

Alternatives:
- A hybrid or divergent lineage would raise heterozygotes per site. It would not make missingness depend on genotype,
  and the fish is not divergent on the population axes.
- Population: no natural population gives F -0.20.
- The mate-pair library and 37.6% duplicates are a plausible technical route, but the cause is not needed for the
  decision.

Decision: genotype-dependent missingness biases every statistic that treats missing calls as random (F, heterozygosity,
kinship, allele frequencies), so the current calls are unsuitable for ordinary use. Fail by judgement:
`reference homozygotes preferentially uncalled; spurious excess heterozygosity (F -0.20)`. Pass with concern is the
adjacent outcome. It would fit if the distortion were doubtful, but the gradient is large and consistent. New calls
from the fish's paired-end libraries (lib_07/lib_08, not on the sheet) would need a fresh assessment. Independent
reviewer: fail by judgement, moderate.

### DNA quality of YT15 and the tail (DEC10, DEC11)

Comparison: within the study populations (`kinship/comparison_groups.tsv`, P1_BB, P1_IM, P1_BH, P1_Shenzhen, each from
Table S1), same panel, partners and frequencies; 102 cohort members. Several fish form a right tail in allele-depth
measures. I ranked them on within-group deviations (MAD units) of ab_shift, c_hom, vis_homref, hom_mixed, het_ratio,
filtered F, median IBS0, median KING and both allele-balance tails.

- **YT15, SAMN17882437 (Yantai).** It is the extreme of the cohort on every allele-depth measure. Deviations in BH
  (MAD units): ab_shift +5.8, c_hom +7.5, vis_homref +4.2, hom_mixed +5.3, low and high tails +8.5 and +7.4.
- Its calls respond: het_ratio 1.077, filtered F -0.042 (-6.1), median KING +4.4, and the lowest median IBS0 of the
  cohort (-8.5). Its row is the top KING partner of most Bohai fish, which is why it appears in many leads.
- Prediction for a sample-level cause: excess heterozygosity spread over chromosomes, with ordinary missingness. Found:
  heterozygosity above the BH median on all 24 chromosomes, z > 2 on 11; missingness ordinary and flat across frequency
  bins (0.03); hets per site 0.179 against 0.166 for DS1 in every frequency bin. The independent reviewer also found
  extra heterozygotes at 10-15% and 85-95% ALT in `het_hist.tsv`.
- Alternatives considered:
  - Population admixture would raise heterozygosity without allele-imbalanced hets or other-allele reads at
    homozygotes, and YT15 sits inside the Bohai cluster on the pipeline PCA (0.078).
  - Depth (16.7x), duplicates (14.6%) and mapping (99.7%) are ordinary.
  - No region drives it.
  - Damage: Ti/Tv of hets 1.55, as the cohort.
- The pattern fits low-level foreign DNA, but that is not demonstrated, so the published note names the observations,
  not a cause. Effect size is modest (about 4-8% more heterozygotes).
- Call: pass with concern (POLICY 23), withheld from the default cohort. Next check: a read-level estimate of foreign
  reads from the BAM (minor-allele read fraction at confident homozygous sites, or a contamination estimator) against
  Bohai controls. A clean result would return it to the cohort. Fail is not warranted: the genotypes are mostly
  ordinary and the bias is small. Pass with a note is the other neighbour, but the departure is the cohort's largest on
  every axis and alters heterozygosity and kinship. Independent reviewer: pass with concern, moderate-low, noting that
  pass with a note is defensible.
- **TS23, SAMN17882408 (Tieshangang).** A milder version in BB: ab_shift +6.6, c_hom +5.8, het_ratio +4.5, F -4.0, KING
  +3.2. Its heterozygosity equals the species median and tops its peers on only 6 of 24 chromosomes. `DNA quality
  note:` (pass with notes), stays eligible.
- **FC26, SAMN17882361 and FC29, SAMN17882362.** Extra other-allele reads (c_hom +8.1 and +7.0, ab_shift +6.1 and +4.8)
  but heterozygosity, F and KING ordinary: the calls are unaffected. `DNA quality note:` each.
- **Others.** YT17, WZ24, TJ5 and LS7 show smaller departures on a few measures; pass. SZ5 (8.2x) has the low-depth
  allele-balance values expected at its depth; pass.
- **Damage screen and transversion sensitivity, all 102 members.** Het Ti/Tv 1.50-1.61; skewed-het Ti fraction
  0.589-0.621; C>T skew fraction highest for SZ5 (0.42, low depth) and lowest for the 105x testis fish;
  tv_delta_het_rate -0.0049 to 0.0027. No damage signal.

### Reviewer heterozygosity flags (DEC18)

REV1 accepted the tool proposal `qc:het_f<-0.1` for WZ1 (SAMN17882425, pipeline F -0.104) and ZS19 (SAMN17882445,
-0.109). One reviewer's flag does not meet criterion 3. Filtered F is -0.008 and -0.030 with ordinary allele balance and
other-allele reads; ZS19 is more heterozygous than most intermediate fish, which P1 describes as an admixture of the
Bohai and Beibu populations. Pass; the reviewer flag is shown as `flag: anomalous pattern in QC review (excess
heterozygosity)`.

## Species identity

No record names another taxon; every sample is recorded as L. maculatus and all papers treat them so. In the kinship
cohort no individual is divergent: the largest departures are the DNA-quality cases above, and the report PCA shows
three population clusters with no outliers. All `other_problem = none`.

## Kinship

### Kinship panel (DEC15)

Nuclear panel of chromosomes 1-24 (CM062196.1-CM062219.1; 100,665 QC SNPs, 91,270 after site filters). No source on sex
determination in this species was found; the mapped assembly labels no sex chromosome; sex is unrecorded for the
resequenced fish, so no cohort test was possible. No organellar sequence is in the assembly. An undetected sex-linked
region may sit in the panel; no chromosome stands out in the per-chromosome tables. The whole panel adds only unplaced
scaffolds with few SNPs and gives the same picture.

### Kinship calibration (DEC16)

From `kinship/kinship.html`, `pairs_stats.tsv` and `samples_stats.tsv`.

- Filtered KING: median -0.021 over 5,151 pairs. Within populations the median is about 0 (BB 0.002, BH 0.003, IM
  -0.014). Between populations it is negative (BB-BH -0.047), as KING-robust gives in structured samples.
- The largest value is 0.0346, for TJ5-YT15 (IBS0 0.020, k0 0.79, 77,031 joint sites). It is stable at dp6 (0.035), dp10
  (0.039) and transversions only (0.028).
- No pair approaches second degree (expected k0 about 0.5) or first degree. PLINK agrees: its maximum among individuals
  is 0.032 (YT15-YT17); only the two pools reach 0.47.
- Whole-row shifts: YT15 upward (DNA quality concern), TS23 mildly upward, and SAMN07654063 downward (uncalled reference
  homozygotes). These explain most of the 146 leads. Without YT15 and TS23 the maximum is 0.0305.
- Every lead is `unrelated or distant` with high confidence and `cohort_effect = none`. Pairs with SAMN07654063 are
  `not needed`.
- No documented links (no `known_pairs.tsv`). No family structure is evident: sampling was 5-10 fish per site, and pairs
  from one site are only slightly closer than other pairs of their population (median filtered KING -0.0003 against
  -0.0047, YT15 left out), as isolation by distance gives.
- All members have 101 scorable partners; no `insufficient kinship information` flags.

### Default cohort

Candidates: 100 passing wild or wild (possible) fish, less YT15 (concern), = 99. No `separate` links, so all 99 are
selected. This covers 29 Bohai-site fish plus 5 Shenzhen and LY14 (Bohai cluster), 34 intermediate and 30 Beibu Gulf
fish. The cohort is pruned for close relatives, and none were found. No `selection.tsv`.

## Populations (DEC17)

Three populations after P1, which finds three "highly differentiated" clusters (BH, IM, BB) with the Beibu Gulf group
separated by the Qiongzhou Strait. Our report PCA reproduces them on PC1-PC2 (3.6% and 1.4% of variance; PC3 is a single-sample axis for SZ5, the shallowest fish at 8.2x with the fewest calls, so the report shows PC1-PC2 only):
- Bohai (BH): the Wendeng, Yantai and Tianjin fish, plus the five Shenzhen fish (the study says their ancestry is
  BH-like), LY14 and the Shanghai testis fish, both of which fall inside the cluster. 37 fish.
- Intermediate (IM): Zhanjiang to Lianyungang, 34 fish. The Zhanjiang fish lie towards Beibu but are kept, as the
  study keeps them.
- Beibu Gulf (BB): 30 fish.

Membership is genetic and kept apart from provenance: the Shenzhen fish keep country-level provenance. The genome fish
(distorted calls), the Hi-C sample and the pools are unassigned.

## Independent review

Fable reviewed eight questions read-only, given the rules and evidence, not my answers. Agreements:
- mate pair, and the rule result (Q1);
- fail by judgement (Q2), with the missingness gradient the reviewer found and I reproduced;
- YT15 concern, TS23 note, FC26 and FC29 pass, with notes optional (Q3);
- Shenzhen `wild (possible)` at country level (Q4);
- the 95 as `wild` by paper (Q5);
- pools (Q7) and the Hi-C type (Q8).

Disagreement: SAMN04959071, where I first had `unknown` and the reviewer `bred line (possible)`. I adopted the
reviewer's reading (DEC13). The reviewer also raised the Bohai-like ancestry of the Xiamen Bay genome fish, which I
adopted (DEC9).

## Sign-off

- Date: 2026-12-21. Reviewer: v2-b20. Baseline commit `d429668`.
- Sources checked:
  - P1 (full text and supplements), P2 (PMC full text), P3, P4;
  - ENA run reports and experiment XML for all five projects, and NCBI BioProject records;
  - Europe PMC and PubMed searches by accession, topic and affiliation.
- Gaps:
  - No paper found for PRJNA625614 (BSA) or PRJNA320912 (Shanghai Ocean University).
  - The P2 publisher PDF was not checked for a data statement.
  - No source on sex determination.
- Independent check: Fable reviewer on the consequential calls (above). No human review outstanding beyond acceptance.
- Counts:
  - 105 sequenced;
  - 101 pass QC;
  - 100 passing wild or wild (possible);
  - 99 candidates;
  - 99 selected.
- Open decisions: none.
- Validation: `validate.py` 0 errors, 0 warnings. Material warnings: none.
- Report built and inspected (`report.html`, `papers.md`):
  - the usable count traces 105 → 102 individual WGS (−2 pools, −1 Hi-C) → 101 pass QC (−1 judgement fail) → 100 wild
    or wild (possible) (−1 bred line (possible)) → 99 eligible (−1 DNA quality concern) → 99 selected;
  - QC failures are grouped by reason; 7 flagged samples are listed;
  - figures: map, PCA PC1-PC2 (three clusters), heterozygosity (SAMN07654063 and YT15 visible) and QC, each with a caption;
  - 19 decisions, none open; populations Bohai 37, Intermediate 34, Beibu Gulf 30;
  - source links resolve to the `papers.md` sections.
