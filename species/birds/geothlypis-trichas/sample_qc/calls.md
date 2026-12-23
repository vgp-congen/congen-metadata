# Judgement calls: Geothlypis trichas (common yellowthroat)

Fresh review under SPEC 0.2 by v2-b58, 2026-12-22, from the sources only. No earlier search results existed for this
species. The sheet holds 25 BioSamples: the VGP reference individual (PRJNA1320661), 13 pool-seq samples
(PRJNA734331) and 11 individual low-coverage birds of a migration study (PRJNA1424374). Decision IDs refer to
`decisions.tsv`; source keys to `sources.tsv`; reading notes are in `papers_notes.md`.

## Pool-seq: all 13 PRJNA734331 samples (DEC2, DEC3)

**Question.** Are the 13 WGS samples of PRJNA734331 pools?

**2021 ornament pools** SAMN19678190, SAMN19678191, SAMN19678192, SAMN19678193, SAMN19678194, SAMN19678195,
SAMN19678196, SAMN19678197 (NYHIBib, NYHIMask, NYLOBib, NYLOMask, WIHIBib, WIHIMask, WILOBib, WILOMask). Their
BioSamples carry no pool wording, and the draft proposed `no`. P1's data statement deposits "pooled whole-genome"
reads under PRJNA734331, and its SI describes "eight genomic DNA pools for WI and NY yellowthroats", four per
population (large and small mask, large and small bib), each of 35-47 males in equal DNA amounts, "Individuals were
only used in a single pool". Each run's ENA experiment title is "Pool-seq of Geothlypis trichas: adult male DNA", and
these are the only eight 2021 WGS samples in the project (the rest are RNA-seq). The names map one-to-one onto the
design (papers_notes.md gives the depth check). **Call: `pool_seq = yes`, high confidence.**

**2024 regional pools** SAMN43438091 (AZ), SAMN43438092 (FL), SAMN43438094 (NY), SAMN43438095 (WI males),
SAMN43438096 (WI females). Each BioSample title and ENA experiment title is "BAM file with alignment of 36/40/39
pooled ... common yellowthroats". The methods paper (P3) was not obtained, so how DNA was combined is unread, but
the records state 36-40 birds per sample directly. **Call: `pool_seq = yes`, basis record, high confidence.**

All 13 fail QC as pools and are excluded from kinship. Their pipeline F (-0.16 to -0.71) and the pipeline reviewer's
KING proposals among them (relative, and a duplicate of SAMN19678193 with SAMN19678192) come from pooled reads called
as diploid genotypes; the one duplicate proposal is recorded in `pairs.tsv` as two distinct sets of males (P1:
"Individuals were only used in a single pool"), outcome `not needed`.

Sample type of the pools: `wild`. P1's pooled males were "caught with mist-nets on their breeding territories". The
2024 records name a field locality, one collection year and adult blood; the same group sampled free-living birds
at the NY and WI sites (P1), and the FL pool's point is P4's Florida resident population. No source suggests
captivity. Location: NY 2021 pools take P1's NY study-site coordinates; WI 2021 pools keep only the state, because
P1 sampled Wisconsin at two sites (UWM Field Station 2013-14, Eagle 2019) and does not say which birds went into
which pool, while the record names only the field station. The 2024 pools take their own record points.

## SAMN12631222 (bGeoTri1): data type and the QC rule (DEC4)

**Question.** Are the nine sheet runs conventional WGS or 10x linked reads, and does the reviewer fail count?

**Evidence.** Every sheet run (SRR35270266, -268, -269, -270, -286, -301, -310, -312, -313) is an SRA experiment
titled "Geothlypis trichas whole genome sequencing with 10X linked reads" (D4; the ENA run report D1 gives the same
titles), with library names bGeoTri1_10X_1 to _12 and Illumina NovaSeq 6000. That is linked-read wording, not a bare
token or a depth. The design description is only "manufacturer's protocol" and the ENA construction protocol is
empty, so neither adds or removes support; P1 says only "Illumina NovaSeq". No conventional WGS or mate-pair run is on
the sheet. **Call: `WGS: 10x`, basis record, note `10x`, high confidence.**

