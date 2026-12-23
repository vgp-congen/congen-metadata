# Calls: Zonotrichia albicollis (white-throated sparrow)

Fresh review under SPEC 0.2 by v2-b15, 2026-12-21. Decisions are in `decisions.tsv` (DEC1-DEC15); sources in
`sources.tsv`; reading notes in `papers_notes.md`. Independent review: one Fable reviewer read the evidence and rules
for the consequential calls before seeing my answers (section "Independent review").

## Overview

146 sheet samples from five BioProjects: PRJNA818012 (P1, 63 deep WGS birds from Maine, Atlanta and Chicago),
PRJNA643514 (P2, 12 Maine females, seven of them the same reads as P1 birds), PRJNA283149 (P3, one 24-bird pool and
three Chicago birds), PRJNA341682 (P5, the super-white Bird 1128, re-sequenced in P1) and PRJNA1130443 (P6, 66
low-coverage museum and blood samples from the boreal breeding range). Every bird is wild. 69 fail: 60 low-coverage
libraries below 5x, one pool and eight redundant copies of a genome. 77 pass; one has a DNA quality concern; 76 form the
default cohort.

## Chromosome panel (DEC2)

The mapped assembly GCA_047830755.1 (bZonAlb1.hap1, female reference SAMN46390924) has chromosomes 1-40, W and Z; the
QC VCF uses the RefSeq names NC_133819.1-NC_133860.1 (map from D4). Z (NC_133860.1 and unlocalized NW_027428339.1) and
W (NC_133859.1) are sex-linked and analysed separately.

Two autosomes carry the large inversion polymorphisms known in this species (P3 for ZAL2/ZAL2m; P1 Supplementary
file 1 types every P1 bird for ZAL2 and ZAL3; P10 Dataset S1 finds two ~100 Mb putative inversions in P6's data):

- Chromosome 3 (NC_133821.1) is ZAL2. Raw heterozygous fraction 0.487 in the 59 white-morph records vs 0.065 in 18
  tan-morph records and 0.021 in the two super-white (ZAL2m/ZAL2m) records; every other autosome differs by less than
  0.015 between morphs. White birds share the non-recombining ZAL2m haplotype.
- Chromosome 2 (NC_133820.1) is ZAL3. In a first run with it in the primary panel, its raw het rate was 0.222 in 16
  birds P1 types 3a/3 vs 0.093 in 50 typed 3a/3a, and filtered KING had median 0.056 among 3a/3 pairs (n = 120)
  against -0.011 among 3a/3a pairs (n = 1225), an artefact large enough to make every pair of 3a/3 birds look related.

Both chromosomes (and the unplaced scaffolds, whose linkage is unknown) are left unassigned, so they appear only in
`kinship/whole/`. After exclusion the median filtered KING is -0.013 for 3a/3-3a/3 pairs, -0.013 for 3a/3-3a/3a and
-0.012 for 3a/3a-3a/3a, and -0.013, -0.011 and -0.009 for white-white, tan-white and tan-tan pairs: the artefact is
gone. 80,775 QC SNPs remain on 40 primary sequences. Limitation: three small (<0.5 Mb) putative inversions remain in
the primary panel. The whole panel shows the expected inflation (deep-pair filtered KING 99th percentile 0.058, top
non-duplicate 0.068, against 0.005 and 0.011 on the primary panel); no relationship appears on one panel only apart
from that general shift.

The pipeline's reviewer flag `qc:het_f<-0.1` on 25 birds (accepted by REV1 only, so never counted) follows the same
biology: those birds are 3a/3 or white-morph heterozygotes on chromosomes the pipeline F includes. Their filtered F on
the primary panel is ordinary (qc_evidence of each).

## Kinship calibration (DEC1, DEC9)

Primary filtered KING and IBS0 (`kinship/kinship.html`, `pairs_stats.tsv`). Among pairs of the 61 samples at 20x or
more (3,228 pairs with more than 20,000 joint filtered sites), filtered KING has median -0.012 and 99th percentile
0.005; outside the eight same-genome pairs the maximum is 0.0109 (SAMN15417024 with SAMN26814193, 64,244 sites, IBS0
0.0108, ordinary). A first-degree pair would show KING near 0.25 with IBS0 near zero; nothing comes close, under the
`dp6_gq20` and `dp10_gq20` settings as well. Median KING per bird is -0.023 to -0.006 with no whole-row shift except a
mild upward shift for SAMN26814193 (DNA quality, below). P2 independently reported its 12 birds as unrelated (maximum
kinship 0.00277). No records document parentage among the sequenced birds; P9's list of Maine social pairs (e.g. 23712
with WSF 13-04) concerns mates, not relatives.

