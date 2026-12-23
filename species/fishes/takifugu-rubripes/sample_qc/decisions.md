# *Takifugu rubripes* · Review decisions

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

**24 current decisions** · 2 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC8](#dec8) | Sample type | Is the record prefecture and shared point (Japan:Fukui 35.74 N 136.02 E; Japan:Aichi 34.59 N 137.03 E) of the commercially wild-caught fish their biological provenance? | open |
| [DEC14](#dec14) | Sample type | What is the sample type of the market-bought WT-Torafugu, WT-Torafugu-2 and WT-Torafugu-3, and so of the doubled haploids of WT-1? | open |
| [DEC9](#dec9) | Duplicates | Are the PRJDB6607 Father and UT07 the same fish, and which record is kept? | settled |
| [DEC7](#dec7) | Sample type | What is the sample type of the 19 resequenced fish of PRJDB7538? | settled |
| [DEC10](#dec10) | Sample type | What sample type and provenance does the Father (SAMD00108306) take? | settled |
| [DEC11](#dec11) | Sample type | What is the sample type of the 10 Yellow Sea fish of PRJNA638440? | settled |
| [DEC12](#dec12) | Sample type | What is the sample type of the 26 fish of PRJNA522329? | settled |
| [DEC15](#dec15) | Sample type | What is the sample type of the reference individual fTakRub1? | settled |
| [DEC17](#dec17) | QC or identity | How are relationships calibrated in this species (kinship.html)? | settled |
| [DEC22](#dec22) | QC or identity | Do Tr_1, Tr_3, fTakRub1 and the doubled haploids need DNA quality notes? | settled |
| [DEC13](#dec13) | Relatedness | Which chromosomes form the primary kinship panel? | settled |
| [DEC16](#dec16) | Other | Where were the 10 Yellow Sea fish sampled? | settled |
| [DEC18](#dec18) | Relatedness | How are the four Yellow Sea fish Tr_2, Tr_6, Tr_9 and Tr_10 related? | settled |
| [DEC19](#dec19) | Relatedness | How is Tr_7 related to Tr_2/Tr_6/Tr_9/Tr_10, and R07 to Tr_8? | settled |
| [DEC20](#dec20) | Other | Can the relationships of the two doubled haploids be assessed? | settled |
| [DEC21](#dec21) | Other | Is the DNA of R08 suitable for ordinary use? | settled |
| [DEC23](#dec23) | Other | Which populations are supported? | settled |
| [DEC24](#dec24) | Relatedness | Is the default subset (25 of 29 candidates) acceptable? | settled |
| [DEC1](#dec1) | Metadata | Which paper generated the PRJDB3068 sheet runs? | settled |
| [DEC2](#dec2) | Metadata | Which paper generated the PRJDB6607 sheet run? | settled |
| [DEC3](#dec3) | Metadata | Which paper generated the PRJDB7538 sheet runs? | settled |
| [DEC4](#dec4) | Metadata | Which paper generated the PRJEB19273 sheet run? | settled |
| [DEC5](#dec5) | Metadata | Which paper generated the PRJNA522329 sheet runs? | settled |
| [DEC6](#dec6) | Metadata | Which paper generated the PRJNA638440 sheet runs? | settled |

## DEC8

**Is the record prefecture and shared point (Japan:Fukui 35.74 N 136.02 E; Japan:Aichi 34.59 N 137.03 E) of the commercially wild-caught fish their biological provenance?**

Sample type · Open by an agent · 2026-12-22 · Affects PRJDB7538; SAMD00108306

interim: yes at the prefecture and shared point, location_basis record, with location_notes that the point marks the source area (possibly a landing area) and not a capture site

**Rationale**  
The submission gives farmed fish their farm prefecture and these fish Fukui or Aichi, away from the laboratory in Shizuoka; but no source states the catch area and SPEC 6.5 gives a landing place no provenance; the independent reviewer would leave the fields empty

**Evidence**  
P2, D8, biosamples.tsv, calls.md  
Policy 9

## DEC14

**What is the sample type of the market-bought WT-Torafugu, WT-Torafugu-2 and WT-Torafugu-3, and so of the doubled haploids of WT-1?**

Sample type · Open by an agent · 2026-12-22 · Affects SAMD00019953; SAMD00019954; SAMD00019985; SAMD00019986; SAMD00019987

interim: bred line (possible) for all five; the doubled haploids follow WT-1 and would be captive if WT-1 was wild-caught

**Rationale**  
P4 says only that the females were bought at markets in Akita and Shimonoseki; P2 says aquaculture is about 90% of production (POLICY 8, 49); a wild-caught market fish is credible and the WT fish sit with the Japanese wild fish genetically; a human can weigh the market supply. If wild (possible), WT-1, WT-2 and WT-3 would become cohort candidates

**Evidence**  
P4, P2, kinship.html, calls.md  
Policy 8, 49, 19, 20

## DEC9

**Are the PRJDB6607 Father and UT07 the same fish, and which record is kept?**

Duplicates · Settled by an agent · 2026-12-22 · Affects SAMD00108306; SAMD00144299

same genome, records compatible; keep SAMD00108306, SAMD00144299 fails as its duplicate

**Rationale**  
Filtered KING 0.4980, no opposite homozygote in 48,455 sites, 99.6% shared heterozygotes, discordance 0.0053; no conflicting record field; higher depth 54.0x vs 10.9x; independent reviewer agreed

**Evidence**  
pairs.tsv, kinship.html, P2, P5, REV1, REV2, calls.md  
Policy 13, 22, 34, 51

## DEC7

**What is the sample type of the 19 resequenced fish of PRJDB7538?**

Sample type · Settled by an agent · 2026-12-22 · Affects PRJDB7538

wild, basis paper

**Rationale**  
P2: "twenty commercially wild-caught fugu", contrasted with farmed fish; record titles say wild; "fish farm" environment fields are submission boilerplate also on a farmed fish; no relatives among the 19

**Evidence**  
P2, D8, biosamples.tsv, kinship.html, calls.md  
Policy 19, 49

## DEC10

**What sample type and provenance does the Father (SAMD00108306) take?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMD00108306

wild (basis paper) and Japan: Fukui from the record of UT07, the same fish

**Rationale**  
Same animal as UT07 ([DEC9](#dec9)), whose paper and record describe a commercially wild-caught fish from Fukui; P5 gives no origin

**Evidence**  
P2, P5, biosamples.tsv, [DEC9](#dec9), calls.md  
Policy 19, 9, 51

## DEC11

**What is the sample type of the 10 Yellow Sea fish of PRJNA638440?**

Sample type · Settled by an agent · 2026-12-22 · Affects PRJNA638440

wild (possible), basis judgement

**Rationale**  
P3 calls them wild and gives a north Yellow Sea site, but they include a full-sib family, every fish is kin of fish at the Tanghai breeding base (R07 at 0.08-0.18 with all ten; Tr_3 with R12 and R17 at 0.16-0.17) and several are inbred, unlike 19 unrelated Japanese wild-caught fish; hatchery origin is a credible alternative; independent reviewer agreed

**Evidence**  
P3, P1, pairs.tsv, kinship.html, chromosome_stats.tsv, calls.md  
Policy 19, 10, 7

## DEC12

**What is the sample type of the 26 fish of PRJNA522329?**

Sample type · Settled by an agent · 2026-12-22 · Affects PRJNA522329

bred line, basis paper

**Rationale**  
P1 sampled them at the Tanghai breeding base and lists them as cultured

**Evidence**  
P1, calls.md  
Policy 19, 7

## DEC15

**What is the sample type of the reference individual fTakRub1?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMEA104384834

unknown, basis record

**Rationale**  
The record gives only provider, VGP project and HMW DNA; no paper describes the specimen; a provider gives no origin

**Evidence**  
biosamples.tsv, BP(PRJEB19273), calls.md  
Policy 54, 6

## DEC17

**How are relationships calibrated in this species (kinship.html)?**

QC or identity · Settled by an agent · 2026-12-22 · Affects species

UT-UT pairs (19 wild-caught Japanese fish) at most 0.0104 filtered KING; first degree read at KING 0.24-0.28 with IBS0 below 0.010 and k0 near 0.25 (the Tr sibship and three Tanghai sib pairs); 0.16-0.235 read with k0: sibling-like k0 (at most 0.35) is uncertain, leaning first-degree (separate), otherwise second degree (record); 0.06-0.16 more distant relative (record); IBS0 alone for doubled haploids

**Rationale**  
Distributions by collection pair; sensitivity to dp6/dp10 and Tv settings; the assembly individual produces low-IBS0 leads by construction

**Evidence**  
kinship.html, pairs_stats.tsv, kinship/whole, calls.md  
Policy 25, 34, 41

## DEC22

**Do Tr_1, Tr_3, fTakRub1 and the doubled haploids need DNA quality notes?**

QC or identity · Settled by an agent · 2026-12-22 · Affects SAMN15194875; SAMN15194877; SAMEA104384834; SAMD00019953; SAMD00019985

pass with DNA quality notes: Tr_1 and Tr_3 low-level other-allele reads at homozygotes; fTakRub1 negative F from the assembly construction and uneven linked-read coverage; doubled haploids few, imbalanced heterozygotes

**Rationale**  
Each finding is real but leaves the genotypes usable

**Evidence**  
samples_stats.tsv, qc_comparisons.tsv, hom_bins.tsv, calls.md  
Policy 23, 39, 38

## DEC13

**Which chromosomes form the primary kinship panel?**

Relatedness · Settled by an agent · 2026-12-22 · Affects species

21 autosomes; chromosome 19 (LR584235.1), the undifferentiated X/Y pair carrying the Amhr2 sex-determining SNP, analysed separately; MT organellar

**Rationale**  
Assembly sequence report and NCBI Gene place amhr2 on chromosome 19; P11 shows an undifferentiated proto-sex chromosome

**Evidence**  
D9, D10, P11, kinship/panel.json, filters.md  
Policy 25, 44

## DEC16

**Where were the 10 Yellow Sea fish sampled?**

Other · Settled by an agent · 2026-12-22 · Affects PRJNA638440

China (Yellow Sea), 38.3000, 123.2000, basis paper

**Rationale**  
P3 Table S1 gives one site 38°18′N 123°12′E for its 10 T. rubripes, which are the sheet fish

**Evidence**  
P3, calls.md  
Policy 9

## DEC18

**How are the four Yellow Sea fish Tr_2, Tr_6, Tr_9 and Tr_10 related?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN15194876; SAMN15194880; SAMN15194883; SAMN15194884

close relatives (one full-sib family), separate; one is kept in the default subset

**Rationale**  
Pairwise KING 0.238-0.284, IBS0 0.0058-0.0098 (non-zero), stable across settings; independent reviewer agreed

**Evidence**  
pairs.tsv, kinship.html, calls.md  
Policy 41, 25

## DEC19

**How is Tr_7 related to Tr_2/Tr_6/Tr_9/Tr_10, and R07 to Tr_8?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN15194876; SAMN15194880; SAMN15194881; SAMN15194883; SAMN15194884; SAMN15194882; SAMN10928605

uncertain, leaning first-degree, separate (low confidence)

**Rationale**  
KING 0.17-0.19 below the sibship but IBS0 and k0 sibling-like; Tr_7 and Tr_8 are inbred; leaving out Tr_7's three near-homozygous chromosomes gives 0.19-0.21; independent reviewer leaned first-degree too

**Evidence**  
pairs.tsv, investigations/tr7_king_by_chromosome.py, chromosome_stats.tsv, calls.md  
Policy 41, 25, 23

## DEC20

**Can the relationships of the two doubled haploids be assessed?**

Other · Settled by an agent · 2026-12-22 · Affects SAMD00019953; SAMD00019985

flag: insufficient kinship information on both; parentage from P4 and IBS0, sibship from P4 only

**Rationale**  
Filtered F 0.986 and 0.985 make KING-robust meaningless; IBS0 shows the mother but cannot separate sibling from unrelated

**Evidence**  
samples_stats.tsv, pairs.tsv, P4, calls.md  
Policy 25, 43

## DEC21

**Is the DNA of R08 suitable for ordinary use?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN10928606

pass with a DNA quality note (allele-balance outlier without homozygote corroboration)

**Rationale**  
Ab shift and tails 7-12 scaled MADs above the Tanghai group, not explained by depth or inbreeding alone, but other-allele reads at homozygotes and heterozygosity outside its long homozygous chromosomes are ordinary; independent reviewer leaned the same way

**Evidence**  
samples_stats.tsv, qc_comparisons.tsv, chromosome_stats.tsv, hom_bins.tsv, calls.md  
Policy 23, 39, 47

## DEC23

**Which populations are supported?**

Other · Settled by an agent · 2026-12-22 · Affects species

Japan (26 fish) and China (36 fish)

**Rationale**  
PC1 of the report PCA and the pipeline PCA separate Japanese from Chinese fish; Fukui and Aichi fish do not separate; the Yellow Sea fish and the Tanghai stock share kin and overlap on PC2

**Evidence**  
pca/, kinship.html, populations.tsv, calls.md  
Policy 42

## DEC24

**Is the default subset (25 of 29 candidates) acceptable?**

Relatedness · Settled by an agent · 2026-12-22 · Affects PRJNA638440

yes: 19 Japanese wild-caught fish and 6 Yellow Sea fish; four of the Tr sibship plus Tr_7 reduced to one, no further thinning

**Rationale**  
Separate links only within the Yellow Sea family; remaining Yellow Sea links are second or third degree in different pairs, not one over-sampled family

**Evidence**  
unrelated.tsv, pairs.tsv, calls.md  
Policy 14, 41

## DEC1

**Which paper generated the PRJDB3068 sheet runs?**

Metadata · Settled by an agent · 2026-12-22 · Affects PRJDB3068

P4 (Zhang et al. 2014, Sci Rep), link data_availability

**Rationale**  
Accession codes give the run range DRR023068-DRR023078; Table 1 total residues equal all five sheet runs

**Evidence**  
P4, D5, runs.tsv  
Policy 2

## DEC2

**Which paper generated the PRJDB6607 sheet run?**

Metadata · Settled by an agent · 2026-12-22 · Affects PRJDB6607

P5 (Yoshitake et al. 2018, Sci Rep), link data_availability

**Rationale**  
Accession number DRA006412 holds the sheet run; Table 1 reads of the male parent equal the run spots

**Evidence**  
P5, D4, runs.tsv  
Policy 2

## DEC3

**Which paper generated the PRJDB7538 sheet runs?**

Metadata · Settled by an agent · 2026-12-22 · Affects PRJDB7538

P2 (Sato et al. 2019, Sci Rep), link data_availability

**Rationale**  
Data availability names PRJDB7538 and DRA007457-DRA007464; BioProject links PMID 31061473; Supplementary table S1 reads equal twice the run spots for all 19 fish

**Evidence**  
P2, D3, BP(PRJDB7538), runs.tsv  
Policy 2

## DEC4

**Which paper generated the PRJEB19273 sheet run?**

Metadata · Settled by an agent · 2026-12-22 · Affects PRJEB19273

unpublished, link none

**Rationale**  
BioProject is a pre-publication release; searches found only reuse of the fTakRub1 assembly

**Evidence**  
BP(PRJEB19273), P9, D1, D2, searches.tsv  
Policy 2

## DEC5

**Which paper generated the PRJNA522329 sheet runs?**

Metadata · Settled by an agent · 2026-12-22 · Affects PRJNA522329

P1 (Zhang et al. 2020, Marine Biology), link data_availability

**Rationale**  
Availability of data names PRJNA522329; Table S2 raw bases equal the 26 sheet runs

**Evidence**  
P1, D6, runs.tsv  
Policy 2

## DEC6

**Which paper generated the PRJNA638440 sheet runs?**

Metadata · Settled by an agent · 2026-12-22 · Affects PRJNA638440

P3 (Liu et al. 2021, Front Genet), link sample_match

**Rationale**  
Paper does not name the project; nine-species title, 10 T. rubripes at one site, TableS2 data sizes equal to the runs, Xiamen University submitter and timing agree

**Evidence**  
P3, D7, BP(PRJNA638440), runs.tsv, calls.md  
Policy 2
