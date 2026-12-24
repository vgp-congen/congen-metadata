# Sample provenance, relatedness and DNA quality in European water voles

The default cohort contains nine individuals representing two genetically differentiated groups.

| Population | Individuals | Provenance |
|---|---:|---|
| Scotland (Aberdeen) | 7 | Wild-caught |
| England (south-east) | 2 | Kent origin, sampled in captivity |

The substantial genetic differentiation between Scottish and English water voles is consistent with the previously described phylogeographic division of British populations ([Kirkland & Farré 2021](https://doi.org/10.3390/genes12020138)). Account for population structure before combining these animals for demographic or diversity analyses.

## English water voles and conservation breeding

Two individuals in the default cohort were sampled at Coombeshead Rewilding in Devon.

| Individual | BioSample | Recorded origin |
|---|---|---|
| DG_Ash | SAMEA117818201 | Ashford, Kent |
| DG_IOG | SAMEA117818198 | Isle of Grain, Kent |

Both are classified as **wild (possible)**. Their [Ashford](https://www.ncbi.nlm.nih.gov/biosample/SAMEA118840310) and [Isle of Grain](https://www.ncbi.nlm.nih.gov/biosample/SAMEA118840318) records give geographic origins but leave open whether the animals were captured there or born in captivity to stock from those localities.

Conservation projects involving Derek Gow Consultancy have included both temporary housing of wild-caught animals and [captive breeding for subsequent release](https://dgc.eco/dartford-parks-fpcr/). A [relocation project on the Isle of Grain in 2018](https://www.agg-net.com/news/aggregate-industries-move-water-voles-to-safe-place) involved the capture and transfer of water voles to Devon. We cannot establish whether DG_IOG was associated with that project.

Both individuals are genetically differentiated from the Wildwood captive breeding animals and from one another. We retain them as potentially informative representatives of their respective geographic origins.

**Researchers requiring confirmed wild-caught individuals can exclude SAMEA117818201 and SAMEA117818198. This leaves seven individuals, all from Aberdeen.**

### Extensive homozygosity in DG_Ash

![Heterozygosity on chromosome 3 and across autosomes in the Coombeshead animals and comparison samples](figures/coombeshead.png)

DG_Ash has long genomic intervals of exceptionally low heterozygosity. Across the first 90 Mb of chromosome 3, only 11 of 3,259 filtered SNP genotypes are heterozygous, despite ordinary sequencing depth.

These intervals are consistent with recent shared ancestry between the animal's parents. Similarly long homozygous intervals occur in confirmed wild-caught Scottish animals. The genetic evidence therefore cannot establish whether DG_Ash was captive-bred.

These exploratory estimates use the thinned QC VCF. Formal estimation of genomic inbreeding should use the full variant data.

## Evidence of low-level cross-sample contamination in AV1853

> [!WARNING]
> AV1853 (SAMEA117818190) has a DNA quality concern and is excluded from the default cohort. Its sequencing reads contain an unusual excess of alleles associated with an English individual sequenced in the same batch.

AV1853 is a wild-caught Scottish animal with elevated heterozygosity and an unusual number of homozygous genotypes with a small number of reads carrying the other allele.

We examined sites at which all ten Scottish animals were called homozygous for the same allele, while exactly one of the four non-reference English animals carried the other allele.

![Rates of matching reads for the four English animals and by autosome for DG_IOG](figures/matching-reads.png)

At 3,606 sites distinguishing DG_IOG from the other English animals, AV1853 carries approximately nine times the background frequency of reads matching DG_IOG (76 of 77,732 reads versus 76 of 696,578 in the other nine Scottish animals combined). The frequency exceeds the background on 16 of 17 autosomes.

The original FASTQ headers for [AV1853](https://www.ebi.ac.uk/ena/browser/view/ERR15380944) and [DG_IOG](https://www.ebi.ac.uk/ena/browser/view/ERR15380942) confirm that they were sequenced on the same instrument, flow cell (HKCYHDSX5) and lane (3), with distinct dual indexes.

The specificity of the signal to DG_IOG, its distribution across the genome and the allele imbalance described below strongly suggest low-level cross-sample contamination. We cannot establish the precise source, mechanism or mixture fraction.

### Sensitivity to genotype filtering

![Allele imbalance and genotype filtering in AV1853 and nine Aberdeen peers](figures/filtered-hets.png)

Among 686 heterozygous calls in AV1853 carrying alleles otherwise observed only in English animals, 239 have allele balance outside 20–80%. Standard QC site and genotype filtering removes all 239 strongly imbalanced calls. Overall filtered heterozygosity remains elevated relative to the other Scottish animals.

AV1853 may be suitable for some analyses following appropriate genotype filtering and independent evaluation of contamination. Particular caution is warranted for analyses of rare variants, admixture and individual heterozygosity.

## Relatedness within the Aberdeen population

AV1845, AV1846 and AV1848 are likely full siblings. Their genome-wide KING kinship estimates range from 0.163 to 0.212.

![Chromosome-level genotype sharing among Aberdeen water voles](figures/family.png)

The three animals have nearly identical genotypes across chromosome 13 (LR862393.1), consistent with inheritance of both parental haplotypes across this chromosome. Other chromosomes show substantially greater differentiation. We retain AV1848, the individual with the greatest sequencing depth.

Several more distant relationships remain within the default cohort, particularly among AV1838, AV1844, AV1848 and AV1849. Researchers requiring a more strictly unrelated sample should consider additional relatedness filtering.

## Duplicate sequencing submissions

The fourteen individuals in [PRJEB86998](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB86998) and [PRJEB94947](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB94947) appear to represent two submissions of the same underlying sequencing data.

The paired records have matching sample identifiers, closely corresponding read counts and nearly identical genotypes. The submissions differ in file format and read processing.

We retain the PRJEB86998 representatives. The paired submissions should not be treated as independent sequencing replicates.

## Reference individual and sex chromosomes

> [!NOTE]
> The [reference genome publication](https://doi.org/10.12688/wellcomeopenres.16753.1) describes mArvAmp1 as male, whereas its [BioSample record](https://www.ncbi.nlm.nih.gov/biosample/SAMEA994740) identifies it as female.

The reference individual's chromosome X sequencing depth is 93% of its autosomal depth, compared with 48–50% in three recorded males and 100% in a recorded female. The sequencing evidence supports the female assignment.

Chromosome X (LR862387.1) was excluded from autosomal QC and relatedness calculations. The reference assembly contains no designated Y chromosome.
