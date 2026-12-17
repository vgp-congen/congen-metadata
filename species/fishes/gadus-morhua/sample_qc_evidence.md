# gadMor · *Gadus morhua* — sample QC

473 samples in `sample_sheet.csv`; reference assembly gadMor3.0.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **473** of 473 |
| QC pass, *wild* | 369 |
| QC pass, *cross/hybrid* | 43 |
| QC pass, *hatchery/farmed stock (possible)* | 61 |
| Coordinates / place recorded | 9 / 369 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 154 | PRJNA663624 | Adult cod (ages 6–9, gill tissue) from two Icelandic spawning populations; the study models reproduction in natural populations. | BioProject; BioSample |
| wild | 98 | PRJEB29231 | Cod from seven sites; the 70 Tvedestrand fjord fish were caught in fyke nets and tagged with acoustic transmitters. Sample-name prefixes are the paper's site codes. | paper: Mol Ecol 2019, [doi:10.1111/mec.15010](https://doi.org/10.1111/mec.15010) |
| wild | 52 | PRJEB83307 | Spleen samples from Lofoten, Norway and the Gulf of Maine, recorded with ecotype; the project studies the wild migratory Barents Sea population. | BioProject; BioSample |
| wild | 37 | PRJEB41431 | Modern tissue samples from fisheries surveys near Lofoten, Norway (2014) and Twillingate, Newfoundland (2013); sample-name prefixes LOF and TWI. | paper: PNAS 2021, [doi:10.1073/pnas.2025453118](https://doi.org/10.1073/pnas.2025453118) |
| wild | 19 | PRJNA689357 | Juvenile fin clips from inshore North Sea and Skagerrak sites; the records give site codes LIL and RIS only. | BioProject; BioSample |
| wild | 9 | PRJEB43149 | Specimens collected near Reykjavik, Battle Harbour, Averøya and Lofoten, with coordinates. | BioSample |
| cross/hybrid | 43 | PRJEB12803 | Offspring of NEAC x NCC crosses made in the Norwegian national cod breeding programme. The project says the fish were the second generation of cod produced in captivity; the sample description ends in "_CROSS". | project + record |
| hatchery/farmed stock (possible) | 61 | PRJEB12803 | Purebred NEAC or NCC fish from the national cod breeding programme: second captive generation from wild broodstock (project text). Sample descriptions end in "_NEAC" or "_NCC". | project + record |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA663624 | 154 | none (154) | breed field + project (154) | Iceland: Thistilfjordur (79); Iceland: south/south-east coast (75) |
| PRJEB12803 | 104 | none (104) | none (104) | – |
| PRJEB29231 | 98 | none (98) | sample-name site code + paper (98) | Norway: Tvedestrand fjord, Skagerrak (66); Norway: Averøya (12); Øresund (11); North Sea (9) |
| PRJEB83307 | 52 | none (52) | geographic location (country, region) (52) | Norway: Lofoten (37); Canada: Gulf of Maine (15) |
| PRJEB41431 | 37 | none (37) | sample-name site code + paper (37) | Norway: Lofoten (20); Canada: Twillingate, Newfoundland (17) |
| PRJNA689357 | 19 | none (19) | location field + project (19) | North Sea/Skagerrak inshore, site LIL (11); North Sea/Skagerrak inshore, site RIS (8) |
| PRJEB43149 | 9 | lat_lon (9) | BioSample title (9) | Reykjavic, Iceland (3); Battle Harbour, Canada (2); Averøya, Norway (2); Lofoten Islands, Norway (1); +1 more |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMEA4984331 | pass | low depth (9.5×) |
| SAMEA4984332 | pass | low depth (9.2×) |
| SAMEA4984333 | pass | low depth (9.6×) |
| SAMEA4984339 | pass | low depth (9.2×) |
| SAMEA4984340 | pass | low depth (9.5×) |
| SAMEA4984341 | pass | low depth (9.3×) |
| SAMEA4984349 | pass | low depth (9.5×) |
| SAMEA4984569 | pass | low depth (9.6×) |
| SAMEA4984579 | pass | low depth (8.4×) |
| SAMEA4984580 | pass | low depth (9.4×) |
| SAMEA4984595 | pass | low depth (9.3×) |
| SAMEA4984596 | pass | low depth (8.6×) |
| SAMEA4984597 | pass | low depth (8.2×) |
| SAMEA4984598 | pass | low depth (8.3×); high missingness (f_miss 0.20) |
| SAMEA4984601 | pass | low depth (8.7×) |
| SAMEA4984606 | pass | low depth (9.8×) |
| SAMEA4984611 | pass | low depth (9.0×) |
| SAMEA4984613 | pass | low depth (9.6×) |
| SAMEA4984614 | pass | low depth (9.2×) |
| SAMEA4984615 | pass | low depth (9.0×) |
| SAMEA4984617 | pass | low depth (8.6×) |
| SAMEA4984619 | pass | low depth (9.5×) |
| SAMEA4984625 | pass | low depth (9.8×) |
| SAMEA4984628 | pass | low depth (9.7×) |
| SAMEA4984630 | pass | low depth (8.7×) |
| SAMEA4984631 | pass | low depth (9.9×) |
| SAMEA4984634 | pass | low depth (9.8×) |
| SAMEA4984639 | pass | low depth (9.8×) |
| SAMEA4984640 | pass | low depth (9.1×) |
| SAMEA4984641 | pass | low depth (10.0×) |
| SAMEA4984644 | pass | low depth (9.7×) |
| SAMEA4984646 | pass | low depth (9.6×) |
| SAMEA4984648 | pass | low depth (9.3×) |
| SAMEA4984649 | pass | low depth (9.6×) |
| SAMEA4984650 | pass | low depth (9.8×) |
| SAMEA4984653 | pass | low depth (9.5×) |
| SAMEA4984661 | pass | low depth (8.9×) |
| SAMEA4984662 | pass | low depth (9.6×) |
| SAMEA4984664 | pass | low depth (9.0×) |
| SAMEA4984669 | pass | low depth (9.9×) |
| SAMEA4984673 | pass | low depth (9.2×) |
| SAMEA4984676 | pass | low depth (9.3×) |
| SAMEA4984683 | pass | low depth (9.8×) |
| SAMEA7587970 | pass | low depth (9.9×) |
| SAMEA7587972 | pass | low depth (9.5×) |
| SAMEA7587974 | pass | low depth (9.9×) |
| SAMEA7587976 | pass | low depth (9.8×) |
| SAMEA7587979 | pass | low depth (9.4×) |
| SAMEA7587980 | pass | low depth (9.7×) |
| SAMEA7587982 | pass | low depth (8.8×) |
| SAMEA7587983 | pass | low depth (8.9×) |
| SAMEA7587987 | pass | low depth (8.8×) |
| SAMEA7588003 | pass | low depth (8.5×) |
| SAMEA7588005 | pass | low depth (8.9×) |
| SAMEA7588015 | pass | low depth (9.6×) |
| SAMEA8104202 | pass | low depth (9.1×) |
| SAMEA8104206 | pass | low depth (8.8×) |
| SAMEA8110767 | pass | low depth (8.6×) |
| SAMEA117628901 | pass | low depth (8.7×) |
| SAMEA117628903 | pass | low depth (9.1×) |
| SAMEA117628905 | pass | low depth (8.8×) |
| SAMEA117628906 | pass | low depth (9.2×) |
| SAMEA117628908 | pass | low depth (9.2×) |
| SAMEA117628912 | pass | low depth (8.6×) |
| SAMEA117628913 | pass | low depth (8.9×) |
| SAMEA117628915 | pass | low depth (8.7×) |
| SAMEA117628919 | pass | low depth (9.2×) |
| SAMEA117628921 | pass | low depth (9.9×) |
| SAMEA117628922 | pass | low depth (8.7×) |
| SAMEA117628923 | pass | low depth (8.5×) |
| SAMEA117628926 | pass | low depth (8.6×) |
| SAMEA117628929 | pass | low depth (9.2×) |
| SAMEA117628930 | pass | low depth (9.2×) |
| SAMEA117628932 | pass | low depth (9.7×) |
| SAMEA117628933 | pass | low depth (9.3×) |
| SAMEA117628940 | pass | low depth (9.3×) |
| SAMEA117628941 | pass | low depth (8.9×) |
| SAMEA117628942 | pass | low depth (9.6×) |
| SAMEA117628944 | pass | low depth (9.8×) |
| SAMEA117628946 | pass | low depth (9.5×) |
| SAMEA117628947 | pass | low depth (8.9×) |
| SAMEA117628948 | pass | low depth (8.7×) |
| SAMEA117628952 | pass | low depth (8.9×) |
| SAMEA117628964 | pass | low depth (9.2×) |
| SAMEA117628966 | pass | low depth (9.8×) |
| SAMEA117628968 | pass | low depth (9.2×) |
| SAMN16170834 | pass | low depth (9.8×); excess heterozygosity (het_f -0.15) |
| SAMN16170835 | pass | low depth (9.8×) |
| SAMN16170836 | pass | low depth (9.2×) |
| SAMN16170837 | pass | low depth (8.0×) |
| SAMN16170838 | pass | low depth (8.5×); excess heterozygosity (het_f -0.10) |
| SAMN16170839 | pass | low depth (9.9×); excess heterozygosity (het_f -0.15) |
| SAMN16170842 | pass | low depth (9.2×); excess heterozygosity (het_f -0.14) |
| SAMN16170843 | pass | low depth (9.4×); excess heterozygosity (het_f -0.11) |
| SAMN16170844 | pass | excess heterozygosity (het_f -0.27) |
| SAMN16170845 | pass | excess heterozygosity (het_f -0.17) |
| SAMN16170846 | pass | excess heterozygosity (het_f -0.19) |
| SAMN16170847 | pass | excess heterozygosity (het_f -0.15) |
| SAMN16170848 | pass | excess heterozygosity (het_f -0.14) |
| SAMN16170849 | pass | excess heterozygosity (het_f -0.19) |
| SAMN16170850 | pass | excess heterozygosity (het_f -0.22) |
| SAMN16170851 | pass | excess heterozygosity (het_f -0.18) |
| SAMN16170852 | pass | low depth (9.4×); excess heterozygosity (het_f -0.14) |
| SAMN16170853 | pass | low depth (9.9×); excess heterozygosity (het_f -0.15) |
| SAMN16170854 | pass | excess heterozygosity (het_f -0.20) |
| SAMN16170855 | pass | excess heterozygosity (het_f -0.18) |
| SAMN16170856 | pass | low depth (9.5×) |
| SAMN16170858 | pass | low depth (9.2×); excess heterozygosity (het_f -0.15) |
| SAMN16170859 | pass | low depth (9.9×); excess heterozygosity (het_f -0.16) |
| SAMN16170860 | pass | excess heterozygosity (het_f -0.14) |
| SAMN16170861 | pass | excess heterozygosity (het_f -0.20) |
| SAMN16170862 | pass | excess heterozygosity (het_f -0.16) |
| SAMN16170863 | pass | excess heterozygosity (het_f -0.17) |
| SAMN16170865 | pass | excess heterozygosity (het_f -0.19) |
| SAMN16170866 | pass | excess heterozygosity (het_f -0.14) |
| SAMN16170867 | pass | excess heterozygosity (het_f -0.21) |
| SAMN16170868 | pass | excess heterozygosity (het_f -0.14) |
| SAMN16170869 | pass | low depth (8.5×) |
| SAMN16170870 | pass | excess heterozygosity (het_f -0.19) |
| SAMN16170871 | pass | excess heterozygosity (het_f -0.13) |
| SAMN16170872 | pass | excess heterozygosity (het_f -0.21) |
| SAMN16170873 | pass | low depth (9.1×); excess heterozygosity (het_f -0.12) |
| SAMN16170874 | pass | excess heterozygosity (het_f -0.14) |
| SAMN16170875 | pass | low depth (8.6×) |
| SAMN16170876 | pass | low depth (9.5×); excess heterozygosity (het_f -0.13) |
| SAMN16170877 | pass | low depth (9.1×); excess heterozygosity (het_f -0.11) |
| SAMN16170878 | pass | low depth (9.7×); excess heterozygosity (het_f -0.15) |
| SAMN16170879 | pass | low depth (9.8×); excess heterozygosity (het_f -0.13) |
| SAMN16170880 | pass | excess heterozygosity (het_f -0.18) |
| SAMN16170881 | pass | low depth (9.9×); excess heterozygosity (het_f -0.14) |
| SAMN16170882 | pass | excess heterozygosity (het_f -0.18) |
| SAMN16170883 | pass | excess heterozygosity (het_f -0.20) |
| SAMN16170884 | pass | excess heterozygosity (het_f -0.18) |
| SAMN16170885 | pass | excess heterozygosity (het_f -0.16) |
| SAMN16170886 | pass | excess heterozygosity (het_f -0.21) |
| SAMN16170887 | pass | excess heterozygosity (het_f -0.22) |
| SAMN16170888 | pass | excess heterozygosity (het_f -0.15) |
| SAMN16170889 | pass | low depth (9.9×); excess heterozygosity (het_f -0.21) |
| SAMN16170890 | pass | low depth (9.5×); excess heterozygosity (het_f -0.18) |
| SAMN16170892 | pass | low depth (8.8×); excess heterozygosity (het_f -0.13) |
| SAMN16170893 | pass | low depth (8.8×) |
| SAMN16170894 | pass | excess heterozygosity (het_f -0.17) |
| SAMN16170895 | pass | low depth (8.2×) |
| SAMN16170896 | pass | low depth (9.1×) |
| SAMN16170897 | pass | low depth (8.3×); excess heterozygosity (het_f -0.11) |
| SAMN16170898 | pass | low depth (9.1×); excess heterozygosity (het_f -0.11) |
| SAMN16170899 | pass | low depth (8.6×); excess heterozygosity (het_f -0.14) |
| SAMN16170900 | pass | excess heterozygosity (het_f -0.19) |
| SAMN16170901 | pass | low depth (9.8×); excess heterozygosity (het_f -0.23) |
| SAMN16170902 | pass | low depth (9.7×); excess heterozygosity (het_f -0.19) |
| SAMN16170905 | pass | low depth (9.6×); excess heterozygosity (het_f -0.17) |
| SAMN16170906 | pass | excess heterozygosity (het_f -0.19) |
| SAMN16170907 | pass | excess heterozygosity (het_f -0.20) |
| SAMN16170908 | pass | low depth (8.0×) |
| SAMN16170909 | pass | low depth (9.8×); excess heterozygosity (het_f -0.66) |
| SAMN16170910 | pass | excess heterozygosity (het_f -0.19) |
| SAMN16170911 | pass | low depth (8.9×); excess heterozygosity (het_f -0.10) |
| SAMN16170913 | pass | excess heterozygosity (het_f -0.20) |
| SAMN16170914 | pass | low depth (8.7×); excess heterozygosity (het_f -0.14) |
| SAMN16170915 | pass | low depth (8.7×); excess heterozygosity (het_f -0.11) |
| SAMN16170916 | pass | low depth (9.8×); excess heterozygosity (het_f -0.11) |
| SAMN16170917 | pass | low depth (8.8×) |
| SAMN16170919 | pass | low depth (8.5×) |
| SAMN16170921 | pass | low depth (9.8×); excess heterozygosity (het_f -0.15) |
| SAMN16170924 | pass | low depth (8.0×) |
| SAMN16170934 | pass | low depth (9.9×) |
| SAMN16170944 | pass | low depth (9.2×) |
| SAMN16170949 | pass | low depth (9.0×) |
| SAMN16170973 | pass | low depth (8.3×) |
| SAMN16170984 | pass | low depth (8.6×) |
| SAMN16170988 | pass | low depth (8.7×) |
| SAMN16170989 | pass | low depth (8.2×) |
| SAMN16170999 | pass | low depth (9.7×) |
| SAMN16171000 | pass | low depth (8.2×) |
| SAMN16171001 | pass | low depth (8.2×) |
| SAMN17207307 | pass | low depth (9.1×) |
| SAMN17207308 | pass | low depth (9.6×); excess heterozygosity (het_f -0.15) |
| SAMN17207309 | pass | low depth (8.6×) |
| SAMN17207310 | pass | low depth (8.3×) |
| SAMN17207315 | pass | low depth (9.9×) |
| SAMN17207316 | pass | low depth (9.1×) |
| SAMN17207318 | pass | low depth (9.8×) |
| SAMN17207319 | pass | low depth (9.0×) |
| SAMN17207320 | pass | low depth (9.3×) |
| SAMN17207322 | pass | low depth (8.7×) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-16 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-12-03). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-14 (review tool 0.2.0a1); reviewer 2 finished 2026-12-15 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `0b10ca9`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · 154 samples (PRJNA663624): typed *wild*. Adult cod (ages 6–9, gill tissue) from two Icelandic spawning populations; the study models reproduction in natural populations. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · 98 samples (PRJEB29231): typed *wild*. Cod from seven sites; the 70 Tvedestrand fjord fish were caught in fyke nets and tagged with acoustic transmitters. Sample-name prefixes are the paper's site codes. *Evidence:* [doi:10.1111/mec.15010](https://doi.org/10.1111/mec.15010).
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · 52 samples (PRJEB83307): typed *wild*. Spleen samples from Lofoten, Norway and the Gulf of Maine, recorded with ecotype; the project studies the wild migratory Barents Sea population. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · 37 samples (PRJEB41431): typed *wild*. Modern tissue samples from fisheries surveys near Lofoten, Norway (2014) and Twillingate, Newfoundland (2013); sample-name prefixes LOF and TWI. *Evidence:* [doi:10.1073/pnas.2025453118](https://doi.org/10.1073/pnas.2025453118).
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · 19 samples (PRJNA689357): typed *wild*. Juvenile fin clips from inshore North Sea and Skagerrak sites; the records give site codes LIL and RIS only. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · 9 samples (PRJEB43149): typed *wild*. Specimens collected near Reykjavik, Battle Harbour, Averøya and Lofoten, with coordinates. *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · 43 samples (PRJEB12803): typed *cross/hybrid*. Offspring of NEAC x NCC crosses made in the Norwegian national cod breeding programme. The project says the fish were the second generation of cod produced in captivity; the sample description ends in "_CROSS". *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · 61 samples (PRJEB12803): typed *hatchery/farmed stock (possible)*. Purebred NEAC or NCC fish from the national cod breeding programme: second captive generation from wild broodstock (project text). Sample descriptions end in "_NEAC" or "_NCC". *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
