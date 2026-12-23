<!-- congen:begin body -->
# *Cuculus canorus*

Population-genomic variant calls for 323 *Cuculus canorus* samples ([NCBI taxon 55661](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=55661)), produced by snpArcher against `GCA_017976375.1` and published on GenomeArk.

> [!IMPORTANT]
> **PASS** · validated 2026-12-03 · `GCA_017976375.1`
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
| Reference assembly | [`GCA_017976375.1`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_017976375.1/) — bCucCan1.pri, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 323 across 530 sheet rows, all from SRA runs |
| Pass sample QC | **306** of 323 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **248** of 323 · strict subset 230 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 121,907,737 |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Cuculus canorus |
| Paired RefSeq/GenBank accession | `GCF_017976375.1` |
| NCBI taxon | 55661 |
| Contigs in the VCF | 151 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.24 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-23. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

**248 of 323** samples in the default cohort across 3 populations; **306 of 323** pass QC; **230** in the strict subset (default cohort with `dna_quality = pass`).

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| Western Eurasia | 193 | 183 | 183 | 164 | 148 |
| Eastern Asia | 105 | 101 | 101 | 71 | 71 |
| Southwest China (bakeri) | 21 | 20 | 20 | 11 | 11 |
| *Unassigned* | 4 | 2 | 2 | 2 | 0 |
| **Total** | 323 | 306 | 306 | 248 | 230 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (75):** 55 relatedness · 17 QC failure · 3 DNA quality. Each sample's reason is in the [summary](sample_qc/README.md).

