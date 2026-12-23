# *Hemiscyllium ocellatum* · Sample QC

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Provenance](provenance.json)

**No default cohort.** 2 wild or possibly wild samples pass QC; review left none in the cohort. **12 of 12** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample QC](../sample_qc.tsv) · [Cohort membership](../unrelated.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **12** |  |
| Individual WGS of this species | **12** |  |
| Pass QC | **12** |  |
| Wild or possibly wild | **2** | −10 captive, bred line or unknown |
| Eligible for selection | **0** | −2 withheld (see below) |
| Default cohort | **0** |  |
| Strict subset (also `dna_quality = pass`) | **0** |  |

For the default cohort, select rows with `in_set = yes` in [unrelated.tsv](../unrelated.tsv). Join tables on `sample_id`.

| Outside the cohort | Category | Reason | Decisions |
| --- | --- | --- | --- |
| [Animal sample from Hemiscyllium ocellatum (epaulette shark) for VGP genome, sHemOce1](https://www.ncbi.nlm.nih.gov/biosample/SAMN22550098/) (SAMN22550098) | **Sample type** | type captive | [DEC3](decisions.md#dec3), [DEC4](decisions.md#dec4), [DEC5](decisions.md#dec5) |
| [ind1722](https://www.ncbi.nlm.nih.gov/biosample/SAMN35791144/) (SAMN35791144) | **Sample type** | type captive | [DEC3](decisions.md#dec3), [DEC4](decisions.md#dec4), [DEC5](decisions.md#dec5) |
| [ind1835](https://www.ncbi.nlm.nih.gov/biosample/SAMN35791145/) (SAMN35791145) | **Sample type** | type captive | [DEC3](decisions.md#dec3), [DEC4](decisions.md#dec4), [DEC5](decisions.md#dec5) |
| [ind1895](https://www.ncbi.nlm.nih.gov/biosample/SAMN35791146/) (SAMN35791146) | **Sample type** | type captive | [DEC3](decisions.md#dec3), [DEC4](decisions.md#dec4), [DEC5](decisions.md#dec5) |
| [ind1923](https://www.ncbi.nlm.nih.gov/biosample/SAMN35791147/) (SAMN35791147) | **Sample type** | type captive | [DEC3](decisions.md#dec3), [DEC4](decisions.md#dec4), [DEC5](decisions.md#dec5) |
| [ind1925](https://www.ncbi.nlm.nih.gov/biosample/SAMN35791148/) (SAMN35791148) | **Sample type** | type captive | [DEC3](decisions.md#dec3), [DEC4](decisions.md#dec4), [DEC5](decisions.md#dec5) |
| [ind1983](https://www.ncbi.nlm.nih.gov/biosample/SAMN35791149/) (SAMN35791149) | **Sample type** | type captive | [DEC3](decisions.md#dec3), [DEC4](decisions.md#dec4), [DEC5](decisions.md#dec5) |
| [ind2023](https://www.ncbi.nlm.nih.gov/biosample/SAMN35791150/) (SAMN35791150) | **Sample type** | type captive | [DEC3](decisions.md#dec3), [DEC4](decisions.md#dec4), [DEC5](decisions.md#dec5) |
| [ind2024](https://www.ncbi.nlm.nih.gov/biosample/SAMN35791151/) (SAMN35791151) | **Sample type** | type captive | [DEC3](decisions.md#dec3), [DEC4](decisions.md#dec4), [DEC5](decisions.md#dec5) |
| [ind2046](https://www.ncbi.nlm.nih.gov/biosample/SAMN35791152/) (SAMN35791152) | **Sample type** | type captive | [DEC3](decisions.md#dec3), [DEC4](decisions.md#dec4), [DEC5](decisions.md#dec5) |
| [sHemOce2](https://www.ncbi.nlm.nih.gov/biosample/SAMN36403480/) (SAMN36403480) | **Reference animal** | parent of the genome individual (trio parent) | [DEC2](decisions.md#dec2), [DEC7](decisions.md#dec7) |
| [sHemOce3](https://www.ncbi.nlm.nih.gov/biosample/SAMN36403481/) (SAMN36403481) | **Reference animal** | parent of the genome individual (trio parent) | [DEC2](decisions.md#dec2), [DEC7](decisions.md#dec7) |

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 2 pass · 10 pass with notes.

**Animal sample from Hemiscyllium ocellatum (epaulette shark) for VGP genome, sHemOce1** (SAMN22550098) · pass with notes · outside the cohort  
genome sample; research colony; parents wild-caught; flag: deliberate cross (offspring of one isolated breeding pair of wild-caught parents); 10x; DNA quality note: linked-read calls include excess low-allele-fraction heterozygotes absent from both parents (1.0% of genotypes at well-called sites conflict with the parents)

**ind1722** (SAMN35791144) · pass with notes · outside the cohort  
research colony; parents wild-caught; flag: deliberate cross (offspring of one isolated breeding pair of wild-caught parents); 10x; DNA quality note: linked-read calls include excess low-allele-fraction heterozygotes absent from both parents (0.4% of genotypes at well-called sites conflict with the parents)

**ind1835** (SAMN35791145) · pass with notes · outside the cohort  
research colony; parents wild-caught; flag: deliberate cross (offspring of one isolated breeding pair of wild-caught parents); 10x; DNA quality note: linked-read calls include excess low-allele-fraction heterozygotes absent from both parents (0.5% of genotypes at well-called sites conflict with the parents)

**ind1895** (SAMN35791146) · pass with notes · outside the cohort  
research colony; parents wild-caught; flag: deliberate cross (offspring of one isolated breeding pair of wild-caught parents); 10x; DNA quality note: linked-read calls include excess low-allele-fraction heterozygotes absent from both parents (1.3% of genotypes at well-called sites conflict with the parents)

**ind1923** (SAMN35791147) · pass with notes · outside the cohort  
research colony; parents wild-caught; flag: deliberate cross (offspring of one isolated breeding pair of wild-caught parents); 10x; DNA quality note: linked-read calls include excess low-allele-fraction heterozygotes absent from both parents (1.2% of genotypes at well-called sites conflict with the parents)

**ind1925** (SAMN35791148) · pass with notes · outside the cohort  
research colony; parents wild-caught; flag: deliberate cross (offspring of one isolated breeding pair of wild-caught parents); 10x; DNA quality note: linked-read calls include excess low-allele-fraction heterozygotes absent from both parents (2.0% of genotypes at well-called sites conflict with the parents)

**ind1983** (SAMN35791149) · pass with notes · outside the cohort  
research colony; parents wild-caught; flag: deliberate cross (offspring of one isolated breeding pair of wild-caught parents); 10x; DNA quality note: linked-read calls include excess low-allele-fraction heterozygotes absent from both parents (1.7% of genotypes at well-called sites conflict with the parents)

**ind2023** (SAMN35791150) · pass with notes · outside the cohort  
research colony; parents wild-caught; flag: deliberate cross (offspring of one isolated breeding pair of wild-caught parents); 10x; DNA quality note: linked-read calls include excess low-allele-fraction heterozygotes absent from both parents (2.3% of genotypes at well-called sites conflict with the parents)

**ind2024** (SAMN35791151) · pass with notes · outside the cohort  
research colony; parents wild-caught; flag: deliberate cross (offspring of one isolated breeding pair of wild-caught parents); 10x; DNA quality note: linked-read calls include excess low-allele-fraction heterozygotes absent from both parents (1.9% of genotypes at well-called sites conflict with the parents)

**ind2046** (SAMN35791152) · pass with notes · outside the cohort  
research colony; parents wild-caught; flag: deliberate cross (offspring of one isolated breeding pair of wild-caught parents); 10x; DNA quality note: linked-read calls include excess low-allele-fraction heterozygotes absent from both parents (1.2% of genotypes at well-called sites conflict with the parents)

## Kinship

![One family: parent-offspring pairs have near-zero IBS0, full siblings sit higher, and the two wild-caught parents are unrelated; every link is documented by the source paper.](figures/relatedness.png)

One family: parent-offspring pairs have near-zero IBS0, full siblings sit higher, and the two wild-caught parents are unrelated; every link is documented by the source paper.

66 pairs plotted. Each panel has its own scales. Dotted lines in the within-group panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species.

[66 of 66 possible pairs](kinship.tsv) among 12 samples were measured. [Reviewed pairs](pairs.tsv) records the decisions.

## Depth and missingness

![Linked-read offspring (captive) have higher missingness than their PCR-free wild-caught parents at similar or lower depth; all pass the QC criteria.](figures/qc.png)

Linked-read offspring (captive) have higher missingness than their PCR-free wild-caught parents at similar or lower depth; all pass the QC criteria.

12 of 12 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Heterozygosity

![The offspring's negative F reflects a cohort made of one family (F1 of two parents) plus excess linked-read false heterozygotes, not inbreeding or failure; the parents sit near zero.](figures/heterozygosity.png)

The offspring's negative F reflects a cohort made of one family (F1 of two parents) plus excess linked-read false heterozygotes, not inbreeding or failure; the parents sit near zero.

12 of 12 samples have filtered estimates. Pipeline F is available for 12 of them.

## Evidence and history

[Current decisions](decisions.md) · [Decision log](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
