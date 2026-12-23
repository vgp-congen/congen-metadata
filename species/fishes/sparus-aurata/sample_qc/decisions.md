# *Sparus aurata* · Review decisions

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

**10 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC4](#dec4) | Duplicates | Are the 16 PRJNA551969 sheet BioSamples one animal, and which copy is kept? | settled |
| [DEC2](#dec2) | Data type | Are the four PRJNA1050571 WGS samples pools of several fish or individual genomes? | settled |
| [DEC9](#dec9) | Data type | Which papers generated the three PRJEB33627 pools? | settled |
| [DEC10](#dec10) | QC or identity | How should the DNA quality of the three passing individual genomes be judged when the primary statistics are distorted by the cohort composition? | settled |
| [DEC1](#dec1) | Relatedness | How should kinship statistics be read in this cohort? | settled |
| [DEC3](#dec3) | Other | What is the origin of the fish in the four PRJNA1050571 WGS samples? | settled |
| [DEC5](#dec5) | Other | What is the origin of the IATS male sequenced in PRJNA551969? | settled |
| [DEC6](#dec6) | Other | What is the origin of the doubled-haploid larva of P1? | settled |
| [DEC7](#dec7) | Other | What is the origin of fSpaAur1, the reference individual? | settled |
| [DEC8](#dec8) | Other | Did the parser read REV1's flag on SAMN12172394 correctly? | settled |

## DEC4

**Are the 16 PRJNA551969 sheet BioSamples one animal, and which copy is kept?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN12172394; SAMN12172395; SAMN12172396; SAMN12172397; SAMN12172398; SAMN12172399; SAMN12172400; SAMN12172401; SAMN12172406; SAMN12172407; SAMN12172408; SAMN12172409; SAMN12172410; SAMN12172411; SAMN12172412; SAMN12172413

Same genome, records match: one IATS male sequenced as lane files of two TruSeq libraries. Keep SAMN12172412 (highest mean depth 15.59); the other 15 fail as duplicates of it

**Rationale**  
paper documents one male; identical records; no opposite homozygotes

**Evidence**  
P2 Fish and Tissue Processing, Data Availability; BioSample records; kinship/pairs_stats.tsv; plink.king; [DEC1](#dec1)  
Policy 13, 22, 34

## DEC2

**Are the four PRJNA1050571 WGS samples pools of several fish or individual genomes?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN38739610; SAMN38739612; SAMN38739614; SAMN38739616

pool_seq = yes for all four: pooled DNA of distinct farm fish (fail as pool-seq)

**Rationale**  
same-lab paper describes four pools; a later paper links the accession to it; genotypes match known pools

**Evidence**  
P8 2.2; P9 Methods ref 39; P3 Methods (contrary: "four individuals"); D4; D12; investigations/ab_pool_controls.py; plink.king; independent review (calls.md)  
Policy 31, 10

## DEC9

**Which papers generated the three PRJEB33627 pools?**

Data type · Settled by an agent · 2026-12-21 · Affects PRJEB33627

P5 (pigmentation, 2020) for SAMEA6240348 and SAMEA6240470; P6 (lack of operculum, 2021) for SAMEA8065503; both by sample match from abstracts, full texts not obtained. P7 (2023) is a later paper by the same group that cites PRJEB33627

**Rationale**  
pool counts, phenotypes, group, centre and release dates match the abstracts

**Evidence**  
P5 Abstract; P6 Abstract; P7; BP(PRJEB33627); D5; runs.tsv ReleaseDate  
Policy 2, 12

## DEC10

**How should the DNA quality of the three passing individual genomes be judged when the primary statistics are distorted by the cohort composition?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMEA104384835; SAMN12172412; SAMN07965931

Pass for SAMEA104384835, SAMN12172412 and SAMN07965931: allele fractions measured without cohort-based site filters are ordinary for the two diploids, no substitution class stands out, and the doubled haploid is homozygous as designed

**Rationale**  
composition explains the shifted filtered statistics; independent check ordinary

**Evidence**  
kinship/samples_stats.tsv; kinship/substitutions.tsv; investigations/ab_pool_controls.py; background run (calls.md)  
Policy 23

## DEC1

**How should kinship statistics be read in this cohort?**

Relatedness · Settled by an agent · 2026-12-21 · Affects species

The diagnostic cohort (18 samples after excluding 57 pools) holds only three distinct genomes: 16 BioSamples of one IATS male, the VGP reference individual and a doubled-haploid larva. Identity is read from opposite homozygotes and IBS0 (0-3 opposite among 36,616-53,835 joint sites within the IATS set against 955-1,219 for the reference individual versus the IATS male); filtered KING, F and allele-balance summaries are distorted by the composition and by the doubled haploid, and no other relationship class can be calibrated

**Rationale**  
composition-driven filters; identity contrast is decisive; no relatives testable

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/filters.md; background run with one copy per genome (calls.md); plink.king  
Policy 25, 34

## DEC3

**What is the origin of the fish in the four PRJNA1050571 WGS samples?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN38739610; SAMN38739612; SAMN38739614; SAMN38739616

bred line (possible): fish selected from European aquaculture farms per P8; the farm origin depends on the inferred P8 link

**Rationale**  
P8 farm statement via the P9 link; P3 and records give only countries

**Evidence**  
P8 2.2; P9 Methods; P3 Methods; BioSample geo_loc_name; D10 (PerformFISH grant)  
Policy 19, 7

## DEC5

**What is the origin of the IATS male sequenced in PRJNA551969?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN12172394; SAMN12172395; SAMN12172396; SAMN12172397; SAMN12172398; SAMN12172399; SAMN12172400; SAMN12172401; SAMN12172406; SAMN12172407; SAMN12172408; SAMN12172409; SAMN12172410; SAMN12172411; SAMN12172412; SAMN12172413

bred line (possible): reared from early life stages at an aquaculture research facility; hatchery-produced aquaculture stock is the likely source, captive research stock or wild-collected juveniles remain possible

**Rationale**  
only the institute's aquaculture setting points to farm stock

**Evidence**  
P2 Fish and Tissue Processing; BP(PRJNA551969) description  
Policy 19, 7

## DEC6

**What is the origin of the doubled-haploid larva of P1?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN07965931

bred line (possible) with flag: mitogynogenetic doubled haploid. Produced from a commercial-production breeder at the Valle Cà Zuliani hatchery; that farm's broodstock included wild-caught fish, so a wild-caught mother (captive) remains possible

**Rationale**  
laboratory manipulation of a farm breeder's eggs; mother's origin not stated

**Evidence**  
P1 Methods; P1 Supplementary Data 9; BioSample SAMN07965931  
Policy 19, 20

## DEC7

**What is the origin of fSpaAur1, the reference individual?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA104384835

unknown: no record, ENA field, GenomeArk page or paper states where the fish came from; a provider gives no origin

**Rationale**  
nothing documented

**Evidence**  
BioSample SAMEA104384835; D1; D7; D14; Europe PMC searches (bioprojects.tsv)  
Policy 54, 6

## DEC8

**Did the parser read REV1's flag on SAMN12172394 correctly?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN12172394

review correction REV1 flag = depth

**Rationale**  
"falls on each other on PCA space" describes duplicates overlapping, which SPEC 6.4 does not count; "all have low depth" names depth

**Evidence**  
reviews.json REV1 flag: "looks like duplicates, all have low depth and also falls on each other on PCA space,"  
Policy 32
