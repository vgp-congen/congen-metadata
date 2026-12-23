# *Dryobates pubescens* · Source papers

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA212874](#prjna212874) | 1 | Zhang et al. 2014, Science |
| [PRJNA464344](#prjna464344) | 1 | Manthey et al. 2018, Genome Biology and Evolution |
| [PRJNA917637](#prjna917637) | 8 | Moreira &amp; Smith 2023, Science Advances |
| [PRJNA1264660](#prjna1264660) | 10 | Osipova et al. 2026, Nature Ecology &amp; Evolution |
| [PRJNA1462765](#prjna1462765) | 1 | No source paper found |

## PRJNA212874

[PRJNA212874](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA212874/) · Dryobates pubescens Genome sequencing and assembly · 1 sample

**P4** · [Zhang G, Li C, Li Q, Li B, Larkin DM, Lee C, et al. (2014) Comparative genomics reveals insights into avian genome evolution and adaptation. Science 346(6215):1311-1320](https://doi.org/10.1126/science.1251385)  
Link: `bioproject_link`

<details>
<summary>Evidence linking these samples to the source</summary>

The BioProject links PMID 25504712 [BP(PRJNA212874)], which is P4. P4 reports generating these genomes ('We used a whole-genome shotgun strategy to generate genome sequences of 45 new avian species') and describes the downy woodpecker genome ('The sole outlier was the downy woodpecker ( Picoides pubescens ), with TEs representing &#126;22% of the genome') [P4:Results]. The companion data note lists Picoides pubescens with PRJNA212874, SRA097131, SRP028625 and GigaDB 10.5524/101012 [P5:Additional file 2]; the GigaDB dataset, which describes the vouchered female sequenced, references PRJNA212874 and SRP028625 and is cited by P4 and P5 [D3]. The sheet uses two of the eleven runs of SAMN02314405 (SRR949789, SRR949790, 500-bp libraries) [D1:filereport_PRJNA212874] [RUN(SAMN02314405):InsertSize="500"]

</details>

<details>
<summary>Other candidates considered</summary>

P6 (Manthey et al. 2018) lists SRR949789 among reads it 'downloaded ... from avian phylogenomics projects' [P6:Methods] (reuse). Jarvis et al. 2015 GigaScience data note (10.1186/s13742-014-0038-1, read) lists PRJNA212874 in a table of datasets (a list, not generation). Europe PMC hits Cui et al. 2014 Genome Biol 10.1186/s13059-014-0539-3, Haug-Baltzell et al. 2015 Front Neurosci 10.3389/fnins.2015.00361 and Koepfli et al. 2015 Annu Rev Anim Biosci 10.1146/annurev-animal-090414-014900 cite the accession as data used or listed (not read in detail). Jarvis et al. 2014 Science (10.1126/science.1253451) is the companion phylogeny paper; its supplementary specimen table was not obtained (HTTP 403 bot check) and is not needed because D3 names the specimen

</details>

## PRJNA464344

[PRJNA464344](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA464344/) · Piciformes transposable elements · 1 sample

**P6** · [Manthey JD, Moyle RG, Boissinot S (2018) Multiple and independent phases of transposable element amplification in the genomes of Piciformes (woodpeckers and allies). Genome Biology and Evolution 10(6):1445-1456](https://doi.org/10.1093/gbe/evy105)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

'Data deposition: Raw Illumina sequencing data for this project have been deposited in the NCBI sequence read archive under the accession BioProject:PRJNA464344' [P6:Data deposition]. P6 generated these data ('We also sequenced the genome of two samples each of downy woodpecker ... at moderate-coverage (4–8× following quality trimming)' [P6:Methods]), and Table 1 lists 'Downy Woodpecker Dryobates pubescens KU 15939 Pol 60,567,542' [P6:Table 1]: the read count equals the sheet run's [RUN(SAMN09081280):spots="60567542"] and the BioSample is [R(SAMN09081280):isolate="KU15939"]. The project has 19 runs; the sheet uses SRR7126551 only [D1:filereport_PRJNA464344]

</details>

<details>
<summary>Other candidates considered</summary>

No rival candidate. GenBank MK414324 (voucher KU 15939, Manthey, unpublished 'Dryobates RAD-seq, mtDNA contact zone and phylogeography') is another dataset from the same tissue, not these runs [D6]

</details>

## PRJNA917637

[PRJNA917637](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA917637/) · Population genomics of Dryobates woodpeckers · 8 samples

**P1** · [Moreira LR, Smith BT (2023) Convergent genomic signatures of local adaptation across a continental-scale environmental gradient. Science Advances 9(20):eadd0560](https://doi.org/10.1126/sciadv.add0560)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

'Whole-genome resequencing data are available on the Sequence Read Archive ( https://ncbi.nlm.nih.gov/sra ) under the BioProject PRJNA917637' [P1:Data and materials availability]. P1 reports generating them ('We sequenced the genomes of 140 individuals of Downy ( Dryobates pubescens ) and Hairy ( Dryobates villosus ) woodpeckers' [P1:Abstract]; HiSeq X Ten at RAPiD Genomics [P1:Methods]) and its table S1 lists the eight sheet samples under their BioSample names (PP-MW-11, PP-MW-18, PP-SR-17, PP-SR-21, PP-NW-9, PP-NW-16, PP-SE-02, PP-SE-12) with vouchers and depths that match the sheet runs' yields at 1.34-1.36 Gb per x [P1:table S1]. The same 140 genomes were analysed first in P2, whose preprint P3 has the same sample IDs and sequencing [P3:Table S1] [P3:Methods] and is cited in every BioSample [R(SAMN32543607):isol_growth_condt="https://doi.org/10.1101/2022.02.04.479011"]; P3's data statement leaves the accession blank ('accession numbers #') and P2 itself was not obtained, so P1, whose statement names this BioProject, is the source cited. The project holds 140 runs (70 downy, 70 hairy); the sheet uses eight downy runs [D1:filereport_PRJNA917637]

</details>

<details>
<summary>Other candidates considered</summary>

P2 (Moreira, Klicka &amp; Smith 2023 Mol Ecol) and its preprint P3 are a companion source for the same sequencing, not a reuse; listed here only because P2's published data statement could not be read (Wiley HTTP 403) and P3's gives '#'. The Dryad dataset of P2 (10.5061/dryad.dfn2z355g) was found but its files returned HTTP 401/403

</details>

## PRJNA1264660

[PRJNA1264660](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1264660/) · whole genome resequencing of downy and hairy woodpeckers for comparative analysis · 10 samples

**P9** · [Osipova E, Balakrishnan CN, Spottiswoode CN, Lund J, DaCosta JM, Hauber ME, Warren WC, Sorenson MD, Sackton TB (2026) Comparative population genomics reveals convergent adaptation across independent origins of avian obligate brood parasitism. Nature Ecology &amp; Evolution 10(1):128-139](https://doi.org/10.1038/s41559-025-02919-w)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

'Population resequencing data of the greater honeyguide Indicator indicator and downy woodpecker Dryobates pubescens are available under the accessions PRJNA1265300 and PRJNA1264660' [P9:Data availability]. P9 reports generating them ('We generated population resequencing data for 31 individuals of the honeyguide species Indicator indicator and 10 individuals of downy woodpecker' [P10:Methods]), and Supplementary Table 2 lists the ten sheet samples (601435_S25 to 653015_S38) with SRA runs SRR33614311-SRR33614320, read counts equal to the runs' spots, sexes, origin counties and NMNH numbers, all 'this study' [P9:Supplementary Table 2]. The BioProject grant DBI1754311 is in P9's funding [D7]. The project also holds ten hairy woodpecker runs and one scarlet tanager run that are not on the sheet [D1:filereport_PRJNA1264660]

</details>

<details>
<summary>Other candidates considered</summary>

No rival candidate; P10 is the preprint of P9 (accessions 'pending' there) and is read for Methods

</details>

## PRJNA1462765

[PRJNA1462765](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1462765/) · Dryobates pubescens (downy woodpecker) genome, bDryPub1, sequence data · 1 sample

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

The BioProject describes the VGP/B10K genome of bDryPub1 ('PacBio long reads, Bionano optical maps, and 10X Genomics libraries ... Genome assembly was conducted by Olivier Fedrigo ... using the VGP 1.6 pipeline') and links only PMID 33911273 [BP(PRJNA1462765)], P7, which does not describe this genome. It is a TopAdmin child of PRJNA562232 (bDryPub1 umbrella), itself under PRJNA489243 (Vertebrate Genomes Project) and PRJNA489244 (B10K) [D7]. No genome note or paper describing these data was found. The BioProject does not say the data are unpublished, so the status is 'none found'. The sheet uses one of 14 runs, the 10x library bDryPub1_10X_4 (SRR25382985) of the reference BioSample SAMN12629497 [D1:filereport_PRJNA1462765]

</details>

<details>
<summary>Other candidates considered</summary>

P7 (Rhie et al. 2021): linked by the BioProject, but neither its text nor its supplementary tables ST1-ST23 mention Dryobates, DryPub, downy, pubescens, Picoides, woodpecker or Picidae. Papers using the assembly GCA_014839835.1 are reuse: P9 (reference for its downy resequencing), Baalsrud et al. 2026 Genome Biol 10.1186/s13059-026-04175-y, Ranasinghe et al. 2025 Mol Ecol 10.1111/mec.70084. P8 (Schuppe et al. 2022) is a study by the same collectors but names no genome, BioProject or VGP data

</details>

## Other papers in the review

**P2** · [Moreira LR, Klicka J, Smith BT (2023) Demography and linked selection interact to shape the genomic landscape of codistributed woodpeckers during the Ice Age. Molecular Ecology 32(7):1739-1759](https://doi.org/10.1111/mec.16841)

**P3** · [Moreira LR, Klicka J, Smith BT (2022) Demography and linked selection interact to shape the genomic landscape of codistributed woodpeckers during the Ice Age. bioRxiv preprint 2022.02.04.479011 (author version of P2)](https://doi.org/10.1101/2022.02.04.479011)

**P5** · [Zhang G, Li B, Li C, Gilbert MTP, Jarvis ED, Wang J, The Avian Genome Consortium (2014) Comparative genomic data of the Avian Phylogenomics Project. GigaScience 3:26](https://doi.org/10.1186/2047-217X-3-26)

**P7** · [Rhie A, McCarthy SA, Fedrigo O, Damas J, Formenti G, Koren S, et al. (2021) Towards complete and error-free genome assemblies of all vertebrate species. Nature 592:737-746](https://doi.org/10.1038/s41586-021-03451-0)

**P8** · [Schuppe ER, Cantin L, Chakraborty M, et al. (2022) Forebrain nuclei linked to woodpecker territorial drum displays mirror those that enable vocal learning in songbirds. PLOS Biology 20(9):e3001751](https://doi.org/10.1371/journal.pbio.3001751)

**P10** · [Osipova E, Balakrishnan CN, Spottiswoode CN, et al. (2025) Comparative population genomics reveals convergent adaptation across independent origins of avian obligate brood parasitism. bioRxiv preprint 2025.04.08.647876 (author version of P9)](https://doi.org/10.1101/2025.04.08.647876)
