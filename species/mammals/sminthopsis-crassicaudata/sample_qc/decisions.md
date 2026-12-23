# *Sminthopsis crassicaudata* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

**13 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC2](#dec2) | Data type | What data type are the 12 PRJEB102787 libraries? | settled |
| [DEC3](#dec3) | Data type | Are the eight embryo samples pools of distinct individuals? | settled |
| [DEC4](#dec4) | Data type | Were the sperm replicates pooled across males? | settled |
| [DEC5](#dec5) | Sample type | What sample type are the Macquarie colony embryos, adults and sperm donors? | settled |
| [DEC6](#dec6) | Sample type | What sample type is Scras1? | settled |
| [DEC1](#dec1) | QC or identity | Which sequences form the primary kinship and DNA-quality panel? | settled |
| [DEC8](#dec8) | QC or identity | Is the DNA quality of SAMN26430055 adequate for ordinary use? | settled |
| [DEC9](#dec9) | QC or identity | How should kinship be calibrated for this species? | settled |
| [DEC7](#dec7) | Other | Is SAMN26430055 the animal the mapped assembly was built from (genome sample)? | settled |
| [DEC10](#dec10) | Relatedness | Which samples form the default cohort pruned for close relatives? | settled |
| [DEC13](#dec13) | Other | Do any samples have a biological provenance? | settled |
| [DEC11](#dec11) | Metadata | Which paper generated the PRJEB102787 runs? | settled |
| [DEC12](#dec12) | Metadata | Which paper generated the PRJNA812859 run? | settled |

## DEC2

**What data type are the 12 PRJEB102787 libraries?**

Data type · Settled by an agent · 2026-12-22 · Affects PRJEB102787

non-WGS: methylation for all 12 (NEBNext Enzymatic Methyl-seq libraries); excluded from the kinship cohort and failed

**Rationale**  
The paper's methods and the ENA construction protocol describe EM-seq with APOBEC deamination of unmodified cytosine; library names say Enzymatic methyl-seq; every sample matches a paper row by read pairs

**Evidence**  
P1 (Methods, EM-seq library preparation; Supplementary Data 2); D1; independent review in calls.md  
Policy 4, 24, 26

## DEC3

**Are the eight embryo samples pools of distinct individuals?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMEA120519483-SAMEA120519490

pool_seq = yes: each is pooled embryos of one stage (E9, E10, E12, E13; two replicates each)

**Rationale**  
The paper states the embryonic EM-seq data came from pooled embryos of undetermined sex, and each record is titled pooled embryos; the number of embryos per pool is not stated

**Evidence**  
P1 (Results, Paternal X chromosome; Reporting Summary); D2; records  
Policy 31

## DEC4

**Were the sperm replicates pooled across males?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMEA120519491; SAMEA120519492

pool_seq = no with uncertainty: no source says how many males contributed; the samples fail as non-WGS regardless

**Rationale**  
No pooling statement for sperm in the paper, SDRF or records; SPEC 6.2 uses no when pooling stays uncertain

**Evidence**  
P1 (Methods, Collection); D2; records  
Policy 31

## DEC5

**What sample type are the Macquarie colony embryos, adults and sperm donors?**

Sample type · Settled by an agent · 2026-12-22 · Affects PRJEB102787

captive (research colony) for all 12: embryos from timed matings in the colony; adults from a long-term inbred breeding colony with no report of wild intake

**Rationale**  
Paper and records: tissues from a long-term breeding colony at Macquarie University, described as inbred; wild-type means unmodified genotype

**Evidence**  
P1 (Methods, Collection; Results, Paternal X chromosome; Reporting Summary); records; independent review in calls.md  
Policy 19, 49

## DEC6

**What sample type is Scras1?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMN26430055

captive (research colony)

**Rationale**  
Record isolate, ecotype and cultivar say research colony; the University of Melbourne keeps an established breeding colony; no source reports wild intake

**Evidence**  
records; P4 (Methods, Collection of pouch young); P2; independent review in calls.md  
Policy 19, 49

## DEC1

**Which sequences form the primary kinship and DNA-quality panel?**

QC or identity · Settled by an agent · 2026-12-22 · Affects SAMN26430055

Autosomal panel of chromosomes 1-6 (CM109181.1-CM109186.1); X (CM109187.1) analysed separately as sex-linked; no organellar or unplaced sequences in the mapped assembly

**Rationale**  
The mapped assembly holds chromosomes 1-6 and X only; the species is XY with six autosomes; the female reference has no Y target

**Evidence**  
D5; P1; kinship/panel.json; kinship/filters.md  
Policy 25

## DEC8

**Is the DNA quality of SAMN26430055 adequate for ordinary use?**

QC or identity · Settled by an agent · 2026-12-22 · Affects SAMN26430055

Pass with a DNA quality note: pipeline F 0.946 reflects a joint call set dominated by EM-seq libraries; the sample's own allele balance and homozygote calls look ordinary

**Rationale**  
No peers in the kinship cohort; within-sample diagnostics ordinary (ab_mid 0.889, tails 1%, hom_mixed 0.00002, het Ti/Tv 2.86); depth 49.5x, F_MISS 0.007, mapping 98.7%

**Evidence**  
kinship/samples_stats.tsv; kinship/excluded.tsv; qc_report.tsv; calls.md DNA quality  
Policy 23, 39

## DEC9

**How should kinship be calibrated for this species?**

QC or identity · Settled by an agent · 2026-12-22 · Affects SAMN26430055

No relationships can be assessed: the diagnostic cohort holds one individual (SAMN26430055); all 12 EM-seq samples are excluded as non-WGS (8 also pools); SAMN26430055 gets flag: insufficient kinship information

**Rationale**  
Zero scorable partners; no pair statistics exist (kinship.html)

**Evidence**  
kinship/kinship.html; kinship/excluded.tsv; kinship/samples_stats.tsv  
Policy 25, 34

## DEC7

**Is SAMN26430055 the animal the mapped assembly was built from (genome sample)?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN26430055

No genome sample note: nothing links it to reference BioSample SAMN47327922 (isolate SCR6), and its genotypes contradict identity; REV1's reference-individual reason is not counted and not adopted

**Rationale**  
Records share only the Melbourne colony; 595 filtered hom-ALT calls against 1,628 hets (ratio 0.365) across all chromosomes, versus 0.000-0.010 for genome animals in 18 other species

**Evidence**  
D4; D5; kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; reviews.json; calls.md Identity  
Policy 38, 32

## DEC10

**Which samples form the default cohort pruned for close relatives?**

Relatedness · Settled by an agent · 2026-12-22 · Affects species

None: no wild or possibly wild sample exists; 12 fail as non-WGS and the one passing WGS sample is captive

**Rationale**  
All 13 animals come from two research colonies

**Evidence**  
samples.tsv; unrelated.tsv; calls.md  
Policy 14, 41

## DEC13

**Do any samples have a biological provenance?**

Other · Settled by an agent · 2026-12-22 · Affects species

None: both groups are colony animals and only the holding facilities are known; SAMN26430055's record coordinates mark the Melbourne colony and are not used

**Rationale**  
A facility gives no provenance; no source documents the colonies' wild founders

**Evidence**  
P1; P4; records  
Policy 9

## DEC11

**Which paper generated the PRJEB102787 runs?**

Metadata · Settled by an agent · 2026-12-22 · Affects PRJEB102787

P1 (Angeloni et al. 2026), link data_availability via ArrayExpress E-MTAB-16076 = ENA ERP184181

**Rationale**  
Data statement names E-MTAB-16076; BioStudies links ERP184181, the secondary study of PRJEB102787; per-sample read pairs match

**Evidence**  
P1; D1; D2  
Policy 2

## DEC12

**Which paper generated the PRJNA812859 run?**

Metadata · Settled by an agent · 2026-12-22 · Affects PRJNA812859

P2 (Feigin, Frankenberg &amp; Pask 2022), link data_availability

**Rationale**  
Data statement names PRJNA812859; the authors collected and sequenced the dunnart samples; P3 is reuse

**Evidence**  
P2; P3; D3; D4  
Policy 2
