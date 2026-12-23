# *Chlamydotis macqueenii* · Review decisions

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

**14 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC1](#dec1) | Sample type | What is the sample type of the 30 PRJNA1338100 birds? | settled |
| [DEC2](#dec2) | Sample type | Is SAMN02324157 (BGI_N324) wild, captive or of unknown origin? | settled |
| [DEC3](#dec3) | Sample type | What is the sample type of the two VGP trio parents? | settled |
| [DEC5](#dec5) | QC or identity | How do filtered KING and IBS0 calibrate relationships in this species? | settled |
| [DEC10](#dec10) | QC or identity | Does the high F of G24813 make it a QC concern or leave its kinship unassessable? | settled |
| [DEC11](#dec11) | QC or identity | Should the trio parents carry the genetically divergent flag? | settled |
| [DEC17](#dec17) | QC or identity | Under POLICY 39, is the wide heterozygote allele balance of H4347, P3791 and P3794 a DNA quality note? | settled |
| [DEC4](#dec4) | Relatedness | Do the runs under SAMN39296384 (record: father, male) and SAMN39296385 (record: mother, female) come from the animals their records describe? | settled |
| [DEC12](#dec12) | Other | Which provenance should P3793 carry, given the record province and point conflict? | settled |
| [DEC13](#dec13) | Other | Are the record collection dates of these ten birds correct? | settled |
| [DEC14](#dec14) | Relatedness | Under POLICY 41, is P3744-P3800 likely first-degree? | settled |
| [DEC15](#dec15) | Relatedness | Under POLICY 41, is N12078-N12108 likely first-degree? | settled |
| [DEC16](#dec16) | Other | Under POLICY 41, how do the weaker raised pairs P3752-P3800, P3744-P3752, N12064-P2538 and G24814-G24819 affect the default cohort, and is any extended family heavily over-sampled? | settled |
| [DEC18](#dec18) | Other | Under POLICY 41 and 43, does the default cohort need reviewed changes? | settled |

## DEC1

**What is the sample type of the 30 PRJNA1338100 birds?**

Sample type · Settled by an agent · 2026-12-20 · Affects PRJNA1338100

wild, type_basis paper

**Rationale**  
Each ring number is a row of the paper table. The paper describes trapping wild birds on breeding grounds before any release of captive-bred birds. Records say free living and wild-origin. Independent review agreed (high)

**Evidence**  
P1:Methods; P1:Table S1; biosamples.tsv; calls.md "Sample type"  
Policy 19

## DEC2

**Is SAMN02324157 (BGI_N324) wild, captive or of unknown origin?**

Sample type · Settled by an agent · 2026-12-20 · Affects SAMN02324157

wild, type_basis paper

**Rationale**  
The author dataset description says it was originally wild caught. A private collection and treatment at a falcon hospital are holding details, and no source says it was captive-bred. Independent review agreed (moderate) and would accept the basis record

**Evidence**  
D1 dataset description; D1 sample source; P2:Additional file 2; calls.md "Sample type"  
Policy 19, 12

## DEC3

**What is the sample type of the two VGP trio parents?**

Sample type · Settled by an agent · 2026-12-20 · Affects SAMN39296384; SAMN39296385

captive, type_basis record, note captive breeding programme; provenance empty

**Rationale**  
Both records give birth_location Rawdat Al Faras Houbara Breeding Center and say "bred at" the centre. No founder origin is recorded. Independent review agreed (high)

**Evidence**  
biosamples.tsv; D2 PRJNA1067650; calls.md "Sample type"  
Policy 19, 9

## DEC5

**How do filtered KING and IBS0 calibrate relationships in this species?**

QC or identity · Settled by an agent · 2026-12-20 · Affects species

Calibrate within population. Backgrounds: median KING -0.015 (Eastern Kazakhstan), -0.011 (Mongolia) and about -0.004 (Israel without G24813), IBS0 about 0.027. Two close pairs, four weaker pairs, no duplicates. Inbred G24813 needs k0f and concordance. Trio parents are not calibration peers

**Rationale**  
Within-population distributions, dp6/dp10/transversion stability, primary vs whole panel, F-adjusted k0 for the inbred bird

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/whole/pairs_stats.tsv; kinship/qc_comparisons.tsv; calls.md "Kinship calibration"  
Policy 25, 34

## DEC10

**Does the high F of G24813 make it a QC concern or leave its kinship unassessable?**

QC or identity · Settled by an agent · 2026-12-20 · Affects SAMN52655201

No. Pass, with the informational note "inbred". Kinship is assessable, and it has no close relative

**Rationale**  
Paper ROH 20% explains F. Depth, allele balance and homozygote checks are ordinary. F-adjusted k0f 0.98-1.07 and concordance about 0.30 with Israeli peers. Independent review raised insufficient kinship information as an option, rejected because k0f and concordance remain informative

**Evidence**  
P1:Table S1; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; calls.md "G24813"  
Policy 23, 25, 14

## DEC11

**Should the trio parents carry the genetically divergent flag?**

QC or identity · Settled by an agent · 2026-12-20 · Affects SAMN39296384; SAMN39296385

No flag; they are fitted in the report PCA like other passing samples

**Rationale**  
KING -0.14 to -0.09 with wild birds fits an unsampled or mixed source stock, raised F and reference-haplotype carriage, not divergence beyond population structure. No other taxon is identified. Independent review agreed

**Evidence**  
kinship/pairs_stats.tsv; archive GenomeArk plink.eigenvec; calls.md "Trio parents"  
Policy 27, 28

## DEC17

**Under POLICY 39, is the wide heterozygote allele balance of H4347, P3791 and P3794 a DNA quality note?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMN52655204; SAMN52655213; SAMN52655215

Yes: pass with notes for all three, with a DNA quality note on the broader heterozygote allele balance of the trimmed-read batch; not a concern

**Rationale**  
A finding of the DNA quality review itself ([DEC9](#dec9)), until now only in attention and calls.md. Against the depth-matched Israeli birds (34-36x) the three have ab_mid 0.77-0.83 against 0.87-0.89, and both allele-balance tails and shared and private out-of-range heterozygotes about twice as frequent, while het_ratio (1.006-1.018), filtered F, hom_mixed, vis_homref and ab_shift are ordinary and no partner stands out. Independent review agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/comparison_groups.tsv; kinship/substitutions.tsv; [DEC9](#dec9); calls.md Reassessment  
Policy 23, 39

<details>
<summary>Earlier decisions · DEC9</summary>

**DEC9** · 2026-12-20 · agent  
pass, with no concern note

</details>

## DEC4

**Do the runs under SAMN39296384 (record: father, male) and SAMN39296385 (record: mother, female) come from the animals their records describe?**

Relatedness · Settled by an agent · 2026-12-20 · Affects SAMN39296384; SAMN39296385

No. The SAMN39296384 run is genetically the trio dam (ZW, carries the maternal reference haplotype) and the SAMN39296385 run is the sire (ZZ, carries the reference Z). The records appear interchanged. Accessions and labels are kept, both remain genome sample (trio parent) and captive, and QC and eligibility are unchanged

**Rationale**  
Several independent genetic tests: autosomal hom-ALT against the maternal haplotype assembly (0.27% vs 8.7-8.9%), W and Z hom-ALT, and sex-chromosome depth and heterozygosity. Independent review agreed (high)

**Evidence**  
kinship/chromosome_stats.tsv; QC VCF hom-ALT counts in calls.md "Trio parents"; D4; P4:Supplementary Table 1  
Policy 9, 10

## DEC12

**Which provenance should P3793 carry, given the record province and point conflict?**

Other · Settled by an agent · 2026-12-20 · Affects SAMN52655214

Mongolia with the recorded point 44.8780, 97.0620; province omitted; location_basis judgement

**Rationale**  
The point is specific to the bird and is used in the paper's Mongolian mean. The province is a blanket label for all 14 birds. No single entry error explains the conflict

**Evidence**  
biosamples.tsv; P1:Table S1; P1:Table 1; calls.md "Provenance"  
Policy 9

## DEC13

**Are the record collection dates of these ten birds correct?**

Other · Settled by an agent · 2026-12-20 · Affects SAMN52655189; SAMN52655193; SAMN52655196; SAMN52655198; SAMN52655205; SAMN52655207; SAMN52655208; SAMN52655209; SAMN52655210; SAMN52655212

Probably day/month transposed relative to the paper's table. Noted in attention; no field depends on the date

**Rationale**  
The paper table uses day/month for unambiguous dates. Read that way, these fall in early May, inside the stated breeding-season sampling

**Evidence**  
biosamples.tsv; P1:Table S1; P1:Methods  
Policy 9, 12

## DEC14

**Under POLICY 41, is P3744-P3800 likely first-degree?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN52655206; SAMN52655218

No: more distant relative, second degree favoured, high confidence, record. P3744 enters the default cohort

**Rationale**  
Both are genetic males. On Z they carry opposite homozygotes at background rate in two stretches (1.8-9.1 Mb and 75.1-81.5 Mb; 23 of about 800 joint sites) and none over 9.1-75.1 Mb, and females are hemizygous in those stretches (heterozygosity 0.002-0.003 against 0.19 in males), so they are not pseudoautosomal. Father and son, and full brothers, share a Z by descent along its whole length, so neither fits. On the autosomes 38% of joint sites lie in 5 Mb windows at background opposite-homozygote rate (untied controls 86-94%) and the genome-wide IBS0 is 0.46 of background with an error floor of 0.03, so k0 is about 0.45, against 0.25 for full siblings and 0.5 for second degree; KING 0.131-0.135 at every setting. Independent review agreed (high)

**Evidence**  
investigations/first_degree_check.py; kinship/pairs_stats.tsv; kinship/sex_pairs.tsv; kinship/chromosome_stats.tsv; [DEC5](#dec5); calls.md Reassessment  
Policy 25, 34, 41

<details>
<summary>Earlier decisions · DEC6</summary>

**DEC6** · 2026-12-20 · agent  
close relative (about second degree), high confidence, separate

</details>

## DEC15

**Under POLICY 41, is N12078-N12108 likely first-degree?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN52655191; SAMN52655193

No: more distant relative, second degree favoured, high confidence, record. N12078 enters the default cohort

**Rationale**  
Half of the joint autosomal sites lie in 5 Mb windows at background opposite-homozygote rate (untied controls 86-94%), and the genome-wide IBS0 is 0.57 of background with an error floor of 0.03, so k0 is about 0.5-0.55: parent and offspring would have no such windows and full siblings about a quarter; KING 0.095-0.100 at every setting. Both are genetic females; their hemizygous Z differs at background rate over 55-80 Mb and 11-17 Mb and agrees elsewhere, which excludes mother and daughter (a daughter's Z comes from her father) and fits a paternal link. The W (1 difference in 252 sites) cannot separate full from half sisters. Independent review agreed (high)

**Evidence**  
investigations/first_degree_check.py; kinship/pairs_stats.tsv; kinship/sex_pairs.tsv; [DEC5](#dec5); P1:Table S1; calls.md Reassessment  
Policy 25, 34, 41

<details>
<summary>Earlier decisions · DEC7</summary>

**DEC7** · 2026-12-20 · agent  
close relative (second to third degree), moderate confidence, separate

</details>

## DEC16

**Under POLICY 41, how do the weaker raised pairs P3752-P3800, P3744-P3752, N12064-P2538 and G24814-G24819 affect the default cohort, and is any extended family heavily over-sampled?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN52655189; SAMN52655198; SAMN52655202; SAMN52655203; SAMN52655206; SAMN52655212; SAMN52655218

more distant relative, record, for all four (confidence moderate, moderate, moderate, low for G24814-G24819); third or fourth degree, with raised background relatedness in the small Israeli population the alternative for G24814-G24819. P3744, P3752 and P3800 form one Mongolian family of three (one second-degree pair, two weaker links) among 14 Mongolian birds, which is not heavy over-sampling, so nothing is thinned; the other pairs are isolated

**Rationale**  
Each pair has 11-18% of joint autosomal sites in windows shared by descent (untied controls 1-4%) and KING 0.02-0.04 above the population median, stable at dp6/dp10 and transversions. P3752 is third degree or weaker to both P3744 and P3800 (Z near background). The Eastern Kazakhstan pairs N12078-N12108 and N12064-P2538 share no member. Independent review agreed (no exclusion)

**Evidence**  
investigations/first_degree_check.py; kinship/pairs_stats.tsv; kinship/sex_pairs.tsv; [DEC5](#dec5); calls.md Reassessment  
Policy 25, 34, 41

<details>
<summary>Earlier decisions · DEC8</summary>

**DEC8** · 2026-12-20 · agent  
more distant relative, prefer separate, for all four. Confidence moderate, moderate, moderate and low (G24814-G24819)

</details>

## DEC18

**Under POLICY 41 and 43, does the default cohort need reviewed changes?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN52655191; SAMN52655206

No reviewed changes: the derived set holds all 31 candidates (the 30 PRJNA1338100 birds and the BGI bird) and is pruned for close relatives; it keeps the recorded second-degree pairs P3744-P3800 and N12078-N12108 and the weaker ties of [DEC16](#dec16); no selection entries

**Rationale**  
No likely first-degree pair, same genome or possible duplicate remains ([DEC14](#dec14)-[DEC16](#dec16)); no extended family to thin; no animal reaches filtered F 0.90 (highest wild bird G24813 0.195); the two trio parents stay out as captive and as genome sample (trio parent) under POLICY 38

**Evidence**  
unrelated.tsv; pairs.tsv; kinship/samples_stats.tsv; [DEC14](#dec14); [DEC15](#dec15); [DEC16](#dec16); calls.md Reassessment  
Policy 14, 41, 43
