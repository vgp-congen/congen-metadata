# *Panthera onca* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

**18 current decisions** · 2 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC11](#dec11) | Sample type | Which of father bPon249 (wild-born, Corumba Pantanal) and son bPon264 (born in the reintroduced Ibera population) should represent this parent-offspring pair in the default cohort? | open |
| [DEC4](#dec4) | Other | Where was BS21 (San Diego Zoo Frozen Zoo KB17055, "MDAZ" in P4) born? | open |
| [DEC15](#dec15) | Data type | Which data type are the bPon309 sheet runs? | settled |
| [DEC13](#dec13) | Sample type | Which of the 18 P3 genomes are wild-born? | settled |
| [DEC19](#dec19) | QC or identity | What is the origin of the three museum skins, and are their current genotypes usable for ordinary population genomics now that pipeline reviewer calls no longer set QC (POLICY 56)? | settled |
| [DEC1](#dec1) | Relatedness | How do kinship statistics separate relationship classes in this cohort? | settled |
| [DEC5](#dec5) | Other | Are the current mate-pair genotypes of bPon309 usable for ordinary population genomics? | settled |
| [DEC6](#dec6) | Other | Does the homozygote other-read pattern of bPon237 make its genotypes unreliable? | settled |
| [DEC7](#dec7) | Other | Does the low mapping rate of bPon249 (57%) make its genotypes unreliable? | settled |
| [DEC8](#dec8) | Relatedness | Are bPon048 and bPon052 (Morro do Diabo) first-degree relatives? | settled |
| [DEC9](#dec9) | Relatedness | How are the documented P3 pedigree links recorded? | settled |
| [DEC10](#dec10) | Relatedness | Are Tango and bPon261 related? | settled |
| [DEC12](#dec12) | Other | What is the origin of the ten HiSeq X genomes? | settled |
| [DEC14](#dec14) | Other | What is the origin of zoo animals Tango and Cocoy? | settled |
| [DEC16](#dec16) | Other | Is Tango (ToLID mPanOnc1 in its record) the mapped assembly's specimen? | settled |
| [DEC17](#dec17) | Other | Which biological populations can be assigned? | settled |
| [DEC2](#dec2) | Metadata | Which paper generated the ten HiSeq X genomes in PRJNA348348? | settled |
| [DEC3](#dec3) | Metadata | Which paper generated the BS21 run SRR14572000? | settled |

## DEC11

**Which of father bPon249 (wild-born, Corumba Pantanal) and son bPon264 (born in the reintroduced Ibera population) should represent this parent-offspring pair in the default cohort?**

Sample type · Open by an agent · 2026-12-21 · Affects SAMN45989857; SAMN45989871

interim: keep bPon264 by the deterministic tie-break (higher depth); a reviewer may prefer bPon249 as the natural-population animal (selection.tsv include with a settled POLICY 41 decision)

**Rationale**  
provenance-based preference goes beyond the SPEC 7.5 tie-break; left to Tim

**Evidence**  
P3 Figure S2; P3 Table S2; records; qc_report.tsv  
Policy 41, 14

## DEC4

**Where was BS21 (San Diego Zoo Frozen Zoo KB17055, "MDAZ" in P4) born?**

Other · Open by an agent · 2026-12-21 · Affects SAMN07678103

interim: captive (possible), origin unknown note; no location. Revisit with P2, which may document MDAZ as a wild jaguar from the Mexico-Arizona borderlands

**Rationale**  
zoo accession and Zoonomia "captive" against a second-hand, inconsistent Mexico label contradicted by its own genetics

**Evidence**  
P6 Supplementary Tables 1 and 3; P6 Fig. 2; P4 Table S2, Methods, Results; record  
Policy 19, 54

## DEC15

**Which data type are the bPon309 sheet runs?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN05907657

WGS: mate pair; both sheet runs are 3-kb and 8-kb mate-pair libraries; the 180-bp library is not on the sheet

**Rationale**  
paper methods and ENA design

**Evidence**  
P1 Materials and Methods; P1 table S1; D1  
Policy 11

## DEC13

**Which of the 18 P3 genomes are wild-born?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMN45989854-SAMN45989871

11 wild (175, 225, 237, 249, 250, 251, 252, 254, 256, 258, 264); 7 captive (255, 257, 259-263) with kind notes; 264 wild with reintroduced-population note

**Rationale**  
P3 count of 11 wild-born and 7 captive-bred matches Table S2 labels; record birth locations

**Evidence**  
P3 Methods; P3 Table S2; P3 Figure S2; records  
Policy 19, 20, 54

## DEC19

**What is the origin of the three museum skins, and are their current genotypes usable for ordinary population genomics now that pipeline reviewer calls no longer set QC (POLICY 56)?**

QC or identity · Settled by an agent · 2026-12-23 · Affects SAMN41100036; SAMN41100040; SAMN41100041

Origin unchanged from [DEC18](#dec18): wild (paper). QC: fail by judgement for each of SAMN41100036 (PO05), SAMN41100040 (PO09) and SAMN41100041 (PO15): widespread excess of sample-private heterozygous calls, directionally biased (C&gt;T/G&gt;A in all three, plus C&gt;A/G&gt;T in PO05 and PO15), on all 18 autosomes; replaces the former reviewer-dependent criterion-3 failure

**Rationale**  
compelling genetic evidence of widespread material distortion (POLICY 23): 48-72% of DP&gt;=10 heterozygotes private against about 4-5% in modern samples, private C&gt;T:T&gt;C 11-15 against 0.7-2.4, filtered F -0.85 to -1.17; independent of age, provenance and PCA position; class-symmetric alternatives (ancestry, mixture, reference) and low depth excluded; Fable independent review agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/substitutions.tsv; kinship/chromosome_stats.tsv; kinship/pairs_stats.tsv; kinship/hom_bins.tsv; investigations/skin_private_classes.py; qc_report.tsv; reviews.json; P4 Methods; P4 Table S2  
Policy 19, 23, 47, 56

<details>
<summary>Earlier decisions · DEC18</summary>

**DEC18** · 2026-12-21 · agent  
wild (paper); QC fail by rule criterion 3 (REV1 PCA fail plus accepted missingness and heterozygosity flags)

</details>

## DEC1

**How do kinship statistics separate relationship classes in this cohort?**

Relatedness · Settled by an agent · 2026-12-21 · Affects species

Filtered KING and IBS0 on the 18-autosome panel resolve first-degree pairs well: nine documented parent-offspring pairs have 2-10 opposite homozygotes in 58-80k joint sites (IBS0 &lt;= 0.0001) and KING 0.23-0.25 (0.08 where the parent is inbred); documented full siblings KING 0.149, IBS0 0.0078; documented second-degree pairs KING 0.11-0.14, IBS0 0.009-0.011; undocumented modern pairs median KING -0.159, IBS0 0.0316. Low-diversity animals (BS21, Tango, bPon261, bPon237, bPon395) have shifted negative KING rows; museum skins are unreliable (low depth, excess heterozygotes).

**Rationale**  
pedigree-calibrated kinship

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; P3 Figure S2  
Policy 25, 34

## DEC5

**Are the current mate-pair genotypes of bPon309 usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN05907657

Pass with concern: excess heterozygotes with allele-imbalanced, transversion-rich private calls across all autosomes; next check genotypes from the 180-bp PE library SRR4444360

**Rationale**  
substantial corroborated departure from depth-matched peers, cause unresolved, lone mate-pair library

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; kinship/substitutions.tsv; kinship/qc_comparisons.tsv  
Policy 23, 47, 11

## DEC6

**Does the homozygote other-read pattern of bPon237 make its genotypes unreliable?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN45989856

Pass with notes (DNA quality note): trace other-allele reads rising with allele frequency (about 1% of reads or less); heterozygote calls not inflated

**Rationale**  
small bounded effect; low heterozygosity on most autosomes fits an isolated population

**Evidence**  
kinship/hom_bins.tsv; kinship/samples_stats.tsv; kinship/chromosome_stats.tsv  
Policy 23, 39, 47

## DEC7

**Does the low mapping rate of bPon249 (57%) make its genotypes unreliable?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN45989857

Pass; keep the reviewers' mapping flag as a flag note

**Rationale**  
mapped-read genotypes are Mendelian-consistent with both documented offspring; diagnostics ordinary for 10.7x

**Evidence**  
qc_report.tsv; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; reviews.json  
Policy 23, 32

## DEC8

**Are bPon048 and bPon052 (Morro do Diabo) first-degree relatives?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN29795430; SAMN29795431

close relative (likely parent and offspring), cohort_effect separate

**Rationale**  
parent-offspring-level opposite homozygote count, stable across settings

**Evidence**  
kinship/pairs_stats.tsv; kinship.html; P3 Table S1  
Policy 41, 25

## DEC9

**How are the documented P3 pedigree links recorded?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN45989854; SAMN45989857; SAMN45989858; SAMN45989860; SAMN45989861; SAMN45989862; SAMN45989865; SAMN45989867; SAMN45989868; SAMN45989869; SAMN45989870; SAMN45989871

Parent-offspring and full-sibling links are close relative (separate); half-sibling, grandparent and half-aunt links are more distant relative (record); all genetically consistent

**Rationale**  
P3 Figure S2 confirmed by kinship

**Evidence**  
P3 Figure S2; kinship/known_pairs.tsv; kinship/pairs_stats.tsv  
Policy 41, 25

## DEC10

**Are Tango and bPon261 related?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMEA117749119; SAMN45989868

close relative (first-degree, most likely full siblings), separate; different sexes, not the same animal

**Rationale**  
kinship

**Evidence**  
kinship/pairs_stats.tsv; records  
Policy 41, 25

## DEC12

**What is the origin of the ten HiSeq X genomes?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN29795429-SAMN29795438

wild (paper)

**Rationale**  
P3 Table S1 field localities and coordinates of animals of known origin; P2 free-ranging; P1 wild-caught for 342 and 404

**Evidence**  
P3 Table S1; P3 Methods; P4 Table S2; P1 table S27; D4  
Policy 19

## DEC14

**What is the origin of zoo animals Tango and Cocoy?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA117749119; SAMN14122073

captive (possible) with origin unknown note; Tango also flag: DNA from cultured cells (primary culture, not a long-term cell line)

**Rationale**  
zoo animals with birthplace unrecorded

**Evidence**  
P5 Methods; D2; records  
Policy 19, 54, 29

## DEC16

**Is Tango (ToLID mPanOnc1 in its record) the mapped assembly's specimen?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA117749119

No: the assembly was built from SAMN44524170 (a young male from Para, Brazil, also labelled mPanOnc1); Tango is a different animal with an ordinary homozygous-ALT rate; no genome sample note

**Rationale**  
different BioSample, place and source; genotypes

**Evidence**  
D3; reference_biosample.tsv; P5; kinship/samples_stats.tsv  
Policy 38, 51

## DEC17

**Which biological populations can be assigned?**

Other · Settled by an agent · 2026-12-21 · Affects species

South America (wild South American animals plus captive-born bPon255 and bPon257) and Central America (museum skins PO05, PO15); zoo and mixed-origin captive animals unassigned

**Rationale**  
P4 published Central/South split; continuous South American gradient in our PCA and P3

**Evidence**  
P4 Results; P3 Results; pca/pca.tsv  
Policy 42

## DEC2

**Which paper generated the ten HiSeq X genomes in PRJNA348348?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMN29795429-SAMN29795438

P2 (Lorenzana et al. 2022), link sample_match; P2 not obtained

**Rationale**  
third-party attribution of each run plus group, project, method and timing

**Evidence**  
P4 Table S2; P4 Methods; D4; runs.tsv; P3 Methods  
Policy 2

## DEC3

**Which paper generated the BS21 run SRR14572000?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMN07678103

P6 (Zoonomia Consortium 2020), link sample_match

**Rationale**  
BioSample listed in P6 Supplementary Table 1; DISCOVAR 2x250 method matches the run

**Evidence**  
P6 Supplementary Table 1; P6 Main text; D1  
Policy 2
