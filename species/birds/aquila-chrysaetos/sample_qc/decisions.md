# *Aquila chrysaetos* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Reviewed by Tim on 2026-12-23** · [Summary](README.md)

**11 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC2](#dec2) | Data type | Is the sheet run ERR3316068 whole-genome 10x linked reads? | settled |
| [DEC8](#dec8) | QC or identity | Is GR44's high F (filtered 0.33) a DNA quality problem? | settled |
| [DEC13](#dec13) | QC or identity | Do the filter and BAM checks change L11’s DNA quality assessment? | settled |
| [DEC3](#dec3) | Other | Are the current genotypes of the reference individual usable for ordinary population genomics? | settled |
| [DEC4](#dec4) | Other | How should filtered KING and IBS0 be read in this cohort? | settled |
| [DEC5](#dec5) | Relatedness | How are C17 and the reference individual related, and does it affect selection? | settled |
| [DEC9](#dec9) | Other | What is the origin of the 18 birds? | settled |
| [DEC11](#dec11) | Relatedness | Under POLICY 41, what cohort effect does the uncertain 060516-01-reference link carry? | settled |
| [DEC12](#dec12) | Other | Which population should L11, the Latvian bird P1 did not analyse, belong to? | settled |
| [DEC1](#dec1) | Metadata | Which paper generated the 17 sheet samples of PRJDB13385, including GR44 and L11 which the paper does not list? | settled |
| [DEC10](#dec10) | Metadata | What locality precision is supported for the DDBJ birds? | settled |

## DEC2

**Is the sheet run ERR3316068 whole-genome 10x linked reads?**

Data type · Settled by an agent · 2026-12-20 · Affects SAMEA994725

Yes: data_type WGS: 10x, so the reviewer reasons about missingness and heterozygosity are not counted (criterion 3 not met)

**Rationale**  
ENA protocol 'Chromium genome' for the run's experiment and the genome note's 10X read-cloud accession list

**Evidence**  
D2; D3; P4:Table 1; P4:Methods; reviews.json  
Policy 11, 32

## DEC8

**Is GR44's high F (filtered 0.33) a DNA quality problem?**

QC or identity · Settled by an agent · 2026-12-20 · Affects SAMD00454455

No: ordinary pass; the deficit is stable across depth and transversion filters, allele-balance and error measures are ordinary, and per-chromosome heterozygosity varies as expected for long runs of homozygosity

**Rationale**  
High homozygosity with ordinary allele-level measures; independent reviewer agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; individuals.het; calls.md (DNA quality)  
Policy 23

## DEC13

**Do the filter and BAM checks change L11’s DNA quality assessment?**

QC or identity · Settled by Tim (human) · 2026-12-23 · Affects SAMD00454457

Retain L11 as pass with notes in Northern Europe. Warn about rare variants, mutation spectra and individual diversity. Withdraw the quantitative mixture bound and the claim that filters remove most of the signal.

**Rationale**  
Residual private-call distortion and overlapping reads despite ordinary overall filtered heterozygosity and stable continental placement.

**Evidence**  
kinship/substitutions.tsv, kinship/samples_stats.tsv, GenomeArk BAMs DRR361060 and DRR361061, investigations/eagle_checks.py, calls.md (L11)  
Policy 23, 39

<details>
<summary>Earlier decisions · DEC7</summary>

**DEC7** · 2026-12-20 · agent  
No: pass with an informational note. Raw calls carry a modest excess of allele-imbalanced private heterozygotes (mostly C&gt;A) and an allele-balance shift of 0.037, but heterozygote counts after standard filters, F, missingness and kinship are ordinary and homozygote other-read rates bound any same-species mixture to a fraction of a percent. Independent reviewer leaned to pass with concern (low-moderate confidence)

</details>

## DEC3

**Are the current genotypes of the reference individual usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-20 · Affects SAMEA994725; SAMD00454450

No: fail by judgement, 'excess allele-imbalanced heterozygous calls (transversion-rich, all autosomes)'; cause unverified (likely the 10x linked-read library)

**Rationale**  
About 30% excess heterozygotes on joint sites against every Scottish bird, transversion-rich and allele-imbalanced private calls, allele-balance shift 0.10, on all autosomes; ancestry is ordinary Scottish; independent reviewer agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/pairs_stats.tsv; kinship/substitutions.tsv; kinship/chromosome_stats.tsv; kinship/hom_bins.tsv; qc_report.tsv; calls.md (Reference individual)  
Policy 23, 11

## DEC4

**How should filtered KING and IBS0 be read in this cohort?**

Other · Settled by an agent · 2026-12-20 · Affects SAMD00454443; SAMD00454450; SAMD00454455; SAMEA994725

Strong population structure (Scotland vs continental; KING-robust strongly negative between groups) and an inbred Scottish background; one clear close pair (SAMD00454450-SAMEA994725); all other leads are background. GR44's row is shifted by its homozygosity and SAMEA994725's row by its genotype errors; every sample has 17 scorable partners

**Rationale**  
Within-group distributions of filtered KING and IBS0 with depth and transversion sensitivity; per-chromosome check of the close pair

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/whole/pairs_stats.tsv; P2:Discussion lines 379-383; P3:Table S3  
Policy 25, 34

## DEC5

**How are C17 and the reference individual related, and does it affect selection?**

Relatedness · Settled by an agent · 2026-12-20 · Affects SAMD00454450; SAMEA994725

close relative (first-degree level; pedigree unresolved), high confidence, cohort_effect separate; not the same genome; outcome not needed because SAMEA994725 fails QC

**Rationale**  
KING 0.20-0.24 and IBS0 0.006-0.007 under every setting against a Scottish background of KING &lt;= -0.014 and IBS0 &gt;= 0.030; independent reviewer agreed

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; calls.md (Kinship)  
Policy 25, 34, 13, 14

## DEC9

**What is the origin of the 18 birds?**

Other · Settled by an agent · 2026-12-20 · Affects species

All wild: the 17 DDBJ birds by their records (birth_location Wild, corroborated by P1 for the 15 in Table S1); the reference bird by P4 (found dead in the wild near Fort Augustus)

**Rationale**  
Direct record statement and paper sampling descriptions; no competing captive or bred origin in any source

**Evidence**  
biosamples.tsv; P2; P3:Table S1; P4:Methods  
Policy 19

## DEC11

**Under POLICY 41, what cohort effect does the uncertain 060516-01-reference link carry?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMD00454443

uncertain, leaning more distant relative, low confidence, cohort_effect record (no longer prefer separate): it is not a likely first-degree tie, so it costs no samples; no effect on the cohort either way, because SAMEA994725 fails QC ([DEC3](#dec3)) and as the genome individual is never a candidate (POLICY 38)

**Rationale**  
Unchanged statistics on the kinship rerun (KING 0.018, IBS0 0.0237, k0 0.61); within an inbred Scottish background 060516-01 has the highest row; no extended family among the passing Scottish birds (060516-01 with SAMD00454450 KING -0.015)

**Evidence**  
kinship/pairs_stats.tsv; pairs.tsv; calls.md (Reassessment)  
Policy 41, 38

<details>
<summary>Earlier decisions · DEC6</summary>

**DEC6** · 2026-12-20 · agent  
uncertain, leaning more distant relative, low confidence, cohort_effect prefer separate; no effect on the subset because SAMEA994725 fails QC

</details>

## DEC12

**Which population should L11, the Latvian bird P1 did not analyse, belong to?**

Other · Settled by an agent · 2026-12-21 · Affects SAMD00454457

Northern Europe with N-62, as an extrapolation from P1's direct assignment of N-62 (previously unassigned); confidence low to moderate; leaving it unassigned is the fallback if a later study places Baltic birds otherwise

**Rationale**  
L11 and N-62 share the leading non-Scottish axis of the report PCA (PC2) and of a continental-only sensitivity PCA (PC1), and N-62 is L11's nearest bird by filtered KING (-0.113 against -0.154 to -0.192 with Central/South birds); against: two birds that also separate from each other, N-62 about as close to Central/South birds, and a Baltic gene-flow hub cited by P1; independent reviewer agreed (moderate)

**Evidence**  
pca/pca.tsv; kinship/pairs_stats.tsv; P2:Results, lines 236-251; P2:Discussion, lines 295-297; P2:Introduction, lines 96-100; populations.tsv; calls.md (Reassessment)  
Policy 42

## DEC1

**Which paper generated the 17 sheet samples of PRJDB13385, including GR44 and L11 which the paper does not list?**

Metadata · Settled by an agent · 2026-12-20 · Affects SAMD00454455; SAMD00454457

P1 (Sato, Humble &amp; Ogden 2023), link data_availability for all 17; GR44 (SAMD00454455) and L11 (SAMD00454457) are inside the stated BioSample range and the same DRA submission but are not described individually by P1

**Rationale**  
Data statement names PRJDB13385 and SAMD00454443-SAMD00454467; Table S1 lists 15 of the 17

**Evidence**  
P2:Data accessibility; P3:Table S1; D1; D4; P5; papers_notes.md  
Policy 2, 12

## DEC10

**What locality precision is supported for the DDBJ birds?**

Metadata · Settled by an agent · 2026-12-20 · Affects PRJDB13385

Country only (from record titles and Table S1); the Swiss isolate prefixes resemble canton codes but no source says so, so no canton is given; N-62's provider conflict leaves Norway unchanged

**Rationale**  
No locality, coordinates or dates in records or paper

**Evidence**  
biosamples.tsv; P3:Table S1; papers_notes.md  
Policy 9
