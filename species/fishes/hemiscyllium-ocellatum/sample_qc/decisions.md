# *Hemiscyllium ocellatum* · Review decisions

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

**10 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC9](#dec9) | Data type | Which paper generated the genome individual's 10X runs in PRJNA1008657? | settled |
| [DEC7](#dec7) | Sample type | Are the two wild-caught adults the parents of the genome individual sHemOce1 (SAMN22550098)? | settled |
| [DEC1](#dec1) | Other | How do relationships in this cohort calibrate on the primary panel, and which can be resolved? | settled |
| [DEC2](#dec2) | Other | Where were the two adult blood donors (sHemOce2, sHemOce3) born? | settled |
| [DEC3](#dec3) | Other | Where were the nine sequenced offspring and the genome individual sHemOce1 born? | settled |
| [DEC4](#dec4) | Other | Are the sheet libraries of the offspring and of the genome individual whole-genome linked reads? | settled |
| [DEC5](#dec5) | Other | Are the genotypes of the ten linked-read samples usable for ordinary population genomics? | settled |
| [DEC6](#dec6) | Relatedness | How are the 66 pairs of this family related, and what is the cohort effect? | settled |
| [DEC8](#dec8) | Other | What biological provenance can be given? | settled |
| [DEC10](#dec10) | Other | Can biological populations be assigned? | settled |

## DEC9

**Which paper generated the genome individual's 10X runs in PRJNA1008657?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN22550098

P1, by sample match

**Rationale**  
P1 describes generating the trio genome and its 10x library for the F1 male whose BioSample built GCA_020745735.1; the data statement names GenomeArk, not this BioProject

**Evidence**  
P1 Results and Methods; P1 Data availability; reference_biosample.tsv; D2; D4  
Policy 2

## DEC7

**Are the two wild-caught adults the parents of the genome individual sHemOce1 (SAMN22550098)?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMN36403480; SAMN36403481

Yes: genome sample (trio parent) for both, so neither enters the default cohort

**Rationale**  
P1 built the trio assembly GCA_020745735.1 from the isolated pair and one of their progeny; SAMN22550098 is its BioSample; genetics show parent-offspring with both and the father carries the reference haplotype (almost no homozygous ALT calls)

**Evidence**  
P1 Results (High-quality assembly); reference_biosample.tsv; kinship/samples_stats.tsv filtered_hom_alt_rate; pairs.tsv  
Policy 38

## DEC1

**How do relationships in this cohort calibrate on the primary panel, and which can be resolved?**

Other · Settled by an agent · 2026-12-22 · Affects species

One documented family: parent-offspring pairs show filtered KING 0.2159-0.2553 with IBS0 0.0004-0.0039; full siblings KING 0.1500-0.2712 with IBS0 0.0083-0.0207; the two parents are unrelated once the family-driven heterozygote-fraction site filter is set aside. All documented first-degree links are resolved; no whole-row shifts beyond depth effects in the three shallowest offspring.

**Rationale**  
Every pair matches its documented pedigree role; parent-offspring and full siblings separate on IBS0; depth explains the low end of sibling KING

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/known_pairs.tsv; P1 Supplementary Table 2; calls.md Kinship calibration  
Policy 25, 34, 41

## DEC2

**Where were the two adult blood donors (sHemOce2, sHemOce3) born?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN36403480; SAMN36403481

wild (paper): wild-caught mature adults bought from Cairns Marine, later held at Monash University

**Rationale**  
P1 Methods, Reporting Summary and Peer Review File all state the parents were wild-caught as adults; no competing account

**Evidence**  
P1 Methods (Epaulette shark breeding and sampling); P1 Reporting Summary; P1 Peer Review File; P1 Supplementary Table 2  
Policy 19

## DEC3

**Where were the nine sequenced offspring and the genome individual sHemOce1 born?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN22550098; SAMN35791144-SAMN35791152

captive (paper for the nine, record for SAMN22550098), with notes research colony, parents wild-caught and flag: deliberate cross

**Rationale**  
Eggs laid in captivity by an isolated wild-caught pair and reared at Monash University; SPEC 6.1.2 rule 1 (deliberate cross of wild-caught parents)

**Evidence**  
P1 Results and Methods; P1 Reporting Summary; P1 Supplementary Table 2; SAMN22550098 BioSample description and birth location  
Policy 19

## DEC4

**Are the sheet libraries of the offspring and of the genome individual whole-genome linked reads?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN22550098; SAMN35791144-SAMN35791152

WGS: 10x for all ten (note 10x); the two parents are ordinary WGS (PCR-free)

**Rationale**  
P1 Methods name 10x Chromium Genome v2 linked-read libraries for the offspring and for the reference individual; sHemOce1 runs are 10X libraries by name and ENA title; offspring runs carry no run-level protocol but the paper describes one preparation for all offspring

**Evidence**  
P1 Methods (10x genomic linked read sequencing; 10× Genomics linked-reads; Parental Illumina short-read sequencing); P1 Peer Review File; D1; D2; qc_report.tsv percent_properly_paired  
Policy 11, 54

## DEC5

**Are the genotypes of the ten linked-read samples usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN22550098; SAMN35791144-SAMN35791152

Pass with a DNA quality note for each: excess private low-allele-fraction heterozygotes absent from both parents (0.4-2.3% of genotypes at well-called sites); not a concern or failure

**Rationale**  
Mendelian check shows true pedigree genotypes behave normally; false heterozygotes are scattered, transversion-rich, low allele fraction and mostly at poorly called sites; deep linked-read samples match the PCR-free parents; consistent with linked-read library and depth, not damage or mixture

**Evidence**  
investigations/mendelian_check.py; kinship/samples_stats.tsv; kinship/substitutions.tsv; calls.md DNA quality; independent review recorded in calls.md  
Policy 23, 47, 50

## DEC6

**How are the 66 pairs of this family related, and what is the cohort effect?**

Relatedness · Settled by an agent · 2026-12-22 · Affects species

The 65 documented pairs (18 parent-offspring with the nine offspring, 2 with the genome individual, 45 full-sibling pairs) are close relatives (separate); the two parents are unrelated or distant (none); no duplicates

**Rationale**  
Documented pedigree in P1 agrees with every pair on the primary panel ([DEC1](#dec1))

**Evidence**  
P1 Supplementary Table 2; P1 Results; kinship/pairs_stats.tsv; pairs.tsv  
Policy 13, 25, 41

## DEC8

**What biological provenance can be given?**

Other · Settled by an agent · 2026-12-22 · Affects species

Australia: Queensland for all twelve (paper): the parents' wild collection area around Cairns, shared by both parents and hence by their captive-born offspring; no coordinates; record coordinates and the genome individual's place are the Monash University breeding facility

**Rationale**  
P1 gives the supplier's collection area (a region around Cairns), not a capture site; facility points are not provenance

**Evidence**  
P1 Methods (Epaulette shark breeding and sampling); P1 Reporting Summary; BioSample lat_lon, geo loc name, birth location  
Policy 9

## DEC10

**Can biological populations be assigned?**

Other · Settled by an agent · 2026-12-22 · Affects species

No population assigned: the cohort is two wild-caught founders and their offspring; one family gives no basis for population structure, and the supplier's collection area is a place, not a population

**Rationale**  
Geography alone is insufficient (SPEC 11.2); a single pedigree cannot show population structure

**Evidence**  
P1 Methods; calls.md Populations  
Policy 42
