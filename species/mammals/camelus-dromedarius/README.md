<!-- congen:begin body -->
# *Camelus dromedarius*

Population-genomic variant calls for 109 *Camelus dromedarius* samples ([NCBI taxon 9838](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=9838)), produced by snpArcher against `GCA_036321535.1` and published on GenomeArk.

> [!CAUTION]
> **PASS** · validated 2026-12-03 · `GCA_036321535.1`
>
> Metadata agrees with the data published on GenomeArk.
>
> **Sample QC** · **Unreviewed: awaiting human review**. The default cohort, exclusions and source papers were prepared by AI review agents and may change. See [Sample QC](#sample-qc).
>
> **Sample QC** · no sample is in the default cohort (101 of 109 pass QC). See [Sample QC](#sample-qc).
>
> Full report: [`VALIDATION.md`](VALIDATION.md) · check definitions: [`CHECKS.md`](../../../CHECKS.md) · baseline description: [`README.txt`](README.txt)

## Dataset

|  |  |
|---|---|
| Clade | mammals |
| Reference assembly | [`GCA_036321535.1`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_036321535.1/) — mCamDro1.pat, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 109 across 136 sheet rows, all from SRA runs |
| Pass sample QC | **101** of 109 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **0** of 109 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 37,570,670 |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Camelus dromedarius |
| Paired RefSeq/GenBank accession | `GCF_036321535.1` |
| NCBI taxon | 9838 |
| Contigs in the VCF | 172 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.24 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-21. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

> [!CAUTION]
> **No sample is in the default cohort.** 101 samples pass QC, but none is wild or possibly wild.

**101 of 109** pass QC. The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| Arabian Peninsula | 90 | 86 | 0 | 0 | 0 |
| *Unassigned* | 19 | 15 | 0 | 0 | 0 |
| **Total** | 109 | 101 | 0 | 0 | 0 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (109):** 101 sample type · 8 QC failure. Each sample's reason is in the [summary](sample_qc/README.md).

> [!WARNING]
> **1 open decision.** It must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC9](sample_qc/decisions.md#dec9) · Should the Sample_199 genome (also SAMN25390691), whose Bactrian-marker tracts cover about 228 Mb with a 55 Mb tract, be flagged as a recent backcross rather than noted as introgression? *interim: introgression note only, no hybrid flag.* (2 samples)

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.
>
> DNA quality among samples that pass QC: 99 pass · 2 pass with notes.

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [5,778 measured pairs](sample_qc/kinship.tsv) of 5,886 possible; an unmeasured pair is not evidence of unrelatedness · [plot](sample_qc/figures/relatedness.png) · [108 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 101 samples that pass QC</summary>

**Mean depth 19.7×** (IQR 12.2–22.6), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 5–10× | 10 | ███████ |
| 10–15× | 26 | ███████████████████ |
| 15–20× | 17 | ████████████ |
| 20–30× | 42 | ██████████████████████████████ |
| 30–40× | 6 | ████ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 19.7× | 8.1× `SAMEA114604919` – 36.6× `SAMN07962184` |
| Reads mapped | 99.4% | 97.8% `SAMN26082892` – 99.6% `SAMEA114604919` |
| Properly paired | 97.2% | 94.2% `SAMEA114604946` – 98.6% `SAMEA114626135` |
| Missingness F_MISS | 0.176 | 0.080 `SAMN39296381` – 0.335 `SAMN26082893` |
| Inbreeding coefficient F | 0.109 | -2.439 `SAMN26082892` – 0.330 `SAMN03365961` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_036321535.1`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 105 of 109 samples (14 of 17 BioProjects).

- **[PRJEB67314](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB67314)** · 30 samples · dromedary samples from the Southeast Arabian Peninsula in Oman; 10 from Muscat, 14 from Al-Batinah, and 5 from Al-Sharqiya, were investigated to assess their genetic relationship and to define candidate signatures of positive selection.
  - Al Abri M, Alfoudari A, Mohammad Z, Almathen F, Al-Marzooqi W, Al-Hajri S, Al-Amri M, Bahbahani H (2023). Assessing genetic diversity and defining signatures of positive selection on the genome of dromedary camels from the southeast of the Arabian Peninsula. Frontiers in Veterinary Science 10:1296610 [doi:10.3389/fvets.2023.1296610](https://doi.org/10.3389/fvets.2023.1296610) · [evidence](sample_qc/papers.md#prjeb67314)
- **[PRJEB66318](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB66318)** · 21 samples · signatures of selection on dromedary genome
  - Bahbahani H, Alfoudari A, Al-Ateeqi A, Al Abri M, Almathen F (2024). Positive selection footprints and haplotype distribution in the genome of dromedary camels. animal 18(3):101098 [doi:10.1016/j.animal.2024.101098](https://doi.org/10.1016/j.animal.2024.101098) · [evidence](sample_qc/papers.md#prjeb66318)
- **[PRJEB75021](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB75021)** · 15 samples · Copy number variations on the genome of dromedary camels
  - Bahbahani H, Mohammad Z, Al-Ateeqi A, Almathen F (2024). A comprehensive map of copy number variations in dromedary camels based on whole genome sequence data. Scientific Reports 14:25573 [doi:10.1038/s41598-024-77773-0](https://doi.org/10.1038/s41598-024-77773-0) · [evidence](sample_qc/papers.md#prjeb75021)
- **[PRJEB82798](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB82798)** · 11 samples · signatures of selection in racing camels
  - Bahbahani H, Mohammad Z, Alfoudari A, Al Abri M (2025). Genomic insights into racing camels: inbreeding levels and positive selection linked to athletic traits. animal 19(4):101467 [doi:10.1016/j.animal.2025.101467](https://doi.org/10.1016/j.animal.2025.101467) · [evidence](sample_qc/papers.md#prjeb82798)
- **[PRJEB15365](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB15365)** · 9 samples · A frameshift mutation in KIT is associated with white spotting in the Arabian camel.
  - Holl H, Isaza R, Mohamoud Y, Ahmed A, Almathen F, Youcef C, Gaouar S, Antczak DF, Brooks S (2017). A frameshift mutation in KIT is associated with white spotting in the Arabian camel. Genes 8(3):102 [doi:10.3390/genes8030102](https://doi.org/10.3390/genes8030102) · [evidence](sample_qc/papers.md#prjeb15365)
- **[PRJNA276064](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA276064)** · 9 samples · Genome resequencing of Old World camels
  - Fitak RR, Mohandesan E, Corander J, Yadamsuren A, Chuluunbat B, Abdelhadi O, Raziq A, Nagy P, Walzer C, Faye B, Burger PA (2020). Genomic signatures of domestication in Old World camels. Communications Biology 3:316 [doi:10.1038/s42003-020-1039-5](https://doi.org/10.1038/s42003-020-1039-5) · [evidence](sample_qc/papers.md#prjna276064)
- **[PRJNA383081](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA383081)** · 4 samples · Bactrian camel genome sequencing
  - Ming L, Yuan L, Yi L, Ding G, Hasi S, Chen G, Jambl T, Hedayat-Evright N, et al. (2020). Whole-genome sequencing of 128 camels across Asia reveals origin and migration of domestic Bactrian camels. Communications Biology 3:1 [doi:10.1038/s42003-019-0734-6](https://doi.org/10.1038/s42003-019-0734-6) · [evidence](sample_qc/papers.md#prjna383081)
- **[PRJNA808262](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA808262)** · 2 samples · Camel genome sequencing; introgression
  - *no publication found* · [evidence](sample_qc/papers.md#prjna808262)
- **[PRJNA1141624](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1141624)** · 1 sample · Camelus dromedarius (Arabian camel) genome, mCamDro2, sequence data
  - *no publication found* · [evidence](sample_qc/papers.md#prjna1141624)
- **[PRJNA1141699](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1141699)** · 1 sample · Camelus dromedarius (Arabian camel) genome, mCamDro3, sequence data
  - *no publication found* · [evidence](sample_qc/papers.md#prjna1141699)
- **[PRJNA234474](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA234474)** · 1 sample · Camelus dromedarius breed:Arabia Genome sequencing and assembly
  - Wu H, Guang X, Al-Fageeh MB, Cao J, Pan S, Zhou H, Zhang L, Abutarboush MH, et al. (2014). Camelid genomes reveal evolution and adaptation to desert environments. Nature Communications 5:5188 [doi:10.1038/ncomms6188](https://doi.org/10.1038/ncomms6188) · [evidence](sample_qc/papers.md#prjna234474)
- **[PRJNA269274](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA269274)** · 1 sample · Camelus dromedarius breed:African Genome sequencing and assembly
  - Fitak RR, Mohandesan E, Corander J, Burger PA (2016). The de novo genome assembly and annotation of a female domestic dromedary of North African origin. Molecular Ecology Resources 16(1):314-324 [doi:10.1111/1755-0998.12443](https://doi.org/10.1111/1755-0998.12443) · [evidence](sample_qc/papers.md#prjna269274)
- **[PRJNA310822](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA310822)** · 1 sample · Camelus dromedarius Genome sequencing
  - Alim FZD, Romanova EV, Tay YL, Rahman AYbA, Chan KG, Hong KW, Rogers M, Southey BR, et al. (2019). Seasonal adaptations of the hypothalamo-neurohypophyseal system of the dromedary camel. PLoS ONE 14(6):e0216679 [doi:10.1371/journal.pone.0216679](https://doi.org/10.1371/journal.pone.0216679) · [evidence](sample_qc/papers.md#prjna310822)
- **[PRJNA416695](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA416695)** · 1 sample · Camelus dromedarius isolate:Yazd Station | breed:Yazdi Raw sequence reads
  - Khalkhali-Evrigh R, Hafezian SH, Hedayat-Evrigh N, Farhadi A, Bakhtiarizadeh MR (2018). Genetic variants analysis of three dromedary camels using whole genome sequencing data. PLoS ONE 13(9):e0204028 [doi:10.1371/journal.pone.0204028](https://doi.org/10.1371/journal.pone.0204028) · [evidence](sample_qc/papers.md#prjna416695)
- **[PRJNA416700](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA416700)** · 1 sample · Camelus dromedarius breed:Trodi Raw sequence reads
  - Khalkhali-Evrigh R, Hafezian SH, Hedayat-Evrigh N, Farhadi A, Bakhtiarizadeh MR (2018). Genetic variants analysis of three dromedary camels using whole genome sequencing data. PLoS ONE 13(9):e0204028 [doi:10.1371/journal.pone.0204028](https://doi.org/10.1371/journal.pone.0204028) · [evidence](sample_qc/papers.md#prjna416700)
- **[PRJNA510735](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA510735)** · 1 sample · Camelus bactrianus Raw sequence reads
  - Felkel S, Wallner B, Chuluunbat B, Yadamsuren A, Faye B, Brem G, Walzer C, Burger PA (2019). A first Y-chromosomal haplotype network to investigate male-driven population dynamics in domestic and wild Bactrian camels. Frontiers in Genetics 10:423 [doi:10.3389/fgene.2019.00423](https://doi.org/10.3389/fgene.2019.00423) · [evidence](sample_qc/papers.md#prjna510735)
- **[PRJNA801784](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA801784)** · 1 sample · Whole genome sequencing of camels
  - Khalkhali-Evrigh R, Hedayat N, Ming L, Jirimutu (2022). Identification of selection signatures in Iranian dromedary and Bactrian camels using whole genome sequencing data. Scientific Reports 12:9653 [doi:10.1038/s41598-022-14376-7](https://doi.org/10.1038/s41598-022-14376-7) · [evidence](sample_qc/papers.md#prjna801784)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_036321535.1/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/mammals/camelus-dromedarius
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# every sample that passes QC (101 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# the VCF with only the samples in one list; reads the whole 27.0 GiB file
bcftools view -S pass.txt -Oz -o camelus-dromedarius.pass.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036321535.1/vcfs/filtered.vcf.gz

# alignments for every sample that passes QC, 2065.0 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_036321535.1/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_036321535.1/bams/$s.bam.csi" ./bams/
done < pass.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 18.8 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 2.0 MiB | index for the above |
| [`filtered.vcf.gz`][vcfs/filtered.vcf.gz] | 27.0 GiB | filtered calls |
| [`filtered.vcf.gz.tbi`][vcfs/filtered.vcf.gz.tbi] | 2.0 MiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 6.5 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 10.9 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 2230.5 GiB | 218 objects — alignments and indexes |

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036321535.1/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_036321535.1/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_036321535.1/callable_sites/ ./callable_sites/
```

> [!WARNING]
> `callable_sites/` also holds `callable_loci.zarr/`, `depths/`, `depths.zarr/` and `genmap_index/` — zarr stores of thousands of small objects each.
>
> Nothing here lists or sizes them, so the sizes above are a lower bound, and a recursive `sync` without the `--exclude` above will pull all of them.

<details>
<summary>The other 10 published files</summary>

|  | Size |
|---|---:|
| [`qc/qc_report.tsv`][qc/qc_report.tsv] | 10.3 KiB |
| [`qc/individuals.idepth`][qc/individuals.idepth] | 3.4 KiB |
| [`qc/individuals.het`][qc/individuals.het] | 5.5 KiB |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 4.5 KiB |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 1.5 KiB |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 6.1 KiB |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 684 B |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 6.5 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 2.8 GiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 62 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036321535.1/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036321535.1/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036321535.1/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036321535.1/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036321535.1/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036321535.1/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036321535.1/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036321535.1/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036321535.1/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036321535.1/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036321535.1/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036321535.1/qc/qc_report.tsv
[vcfs/filtered.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036321535.1/vcfs/filtered.vcf.gz
[vcfs/filtered.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036321535.1/vcfs/filtered.vcf.gz.tbi
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036321535.1/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036321535.1/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
