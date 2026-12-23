# *Haemorhous mexicanus* · Source papers

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA1077913](#prjna1077913) | 24 | Recuerda et al. 2024, BMC Ecology and Evolution |
| [PRJNA1101522](#prjna1101522) | 8 | Fang &amp; Edwards 2024, Proceedings of the National Academy of Sciences USA |

## PRJNA1077913

[PRJNA1077913](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1077913/) · The genetic basis of evolutionary divergence in oceanic island birds · 24 samples

**P1** · [Recuerda M, Montoya JCH, Blanco G, Milá B (2024) Repeated evolution on oceanic islands: comparative genomics reveals species-specific processes in birds. BMC Ecology and Evolution 24:140](https://doi.org/10.1186/s12862-024-02320-4)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement [P1:Data availability]: "Resequencing raw data is deposited at NCBI under the SRA data projects PRJNA661201 (for common chaffinch mainland population) with accession numbers SAMN16094451-SAMN16094459 and PRJNA1077913 with accession numbers SAMN39984864- SAMN39984947, for the common chaffinch insular population and both populations from the rest of the species, see Table S1 for details". [P1:Table S1] lists the 24 house finches CAHO1-CAHO12 (Mainland: California; CAHO9 and CAHO10 Sierra Juarez) and GUHO1-GUHO12 (Island: Guadalupe) with individual IDs equal to the BioSample isolate values (DX-2 ... 11-0126) and the accessions SAMN39984924-SAMN39984947 of the sheet. [P1:Methods, Genome resequencing] "Whole genome resequencing at 18x coverage of 24 individuals per species (12 per treatment ...)"; the sheet runs are WGS, 21.7-35.2 Gb each [D2], about 14-24x mean depth in the pipeline QC, consistent with that design. The PRJNA1077913 record lists grant FPU16/05724 [D3], the doctoral fellowship acknowledged in P1. Discrepancy: P1 says sequencing used "a SE50 Illumina platform at Novogene", while SRA records Illumina HiSeq 3000 paired reads of 2x150 bp for these runs [D2]; the platform text does not affect the attribution.

</details>

<details>
<summary>Other candidates considered</summary>

none: no other paper names PRJNA1077913, its SRA study SRP491337 or the runs

</details>

## PRJNA1101522

[PRJNA1101522](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1101522/) · Fitness consequences of structural variation inferred from a House Finch pangenome · 8 samples

**P2** · [Fang B, Edwards SV (2024) Fitness consequences of structural variation inferred from a House Finch pangenome. Proceedings of the National Academy of Sciences USA 121(47):e2409943121](https://doi.org/10.1073/pnas.2409943121)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement [P2:Data, Materials, and Software Availability]: "The assemblies, raw HiFi, Iso-Seq, and whole-genome sequencing (WGS) data will be made accessible from the NCBI (PRJNA1101522)". [P2:SI Appendix, Methods, Sampling and DNA extraction]: "we performed whole-genome resequencing (WGS) at approximately 15x sequencing depth for nine House Finch samples (blood or muscle tissues) collected from TX and MA, accessioned in MCZ"; [P2:Dataset S1] has nine WGS rows (TX_426, TX_433, TX_434, TX_437, TX_438, TX_431, TX_440, TX_442, MA_358_H) whose MCZ vouchers 364426-364442 and 365358 equal the BioSample specimen_voucher values; eight are on the sheet (TX_442, run SRR29008665, is not). The MCZ specimen records [D1] list these BioSample accessions in otherCatalogNumbers. ENA [D2] shows the nine NovaSeq 6000 WGS runs alongside the PacBio Sequel II HiFi/Iso-Seq runs of the pangenome birds. Minor discrepancy: the main text calls the nine "samples from central Texas"; the SI and Dataset S1 include MA_358_H from Massachusetts.

</details>

<details>
<summary>Other candidates considered</summary>

none: Europe PMC found only P2 for the project; the bioRxiv preprint 10.1101/2024.05.15.594184 is the same study (not a separate source)

</details>
