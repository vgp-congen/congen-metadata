<!-- congen:begin body -->
# *Gasterosteus aculeatus*

Population-genomic variant calls for 31 *Gasterosteus aculeatus* samples ([NCBI taxon 69293](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=69293)), produced by snpArcher against `GCA_964276395.1` and published on GenomeArk.

> [!IMPORTANT]
> **PASS** · validated 2026-12-03 · `GCA_964276395.1`
>
> Metadata agrees with the data published on GenomeArk.
>
> **Sample QC** · **Unreviewed: awaiting human review**. The default cohort, exclusions and source papers were prepared by AI review agents and may change. See [Sample QC](#sample-qc).
>
> Full report: [`VALIDATION.md`](VALIDATION.md) · check definitions: [`CHECKS.md`](../../../CHECKS.md) · baseline description: [`README.txt`](README.txt)

## Dataset

|  |  |
|---|---|
| Clade | fishes |
| Reference assembly | [`GCA_964276395.1`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_964276395.1/) — fGasAcu3.hap1.1, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 31, all from SRA runs |
| Pass sample QC | **28** of 31 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **15** of 31 · strict subset 15 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 17,227,202 |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Gasterosteus aculeatus |
| Paired RefSeq/GenBank accession | `GCF_964276395.1` |
| NCBI taxon | 69293 |
| Contigs in the VCF | 130 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.23.1 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-21. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

**15 of 31** samples in the default cohort across 1 population; **28 of 31** pass QC; **15** in the strict subset (default cohort with `dna_quality = pass`).

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| St. Lawrence Estuary | 8 | 8 | 8 | 8 | 8 |
| *Unassigned* | 23 | 20 | 8 | 7 | 7 |
| **Total** | 31 | 28 | 16 | 15 | 15 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (16):** 12 sample type · 3 QC failure · 1 DNA quality. Each sample's reason is in the [summary](sample_qc/README.md).

> [!WARNING]
> **1 open decision.** It must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC6](sample_qc/decisions.md#dec6) · Which fish does run SRR9087176 (library A67643, registered to NID) come from, and what provenance should it carry? *interim: identity unresolved; the run probably belongs to one of the study's Vancouver Island fish (BAM, Bamfield Inlet, or BOT, Boot Lake) rather than the Swiss NID fish. Keep the sample ID and label, keep sample type wild (every plausible source was trapped in the wild), leave location and coordinates empty with both accounts in location_notes, flag identity uncertain, and assign no population. A human could confirm with the authors or by genotyping the other PRJNA525775 libraries.* (1 sample)

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.
>
> DNA quality among samples that pass QC: 27 pass · 1 pass with concern. The strict subset keeps default cohort members with `dna_quality = pass`.

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [406 measured pairs](sample_qc/kinship.tsv) · [plot](sample_qc/figures/relatedness.png) · [32 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 28 samples that pass QC</summary>

**Mean depth 12.8×** (IQR 10.6–15.0), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 5–10× | 5 | █████████ |
| 10–15× | 16 | ██████████████████████████████ |
| 15–20× | 5 | █████████ |
| 20–30× | 2 | ████ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 12.8× | 7.5× `SAMN51294185` – 23.9× `SAMEA4385625` |
| Reads mapped | 99.3% | 86.1% `SAMN08636013` – 99.7% `SAMN51294340` |
| Properly paired | 97.1% | 78.6% `SAMN11077409` – 98.2% `SAMN51294340` |
| Missingness F_MISS | 0.075 | 0.053 `SAMEA110143491` – 0.216 `SAMN11077409` |
| Inbreeding coefficient F | 0.358 | -0.061 `SAMD00813974` – 0.545 `SAMN39611410` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_964276395.1`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 30 of 31 samples (11 of 12 BioProjects).

- **[PRJNA1062151](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1062151)** · 13 samples · Fine-scale Recombination Variation Stickleback Nuclear Families
  - Venu V, Harjunmaa E, Dreau A, Brady S, Absher D, Kingsley DM, Jones FC (2024) Fine-scale contemporary recombination variation and its fitness consequences in adaptively diverging stickleback fish. Nature Ecology & Evolution 8:1337-1352 [doi:10.1038/s41559-024-02434-4](https://doi.org/10.1038/s41559-024-02434-4) · [evidence](sample_qc/papers.md#prjna1062151)
- **[PRJNA1327819](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1327819)** · 7 samples · Population Genetic Structure of Three-Spined Sticklebacks in the St. Lawrence: A Gradient of Change
  - Delaive S, Sylvestre F, Xuereb A, Lecomte L, Boyle B, Otis C, Bernatchez L, Derome N (2025) Population Genetic Structure of Three-Spined Sticklebacks in the St. Lawrence: A Gradient of Change. Ecology and Evolution 15:e71153 [doi:10.1002/ece3.71153](https://doi.org/10.1002/ece3.71153) · [evidence](sample_qc/papers.md#prjna1327819)
- **[PRJEB49185](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB49185)** · 2 samples · Evolution_of_meiotic_recombination_and_genomic_divergence_in_percomorph_fishes
  - Malinsky M, Talbi M, Zhou C, Maurer N, Sacco S, Shapiro B, Peichel CL, Seehausen O, et al. (2026) Hi-reComb: constructing recombination maps from bulk gamete Hi-C sequencing. Genetics iyaf150 [doi:10.1093/genetics/iyaf150](https://doi.org/10.1093/genetics/iyaf150) · [evidence](sample_qc/papers.md#prjeb49185)
- **[PRJDB18694](https://www.ncbi.nlm.nih.gov/bioproject/PRJDB18694)** · 1 sample · WGS of Kelsey Creek threespine stickleback population
  - *no publication found* · [evidence](sample_qc/papers.md#prjdb18694)
- **[PRJEB15181](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB15181)** · 1 sample · Region-wide and ecotype-specific differences in demographic histories of threespine stickleback populations, estimated from whole genome sequences
  - Liu S, Hansen MM, Jacobsen MW (2016) Region-wide and ecotype-specific differences in demographic histories of threespine stickleback populations, estimated from whole genome sequences. Molecular Ecology 25:5187-5202 [doi:10.1111/mec.13827](https://doi.org/10.1111/mec.13827) · [evidence](sample_qc/papers.md#prjeb15181)
- **[PRJNA1218656](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1218656)** · 1 sample · Population genomic study of the threespine stickleback hybrid zone in the Misty Lake watershed (Vancouver Island, Canada)
  - Baebler M, Haenel Q, Oke KB, Hendry AP, Berner D (2026) Hybridization but Minimal Introgression: Ecologically-Based Divergent Selection Maintains a Steep Hybrid Zone in Parapatric Stickleback Fish. Molecular Ecology 35:e70510 [doi:10.1111/mec.70510](https://doi.org/10.1111/mec.70510) · [evidence](sample_qc/papers.md#prjna1218656)
- **[PRJNA1329683](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1329683)** · 1 sample · Threespine stickleback from lakes with/without sculpin project
  - Roesti M, Groh JS, Jones FC, Peichel CL, Schluter D (2025) A species interaction kick-starts ecological speciation in allopatry. PNAS 122:e2506625122 [doi:10.1073/pnas.2506625122](https://doi.org/10.1073/pnas.2506625122) · [evidence](sample_qc/papers.md#prjna1329683)
- **[PRJNA204958](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA204958)** · 1 sample · Gasterosteus aculeatus Genome sequencing
  - Terekhanova NV, Logacheva MD, Penin AA, Neretina TV, Barmintseva AE, Bazykin GA, Kondrashov AS, Mugue NS (2014) Fast Evolution from Precast Bricks: Genomics of Young Freshwater Populations of Threespine Stickleback Gasterosteus aculeatus. PLoS Genetics 10:e1004696 [doi:10.1371/journal.pgen.1004696](https://doi.org/10.1371/journal.pgen.1004696) · [evidence](sample_qc/papers.md#prjna204958)
- **[PRJNA436966](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA436966)** · 1 sample · Gasterosteus aculeatus Raw sequence reads
  - Shanfelter AF, Archambeault SL, White MA (2019) Divergent Fine-Scale Recombination Landscapes between a Freshwater and Marine Population of Threespine Stickleback Fish. Genome Biology and Evolution 11:1552-1572 [doi:10.1093/gbe/evz090](https://doi.org/10.1093/gbe/evz090) · [evidence](sample_qc/papers.md#prjna436966)
- **[PRJNA525775](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA525775)** · 1 sample · Gasterosteus aculeatus Genome sequencing and assembly
  - Berner D, Roesti M, Bilobram S, Chan SK, Kirk H, Pandoh P, Taylor GA, Zhao Y, Jones SJM, DeFaveri J (2019) De Novo Sequencing, Assembly, and Annotation of Four Threespine Stickleback Genomes Based on Microfluidic Partitioned DNA Libraries. Genes 10:426 [doi:10.3390/genes10060426](https://doi.org/10.3390/genes10060426) · [evidence](sample_qc/papers.md#prjna525775)
- **[PRJNA671824](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA671824)** · 1 sample · Contemporary Alaskan Threespine Stickleback whole genome Pool-Seq
  - Roberts Kingman GA, Vyas DN, Jones FC, Brady SD, Chen HI, Reid K, Milhaven M, Bertino TS, et al. (2021) Predicting future from past: The genomic basis of recurrent and rapid stickleback evolution. Science Advances 7:eabg5285 [doi:10.1126/sciadv.abg5285](https://doi.org/10.1126/sciadv.abg5285) · [evidence](sample_qc/papers.md#prjna671824)
- **[PRJNA935671](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA935671)** · 1 sample · Intra-locus sexual conflict in the three-spined stickleback genome
  - Sylvestre F, Merot C, Normandeau E, Bernatchez L (2023) Searching for intra-locus sexual conflicts in the three-spined stickleback (Gasterosteus aculeatus) genome. Evolution 77:1667-1681 [doi:10.1093/evolut/qpad075](https://doi.org/10.1093/evolut/qpad075) · [evidence](sample_qc/papers.md#prjna935671)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_964276395.1/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/fishes/gasterosteus-aculeatus
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# the default cohort (15 samples)
awk -F'\t' 'NR > 1 && $3 == "yes" { print $1 }' unrelated.tsv > default.txt

# the strict subset: default cohort with dna_quality = pass (15 samples)
awk -F'\t' 'NR == FNR { if (FNR > 1 && $3 == "yes") keep[$1] = 1; next } FNR > 1 && ($1 in keep) && $4 == "pass" { print $1 }' unrelated.tsv sample_qc.tsv > strict.txt

# every sample that passes QC (28 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# wild or possibly wild samples that pass QC (16 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" && ($5 == "wild" || $5 == "wild (possible)") { print $1 }' sample_qc.tsv > wild.txt

# the VCF with only the samples in one list; reads the whole 3.7 GiB file
bcftools view -S default.txt -Oz -o gasterosteus-aculeatus.default.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964276395.1/vcfs/raw.vcf.gz

# alignments for the default cohort, 55.4 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_964276395.1/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_964276395.1/bams/$s.bam.csi" ./bams/
done < default.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 3.7 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 414.8 KiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 1.8 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 8.8 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 133.5 GiB | 62 objects — alignments and indexes |

This run did not produce `filtered.vcf.gz`.

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964276395.1/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_964276395.1/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_964276395.1/callable_sites/ ./callable_sites/
```

> [!WARNING]
> `callable_sites/` also holds `callable_loci.zarr/`, `depths/`, `depths.zarr/` and `genmap_index/` — zarr stores of thousands of small objects each.
>
> Nothing here lists or sizes them, so the sizes above are a lower bound, and a recursive `sync` without the `--exclude` above will pull all of them.

<details>
<summary>The other 10 published files</summary>

|  | Size |
|---|---:|
| [`qc/qc_report.tsv`][qc/qc_report.tsv] | 2.9 KiB |
| [`qc/individuals.idepth`][qc/individuals.idepth] | 952 B |
| [`qc/individuals.het`][qc/individuals.het] | 1.5 KiB |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 1.3 KiB |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 407 B |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 4.7 KiB |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 88.5 KiB |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 1.8 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 454.8 MiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 62 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964276395.1/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964276395.1/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964276395.1/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964276395.1/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964276395.1/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964276395.1/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964276395.1/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964276395.1/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964276395.1/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964276395.1/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964276395.1/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964276395.1/qc/qc_report.tsv
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964276395.1/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964276395.1/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
