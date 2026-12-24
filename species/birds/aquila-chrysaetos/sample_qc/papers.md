# *Aquila chrysaetos* · Source papers

Prepared by AI review agents on 2026-12-23 · **Reviewed by Tim on 2026-12-23** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJDB13385](#prjdb13385) | 17 | Sato et al. 2023, Biological Journal of the Linnean Society |
| [PRJEB22206](#prjeb22206) | 1 | Mead et al. 2021, Wellcome Open Research |

## PRJDB13385

[PRJDB13385](https://www.ncbi.nlm.nih.gov/bioproject/PRJDB13385/) · Whole genome low coverage resequencing data from Golden eagles · 17 samples

**P1** · [Sato Y, Humble E, Ogden R (2023). Genomic data reveal strong differentiation and reduced genetic diversity in island golden eagle populations. Biological Journal of the Linnean Society 143(1): blad172 (published online 2023-12-29)](https://doi.org/10.1093/biolinnean/blad172)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

The version of record (P1, obtained 2026-12-23) states: "Whole genome resequencing data of European and Japanese golden eagles are available with the BioSample accession of SAMD00454443-SAMD00454467 in the Supporting Information (Table S2) or with the BioProject accession of PRJDB13385" [P1:Data accessibility, p. 8]; its Methods and sample counts match the accepted manuscript quoted below [P1:Collection of WGS data, pp. 2-3]. The accepted manuscript of P1 (read as P2 because the version of record was not obtained, SPEC 8.1) states: "WGS re-sequencing data of European golden eagles and Japanese are available with given BioSample Accession of SAMD00454443-SAMD00454467 in Table S2 or BioProject Accession of PRJDB13385" [P2:Data accessibility, lines 455-460]. Methods: "DNA samples of European birds were sequenced ... WGS data were successfully obtained from 17 of the 24 individuals and represent five localities in Europe: Switzerland (n = 8), Scotland (5), Spain (2), Norway (1), and Italy (1)" [P2:WGS data collection, lines 151-155]. Table S1 [P3:Table S1] lists 15 of the 17 sheet samples by isolate name and BioSample (five Scottish, eight Swiss, I-130 Italy, N-62 Norway; the two Spanish birds SAMD00454444-SAMD00454445 and six Japanese birds SAMD00454462-SAMD00454467 are not on the sheet). Its per-bird mean depths track the run yields (e.g. I-130 19.29x on the largest run, 31.8 Gb [RUN(SAMD00454456):bases="31773447442"]; C19 15.74x and BE13 16.47x on the &#126;26 Gb runs [RUN(SAMD00454451):bases="25942771567"] [RUN(SAMD00454449):bases="26003579211"]). The BioProject owner is the National Institute for Environmental Studies [D4] [BP(PRJDB13385)], an affiliation of P1's first author in P5 [P5:author affiliations]; P1's authors are at Kyoto University and the Royal (Dick) School of Veterinary Studies, Edinburgh [P2:Affiliations], the INSDC centre name of every sheet BioSample [R(SAMD00454443):INSDC center name="Royal (Dick) School of Veterinary Studies, University of Edinburgh"]. Discrepancies: SAMD00454455 (isolate GR44, Swiss) and SAMD00454457 (isolate L11, Latvian) lie inside the stated accession range and the same DRA submission DRA013979 [D1] but are absent from Table S1 and from the paper's counts (8 Swiss, no Latvian bird), so the paper describes nothing about these two birds individually; the attribution rests on the data statement range and shared submission (calls.md, 'Source of PRJDB13385'). The manuscript says the European birds were sequenced on HiSeq X; all 17 sheet runs are recorded as NovaSeq 6000 [RUN(SAMD00454443):Model="Illumina NovaSeq 6000"].

</details>

<details>
<summary>Other candidates considered</summary>

P5 (Sato et al. 2026, Ecological Research): reuse, "WGS data of golden eagles are available from a previous report (Sato et al. 2023) with DRS381379 (UKGE)" [P5:Data Availability Statement]; DRS381379 is SAMD00454446. Incidental Europe PMC hits on golden eagle genomics, not read because the data statement of P1 settles the source: 10.64898/2026.11.06.764905 (Finnish golden eagles, preprint), 10.1002/ece3.74386, 10.1093/jhered/esag022.

</details>

## PRJEB22206

[PRJEB22206](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB22206/) · 25_Genomes_for_25_Years_of_Genomics · 1 sample

**P4** · [Mead D, Ogden R, Meredith A, Peniche G, Smith M, Corton C, Oliver K, Skelton J, et al., Blaxter M (2021). The genome sequence of the European golden eagle, Aquila chrysaetos chrysaetos Linnaeus 1758. Wellcome Open Research 6:112](https://doi.org/10.12688/wellcomeopenres.16631.1)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P4 Table 1 lists the raw data accessions of bAquChr1.4 (specimen GE037-17, BioSample SAMEA994725), including '10X Genomics Illumina ERR3316065, ERR3316066, ERR3316067, ERR3316068', and its Data availability section states 'Raw data and assembly accession identifiers are reported in Table 1' [P4:Table 1; Data availability]. The sheet run ERR3316068 is one of these [RUN(SAMEA994725):LibraryName="DN513819S:D1"] [D2] [D3]. The genome note cites BioProject PRJEB27699 and assembly project PRJEB33202 rather than PRJEB22206; the link here rests on the run accession named in Table 1, not on a project hierarchy. The BioProject calls the data a pre-publication release [BP(PRJEB22206)], but P4 is the published genome note.

</details>

## Other papers in the review

**P2** · [Sato Y, Humble E, Ogden R. Genomic data reveals strong differentiation and reduced genetic diversity in island golden eagle populations. Peer-reviewed accepted manuscript of P1 (Edinburgh Research Explorer, 'Peer reviewed version'; file ROH_revised_manuscript_v3.pdf)](https://doi.org/10.1093/biolinnean/blad172)

**P5** · [Sato Y, Nabeshima K, Haga A, Onuma M (2026). Construction of high-precision genomic assembled sequences and assessment of the effect of its quality to population genetic analysis of endangered Okinawa rail and Japanese golden eagle. Ecological Research 41(2): e70051](https://doi.org/10.1111/1440-1703.70051)
