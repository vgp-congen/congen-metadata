# *Oenanthe melanoleuca* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

**17 current decisions** · 2 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC6](#dec6) | QC or identity | Should birds recorded as melanoleuca x pleschanka hybrids, or sampled in the old Caucasus-Iran hybrid zone, be withheld from the O. melanoleuca default cohort? | open |
| [DEC8](#dec8) | QC or identity | Do the records (western locality, O. melanoleuca) of SAMN42026606, SAMN42026430, SAMN42026620, SAMN42026503 and SAMN42026505 describe the DNA sequenced under them? | open |
| [DEC3](#dec3) | Data type | Are any sheet runs 10x linked reads rather than conventional WGS? | settled |
| [DEC9](#dec9) | QC or identity | Is SAMN42026634 (RO-CHE-2019-008, recorded O. melanoleuca) a recent cross between western O. melanoleuca and the divergent cluster lineage? | settled |
| [DEC15](#dec15) | QC or identity | Are any passing birds unsuitable or doubtful for ordinary population genomics? | settled |
| [DEC2](#dec2) | Other | Where were the sequenced birds born? | settled |
| [DEC4](#dec4) | Other | Is SAMN42026508 the animal the mapped assembly was built from? | settled |
| [DEC7](#dec7) | Other | What is the eight-bird cluster set apart on PC2, and how is it recorded? | settled |
| [DEC10](#dec10) | Relatedness | How do relationships calibrate in this cohort, and which can be resolved? | settled |
| [DEC11](#dec11) | Relatedness | Are GEO-CHA-2018-016 and GEO-CHA-2018-021 close relatives? | settled |
| [DEC12](#dec12) | Relatedness | Are RO-CHE-2017-002 and RO-CHE-2019-005 close relatives? | settled |
| [DEC13](#dec13) | Relatedness | How are IR-TAB-2018-009 and IR-TAB-2018-010 related? | settled |
| [DEC14](#dec14) | Relatedness | Are MN-MUR-2019-004 and RO-CHE-2019-005 related? | settled |
| [DEC16](#dec16) | Other | Which biological populations can be assigned? | settled |
| [DEC17](#dec17) | Other | Is the derived default cohort (127 of 128 candidates) defensible? | settled |
| [DEC1](#dec1) | Metadata | Which paper generated the PRJNA1128009 runs on the sample sheet? | settled |
| [DEC5](#dec5) | Metadata | Are the recorded coordinates of SAMN42026487 (GEO-VAR-2018-001) its sampling site? | settled |

## DEC6

**Should birds recorded as melanoleuca x pleschanka hybrids, or sampled in the old Caucasus-Iran hybrid zone, be withheld from the O. melanoleuca default cohort?**

QC or identity · Open by an agent · 2026-12-21 · Affects SAMN42026467-SAMN42026477; SAMN42026479-SAMN42026500; SAMN42026517-SAMN42026602; SAMN42026438; SAMN42026635

interim: no hybrid flag; retained if otherwise eligible, with the note "recorded as Oenanthe melanoleuca x Oenanthe pleschanka" on hybrid-labelled birds, a hybrid-zone note on Iranian birds and a separate Caucasus-Iran population so analysts can exclude them

**Rationale**  
POLICY 48 withholds convincing recent crossing; P2 describes a stable, old hybrid zone with gradual ancestry transitions; the labels do not separate genetically (same-site KING and PCA overlap; a first-degree pair carries both labels); but these birds carry major pleschanka-associated ancestry, which is not scattered introgression, and the rules do not say where an old hybrid swarm belongs

**Evidence**  
P2:Introduction; P2:Discussion; biosamples.tsv organism; kinship/pairs_stats.tsv; pca/pca.tsv; investigations/pontic_ancestry.py; independent reviewer reading (calls.md)  
Policy 27, 28, 48

## DEC8

**Do the records (western locality, O. melanoleuca) of SAMN42026606, SAMN42026430, SAMN42026620, SAMN42026503 and SAMN42026505 describe the DNA sequenced under them?**

QC or identity · Open by an agent · 2026-12-21 · Affects SAMN42026606; SAMN42026430; SAMN42026620; SAMN42026503; SAMN42026505

interim: unresolved; recorded localities and types kept with an attention note; the birds are withheld from the default cohort by the divergent flag ([DEC7](#dec7)) and should not represent their sites

**Rationale**  
Each is the only cluster member at its site and is genetically indistinguishable from the Pontic-coast cluster birds; a sample mix-up with one of the many Pontic-coast birds of the same project and genuine occurrence both fit; genetics alone cannot change a locality (POLICY 9); P1 Table S1 may settle it

**Evidence**  
kinship/pairs_stats.tsv; investigations/pontic_ancestry.py; D1 (project site codes); P1 (not obtained)  
Policy 9, 10, 27

## DEC3

**Are any sheet runs 10x linked reads rather than conventional WGS?**

Data type · Settled by an agent · 2026-12-21 · Affects species

All sheet runs are conventional WGS (data_type WGS, basis record); no 10x note

**Rationale**  
The BioProject says the project combines 10x and Illumina data, but no run-level linked-read evidence exists: one lib1 library per isolate, WGS/RANDOM, empty ENA construction protocols; the group's documented 10x libraries are seven other individuals (P4 Table 1). The choice cannot change any QC result (no accepted reviewer proposal on a passing sample would be affected)

**Evidence**  
runs.tsv LibraryName, LibraryStrategy; D1; P4:Table 1; [BP(PRJNA1128009)]  
Policy 11

## DEC9

**Is SAMN42026634 (RO-CHE-2019-008, recorded O. melanoleuca) a recent cross between western O. melanoleuca and the divergent cluster lineage?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMN42026634

flag: possible hybrid (about half its ancestry from the divergent Pontic-coast cluster, whose species status is unresolved); withheld from the default cohort and projected in the PCA

**Rationale**  
Cluster-allele share 0.38, midway between western (0.13-0.17) and cluster birds; heterozygous at 0.68 of 113 informative sites, above every reference bird and on each well-covered chromosome; ordinary allele balance and F argue against mixed DNA; both parental types occur at its site. Limited by 113 informative sites and no independent reference specimen

**Evidence**  
investigations/pontic_ancestry.py; kinship/samples_stats.tsv; pca/pca.tsv; independent reviewer reading  
Policy 28, 48

## DEC15

**Are any passing birds unsuitable or doubtful for ordinary population genomics?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMN42026518; SAMN42026521; SAMN42026527

All 138 rule-passing birds pass; DNA quality notes for SAMN42026521 (raw allele-imbalanced heterozygote excess), SAMN42026518 (raw heterozygote excess in a 41.5%-duplicate library) and SAMN42026527 (female Z pattern despite a male record); no concern or judgement failure; damage screen clean

**Rationale**  
Filtered genotypes of the three noted birds are ordinary for their depth and site; the anomalies are in raw calls and standard filters remove most; mixture is not supported for SAMN42026521 (homozygote other-allele measures within the range of depth neighbours); SAMN42026527 is explained by sex, not DNA quality (POLICY 44: no label change)

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/chromosome_stats.tsv; kinship/substitutions.tsv; investigations/ab_skew_by_chromosome.py; investigations/het_by_chromosome.py; qc_report.tsv; independent reviewer reading  
Policy 23, 39, 47, 44

## DEC2

**Where were the sequenced birds born?**

Other · Settled by an agent · 2026-12-21 · Affects species

wild for all 139 (type_basis record; paper for the genome individual SAMN42026508)

**Rationale**  
Population-wide field sampling of breeding-range birds across eight countries, each with its own field coordinates and collection year; no captive or translocated origin is described or plausible; the reference bird was freshly sampled in the wild (P3)

**Evidence**  
[BP(PRJNA1128009)]; biosamples.tsv lat lon, collection date, tissue; P2:Introduction; P3:Methods  
Policy 19, 6

## DEC4

**Is SAMN42026508 the animal the mapped assembly was built from?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN42026508

Yes: genome sample, never a default-cohort candidate

**Rationale**  
Isolate GR-GAL-2019-014-REF names the reference specimen GR-GAL-2019-014 (reference BioSample SAMN33408179, male); zero filtered homozygous-ALT calls, as expected only for the genome individual

**Evidence**  
reference_biosample.tsv; biosamples.tsv isolate; kinship/samples_stats.tsv filtered_hom_alt_rate; P3:Methods  
Policy 38

## DEC7

**What is the eight-bird cluster set apart on PC2, and how is it recorded?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN42026606; SAMN42026430; SAMN42026620; SAMN42026503; SAMN42026505; SAMN42026436; SAMN42026630; SAMN42026632

A genetically distinct lineage, not a batch artifact: flag: genetically divergent (another species or a highly structured population) for all eight; QC pass; no other-species call

**Rationale**  
Near-zero KING among members but -0.17 to -0.34 with western and -0.10 to -0.24 with Iranian birds; nine shared private ALT alleles (random 8-bird sets at most 2); divergence spread over all chromosomes; east-type alleles at about 0.6 of informative sites, which dropout cannot create; no independent identification names a species; three are Pontic-coast birds where P2 places a pleschanka sister lineage

**Evidence**  
kinship/pairs_stats.tsv; pca exploratory fit (calls.md); investigations/cluster_private_alleles.py; investigations/cluster_batch_check.py; investigations/pontic_ancestry.py; P2:Results; independent reviewer reading  
Policy 27, 48, 10, 23

## DEC10

**How do relationships calibrate in this cohort, and which can be resolved?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN42026473; SAMN42026476; SAMN42026601; SAMN42026602; SAMN42026620; SAMN42026630; SAMN42026632

Background filtered KING is region-dependent (within Iran median 0.019, 99th percentile 0.049; Georgia 0.007/0.053; west -0.026/0.039; between regions negative); two pairs are clearly first-degree, one deep Iranian pair is a weaker relative, all other leads are background; whole-row shifts are explained by the divergent cluster; one bird has no scorable partner

**Rationale**  
Filtered KING and IBS0 against within-region distributions, stable across dp6/dp10, transversion and whole-panel settings

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/whole/pairs_stats.tsv; kinship/samples_stats.tsv  
Policy 25, 34, 41

## DEC11

**Are GEO-CHA-2018-016 and GEO-CHA-2018-021 close relatives?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN42026473; SAMN42026476

close relative (likely first-degree), separate; SAMN42026476 kept in the default cohort, SAMN42026473 left out

**Rationale**  
KING 0.288 (0.27-0.31 across settings), IBS0 0.0018 against a background near 0.011; same site and year

**Evidence**  
kinship/pairs_stats.tsv; kinship/whole/pairs_stats.tsv; [K(SAMN42026473,SAMN42026476)=0.218]  
Policy 41

## DEC12

**Are RO-CHE-2017-002 and RO-CHE-2019-005 close relatives?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN42026630; SAMN42026632

close relative (parent-offspring pattern), separate; both are already outside the default cohort as divergent-cluster members

**Rationale**  
KING 0.232 with one opposite homozygote in 7222 joint sites; stable across settings; same site two years apart

**Evidence**  
kinship/pairs_stats.tsv; kinship/whole/pairs_stats.tsv  
Policy 41

## DEC13

**How are IR-TAB-2018-009 and IR-TAB-2018-010 related?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN42026601; SAMN42026602

more distant relative (second degree or weaker, probably about third), record; no sample cost

**Rationale**  
KING 0.092 stable 0.081-0.098 over 47431 joint sites at 55-63x; IBS0 about 80% of background; far from first degree

**Evidence**  
kinship/pairs_stats.tsv  
Policy 41

## DEC14

**Are MN-MUR-2019-004 and RO-CHE-2019-005 related?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN42026620; SAMN42026632

uncertain, leaning to a weak tie or none; record

**Rationale**  
KING 0.077 filtered but 0.02-0.16 across settings on sparse joint calls between two shallow divergent-cluster birds recorded 750 km apart

**Evidence**  
kinship/pairs_stats.tsv  
Policy 41, 34

## DEC16

**Which biological populations can be assigned?**

Other · Settled by an agent · 2026-12-21 · Affects species

Two: Western O. melanoleuca (39) and the Caucasus-Iran hybrid zone (90); the divergent cluster, the possible hybrid and the failing bird are unassigned

**Rationale**  
PC1 cline and KING structure; P2 hybrid-zone description; the cluster is not assigned because its members' origin is unresolved ([DEC8](#dec8))

**Evidence**  
pca/pca.tsv; kinship/pairs_stats.tsv; P2:Introduction  
Policy 42

## DEC17

**Is the derived default cohort (127 of 128 candidates) defensible?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN42026473; SAMN42026476

Yes, no selection.tsv changes: one first-degree relative removed; no over-sampled extended family; both populations represented

**Rationale**  
Only two first-degree pairs (one inside the excluded cluster); weaker ties are isolated pairs; background kinship in Iranian sites reflects shared local ancestry, not families

**Evidence**  
unrelated.tsv; pairs.tsv; kinship/pairs_stats.tsv  
Policy 14, 41

## DEC1

**Which paper generated the PRJNA1128009 runs on the sample sheet?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA1128009

Lutgen et al. 2025 Science (P1), linked by sample_match; the paper itself was not obtained, so its data statement and sample table are unverified

**Rationale**  
BioProject topic matches P1; same institute and authors; P2 by overlapping authors attributes the PRJNA1128009 WGS data to P1; timing fits

**Evidence**  
P1 (not obtained); P2:Data availability; P2:Methods; D1; D2; D3; D5; [BP(PRJNA1128009)]; calls.md "Source paper"  
Policy 2, 12

## DEC5

**Are the recorded coordinates of SAMN42026487 (GEO-VAR-2018-001) its sampling site?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMN42026487

No: coordinates omitted, country Georgia kept

**Rationale**  
The point is identical to that of GEO-VVI-2018-007 (SAMN42026499) and about 270 km east of the other GEO-VAR birds; either the point or the site code was copied wrongly and neither can be corrected

**Evidence**  
biosamples.tsv lat lon of SAMN42026487, SAMN42026499 and the other GEO-VAR records  
Policy 9
