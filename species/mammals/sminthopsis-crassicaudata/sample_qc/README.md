# *Sminthopsis crassicaudata* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Provenance](provenance.json)

**No default cohort.** None of the 13 samples is a wild or possibly wild sample that passes QC. **1 of 13** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample QC](../sample_qc.tsv) · [Cohort membership](../unrelated.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **13** |  |
| Individual WGS of this species | **1** | −12 pools, non-WGS or other species |
| Pass QC | **1** |  |
| Wild or possibly wild | **0** | −1 captive, bred line or unknown |
| Eligible for selection | **0** |  |
| Default cohort | **0** |  |
| Strict subset (also `dna_quality = pass`) | **0** |  |

For the default cohort, select rows with `in_set = yes` in [unrelated.tsv](../unrelated.tsv). Join tables on `sample_id`.

| Outside the cohort | Category | Reason | Decisions |
| --- | --- | --- | --- |
| [E-MTAB-16076:Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E10 pooled embryos, biological replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA120519483/) (SAMEA120519483) | **QC failure** | pool-seq; non-WGS: methylation |  |
| [E-MTAB-16076:Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E10 pooled embryos, biological replicate 2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA120519484/) (SAMEA120519484) | **QC failure** | pool-seq; non-WGS: methylation |  |
| [E-MTAB-16076:Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E12 pooled embryos, biological replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA120519485/) (SAMEA120519485) | **QC failure** | pool-seq; non-WGS: methylation |  |
| [E-MTAB-16076:Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E12 pooled embryos, biological replicate 2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA120519486/) (SAMEA120519486) | **QC failure** | pool-seq; non-WGS: methylation |  |
| [E-MTAB-16076:Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E13 pooled embryos, biological replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA120519487/) (SAMEA120519487) | **QC failure** | pool-seq; non-WGS: methylation |  |
| [E-MTAB-16076:Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E13 pooled embryos, biological replicate 2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA120519488/) (SAMEA120519488) | **QC failure** | pool-seq; non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.55) |  |
| [E-MTAB-16076:Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E9 pooled embryos, biological replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA120519489/) (SAMEA120519489) | **QC failure** | pool-seq; non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.56) |  |
| [E-MTAB-16076:Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E9 pooled embryos, biological replicate 2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA120519490/) (SAMEA120519490) | **QC failure** | pool-seq; non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.56) |  |
| [E-MTAB-16076:Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) adult female liver, biological replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA120519481/) (SAMEA120519481) | **QC failure** | non-WGS: methylation |  |
| [E-MTAB-16076:Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) adult female liver, biological replicate 2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA120519482/) (SAMEA120519482) | **QC failure** | non-WGS: methylation |  |
| [E-MTAB-16076:Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) sperm, biological replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA120519491/) (SAMEA120519491) | **QC failure** | non-WGS: methylation |  |
| [E-MTAB-16076:Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) sperm, biological replicate 2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA120519492/) (SAMEA120519492) | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.53) |  |
| [Scras1](https://www.ncbi.nlm.nih.gov/biosample/SAMN26430055/) (SAMN26430055) | **Sample type** | type captive | [DEC6](decisions.md#dec6), [DEC7](decisions.md#dec7), [DEC8](decisions.md#dec8) |

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 1 pass with notes.

**Scras1** (SAMN26430055) · pass with notes · outside the cohort  
research colony; DNA quality note: pipeline F (0.946) reflects a joint call set dominated by EM-seq libraries, and this sample's own allele balance and homozygote calls look ordinary; flag: insufficient kinship information

## Depth and missingness

![Depth against missingness for all 13 samples: the 12 Macquarie EM-seq libraries (crosses; failed as methylation data, 8 also as embryo pools, 4 also above 0.50 missingness) and the single whole-genome animal Scras1 (passing, captive, 49.5x).](figures/qc.png)

Depth against missingness for all 13 samples: the 12 Macquarie EM-seq libraries (crosses; failed as methylation data, 8 also as embryo pools, 4 also above 0.50 missingness) and the single whole-genome animal Scras1 (passing, captive, 49.5x).

13 of 13 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Evidence and history

[Current decisions](decisions.md) · [Decision log](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
