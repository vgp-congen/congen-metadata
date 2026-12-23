# *Anser albifrons* · Review decisions

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

**7 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC1](#dec1) | Sample type | What is the origin (sample type) of the ten A. albifrons collected for P1? | settled |
| [DEC2](#dec2) | Sample type | What is the origin (sample type) of the PRJEB20373 Greater White-fronted Goose? | settled |
| [DEC3](#dec3) | QC or identity | How are relationships calibrated in this cohort, and can they be resolved? | settled |
| [DEC7](#dec7) | QC or identity | Which biological populations are supported among the eleven birds? | settled |
| [DEC4](#dec4) | Other | Is the genotype set of SAMEA112262512 (and the milder SAMEA112262510) usable for ordinary population genomics? | settled |
| [DEC5](#dec5) | Relatedness | How are AnAl01F01 and AnAl01M01 related, and what does it mean for the default cohort? | settled |
| [DEC6](#dec6) | Metadata | Which paper generated the PRJEB20373 runs of SAMEA104378305? | settled |

## DEC1

**What is the origin (sample type) of the ten A. albifrons collected for P1?**

Sample type · Settled by an agent · 2026-12-22 · Affects PRJEB35788

wild, type_basis paper, for all ten

**Rationale**  
P1 presents them as dead birds with Dutch field localities and labels its only captive specimen (another species) as "Captive Bird"; no competing origin is documented, and a feral local bird would also be wild

**Evidence**  
P1:Methods; P1:Ethics approval and consent to participate; P1:Table S1; papers_notes.md; independent Fable review (calls.md "Sample type")  
Policy 19, 49

## DEC2

**What is the origin (sample type) of the PRJEB20373 Greater White-fronted Goose?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMEA104378305

wild, type_basis paper

**Rationale**  
P2 says all its samples came from captive birds except Greater White-fronted Goose and Barnacle Goose, and calls these the wild samples; the provider (Müskens collection) gives no origin by itself but does not override that statement

**Evidence**  
P2:Appendix A; P2:Table S1; P3:Additional file 1; D3; independent Fable review (calls.md "Sample type")  
Policy 19, 54

## DEC3

**How are relationships calibrated in this cohort, and can they be resolved?**

QC or identity · Settled by an agent · 2026-12-22 · Affects species

Resolvable for all eleven. One first-degree pair (SAMEA112262509-SAMEA112262514: filtered KING 0.247, IBS0 0.0088); the other 54 pairs form a tight unrelated background (KING -0.031 to -0.001, IBS0 0.030-0.033, k0 0.92-1.02) with no intermediate (second-degree) pairs. No whole-row shift beyond a lower median KING in SAMEA112262512 that follows its heterozygote-count imbalance ([DEC4](#dec4)).

**Rationale**  
eleven samples at 16-27x, one population sample, every pair scorable on 64-84k filtered sites; results stable across dp6, dp10, tv, strict and the whole panel

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/whole/pairs_stats.tsv; kinship/samples_stats.tsv; calls.md "Kinship calibration"  
Policy 25, 34

## DEC7

**Which biological populations are supported among the eleven birds?**

QC or identity · Settled by an agent · 2026-12-22 · Affects species

One unstructured group containing all eleven samples

**Rationale**  
no genetic structure (uniform kinship background, PCA axes each about 11% and driven by single birds); ten birds from the Netherlands and one A. a. albifrons sample of unknown locality that is genetically indistinguishable

**Evidence**  
kinship/pairs_stats.tsv; pca/pca_axes.tsv; pca/pca.tsv; P1:Table S1; P2:Table 1; populations.tsv  
Policy 42

## DEC4

**Is the genotype set of SAMEA112262512 (and the milder SAMEA112262510) usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA112262512; SAMEA112262510

pass with notes for both (DNA quality note on uneven coverage); no concern, no failure

**Rationale**  
coverage rises from about 14-19x on chromosomes 1-7 to 50-63x on microchromosomes; the filtered-panel heterozygote deficit of SAMEA112262512 (het_ratio 0.957) shrinks to about 1% at matched depth, the same as ordinary SAMEA112262517; allele balance, contamination and damage diagnostics ordinary; genome-wide, not one region

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; kinship/qc_comparisons.tsv; investigations/het_by_depth.py; qc_report.tsv percent_properly_paired; independent Fable review (calls.md "DNA quality")  
Policy 23, 47, 50

## DEC5

**How are AnAl01F01 and AnAl01M01 related, and what does it mean for the default cohort?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMEA112262509; SAMEA112262514

close relative (first-degree, most likely full siblings), high confidence; separate in the default cohort; both keep QC pass; different animals

**Rationale**  
KING 0.247 and k0 0.27 far above a tight unrelated background, stable across settings and panels; different Z dosage and 51% discordance exclude one animal; adjacent collection codes at one site (P1 Table S1)

**Evidence**  
kinship/pairs_stats.tsv; kinship/whole/pairs_stats.tsv; kinship/chromosome_stats.tsv; P1:Table S1; reviews.json tool proposals accepted by REV1 and REV2; independent Fable review (calls.md "Kinship")  
Policy 25, 41

## DEC6

**Which paper generated the PRJEB20373 runs of SAMEA104378305?**

Metadata · Settled by an agent · 2026-12-22 · Affects SAMEA104378305

P2 (link bioproject_link); P3 is the same authors' companion analysis whose data statement names PRJEB20373

**Rationale**  
BioProject links P2 and P3 and repeats P2's abstract; P2 first reports generating the 19 genomes; one A. albifrons in the project

**Evidence**  
BP(PRJEB20373); P2:2.1 Sample collection and DNA extraction; P3:Availability of data and materials; D3  
Policy 2
