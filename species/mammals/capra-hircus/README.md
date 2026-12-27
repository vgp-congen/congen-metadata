<!-- congen:begin body -->
# *Capra hircus* · Goat

**Reference assembly**  [GCA_041735815.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_041735815.1/) · **T2T-goat2.0** · Complete Genome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**17 samples** · **15** pass individual QC · **14.7×** median depth among samples passing QC (7.9–27.3×)

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!IMPORTANT]
> **No default wild cohort.** All 17 samples are classified as **bred line**.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

## Sampling and genetic structure

[![Genetic structure by assigned population. Open symbols indicate projections.](genetic-structure.png)](genetic-structure.png)

15 fitted, 0 projected, 2 not in the PCA. 58,788 SNPs on the autosomal panel. Percentages show variance in the fit. [PCA scores (TSV)](sample_qc/pca/pca.tsv) · [Sample roles (TSV)](sample_qc/pca/pca_cohort.tsv)

Genetic structure of the passing goats by study group; all are bred-line domestic animals, so the usable wild set is empty and the PCA only describes breed structure.

<details>
<summary>Samples without coordinates (17)</summary>

| Sample | Recorded origin | Location notes |
|---|---|---|
| [B34](https://www.ncbi.nlm.nih.gov/biosample/SAMN17776788/) | Unknown | BoHuai goat from the Shenqiu County BoHuai goat breeding farm, Henan, China. Farm, not a wild origin. |
| [C01M4](https://www.ncbi.nlm.nih.gov/biosample/SAMN40876990/) | Unknown | Shanbei cashmere goat sampled in Shaanxi, China (collected 2023; P18 writes Shanxi). Domestic breed, not a wild origin. |
| [ETCH-ABR-0034](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6619284/) | Unknown | Abergelle breed goat from northern Ethiopia; P1 gives district "Abergelle area" and animal coordinates 13.3333, 38.8333. Domestic breed, not a wild origin. |
| [FRCH-SAV-0022](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6675403/) | Unknown | Savoie breed goat sampled in the Savoie region of France (record coordinates 45.7050, 5.9577). Domestic breed, not a wild origin. |
| [Fellata goat 18](https://www.ncbi.nlm.nih.gov/biosample/SAMN39410416/) | Unknown | Fellata goat sampled from farmers' flocks at Kurmuk, Benishangul-Gumuz, Ethiopia (collected 2019-10-04); P17 gives 10.34, 34.22 as the Fellata population location. Domestic population, not a wild origin. |
| [ISCH-ICE-8100](https://www.ncbi.nlm.nih.gov/biosample/SAMEA12598460/) | Unknown | Icelandic breed goat sampled in Iceland (record coordinates 64.6163, -21.7552). Domestic breed, not a wild origin. |
| [Iraq-1-11](https://www.ncbi.nlm.nih.gov/biosample/SAMN25290621/) | Unknown | Indigenous goat sampled in Iraq (collected 2017); no locality given. Domestic population, not a wild origin. |
| [MGCH-AND-0005](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5555687/) | Unknown | Androy breed goat sampled in southern Madagascar (record and P1 animal coordinates -25.3123, 45.4854; collected 2014). Domestic breed, not a wild origin. |
| [NZCH-BOE-0300](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5555809/) | Unknown | Boer breed goat sampled in New Zealand (collected 2014); P1 gives only country-level coordinates. Domestic breed, not a wild origin. |
| [SAMIN0010478-SUR-63](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117791219/) | Unknown | Surti breed goat sampled in the breed's home tract in India (collected 2012-08-23); P5 places the Surti breed in Gujarat, western India. Breed tract, not a wild origin. |
| [STG012](https://www.ncbi.nlm.nih.gov/biosample/SAMN10743912/) | Unknown | St. Gallen Booted goat sampled in Switzerland; P1 lists the same animal (CHCH-STG-0012, SRS4252014) with district St. Gallen. Domestic breed, not a wild origin. |
| [STG082](https://www.ncbi.nlm.nih.gov/biosample/SAMN10743927/) | Unknown | St. Gallen Booted goat sampled in Switzerland; P1 lists the same animal (CHCH-STG-0082, SRS4252095) with district St. Gallen. Domestic breed, not a wild origin. |
| [Wm102-3](https://www.ncbi.nlm.nih.gov/biosample/SAMN10391534/) | Unknown | Born at the Black Goat Farm of the Guangxi Institute of Animal Science, Nanning, China, from a Yunling black (record: Longlin) dam and a Nubian sire. Farm, not a wild origin. |
| [XN33A](https://www.ncbi.nlm.nih.gov/biosample/SAMN41901033/) | Unknown | Xinong Saanen goat from the Northwest A&F University experimental farm, Yangling, Shaanxi, China (collected 2023-01-12). Farm, not a wild origin. |
| [boer0511](https://www.ncbi.nlm.nih.gov/biosample/SAMN16533909/) | Unknown | Boer goat of a herd imported from Australia in 2013 and kept at the Southwest University farm, Chongqing, China. Farm, not a wild origin. |
| [low melatonin-2-1](https://www.ncbi.nlm.nih.gov/biosample/SAMN33620009/) | Unknown | Dairy goat studied by China Agricultural University; breed and farm not stated. Not a wild origin. |
| [m16](https://www.ncbi.nlm.nih.gov/biosample/SAMN14422751/) | Unknown | Yunshang black goat from an intensive farm in Mile City, Honghe, Yunnan, China. Farm, not a wild origin. |

</details>

No sample has coordinates for a map. The sample table includes location notes for 17 samples.

## Sample quality and selection

DNA quality among samples passing QC · **15** pass

**2 samples failed QC.** [Sample-level reasons](sample_qc/README.md#choosing-samples)

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

**Review status** · AI review agents prepared sample selections and paper matches. **Reviewed** by Tim on 2026-12-27. [Review history](sample_qc/README.md#evidence-and-history)

[Detailed QC report](sample_qc/README.md) · [Review decisions](sample_qc/decisions.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

**Additional findings**

- [DNA quality](sample_qc/notes.md#dna-quality)
- [Metadata discrepancies](sample_qc/notes.md#metadata-discrepancies)

## Getting the data

The VCFs contain **all 17 samples**. Select `qc = pass` in the [sample table (TSV)](sample_metadata.tsv) to obtain the 15 passing samples. This selection can include relatives and individuals with ancestry flags. The file inventory lists no filtered whole-genome VCF.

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
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_041735815.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_041735815.1/vcfs/raw.vcf.gz.tbi) | 5.1 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_041735815.1/callable_sites/callable_sites.bed) | 8.6 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_041735815.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_041735815.1/qc/plink_input.vcf.gz.csi) | 14.6 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>List the samples passing QC</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $5 == "pass" {print $1}' sample_metadata.tsv > pass.txt
wc -l pass.txt   # expected 15
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **374.7 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_041735815.1
sample=SAMEA12598460
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_041735815.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_041735815.1/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_041735815.1/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

<details>
<summary><strong>Studies and source matches for 15 BioProjects</strong></summary>

- **2 samples** · [PRJEB31857](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB31857)
  - Denoyelle L, Talouarn E, Bardou P, Colli L, Alberti A, Danchin C, et al., VarGoats Consortium (2021). VarGoats project: a dataset of 1159 whole-genome sequences to dissect Capra hircus global diversity. Genetics Selection Evolution 53:86 [doi:10.1186/s12711-021-00659-6](https://doi.org/10.1186/s12711-021-00659-6) · [evidence](sample_qc/papers.md#prjeb31857)
- **2 samples** · [PRJNA310684](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA310684)
  - Henkel J, Saif R, Jagannathan V, Schmocker C, Zeindler F, Bangerter E, et al., Leeb T (2019). Selection signatures in goats reveal copy number variants underlying breed-defining coat color phenotypes. PLoS Genetics 15(12):e1008536 [doi:10.1371/journal.pgen.1008536](https://doi.org/10.1371/journal.pgen.1008536) · [evidence](sample_qc/papers.md#prjna310684)
- **1 sample** · [PRJEB37122](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB37122)
  - Denoyelle L, Talouarn E, Bardou P, Colli L, Alberti A, Danchin C, et al., VarGoats Consortium (2021). VarGoats project: a dataset of 1159 whole-genome sequences to dissect Capra hircus global diversity. Genetics Selection Evolution 53:86 [doi:10.1186/s12711-021-00659-6](https://doi.org/10.1186/s12711-021-00659-6) · [evidence](sample_qc/papers.md#prjeb37122)
- **1 sample** · [PRJEB37208](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB37208)
  - Denoyelle L, Talouarn E, Bardou P, Colli L, Alberti A, Danchin C, et al., VarGoats Consortium (2021). VarGoats project: a dataset of 1159 whole-genome sequences to dissect Capra hircus global diversity. Genetics Selection Evolution 53:86 [doi:10.1186/s12711-021-00659-6](https://doi.org/10.1186/s12711-021-00659-6) · [evidence](sample_qc/papers.md#prjeb37208)
- **1 sample** · [PRJEB50463](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB50463)
  - VarGoats Consortium, Nijman IJ, Rosen BD, Bardou P, Faraut T, et al. (2022). Geographical contrasts of Y-chromosomal haplogroups from wild and domestic goats reveal ancient migrations and recent introgressions. Molecular Ecology 31(16):4364-4380 [doi:10.1111/mec.16579](https://doi.org/10.1111/mec.16579) · [evidence](sample_qc/papers.md#prjeb50463)
- **1 sample** · [PRJEB86514](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB86514)
  - Sukhija N, Kanaka KK, Ganguly I, Dixit S, Singh S, Goli RC, Rathi P, Nandini PB, Koloi S (2025). Cataloging copy number variation regions and allied diversity in goat breeds spanning pan India. Mammalian Genome 36(2):523-540 [doi:10.1007/s00335-025-10122-2](https://doi.org/10.1007/s00335-025-10122-2) · [evidence](sample_qc/papers.md#prjeb86514)
- **1 sample** · [PRJNA1062089](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1062089)
  - Bian P, Li J, Zhou S, Wang X, Gong M, Guo X, et al., Jiang Y, Wang X (2024). A graph-based goat pangenome reveals structural variations involved in domestication and adaptation. Molecular Biology and Evolution 41(12):msae251 [doi:10.1093/molbev/msae251](https://doi.org/10.1093/molbev/msae251) · [evidence](sample_qc/papers.md#prjna1062089)
- **1 sample** · [PRJNA1063878](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1063878)
  - Sheriff O, Ahbara AM, Haile A, Alemayehu K, Han JL, Mwacharo JM (2024). Whole-genome resequencing reveals genomic variation and dynamics in Ethiopian indigenous goats. Frontiers in Genetics 15:1353026 [doi:10.3389/fgene.2024.1353026](https://doi.org/10.3389/fgene.2024.1353026) · [evidence](sample_qc/papers.md#prjna1063878)
- **1 sample** · [PRJNA1077730](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1077730)
  - Zhang F, Liu Q, Gong P, Wang Y, Shi C, Zhu L, Zhao J, Yao W, Luo J (2024). Genome-wide association study provided insights into the polled phenotype and polled intersex syndrome (PIS) in goats. BMC Genomics 25:661 [doi:10.1186/s12864-024-10568-9](https://doi.org/10.1186/s12864-024-10568-9) · [evidence](sample_qc/papers.md#prjna1077730)
- **1 sample** · [PRJNA504493](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA504493)
  - Cao Y, Xu H, Li R, Gao S, Chen N, Luo J, Jiang Y (2019). Genetic basis of phenotypic differences between Chinese Yunling black goats and Nubian goats revealed by allele-specific expression in their F1 hybrids. Frontiers in Genetics 10:145 [doi:10.3389/fgene.2019.00145](https://doi.org/10.3389/fgene.2019.00145) · [evidence](sample_qc/papers.md#prjna504493)
- **1 sample** · [PRJNA611688](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA611688)
  - Tao L, He XY, Jiang YT, Lan R, Li M, Li ZM, Yang WF, Hong QH, Chu MX (2020). Combined approaches to reveal genes associated with litter size in Yunshang black goats. Animal Genetics 51(6):924-934 [doi:10.1111/age.12999](https://doi.org/10.1111/age.12999) · [evidence](sample_qc/papers.md#prjna611688)
- **1 sample** · [PRJNA671542](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA671542)
  - Yang BG, Yuan Y, Zhou DK, Ma YH, Mahrous KF, Wang SZ, He YM, Duan XH, Zhang WY, E G (2021). Genome-wide selection signal analysis of Australian Boer goat reveals artificial selection imprinting on candidate genes related to muscle development. Animal Genetics 52(4):550-555 [doi:10.1111/age.13092](https://doi.org/10.1111/age.13092) · [evidence](sample_qc/papers.md#prjna671542)
- **1 sample** · [PRJNA699447](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA699447)
  - Yao Z, Zhang S, Wang X, Guo Y, Xin X, Zhang Z, Xu Z, Wang E, Jiang Y, Huang Y (2023). Genetic diversity and signatures of selection in BoHuai goat revealed by whole-genome sequencing. BMC Genomics 24:116 [doi:10.1186/s12864-023-09204-9](https://doi.org/10.1186/s12864-023-09204-9) · [evidence](sample_qc/papers.md#prjna699447)
- **1 sample** · [PRJNA801057](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA801057)
  - Asadollahpour Nanaei H, Cai Y, Alshawi A, Wen J, Hussain T, Fu WW, Xu NY, Essa A, Lenstra JA, Wang X, Jiang Y (2023). Genomic analysis of indigenous goats in Southwest Asia reveals evidence of ancient adaptive introgression related to desert climate. Zoological Research 44(1):20-29 [doi:10.24272/j.issn.2095-8137.2022.242](https://doi.org/10.24272/j.issn.2095-8137.2022.242) · [evidence](sample_qc/papers.md#prjna801057)
- **1 sample** · [PRJNA941958](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA941958)
  - Wu H, Yi Q, Ma W, Yan L, Guan S, Wang L, Yang G, Tan X, Ji P, Liu G (2023). Genome-wide analysis for the melatonin trait associated genes and SNPs in dairy goat (Capra hircus) as the molecular breeding markers. Frontiers in Genetics 14:1118367 [doi:10.3389/fgene.2023.1118367](https://doi.org/10.3389/fgene.2023.1118367) · [evidence](sample_qc/papers.md#prjna941958)

</details>

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 9925](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=9925) |
| Reference | T2T-goat2.0 · `GCA_041735815.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 17 sheet rows · 17 samples · 31 contigs |
| Depth | Median and range of mean mapped read depth across 15 samples passing individual QC |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
