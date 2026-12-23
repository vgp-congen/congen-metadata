# *Salvelinus alpinus* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

**24 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC13](#dec13) | Data type | What data type are the PRJNA803600 libraries? | settled |
| [DEC11](#dec11) | Sample type | Where were the farmed fish of the Swedish breeding programme and the Sigerfjord farm born? | settled |
| [DEC17](#dec17) | Sample type | What provenance do the farmed fish carry? | settled |
| [DEC22](#dec22) | Sample type | Which wild fish form the default cohort, pruned for close relatives? | settled |
| [DEC18](#dec18) | QC or identity | Which chromosomes form the primary kinship panel? | settled |
| [DEC19](#dec19) | QC or identity | How are relationships calibrated in this species? | settled |
| [DEC21](#dec21) | QC or identity | Do any other fish raise a DNA quality concern? | settled |
| [DEC23](#dec23) | QC or identity | Which populations are defensible? | settled |
| [DEC8](#dec8) | Other | Where were the Swedish lake fish born? | settled |
| [DEC9](#dec9) | Other | Where were the Canadian fish born? | settled |
| [DEC10](#dec10) | Other | Where were the Loch Dughaill fish born? | settled |
| [DEC12](#dec12) | Other | Where were the Icy Waters fish born, and is a cross flag needed? | settled |
| [DEC14](#dec14) | Other | What is each Swedish lake fish's provenance? | settled |
| [DEC15](#dec15) | Other | What is each Canadian fish's provenance? | settled |
| [DEC16](#dec16) | Other | What is the Loch Dughaill fish's provenance? | settled |
| [DEC20](#dec20) | Other | Are SAMN47767038's genotypes usable for ordinary population genomics? | settled |
| [DEC24](#dec24) | Other | How are record metadata conflicts in PRJNA1031558 handled? | settled |
| [DEC1](#dec1) | Metadata | Which paper generated the PRJEB62707 runs on the sheet? | settled |
| [DEC2](#dec2) | Metadata | Which paper generated the PRJNA1031558 runs on the sheet? | settled |
| [DEC3](#dec3) | Metadata | Which paper generated the PRJNA516628 runs on the sheet? | settled |
| [DEC4](#dec4) | Metadata | Which paper generated the PRJNA803600 runs on the sheet? | settled |
| [DEC5](#dec5) | Metadata | Which paper generated the PRJNA808978 runs on the sheet? | settled |
| [DEC6](#dec6) | Metadata | Which paper generated the PRJNA860083 runs on the sheet? | settled |
| [DEC7](#dec7) | Metadata | Which paper generated the PRJNA946925 runs on the sheet? | settled |

## DEC13

**What data type are the PRJNA803600 libraries?**

Data type · Settled by an agent · 2026-12-21 · Affects PRJNA803600

non-WGS: methylation (EM-seq) for all 21; all other sheet samples are individual WGS

**Rationale**  
P6 methods and every sheet experiment design describe enzymatic methyl-seq; SRA strategy OTHER; the other projects describe individual whole-genome libraries

**Evidence**  
P6:Materials and methods; D8; RUN:LibraryStrategy  
Policy 4, 26

## DEC11

**Where were the farmed fish of the Swedish breeding programme and the Sigerfjord farm born?**

Sample type · Settled by an agent · 2026-12-21 · Affects PRJNA860083; PRJNA946925; PRJNA803600

bred line (paper) for all 54

**Rationale**  
Swedish fish are broodfish or 8th-9th generation males of the closed Swedish national breeding programme; Norwegian fish are broodfish of a commercial farm with its own egg production

**Evidence**  
P5:Materials and methods; P6:Materials and methods; P7:Materials and methods; R:breed  
Policy 19, 7

## DEC17

**What provenance do the farmed fish carry?**

Sample type · Settled by an agent · 2026-12-21 · Affects PRJNA860083; PRJNA946925; PRJNA803600; PRJNA516628

Swedish programme fish: Sweden: Hornavan (founders, paper); Sigerfjord fish: none (founders from several places); Icy Waters Tree River fish: Canada: Nunavut, Tree River (founders, paper); Icy Waters cross: none

**Rationale**  
Founders' shared wild origin is recorded for bred lines (SPEC 6.5); mixed founder origins leave the fields empty

**Evidence**  
P5:Materials and methods; P7:Materials and methods; P6:Materials and methods; P9:Materials and methods; R:breeding_history  
Policy 9

## DEC22

**Which wild fish form the default cohort, pruned for close relatives?**

Sample type · Settled by an agent · 2026-12-21 · Affects species

All 90 passing wild fish: no separate links among wild fish; weaker and uncertain ties are recorded at no cost; no extended family is over-sampled (the four 2017 Lilla Bävervattnet fish are related but few)

**Rationale**  
POLICY 41 keeps second-degree and uncertain-leaning-weaker pairs; no fish has filtered F &gt;= 0.90 or insufficient kinship information

**Evidence**  
pairs.tsv; unrelated.tsv; [DEC19](#dec19)  
Policy 14, 41, 43

## DEC18

**Which chromosomes form the primary kinship panel?**

QC or identity · Settled by an agent · 2026-12-21 · Affects species

nuclear panel of all 40 chromosomes (CM134117.1-CM134156.1), no sex-linked sequence, MT CM134157.1 organellar; reference sex unknown

**Rationale**  
Sex determination is sdY-based on an undifferentiated linkage group (AC04q in the Fraser map) not mapped to this assembly; recorded sexes show no chromosome with consistent sex-associated heterozygosity or depth; reference record conflicts on sex

**Evidence**  
D9; P8; P9; kinship/chromosome_stats.tsv; reference_biosample.tsv  
Policy 25, 44

## DEC19

**How are relationships calibrated in this species?**

QC or identity · Settled by an agent · 2026-12-21 · Affects species

Within populations only, against the median of the other within-group pairs: second degree expected near +0.11 KING with half the opposite-homozygote rate, first degree near +0.22 with a quarter or less. In the tiny Swedish lakes, pairs sampled 40 years apart (not first degree) reach the same KING and low opposite counts, so lake-wide shared ancestry is background. No pair among wild fish is supported as first degree; 30 pairs are recorded as second degree or weaker and 9 as uncertain leaning weaker; whole-row shifts: SAMN47767038 (down, DNA quality) and SAMN47767296 (+0.06, ordinary range)

**Rationale**  
Extreme structure (median KING to all partners -1 to -4); few heterozygotes in Swedish and Scottish fish; depth sensitivity at DP&gt;=6 and DP&gt;=10 weakens every first-degree reading; independent reviewer agreed

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; P1:ESM bam stats; calls.md Relationships  
Policy 25, 34, 41

## DEC21

**Do any other fish raise a DNA quality concern?**

QC or identity · Settled by an agent · 2026-12-21 · Affects species

No: all other individual WGS fish pass without notes. SAMN47767296 (ISU) reviewed: modestly raised heterozygote ratio and row shift within the cohort range, private heterozygotes like its peers. 1970s Swedish samples show no damage signal

**Rationale**  
Comparisons within populations of depth, heterozygosity, allele-balance tails, other-allele reads, substitution classes and kinship rows

**Evidence**  
kinship/qc_comparisons.tsv; kinship/substitutions.tsv; investigations/private_hets.py  
Policy 23, 47

## DEC23

**Which populations are defensible?**

QC or identity · Settled by an agent · 2026-12-21 · Affects species

Ånnsjön; Lilla Stensjön; Lilla Bävervattnet; Loch Dughaill benthic; Loch Dughaill pelagic; Canadian Arctic North; Canadian Arctic South; Swedish breeding programme; Sigerfjord farm stock; Icy Waters Tree River strain (the strain cross unassigned)

**Rationale**  
Isolated lakes and sympatric morphs differ strongly; Canadian sites follow P3's North and South genetic groups and our kinship and PCA agree; farmed stocks are closed lines

**Evidence**  
populations.tsv; P1; P3:Methodology; P5; pca/pca.tsv  
Policy 42

## DEC8

**Where were the Swedish lake fish born?**

Other · Settled by an agent · 2026-12-21 · Affects PRJEB62707

wild (paper) for all 22

**Rationale**  
P1 samples three natural landlocked lake populations; no stocking of charr described (the 1979 introduction in Lilla Bävervattnet was brown trout)

**Evidence**  
P1:Material and methods; P1:ESM bam stats; R:name  
Policy 19, 6

## DEC9

**Where were the Canadian fish born?**

Other · Settled by an agent · 2026-12-21 · Affects PRJNA1031558

wild (paper) for all 58

**Rationale**  
P2 collected adipose fins from anadromous fish at river mouths; P3 calls them fish harvested at the mouth of rivers; no hatchery fish described

**Evidence**  
P2:Material and Methods; P3:Methodology; R:geo loc name  
Policy 19, 6

## DEC10

**Where were the Loch Dughaill fish born?**

Other · Settled by an agent · 2026-12-21 · Affects PRJNA808978

wild (record) for all 11

**Rationale**  
Records give a natural loch and field ecotype (benthic or pelagic) for adult fish, the BioProject studies natural divergences, and no source mentions rearing or stocking; the same laboratory gill-nets these morphs in this loch (P11, context only). No competing origin can be named for these fish. Independent reviewer agreed (calls.md)

**Evidence**  
R:description; R:ecotype; BP(PRJNA808978); P11:Arctic charr sampling; D5  
Policy 19, 6

## DEC12

**Where were the Icy Waters fish born, and is a cross flag needed?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN10792173; SAMN10792174; SAMN10792177

bred line (record) for all 3; SAMN10792177 gets flag: cross between Tree River and Nauyuk Lake aquaculture strains

**Rationale**  
Commercial aquaculture strains by provider and breeding history; SAMN10792177 descends from deliberate crosses of two strains (SPEC 6.1.2 rule 1); the Tree River x Tree River fish are ordinary strain production

**Evidence**  
R:biomaterial provider; R:breeding_history; BP(PRJNA516628); P9:Materials and methods; P8:Materials and methods  
Policy 19, 20

## DEC14

**What is each Swedish lake fish's provenance?**

Other · Settled by an agent · 2026-12-21 · Affects PRJEB62707

Lake from the P1 ESM row matched by sample name; coordinates from the record (one point per lake); basis paper

**Rationale**  
Every sheet name appears in the ESM with its lake and year and sheet volumes match; record points are lake-level and consistent with the reserve named; the record's per-fish Natura 2000 numbers are a fill error and are not used

**Evidence**  
P1:ESM bam stats; P1:Material and methods; R:geographic location (latitude); R:description  
Policy 9

## DEC15

**What is each Canadian fish's provenance?**

Other · Settled by an agent · 2026-12-21 · Affects PRJNA1031558

Site name and site point from P2 Table S1 by the record's site code (TJL point shared by IPI and SPI); basis paper. COP record year 2009 vs Table S1 2019 noted, place unaffected

**Rationale**  
Record site codes match Table S1 codes; points are river-mouth study sites consistent with names and regions

**Evidence**  
P2:Table S1; P2:Material and Methods; R:geo loc name; R:collection date  
Policy 9

## DEC16

**What is the Loch Dughaill fish's provenance?**

Other · Settled by an agent · 2026-12-21 · Affects PRJNA808978

United Kingdom: Scotland, Loch Dughaill; basis record; no coordinates

**Rationale**  
Loch named in the record; country from P11 (Ewe catchment, Scotland); no point available and the loch is not geocoded

**Evidence**  
R:description; P11:Fig 3 legend  
Policy 9

## DEC20

**Are SAMN47767038's genotypes usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN47767038

Fail by judgement: excess heterozygosity with widespread allele-balance distortion

**Rationale**  
Twice the peer heterozygote rate on all 40 chromosomes, filtered F 0.03 against 0.57, a third of heterozygotes below 20% ALT, 504 site-private heterozygotes peaking at 0.1-0.2 read fraction, displaced kinship row; admixture, stray, triploidy and regional causes checked and contradicted; consistent with a minor second genome; independent reviewer agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; kinship/qc_comparisons.tsv; investigations/private_hets.py; calls.md DNA quality  
Policy 23, 47, 50

## DEC24

**How are record metadata conflicts in PRJNA1031558 handled?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN47767294; SAMN47767296; SAMN47767299; SAMN47767725

Kept as recorded and flagged: four records titled depth = 2X hold 9-12x of sequence; COP records give 2009 where P2 Table S1 gives 2019

**Rationale**  
Neither changes type, provenance or QC

**Evidence**  
R:title; R:collection date; P2:Table S1  
Policy 9

## DEC1

**Which paper generated the PRJEB62707 runs on the sheet?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJEB62707

P1 (Saha et al. 2024, Conservation Genetics); link data_availability

**Rationale**  
The data availability statement names PRJEB62707; P1 sequenced 10 fish per lake and decade, and the ESM lists every sheet sample by name with matching volumes

**Evidence**  
P1:Data availability; P1:Material and methods; P1:ESM bam stats; D1  
Policy 2, 9

## DEC2

**Which paper generated the PRJNA1031558 runs on the sheet?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA1031558

P2 (Dallaire et al. 2025, Molecular Ecology); link data_availability. P4 (2023) deposited an earlier batch of this project and P3 reanalyses P2

**Rationale**  
P2 data statement names the project; the sheet runs were first released in April 2025 and come from P2 medium-coverage populations; P4 runs were released in October 2023

**Evidence**  
P2:Data Availability Statement; P2:Material and Methods; P2:Supinfo Figure S1; P4:Data Availability; P3:Methodology; D2  
Policy 2

## DEC3

**Which paper generated the PRJNA516628 runs on the sheet?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA516628

P8 (Christensen et al. 2018, PLoS ONE, retracted for its genome specimen); link sample_match

**Rationale**  
No data statement names the project; P8 describes resequencing exactly eight Icy Waters Tree River, hybrid and cross fish, one HiSeq 2500 lane each, by the cross notations the records carry; P9 cites P8 for the same eight fish

**Evidence**  
P8:Materials and methods; P9:Materials and methods; P10; D3; BP(PRJNA516628); R:breeding_history  
Policy 2, 12

## DEC4

**Which paper generated the PRJNA803600 runs on the sheet?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA803600

P6 (Pappas et al. 2025, Heredity); link data_availability

**Rationale**  
Data statement names the project; P6 made 48 EM-seq libraries from breeding-programme milt

**Evidence**  
P6:Data availability; P6:Materials and methods; P6:Table S1; D4; D8  
Policy 2

## DEC5

**Which paper generated the PRJNA808978 runs on the sheet?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA808978

none found; link none

**Rationale**  
Accession, study, run and BioSample searches and Glasgow topic searches found no paper using these WGS runs (first released 2025-12-31); the lab's Scottish charr papers read (P11, P12, P13 abstract) use ddRAD or SNP panels

**Evidence**  
D5; BP(PRJNA808978); P11; P12; P13  
Policy 2

## DEC6

**Which paper generated the PRJNA860083 runs on the sheet?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA860083

P5 (Pappas et al. 2023, Evolutionary Applications); link data_availability

**Rationale**  
Data statement names the project; P5 sequenced 24 Swedish and 24 Norwegian broodfish; its Table S3 lists the same fish IDs

**Evidence**  
P5:Data Availability Statement; P5:Materials and methods; P5:Table S3; D6  
Policy 2

## DEC7

**Which paper generated the PRJNA946925 runs on the sheet?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA946925

P7 (Kurta et al. 2023, BMC Genomics); link data_availability

**Rationale**  
Data statement names the project; P7 sequenced 16 breeding-programme males

**Evidence**  
P7:Data Availability; P7:Materials and methods; D7  
Policy 2