Shared identifiers checked: the four P2 nestlings named N1-C10-01, N1-C10-08, N1-C10-10 and N1-C10-19 (SAMN15417023,
SAMN15417024, SAMN15417030, SAMN15417031) and N3-C10-19 (SAMN15417025) share name parts that might suggest one nest, but
P2 used one nestling per nest and their pairwise filtered KING is -0.015 to 0.000 on about 63,000 sites (rows added to
`pairs.tsv`).

Low coverage. The 60 PRJNA1130443 libraries below 5x keep 0-6,208 filtered genotypes (deep samples about 67,000); 13
have none and therefore no scorable partner (SAMN42204082, SAMN42204083, SAMN42204084, SAMN42204085, SAMN42204087,
SAMN42204088, SAMN42204089, SAMN42204090, SAMN42204277, SAMN42231343, SAMN42231344, SAMN42231345, SAMN42231349). The
others have finite KING, but joint filtered sites with the other low-coverage birds of their own localities number
from about 20 to a few hundred, and the extreme leads among them (filtered KING 0.5 for SAMN42204094 with SAMN42204278
and for SAMN42204278 with SAMN42204280, on 20-25 sites with one or two heterozygotes; specimens from Michigan, New York
and Alberta) are noise. Close relatives among these birds cannot be assessed, so all 60 carry
`flag: insufficient kinship information` (DEC9): SAMN42204066, SAMN42204067, SAMN42204068, SAMN42204069, SAMN42204070,
SAMN42204071, SAMN42204072, SAMN42204073, SAMN42204074, SAMN42204075, SAMN42204076, SAMN42204077, SAMN42204078,
SAMN42204079, SAMN42204080, SAMN42204081, SAMN42204082, SAMN42204083, SAMN42204084, SAMN42204085, SAMN42204086,
SAMN42204087, SAMN42204088, SAMN42204089, SAMN42204090, SAMN42204091, SAMN42204092, SAMN42204093, SAMN42204094,
SAMN42204095, SAMN42204096, SAMN42204097, SAMN42204277, SAMN42204278, SAMN42204279, SAMN42204280, SAMN42204281,
SAMN42204282, SAMN42204283, SAMN42204284, SAMN42204285, SAMN42204286, SAMN42204287, SAMN42204288, SAMN42231342,
SAMN42231343, SAMN42231344, SAMN42231345, SAMN42231347, SAMN42231348, SAMN42231349, SAMN42231506, SAMN42231507,
SAMN42231508, SAMN42231509, SAMN42231511, SAMN42231512, SAMN42231513, SAMN42231514, SAMN42231516. All 60 fail QC on
depth anyway, so the flag changes no selection. The five passing 5-7x libraries (SAMN42231341, SAMN42231346,
SAMN42231510, SAMN42231515, SAMN42231517) keep 11,038-20,802 filtered genotypes; with deep birds they share 10,000-20,000
joint sites and with each other 2,300-5,400 (KING -0.09 to -0.03, IBS0 about 0.013-0.016), enough to exclude a
first-degree tie but not weaker ones; low depth biases their KING downward. The three passing Mine Madeleine (Quebec)
blood samples, SAMN42231510, SAMN42231515 and SAMN42231517, are not close relatives of each other. All 371 draft leads
other than the same-genome pairs involve at least one failing low-coverage library and are recorded as unrelated or
distant with low or moderate confidence.

## Identity (DEC3, DEC4)