> [!WARNING]
> **2 open decisions.** They must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC18](sample_qc/decisions.md#dec18) · Should first-degree relatives (likely offspring) of the genome individual be kept out of the default cohort like its parents? *interim: no; POLICY 38 names only the genome individual and its parents, so they stay eligible and ordinary sibling pruning keeps one (SAMN16824919).* (2 samples)
> - [DEC22](sample_qc/decisions.md#dec22) · May a same-genome pair whose records disagree on nest coordinates (13 km) keep one representative with provenance reduced to the shared detail, or are the records irreconcilable (drop both)? *interim: keep SAMN18520290 with country-only provenance (DEC17).* (2 samples)

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.
>
> DNA quality among samples that pass QC: 284 pass · 19 pass with notes · 3 pass with concern. The strict subset keeps default cohort members with `dna_quality = pass`.

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [51,360 measured pairs](sample_qc/kinship.tsv) · [plot](sample_qc/figures/relatedness.png) · [630 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 306 samples that pass QC</summary>

**Mean depth 13.4×** (IQR 11.7–15.0), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 5–10× | 47 | ████████ |
| 10–15× | 183 | ██████████████████████████████ |
| 15–20× | 70 | ███████████ |
| 20–30× | 3 | █ |
| 30–40× | 1 | █ |
| 40–60× | 0 |  |
| 60–100× | 2 | █ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 13.4× | 5.2× `SAMN35327862` – 68.4× `SAMN14427363` |
| Reads mapped | 99.5% | 74.8% `SAMN18521663` – 99.9% `SAMN18559842` |
| Properly paired | 97.4% | 73.4% `SAMN18521663` – 99.1% `SAMN18559842` |
| Missingness F_MISS | 0.041 | 0.025 `SAMN14427352` – 0.207 `SAMN35327862` |
| Inbreeding coefficient F | 0.106 | -0.078 `SAMN15783693` – 0.419 `SAMN35327862` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_017976375.1`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 316 of 323 samples (3 of 4 BioProjects).

- **[PRJNA614488](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA614488)** · 263 samples · Cuckoo Population Genetics
  - Merondun J, Fossøy F, Meshcheryagina S, Atkinson P, Bachurin G, Bulyuk V, Fenchuk V, Golovatin M, Hewson C, Honza M, Markovets M, Moskát C, Owens GL, Procházka P, Red'kin Y, Rutila J, Šulc M, Thorup K, Stokke BG, Liang W, Wolf JBW (2025). Genomic architecture of egg mimicry and its consequences for speciation in parasitic cuckoos. Science 390(6772):527-532 [doi:10.1126/science.adt9355](https://doi.org/10.1126/science.adt9355) · 260 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna614488-1)
  - Merondun J (2024). Interplay of genetic and epigenetic variation in evolutionary processes. Dissertation, LMU München, Fakultät für Biologie (Chapter on cuckoo host specialization, an author version of the P1 study) [doi:10.5282/edoc.33681](https://doi.org/10.5282/edoc.33681) · 1 sample of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna614488-2)
  - Merondun J, Fossøy F, Meshcheryagina S, Atkinson P, Bachurin G, Bulyuk V, Fenchuk V, Golovatin M, Hewson C, Honza M, Markovets M, Moskát C, Owens GL, Procházka P, Red'kin Y, Rutila J, Šulc M, Thorup K, Stokke BG, Liang W, Wolf JBW (2025). Genomic architecture of egg mimicry and its consequences for speciation in parasitic cuckoos. Science 390(6772):527-532 [doi:10.1126/science.adt9355](https://doi.org/10.1126/science.adt9355) · 2 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna614488-3)
- **[PRJNA973617](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA973617)** · 52 samples · Cuculus Plumage Genomics
  - Merondun J, Marques CI, Andrade P, Meshcheryagina S, Galván I, Afonso S, Alves JM, Araújo PM, Bachurin G, Balacco J, Bán M, Fedrigo O, Formenti G, Fossøy F, Fülöp A, Golovatin M, Granja S, Hewson C, Honza M, Howe K, Larson G, Marton A, Moskát C, Mountcastle J, Procházka P, Red'kin Y, Sims Y, Šulc M, Tracey A, Wood JMD, Jarvis ED, Hauber ME, Carneiro M, Wolf JBW (2024). Evolution and genetic architecture of sex-limited polymorphism in cuckoos. Science Advances 10(17):eadl5255 [doi:10.1126/sciadv.adl5255](https://doi.org/10.1126/sciadv.adl5255) · 49 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna973617-1)
  - Merondun J, Fossøy F, Meshcheryagina S, Atkinson P, Bachurin G, Bulyuk V, Fenchuk V, Golovatin M, Hewson C, Honza M, Markovets M, Moskát C, Owens GL, Procházka P, Red'kin Y, Rutila J, Šulc M, Thorup K, Stokke BG, Liang W, Wolf JBW (2025). Genomic architecture of egg mimicry and its consequences for speciation in parasitic cuckoos. Science 390(6772):527-532 [doi:10.1126/science.adt9355](https://doi.org/10.1126/science.adt9355) · 3 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna973617-2)
- **[PRJNA1170948](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1170948)** · 7 samples · Cuculus Migratory Genetics
  - *no publication found* · [evidence](sample_qc/papers.md#prjna1170948)
- **[PRJNA212870](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA212870)** · 1 sample · Cuculus canorus Genome sequencing and assembly
  - Zhang G, Li B, Li C, Gilbert MTP, Jarvis ED, Wang J, Avian Genome Consortium (2014). Comparative genomic data of the Avian Phylogenomics Project. GigaScience 3:26 [doi:10.1186/2047-217X-3-26](https://doi.org/10.1186/2047-217X-3-26) · [evidence](sample_qc/papers.md#prjna212870)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_017976375.1/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/birds/cuculus-canorus
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# the default cohort (248 samples)
awk -F'\t' 'NR > 1 && $3 == "yes" { print $1 }' unrelated.tsv > default.txt

# the strict subset: default cohort with dna_quality = pass (230 samples)
awk -F'\t' 'NR == FNR { if (FNR > 1 && $3 == "yes") keep[$1] = 1; next } FNR > 1 && ($1 in keep) && $4 == "pass" { print $1 }' unrelated.tsv sample_qc.tsv > strict.txt

# every sample that passes QC (306 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# wild or possibly wild samples that pass QC (306 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" && ($5 == "wild" || $5 == "wild (possible)") { print $1 }' sample_qc.tsv > wild.txt

# the VCF with only the samples in one list; reads the whole 249.5 GiB file
bcftools view -S default.txt -Oz -o cuculus-canorus.default.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_017976375.1/vcfs/filtered.vcf.gz

# alignments for the default cohort, 2059.4 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_017976375.1/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_017976375.1/bams/$s.bam.csi" ./bams/
done < default.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 159.7 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 1.1 MiB | index for the above |
| [`filtered.vcf.gz`][vcfs/filtered.vcf.gz] | 249.5 GiB | filtered calls |
| [`filtered.vcf.gz.tbi`][vcfs/filtered.vcf.gz.tbi] | 1.1 MiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 1.3 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 21.8 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 2754.6 GiB | 646 objects — alignments and indexes |

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_017976375.1/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_017976375.1/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_017976375.1/callable_sites/ ./callable_sites/
```

> [!WARNING]
> `callable_sites/` also holds `callable_loci.zarr/`, `depths/`, `depths.zarr/` and `genmap_index/` — zarr stores of thousands of small objects each.
>
> Nothing here lists or sizes them, so the sizes above are a lower bound, and a recursive `sync` without the `--exclude` above will pull all of them.

<details>
<summary>The other 10 published files</summary>

|  | Size |
|---|---:|
| [`qc/qc_report.tsv`][qc/qc_report.tsv] | 29.6 KiB |
| [`qc/individuals.idepth`][qc/individuals.idepth] | 9.8 KiB |
| [`qc/individuals.het`][qc/individuals.het] | 16.1 KiB |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 13.6 KiB |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 4.1 KiB |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 5.3 KiB |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 0 B |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 1.3 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 147.8 MiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 62 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_017976375.1/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_017976375.1/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_017976375.1/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_017976375.1/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_017976375.1/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_017976375.1/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_017976375.1/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_017976375.1/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_017976375.1/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_017976375.1/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_017976375.1/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_017976375.1/qc/qc_report.tsv
[vcfs/filtered.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_017976375.1/vcfs/filtered.vcf.gz
[vcfs/filtered.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_017976375.1/vcfs/filtered.vcf.gz.tbi
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_017976375.1/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_017976375.1/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
