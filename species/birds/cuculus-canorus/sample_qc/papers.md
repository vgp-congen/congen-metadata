# *Cuculus canorus* · Source papers

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA212870](#prjna212870) | 1 | Zhang et al. 2014, GigaScience |
| [PRJNA614488 1](#prjna614488-1) | 260 | Merondun et al. 2025, Science |
| [PRJNA614488 2](#prjna614488-2) | 1 | Merondun 2024, Dissertation |
| [PRJNA614488 3](#prjna614488-3) | 2 | Merondun et al. 2025, Science |
| [PRJNA973617 1](#prjna973617-1) | 49 | Merondun et al. 2024, Science Advances |
| [PRJNA973617 2](#prjna973617-2) | 3 | Merondun et al. 2025, Science |
| [PRJNA1170948](#prjna1170948) | 7 | No source paper found |

## PRJNA212870

[PRJNA212870](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA212870/) · Cuculus canorus Genome sequencing and assembly · 1 sample

**P6** · [Zhang G, Li B, Li C, Gilbert MTP, Jarvis ED, Wang J, Avian Genome Consortium (2014). Comparative genomic data of the Avian Phylogenomics Project. GigaScience 3:26](https://doi.org/10.1186/2047-217X-3-26)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

The data note says "The NCBI BioProject/SRA/Study IDs for are listed in Additional file 2" [P6:Availability of supporting data]; Additional file 2 lists Cuculus canorus with PRJNA212870, SRA096365 and SRP028349 [P6:Additional file 2], and the ENA report gives submission SRA096365 and study SRP028349 for the sheet runs [D4]. The note describes generating the high-coverage genomes with "multiple pair-end libraries with a series of up to 9 insert sizes (170 bp, 500 bp, 800 bp, 2 kb, 5 kb, 10 kb and 20 kb)" at BGI [P6:Methods], and the GigaDB description of this dataset gives the same insert series and "a depth of approximately 100X" from "a male specimen in Denmark" [D1:dataset description], matching the male Danish BioSample [R(SAMN02298149):country="Denmark"] [R(SAMN02298149):sex="male"] and its ten runs with inserts 170 bp to 20 kb [RUN(SAMN02298149):InsertSize="20000"]. The BioProject itself links the Science analysis paper P7 [BP(PRJNA212870)].

</details>

<details>
<summary>Other candidates considered</summary>

P7 (Zhang et al. 2014 Science) is linked from the BioProject and analyses the same genomes but gives no data statement or specimen details for the cuckoo; P6 is the data note that lists the accessions. 10.1186/s13059-014-0539-3 cites SRP028349 among downloaded avian data (reuse).

</details>

## PRJNA614488 1

[PRJNA614488](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA614488/) · Cuckoo Population Genetics · 260 samples · part of the project, assigned by sample

**P1** · [Merondun J, Fossøy F, Meshcheryagina S, Atkinson P, Bachurin G, Bulyuk V, Fenchuk V, Golovatin M, Hewson C, Honza M, Markovets M, Moskát C, Owens GL, Procházka P, Red'kin Y, Rutila J, Šulc M, Thorup K, Stokke BG, Liang W, Wolf JBW (2025). Genomic architecture of egg mimicry and its consequences for speciation in parasitic cuckoos. Science 390(6772):527-532](https://doi.org/10.1126/science.adt9355)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

The Science paper states "All associated sequence data are uploaded to the NCBI Sequence Read Archive (SRA) with biosample and run accessions indicated in table S1 under Bioproject PRJNA614488" [P1:Data and materials availability]. Table S1 itself was not obtained (P8), but the authors' per-sample metadata in the code archive the paper cites (ref. 63) lists every sample on this row by SRA_Biosample, with SRA_Bioproject PRJNA614488 and the same sheet run accessions [P2:Metadata_Host.txt]. The paper describes generating the data: genetic variation of "202 unrelated canorus and 50 optatus" from 298 canorus sequenced across Eurasia [P1:Results], and the thesis version of the study describes sampling "299 common cuckoos" on field trips in 15 countries, DNA from blood, muscle or feathers, Illumina sequencing "targeting 10x coverage", and "All sequencing reads are available in the Sequence Read Archive under BioProject PRJNA614488" [P3:Host chapter, Sample Collection &amp; Sequencing]. The runs were submitted by LMU MUNICH [RUN(SAMN14427322):CenterName="LMU MUNICH"].

</details>

<details>
<summary>Other candidates considered</summary>

P5 (Sci Adv 2024) names PRJNA614488 only for "Genome annotation RNA-seq" [P5:Data and materials availability]; it generated none of these WGS runs. P3/P4 (thesis) describe the same study and are cited for methods; P1 is the published source.

</details>

## PRJNA614488 2

[PRJNA614488](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA614488/) · Cuckoo Population Genetics · 1 sample · part of the project, assigned by sample

**P3** · [Merondun J (2024). Interplay of genetic and epigenetic variation in evolutionary processes. Dissertation, LMU München, Fakultät für Biologie (Chapter on cuckoo host specialization, an author version of the P1 study)](https://doi.org/10.5282/edoc.33681)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

SAMN16824911 (name 148_CC_MSH_BGR_M) is absent from the published study's per-sample metadata [P2:Metadata_Host.txt] but is a row of the thesis version's Table S1 (ID 148_CC_MSH_BGR_M; Bulgaria, adult, tissue, 2007) [P4:Table_S1], whose chapter states "All sequencing reads are available in the Sequence Read Archive under BioProject PRJNA614488" [P3:Host chapter, Sample Collection &amp; Sequencing]. The match is by the study ID prefix 148, host (marsh warbler), country and year in the BioSample [R(SAMN16824911):title="148_cuculuscanorus_marshwarbler_bulgaria_M"] [R(SAMN16824911):collection date="2007-06-10"]. Whether the final paper's Table S1 (P8, not obtained) also lists it is unknown.

</details>

<details>
<summary>Other candidates considered</summary>

P1 data statement names PRJNA614488, but P1's per-sample metadata P2 omits this sample, so the thesis chapter is the version shown to describe it.

</details>

## PRJNA614488 3

[PRJNA614488](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA614488/) · Cuckoo Population Genetics · 2 samples · part of the project, assigned by sample

**P1** · [Merondun J, Fossøy F, Meshcheryagina S, Atkinson P, Bachurin G, Bulyuk V, Fenchuk V, Golovatin M, Hewson C, Honza M, Markovets M, Moskát C, Owens GL, Procházka P, Red'kin Y, Rutila J, Šulc M, Thorup K, Stokke BG, Liang W, Wolf JBW (2025). Genomic architecture of egg mimicry and its consequences for speciation in parasitic cuckoos. Science 390(6772):527-532](https://doi.org/10.1126/science.adt9355)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

Neither sample is in P1's per-sample metadata [P2:Metadata_Host.txt] or the thesis Table S1 [P4:Table_S1]; P1's Table S1 was not obtained (P8). Both follow the study's naming scheme and come from the same Chinese nestling series provided by Liang Wei as listed P1 samples [R(SAMN18521658):name="222_CC_IBS_CHN_F"] [R(SAMN18521682):name="246_CB_ASC_CHN_F"] [R(SAMN18521658):biomaterial_provider="Liang Wei"], with runs submitted by LMU MUNICH and released on the same date (2025-09-04) as the P1 runs of the series [RUN(SAMN18521658):ReleaseDate="2025-09-04 16:00:44"]. The inference is that they were sequenced for the P1 study and left out of its analyses; see calls.md "BioProject sources".

</details>

## PRJNA973617 1

[PRJNA973617](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA973617/) · Cuculus Plumage Genomics · 49 samples · part of the project, assigned by sample

**P5** · [Merondun J, Marques CI, Andrade P, Meshcheryagina S, Galván I, Afonso S, Alves JM, Araújo PM, Bachurin G, Balacco J, Bán M, Fedrigo O, Formenti G, Fossøy F, Fülöp A, Golovatin M, Granja S, Hewson C, Honza M, Howe K, Larson G, Marton A, Moskát C, Mountcastle J, Procházka P, Red'kin Y, Sims Y, Šulc M, Tracey A, Wood JMD, Jarvis ED, Hauber ME, Carneiro M, Wolf JBW (2024). Evolution and genetic architecture of sex-limited polymorphism in cuckoos. Science Advances 10(17):eadl5255](https://doi.org/10.1126/sciadv.adl5255)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

The Sci Adv paper states "All associated sequence data are uploaded to the NCBI SRA with biosample and run accessions indicated in table S1 under Bioprojects PRJNA973617 (Illumina resequencing)" [P5:Data and materials availability], and the BioProject links the paper [BP(PRJNA973617)]. Every sample on this row is a row of Table S1 with the same BioSample and run accessions [P5:Table S1]. The paper describes generating these data: Hungarian blood samples "obtained from live adult females near Apaj village", additional canorus from feather, muscle and blood, and "16 historical common cuckoo specimens" from the Berlin museum (toepads) [P5:Materials and Methods].

</details>

## PRJNA973617 2

[PRJNA973617](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA973617/) · Cuculus Plumage Genomics · 3 samples · part of the project, assigned by sample

**P1** · [Merondun J, Fossøy F, Meshcheryagina S, Atkinson P, Bachurin G, Bulyuk V, Fenchuk V, Golovatin M, Hewson C, Honza M, Markovets M, Moskát C, Owens GL, Procházka P, Red'kin Y, Rutila J, Šulc M, Thorup K, Stokke BG, Liang W, Wolf JBW (2025). Genomic architecture of egg mimicry and its consequences for speciation in parasitic cuckoos. Science 390(6772):527-532](https://doi.org/10.1126/science.adt9355)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

These three runs are in PRJNA973617 but the samples are not rows of P5 Table S1 [P5:Table S1]. P1's per-sample metadata lists all three with the same BioSample and run accessions (giving PRJNA614488 as their BioProject) [P2:Metadata_Host.txt], and uses them in its population-genetic analyses (Analysis_PopulationGenetics_Fig1 = 1). The P1 data statement names PRJNA614488 [P1:Data and materials availability], so the link rests on the accession list in the authors' metadata; see calls.md "BioProject sources".

</details>

<details>
<summary>Other candidates considered</summary>

P5 (Sci Adv 2024): its data statement covers PRJNA973617, but its Table S1 does not list these samples.

</details>

## PRJNA1170948

[PRJNA1170948](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1170948/) · Cuculus Migratory Genetics · 7 samples

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

The BioProject (LMU Munich, submitted 2024-10-09) describes a study of "population genetic and evolutionary history of common and oriental cuckoos across their Eurasian range in relation to speciation and migratory divides" and links no publication [BP(PRJNA1170948)] [D5]. The authors' metadata of that unpublished migration study lists SAMN18559748 [D3:Full_Metadata.txt]; the other six samples are in no author table read (P2, P4, P5, D3). No paper reporting these runs was found, and the project does not say the data are unpublished.

</details>

<details>
<summary>Other candidates considered</summary>

P1 and P5 (same group) do not list these samples in their per-sample tables.

</details>

## Other papers in the review

**P7** · [Zhang G, Li C, Li Q, Li B, Larkin DM, Lee C, Storz JF, et al. (2014). Comparative genomics reveals insights into avian genome evolution and adaptation. Science 346(6215):1311-1320](https://doi.org/10.1126/science.1251385)
