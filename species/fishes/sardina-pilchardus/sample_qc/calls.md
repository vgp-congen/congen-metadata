# Sardina pilchardus: judgement calls

Fresh review under SPEC 0.2 by v2-a8, 2026-12-20. Decision IDs refer to `decisions.tsv`; source keys to `sources.tsv`. Reading notes and exact passages are in `papers_notes.md`.

Reassessed within the same review by v2-r1, 2026-12-21, for POLICY 39, 41-43, 45, 48, 49, 52 and 55 (see Sign-off). Changed calls are new decision rows that supersede the old ones: DEC10 (kinship, was DEC1), DEC11 (DNA quality, was DEC6), DEC12 (market fish type, was DEC4), DEC13 (default cohort, was DEC9); DEC14 assigns populations. The sections below describe the current calls.

## Summary

- **Sequenced**: 43 samples.
- **Failing QC**: 35.
  - SAMN46401022–SAMN46401055: 34 pool-seq collections, 25 fish each (DEC2).
  - SAMN29996646: fixed criteria. F_MISS 0.97, depth 0.09×, 0.86% of reads mapped.
- **Passing**: 8, all wild (the six market fish are `wild` under POLICY 49, DEC12).
  - SAMEA4809152: Olhão, P1, 10x linked reads.
  - SAMN09664902: Esposende, P2.
  - Six fish bought at markets (P3):
    - SAMN17179014: Azores
    - SAMN17179037: Madeira
    - SAMN17179031 and SAMN17179034: Greece, Aegean
    - SAMN17179057 and SAMN17179062: Trieste, Adriatic
- **Relationships and DNA quality**: no relationship is supported (DEC10). There is no DNA quality concern; SAMEA4809152, the only linked-read library, passes with notes for its library-confounded excess heterozygosity (DEC11). All 8 are in the default cohort (DEC13).
- **Populations** (DEC14): West (Azores, Madeira; 2), Atlantic Iberia (2, by extrapolation) and Mediterranean (4).

## Sources and links

### PRJNA688514 S1 (SAMN29996646): sample_match to P3 (DEC7)

**Question.** Did P3 generate run SRR20668430 of SAMN29996646?

**For.**
- The BioSample name is "S1", the title "S1_Canary_Islands", and the project is PRJNA688514. P3's data statement names that project.
- P3 Table S1 has a row S1 at site CAN, marked "this study".
- P3 reports S1 at 1.283× nuclear depth over only 253,325 nuclear sites, with the mitogenome at 818×. Our pipeline maps 0.86% of this run's reads (mean depth 0.09×). Both point to a library with very little mappable sardine nuclear DNA, which is distinctive.
- P3 Table 1 lists Canary Islands fish from "Collaborators" in two batches (July 2017, June 2022). The CS BioSamples were submitted in 2022.

**Against.**
- P3's explicit run list omits SRR20668430.
- The run was first public 2024-09-29, after P3 appeared (January 2024).
- It is a HiSeq 2000 run (CS1LC), while P3 describes NovaSeq libraries.
- It is 24.5 Gb, against 3.3–3.4 Gb for CS2–CS5, yet P3 gives S1 a depth similar to S2–S5.

**Call.** Source P3, link `sample_match`, moderate confidence. The match to the P3 row is by exact name and coverage. What is uncertain is whether P3's S1 analysis used exactly this run file.

The only later candidate is a 2026 preprint by another group. It is not open access and was not read. It postdates the run release, so it could only reuse the data.

### PRJNA1215307 source: sample_match to P4 via its author version P5 (DEC8)

**Question.** Which paper generated the 34 pool-seq runs?

P4 (Molecular Ecology 2025) could not be obtained: Wiley returned 403 and it is not in PMC. P5 is the authors' bioRxiv v1 of the same study. P4 and P5 have the same authors, the same title core and the same abstract claim of "34 populations".

**For.**
- P5 describes exactly this design: "For each sample collection (n = 34 …), DNA from 25 individuals was pooled in equal amounts", NovaSeq 6000, 2×150 bp.
- The BioProject describes "34 sample collections (n=25 individuals each)".
- The BioProject's grant MAR-01.04.02-FEAMP-0024 is P5's SARDINOMICS funding.
- The submitter, CBMA (University of Minho), is an author affiliation.
- The BioSamples carry P5's population codes (CAN_A, NSB_J, SMO_J, ION_A, TOR_A).
- Stage counts are 13 juvenile and 21 adult in both.

