# *Mastacembelus armatus* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

**14 current decisions** · 1 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC15](#dec15) | Sample type | Are the PRJNA902934 fish (isolate "zengcheng", age one year) wild-caught or from a cultured stock? | open |
| [DEC3](#dec3) | Data type | What is the origin of the PRJNA608290 fish (20 resequenced adults and the Hi-C individual)? | settled |
| [DEC7](#dec7) | Data type | Is ERR2204259 whole-genome linked-read (10x) data? | settled |
| [DEC6](#dec6) | QC or identity | Is fMasArm1 another species, genetically divergent, or within the cohort's range? | settled |
| [DEC14](#dec14) | QC or identity | Now that ZCF7 and ZCF6 pass QC (DEC13), how should their pair be recorded? | settled |
| [DEC1](#dec1) | Relatedness | How should kinship be calibrated in this cohort, and which relationships can be resolved? | settled |
| [DEC2](#dec2) | Relatedness | Which sequences are sex-linked in GCA_900324485.3? | settled |
| [DEC5](#dec5) | Other | What is the origin and provenance of the reference individual fMasArm1? | settled |
| [DEC8](#dec8) | Other | What kind of data is SRR11741519? | settled |
| [DEC9](#dec9) | Relatedness | Are the five top Fujian pairs (X8-X9, X3-C3, X7-X10, C2-C4, X1-C7) first-degree relatives? | settled |
| [DEC12](#dec12) | Other | P1 Table S8 lists X9 (SRR11741516) as female; the BioSample says male. Which is right? | settled |
| [DEC13](#dec13) | Other | Now that the former reviewer criterion no longer applies (POLICY 56), are the genotypes of ZCF7 (SAMN31779409) and ZCF6 (SAMN31779410) usable for ordinary population genomics? | settled |
| [DEC10](#dec10) | Metadata | Which paper generated the PRJNA902934 runs? | settled |
| [DEC11](#dec11) | Metadata | Which paper generated the PRJEB19273 run of fMasArm1? | settled |

## DEC15

**Are the PRJNA902934 fish (isolate "zengcheng", age one year) wild-caught or from a cultured stock?**

Sample type · Open by an agent · 2026-12-23 · Affects SAMN31779408-SAMN31779413

interim: unknown. Neither origin is better supported: the exact age, the group's aquaculture work and its use of farm-company fish point to cultured stock; the source paper's validation in Pearl River populations, the group's use of wild Tanjiang River fish and the four fish other than ZCF7 and ZCF6 being unrelated and more diverse than the Fujian group point the other way. ZCF7 and ZCF6 share ancestry absent from the other four, so the six need not share one source. The Methods of P2 (not obtained) should settle it. Restated from [DEC4](#dec4) after the POLICY 56 reassessment: wild would now make all six candidates (ZCF5, ZCF7, ZCF6, ZCM7, ZCM12, ZCM15), the ZCF7-ZCF6 pair being recorded without exclusion ([DEC13](#dec13), [DEC14](#dec14))

**Rationale**  
source paper not obtained; evidence balanced. Independent reviewer (Fable) preferred bred line (possible) with low confidence and called unknown defensible (2026-12-21). Only the consequence changed: ZCF7 and ZCF6 now pass QC

**Evidence**  
P2 abstract; BioSample isolate, age, dev_stage; P5, P7, P8 Methods; kinship/pairs_stats.tsv; calls.md (Sample type, Zengcheng group; ZCF7 and ZCF6: POLICY 56 reassessment)  
Policy 19, 49, 54, 56

<details>
<summary>Earlier decisions · DEC4</summary>

**DEC4** · 2026-12-21 · agent  
interim: unknown. Neither origin is better supported: the exact age, the group's aquaculture work and its use of farm-company fish point to cultured stock; the source paper's validation in Pearl River populations, the group's use of wild Tanjiang River fish and the four passing fish being unrelated and more diverse than the Fujian group point the other way. The Methods of P2 (not obtained) should settle it; wild would make ZCF5, ZCM7, ZCM12 and ZCM15 candidates

</details>

## DEC3

**What is the origin of the PRJNA608290 fish (20 resequenced adults and the Hi-C individual)?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN14857986-SAMN14858006

bred line (possible)

**Rationale**  
P1 gives no source; the aquaculture-breeding institute, its breeding strains and 4 years of artificial breeding favour farm stock; wild-caught fish held at the institute remain plausible; five full-sib-like pairs and a half-sib web among 20 adults fit a hatchery cohort but cannot set the type. Independent reviewer (Fable) reached the same call

**Evidence**  
P1 (Introduction, Methods, Discussion, affiliations); P4 abstract; P5 Introduction; kinship/pairs_stats.tsv; calls.md (Sample type, Fujian group)  
Policy 7, 19, 49

## DEC7

**Is ERR2204259 whole-genome linked-read (10x) data?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMEA104026378

WGS: 10x; the 10x reviewer exceptions apply, so the two reviewer missingness calls are not counted and the sample passes the fixed criteria

**Rationale**  
ENA protocol "Chromium genome" for this run; P3 Supplementary Table 9 lists Chromium linked reads (147.88x) for fMasArm1. Independent reviewer (Fable) agreed

**Evidence**  
D1; P3 Supplementary Table 9; reviews.json  
Policy 11, 32

## DEC6

**Is fMasArm1 another species, genetically divergent, or within the cohort's range?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMEA104026378

flag: genetically divergent (another species or a highly structured population); not other species

**Rationale**  
about 64% of QC SNPs are polymorphic only because of this sample and every Chinese fish carries the other allele; P3 reports its mitogenome highly divergent from NC_023977.1; no independent identification of another species exists (POLICY 27). Independent reviewer (Fable) agreed

**Evidence**  
kinship/samples_stats.tsv; reference-private-site sensitivity run; P3 Supplementary Table 18; calls.md (Reference lineage)  
Policy 27, 48

## DEC14

**Now that ZCF7 and ZCF6 pass QC (DEC13), how should their pair be recorded?**

QC or identity · Settled by an agent · 2026-12-23 · Affects SAMN31779409; SAMN31779410

uncertain, low confidence, cohort_effect record (leans weaker than first degree). Filtered KING 0.0807 (dp6 0.1190, dp10 0.0577, transversions 0.0916) is below the Fujian first-degree tier (0.198-0.243) and in its weaker-tie range; 26 opposite homozygotes over 7,281 joint sites is about half the rate between unrelated Zengcheng peers, not near zero. The two share ancestry absent from every other fish here, so shared stock and a second- or third-degree tie cannot be separated. No effect on the default cohort while [DEC4](#dec4) is open; if the Zengcheng fish become candidates, both stay eligible

**Rationale**  
thin joint support and no calibration group for their shared ancestry; KING well below first degree at every setting. Independent reviewer (Fable) gave the same reading

**Evidence**  
kinship/pairs_stats.tsv; [DEC1](#dec1); [DEC13](#dec13); calls.md (ZCF7 and ZCF6: POLICY 56 reassessment)  
Policy 25, 41, 56

## DEC1

**How should kinship be calibrated in this cohort, and which relationships can be resolved?**

Relatedness · Settled by an agent · 2026-12-21 · Affects species

Calibrate within each study group on filtered KING-robust with opposite homozygotes. Fujian group (20 resequenced fish): bulk KING -0.18 to 0.04 (median opposite 221 of &#126;51-57k joint sites); five disjoint pairs at 0.198-0.243 with 45-57 opposite homozygotes (about a quarter of background) read as likely first-degree, full-sib-like; five pairs at 0.12-0.15 (70-106 opposite) as second-degree, half-sib-like; nine at 0.06-0.10 as weaker relatives (low confidence). Zengcheng group: the four passing fish are mutually unrelated (-0.09 to -0.25). Cross-group and reference comparisons reflect population and lineage divergence, not kinship

**Rationale**  
tiered KING and opposite-homozygote distribution within the homogeneous Fujian group; consistent half-sib web; depth and transversion sensitivity

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; reference-private-site sensitivity run (calls.md, Kinship calibration)  
Policy 25, 34, 41

## DEC2

**Which sequences are sex-linked in GCA_900324485.3?**

Relatedness · Settled by an agent · 2026-12-21 · Affects species

Chromosome 10 (LR535842.1) is the X; the whole sequence is kept out of the primary panel; the other 23 chromosomes form the autosomal primary panel. Reference sex unknown in the records; its genotypes suggest a female

**Rationale**  
P1 places the XY sex-linked region on the chromosome homologous to medaka 10; in this cohort all 96 male-specific heterozygous QC SNPs lie on LR535842.1 and none on any other chromosome, also with X9 and C8 left out of the site definition

**Evidence**  
P1 (Results, Young sex chromosome; Additional file 2 Table S1); D4; investigations/sex_scan.py  
Policy 25, 44, 50

## DEC5

**What is the origin and provenance of the reference individual fMasArm1?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA104026378

unknown; no provenance (location empty); "Singapore" kept in location_notes as the provider's collection place

**Rationale**  
P3 ST8 gives only the provider (IMCB Singapore), collector and a collection date equal to the date received; no capture, purchase or rearing record. Independent reviewer (Fable) agreed

**Evidence**  
P3 Supplementary Table 8; BioSample provider fields  
Policy 9, 54

## DEC8

**What kind of data is SRR11741519?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN14858006

non-WGS: Hi-C/Chicago (fails QC)

**Rationale**  
P1 Table S8 lists the run as Hi-C; BioSample title "blood for HiC"; 33.90% properly paired reads against 86-92% elsewhere; the SRA WGS label is contradicted. Independent reviewer (Fable) agreed

**Evidence**  
P1 Additional file 9 Table S8; BioSample title; qc_report.tsv  
Policy 11, 24

## DEC9

**Are the five top Fujian pairs (X8-X9, X3-C3, X7-X10, C2-C4, X1-C7) first-degree relatives?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN14857989; SAMN14857990; SAMN14857991; SAMN14857993; SAMN14857994; SAMN14857995; SAMN14857998; SAMN14857999; SAMN14858000; SAMN14858003

close relative (likely full siblings), cohort_effect separate, moderate confidence; no effect on the default cohort while these fish are not wild candidates ([DEC3](#dec3))

**Rationale**  
KING 0.198-0.243 with opposite homozygotes about a quarter of the group background, above a separate second-degree tier; stable at dp6, dp10 and transversion settings (X1-C7 weakest). Independent reviewer (Fable) agreed

**Evidence**  
kinship/pairs_stats.tsv; [DEC1](#dec1)  
Policy 25, 41

## DEC12

**P1 Table S8 lists X9 (SRR11741516) as female; the BioSample says male. Which is right?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN14857991

male (keep the BioSample sex); record the conflict in attention

**Rationale**  
X9 is heterozygous at all 98 male-specific chromosome 10 sites, like every recorded male, whether or not it is used to define the sites; Table S8 also lists 11 female and 9 male resequencing rows against the text's ten and ten

**Evidence**  
P1 Additional file 9 Table S8; P1 Methods; investigations/sex_scan.py  
Policy 44

## DEC13

**Now that the former reviewer criterion no longer applies (POLICY 56), are the genotypes of ZCF7 (SAMN31779409) and ZCF6 (SAMN31779410) usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-23 · Affects SAMN31779409; SAMN31779410

pass with notes for both: SAMN31779409 (ZCF7) and SAMN31779410 (ZCF6) pass both numerical criteria (F_MISS 0.2744 and 0.2447, mean depth 10.15 and 7.04) and the DNA quality review. Each gets a DNA quality note on uneven coverage (no reads at 19% and 16% of primary-panel sites; 21% and 24% of sites pass genotype filters) and on its unusual statistics reflecting site retention and ancestry shared between the two. No concern and no judgement failure. REV1's manual fail "high missingness" and the accepted qc:f_miss&gt;0.2 flags describe the measurement correctly but identify no genotype distortion. Default cohort unchanged while [DEC4](#dec4) is open

**Rationale**  
missingness is reads absent (DP 0), raised on all 23 primary chromosomes and shared by the two libraries; surviving calls are clean (2 of 270 and 0 of 326 rare-allele homozygotes with any other-allele read), their rare alleles are 89-90% shared with each other and 3-13% with Zengcheng peers, peers have the same transition-rich heterozygotes on the sites these two retain (Ti/Tv 1.57-1.89), private C&gt;T:T&gt;C ordinary, allele balance and homozygote other-allele reads match the depth-matched ZCM12, no partner-specific shift. Independent reviewer (Fable) reached the same outcome

**Evidence**  
kinship/samples_stats.tsv; kinship/pairs_stats.tsv; kinship/substitutions.tsv; kinship/chromosome_stats.tsv; qc_report.tsv; reviews.json; investigations/zengcheng_rare_alleles.py; calls.md (ZCF7 and ZCF6: POLICY 56 reassessment)  
Policy 23, 47, 50, 56

## DEC10

**Which paper generated the PRJNA902934 runs?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMN31779408-SAMN31779413

P2 (Qin et al. 2023), link sample_match, moderate confidence; full text not obtained

**Rationale**  
P2 abstract resequenced three males and three females; the BioSample contact Chong Han is a P2 author at the submitting university; BioProject submitted 2022-11, paper 2023; no other candidate found

**Evidence**  
P2 abstract; D5; api/ncbi/biosample_SAMN31779408.xml; bioprojects.tsv searched  
Policy 2, 12

## DEC11

**Which paper generated the PRJEB19273 run of fMasArm1?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMEA104026378

P3 (Rhie et al. 2021), link sample_match

**Rationale**  
P3 lists this BioSample and its Chromium linked reads, CLR, optical maps and Hi-C as the data of the fMasArm1 VGP assembly (fMasArm1.2); its data statement names the VGP umbrella PRJNA489243, whose link to PRJEB19273 is not shown in the cached records

**Evidence**  
P3 Supplementary Tables 8, 9, 10, 13; P3 Data availability; D1; api/ena/PRJEB19273.xml  
Policy 2
