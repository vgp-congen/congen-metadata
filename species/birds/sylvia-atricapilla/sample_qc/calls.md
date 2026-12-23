# Sylvia atricapilla: judgement calls

Fresh review by v2-b5, 2026-12-21, under SPEC 0.2 with POLICY rulings to 55. Decision IDs refer to `decisions.tsv`.

## Sources and attribution

- Six sheet BioProjects, five with a source paper. PRJNA616371 (P1, Delmore 2020 eLife), PRJEB65115 (P2, Delmore 2023 Evol Lett) and
  PRJNA545868 (P9, B10K) link by data statement. PRJEB66075 is linked to P3 (Ishigohoka 2024 Evolution) through the author version P4,
  because P3 was not obtained. PRJNA579268 is linked to P6 (Sigeman 2020 Biol Lett) through the BioProject publication link (DEC16); P6's
  main text was not obtained, only its supplementary methods P7. PRJNA607895 (Copenhagen, Danish mitogenome references) has no paper found.
- Sample matching: all 110 PRJNA616371 isolates equal P1 Table S4 bird IDs, with matching ecotypes; the 79 PRJEB65115 names equal P2 Table S1
  ids; the 69 PRJEB66075 names equal the P4 Supplementary table 1 IDs without a Delmore 2020 ID. No per-sample sequencing volumes are
  published, so the volume check (POLICY 9) was not possible.
- **Missing papers**: P3 (published Evolution version; P4 read instead) and P6 (Biology Letters main text and Supplementary Tables 1-5).

## Data type

- PRJEB65115 (all 79): `WGS: 10x` by paper (DEC3). P2: "10X Chromium libraries were constructed and sequenced". Reviewer het-F flags on these
  samples are not counted (10x exception); every 10x sample still passes the numerical criteria.
- **SAMN12253985** (B10K OUT-0013): three mate-pair libraries (2, 5, 10 kb; 188.5 Gb) and one 180-bp shotgun library (57.1 Gb). Mate pairs are
  77% of sheet bases, so `WGS: mate pair` by judgement (POLICY 11, DEC4). The alternative `WGS` default is defensible; the choice has no QC
  effect because the sample fails as a duplicate (DEC6). Independent reviewer: same call, moderate confidence.
- **SAMN14333314** (PRJNA607895): SRA says LibrarySelection PCR, and the project aimed at mitogenomes, but the run covers the nuclear genome
  (5.34x mean, 0.98 Gb covered, 86,430 raw-called QC SNPs). A mitochondrial amplicon library could not do that, so `WGS` by judgement
  (DEC5). How sure: high that it is shotgun data; the library protocol itself is undocumented.

## Sample type

- PRJNA616371, PRJEB65115, PRJEB66075 and PRJNA545868: `wild` by paper. Birds were blood-sampled from named wild populations, on breeding or
  wintering grounds or on passage. Nothing read suggests captivity, hand-rearing or common-garden birds.
- **SAMN14083235, SAMN14083236** (Lund): `wild (possible)` (DEC10). For wild: adult blood samples from Sweden with ring-number isolates.
  Against: the sampling methods (P6) were not read, and a research holding cannot be excluded. The independent reviewer agreed. P6 Methods
  would settle it.
- **SAMN14333314** (ZMUC137674): first drafted `wild (possible)`. The independent reviewer read the record (named collector, 2008, countryside
  point in Zealand) as a collecting event of a free-living bird, and noted that captive origin is implausible for this species. Changed to
  `wild`, basis record (DEC11). How sure: moderate. No catalogue entry was found [D4].

## Biological provenance

