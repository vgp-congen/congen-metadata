# *Symphodus melops* · Source papers

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA354496](#prjna354496) | 15 | Mattingsdal M, Jorde PE, Knutsen H, Jentoft S, Stenseth NC, |

## PRJNA354496

[PRJNA354496](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA354496/) · Corkwing wrasse genetics in Northern Europe · 15 samples

**P2** · [Mattingsdal M, Jorde PE, Knutsen H, Jentoft S, Stenseth NC, Sodeland M, Robalo JI, Hansen MM, André C, Blanco Gonzalez E. 2020. Demographic history has shaped the strongly differentiated corkwing wrasse populations in Northern Europe. Molecular Ecology 29(1):160-171](https://doi.org/10.1111/mec.15310)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

No data statement could be read: P2's full text and P1 were not obtained (sources.tsv). Link by sample match, from independent details. (1) Count: the authors' dataset description says "Sixty-five corking wrasses were sampled from eight coastal locations from three regions: the British Isles, western and southern Scandinavia" and "595× in total across the 65 sample libraries" [D1:methods]; the project holds exactly 65 individual WGS BioSamples with one paired-end run each, plus one genome-assembly sample (SAMN06339785) [D2]. (2) Sample codes: the usage notes list "Southern population: EG*, AR*, TV*, GF*", "Western population: SM*, NH*, ST*" and "British Isles population: ARD*" [D1:usage notes], exactly the eight alias prefixes of the 65 project samples [D2], including the sheet's ARD8 [RUN(SAMN06046554):SampleName="ARD8"], GF01-GF49, SM111 [RUN(SAMN06046581):SampleName="SM111"] and ST41, ST43, ST48 [RUN(SAMN06046596):SampleName="ST48"]. (3) Regions: D1 collected fish "from the west coast of Norway, Sweden and the British Isles" by fish pots [D1:methods]; the sheet BioSamples are from Scotland, Sweden and Norway [R(SAMN06046554):geo loc name="United Kingdom: Scotland"] [R(SAMN06046563):geo loc name="Sweden"] [R(SAMN06046589):geo loc name="Norway"]. (4) Methods and yield: "Illumina TruSeq DNA PCR Free protocol" and "Illumina HiSeq platform, generating 2 × 125 bp paired-end reads to an average depth of &#126;9.16× per sample" [D1:methods]; the runs are paired-end Illumina HiSeq [RUN(SAMN06046554):Model="Illumina HiSeq 2500"] with 4.2-15.1 Gb each, 413 Gb in total for the 65 runs (about 673× of the 614 Mb 2018 assembly [D3], against the paper's 595×, which may count filtered or mapped reads; not checked) [D2]. (5) Authors and institution: first author M. Mattingsdal, University of Agder [D1]; submitting centre [RUN(SAMN06046554):CenterName="UNIVERSITY OF AGDER"]; reads were mapped to the authors' own 2018 assembly [D1:methods], the project's other sample. Runs were released 2017-12-01 and P2 appeared online in December 2019. Discrepancy: D1 gives 2 × 125 bp for all libraries, but the ten Swedish GF runs are HiSeq 4000 with 2 × 151 bp reads [RUN(SAMN06046563):Model="Illumina HiSeq 4000"] [RUN(SAMN06046563):avgLength="302"] and about 15% duplicates against under 1% for the HiSeq 2500 libraries [Q(SAMN06046563):percent_duplicates=13.41] [Q(SAMN06046554):percent_duplicates=0.65]: the Swedish fish were sequenced in a separate batch. Neither discrepancy weakens the match. The BioProject title "Corkwing wrasse genetics in Northern Europe" and description "genome sequencing and SNP discovery" [BP(PRJNA354496)] fit P2. See calls.md (Sources).

</details>

<details>
<summary>Other candidates considered</summary>

P1 (the BioProject's linked publication, PMID 29665418 [BP(PRJNA354496)]): its abstract describes one genome assembled from "PacBio SMRT sequencing (x28.8) followed by error correction with paired-end Illumina data (x132.9)" [D3], which matches the project's assembly sample SAMN06339785 (72 PacBio RS II runs and 8 HiSeq 2500 runs) [D2], not 65 resequenced fish; full text not obtained, so a mention of the resequencing data there is unchecked; P2 is the paper that describes generating them. P3: genome note of the mapped assembly, a 2021 Cornish specimen under PRJEB56370, not these runs. P4 (2016, microsatellites), P7 (2013, microsatellites), P5 (2018, SNP array of 2016 samples) and P6 (2021, 2b-RAD under PRJNA702627): other data and samples; read only for context. Blanco Gonzalez et al. 2026 Evol Appl doi 10.1111/eva.70214: microsatellite mesocosm study that discusses P2's results; not a source.

</details>

## Other papers in the review

**P1** · [Mattingsdal M, Jentoft S, Tørresen OK, Knutsen H, Hansen MM, Robalo JI, Zagrodzka Z, André C, Blanco Gonzalez E. 2018. A continuous genome assembly of the corkwing wrasse (Symphodus melops). Genomics 110(6):399-403](https://doi.org/10.1016/j.ygeno.2018.04.009)

**P3** · [Adkins P, Harley J, Scott-Somme K, Marine Biological Association Genome Acquisition Lab, Darwin Tree of Life Barcoding collective, Wellcome Sanger Institute Tree of Life programme, et al. 2023. The genome sequence of the corkwing wrasse, Symphodus melops (Linnaeus, 1758). Wellcome Open Research 8:301](https://doi.org/10.12688/wellcomeopenres.19398.1)

**P4** · [Blanco Gonzalez E, Knutsen H, Jorde PE. 2016. Habitat discontinuities separate genetically divergent populations of a rocky shore marine fish. PLoS ONE 11(10):e0163052](https://doi.org/10.1371/journal.pone.0163052)

**P5** · [Faust E, Halvorsen KT, Andersen P, Knutsen H, André C. 2018. Cleaner fish escape salmon farms and hybridize with local wrasse populations. Royal Society Open Science 5(3):171752](https://doi.org/10.1098/rsos.171752)

**P6** · [Faust E, Jansson E, André C, Halvorsen KT, Dahle G, Knutsen H, Quintela M, Glover KA. 2021. Not that clean: Aquaculture-mediated translocation of cleaner fish has led to hybridization on the northern edge of the species' range. Evolutionary Applications 14(6):1572-1587](https://doi.org/10.1111/eva.13220)

**P7** · [Knutsen H, Jorde PE, Blanco Gonzalez E, Robalo J, Albretsen J, Almada V. 2013. Climate change and genetic structure of leading edge and rear end populations in a northwards shifting marine fish species, the corkwing wrasse (Symphodus melops). PLoS ONE 8(6):e67492](https://doi.org/10.1371/journal.pone.0067492)
