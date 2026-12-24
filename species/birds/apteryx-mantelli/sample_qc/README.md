# *Apteryx mantelli* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Reviewed by Tim on 2026-12-23** · [Provenance (JSON)](provenance.json)

**15 of 19** samples in the default cohort across 4 populations. **16 of 19** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **19** |  |
| Individual WGS of this species | **19** |  |
| Pass QC | **16** | −3 failed QC |
| Wild or possibly wild | **16** |  |
| Eligible for selection | **15** | −1 withheld (see below) |
| Default cohort | **15** |  |
| Strict subset (also `dna_quality = pass`) | **14** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Northland | 6 | 3 | 3 | 3 | 2 |
| Coromandel | 3 | 3 | 3 | 3 | 3 |
| Eastern | 5 | 5 | 5 | 5 | 5 |
| Taranaki | 5 | 5 | 5 | 4 | 4 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [420 bp](https://www.ncbi.nlm.nih.gov/biosample/SAMEA2554517/) (SAMEA2554517) | Northland | **QC failure** | duplicate of SAMEA2554516 | [DEC2](decisions.md#dec2), [DEC13](decisions.md#dec13) |
| [KW04](https://www.ncbi.nlm.nih.gov/biosample/SAMN20169429/) (SAMN20169429) | Northland | **QC failure** | QC fail: widespread excess of allele-imbalanced heterozygous calls |  |
| [KW05](https://www.ncbi.nlm.nih.gov/biosample/SAMN20169430/) (SAMN20169430) | Northland | **QC failure** | QC fail: widespread excess of allele-imbalanced heterozygous calls |  |
| [KW16](https://www.ncbi.nlm.nih.gov/biosample/SAMN20169439/) (SAMN20169439) | Taranaki | **DNA quality** | flag: DNA quality concern (low-level divergent reads shared with KW04 and KW05, source unresolved). Check sensitivity to genotype allele-balance filtering and to excluding KW16 before using it | [DEC12](decisions.md#dec12) |

<details>
<summary>Samples in the default cohort (15)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [KW06](https://www.ncbi.nlm.nih.gov/biosample/SAMN20169431/) (SAMN20169431) | Coromandel | pass |
| [KW09](https://www.ncbi.nlm.nih.gov/biosample/SAMN20169432/) (SAMN20169432) | Coromandel | pass |
| [KW10](https://www.ncbi.nlm.nih.gov/biosample/SAMN20169433/) (SAMN20169433) | Coromandel | pass |
| [KW11](https://www.ncbi.nlm.nih.gov/biosample/SAMN20169434/) (SAMN20169434) | Eastern | pass |
| [KW12](https://www.ncbi.nlm.nih.gov/biosample/SAMN20169435/) (SAMN20169435) | Eastern | pass |
| [KW13](https://www.ncbi.nlm.nih.gov/biosample/SAMN20169436/) (SAMN20169436) | Eastern | pass |
| [KW14](https://www.ncbi.nlm.nih.gov/biosample/SAMN20169437/) (SAMN20169437) | Eastern | pass |
| [KW15](https://www.ncbi.nlm.nih.gov/biosample/SAMN20169438/) (SAMN20169438) | Eastern | pass |
| [240 bp](https://www.ncbi.nlm.nih.gov/biosample/SAMEA2554516/) (SAMEA2554516) | Northland | pass with notes |
| [KW01](https://www.ncbi.nlm.nih.gov/biosample/SAMN20169426/) (SAMN20169426) | Northland | pass |
| [KW03](https://www.ncbi.nlm.nih.gov/biosample/SAMN20169428/) (SAMN20169428) | Northland | pass |
| [KW17](https://www.ncbi.nlm.nih.gov/biosample/SAMN20169440/) (SAMN20169440) | Taranaki | pass |
| [KW18](https://www.ncbi.nlm.nih.gov/biosample/SAMN20169441/) (SAMN20169441) | Taranaki | pass |
| [KW19](https://www.ncbi.nlm.nih.gov/biosample/SAMN20169442/) (SAMN20169442) | Taranaki | pass |
| [KW20](https://www.ncbi.nlm.nih.gov/biosample/SAMN20169443/) (SAMN20169443) | Taranaki | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 14 pass · 1 pass with notes · 1 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **14 of 15** samples in the default cohort.

**240 bp** (SAMEA2554516) · pass with notes · in the default cohort  
recorded as Apteryx australis mantelli; DNA quality note: excess allele-imbalanced private C&gt;A heterozygotes in this older library (about 100 raw calls, also in its 420 bp library), with filtered and transversion heterozygosity matching peers, so take care only with private-allele analyses

**KW16** (SAMN20169439) · pass with concern · outside the cohort  
flag: DNA quality concern (low-level divergent reads shared with KW04 and KW05, source unresolved). Check sensitivity to genotype allele-balance filtering and to excluding KW16 before using it

## Sampling locations

![All passing birds except the Le Duc animal (origin given only as the far North) have field-site coordinates; the four P1 lineages occupy separate parts of the North Island.](figures/map.png)

All passing birds except the Le Duc animal (origin given only as the far North) have field-site coordinates; the four P1 lineages occupy separate parts of the North Island.

2 of 19 samples have no coordinates and are not shown (Northland 2). Marker size shows the number of samples at a site.

## Population structure

![The four lineages form separate clusters: PC1 sets Eastern apart, PC2 Taranaki and PC3 Northland, and the Le Duc animal (240 bp) falls with the Northland birds. KW16 passes with concern and is excluded from the PCA.](figures/pca.png)

The four lineages form separate clusters: PC1 sets Eastern apart, PC2 Taranaki and PC3 Northland, and the Le Duc animal (240 bp) falls with the Northland birds. KW16 passes with concern and is excluded from the PCA.

15 fitted, 0 projected, 4 not in the PCA. 30,149 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Heterozygosity

![The two failed Northland birds (KW04, KW05) have strongly negative filtered F from excess, allele-imbalanced heterozygotes; KW16 has the lowest filtered F among passing Taranaki birds and passes with concern. Lineage differences in F come from the cohort-wide allele frequencies.](figures/heterozygosity.png)

The two failed Northland birds (KW04, KW05) have strongly negative filtered F from excess, allele-imbalanced heterozygotes; KW16 has the lowest filtered F among passing Taranaki birds and passes with concern. Lineage differences in F come from the cohort-wide allele frequencies.

19 of 19 samples have filtered estimates.

## Kinship

![Only the two libraries of the Le Duc animal form a same-genome pair; the Coromandel birds are the next closest (filtered KING 0.026-0.052) and are not first-degree, so kinship removes no bird from the default subset.](figures/relatedness.png)

Only the two libraries of the Le Duc animal form a same-genome pair; the Coromandel birds are the next closest (filtered KING 0.026-0.052) and are not first-degree, so kinship removes no bird from the default subset.

171 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 4 within-population pairs with KING below -0.5 are drawn at -0.5.

[171 of 171 possible pairs (TSV)](kinship.tsv) among 19 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Bam

![Bam](figures/bam.png)

## Dna

![Dna](figures/dna.png)

## Z

![Z](figures/z.png)

## Populations

### Northland

6 samples. P1 Northland lineage, one of the four A. mantelli lineages recovered by PCAngsd at K = 11 and separated on PC7 (FST 0.11-0.16 between A. mantelli lineages, separate demographic histories modelled per lineage) [P1:Results] [P1:ESM Table S1]. KW01, KW03, KW04 and KW05 are assigned directly by P1. The Le Duc animal (both BioSamples, one bird) is not in P1: it is added by extrapolation from its stated far-North origin [P2:Additional file 1, Supplementary Note] and its genotypes (filtered KING -0.020 with KW03, median -0.082 with passing Northland birds against -0.20 to -0.28 with other lineages; in the report PCA it sits with KW01 and KW03, PC3 −0.48 against −0.45 and −0.44, while the four lineages separate on PC1-PC3). P1 found the Northland lineage not monophyletic and KW01 is distant from the other Northland birds in our data, so internal structure is likely. KW04 and KW05 fail QC.

### Coromandel

3 samples. P1 Coromandel lineage [P1:ESM Table S1]. In our data the three birds are more similar to each other (filtered KING 0.026-0.052) than birds of any other lineage, which fits a small population; P1 removed three birds as duplicates or parent-offspring before deposit, and KW07 and KW08, numbered among the Coromandel birds, are missing from its Table S1.

### Eastern

5 samples. P1 Eastern lineage [P1:ESM Table S1]; P1 describes it as heavily admixed with other A. mantelli lineages. KW11 (Opotiki, at the northern edge of the sampled range) is genetically distant from the other four Eastern birds (filtered KING -0.135 to -0.182), so the group has internal structure.

### Taranaki

5 samples. P1 Taranaki lineage [P1:ESM Table S1]; P1 describes it as heavily admixed. Within-lineage filtered KING -0.030 to 0.019, between-lineage -0.096 to -0.374 in our data.

[DNA quality, sex chromosomes and population structure in the North Island brown kiwi](notes.md)

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded.