**Against.** None that points elsewhere. P5's data statement gives no accession ("will be made available on GenBank … following publication"). There are count and date discrepancies (see `papers_notes.md`):
- 1,027 fish versus 34 × 25 = 850;
- 33 locations against 34 collections;
- three versus four 2021 collections.

**Call.** Source P4, link `sample_match`, high confidence that this study generated the runs.

P4 stays `not obtained`. Its data statement would probably convert the link to `data_availability`.

## Pools: 34 PRJNA1215307 samples (DEC2)

**Evidence.**
- P5 Methods: DNA from 25 individuals per collection, "pooled in equal amounts", then "Pool-seq library construction".
- BioProject title and description: "Pool-seq", "n=25 individuals each".
- Each BioSample has one run (LibraryName Pool1–Pool34). Sex is "pooled male and female", except SAMN46401029 and SAMN46401044, which say "female". A pool can be all one sex, and the project and P5 still describe every collection as a 25-fish pool.

**Call.** `pool_seq = yes` for all 34, so they fail. They are excluded from kinship (`kinship/excluded.tsv`). High confidence.

The reviewers' tool calls on these samples are explained by pooling, not identity or kinship:
- REV1 accepted `king:duplicate` clusters (PLINK KING about 0.36 among pools) and `king:relative-second` calls.
- REV2 accepted one `king:duplicate` and one `king:relative-first`.

Pooled allele frequencies from one species give every pair of pools similar "genotypes". The pipeline F of about −0.5 is the expected heterozygote excess of a pool. All 34 fail independently as pools, so no identity review (pairs) is needed.

REV2's manual "Pooled seq" fails are recorded verbatim. They are not counted QC problems (pooling is a separate rule).

## Data type: SAMEA4809152 is WGS: 10x (DEC3)

P1 describes "Microfluidic partitioned gDNA libraries using the 10x Genomics Chromium System", sequenced on "a single lane of the Illumina HiSeq X Ten", giving "759 million paired-end reads". That is whole-genome linked reads, not a coverage figure.

The sheet run ERR2719953 is that lane:
- 379,285,162 spots, i.e. 758.6 M reads;
- the project's only WGS run, the other 11 being RNA-Seq.

So the evidence covers all of the sample's sheet data. The ENA construction protocol is empty and the library name is "unspecified" (recorded in `attention`). Supporting signs of a linked-read library, not decisive: 75.5% proper pairs (others 86–94%) and fastp pass fraction 0.81 (others ≥0.95).

**Effect.** REV2's accepted `qc:f_miss>0.2` flag (missingness) is not counted on a WGS: 10x sample. It would not have met criterion 3 anyway (no fail).

## Sample type

### Market sardines (DEC12, superseding DEC4): SAMN17179014, SAMN17179031, SAMN17179034, SAMN17179037, SAMN17179057, SAMN17179062

**Question.** What origin do fish bought at a fish market support, now that POLICY 49 makes a market fish `wild` when the sources support a capture fishery and a farmed origin is implausible?

**Evidence.**
- P3 Table 1 gives "Fish market" as the source for the Azores, Madeira, Adriatic and Aegean samples, and states "The remaining 73 specimens were collected at local markets".
- The six BioSamples match Table S1 rows by name (SPA1, SPM1, SPG5, SPG8, SPT1, SPT6). P3 presents them as population samples: "Samples originate from 15 different geographical locations encompassing a large part of the species' current distribution range".
- Capture fishery: P3 calls sardine "a main target of the purse-seine fleets in Portugal and Spain" and a "highly exploited species"; P2 reports declining "capture levels" and "severe cuts in fishing quotas"; P5's Aegean, Ionian and Adriatic sardines were "obtained from local fishermen".
- Farming: P2 calls captive culture only "promising research possibilities". No source describes farmed sardine.

**Call.** `wild`, `type_basis = paper`. Both conditions of POLICY 49 are met from the sources, and no credible alternative origin remains. DEC4 used `wild (possible)` because the old market rule attached the qualifier to every purchase; my proposal 1 asked for exactly this ruling.

**Limits.** No source states outright that no farmed sardine is sold, the purse-seine statement names Iberia rather than the islands, Greece or Trieste, and P3 gives no catch details. None of these makes a farmed origin plausible. The capture place stays a separate question (Provenance, DEC5).

