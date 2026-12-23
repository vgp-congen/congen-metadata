# Calls: *Haemorhous mexicanus* (house finch)

Fresh review under SPEC 0.2, 2026-12-21, v2-b48. 32 sheet samples from two BioProjects, one run each, all
individual whole-genome resequencing, all passing the fixed QC criteria with no pipeline reviewer calls. Both source
papers and their supplements were read (`papers_notes.md`).

## Sources (DEC1, DEC2)

- **PRJNA1077913 → P1** (Recuerda et al. 2024, BMC Ecol Evol). The data statement names the project and the accession
  range SAMN39984864-SAMN39984947, and Table S1 lists all 24 sheet birds by WGS ID, individual and BioSample. The
  BioProject grant FPU16/05724 is acknowledged in P1. One discrepancy: P1 says "SE50 Illumina platform at Novogene",
  while SRA records HiSeq 3000 paired 2x150; both are individual WGS, so the data type is unaffected (DEC3).
- **PRJNA1101522 → P2** (Fang & Edwards 2024, PNAS). The data statement names the project; SI Methods describe WGS of
  nine TX/MA birds accessioned in the MCZ, and Dataset S1 lists them with vouchers matching the BioSamples. TX_442 is
  not on our sheet. The main text calls all nine "from central Texas", contradicted by SI and Dataset S1 (MA_358_H).

## Sample type (DEC4)

All 32 are `wild`. Independent reviewer (Fable) reached the same call for each collection from the inputs.

- **California, Sierra Juarez and Guadalupe Island (24, `paper`).** P1: "All individuals were captured in the field
  using mist nets ... After processing, birds were released unharmed at the site of capture", with Table S1 tying each
  bird to its BioSample. Alternative considered: captive or released birds. Nothing in P1 or the records suggests it.
  The Guadalupe birds are a native island population, not introduced, so no population note.
- **Texas (7, `record`).** Each MCZ Ornithology specimen record names the BioSample (`otherCatalogNumbers`) and gives
  "mist net" at a ranch yard or feeder in Afton, Dickens Co., 26-30 January 2017, adults. Free-living birds at a feeder
  are ordinary wild samples (SPEC 6.1.1).
- **Massachusetts (1, `record`).** MCZ 365358, linked to SAMN41115030, was cage-trapped in "urban forest" at Concord in
  September 2018. Note `introduced population (eastern North America)` from P2 (SI Results on the human-mediated
  introduction to the east; Dataset S1 lineage "east") and the reference BioSample description.

## Provenance: MA_358_H (DEC5, `location_basis = judgement`)

Question: which locality describes SAMN41115030? The BioSample (`lat_lon`, `birth_location`) and P2 Dataset S1 give
42.37511667, -71.0963. The MCZ specimen record linked to this BioSample gives "83 Whits End Road, Concord, MA",
42.47512, -71.39877 (georeferenced from the address). Dataset S1 gives the same 42.3751, -71.0963 point to the two
Massachusetts pangenome birds as well; their specimen records place MCZ 365346 (MA_2) at "197 Tremont Street,
Somerville" (42.37512, -71.0963, exactly the shared point) and MCZ 364307 (MA_1) at Belmont. The shared point is
therefore one bird's capture address reused for all Massachusetts samples. Call: use the specimen-specific record
(USA: Massachusetts, Concord; 42.4751, -71.3988), keep both accounts in `location_notes` and `attention`. Confidence:
high that the shared point is not this bird's site; moderate that the Concord address is the capture point rather
than, say, where the bird was processed, but the record gives the trap method and habitat at that address. Both points
are in eastern Massachusetts; the choice moves the bird about 27 km and changes no type, QC or cohort call.

Other places: California birds keep "USA: California" (no coordinates in record or paper); Sierra Juarez and Guadalupe
take the record place; all 12 Guadalupe BioSamples share one point, kept as the island sampling area (noted in
`location_notes`). Texas BioSample coordinates equal the MCZ GPS; the place is refined to Dickens County, Afton.