Seven P2 adult females were deposited twice: SAMN15417026 / SAMN26814234 (23614-WSF / 23614), SAMN15417027 /
SAMN26814211 (WSF-13-02 / 13-02-WSF), SAMN15417028 / SAMN26814213, SAMN15417029 / SAMN26814221, SAMN15417032 /
SAMN26814212, SAMN15417033 / SAMN26814216 and SAMN15417034 / SAMN26814218. Each pair has identical run bases and
`qc_report.tsv` total_reads, the same field ID with its tokens reordered, the same sex, and filtered KING 0.5000 with no
opposite homozygote or discordant genotype on 58,034-67,759 sites: one bird, one set of reads. P2 generated the reads
(liver DNA, P2 2.2); P1 resubmitted them under PRJNA818012 without saying so. Records compatible: the only differences
are token order and tissue, the PRJNA643514 records giving the WGBS tissue (hypothalamus) of a BioSample shared across
P2's assays. Which copy to keep: mean depth is identical and F_MISS differs only at the 6th-7th decimal, a joint-calling
difference on identical reads that I treat as a tie; record scores tie (sex only); so the lower accession, P2's original
deposition, is kept in all seven pairs (SAMN15417026, SAMN15417027, SAMN15417028, SAMN15417029, SAMN15417032,
SAMN15417033, SAMN15417034). Taken literally, the 7th-decimal F_MISS would keep a mixture of copies from the two
projects; the pairs.tsv evidence states the exception for each pair. Confidence high.

Bird 1128: SAMN05726874 (P5, 36 Gb HiSeq 2500) and SAMN26857749 (P1, 145 Gb HiSeq X) are two libraries of one bird. P1
says its reads are "from the same individual" as P5's super-white female, and the names share the bird number; filtered
KING 0.4981, no opposite homozygote on 66,373 sites, discordance 0.005. Records match; keep SAMN26857749 (66.22x
against 25.23x). Confidence high.

Before calling identity I asked what else should hold if these were close relatives instead: a parent-offspring or
sibling pair would have tens of thousands of discordant genotypes (deep unrelated pairs show discordance about 0.74).
The duplicates show zero (seven) or 0.005 (Bird 1128, consistent with independent libraries).

## Pool-seq (DEC5)

SAMN03604158 (Tan Morph, SRR2012823): the BioSample says "Pooled whole genome resequencing of 24 tan-morph
white-throated sparrows", P3 describes pooled resequencing of 24 tan males, and its data statement lists SRR2012823
under pooled resequencing. pool_seq = yes; fails; excluded from kinship (`kinship/excluded.tsv`). Its pipeline F of
-0.70 is the pool. The three other P3 samples are individuals (P3 "three individual white morph birds"; one BioSample
and run each).

## Rule QC (DEC7)

60 PRJNA1130443 libraries fail criterion 2 (mean depth 1.33-4.23x; SAMN42204089 also fails criterion 1, F_MISS 0.64).
REV1 also failed six higher-depth libraries of that project by hand with the reason "Very few samples in this
bioproject had depth >5x" (SAMN42204289, SAMN42231341, SAMN42231346, SAMN42231510, SAMN42231515, SAMN42231517). The
reason concerns the project rather than a problem of the sample, which SPEC 6.4 lists as not counted, and the parser
reads it that way; I made no correction. SAMN42231510 and SAMN42231517 also carry accepted `qc:called_depth<5` flags
from both reviewers (called depth 4.99 and 4.93), two counted flags but no counted fail, so criterion 3 is not met.
These six pass the rule.

## DNA quality (DEC6, DEC8)

Screen. I compared every bird with its depth group (`kinship/comparison_groups.tsv`: 61 at 20x or more, 19 at
8-20x, 65 below 8x) and, for P1 birds, its sequencing batch (P1 Supplementary file 1). Damage: among deep birds
heterozygote Ti/Tv is 1.87-2.13, skewed Ti/Tv 1.72-2.34, C>T skew fraction 0.08-0.24, and transversion-only
heterozygosity differs from filtered by -0.006 to 0.002; no bird stands out. The three 8-11x P3 Chicago birds
(postmortem brain) have C>T skew fractions of 0.33-0.38 against 0.26-0.31 in 12-18x birds, with ordinary Ti/Tv
(2.01-2.07); this follows their lower depth and does not reach a note. Two deep birds have mildly raised c_hom
(SAMN26814181 0.0035, SAMN26814189 0.0026, median 0.0015) with no other indicator; no note.