Fable (independent, 2026-12-21) read `wild`, `paper`, at about 85%. The call does not change usability: `wild (possible)` and `wild` are both candidates for the default cohort.

### Other individuals

- **SAMEA4809152.** `wild`, paper. "Caught during commercial fishing operations in the coastal waters off Olhão … and maintained live at the experimental fish culture facilities (EPPO)". The record's "aquaculture origin = EPPO/IPMA, Olhão" and "kept in captivity for 17 months" name the holding facility. A wild-caught fish later held is wild (SPEC 6.1, POLICY 19).
- **SAMN09664902.** `wild`, paper. "Caught off Esposende … under the 'Programa Nacional de Amostragem Biológica'".
- **SAMN29996646.** `wild`, paper. P3 presents its Canary Islands samples, supplied by "Collaborators", as a sample of the Canary population. No market or captive source is stated, and the supply is capture fisheries. This sample fails QC, so the type does not change usability.
- **Pools.** `wild`, paper (P5: research-survey trawls and local fishermen), with record agreement ("breed = wild-caught").

## Provenance

### Market sardines (DEC5): SAMN17179014, SAMN17179031, SAMN17179034, SAMN17179037, SAMN17179057, SAMN17179062

SPEC 6.5 says a market named only for purchase cannot establish even the country. Here the source paper itself assigns each market fish to a sampling region and site point: "Samples originate from 15 different geographical locations"; "collected at local markets from ten distinct geographic locations". The records agree at country or archipelago level (Portugal: Azores; Portugal: Madeira; Greece; Italy, with titles naming Trieste).

**Call.** I keep P3's region and its one-decimal site point, with `location_basis = judgement`, because it rests on the inference (P3's) that local-market sardines were caught in local waters. Each `location_notes` says the fish was bought at a market and the capture point is unknown. Places:

| Samples | Place |
|---|---|
| SAMN17179014 | Portugal: Azores |
| SAMN17179037 | Portugal: Madeira |
| SAMN17179031, SAMN17179034 | Greece (Aegean Sea). The P3 point 40.2, 22.9 lies in Greek coastal waters. |
| SAMN17179057, SAMN17179062 | Adriatic Sea, without a country. The market was in Trieste, Italy, but a northern Adriatic catch could come from several countries' waters, and P3's point 44.9, 13.1 is mid-sea. |

**Alternative.** Leave place and coordinates empty (`none`) and keep only the market details. I rejected it because P3 does more than name a market: it presents these fish as samples of these local populations. Confidence is moderate. This does not change usability.

**Reassessment (POLICY 49, SPEC 6.5).** No change. The ruling now allows a region a paper assigns to market animals to be recorded with its basis and uncertainty, keeping the paper's assignment, the purchase site and any catch location apart. DEC5 already does this: `location_basis = judgement`, and each `location_notes` names the market, P3's site assignment and the unknown capture point.

### SAMEA4809152 record coordinates

The record point 36.962889 N 7.816861 W comes with "environment feature = Coastal Atlantic Ocean", "depth = 5" and "sample collection device = fisheries net" for the same collection event. P1 places the capture "in the coastal waters off Olhão". I read the point as the capture area, not the land-based station, and kept it with basis `record`. The holding at EPPO goes in `location_notes`.

### SAMN29996646

The record's locality sits in `cell_type` ("Canary Islands") and the title, with `geo_loc_name` "Not Collected". P3 places S1 at site CAN and gives 28.8, −15.0. Basis `paper`; the note says the point is P3's site point.

## DNA quality (DEC11, superseding DEC6)

The fixed criteria fail only SAMN29996646.

DEC6 (pass for all 8, no note) rested on the earlier site filters. These applied INFO/ExcessHet over a joint VCF that is 79% pools, and so removed 20% of panel sites, mostly common polymorphisms at which every pool looks heterozygous. The POLICY 45/55 rerun keeps 58,615 primary sites instead of 40,105, and every fish's filtered heterozygosity rises (0.175-0.232, from 0.112-0.147). I re-reviewed the 8 scorable individuals on the rerun and the POLICY 47 diagnostics:
- against the full cohort and the PRJNA688514_HC, Atlantic and Mediterranean groups (`kinship/qc_comparisons.tsv`);
- for SAMEA4809152, against SAMN09664902, the deepest standard library and also a Portuguese Atlantic fish.

### SAMEA4809152: pass with notes