- **PRJEB65115 capture points (DEC15).** The records carry a summer and a winter point. For summer-deployed birds the summer point has two
  decimals and lies in the deployment region (Austria or Netherlands), while the winter point is on a 0.25-degree grid in North Africa or
  southern Europe. That grid is the signature of a geolocator estimate. For winter-deployed UK birds the pattern is reversed. P2 says the birds were
  mist-netted on breeding or wintering grounds and fitted with geolocators. The capture point is therefore used, and tracking positions are
  left out (SPEC 6.5). This is a judgement on field meaning. How sure: high.
  - Summer-deployed, summer point used: SAMEA114268080, SAMEA114268087, SAMEA114268091, SAMEA114268092, SAMEA114268093, SAMEA114268094, SAMEA114268095, SAMEA114268096, SAMEA114268097, SAMEA114268098, SAMEA114268099, SAMEA114268100, SAMEA114268101, SAMEA114268102, SAMEA114268103, SAMEA114268104, SAMEA114268110, SAMEA114268111, SAMEA114268112, SAMEA114268113, SAMEA114268114, SAMEA114268115, SAMEA114268116, SAMEA114268117, SAMEA114268118, SAMEA114268119, SAMEA114268120, SAMEA114268121, SAMEA114268122, SAMEA114268123, SAMEA114268124, SAMEA114268125, SAMEA114268126, SAMEA114268127, SAMEA114268128, SAMEA114268129, SAMEA114268130, SAMEA114268131, SAMEA114268132, SAMEA114268133, SAMEA114268134, SAMEA114268135, SAMEA114268136, SAMEA114268137, SAMEA114268138, SAMEA114268139, SAMEA114268140, SAMEA114268141, SAMEA114268142, SAMEA114268143, SAMEA114268144, SAMEA114268145, SAMEA114268146, SAMEA114268147, SAMEA114268148, SAMEA114268149, SAMEA114268150, SAMEA114268151, SAMEA114268152, SAMEA114268153, SAMEA114268156.
  - Winter-deployed in the UK, winter point used; the summer (breeding) estimate is described in `location_notes`: SAMEA114268081, SAMEA114268082, SAMEA114268083, SAMEA114268084, SAMEA114268085, SAMEA114268086, SAMEA114268088, SAMEA114268089, SAMEA114268090, SAMEA114268105, SAMEA114268106, SAMEA114268107, SAMEA114268108, SAMEA114268109, SAMEA114268154, SAMEA114268155, SAMEA114268157, SAMEA114268158.
- **Freiburg longitudes (DEC12).** In P1 Table S4 the Mooswald rows have "1982-07-01" in the longitude column. That is how spreadsheet
  software stores "7.82". P9 gives the same study population as 48.02 N, 7.82 E, so the point 48.03, 7.82 is restored by judgement for:
  SAMN14488499, SAMN14488500, SAMN14488501, SAMN14488502, SAMN14488503, SAMN14488510, SAMN14488511, SAMN14488512, SAMN14488513, SAMN14488514, SAMN14488515, SAMN14488516, SAMN14488517, SAMN14488518, SAMN14488519, SAMN14488520, SAMN14488521, SAMN14488522, SAMN14488523. SAMN12253985 (the same bird as SAMN14488516) takes P9's point directly.
- **France, not Belgium (DEC13).** Table S4 and the records give "Belgium" for nine birds. The gazetteer [D5] places Foret de Mormal and
  Saint-Waast in Nord, France, and Meaurain and Angre in Hainaut, Belgium. The country label covers the whole study area, which straddles the
  border. The specific locality is taken as the better evidence, so these birds are recorded as France: SAMN14488530, SAMN14488531, SAMN14488532, SAMN14488533, SAMN14488534, SAMN14488535. The two Belgian-site birds
  keep Belgium. How sure: moderate-high. All four sites lie within about 20 km of each other, so the population is the same either way.
- **Points left out (DEC14).** No point is given in these cases, and the locality is kept:
  - CAVE13: Fogo, but the point is the Santiago point.
  - Brean and Plymouth: both rows carry the same point, which lies in south Wales.
  - 8201 (Kefermarkt): the point is near Vienna.
  - Krankesjön: the point is 35 km south.
  - Åkersberga: the latitude is one degree off.
  - Radolfzell: the latitude does not fit, and the longitude is a date.
  - Belgian sites and Leksand: the longitude is a date and cannot be decoded unambiguously.
- Wintering (UK, Ireland, DU07 in January) and autumn-passage (Sweden) birds are placed where they were caught (sampled in situ). A note says
  that their breeding origin is unknown. Crete birds were caught in mid-September and are noted as such; their tight PCA cluster supports
  a resident population.

## Identity

