# *Balaenoptera musculus* · Source papers

Prepared by AI review agents on 2026-12-26 · **Reviewed by Tim on 2026-12-26** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA955240](#prjna955240) | 20 | Wolf et al. 2025, Molecular Ecology |
| [PRJNA389516](#prjna389516) | 1 | Árnason et al. 2018, Science Advances |
| [PRJNA1008646](#prjna1008646) | 1 | Bukhman et al. 2024, Molecular Biology and Evolution |

## PRJNA955240

[PRJNA955240](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA955240/) · Ocean-wide conservation genomics of blue whales suggest new Northern Hemisphere subspecies. · 20 samples

**P1** · [Wolf M, de Jong MJ, Janke A (2025). Ocean-Wide Conservation Genomics of Blue Whales Suggest New Northern Hemisphere Subspecies. Molecular Ecology 34(2):e17619](https://doi.org/10.1111/mec.17619)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement: "Raw sequencing reads of blue whales have been deposited at the National Center for Biotechnology Information under the BioProject PRJNA955240" [P1:Data Availability Statement]. The BioProject title is the paper title and its description names the SWFSC MMaSTR collection and the Senckenberg/LOEWE-TBG authors [BP(PRJNA955240)]. P1 Table S1 lists all 20 sheet runs by SRA accession with SWFSC IDs equal to the BioSample names [P1:Table S1]; methods describe generating them ("All Illumina paired-end libraries were prepared by Novogene", NovaSeq 6000) [P1:Methods]. The ENA run report shows 20 runs in 20 submissions, all NovaSeq 6000 [D1].

</details>

<details>
<summary>Other candidates considered</summary>

Reuse of these runs: none found (searches below found only P1).

</details>

## PRJNA389516

[PRJNA389516](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA389516/) · Baleen whale resequencing · 1 sample

**P2** · [Árnason Ú, Lammers F, Kumar V, Nilsson MA, Janke A (2018). Whole-genome sequencing of the blue whale and other rorquals finds signatures for introgressive gene flow. Science Advances 4(4):eaap9873](https://doi.org/10.1126/sciadv.aap9873)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement: "Raw sequencing reads for the baleen whales and the hippopotamus have been deposited at the National Center for Biotechnology Information under BioProjects PRJNA389516 and PRJNA389773, respectively" [P2:Data and materials availability]. P2 sequenced a blue whale from a cell culture established by the first author (Materials and Methods) and its table S1 gives 1,131,873,174 blue whale reads [P2:table S1]; SRR5665644 (library Bmu_8065_1, Illumina HiSeq 2000) is the only blue whale run of the project [D2] and has 1,119,045,014 reads [RUN(SAMN07201754):spots="559522507"]. Experiment title "Illumina sequencing of blue whale: cell culture" [D5].

</details>

<details>
<summary>Other candidates considered</summary>

10.1007/s10592-023-01584-5 (P4, Jossey et al. 2024): "archived genomic sequences from a NA blue whale (SRR5665644) ... were downloaded from GenBank" [P4:Methods], reuse. 10.1093/molbev/msae036 (P3): reanalysed "previously published Atlantic blue whale reads by (Árnason et al. 2018)", reuse. 10.1371/journal.pone.0222004 (Westbury et al. 2019): "we downloaded raw reads for ... blue whale (SRR5665644)", reuse. 10.1038/s41467-023-40052-z (Nigenda-Morales et al. 2023): downloaded SRR5665644 from SRA, reuse.

</details>

## PRJNA1008646

[PRJNA1008646](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1008646/) · Balaenoptera musculus (blue whale) genome, mBalMus1, sequence data · 1 sample

**P3** · [Bukhman YV, Morin PA, Meyer S, Chu LF, Jacobsen JK, Antosiewicz-Bourget J, et al. (2024). A High-Quality Blue Whale Genome, Segmental Duplications, and Historical Demography. Molecular Biology and Evolution 41(3):msae036](https://doi.org/10.1093/molbev/msae036)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

The BioProject holds the raw data of the reference specimen mBalMus1 (title; TopAdmin parent PRJNA557693 in the BioProject record [D6]) and was released 2023-08 [RUN(SAMN12287136):ReleaseDate]. P3 is the genome paper for this specimen and assembly ("Primary pseudohaplotype assembly is mBalMus1.pri.v3 ... GenBank accession GCA_009873245.3"), but its data statement points to GenomeArk, not to this BioProject [P3:Data Availability]. Link by sample match: the sheet run SRR25748645 belongs to the reference BioSample [REF:accession] and is library mBalMus1_10x_1 [RUN(SAMN12287136):LibraryName="mBalMus1_10x_1"], experiment titled "whole genome sequencing with 10X linked reads" [D4]; P3 describes making 10X Genomics Chromium libraries from DNA of the same animal's fibroblast culture BW-04, "four unique 10X indexes ... run on three Illumina HiSeq 3000 lanes with paired-end 170 base pair reads" [P3:Supplementary Methods]. SRA gives three 10x runs [D3] with 340-base spots (2 x 170) [RUN(SAMN12287136):avgLength="340"]; SRA gives the instrument as NovaSeq 6000 [RUN(SAMN12287136):Model="Illumina NovaSeq 6000"] where P3 says HiSeq 3000 (calls.md, BioProject sources).

</details>

<details>
<summary>Other candidates considered</summary>

10.1111/mec.17619 (P1) analysed "another North Pacific individual (Bukhman et al. 2024)" from the "VGP reposit.", reuse.

</details>

## Other papers in the review

**P4** · [Jossey S, Haddrath O, Loureiro L, et al., Engstrom MD (2024). Population structure and history of North Atlantic blue whales (Balaenoptera musculus musculus) inferred from whole genome sequence analysis. Conservation Genetics 25(2):357-371](https://doi.org/10.1007/s10592-023-01584-5)
