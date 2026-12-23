<!-- congen:begin body -->
# *Scophthalmus maximus* · Turbot

**Reference assembly**  [GCA_963854745.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_963854745.1/) · **fScoMax1.1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**15 samples** · **13** pass individual QC · **14.7×** median depth among samples passing QC (12.2–75.6×)

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!IMPORTANT]
> **No default wild cohort.** No passing sample is classified as wild or possibly wild.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

## Sampling and genetic structure

[![Genetic structure by assigned population. Open symbols indicate projections.](genetic-structure.png)](genetic-structure.png)

8 fitted, 5 projected, 2 not in the PCA. 50,064 SNPs on the nuclear panel. Percentages show variance in the fit. [PCA scores (TSV)](sample_qc/pca/pca.tsv) · [Sample roles (TSV)](sample_qc/pca/pca_cohort.tsv)

Genetic structure: the Spanish breeding-programme fish cluster apart from the Chinese institute fish and the 2016 genome fish; projected points are one of each sibling pair and the homozygous super-female.

<details>
<summary>Samples without coordinates (15)</summary>

| Sample | Recorded origin | Location notes |
|---|---|---|
| [SMAX1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA3673148/) | Unknown | Fish of the first turbot genome, sequenced at CNAG (Spain) for a study led from the University of Santiago de Compostela; where it came from is not described. |
| [TurbotUSC-F1](https://www.ncbi.nlm.nih.gov/biosample/SAMN15907221/) | Atlantic Ocean: Northeast Atlantic | Bred line: from a turbot company's breeding programme, selectively bred for five generations from founders of NE Atlantic origin; sampled in indoor tanks at a turbot farm in Ribeira, Spain. |
| [TurbotUSC-F2](https://www.ncbi.nlm.nih.gov/biosample/SAMN15907222/) | Atlantic Ocean: Northeast Atlantic | Bred line: from a turbot company's breeding programme, selectively bred for five generations from founders of NE Atlantic origin; sampled in indoor tanks at a turbot farm in Ribeira, Spain. |
| [TurbotUSC-F3](https://www.ncbi.nlm.nih.gov/biosample/SAMN15907223/) | Atlantic Ocean: Northeast Atlantic | Bred line: from a turbot company's breeding programme, selectively bred for five generations from founders of NE Atlantic origin; sampled in indoor tanks at a turbot farm in Ribeira, Spain. |
| [TurbotUSC-F4](https://www.ncbi.nlm.nih.gov/biosample/SAMN15907224/) | Atlantic Ocean: Northeast Atlantic | Bred line: from a turbot company's breeding programme, selectively bred for five generations from founders of NE Atlantic origin; sampled in indoor tanks at a turbot farm in Ribeira, Spain. |
| [TurbotUSC-F5](https://www.ncbi.nlm.nih.gov/biosample/SAMN15907225/) | Atlantic Ocean: Northeast Atlantic | Bred line: from a turbot company's breeding programme, selectively bred for five generations from founders of NE Atlantic origin; sampled in indoor tanks at a turbot farm in Ribeira, Spain. |
| [TurbotUSC-M1](https://www.ncbi.nlm.nih.gov/biosample/SAMN15907216/) | Atlantic Ocean: Northeast Atlantic | Bred line: from a turbot company's breeding programme, selectively bred for five generations from founders of NE Atlantic origin; sampled in indoor tanks at a turbot farm in Ribeira, Spain. |
| [TurbotUSC-M2](https://www.ncbi.nlm.nih.gov/biosample/SAMN15907217/) | Atlantic Ocean: Northeast Atlantic | Bred line: from a turbot company's breeding programme, selectively bred for five generations from founders of NE Atlantic origin; sampled in indoor tanks at a turbot farm in Ribeira, Spain. |
| [TurbotUSC-M3](https://www.ncbi.nlm.nih.gov/biosample/SAMN15907218/) | Atlantic Ocean: Northeast Atlantic | Bred line: from a turbot company's breeding programme, selectively bred for five generations from founders of NE Atlantic origin; sampled in indoor tanks at a turbot farm in Ribeira, Spain. |
| [TurbotUSC-M4](https://www.ncbi.nlm.nih.gov/biosample/SAMN15907219/) | Atlantic Ocean: Northeast Atlantic | Bred line: from a turbot company's breeding programme, selectively bred for five generations from founders of NE Atlantic origin; sampled in indoor tanks at a turbot farm in Ribeira, Spain. |
| [TurbotUSC-M5](https://www.ncbi.nlm.nih.gov/biosample/SAMN15907220/) | Atlantic Ocean: Northeast Atlantic | Bred line: from a turbot company's breeding programme, selectively bred for five generations from founders of NE Atlantic origin; sampled in indoor tanks at a turbot farm in Ribeira, Spain. |
| [USC-Turbot-SR](https://www.ncbi.nlm.nih.gov/biosample/SAMN15667284/) | Atlantic Ocean: Northeast Atlantic | Combined reads of ten fish from a turbot company's breeding programme, selectively bred for five generations from founders of NE Atlantic origin; sampled in indoor tanks at a turbot farm in Ribeira, Spain. |
| [turbot_female](https://www.ncbi.nlm.nih.gov/biosample/SAMN11618026/) | Unknown | Held at the Yellow Sea Fisheries Research Institute, China. Turbot was introduced to China for farming in the 1990s; the origin of this fish's stock is not documented. |
| [turbot_illumina](https://www.ncbi.nlm.nih.gov/biosample/SAMN24443466/) | Unknown | Held at the Yellow Sea Fisheries Research Institute, China. Turbot was introduced to China for farming in 1992; the origin of this fish's stock is not documented. |
| [turbot_male](https://www.ncbi.nlm.nih.gov/biosample/SAMN11618027/) | Unknown | Held at the Yellow Sea Fisheries Research Institute, China. Turbot was introduced to China for farming in the 1990s; the origin of this fish's stock is not documented. |

</details>

No sample has coordinates for a map. 11 samples have a recorded place name. The sample table includes location notes for 15 samples.

| Population | Sequenced | Pass QC |
|---|---:|---:|
| Spanish breeding stock | 10 | 10 |
| Unassigned | 5 | 3 |
| **Total** | **15** | **13** |

[How populations were assigned](sample_qc/README.md#populations)

## Sample quality and selection

| Sample type | Sequenced | Pass QC |
|---|---:|---:|
| bred line | 11 | 10 |
| bred line (possible) | 3 | 2 |
| unknown | 1 | 1 |

DNA quality among samples passing QC · **13** pass

**2 samples failed QC.** [Sample-level reasons](sample_qc/README.md#choosing-samples)

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

[Detailed QC report](sample_qc/README.md) · [Review decisions](sample_qc/decisions.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 15 samples**. Select `qc = pass` in the [sample table (TSV)](sample_metadata.tsv) to obtain the 13 passing samples. This selection can include relatives and individuals with ancestry flags. The file inventory lists no filtered whole-genome VCF.

> [!WARNING]
> **Recalculate allele frequencies after changing samples or masking genotypes.** The original `INFO/AF` and other site statistics can still describe the full release. Run [bcftools +fill-tags](https://samtools.github.io/bcftools/howtos/plugin.fill-tags.html) on the final genotypes before filtering by frequency or missingness.
>
> For an existing subset, run
> ```bash
> bcftools +fill-tags subset.vcf.gz -Oz -o subset.updated.vcf.gz -- -t AC,AN,AF,NS,F_MISSING
> bcftools index subset.updated.vcf.gz
> ```
>
> This updates allele counts, allele number, allele frequencies, called sample count and missing fraction. Other annotations such as `INFO/DP`, genotype likelihoods and site quality are unchanged. Check their meaning before reuse.

| File | Size | Contents |
|---|---:|---|
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963854745.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963854745.1/vcfs/raw.vcf.gz.tbi) | 983.7 MiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963854745.1/callable_sites/callable_sites.bed) | 0.7 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963854745.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963854745.1/qc/plink_input.vcf.gz.csi) | 15.3 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>List the samples passing QC</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $5 == "pass" {print $1}' sample_metadata.tsv > pass.txt
wc -l pass.txt   # expected 13
```

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **11 samples** · [PRJNA649485](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA649485)
  - Martínez P, Robledo D, Taboada X, Blanco A, Moser M, Maroso F, Hermida M, Gómez-Tato A, Álvarez-Blázquez B, Cabaleiro S, Piferrer F, Bouza C, Lien S, Viñas AM 2021. A genome-wide association study, supported by a new chromosome-level genome assembly, suggests sox2 as a main driver of the undifferentiatiated ZZ/ZW sex determination of turbot (Scophthalmus maximus). Genomics 113(4):1705-1718 [doi:10.1016/j.ygeno.2021.04.007](https://doi.org/10.1016/j.ygeno.2021.04.007) · [evidence](sample_qc/papers.md#prjna649485)
- **2 samples** · [PRJNA542243](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA542243)
  - Xu X-W, Shao C-W, Xu H, Zhou Q, You F, Wang N, Li W-L, Li M, Chen S-L 2020. Draft genomes of female and male turbot Scophthalmus maximus. Scientific Data 7:90 [doi:10.1038/s41597-020-0426-6](https://doi.org/10.1038/s41597-020-0426-6) · [evidence](sample_qc/papers.md#prjna542243)
- **1 sample** · [PRJEB11743](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB11743)
  - Figueras A, Robledo D, Corvelo A, Hermida M, Pereiro P, Rubiolo JA, et al. (31 authors, last Martínez P) 2016. Whole genome sequencing of turbot (Scophthalmus maximus; Pleuronectiformes): a fish adapted to demersal life. DNA Research 23(3):181-192 [doi:10.1093/dnares/dsw007](https://doi.org/10.1093/dnares/dsw007) · [evidence](sample_qc/papers.md#prjeb11743)
- **1 sample** · [PRJNA792617](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA792617)
  - Xu X-W, Zheng W, Meng Z, Xu W, Liu Y, Chen S 2022. Identification of stress-related genes by co-expression network analysis based on the improved turbot genome. Scientific Data 9:374 [doi:10.1038/s41597-022-01458-4](https://doi.org/10.1038/s41597-022-01458-4) · [evidence](sample_qc/papers.md#prjna792617)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 52904](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=52904) |
| Reference | fScoMax1.1 · `GCA_963854745.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 23 sheet rows · 15 samples · 108 contigs |
| Depth | Median and range of mean mapped read depth across 13 samples passing individual QC |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