- **SAMN12253985 × SAMN14488516 (DEC6).** P9 gives the Illumina source of OUT-0013 as specimen "C1E2764 (9130)", and the SAMN12253985 run
  names start "9130-". SAMN14488516 is isolate 9130, the Freiburg Mooswald bird of P1, whose Methods say the reference-genome birds are among
  its 110. The genetics agree: KING 0.497, 1 opposite homozygote in 88,980 sites, discordance 0.007. Same animal, records `match`.
  SAMN14488516 is kept: higher depth (112.2x against 80.7x) and a standard library. Independent reviewer: same call, high confidence.
- **No genome individual on the sheet.** The mapped assembly comes from SAMN12369542, a Tarifa female. No sheet BioSample derives from it, P1
  and P4 do not include it, and no sample has the near-zero filtered homozygous-ALT rate of the reference individual (minimum 0.052, in a
  mixed sample).

## DNA quality (POLICY 23)

Comparisons are made within protocol, because the 10x libraries differ as a batch. Group medians come from `kinship/samples_stats.tsv`
and `kinship/comparison_groups.tsv`.

- **10x batch effect.** Against standard PRJNA616371 libraries from the same continental-migrant population, the 10x libraries have:
  - about 20% more heterozygous calls after filtering (filtered heterozygote rate about 0.187 against 0.157);
  - filtered F about -0.09 against +0.06;
  - F_MISS about 0.18 against 0.06;
  - proper-pair rates of 69-84% against 93-97%;
  - a raised allele-balance shift (median 0.030 against 0.009);
  - KING about 0.047 among themselves.

  This is a protocol or mapping effect: the same population on standard libraries does not show it, and every chromosome shows it. It is
  not an individual failure. Each passing 10x sample therefore carries a DNA quality note saying to compare heterozygosity and kinship
  within protocol: SAMEA114268080, SAMEA114268081, SAMEA114268084, SAMEA114268085, SAMEA114268086, SAMEA114268087, SAMEA114268088, SAMEA114268089, SAMEA114268090, SAMEA114268091, SAMEA114268092, SAMEA114268093, SAMEA114268094, SAMEA114268095, SAMEA114268096, SAMEA114268097, SAMEA114268098, SAMEA114268100, SAMEA114268101, SAMEA114268102, SAMEA114268103, SAMEA114268104, SAMEA114268105, SAMEA114268106, SAMEA114268107, SAMEA114268108, SAMEA114268109, SAMEA114268112, SAMEA114268113, SAMEA114268115, SAMEA114268116, SAMEA114268117, SAMEA114268118, SAMEA114268119, SAMEA114268120, SAMEA114268121, SAMEA114268122, SAMEA114268123, SAMEA114268124, SAMEA114268125, SAMEA114268126, SAMEA114268127, SAMEA114268128, SAMEA114268129, SAMEA114268130, SAMEA114268131, SAMEA114268132, SAMEA114268133, SAMEA114268134, SAMEA114268135, SAMEA114268136, SAMEA114268137, SAMEA114268138, SAMEA114268139, SAMEA114268140, SAMEA114268141, SAMEA114268142, SAMEA114268143, SAMEA114268144, SAMEA114268145, SAMEA114268146, SAMEA114268147, SAMEA114268148, SAMEA114268149, SAMEA114268150, SAMEA114268151, SAMEA114268152, SAMEA114268153, SAMEA114268154, SAMEA114268155, SAMEA114268156, SAMEA114268157, SAMEA114268158. Whether a batch like this should stay in the default cohort is put to the coordinator in `proposals.md`.