SAMN26814193 (1108, 25x, Atlanta, batch Emory_3rd): pass with concern. Prediction for a low-level admixture of another
white-throated sparrow's DNA: reads of the other allele at homozygous calls should be common and rise with that
allele's population frequency; heterozygote allele balance should have heavy tails; called genotypes should change
little at this depth; the signal should be genome-wide. Observed: c_hom 0.0124 (other deep birds median 0.0015,
maximum 0.0035; about 40 scaled MADs), the other-allele fraction rising across all 20 frequency bins from 0.0004 to
0.020 (1,036 homozygous sites with other reads against a peer median of 277), vis_homref 0.0122 (others at most
0.0061), hom_mixed 0.00042 (others at most 0.00017), ab_shift 0.038 (others at most 0.021), ab_low_tail 0.032 and
ab_high_tail 0.0166 (others at most 0.020 and 0.0059), shared_ab_out 0.048 (others at most 0.025), each the maximum of
the 61 deep birds and of its 15-bird batch. The skewed-heterozygote share is above the batch median on every
chromosome with adequate heterozygotes and the batch maximum on 11 (`chromosome_stats.tsv`), so no region explains
it. Genotype-level measures are near ordinary: filtered F 0.015, het rate equal to the batch median, het_ratio 1.012,
Ti/Tv 2.02, no private C>T excess; median KING -0.006 is the batch maximum (median -0.014), filtered hom-ALT rate and
call rate the batch minimum. Alternatives: a batch effect (rejected: the other 14 Emory_3rd birds are ordinary); a
region (rejected above); damage (rejected: ordinary spectrum); low depth (rejected: 25x). The read-level evidence
corroborates itself across two kinds of observation (homozygous and heterozygous calls) and is far outside the peer
range, but the effect on called genotypes is small and its size unknown, so neither failure (no demonstrated material
distortion) nor a plain pass fits. Next check: a read-level contamination estimate on the BAM (for example
allele-fraction or VerifyBamID-style estimation) against batch peers; a low estimate would let the bird be used with a
note. The independent reviewer preferred pass with a DNA quality note at moderate confidence and judged concern
defensible; I keep concern because further investigation could change the bird's use and the cohort loses only one
of 77. Not a targeted GenomeArk check: a pass with concern can stand without it (SPEC 3.1).

The five passing 5-7x libraries (SAMN42231341, SAMN42231346, SAMN42231510, SAMN42231515, SAMN42231517): pass with
a DNA quality note. They keep a sixth to a third of the deep birds' filtered genotypes and two of them (244776 and 248166)
have filtered F 0.075 and 0.088, above the deep range (at most 0.053; the five span -0.018 to 0.088), the expected heterozygote dropout at this
depth. Their allele-balance tails rest on fewer than a hundred heterozygotes at DP 15 or more and are uninformative;
c_hom and other-allele reads are unremarkable for their depth group. They remain candidates (DEC8).

## Sample type (DEC10)

All wild, basis paper. Maine birds were mist-netted at the Argyle breeding site (P1, P2). Atlanta birds were captured
on fall migration (P1); Bird 1128 (SAMN05726874, SAMN26857749) was mist-netted as a migrating hatch-year female on the
Emory campus and then held for experiments (P13), still wild-born. Chicago birds died in building strikes on
migration (P1, P12). The five P2 nestlings were taken from wild nests (P2; POLICY 30 covers young collected from the
wild). The P3 pool is of free-living tan males from P3's long-term field population (P3 presents the pools as
population samples; its methods supplement P4 was not obtained). PRJNA1130443 birds were collected in the breeding
season as museum vouchers or blood samples (P8, P7 by accession). No source suggests captive breeding, which none of
these studies describes for this species. The independent reviewer reached the same types and bases for every group.

## Provenance (DEC11, DEC12)

