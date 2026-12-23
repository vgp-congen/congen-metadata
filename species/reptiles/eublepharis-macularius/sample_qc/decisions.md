# *Eublepharis macularius* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

**13 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC4](#dec4) | Data type | Which sheet samples combine DNA of several animals in one genotype sample? | settled |
| [DEC5](#dec5) | Data type | The PRJNA1225496 description lists "two parents" per cross; are the parental female libraries pools? | settled |
| [DEC6](#dec6) | Data type | What data type are the PRJNA730084 runs named RADseq and Skin_transcriptome? | settled |
| [DEC2](#dec2) | Sample type | What is the origin type of the colour-morph study animals? | settled |
| [DEC3](#dec3) | Sample type | Is TG1477, captive-born from 30+ generations of inbreeding, a bred line or a captive lab strain? | settled |
| [DEC7](#dec7) | QC or identity | Two libraries documented as single homozygous offspring carry genotypes of several animals: what is their DNA quality outcome? | settled |
| [DEC8](#dec8) | Relatedness | Which sequences form the primary kinship panel? | settled |
| [DEC9](#dec9) | Relatedness | How are relationships read in this cohort? | settled |
| [DEC10](#dec10) | Relatedness | How are the documented fathers related to the single-offspring libraries of their families? | settled |
| [DEC12](#dec12) | Relatedness | Which samples form the default cohort, pruned for close relatives? | settled |
| [DEC13](#dec13) | Other | Can biological populations be assigned? | settled |
| [DEC1](#dec1) | Metadata | Which paper generated the sheet runs of each BioProject? | settled |
| [DEC11](#dec11) | Metadata | Do any record places give biological provenance? | settled |

## DEC4

**Which sheet samples combine DNA of several animals in one genotype sample?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN19217405; SAMN19217406; SAMN19217407; SAMN19217408; SAMN19217409; SAMN19217410; SAMN35723122; SAMN35723123; SAMN35723124; SAMN46889286; SAMN46889287; SAMN46889288; SAMN46889290; SAMN46889292; SAMN46889293; SAMN46889294; SAMN46889296; SAMN46889297

pool_seq yes for 18 samples: the three Lemon Frost WGS pools (25-71 animals), the RAD-seq of 188 animals and two multi-animal RNA-seq runs (PRJNA730084), the Mack Snow female pool (2) and two offspring pools (12, 14) (PRJNA983248), and in PRJNA1225496 the six offspring pools (10-20) and three parental female pools (3-4, [DEC5](#dec5)). They fail QC and are excluded from kinship

**Rationale**  
paper descriptions and library tables give the number of animals per library; record breed, title and sex fields agree

**Evidence**  
P2:Results; P3:Methods, SI Table S1; P4:Supplementary Table 1; biosamples.tsv  
Policy 31, 24

## DEC5

**The PRJNA1225496 description lists "two parents" per cross; are the parental female libraries pools?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN46889286; SAMN46889290; SAMN46889294

pooled: P4 Supplementary Table 1 gives Heterozygous females (4), Homozygous females (3) and Homozygous females (4) for these libraries, and its read counts equal the SRA runs; the genotypes agree (heterozygosity and allele balance as in pools)

**Rationale**  
the library table is specific to each library and matches the runs; the BioProject summary is general

**Evidence**  
P4:Supplementary Table 1; [BP(PRJNA1225496)]; investigations/allele_balance_all_samples.py  
Policy 31, 9

## DEC6

**What data type are the PRJNA730084 runs named RADseq and Skin_transcriptome?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN19217408; SAMN19217409; SAMN19217410

SAMN19217408 non-WGS: RAD/GBS; SAMN19217409 and SAMN19217410 non-WGS: RNA-seq. SRA strategy WGS is wrong for all three

**Rationale**  
P2 methods (Adapterama III RAD libraries; KAPA mRNA libraries), library names and ENA experiment titles

**Evidence**  
P2:Methods; D2; runs.tsv  
Policy 4, 24

## DEC2

**What is the origin type of the colour-morph study animals?**

Sample type · Settled by an agent · 2026-12-22 · Affects PRJNA730084; PRJNA983248; PRJNA1225496

bred line for all 25 samples: pet-trade colour-morph animals from a commercial breeder or university breeding facilities, and the lab-bred offspring of their crosses (offspring flagged as deliberate crosses); none is wild-born

**Rationale**  
P2 commercial breeder and colony; P3 and P4 animals housed and bred at the LANE facility, named pet-trade morphs; no source suggests wild capture; "wild-type" in these papers is a colour phenotype

**Evidence**  
P2; P3; P4; samples.tsv type_evidence  
Policy 19, 20, 54

## DEC3

**Is TG1477, captive-born from 30+ generations of inbreeding, a bred line or a captive lab strain?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMN05601430

bred line (possible), basis judgement: P1 cites a herpetoculture book for the strain history, placing it in the pet-trade stock; a laboratory inbred strain (captive, lab stock) remains plausible. Not wild under either reading. The independent reviewer preferred captive (lab stock); see calls.md

**Rationale**  
captive-born; strain history cited to a herpetoculture source; where the inbreeding took place is not stated

**Evidence**  
P1; [R:isolate]; calls.md "Sample type"  
Policy 19, 54

## DEC7

**Two libraries documented as single homozygous offspring carry genotypes of several animals: what is their DNA quality outcome?**

QC or identity · Settled by an agent · 2026-12-22 · Affects SAMN46889289; SAMN46889298

fail by judgement, qc_problems "mixed DNA: pool-like allele balance and heterozygosity on all chromosomes"; pool_seq stays no because every source documents one animal and genetics alone cannot establish pooling. Cause unknown

**Rationale**  
heterozygote allele balance, heterozygosity, other-allele reads at homozygotes and KING all match the documented pools on all 19 chromosomes; each library is heterozygous at 94-99% of the documented father's heterozygous sites, which one offspring cannot be; protocol and depth as for ordinary single males

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; kinship/pairs_stats.tsv; investigations/allele_balance_all_samples.py; P4:Supplementary Table 1; calls.md "DNA quality"  
Policy 23, 31, 37, 50

## DEC8

**Which sequences form the primary kinship panel?**

Relatedness · Settled by an agent · 2026-12-22 · Affects species

autosomal panel of chromosomes 1-19 (CM053277.1-CM053295.1); no sex-linked or organellar sequences; 56 unplaced scaffolds left to the whole panel

**Rationale**  
temperature-dependent sex determination and no sex chromosomes reported; no sequence labelled sex-linked or mitochondrial in the assembly; cannot be checked against sexes in this cohort (no single females)

**Evidence**  
P6; P3; D6; kinship/panel.json  
Policy 25, 44

## DEC9

**How are relationships read in this cohort?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN05601430; SAMN19217404; SAMN35723121; SAMN46889285; SAMN46889289; SAMN46889291; SAMN46889295; SAMN46889298

eight singly sequenced WGS samples; the six adults are mutually unrelated (filtered KING -0.11 to 0.00, IBS0 0.048 to 0.070, hetconc 0.34 to 0.38); TG1477 and the Tremper father are the closest adult pair and are recorded as more distant relatives (low confidence); the two mixed-DNA libraries shift every comparison they enter and cannot be read; no row shift among the six adults; no first-degree pair, duplicate or genome sample among usable animals

**Rationale**  
primary filtered KING and IBS0 with hetconc and opposite counts, checked against dp6 and dp10 settings and PLINK; filtered_hom_alt_rate 0.15-0.16 in all adults rules out the reference individual

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; calls.md "Kinship"  
Policy 25, 34, 41

## DEC10

**How are the documented fathers related to the single-offspring libraries of their families?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN46889285; SAMN46889289; SAMN46889295; SAMN46889298

uncertain, leaning first-degree (cohort_effect separate, outcome not needed): near-zero opposite homozygotes fit descent from the father, but the offspring libraries are mixed DNA ([DEC7](#dec7)) so no single relationship can be read

**Rationale**  
0-2 opposite homozygotes in 67,000-72,000 joint sites; P4 lists both in the same family without stating the offspring's parents

**Evidence**  
kinship/pairs_stats.tsv; P4:Supplementary Table 1  
Policy 25, 41

## DEC12

**Which samples form the default cohort, pruned for close relatives?**

Relatedness · Settled by an agent · 2026-12-22 · Affects species

none: no sheet sample is wild or possibly wild (all are bred line or bred line (possible)), so the default cohort is empty although six bred-line adults pass QC

**Rationale**  
sample types ([DEC2](#dec2), [DEC3](#dec3)); the cohort starts from passing wild animals

**Evidence**  
[DEC2](#dec2); [DEC3](#dec3); unrelated.tsv  
Policy 14, 41, 19

## DEC13

**Can biological populations be assigned?**

Other · Settled by an agent · 2026-12-22 · Affects species

no populations assigned: all animals are captive-bred pet-trade colour-morph lines of unknown wild origin, and the six usable adults come from four separate breeders or facilities

**Rationale**  
no wild origin or population-level sampling; geography and breeders alone cannot define populations

**Evidence**  
[DEC2](#dec2); [DEC11](#dec11)  
Policy 42

## DEC1

**Which paper generated the sheet runs of each BioProject?**

Metadata · Settled by an agent · 2026-12-22 · Affects PRJNA339626; PRJNA730084; PRJNA983248; PRJNA1225496

PRJNA339626 = P1 (Xiong et al. 2016); PRJNA730084 = P2 (Guo et al. 2021); PRJNA983248 = P3 (Ullate-Agote &amp; Tzika 2024); PRJNA1225496 = P4 (Beaudier et al. 2026); all by data availability statements

**Rationale**  
each paper names its BioProject in its data statement and describes generating these libraries; library read counts match runs for P3 and P4

**Evidence**  
P1; P2; P3; P4; P7; bioprojects.tsv  
Policy 2

## DEC11

**Do any record places give biological provenance?**

Metadata · Settled by an agent · 2026-12-22 · Affects species

no: Switzerland: Geneva in PRJNA1225496 records is the LANE holding facility; Pakistan for TG1477 covers only part of a strain founded from Indian and Pakistani animals; other records give no place. All samples have empty provenance with location_notes

**Rationale**  
facility and mixed founder origins give no single wild origin

**Evidence**  
P1; P3; P4; biosamples.tsv  
Policy 9
