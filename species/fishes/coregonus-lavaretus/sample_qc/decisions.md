# *Coregonus lavaretus* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

**14 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC6](#dec6) | Duplicates | How should kinship be calibrated here, and are any duplicates or first-degree relatives present? | settled |
| [DEC1](#dec1) | Data type | What data type are the 29 PRJNA559821 samples? | settled |
| [DEC2](#dec2) | Sample type | What is the sample type of the 61 fish? | settled |
| [DEC9](#dec9) | QC or identity | Does Achterwasser fish R5 need a DNA quality outcome? | settled |
| [DEC14](#dec14) | QC or identity | Should the two lake Muddus fish be flagged as genetically divergent? | settled |
| [DEC3](#dec3) | Other | Which lake does each bisulfite (WGBS) fish come from? | settled |
| [DEC4](#dec4) | Other | What is the provenance of the two lake Muddus fish? | settled |
| [DEC5](#dec5) | Other | Why is pipeline F above 0.70 (0.83-0.89) in every WGS sample, and does it matter? | settled |
| [DEC7](#dec7) | Other | Are the genotypes of Achterwasser fish R3 usable for ordinary population genomics? | settled |
| [DEC8](#dec8) | Other | Are the genotypes of Achterwasser fish R33 and R45 usable? | settled |
| [DEC10](#dec10) | Relatedness | How are the Achterwasser fish related? | settled |
| [DEC11](#dec11) | Other | Which fish form the default cohort? | settled |
| [DEC12](#dec12) | Other | Which biological populations are supported? | settled |
| [DEC13](#dec13) | Metadata | Which papers generated the sheet runs? | settled |

## DEC6

**How should kinship be calibrated here, and are any duplicates or first-degree relatives present?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN38331678-SAMN38331682

Calibrate within P1's populations (and the merged NIS/RIN fjord population). Within-population filtered KING outside Achterwasser is -0.049 to 0.033 (k0 0.6-1.1); between populations -0.87 to 0.03 (median -0.18). No duplicate and no first-degree pair anywhere. Achterwasser pairs (0.028-0.158) are inflated where R3, R33 or R45 is involved (allele-balance anomaly, [DEC7](#dec7)/[DEC8](#dec8)); R3 shows a whole-row IBS0 shift (lowest-IBS0 partner of 12 fish of other populations). Ranks stable at dp6_gq20, filtered and dp10_gq20; tv KING agrees. Limited panel ([DEC5](#dec5)).

**Rationale**  
Population-specific backgrounds; anomaly-linked inflation identified; sensitivity settings agree. Independent reviewer concurred.

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/whole/pairs_stats.tsv; plink.king  
Policy 25, 34

## DEC1

**What data type are the 29 PRJNA559821 samples?**

Data type · Settled by an agent · 2026-12-21 · Affects PRJNA559821

non-WGS: methylation (whole-genome bisulfite sequencing); the samples fail QC and leave the kinship cohort. SRA's WGS/RANDOM label is wrong. Independent reviewer concurred.

**Rationale**  
P2 data statement and methods; BioProject description; wgbs_ sample names; HiSeq X Ten as P2 describes for WGBS.

**Evidence**  
P2; BP(PRJNA559821); runs.tsv; D2  
Policy 4, 26

## DEC2

**What is the sample type of the 61 fish?**

Sample type · Settled by an agent · 2026-12-21 · Affects species

wild (type_basis paper) for all: P1 net-fished six natural populations (P4 lists four of them as indigenous), P3 sampled two lake fish as outgroups, P2 gill-netted fish in two lakes. No source documents stocking into or hatchery origin for any sampled population; Achterwasser is a source of stocking elsewhere (P5), not shown to be stocked. Independent reviewer concurred.

**Rationale**  
Papers identify samples of natural populations; no plausible captive or hatchery account found in the sources or the stocking searches.

**Evidence**  
P1; P2; P3; P4; P5; D8  
Policy 19, 6

## DEC9

**Does Achterwasser fish R5 need a DNA quality outcome?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMN38331682

Pass with notes: more other-allele reads at homozygous calls than fish outside Achterwasser (c_hom 0.0135; 10.1% of homozygous calls at common sites have an other-allele read against 1.7-6.8%), but heterozygote allele balance, het ratio and chromosome skew are ordinary, so called genotypes are not distorted. Independent reviewer concurred.

**Rationale**  
Informational finding without genotype distortion.

**Evidence**  
kinship/samples_stats.tsv; kinship/hom_bins.tsv; kinship/chromosome_stats.tsv  
Policy 23, 39

## DEC14

**Should the two lake Muddus fish be flagged as genetically divergent?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMEA13927290; SAMEA13927291

No: ordinary population structure within the species. Median filtered KING against each Danish/German population -0.25 to -0.74, on the same scale as Lake Glenstrup against the rest (-0.29 to -0.43) and Achterwasser-Flynder (-0.23); PC1 12.1% vs 9.1% for Glenstrup on PC2; ordinary heterozygosity and allele balance; recorded and published as C. lavaretus. Contrary: 252-284 private sites (28-123 elsewhere), two fish only. Independent reviewer concurred.

**Rationale**  
A distinct cluster alone is not divergence beyond population structure (POLICY 48).

**Evidence**  
kinship/pairs_stats.tsv; kinship/samples_stats.tsv; pca/pca_axes.tsv; P3  
Policy 27, 48

## DEC3

**Which lake does each bisulfite (WGBS) fish come from?**

Other · Settled by an agent · 2026-12-21 · Affects PRJNA559821

Infer from the sample-name prefix: Z = Switzerland: Lake Zurich (15 fish), LF = Norway: Langfjordvatn (14 fish); location_basis judgement, no coordinates.

**Rationale**  
P2 sampled European fish only from Langfjordvatn and Lake Zurich; the names carry two prefixes matching the lake initials; no per-fish lake in the sources read.

**Evidence**  
P2; BioSample title  
Policy 9

## DEC4

**What is the provenance of the two lake Muddus fish?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA13927290; SAMEA13927291

Leave place and coordinates empty and explain in location_notes: P3 says lake "Muddus", Norway; the only whitefish lake Muddus in the literature read is in northern Finland (P6). Independent reviewer agreed the country cannot be given (it would keep "Lake Muddus" without a country; place names here need a country, so the lake name stays in location_notes).

**Rationale**  
Two accounts give different countries for the same lake name; neither is established for these fish.

**Evidence**  
P3 Supplementary Data 1 and Supplementary Information; P6  
Policy 9

## DEC5

**Why is pipeline F above 0.70 (0.83-0.89) in every WGS sample, and does it matter?**

Other · Settled by an agent · 2026-12-21 · Affects PRJNA1043102; PRJEB47792

A site-ascertainment effect, not a sample problem: the QC VCF was called with 29 WGBS samples and 77,802 of 88,578 sites carry ALT only in them (Ti/Tv 165), so only 10,741 primary-panel sites vary among the 32 WGS fish. Filtered F on the cohort is -0.13 to 0.39 and follows P1's FROH by population. No QC effect; kinship rests on about 1,100-1,600 filtered heterozygotes per fish.

**Rationale**  
investigations/site_ascertainment.py; filters.md; P1 Table S5 agreement.

**Evidence**  
investigations/site_ascertainment.py; kinship/filters.md; kinship/samples_stats.tsv; individuals.het; P1:Table S5  
Policy 23

## DEC7

**Are the genotypes of Achterwasser fish R3 usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN38331681

Fail by judgement: widespread allele-balance distortion with excess heterozygous calls. Most extreme cohort values for both allele-balance tails, shared-site imbalance, ab_shift and other-allele reads at homozygous calls rising with cohort allele frequency; skew above the non-Achterwasser median on 39/40 chromosomes; KING and IBS0 shifted against every partner. Admixture, kinship, extraction batch (Flynder control), damage (ordinary Ti/Tv of skewed hets) and population diversity (R50, R5 ordinary) do not explain it. Pattern consistent with conspecific DNA mixture; cause not diagnosed. Pass with concern was the alternative; independent reviewer read fail.

**Rationale**  
Compelling, genome-wide, material distortion surviving regional, biological and technical checks (SPEC 6.4 third failure route).

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; kinship/hom_bins.tsv; kinship/pairs_stats.tsv; qc_comparisons.py --sample; P1:Table S2; calls.md (Achterwasser DNA quality)  
Policy 23, 47

## DEC8

**Are the genotypes of Achterwasser fish R33 and R45 usable?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN38331678; SAMN38331679

Pass with concern: the same allele-balance and homozygote other-read pattern as R3 at lower strength (skew above the non-Achterwasser median on 29 and 35 of 40 chromosomes, c_hom 0.019 and 0.018 against species median 0.0047). Out of the default cohort. Next check: read-level minor-allele fractions at sites homozygous in peers R50 and R5 (or a contamination estimate), which could clear or fail them.

**Rationale**  
Credible genome-wide risk with corroboration, short of established unreliability. Independent reviewer concurred.

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; kinship/hom_bins.tsv; P1:Table S2  
Policy 23, 47

## DEC10

**How are the Achterwasser fish related?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN38331678-SAMN38331682

R33-R3, R45-R3, R33-R45, R50-R3, R3-R5: uncertain (second degree or weaker, or artefact of the allele-balance anomaly), cohort_effect record. R33-R50: uncertain, none. R50-R5 and the other Achterwasser pairs: background. No first-degree pair; nothing to separate. Independent reviewer concurred.

**Rationale**  
KING above background only for pairs involving anomalous fish; below first degree even with inflation.

**Evidence**  
kinship/pairs_stats.tsv; [DEC6](#dec6); [DEC7](#dec7); [DEC8](#dec8)  
Policy 25, 41

## DEC11

**Which fish form the default cohort?**

Other · Settled by an agent · 2026-12-21 · Affects PRJNA1043102; PRJEB47792

All 29 candidates (31 QC-passing wild WGS fish minus the two DNA quality concerns): 25 Danish, 2 Achterwasser (R5, R50), 2 lake Muddus. No separate links, no haploid-like animals (filtered F at most 0.39), no families: within-population KING at background in every population. No selection.tsv changes.

**Rationale**  
Pruned for close relatives; none present.

**Evidence**  
unrelated.tsv; pairs.tsv; [DEC6](#dec6); [DEC10](#dec10)  
Policy 14, 41

## DEC12

**Which biological populations are supported?**

Other · Settled by an agent · 2026-12-21 · Affects PRJNA1043102; PRJEB47792

Six: Lake Muddus (2), Lake Glenstrup (5), Lake Flynder (5), Lake Nors (5), Nissum and Ringkoebing fjords (10), Achterwasser (5). P1 separates all its populations by FST 0.04-0.14 and ADMIXTURE at K=7 except NIS/RIN (FST 0), and the report PCA gives each its own cluster (NIS and RIN overlapping). Isolated lakes kept apart: lake-lake differentiation equals lake-fjord. WGBS fish unassigned (no genotypes).

**Rationale**  
Published structure plus report PCA; geography alone not used.

**Evidence**  
populations.tsv; P1:Table 2; P1:Results; pca/pca.tsv  
Policy 42

## DEC13

**Which papers generated the sheet runs?**

Metadata · Settled by an agent · 2026-12-21 · Affects species

PRJNA1043102: P1; PRJNA559821: P2; PRJEB47792: P3; each by its data availability statement naming the BioProject, with sample-level matches. P7 reuses PRJEB47792.

**Rationale**  
Direct data statements.

**Evidence**  
bioprojects.tsv; P1; P2; P3; P7  
Policy 2
