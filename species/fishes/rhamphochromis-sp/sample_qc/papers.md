# *Rhamphochromis sp* · Source papers

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJEB21343](#prjeb21343) | 9 | Blumer LM, Burskaia V, Artiushin I, Saha J, ... Turner GF, D |
| [PRJNA1241418](#prjna1241418) | 2 | Yang L, Scott H, Ngatunga BP, Shechonge AH, Turner GF, Genne |

## PRJEB21343

[PRJEB21343](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB21343/) · Whole_genome_sequences_of_Lake_Malawi_haplochromine_cichlid_fish · 9 samples

**P2** · [Blumer LM, Burskaia V, Artiushin I, Saha J, ... Turner GF, Durbin R, Svardal H. 2025. Introgression dynamics of sex-linked chromosomal inversions shape the Malawi cichlid radiation. Science 388(6752):eadr9961.](https://doi.org/10.1126/science.adr9961)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement: "Accession numbers of raw sequencing data are given in Table S1" [P2:Data and materials availability]. Table S1, the per-sample metadata of the paper's main call set, lists all nine sheet BioSamples SAMEA117806289-SAMEA117806297 under Bioproject PRJEB21343 with sequence IDs cichlid7050797-cichlid7050805 [P2:Table S1], matching the records, e.g. [R(SAMEA117806289):title="cichlid7050797"] and [R(SAMEA117806297):title="cichlid7050805"]. The Methods describe generating such data: Sanger WGS NEB Ultra II libraries sheared to 450 bp and sequenced on Illumina HiSeq [P2:Supplementary Materials, Short read sequencing], as in [RUN(SAMEA117806289):InsertSize="450"] and [RUN(SAMEA117806289):Model="HiSeq X Ten"]. All nine runs belong to one ENA submission, ERA31203535, first public 2025-03-14 [D1], the year of publication. PRJEB21343 is a long-running umbrella project for Malawi cichlid genomes (1016 runs [D1]), so the attribution rests on Table S1 naming these BioSamples, not on project membership. The sampling team's species account also attributes these genomes to Blumer et al. 2025 [P3:MC858].

</details>

<details>
<summary>Other candidates considered</summary>

P1 (10.1101/gr.281193.125, the papers_consulted lead in congen-metadata for this project): it generated PRJNA1241418 and its sequencing table lists none of these nine samples [P1:Table S3]. 10.1093/molbev/msaf147 (Europe PMC full-text hit for PRJEB21343): deepwater Diplotaxodon visual adaptation; reuses the project for other species, does not mention R. sp. chilingali.

</details>

## PRJNA1241418

[PRJNA1241418](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1241418/) · Population sequencing of multiple species of the genus Rhamphochromis Raw sequence reads · 2 samples

**P1** · [Yang L, Scott H, Ngatunga BP, Shechonge AH, Turner GF, Genner MJ. 2026. Dynamic body size evolution during speciation of predatory cichlid fishes in the Lake Malawi superradiation. Genome Research 36(5):949.](https://doi.org/10.1101/gr.281193.125)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement: "The sequence data generated in this study have been submitted to the NCBI BioProject database (https://www.ncbi.nlm.nih.gov/bioproject/) under accession number PRJNA1241418" [P1:Data access]. Table S3 rows BR_6A and BR_6C (accession "This study") match [R(SAMN47584600):isolate="BR_6A"] and [R(SAMN47584601):isolate="BR_6C"]; their raw read counts 68849738 and 64804816 [P1:Table S3] are exactly twice [RUN(SAMN47584600):spots="34424869"] and [RUN(SAMN47584601):spots="32402408"]. Novogene 150 bp paired-end WGS [P1:Methods, DNA extraction and sequencing] fits [RUN(SAMN47584600):Model="Illumina NovaSeq 6000"]. The project holds 48 runs from 48 samples, three of them R. sp. chilingali (BR_6B, SAMN47584602, is not on the sample sheet) [D2]. The BioProject XML lists no publication (archive/api/ncbi/rhasp_efetch_bioproject_PRJNA1241418.xml).

</details>

## Other papers in the review

**P3** · [Turner GF, Genner MJ. 2025. Identification of the cichlid fishes of Lake Malawi/Nyasa part 3: Rhamphochromina and others. EcoEvoRxiv preprint.](https://doi.org/10.32942/X2807R)

**P4** · [Turner GF, Ngatunga BP, Genner MJ. 2019. The natural history of the satellite lakes of Lake Malawi. EcoEvoRxiv preprint.](https://doi.org/10.32942/osf.io/sehdq)

**P5** · [Turner GF, Crampton DA, Genner MJ. 2023. A new species of Lethrinops (Cichliformes: Cichlidae) from a Lake Malawi satellite lake, believed to be extinct in the wild. Zootaxa 5318(4):515-530.](https://doi.org/10.11646/zootaxa.5318.4.5)

**P6** · [Turner GF, Crampton DA, Genner MJ. 2023. A new species of Lethrinops (Cichliformes: Cichlidae) from a Lake Malawi satellite lake, believed to be extinct in the wild. bioRxiv preprint 2023.03.17.533142 (author version of P5).](https://doi.org/10.1101/2023.03.17.533142)
