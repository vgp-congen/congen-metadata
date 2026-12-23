# *Haliaeetus albicilla* · Source papers

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJDB7806](#prjdb7806) | 1 | No source paper found |
| [PRJEB57283](#prjeb57283) | 93 | No source paper found |
| [PRJNA212896](#prjna212896) | 1 | Zhang et al. 2014, GigaScience |
| [PRJNA431699](#prjna431699) | 1 | Cho et al. 2019, Genome Biology |

## PRJDB7806

[PRJDB7806](https://www.ncbi.nlm.nih.gov/bioproject/PRJDB7806/) · Draft genome sequence of White-tailed eagle · 1 sample

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

NIES (National Institute for Environmental Studies) sequenced this bird for its Endangered species genome project: "We have sequenced DNA isolated from White-tailed eagle skin tissue from accidentally killed individuals. DNA was fragmented by sonication then library was constructed by using Illumina Trueseq LT PCR free library kit" [BP(PRJDB7806)]; parent project PRJNA263515, DRA submission DRA008956 [D8]. A scaffold assembly GCA_004320185.1 (Haliaeetus albicilla_ver1.0, 47x HiSeq X) was built from the same BioSample and carries no publication [D8]. No paper describing these data was found. The project does not call the data unpublished.

</details>

<details>
<summary>Other candidates considered</summary>

Tobe et al. 2025 BMC Ecology and Evolution (10.1186/s12862-025-02412-9): uses NIES material of another eagle and a white-tailed eagle RefSeq sequence, not these reads.

</details>

## PRJEB57283

[PRJEB57283](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB57283/) · Haliaeetus albicilla (white-tailed eagle), genomic and transcriptomic data · 93 samples

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

Raw-data project of the ERGA Pilot / Sanger Tree of Life white-tailed eagle (study ERP142252; parent projects PRJEB57284 and PRJNA263515) [BP(PRJEB57283)] [D7]. The 94 sheet runs (ERR16057160-ERR16057253) are Illumina NovaSeq X whole-genome resequencing of 93 specimens, ToLIDs bHalAlb3-bHalAlb98, library protocol "Standard", first public 2025-12-23 [D7]. The genome note for the reference bHalAlb1 [P2] cites the umbrella PRJEB57284 but describes only PacBio HiFi and Hi-C of that one Icelandic female, not these runs. No paper or preprint cites PRJEB57283, ERP142252, any sheet run or BioSample, or the BioSample project name BLAX_000107. The project text does not call the data unpublished. Where the birds came from is documented by the reintroduction programmes that sampled them (P1, D2-D6), which do not report sequencing; those sources are used only for origin in samples.tsv.

</details>

<details>
<summary>Other candidates considered</summary>

P2 (genome note of the reference bHalAlb1: PacBio HiFi and Hi-C of one Icelandic female under PRJEB57284; not these resequencing runs). P1 (Ferrer et al. 2023: blood sampling of the East Scotland nestlings for haematology; no DNA sequencing; used for origin only). Hansen et al. 2023 Molecular Ecology 10.1111/mec.16858 (genomic diversity of Icelandic, Greenland and mainland white-tailed eagles; different samples; not read). Authorea preprints 10.22541/au.163493107.72636099/v1, 10.22541/au.167092760.05022662/v1 and 10.22541/au.170664912.21485856/v1 (Hansen et al., Iceland and mitogenomes; other samples). ERGA pilot overview 10.1101/2023.09.25.559365 (programme description, no resequencing data). Genes 2026 10.3390/genes17080933 (mtDNA of Romanian birds; unrelated).

</details>

## PRJNA212896

[PRJNA212896](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA212896/) · Haliaeetus albicilla Genome sequencing and assembly · 1 sample

**P3** · [Zhang G, Li B, Li C, Gilbert MTP, Jarvis ED, The Avian Genome Consortium, Wang J (2014) Comparative genomic data of the Avian Phylogenomics Project. GigaScience 3:26](https://doi.org/10.1186/2047-217X-3-26)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P3, the Avian Phylogenomics Project data note: "The NCBI BioProject/SRA/Study IDs for are listed in Additional file 2", which lists Haliaeetus albicilla with PRJNA212896, SRA098868, SRP029203 and GigaDB 10.5524/101027 [P3:Additional file 2]. P3 Table 1 lists the white-tailed eagle as a low-coverage genome at 26X from 500 and 800 bp libraries [P3:Table 1], matching the two sheet runs [RUN(SAMN02333670):InsertSize="500"] [RUN(SAMN02333670):InsertSize="800"] and [Q(SAMN02333670):mean_depth=25.47]. The BioProject links the consortium analysis paper P4 [BP(PRJNA212896)], which analyses these genomes; P3 is the paper that reports the sequencing of each bird. The GigaDB dataset D1 gives the specimen.

</details>

<details>
<summary>Other candidates considered</summary>

P4 (companion analysis paper linked by the BioProject; describes the same genomes but not per-species sequencing; cited for context).

</details>

## PRJNA431699

[PRJNA431699](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA431699/) · Birds of prey genome · 1 sample

**P5** · [Cho YS, Jun JH, Kim JA, Kim H-M, Chung O, Kang S-G, Park J-Y, Kim H-J, Kim S, Kim H-J, Jang J-h, Na K-J, et al. (2019) Raptor genomes reveal evolutionary signatures of predatory and nocturnal lifestyles. Genome Biology 20:181](https://doi.org/10.1186/s13059-019-1793-1)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P5: "All the sequences reported in this study are deposited into the NCBI Sequence Read Archive under the accession number PRJNA431699" [P5:Availability of data and materials]. Its Table S11c lists the white-tailed eagle run SRR6650836 on HiSeq 4000 with 44,657,185,450 bases at 37.21x [P5:Table S11c], equal to the sheet run [RUN(SAMN08398476):bases="44657185450"]; Table S3 gives the bird (CN16-053, blood, 7 Feb 2017, Seosan) [P5:Table S3]. The BioProject links P5 [BP(PRJNA431699)].

</details>

## Other papers in the review

**P1** · [Ferrer M, Evans R, Hedley J, Hollamby S, Meredith A, Morandini V, Selly O, Smith C, Whitfield DP (2023) Hacking techniques improve health and nutritional status of nestling White-tailed Eagles. Ecology and Evolution 13:e9776](https://doi.org/10.1002/ece3.9776)

**P2** · [Pálsson S, Skarphéðinsson KH, Heintz J, Quarfordt P, Strand A-S, Bunikis I, Pettersson OV, et al. (2024) The genome sequence of the white-tailed eagle, Haliaeetus albicilla (Linnaeus, 1758). Wellcome Open Research 9:575](https://doi.org/10.12688/wellcomeopenres.23089.1)

**P4** · [Zhang G, Li C, Li Q, Li B, Larkin DM, et al. (2014) Comparative genomics reveals insights into avian genome evolution and adaptation. Science 346:1311-1320](https://doi.org/10.1126/science.1251385)