The P3 individuals SAMN03609997, SAMN03609998 and SAMN03609999: BioSample "USA: Chicago" and P12 (specimens 10-083,
10-092 and 10-093 killed at McCormick Place in spring 2010, brain tissue, Field Museum) against P1's "NY". The P12 match
rests on identical field IDs, white morph, male sex, brain tissue, place and the shared laboratory (C. N. Balakrishnan),
and P3 itself says the three came from a different population than the pool. P1 reused the data and appears to have
assigned the field population of the pool. Location "USA: Illinois, Chicago", basis record, no coordinates; the conflict
is in location_notes and attention. Independent reviewer agreed. These, like the Atlanta and P1 Chicago birds, are
migrants: the place is where they were sampled, not their breeding origin.

The five P2 nestlings SAMN15417023, SAMN15417024, SAMN15417025, SAMN15417030 and SAMN15417031: no locality in the record.
P2 gives "our field site near Argyle, Maine" for its adults and cites P14 for nestling collection; P14's nestlings were
offspring of the free-living Argyle adults, and nests exist only in the breeding range. Location "USA: Maine, near
Argyle", basis judgement, no coordinates; moderate confidence; P2's own tables do not name nests or years. Independent
reviewer agreed.

Other provenance: P1 birds take P1's site per accession (ME "USA: Maine, near Argyle"; GA "USA: Georgia, Atlanta"; IL
"USA: Illinois, Chicago"), basis paper. PRJNA1130443 birds take the BioSample `geo_loc_name` place and coordinates,
which agree with P7 Dataset S1 except the 12 Mine Madeleine (Quebec) blood samples, where P7 gives longitude -65.99
and the record -66.01 (about 1.5 km); the record is kept and the difference flagged in attention. The Mount Mansfield
place is normalized (bracketed elevation and trailing period removed). The P3 pool has no supported locality.

## Recorded sex (DEC14)

Z and W coverage (`chromosome_stats.tsv`, relative to the primary-panel median) separates the sexes cleanly: recorded
females have Z about 0.47-0.54 and W about 0.41-0.50; recorded males Z 0.90-1.04 and W 0.05-0.15 with most W calls
missing. Six deep birds disagree with both their BioSample and P1 Supplementary file 1: SAMN26814188 (10-345),
SAMN26814189 (1021), SAMN26814201 (1219), SAMN26814203 (1234) and SAMN26814204 (1238) are recorded male but look
female (Z 0.48-0.55, W 0.44-0.50); SAMN26814217 (13-05-WSF, "white-striped female") is recorded female but looks male (Z
1.00, W 0.08, 72% of W calls missing). A sex anomaly alone cannot establish a sexing error or a sample swap, and I
change nothing; any swap would lie within the same field collection (the GA birds share Atlanta, 10-345 is a Chicago
strike, 13-05-WSF a Maine female whose recorded mate is male 23608, not sequenced here), whose provenance and type all
candidates share. No kinship link ties any of them to another sampled bird. Flagged in attention for a human to check
against the original sexing records. Found first by the independent reviewer for three of the birds.

## BioProjects (DEC13)

PRJNA818012 -> P1, PRJNA643514 -> P2, PRJNA283149 -> P3, PRJNA341682 -> P5, all by data statement. The seven reused
P2 runs inside PRJNA818012 stay on P1's row (P1 deposited them and claims them); P2 is named in the justification.
PRJNA1130443 is split by run: 66 low-coverage runs -> P6 (BioProject link to its preprint P8; P7 lists every BioSample
with matching bases); SRR32479967, the 29.4 Gb NovaSeq X run of SAMN42204289, comes from a separate submission of one
high-coverage bird per species, is not counted in P7, and no paper was found (`none found`). This does not affect the
bird's QC: both runs are whole-genome libraries of the same specimen. Not obtained: P6 article text (paywalled; preprint
and supplements read) and P4 (P3 Supplemental Information).

## Default cohort (DEC15)

Sequenced 146; individual WGS of this species 145 (one pool); passing QC 77; wild 77; candidates 76 (SAMN26814193
withheld for its DNA quality concern); selected 76. No close relatives or uncertain pairs remain after the eight
same-genome pairs are resolved, so `separate` links remove nothing beyond the failed copies and no `selection.tsv` is
needed. The set holds 33 Maine birds (21 from P1 and the 12 P2 birds, including five nestlings and the seven adults kept
from PRJNA643514), 24 Atlanta birds including Bird 1128, 13 Chicago birds (10 P1, 3 P3) and six breeding-season museum
or blood samples (Alberta, Michigan, Minnesota, Quebec x3). Pruned for close relatives; no relationships were found at all.

