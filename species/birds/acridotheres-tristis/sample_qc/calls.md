# Judgement calls: Acridotheres tristis (common myna)

Fresh review under SPEC 0.2, 2026-12-21, by v2-b24 (baseline d429668). Sample labels are the study IDs (J numbers);
accessions are given where a call names a sample. Decisions are in `decisions.tsv` (DEC1-DEC12).

An independent reviewer (Fable model, read-only) was given the evidence and the rules for six consequential questions
(A-F below) before seeing these calls. Its readings are recorded under each topic; it agreed with every call made here,
and one point where it was more cautious is noted.

## Sources and collections

All 84 birds were traced to a source paper with a data statement (bioprojects.tsv; DEC10). PRJNA1054049 is split:
the 30 BioSamples SAMN38881494-SAMN38881523 are Stuart et al. 2024 (P1; listed in its Table S1), the 52 BioSamples
SAMN43980009-SAMN43980060 Atsawawaranunt et al. 2025 (P2; its Table S1.2 lists all 82 and says 30 were used in P1
first). PRJNA928557 (AcTrisAU, 10x linked reads) is P1; PRJNA830721 (CM_2) is Ray et al. 2023 (P4). Provenance comes
from P2 Table S1.2 and the Heredity specimen sheet (P3 MOESM2), linked by the DArT ID column; collection methods from
P3 (Royal Ontario Museum tissues; New Zealand control-programme culls), P5 (Baker and Moeed's population collections)
and P6 (Australian control-programme culls). Per-bird depths in P2 match the pipeline (r = 0.88, no shifted block),
so the sheet's labels are kept (papers_notes.md).

Collections: native India (Tamil Nadu 8, Madhya Pradesh 7, Maharashtra 1975 "subpopulation A" 6, Maharashtra 1983 5,
Assam 1); introduced Fiji 8, South Africa 8, Australia 18 (Cairns 7, Melbourne 8, Newcastle 1, unconfirmed 1),
New Zealand 24 (Leigh, Napier, Great Barrier Island, 8 each). All are `wild`, all individual whole-genome
sequencing; none is the genome sample of the mapped VGP assembly (its specimen, SAMN28454388, is from Israel and not on
the sheet).

## Sample type

**South Africa, Johannesburg Zoo (DEC7; reviewer question D).** SAMN43980046, SAMN43980047, SAMN43980048,
SAMN43980049, SAMN43980050, SAMN43980051, SAMN43980052 and SAMN43980053 (J785-J792) have the specimen locality
"Johannesburg Zoo" in P3. Question: zoo stock or wild birds collected there? Evidence for wild: they are Royal Ontario
Museum tissues of Baker and Moeed's population collections (P3 Methods), and P5 Table I lists a Johannesburg sample of
the introduced population collected in 1982 (JOHA, n=32, colonised ca. 1938); the sample is treated throughout as a
population sample; their strong homozygosity (filtered F 0.21-0.38) fits the founder bottleneck P5 describes. Evidence
for captive: only the word "Zoo". No source mentions captive mynas, and a zoo keeping dozens of an invasive pest species
is implausible. Call: `wild`, `type_basis = paper`, with the zoo explained in `location_notes`. Confident. Reviewer:
`wild` (about 85%), no credible captive alternative; the zoo is the collecting place.

**J772 (SAMN43980035; DEC8; reviewer question E).** Type `wild` (paper): Australian Museum 11626 belongs to the
2014-2015 series of culled, trapped birds from control programmes (P6 2.1); the open question is where it was trapped,
not whether it was wild. Reviewer agreed (about 80%).

Everything else is `wild` by `paper`: native Indian and introduced birds collected from free-living populations (P3,
P5), New Zealand and Australian culls (P3, P6), the AcTrisAU genome bird "collected from Newcastle" (P1; record "Wild
caught"), and CM_2, a road-kill (P4). Introduced birds carry `introduced population (<country>)`.

## Data type and QC rules

**AcTrisAU (SAMN32935147; DEC9; reviewer question F).** Its only sheet run is the 10x Chromium Genome v2 linked-read
experiment (D1; P1 Table 1 read count matches), so `WGS: 10x` by `record`. Criterion 3: REV1's manual fail "aberrant
correlation between missingness and coverage" names missingness against coverage, and both reviewers' accepted
`qc:f_miss>0.2` proposals are missingness; all are disregarded on 10x data (SPEC 6.4, POLICY 11, 54). REV2's fail
"Reference genome (HiC)" names no QC problem, and it misdescribes the sample: AcTrisAU is the specimen of the separate
AcTris_vAus2.0 assembly, built without Hi-C, not of the mapped VGP assembly. Fixed criteria pass (F_MISS 0.233,
68x). DNA quality: missing calls are spread evenly across autosomes (15-21% on each chromosome with over 1,000 called sites) at median genotype depth 37, as expected
from uneven linked-read coverage; allele balance is the tightest in the cohort; c_hom is about five times the species
median, but a lone 10x sample at three times the cohort depth has no protocol-matched comparison, so that is a
limitation, not a concern. Pass. Location: the published specimen point (-32.935, 151.751) with its collection date
and museum number is used over the record point about 3 km away (record date 2000-01-01, apparently a placeholder).
Reviewer: `WGS: 10x`, criterion 3 not met, no DNA-quality concern (about 85%).

All other runs are NovaSeq or NextSeq whole-genome shotgun libraries of single birds (P1, P2, P4); no pooling anywhere.
No sample meets a numerical criterion. CM_2 has two counted flags (REV1 admixture, REV2 low depth) and no fail, so
criterion 3 is not met; REV1's admixture flag is published as `flag: possibly admixed between populations` (it is the
only north-east Indian bird and sits between the sampled groups).

## DNA quality

Screened for every bird with the primary-panel statistics, compared within site groups (`comparison_groups.tsv`), with
the Royal Ontario Museum versus modern split, and with the raw heterozygote histogram (`het_hist.tsv`). The old Royal
Ontario Museum Indian birds run slightly higher on allele-balance measures than modern birds (ab_shift group median
0.013 against 0.008), without genotype-level effects. Damage screen: heterozygote Ti/Tv is ordinary in every bird
(1.84-2.00), and skewed heterozygotes are not transition-enriched in any outlier.

**J800 (SAMN43980060): fail by judgement (DEC2; reviewer question A).** Question: are its genotypes usable?
Observations against the species and Fiji peers: ab_shift 0.1075 (species median 0.0099; next highest bird 0.0426);
ab_low_tail 0.122 (median 0.017); shared_ab_out 0.185; a distinct second heterozygote mode at 10-15% ALT (7.2% of deep
heterozygotes, cohort median 0.8%) mirrored at 85-90% (3.3% vs 0.3%); other-allele reads at homozygotes rising with
cohort frequency (c_hom 0.0207 vs 0.0011); excess heterozygosity (raw F -0.195, filtered -0.090, het_ratio 1.17, against
Fiji filtered F median 0.065); the highest median KING in the cohort. Regional check: the skewed-heterozygote fraction
is the highest of all 84 birds on most large autosomes (20 of 22 with at least 150 heterozygotes; top three on all 22),
and the heterozygote rate is raised on every chromosome with at least 100 of its heterozygotes, so no single region drives it. Prediction for a mixture with a
particular bird: the directed allele-balance shift with J800 as focal should collapse against the contributor. Observed:
0.09-0.125 against all 82 other partners, 0.0012 against J799 (SAMN43980059; 1,945/6,295 informative sites); J799's
own largest shift is toward J800. Alternatives: admixture between populations raises heterozygosity but not a second
allele-balance mode or other-allele reads at homozygotes; damage would raise transitions, which it does not. The source
study removed J800 as "a possible sample mixture" (P2 2.2); P3 flagged the same specimen in DArT data only, not in its
other call sets, a weaker corroboration. Call: fail, `mixed DNA (widespread allele-balance distortion with excess
heterozygosity)`; a mixture with DNA of J799 or a close relative is the likely cause, unproven at read level. High
confidence in the failure. Reviewer: fail (about 85%), mixed DNA supported (about 75%); it identified the bimodal
histogram as decisive. What would change it: a read-level check showing the minor mode confined to some sites or lanes.

**J749 (SAMN43980028): pass with concern (DEC3; reviewer question B).** The same pattern in miniature: 2.7% of deep
heterozygotes at 10-15% ALT (cohort median 0.8%, next birds about 1.5%), ab_shift 0.042, ab_low_tail 0.038, c_hom 0.013
(Maharashtra 1983 peers 0.0036-0.0080), and excess heterozygosity that survives standard filters (filtered F -0.040
against peers 0.025-0.043; het_ratio 1.11 against about 1.02-1.04). Spread across the large autosomes, not regional.
It was the second-lowest-input library (0.462 ng; P2 Table S1.2), though J751 with the same input is clean. Its lowest
directed shifts are with New Zealand Other birds (J741, J735; about 0.015-0.030 against a median of 0.042), a possible
source of a trace of foreign DNA, unconfirmed. Why not a note: the excess heterozygosity reaches the filtered genotypes
that analyses use. Why not a fail: about 2-3% of heterozygotes are affected and the rest look ordinary, so the bird may
be usable after a contamination estimate. Next check: a read-based contamination estimate on its BAM against Maharashtra
peers. Out of the default cohort. Reviewer: concern (about 60%).

**J753 (SAMN38881494): pass with a DNA quality note (DEC4; reviewer question B).** The same small second mode (2.6%),
ab_shift 0.043 and c_hom 0.012, from the lowest-input library (0.418 ng, "Low input ng"), but its filtered genotypes are barely affected: filtered F 0.027 and het_ratio 1.03 against Tamil Nadu
peers at 0.037-0.054 and 1.00-1.02; only its KING row is slightly raised against its very tight peer group
(median KING -0.087 vs -0.103), and its leads with Tamil Nadu birds stay at background (at most 0.028). The trace does
not reach the filtered genotypes, so it stays in the cohort with a note. Reviewer: note (about 65%); it suggested moving
to concern if downstream analyses flag J753's weak ties as relatives. I considered treating J749 and J753 alike because
the raw signal has the same size; the difference in filtered heterozygosity decided it.

**J799 (SAMN43980059): pass with a DNA quality note (DEC5).** Its allele balance shifts toward J800's genotypes (0.044
against a median 0.015; the largest excess over a bird's median in the cohort), consistent with a trace of J800 in J799
(they are consecutive specimens, FIJI_928 and FIJI_929). Its own heterozygosity, histogram (unimodal) and other
measures are ordinary. Stays in the cohort.

## Identity

**J774 and J775 (SAMN43980036, SAMN43980037; DEC6; reviewer question C).** Filtered KING 0.4978 with one opposite
homozygote in 69,779 joint sites, discordance 0.005, 10,079 shared heterozygotes, stable at dp6, dp10 and on
transversions; two separate libraries and runs; both female-like on Z. Parent-offspring or full siblings would share
about half the heterozygotes; avian identical twins are not a realistic alternative. Same genome, high confidence.
Records: Australian Museum 11607 (J774, 17.019025 S 145.7477 E) and 11601 (J775, 16.931056 S 145.73188 E), both
"Cairns", 2014-2015, the same control-programme series and type. No sex or other specimen data are available to say
which label is right (P6 Appendix S1 not obtained). Every field used for type, date and place agrees except the
trapping point, about 10 km apart within Cairns, and the link is undocumented, so the records are `compatible` (POLICY
51) and keep only the shared place: both rows give `Australia: Cairns` with no coordinates (`location_basis =
judgement`). Keep SAMN43980036 on depth (22.4x vs 19.9x); SAMN43980037 fails as its duplicate. Both reviewers accepted
the duplicate proposal on J775. Reviewer: same genome (about 98%), compatible and keep J774 (about 65%); a strict
reading could call the coordinate difference a conflict and drop both, which I think over-reads a within-town
difference.

## Provenance

Places and coordinates come from the published specimen rows (P2 Table S1.2, P3 MOESM2), refined from the records'
country-only or "Country:Place" fields; the record points agree with the published points (modern birds differ only
beyond the fourth decimal, where the submitter incremented the last digit to make records unique; the record point is
used). Notes:

- Maharashtra (both sets): the point is in Bombay city, the name P5 gives the collection, while the locality is "Shil,
  Thane dist"; kept as approximate (`location_notes`).
- South Africa: the point is the Johannesburg Zoo grounds where free-living birds were collected (DEC7).
- AcTrisAU: published point used over the record point (DEC9).
- CM_2: point converted from the paper's degrees-minutes-seconds; record date 2020-10-01 differs from the paper's
  September 2019 (`attention`).

**J772 (SAMN43980035; DEC8; reviewer question E).** The record says Cairns with a point and `ecotype` "Cairns?"; P2
Table S1.2 gives no point and "Origin of sample was unclear and does not cluster with samples from Cairns in a PCA.
Sample was ommited in Ewart et al. (2019)"; P3 gives "Australia (unknown)". The authors' own tables contradict the
record's place, so only the shared country is kept: `Australia`, no coordinates, `location_basis = judgement`. Genetic
position does not supply a place: it is far from the Cairns birds (median KING -0.265 to them) and closest to AcTrisAU
(Newcastle) and the Maharashtra A lineage. Its high homozygosity (filtered F 0.245) is uneven across chromosomes with
ordinary allele balance, so it reads as an inbred source population, not a DNA problem; 31 private sites and a 97.5%
mapping rate give no sign of another taxon (POLICY 27). Eligible for the default cohort; no population assigned.

## Kinship calibration (DEC1)

Panel: chromosomes 1-37 (CM050531.1-CM050567.1) primary; Z (CM050568.1) separate; MT (CM050619.1) organellar; 416
unplaced or unlocalized scaffolds in the whole panel only. Sex check (POLICY 44): Z depth relative to the autosomes is
bimodal, 41 birds at about 0.64 (median Z heterozygote rate 0.078) and 43 at about 1.0 (0.143), the pattern of ZW
females and ZZ males with the female-specific W absent from this male assembly; AcTrisAU, recorded male (P1), is in the
full-depth group. The Z label behaves as a sex chromosome. Inferred sexes are not entered in `sex.tsv`.

Kinship (kinship/kinship.html, pairs_stats.tsv): strong population structure makes between-collection KING negative
(species median -0.095; South Africa against others down to -0.53). Within collections, unrelated pairs sit at
filtered KING about -0.03 to 0.045 (site medians -0.012 to 0.011) with k0 0.75-1.1. South Africa, a strongly
bottlenecked sample, is shifted down (median -0.049); a background run against South African birds only
(`kinship.py --background` with SAMN43980046-SAMN43980053; 87,906 sites) left KING unchanged and gave k0 0.74 for
J788/J792 and 0.77 for J790/J791, the lowest in that group, and 0.85-1.5 for the rest. Leads by collection:

- Same genome: J774/J775 (above).
- Second-degree or weaker, recorded (`record`): J739/J740 (SAMN43980020, SAMN43980021; KING 0.109, k0 0.64),
  J735/J741 (SAMN38881523, SAMN43980022; 0.082, 0.68), J788/J792 (SAMN43980049, SAMN43980053; 0.078, 0.74 against
  South African frequencies), J737/J741 (SAMN43980018, SAMN43980022; 0.060), J734/J741 (SAMN43980016,
  SAMN43980022; 0.052) and J790/J791 (SAMN43980051, SAMN43980052; 0.043 against a South African median of -0.049).
  All are stable at dp6, dp10 and on transversions. None approaches first degree (KING near 0.25 with k0 near 0 or
  0.25), so no pair is `separate` beyond the duplicate.
- Background, `unrelated or distant`: all other leads, including the next-highest within-site pairs (0.034-0.043 in
  Napier, Maharashtra subpopulation A and South Africa) and the leads created by the lower IBS0 of J749 and J753
  (mild mixed-DNA signal; DEC3, DEC4).
- J800 rows: J800's mixed DNA raises its KING and removes opposite homozygotes with every partner, so none of its 40
  leads is a relationship. Partners: SAMN27737813, SAMN32935147, SAMN38881509, SAMN38881511, SAMN38881512,
  SAMN38881515, SAMN38881516, SAMN38881517, SAMN38881518, SAMN38881519, SAMN38881521, SAMN38881522, SAMN43980009,
  SAMN43980010, SAMN43980011, SAMN43980012, SAMN43980013, SAMN43980015, SAMN43980017, SAMN43980023, SAMN43980024,
  SAMN43980025, SAMN43980026, SAMN43980027, SAMN43980028, SAMN43980034, SAMN43980035, SAMN43980039, SAMN43980040,
  SAMN43980041, SAMN43980042, SAMN43980043, SAMN43980044, SAMN43980045, SAMN43980054, SAMN43980055, SAMN43980056,
  SAMN43980057, SAMN43980058 (all `unrelated or distant`, low confidence, `not needed` since J800 fails) and
  SAMN43980059 with SAMN43980060 (`uncertain`, leaning artefact: the mixture involves J799's DNA, so a genuine tie
  cannot be separated from it).

No whole-row shift besides J800 (strong) and J749, J753 (mild). Every bird has 83 scorable partners; no insufficient-
kinship flag. Heredity reported a first-degree trio among Leigh DArT birds; our eight Leigh birds show no tie above
0.019, so the trio is not among them. The default cohort is pruned for close relatives; some members are related at
second degree or weaker.

## Populations (DEC11)

Following the broadest defensible grouping (POLICY 42), with the report PCA (42,524 sites; PC1 7.8%, PC2 4.4%, PC3
3.6%, PC4 2.5% of variance) and the published structure:

- India native (20): Tamil Nadu, Madhya Pradesh and Maharashtra 1983, P3's "IND: Other"; one PCA cluster with Tamil
  Nadu slightly offset.
- Maharashtra A lineage (30): Maharashtra subpopulation A with Melbourne, Fiji and Napier, P3's cluster 2C (pairwise
  FST < 0.05); together in the PCA. Each introduction had its own founding event, noted for analysts who may split them.
