# *Arvicola amphibius* · Review decisions

Prepared by AI review agents on 2026-12-24 · **Reviewed by Tim on 2026-12-24** · [Summary](README.md)

**14 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC1](#dec1) | Duplicates | How do filtered KING, IBS0 and k0 behave here, and what separates duplicates, first-degree, weaker and unrelated pairs? | settled |
| [DEC16](#dec16) | Duplicates | Are the 14 same-label BioSamples of PRJEB86998 and PRJEB94947 the same animals, and which copy is kept? | settled |
| [DEC3](#dec3) | Data type | What library type are the three sheet runs of the genome individual, and does it fail QC by rule? | settled |
| [DEC4](#dec4) | Sample type | What are the origin and provenance of the ten Aberdeen animals? | settled |
| [DEC5](#dec5) | Sample type | What is the origin of the Wildwood Trust animals WW_M, WW_F and the genome individual mArvAmp1? | settled |
| [DEC15](#dec15) | Sample type | Do the weaker Aberdeen ties around AV1838, AV1844 and AV1849 require pruning or thinning of an extended family? | settled |
| [DEC17](#dec17) | Sample type | Were DG_Ash and DG_IOG wild-born (caught at Ashford and Isle of Grain, Kent) or bred at Coombeshead from stock of those places? | settled |
| [DEC7](#dec7) | Relatedness | How are AV1845, AV1846 and AV1848 related? | settled |
| [DEC9](#dec9) | Relatedness | How are WW_F and the genome individual related? | settled |
| [DEC10](#dec10) | Other | Are the genome individual's current genotypes usable given filtered F -0.41, missingness 0.16 and low median genotype depth? | settled |
| [DEC11](#dec11) | Other | Which panel and reference sex apply, given the genome note calls mArvAmp1 male and its BioSample says female? | settled |
| [DEC18](#dec18) | Other | Which biological populations do the animals form? | settled |
| [DEC19](#dec19) | Other | Are AV1853's current genotypes usable given excess other-allele reads at its homozygous calls? | settled |
| [DEC12](#dec12) | Metadata | Which papers generated the sheet runs? | settled |

## DEC1

**How do filtered KING, IBS0 and k0 behave here, and what separates duplicates, first-degree, weaker and unrelated pairs?**

Duplicates · Settled by an agent · 2026-12-21 · Affects species

Two deeply separated groups: Aberdeen (10 animals) against the English captive stocks (5), between-group filtered KING -1.5 to -2.0. Within Aberdeen (Aberdeen-only allele frequencies, 45 pairs) median KING -0.031, IBS0 0.0245, k0 1.05, IQR KING -0.099 to 0.031; first-degree pairs at KING 0.16-0.21 with k0 0.24-0.39 and heterozygote concordance 0.52-0.55; second-degree ties at KING 0.09-0.14 with k0 0.44-0.60. Within England no calibration beyond the raw values: five genomes from at least three stocks (DG_Ash -0.5 to -0.65 to the rest). The 14 duplicate pairs sit apart at KING 0.4993-0.4999 with 0-1 opposite homozygotes. No whole-row shifts; the genome individual has almost no homozygous-ALT calls, which raises its KING-robust against others

**Rationale**  
group-wise baselines on the filtered primary panel; ranks stable at dp6_gq20, dp10_gq20 and on transversions

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/comparison_groups.tsv; Aberdeen --background run (calls.md, Kinship calibration)  
Policy 25, 34, 41

## DEC16

**Are the 14 same-label BioSamples of PRJEB86998 and PRJEB94947 the same animals, and which copy is kept?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMEA117818188; SAMEA117818189; SAMEA117818190; SAMEA117818191; SAMEA117818192; SAMEA117818193; SAMEA117818194; SAMEA117818195; SAMEA117818196; SAMEA117818197; SAMEA117818198; SAMEA117818199; SAMEA117818200; SAMEA117818201; SAMEA118840307; SAMEA118840308; SAMEA118840309; SAMEA118840310; SAMEA118840311; SAMEA118840312; SAMEA118840313; SAMEA118840314; SAMEA118840315; SAMEA118840316; SAMEA118840317; SAMEA118840318; SAMEA118840319; SAMEA118840320

Same genome, same animal and same sequencing data for all 14 pairs (records match); keep the PRJEB86998 copy (SAMEA117818188-SAMEA117818201, higher mean depth in every pair); the PRJEB94947 copies fail as duplicates. Origin text on the PRJEB94947 records is reused for the kept copies with attribution

**Rationale**  
identical titles, shared sample numbers in submitted file names, read counts within 0.7%, KING 0.4993-0.4999 with 0-1 opposite homozygotes; independent reviewer agreed; restated to name every sample of each pair explicitly

**Evidence**  
biosamples.tsv; D3; D4; D5; kinship/pairs_stats.tsv; REV1; REV2; calls.md (Duplicates)  
Policy 13, 22, 34

<details>
<summary>Earlier decisions · DEC2</summary>

**DEC2** · 2026-12-21 · agent  
Same genome, same animal and same sequencing data for all 14 pairs (records match); keep the PRJEB86998 copy (SAMEA117818188-SAMEA117818201, higher mean depth in every pair); the PRJEB94947 copies fail as duplicates. Origin text on the PRJEB94947 records is reused for the kept copies with attribution

</details>

## DEC3

**What library type are the three sheet runs of the genome individual, and does it fail QC by rule?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMEA994740

WGS: 10x, data_basis paper: P1 Table 1 lists all three experiments among the 10X Genomics Illumina data; ENA says Chromium genome for two runs and gives no protocol for ERR3133889. Under the 10x exception REV2's manual fail (missingness against depth) and the accepted het_f flags of REV1 and REV2 are not counted, so criterion 3 is not met and the sample passes by rule; the uncounted proposals are listed in qc_evidence

**Rationale**  
paper lists the exact experiment ranges; ENA protocol consistent; independent reviewer agreed

**Evidence**  
P1; D1; D2; reviews.json; calls.md (Data type)  
Policy 11, 32, 54

## DEC4

**What are the origin and provenance of the ten Aberdeen animals?**

Sample type · Settled by an agent · 2026-12-21 · Affects Aberdeen wild-caught voles (CRAM copies); Aberdeen wild-caught voles (FASTQ copies)

wild, type_basis record: "Wild caught, Aberdeen Scotland" on each PRJEB94947 record, applied to the PRJEB86998 copy of the same animal; location United Kingdom: Scotland, Aberdeen, basis record, no coordinates

**Rationale**  
direct record statement; same-animal records count for both copies

**Evidence**  
biosamples.tsv collection site; [DEC2](#dec2); calls.md (Sample type)  
Policy 19, 9

## DEC5

**What is the origin of the Wildwood Trust animals WW_M, WW_F and the genome individual mArvAmp1?**

Sample type · Settled by an agent · 2026-12-21 · Affects Wildwood captive breeding voles (CRAM copies); Wildwood captive breeding voles (FASTQ copies); SAMEA994740

captive (possible), type_basis judgement, notes captive breeding programme and origin unknown: may be wild-born or captive-bred; no provenance (facility only). Captive birth is favoured (sampled from a captive breeding population); wild birth stays credible because Wildwood takes in wild voles through mitigation and P2 suggests its captive voles were obtained or bred from East of England stock. Not default-cohort candidates. The independent reviewer read captive (record) under POLICY 49

**Rationale**  
breeding facility with documented wild intake; birthplaces unrecorded

**Evidence**  
biosamples.tsv collection site; P1 Methods; P2 Introduction and Discussion; calls.md (Sample type)  
Policy 19, 49, 54, 9

## DEC15

**Do the weaker Aberdeen ties around AV1838, AV1844 and AV1849 require pruning or thinning of an extended family?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMEA117818189; SAMEA117818191; SAMEA117818193; SAMEA117818195; SAMEA117818199; SAMEA117818200

No. AV1849-AV1844 and the four AV1838 pairs are more distant relatives (record); AV1845-AV1844 and AV1848-AV1844 uncertain, leaning weaker (record). After first-degree pruning the remaining links form a chain of second-degree ties, not one heavily over-sampled sibship; the selected Aberdeen animals (7 after [DEC14](#dec14) left AV1853 out) are pruned for close relatives only and some remain related

**Rationale**  
POLICY 41: weaker ties cost no samples; no over-sampled family beyond the sibship; restated after [DEC14](#dec14) changed the selected count

**Evidence**  
kinship/pairs_stats.tsv; Aberdeen --background run; calls.md (Kinship, Default cohort)  
Policy 41, 14

<details>
<summary>Earlier decisions · DEC8</summary>

**DEC8** · 2026-12-21 · agent  
No. AV1849-AV1844 and the four AV1838 pairs are more distant relatives (record); AV1845-AV1844 and AV1848-AV1844 uncertain, leaning weaker (record). After first-degree pruning the remaining links form a chain of second-degree ties, not one heavily over-sampled sibship; the 8 selected Aberdeen animals are pruned for close relatives only and some remain related

</details>

## DEC17

**Were DG_Ash and DG_IOG wild-born (caught at Ashford and Isle of Grain, Kent) or bred at Coombeshead from stock of those places?**

Sample type · Settled by Tim (human) · 2026-12-23 · Affects Coombeshead captive voles of Kent origin (CRAM copies); Coombeshead captive voles of Kent origin (FASTQ copies)

Classify both DG_Ash and DG_IOG as wild (possible) across both projects. Include the two retained copies. Keep the reported Kent localities and record the Coombeshead holding and possible captive birth.

**Rationale**  
Specific animal origins and the documented transfer of wild voles for mitigation support possible direct capture. The localities could also identify parental stock. Homozygous stretches occur in wild animals too.

**Evidence**  
[R(SAMEA118840310):collection site] and [R(SAMEA118840318):collection site], calls.md (Coombeshead), publication/notes.md, investigations/review_checks.py  
Policy 19, 49, 54, 9

<details>
<summary>Earlier decisions · DEC6</summary>

**DEC6** · 2026-12-21 · agent  
interim: captive (possible), type_basis judgement, notes captive facility and origin unknown: may be wild-born or captive-bred; location United Kingdom: England, Kent, Ashford and United Kingdom: England, Kent, Isle of Grain (record: wild origin of the animal or of its line); not default-cohort candidates. If the submitters confirm wild capture, both become wild with the same places and enter the candidate pool as the only English wild-origin animals (with a possible relationship check against each other: filtered KING -0.60)

</details>

## DEC7

**How are AV1845, AV1846 and AV1848 related?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMEA117818191; SAMEA117818195; SAMEA117818199

close relative (separate) for all three pairs: AV1845-AV1848 high confidence (KING 0.2118, Aberdeen k0 0.24), AV1846-AV1845 and AV1846-AV1848 moderate (KING 0.1773 and 0.1626, k0 0.34 and 0.39, heterozygote concordance 0.548 and 0.538 with a chromosome sharing both haplotypes); a likely sibship of three. One of the three enters the default cohort

**Rationale**  
calibrated within Aberdeen; bilineal sharing favours first degree; stable across depth filters; independent reviewer agreed

**Evidence**  
kinship/pairs_stats.tsv; Aberdeen --background run; investigations/aberdeen_family_by_chromosome.py; REV1; REV2 (king:relative-first on SAMEA117818195); calls.md (Kinship)  
Policy 41, 25, 34

## DEC9

**How are WW_F and the genome individual related?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMEA117818197; SAMEA118840311; SAMEA994740

uncertain, low confidence, cohort_effect record: KING 0.1737 and IBS0 0.0147 are raised partly because the genome individual carries almost no homozygous-ALT calls; no bilineal chromosome; English calibration too thin. Neither is a default-cohort candidate

**Rationale**  
biased statistic and no calibration; consequence nil for the cohort

**Evidence**  
kinship/pairs_stats.tsv; calls.md (Kinship)  
Policy 41, 25

## DEC10

**Are the genome individual's current genotypes usable given filtered F -0.41, missingness 0.16 and low median genotype depth?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA994740

pass with notes (DNA quality note): its heterozygote count matches the other Wildwood animals and the missing calls fall at homozygous sites, so the low F reflects missingness in the 10x library, not excess heterozygotes; allele balance, homozygote purity and substitution spectrum ordinary; uniform across all 17 autosomes

**Rationale**  
departure explained by missingness pattern; no corroborating distortion; independent reviewer agreed

**Evidence**  
kinship/filters.md; kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; calls.md (DNA quality)  
Policy 23, 39, 11

## DEC11

**Which panel and reference sex apply, given the genome note calls mArvAmp1 male and its BioSample says female?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA994740

Autosomal panel of the 17 autosomes in P1 Table 2; X (LR862387.1) separate; no Y in the assembly. Reference sex female in panel.json: X depth 0.93 of autosomal in the reference sample, like the recorded female (1.00) and unlike the recorded males (0.48-0.50); the conflict is flagged in attention. Seven Aberdeen animals have male-like and three female-like X depth (calls.md); no sex.tsv written

**Rationale**  
cohort X dosage agrees with the BioSample and contradicts the paper

**Evidence**  
P1 Table 2; reference_biosample.tsv; kinship/chromosome_stats.tsv; calls.md (Panel and sex)  
Policy 25, 44

## DEC18

**Which biological populations do the animals form?**

Other · Settled by Tim (human) · 2026-12-23 · Affects SAMEA117818188-SAMEA117818201; SAMEA994740

Scotland (Aberdeen) and England (south-east). Preserve membership. Seven Scottish and two English animals in the default cohort.

**Rationale**  
The PCA split is robust. Facility holdings do not establish captive birth. Internal structure and uncertain sampling limit inference about England.

**Evidence**  
pca/pca.tsv, kinship/pairs_stats.tsv, [DEC17](#dec17), calls.md (Populations)  
Policy 42

<details>
<summary>Earlier decisions · DEC13</summary>

**DEC13** · 2026-12-21 · agent  
Two: Scotland (Aberdeen) for the ten Aberdeen animals and England (south-east captive stocks) for the five English genomes, matching the published Scottish and English/Welsh lineages; strong substructure within England (DG_Ash) noted. Retained copies listed

</details>

## DEC19

**Are AV1853's current genotypes usable given excess other-allele reads at its homozygous calls?**

Other · Settled by Tim (human) · 2026-12-23 · Affects SAMEA117818190; SAMEA118840312

Retain pass with concern for AV1853. Withhold it from the default cohort. The resubmission still fails as a duplicate.

**Rationale**  
Excess reads at DG_IOG markers on 16 of 17 autosomes and matching flow cell and lane support a possible mixture. Filtering removes the most skewed calls but heterozygosity remains elevated. Mechanism and fraction unresolved.

**Evidence**  
investigations/review_checks.py, investigations/headers.tsv, kinship/samples_stats.tsv, calls.md (AV1853)  
Policy 23, 39

<details>
<summary>Earlier decisions · DEC14</summary>

**DEC14** · 2026-12-21 · agent  
pass with concern (flag: DNA quality concern): genome-wide stray reads at homozygous calls, about three times the Aberdeen peers and directional (alleles otherwise seen only in the English animals; Aberdeen-only alleles ordinary), with an excess of allele-imbalanced heterozygotes at those sites, the highest Aberdeen heterozygosity and ab_shift; not English ancestry (central-balance heterozygotes ordinary), not a lane effect (only this library), not regional. Not a failure: small effect, standard allele-balance filters remove most of it, kinship row ordinary. Left out of the default cohort; next check a BAM contamination estimate or heterozygosity without imbalanced heterozygotes

</details>

## DEC12

**Which papers generated the sheet runs?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJEB22206

PRJEB22206: P1 by data_availability (Table 1 lists the exact experiment ranges). PRJEB86998 and PRJEB94947: none found after repeated searches; neither project calls itself unpublished

**Rationale**  
data statement for P1; no candidate found for the resequencing

**Evidence**  
P1; D1; D2; D5; search/arvicola-amphibius; bioprojects.tsv searched  
Policy 2
