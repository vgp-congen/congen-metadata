# zonAlb · *Zonotrichia albicollis* — sample QC

146 samples in `sample_sheet.csv`; reference assembly bZonAlb1.hap1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **71** of 146 |
| Fail: pool-seq | 1 |
| Fail: QC problem | 66 |
| Fail: duplicate | 8 |
| QC pass, *wild* | 68 |
| QC pass, *wild (possible)* | 3 |
| Coordinates / place recorded | 66 / 132 |

## Pool-seq (1)

### PRJNA283149 (1)

- **BioProject:** Pooled whole-genome resequencing data from the white-throated sparrow.
- **Note:** Only the tan-morph sample says it is pooled. The project's other three samples (`WTSP_10_*`) have no pool wording and het_f near 0. A 2026 *Molecular Ecology* paper (PMC12934198) cites this project for its New York samples.

| Sample | Name | Pool wording in the records | Depth | het_f |
|---|---|---|---|---|
| SAMN03604158 | Tan Morph | [comment] = Pooled whole genome resequencing of 24 tan-morph white-throated sparr… | 25.9 | -0.70 |

## QC problems (66)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN42204066 | 74920 | low depth (3.5×) | 2 of 2 | 3.5 | 0.186 | 99.7 |
| SAMN42204067 | 74938 | low depth (3.5×) | 2 of 2 | 3.5 | 0.187 | 99.1 |
| SAMN42204068 | 74923 | low depth (3.1×) | 2 of 2 | 3.1 | 0.215 | 99.5 |
| SAMN42204069 | 74926 | low depth (3.5×) | 2 of 2 | 3.5 | 0.192 | 99.5 |
| SAMN42204070 | 74927 | low depth (3.6×) | 2 of 2 | 3.6 | 0.182 | 99.5 |
| SAMN42204071 | 75132 | low depth (3.6×) | 2 of 2 | 3.6 | 0.180 | 99.6 |
| SAMN42204072 | 75149 | low depth (3.6×) | 2 of 2 | 3.6 | 0.183 | 99.7 |
| SAMN42204073 | 75168 | low depth (3.5×) | 2 of 2 | 3.5 | 0.187 | 99.7 |
| SAMN42204074 | 52707 | low depth (3.9×) | 2 of 2 | 3.9 | 0.179 | 99.7 |
| SAMN42204075 | zo-10988 | low depth (3.1×) | 2 of 2 | 3.1 | 0.205 | 99.6 |
| SAMN42204076 | zo-11092 | low depth (3.7×) | 2 of 2 | 3.7 | 0.172 | 99.7 |
| SAMN42204077 | zo-11208 | low depth (3.1×) | 2 of 2 | 3.1 | 0.210 | 99.7 |
| SAMN42204078 | 244706 | low depth (3.6×) | 2 of 2 | 3.6 | 0.181 | 99.6 |
| SAMN42204079 | 244721 | low depth (3.2×) | 2 of 2 | 3.2 | 0.206 | 99.5 |
| SAMN42204080 | 244783 | low depth (3.3×) | 2 of 2 | 3.3 | 0.200 | 99.6 |
| SAMN42204081 | 244805 | low depth (2.8×) | 2 of 2 | 2.8 | 0.233 | 99.4 |
| SAMN42204082 | 247369 | low depth (2.6×) | 2 of 2 | 2.6 | 0.236 | 99.6 |
| SAMN42204083 | 247366 | low depth (2.5×) | 2 of 2 | 2.5 | 0.246 | 99.7 |
| SAMN42204084 | 247364 | low depth (2.1×) | 2 of 2 | 2.1 | 0.291 | 99.1 |
| SAMN42204085 | 247365 | low depth (2.6×) | 2 of 2 | 2.6 | 0.241 | 99.6 |
| SAMN42204086 | 247367 | low depth (2.8×) | 2 of 2 | 2.8 | 0.253 | 99.5 |
| SAMN42204087 | 247373 | low depth (2.6×) | 2 of 2 | 2.6 | 0.246 | 99.5 |
| SAMN42204088 | 247372 | low depth (2.4×) | 2 of 2 | 2.4 | 0.274 | 99.6 |
| SAMN42204089 | 247370 | genotype missingness above the pipeline limit (f_miss 0.64), low depth (1.3×), missingness high for its depth (f_miss 0.64 at 1.3×) | 2 of 2 | 1.3 | 0.644 | 98.8 |
| SAMN42204090 | 247368 | low depth (2.2×) | 2 of 2 | 2.2 | 0.267 | 98.3 |
| SAMN42204091 | 245214 | low depth (3.6×) | 2 of 2 | 3.6 | 0.174 | 99.6 |
| SAMN42204092 | 245215 | low depth (4.2×) | 2 of 2 | 4.2 | 0.158 | 99.6 |
| SAMN42204093 | 245216 | low depth (4.1×) | 2 of 2 | 4.1 | 0.154 | 99.5 |
| SAMN42204094 | 245225 | low depth (3.3×) | 2 of 2 | 3.3 | 0.191 | 99.3 |
| SAMN42204095 | 245231 | low depth (3.8×) | 2 of 2 | 3.8 | 0.168 | 99.6 |
| SAMN42204096 | 245344 | low depth (3.7×) | 2 of 2 | 3.7 | 0.182 | 99.6 |
| SAMN42204097 | 245349 | low depth (3.3×) | 2 of 2 | 3.3 | 0.185 | 99.6 |
| SAMN42204277 | DOT-17506 | low depth (1.9×) | 2 of 2 | 1.9 | 0.443 | 99.8 |
| SAMN42204278 | DOT-16693 | low depth (2.6×) | 2 of 2 | 2.6 | 0.238 | 99.7 |
| SAMN42204279 | 74924 | low depth (4.2×) | 2 of 2 | 4.2 | 0.159 | 99.7 |
| SAMN42204280 | 74921 | low depth (3.4×) | 2 of 2 | 3.4 | 0.192 | 99.6 |
| SAMN42204281 | 74937 | low depth (3.9×) | 2 of 2 | 3.9 | 0.174 | 98.2 |
| SAMN42204282 | 75196 | low depth (3.7×) | 2 of 2 | 3.7 | 0.168 | 99.7 |
| SAMN42204283 | zo-15356 | low depth (3.4×) | 2 of 2 | 3.4 | 0.180 | 99.7 |
| SAMN42204284 | zo-15357 | low depth (3.9×) | 2 of 2 | 3.9 | 0.162 | 99.7 |
| SAMN42204285 | 244770 | low depth (3.2×) | 2 of 2 | 3.2 | 0.197 | 99.6 |
| SAMN42204286 | 245230 | low depth (4.0×) | 2 of 2 | 4.0 | 0.153 | 99.6 |
| SAMN42204287 | 245232 | low depth (4.0×) | 2 of 2 | 4.0 | 0.152 | 99.7 |
| SAMN42204288 | 245250 | low depth (4.0×) | 2 of 2 | 4.0 | 0.167 | 99.7 |
| SAMN42204289 | 245355 | project mostly below 5× depth; one of its few samples above (22.6×) | 1 of 2 | 22.6 | 0.088 | 99.4 |
| SAMN42231341 | 244776 | project mostly below 5× depth; one of its few samples above (5.6×) | 1 of 2 | 5.6 | 0.179 | 99.7 |
| SAMN42231342 | 244772 | low depth (3.0×) | 2 of 2 | 3.0 | 0.275 | 99.5 |
| SAMN42231343 | 244774 | low depth (1.5×) | 2 of 2 | 1.5 | 0.467 | 99.6 |
| SAMN42231344 | 248164 | low depth (2.5×) | 2 of 2 | 2.5 | 0.303 | 99.9 |
| SAMN42231345 | 248159 | low depth (2.3×) | 2 of 2 | 2.3 | 0.355 | 99.7 |
| SAMN42231346 | 248166 | project mostly below 5× depth; one of its few samples above (5.2×) | 1 of 2 | 5.2 | 0.172 | 99.9 |
| SAMN42231347 | 248165 | low depth (3.2×) | 2 of 2 | 3.2 | 0.254 | 99.9 |
| SAMN42231348 | 248160 | low depth (3.7×) | 2 of 2 | 3.7 | 0.228 | 99.8 |
| SAMN42231349 | 248161 | low depth (1.6×) | 2 of 2 | 1.6 | 0.414 | 99.8 |
| SAMN42231506 | 3972 | low depth (3.4×) | 2 of 2 | 3.4 | 0.195 | 99.7 |
| SAMN42231507 | 4257 | low depth (3.6×) | 2 of 2 | 3.6 | 0.175 | 99.7 |
| SAMN42231508 | 4246 | low depth (3.3×) | 2 of 2 | 3.3 | 0.199 | 99.5 |
| SAMN42231509 | 4274 | low depth (3.5×) | 2 of 2 | 3.5 | 0.189 | 98.6 |
| SAMN42231510 | 4248 | project mostly below 5× depth; one of its few samples above (5.3×) | 1 of 2 | 5.3 | 0.138 | 98.8 |
| SAMN42231511 | 4400 | low depth (4.0×) | 2 of 2 | 4.0 | 0.168 | 99.7 |
| SAMN42231512 | 4240 | low depth (3.4×) | 2 of 2 | 3.4 | 0.194 | 99.6 |
| SAMN42231513 | 3619 | low depth (3.4×) | 2 of 2 | 3.4 | 0.218 | 99.7 |
| SAMN42231514 | 4272 | low depth (3.8×) | 2 of 2 | 3.8 | 0.165 | 99.6 |
| SAMN42231515 | 3617 | project mostly below 5× depth; one of its few samples above (6.7×) | 1 of 2 | 6.7 | 0.124 | 99.7 |
| SAMN42231516 | 3624 | low depth (4.1×) | 2 of 2 | 4.1 | 0.163 | 99.8 |
| SAMN42231517 | 4245 | project mostly below 5× depth; one of its few samples above (5.2×) | 1 of 2 | 5.2 | 0.140 | 99.8 |

