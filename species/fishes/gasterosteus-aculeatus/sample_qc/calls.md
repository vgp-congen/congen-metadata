# Gasterosteus aculeatus: judgement calls

Fresh review under SPEC 0.2, agent v2-b49, 2026-12-21. 31 sheet samples in 12 BioProjects, mapped to
GCA_964276395.1 (fGasAcu3.hap1.1, a male; reference BioSample SAMEA11296546 is not on the sheet, so no
sample is a genome sample).

## Sources and paper links

Every BioProject was traced through its BioProject text, ENA run reports and experiment XML (D1, D2) and
Europe PMC full-text searches for the BioProject, SRA study, runs and BioSamples (bioprojects.tsv
`searched`). Nine projects have a direct data statement (P1, P4, P8, P9, P10, P11, P12 via P13, P14, P16).
Two links are inferred and one project has no paper.

### PRJNA1327819 (sample_match, DEC9)

Question: did Delaive et al. 2025 (P2) generate the seven St. Lawrence runs? P2's data statement names only
Dryad. For the match: the BioProject title is P2's title word for word; P2 sampled 12 St. Lawrence Estuary
sites "In the summer of 2021", including Betsiamites, Cap-Rouge, Isle-Verte, Lévis and Portneuf, eight fish
per site in individually indexed Nextera libraries on NovaSeq 6000; the BioSamples carry those site names in
`sex_pop_id`, collection date 2021-07-01, NovaSeq 6000 runs and the submitter Université Laval (the authors'
institution); and a later paper by the same first author (P3, a reuse) states "Raw sequence reads come from
Delaive et al. (2025) study and are deposited in the SRA (BioProject PRJNA1327819)". Against: nothing. No
other candidate. Call: P2 is the source, high confidence.

### PRJEB15181 (sample_match, DEC10)

Question: did Liu et al. 2016 (P7) generate run ERR1599907 (Qar_L33)? P7 could not be obtained (closed
access, bot checks). For the match: the BioProject title is P7's title word for word and its description is
P7's abstract (81 genomes, 16 populations in Pacific North America, Greenland and Northern Europe);
submitter Aarhus University and first release in 2016, the year of P7. Against: the data statement could not
be read. Call: P7 is the source, moderate-high confidence; P7 is listed for a human (not obtained).

### PRJDB18694 (none found)

No paper reports generating the Kelsey Creek runs. Yamasaki et al. 2026 (P19, Kitano lab, Lake Washington
basin) is an unverified lead found only by an author search; its full text was behind bot checks. It is
listed as not obtained so a human can check it. Sample type and locality rest on the BioProject description
(DEC15).

## Pool-seq (DEC3)

SAMN02169068 (Goluboy) and SAMN16552250 (RS-2009) are pools: P8 pooled 8-20 fish per population "in equal
proportions" (20 for Goluboy, also stated in the ENA design description of the sheet run's experiment), and
SAMN16552250's record says Pool-Seq with 200 fish, as P11 confirms. Both fail as pool-seq and are excluded
from kinship. Their reviewer flags on negative F (REV1, REV2) are a consequence of pooling. Independent
reviewer: yes for both, high confidence.

## Data type of SAMN11077409 (NID) (DEC4)

Question: is the sheet run SRR9087176 a 10x Chromium linked-read library? P10 made Chromium libraries for all
four fish of the study, "For the individuals SYL and NID, only a single Chromium library was generated", and
sequenced them on three HiSeq X lanes; ENA experiment SRX5860058 holds exactly three runs (SRR9087172,
SRR9087175, SRR9087176) and gives no protocol. Whichever fish these reads come from (see below), every library
of the study is Chromium. Call: `WGS: 10x`, basis paper, high confidence. Consequence: REV1's manual fail
("abnormal missing by depth") and REV2's accepted proposal qc:f_miss>0.2 are missingness reasons and are not
counted on 10x data (SPEC 6.4); F_MISS 0.216 and depth 12.9 pass the numerical criteria. Without the 10x
reading the sample would fail criterion 3. Independent reviewer agreed.

## DNA quality

