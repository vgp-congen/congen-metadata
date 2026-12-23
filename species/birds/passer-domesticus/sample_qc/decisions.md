# *Passer domesticus* · Review decisions

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

**15 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC3](#dec3) | Data type | What data type are the sheet runs of SAMN02929199? | settled |
| [DEC6](#dec6) | QC or identity | Are the 10 P. d. bactrianus birds another species or genetically divergent beyond population structure? | settled |
| [DEC4](#dec4) | Other | Does the parser read REV1's flag of SAMN02929199 correctly? | settled |
| [DEC5](#dec5) | Other | Where did the 27 sampled birds come from? | settled |
| [DEC7](#dec7) | Relatedness | How are relationships read in this cohort? | settled |
| [DEC8](#dec8) | Relatedness | How are 8M31651 (Leka 2010) and 8N73248 (Lauvøya 2013) related? | settled |
| [DEC9](#dec9) | Relatedness | How are the two Lauvøya birds 8N73248 and 8N73604 related? | settled |
| [DEC10](#dec10) | Other | Is the DNA of SAMN02929199 (8887266, mate-pair data only) suitable for ordinary use? | settled |
| [DEC11](#dec11) | Other | Is the DNA of SAMEA4785095 (KAZ14014) suitable for ordinary use? | settled |
| [DEC12](#dec12) | Other | Is the DNA of SAMEA4785089 (FR064) suitable for ordinary use? | settled |
| [DEC13](#dec13) | Other | Four birds recorded male have female-like Z and W genotypes. What is recorded? | settled |
| [DEC14](#dec14) | Other | Which populations are supported? | settled |
| [DEC1](#dec1) | Metadata | Which paper generated the 20 sheet runs of PRJEB27649? | settled |
| [DEC2](#dec2) | Metadata | Which paper generated the 7 sheet samples of PRJNA255814? | settled |
| [DEC15](#dec15) | Metadata | Which coordinates represent the Leka birds 8L64869 and 8M31651? | settled |

## DEC3

**What data type are the sheet runs of SAMN02929199?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN02929199

WGS: mate pair

**Rationale**  
both sheet runs are the 10 kb and 3 kb mate-pair assembly libraries (ENA design descriptions; read counts match Elgvin table S1); no paired-end run is on the sheet

**Evidence**  
D2:SRX2700193; D2:SRX2700196; P4:table S1; runs.tsv  
Policy 11

## DEC6

**Are the 10 P. d. bactrianus birds another species or genetically divergent beyond population structure?**

QC or identity · Settled by an agent · 2026-12-22 · Affects SAMEA4785093; SAMEA4785095; SAMEA4785098; SAMEA4785101; SAMEA4785112; SAMEA4785113; SAMEA4785114; SAMEA4785115; SAMEA4785119; SAMEA4785120

No: recorded subspecies bactrianus of the focal species, within-species population structure; no other-species value and no divergent flag

**Rationale**  
BioSample organism is the trinomial P. domesticus bactrianus; the source treats it as a house sparrow subspecies split about 11 kya that forms a separate PCA and ADMIXTURE cluster; in this cohort it is one coherent cluster with no individual beyond that structure (independent reviewer agreed)

**Evidence**  
R:organism; P2:Introduction; P2:Results; BP(PRJEB27649); pipeline plink.eigenvec; kinship/samples_stats.tsv  
Policy 27, 48

## DEC4

**Does the parser read REV1's flag of SAMN02929199 correctly?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN02929199

review correction REV1 flag = miss,dups

**Rationale**  
"dplicates" is a misspelling of duplicates and "abnormally high" duplicates names the duplicate rate (percent_duplicates 48.55, the cohort maximum); the parser read missingness only. The flag stays a flag and missingness is not counted on mate-pair data

**Evidence**  
reviews.json REV1 flag: "Abnormally high missingness and abnormally high dplicates"  
Policy 32

## DEC5

**Where did the 27 sampled birds come from?**

Other · Settled by an agent · 2026-12-22 · Affects species

wild, basis paper for all 27

**Rationale**  
Ravinet et al. 2018 caught free-living sparrows with mist nets and released them; Elgvin et al. 2017 mist-netted male house sparrows from Norwegian island populations; 8887266 was a juvenile born on Aldra in a monitored wild population. No captive birds described

**Evidence**  
P2:Methods; P3:Table S1; P4:Materials and Methods; P4:table S3; R(SAMN02929199):birth location  
Policy 19

## DEC7

**How are relationships read in this cohort?**

Relatedness · Settled by an agent · 2026-12-22 · Affects species

Filtered KING and IBS0 separate one parent–offspring-like pair (KING 0.226, 8 opposite homozygotes of 43241) from a background of KING -0.06 to 0.03; other leads are background except one weak within-island tie; KING is uninformative for the inbred mate-pair sample SAMN02929199, whose opposite-homozygote rate rules out first-degree kin; KAZ14014 has a whole-row upward KING shift from its DNA quality signal

**Rationale**  
population structure (house vs Bactrianus) and island inbreeding set group baselines; leads stable at dp6, dp10, strict and tv settings and on the whole panel

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/whole/pairs_stats.tsv; plink.king  
Policy 25, 34

## DEC8

**How are 8M31651 (Leka 2010) and 8N73248 (Lauvøya 2013) related?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN06619695; SAMN06619700

close relative (parent–offspring favoured over full siblings), high confidence, cohort_effect separate; not the same animal

**Rationale**  
filtered KING 0.226 stable across settings; 8 opposite homozygotes in 43241 joint sites against 1062–2159 for other Norwegian pairs; hetconc 0.504; discordance 0.54 excludes identity; different rings, islands and dates; independent reviewer agreed

**Evidence**  
kinship/pairs_stats.tsv; kinship/kinship.html; P4:table S3; [DEC7](#dec7)  
Policy 25, 41

## DEC9

**How are the two Lauvøya birds 8N73248 and 8N73604 related?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN06619700; SAMN06619701

more distant relative, low confidence, cohort_effect record

**Rationale**  
filtered KING 0.033 against a Norwegian pair median near -0.04, IBS0 0.0227 against about 0.030, stable at dp6 and dp10; sampled on the same island a day apart; consistent with a third-degree or weaker tie, nothing suggests first degree

**Evidence**  
kinship/pairs_stats.tsv; P4:table S3; [DEC7](#dec7)  
Policy 25, 41

## DEC10

**Is the DNA of SAMN02929199 (8887266, mate-pair data only) suitable for ordinary use?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN02929199

pass with notes (DNA quality note); not a concern

**Rationale**  
allele-balance shift and tails rest on few deep heterozygotes of a depth-7 sample with 49% duplicates; predictions of mixed DNA (other-allele reads at homozygous calls, female Z heterozygosity) are not met; heterozygosity deficit matches pedigree F 0.3125; spread across chromosomes. Initial lean was concern; independent reviewer favoured pass with notes

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/chromosome_stats.tsv; kinship/pairs_stats.tsv; P4:Materials and Methods; P4:table S1; qc_report.tsv; calls.md DNA quality  
Policy 23, 47

## DEC11

**Is the DNA of SAMEA4785095 (KAZ14014) suitable for ordinary use?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA4785095

pass with concern: flag: DNA quality concern (allele-balance shift and excess other-allele reads at homozygous calls). Check read-level allele counts in the BAM against the other Chokpak birds

**Rationale**  
against three Chokpak birds of the same depth, instrument and duplicate rate: ab_shift 0.041 positive with all 26 partners, vis_homref 4x, c_hom 4-7x, both allele-balance tails raised, raw heterozygosity above the Chokpak peer median on 30 of 31 autosomes and on Z, whole-row KING shift; genome-wide, no satisfactory explanation; standard filters remove most of it, so not a failure; independent reviewer agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/pairs_stats.tsv; kinship/chromosome_stats.tsv; calls.md DNA quality  
Policy 23, 47

## DEC12

**Is the DNA of SAMEA4785089 (FR064) suitable for ordinary use?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA4785089

pass with notes: DNA quality note on other-allele reads at homozygous reference calls

**Rationale**  
vis_homref 0.0058 and c_hom 0.0030 above the other Sales birds (0.0030–0.0037, 0.0013–0.0019) with a different read-filter and duplicate profile, but heterozygosity, F, allele-balance tails and kinship row are ordinary; independent reviewer read plain pass with an optional note

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; qc_report.tsv  
Policy 23, 39

## DEC13

**Four birds recorded male have female-like Z and W genotypes. What is recorded?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA4785111; SAMEA4785113; SAMEA4785119; SAMEA4785120

keep the recorded sex in kinship/sex.tsv; record the conflict in attention and calls.md; no label change, swap claim or QC effect

**Rationale**  
Z relative depth 0.45–0.55, Z heterozygote rate 0.006–0.011 and 350–386 W calls, as in recorded females, against Z depth 0.9–1.1 and 86–165 W calls in recorded males; a sex-associated anomaly alone cannot change a label (AGENTS)

**Evidence**  
kinship/chromosome_stats.tsv; kinship/sex.tsv; P3:Table S1; R:description  
Policy 44

## DEC14

**Which populations are supported?**

Other · Settled by an agent · 2026-12-22 · Affects species

two: European house sparrow (France and Norway, 17) and Bactrianus sparrow (Kazakhstan and Iran, 10)

**Rationale**  
the source finds Bactrianus a separate PCA/ADMIXTURE cluster with limited interbreeding and a split about 11 kya; Norway and France differ only slightly (Spanish ancestry gradient) and Norway itself is several islands, so they are kept together with residual structure noted

**Evidence**  
P2:Results; P2:Discussion; pca/pca.tsv; kinship/pairs_stats.tsv  
Policy 42

## DEC1

**Which paper generated the 20 sheet runs of PRJEB27649?**

Metadata · Settled by an agent · 2026-12-22 · Affects PRJEB27649

Ravinet et al. 2018 (P1), link sample_match

**Rationale**  
BioProject title and description are the paper title and abstract; Table S1 lists all 20 birds as This study; author version describes mist-net sampling and TruSeq sequencing at Genome Quebec; Europe PMC text-mines PRJEB27649 from the published text, which could not be read

**Evidence**  
P1; P2:Methods; P3:Table S1; D1; D4; BP(PRJEB27649)  
Policy 2, 12

## DEC2

**Which paper generated the 7 sheet samples of PRJNA255814?**

Metadata · Settled by an agent · 2026-12-22 · Affects PRJNA255814

Elgvin et al. 2017 (P4), link data_availability

**Rationale**  
data statement names BioProject PRJNA255814 with SRR5407744–SRR5407749 (reference assembly) and SRR5369936–SRR5369966 (population resequencing), covering all 8 sheet runs

**Evidence**  
P4:Acknowledgments, data and materials availability; P4:table S1; P4:table S3; D1  
Policy 2

## DEC15

**Which coordinates represent the Leka birds 8L64869 and 8M31651?**

Metadata · Settled by an agent · 2026-12-22 · Affects SAMN06619693; SAMN06619695

the generating paper's per-bird approximate points (P4 table S3), with Ravinet's single Leka point in location_notes

**Rationale**  
both accounts place the birds on Leka; Elgvin gives per-bird points, Ravinet one site point for all Leka birds 6-7 km away

**Evidence**  
P4:table S3; P3:Table S1  
Policy 9