- **Fail by judgement (DEC2): SAMEA114268111 (T012708), SAMEA114268110 (T012706), SAMEA114268082 (AAF1645) and SAMN14488473 (UCM081).**

  | Sample | het_ratio to peers | filtered F | ab_shift (group median) | low AB tail | c_hom |
  |---|---|---|---|---|---|
  | T012708 | 1.45 | -0.58 | 0.223 (0.030) | 0.20 | 0.022 |
  | T012706 | 1.18 | -0.29 | 0.143 | 0.16 | 0.031 |
  | AAF1645 | 1.16 | -0.27 | 0.131 | 0.13 | 0.028 |
  | UCM081 | 1.36 | -0.26 | 0.134 (0.009) | 0.08 | 0.005 (0.0012) |

  - All four lie 15-34 MAD from their protocol group.
  - Regional check: per-chromosome heterozygote ratios to peers are raised on nearly every autosome (medians 1.25-1.63), so no region
    explains it.
  - Their KING is raised with almost every partner, a whole-row shift. Among themselves it is 0.15-0.19, an artefact of shared spurious
    heterozygotes: UCM081 comes from another project and another country.
  - Prediction: if the signal is a second bird's DNA, the excess heterozygotes should be allele-imbalanced (they are), homozygotes should show
    more other-allele reads (c_hom 3-5x peers), and one partner should look like the second source. A second source appears for three of
    the four:
    - T012708 has only 11 opposite homozygotes in 59,465 sites with T012741 (SAMEA114268117). T012741 is itself ordinary, and 7,967 of
      its 8,656 heterozygotes are also heterozygous in T012708. This fits a near-even mixture containing T012741 DNA.
    - T012706's directed shift toward T012721 (SAMEA114268112) is 0.015 against a median of 0.143, and that pair has its lowest IBS0 among the unmixed partners.
    - AAF1645's shift toward AAF1613 (SAMEA114268081), caught at the same Cornish site, is 0.049 against 0.131, also with its lowest IBS0 among the unmixed partners. The checks are reproduced by `investigations/mixed_dna_checks.py`.
  - UCM081 has no such partner, so the second source would be unsampled. Its cause is left unnamed in `qc_problems`, as the independent
    reviewer advised.
  - Alternatives considered: admixture or hybrid ancestry would give balanced heterozygotes, not a low allele-balance tail. The 10x protocol
    effect is removed by the within-10x comparison.
  - Why failure rather than concern: 16-45% extra heterozygous calls are spread genome-wide, so heterozygosity, kinship and PCA from these
    genotypes would be wrong. Ordinary use is already shown to be unreliable, whatever the exact mechanism.
  - Independent reviewer: fail for all four (high), with mixed DNA supported for T012708 (high), T012706 and AAF1645 (moderate), and not
    named for UCM081.
- **Milder 10x outliers, pass with notes: SAMEA114268083 (AAF1694), SAMEA114268099 (BG21138), SAMEA114268114 (T012725).**
  - ab_shift 0.047-0.052, het_ratio 1.03-1.05, c_hom 2-2.6x the 10x median, and KING with other 10x libraries 0.052-0.058 against 0.047.
  - This is about the 95th percentile of the 10x batch, with no regional signal.
  - A 3-5% heterozygote excess is not a material risk, and standard filters remove most allele-imbalanced calls. Low-level carryover is
    possible: the reviewer noted that AAF1613 is AAF1694's lowest-shift partner.
  - The independent reviewer agreed: pass with notes.
- **Island birds with high F.**
  - SAMEA114383928 (A270590, F 0.37) and SAMEA114383926 (A257358, F 0.25): the heterozygote deficit is patchy across chromosomes (ratios to
    Azores peers from near 0 to about 1.1). That is the pattern of long runs of homozygosity (real inbreeding), so pass with a note.
  - SAMEA114383929 (A270592, F 0.23 against about 0.14 in peers; 0.24 at DP of at least 10): the deficit is uniform across chromosomes
    (0.70-1.17), with overdispersed allele balance and F_MISS 0.094 against about 0.055.
    - First drafted as a pass with concern.
    - The independent reviewer argued for a note: a uniform deficit is ambiguous between heterozygote dropout and older, diffuse
      inbreeding, and the overdispersion is not specific (it is also high in MADE73, which has normal F).
    - SPEC 6.4 reserves the middle category for a credible risk to use, not for an unknown mechanism, so it was changed to pass with notes
      (DEC9).
    - Checking duplicate marking across its two NextSeq runs would settle it.
  - SAMEA114383958 and SAMEA114383959 (Madeira, about 6x) and SAMEA114383924 (Azores, 8.9x): uniform heterozygote dropout at low depth, so
    pass with notes. SAMN14333314 (5.3x skim) has ordinary filtered F but few genotypes, so it gets a note.
