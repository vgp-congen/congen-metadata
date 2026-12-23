# *Dasypus novemcinctus* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

**10 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC3](#dec3) | Data type | Are the quadruplet samples pool-seq? | settled |
| [DEC2](#dec2) | Sample type | Were the quadruplet litters born in the wild? | settled |
| [DEC6](#dec6) | QC or identity | Is the DNA quality of SAMN51799586 (DNO0003), which passes the fixed criteria, adequate for ordinary use? | settled |
| [DEC1](#dec1) | Relatedness | How should kinship be read in this cohort, and are any pairs related? | settled |
| [DEC4](#dec4) | Other | What provenance can be given for the quadruplet litters? | settled |
| [DEC9](#dec9) | Other | Which proposed populations are supported? | settled |
| [DEC10](#dec10) | Other | Now that the reviewer-dependent criterion no longer applies (POLICY 56), are the current genotypes of SAMN51799584 (DNO0001), which passes both numerical criteria, usable for ordinary population genomics? | settled |
| [DEC5](#dec5) | Metadata | What is the origin of the six Texas A&amp;M armadillos, for which no record or paper gives any origin? | settled |
| [DEC7](#dec7) | Metadata | Which paper generated PRJNA591897? | settled |
| [DEC8](#dec8) | Metadata | Which paper generated PRJNA1333566? | settled |

## DEC3

**Are the quadruplet samples pool-seq?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN13390506; SAMN13390507; SAMN13390508; SAMN13390509; SAMN13390510

No: each sample pools DNA of three or four monozygotic siblings of one litter, one genome; ordinary WGS; noted on each sample.

**Rationale**  
P1 Methods: DNA of all four (16-30: three) individuals pooled to obtain their identical genome

**Evidence**  
P1 Methods and Table S4; D3  
Policy 31

## DEC2

**Were the quadruplet litters born in the wild?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMN13390506; SAMN13390507; SAMN13390508; SAMN13390509; SAMN13390510

wild (paper): conceived in the wild and born in captivity to females captured pregnant in 2012, 2015 and 2016.

**Rationale**  
P1 Methods and Reporting Summary; POLICY 30

**Evidence**  
P1; R quadruplet_id  
Policy 19, 30

## DEC6

**Is the DNA quality of SAMN51799586 (DNO0003), which passes the fixed criteria, adequate for ordinary use?**

QC or identity · Settled by an agent · 2026-12-22 · Affects SAMN51799586

Pass with concern. Widespread excess of allele-imbalanced heterozygotes and other-allele reads, many carrying alleles otherwise seen only in failed SAMN51799584, with 95% mapping; filtered genotypes look ordinary for its project. Check the contaminating fraction and its source in the reads before use. Out of the default cohort; QC pass kept.

**Rationale**  
compelling, widespread allele-balance signal with a specific foreign-allele match, but standard filters leave ordinary-looking genotypes; further read-level work could settle use

**Evidence**  
kinship/samples_stats.tsv; kinship/het_hist.tsv; kinship/hom_bins.tsv; kinship/chromosome_stats.tsv; kinship/qc_comparisons.tsv; investigations/dno0001_allele_sharing.py; qc_report.tsv; calls.md DNA quality  
Policy 23, 47, 50

## DEC1

**How should kinship be read in this cohort, and are any pairs related?**

Relatedness · Settled by an agent · 2026-12-22 · Affects species

All 55 pairs are unrelated or distant. Highest filtered KING 0.0165 (SAMN51799588-SAMN51799589) and 0.016 among litters; every review lead has k0 0.89-1.25 of the unrelated expectation, far from first-degree (0-0.25) or second-degree (about 0.5) values. Strong population structure: the five litters near 0 among themselves, H2316/H2317 at about -0.05 to the litters, DNO0002/DNO0003 and DNO6 at -0.11 to -0.24 to the rest; SAMN51799584's mixed-looking genotypes depress its KING with everyone. No whole-row shift other than SAMN51799584.

**Rationale**  
filtered KING, IBS0 and k0 against the expectations for each degree; structure explains negative values

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/whole/pairs_stats.tsv; P1 Fig. 1 legend  
Policy 25, 34, 41

## DEC4

**What provenance can be given for the quadruplet litters?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN13390506; SAMN13390507; SAMN13390508; SAMN13390509; SAMN13390510

Country only, USA (judgement); no state or coordinates. Facilities in Clarksville, Arkansas and Baton Rouge, Louisiana go in location_notes only.

**Rationale**  
mothers wild-caught and taken immediately to an Arkansas facility; the receiving colony's wild-caught females came from Louisiana and Arkansas; capture site not reported

**Evidence**  
P1 Methods; P4 Methods  
Policy 9

## DEC9

**Which proposed populations are supported?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN13390506; SAMN13390507; SAMN13390508; SAMN13390509; SAMN13390510; SAMN51799584; SAMN51799585; SAMN51799586; SAMN51799587; SAMN51799588; SAMN51799589

One population, 'Arkansas-Louisiana (USA)', for the five litters; the six Texas A&amp;M animals stay unassigned because their origin is unknown and they form at least three small genetic groups.

**Rationale**  
common documented source (wild mothers stocking the Arkansas-Louisiana colony) and a coherent genetic cluster (KING about 0 among litters)

**Evidence**  
P1 Methods; P4 Methods; kinship/pairs_stats.tsv; pca/pca.tsv  
Policy 42

## DEC10

**Now that the reviewer-dependent criterion no longer applies (POLICY 56), are the current genotypes of SAMN51799584 (DNO0001), which passes both numerical criteria, usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-23 · Affects SAMN51799584

Fail by judgement (SAMN51799584): widespread allele-balance distortion with excess heterozygosity and many sample-only alleles. Heterozygosity about 1.9 times project peers after every filter set, about 19,000 sites (20% of the panel) non-reference only in this sample with private heterozygotes mostly at 10-35% ALT, on 27 of 31 autosomes; cause not established (consistent with a second, non-cohort DNA component). Replaces the former reviewer-rule failure; no change in QC status, default cohort or counts.

**Rationale**  
compelling, genome-wide genotype distortion that survives filtering, regional, depth, library and divergent-ancestry checks; the excess is not diploid-balanced, so no further check would restore ordinary use

**Evidence**  
kinship/samples_stats.tsv; kinship/het_hist.tsv; kinship/chromosome_stats.tsv; investigations/dno0001_distortion.py; investigations/dno0001_allele_sharing.py; qc_report.tsv; reviews.json [REV1] [REV2]; calls.md DNA quality  
Policy 23, 47, 50, 56

## DEC5

**What is the origin of the six Texas A&amp;M armadillos, for which no record or paper gives any origin?**

Metadata · Settled by an agent · 2026-12-22 · Affects SAMN51799584; SAMN51799585; SAMN51799586; SAMN51799587; SAMN51799588; SAMN51799589

wild (possible), judgement. Preferred: the species has no bred lines and the documented research stock is wild-caught adults or litters of wild-caught pregnant females; competing: born from a captive mating at an unknown holder, not excludable because no provider is recorded. Location left empty. Independent reviewer reached the same call, with unknown as the defensible alternative.

**Rationale**  
no origin recorded; source paper says origin unknown; species circumstances favour wild

**Evidence**  
P2 Methods; BP(PRJNA1333566); P1 Methods; P4 Methods; BioSample records  
Policy 6, 19, 54

## DEC7

**Which paper generated PRJNA591897?**

Metadata · Settled by an agent · 2026-12-22 · Affects PRJNA591897

P1 (Ballouz et al. 2023), data_availability via SRP233269.

**Rationale**  
data statement names SRP233269, the project's SRA study

**Evidence**  
P1 Data availability; D1  
Policy 2

## DEC8

**Which paper generated PRJNA1333566?**

Metadata · Settled by an agent · 2026-12-22 · Affects PRJNA1333566

P2 (Foley et al. 2026), data_availability; P3 reuses its map.

**Rationale**  
data statement names PRJNA1333566

**Evidence**  
P2 Data availability; P2 Supplementary Table 1; P3  
Policy 2