## Duplicates (8)

KING ≥ 0.49, or KING > 0.354 with name-match evidence. The deepest sample of each set passes.

| Fails | Passes | KING | Evidence |
|---|---|---|---|
| SAMN05726874 (Bird_1128) | SAMN26857749 (superwhite_1128) | 0.462 | shared ID "1128" (superwhite_1128 / Bird_1128) |
| SAMN15417026 (23614-WSF) | SAMN26814234 (23614) | 0.500 | shared ID "23614" (23614 / 23614-WSF) |
| SAMN15417027 (WSF-13-02) | SAMN26814211 (13-02-WSF) | 0.500 | kinship ≥ 0.49 |
| SAMN15417028 (WSF-13-03) | SAMN26814213 (13-03-WSF) | 0.500 | kinship ≥ 0.49 |
| SAMN15417029 (WSF-13-08) | SAMN26814221 (13-08-WSF) | 0.500 | kinship ≥ 0.49 |
| SAMN15417032 (TSF-13-03) | SAMN26814212 (13-03-TSF) | 0.500 | kinship ≥ 0.49 |
| SAMN15417033 (TSF-13-05) | SAMN26814216 (13-05-TSF) | 0.500 | kinship ≥ 0.49 |
| SAMN15417034 (TSF-13-06) | SAMN26814218 (13-06-TSF) | 0.500 | kinship ≥ 0.49 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 66 | PRJNA1130443 | Museum specimens (University of Michigan, Cleveland, Royal Ontario, New York State and American museums) collected at breeding-season field sites, with locality and coordinates. | BioProject; BioSample |
| wild | 63 | PRJNA818012 | Wild birds: 28 caught in the breeding season near Argyle, Maine; 25 caught in Atlanta, Georgia during fall migration; 10 that died in building strikes in Chicago. The records do not say which bird came from where. | paper: eLife 2022, [doi:10.7554/eLife.79387](https://doi.org/10.7554/eLife.79387) |
| wild | 12 | PRJNA643514 | Adults and nestlings from a wild population (methylation study; these are its WGS libraries). | paper: Mol Ecol 2021, [doi:10.1111/mec.15793](https://doi.org/10.1111/mec.15793) |
| wild (possible) | 4 | PRJNA283149 | Records give Chicago; the 2022 eLife paper describes its Chicago samples, from this group's earlier work, as birds that died in building strikes. | BioSample; paper: eLife 2022, [doi:10.7554/eLife.79387](https://doi.org/10.7554/eLife.79387) |
| unknown | 1 | PRJNA341682 | No project or record information on where the animals came from. | – |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA1130443 | 66 | geo_loc_name (coordinates at end) (66) | geo_loc_name (66) | Canada: Quebec, Mine Madeleine (12); USA: Michigan, Van Road, 4.1 km from Pellston Regional Airport (5); Canada: Alberta, Cold Lake (4); Canada: Manitoba, Sandilands Provincial Forest, Forest Road 26, 13 km SW of Hadashville (4); +25 more |
| PRJNA818012 | 63 | none (63) | project (63) | USA (63) |
| PRJNA643514 | 12 | none (12) | none (12) | – |
| PRJNA283149 | 4 | none (4) | none (1); geo_loc_name (3) | USA: Chicago (3) |
| PRJNA341682 | 1 | none (1) | none (1) | – |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN03609997 | pass | low depth (9.2×) |
| SAMN03609998 | pass | excess heterozygosity (het_f -0.10) |
| SAMN03609999 | pass | low depth (8.4×) |
| SAMN26814179 | pass | excess heterozygosity (het_f -0.18) |
| SAMN26814180 | pass | excess heterozygosity (het_f -0.17) |
| SAMN26814189 | pass | excess heterozygosity (het_f -0.15) |
| SAMN26814190 | pass | excess heterozygosity (het_f -0.10) |
| SAMN26814191 | pass | excess heterozygosity (het_f -0.10) |
| SAMN26814193 | pass | excess heterozygosity (het_f -0.12) |
| SAMN26814194 | pass | excess heterozygosity (het_f -0.10) |
| SAMN26814201 | pass | excess heterozygosity (het_f -0.15) |
| SAMN26814206 | pass | excess heterozygosity (het_f -0.13) |
| SAMN26814217 | pass | excess heterozygosity (het_f -0.17) |
| SAMN26814222 | pass | excess heterozygosity (het_f -0.10) |
| SAMN26814226 | pass | excess heterozygosity (het_f -0.18) |
| SAMN26814227 | pass | excess heterozygosity (het_f -0.10) |
| SAMN26814228 | pass | excess heterozygosity (het_f -0.17) |
| SAMN26814229 | pass | excess heterozygosity (het_f -0.10) |
| SAMN26814230 | pass | excess heterozygosity (het_f -0.10) |
| SAMN26814231 | pass | excess heterozygosity (het_f -0.17) |
| SAMN26814232 | pass | excess heterozygosity (het_f -0.18) |
| SAMN26814233 | pass | excess heterozygosity (het_f -0.10) |
| SAMN26814235 | pass | excess heterozygosity (het_f -0.10) |
| SAMN26814236 | pass | excess heterozygosity (het_f -0.11) |
| SAMN26814237 | pass | excess heterozygosity (het_f -0.10) |
| SAMN26814238 | pass | excess heterozygosity (het_f -0.17) |
| SAMN42231510 | fail | low depth (5.3×) |
| SAMN42231517 | fail | low depth (5.2×) |

## Sources

- **GenomeArk QC files** (9), copied 2026-12-16 into `sample_qc/genomeark/`: 9 of 9 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-11-02). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-10 (review tool 0.2.0a1); reviewer 2 finished 2026-12-14 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `7f57645`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · 66 samples (PRJNA1130443): typed *wild*. Museum specimens (University of Michigan, Cleveland, Royal Ontario, New York State and American museums) collected at breeding-season field sites, with locality and coordinates. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · 63 samples (PRJNA818012): typed *wild*. Wild birds: 28 caught in the breeding season near Argyle, Maine; 25 caught in Atlanta, Georgia during fall migration; 10 that died in building strikes in Chicago. The records do not say which bird came from where. *Evidence:* [doi:10.7554/eLife.79387](https://doi.org/10.7554/eLife.79387).
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · 12 samples (PRJNA643514): typed *wild*. Adults and nestlings from a wild population (methylation study; these are its WGS libraries). *Evidence:* [doi:10.1111/mec.15793](https://doi.org/10.1111/mec.15793).
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN03604158, SAMN03609997, SAMN03609998, SAMN03609999 (PRJNA283149): typed *wild (possible)*. Records give Chicago; the 2022 eLife paper describes its Chicago samples, from this group's earlier work, as birds that died in building strikes. *Evidence:* [doi:10.7554/eLife.79387](https://doi.org/10.7554/eLife.79387); `sample_qc/biosamples.tsv`.
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN05726874 (PRJNA341682): typed *unknown*. Nothing in the records, project or papers says where these animals came from.