## Sample identity: TX_431 and TX_433 (DEC9)

P2 Dataset S1 depth per Gb of sheet run is 0.83-0.91 for six birds but 0.74 for TX_433 and 0.99 for TX_431;
exchanging their two depths would put both at 0.85-0.87. Pipeline depth per Gb is uniform (0.71-0.76). This could be a
transcription exchange in the table, a different depth calculation or a label exchange between the submissions.
Nothing else distinguishes them: both are adult males (BioSample, MCZ records and Z-chromosome depth agree), netted at
the same ranch on 29 and 30 January 2017. Every field used here is the same under either reading, so the sheet
identities stand; the discrepancy is in `attention` for both.

## DNA quality

Screen of all 32 on the primary autosomal panel, with comparison groups by collection and sequencing batch
(`kinship/comparison_groups.tsv`). No damage signal: skewed-heterozygote Ti/Tv 1.57-1.91 with no outlier,
transversion-only heterozygosity changes small (-0.005 to 0.001) for everyone. No sample warrants a concern or a
judgement failure; no regional check was needed because no genetic concern was raised.

- **CAHO1, SAMN39984924 (DEC7): pass with a DNA quality note.** Median genotype depth on chromosomes 20-39 is 1.39
  times that on chromosomes 1-10 (every other bird 0.72-1.11): a genome-wide coverage bias by chromosome class, not one
  region. Consequences: 60,185 genotypes pass the standard filters against 76,616 and 77,219 for CAHO2 and CAHO5 at the
  same mean depth; pipeline F 0.129 (highest on the mainland; CAHO1 is also female by Z depth, which raises pipeline F
  for all females) and raw autosomal F 0.068 fall to filtered F 0.010; GQ-filtered F -0.15 shows low-depth
  homozygotes being removed. Filtered genotypes are ordinary: ab_mid_def 0.048 (mainland range 0.020-0.048), het ratio
  and median KING normal. Why not plain pass: users of unfiltered genotypes would see a spurious heterozygote deficit.
  Why not concern: the remaining 60,000 genotypes look ordinary and no further check would change use. Fable agreed
  (it measured the size gradient as 1.54 using the five largest chromosomes).
- **PRJNA1101522 batch, all 8 (DEC8): pass, observation only.** Allele-balance measures are shifted together and
  tightly: ab_mid_def median 0.095 against 0.033 for PRJNA1077913, both allele-balance tails about doubled, hom_mixed
  nearly 3x, C>T skew fraction 0.34 against 0.26. MA_358_H at 17x shows it too, so it is not depth; P2 used
  transposase-fragmentation libraries on one NovaSeq lane. Predicted consequences are absent: filtered F about 0, het
  ratio 1.00, homozygous-ALT rate and KING rows ordinary. Within the batch, TX_440 is the shallowest (10.6x, fewest
  filtered genotypes of all 32) and TX_426 has the highest private allele-balance outlier share (0.061, from only 18 of
  295 private heterozygotes); neither departs in filtered F or kinship, so neither gets a note. A note on all eight was
  considered and rejected: it would mark a protocol difference as a sample finding. Recorded in `attention` for anyone
  combining batches.

## Kinship (DEC6)

Calibration is within population, because mainland-island pairs (filtered KING -0.17 to -0.44, IBS0 0.036-0.052)
reflect structure, not relatedness. See `kinship/kinship.html`.