**Observation.**
- Filtered heterozygosity is 0.232, against 0.202 for SAMN09664902 and 0.175-0.201 for the six market fish.
- Filtered F is -0.157; the next lowest is -0.043. het_ratio is 1.23 against its three Atlantic peers (others 0.92-1.10).
- The excess holds under strict filters (0.261 vs 0.225) and at transversions (0.226 vs 0.197).
- It is genome-wide. Raw heterozygosity is above SAMN09664902 on 20 of 24 chromosomes (ratio 0.95-1.35, median 1.09), so no region check is needed.
- It is not carried by private variants: 5,042 private sites, against 5,202 for SAMN09664902.

**Predictions tested.**

| Explanation | Prediction | Result |
|---|---|---|
| Damage | Excess C>T and G>A among skewed or private heterozygotes | Fails. het Ti/Tv 1.36 (cohort 1.35-1.41); C>T skew fraction 0.26 (0.14-0.39); the excess holds at transversions. |
| Mixture with another sardine | Allele balance shifted towards partners' alleles; other-allele reads at homozygotes rising with cohort frequency | Fails. ab_shift 0.009 (cohort 0.008-0.021), top shift 0.016 with gap 0.003. c_hom 0.0040 (0.0016-0.0043). hom_mixed 0.00055 (0.00016-0.00088). vis_homref 0.0087 is the cohort's highest (others 0.0034-0.0071) but is not specific to mixture. |
| Library (linked reads) | Broader allele balance and more imbalanced heterozygote calls | Supported in part. ab_mid 0.74 against 0.85; ab_mid_def 0.160 against 0.117; ab_low_tail 0.039 against 0.027. It is the only sample whose private_ab_out (0.061) exceeds shared_ab_out (0.051). Median called DP is 31 against a 74.7x mean, with call rate 0.76. |
| Biology | A more heterozygous fish | Compatible. P5: "Southern Iberian samples consistently had the highest heterozygosity", and Olhão lies in southern Iberia near the Atlantic-Mediterranean transition. Nine segregating inversions cover over half the genome (P5). |

**Matched-depth check.** `investigations/balanced_het_check.py` classes heterozygotes by allele balance on jointly called sites at matched depth (POLICY 50). At 0.7-1.5x each fish's median depth (21,251 sites), compared with SAMN09664902, SAMEA4809152 has:
- 1.22x the balanced (35-65%) heterozygotes;
- 3.1x the 20-34% or 66-80% heterozygotes;
- 2.7x the <20% or >80% heterozygotes.

So the excess is partly the broader allele balance of the library and partly balanced calls. The balanced excess depends on the window: it is 1.41x at 0.8-1.2x median depth but 0.86x at 1.2-2.0x, while the imbalanced excess persists in every window. Its size is therefore uncertain.

**Call.** Pass with notes (POLICY 23, 39). No credible risk to ordinary use is demonstrated:
- mixture and damage fail with adequate support;
- the excess is genome-wide and present among balanced calls;
- a credible biological explanation exists.

But part of the excess sits in the allele-imbalanced calls a linked-read library produces. Its F and heterozygosity are therefore confounded by library type, and a user comparing heterozygosity should know. Note:

`DNA quality note: only linked-read (10x) library, with the cohort's highest heterozygosity (filtered F -0.16, genome-wide) and broader allele balance than the standard libraries, so its heterozygosity may partly reflect the library as well as its southern Iberian origin`

**Adjacent calls.**
- Pass with concern would need a credible risk to the genotypes themselves. Nothing points to mixed or damaged DNA, and the imbalanced calls are what this library's allele-balance spread predicts.
- Plain pass (DEC6) would hide a library-confounded F.

Fable (independent) read pass with notes at about 65%, concern about 20%, plain pass about 15%.

**What would change it.** A read-level check (SPEC 3.1) of the 20-34% and 66-80% heterozygotes against SAMN09664902 (barcode-level duplicates, MQ, read position). If they concentrate at low MQ or duplicated reads, the call would move to pass with concern.

### Others: pass

SAMN09664902 and the six market fish are ordinary on the rerun measures.

The two 13x fish (SAMN17179034, SAMN17179062) have:
- the widest allele-balance tails (ab_low_tail 0.046 and 0.040; shared_ab_out 0.071 and 0.064);
- the highest ab_mid_def (0.180 and 0.145).

That is expected at low depth. Their ab_shift (0.021, 0.014), c_hom and hom_mixed are ordinary. SAMN17179062's ab_shift, the cohort maximum (0.036) before the rerun, is now 0.014.