**Consequence.** REV1 failed it: "abnormal missing by depth" (missingness against depth; "abnormal" qualifies the
missingness, so no separate unspecified problem). REV2 flagged it: "High missingness relative to read depth,
geographic proximity to other samples but not proximate in the PCA space" (missingness against depth, and PCA).
Under the 10x exception (SPEC 6.4, POLICY 11) missingness reasons are disregarded, so REV1's fail is not counted and
REV2's flag counts for PCA only. One counted flag does not meet criterion 3; F_MISS 0.17 and depth 15.2x meet neither
numerical criterion. **`low_quality = no`**, with `qc_problems` "below bar: PCA outlier" and the note `flag: PCA
outlier`. Under plain `WGS` the sample would fail (fail plus flag), so the data type decides QC. The pipeline PCA
that REV2 read was fitted with 13 pool genotypes; in the report PCA, fitted on the 12 individual birds, the reference
sits with the two eastern birds on PC1 and alone on PC3.

The animal is the genome individual (filtered homozygous ALT calls: 19, rate 0.0006), so it is out of the default
cohort whatever its QC (POLICY 38).

## SAMN12631222: DNA quality (DEC5)

**Question.** Are the reference's 10x genotypes usable for ordinary work?

**Observations** (primary panel; eastern peers SAMN55383075 and SAMN55383117; cohort of 12):
- Allele balance: `ab_mid_def` 0.085 (cohort maximum; next 0.057; eastern peers 0.027-0.029) on 444 heterozygotes at
  DP 15 or more; `ab_low_tail` 0.037 and `ab_high_tail` 0.018 (both cohort maxima, about 16 and 8 of 437 sites);
  `shared_ab_out` 0.065 (next 0.038); `private_ab_out` 0.040 (below SAMN55383031's 0.049).
- `ab_shift` 0.037, second to SAMN55383046 (0.046); the shift is broad: top partner excess 0.0034 (the cohort's
  lowest) and gap 0.001, so no single cohort member stands out as a donor.
- Homozygotes: `hom_mixed` 0.0006 (inside the cohort range 0.0002-0.0011), `vis_homref` 0.0035.
- Heterozygosity: filtered F -0.48 and `het_ratio` 1.89 against -0.39/-0.36 and 1.72/1.65 for the eastern peers; the
  transversion-only change in heterozygosity (-0.0016) is like its peers', heterozygote Ti/Tv 1.87 and C>T skew
  fraction 0.36 are inside the cohort range, and private sites (5,790) lie between the two eastern birds.
- Coverage: mean depth 15.2x but median genotype depth 8, raw call rate 0.83 (others 0.96-0.98), F_MISS 0.17 (others
  0.04-0.06), proper pairs 85% (others 94-99%).

**Reading.** A material distortion (mixture, false heterozygotes) would predict excess heterozygosity beyond its
eastern peers, raised other-allele reads at homozygotes, a partner-specific shift or a transition excess; none is
seen beyond a small heterozygosity difference that ancestry (Wisconsin versus Quebec and Florida) can also explain.
The allele-balance excess is modest, rests on few sites at an effective depth of about 8x, and is the kind of
overdispersion linked-read libraries can produce; with one 10x sample the protocol effect cannot be calibrated.
Concern would need a substantial departure plus corroboration; here the corroborating predictions fail. A plain pass
would hide the cohort-highest allele-balance tails and the missingness. **Call: pass with `DNA quality note:`,
moderate confidence.** No regional check was needed, since no concern or failure rests on these genetics.

## SAMN12631222: coordinates (DEC6)

**Question.** Is the record point 43.23 N 88.01 W the collection site?

**Evidence.** P1: "The DNA sample was collected from a female at the WI study site"; P1's Wisconsin sites are the UWM
Field Station, Saukville, "43°23’N,88°01’W; 2013 – 14" and Scuppernong Prairie, Eagle, 42°53’N 88°30’W in 2019. The
record's collection date, 2013-05-26, falls in the field-station years, and its digits 43.23 / 88.01 are the station's
degrees and minutes. Read as decimal degrees the point lies about 17 km south of the station, at no documented study
site. The same lab's 2024 Wisconsin pool records give the station in decimal degrees as 43.383 N 88.017 W.
**Call:** degrees and minutes entered as decimal degrees; corrected to 43.3833, -88.0167, place "USA: Wisconsin,
Saukville (UW-Milwaukee Field Station)", `location_basis = judgement`, high confidence. The alternative (a separate
capture point near Germantown, Wisconsin) has no support. The original is quoted in `location_evidence` and flagged in
`attention`.

