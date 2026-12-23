# *Labrus bergylta* · Source papers

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA1197174](#prjna1197174) | 129 | Jansson E, Ayllon F, Rubin C-J, Casas L, Saborido-Rey F, Fur |
| [PRJEB6999](#prjeb6999) | 1 | Grant B. 2016. Development of broodstock management and husb |
| [PRJNA607895](#prjna607895) | 1 | Margaryan A, Noer CL, Richter SR, Restrup ME, Bülow-Hansen J |

## PRJNA1197174

[PRJNA1197174](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1197174/) · Labrus bergylta Raw sequence reads · 129 samples

**P1** · [Jansson E, Ayllon F, Rubin C-J, Casas L, Saborido-Rey F, Furmanek T, Brieuc MSO, Villegas-Rios D, Quintela M, Edvardsen RB, Lille-Langøy R, Glover KA. 2025. Genomic landscape of divergence in ballan wrasse (Labrus bergylta). Molecular Ecology 34(21):e17732](https://doi.org/10.1111/mec.17732)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data Availability Statement of P1: "Raw sequences are stored in NCBI read archive as BioProject PRJNA1197174" [P1:Data Availability Statement]. The methods describe generating these data: Illumina DNA (tagmentation) libraries sequenced at the Norwegian Sequencing Centre on a NovaSeq S4 flow cell, 150 bp paired-end [P1:Library Preparation and Sequencing]; the runs are NovaSeq 6000 paired-end, about 302 bp per spot [RUN(SAMN45926536):Model="Illumina NovaSeq 6000"]. Sites VGO, BRK, CONC, FLO and SMO in P1 match the site codes in the library names (e.g. [RUN(SAMN45926536):LibraryName="001-CONC-P3"]) and the BioSample places; the authors' per-individual file [D1] lists 145 of the 154 project libraries by the same numbers. The BioProject description repeats the study aim of P1 ("investigate genome-wide patterns of divergence across the species distribution area") [BP(PRJNA1197174)]. Europe PMC full-text search for the accession returns only P1.

</details>

<details>
<summary>Other candidates considered</summary>

Casas et al. 2021 [P4] used fish from the same Vigo and Concarneau collections (P1 says the non-Norwegian samples were used there; dates and the site label "Coastal Concarneau" match) but generated SphI RAD data under PRJNA577629, not these WGS runs: it informs origin only.

</details>

## PRJEB6999

[PRJEB6999](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB6999/) · Development of broodstock management and husbandry tools for improved hatchery performance of ballan wrasse (Labrus bergylta). · 1 sample

**P2** · [Grant B. 2016. Development of broodstock management and husbandry tools for improved hatchery performance of ballan wrasse (Labrus bergylta). PhD thesis, Institute of Aquaculture, University of Stirling. Chapter 2: Genetic population structure of wild ballan wrasse (Labrus bergylta) in the UK and Norway](https://hdl.handle.net/1893/24416)  
Link: `bioproject_link`

<details>
<summary>Evidence linking these samples to the source</summary>

The project description ends with the thesis link "Bridie Grant, PhD These: https://hdl.handle.net/1893/24416" [BP(PRJEB6999)], also in the ENA study record [D3]. P2 chapter 2 describes generating these data: 20 wild fish from each of four locations (Rong, Shetland, Ardtoe, Machrihanish; n = 80) individually barcoded, SbfI RAD libraries in 5 pools of 16, sequenced on Illumina HiSeq 100 bp paired-end at the GenePool facility, Edinburgh [P2:2.2.3; Table 2.1]. The sheet run matches: SbfI RAD protocol [D3:ERR580958 library_construction_protocol], Illumina HiSeq 2500 paired 2 x 100 bp [RUN(SAMEA2707596):Model="Illumina HiSeq 2500"], and the BioSample describes the same 80-fish barcoded pool [R(SAMEA2707596):description="Multiplexed pool (barcoded): including Ardtoe_1-20, Berg_1-20, Mach_1-20 and Shetland_1-20"]. The record calls the Norwegian group "Berg" where P2 Table 2.1 says "Rong" (same count, 20 each; Rong lies in the Bergen area); the other three names agree.

</details>

<details>
<summary>Other candidates considered</summary>

Seljestad et al. 2020 [P5] mined these RAD reads for SNP discovery ("mining RAD sequences from ballan wrasse available from NCBI (BioSample: SAMEA2707596; SRA: ERS529359)"): reuse. The thesis's listed papers (Aquaculture 464:505-514, Aquaculture 456:44-49, J Fish Biol 84:1842-1862) were not checked; Europe PMC finds no paper citing PRJEB6999 or ERP006681.

</details>

## PRJNA607895

[PRJNA607895](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA607895/) · Raw sequence reads from Danish species · 1 sample

**P3** · [Margaryan A, Noer CL, Richter SR, Restrup ME, Bülow-Hansen JL, Leerhøi F, Langkjær EMR, Gopalakrishnan S, Carøe C, Gilbert MTP, Bohmann K. 2021. Mitochondrial genomes of Danish vertebrate species generated for the national DNA reference database, DNAmark. Environmental DNA 3(2):472-480](https://doi.org/10.1002/edn3.138)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data availability statement of P3: "Raw sequencing data are deposited in the SRA under project number PRJNA607895" [P3:Data Availability Statement]. P3 describes genome skimming of 210 vouchered specimens from the Natural History Museum of Denmark, libraries sequenced mainly on Illumina HiSeq 4000 150 bp paired-end [P3:2.1-2.2]; the sheet run is a HiSeq 4000 paired-end library named DM350 [RUN(SAMN14333373):LibraryName="DM350"] [D4], and the project description gives the same purpose ("sequenced with the purpose of assembling mito genomes") [BP(PRJNA607895)]. The DM350 row of P3 Table S1 could not be read (supplement not obtained), so the specimen is linked through the BioSample isolate and the museum record [D5] instead.

</details>

<details>
<summary>Other candidates considered</summary>

Europe PMC "PRJNA607895" hits doi:10.1186/s12864-026-12770-3 (Apis mellifera insecticide-target study) and doi:10.1093/nargab/lqab071 (CONSULT contamination removal): reuse or unrelated, not read in full.

</details>

## Other papers in the review

**P4** · [Casas L, Saenz-Agudelo P, Villegas-Rios D, Irigoien X, Saborido-Rey F. 2021. Genomic landscape of geographically structured colour polymorphism in a temperate marine fish. Molecular Ecology 30(5):1281-1296](https://doi.org/10.1111/mec.15805)

**P5** · [Seljestad GW, Quintela M, Faust E, et al. 2020. "A cleaner break": genetic divergence between geographic groups and sympatric phenotypes revealed in ballan wrasse (Labrus bergylta). Ecology and Evolution 10(12):6120-6135](https://doi.org/10.1002/ece3.6404)
