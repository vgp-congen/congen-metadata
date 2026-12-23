<!-- congen:begin body -->
# *Oenanthe melanoleuca*

Population-genomic variant calls for 139 *Oenanthe melanoleuca* samples ([NCBI taxon 2939378](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=2939378)), produced by snpArcher against `GCA_029582105.1` and published on GenomeArk.

> [!IMPORTANT]
> **PASS** · validated 2026-12-03 · `GCA_029582105.1`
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
| Reference assembly | [`GCA_029582105.1`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_029582105.1/) — OMel1.0, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 139 across 190 sheet rows, all from SRA runs |
| Pass sample QC | **138** of 139 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **127** of 139 · strict subset 124 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 141,986,065 |
| ⚠︎ Accession | the config declares `GCF_029582105.1`; the data is published under `GCA_029582105.1` |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Oenanthe melanoleuca |
| Paired RefSeq/GenBank accession | `GCF_029582105.1` |
| NCBI taxon | 2939378 |
| Contigs in the VCF | 587 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.23.1 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-23. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

**127 of 139** samples in the default cohort across 2 populations; **138 of 139** pass QC; **124** in the strict subset (default cohort with `dna_quality = pass`).

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| Western O. melanoleuca | 39 | 39 | 39 | 38 | 38 |
| Caucasus-Iran hybrid zone | 90 | 90 | 90 | 89 | 86 |
| *Unassigned* | 10 | 9 | 9 | 0 | 0 |
| **Total** | 139 | 138 | 138 | 127 | 124 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (12):** 9 ancestry · 1 QC failure · 1 reference animal · 1 relatedness. Each sample's reason is in the [summary](sample_qc/README.md).