## Sample type of the 11 PRJNA1424374 birds and the reference (DEC7)

P4 presents its 202 birds as samples of natural breeding populations at 22 localities ("blood and feather samples
from 22 locations across the breeding range"), and P5 Table S1 lists every sheet ID under its locality with the same
coordinates and migratory phenotype as the record. The IDs are band-style numbers from banding stations. No source
suggests captivity, and no captive population of the species is described in any source read. **`wild`, basis
paper, for all 11.** The reference female came from P1's field study site: **`wild`, basis paper** (a stricter
reading could use `record`, since P1 does not name the BioSample, but P1 states the origin of the reference DNA and
the assembly accession ties it to this BioSample).

## Source papers

**PRJNA1320661** (reference 10x runs): `none found`. The project lists no paper and does not call itself
unpublished. P1 describes the assembly as built by the G10K-VGP and so reuses it; NCBI links P3 only to the sibling
assembly project PRJNA589703, and P3 appeared two years after P1 had used the assembly.

**PRJNA734331, 2021 pools:** P1 by data availability (accession in the data statement, and P1 describes making the
eight pools).

**PRJNA734331, 2024 pools (DEC13, superseding DEC8 only to name the five samples; `sample_match`).** The data statement of the probable source P3 could not be read
(Wiley bot check, closed access). For: the same UWM group submitted the five pooled BAMs on 2024-08-31 and released
them on 2024-09-06, a week before P3 appeared online (2024-09-13); P3's Dryad dataset (published 2024-08-28) holds
`AllPoolseq` VCFs, so P3 analysed pool-seq data; P3's abstract compares Z-chromosome variation in New York versus
Wisconsin and east versus west of the Appalachians, and the submission holds NY and WI male pools, a WI female pool
(as a Z-chromosome study would need), FL and AZ pools of other subspecies, and an outgroup gray-crowned yellowthroat
pool. Against or unknown: P3's methods might describe different pools, and P1's pools are also in P3's Dryad
relations. No other candidate paper was found. **Moderate confidence.** Pools fail regardless; the link affects only
attribution. Reading P3 would settle it (listed as not obtained).

**PRJNA1424374 (DEC9, `sample_match`).** P4's data statement names only Dryad genotypes. For: the BioProject
description summarises P4's study and findings; its five grants are P4's funding; all 11 sheet IDs are in P4 Table S1
with matching localities, coordinates and phenotypes; methods agree (individual Nextera libraries, lanes merged per
bird, mapped to this assembly); the project-wide median yield of 2.87x per bird matches P4's "average coverage of
2.88X". Against: the project holds 234 BioSamples against P4's 202, and ENA labels the Plate2-6 runs HiSeq 1500 where
P4 reports HiSeq4000. The sister paper P6 (same lab, 148 breeding birds, no IDs, Dryad data) may share birds with the
project but its study is not the one the project describes. **High confidence** that P4 generated these 11 birds'
data. The 11 are the project's deepest birds (8-20x pipeline depth against P4's 2.88x average).

## Chromosome panel and sex

