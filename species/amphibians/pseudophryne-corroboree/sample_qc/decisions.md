# *Pseudophryne corroboree* · Review decisions

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

**12 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC3](#dec3) | Data type | Are the sheet runs individual whole-genome shotgun data despite the SRA selection "Restriction Digest" and the ENA phrase "Pooled sample libraries"? | settled |
| [DEC2](#dec2) | Sample type | What is the sample type of the 20 sheet founders? | settled |
| [DEC1](#dec1) | QC or identity | How should filtered KING and IBS0 be read for these 20 founders (species calibration)? | settled |
| [DEC4](#dec4) | QC or identity | Do the four Manjar founders, which separate on PC1 with negative F, need an other-species, hybrid or genetically divergent flag? | settled |
| [DEC7](#dec7) | QC or identity | Does any founder have a DNA quality problem needing a concern or a failure by judgement? | settled |
| [DEC9](#dec9) | QC or identity | Which chromosomes form the primary kinship and DNA-quality panel, given that no sex-determination system is published? | settled |
| [DEC8](#dec8) | Other | What biological provenance do the founders get? | settled |
| [DEC10](#dec10) | Relatedness | Under the first-degree standard of POLICY 41, which tied founder pairs are likely first-degree (parent-offspring or full siblings)? | settled |
| [DEC11](#dec11) | Relatedness | How is the Manjar tie B40180/B40185 treated in the default cohort under POLICY 41? | settled |
| [DEC12](#dec12) | Other | Is the five-founder family A80091, A80100, A90355, A90359, B00699 heavily over-sampled, needing a reviewed exclusion (POLICY 41)? | settled |
| [DEC13](#dec13) | Other | What are the broadest defensible populations for the 20 founders (POLICY 42)? | settled |
| [DEC14](#dec14) | Relatedness | Do sites polymorphic only because of one sample or group distort kinship or F (POLICY 45)? | settled |

## DEC3

**Are the sheet runs individual whole-genome shotgun data despite the SRA selection "Restriction Digest" and the ENA phrase "Pooled sample libraries"?**

Data type · Settled by an agent · 2026-12-20 · Affects PRJNA1088171

Yes: data_type WGS and pool_seq no for all 20. Methods, BioProject and experiment record all describe whole-genome sequencing at about 10x, depth covers the 8.8 Gb genome, and each run is one frog by library name and Table S1; the selection label is recorded as a conflict in attention.

**Rationale**  
Paper methods outrank the SRA selection field (SPEC 6.3); pooling language describes multiplexing; independent review concurred

**Evidence**  
P1 Methods 2.1, Table S1; D1 SRX23955129 DESIGN_DESCRIPTION; runs.tsv; qc_report.tsv covered_bases; calls.md "Data type and pooling"  
Policy 11, 31

## DEC2

**What is the sample type of the 20 sheet founders?**

Sample type · Settled by an agent · 2026-12-20 · Affects PRJNA1088171

wild (type_basis paper) for all 20, including the two whose site is unknown: P1 describes them as toe clips of 20 wild-caught founding frogs of the captive breeding program, and Table S1 says frogs of unknown location were wild caught. Later holding at Melbourne Zoo or Taronga does not change a wild birth.

**Rationale**  
Source paper names these animals as wild-caught founders; no competing account; independent review concurred

**Evidence**  
P1 Methods 2.1, Table S1; biosamples.tsv birth_location; calls.md "Sample type"  
Policy 19, 30

## DEC1

**How should filtered KING and IBS0 be read for these 20 founders (species calibration)?**

QC or identity · Settled by an agent · 2026-12-20 · Affects SAMN40463416; SAMN40463417; SAMN40463422; SAMN40463424; SAMN40463425; SAMN40463427-SAMN40463432; SAMN40463434; SAMN40463435

Read relationships within population: the main founder cluster (median filtered KING -0.022) shows a clear gap between 0.038 and 0.098; pairs at or above 0.098 with IBS0 at most 0.024 are first- or second-degree relatives, pairs at 0.038 or below are background. Manjar pairs sit near 0 among themselves; between-population pairs are strongly negative and carry no relationship information. No pair approaches identity. No whole-row shift beyond population structure; no sample lacks scorable partners.

**Rationale**  
Within-population baselines, depth and filter sensitivity, chromosome breadth and background re-estimation agree; independent review concurred

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/whole/; kinship/panel.json; [DEC9](#dec9); calls.md "Kinship calibration"; background runs and per-chromosome check in calls.md  
Policy 25, 34

## DEC4

**Do the four Manjar founders, which separate on PC1 with negative F, need an other-species, hybrid or genetically divergent flag?**

QC or identity · Settled by an agent · 2026-12-20 · Affects SAMN40463418; SAMN40463421; SAMN40463431; SAMN40463432

No. Their differentiation (Hudson FST 0.106 against the other founders) is within the published range among P. corroboree founder populations, where Manjar is the most differentiated and most heterozygous (P3); recorded as population structure (populations.tsv). They stay eligible for the default subset.

**Rationale**  
Documented within-species population; divergence not beyond ordinary structure; independent review concurred

**Evidence**  
P3 Results 3.4, Tables 2-3; archive/genomeark/GCA_028390025.1/plink.eigenvec; kinship/samples_stats.tsv; calls.md "Population structure"  
Policy 27, 28

## DEC7

**Does any founder have a DNA quality problem needing a concern or a failure by judgement?**

QC or identity · Settled by an agent · 2026-12-20 · Affects species

No. All 20 pass the fixed criteria (F_MISS 0.087-0.141, depth 11.5-27.2x) and the screen shows ordinary allele balance, homozygote other-allele reads, substitution spectra and transversion sensitivity relative to depth and population; high F in SAMN40463420 and SAMN40463423 and negative F in the Manjar founders follow population structure.

**Rationale**  
Ordinary diagnostics against the full cohort and the main cluster

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/substitutions.tsv; calls.md "DNA quality"  
Policy 23

## DEC9

**Which chromosomes form the primary kinship and DNA-quality panel, given that no sex-determination system is published?**

QC or identity · Settled by an agent · 2026-12-20 · Affects species

Chromosomes 1-7 and 9-12 (nuclear mode). Chromosome 8 (CM051808.1) is analysed separately as provisionally sex-linked (XY): every recorded male shows excess heterozygosity on it and every recorded female a deficit, concentrated at about 50-200 Mb, with no depth difference and no sex difference on any other chromosome.

**Rationale**  
Sex-concordant, regional heterozygosity pattern in all 20 founders; SPEC 7.1 keeps sex chromosomes, including any pseudoautosomal part, out of the primary panel

**Evidence**  
kinship/panel.json; kinship/chromosome_stats.tsv; kinship/sex_pairs.tsv; P2 chromosome table; calls.md "Chromosome panel"  
Policy 25

## DEC8

**What biological provenance do the founders get?**

Other · Settled by an agent · 2026-12-20 · Affects PRJNA1088171

The historical source population from P1 Table S1 (matching the record birth_location) as "Australia: New South Wales, &lt;site&gt;", basis paper, no coordinates (none published); the two of unknown site get "Australia: New South Wales", the region shared by every founder site; holding zoo in location_notes.

**Rationale**  
Table S1 defines the population as the site founders were collected from; Figure S1 places the founder sites in NSW

**Evidence**  
P1 Table S1, Figure S1; biosamples.tsv birth_location, geo_loc_name; calls.md "Provenance"  
Policy 9

## DEC10

**Under the first-degree standard of POLICY 41, which tied founder pairs are likely first-degree (parent-offspring or full siblings)?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN40463416; SAMN40463417; SAMN40463422; SAMN40463424; SAMN40463425; SAMN40463427-SAMN40463430; SAMN40463434; SAMN40463435

Only SAMN40463416/SAMN40463417 (full siblings, high; close relative, separate). SAMN40463422/SAMN40463430 and SAMN40463434/SAMN40463435 (KING 0.158, 0.161) and the five family ties (KING 0.098-0.146) are second degree (more distant relative, record): their heterozygote concordance (0.42-0.47) puts sharing of both alleles at about 0, against 0.26 and 32% IBD2-like windows for the full siblings, and 23-43% of their 50 Mb windows are IBD0-like, so none is parent and offspring. Where KING overlaps first and second degree (the two 0.16 pairs), the evidence favours second degree. None is the same genome; all keep both for QC.

**Rationale**  
Heterozygote sharing and windowed opposite homozygotes calibrated on the cohort full-sibling pair; independent review concurred on every class

**Evidence**  
investigations/first_degree_check.py; kinship/pairs_stats.tsv; pairs.tsv; [DEC1](#dec1); calls.md "Reassessment 2026-12-21"  
Policy 41

<details>
<summary>Earlier decisions · DEC5</summary>

**DEC5** · 2026-12-20 · agent  
Eight pairs are close relatives (cohort_effect separate): SAMN40463416/SAMN40463417 (first degree, likely full siblings, high), SAMN40463434/SAMN40463435 and SAMN40463422/SAMN40463430 (first to second degree, high), and the family cluster SAMN40463424, SAMN40463425, SAMN40463427, SAMN40463428, SAMN40463429 with five second-degree links (moderate). None is the same genome; all keep both for QC.

</details>

## DEC11

**How is the Manjar tie B40180/B40185 treated in the default cohort under POLICY 41?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN40463431; SAMN40463432

More distant relative (second to third degree, moderate), cohort_effect record: the tie costs no sample. No sign of first degree (heterozygote concordance 0.416, no IBD2-like window); KING 0.080 and two thirds of the background opposite-homozygote count against other Manjar pairs, as before.

**Rationale**  
Weaker tie recorded under POLICY 41; independent review concurred (about third degree)

**Evidence**  
pairs.tsv; kinship/pairs_stats.tsv; investigations/first_degree_check.py; [DEC6](#dec6)  
Policy 41

<details>
<summary>Earlier decisions · DEC6</summary>

**DEC6** · 2026-12-20 · agent  
More distant relative (second to third degree, moderate confidence), cohort_effect prefer separate: KING 0.080 and two thirds of the opposite-homozygote count of other Manjar pairs, which sit near 0.

</details>

## DEC12

**Is the five-founder family A80091, A80100, A90355, A90359, B00699 heavily over-sampled, needing a reviewed exclusion (POLICY 41)?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN40463424; SAMN40463425; SAMN40463427; SAMN40463428; SAMN40463429

No; nothing is thinned. The five ties are all second degree and form a chain around a triangle (A80100, A90355, B00699), not a sibship of one parent: the other five pairs, including the two Ogilivies Quarry founders, are at background. The animals come from three recorded sites (Ogilivies Quarry, two founders; Far Dargals; Hell Hole) and one unknown site, so the ties look like background kinship of a small population (P1 reports Ne about 30 and relatedness among founders), which alone is not enough. Thinning would cost Far Dargals (A90355 is its only founder) or the deepest genome (B00699). The minimum alternative, excluding B00699, would remove three ties and no named site (18 rather than 19).

**Rationale**  
POLICY 41 family review; independent review reached the same answer (medium confidence) and named the same minimum alternative

**Evidence**  
pairs.tsv; kinship/pairs_stats.tsv; samples.tsv location; P1 Table S1, Discussion; calls.md "Reassessment 2026-12-21"  
Policy 41

## DEC13

**What are the broadest defensible populations for the 20 founders (POLICY 42)?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN40463416-SAMN40463435

Two: Manjar (4) and Non-Manjar founders (16), with no animal unassigned. The six left unassigned before join the non-Manjar group: 09UJ12 and B40302 sit at the edge of the core cluster and are closer to it than to Manjar (F_ST 0.058 and 0.084 against 0.122 and 0.158); 08UCPB10/11, 09UO05 and 12HH32 lie on separate PC2 and PC4 branches, but each is as far from Manjar as the core is (mean allele difference 0.387-0.394) and nearer the core (0.335-0.343). Their axes are single animals or a sibling pair with high F, and they do not group together (09UO05 vs 12HH32 F_ST 0.230). Kosch et al. split of Cool Plains, Jagumba and Snakey Plains is not adopted: it was assigned to other, egg-collected frogs, and here Jugumba against Snakey Plain is F_ST 0.045.

**Rationale**  
Genetic structure (PCA, Hudson F_ST, mean allele differences) with published views of low differentiation among non-Manjar subpopulations; independent review concurred (low-medium confidence for the four outer founders, the alternative being to leave them unassigned)

**Evidence**  
investigations/group_fst.py; pca/pca.tsv; kinship/pairs_stats.tsv; P1 Discussion; P3 Results 3.4; populations.tsv; calls.md "Reassessment 2026-12-21"  
Policy 42

## DEC14

**Do sites polymorphic only because of one sample or group distort kinship or F (POLICY 45)?**

Relatedness · Settled by an agent · 2026-12-21 · Affects species

No call changes. The joint VCF holds no pools. The four Manjar founders hold 42% of the 19,923 privately polymorphic sites (largest single sample 11%). A run without the 14,366 sites only they make polymorphic moves every non-Manjar pair KING by at most 0.001 and every Manjar pair by at most 0.006 (B40180/B40185 0.080 to 0.084), keeps the order of all related pairs, and makes Manjar-to-other pairs less negative by up to 0.12, still far below any relationship. It raises Manjar filtered F from -0.08 to -0.13 to between 0.01 and 0.06 and lowers the others by about 0.04. Manjar's negative F therefore partly reflects its private variation against pooled frequencies, as [DEC4](#dec4) and [DEC7](#dec7) read it.

**Rationale**  
Sensitivity run with --drop-private-of the four Manjar founders

**Evidence**  
kinship/samples_stats.tsv private_sites; kinship.py --drop-private-of SAMN40463418,SAMN40463421,SAMN40463431,SAMN40463432 (scratch run); calls.md "Reassessment 2026-12-21"  
Policy 45