## Kinship (DEC10, superseding DEC1)

**Panel.** Mode `nuclear` with chromosomes 1–24 (OY974086.1–OY974109.1). The genome note (P6) reports sex chromosomes "Not identified" and the reference fish's sex was not determined, so no sex-linked set was assigned. This reflects a lack of information, not evidence that sardines lack sex chromosomes. MT (OY974110.1) is organellar.

My first panel mistyped chromosomes 15–24 (`OY9740100.1` …), leaving 14 chromosomes in the primary run. Fable caught this. I fixed it and reran `kinship.py`, `draft.py` and all checks. Every number here is from the corrected run.

**Filters after POLICY 45 and 55.** Pools are 34 of the 43 joint-VCF samples (79%), so:
- INFO/ExcessHet is not applied;
- the site depth filter uses the 9-sample cohort's summed FORMAT/DP (median 167) instead of INFO/DP.

Excess-heterozygosity removals fall from 20.3% to 0.4% of sites, and 58,615 sites pass (40,105 under DEC1).

The GATK hard filters alone remove 28.6% of sites (`filters.md`). They are computed over the pools too, so I compared the settings before relying on the panel:
- the sites the site filters remove carry few heterozygotes in our fish (raw het rate about 0.06, against 0.17-0.23 elsewhere), so they are mostly low-frequency sites;
- sample F order and pair KING order hardly change between `raw`, `depthonly`, `gatkonly` and `site` (pair KING Spearman at least 0.995 against `site`, 0.96-0.97 against `filtered`).

The `gatkonly` and `site` comparison therefore changes no call.

**Calibration.**
- The eight scorable individuals give 28 pairs, with 34,696-47,986 joint filtered sites each.
- All filtered KING values are negative (-0.215 to -0.033). IBS0 is 0.029-0.048 and hetconc 0.23-0.30.
- IBS0 is higher than under DEC1 because common polymorphisms are back in the panel.
- The top pairs are SAMN17179014-SAMN17179031 (Azores-Aegean, -0.033), SAMN17179057-SAMN17179062 (Adriatic, -0.036) and SAMN17179034-SAMN17179057 (Aegean-Adriatic, -0.045). The highest pair is between basins, so ranks track heterozygosity: KING-robust is pulled down for the more heterozygous member. The strongly negative rows are SAMEA4809152, SAMN09664902 and SAMN17179037.
- The picture is the same at dp6_gq20, at dp10_gq20 (maximum -0.020), at transversions (maximum -0.038) and under strict filters (maximum -0.104).

**Private sites (POLICY 45).**
- Each fish makes 3,836-5,202 sites polymorphic alone. The two deep genome fish hold the most (5,042 and 5,202); no sample or group dominates.
- Sensitivity runs (`kinship.py --drop-private-of`, scratch output, not kept):
  - removing the 5,070 sites polymorphic only because of SAMEA4809152 leaves the other fish's median KING unchanged and the top three pairs the same;
  - removing those of both genome fish (11,046) puts the genome pair on top (-0.027), with every pair still negative.

**Conclusion.** A first-degree pair (KING about 0.25, IBS0 near 0) or a second-degree pair would stand far above this background. None is present, and no records describe a relationship. More distant relationships cannot be resolved:
- there are no known pairs to calibrate against;
- 8 fish come from 6 places in two basins;
- the SNP set was called together with 34 pools.

The rerun adds one rank lead, SAMN17179034-SAMN17179057. Three earlier leads are no longer flagged (SAMN17179031-SAMN17179062, SAMN17179034-SAMN17179062, SAMN17179037-SAMN17179062) and stay as reviewed comparisons. All 11 are `unrelated or distant`, `none`. POLICY 41 changes nothing here: there is no `close relative` or `separate` pair and no extended family.

**Chromosome 18 (OY974103.1).** Raw heterozygosity is bimodal:
- 0.25–0.27 in SAMEA4809152, SAMN09664902, SAMN17179014 and SAMN17179031;
- 0.09–0.11 in SAMN17179034, SAMN17179037, SAMN17179057 and SAMN17179062.

This fits a large segregating haplotype block: an inversion, or an undetected sex-linked region, since SAMEA4809152 is a recorded female and the sex system is unknown. Smaller class differences appear on chromosomes 2, 5, 9, 10, 11 and 15.

