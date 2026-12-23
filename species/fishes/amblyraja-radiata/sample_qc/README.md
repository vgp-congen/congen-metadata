# *Amblyraja radiata* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Reviewed by Tim on 2026-12-23** · [Provenance (JSON)](provenance.json)

**47 of 50** samples in the default cohort across 2 populations. **49 of 50** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **50** |  |
| Individual WGS of this species | **50** |  |
| Pass QC | **49** | −1 failed QC |
| Wild or possibly wild | **49** |  |
| Eligible for selection | **47** | −2 withheld (see below) |
| Default cohort | **47** |  |
| Strict subset (also `dna_quality = pass`) | **47** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Northeast Atlantic | 28 | 27 | 27 | 27 | 27 |
| Northwest Atlantic | 22 | 22 | 22 | 20 | 20 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [GN17945](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979951/) (SAMN44979951) | Northeast Atlantic | **QC failure** | QC fail: widespread allele-balance distortion with other-allele reads at homozygous calls; excess heterozygosity (F -0.08) | [DEC5](decisions.md#dec5) |
| [GN19413](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979980/) (SAMN44979980) | Northwest Atlantic | **DNA quality** | flag: DNA quality concern (other-allele reads at homozygous calls rising with allele frequency). Check read-level allele fractions at deep homozygous sites, or the mitochondrial reads for a second haplotype | [DEC6](decisions.md#dec6) |
| [Thorny skate tissue for G10K-VGP reference genome](https://www.ncbi.nlm.nih.gov/biosample/SAMN09948523/) (SAMN09948523) | Northwest Atlantic | **DNA quality** | flag: DNA quality concern (heterozygote calls unstable at low depth at called sites). Check heterozygosity and kinship after re-calling with linked-read barcodes trimmed, or against peers downsampled to the same depth at called sites | [DEC3](decisions.md#dec3), [DEC4](decisions.md#dec4) |

<details>
<summary>Samples in the default cohort (47)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [GN17911](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979945/) (SAMN44979945) | Northeast Atlantic | pass |
| [GN17919](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979946/) (SAMN44979946) | Northeast Atlantic | pass |
| [GN17920](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979947/) (SAMN44979947) | Northeast Atlantic | pass |
| [GN17923](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979948/) (SAMN44979948) | Northeast Atlantic | pass |
| [GN17927](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979949/) (SAMN44979949) | Northeast Atlantic | pass |
| [GN17937](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979950/) (SAMN44979950) | Northeast Atlantic | pass |
| [GN17946](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979952/) (SAMN44979952) | Northeast Atlantic | pass |
| [GN17954](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979953/) (SAMN44979953) | Northeast Atlantic | pass |
| [GN17970](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979954/) (SAMN44979954) | Northeast Atlantic | pass |
| [GN17982](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979955/) (SAMN44979955) | Northeast Atlantic | pass |
| [GN18018](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979956/) (SAMN44979956) | Northeast Atlantic | pass |
| [GN18025](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979957/) (SAMN44979957) | Northeast Atlantic | pass |
| [GN18026](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979958/) (SAMN44979958) | Northeast Atlantic | pass |
| [GN18027](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979959/) (SAMN44979959) | Northeast Atlantic | pass |
| [GN18036](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979960/) (SAMN44979960) | Northeast Atlantic | pass |
| [GN18041](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979961/) (SAMN44979961) | Northeast Atlantic | pass |
| [GN21134](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979981/) (SAMN44979981) | Northeast Atlantic | pass |
| [GN21141](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979982/) (SAMN44979982) | Northeast Atlantic | pass |
| [GN21156](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979983/) (SAMN44979983) | Northeast Atlantic | pass |
| [GN21160](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979984/) (SAMN44979984) | Northeast Atlantic | pass |
| [GN21165](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979985/) (SAMN44979985) | Northeast Atlantic | pass |
| [GN21190](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979986/) (SAMN44979986) | Northeast Atlantic | pass |
| [GN21194](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979987/) (SAMN44979987) | Northeast Atlantic | pass |
| [GN21209](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979988/) (SAMN44979988) | Northeast Atlantic | pass |
| [GN21211](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979989/) (SAMN44979989) | Northeast Atlantic | pass |
| [GN21218](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979990/) (SAMN44979990) | Northeast Atlantic | pass |
| [GN21823](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979993/) (SAMN44979993) | Northeast Atlantic | pass |
| [GN19133](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979962/) (SAMN44979962) | Northwest Atlantic | pass |
| [GN19140](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979963/) (SAMN44979963) | Northwest Atlantic | pass |
| [GN19146](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979964/) (SAMN44979964) | Northwest Atlantic | pass |
| [GN19147](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979965/) (SAMN44979965) | Northwest Atlantic | pass |
| [GN19163](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979966/) (SAMN44979966) | Northwest Atlantic | pass |
| [GN19235](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979967/) (SAMN44979967) | Northwest Atlantic | pass |
| [GN19242](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979968/) (SAMN44979968) | Northwest Atlantic | pass |
| [GN19244](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979969/) (SAMN44979969) | Northwest Atlantic | pass |
| [GN19247](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979970/) (SAMN44979970) | Northwest Atlantic | pass |
| [GN19254](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979971/) (SAMN44979971) | Northwest Atlantic | pass |
| [GN19258](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979972/) (SAMN44979972) | Northwest Atlantic | pass |
| [GN19262](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979973/) (SAMN44979973) | Northwest Atlantic | pass |
| [GN19289](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979974/) (SAMN44979974) | Northwest Atlantic | pass |
| [GN19292](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979975/) (SAMN44979975) | Northwest Atlantic | pass |
| [GN19333](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979976/) (SAMN44979976) | Northwest Atlantic | pass |
| [GN19342](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979977/) (SAMN44979977) | Northwest Atlantic | pass |
| [GN19357](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979978/) (SAMN44979978) | Northwest Atlantic | pass |
| [GN19387](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979979/) (SAMN44979979) | Northwest Atlantic | pass |
| [GN21821](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979991/) (SAMN44979991) | Northwest Atlantic | pass |
| [GN21822](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979992/) (SAMN44979992) | Northwest Atlantic | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 47 pass · 2 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **47 of 47** samples in the default cohort.

**GN19413** (SAMN44979980) · pass with concern · outside the cohort  
flag: DNA quality concern (other-allele reads at homozygous calls rising with allele frequency). Check read-level allele fractions at deep homozygous sites, or the mitochondrial reads for a second haplotype

**Thorny skate tissue for G10K-VGP reference genome** (SAMN09948523) · pass with concern · outside the cohort  
10x; genome sample; flag: DNA quality concern (heterozygote calls unstable at low depth at called sites). Check heterozygosity and kinship after re-calling with linked-read barcodes trimmed, or against peers downsampled to the same depth at called sites

## Sampling locations

![Sampling sites span the North Atlantic; GN21823 (Western Norway, no published point) and GN21821-2 (Gulf of Maine, record point withheld) have no marker.](figures/map.png)

Sampling sites span the North Atlantic; GN21823 (Western Norway, no published point) and GN21821-2 (Gulf of Maine, record point withheld) have no marker.

3 of 50 samples have no coordinates and are not shown (Northwest Atlantic 2, Northeast Atlantic 1). Marker size shows the number of samples at a site.

## Population structure

![PC1 (14%) separates the Northeast and Northwest Atlantic clusters with no sample between; GN21823, recorded as Gulf of Maine, falls with the Northeast Atlantic. Within the Northwest Atlantic, PC2 tracks the chromosome 2 supergene (r = 0.977 with local PC1 in 20 fitted skates). The publication notes show the result after removing this interval.](figures/pca.png)

PC1 (14%) separates the Northeast and Northwest Atlantic clusters with no sample between; GN21823, recorded as Gulf of Maine, falls with the Northeast Atlantic. Within the Northwest Atlantic, PC2 tracks the chromosome 2 supergene (r = 0.977 with local PC1 in 20 fitted skates). The publication notes show the result after removing this interval.

47 fitted, 0 projected, 3 not in the PCA. 31,898 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Depth and missingness

![All samples pass depth and missingness; the reference (10x) has the highest missingness, and GN17945 fails on allele balance, not on these axes.](figures/qc.png)

All samples pass depth and missingness; the reference (10x) has the highest missingness, and GN17945 fails on allele balance, not on these axes.

50 of 50 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Heterozygosity

![Filtered F is higher in Northeast than Northwest Atlantic samples against pooled allele frequencies (a structure effect); GN17945 sits low among Northeast samples and the 10x reference high at a median genotype depth of 5.](figures/heterozygosity.png)

Filtered F is higher in Northeast than Northwest Atlantic samples against pooled allele frequencies (a structure effect); GN17945 sits low among Northeast samples and the 10x reference high at a median genotype depth of 5.

50 of 50 samples have filtered estimates. Pipeline F is available for 50 of them.

## Skate supergene

![Skate supergene](figures/skate-supergene.png)

## Skate x

![Skate x](figures/skate-x.png)

## Populations

### Northeast Atlantic

28 samples. P1 finds two genetic clusters, NEA and NWA, with sNMF ancestry "perfectly matching" and FST 0.173-0.189 between regions against 0.002-0.004 within; K = 1 within NEA [P1:Results]. Here all 28 form one KING cluster (within-cluster median filtered KING -0.023, against -0.21 to NWA; kinship.html). Members: the Norway, Greenland and Iceland samples and GN21823 (SAMN44979993), assigned by its genetic cluster and identified as P1's Western Norway animal ([DEC7](decisions.md#dec7)). Fine-scale clinal structure within the region is not resolved. Reassessed under POLICY 42 (2026-12-21): P3's mitogenomes show no significant differentiation among the Northeast regions, and although they do not separate South Greenland from Newfoundland [P3:Table 3], P1's nuclear clusters and our KING place every Greenland sample in this group, so no finer or different split is supported.

### Northwest Atlantic

22 samples. The NWA cluster of P1 ("individuals from CAN and GoM"), K = 1 within it, with weak GoM-CAN differentiation on PC2 [P1:Results]. Here one KING cluster (within-cluster median -0.023). Members: the Gulf of Maine and Newfoundland samples and the reference individual (Gulf of Maine record; its KING row is low but closest to NWA, median -0.094 against -0.268 to NEA). Gulf of Maine and Newfoundland are not separated: P3's mitogenomic FST between them is significant but low (0.056) with reciprocal gene flow [P3:Table 3] [P3:Discussion], and P1 finds K = 1 and FST 0.002-0.004 within the cluster [P1:Results] (reassessed under POLICY 42, 2026-12-21). Residual structure: the chromosome 2 supergene (about 17-48 Mb), whose HB allele introgressed from another species within about 160,000 years and is polymorphic only here (HB/HB 9, HB/HS 2, HS/HS 10 among P1's 21 NWA genomes) [P1:Results]; local PC1 tracks report PC2 in the 20 fitted Northwest skates (r = 0.977). After removing the interval and refitting, r = 0.378. The three genotype groups do not warrant further population splits [P1:Fig. 2] ([DEC15](decisions.md#dec15), publication notes).

[Chromosome assignments and population structure in thorny skate](notes.md)

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded.
