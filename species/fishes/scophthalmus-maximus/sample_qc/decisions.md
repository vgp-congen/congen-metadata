# *Scophthalmus maximus* · Review decisions

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

**15 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC2](#dec2) | Data type | Is USC-Turbot-SR a pool? | settled |
| [DEC3](#dec3) | Data type | What is the data type of the P2 male's sheet data? | settled |
| [DEC4](#dec4) | Data type | What is the data type of the P2 female's mixed sheet libraries? | settled |
| [DEC11](#dec11) | QC or identity | Does any other cohort member need a DNA quality note, concern or failure? | settled |
| [DEC5](#dec5) | Other | What is the origin of the ten PRJNA649485 fish and their combined sample? | settled |
| [DEC6](#dec6) | Other | What is the origin of the two P2 fish held at the Yellow Sea Fisheries Research Institute? | settled |
| [DEC7](#dec7) | Other | What is the origin of the P4 WW super-female, and does it need a flag? | settled |
| [DEC8](#dec8) | Other | What is the origin of the P1 genome fish (SMAX1)? | settled |
| [DEC9](#dec9) | Other | What is the biological provenance of the ten PRJNA649485 fish? | settled |
| [DEC10](#dec10) | Other | Is the P2 male's genotype set usable for ordinary population genomics? | settled |
| [DEC12](#dec12) | Relatedness | How do kinship statistics calibrate in this cohort? | settled |
| [DEC13](#dec13) | Relatedness | Which farm pairs are close relatives? | settled |
| [DEC14](#dec14) | Relatedness | How should the haploid-like WW super-female be treated in kinship and the cohort? | settled |
| [DEC15](#dec15) | Other | Which samples form the default cohort? | settled |
| [DEC1](#dec1) | Metadata | Which paper generated the PRJNA649485 sheet runs? | settled |

## DEC2

**Is USC-Turbot-SR a pool?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN15667284

pool_seq = yes: its run is the combined reads of the ten individual fish (spots and bases equal the sums of SRR12519218-SRR12519227); fails QC as pool-seq and is excluded from kinship

**Rationale**  
Exact volume identity with the ten sheet runs; BioSample description '5 Turbot Males and 5 Turbot Females'; P5 data statement names its experiment SRX8843737 for the ten fish. Independent reviewer agreed (high)

**Evidence**  
runs.tsv; biosamples.tsv; D1; P5 Data availability; calls.md Pooling  
Policy 31

## DEC3

**What is the data type of the P2 male's sheet data?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN11618027

WGS: mate pair (only sheet run is the 2 kb Nextera mate-pair library DLP-2k)

**Rationale**  
Run bases 16,837,811,700 equal P2 Table 1 male 2 kb raw 16.84 Gb; P2 Methods: Nextera Mate Pair kit. Independent reviewer agreed (high)

**Evidence**  
runs.tsv; P2 Methods, Table 1; D1 SRX5817039.xml  
Policy 11

## DEC4

**What is the data type of the P2 female's mixed sheet libraries?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN11618026

WGS: 20.33 Gb paired-end (170 bp) against 4.02 Gb long-insert mate pair (10k, 40); mate pair does not dominate

**Rationale**  
POLICY 11 default for mixed WGS preparations; volumes from runs.tsv and P2 Table 1. Independent reviewer agreed (high)

**Evidence**  
runs.tsv; P2 Methods, Table 1  
Policy 11

## DEC11

**Does any other cohort member need a DNA quality note, concern or failure?**

QC or identity · Settled by an agent · 2026-12-22 · Affects SAMEA3673148; SAMN11618026; SAMN15907216-SAMN15907225; SAMN24443466

No: the other 13 diagnostic samples pass without notes; SAMN15907223 and SAMN15907225 sit at the edge of the farm group on allele-depth measures but within explicable ranges; SAMN24443466's residual heterozygotes are the errors of a homozygous genome

**Rationale**  
Comparison against the species and the protocol-matched farm group (kinship/qc_comparisons.tsv); transversion check, substitution spectrum and missingness by allele frequency ordinary. Independent reviewer agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/substitutions.tsv; calls.md DNA quality  
Policy 23, 47

## DEC5

**What is the origin of the ten PRJNA649485 fish and their combined sample?**

Other · Settled by an agent · 2026-12-22 · Affects PRJNA649485

bred line (basis paper): farm fish from a turbot company's breeding programme, selectively bred for five generations

**Rationale**  
P5 Methods, linked by its data statement to SRX8843737, whose reads are exactly these ten runs; BioSamples 'Turbot farm', 'Indoor tanks', isolates FarmMale/FarmFemale. Independent reviewer agreed (high)

**Evidence**  
P5 Methods, Data availability; biosamples.tsv; BP(PRJNA649485); calls.md Sample type  
Policy 19, 7

## DEC6

**What is the origin of the two P2 fish held at the Yellow Sea Fisheries Research Institute?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN11618026; SAMN11618027

bred line (possible), basis judgement

**Rationale**  
Turbot was introduced to China for farming (P2); fish held at a fisheries institute; no source states their source; record note 'Wild-type' read as unselected stock (POLICY 7) but a wild-caught import is not excluded. Independent reviewer agreed (moderate)

**Evidence**  
P2 Background &amp; Summary, Methods; biosamples.tsv; calls.md Sample type  
Policy 19, 7

## DEC7

**What is the origin of the P4 WW super-female, and does it need a flag?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN24443466

bred line (possible), basis judgement, with flag 'WW super-female, homozygous across the genome (filtered F 0.99), production not described'

**Rationale**  
P4: 'a super-female (WW) turbot' from YSFRI; turbot introduced to China in 1992 for aquaculture (P4); WW needs a ZW sire or gynogenesis; production method undocumented, so no manipulation is named; alternative captive (institute research line). Independent reviewer: bred line (possible) with a flag (moderate)

**Evidence**  
P4 Methods, Background &amp; Summary; P2 Background &amp; Summary; kinship/samples_stats.tsv; calls.md Sample type  
Policy 19, 20

## DEC8

**What is the origin of the P1 genome fish (SMAX1)?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA3673148

unknown: neither P1 nor the BioSample describes the fish

**Rationale**  
P1 text and Supplementary File 1 searched; BioSample only 'Turbot genomic DNA'; aquaculture aims are not origin evidence. Independent reviewer agreed (moderate)

**Evidence**  
P1; biosamples.tsv; calls.md Sample type  
Policy 6, 19, 54

## DEC9

**What is the biological provenance of the ten PRJNA649485 fish?**

Other · Settled by an agent · 2026-12-22 · Affects PRJNA649485

Founders' wild origin, Atlantic Ocean: Northeast Atlantic (basis paper); the record place and coordinates (Spain: Ribeira, 42.5 N 8.8 W) are the farm's and are not used

**Rationale**  
P5: 'The origin of the founders was the NE Atlantic Ocean'; record env fields show a farm in indoor tanks

**Evidence**  
P5 Methods, Discussion; biosamples.tsv; calls.md Provenance  
Policy 9

## DEC10

**Is the P2 male's genotype set usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN11618027

Fail by judgement: genotype-dependent missingness (missing calls concentrated where the alternative allele is rare), inflating heterozygosity and ALT dosage per called site by about 1.2 times

**Rationale**  
Missing rate 0.220 at sites where ALT is rare against 0.033 where near fixed; three controls flat at 0.01-0.06; genome-wide; called genotypes otherwise ordinary; cause untestable (sole mate-pair sample). Independent reviewer moved from pass with concern to fail by judgement (moderate) after this test

**Evidence**  
investigations/missing_by_alt_frequency.py; kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; kinship/qc_comparisons.tsv; calls.md DNA quality  
Policy 23, 47, 11, 37

## DEC12

**How do kinship statistics calibrate in this cohort?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN15907216-SAMN15907225; SAMN24443466

Four male-female farm pairs at filtered KING 0.24-0.30 and IBS0 0.006-0.011 are likely full siblings; the remaining farm pairs form a continuous background (KING 0.01-0.11, IBS0 0.023-0.036), the top of which (about 0.1, k0 0.54-0.62) is second degree or weaker; all pairs across studies are unrelated (KING -0.05 to 0.03, IBS0 0.038-0.050); SAMN24443466's KING-robust is uninterpretable

**Rationale**  
Filtered KING against IBS0 in kinship/kinship.html, with k0, heterozygote concordance and dp6/dp10/transversion sensitivity; whole-panel results agree. Independent reviewer agreed

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/whole/pairs_stats.tsv; calls.md Kinship  
Policy 25, 34, 41

## DEC13

**Which farm pairs are close relatives?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN15907216; SAMN15907218; SAMN15907219; SAMN15907220; SAMN15907221; SAMN15907222; SAMN15907224; SAMN15907225

close relative (separate): SAMN15907216-SAMN15907222, SAMN15907218-SAMN15907221, SAMN15907219-SAMN15907224, SAMN15907220-SAMN15907225; more distant relative (record): SAMN15907216-SAMN15907218, SAMN15907216-SAMN15907221, SAMN15907218-SAMN15907222, SAMN15907221-SAMN15907222, SAMN15907217-SAMN15907220, SAMN15907217-SAMN15907225

**Rationale**  
Calibration [DEC12](#dec12); contradicts P5's 'unrelated' selection; fits the BioProject's ZZ male and WW female sib design. All are bred line, so only the report PCA is affected

**Evidence**  
kinship/pairs_stats.tsv; P5 Methods; BP(PRJNA649485); calls.md Kinship  
Policy 41, 25

## DEC14

**How should the haploid-like WW super-female be treated in kinship and the cohort?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN24443466

flag: insufficient kinship information; IBS0 with every partner excludes a duplicate, parent or offspring; not admitted to the cohort (not wild) and projected in the report PCA

**Rationale**  
Filtered F 0.9864 at 75.6x is genuine homozygosity; KING-robust -159 to -92 on 95-187 heterozygotes; IBS0 0.130-0.141 uniform

**Evidence**  
kinship/samples_stats.tsv; kinship/pairs_stats.tsv; calls.md Kinship  
Policy 43, 34

## DEC15

**Which samples form the default cohort?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA3673148; SAMN11618026; SAMN11618027; SAMN15907216-SAMN15907225; SAMN24443466

None: no sample is wild or possibly wild (11 bred line, 3 bred line (possible), 1 unknown), so the default cohort is empty

**Rationale**  
Sample types [DEC5](#dec5)-[DEC8](#dec8)

**Evidence**  
samples.tsv; unrelated.tsv; calls.md Default cohort  
Policy 14, 41

## DEC1

**Which paper generated the PRJNA649485 sheet runs?**

Metadata · Settled by an agent · 2026-12-22 · Affects SAMN15667284; SAMN15907216-SAMN15907225

P3 (Martínez et al. 2021, Genomics), link sample_match, moderate confidence; P5 (Andersen et al. 2023) is a later use of the same data by the same group

**Rationale**  
BioProject text is the P3 study plan (ZZ/WW resequencing, Nanopore reassembly, 36-family 2bRAD GWAS) and matches the P3 abstract; data deposited 2020, two years before P5; P5 names NovaSeq 6000 but runs are HiSeq 2500. P3 full text not obtained

**Evidence**  
BP(PRJNA649485); D4; P5 Data availability and Methods; D1 filereport_PRJNA649485.tsv; calls.md BioProject sources  
Policy 2