- **Other notes (DEC9).**
  - SAMEA114383950 (MADE73): overdispersed allele balance with normal heterozygosity.
  - SAMEA114383960, SAMEA114383961, SAMEA114383962 and SAMN14488546: uneven coverage, with median genotype depth about half the mean;
    filtered genotypes are ordinary.
  - SAMN14488556 to SAMN14488560 (Swedish long-distance migrants caught on passage): filtered F 0.13-0.19, raised by filtering at low,
    uneven depth, with a modest allele-balance shift. Their PCA positions are ordinary, so pass with notes.
- Damage screen (`substitutions.tsv`, `samples_stats.tsv`): C>T skew fractions are high only in the four mixed samples (0.49-0.66, imbalance of every class) and in shallow samples. The Danish skim (0.46) matches the shallow Madeira birds (about 0.35). Skewed Ti/Tv is raised only in the Danish skim (2.42 against 2.05, from 189 transitions and 78 transversions), which carries little weight. The Swedish migrants have lower skewed Ti/Tv (1.3-1.4), the opposite of a damage signal. Transversion-only KING and heterozygosity track the filtered values for the relationship pairs (see `pairs.tsv`). No damage concern.

## Kinship calibration (DEC1)

The filtered KING-IBS0 figure (`kinship/kinship.html`) and `pairs_stats.tsv` cover 34,191 pairs.

- Backgrounds: unrelated birds from the same population have filtered KING of about -0.02 (continental and island populations) and k0
  near 1. Pairs between populations are lower, down to -0.09 between islands and continent.
- Among 10x libraries the background is about +0.047, a protocol effect from shared spurious heterozygotes. 10x pairs are read against
  that background.
- Whole-row shifts:
  - Raised: the four mixed samples (median KING 0.013-0.027 across all partners).
  - Depressed: shallow or inbred birds (SAMEA114383958, SAMEA114383959, SAMEA114383924, SAMEA114383928, SAMEA114383926; median KING -0.21
    to -0.43). For these, relationships were read from opposite homozygotes (k0), which keep power. None has a partner with k0 below 0.8
    apart from the mixed samples, which have few opposite homozygotes with everyone. So no first-degree relative is missed, and no
    insufficient-kinship flag is needed.
- Classes:

  | Relationship | KING above background | k0 |
  |---|---|---|
  | Likely first-degree | 0.22-0.30 | 0.02-0.35 |
  | Supported second-degree | 0.15-0.16 | 0.34-0.43 |
  | Second or third degree | 0.07-0.10 | 0.56-0.77 |

  Values are stable at dp6, dp10 and transversions.
- Pairs (DEC7, DEC8):
  - Close relative (separate):
    - UCM004 × UCM003 (SAMEA114383961, SAMN14488548), full siblings;
    - UCM123 × UCM114 (SAMN14488495, SAMN14488498), parent and offspring (21 opposite homozygotes);
    - UCM007 × UCM009 (SAMN14488545, SAMN14488549);
    - G05 × G06 (SAMEA114383948, SAMEA114383949);
    - UCM067 × UCM084 (SAMN14488468, SAMN14488475), moderate: KING 0.20 favours first degree, while k0 0.35 is intermediate.
  - Recorded (no separation):
    - G02 × O065108 (SAMEA114383945, SAMEA114383953): uncertain. KING 0.154 leans second degree; k0 0.34 leans first degree. Both are
      deep, and values are identical at dp6 and dp10. Recorded because KING, the primary estimate, is 1 SD above second degree and over 2 SD
      below full siblings. This is the pair most open to dispute; separating it would cost one Georgian bird.
    - UCM006 × UCM001.
    - A251010 × A251015.
    - UCM002 × UCM001 (low: uneven coverage).
    - G04 × O065109 (low).
  - The independent reviewer made the same calls for the seven pairs it was asked about.
- **SAMEA114268111 × SAMEA114268117** (T012708 × T012741): uncertain, judgement. T012708 is a mixture that likely contains T012741 DNA, or
  is a relative of T012741 mixed with another bird. No cohort action is needed because T012708 fails.
- Families: the Austrian Bruck/Leitha birds have two first-degree pairs, one second-degree and one third-degree tie, but no
  over-sampled family. Georgia has one sibling pair and two weaker ties. No reviewed exclusion was needed.
