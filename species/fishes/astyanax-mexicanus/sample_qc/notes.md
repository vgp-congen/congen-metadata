# Sample notes for *Astyanax mexicanus*

## Population structure and sampling

**The 12 population labels describe broad genetic ancestry. Some groups contain substantial local structure.** For analyses that assume random mating, especially estimates of recent effective population size from linkage disequilibrium, check whether the result changes when you analyse collection sites separately or leave out one site at a time. Use the location and population columns together. Counts below refer to the 107 fish in the default cohort.

| Population | What to check before pooling |
|---|---|
| **Central El Abra caves (27)** | The four cave-like Arroyo fish and the two Tigre fish stand out most clearly. Tinaja and Palma Seca show finer structure. Jos and Montecillos overlap closely. Only one fish represents Los Sabinos. |
| **Chica cave (14) and Toro cave (3)** | These caves share southern El Abra ancestry. In the default cohort, each Toro fish has the other two as its closest genetic neighbours by standardized genotype distance. A PCA restricted to these two caves also separates them. TORO1 lies closer to central El Abra than TORO2 and TORO3 do. All three Toro fish come from one project, so sequencing differences may contribute. |
| **Lineage 1 surface (11)** | The three surface-like Arroyo fish cluster together within this group. There is also modest differentiation between Mante and Río Choy. |
| **Molino-Jineo caves (9), Japonés-Yerbaniz caves (9) and Rascón-Gallinas surface (4)** | The available data show little differentiation between the paired localities within each group. Small samples limit what we can resolve, especially for Rascón and Gallinas. |
| **Escondido, Pachón, Vasquez, Los Peroles and Subterráneo** | Each group represents a single locality in this cohort. The data cannot test for differences between localities within these groups. |

![Local PCAs show the separation of Escondido from Molino and Jineo, Chica from Toro, and structure within Central El Abra and Lineage 1 surface fish.](figures/within.png)