All cohort members were screened with `kinship/samples_stats.tsv`, `qc_comparisons.tsv` (groups:
species, pacific_drainage, atlantic_drainage, river_tyne_lab_families, st_lawrence_estuary),
`chromosome_stats.tsv`, `substitutions.tsv` and the pair shifts. Two samples depart from every comparison
group; all others are ordinary for their depth and population. Transition/transversion spectra show no
damage pattern in any sample (het Ti/Tv 1.18-1.42, skewed Ti fraction 0.51-0.59, C>T private counts in
proportion to private sites). Atlantic fish have high filtered F (about 0.3-0.5) and Pacific fish low or
negative F because allele frequencies come from a cohort mixing two strongly differentiated ocean basins,
dominated by Atlantic fish; this is structure, not a quality problem.

### SAMN39622932 (Tank532 female) (DEC7)

Observation (primary panel, 12,444 heterozygotes at depth 15+): heterozygote allele balance is bimodal, with a
second mode at 10-15% ALT (het_hist.tsv) absent in her offspring and in the other deep samples
(SAMEA4385625 24x, SAMD00813974 20x); only 49% of heterozygotes fall in the 35-64% window (species median 68%,
family median 72%), ab_mid_def 0.418 (family median 0.100); 19% of heterozygotes have under 20% ALT reads
(family median 4%); the directed allele-balance shift is 0.10-0.31 against all 28 partners (median 0.140;
every other sample's median below 0.04 except SAMN11077409); other-allele reads at her homozygous calls rise
steadily with cohort allele frequency (hom_bins.tsv: 0.02% in the rarest bin to 1-4% in bins 10-16, slope
c_hom 0.0169 against a species median of 0.0017); pipeline F 0.001 and raw F -0.068 against 0.24-0.49 in the
twelve River Tyne offspring; het_ratio 1.44 against her family peers (family median 1.11); after standard
filters filtered F is still 0.126 (family median 0.297, scaled difference -13).

Checks: region (SPEC 7.1): every autosome has a heterozygote rate of 0.14-0.18 (offspring 0.09-0.11), a
skewed share of 0.47-0.60 (offspring 0.34-0.45) and a mean ALT fraction of 0.39-0.45, so no region drives it.
Depth: she is the only sample above 25x, but a second mode and a depth-adjusted ab_mid_def are not depth
effects, and the 20-24x samples are normal. Protocol and population: her offspring and the other River Tyne
fish share the lab, library protocol, sequencer and marine stock and are normal. Sex chromosomes: excluded
from the primary panel; her X and Y depths are female-like. Prediction for a second genome in the sample
(other-allele reads rising with population frequency; directed shift strongest toward relatives of the
second genome) is met, but nothing documents a second fish; her Y depth (0.18) argues against a male
contributor, and the record's double family label (FamilyX295a_FamilyX296b, while P1 reports 36 distinct
parents) leaves open that material of another female parent was combined. The top shift toward her own
offspring follows from any false heterozygotes in a parent, so it identifies no donor.

Call: fail by judgement, `widespread allele-balance distortion with excess heterozygous calls`; cause left
unnamed (mixed DNA not published). The adjacent outcome, pass with concern, fits less well because the
distortion is large, genome-wide, corroborated by independent measures (allele balance, homozygote reads,
heterozygote excess surviving filters) and already makes the calls unsuitable; no further check is needed to
decide use. Confidence moderate-high. She is captive and outside the default cohort either way.
Independent reviewer (Fable): fail by judgement, moderate-high confidence, and advised against naming
`mixed DNA`; I first drafted "consistent with mixed DNA" and removed it after that reading.

### SAMN11077409 (NID) (DEC5)

Observation: the only linked-read library. Median called depth 6 against a pipeline mean of 12.9; filtered
call rate 0.28 (species median 0.77; 23,704 filtered calls against about 60,000); allele-balance shift 0.107
against 27 partners (species median 0.024), broad rather than toward one partner (top excess 0.064);
heterozygotes outside 20-80% at depth 15+ 13% (species median 1.6%) but on only 90 heterozygotes;
other-allele reads at homozygous calls (hom_mixed 0.0025, 39 of 15,585) about six times the species median;
filtered F moves from 0.20 to 0.47 with the depth threshold; the skewed share is 0.55-0.64 on every
autosome. Comparison: no other 10x or protocol-matched sample exists, so the linked-read explanation
(molecule-level allele sampling and amplification within partitions) cannot be tested here; CR_24, at a
similar effective depth (7.5x), shows ab_mid 0.53 but no shift or homozygote excess.

