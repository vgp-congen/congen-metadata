# Judgement calls: Oenanthe melanoleuca

Fresh review by v2-b17, 2026-12-21, under SPEC 0.2 and POLICY rulings up to 55. 139 BioSamples, one BioProject
(PRJNA1128009). Decision IDs refer to `decisions.tsv`.

## Sources

### Source paper of PRJNA1128009 (DEC1, `sample_match`)

Question: which paper generated the sheet runs? The congen-metadata lead is Lutgen et al. 2025, Science (P1), which
could not be obtained (paywalled; supplement HTTP 403; no preprint). Without its data statement the link is an
inference. For: the BioProject's topic ("genetic basis and evolutionary history of plumage coloration across the
genus Oenanthe ... O. hispanica complex") matches P1's title; the runs come from the Swiss Ornithological Institute,
home of the corresponding and several other P1 authors, with P1 co-authors in six of the eight sheet countries; P2,
by overlapping authors, says "All whole-genome sequencing data was published earlier under BioProject PRJNA1128009"
and attributes the WGS data of the same individuals and a multi-sample VCF to Lutgen et al. (2025); the project was
registered 2024-06-25 and P1 appeared 2025-10-16. Against: nothing points to another paper (no Europe PMC hit for
any project, study, run or sample accession), but which of the 139 birds P1 analysed is unverified, and the project
holds 386 BioSamples of several species. Call: P1 by `sample_match`, moderate confidence. P2 is a reuse.

## Sample type (DEC2)

All 139 birds are `wild`. Each BioSample is a blood sample of an adult male with its own field coordinates and
collection year (2017-2019) at breeding-range sites in eight countries, and the BioProject describes
"Population-wide whole genome re-sequencing" of individuals "across the phylogeny and the complete distribution
range". No source describes captive, released or translocated wheatears; P2 calls the Iranian sampling "a natural
hybrid zone". The genome individual (SAMN42026508) was "freshly sampled" in Galaxidi and then euthanised (P3).
Basis `record` (P3 `paper` for SAMN42026508). High confidence.

## Data type (DEC3)

The BioProject says the project combines "10X linkead-read and Illumina data". For every sheet run the evidence is
of conventional libraries: one `<isolate>_lib1_L00n` library per bird, WGS/RANDOM, Illumina NovaSeq, and an empty
ENA `library_construction_protocol` for all 677 project runs (D1). The group's documented 10x Chromium libraries
(P4 Table 1) are seven other individuals collected 2000-2012, none of them a sheet isolate. All sheet runs are `WGS`.
The question cannot change QC: the only accepted reviewer proposals concern SAMN42026478, which fails the numerical
criteria anyway. Remaining gap: P1's methods would say which project birds were linked-read sequenced.

## Genome individual (DEC4)

SAMN42026508 (isolate GR-GAL-2019-014-REF, Galaxidi, 2019, male) names the reference specimen GR-GAL-2019-014
(BioSample SAMN33408179, male, collected by R. Burri). Prediction if it is the same animal: almost no homozygous-ALT
calls against its own assembly. Observed: 0 filtered homozygous-ALT calls (cohort median rate 0.055), and a
filtered F of -0.094, the lowest, as expected for the haplotypes the assembly was built from. Note `genome sample`;
never a default-cohort candidate (POLICY 38). High confidence.

## Coordinates of SAMN42026487 (DEC5)

GEO-VAR-2018-001 records 41.11286 N 46.5133 E, identical to GEO-VVI-2018-007 (SAMN42026499) at the Vashlovani-area
site, while the other seven GEO-VAR birds lie at 41.34-41.41 N, 43.25-43.33 E, about 270 km west. Either the point
or the site code was copied wrongly; neither alternative can be preferred from the records (both are in Georgia).
Coordinates omitted, country kept, `location_basis = record`. Other repeated coordinates in the submission are
shared only within a site code (birds caught at the same spot) and were kept. Province-level site codes in Iran
(IR-QAZ, IR-SHA) span up to about 100 km, which fits the code meaning a region; kept.

## Hybrid labels and the Caucasus-Iran hybrid zone (DEC6, open)

Question: should the 74 birds recorded as "Oenanthe melanoleuca x Oenanthe pleschanka", or more broadly the birds
of the Caucasus-Iran hybrid zone, be withheld from the O. melanoleuca default cohort?

