# *Ovis aries* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

**17 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC4](#dec4) | Data type | Which data type are the six sheet runs of the Daqingshan mouflon? | settled |
| [DEC16](#dec16) | Sample type | Which wild samples form the default cohort? | settled |
| [DEC7](#dec7) | QC or identity | Is X-471 a Tibetan sheep or an argali x Tibetan sheep hybrid descendant? | settled |
| [DEC10](#dec10) | QC or identity | Do any passing samples have DNA quality problems? | settled |
| [DEC14](#dec14) | QC or identity | Are the mouflon another species or genetically divergent beyond population structure? | settled |
| [DEC1](#dec1) | Relatedness | How do filtered KING and IBS0 separate relatives in this cohort, and which pairs are close? | settled |
| [DEC2](#dec2) | Other | Where were the three European mouflon of P1 born? | settled |
| [DEC3](#dec3) | Other | Where was the Daqingshan mouflon born? | settled |
| [DEC5](#dec5) | Other | What kind of data is the Assaf ewe run? | settled |
| [DEC6](#dec6) | Other | Is TH-5 whole-genome sequencing despite the SRA selection "Reduced Representation"? | settled |
| [DEC8](#dec8) | Relatedness | How are MUF1 and MUF2-1 related? | settled |
| [DEC9](#dec9) | Relatedness | How are MUF2-1 and MUF3-1 related? | settled |
| [DEC11](#dec11) | Other | Does the sex conflict for EXS001 (title Female; P9 m; X behaves as male) cast doubt on the sample? | settled |
| [DEC12](#dec12) | Other | What are the domestic sheep of the sheet? | settled |
| [DEC15](#dec15) | Other | Which populations should analysts use? | settled |
| [DEC17](#dec17) | Other | How should the crossbred osteogenesis imperfecta lamb be described? | settled |
| [DEC13](#dec13) | Metadata | Which paper generated the SFK1 Illumina run? | settled |

## DEC4

**Which data type are the six sheet runs of the Daqingshan mouflon?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN06909321

WGS: five short-insert paired-end runs (72.48 Gb) and one 15 kb mate-pair run (16.08 Gb, 18%); mate pair does not dominate

**Rationale**  
library per run from P4 Supplementary Table 1; ENA has one shared experiment without library detail

**Evidence**  
P4 (Supplementary Table 1, Methods); D3 (SRX2793828); runs.tsv  
Policy 11

## DEC16

**Which wild samples form the default cohort?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMN21500175; SAMN21500176; SAMN21500177

All three Säppi mouflon; their weaker ties are recorded and cost no samples; no family is over-sampled beyond the island background

**Rationale**  
three wild candidates, no separate links, filtered F below 0.90

**Evidence**  
unrelated.tsv; pairs.tsv; [DEC8](#dec8); [DEC9](#dec9)  
Policy 14, 41, 43

## DEC7

**Is X-471 a Tibetan sheep or an argali x Tibetan sheep hybrid descendant?**

QC or identity · Settled by an agent · 2026-12-22 · Affects SAMN28099837

Tibetan sheep: bred line, no hybrid flag

**Rationale**  
P5 Table S11 lists X-471 in the Tibetan sheep block, not the hybrid block, with read counts matching this run; record strain Tibetan sheep; kinship and PCA place it with the domestic sheep

**Evidence**  
P5 (Data access, Table S11, Table S14); biosamples.tsv; pca/pca.tsv; kinship/pairs_stats.tsv  
Policy 19, 28

## DEC10

**Do any passing samples have DNA quality problems?**

QC or identity · Settled by an agent · 2026-12-22 · Affects SAMN25524982

All passing samples pass. YNS_88 (SAMN25524982) gets a DNA quality note for dispersed heterozygote allele balance without homozygote signs of a second genome; no concerns and no judgement failures

**Rationale**  
genotype-level diagnostics compared within the 8-13x depth group, domestic breeds and the mouflon group; damage screen ordinary

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/substitutions.tsv; kinship/hom_bins.tsv  
Policy 23, 39, 47

## DEC14

**Are the mouflon another species or genetically divergent beyond population structure?**

QC or identity · Settled by an agent · 2026-12-22 · Affects SAMN21500175; SAMN21500176; SAMN21500177; SAMN06909321

No: Ovis aries musimon is a subspecies of Ovis aries in NCBI Taxonomy and a feral derivative of domestic sheep (P1, P2); recorded subspecies note only, no divergence flag

**Rationale**  
genetic distinctness matches a separate population (PC1), not a separate species

**Evidence**  
P1; P2; pca/pca.tsv; kinship/pairs_stats.tsv  
Policy 27, 48

## DEC1

**How do filtered KING and IBS0 separate relatives in this cohort, and which pairs are close?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN21500175; SAMN21500176; SAMN21500177

Calibrated within breed and within the Säppi mouflon. Unrelated same-breed domestic pairs give filtered KING -0.04 to 0.005 with IBS0 0.017-0.020; different breeds give lower KING (to -0.40) because KING-robust falls with population divergence; mouflon against domestic animals give -1.34 to -1.98. Within the three mouflon, KING -0.028 (MUF1-MUF3-1), 0.026 (MUF2-1-MUF3-1) and 0.071 (MUF1-MUF2-1). No pair approaches first degree (about 0.25); no duplicates. No whole-row shifts apart from the expected breed and mouflon structure; SAMN06909321 (high missingness) and SAMN05285148 (4x) compare on few sites. No documented relationships exist to check against

**Rationale**  
kinship within breeds and within the mouflon trio; ranks stable at strict and transversion settings

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/whole/pairs_stats.tsv; plink.king  
Policy 25, 34, 41

## DEC2

**Where were the three European mouflon of P1 born?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN21500175; SAMN21500176; SAMN21500177

wild, with the note introduced population (Säppi, Finland); place Finland: Satakunta, Säppi at P1's point 61.4770, 21.3520

**Rationale**  
P1 point lies on Säppi island; the same group took its mouflon from the introduced Säppi population (P18, P19), described as transported from Sardinia/Corsica (P2); no source suggests captivity. Independent reviewer agreed (calls.md)

**Evidence**  
P1 (Supplementary Data 1); P2; P18; P19; D4; P3 and D6 (no link); biosamples.tsv  
Policy 19, 49, 9

## DEC3

**Where was the Daqingshan mouflon born?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN06909321

captive (possible), zoo animal, origin unknown: may be wild-born or captive-bred; no provenance

**Rationale**  
held at Daqingshan Wild Animal Park, birthplace unrecorded; European mouflon are not native to China

**Evidence**  
P4 (Methods); biosamples.tsv  
Policy 19, 49, 9

## DEC5

**What kind of data is the Assaf ewe run?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA112160742

non-WGS: methylation (whole-genome bisulfite sequencing of milk somatic cell DNA); fails QC

**Rationale**  
P6 methods and WGBS mapping table name this ewe; library name says WGBS; SRA strategy WGS is wrong

**Evidence**  
P6 (Methods, Supplementary Table 2); D3 (ERX10056971); runs.tsv  
Policy 11

## DEC6

**Is TH-5 whole-genome sequencing despite the SRA selection "Reduced Representation"?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN44773879

WGS

**Rationale**  
BioProject and design text say whole genome resequencing; genome-wide coverage and missingness like the other WGS samples

**Evidence**  
bioprojects.tsv (PRJNA1186817); D3 (SRX26739855); qc_report.tsv; individuals.imiss  
Policy 11

## DEC8

**How are MUF1 and MUF2-1 related?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN21500175; SAMN21500176

more distant relative (leans second degree), cohort_effect record; both stay in the default cohort

**Rationale**  
KING 0.071, 0.10 above the trio baseline, far below first degree; stable across settings

**Evidence**  
kinship/pairs_stats.tsv; [DEC1](#dec1)  
Policy 25, 41

## DEC9

**How are MUF2-1 and MUF3-1 related?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN21500176; SAMN21500177

more distant relative (low confidence; second or third degree or island background), cohort_effect record

**Rationale**  
KING 0.026 with fewer opposite homozygotes than the trio baseline; far below first degree

**Evidence**  
kinship/pairs_stats.tsv; [DEC1](#dec1)  
Policy 25, 41

## DEC11

**Does the sex conflict for EXS001 (title Female; P9 m; X behaves as male) cast doubt on the sample?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA5239890

Keep the sample and label; record male from P9 in kinship/sex.tsv and flag the title in attention; the conflict changes no decision for a bred-line sample

**Rationale**  
the data generators list it as m and the genotypes agree; the ENA title is the odd one out

**Evidence**  
P9 (Online Resource 3); kinship/chromosome_stats.tsv; biosamples.tsv  
Policy 9, 44

## DEC12

**What are the domestic sheep of the sheet?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA112160742; SAMEA112775188; SAMEA5239890; SAMEA8492257; SAMN05285148; SAMN05285224; SAMN07344165; SAMN11022558; SAMN11022721; SAMN15575712; SAMN15575730; SAMN23487767; SAMN25524948; SAMN25524982; SAMN27647613; SAMN28099837; SAMN43821053; SAMN43821096; SAMN44414226; SAMN44414283; SAMN44773879; SAMN47932393

bred line for all 22 domestic animals (named breeds, crosses, village and farm sheep); no provenance, holding places in location_notes

**Rationale**  
records and papers name domestic breeds or farms; no wild origin applies

**Evidence**  
biosamples.tsv; P5; P6; P8; P9; P11; P12; P13; P14  
Policy 19, 9

## DEC15

**Which populations should analysts use?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN21500175; SAMN21500176; SAMN21500177; SAMN06909321

Two: European mouflon of Säppi (3) and domestic sheep (22, with strong breed structure); the zoo mouflon SAMN06909321 is left unassigned

**Rationale**  
PC1 separates mouflon from all domestic animals; the domestic animals belong to many breeds but form one domestic population for this purpose

**Evidence**  
pca/pca.tsv; P1; P2; populations.tsv  
Policy 42

## DEC17

**How should the crossbred osteogenesis imperfecta lamb be described?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA112775188

bred line with flag: crossbred lamb (Charollais x (Lleyn x Romney)) and a disease-case note; passes QC

**Rationale**  
P8 identifies it as an aborted crossbred case carrying a pathogenic heterozygous COL1A1 variant

**Evidence**  
P8 (Table S1, Results)  
Policy 19

## DEC13

**Which paper generated the SFK1 Illumina run?**

Metadata · Settled by an agent · 2026-12-22 · Affects SAMN23487767

P15 (sheep pangenome), by sample_match

**Rationale**  
same individual name, breed, institution, HiFi plus Illumina design and depth; P15 deposits under another BioProject and its sample table was not obtained

**Evidence**  
P15 (Methods, Data access); D2 (PRJNA784366); bioprojects.tsv  
Policy 2
