# *Columba livia* · Review decisions

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

**15 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC3](#dec3) | Duplicates | Are the six BGI_PI BioSamples one animal, and which is kept? | settled |
| [DEC9](#dec9) | Sample type | What is the sample type of the named domestic breeds, racing pigeons, the Roller x Homer F2 and the reference-genome libraries? | settled |
| [DEC14](#dec14) | Sample type | Which wild passing birds form the default subset? | settled |
| [DEC1](#dec1) | QC or identity | How are relationship classes separated in this cohort, and which pairs are actionable? | settled |
| [DEC2](#dec2) | Other | Is SAMN01057534 Columba livia? | settled |
| [DEC4](#dec4) | Other | Are the genotypes of SAMN17005618 (COLI0836) usable for ordinary population genomics? | settled |
| [DEC5](#dec5) | Other | Are the genotypes of SAMN12697399 (s46_KIZ-HOP16) and SAMN12697536 (s54_KIZ-SHT4) usable? | settled |
| [DEC6](#dec6) | Relatedness | How are the racing homers 14619X1, X2 and X3 related? | settled |
| [DEC7](#dec7) | Other | What is the origin of the Korean pigeon SAMN28200689, and does it carry recent hill-pigeon ancestry? | settled |
| [DEC8](#dec8) | Other | What is the origin of the two feral pigeons of P1? | settled |
| [DEC12](#dec12) | Other | Where was the Korean feral pigeon collected? | settled |
| [DEC13](#dec13) | Other | Which VGP trio parent is the mother and which the father of the reference bird bColLiv1? | settled |
| [DEC15](#dec15) | Other | Which biological populations are supported? | settled |
| [DEC10](#dec10) | Metadata | Which paper generated the 54 PRJNA680754 samples? | settled |
| [DEC11](#dec11) | Metadata | Which paper generated the PRJNA837397 run SRR19175028? | settled |

## DEC3

**Are the six BGI_PI BioSamples one animal, and which is kept?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN00993249-SAMN00993254

Yes: one genome, the male Danish tumbler of the P1 reference genome (records match); keep SAMN00993251 (highest mean depth); SAMN00993249, SAMN00993250, SAMN00993252, SAMN00993253 and SAMN00993254 fail as duplicates.

**Rationale**  
documented single source (SRA052637) and KING about 0.5 with zero opposite homozygotes

**Evidence**  
P1; D1; kinship/pairs_stats.tsv; calls.md Duplicates  
Policy 13, 22, 34

## DEC9

**What is the sample type of the named domestic breeds, racing pigeons, the Roller x Homer F2 and the reference-genome libraries?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMN00993249; SAMN00993250; SAMN00993251; SAMN00993252; SAMN00993253; SAMN00993254; SAMN01057532; SAMN01057533; SAMN01057535; SAMN01057540; SAMN01057541; SAMN01057542; SAMN01057543; SAMN01057544; SAMN01057546; SAMN01057547; SAMN01057548; SAMN01057550; SAMN01057552; SAMN01057554; SAMN01057555; SAMN01057557; SAMN01057558; SAMN01057559; SAMN01057560; SAMN01057561; SAMN01057562; SAMN01057563; SAMN01057564; SAMN01057565; SAMN01057566; SAMN01057568; SAMN01057569; SAMN01057570; SAMN01057571; PRJNA427400; PRJNA428271; PRJNA513877; PRJNA532675; PRJNA680754; PRJNA682513; PRJNA986561; PRJNA1003477; PRJNA1145953; PRJNA1145944

Bred line for all; the F2 gets flag: F2 of a deliberate cross (Parlor Roller x Racing Homer); the six reference-genome libraries are typed by P1 (male Danish tumbler). No wild founding population, so provenance fields are empty and sampling places are kept in location_notes.

**Rationale**  
breed fields and source papers (shows, breeders, lab lofts, racing club)

**Evidence**  
P1; P3; P4; P5; P6; P7; P8; P9; P10; P11; P12; calls.md Sample type  
Policy 19, 20

## DEC14

**Which wild passing birds form the default subset?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMN01057539; SAMN01057572; SAMN28200689

All three candidates: SAMN01057539, SAMN01057572 and SAMN28200689 (feral pigeons from Utah, Virginia and South Korea), with no relationships among them; every other bird is bred line, fails QC or carries a concern.

**Rationale**  
derive.py over reviewed types, QC and pairs; no selection changes

**Evidence**  
unrelated.tsv; kinship/pairs_stats.tsv; calls.md Default subset  
Policy 14, 41

## DEC1

**How are relationship classes separated in this cohort, and which pairs are actionable?**

QC or identity · Settled by an agent · 2026-12-21 · Affects species

Filtered KING separates three classes: same genome 0.4955-0.4985 with IBS0 0 (the six BGI_PI reference-genome libraries); first degree 0.239-0.242 with IBS0 at most 0.0003 (racing homers SAMN16912478 with SAMN16912479 and with SAMN16912480); everything else at most 0.082 (one Budapest Tumbler pair, read as second degree or weaker) and otherwise at most 0.046. Population structure among breeds makes KING strongly negative between breeds (median -0.51) and modestly positive within the large racing-pigeon sample (at most 0.026). SAMN17005618 has a whole-row shift from mixed-looking DNA ([DEC4](#dec4)). No relatives among the three wild candidates.

**Rationale**  
distribution of filtered KING, IBS0 and k0 by breed and study; DP sensitivity; row shifts

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; calls.md Kinship calibration  
Policy 25, 34, 41

## DEC2

**Is SAMN01057534 Columba livia?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN01057534

No: other species: Columba rupestris, by direct identification (vouchered specimen UWBM 59803 named C. rupestris in the record and the source paper) with corroborating genetics; excluded from the kinship cohort and fails QC.

**Rationale**  
record title and voucher description, P1 outgroup statement, pipeline KING row, rare-allele homozygotes

**Evidence**  
P1; samples.tsv other_evidence; plink.king; investigations/rare_homozygotes.py; calls.md Species identity  
Policy 27

## DEC4

**Are the genotypes of SAMN17005618 (COLI0836) usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN17005618

No: fail by judgement, qc_problems "widespread allele-balance distortion with excess heterozygosity"; the pattern fits mixed DNA but the cause is not tested at read level.

**Rationale**  
extreme departure from its 81-bird group on filtered heterozygosity, allele balance, homozygote other-allele reads and KING row, on every chromosome

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; investigations/ab_breadth.py; calls.md DNA quality  
Policy 23, 47

## DEC5

**Are the genotypes of SAMN12697399 (s46_KIZ-HOP16) and SAMN12697536 (s54_KIZ-SHT4) usable?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN12697399; SAMN12697536

Pass with concern for both: widespread allele-balance distortion with other-allele reads at homozygous calls, weaker than in SAMN17005618 and largely removed by standard filters for SAMN12697536; check a read-level contamination estimate before use.

**Rationale**  
allele-balance tails and homozygote other-allele reads far above species and depth-matched peers on most chromosomes; filtered heterozygosity only modestly affected

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; investigations/ab_breadth.py; calls.md DNA quality  
Policy 23, 47

## DEC6

**How are the racing homers 14619X1, X2 and X3 related?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN16912478; SAMN16912479; SAMN16912480

SAMN16912478 is a likely first-degree relative (parent-offspring pattern) of both SAMN16912479 and SAMN16912480, which are unrelated to each other; close relative, cohort effect separate. All three are bred line, so the default subset is unchanged.

**Rationale**  
KING 0.24 with near-zero opposite homozygotes against background at most 0.08

**Evidence**  
kinship/pairs_stats.tsv; kinship.html; calls.md Kinship calibration  
Policy 41

## DEC7

**What is the origin of the Korean pigeon SAMN28200689, and does it carry recent hill-pigeon ancestry?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN28200689

Wild: a free-living feral pigeon captured in South Korea (note feral population (South Korea)); no hybrid flag and no introgression note, because its carriage of C. rupestris alleles is inside the C. livia range.

**Rationale**  
P13 and P14 describe a feral bird captured in the field; POLICY 48 marker test against the C. rupestris specimen

**Evidence**  
P13; P14; investigations/rupestris_alleles.py; calls.md Sample type and Hybrid check  
Policy 19, 48

## DEC8

**What is the origin of the two feral pigeons of P1?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN01057539; SAMN01057572

Wild, feral populations of Salt Lake City (Utah) and Lake Anna (Virginia), USA, by the record breed field and P1.

**Rationale**  
record breed field "Feral (...)" and P1 description of ferals as free-living

**Evidence**  
P1; samples.tsv type_evidence; calls.md Sample type  
Policy 19

## DEC12

**Where was the Korean feral pigeon collected?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN28200689

South Korea only: P13 Table 1 gives Goyang (Gyeonggi-do) but P14 says its feral pigeons were captured in hill-pigeon habitat (Jeollanam-do); both accounts are kept in location_notes.

**Rationale**  
conflicting localities in two papers on the same sample

**Evidence**  
P13; P14; samples.tsv location_evidence  
Policy 9

## DEC13

**Which VGP trio parent is the mother and which the father of the reference bird bColLiv1?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN43039852; SAMN43039853

SAMN43039852 (bColLiv2, female) is the mother and SAMN43039853 (bColLiv3, male) the father, as their BioSamples say; the PRJNA1145953 description calling bColLiv2 the father is an error. Both get genome sample (trio parent) and stay out of the default subset.

**Rationale**  
BioSample titles and sex; bColLiv3 has almost no homozygous-ALT calls against the paternal assembly (filtered_hom_alt_rate 0.0001; mother 0.102)

**Evidence**  
R(SAMN43039852) title; R(SAMN43039853) title; kinship/samples_stats.tsv; calls.md Genome individual  
Policy 38, 46

## DEC15

**Which biological populations are supported?**

Other · Settled by an agent · 2026-12-21 · Affects species

One broad population, domestic and feral rock pigeon, for all 226 C. livia birds, with strong residual breed structure (racing homers apart on PC1, inbred fancy breeds) noted for analysts; C. rupestris unassigned.

**Rationale**  
P1 ADMIXTURE best fit K=1 and feral-homer grouping; report PCA

**Evidence**  
P1; P13; pca/pca.tsv; populations.tsv  
Policy 42

## DEC10

**Which paper generated the 54 PRJNA680754 samples?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA680754

P5 (Boer et al. 2021 Curr Biol), whose subject matches the BioProject title; P6 (Maclary et al. 2021 MBE) states the same 54 samples as its own new data and is recorded as a co-claimant, not a reuse.

**Rationale**  
both data statements name PRJNA680754 and 54 new samples

**Evidence**  
P5; P6; bioprojects.tsv  
Policy 2

## DEC11

**Which paper generated the PRJNA837397 run SRR19175028?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA837397

P13 (Kim JA et al. 2022 Genes &amp; Genomics), whose title the BioProject description repeats and whose data statement names PRJNA837397; P14 (Kim JY et al. 2022 Sci Rep, same consortium) also lists the run as "This study" and is recorded as a co-claimant.

**Rationale**  
data statements of both papers; BioProject description

**Evidence**  
P13; P14; bioprojects.tsv  
Policy 2
