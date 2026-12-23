# *Lemur catta* · Review decisions

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

**12 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC4](#dec4) | Duplicates | Are the five RTLD0001d libraries one animal, and which copy is kept? | settled |
| [DEC5](#dec5) | Duplicates | Are the five RTLD0001b libraries one animal, and which copy is kept? | settled |
| [DEC6](#dec6) | Duplicates | Are the RTLD0001b and RTLD0001d animals the same individual, as P1 Supplementary Table 2 labels them, and how are they related? | settled |
| [DEC10](#dec10) | Data type | Is the 10x reference library's DNA quality adequate for ordinary use? | settled |
| [DEC7](#dec7) | Sample type | What is the sample type of the two P1 ring-tailed lemurs? | settled |
| [DEC8](#dec8) | Sample type | What is the sample type of PD_0620? | settled |
| [DEC9](#dec9) | Sample type | What are the type and role of the reference specimen mLemCat1? | settled |
| [DEC11](#dec11) | QC or identity | Do the LCM crypt libraries or PD_0620 show any DNA quality problem? | settled |
| [DEC1](#dec1) | Other | How are relationships calibrated among the 12 samples, and which pair statistics can be trusted? | settled |
| [DEC12](#dec12) | Other | Which samples form the default cohort? | settled |
| [DEC2](#dec2) | Metadata | Which paper generated the PRJEB32376 runs? | settled |
| [DEC3](#dec3) | Metadata | Which paper generated the PD_0620 run? | settled |

## DEC4

**Are the five RTLD0001d libraries one animal, and which copy is kept?**

Duplicates · Settled by an agent · 2026-12-22 · Affects SAMEA5533100; SAMEA5533102; SAMEA5533103; SAMEA5533105; SAMEA5533110

Same genome, records match; SAMEA5533100 is retained (highest mean depth, 33.0x) and SAMEA5533102, SAMEA5533103, SAMEA5533105 and SAMEA5533110 fail as duplicates of it.

**Rationale**  
Genetic identity in all settings (KING 0.498, 0 opposite homozygotes of about 80,000 sites), shared specimen prefix RTLD0001d, shared matched normal in P1

**Evidence**  
pairs.tsv; kinship/pairs_stats.tsv; P1 Supplementary Table 2; reviews.json  
Policy 13, 22, 34

## DEC5

**Are the five RTLD0001b libraries one animal, and which copy is kept?**

Duplicates · Settled by an agent · 2026-12-22 · Affects SAMEA5533120; SAMEA5533121; SAMEA5533122; SAMEA5533123; SAMEA5533126

Same genome, records match; SAMEA5533122 is retained (highest mean depth, 30.5x) and SAMEA5533120, SAMEA5533121, SAMEA5533123 and SAMEA5533126 fail as duplicates of it.

**Rationale**  
Genetic identity in all settings (KING 0.498, 0 opposite homozygotes of about 80,000 sites), shared specimen prefix RTLD0001b, shared matched normal in P1

**Evidence**  
pairs.tsv; kinship/pairs_stats.tsv; P1 Supplementary Table 2; reviews.json  
Policy 13, 22, 34

## DEC6

**Are the RTLD0001b and RTLD0001d animals the same individual, as P1 Supplementary Table 2 labels them, and how are they related?**

Duplicates · Settled by an agent · 2026-12-22 · Affects SAMEA5533100-SAMEA5533126

Two different animals, as P1 Supplementary Table 1 counts; P1's recorded age (26.69 years) belongs to the RTLD0001b animal. Relationship: more distant relative, low confidence, recorded only (no cohort cost).

**Rationale**  
About 4,700 opposite homozygotes per pair; geno KING about 0.05, k0 about 0.83; separate matched normals; per-year rates in P1 Table 4 exist only for the b crypts and their mean equals P1's species rate

**Evidence**  
pairs.tsv; kinship/pairs_stats.tsv; P1 Supplementary Tables 1, 2, 3, 4; independent review (calls.md)  
Policy 25, 41, 22

## DEC10

**Is the 10x reference library's DNA quality adequate for ordinary use?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN12621102

Pass with notes: about 17% of panel genotypes with only reference reads are uncalled (GQ 0), which inflates heterozygosity and lowers F on called sites while absolute heterozygote counts are ordinary; allele-balance skew is raised on every autosome, as expected for 10x linked reads, and the AB filter removes most of it; homozygote other-allele reads are ordinary.

**Rationale**  
Genome-wide, protocol-consistent pattern with an identified mechanism for the F and heterozygosity shift; no regional driver; no sign of mixture

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; QC VCF check (calls.md DNA quality); independent review  
Policy 23, 39, 11

## DEC7

**What is the sample type of the two P1 ring-tailed lemurs?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMEA5533100-SAMEA5533126

captive (possible), with notes zoo animal and origin unknown: may be wild-born or captive-bred; no biological provenance.

**Rationale**  
P1 names only the source institution (Zoological Society of London) and necropsy sampling; birthplace unrecorded; zoo rule

**Evidence**  
P1 Supplementary Table 1; P1 Methods; independent review (calls.md)  
Policy 19, 49, 9

## DEC8

**What is the sample type of PD_0620?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMEA112483149

unknown: the record has no origin fields and the per-sample table of the source paper (P3) was not obtained; the study mixed field, zoo and biobank samples. Revisit when Data S1 is read: a wild-born record would make PD_0620 the only default-cohort candidate.

**Rationale**  
No individual evidence; study-wide wild share is not evidence about this animal; source gap, not a judgement for a human

**Evidence**  
R(SAMEA112483149); P2; P3 (not obtained); P4 Sampling; independent review (calls.md)  
Policy 6, 19, 54, 12

## DEC9

**What are the type and role of the reference specimen mLemCat1?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMN12621102

captive (record: born at Copenhagen Zoo, 11 March 2015), zoo animal, genome sample; data type WGS: 10x; never a default-cohort candidate.

**Rationale**  
Birth location and date in the BioSample; P5 specimen description; 10X library in P5 and run names

**Evidence**  
R(SAMN12621102); P5; D1; REF  
Policy 19, 38, 11

## DEC11

**Do the LCM crypt libraries or PD_0620 show any DNA quality problem?**

QC or identity · Settled by an agent · 2026-12-22 · Affects SAMEA112483149; SAMEA5533100-SAMEA5533126

No: plain pass for all eleven. Low pipeline F reflects allele frequencies from four genomes, ten of twelve samples being copies of two animals; LCM allele-balance skew tracks depth; five independent libraries per animal agree at 99.5-99.7% of sites; PD_0620 is the cleanest sample.

**Rationale**  
Comparison by protocol and depth; replicate concordance; homozygote other-allele reads ordinary

**Evidence**  
kinship/samples_stats.tsv; kinship/pairs_stats.tsv; kinship/chromosome_stats.tsv  
Policy 23

## DEC1

**How are relationships calibrated among the 12 samples, and which pair statistics can be trusted?**

Other · Settled by an agent · 2026-12-22 · Affects species

The 12 samples are four distinct genomes: two sets of five libraries of one animal each (RTLD0001d, RTLD0001b), PD_0620 and mLemCat1. Same-genome pairs are unambiguous in every setting. The primary filtered setting is distorted for comparisons between distinct genomes, because the excess-heterozygosity site filters remove sites where both duplicated animals are heterozygous; relationships between distinct genomes are read from the geno, depth-only and raw settings. Only RTLD0001b vs RTLD0001d stands above background (geno KING about 0.05), as a weak tie; no first-degree pair exists.

**Rationale**  
Within-set pairs: KING 0.498-0.499, 0-1 opposite homozygotes in all settings. Filtered b-d shared heterozygotes fall from about 14,000 (geno) to 38-70; other distinct pairs geno KING -0.046 to 0.017; a scratch run with one copy per genome shows the caller's INFO/ExcessHet alone still removes most such sites

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/filters.md; calls.md Kinship calibration  
Policy 25, 34, 45

## DEC12

**Which samples form the default cohort?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA112483149

None: no sample is wild or wild (possible). The two P1 animals are captive (possible), mLemCat1 is captive and the genome sample, PD_0620 is unknown. The empty set follows from eligibility, not selection; it changes only if P3 shows PD_0620 was wild-born.

**Rationale**  
Eligibility rule SPEC 7.5

**Evidence**  
samples.tsv; unrelated.tsv  
Policy 14, 41

## DEC2

**Which paper generated the PRJEB32376 runs?**

Metadata · Settled by an agent · 2026-12-22 · Affects PRJEB32376

Cagan et al. 2022 (P1), by sample match: eight of ten BioSample titles are P1 sample IDs, and the other two (RTLD0001d_lo0001, RTLD0001d_lo0003) share the specimen prefix, library plate and genome with P1's RTLD0001d samples, consistent with P1's unreported excluded crypts.

**Rationale**  
P1's data statement names EGA, not ENA; matches on study design, sample IDs, Sanger submitter, platform, per-sample yield and timing

**Evidence**  
P1 Supplementary Tables 1, 2, 4; BP(PRJEB32376); D1  
Policy 2

## DEC3

**Which paper generated the PD_0620 run?**

Metadata · Settled by an agent · 2026-12-22 · Affects SAMEA112483149

Kuderna et al. 2023 (P2), named by the BioProject title; P2 describes NovaSeq paired-end sequencing at the run's scale. P2's own data statement names PRJEB49549 and its per-sample table (P3) was not obtained, so PD_0620's row is unconfirmed.

**Rationale**  
BioProject title names P2; platform, yield, submitting institute and release date match

**Evidence**  
BP(PRJEB59576); P2; P4; D1  
Policy 2