It is biology, not QC (POLICY 25). It adds chromosome-scale variance to F and pair sharing. Under DEC1 it did not create the top pair (SAMN17179031 and SAMN17179034 are in different chr18 classes). Under DEC10 it lifts the new top pair: SAMN17179014 and SAMN17179031 are both in the high class, and omitting chr18 (`kinship.py --check-region OY974103.1`) moves their filtered KING from -0.033 to -0.062, with 1,758 instead of 2,180 shared heterozygotes. That is a shared inversion class, not kinship. The panel stays `nuclear`, and the interpretation of chromosome-level patterns is provisional.

**Insufficient kinship information: SAMN29996646.** No genotype passes the primary filters (0 filtered calls), so it has no scorable partner. It is not in `plink.king`. The flag is recorded in its notes. It fails QC independently, so the flag changes nothing.

## Default cohort (DEC13, superseding DEC9)

`derive.py` selects all 8 candidates. Nothing applies that would prune or withhold a fish, so no `selection.tsv` is needed:
- no likely first-degree pair, duplicate or extended family (POLICY 41);
- no DNA quality concern, divergence or hybrid restriction;
- no animal at filtered F ≥ 0.90 (POLICY 43; maximum 0.109). SAMN29996646 has no filtered calls but fails QC anyway.

SAMEA4809152 enters with pass with notes.

Limitations:
- two Atlantic Iberian genome individuals: Olhão (held 17 months before sampling; a 10x library) and Esposende;
- six market fish, one or two per site: two West (Azores, Madeira) and four eastern Mediterranean (Aegean, Adriatic);
- no Canary or western Mediterranean individual passes, and the 34 range-wide collections are pools.

## Populations (DEC14)

POLICY 42 asks for the broadest biologically defensible populations, from published groupings even when our samples are too few to recover them, and with direct assignments kept apart from extrapolation. The review had proposed none, because one or two fish per site could not support P3's clusters; the ruling sets that reason aside. Assigned in `populations.tsv`:

| Population | Samples | Basis |
|---|---|---|
| West (Azores and Madeira) | SAMN17179014, SAMN17179037 | P3's direct assignment: the "West" stock "includes individuals from Azores and Madeira", set apart in admixture, PCA, FST, microsatellites and mitogenomes. Residual substructure between the two archipelagos. |
| Atlantic Iberia | SAMEA4809152, SAMN09664902 | Extrapolation, because neither study sampled these fish. P3's "Central" stock "corresponds to Iberia ... and Northern Morocco" and includes the Gulf of Cádiz; P5's inversion-masked data put all its Atlantic mainland collections in one cluster. |
| Mediterranean | SAMN17179031, SAMN17179034, SAMN17179057, SAMN17179062 | P3's direct assignment to its "East" stock; P5 separates Atlantic from Mediterranean (average FST 0.0942), and the Mediterranean is one cluster once inversions are masked. All four are from the eastern basin. |

Our PCA agrees as far as 8 fish allow. PC3 separates the West fish from the Mediterranean ones, with the Iberian fish between them; PC1 and PC2 each describe one deep Iberian fish.

**Residual structure.** P5's finer, unmasked analysis splits NW Portugal-Galicia from a southern Iberian group "extending into northern Moroccan waters and the adjacent Mediterranean Sea", and P3 sees admixture around Iberia. SAMEA4809152 (Olhão) may therefore carry Mediterranean ancestry.

I did not merge West with Atlantic Iberia. P3 reports the West as the most differentiated group, so merging would join distinct groups.

**Left unassigned.**
- SAMN29996646 (Canary Islands): P3 places the Canaries with the Mediterranean, while P5's inversion-masked data make them a separate cluster.
- The 34 pools: they are 25-fish collections, not individuals, and P5's own groupings apply to them.

## Independent review

Fable reviewed the consequential questions, given the rules and evidence paths but not my answers. Its readings:

| Question | Fable's reading | Agreement |
|---|---|---|
| Pools (DEC2) | yes, high | agrees |
| SAMEA4809152 data type (DEC3) | WGS: 10x, high | agrees |
| Market type (DEC4) | wild (possible), judgement, moderate on the qualifier; unqualified wild would be a proposal, not a species call | agrees |
| SAMEA4809152 and SAMN09664902 type | wild, paper, high | agrees |
| SAMEA4809152 DNA quality (DEC6) | pass with informational note, moderate-low; pass with concern the adjacent call | agrees on pass; I did not add a note beyond `attention`, since SPEC 6.6 discourages repeating a metric |
| SAMN17179062 | pass, moderate | agrees |
| Kinship (DEC1) | no close kin or duplicates, high; distant relationships unresolvable | agrees |
| chr18 | haplotype block, biology | agrees |
| SAMN29996646 | rule failure only; no other-species call; add percent_mapped to the evidence | agrees; done |