`kinship/panel.json`: 32 numbered chromosomes CM019901.1-CM019932.1 as autosomes (`autosomal`), Z = CM019933.1,
W = CM019934.1 (D5; P1 SI agrees), no mitochondrial sequence; unlocalized and unplaced scaffolds left unassigned. All
panel IDs have SNPs in the QC VCF. The Z and W behave as sex-linked: the reference female has Z relative depth 0.63
and Z heterozygote rate 0.03; SAMN55383042 (17N02809) has the same female pattern (Z depth 0.50, het rate 0.03; W
depth 0.80 with 6% missing), and the other ten birds look male (Z depth about 1.0-1.1, het rate 0.07-0.19, W mostly
uncalled). These genotype sexes are provisional and unrecorded (BioSample sex "missing"); no `sex.tsv` was written
and no label was changed.

## Kinship calibration (DEC12; DEC1 superseded only to list the 12 cohort birds in affects)

Cohort: 12 individuals (bGeoTri1 and the 11 PRJNA1424374 birds); the 13 pools are excluded. With pools at 52% of the
joint VCF, ExcessHet was not applied and the depth filter used the cohort's own summed depth (POLICY 45, 55). The GATK
hard filters alone remove 13.4% of sites; KING under `site` and `gatkonly` (both raw genotypes) are nearly identical
(highest -0.0307 and -0.0298), so those caller-wide filters do not drive anything. Raw-genotype settings rank pairs
with the deepest bird first and give lower values, as heterozygote dropout predicts; `filtered` and `strict` agree.

Inspected `kinship.html`, `pairs_stats.tsv` and the whole-panel tables. Filtered KING across all 66 pairs: within
West (36 pairs) median -0.045, maximum 0.0057; within East (3 pairs, including bGeoTri1) -0.037 to -0.025; East-West
(27) median -0.53. Every pair has 354 or more opposite homozygotes at 13,521-58,769 joint sites. The highest pairs
are same-locality pairs (AK 17N01020/17N02642 0.0057; MT 17N02625/17N02626 0.0041, banded on the same day; WY
17N02811/17N02817 0.0000), which is locality structure, not kinship: first- or second-degree relatives would sit near
0.25 or 0.125 with few opposite homozygotes. DP6 and DP10 settings agree (all pairs at most 0.014). The whole panel
gives the same picture (highest 0.0091). The negative median KING of the three eastern birds is the East-West
divergence against nine western partners, not a quality shift. No relationships are present; all 11 draft leads are
`unrelated or distant`. P4 removed six related birds from its 202 without naming them; none of those relationships
is among our 11.

## DNA quality screen of the cohort (DEC5 for the reference)

Allele balance, homozygote mixing, substitution spectra and transversion sensitivity were read for all 12. Eleven
conventional-WGS birds: `ab_shift` -0.002 to 0.046, highest in the shallowest birds (17N02817 at 8.0x, 0.046;
17N02661 at 8.5x, 0.029), as expected when low depth inflates imbalance. 17N02817 (SAMN55383046) also has the
highest `hom_mixed` (0.0011, 15 of 14,214 homozygotes) but a normal `ab_mid_def` (0.030) and a broad shift (top partner
excess 0.017, gap 0.0004); its slightly raised heterozygosity (het_ratio 1.24) is shared with its Wyoming site-mate
17N02811 (1.19), which fits ancestry rather than quality. No concern. No C>T excess among private or skewed
heterozygotes (heterozygote Ti/Tv 1.77-1.99). Heterozygosity differs by ancestry: eastern birds show negative filtered
F because the panel was ascertained in a VCF where 12 of 13 pools are eastern populations; compare F only within East
or West.

## Default cohort (DEC10)

`derive.py`: 12 pass, 13 fail (pools); 11 candidates, 11 selected. bGeoTri1 is excluded as the genome sample. No
`separate` links, no concerns, no flags, no haploid-like birds (filtered F at most 0.26). Composition: nine western
breeding migrants (Alaska 2, Alberta 2, Montana 2, Wyoming 2, southern California 1) and two eastern birds (Quebec
migrant, Florida resident). Limitations: pairs from the same locality are the most similar pairs in the cohort but are
not relatives; the East is represented by two birds of different eastern clusters; no western resident birds.