## Populations

One population, "Eastern North America (single population)", for all 145 individual samples (the pool is not
assigned). In the report PCA (76 fitted birds, 19,399 sites) the first four axes explain 1.62%, 1.58%, 1.56% and 1.53%:
a flat spectrum. Maine breeding birds, Atlanta and Chicago migrants and the P3 Chicago birds overlap (group means
within 0.035 of zero on PC1-PC2); each axis is pulled by a single 5-7x library (SAMN42231341 on PC1, SAMN42231517 on
PC2, SAMN42231346 on PC3, SAMN42231510 on PC4), a low-coverage genotype-error pattern rather than ancestry, since those
birds' PCA call counts are normal but their hard calls carry dropout. P8 reports weaker spatial structure in migratory
boreal species and its PCA for this species explains 3.34% and 1.55% (P7 Fig. S22). Membership of the failing
low-coverage birds rests on P8's sampling across the breeding range, not on our genetics. The migrants' breeding
origins are unknown. Not split: no evidence of independent demographic histories, and the inversion polymorphisms
segregate within one interbreeding population.

## Independent review

Fable reviewer, read-only, given the rules and evidence files and asked five questions before seeing my answers:

- Q1 SAMN26814193: pass with a DNA quality note at moderate confidence; "pass with concern is defensible". Same
  observations as mine (genome-wide, all allele-depth measures the maximum of the deep group and the batch, no damage,
  small genotype-level effects). Disagreement recorded: I keep concern (DNA quality section).
- Q2 identity: all eight pairs the same animal, high confidence; the seven P2/P1 pairs compatible, Bird 1128 match;
  recommended treating F_MISS as tied for identical reads and keeping the lower accession, which I adopted (my first
  draft kept the PRJNA818012 copies).
- Q3 pool: SAMN03604158 yes; SAMN03609997-SAMN03609999 no. Agreed.
- Q4 type: all wild, basis paper, each group. Agreed.
- Q5 provenance: Chicago for the P3 individuals, basis record with P12; nestlings "USA: Maine, near Argyle" by
  judgement, moderate confidence. Agreed.
- Unprompted: the recorded-sex conflict (three birds), now DEC14 (six birds after a full check), and the sparse
  low-coverage KING 0.5 leads, handled under Kinship calibration.

## Sign-off

- Date 2026-12-21, reviewer v2-b15, fresh review under SPEC 0.2 from baseline commit `d429668` (POLICY rulings 1-55).
- Sources checked: BioSample, run and BioProject records for all 146 samples (147 sheet runs, no experiment
  accessions); ENA run reports and BioProject XML for all five projects [D1, D2]; Europe PMC accession and keyword
  searches [D3]; assembly sequence report [D4]; papers P1, P2, P3, P5, P9-P14 in full, P6 through its preprint P8 and
  published supplements P7. Not obtained: P6 article text (paywalled) and P4 (P3 Supplemental Information, which would
  give the pool's locality). Remaining gaps: source of run SRR32479967 (none found); nest locality of the five P2
  nestlings (inferred); sexing records for the six birds of DEC14.
- Independent check: one Fable reviewer on identity, pooling, DNA quality, sample type and provenance (section
  "Independent review"); it agreed on all but SAMN26814193, where it preferred pass with a DNA quality note and called
  concern defensible. A human may wish to settle that and the DEC14 sex conflicts.
- Counts: sequenced 146; individual WGS 145; QC pass 77; passing wild 77; candidates 76; selected 76.
- Open decisions: none.
- Validation: `python3 src/validate.py zonotrichia-albicollis` 0 errors, 0 warnings.
- Report: `report.html` and `papers.md` generated and inspected (usable count 76 of 146, collections by paper, 15
  settled decisions, QC failures grouped by depth, flags, map, QC, heterozygosity, PCA and relatedness figures with
  captions); counts trace from sequenced to usable without unexplained losses.
