# Catharus ustulatus: calls

Fresh review under SPEC 0.2 by v2-b41, 2026-12-21. 50 sheet samples in 7 BioProjects. Source keys are in
`sources.tsv`; reading notes and row matches are in `papers_notes.md`.

## Sources and attribution

Every BioProject has a data statement or BioProject link except the VGP reference data (PRJNA1008127, none found).
Update 2026-12-23: the P10 article, P2 supplement and P4 Table S1 were filed (DEC16-DEC18); see the Sign-off line.

- **PRJNA1024534 (DEC12, superseded by DEC16).** P4's data statement names the project and its BioProject
  description is the P4 abstract, so P4 is the source. P4 Table S1 (filed 2026-12-23) lists all 17 sheet birds under
  PRJNA1024534, including the unbanded Washington birds bird_Y and bird_Z_plus, with release coordinates that agree
  with the records. The earlier doubt that some Washington birds were added for P6 is resolved. The attribution does
  not affect any sample call.
- **PRJNA979932.** The high-coverage parental birds are described by P8's methods, but P8's own reads are RNA-seq
  in PRJNA960838 (D2). These WGS reads were released in PRJNA979932, which P3 names, and P3 sd03 lists all 22 sheet
  birds.
- **PRJNA1130443 (DEC13, superseded by DEC18).** The HiSeq run of specimen 72718 matches the P12/P11 yield
  (2.781 Gb). The published P10 (filed 2026-12-23) names PRJNA1130443 in its data statement and explains the NovaSeq
  X run (15.9 Gb, 85% of the sample's bases): P10 resequenced one male per species from the central boreal region
  "using leftover sequencing libraries" on a NovaSeq X, and Extended Data Table 2 lists 72718 at 9.93x. Both runs are
  P10's, of one specimen and library, now on one `bioprojects.tsv` row. The genetics show no sign of two animals.

## Pools and data types

- **SAMN03353677-SAMN03353680 (DEC1)** are pools of 10 males each, per P1's methods. They fail as pools. Two
  oddities are recorded in `attention` and change nothing:
  - The coastal pools SAMN03353677 and SAMN03353678 each carry an extra run (SRR1813059, SRR1813075) with identical
    read and base counts but different checksums.
  - The coastal pool totals in P1 Table S1 match none of their runs.
  The pipeline may have mixed the two coastal pools; PLINK KING between them is 0.371.
- **SAMN04998769 and SAMN04998770 (DEC2)** are each a whole GBS lane of the 190-bird hybrid-zone study (P2). The
  BioSample records age and sex as "pooled". As the pipeline ran them, each sample combines many genomes, so both are
  `non-WGS: RAD/GBS` and `pool_seq = yes`. They also fail on depth and missingness.
  - Reading them as pools brings pools to 6 of the 50 VCF samples (12%). This switches off INFO/ExcessHet and uses
    summed FORMAT/DP for the site depth filter (POLICY 45, 55).
  - The four true pools alone would be 8%. The lanes have about 1x depth and 96% missingness, so they hardly
    contribute to the joint INFO statistics either way. See `proposals.md`.
- **SAMN03353681 (DEC3)** is `WGS: mate pair`. Both sheet runs are P1's 2-kb and 4-kb mate-pair libraries, matched
  by name and by exact read count. Its fragment-library run is not on the sheet.
- **SAMN12618602 (DEC4)** is `WGS: 10x`. Both experiment titles say "10X linked reads" (D3, D4).

## Sample type and provenance

- **All 50 samples are `wild`.**
  - Pools, the genome bird, Texas A&M adults and juveniles: P1, P3, P4, P6 and P7 describe capture with mist nets
    and song playback, followed by sampling and release.
  - The VGP bird: "a female caught in Kamloops".
  - Museum specimens: P9 and P12.
  No source mentions captive birds except the P8 juveniles, none of which are on the sheet.
- **SAMN21302709** is a January specimen from Costa Rica, on the non-breeding range. `location_notes` says its
  breeding population is unknown.
- **Locations, DEC10.** The PRJNA1024534 records "Canada: Washington" and "Canada: Alaska" put US states under
  Canada. The coordinates lie in Washington and Alaska, P6 lists each bird in that population, and P3 places Cle Elum
  and Hyder in the USA. The country is corrected to USA and the record coordinates are kept (basis `paper`).
  BF24H02 has no record locality and takes its P6 coordinates.
- **Locations, DEC11, superseded by DEC17.** The PRJNA979932 juveniles and LF09K01 have no record locality. DEC11
  gave the juveniles only "Canada: British Columbia" and LF09K01 no place. P4 Table S1 (filed 2026-12-23) gives each
  bird's release site and coordinates: the 10 juveniles at Pemberton and LF09K01 at Hope (49.38, -121.41). Birds
  were caught, tagged and released at the site, as for the PRJNA1024534 juveniles, whose records already give
  Pemberton. The juveniles' natal sites remain unknown (caught in August-September).
- **SAMN35616344 (KF01K01)** has three accounts of where it was caught:
  - P1 and P6: Vancouver / Pacific Spirit, used here.
  - P14: Kamloops. The same P14 row calls the bird coastal C. u. ustulatus and its genome is coastal on PC1, so the
    Kamloops entry looks like a copying error from the adjacent row (KF15K01, Kamloops). It is recorded in
    `attention`.

## DNA quality: high-depth Texas A&M birds (DEC7, DEC8, DEC9)

**Question.** Are the current genotypes of the 11 high-depth PRJNA979932 birds (Nextera DNA Flex, 17.7-29.4x) usable
for ordinary population genomics? Comparison peers are the same batch, split by subspecies group:
- coastal: KE29K01, KF01K01, KF04K01, KF08K03, KF09K01;
- inland: KF14K01, KF14K02, KF15K02, KF16K01.

**Observation.** A graded signature runs through this batch:
- Other-allele reads at homozygous calls rise steadily with cohort allele frequency across all 20 frequency bins,
  not in one bin (`hom_bins.tsv`).
- A second heterozygote mode appears at 5-14% and 85-94% ALT (`het_hist.tsv`).

| Bird | c_hom | vis_homref | hets at 10-15% ALT | filtered F (group) | het_ratio (group) | median KING | proper pairs |
|---|---|---|---|---|---|---|---|
| KF08K03 SAMN35616346 | 0.029 | 2.1% | 5.4% | 0.057 (coastal 0.17-0.27) | 1.07 (coastal 0.84-0.91) | -0.030 | 81.85% |
| KF16K01 SAMN35616351 | 0.031 | 2.2% | 4.9% | -0.105 (inland -0.02-0.03) | 1.24 (inland 1.09-1.14) | -0.032 | 84.89% |
| KF14K01 SAMN35616348 | 0.017 | 1.1% | 3.7% | -0.019 (in range) | 1.12 (in range) | -0.027 | 96.32% |
| KF09K01 SAMN35616347 | 0.016 | 0.9% | 2.5% | 0.174 (in range) | 0.91 (in range) | -0.106 | 96.58% |
| LF09K01 SAMN35616355 | 0.016 | 0.9% | 1.0% | 0.123 | 0.96 | -0.082 | 94.54% |
| clean: KF14K02, KF15K02 | 0.001 | 0.2-0.3% | 0.6-0.8% | -0.01, 0.03 | 1.14, 1.09 | -0.07 | 95.11%, 98.11% |

**Checks.**
- *Breadth.* The share of heterozygotes outside 35-64% ALT is raised on every well-supported autosome in KF08K03,
  KF16K01 and KF14K01: 0.38-0.52 against a peer median of 0.29-0.39 on each of chromosomes 1-18. So the signal is not
  regional. The whole-panel values agree: c_hom 0.029, 0.030 and 0.017.
- *Admixture.* Admixture would raise heterozygosity but would not produce low-allele-balance modes or
  frequency-dependent reads at homozygotes.
  - KF08K03's AIMs heterozygosity is 0.09 and its coastal ancestry 0.95 (P6), so admixture cannot explain its excess
    heterozygotes.
  - KF16K01's AIMs heterozygosity is 0.27 (P6), so part of its excess heterozygosity may be real.
  - KE29K01 (AIMs heterozygosity 0.26) has none of the artefact signals.
- *Depth.* All are 18-29x, and the clean peers are as deep. Paralogs or mapping would be site-specific, not
  sample-specific scaling with cohort frequency.
- *Donor.* Directed allele-balance shifts are broad, with small excess and gaps, so no sampled bird stands out as a
  donor.
- *Correlation.* F, het_ratio, median KING and heterozygote concordance follow from the same heterozygote calls.
  The allele-balance tails, ab_shift and skew are one histogram. The homozygote-read measures are a
  semi-independent view, and the proper-pair rate is independent of genotypes.
- *Sex.* All 11 birds are male, so there is no hemizygous-Z test.

The pattern fits a few percent of DNA from another thrush, but the cause is not established and no `mixed DNA`
wording is used.

**Calls.**
- **KF08K03 (SAMN35616346), fail by judgement (DEC7).** About 20% excess heterozygotes survive the standard GQ,
  depth and 0.2-0.8 allele-balance filters. With no admixture to explain them, the distortion carries into
  heterozygosity, F and kinship (median KING highest in the cohort). Published wording: `widespread allele-balance
  distortion with excess heterozygotes`.
- **KF16K01 (SAMN35616351), pass with concern (DEC8).** The read-level signals are as strong as KF08K03's, but its
  excess heterozygosity is only about 10% above inland peers and partly compatible with its admixture. Whether the
  filtered genotypes are materially distorted is not established.
- **KF14K01 (SAMN35616348), pass with concern (DEC8).** The same signature, weaker. Its heterozygote count is
  ordinary, but its kinship row is the cohort's highest (median KING -0.027) and support is thin: median genotype
  depth 10 at 29x mean, filtered call rate 0.23.
- For both concerns the next check is a read-based contamination estimate on the BAMs, or mitochondrial minor
  haplotypes. A clear estimate of a few percent would make KF16K01 a failure. A clean estimate would clear KF14K01.
- **KF09K01 (SAMN35616347) and LF09K01 (SAMN35616355), pass with a DNA quality note (DEC9).** Only the homozygote
  read slope is raised, and for KF09K01 a small low-allele-balance mode. Filtered heterozygosity, F and kinship rows
  match their peers, and LF09K01's allele balance is the cohort's cleanest.
- **Other members of the batch pass.** KF04K01 (c_hom 0.010) and LF11K02 (0.008) are intermediate, with ordinary
  heterozygote and kinship rows.

**Independent review (Fable, given the evidence and the rules first, not these calls):**
- KF08K03: fail by judgement (moderate-high confidence). Same as this review.
- KF16K01: "fail by judgement, at minimum pass with concern". This review takes the lower end: a residual genotype
  distortion is not established once its admixture (AIMs heterozygosity 0.27) is allowed for. The disagreement is
  one of degree. Both readings keep KF16K01 out of the default cohort and the PCA fit.
- KF14K01: pass with concern. Same.
- KF09K01 and LF09K01: notes. Same.

## Coverage of the Texas A&M libraries

The 11 high-depth PRJNA979932 birds (17.67–29.35×) vary widely in coverage. Across the 94,789
autosomal QC sites, missingness on chromosomes 20–40 ranges from 2.9% to 61.0% among these birds.
In the later KF01K01 library it rises from 32.3% on chromosomes 1–5 to 61.0% on 20–40. The earlier
mate-pair data from the same bird show 13.4% and 11.9%, respectively. These are uncalled genotypes
divided by QC sites in each chromosome group, summed across sites before taking the ratio
(`kinship/chromosome_stats.tsv`). The assembly has no numbered chromosome 19.

The contrast within KF01K01 supports a library effect. Local GC dependence remains untested.
Microchromosomes can be poorly represented even at high mean depth. Missingness flags alone do
not meet criterion 3. The site depth filter removes 31.7% of sites (`kinship/filters.md`).

## Kinship (DEC5)

- Calibration: `kinship/kinship.html`, `pairs_stats.tsv`. 44 diagnostic samples (pools and GBS lanes excluded),
  946 pairs, autosomal primary panel of 39 chromosomes. Filtered KING median -0.076, 99th percentile 0.032.
- The only pair standing apart is SAMN03353681 / SAMN35616344 (0.4865). The next is KF14K01 / KF16K01 at 0.0604.
  Then come pairs involving the artefact birds (KF08K03 with JF05K04 0.054, with SAMN03353681 0.049, with KF09K01
  0.043), which are their raised rows, not relatives.
- No first- or second-degree relative is supported anywhere. This includes the three Pemberton hatch-year birds caught on 27-28 August
  2022, DH27H05, DH28H05 and DH28H09 (filtered KING -0.047 to -0.009, 77-110 opposite homozygotes in 5,000-7,600
  joint sites).
- Coastal-inland structure pushes between-group KING down to about -0.2. Coastal birds have higher filtered F than
  inland birds in the joint cohort.
- Shifted rows are KF08K03, KF16K01 and KF14K01 (median KING -0.027 to -0.032 against -0.05 to -0.18 for others).
- Low-coverage juveniles (3-11x) have 6,000-28,000 filtered calls each, so distant relationships among them are not
  resolvable. First-degree pairs would still show (KING above 0.2 with few opposite homozygotes), and none do.
- Z and sex check: recorded females (VGP bird and four P7 females) have Z heterozygosity 0.02 and relative depth
  0.6, against 0.08 and 1.13 in males, so the Z assignment and the recorded sexes agree. The four Washington birds
  of unknown sex behave as males.
- **KF14K01 / KF16K01: unrelated or distant.** Heterozygote concordance 0.29 and discordance 0.72 are at background.
  Each scores only 0.02-0.03 with the clean Kamloops bird KF14K02, and the strict setting gives 0.033. Two raised
  rows add up to the observed value. A third-degree link cannot be excluded. Fable read it the same way.

## Identity: SAMN03353681 and SAMN35616344 (DEC19 supersedes DEC6)

**Question.** Are the 2015 draft-genome bird (SAMN03353681, mate-pair libraries) and PRJNA979932 KF01K01
(SAMN35616344) one animal?

**Evidence.**
- Records: P1 gives the genome bird's band ID as KF01K01 (Vancouver, 1 June 2011). The sheet libraries are named
  KF01K011MP2K and KF01K012MP4k. SAMN35616344 is isolate KF01K01, a coastal parental adult at Pacific Spirit (P6;
  P3 sd03). Both are male.
- Genetics: filtered KING 0.4865, 0 opposite homozygotes in 10,634 joint sites, heterozygote concordance 0.98,
  discordance 0.031. The cohort median discordance is about 0.76, and the next pair's KING is 0.060.
- Depth sensitivity: stable at DP 6 (0.482), DP 10 (0.491), strict (0.489) and transversions only (0.485).
- Parent and offspring could not share 98% of heterozygotes with 3% discordance.
- SAMN35616344's private-site count is the cohort's lowest (63), as expected when its copy is in the cohort.
- Raw PLINK KING is 0.332. At 1,921 of the 2,142 discordant raw genotypes, one or both copies
  have depth below eight. The filtered copies agree at 10,581 of 10,634 sites (99.50%). The
  discordance statistic above uses sites with at least one non-reference genotype as its denominator.

**Representative (DEC19).** Tim selected SAMN03353681 over SAMN35616344 under the SPEC 7.4
exception for broader usable coverage. DEC6 had selected the higher mean depth. Both records
represent KF01K01. SAMN35616344 fails as a duplicate only.

| Measure | SAMN03353681, mate-pair | SAMN35616344, later WGS |
|---|---:|---:|
| Mean depth | 12.70× | 17.67× |
| Standard filtered autosomal calls | 34,972 | 20,001 |
| Strict filtered calls | 9,282 | 6,993 |
| Standard calls where ≥16 other default birds also pass | 14,771 | 14,379 |
| Standard calls where ≥24 other default birds also pass | 5,580 | 5,879 |

The mate-pair data give more filtered calls on 33 of 39 autosomes and more joint calls with 24
of the 32 other default birds. The advantage largely disappears at high cohort call rates. For the
peer counts, apply the standard kinship filters and count the other 32 birds at each autosomal
QC site, excluding both copies of KF01K01. Compare the two copies on the same sites.

As a dropout check, select standard filtered heterozygotes with GQ ≥40 and 35–65% alternate reads.
Of 2,957 such mate-pair calls, 527 face a raw WGS homozygote, 505 with WGS depth below eight.
Of 1,031 such WGS calls, 63 face a raw mate-pair homozygote, 55 with mate-pair depth below eight.
The asymmetry is consistent with low-depth dropout. Neither copy is a truth set.

## Default cohort (DEC14)

- 36 samples pass QC, all wild. Of these, 33 are candidates. Left out:
  - the reference bird SAMN12618602 (POLICY 38);
  - the two DNA quality concerns.
- No `separate` links remain among candidates, so all 33 are selected.
- The set mixes three kinds of bird, which analysts should split by population:
  - six allopatric parental Texas A&M adults (four coastal, two inland);
  - two boreal museum specimens (Minnesota, Maine);
  - 24 hybrid-zone birds;
  - one Costa Rica wintering bird.
- Hybrid-zone birds stay in with a `hybrid zone` note. Their admixture is between subspecies groups of one species,
  which POLICY 28 treats as descriptive only.
- No extended family is visible.

## Populations (DEC15)

Three populations:
- **Coastal subspecies group:** P1/P3 coastal sites plus the Costa Rica bird, by its PC1 position.
- **Inland subspecies group:** P1/P3 inland sites, the VGP Kamloops bird, and the Minnesota and Maine museum birds,
  by PC1 position and breeding-season boreal origin.
- **Coast Mountains hybrid zone (admixed):** defined by sampling in P3, P4 and P6, spread along PC1.

PC1 (9.0% of variance in the report PCA, 15,201 sites, 34 fitted including the reference) is the coastal-inland axis. PC2 to PC4 (3.2–3.4%
each) mostly separate single low-coverage birds. The hybrid-zone population is not a genetic cluster; use per-bird
ancestry (P6, P7) for analyses. The GBS lanes are unassigned.

The default cohort includes five coastal, four inland and 24 hybrid-zone birds. For 23 of those
24 birds (all except LF09K01), PC1 correlates with published coastal ancestry at r = 0.992.
Use P7 MOESM6, Figure 2b/d source data for 18 matching birds, then P6 SWTH_trait_data for five
additional matches. These estimates use overlapping sequencing data. The comparison checks the
interpretation of PC1.

## Missing or unobtained material

- P2 per-bird lane assignment: the supplement (filed 2026-12-23) says only that all 195 birds "were run in two
  lanes". It confirms DEC2 (each lane is many barcoded birds). No call depends on the split.
- The P10 article, P2 supplement and P4 Table S1, listed here before, were filed on 2026-12-23.

## Sign-off

- **Date and reviewer:** 2026-12-21, v2-b41. Fresh review under SPEC 0.2, baseline commit `d429668`, POLICY rulings
  up to 55.
- **Sources checked:**
  - Papers: P1-P9 and P11-P14, read from the archive. P1, P2 and P4 are copies supplied or deposited earlier.
  - Records: BioSamples, BioProjects and runs.tsv from congen-metadata; ENA run and md5 reports (D1, D2, D6); SRA
    experiment records (D3, D4); the NCBI assembly sequence report (D5); Europe PMC searches for bCatUst1 and
    PRJNA1008127.
  - Remaining gaps: the P10 article text; the P2 supplement (GBS methods); P4 Table S1 (birds in PRJNA1024534); any
    source for run SRR32479977. None changes a sample call.
- **Independent check:** a Fable reviewer, given the evidence and rules first, read the DNA quality calls, the KF01K01
  identity and the KF14K01 / KF16K01 pair.
  - It agreed on KF08K03 (fail), KF14K01 (concern), KF09K01 and LF09K01 (notes), the same-genome call and the pair.
  - For KF16K01 it read "fail by judgement, at minimum pass with concern"; this review chose concern (see DNA
    quality).
  - Outstanding review need: a read-based contamination estimate for KF16K01 and KF14K01.
- **Counts:** 50 sequenced; 36 pass QC; 36 passing wild; 33 candidates; 33 selected.
  - Failures: 4 pools; 2 GBS lanes; 6 below 5x depth; 1 duplicate (SAMN35616344 of SAMN03353681); 1 DNA quality
    failure by judgement (SAMN35616346).
  - Withheld from candidacy: the VGP reference bird and 2 DNA quality concerns.
- **Open decisions:** none.
- **Validation:** `validate.py` gives 0 errors and 0 warnings.
- **Material notes:** several Texas A&M libraries under-cover microchromosomes (GC dependence untested), and Washington and
  Alaska record countries were corrected.
- **Report:** `report.html` and `papers.md` were generated and inspected. I checked the usable count trail
  (50 → 44 → 36 → 36 → 33 → 33), collection rows, QC failures and flags, figure captions, populations and
  reanalysis notes.
- Updated: new papers (P2, P4, P10), 2026-12-23, f-30: P10 published article names PRJNA1130443 and its Extended Data Table 2 explains NovaSeq X run SRR32479977 as the high-coverage genome of specimen 72718, so both runs are P10 (DEC18 supersedes DEC13); P4 Table S1 confirms all 17 PRJNA1024534 sheet birds (DEC16 supersedes DEC12) and gives release sites and coordinates for the 10 PRJNA979932 radio juveniles (Pemberton) and LF09K01 (Hope) (DEC17 supersedes DEC11; location only); P2 supplement confirms DEC2 (195 birds in two GBS lanes), no change. No QC, identity or relationship call changed and no consequential change was made, so no independent reviewer was needed or run; counts unchanged (50 sequenced; 36 pass QC; 36 passing wild; 33 candidates; 33 selected); open decisions none; validate 0 errors, 0 warnings.

- Human review, 2026-12-27. DEC19 reverses the duplicate representative choice in DEC6. Identity, population memberships, DNA quality decisions and cohort size are unchanged. PCA recomputed.
