<!-- congen:begin body -->
# *Pogoniulus pusillus*

Population-genomic variant calls for 21 *Pogoniulus pusillus* samples ([NCBI taxon 488313](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=488313)), produced by snpArcher against `GCA_015220805.1` and published on GenomeArk.

> [!IMPORTANT]
> **PASS** · validated 2026-12-03 · `GCA_015220805.1`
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
| Reference assembly | [`GCA_015220805.1`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_015220805.1/) — bPogPus1.pri, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 21, all from SRA runs |
| Pass sample QC | **21** of 21 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **20** of 21 · strict subset 20 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 58,892,278 |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Pogoniulus pusillus |
| Paired RefSeq/GenBank accession | `GCF_015220805.1` |
| NCBI taxon | 488313 |
| Contigs in the VCF | 253 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.23.1 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-22. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

**20 of 21** samples in the default cohort across 2 populations; **21 of 21** pass QC; **20** in the strict subset (default cohort with `dna_quality = pass`).

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| Southern Africa (P. p. pusillus) | 10 | 10 | 10 | 10 | 10 |
| East Africa (P. p. affinis-uropygialis) | 10 | 10 | 10 | 10 | 10 |
| *Unassigned* | 1 | 1 | 1 | 0 | 0 |
| **Total** | 21 | 21 | 21 | 20 | 20 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (1):** 1 reference animal. Each sample's reason is in the [summary](sample_qc/README.md).