> [!WARNING]
> **2 open decisions.** They must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC6](sample_qc/decisions.md#dec6) · Should birds recorded as melanoleuca x pleschanka hybrids, or sampled in the old Caucasus-Iran hybrid zone, be withheld from the O. melanoleuca default cohort? *interim: no hybrid flag; retained if otherwise eligible, with the note "recorded as Oenanthe melanoleuca x Oenanthe pleschanka" on hybrid-labelled birds, a hybrid-zone note on Iranian birds and a separate Caucasus-Iran population so analysts can exclude them.* (92 samples)
> - [DEC8](sample_qc/decisions.md#dec8) · Do the records (western locality, O. melanoleuca) of SAMN42026606, SAMN42026430, SAMN42026620, SAMN42026503 and SAMN42026505 describe the DNA sequenced under them? *interim: unresolved; recorded localities and types kept with an attention note; the birds are withheld from the default cohort by the divergent flag (DEC7) and should not represent their sites.* (5 samples)

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.
>
> DNA quality among samples that pass QC: 135 pass · 3 pass with notes. The strict subset keeps default cohort members with `dna_quality = pass`.

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [9,453 measured pairs](sample_qc/kinship.tsv) of 9,591 possible; an unmeasured pair is not evidence of unrelatedness · [plot](sample_qc/figures/relatedness.png) · [221 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 138 samples that pass QC</summary>

**Mean depth 16.9×** (IQR 14.5–20.6), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 10–15× | 40 | ████████████████████ |
| 15–20× | 59 | ██████████████████████████████ |
| 20–30× | 13 | ███████ |
| 30–40× | 2 | █ |
| 40–60× | 18 | █████████ |
| 60–100× | 6 | ███ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 16.9× | 10.4× `SAMN42026477` – 64.8× `SAMN42026534` |
| Reads mapped | 98.7% | 93.6% `SAMN42026489` – 99.5% `SAMN42026511` |
| Properly paired | 88.0% | 80.0% `SAMN42026527` – 92.1% `SAMN42026511` |
| Missingness F_MISS | 0.221 | 0.184 `SAMN42026592` – 0.251 `SAMN42026630` |
| Inbreeding coefficient F | 0.021 | -0.145 `SAMN42026521` – 0.238 `SAMN42026630` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_029582105.1`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 139 of 139 samples (1 of 1 BioProjects).

- **[PRJNA1128009](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1128009)** · 139 samples · Population-wide whole genome re-sequencing of Oenanthe hispanica complex
  - Lutgen D, Peona V, Chase MA, Kakhki NA, Lammers F, de Souza SG, Ducrest AL, Burri M, Andriopoulos P, Lukhele SM, Moysi M, Yohannes E, Abbasov A, Albayrak T, Aliabadian M, Auchli N, Bontzorlos V, Christoforou I, Copete JL, Fulco E, Garcia JT, Javakhishvili Z, Kazazou A, Lei F, Liu Y, Paposhvili N, Patchett R, Péter Á, Ritter R, Sándor AD, Schneider F, Shurulinkov P, Sklyarenko S, Stumberger B, Tagiyev A, Uboldi A, Vogiatzis N, Taborsak-Lines F, Gruselius J, Yao L, Peichel CL, Suh A, Gagnaire PA, Kirschel ANG, Schweizer M, Schielzeth H, Burri R (2025). A mosaic of modular variation at a single gene underpins convergent plumage coloration. Science 390(6770):eado8005 (published 2025-10-16, PMID 41100596) [doi:10.1126/science.ado8005](https://doi.org/10.1126/science.ado8005) · [evidence](sample_qc/papers.md#prjna1128009)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_029582105.1/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/birds/oenanthe-melanoleuca
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# the default cohort (127 samples)
awk -F'\t' 'NR > 1 && $3 == "yes" { print $1 }' unrelated.tsv > default.txt

# the strict subset: default cohort with dna_quality = pass (124 samples)
awk -F'\t' 'NR == FNR { if (FNR > 1 && $3 == "yes") keep[$1] = 1; next } FNR > 1 && ($1 in keep) && $4 == "pass" { print $1 }' unrelated.tsv sample_qc.tsv > strict.txt

# every sample that passes QC (138 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# wild or possibly wild samples that pass QC (138 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" && ($5 == "wild" || $5 == "wild (possible)") { print $1 }' sample_qc.tsv > wild.txt

# the VCF with only the samples in one list; reads the whole 153.3 GiB file
bcftools view -S default.txt -Oz -o oenanthe-melanoleuca.default.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_029582105.1/vcfs/filtered.vcf.gz

# alignments for the default cohort, 2055.0 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_029582105.1/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_029582105.1/bams/$s.bam.csi" ./bams/
done < default.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 101.8 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 998.6 KiB | index for the above |
| [`filtered.vcf.gz`][vcfs/filtered.vcf.gz] | 153.3 GiB | filtered calls |
| [`filtered.vcf.gz.tbi`][vcfs/filtered.vcf.gz.tbi] | 1008.7 KiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 1.6 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 11.9 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 2204.4 GiB | 278 objects — alignments and indexes |

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_029582105.1/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_029582105.1/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_029582105.1/callable_sites/ ./callable_sites/
```

> [!WARNING]
> `callable_sites/` also holds `callable_loci.zarr/`, `depths/`, `depths.zarr/` and `genmap_index/` — zarr stores of thousands of small objects each.
>
> Nothing here lists or sizes them, so the sizes above are a lower bound, and a recursive `sync` without the `--exclude` above will pull all of them.

<details>
<summary>The other 10 published files</summary>

|  | Size |
|---|---:|
| [`qc/qc_report.tsv`][qc/qc_report.tsv] | 12.9 KiB |
| [`qc/individuals.idepth`][qc/individuals.idepth] | 4.2 KiB |
| [`qc/individuals.het`][qc/individuals.het] | 6.8 KiB |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 5.9 KiB |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 1.8 KiB |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 19.2 KiB |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 0 B |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 1.6 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 105.2 MiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 63 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_029582105.1/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_029582105.1/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_029582105.1/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_029582105.1/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_029582105.1/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_029582105.1/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_029582105.1/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_029582105.1/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_029582105.1/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_029582105.1/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_029582105.1/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_029582105.1/qc/qc_report.tsv
[vcfs/filtered.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_029582105.1/vcfs/filtered.vcf.gz
[vcfs/filtered.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_029582105.1/vcfs/filtered.vcf.gz.tbi
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_029582105.1/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_029582105.1/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
