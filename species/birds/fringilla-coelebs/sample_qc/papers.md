# *Fringilla coelebs* · Source papers

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA661201](#prjna661201) | 24 | Leroy T, Rousselle M, Tilak M-K, Caizergues AE, Scornavacca |
| [PRJNA674347](#prjna674347) | 1 | Recuerda M, Vizueta J, Cuevas-Caballé C, Blanco G, Rozas J, |

## PRJNA661201

[PRJNA661201](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA661201/) · Birds Island Genomic · 24 samples

**P1** · [Leroy T, Rousselle M, Tilak M-K, Caizergues AE, Scornavacca C, Recuerda M, Fuchs J, Illera JC, De Swardt DH, Blanco G, Thébaud C, Milá B, Nabholz B. 2021. Island songbirds as windows into evolution in small populations. Current Biology 31(6):1303-1310.e4](https://doi.org/10.1016/j.cub.2020.12.040)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 Data and Code Availability: "All raw sequencing data have been deposited in the Sequence Read Archive (SRA) under BioProject PRJNA661201." [P1:STAR Methods]; its methods: "All newly sequenced raw reads are available under the SRA BioProject accession number PRJNA661201" and the Key Resources Table lists "Fringilla coelebs Chaffinches Continental 9 This study" and "Fringilla coelebs palmae Chaffinches Island 15 This study" [P1:Key Resources Table], matching the 9 Segovia and 15 La Palma sheet samples. The authors' Table S3 lists every sheet run with its code as "This study" (e.g. SRR12816857 CHAFU1, SRR12816850 CHASE1) [P2:Table S3]. The BioProject itself links P1 [BP(PRJNA661201)] and its NCBI record names the DOI and grant ANR-14-CE02-0002 BirdIslandGenomic [D3]. Run volumes (21.3-35.8 Gb per sample, [RUN(SAMN16094442):bases="21309826500"] to [RUN(SAMN16094443):bases="35817668700"]) agree with the stated "minimum sequencing yield of 18 Gb per sample" [P1:STAR Methods]. The ENA report shows the project also holds 10 Fringilla teydea and Zosterops runs not on the sheet [D2].

</details>

<details>
<summary>Other candidates considered</summary>

P3 (10.1186/s12862-024-02320-4): its data statement names "PRJNA661201 (for common chaffinch mainland population) with accession numbers SAMN16094451-SAMN16094459" [P3:Data availability] but it was published in 2024, after P1 (2021) deposited and analysed these runs, and its methods describe them as previously sampled ("see [77, 78]"); reuse, cited only for field IDs and sampling. P5 (10.1002/ece3.71307): GBS data of other birds (PRJNA902955); not the source. P4: describes PRJNA674347 only.

</details>

## PRJNA674347

[PRJNA674347](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA674347/) · Fringilla coelebs coelebs isolate:17-825 Genome sequencing and assembly · 1 sample

**P4** · [Recuerda M, Vizueta J, Cuevas-Caballé C, Blanco G, Rozas J, Milá B. 2021. Chromosome-level genome assembly of the common chaffinch (Aves: Fringilla coelebs): a valuable resource for evolutionary biology. Genome Biology and Evolution 13(4):evab034](https://doi.org/10.1093/gbe/evab034)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P4 Data Availability: "The chaffinch genome assembly has been deposited at NCBI under BioProject PRJNA674347 with accession number JADKPM000000000, the raw data are available at SRA NCBI database with accession numbers SRR12998620–SRR12998622" [P4:Data Availability]. The sheet run SRR12998621 is in that range; the ENA report lists exactly three runs for SAMN16636146: SRR12998620 (Hi-C), SRR12998621 (Chicago) and SRR12998622 (Shotgun) [D2]. The BioProject links PMID 33616654, which is P4 [BP(PRJNA674347)] [D3]. The specimen matches: BioSample title "Fringilla coelebs coelebs female" and Torreiglesias, Segovia [R(SAMN16636146):title="Fringilla coelebs coelebs female"] [R(SAMN16636146):geo loc name="Spain: Segovia, Torreiglesias"] against P4 "a common chaffinch female captured in Torreiglesias, Segovia, Spain, in 2017" [P4:Materials and Methods].

</details>

<details>
<summary>Other candidates considered</summary>

P1 (10.1016/j.cub.2020.12.040) uses a "HiRise" version of this assembly as its reference but generated no PRJNA674347 data.

</details>

## Other papers in the review

**P2** · [Leroy T, Rousselle M, Tilak M-K, Caizergues A, Scornavacca C, Recuerda M, Fuchs J, Illera JC, De Swardt DH, Blanco G, Thébaud C, Milá B, Nabholz B. 2020. Island songbirds as windows into evolution in small populations. bioRxiv 2020.04.07.030155 v2 (preprint of P1), with Supplementary Information (Table S3)](https://doi.org/10.1101/2020.04.07.030155)

**P3** · [Recuerda M, Montoya JCH, Blanco G, Milá B. 2024. Repeated evolution on oceanic islands: comparative genomics reveals species-specific processes in birds. BMC Ecology and Evolution 24:140](https://doi.org/10.1186/s12862-024-02320-4)

**P5** · [Condori B, Recuerda M, Illera JC, Milá B. 2025. The relative roles of selection and drift in the chaffinch radiation (Aves: Fringilla) across the Atlantic archipelagos of Macaronesia. Ecology and Evolution 15(4):e71307](https://doi.org/10.1002/ece3.71307)

**P6** · [van Grouw H, Natural History Museum Genome Acquisition Lab, Darwin Tree of Life Barcoding collective, et al. 2024. The genome sequence of the chaffinch, Fringilla coelebs Linnaeus, 1758. Wellcome Open Research 9:207](https://doi.org/10.12688/wellcomeopenres.21279.1)