> [!WARNING]
> **1 open decision.** It must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC5](sample_qc/decisions.md#dec5) · Should the East African P. p. affinis and uropygialis birds share the default cohort with southern P. p. pusillus, given their deep genetic split and P2's remark that species limits may not follow the two-species taxonomy? *interim: yes. No other-species assignment (no independent identification: records, P2 and NCBI Taxonomy name them P. pusillus subspecies) and no divergent flag (the split matches documented subspecies, not genetics alone). Both lineages stay eligible and are separate populations. A human should confirm the taxonomic scope; flagging them would remove these ten from the default cohort.* (10 samples)

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.
>
> DNA quality among samples that pass QC: 20 pass · 1 pass with notes. The strict subset keeps default cohort members with `dna_quality = pass`.

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [210 measured pairs](sample_qc/kinship.tsv) · [23 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 21 samples that pass QC</summary>

**Mean depth 17.9×** (IQR 15.7–20.4), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 10–15× | 4 | ███████████ |
| 15–20× | 11 | ██████████████████████████████ |
| 20–30× | 4 | ███████████ |
| 30–40× | 1 | ███ |
| 40–60× | 1 | ███ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 17.9× | 12.0× `SAMN47555421` – 55.9× `SAMN15098508` |
| Reads mapped | 98.7% | 93.2% `SAMN47555421` – 99.5% `SAMN35984648` |
| Properly paired | 92.8% | 87.2% `SAMN15098508` – 97.2% `SAMN35984648` |
| Missingness F_MISS | 0.050 | 0.025 `SAMN35984767` – 0.209 `SAMN15098508` |
| Inbreeding coefficient F | 0.499 | 0.253 `SAMN47555428` – 0.723 `SAMN35984648` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_015220805.1`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 21 of 21 samples (3 of 3 BioProjects).

- **[PRJNA1241442](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1241442)** · 10 samples · Introgression across narrow contact zones shapes the genomic landscape of phylogenetic variation in an African bird clade
  - Rancilhac L, de Souza SG, Lukhele SM, Sebastianelli M, Ogolowa BO, Moysi M, Nikiforou C, Asfaw T, Downs CT, Brelsford A, vonHoldt BM, Kirschel ANG (2025) Introgression across narrow contact zones shapes the genomic landscape of phylogenetic variation in an African bird clade. Systematic Biology 74(6):935-951 [doi:10.1093/sysbio/syaf033](https://doi.org/10.1093/sysbio/syaf033) · [evidence](sample_qc/papers.md#prjna1241442)
- **[PRJNA987636](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA987636)** · 10 samples · A role for vocal rhythm in speciation
  - Sebastianelli M, Lukhele SM, Secomandi S, de Souza SG, Haase B, Moysi M, Nikiforou C, Hutfluss A, Mountcastle J, Balacco J, Pelan S, Chow W, Fedrigo O, Downs CT, Monadjem A, Dingemanse NJ, Jarvis ED, Brelsford A, vonHoldt BM, Kirschel ANG (2024) A genomic basis of vocal rhythm in birds. Nature Communications 15:3095 [doi:10.1038/s41467-024-47305-5](https://doi.org/10.1038/s41467-024-47305-5) · [evidence](sample_qc/papers.md#prjna987636)
- **[PRJNA1008668](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1008668)** · 1 sample · Pogoniulus pusillus (red-fronted tinkerbird) genome, bPogPus1, sequence data
  - Sebastianelli M, Lukhele SM, Secomandi S, de Souza SG, Haase B, Moysi M, Nikiforou C, Hutfluss A, Mountcastle J, Balacco J, Pelan S, Chow W, Fedrigo O, Downs CT, Monadjem A, Dingemanse NJ, Jarvis ED, Brelsford A, vonHoldt BM, Kirschel ANG (2024) A genomic basis of vocal rhythm in birds. Nature Communications 15:3095 [doi:10.1038/s41467-024-47305-5](https://doi.org/10.1038/s41467-024-47305-5) · [evidence](sample_qc/papers.md#prjna1008668)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_015220805.1/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/birds/pogoniulus-pusillus
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# the default cohort (20 samples)
awk -F'\t' 'NR > 1 && $3 == "yes" { print $1 }' unrelated.tsv > default.txt

# the strict subset: default cohort with dna_quality = pass (20 samples)
awk -F'\t' 'NR == FNR { if (FNR > 1 && $3 == "yes") keep[$1] = 1; next } FNR > 1 && ($1 in keep) && $4 == "pass" { print $1 }' unrelated.tsv sample_qc.tsv > strict.txt

# every sample that passes QC (21 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# wild or possibly wild samples that pass QC (21 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" && ($5 == "wild" || $5 == "wild (possible)") { print $1 }' sample_qc.tsv > wild.txt

# the VCF with only the samples in one list; reads the whole 9.2 GiB file
bcftools view -S default.txt -Oz -o pogoniulus-pusillus.default.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015220805.1/vcfs/raw.vcf.gz

# alignments for the default cohort, 202.4 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_015220805.1/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_015220805.1/bams/$s.bam.csi" ./bams/
done < default.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 9.2 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 1.1 MiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 5.7 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 8.6 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 249.8 GiB | 42 objects — alignments and indexes |

This run did not produce `filtered.vcf.gz`.

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015220805.1/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_015220805.1/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_015220805.1/callable_sites/ ./callable_sites/
```

> [!WARNING]
> `callable_sites/` also holds `callable_loci.zarr/`, `depths/`, `depths.zarr/` and `genmap_index/` — zarr stores of thousands of small objects each.
>
> Nothing here lists or sizes them, so the sizes above are a lower bound, and a recursive `sync` without the `--exclude` above will pull all of them.

<details>
<summary>The other 10 published files</summary>

|  | Size |
|---|---:|
| [`qc/qc_report.tsv`][qc/qc_report.tsv] | 2.1 KiB |
| [`qc/individuals.idepth`][qc/individuals.idepth] | 653 B |
| [`qc/individuals.het`][qc/individuals.het] | 1.1 KiB |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 928 B |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 273 B |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 9.2 KiB |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 38.8 MiB |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 4.8 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 1.2 GiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 62 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015220805.1/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015220805.1/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015220805.1/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015220805.1/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015220805.1/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015220805.1/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015220805.1/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015220805.1/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015220805.1/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015220805.1/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015220805.1/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015220805.1/qc/qc_report.tsv
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015220805.1/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015220805.1/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
