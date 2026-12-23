# *Passer domesticus* · Source papers

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJEB27649](#prjeb27649) | 20 | Ravinet M, Elgvin TO, Trier C, Aliabadian M, Gavrilov A, Sæt |
| [PRJNA255814](#prjna255814) | 7 | Elgvin TO, Trier CN, Tørresen OK, Hagen IJ, Lien S, Nederbra |

## PRJEB27649

[PRJEB27649](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB27649/) · Signatures of human-commensalism in the house sparrow genome · 20 samples

**P1** · [Ravinet M, Elgvin TO, Trier C, Aliabadian M, Gavrilov A, Sætre G-P. 2018. Signatures of human-commensalism in the house sparrow genome. Proceedings of the Royal Society B 285: 20181246](https://doi.org/10.1098/rspb.2018.1246)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

The BioProject title and description are the title and abstract of P1, including the 120 resequenced individuals and three Bactrianus populations [BP(PRJEB27649)]. P3 Table S1 lists every one of the 20 sheet birds by its BioSample name (e.g. [R(SAMEA4785080):name="FR041"], [R(SAMEA4785111):name="PO250"], [R(SAMEA4785093):name="KAZ14005"], [R(SAMEA4785112):name="Pdomesticus_10_Golestan_109"]) with reference This study, population, sex and coordinates [P3:Table S1]. The author version P2 describes mist-net sampling, TruSeq gDNA 180 bp libraries and sequencing on HiSeq 2000 and HiSeq X at Genome Quebec [P2:Methods, DNA extraction and sequencing], matching the runs' instruments [RUN(SAMEA4785080):Model="HiSeq X Ten"] [RUN(SAMEA4785112):Model="Illumina HiSeq 2000"] and ENA protocol TRU_SEQ [D1]; the submitter is the authors' centre [RUN(SAMEA4785080):CenterName="UNIVERSITY OF OSLO"]. Runs were released 2018-07-18 and P1 published in August 2018. Table S1 per-bird depths track ours (e.g. Kardeh_4 highest of the Iranian birds in both, 18.4 against [Q(SAMEA4785115):mean_depth=15.96]). The author version's data statement predates deposition (sequence data will be deposited on the European Nucleotide Archive) [P2:Data availability statement]; Europe PMC text-mines PRJEB27649 from the published article [D4], whose text could not be read (P1 not obtained), so the link rests on these matches; see calls.md.

</details>

<details>
<summary>Other candidates considered</summary>

P4 (Elgvin et al. 2017) generated PRJNA255814, not these runs; P5 (David et al. 2024) concerns Norwegian and Finnish sparrows in PRJNA255814; Europe PMC finds no other paper naming PRJEB27649 [D4].

</details>

## PRJNA255814

[PRJNA255814](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA255814/) · Passer domesticus isolate:8887266 Genome sequencing and assembly · 7 samples

**P4** · [Elgvin TO, Trier CN, Tørresen OK, Hagen IJ, Lien S, Nederbragt AJ, Ravinet M, Jensen H, Sætre G-P. 2017. The genomic mosaicism of hybrid speciation. Science Advances 3: e1602996 (with Supplementary Materials: table S1 sequencing scheme for the reference assembly, table S3 sample information)](https://doi.org/10.1126/sciadv.1602996)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement: the raw data have been deposited at the NCBI Sequence Read Archive under BioProject PRJNA255814, accession numbers SRR5407744–SRR5407749 (house sparrow reference assembly) and SRR5369936–SRR5369966 (population whole-genome sequencing) [P4:Acknowledgments, data and materials availability]. All 8 sheet runs fall in these ranges: SRR5407744 and SRR5407747 of the reference individual [R(SAMN02929199):isolate="8887266"], whose mate-pair read counts match table S1 [P4:table S1], and SRR5369957–SRR5369966 of six Norwegian males listed in table S3 by isolate (e.g. [R(SAMN06619692):isolate="8L19786"], [R(SAMN06619700):isolate="8N73248"]) [P4:table S3]. Methods describe generating both the assembly libraries and the 180 bp resequencing libraries [P4:Materials and Methods, Sequencing].

</details>

<details>
<summary>Other candidates considered</summary>

P1 (Ravinet et al. 2018) reuses these birds, citing Elgvin et al. 2017 Science Advances as their reference in Table S1 [P3:Table S1]; P5 (David et al. 2024) names PRJNA255814 in its data statement but reanalyses 33 Norwegian and Finnish sparrows sequenced as in Elgvin et al. 2017 and did not generate these 2017 runs [P5:Materials and Methods].

</details>

## Other papers in the review

**P2** · [Ravinet M, Elgvin TO, Trier C, Aliabadian M, Gavrilov A, Sætre G-P. Signatures of human-commensalism in the house sparrow genome. Author version of P1 (file Ravinet_et_al_Proc_B_preprint.pdf, deposited as AcceptedVersion in the University of Oslo archive, hdl 10852/73681; page header reads 'Submitted to Proceedings of the Royal Society B: For Review Only')](https://hdl.handle.net/10852/73681)

**P5** · [David G, Bertolotti A, Layer R, Scofield D, Hayward A, Baril T, Burnett HA, Gudmunds E, Jensen H, Husby A. 2024. Calling structural variants with confidence from short-read data in wild bird populations. Genome Biology and Evolution 16: evae049](https://doi.org/10.1093/gbe/evae049)
