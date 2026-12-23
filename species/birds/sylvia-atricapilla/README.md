<!-- congen:begin body -->
# *Sylvia atricapilla* · Blackcap

**Reference assembly**  [GCA_009819655.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_009819655.1/) · **bSylAtr1.pri** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**262 samples** · **22.3×** median depth (5.3–112.2×) · **137,299,078** sites · **252** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **157 of 252** default samples. Larger symbols indicate more samples at a site. **95** have only a place name. The PCA uses **252 fitted samples** and 39,985 SNPs. The detailed report includes 5 additional projections. The PCA fit and default cohort differ. [PCA membership](sample_qc/pca/pca_cohort.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Azores | Portugal | 13 | 13 | 5 |
| Canary Islands (La Palma) | Spain | 10 | 10 | 5 |
| Cape Verde | Cape Verde | 11 | 11 | 4 |
| Crete | Greece | 9 | 9 | 0 |
| Madeira | Portugal | 13 | 13 | 0 |
| Mallorca | Spain | 10 | 10 | 0 |
| continental migrants | Austria, Belgium, Denmark, France, Georgia … | 173 | 165 | 122 |
| continental residents | Morocco, Spain | 23 | 21 | 21 |
| **Total** | | **262** | **252** | **157** |

**Place names without coordinates** · Austria (4) · Belgium (1) · Belgium: Angre (1) · Belgium: Meaurain (2) · Cape Verde: Brava (1) · Cape Verde: Fogo (1) · Cape Verde: Santiago (1) · Cape Verde: Santo Antao (2) · Cape Verde: Sao Nicolau (2) · France: Forêt de Mormal (5) · France: Saint-Waast (1) · Georgia (11) · Germany: Baden-Württemberg, Radolfzell (5) · Greece: Crete (9) · Ireland: Dublin (1) · Portugal: Azores, Sao Miguel (5) · Portugal: Azores, Terceira (3) · Portugal: Madeira (13) · Spain: Canary Islands, La Palma (5) · Spain: Guadarrama (1) · Spain: Mallorca (10) · Sweden (2) · Sweden: Dalarna, Leksand (1) · Sweden: Lund, Krankesjön (3) · Sweden: Stockholm, Åkersberga (1) · United Kingdom: Brean (3) · United Kingdom: Plymouth (1). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

Island populations separate on PC1 (Azores, Cape Verde), PC2 (Mallorca) and PC3-PC4 (Crete); continental residents split from migrants on PC3; hollow points are close relatives set aside [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**257 of 262** pass sample QC. **252** enter the default cohort. 159 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [AAF1645](sample_qc/README.md#choosing-samples) | continental migrants | QC failure |
| [G05](sample_qc/README.md#choosing-samples) | continental migrants | relatedness |
| [OUT-0013](sample_qc/README.md#choosing-samples) | continental migrants | QC failure |
| [T012706](sample_qc/README.md#choosing-samples) | continental migrants | QC failure |
| [T012708](sample_qc/README.md#choosing-samples) | continental migrants | QC failure |
| [UCM003](sample_qc/README.md#choosing-samples) | continental migrants | relatedness |
| [UCM007](sample_qc/README.md#choosing-samples) | continental migrants | relatedness |
| [UCM123](sample_qc/README.md#choosing-samples) | continental migrants | relatedness |
| [UCM067](sample_qc/README.md#choosing-samples) | continental residents | relatedness |
| [UCM081](sample_qc/README.md#choosing-samples) | continental residents | QC failure |

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 262 samples**. The [cohort table](unrelated.tsv) identifies the 252 default samples by `sample_id`.

| File | Size | Contents |
|---|---:|---|
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009819655.1/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009819655.1/vcfs/filtered.vcf.gz.tbi) | 276.6 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009819655.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009819655.1/vcfs/raw.vcf.gz.tbi) | 186.8 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009819655.1/callable_sites/callable_sites.bed) | 1.5 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009819655.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009819655.1/qc/plink_input.vcf.gz.csi) | 161.2 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>Extract the default cohort across the whole genome with bcftools</strong></summary>

Run from this species directory with `unrelated.tsv` available locally. This reads the entire **276.6 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 252

base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009819655.1
bcftools view -S default.txt -Oz -o sylvia-atricapilla.default.vcf.gz \
  "$base/vcfs/filtered.vcf.gz"
bcftools index sylvia-atricapilla.default.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **5,951.3 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_009819655.1
sample=SAMEA114268080
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009819655.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009819655.1/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009819655.1/qc/qc_report.tsv) · [File inventory](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

<details>
<summary><strong>Studies and source matches for 6 BioProjects</strong></summary>

- **110 samples** · [PRJNA616371](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA616371)
  - Delmore K, Illera JC, Pérez-Tris J, Segelbacher G, Lugo Ramos JS, Durieux G, Ishigohoka J, Liedvogel M (2020). The evolutionary history and genomics of European blackcap migration. eLife 9:e54462 [doi:10.7554/eLife.54462](https://doi.org/10.7554/eLife.54462) · [evidence](sample_qc/papers.md#prjna616371)
- **79 samples** · [PRJEB65115](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB65115)
  - Delmore KE, Van Doren BM, Ullrich K, Curk T, van der Jeugd HP, Liedvogel M (2023). Structural genomic variation and migratory behavior in a wild songbird. Evolution Letters 7(6):401-412 [doi:10.1093/evlett/qrad040](https://doi.org/10.1093/evlett/qrad040) · [evidence](sample_qc/papers.md#prjeb65115)
- **69 samples** · [PRJEB66075](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB66075)
  - Ishigohoka J, Bascón-Cardozo K, Bours A, Fuß J, Rhie A, Mountcastle J, Haase B, Chow W, Collins J, Howe K, Uliano-Silva M, Fedrigo O, Jarvis ED, Pérez-Tris J, Illera JC, Liedvogel M (2024). Distinct patterns of genetic variation at low-recombining genomic regions represent haplotype structure. Evolution 78(12):1916-1935 [doi:10.1093/evolut/qpae117](https://doi.org/10.1093/evolut/qpae117) · [evidence](sample_qc/papers.md#prjeb66075)
- **2 samples** · [PRJNA579268](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA579268)
  - Sigeman H, Ponnikas S, Hansson B (2020). Whole-genome analysis across 10 songbird families within Sylvioidea reveals a novel autosome-sex chromosome fusion. Biology Letters 16(4):20200082 [doi:10.1098/rsbl.2020.0082](https://doi.org/10.1098/rsbl.2020.0082) · [evidence](sample_qc/papers.md#prjna579268)
- **1 sample** · [PRJNA545868](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA545868)
  - Feng S, Stiller J, Deng Y, Armstrong J, Fang Q, Reeve AH, Xie D, Chen G, Guo C, Faircloth BC, Petersen B, Wang Z, et al. (2020). Dense sampling of bird diversity increases power of comparative genomics. Nature 587:252-257 [doi:10.1038/s41586-020-2873-9](https://doi.org/10.1038/s41586-020-2873-9) · [evidence](sample_qc/papers.md#prjna545868)
- **1 sample** · [PRJNA607895](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA607895)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna607895)

</details>

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 48155](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=48155) |
| Reference | bSylAtr1.pri · `GCA_009819655.1` · paired RefSeq `GCF_009819655.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 1036 sheet rows · 262 samples · 190 contigs |
| Depth | Median and range across all 262 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
