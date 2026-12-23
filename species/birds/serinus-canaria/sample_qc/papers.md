# *Serinus canaria* · Source papers

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA300534](#prjna300534) | 5 | Lopes RJ, Johnson JD, Toomey MB, Ferreira MS, Araujo PM, Mel |
| [PRJNA559291](#prjna559291) | 1 | Gazda MA, Toomey MB, Araujo PM, Lopes RJ, Afonso S, Myers CA |
| [PRJNA591356](#prjna591356) | 2 | Gazda MA, Araujo PM, Lopes RJ, Toomey MB, Andrade P, Afonso |
| [PRJNA1089087](#prjna1089087) | 1 | Guimaraes-Moreira M, Marques CI, Afonso S, Lacerda B, Carnei |
| [PRJNA602931](#prjna602931) | 4 | Madison FN, Conte MA, Brown JA, Carleton KL, Dooling RJ. 202 |
| [PRJNA1435549](#prjna1435549) | 1 | No source paper found |
| [PRJNA1435550](#prjna1435550) | 1 | No source paper found |

## PRJNA300534

[PRJNA300534](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA300534/) · Red coloration in Birds · 5 samples

**P1** · [Lopes RJ, Johnson JD, Toomey MB, Ferreira MS, Araujo PM, Melo-Ferreira J, Andersson L, Hill GE, Corbo JC, Carneiro M. 2016. Genetic basis for red coloration in birds. Current Biology 26(11):1427-1434](https://doi.org/10.1016/j.cub.2016.03.076)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 Accession Numbers: "Accession number for the whole-genome resequencing and RNA-seq read data - GenBank:SRP065487" [P1:Accession Numbers]. The ENA run report [D1] gives SRP065487 as the secondary study of PRJNA300534 and lists the five sheet runs (SRR2895919 RED, SRR2895902 WILD, SRR2895768 BRI, SRR2896023 GIB, SRR2895901 WR). P1 Results: "we performed whole-genome sequencing of pooled DNA samples from red factor canaries, common canaries (both domestic and wild), and red siskins (Table S1)" [P1:Results]; the BioProject describes the same comparison of red siskins, common canaries and red factor canaries [BP(PRJNA300534)] and links PMID 27212400. Per-pool sizes are in Table S1 (P2, not obtained); P4 (Table S4) independently gives 16 birds and 202,038,581 trimmed reads for the red lipochrome pool from this study, consistent with RED [RUN(SAMN04225732):spots="108944741"] (217.9 M reads before trimming)

</details>

<details>
<summary>Other candidates considered</summary>

P4 (urucum preprint) reuses the red lipochrome pool: "we further used whole-genome resequencing data of a DNA pool of red lipochrome birds (n=16, coverage = 17X) from a previous study" [P4:Results]; incidental Europe PMC hits for PRJNA300534: 10.1073/pnas.1700751114 (SCARB1, 2017) and 10.1093/ve/veab003 (deltavirus discovery in public SRA data, 2021), both published after P1 reported generating these runs; not read

</details>

## PRJNA559291

[PRJNA559291](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA559291/) · Urucum canary pool-seq · 1 sample

**P3** · [Gazda MA, Toomey MB, Araujo PM, Lopes RJ, Afonso S, Myers CA, Serres K, Kiser PD, Hill GE, Corbo JC, Carneiro M. 2020. Genetic basis of de novo appearance of carotenoid ornamentation in bare parts of canaries. Molecular Biology and Evolution 37(5):1317-1328](https://doi.org/10.1093/molbev/msaa006)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Published article P3 not obtained; its author version P4 (bioRxiv preprint, same title and authors) states "Whole genome sequencing data have been deposited in GenBank under the bioproject PRJNA559291" [P4:Methods] and describes generating the data: "we performed whole-genome resequencing of a DNA pool of urucum individuals (n=20)" [P4:Methods]. The sheet run [RUN(SAMN12532845):LibraryName="Uruc_wgs_pool_seq"] is the project's only WGS run ([D1]; the other run, SRR9929984, is MiSeq amplicon and not on the sheet). P4 Table S4 gives 222,250,123 trimmed reads for the urucum pool, consistent with [RUN(SAMN12532845):spots="119843533"] (239.7 M reads before trimming). Differences between preprint and published version could not be checked

</details>

## PRJNA591356

[PRJNA591356](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA591356/) · A GENETIC MECHANISM FOR SEXUAL DICHROMATISM IN BIRDS · 2 samples

**P5** · [Gazda MA, Araujo PM, Lopes RJ, Toomey MB, Andrade P, Afonso S, Marques C, Nunes L, Pereira P, Trigo S, Hill GE, Corbo JC, Carneiro M. 2020. A genetic mechanism for sexual dichromatism in birds. Science 368(6496):1270-1274](https://doi.org/10.1126/science.aba0803)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

P5 not obtained, so no data statement was read. Match by independent details: the BioProject title is P5's title word for word ("A genetic mechanism for sexual dichromatism in birds") [BP(PRJNA591356)]; the submitter is CIBIO, the institution of P5's first and last authors (Crossref metadata of P5); the BioProject describes the study design of P5 ("we sequenced the two pools of mosaic canary: yellow and red. Then we looked at the allelic imbalance in BCO2 gene. Finally, to put our results in broader context we performed RNAseq of 3 species: wild type canary, European Serin and House Finch") and P5's abstract reports trans-regulation of BCO2 in mosaic canaries and related species; the project holds exactly the RNA-seq of canary, Serinus serinus and Haemorhous mexicanus and the two WGS pools [D1]. Runs released 2020-11-16, five months after P5 (June 2020). See calls.md "Source of PRJNA591356"

</details>

## PRJNA1089087

[PRJNA1089087](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1089087/) · The genetics of acromelanism in domestic canaries · 1 sample

**P6** · [Guimaraes-Moreira M, Marques CI, Afonso S, Lacerda B, Carneiro M, Araujo PM. 2024. A missense mutation in the tyrosinase gene explains acromelanism in domesticated canaries. Animal Genetics 55(6):838-842](https://doi.org/10.1111/age.13481)  
Link: `bioproject_link`

<details>
<summary>Evidence linking these samples to the source</summary>

The BioProject links P6 as its publication ("A missense mutation in the tyrosinase gene explains acromelanism in domesticated canaries") [BP(PRJNA1089087)], and P6's abstract says the authors "compared the genomes of pearl and non-pearl canaries" (Crossref abstract). The BioSample collector Pedro Miguel Araujo [R(SAMN40544623):collected_by] is P6's last author, and both the BioSample place [R(SAMN40544623):geo_loc_name="Portugal: Coimbra"] and P6 affiliations are Coimbra. P6 full text not obtained: the data statement and the description of generating this pool were not read

</details>

## PRJNA602931

[PRJNA602931](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA602931/) · Genetic Basis of Auditory Pathology in the Belgian Waterslager Canary · 4 samples

**P7** · [Madison FN, Conte MA, Brown JA, Carleton KL, Dooling RJ. 2025. Whole genome sequencing identifies genetic candidates for high-frequency hearing loss in canaries (Serinus canaria). Journal of the Acoustical Society of America 157(4):2330-2335](https://doi.org/10.1121/10.0036218)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

P7 not obtained, so no data statement or sample table was read. Match by independent details: P7 authors are at the University of Maryland, College Park (Crossref), the submitting centre of these runs [R(SAMN13911125):INSDC center name="University of Maryland College Park"]; P7 abstract: "we investigated the possible genetic basis for this hearing loss in the Belgian Waterslager canary by conducting whole-genome Illumina (San Diego, CA) sequencing in three canary strains", naming the American Singer as a control strain, while the BioProject reports "whole-genome Illumina sequencing in three canary strains: Border (male, n=5), American Singer (male, n=5), and BW (male=3, female=2)" and a Z-linked factor [BP(PRJNA602931)]; P7 reports male-specific BW variants. Runs are Illumina HiSeq 2000 [RUN(SAMN13911125):Model="Illumina HiSeq 2000"], released 2021-01-23, before P7 (2025). The four sheet samples are 4 of the 5 BW birds in the project (W84-13, SAMN13911129, is not on the sheet) [D1]. See calls.md "Source of PRJNA602931"

</details>

## PRJNA1435549

[PRJNA1435549](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1435549/) · Serinus canaria (canary) genome, bSerCaa2, sequence data · 1 sample

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

VGP trio-parent sequencing of the mother bSerCaa2 of the reference individual bSerCaa1 (G10K / Vertebrate Genome Lab) [BP(PRJNA1435549)]; parent project PRJNA1433015 (BioProject XML). No genome paper or note was found for bSerCaa1 or GCA_055764355.1 (assembly released 2026-03-10). The BioProject does not say the data are unpublished or a pre-publication release, so the status is none found

</details>

## PRJNA1435550

[PRJNA1435550](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1435550/) · Serinus canaria (canary) genome, bSerCaa3, sequence data · 1 sample

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

VGP trio-parent sequencing of the father bSerCaa3 of the reference individual bSerCaa1 (G10K / Vertebrate Genome Lab) [BP(PRJNA1435550)]; parent project PRJNA1433015 (BioProject XML). No genome paper or note was found for bSerCaa1 or GCA_055764355.1. The BioProject does not say the data are unpublished or a pre-publication release, so the status is none found

</details>

## Other papers in the review

**P4** · [Gazda MA, Toomey MB, Araujo PM, Lopes RJ, Afonso S, Myers C, Serres K, Kiser PD, Hill GE, Corbo JC, Carneiro M. 2019. Genetic basis of de novo appearance of carotenoid ornamentation in bare parts of canaries. bioRxiv 762112 (v1, 2019-09-09), preprint of P3](https://doi.org/10.1101/762112)