## Populations (DEC11) and PCA

Report PCA (28,422 sites, 12 fitted, none projected): PC1 (25%) separates the eastern birds, including the Wisconsin
reference, from the western ones; the two Wyoming birds sit slightly toward the East on PC1 and dominate PC4. PC2 and
PC3 each isolate one eastern bird (with three eastern birds there is no within-East structure to read).

`populations.tsv`: **West** (nine birds) and **East** (two P4 birds plus the reference). P4's primary division is
between eastern and western clades of polyphyletic origin, and both our KING distribution and PC1 reproduce it. P4
assigns the nine and the two directly by Region; the reference is added by extrapolation (Wisconsin lies in the range
of the eastern subspecies G. t. trichas per P3's abstract, and it groups with the eastern birds genetically). Finer
groups (P4's western residents, eastern Midwest versus southeastern residents) are not split: our sample has one bird
per eastern cluster and no western residents.

## Independent review

A separate reviewer (Fable), given the sources and rules but not these calls, read four questions: pool-seq for all
13 (yes, high confidence; noted that the five 2024 pools rest on records because P3 was unread); data type of the
reference (`WGS: 10x`, record; REV1 not counted, REV2 counted for PCA only, so `low_quality = no`); its DNA quality
(first from pipeline QC files alone, then with the allele-balance tables: pass with a DNA quality note, moderate
confidence, noting that someone weighting four cohort-highest allele-balance measures could argue for concern, with no
practical difference since the animal is out of the default cohort); and sample type (`wild`, paper, for all 12, with
`record` as a possible stricter basis for the reference). No disagreement with these calls. Its first pass lacked the
diagnostic tables because the lead had not yet copied them; the second pass used them.

## Gaps

- P3 (Dunn et al. 2024, Molecular Ecology) not obtained: would confirm the source of the five 2024 pools and how they
  were built. Dryad READMEs for D7 and D8 not obtained (HTTP 401).
- PRJNA1320661 has no identified paper.
- Genotype sexes are provisional; sheet BioSamples of PRJNA1424374 record no sex.

## Sign-off

- Date: 2026-12-22. Reviewer: v2-b58 (lead), fresh review under SPEC 0.2 against baseline commit `d429668`, POLICY
  rulings 1-55.
- Sources checked: P1 and P2 (Sly et al. 2022 PNAS, full text and SI), P4 and P5 (Zamudio-Beltrán et al. 2024
  Evolution Letters, full text and Table S1), P6 (Bobowski et al. 2025 Scientific Reports, read and rejected); P3
  (Dunn et al. 2024 Molecular Ecology) abstract only. ENA run reports for all three BioProjects (D1-D3), SRA experiment
  packages for the reference runs (D4), assembly reports (D5), BioProject records (D6), Dryad metadata (D7, D8).
- Remaining gaps: P3 not obtained (would confirm the source of the five 2024 pools; listed as not obtained); no paper
  for PRJNA1320661; Dryad READMEs not obtained (HTTP 401); genotype sexes provisional.
- Independent check: Fable reviewer on pool-seq (13 samples), the reference's data type and QC counting, its DNA
  quality and the sample types; it agreed on all four (details above). No outstanding review need beyond a human
  reading of P3 if wanted.
- Counts: sequenced 25; QC pass 12 (13 pools fail); passing wild 12; candidates 11 (bGeoTri1 withheld as the genome
  sample); selected 11 (nine West, two East).
- Open decisions: none.
- Validation: `python3 src/validate.py geothlypis-trichas` 0 errors, 0 warnings. No material warnings.
- Report: `report.html` and `papers.md` rebuilt and inspected (usable count 11 traced from 25 sequenced, collections,
  decisions, QC failures and flags, map, PCA, heterozygosity and QC figures, populations, notes for reanalysis, sample
  rows).
