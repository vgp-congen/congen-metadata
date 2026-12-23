# *Hirundo rustica* · Source papers

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA323498 1](#prjna323498-1) | 2 | Schield et al. 2021, Molecular Ecology |
| [PRJNA323498 2](#prjna323498-2) | 145 | Schield et al. 2024, Science |
| [PRJNA545868](#prjna545868) | 1 | Feng et al. 2020, Nature |
| [PRJNA688938](#prjna688938) | 1 | Secomandi et al. 2023, Cell Reports |
| [PRJNA1008106](#prjna1008106) | 1 | Secomandi et al. 2023, Cell Reports |

## PRJNA323498 1

[PRJNA323498](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA323498/) · Hirundo rustica Genome sequencing and assembly · 2 samples · part of the project, assigned by sample

**P2** · [Schield DR, Scordato ESC, Smith CCR, et al. (2021). Sex-linked genetic diversity and differentiation in a globally distributed avian species complex. Molecular Ecology 30: 2313-2332](https://doi.org/10.1111/mec.15885)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

The two sheet runs SRR14127758 (sample 265) and SRR14131108 (sample 1341) are among 144 WGS runs of this University of Colorado project first public on 2021-04-02 [D2:filereport_PRJNA323498.tsv first_public], the year of P2 (Molecular Ecology 30: 2313-2332), which could not be obtained. Secomandi et al. list the PRJNA323498 WGS data used from Schield et al. 2021 as 143 birds, including "H. r. rustica x H. r. tytleri" from the Russian hybrid zone (16) and "H. r. gutturalis x H. r. tytleri" from the Mongolia/Russia hybrid zone (29) [P4:Table S12]; these two birds are such hybrid-zone birds [R(SAMN18196739):strain="rustica-tytleri"] [R(SAMN18196781):strain="tytleri-gutturalis"], at Hingui (Russia) and Ugii Lake (Mongolia) in the authors' site data [D1:analysis/hzar/data.rustica-tytleri.csv HR265] [D1:analysis/hzar/data.tytleri-gutturalis.csv HR1341]. P2's abstract reports hybrid-zone cline analyses with these data [P2]. Inferred match (release date, dataset composition, hybrid-zone sampling, same group); calls.md, Sources.

</details>

<details>
<summary>Other candidates considered</summary>

P7 (Lombardo et al. 2026, reuse of PRJNA323498 runs for mitogenomes; labels these runs "Smith 2018", contradicted by their 2021 release); 10.1111/mec.14854 (Smith et al. 2018: its WGS runs were released 2018-09-06 as size-fractionation libraries of other birds, not these runs); P3 (reuse: states barn swallow data were generated previously); 10.1093/molbev/msac113 (Lombardo et al. 2022, reuse for mitogenomes); P1 (2024 study; reuses these birds in its analyses)

</details>

## PRJNA323498 2

[PRJNA323498](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA323498/) · Hirundo rustica Genome sequencing and assembly · 145 samples · part of the project, assigned by sample

**P1** · [Schield DR, Carter JK, Scordato ESC, Levin II, et al. (2024). Sexual selection promotes reproductive isolation in barn swallows. Science 386: eadj8766](https://doi.org/10.1126/science.adj8766)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

The 145 sheet runs of this project first public 2024-09-28 to 2024-10-06 [D2:filereport_PRJNA323498.tsv first_public], two months before P1 (Science 386: eadj8766, December 2024), which could not be obtained (HTTP 403). The authors' repository for P1 states "This workflow is a companion to the methods described in Schield et al. 2024. Science" and that raw reads are in NCBI SRA PRJNA323498 [D1:README], and its site, PCA and GWAS sample files list every one of these 145 birds by sample ID with an HR prefix [D1:analysis/hzar/data.rustica-tytleri.csv] [D1:analysis/gemma/popmap.all]. The authors' 2025 paper states its barn swallow data were "generated previously (Smith et al. 2018; Schield et al. 2021; Schield, Carter, et al. 2024)" and lists the pure-population birds of this batch (e.g. HRVN96101, HRNB030, HR1097, HRUWBM90117, HRX242047) under "Schield et al. 2024" [P3:Table S1]. Discrepancy: the same table lists HR1086, HR2171-28193 and HR2171-28186 as "Schield et al. 2021" although their runs were released with this batch in 2024 and the 2021 WGS dataset holds no erythrogaster [P4:Table S12]; they stay on this row (calls.md, Sources). Inferred match because P1's data statement could not be read.

</details>

<details>
<summary>Other candidates considered</summary>

P3 (Schield et al. 2025: reuses these birds; new data in it are other Hirundo species); P7 (Lombardo et al. 2026: reuse for mitogenomes, does not list this batch); 10.1111/evo.14448 (Turbek et al. 2022, China hybrid-zone migration study with a WGS ancestry file on Dryad; not obtained, Wiley 403 and Dryad files 401/403; could have generated some Gansu hybrid-zone data but nothing ties it to these 2024 runs); P2 (2021 data, released 2021)

</details>

## PRJNA545868

[PRJNA545868](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA545868/) · Bird 10,000 Genomes (B10K) Project - Family phase · 1 sample

**P6** · [Feng S, Stiller J, Deng Y, et al. (2020). Dense sampling of bird diversity increases power of comparative genomics. Nature 587: 252-257](https://doi.org/10.1038/s41586-020-2873-9)  
Link: `bioproject_link`

<details>
<summary>Evidence linking these samples to the source</summary>

The BioProject links PMID 33177665 "Dense sampling of bird diversity increases power of comparative genomics" [BP(PRJNA545868)]. P6 generated the B10K family-phase genomes; its Supplementary Table 1 row B10K-DU-001-67 gives Bioproject accession PRJNA545868, BioSample SAMN12253817 and SRA accessions "SRR9947063, SRR9947064, SRR9946690, SRR9946691, SRR9946692, SRR9946693, SRR9946697", which include the three sheet runs [P6:Supplementary Table 1].

</details>

## PRJNA688938

[PRJNA688938](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA688938/) · G10K_VGP_Genome_Sequencing · 1 sample

**P4** · [Secomandi S, Gallo GR, Sozzoni M, Iannucci A, Galati E, Abueg L, Balacco J, et al. (2023). A chromosome-level reference genome and pangenome for barn swallow population genomics. Cell Reports 42: 111992](https://doi.org/10.1016/j.celrep.2023.111992)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P4 key resources table, "10x and Hi-C genomic data for bHirRus1 reference assembly", source "This study", lists "SRA: SRR22566724, SRR22566725, SRR22566726, SRR22566727 (10x)" [P4:Key resources table], which names the sheet run SRR22566725 [RUN(SAMN14675488):LibraryName="bHirRus1_10x_3"]. The data statement says accession numbers are in the key resources table [P4:Data and code availability]. PRJNA688938 is a G10K-VGP data project under PRJNA489243 [D5].

</details>

<details>
<summary>Other candidates considered</summary>

P5 (Formenti et al. 2019: earlier PacBio/Bionano assembly of the same bird, no 10x data)

</details>

## PRJNA1008106

[PRJNA1008106](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1008106/) · Hirundo rustica (Barn swallow) genome, bHirRus1, sequence data. · 1 sample

**P4** · [Secomandi S, Gallo GR, Sozzoni M, Iannucci A, Galati E, Abueg L, Balacco J, et al. (2023). A chromosome-level reference genome and pangenome for barn swallow population genomics. Cell Reports 42: 111992](https://doi.org/10.1016/j.celrep.2023.111992)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

The sheet run SRR25726874 [RUN(SAMN14675488):LibraryName="bHirRus1_10X_3"], first public 2023-08-25 under this G10K project (parent PRJNA641117 [D5]), has the same BioSample, library name (apart from case), spot count and base count [RUN(SAMN14675488):spots="62511150"] [RUN(SAMN14675488):bases="18878367300"] as SRR22566725, which P4 lists as its own 10x data [P4:Key resources table]. It is a later deposit of the same sequencing data, generated by P4. Inferred from identical run statistics; calls.md, Sources.

</details>

## Other papers in the review

**P3** · [Schield DR, Carter JK, Alderman MG, Farleigh K, Highland DK, Safran RJ (2025). Recombination rate and recurrent linked selection shape correlated genomic landscapes across a continuum of divergence in swallows. Molecular Ecology 34: e70074. With Supporting Information (Table S1: samples, museum accessions, country, sex, depth, source study)](https://doi.org/10.1111/mec.70074)

**P5** · [Formenti G, Chiara M, Poveda L, Francoijs KJ, Bonisoli-Alquati A, Canova L, Gianfranceschi L, Horner DS, Saino N (2019). SMRT long reads and Direct Label and Stain optical maps allow the generation of a high-quality genome assembly for the European barn swallow (Hirundo rustica rustica). GigaScience 8: giy142](https://doi.org/10.1093/gigascience/giy142)

**P7** · [Lombardo G, Gallo GR, De Benedictis A, Cavallini M, Formenti G, Binelli G, et al. (2026). Mitogenomes reveal novel phylogeographic patterns and temporal evolutionary history of barn swallows and close relatives. International Journal of Molecular Sciences 27: 7433](https://doi.org/10.3390/ijms27167433)
