# Sample QC

Sample QC asks whether each sample is usable for population genomics, and suggests a starting set of samples for
analysis. It is separate from validation, which checks that what is on GenomeArk matches what was run: a species can
pass validation and have no usable samples, for example when every sample is a DNA pool.

Sample QC is decided in a per-species review outside this repository and published here as a package. AI review agents
prepare each species: they read the sample records and the papers that generated the reads, examine the pipeline's QC
output and kinship, and record every judgement with its evidence. A person then reviews the species as a whole. Every
species report states whether its sample QC is **Reviewed** (by whom, when) or **Unreviewed:
awaiting human review**. Unreviewed results can change, including counts, exclusions and source papers.

Species without a package show "Sample QC is not available for this species yet."

## What each species publishes

| File | Contents |
|---|---|
| `sample_metadata.tsv` | One row per VCF sample with labels, population, cohort membership, QC and location |
| `sample_qc/README.md` | The summary: how samples were chosen, exclusions, populations, figures and open questions |
| `sample_qc/decisions.md`, `decisions.tsv` | Every decision, open or settled, with who made it, the evidence and its history |
| `sample_qc/papers.md` | Which study generated the reads of each BioProject, and the evidence for each match |
| `sample_qc/calls.md` | The review's working record: every judgement call with its reasoning, verbatim |
| `sample_qc/kinship.tsv`, `pairs.tsv` | Every measured pair of samples, and the pairs reviewed individually |
| `sample_qc/figures/`, optional `pca/` | Map, depth and missingness, heterozygosity, kinship and PCA figures; PCA tables when shown |
| `sample_qc/publication.json` | Counts, exclusions, open decisions and paper matches, read by the README renderer |
| `sample_qc/provenance.json` | Review status, the evidence commit, the agents that worked the species and every file written |

## Using `sample_metadata.tsv`

Read this as a tab-delimited file with standard double-quote escaping.
Join to the VCF on `sample_id`. For the default set, select `default_cohort = yes`.
Population evidence is in the **Populations** section of the detailed QC
report wherever the review assigned populations.

This table replaces `sample_qc.tsv`, `unrelated.tsv` and `populations.tsv`.
Existing scripts can replace `in_set` with `default_cohort`, `candidate` with
`cohort_candidate` and `reason` with `cohort_reason`. All original QC columns
retain their names. Read fields by header because column positions changed.

| Column | Meaning |
|---|---|
| `sample_id` | BioSample accession used in the VCF and sequencing sheet |
| `label` | Study label when available, otherwise the accession. Labels may repeat |
| `population` | Assigned population, blank for unassigned samples |
| `default_cohort` | Final membership, `yes` or `no` |
| `cohort_candidate` | Whether the review considered the sample for selection before pruning |
| `cohort_reason` | Recorded reason for inclusion or exclusion |
| `qc` | `pass` or `fail` |
| `qc_reason` | Why a sample fails, in this order, joined with `; `: `pool-seq`; `non-WGS: <kind>`; `QC fail: <problems>`; `other species: <name>` or `long-term cell line`; `duplicate of <kept>` or a same-genome copy |
| `dna_quality` | `fail` when `qc = fail`; otherwise `pass with concern` (possible foreign DNA), `pass with notes`, or `pass` |
| `sample_type` | `wild`, `captive`, `bred line` or `unknown`, with ` (possible)` when the evidence is suggestive rather than direct |
| `latitude`, `longitude`, `location` | Where the animal was collected, as precisely as the records or papers allow |
| `location_notes`, `notes` | How the location was resolved, and anything else a user should know about the sample |

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of
> sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot
> establish contamination: low coverage and mapping errors can produce similar signals.

## Sample sets

- **Pass QC**: `qc = pass`.
- **Wild or possibly wild, passing**: passing samples typed `wild` or `wild (possible)`.
- **Default cohort**: a suggested starting set for population genetic analyses. It is drawn from wild or possibly wild
  samples that pass QC without a DNA quality concern. It leaves out the animal the reference assembly was built from
  and its identified parents, genetically divergent animals and hybrids, and animals with extreme homozygosity until
  they are reviewed. It is then **pruned for close relatives** using the measured kinship and reviewed pairs, keeping
  as many samples as possible. Some relatives may remain. It can be empty.
- **Strict subset**: default cohort members with `dna_quality = pass`.

A missing kinship measurement is not evidence that two samples are unrelated: each summary says how many of the
possible pairs were measured.

## After changing samples or genotypes

> [!WARNING]
> Recalculate allele frequencies and missingness on the final genotypes before using them to filter sites.
> Existing INFO fields can still describe the original callset.

For an already subset VCF, use [bcftools +fill-tags](https://samtools.github.io/bcftools/howtos/plugin.fill-tags.html).

```bash
bcftools +fill-tags subset.vcf.gz -Oz -o subset.updated.vcf.gz -- -t AC,AN,AF,NS,F_MISSING
bcftools index subset.updated.vcf.gz
```

This updates those five tags only. Site-level depth, quality and filtering decisions still come from the original calls.
For pooled DNA, individual genotype counts do not estimate allele counts among the animals in each pool.

## Source papers

Each species' review links every BioProject to the study that generated its reads, keeping the scope when one
BioProject holds samples from several studies. The README's References section lists these with the sample counts
they cover, and says when the matches still await human review. Studies that only reused the reads stay in the
evidence. The validated BioProject list in `README.txt` decides which projects appear; a paper match never adds one.
Citations for the variant-calling pipeline and the reference assembly are in `references/tool_citations.yaml`.

## Earlier sample QC

Until December 2026 this repository decided sample QC itself, from written rules and a per-species decision log
(`sample_qc_evidence.md`). That reasoning has been replaced in full by the reviewed packages and removed; it remains in
the repository's history.
