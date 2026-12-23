# *Mustela erminea* · Source papers

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA448954](#prjna448954) | 10 | Colella et al. 2018, Communications Biology |
| [PRJNA1146985](#prjna1146985) | 2 | Totikov et al. 2026, Genome Biology and Evolution |
| [PRJNA1008644](#prjna1008644) | 1 | Unpublished (stated by the BioProject) |

## PRJNA448954

[PRJNA448954](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA448954/) · Whole-genome analysis of Mustela erminea finds that pulsed hybridization impacts evolution at high-latitudes · 10 samples

**P1** · [Colella JP, Lan T, Schuster SC, Talbot SL, Cook JA, Lindqvist C (2018). Whole-genome analysis of Mustela erminea finds that pulsed hybridization impacts evolution at high-latitudes. Communications Biology 1:51](https://doi.org/10.1038/s42003-018-0058-y)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 states "Genomic reads are available in NCBI's Sequence Read Archive, accession: SRP138989" [P1:Data availability]; SRP138989 is the SRA study accession of PRJNA448954 [D5]. The BioProject title is P1's title [BP(PRJNA448954)]. P1 describes generating "Ten whole-genome sequences" on an Illumina HiSeq 2000 from MSB voucher specimens [P1:Methods], and its Supplementary Table 9 lists the ten vouchers with read pairs and bases that match every sheet run of the project (REV as the sum of SRR6963885 and SRR6978696; KUP 225,414,511 pairs in P1 against 225,414,500 spots in SRA, bases identical) [P1:Supplementary Table 9] [D1]. Voucher numbers match the BioSample specimen_voucher fields [R(SAMN08874294):specimen voucher="MSB152905"] [R(SAMN08874303):specimen voucher="MSB248153"] and the Dryad labels ME01-ME10 [D11].

</details>

<details>
<summary>Other candidates considered</summary>

P2 (doi 10.1093/gbe/evag014) reuses these runs: "By combining samples from a previous dataset (Colella et al. 2018)" [P2:Discussion]. doi 10.1093/g3journal/jkac138 (wolverine genome, 2022) mapped SRR6963883 for a heterozygosity comparison: reuse. P3 (doi 10.1111/ddi.13234, not obtained) analysed mitogenomes of the same vouchers; whether it reused these reads could not be checked.

</details>

## PRJNA1146985

[PRJNA1146985](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1146985/) · Sequencing and genome assembly of multiple Mustela species · 2 samples

**P2** · [Totikov A, Tomarovsky A, Perelman P, et al. (2026). Comparative Genomics and Phylogenomics of the Mustelinae Lineage (Mustelidae, Carnivora). Genome Biology and Evolution 18(3):evag014](https://doi.org/10.1093/gbe/evag014)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P2 states "Genome assemblies and resequencing data are available in NCBI BioProject PRJNA1146985" [P2:Data availability] and lists M. erminea T136 (SRR30238151) and E26 (SRR30238150) as its own resequenced samples, with read counts matching SRA [P2:Table ST12; Table ST5] [D2]. The BioProject's congen record links this paper [BP(PRJNA1146985)].

</details>

<details>
<summary>Other candidates considered</summary>

None other found: the correction doi 10.1093/gbe/evag188 changes one affiliation; the bioRxiv preprint 10.1101/2025.07.01.662473 is the same study (not read).

</details>

## PRJNA1008644

[PRJNA1008644](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1008644/) · Mustela erminea (Stoat) genome, mMusErm1, sequence data · 1 sample

**Unpublished (stated by the BioProject)**

<details>
<summary>Evidence linking these samples to the source</summary>

G10K-VGP data of the reference animal mMusErm1 [BP(PRJNA1008644)]. Its parent umbrella PRJNA562223 (the hierarchy is in both ENA project records) describes sequencing with "10X Genomics libraries at the Rockefeller University Vertebrate Genomes Lab" and states "The raw data and assembly are currently under a G10K-VGP publication embargo until removed from this description" [D6:PRJNA1008644 PARENT_PROJECT; PRJNA562223 description]; the run project itself says only "Sequence data for Mustela erminea (Stoat) genome, mMusErm1". No paper reporting the generation of these data was found; papers citing mMusErm1 use the assembly only.

</details>

<details>
<summary>Other candidates considered</summary>

Reuses of the assembly, not sources: doi 10.1093/g3journal/jkac138 (wolverine genome, scaffolding against mMusErm1.Pri), doi 10.1093/molbev/msaf152 (immune loci), doi 10.1155/2023/4667253 (rabies codon usage), P2 (doi 10.1093/gbe/evag014, used GCF_009829155.1 as the M. erminea reference).

</details>

## Other papers in the review

**P3** · [Colella JP, Frederick LM, Talbot SL, Cook JA (2021). Extrinsically reinforced hybrid speciation within Holarctic ermine (Mustela spp.) produces an insular endemic. Diversity and Distributions 27:747-762](https://doi.org/10.1111/ddi.13234)