- New Zealand Other (16): Leigh and Great Barrier Island, P3's "NZ: Other", separate from Napier; together on PC2.
- Cairns (7): Melbourne-derived per P6 but differentiated (FST 0.071) and on its own PCA axis (PC3-PC4).
- South Africa (8): highly differentiated founder population; alone on PC1.
- Unassigned: CM_2 (single north-east Indian bird, between the native cluster and the rest), AcTrisAU (Newcastle, in
  P6's Sydney-derived cluster, which no other sheet bird represents) and J772 (origin unknown).

These splits follow collections the source study itself separated; they are not family groups (kinship ties within
them are second degree or weaker) or one sequencing block (four of the five groups mix both release blocks).

## Default cohort (DEC12)

Candidates: 81 = 84 sequenced - 2 QC failures (J800 mixed DNA; J775 duplicate) - 1 DNA quality concern (J749). No
first-degree pairs among candidates, so all 81 are selected. Six weaker ties are recorded; the largest family-like
cluster is three to four weak ties around J741 on Great Barrier Island, not a heavily over-sampled family, so no
thinning. Native India is represented by 19 birds plus CM_2, Maharashtra subpopulation A by 6, and every introduced
collection by 7-8.

## Gaps

- P6 Appendix S1 (per-bird sexes and trapping data for the Australian birds) not obtained: Wiley serves a bot check;
  the Dryad deposit is a 157 MB DArT appendix (not downloaded). It could show which of 11601 and 11607 the J774/J775
  genome belongs to.
- P2's Wiley Supporting Information was read only through the authors' GitHub copy of Table S1.2; figures S2.2B
  (J800's inbreeding outlier) not seen.
- No read-level check was made for J749 (the concern's next check) or J800 (decision already clear).

## Sign-off

- Date 2026-12-21; reviewer v2-b24; baseline commit d429668.
- Sources checked: P1 (with supplement Table S1), P2 (article and Table S1.2), P3 (article and specimen sheet), P4, P5,
  P6, P7 (reuse); SRA experiment D1, ENA run reports D2, assembly sequence report D3; congen-metadata records,
  reviews.json and the GenomeArk QC VCF.
- Independent check: Fable reviewer on questions A-F (J800, J749/J753, J774/J775, South Africa, J772, AcTrisAU);
  agreement on every call; its more cautious alternatives are recorded above. No outstanding review need beyond the
  human's.
- Counts: sequenced 84; QC pass 82; passing wild 82; candidates 81; selected 81.
- Open decisions: none.
- Validation: 0 errors, 0 warnings. Report generated and inspected: usable-sample funnel 84 -> 84 -> 82 -> 82 -> 81 -> 81, 14 collection rows across four source papers, 12 decisions (none open), five figures (map with 3 birds lacking coordinates, PCA with 81 fitted and 3 omitted, heterozygosity, QC, relatedness), notes for reanalysis checked.
