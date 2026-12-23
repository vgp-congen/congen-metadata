# *Acanthopagrus latus* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Reviewed by Tim on 2026-12-23** · [Summary](README.md)

**23 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC2](#dec2) | QC or identity | How are kinship relationships calibrated in this species? | settled |
| [DEC7](#dec7) | QC or identity | Are the 18 ZJ_ fish another species, hybrids or divergent? | settled |
| [DEC10](#dec10) | QC or identity | Do WA2, WA9 and DS8 need a DNA quality note? | settled |
| [DEC22](#dec22) | QC or identity | Do the former reviewer-dependent QC failures of ZJ_01-ZJ_18 stand, and is their loss of calls shared reference incompatibility or individual distortion? | settled |
| [DEC1](#dec1) | Relatedness | Which sequences form the primary kinship panel and is any sequence sex-linked? | settled |
| [DEC4](#dec4) | Other | Is SAMN15589920 the animal the mapped assembly was built from? | settled |
| [DEC5](#dec5) | Other | What is the origin of the 62 P1 fish from Zhuhai, Chaozhou and Quanzhou? | settled |
| [DEC6](#dec6) | Other | What is the origin of the 18 P1 fish labelled Zhanjiang (ZJ_01-ZJ_18)? | settled |
| [DEC8](#dec8) | Other | Are the genotypes of WA3, WA4 and WA6 usable for ordinary work? | settled |
| [DEC9](#dec9) | Other | Are the genotypes of P2 fish ZJ3 and ZJ4 usable for ordinary work? | settled |
| [DEC11](#dec11) | Other | What explains the extreme homozygosity of ZH_01 and is it eligible? | settled |
| [DEC13](#dec13) | Relatedness | ZH_03 and ZH_19 are one genome: which record is kept? | settled |
| [DEC14](#dec14) | Relatedness | How are P2 fish ZJ3 and ZJ4 related? | settled |
| [DEC15](#dec15) | Relatedness | How are the four weaker kinship leads related? | settled |
| [DEC16](#dec16) | Other | What is the origin of the P6 Weizhou Island specimen? | settled |
| [DEC17](#dec17) | Other | Where were the P1 Quanzhou fish collected? | settled |
| [DEC19](#dec19) | Other | Which biological populations are supported? | settled |
| [DEC23](#dec23) | Other | Does the individual excess of A. latus-allele reads in ZJ_13 make its current genotypes unreliable? | settled |
| [DEC24](#dec24) | Relatedness | Can one copy be retained using only the provenance shared by WA10 and XM3? | settled |
| [DEC25](#dec25) | Relatedness | WA10 and XM3 are one genome under two site labels: can either record be kept? | settled |
| [DEC27](#dec27) | Other | Does the default cohort need reviewed changes? | settled |
| [DEC3](#dec3) | Metadata | Which paper generated the survey run of PRJNA647536? | settled |
| [DEC26](#dec26) | Metadata | What are the origin and coordinates of the P2 and P3 fish? | settled |

## DEC2

**How are kinship relationships calibrated in this species?**

QC or identity · Settled by an agent · 2026-12-21 · Affects species

Calibrated on filtered KING-robust and k0 among A. latus pairs with the ZJ_-private sites removed (sensitivity run): background median KING -0.011, 99.9th percentile 0.053; second-degree ties about 0.12 with k0 about half the background; same genomes about 0.495 with no opposite homozygotes; ZJ_ group not calibratable; ZJ4, DS8 and ZJ3 rows shifted upward

**Rationale**  
56% of QC SNPs are polymorphic only because of the divergent ZJ_ group; KING-robust is unaffected, IBS0, k0 and F are diluted, so the sensitivity run is used for scale

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; calls.md "Kinship calibration"  
Policy 25, 34, 45

## DEC7

**Are the 18 ZJ_ fish another species, hybrids or divergent?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMN53911193-SAMN53911210

flag: genetically divergent (another species or a highly structured population); no species named; not hybrids; flag: insufficient kinship information

**Rationale**  
Homozygous ALT at about 78% of QC sites, 92% mapping, 78% proper pairs, 82% of the genome covered; low heterozygosity rules out F1 hybrids; no independently identified reference specimen

**Evidence**  
kinship/samples_stats.tsv; qc_report.tsv; investigations/zj_diagnostic_sites.py; calls.md "ZJ_ group (PRJNA1380438)"  
Policy 27, 48, 34

## DEC10

**Do WA2, WA9 and DS8 need a DNA quality note?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMN42898517; SAMN42898524; SAMN43268677

DNA quality note (pass with notes) for each

**Rationale**  
Low-level signals (foreign alleles at lineage-diagnostic sites in WA2 and WA9; moderate allele-balance shift and low mapping in DS8) with heterozygosity and allele balance near peers

**Evidence**  
investigations/zj_diagnostic_sites.py; kinship/samples_stats.tsv; qc_report.tsv; calls.md "DNA quality"  
Policy 23, 39

## DEC22

**Do the former reviewer-dependent QC failures of ZJ_01-ZJ_18 stand, and is their loss of calls shared reference incompatibility or individual distortion?**

QC or identity · Settled by an agent · 2026-12-23 · Affects SAMN53911193; SAMN53911194; SAMN53911195; SAMN53911196; SAMN53911197; SAMN53911198; SAMN53911199; SAMN53911200; SAMN53911201; SAMN53911202; SAMN53911203; SAMN53911204; SAMN53911205; SAMN53911206; SAMN53911207; SAMN53911208; SAMN53911209; SAMN53911210

No failure: all 18 pass QC. Shared reference incompatibility of the divergent group: pass with notes (group DNA quality note) for SAMN53911193 (ZJ_01), SAMN53911194 (ZJ_02), SAMN53911195 (ZJ_03), SAMN53911196 (ZJ_04), SAMN53911197 (ZJ_05), SAMN53911198 (ZJ_06), SAMN53911199 (ZJ_07), SAMN53911200 (ZJ_08), SAMN53911201 (ZJ_09), SAMN53911202 (ZJ_10), SAMN53911203 (ZJ_11), SAMN53911204 (ZJ_12), SAMN53911206 (ZJ_14), SAMN53911207 (ZJ_15), SAMN53911208 (ZJ_16), SAMN53911209 (ZJ_17), SAMN53911210 (ZJ_18); the notes of SAMN53911193, SAMN53911197 and SAMN53911203 add a small excess of A. latus-allele heterozygotes that standard filters remove; SAMN53911205 (ZJ_13) is pass with concern ([DEC23](#dec23)). Default membership unchanged: all 18 stay out as bred line (possible) and genetically divergent ([DEC6](#dec6), [DEC7](#dec7))

**Rationale**  
Both numerical criteria pass; the same sites are lost in every ZJ_ fish, the leave-one-out residual (0.067-0.076) and private missingness match across the 18 and private missingness matches depth-matched controls; no fish departs from the group on any chromosome; filtered calls 21-29k with ordinary filtered heterozygosity and within-group KING; reviewer PCA and admixture observations reflect the divergence already flagged

**Evidence**  
investigations/zj_shared_vs_individual.py; kinship/samples_stats.tsv; kinship/pairs_stats.tsv; kinship/chromosome_stats.tsv; congen-metadata qc_report.tsv; reviews.json [REV1] [REV2]; calls.md "ZJ_ group: DNA quality under POLICY 56"  
Policy 23, 56, 50

## DEC1

**Which sequences form the primary kinship panel and is any sequence sex-linked?**

Relatedness · Settled by an agent · 2026-12-21 · Affects species

Primary panel autosomal: chromosomes 1-24 (LR884460.1-LR884483.1); no sex-linked or organellar sequence; 41 unplaced scaffolds unassigned

**Rationale**  
A. latus is a protandrous sequential hermaphrodite, so no sex-limited chromosome is expected; the assembly labels none

**Evidence**  
D3; P4; P5; P1; kinship/panel.json; kinship/filters.md  
Policy 25, 44

## DEC4

**Is SAMN15589920 the animal the mapped assembly was built from?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN15589920

Yes: genome sample; wild, Xiangzhou Bay, Zhuhai

**Rationale**  
Same isolate as the Hi-C sample whose run equals the fAcaLat1 Hi-C run; P4 used one female for survey, PacBio and Hi-C; no homozygous-ALT calls

**Evidence**  
P4; D1; D2; kinship/samples_stats.tsv  
Policy 38, 51

## DEC5

**What is the origin of the 62 P1 fish from Zhuhai, Chaozhou and Quanzhou?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN53911131-SAMN53911192

wild (paper)

**Rationale**  
P1 calls the 80 fish wild from four coastal sites; the same laboratory uses these site codes for wild bays (P9); no hatchery-like family structure or reduced diversity; "fishery production" read as commercial catch

**Evidence**  
P1; P7; P9; kinship/pairs_stats.tsv; calls.md "Hu et al. 2026 fish"  
Policy 19, 49

## DEC6

**What is the origin of the 18 P1 fish labelled Zhanjiang (ZJ_01-ZJ_18)?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN53911193-SAMN53911210

bred line (possible); location empty, Zhanjiang label in location_notes

**Rationale**  
P1 calls them wild, but P7 (same laboratory) had 18 Zhanjiang hatchery fish, all removed for missingness; these 18 alone have a separate collection month, high missingness and a divergent genome unlike wild Zhanjiang fish (P2)

**Evidence**  
P1; P7; P2; congen-metadata biosamples.tsv; calls.md "ZJ_ group (PRJNA1380438)"  
Policy 19, 7, 10

## DEC8

**Are the genotypes of WA3, WA4 and WA6 usable for ordinary work?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN42898518; SAMN42898519; SAMN42898521

Fail by judgement: mixed DNA (alleles of a divergent lineage at about 15% of reads; widespread excess heterozygotes)

**Rationale**  
Direct evidence of foreign DNA at lineage-diagnostic sites on all chromosomes, with raw heterozygosity 1.3-1.8 times peers on every chromosome and skewed allele balance

**Evidence**  
investigations/zj_diagnostic_sites.py; kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; kinship/qc_comparisons.tsv; calls.md "DNA quality"  
Policy 23

## DEC9

**Are the genotypes of P2 fish ZJ3 and ZJ4 usable for ordinary work?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN43268712; SAMN43268713

Pass with concern: excess heterozygotes with skewed allele balance, possible foreign DNA; check a read-level contamination estimate

**Rationale**  
Allele-balance shift 5-6 times the species and group median, raised heterozygosity on every chromosome, other-allele reads in homozygous calls, raised KING with all partners; source unidentified

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; kinship/qc_comparisons.tsv; calls.md "DNA quality"  
Policy 23

## DEC11

**What explains the extreme homozygosity of ZH_01 and is it eligible?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN53911172

flag: genetically divergent; haploid-like prompt reviewed, not admitted; DNA quality pass; type wild unchanged

**Rationale**  
Low heterozygosity with raised homozygous-ALT and IBS0 against every partner on all chromosomes, private alleles, reduced proper pairing; balanced heterozygotes rule out contamination

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; investigations/zj_diagnostic_sites.py; calls.md "ZH_01"  
Policy 27, 43, 48

## DEC13

**ZH_03 and ZH_19 are one genome: which record is kept?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN53911174; SAMN53911190

same genome, records compatible, keep SAMN53911190 (higher depth)

**Rationale**  
All fields used in review agree; only the fish number differs; history undocumented (POLICY 51)

**Evidence**  
pairs.tsv; kinship/pairs_stats.tsv; calls.md "Same-genome pairs"  
Policy 13, 22, 51, 34

## DEC14

**How are P2 fish ZJ3 and ZJ4 related?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN43268712; SAMN43268713

uncertain, leaning first-degree; cohort_effect separate

**Rationale**  
KING 0.18-0.20 under every setting, IBS0 a quarter of background; both have DNA quality concerns that can raise KING

**Evidence**  
pairs.tsv; kinship/pairs_stats.tsv; calls.md "Kinship calibration"  
Policy 41, 34

## DEC15

**How are the four weaker kinship leads related?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN53911167; SAMN53911169; SAMN53911146; SAMN53911159; SAMN43268700; SAMN53911161; SAMN42898516; SAMN43268679

QZ_17/QZ_19 and CZ_16/QZ_09 more distant relative (second degree), XM1/QZ_11 more distant relative (third degree at most), WA1/DS24 uncertain leaning weaker; all record, costing no samples

**Rationale**  
KING 0.06-0.12 with k0 well above the near-zero first-degree expectation; WA1/DS24 has too few joint sites

**Evidence**  
pairs.tsv; kinship/pairs_stats.tsv; calls.md "Kinship calibration"  
Policy 41

## DEC16

**What is the origin of the P6 Weizhou Island specimen?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN17188822

wild (possible)

**Rationale**  
Collected at an island locality with a field voucher, but P6 gives no capture statement and the authors are an aquaculture-breeding laboratory

**Evidence**  
P6; calls.md "Weizhou Island specimen"  
Policy 19

## DEC17

**Where were the P1 Quanzhou fish collected?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN53911151-SAMN53911171

location China only, conflict explained in location_notes

**Rationale**  
P1 writes "Quanzhou, Guangdong" and the records say Guangdong, but Quanzhou is a Fujian city; only the country is common

**Evidence**  
P1; P9; congen-metadata biosamples.tsv  
Policy 9

## DEC19

**Which biological populations are supported?**

Other · Settled by an agent · 2026-12-21 · Affects species

One population, South China coast, for all genetically ordinary A. latus samples; the divergent ZJ_ fish and ZH_01 unassigned

**Rationale**  
No genetic structure across Guangxi to Fujian (P2 Fst about zero; report PCA axes about 1.1% each); P8 reports weak east-west structure that cannot be resolved here

**Evidence**  
P2; P8; P9; pca/pca_axes.tsv; populations.tsv  
Policy 42

## DEC23

**Does the individual excess of A. latus-allele reads in ZJ_13 make its current genotypes unreliable?**

Other · Settled by an agent · 2026-12-23 · Affects SAMN53911205

Pass with concern: reads carrying A. latus alleles make about a third of raw heterozygous calls and survive depth and GQ filters; allele-balance filtering removes the excess; check a read-level contamination estimate against the other ZJ_ fish

**Rationale**  
736 heterozygotes at leave-one-out lineage-diagnostic sites (other ZJ_ 84-373) with ALT fraction 0.858 on all 24 chromosomes, A. latus-allele read share 0.0031 (ZJ_ median 0.0010); raw, GQ20 and DP8 heterozygosity 1.4-1.5 times the group and raw KING row displaced, but filtered heterozygosity and KING ordinary; raw distortion near that of WA3 ([DEC8](#dec8)) without its filtered excess, so neither fail nor a note alone

**Evidence**  
investigations/zj_shared_vs_individual.py; kinship/samples_stats.tsv; kinship/pairs_stats.tsv; calls.md "ZJ_ group: DNA quality under POLICY 56"  
Policy 23, 56

## DEC24

**Can one copy be retained using only the provenance shared by WA10 and XM3?**

Relatedness · Settled by Tim (human) · 2026-12-23 · Affects SAMN42898525; SAMN43268702

Yes. Retain WA10 for regional use only, omit both sets of coordinates and preserve both site labels in location_notes. This exception applies only to this pair.

**Rationale**  
Both records support a wild fish from the same Fujian coastal area in October 2022. The exact site and day are unresolved.

**Evidence**  
pairs.tsv; P2 Table 1 and §2.1; P3 §2.2; BioSample records; calls.md "Same-genome pairs"  
Policy 13, 22, 51

<details>
<summary>Earlier decisions · DEC21</summary>

**DEC21** · 2026-12-21 · agent  
interim: no; records conflict and both are dropped as in DEC12

</details>

## DEC25

**WA10 and XM3 are one genome under two site labels: can either record be kept?**

Relatedness · Settled by Tim (human) · 2026-12-23 · Affects SAMN42898525; SAMN43268702

Keep SAMN42898525 (WA10) and exclude SAMN43268702 (XM3) as its duplicate. The records are compatible only at the regional resolution accepted in [DEC24](#dec24).

**Rationale**  
One genome. WA10 has higher depth (8.10× versus 7.41×). Neither site label is preferred.

**Evidence**  
pairs.tsv; P2 Table 1 and §2.1; P3 §2.2; BioSample records; calls.md "Same-genome pairs"; [DEC24](#dec24)  
Policy 13, 22, 51

<details>
<summary>Earlier decisions · DEC12</summary>

**DEC12** · 2026-12-21 · agent  
same genome; records conflict (P2 sampled Wuyu Island and Xiamen as distinct ten-fish sites, so a label mix-up is likelier and neither label can be trusted); drop both

</details>

## DEC27

**Does the default cohort need reviewed changes?**

Other · Settled by an agent · 2026-12-23 · Affects SAMN43268712; SAMN43268713; SAMN53911167; SAMN53911169; SAMN53911146; SAMN53911159; SAMN43268700; SAMN53911161; SAMN42898516; SAMN43268679; SAMN42898525; SAMN43268702

Select all 115 candidates by default, including WA10. No manual subset adjustment.

**Rationale**  
WA10 passes after [DEC25](#dec25). Its only recorded pair is with XM3, which is excluded as a duplicate.

**Evidence**  
unrelated.tsv; pairs.tsv; [DEC25](#dec25); calls.md "Default cohort"  
Policy 41, 14, 43

<details>
<summary>Earlier decisions · DEC20</summary>

**DEC20** · 2026-12-21 · agent  
No selection changes: 114 of 114 candidates; no extended family over-sampled; separate links only between excluded samples

</details>

## DEC3

**Which paper generated the survey run of PRJNA647536?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMN15589920

P4 (Lu et al. 2022), link sample_match

**Rationale**  
Data statement names umbrella PRJEB40702, which does not contain PRJNA647536; isolate, library, run volumes and the Hi-C run base count tie the run to the P4 genome fish

**Evidence**  
P4; P5; D1; D2; D4; bioprojects.tsv  
Policy 2

## DEC26

**What are the origin and coordinates of the P2 and P3 fish?**

Metadata · Settled by an agent · 2026-12-23 · Affects PRJNA1149977; PRJNA1141615

Wild by paper. Use P2 Table 1 coordinates by site code except for WA10 and XM3, which share only Xiamen–Wuyu coastal provenance and have no coordinates.

**Rationale**  
Tim resolved the competing site labels for one genome at regional resolution only. Other site assignments stand.

**Evidence**  
P2; P3; samples.tsv; [DEC24](#dec24); [DEC25](#dec25)  
Policy 19, 9

<details>
<summary>Earlier decisions · DEC18</summary>

**DEC18** · 2026-12-21 · agent  
wild (paper); site coordinates from P2 Table 1 by site code

</details>