Fable also found the panel ID error, now fixed.

No disagreement remains. The SAMEA4809152 DNA quality call is the one a human might reasonably set the other way.

### Reassessment, 2026-12-21

Fable reviewed the two calls that change how samples are published. It was given the rules and evidence paths but not my answers or calls.md.

| Question | Fable's reading | Agreement |
|---|---|---|
| SAMEA4809152 DNA quality (DEC11) | Pass with notes, about 65%; concern about 20%; plain pass about 15%. It suggested checking balanced heterozygotes at matched depth. | Agrees. I ran that check (`investigations/balanced_het_check.py`): the balanced excess remains near median depth, and the imbalanced excess is larger. Its proposed note is shortened in `samples.tsv`. |
| Market fish type (DEC12) | `wild`, `paper`, about 85% | Agrees |

No disagreement remains. The SAMEA4809152 call is still the one a human might set differently (pass with concern).

## Sign-off

2026-12-20, v2-a8. Fresh review under SPEC 0.2, against baseline commit `7a0d082`.

**Sources checked**
- Papers: P1 (GigaScience 2019), P2 (Genes 2018, with supplement), P3 (Genes 2024, with supplement) and P6 (genome note), all in full text. P5 (bioRxiv author version of P4) in full text except its image Table 1.
- Records: BioSample, BioProject (congen copy and NCBI XML [D2]), ENA run reports for all four projects [D1], GigaDB 100596 [D4], the NCBI sequence report [D3], and `reviews.json`.
- Europe PMC full-text searches for every BioProject, SRA study and selected run and BioSample accessions, plus keyword searches (see `bioprojects.tsv:searched`).

**Gaps**
- P4 (Mol Ecol 2025) was not obtained: Wiley 403, not in PMC. Its data statement would probably turn the PRJNA1215307 link from sample_match into data_availability, and its Table 1 would settle the count and date discrepancies with P5. The link and the pool call do not depend on it.
- P5's Table 1 is an image and was not read.
- The ENA library protocol for ERR2719953 is empty; the 10x type rests on P1 Methods.
- No GenomeArk read-level check was run. A BAM-level look at SAMEA4809152's extra heterozygotes is the check that could move it to pass with concern.

**Independent check.** Fable reviewed DEC1–DEC4, DEC6 and SAMN29996646 (section above). There is no outstanding disagreement. Fable caught the panel ID error, which is fixed and rerun. A human might set SAMEA4809152's DNA quality call the other way (pass with concern).

**Counts**

| Stage | Count |
|---|---|
| Sequenced | 43 |
| QC pass | 8 |
| Passing wild (incl. wild (possible)) | 8 |
| Candidates | 8 |
| Selected | 8 |

**Status**
- Open decisions: none.
- Validation: `python3 src/validate.py sardina-pilchardus` gives 0 errors, 0 warnings.
- I inspected the generated `report.html` (counts, collections, decisions, QC, the map, PCA, heterozygosity and QC figures, and the reanalysis notes) and `papers.md`.
- Coordinator, 2026-12-21 (after release): re-derived under POLICY 41 and 43, mechanical part only. No weaker-tie restriction applied here. Candidates 8; selected 8 → 8. The judgement parts of POLICY 39 and 41–49 are pending (`python3 src/reassess.py`).
- Reassessed: POLICY 39, 41, 42, 43, 45, 48, 49, 52, 55 (judgement), 2026-12-21, v2-r1: kinship rerun without INFO/ExcessHet and with the cohort depth filter (POLICY 45, 55), no relationship (DEC10); SAMEA4809152 pass → pass with notes with a `DNA quality note:` (POLICY 39, DEC11); six market fish wild (possible) → wild (POLICY 49, DEC12); populations West, Atlantic Iberia and Mediterranean assigned (POLICY 42, DEC14); default cohort unchanged (POLICY 41, 43, DEC13); no change for POLICY 48 (no hybrid or introgression evidence) or 52 (no coordinates dropped for an "unknown" locality); counts selected 8 → 8 (passing wild 8 → 8, of which wild (possible) 6 → 0).
