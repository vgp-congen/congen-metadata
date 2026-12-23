# *Balaenoptera acutorostrata* · Sample QC

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**8 of 10** samples in the default cohort across 1 population. **8 of 10** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **10** |  |
| Individual WGS of this species | **8** | −2 pools, non-WGS or other species |
| Pass QC | **8** |  |
| Wild or possibly wild | **8** |  |
| Eligible for selection | **8** |  |
| Default cohort | **8** |  |
| Strict subset (also `dna_quality = pass`) | **8** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| North Pacific | 8 | 8 | 8 | 8 | 8 |
| *Unassigned* | 2 | 0 | 0 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [AT](https://www.ncbi.nlm.nih.gov/biosample/SAMN05447714/) (SAMN05447714) | — | **QC failure** | pool-seq |  |
| [PA](https://www.ncbi.nlm.nih.gov/biosample/SAMN05447716/) (SAMN05447716) | — | **QC failure** | pool-seq |  |

<details>
<summary>Samples in the default cohort (8)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [Common minke](https://www.ncbi.nlm.nih.gov/biosample/SAMN37420689/) (SAMN37420689) | North Pacific | pass |
| [MW30](https://www.ncbi.nlm.nih.gov/biosample/SAMN03339797/) (SAMN03339797) | North Pacific | pass |
| [MW34](https://www.ncbi.nlm.nih.gov/biosample/SAMN03339798/) (SAMN03339798) | North Pacific | pass |
| [MW35](https://www.ncbi.nlm.nih.gov/biosample/SAMN03339799/) (SAMN03339799) | North Pacific | pass |
| [MW37](https://www.ncbi.nlm.nih.gov/biosample/SAMN03339800/) (SAMN03339800) | North Pacific | pass |
| [MinkeWhale-00](https://www.ncbi.nlm.nih.gov/biosample/SAMN02192642/) (SAMN02192642) | North Pacific | pass |
| [MinkeWhale-01](https://www.ncbi.nlm.nih.gov/biosample/SAMN02192644/) (SAMN02192644) | North Pacific | pass |
| [MinkeWhale-04](https://www.ncbi.nlm.nih.gov/biosample/SAMN02192670/) (SAMN02192670) | North Pacific | pass |

</details>

## Open questions

1 question is still open. The interim answers below are applied in these tables until a decision is made.

| Decision | Question | Interim answer | Samples |
| --- | --- | --- | --- |
| [DEC5](decisions.md#dec5) | With no record, collection entry or paper giving its origin, is the minke whale genome Z 30011 wild (possible) or unknown? | interim: wild (possible), type_basis judgement. Nothing documents how the tissue was obtained, but a minke whale tissue held for a five-species mysticete comparative study is expected to come from a stranded, bycaught, biopsied or harvested wild animal, and no captive origin is credible. A literal reading of POLICY 54 (a provider with no documented context gives unknown) would make it unknown and remove it from the default subset (selected 8 would become 7). | 1 |

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 8 pass.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **8 of 8** samples in the default cohort.

## Population structure

![All eight individual genomes are North Pacific minke whales; PC axes separate the unpapered Z 30011 genome (PRJNA1018098) from the seven Korean bycatch whales, which show weaker substructure among themselves.](figures/pca.png)

All eight individual genomes are North Pacific minke whales; PC axes separate the unpapered Z 30011 genome (PRJNA1018098) from the seven Korean bycatch whales, which show weaker substructure among themselves.

8 fitted, 0 projected, 2 not in the PCA. 48,706 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Heterozygosity

![Z 30011 has negative filtered F because its variants are rare in a cohort of seven Korean whales (population structure); the shallow Park et al. genomes (PRJNA274879) keep fewer genotypes but similar F.](figures/heterozygosity.png)

Z 30011 has negative filtered F because its variants are rare in a cohort of seven Korean whales (population structure); the shallow Park et al. genomes (PRJNA274879) keep fewer genotypes but similar F.

8 of 10 samples have filtered estimates.

## Kinship

![No pair approaches first-degree kinship; the highest filtered KING (0.012, two shallow Park et al. genomes) sits within the unrelated background, so no one is left out of the default subset.](figures/relatedness.png)

No pair approaches first-degree kinship; the highest filtered KING (0.012, two shallow Park et al. genomes) sits within the unrelated background, so no one is left out of the default subset.

28 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species.

[28 of 28 possible pairs (TSV)](kinship.tsv) among 8 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Populations

### North Pacific

8 samples. North Pacific common minke whale (B. a. scammoni), the subspecies level of the complex's major structure: the common minke comprises three allopatric subspecies, North Atlantic, North Pacific and dwarf [P3:Background]. Direct assignment: Yim et al. identified their four Korean whales, including SAMN02192642, SAMN02192644 and SAMN02192670, as North Pacific minke whales by mitochondrial reads [P1:main text]. Extrapolation: the four Park et al. whales were bycaught on the same east coast of Korea [P2:Methods] and are genetically cohesive with the Yim whales (filtered KING -0.12 to 0.01 among all seven). SAMN37420689 (origin undocumented) is assigned on genetics alone: in investigations/pool_affinity.py its genotypes fit the documented western North Pacific pool of [P3:Table 2] far better than the North Atlantic pool, and better than any Korean whale does (calls.md, Pool affinity). Residual structure matters for analysis: SAMN37420689 is clearly differentiated from the seven Korean whales (PC1 of the report PCA, 23% of variance; filtered KING -0.13 to -0.27), so it likely comes from another part of the North Pacific; among the Korean whales, SAMN02192642 and SAMN02192644 separate weakly from SAMN02192670 and SAMN03339797 on PC2 (14%, near the noise level of an 8-sample fit). The two PRJNA335553 pools (North Atlantic and western North Pacific) are left unassigned: each is 36 animals in one sample.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