Call: pass with concern, `flag: DNA quality concern (allele-balance distortion and low effective depth in a
10x linked-read library). Check genotypes called from all three runs of the library (SRR9087172,
SRR9087175, SRR9087176) with barcode-aware duplicate marking`. Failure fits less well: support is thin and a
technical cause is plausible, so the genotypes are not shown to be unusable. A plain pass fits less well:
several departures from all groups, corroborated across measures, leave a credible risk that recalling could
resolve. Confidence low-moderate. Independent reviewer: pass with concern (pass with notes defensible).

## Identity and provenance of SAMN11077409 (DEC6, open)

Question: does run SRR9087176 (library A67643, registered to BioSample SAMN11077409, isolate NID) come from
the Swiss NID fish? Record and paper agree that NID is an Atlantic freshwater female trapped in 2016 in the
Aach stream, Switzerland (47.5581, 9.2783).

Against, two independent lines:
1. Genetics. IBS0 with Pacific fish 0.069-0.089 (Pacific-Pacific pairs 0.057-0.090) against 0.10-0.11 with
   every Atlantic fish (Pacific-Atlantic pairs 0.094-0.118); heterozygote concordance 0.17-0.24 with Pacific
   fish against 0.06-0.10 with Atlantic ones; diagnostic GenomeArk PCA PC1 0.32 within the Pacific range
   (0.15-0.39; Atlantic -0.09 to -0.11). Low effective depth inflates opposite homozygotes against everyone
   and cannot produce a Pacific-specific affinity. (Noticed in my review; confirmed by the independent
   reviewer.)
2. Library volumes (found by the independent reviewer, checked here). P10: SYL and NID had one Chromium
   library each, BAM and BOT two replicate libraries each, "between 504 and 542 million raw sequence reads
   per individual". The ENA run report (D1) and the BioSamples (D4) register: SYL A67711 (235 M reads),
   NID A67643 (259 M), BOT A67712 (519 M) + A67651 (287 M), BAM A67645 (507 M) + A67710 (287 M). Per
   individual that gives 235-806 M, not 504-542 M. The two libraries of about 510 M fit single-library
   individuals; A67643 fits one of two replicate libraries. Read this way, the large libraries registered to
   BAM and BOT would be SYL's and NID's, and A67643 a replicate library of BAM or BOT.

For: the record and the paper; P10 reports that pooled reads of the NID population align best to the NID
assembly, which supports the in-house assembly, not the SRA labels.

Call (interim, open for a human): the run probably comes from BAM (Bamfield Inlet, marine) or BOT (Boot
Lake, freshwater), both on Vancouver Island; which one is unresolved (both recorded female; PS4, a marine
fish, is its nearest partner, which is suggestive only). Sample ID and label kept; type `wild` holds for all
plausible sources (BAM, BOT and NID were trapped in 2016; the lab-line SYL is Atlantic and does not fit);
location and coordinates left empty with both accounts in `location_notes`; `flag: identity uncertain`; no
population; not in any basin comparison group. Data type 10x holds either way. The sample is already outside
the default cohort (DEC5), so the open question changes the map and population tables only. What would
settle it: genotyping the other PRJNA525775 libraries against this run, or the authors.

## Sample types

### River Tyne lab families (PRJNA1062151, DEC8)

P1: River Tyne marine and freshwater fish were caught in May-June 2014, "in vitro fertilization crosses were
carried out in the field and the embryos were raised in a stickleback fish facility at the Max Planck campus
in Tübingen"; of 18 families "two freshwater and two marine crosses were carried out in the field (family×1,
family×4, family×11 and family×20) whereas 14 crosses were made in the laboratory using offspring raised in
aquariums". The 12 offspring on the sheet are one-month-old juveniles of families X268, X350, X294, X295,
X296, X273, X800, X389 and X391, all lab crosses: `captive` (SPEC 6.1.2 rule 1, deliberate cross), note
`lab stock` and a lab-cross flag naming pure-ecotype crosses or F2 intercrosses of F1 marine x freshwater
hybrids. The parent SAMN39622932 is the marine female of a laboratory cross, so she was raised in aquaria from
River Tyne embryos: `captive`, `lab stock`. Alternative for her: a wild-caught 2014 adult, not supported by
the text (her cross is not a field cross; her BioSample "Tank532" and collection_date 2015/2017). Not `bred
line`: a research stock, not improved for human use. Provenance: the founders' River Tyne origin, without
coordinates (P1 gives distances from the river mouth only); BioSample "Germany" is the facility. Independent
reviewer: captive, basis paper, no (possible), with cross flags.