- Sex: Z behaves as expected. Females show half depth and near-zero Z heterozygosity. In PRJEB65115 the record codes 1 and 0 match male and
  female, a provisional reading from the genotypes (the code is not defined in P2). No numbered chromosome shows a sex difference in depth
  or heterozygosity, so the Sylvioidea neo-Z segment lies within the Z scaffold and the 33-autosome primary panel stands.

## Default cohort

There are 252 of 257 candidates. The five set aside are the lower-priority member of each first-degree pair, chosen by the derivation.

- Candidates exclude the 4 judgement failures and the duplicate copy SAMN12253985. No sample has a DNA quality concern.
- No sample reaches filtered F 0.90, so no selection.tsv is needed.
- All eight populations are represented. The set is pruned for close relatives, and recorded weaker ties remain.
- 10x libraries make up 76 of the set. Users combining them with standard libraries should allow for the protocol effect.

## Populations (DEC17)

There are eight populations: continental migrants (173, including the 10x birds, Georgia, Lund, the Danish bird and B10K), continental
residents (23), Azores (13), Cape Verde (11), Canary Islands (La Palma, 10), Madeira (13), Mallorca (10) and Crete (9).

- The basis is P1's three-cluster structure, P4's population labels and the report PCA.
- PC1 separates the Azores and Cape Verde, PC2 separates Mallorca, and PC3-PC4 separate Crete and the continental residents.
- Canary and Madeira overlap on PC1-PC4. They are kept separate as distinct published archipelago populations, and the overlap is noted as a
  limitation.
- The continental gradient (Georgia at one end, short-distance SW Spain toward the residents) is treated as within-group structure.

## Independent check

A Fable reviewer read the kinship tables, records and papers, without seeing these answers, on questions 1-7: the four failures, the mild
10x outliers, the high-F Azores birds, the duplicate, seven pairs, the B10K data type and three sample types. Its readings are given above.

- It agreed on all calls except two.
- A270592: concern became a note.
- SAMN14333314: wild (possible) became wild.
- It also advised not naming a cause for UCM081, which was adopted.

## Sign-off

- **Date, reviewer, baseline:** 2026-12-21, v2-b5. Fresh review under SPEC 0.2, POLICY rulings 1-55, baseline commit d429668.
- **Sources checked:** P1, P2, P4 (author version of P3), P5 (reuse), P7 (P6 supplementary methods), P8, P9, P10 and P11 (rejected),
  ENA run reports [D1], BioProject XML [D2], the RefSeq sequence report [D3], a GBIF specimen search [D4] and gazetteer lookups [D5].
- **Gaps:**
  - P3, the published Evolution version, was not obtained; the bioRxiv v4 author version was read.
  - P6 (Biology Letters main text and Supplementary Tables 1-5) was not obtained. It would settle how the two Lund birds were obtained.
  - No paper was found for PRJNA607895.
  - The Dryad phenotype data for P2 (401) were not obtained; they are not needed for any call.
- **Independent check:** Fable reviewer on the four judgement failures, the mild 10x outliers, the Azores high-F birds, the duplicate, seven
  relationship pairs, the B10K data type and three sample types.
  - It agreed on all except A270592 (concern became note) and SAMN14333314 (wild (possible) became wild); both changes were adopted.
  - It advised not naming a cause for UCM081, which was adopted.
  - No outstanding review need. G02 × O065108 is the call most open to dispute.
- **Counts:** sequenced 262; QC pass 257 (5 fail: 4 by judgement for allele-balance distortion, 1 duplicate copy); passing wild 257;
  candidates 257; selected 252.
- **Open decisions:** none.
- **Validation:** `validate.py` 0 errors, 0 warnings.
- **Material notes:**
  - 93 samples carry DNA quality notes, 76 of them for the 10x batch effect (proposal 1).
  - 104 location fields are judgement: 79 capture points, 19 restored Freiburg longitudes and 6 country corrections.
- **Report:** I inspected the generated report (`report.html`, `papers.md`): counts, collections, decisions, QC flags, the PCA (252 fitted,
  5 projected) and populations.