Evidence.
- The label is per bird, not per site: at most Iranian and Georgian sites both labels occur.
- Genetics does not separate the labels. Same-site filtered KING medians: Iran hybrid-hybrid 0.029,
  hybrid-melanoleuca 0.028, melanoleuca-melanoleuca 0.022; Georgia 0.012 / 0.025 / 0.009 (independent reviewer);
  PCA positions overlap at every mixed site; the first-degree pair SAMN42026473 (hybrid) / SAMN42026476
  (melanoleuca) carries both labels.
- At the Pontic coast the labels contradict the genetics: SAMN42026438 and SAMN42026635 are recorded as hybrids but
  score as western birds (cluster-allele share 0.16 and 0.15, western 0.13-0.17), while the intermediate bird
  SAMN42026634 is recorded as O. melanoleuca (DEC9).
- P2: a "stable hybrid zone in northern Iran ... characterized by extensive admixture and gradual transitions in
  genetic ancestry", "the entire spectrum of admixture", probably "an older system".
- Our PCA shows the cline: PC1 runs from western birds (+0.10 to +0.17) through north-western Iran and Georgia
  (-0.02 to -0.05) to IR-SHA and IR-ESF in the east (about -0.12). The reviewer's east-allele shares: west 0.15,
  Georgia 0.47, western Iran 0.43, central Iran 0.54, eastern Iran 0.74. This is major two-species ancestry, not
  scattered introgression.

Rules. POLICY 48 withholds convincing recent crossing and keeps scattered or historical introgression with a note;
"a hybrid-zone label alone cannot establish an individual's recent ancestry". No individual here shows evidence of
recent crossing, and the source describes an old zone. The rules do not say where an old hybrid swarm with major
ancestry from both species belongs. That is a human question (proposal 1).

Interim call: no hybrid flag. Hybrid-labelled birds carry `recorded as Oenanthe melanoleuca x Oenanthe pleschanka`;
all 60 Iranian birds carry `northern Iran melanoleuca x pleschanka hybrid zone` (P2 names northern Iran only, so the
Georgian birds get no zone note); all 90 Caucasus-Iran birds form their own population so analysts can exclude
them. Withholding them would remove 90 of the 128 default-cohort candidates. Independent reviewer: same call,
moderate confidence; it suggested the zone note for both labels, which is applied for Iran.

## The divergent PC2 cluster (DEC7) and its western members (DEC8, open)

