<!-- congen:begin body -->
# *Anser erythropus*

Population-genomic variant calls for 24 *Anser erythropus* samples ([NCBI taxon 132586](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=132586)), produced by snpArcher against `GCA_965277985.1` and published on GenomeArk.

> [!IMPORTANT]
> **PASS** · validated 2026-12-03 · `GCA_965277985.1`
>
> Metadata agrees with the data published on GenomeArk.
>
> **Sample QC** · **Unreviewed: awaiting human review**. The default cohort, exclusions and source papers were prepared by AI review agents and may change. See [Sample QC](#sample-qc).
>
> Full report: [`VALIDATION.md`](VALIDATION.md) · check definitions: [`CHECKS.md`](../../../CHECKS.md) · baseline description: [`README.txt`](README.txt)

## Dataset

|  |  |
|---|---|
| Clade | birds |
| Reference assembly | [`GCA_965277985.1`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_965277985.1/) — bAnsEry1.hap1.1, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 24 across 26 sheet rows, all from SRA runs |
| Pass sample QC | **23** of 24 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **18** of 24 · strict subset 16 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 30,801,496 |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Anser erythropus |
| NCBI taxon | 132586 |
| Contigs in the VCF | 926 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.23.1 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-22. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

**18 of 24** samples in the default cohort across 2 populations; **23 of 24** pass QC; **16** in the strict subset (default cohort with `dna_quality = pass`).

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| Swedish (Fennoscandian, Swedish breeding population) | 11 | 11 | 11 | 10 | 8 |
| Russian and Norwegian (Western Main and Norwegian Fennoscandian) | 9 | 9 | 9 | 8 | 8 |
| *Unassigned* | 4 | 3 | 0 | 0 | 0 |
| **Total** | 24 | 23 | 20 | 18 | 16 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (6):** 3 sample type · 2 relatedness · 1 QC failure. Each sample's reason is in the [summary](sample_qc/README.md).

> [!WARNING]
> **1 open decision.** It must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC8](sample_qc/decisions.md#dec8) · Is NRM 20036732 (AnEr01U01b), a Swedish museum specimen with no locality, date or captive label, a wild bird? *interim: unknown (type_basis paper), no location; out of the default cohort. Alternative: wild (possible), which would add one Swedish candidate. An enquiry to the Swedish Museum of Natural History about the specimen history could settle it.* (1 sample)

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.
>
> DNA quality among samples that pass QC: 21 pass · 2 pass with notes. The strict subset keeps default cohort members with `dna_quality = pass`.

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [276 measured pairs](sample_qc/kinship.tsv) · [plot](sample_qc/figures/relatedness.png) · [33 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 23 samples that pass QC</summary>

**Mean depth 13.9×** (IQR 11.8–18.7), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 5–10× | 1 | ██ |
| 10–15× | 13 | ██████████████████████████████ |
| 15–20× | 6 | ██████████████ |
| 20–30× | 3 | ███████ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 13.9× | 8.6× `SAMEA7456492` – 22.6× `SAMEA7456497` |
| Reads mapped | 99.2% | 98.3% `SAMEA7456501` – 99.6% `SAMEA112262534` |
| Properly paired | 98.3% | 97.5% `SAMEA7456501` – 98.6% `SAMEA112262534` |
| Missingness F_MISS | 0.045 | 0.029 `SAMEA112262532` – 0.058 `SAMEA104378304` |
| Inbreeding coefficient F | 0.039 | -0.029 `SAMEA112262533` – 0.225 `SAMEA7456492` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_965277985.1`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 24 of 24 samples (3 of 3 BioProjects).

- **[PRJEB40857](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB40857)** · 20 samples · Whole genome sequencing of several lesser white-fronted goose (Anser erythropus) from diverse locations.
  - Díez-del-Molino D, von Seth J, Gyllenstrand N, Widemo F, Liljebäck N, Svensson M, Sjögren-Gulve P, Dalén L (2020). Population genomics reveals lack of greater white-fronted introgression into the Swedish lesser white-fronted goose. Scientific Reports 10:18347 [doi:10.1038/s41598-020-75315-y](https://doi.org/10.1038/s41598-020-75315-y) · [evidence](sample_qc/papers.md#prjeb40857)
- **[PRJEB35788](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB35788)** · 3 samples · Recent introgression between Taiga Bean Goose and Tundra Bean Goose results in a largely homogeneous landscape of genetic differentiation
  - Ottenburghs J, Honka J, Heikkinen ME, Madsen J, Müskens GJDM, Ellegren H (2023). Highly differentiated loci resolve phylogenetic relationships in the Bean Goose complex. BMC Ecology and Evolution 23:2 [doi:10.1186/s12862-023-02103-3](https://doi.org/10.1186/s12862-023-02103-3) · [evidence](sample_qc/papers.md#prjeb35788)
- **[PRJEB20373](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB20373)** · 1 sample · A Phylogenomic Perspective on the Evolutionary History of the True Geese
  - Ottenburghs J, Megens HJ, Kraus RHS, van Hooft P, van Wieren SE, Crooijmans RPMA, Ydenberg RC, Groenen MAM, Prins HHT (2017). A history of hybrids? Genomic patterns of introgression in the True Geese. BMC Evolutionary Biology 17:201 [doi:10.1186/s12862-017-1048-2](https://doi.org/10.1186/s12862-017-1048-2) · [evidence](sample_qc/papers.md#prjeb20373)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_965277985.1/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/birds/anser-erythropus
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# the default cohort (18 samples)
awk -F'\t' 'NR > 1 && $3 == "yes" { print $1 }' unrelated.tsv > default.txt

# the strict subset: default cohort with dna_quality = pass (16 samples)
awk -F'\t' 'NR == FNR { if (FNR > 1 && $3 == "yes") keep[$1] = 1; next } FNR > 1 && ($1 in keep) && $4 == "pass" { print $1 }' unrelated.tsv sample_qc.tsv > strict.txt

# every sample that passes QC (23 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# wild or possibly wild samples that pass QC (20 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" && ($5 == "wild" || $5 == "wild (possible)") { print $1 }' sample_qc.tsv > wild.txt

# the VCF with only the samples in one list; reads the whole 5.7 GiB file
bcftools view -S default.txt -Oz -o anser-erythropus.default.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965277985.1/vcfs/raw.vcf.gz

# alignments for the default cohort, 209.3 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_965277985.1/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_965277985.1/bams/$s.bam.bai" ./bams/
done < default.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 5.7 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 1.1 MiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 4.1 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 8.6 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 306.0 GiB | 48 objects — alignments and indexes |

This run did not produce `filtered.vcf.gz`.

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965277985.1/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_965277985.1/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_965277985.1/callable_sites/ ./callable_sites/
```

> [!WARNING]
> `callable_sites/` also holds `callable_loci.zarr/`, `depths/`, `depths.zarr/` and `genmap_index/` — zarr stores of thousands of small objects each.
>
> Nothing here lists or sizes them, so the sizes above are a lower bound, and a recursive `sync` without the `--exclude` above will pull all of them.

<details>
<summary>The other 10 published files</summary>

|  | Size |
|---|---:|
| [`qc/qc_report.tsv`][qc/qc_report.tsv] | 2.4 KiB |
| [`qc/individuals.idepth`][qc/individuals.idepth] | 747 B |
| [`qc/individuals.het`][qc/individuals.het] | 1.2 KiB |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 1.0 KiB |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 320 B |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 35.5 KiB |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 59.3 MiB |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 3.2 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 2.3 GiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 62 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965277985.1/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965277985.1/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965277985.1/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965277985.1/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965277985.1/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965277985.1/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965277985.1/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965277985.1/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965277985.1/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965277985.1/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965277985.1/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965277985.1/qc/qc_report.tsv
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965277985.1/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965277985.1/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
