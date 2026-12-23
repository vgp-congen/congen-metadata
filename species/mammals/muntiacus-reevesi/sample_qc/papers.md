# *Muntiacus reevesi* · Source papers

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA1033834](#prjna1033834) | 62 | Chen et al. 2024, Diversity and Distributions |
| [PRJNA438286](#prjna438286) | 1 | Chen et al. 2019, Science |
| [PRJNA542137](#prjna542137) | 1 | Mudd et al. 2020, Communications Biology |
| [PRJNA640966](#prjna640966) | 1 | Yin et al. 2021, Nature Communications |

## PRJNA1033834

[PRJNA1033834](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1033834/) · Muntiacus reevesi whole genome resequencing · 62 samples

**P1** · [Chen G-T, Sun Z-L, Shi W-B, Wang H, Shi G-H, Hu Y-B, Fan H-Z, Wu Q, Zhang B-W (2024) Climatic fluctuations, geographic features, and evolutionary forces: Shaping high genomic diversity and local adaptation in Muntiacus reevesi. Diversity and Distributions 30(9): e13904](https://doi.org/10.1111/ddi.13904)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 reports "resequencing data from 62 genomes" of M. reevesi from "Southern China" in populations DB, WJW, WL, BA and QL [D1:abstract]; this project has exactly 62 BioSamples, each with one run, named by the same population codes (DB-n, WL-n, Ba-n, Qin-n; J-n, WN-n and WY-n correspond to the WJW population of Wannan, Jiulingshan and Wuyishan) [R(SAMN38047250):name="Ba-10"]. The project describes resequencing M. reevesi "from central and southern China to investigate its genetic diversity and evolutionary processes" [BP(PRJNA1033834)], the paper's subject. Institutions agree: P1's authors are at the School of Life Sciences, Anhui University, and the State Key Laboratory of Mycology, Institute of Microbiology, CAS [D2]; the runs were submitted by [RUN(SAMN38047250):CenterName="SCHOOL OF LIFE AND SCIENCES"] and the BioSamples by [R(SAMN38047250):INSDC center name="the State Key Laboratory of Mycology, Institute of Microbiology"]. Timing agrees: BioSamples public 2023-10-31 [R(SAMN38047250):INSDC first public="2023-10-31T00:00:00Z"], paper received 2023-11-06 and published 2024-07-15 [D1], runs released 2024-05-01. HiSeq paired 150 bp resequencing at about 13x fits a 29-million-SNP population study. The data availability statement could not be read (full text not obtained), so the link rests on these matches (calls.md, DEC3).

</details>

<details>
<summary>Other candidates considered</summary>

P6 (Sun et al. 2021, Current Zoology; same group): earlier study of the same seven mountain populations with skin samples, microsatellites and mtDNA; generated none of these runs. Sun et al. 2019 (Diversity and Distributions 25: 116-128), cited by P6 for the sampling: not a genome study; not obtained. No other candidate found.

</details>

## PRJNA438286

[PRJNA438286](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA438286/) · Ruminant Genome Project · 1 sample

**P2** · [Chen L, Qiu Q, Jiang Y, Wang K, Lin Z, Li Z, Bibi F, Yang Y, Wang J, Nie W, et al. (2019) Large-scale ruminant genome sequencing provides insights into their evolution and distinct traits. Science 364(6446): eaav6202](https://doi.org/10.1126/science.aav6202)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

The BioProject links PMID 31221828, P2, which reports "de novo assembled genomes of 44 ruminant species" [BP(PRJNA438286)] [D9:PMID 31221828 abstract]. This BioSample (isolate CIJ-jz) is the source of the project's M. reevesi assembly GCA_006408525.1 "CIJ", submitted by Northwestern Polytechnical University, P2's lead institution, and released 2019-06-24, three days after P2 (2019-06-21) [D5:GCA_006408525.1 biosample] [R(SAMN08714475):INSDC center name="Northwestern Polytechnical University"]. The five sheet runs are mate-pair libraries from 2014 flowcells with design description "genome assembly", the kind of data used to build such assemblies [D4:SRX13136604 DESIGN_DESCRIPTION] [RUN(SAMN08714475):LibraryName="140916_I646_FCC4LPMACXX_L4_WHANItafRUADDLAAPEI-17"]; they were released only in 2021 [RUN(SAMN08714475):ReleaseDate]. P2's text and Table S1 were not obtained, so its data statement and whether it lists this specimen are unread; the link is an inference (calls.md, DEC4).

</details>

<details>
<summary>Other candidates considered</summary>

P4 (Yin et al. 2021) cites PRJNA438286 only for M. crinifrons PacBio and H. inermis data, not M. reevesi. Europe PMC searches for the runs and BioSample found no later paper reporting these runs.

</details>

## PRJNA542137

[PRJNA542137](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA542137/) · Muntiacus reevesi isolate:UCam_UCB_Mr Genome sequencing and assembly · 1 sample

**P3** · [Mudd AB, Bredeson JV, Baum R, Hockemeyer D, Rokhsar DS (2020) Analysis of muntjac deer genome and chromatin architecture reveals rapid karyotype evolution. Communications Biology 3: 480](https://doi.org/10.1038/s42003-020-1096-9)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

"The assemblies, annotations, and raw data for M. muntjak and M. reevesi were deposited at NCBI under BioProjects PRJNA542135 and PRJNA542137, respectively." [P3:Data availability]. The sheet run SRR9037359 is the 10x Chromium library P3 describes: Supplementary Table 2 gives 696,864,964 reads and 104,529,744,600 bases for M. reevesi 10x [P3:Supplementary Table 2], equal to the run's read pairs [RUN(SAMN11611988):spots="348432482"] and ENA bases [D6:filereport_PRJNA542137.tsv base_count]. The BioProject also links P3 [BP(PRJNA542137)].

</details>

<details>
<summary>Other candidates considered</summary>

bioRxiv preprint 10.1101/772343 (linked by the BioProject) is an earlier version of P3, not separately read. P4 reanalysed these Hi-C data (reuse).

</details>

## PRJNA640966

[PRJNA640966](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA640966/) · chromosome evolution of muntjac deer · 1 sample

**P4** · [Yin Y, Fan H, Zhou B, Hu Y, Fan G, Wang J, Zhou F, Nie W, Zhang C, Liu L, et al. (2021) Molecular mechanisms and topological consequences of drastic chromosomal rearrangements of muntjac deer. Nature Communications 12: 6858](https://doi.org/10.1038/s41467-021-27091-0)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

"The sequencing data generated in this study have been deposited in the NCBI Sequence Read Archive under accession number PRJNA640966." [P4:Data availability]. The sheet runs are Hi-C lanes XJM_Hi-C_L1, L6 and L12 of animal MRE1 [RUN(SAMN15339013):LibraryName="XJM_Hi-C_L1"]; P4 lists MRE1 Hi-C raw data of 818.6 Gb [P4:Supplementary Table 4], equal to the summed bases of this BioSample's twelve Hi-C runs in ENA [D7:filereport_PRJNA640966.tsv base_count].

</details>

<details>
<summary>Other candidates considered</summary>

P3 (Mudd et al. 2020) generated M. reevesi data under PRJNA542137, not this project.

</details>

## Other papers in the review

**P5** · [Ewart N, Wawman DC, et al. (2024) The genome sequence of Reeves' muntjac, Muntiacus reevesi (Ogilby, 1839). Wellcome Open Research 9: 368](https://doi.org/10.12688/wellcomeopenres.22608.1)

**P6** · [Sun Z, Orozco-terWengel P, Chen G, Sun R, Sun L, Wang H, Shi W, Zhang B, Wang Y (2021) Spatial dynamics of Chinese Muntjac related to past and future climate fluctuations. Current Zoology 67(4): 361-370](https://doi.org/10.1093/cz/zoaa080)

**P7** · [Yang F, O'Brien PCM, Wienberg J, Ferguson-Smith MA (1997) A reappraisal of the tandem fusion theory of karyotype evolution in Indian muntjac using chromosome painting. Chromosome Research 5: 109-117](https://doi.org/10.1023/a:1018466107822)