Observation. In an exploratory report PCA fitted on all eligible passing birds before any flag (PC1 4.6%, PC2 1.6%;
that run's tables are not kept in the review folder), eight birds formed their own cluster: PC2 0.24-0.40 (every other fitted bird below 0.20), PC1 -0.10 to
-0.12, level with the easternmost Iranian birds. They are SAMN42026606 (IT-GRA-2019-003), SAMN42026430
(BA-TRE-2019-010), SAMN42026620 (MN-MUR-2019-004), SAMN42026503 (GR-ATT-2019-009), SAMN42026505 (GR-DIS-2019-020),
SAMN42026436 (BU-KAL-2019-011), SAMN42026630 (RO-CHE-2017-002) and SAMN42026632 (RO-CHE-2019-005). The first five
are recorded as O. melanoleuca at western sites, each the only cluster member at its site; the last three are
Pontic-coast birds recorded as hybrids. The same eight lead PC1 of the archived GenomeArk PCA. They also have
high pipeline F (0.13-0.24, seven of the eight highest among passing birds; filtered F median 0.26) and strongly negative KING rows.

Batch artifact or lineage? Predictions and tests:
- Heterozygote dropout or another call artifact removes alleles and should not create shared ALT alleles. The eight
  share 9 private ALT alleles (ALT in at least four members, in none of the other birds called at DP >= 8, GQ >= 20);
  200 random sets of eight western/Pontic birds gave a median of 0 and a maximum of 2, and sets from the whole cohort
  at most 1 (`investigations/cluster_private_alleles.py`). At sites separating eastern Iran from the west, cluster
  birds carry east-type alleles at about 0.6 (reviewer), which dropout cannot produce.
- Members are related to each other like one population (median filtered KING -0.039 to 0.020) and strongly
  negative with everyone else: -0.17 to -0.34 with western birds, -0.10 to -0.24 with Iranian birds.
- The divergence is spread across chromosomes (mean carrier-frequency difference 0.10-0.13 on every large
  autosome; private sites on seven chromosomes), so not one inversion or region; the heterozygosity deficit is also
  even across autosomes (`investigations/het_by_chromosome.py`).
- Library metrics differ only slightly (proper pairs median 85.5% against 87.6%, read pass fraction 0.90 against
  0.93; duplicates, mapping and microchromosome depth alike; `investigations/cluster_batch_check.py`); lane labels
  are shared with non-cluster site-mates and no flow-cell IDs exist, so a shared batch cannot be excluded from
  records, but it cannot explain the allele pattern. The homozygous-ALT rate against the Greek reference is higher
  (0.059 against 0.050), as for a more divergent genome.

Call (DEC7): a genuinely distinct lineage. P2 says a "Pontic lineage ... sister lineage to pleschanka" occurs in the
Pontic steppes, which fits the three Pontic-coast members, but no source identifies any of these birds and an
outgroup lineage would also score "east-type", so no species is named and `other_problem` stays `none`
(POLICY 27). All eight get `flag: genetically divergent (another species or a highly structured population)`, are
withheld from the default cohort and projected in the PCA. Not a DNA quality problem: their genotypes are coherent
and their low heterozygosity is a lineage property spread over the genome. High confidence in the lineage;
the independent reviewer reached the same call independently (high confidence).

The five western records (DEC8, open). A genetically homogeneous Pontic-type bird at each of five western sites,
with no admixture with its site-mates, is hard to square with the records; a mix-up with one of the many Bulgarian
and Romanian birds of the same project (D1) fits, and the weak tie of SAMN42026620 (Montenegro) to SAMN42026632
(Romania) leans the same way. Genuine occurrence cannot be excluded, and genetics alone cannot move a locality
(POLICY 9). Interim: keep the recorded localities and types, state the doubt in `attention`, and do not let these
birds represent their sites (the flag already withholds them). P1's sample table could settle it.

## Possible hybrid SAMN42026634 (DEC9)

RO-CHE-2019-008, recorded as O. melanoleuca, sits midway between western birds and the cluster (exploratory PCA PC1
-0.003, PC2 0.19; median KING -0.051 with the cluster, -0.010 with western and 0.024 with Iranian birds). At the
113 sites separating the cluster from western birds (allele-frequency difference >= 0.5;
`investigations/pontic_ancestry.py`) its cluster-allele share is 0.38 (western 0.13-0.17, cluster 0.49-0.71), and it
is heterozygous at 77 (0.68), more than any reference bird (cluster 0.36-0.51, western 0.15-0.27) and on each of
the three chromosomes with at least 10 sites (0.56-0.82). Old admixture at a 0.38 share would give about 0.47.
Mixed DNA predicts allele-balance distortion and other-allele reads at homozygotes; its ab_shift 0.082, ab_mid,
hom_mixed and F are ordinary. Both parental types occur at its site. Against: only 113 informative markers, none
fixed, no independent reference specimen, and on the reviewer's east-west marker set its heterozygosity only just
exceeds Iranian birds. Call: `flag: possible hybrid (...)` under POLICY 48, moderate confidence; reviewer agreed
(moderate) and noted that a stricter reading demanding ancestry tracts would give a note only.

## Kinship calibration (DEC10) and pairs (DEC11-DEC14)

Cohort: 138 birds with filtered genotypes (SAMN42026478 has none), 89,105 primary-panel SNPs, 78,266 after site
filters. The draft listed 221 leads (each bird's highest KING and lowest IBS0); no documented links or shared
identifiers exist. Background filtered KING depends on region: within Iran median 0.019 (99th percentile 0.049),
Georgia 0.007 (0.053), west -0.026 (0.039); Georgia-Iran 0.005; between western and eastern birds about -0.06; the
divergent cluster -0.10 to -0.34 with everyone else (`kinship/kinship.html`, `pairs_stats.tsv`). Whole-row shifts:
only the eight cluster birds (rows depressed by their divergence and lower heterozygosity, DEC7); no bird has an
upward-shifted row. Primary and whole panels agree for every pair below (whole KING 0.298, 0.234, 0.094, 0.084).
All birds are recorded male, so the Z pairs carry no sex-specific information.

- SAMN42026473 / SAMN42026476 (GEO-CHA-2018-016 / -021, DEC11): KING 0.288 (dp6 0.313, dp10 0.286, transversions
  0.273), IBS0 0.0018 (22 opposite homozygotes in 12,281 sites, k0 0.137) against a background of about 0.011-0.013; both
  13.8-14.8x with about 1,270 filtered heterozygotes each; same site and year. Likely first-degree (k0 between the
  parent-offspring and full-sibling expectations; no need to choose). Not one animal (KING far below 0.5, hetconc
  0.62). `close relative`, `separate`; derive keeps SAMN42026476 (deeper). REV1 failed both for "kinship degree 1",
  a relatedness reason that does not count toward QC. High confidence.
- SAMN42026630 / SAMN42026632 (RO-CHE-2017-002 / RO-CHE-2019-005, DEC12): KING 0.232 (0.190-0.280 across settings),
  one opposite homozygote in 7,222 sites (k0 0.012): the parent-offspring pattern; sampled at one site two years
  apart. `close relative`, `separate`. Both are already withheld (DEC7). High confidence.
- SAMN42026601 / SAMN42026602 (IR-TAB-2018-009 / -010, DEC13): KING 0.092, 0.081-0.094 across settings and panels over 47,431
  sites at 55-63x; IBS0 0.0093, about 80% of background; far above the Iran background but far below first degree.
  `more distant relative`, `record` (second degree or weaker; the reviewer reads about third degree). Moderate.
- SAMN42026620 / SAMN42026632 (DEC14): KING 0.077 but 0.02-0.16 across settings on sparse joint calls (2,927 sites
  at dp10) between two shallow cluster birds recorded 750 km apart. `uncertain`, leaning to a weak tie or none;
  `record`. If real it would bear on the Montenegro record of SAMN42026620 (DEC8). Low confidence.
- The other 217 leads (KING up to 0.064) lie in the background; about 1% of the many within-region pairs exceed
  each region's 99th percentile without any pedigree link, and shared local ancestry in the admixed Iranian sites
  explains the repeated moderate values of central Iranian birds (no upward row shift). `unrelated or distant`.

SAMN42026478 (GEO-DGJ-2017-006) has 0.26x depth, no filtered genotypes, no scorable partner and is not in
plink.king: `flag: insufficient kinship information`. It fails QC by rule anyway.

## DNA quality (DEC15)

Every passing bird was screened against the species and its region and depth groups (`kinship/qc_comparisons.tsv`).
Blood samples from 2017-2019; no excess C>T or private transitions (no private sites survive the QC VCF's AF filter;
heterozygote Ti/Tv 1.71-2.11). Findings:

- SAMN42026521 (IR-ARD-2018-006, 36x, three lanes of one library): pipeline F -0.145, the lowest of 139 (about 7.18M
  observed heterozygotes against 6.27M expected, reviewer); ab_low_tail 0.069 against 0.042-0.053 in its
  nearest-depth peers (39-46x) on 4,490 heterozygotes, ab_mid 0.65 against 0.70-0.73, heterozygote Ti/Tv 1.77
  (cohort lowest); excess on 14 of 17 autosomes (`investigations/ab_skew_by_chromosome.py`), so not regional.
  Mixture predicts other-allele reads at homozygotes: vis_homref 0.013 and c_hom 0.0065 are not raised and hom_mixed
  0.00043 is within the range of its depth neighbours. Filtered genotypes look ordinary: filtered F 0.018,
  het_ratio 1.05, median KING 0.006, and it sits with its site-mates. Same-site peers SAMN42026517, SAMN42026519 and
  SAMN42026520 (57.8x) are ordinary, so site ancestry does not explain it. My first reading was pass with concern;
  the independent reviewer showed that part of the deviation against the whole depth_ge30x group (median 52.5x) is a
  depth trend (vis_homref, filtered call rate, much of ab_shift) and read it as pass with notes (moderate-low,
  concern defensible). I agree: the anomaly is in raw calls, standard filters remove most, and the mechanism is
  unknown. `DNA quality note`. Would move to concern: excess heterozygotes surviving filters at depth-matched sites
  or a displaced kinship row.
- SAMN42026518 (IR-ARD-2018-002, 13x): 41.5% duplicates (cohort maximum among passing birds), raw F -0.084 (lowest),
  pipeline F -0.074; allele-balance tails rest on about 115 heterozygotes; filtered F 0.098 and het_ratio 0.975
  are ordinary. `DNA quality note`. Reviewer agreed.
- SAMN42026527 (IR-BAL-2017-003): Z depth 0.57 of autosomal and 162 heterozygotes in 5,544 Z calls (0.029 against a
  cohort Z median near 0.10), the pattern of a female (ZW, W absent from the male assembly), although every record
  says male. The lowest mapping (95.6%) and proper-pair (80.0%) rates fit unassembled W reads in part. Autosomal F
  0.18 matches a same-site, same-depth peer (IR-BAL-2017-006, 0.17), and it sits with its site-mates. Under POLICY
  44 the sex label is not changed and no swap is declared; the conflict is in `attention` and a `DNA quality note`.
  Reviewer agreed (high confidence it is a female).
- Allele-balance outliers SAMN42026530, SAMN42026505, SAMN42026489 and SAMN42026621 rest on 35-240 heterozygotes at
  DP >= 15 with ordinary other measures: pass, no note.
- The cluster birds' low heterozygosity is a lineage property (DEC7), not a DNA quality finding.

No pass with concern and no failure by judgement. The only failure is SAMN42026478 by the numerical criteria
(F_MISS 0.85, 0.26x) and three counted reviewer calls.

## Populations (DEC16)

Two populations: Western O. melanoleuca (39 birds: Balkans, Italy, Greece, inland Bulgaria, plus the two west-type
Pontic-coast birds) and the Caucasus-Iran hybrid zone (90 birds, whatever their taxon label). Kept as one eastern
group because the PC1 cline is continuous from Georgia and north-western Iran to eastern Iran; the eight GEO-VAR
birds form a local subgroup on PC2-PC4, and in the west Italian and Montenegrin coastal birds separate on PC2.
Unassigned: the eight divergent-cluster birds (origin unresolved, DEC8), the possible hybrid SAMN42026634 and
SAMN42026478 (no genotypes).

## Default cohort (DEC17)

138 pass QC, all wild. Candidates 128 after removing the genome individual (SAMN42026508), the eight divergent birds
and the possible hybrid. Selected 127: SAMN42026473 is left out as the close relative of SAMN42026476. The other
weak ties are isolated pairs that cost nothing; no extended family is over-sampled; background kinship in the
Iranian sites reflects shared local ancestry. Both populations are represented (Western 38 candidates, all selected;
Caucasus-Iran 90 candidates, 89 selected; DEC6 could remove the latter). Pruned for close relatives: some
members can still be related.

## Independent review

A Fable reviewer, given the rules and the evidence but not these calls, read the six consequential questions
(hybrid labels, the cluster and its records, SAMN42026634, SAMN42026521, SAMN42026518 and SAMN42026527, the
relatives). It agreed on every call except SAMN42026521, where it argued pass with notes over my provisional
concern; I adopted its reading (above). Its additional measurements (east-allele shares by region, same-site KING by
label, observed against expected heterozygotes) are quoted where used.

## Sign-off

- 2026-12-21, v2-b17, fresh review under SPEC 0.2 from baseline commit d429668 (POLICY rulings up to 55).
- Sources checked: P2 (Lammers et al. 2026 preprint, full text; its Table S1 not obtained), P3 (Peona et al. 2023,
  full text), P4 (Lutgen et al. 2020 preprint, full text), D1 ENA run report, D2 BioSample records, D3 BioProject
  record, D4 assembly sequence report, D5 Crossref record of P1. Missing paper: P1 (Lutgen et al. 2025, Science,
  doi 10.1126/science.ado8005), paywalled; it would settle the data statement, the per-sample taxon and population
  assignments, the 10x question and the identity of the five western cluster birds.
- Independent check: a Fable reviewer read the consequential questions from the rules and evidence (DEC6-DEC9,
  DEC11-DEC15); it agreed on all calls except SAMN42026521, where its pass-with-notes reading was adopted.
- Counts: 139 sequenced, 138 pass QC, 138 passing wild, 128 candidates, 127 selected.
- Open decisions: DEC6 (hybrid-labelled and hybrid-zone birds in the default cohort; interim retained, 92 birds),
  DEC8 (records of five western divergent-cluster birds; interim kept, birds withheld by DEC7).
- Validation: `python3 src/validate.py oenanthe-melanoleuca` reports 0 errors and 0 warnings.
- Report: `report.html` and `papers.md` regenerated and inspected (usable-count chain 139 → 138 → 138 → 128 → 127,
  collections by region with source P1, two open questions first, QC and flag tables, PCA with ten projected birds,
  relatedness, heterozygosity, populations and reanalysis notes).