### Alaskan PRJEB49185 fish (DEC12)

SAMEA110143466 and SAMEA110143491 have ENA records without origin. P4's data statement covers the whole
BioProject as "stickleback population genetic data", described as "334 Alaskan stickleback individuals"
obtained by the authors' fieldwork; the run report holds 340 samples, all G. aculeatus; P4's lab-bred trio is
in another BioProject (PRJNA1192732). The two fish (16.6x, 18.7x) fit P4's 13.4-25.8x range and group with
Pacific fish. Call: `wild`, basis paper, USA: Alaska only (lake unknown; P5 names Finger, Long, Spirit and
Watson Lake fish from the same project). Alternative: `wild (possible)` because the individuals are not named;
I kept the unqualified type because the paper describes the whole project as field-sampled population data
and no other origin is described for any of its samples. Independent reviewer: wild, basis paper,
moderate-high confidence.

### Other wild fish

Kelsey Creek (DEC15): BioProject text describes a 2007 field collection of the Kelsey Creek population;
`wild` by record. Qar_L33: one of "15 threespine sticklebacks from Greenland and Denmark" in a BioProject of
81 genomes from 16 natural populations; `wild` by record. Goluboy: born in an introduced quarry population
(founded 1978 from White Sea and Lake Mashinnoye fish), collected by net in 2011; `wild` with the note
`introduced population (Quarry Goluboy)` (it fails as a pool). The others are wild by paper (trawling,
minnow traps, tide-pool and field collections, P2, P9, P11, P13, P15, P16).

## Provenance by judgement

### SAMEA4385625 (Qar_L33) (DEC11)

The record gives only the code "Qar_L33" and the title "15 threespine sticklebacks from Greenland and
Denmark"; P7 (with any site table) was not obtained. The same Aarhus group (Liu, Hansen) defines population
Qar as "Qarajat Lake, Greenland", a lake in the Nuuk Fjord at 63.991, -51.446, sampled in 2011-2013 (P18,
Supporting Table 1). For: same population code, same submitting group, Greenland included in the sample
title, Qar listed among the group's Greenland lake populations. Against: the 2016 and 2018 studies are
different datasets, and the code match is not a sample table. No other Qar site is known in their work. Call:
`Greenland: Nuuk Fjord, Qarajat Lake`, 63.9910, -51.4460, basis judgement, with the point labelled as the
lake, not a capture point. Moderate confidence. A human obtaining P7 could confirm.

## Kinship calibration (DEC2)

Panel: 20 autosomes (DEC1); chrX and chrY separate. Recorded sexes agree with X and Y depth and X
heterozygosity in every sample except LEV_27 and LEV_28 (SAMN51294340, recorded female, looks male;
SAMN51294341, recorded male, looks female): their sex entries, or the two fish's labels, may be swapped; both
are from Lévis, so provenance is unaffected; noted in attention, no label changed (AGENTS sex rule).

Known pairs (kinship/known_pairs.tsv): documented full sibs X273_32/X273_37 (KING 0.219, IBS0 0.0042, k0
0.20) and X389_45/X389_92 (0.242, 0.0044, 0.21); mother and offspring SAMN39622932/SAMN39622957 (0.284,
0.0017), inflated by her excess heterozygotes. Undocumented first-degree pair: X295a_30/X295b_88 (0.241,
0.0031, k0 0.15), full sibs of family X295 (P1 lists one family X295; the a/b sub-families likely reflect its
repeated clutches). Second-degree range: pairs across families X294, X295 and X296 (0.10-0.18, IBS0
0.007-0.010) and across hybrid families X389 and X391 (0.14-0.17), consistent with lab parents drawn from
related aquarium-raised stock. Unrelated fish within one population: St. Lawrence pairs KING -0.02 to 0.005,
IBS0 0.013-0.016, hetconc about 0.32; the two Alaskan fish 0.000, IBS0 0.024. Pairs across populations and
ocean basins: strongly negative KING. The classes separate cleanly; filtered, dp6 and dp10 settings agree.
Whole-row shifts: SAMN39622932 (excess heterozygotes lower IBS0 with everyone, creating "lowest IBS0" leads)
and SAMN11077409 (low effective depth; Pacific affinity). The whole-genome panel shows the same leads.
`kinship/kinship.html` was inspected. Limitations: each Pacific and Greenland fish is the only sample of its
population, so relationships among them are untestable beyond "not close"; the St. Lawrence fish are eight
of 460 sampled.