**Arroyo is a collection site shared by two ancestry groups.** Four fish group with central El Abra cavefish. Three others (`Arroyo_C4POG`, `Arroyo_D4POG` and `Arroyo_E4POG`) group with Lineage 1 surface fish. The distinction extends across all 25 chromosomes. All seven retain Arroyo cave as their collection location. This distinction agrees with [Moran et al. (2023), Supplementary Note 1](https://doi.org/10.1038/s41467-023-37909-8) and the individual clade assignments available in [Garduño-Sánchez et al. (2023)](https://doi.org/10.1111/mec.17128).

![Across all 25 chromosomes, four Arroyo fish predominantly carry cave-associated alleles and three predominantly carry surface-associated alleles. The two laboratory F1 hybrids provide a comparison.](figures/arroyo-markers.png)

**Why pooling matters here.** Across 1,870 shared QC SNPs, the mean squared correlation between genotypes on different chromosomes, above the baseline expected from random pairing, was 0.0075 in all 27 central El Abra fish and 0.0044 without the four Arroyo fish. Leaving out Tigre alone gave 0.0082. This comparison illustrates how sampling affects linkage-based analyses. The values measure excess correlation, not effective population size.

**Why Escondido remains separate.** The seven Escondido fish separate consistently from Molino and Jineo, even among comparably sequenced fish. Whole-genome divergence between Escondido and either neighbour was about 50% higher than average diversity within the two caves being compared. For Molino and Jineo the difference was only about 1% ([Moran et al. 2023, Supplementary Data 9](https://doi.org/10.1038/s41467-023-37909-8)).

Several cave populations have exceptionally low heterozygosity, particularly Escondido, Jineo, Molino and Vasquez. Interpret estimates of close relatedness in these populations cautiously.

## Which fish do the Tigre and Yerbaniz runs represent?

**Use the cave assignments in the sample metadata when grouping these fish.** Four BioSamples have a submitted cave label that conflicts with the sequencing files. The other discrepancies matter when matching individual fish to external records. The original BioSample IDs and sample labels are retained so that they still match the VCF.

In [PRJNA558458](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA558458), the two FASTQ files for each run agree on the fish ID. Setting aside the correctly labelled Palma Seca run, the file IDs are shifted by exactly two rows relative to the submitted labels, wrapping around at the end. In all 15 runs, the raw read count matches the fish named in the files in [Moran et al. (2023), Supplementary Data 1](https://doi.org/10.1038/s41467-023-37909-8). This pattern suggests a mismatch when linking runs to samples. The records do not establish which identifiers the authors used in their analyses.

The table shows the entire run block. **Bold entries** mark the four changes of cave. SRR10501657 is included to show the full sequence of IDs and is absent from this VCF.

| Run | BioSample | Submitted label | FASTQ label | Raw reads | Inferred cave |
|---|---|---|---|---:|---|
| SRR10501645 | SAMN13339128 | T5805_Yerbaniz_S25 | Yerbaniz_T5809_S6 | 194,811,322 | Yerbaniz |
| SRR10501646 | SAMN13339127 | T5802_Yerbaniz_S16 | Yerbaniz_T5808_S5 | 205,222,738 | Yerbaniz |
| SRR10501647 | SAMN13339126 | Yerbaniz_T5809_S6 | Yerbaniz_T5806_S4 | 220,038,156 | Yerbaniz |
| SRR10501648 | SAMN13339125 | Yerbaniz_T5808_S5 | Yerbaniz_T5804_S3 | 176,055,036 | Yerbaniz |
| SRR10501649 | SAMN13339124 | Yerbaniz_T5806_S4 | Yerbaniz_T5800_S7 | 215,061,392 | Yerbaniz |
| SRR10501650 | SAMN13339123 | Yerbaniz_T5804_S3 | Tigre_T5893_S2 | 196,196,562 | **Tigre** |
| SRR10501651 | SAMN13339122 | Yerbaniz_T5800_S7 | Tigre_T5891_S1 | 198,740,762 | **Tigre** |
| SRR10501652 | SAMN13339121 | Tigre_T5893_S2 | T5890_Tigre_S14 | 171,153,336 | Tigre |
| SRR10501653 | SAMN13339120 | Tigre_T5891_S1 | T5885_Tigre_S28 | 126,874,068 | Tigre |
| SRR10501654 | SAMN13339119 | T5890_Tigre_S14 | T5884_Tigre_S26 | 128,655,328 | Tigre |
| SRR10501655 | SAMN13339101 | Palmaseca_T5518_S10 | Palmaseca_T5518_S10 | 197,768,120 | Palma Seca |
| SRR10501656 | SAMN13339118 | T5885_Tigre_S28 | T5883_Tigre_S23 | 175,003,992 | Tigre |
| SRR10501657 | SAMN13339117 | T5884_Tigre_S26 | T5881_Tigre_S20 | 172,056,802 | Tigre |
| SRR10501658 | SAMN13339116 | T5883_Tigre_S23 | T5805_Yerbaniz_S25 | 219,029,352 | **Yerbaniz** |
| SRR10501659 | SAMN13339115 | T5881_Tigre_S20 | T5802_Yerbaniz_S16 | 209,570,330 | **Yerbaniz** |

The four fish group genetically with the populations predicted by the filenames. This independently supports the cave corrections. Within a cave, the individual matches rely on the filenames and read counts.

![The four BioSamples with changed cave assignments fall in the genetic groups predicted by the FASTQ labels on PC4.](figures/caves.png)

## DNA quality and sequencing library effects

**All 13 10x Chromium linked-read libraries failed sample QC.** Compared with conventional whole-genome libraries, these libraries show recurrent excess heterozygous calls, distorted allele balance and reduced genotype depth relative to mean sequencing depth. Excess heterozygous calls have a particularly large effect in cave populations with little genetic variation.

The same fish appears to have been sequenced twice, as `Escondido2` using linked reads and as `Escon_3` using conventional sequencing. At 43,854 sites called in both libraries, 133 sites were heterozygous only in the linked-read library and 45 only in the conventional library.

**Six additional Tigre libraries failed QC.** Their mean sequencing depths were 11–15×, but median genotype depth at QC SNPs was only 2–4×. The mean depth alone gives a misleading impression of how many genotypes are usable.

![Mean sequencing depth compared with median genotype depth, and heterozygous calls unique to each library of the apparent Escondido duplicate.](figures/depth.png)

Linked-read libraries from genetically differentiated groups repeatedly produced heterozygous calls at the same positions. To test each library, we set aside its group and identified sites where linked-read fish from at least two other groups had heterozygous calls while conventional libraries outside the focal group agreed on a single homozygous genotype. The recurrence of these calls in the withheld libraries supports a systematic technical explanation.

![All 13 linked-read libraries show recurrent heterozygous calls at sites identified independently of their group. The right panel shows the fraction of each library’s filtered heterozygous calls at these sites.](figures/tenx.png)

The mechanism remains unresolved. Reprocessing the original reads with appropriate handling of linked-read libraries may recover useful data. The resulting genotypes would need a fresh assessment.

## Tinaja_E and apparent admixture

**Tinaja_E (`SAMN03421323`) shows strong evidence of mixed DNA.** [Herman et al. (2018)](https://doi.org/10.1111/mec.14877) interpreted this individual as a recent hybrid. The genotype and allele-depth evidence suggest an alternative explanation for this library.

`Tinaja_E` shares 1,242 of the 1,275 heterozygous calls observed in `Tinaja_1Boro` (`SAMN30594069`). Across 37,170 sites called in both libraries, the two were homozygous for opposite alleles at just two sites.

At 1,294 markers distinguishing other Tinaja fish from Rascón–Gallinas fish, approximately 20% of allele reads in `Tinaja_E` support the surface-associated allele. The pattern extends across all 25 chromosomes and differs substantially from the allele balance in two documented laboratory crosses between surface and Tinaja fish.

![Surface-associated read fractions in Tinaja_E, Tinaja_1Boro and two laboratory F1 hybrids, with matched read depth and by chromosome.](figures/tinaja.png)

The observations are consistent with a DNA mixture containing a major contribution from the genome represented by `Tinaja_1Boro` and a smaller contribution from a more surface-like genome. The identity of the minor contributor remains unresolved. We excluded `Tinaja_E` from the default cohort. This interpretation concerns this particular sequencing library.