- **Guadalupe Island (66 pairs):** filtered KING -0.067 to 0.034 (median -0.019), continuous with no gap; IBS0
  0.0164-0.0204. The highest, GUHO1-GUHO5 (KING 0.034, IBS0 0.0181, 1,464 opposite homozygotes over 80,949 sites), sits
  at the island IBS0 median (0.0184); it holds at dp6, dp10, transversions (0.026-0.038) and on the whole panel (0.031).
  The top eight island pairs are all among GUHO1, GUHO2, GUHO5, GUHO9 and GUHO10, the five least inbred island birds
  (filtered F 0.13-0.22 against 0.24-0.29), which also share a PC2 position towards the Sierra Juarez birds. Fable's
  check: pairs within that five have median KING 0.019, within the other seven -0.009 and across -0.036, while IBS0 is
  0.0180-0.0185 in all three classes. KING-robust is responding to heterozygosity and ancestry, not to shared
  relatives. First degree would need IBS0 well below the island floor; second degree would need KING near 0.09-0.18.
- **Mainland:** California/Baja pairs -0.102 to 0.007 (highest CAHO4-CAHO9), Texas -0.041 to -0.010, between
  collections -0.100 to -0.015.
- No shared identifiers between records; no possible duplicates. All 37 reviewed leads are `unrelated or distant`,
  `cohort_effect none`. Whole-row shifts: none beyond population membership. Sex from Z depth and heterozygosity agrees
  with the eight recorded sexes; it suggests CAHO1, CAHO7, CAHO8 and CAHO11 are female and all 12 Guadalupe birds male
  (not used in any call).

## Default cohort and populations (DEC10)

All 32 birds are wild, pass QC, have no concern, no close relative and filtered F below 0.90; none is the genome
individual (bHaeMex1 is not on the sheet). `derive.py` selects all 32. Coverage: 12 Guadalupe Island, 12 California and
Baja, 7 Texas, 1 Massachusetts. Limitations: the Texas birds come from one ranch in one week and Massachusetts is a
single bird; the California birds have no locality below state.

Populations (POLICY 42): Guadalupe Island (12; PC1, 15% of variance, filtered F and IBS0 set it apart), Western
mainland native range (19; continuous kinship, Texas offset on PC3 at 4% and Sierra Juarez on PC2 treated as a
gradient), Eastern introduced (1; assigned by P2 to the eastern lineage with a separate founding history, although it
does not separate from California in our PCA). Residual island structure is described in `populations.tsv`.

## Independent review

A Fable reviewer, given the inputs and rules but not these answers, independently reached the same calls on sample
type, kinship (no relatives or duplicates), CAHO1 (pass with a DNA quality note) and the PRJNA1101522 batch (observation
only, no per-sample note). It added the within-island KING-by-ancestry comparison quoted above and pointed to facts
already handled (MA coordinates, P1 platform wording, the California collection date 2000-07-01 shared by all ten
birds, GUHO12's "11-0126" ID with a 2017 date). No disagreement.

## Sign-off

- Date 2026-12-21; reviewer v2-b48; baseline commit `d429668` (POLICY rulings up to 55).
- Sources checked: P1 (full text and Table S1 supplement) and P2 (full text, SI Appendix, Dataset S1), both from PMC
  open access; MCZ specimen records via GBIF (D1); ENA run reports (D2); BioProject records (D3); assembly sequence
  report (D4). No paper is missing. Remaining gaps: no locality below state for the ten California birds; P1's
  platform wording (SE50) disagrees with SRA; the TX_431/TX_433 depth exchange in P2 Dataset S1 is unexplained but
  inconsequential.
- Independent check: a Fable reviewer read the inputs and rules without these answers and agreed on sample type,
  kinship, CAHO1 and the PRJNA1101522 batch; no outstanding review need.
- Counts: sequenced 32, QC pass 32, passing wild 32, candidates 32, selected 32 (12 Guadalupe Island, 12 California
  and Baja, 7 Texas, 1 Massachusetts).
- Open decisions: none.
- `validate.py`: 0 errors, 0 warnings. Material notes: one pass with a DNA quality note (CAHO1); one judgement
  provenance (MA_358_H, DEC5).
- Generated `report.html` and `papers.md` inspected: counts, collections, decisions, QC section, figures (map, PCA,
  heterozygosity, relatedness), populations and notes for reanalysis read as intended.
