# *Phoxinus phoxinus* · Sample QC

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**26 of 54** samples in the default cohort across 3 populations. **42 of 54** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **54** |  |
| Individual WGS of this species | **54** |  |
| Pass QC | **42** | −12 failed QC |
| Wild or possibly wild | **42** |  |
| Eligible for selection | **26** | −16 withheld (see below) |
| Default cohort | **26** |  |
| Strict subset (also `dna_quality = pass`) | **26** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Sieg system (Rhine) | 20 | 20 | 20 | 20 | 20 |
| Meuse (upper Meuse, France) | 6 | 6 | 6 | 6 | 6 |
| Rhenish Massif streams lineage (PRJNA1166076) | 28 | 16 | 16 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

<details>
<summary>28 samples outside the default cohort</summary>

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [AN02_fin](https://www.ncbi.nlm.nih.gov/biosample/SAMN43956783/) (SAMN43956783) | Rhenish Massif streams lineage (PRJNA1166076) | **QC failure** | duplicate of SAMN43956784 |  |
| [AN02_skin](https://www.ncbi.nlm.nih.gov/biosample/SAMN43956784/) (SAMN43956784) | Rhenish Massif streams lineage (PRJNA1166076) | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [AN05_skin](https://www.ncbi.nlm.nih.gov/biosample/SAMN43956786/) (SAMN43956786) | Rhenish Massif streams lineage (PRJNA1166076) | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [AN07_skin](https://www.ncbi.nlm.nih.gov/biosample/SAMN43956788/) (SAMN43956788) | Rhenish Massif streams lineage (PRJNA1166076) | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [AN09_fin](https://www.ncbi.nlm.nih.gov/biosample/SAMN43956789/) (SAMN43956789) | Rhenish Massif streams lineage (PRJNA1166076) | **QC failure** | duplicate of SAMN43956790 |  |
| [AN09_skin](https://www.ncbi.nlm.nih.gov/biosample/SAMN43956790/) (SAMN43956790) | Rhenish Massif streams lineage (PRJNA1166076) | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [AN10_fin](https://www.ncbi.nlm.nih.gov/biosample/SAMN43956791/) (SAMN43956791) | Rhenish Massif streams lineage (PRJNA1166076) | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [AN10_skin](https://www.ncbi.nlm.nih.gov/biosample/SAMN43956792/) (SAMN43956792) | Rhenish Massif streams lineage (PRJNA1166076) | **QC failure** | duplicate of SAMN43956791 |  |
| [AN11_fin](https://www.ncbi.nlm.nih.gov/biosample/SAMN43956793/) (SAMN43956793) | Rhenish Massif streams lineage (PRJNA1166076) | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [AN11_skin](https://www.ncbi.nlm.nih.gov/biosample/SAMN43956794/) (SAMN43956794) | Rhenish Massif streams lineage (PRJNA1166076) | **QC failure** | duplicate of SAMN43956793 |  |
| [AN14_skin](https://www.ncbi.nlm.nih.gov/biosample/SAMN43956796/) (SAMN43956796) | Rhenish Massif streams lineage (PRJNA1166076) | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [AN17_fin](https://www.ncbi.nlm.nih.gov/biosample/SAMN43956797/) (SAMN43956797) | Rhenish Massif streams lineage (PRJNA1166076) | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [AN17_skin](https://www.ncbi.nlm.nih.gov/biosample/SAMN43956798/) (SAMN43956798) | Rhenish Massif streams lineage (PRJNA1166076) | **QC failure** | duplicate of SAMN43956797 |  |
| [AN18_fin](https://www.ncbi.nlm.nih.gov/biosample/SAMN43956799/) (SAMN43956799) | Rhenish Massif streams lineage (PRJNA1166076) | **QC failure** | duplicate of SAMN43956800 |  |
| [AN18_skin](https://www.ncbi.nlm.nih.gov/biosample/SAMN43956800/) (SAMN43956800) | Rhenish Massif streams lineage (PRJNA1166076) | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [AN23_fin](https://www.ncbi.nlm.nih.gov/biosample/SAMN43956801/) (SAMN43956801) | Rhenish Massif streams lineage (PRJNA1166076) | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [AN23_gill](https://www.ncbi.nlm.nih.gov/biosample/SAMN43956802/) (SAMN43956802) | Rhenish Massif streams lineage (PRJNA1166076) | **QC failure** | duplicate of SAMN43956801 |  |
| [AN23_skin](https://www.ncbi.nlm.nih.gov/biosample/SAMN43956803/) (SAMN43956803) | Rhenish Massif streams lineage (PRJNA1166076) | **QC failure** | duplicate of SAMN43956801 |  |
| [AN24_fin](https://www.ncbi.nlm.nih.gov/biosample/SAMN43956804/) (SAMN43956804) | Rhenish Massif streams lineage (PRJNA1166076) | **QC failure** | duplicate of SAMN43956805 |  |
| [AN24_gill](https://www.ncbi.nlm.nih.gov/biosample/SAMN43956805/) (SAMN43956805) | Rhenish Massif streams lineage (PRJNA1166076) | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [AN25_gill](https://www.ncbi.nlm.nih.gov/biosample/SAMN43956807/) (SAMN43956807) | Rhenish Massif streams lineage (PRJNA1166076) | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [AN25_skin](https://www.ncbi.nlm.nih.gov/biosample/SAMN43956808/) (SAMN43956808) | Rhenish Massif streams lineage (PRJNA1166076) | **QC failure** | duplicate of SAMN43956807 |  |
| [AN29_fin](https://www.ncbi.nlm.nih.gov/biosample/SAMN43956809/) (SAMN43956809) | Rhenish Massif streams lineage (PRJNA1166076) | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [AN30_fin](https://www.ncbi.nlm.nih.gov/biosample/SAMN43956811/) (SAMN43956811) | Rhenish Massif streams lineage (PRJNA1166076) | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [AN32_fin](https://www.ncbi.nlm.nih.gov/biosample/SAMN43956813/) (SAMN43956813) | Rhenish Massif streams lineage (PRJNA1166076) | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [AN32_skin](https://www.ncbi.nlm.nih.gov/biosample/SAMN43956814/) (SAMN43956814) | Rhenish Massif streams lineage (PRJNA1166076) | **QC failure** | duplicate of SAMN43956813 |  |
| [AN33_fin](https://www.ncbi.nlm.nih.gov/biosample/SAMN43956815/) (SAMN43956815) | Rhenish Massif streams lineage (PRJNA1166076) | **QC failure** | duplicate of SAMN43956816 |  |
| [AN33_skin](https://www.ncbi.nlm.nih.gov/biosample/SAMN43956816/) (SAMN43956816) | Rhenish Massif streams lineage (PRJNA1166076) | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |

</details>

<details>
<summary>Samples in the default cohort (26)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [ZFMK-TIS-80124](https://www.ncbi.nlm.nih.gov/biosample/SAMN49844476/) (SAMN49844476) | Meuse (upper Meuse, France) | pass |
| [ZFMK-TIS-80125](https://www.ncbi.nlm.nih.gov/biosample/SAMN49844477/) (SAMN49844477) | Meuse (upper Meuse, France) | pass |
| [ZFMK-TIS-80141](https://www.ncbi.nlm.nih.gov/biosample/SAMN49844478/) (SAMN49844478) | Meuse (upper Meuse, France) | pass |
| [ZFMK-TIS-80142](https://www.ncbi.nlm.nih.gov/biosample/SAMN49844479/) (SAMN49844479) | Meuse (upper Meuse, France) | pass |
| [ZFMK-TIS-80148](https://www.ncbi.nlm.nih.gov/biosample/SAMN49844480/) (SAMN49844480) | Meuse (upper Meuse, France) | pass |
| [ZFMK-TIS-80150](https://www.ncbi.nlm.nih.gov/biosample/SAMN49844481/) (SAMN49844481) | Meuse (upper Meuse, France) | pass |
| [ZFMK-TIS-65414](https://www.ncbi.nlm.nih.gov/biosample/SAMN49844448/) (SAMN49844448) | Sieg system (Rhine) | pass |
| [ZFMK-TIS-65468](https://www.ncbi.nlm.nih.gov/biosample/SAMN49844449/) (SAMN49844449) | Sieg system (Rhine) | pass |
| [ZFMK-TIS-65486](https://www.ncbi.nlm.nih.gov/biosample/SAMN49844450/) (SAMN49844450) | Sieg system (Rhine) | pass |
| [ZFMK-TIS-65487](https://www.ncbi.nlm.nih.gov/biosample/SAMN49844451/) (SAMN49844451) | Sieg system (Rhine) | pass |
| [ZFMK-TIS-65499](https://www.ncbi.nlm.nih.gov/biosample/SAMN49844452/) (SAMN49844452) | Sieg system (Rhine) | pass |
| [ZFMK-TIS-66030](https://www.ncbi.nlm.nih.gov/biosample/SAMN49844453/) (SAMN49844453) | Sieg system (Rhine) | pass |
| [ZFMK-TIS-66031](https://www.ncbi.nlm.nih.gov/biosample/SAMN49844454/) (SAMN49844454) | Sieg system (Rhine) | pass |
| [ZFMK-TIS-66046](https://www.ncbi.nlm.nih.gov/biosample/SAMN49844455/) (SAMN49844455) | Sieg system (Rhine) | pass |
| [ZFMK-TIS-66047](https://www.ncbi.nlm.nih.gov/biosample/SAMN49844456/) (SAMN49844456) | Sieg system (Rhine) | pass |
| [ZFMK-TIS-66058](https://www.ncbi.nlm.nih.gov/biosample/SAMN49844457/) (SAMN49844457) | Sieg system (Rhine) | pass |
| [ZFMK-TIS-66086](https://www.ncbi.nlm.nih.gov/biosample/SAMN49844458/) (SAMN49844458) | Sieg system (Rhine) | pass |
| [ZFMK-TIS-66094](https://www.ncbi.nlm.nih.gov/biosample/SAMN49844459/) (SAMN49844459) | Sieg system (Rhine) | pass |
| [ZFMK-TIS-66100](https://www.ncbi.nlm.nih.gov/biosample/SAMN49844460/) (SAMN49844460) | Sieg system (Rhine) | pass |
| [ZFMK-TIS-66114](https://www.ncbi.nlm.nih.gov/biosample/SAMN49844461/) (SAMN49844461) | Sieg system (Rhine) | pass |
| [ZFMK-TIS-66168](https://www.ncbi.nlm.nih.gov/biosample/SAMN49844462/) (SAMN49844462) | Sieg system (Rhine) | pass |
| [ZFMK-TIS-66172](https://www.ncbi.nlm.nih.gov/biosample/SAMN49844463/) (SAMN49844463) | Sieg system (Rhine) | pass |
| [ZFMK-TIS-66201](https://www.ncbi.nlm.nih.gov/biosample/SAMN49844464/) (SAMN49844464) | Sieg system (Rhine) | pass |
| [ZFMK-TIS-66336](https://www.ncbi.nlm.nih.gov/biosample/SAMN49844465/) (SAMN49844465) | Sieg system (Rhine) | pass |
| [ZFMK-TIS-66357](https://www.ncbi.nlm.nih.gov/biosample/SAMN49844466/) (SAMN49844466) | Sieg system (Rhine) | pass |
| [ZFMK-TIS-66363](https://www.ncbi.nlm.nih.gov/biosample/SAMN49844467/) (SAMN49844467) | Sieg system (Rhine) | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 42 pass.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **26 of 26** samples in the default cohort.

## Population structure

![Axes fitted on the 26 PRJNA1288365 P. phoxinus: PC1 separates the Meuse fish from the Sieg-system fish; the 16 genetically divergent PRJNA1166076 fish are projected (hollow) and carry little information on these within-P. phoxinus axes.](figures/pca.png)

Axes fitted on the 26 PRJNA1288365 P. phoxinus: PC1 separates the Meuse fish from the Sieg-system fish; the 16 genetically divergent PRJNA1166076 fish are projected (hollow) and carry little information on these within-P. phoxinus axes.

26 fitted, 16 projected, 12 not in the PCA. 33,325 SNPs on the nuclear panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![Filtered KING against IBS0: the 13 same-fish tissue copies sit at KING 0.49 with no opposite homozygotes; every other pair is at or below 0.02, so no relatives are left out of the default cohort.](figures/relatedness.png)

Filtered KING against IBS0: the 13 same-fish tissue copies sit at KING 0.49 with no opposite homozygotes; every other pair is at or below 0.02, so no relatives are left out of the default cohort.

1431 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species.

[1431 of 1431 possible pairs (TSV)](kinship.tsv) among 54 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Sampling locations

![Coordinates exist only for the PRJNA1288365 fish (Sieg tributaries and upper Meuse); the PRJNA1166076 streams are named in the records without coordinates and appear in the table only.](figures/map.png)

Coordinates exist only for the PRJNA1288365 fish (Sieg tributaries and upper Meuse); the PRJNA1166076 streams are named in the records without coordinates and appear in the table only.

28 of 54 samples have no coordinates and are not shown (Rhenish Massif streams lineage (PRJNA1166076) 28). Marker size shows the number of samples at a site.

## Populations

### Sieg system (Rhine)

20 samples. P. phoxinus (mitogenome-confirmed [P2:Results]) from three Sieg tributaries (Agger, Naafbach, Sülz) within about 25 km [P2:Supplementary Table 1]. P2 found genome-wide clustering "primarily by river drainage" and a Rhine-specific sex-associated locus on chromosome 3 [P2:Results]; in the report PCA (fitted on all 26 PRJNA1288365 fish) PC1 separates these 20 fish (−0.26 to 0.02) from the Meuse fish (0.31 to 0.37). Differentiation from the Meuse is low (Hudson FST 0.012, investigations/divergence.py). Internal structure: the three Sülz fish spread on PC3; Agger and Naafbach fish overlap. Treated as one population because the tributaries are connected within one basin and no split beyond PC3 spread is seen.

### Meuse (upper Meuse, France)

6 samples. P. phoxinus (mitogenome-confirmed [P2:Results]) from the Anger and Mouzon in the Meuse drainage, France [P2:Supplementary Table 1]. Separate drainage with its own genome-wide cluster and a Meuse-specific sex-associated locus on chromosome 12 [P2:Results]; a tight group on PC1 of the report PCA (0.31 to 0.37). Low FST to the Sieg fish (0.012) but a separate drainage history; six fish from two neighbouring streams.

### Rhenish Massif streams lineage (PRJNA1166076)

28 samples. The 16 PRJNA1166076 fish (28 samples including tissue copies of one fish) from the Hahnenbach (Nahe), Ruwer and Salm (Mosel) and Holzbach near Seifen (Westerwald) form one genetic group distinct from the PRJNA1288365 P. phoxinus: Hudson FST 0.09–0.21 to them against 0.026–0.041 among the four streams (investigations/divergence.py), first axis of the pipeline PCA, and P. csikii-type mitochondrial alleles in 15 of 16 fish [D6] (investigations/mito_alleles.py). Flagged genetically divergent; species status unresolved (calls.md, [DEC4](decisions.md#dec4)). Stream-level structure is present and the Holzbach fish are intermediate towards the PRJNA1288365 fish (hybrid index 0.26–0.43); P4, which may describe the lineages of these streams, was not obtained.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