### River Tyne pairs (DEC13)

All River Tyne fish are captive and none is a default-cohort candidate, so these relationships have no
cohort effect. SAMN39622932 with SAMN39623020 (IBS0 0.0009) reads as parent and offspring (family X295,
whose mother she is recorded to be). SAMN39622932 with SAMN39623047 (X296a) is `uncertain`, leaning first
degree: IBS0 0.0010 suggests parent and offspring, but the record makes her parent of X296b, not X296a, P1
reports distinct parents for each family, and her distorted genotypes deflate IBS0 against everyone.
SAMN39611773 (X294) with her is `uncertain`, leaning second degree, for the same reason.

## Default cohort (DEC14)

Candidates: 15 passing wild individual WGS fish; none related (highest wild KING 0.005, LEV_27/PNF_27), no
duplicates, no haploid-like F, no insufficient-kinship flags. All 15 are selected: eight St. Lawrence fish
(seven 2021, one 2018) and seven single fish from Kelsey Creek, Puget Sound, two Alaskan lakes, Misty Lake,
North Lake and Qarajat Lake. Left out: two pools (fail), the River Tyne female parent (fail), twelve River
Tyne offspring (captive), SAMN11077409 (DNA quality concern). Limitation: outside the St. Lawrence the subset
is one fish per population across strongly differentiated Pacific and Greenland populations, so it suits
range-wide comparisons, not within-population analyses. Independent reviewer: no relatives or duplicates
among the wild passing fish.

## Populations

One population, St. Lawrence Estuary (8 fish), following P2's finding of weakly differentiated fluvial and
saltwater groups (FST 0.018) with recent gene flow; SAMN33323026 joins by its site (Isle-Verte) and study
region. The other wild fish are single representatives of distinct populations and stay unassigned; so do
the captive River Tyne crosses, the pools and SAMN11077409.

## Independent review

A Fable reviewer read the rules and evidence (not this file or the tables) and answered the consequential
questions: Tank532 female fail by judgement without naming a cause (adopted); NID 10x, pass with concern,
Pacific grouping, plus the library-volume conflict (adopted, and it led me to leave NID's provenance empty
rather than keep the recorded site); River Tyne fish captive with cross flags; both pools yes; Alaskan fish
wild by paper; no relatives among wild passing fish; the LEV_27/LEV_28 sex pattern (adopted as attention
notes). No remaining disagreement.

## Sign-off

- Date: 2026-12-21. Agent: v2-b49. Baseline commit: d429668.
- Sources checked: 19 papers (P1-P19; P7, P12 and P19 not obtained, P12 read through the authors' submitted
  version P13), ENA run reports and experiment/sample XML for all 12 BioProjects (D1), NCBI BioProject and
  BioSample records (D2, D4), assembly sequence report (D3). Remaining gaps: P7 (Qar site table and data
  statement), PRJDB18694 source paper (P19 lead), Delaive 2025 site coordinates (map only), lakes of the two
  Alaskan fish, identity of the NID run (DEC6).
- Independent check: Fable reviewer on DNA quality, data type, sample type, pooling and relatedness; agreed
  with all calls as recorded above. Outstanding human review: DEC6.
- Counts: sequenced 31; QC pass 28; passing wild 16; candidates 15; selected 15.
- Open decisions: DEC6.
- Validation: `validate.py` 0 errors, 0 warnings (final run after all edits). No material warnings.
- Generated report inspected: yes (report.html and papers.md, after the final build).
