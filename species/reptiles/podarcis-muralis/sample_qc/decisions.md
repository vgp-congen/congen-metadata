# *Podarcis muralis* · Review decisions

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

**11 current decisions** · 1 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC10](#dec10) | Relatedness | Are the AS18 records reconcilable, or does the RO-labelled copy make them conflict (SPEC 7.4 conflict would drop every copy of the genome)? | open |
| [DEC2](#dec2) | Duplicates | Which BioSamples carry the same genome, and which record represents each? | settled |
| [DEC7](#dec7) | QC or identity | Should the haploid-like (filtered F 0.95) TK animal enter the default cohort, and is its DNA quality adequate? | settled |
| [DEC1](#dec1) | Relatedness | How do filtered KING, IBS0 and k0 separate relatives from background in this cohort? | settled |
| [DEC3](#dec3) | Relatedness | Which pairs are likely first-degree relatives, to be separated in the default cohort? | settled |
| [DEC4](#dec4) | Other | Where did the 114 Swiss animals of PRJEB63068 come from? | settled |
| [DEC5](#dec5) | Other | Which origin does the record named RO (P3 site Rome) describe? | settled |
| [DEC8](#dec8) | Other | Does PE60's allele-balance and homozygote pattern affect its use? | settled |
| [DEC9](#dec9) | Other | Is the 757-763 family over-sampled enough to thin beyond separating its first-degree trio? | settled |
| [DEC11](#dec11) | Other | Which biological populations can be assigned? | settled |
| [DEC6](#dec6) | Metadata | Which coordinates describe P3 site KOP? | settled |

## DEC10

**Are the AS18 records reconcilable, or does the RO-labelled copy make them conflict (SPEC 7.4 conflict would drop every copy of the genome)?**

Relatedness · Open by an agent · 2026-12-21 · Affects SAMN18354892; SAMN36866732; SAMN37118866

interim: compatible. The RO record is P3's resubmission, under its site code, of AS18's 2021 run (same library name and yield); only the site P3 assigned differs, and three accounts agree on Assergi. Keep SAMN37118866. The independent reviewer read the place as a conflict but would not drop both; whether one mislabelled third copy taints the set is left to a human.

**Rationale**  
documented resubmission history; reviewer disagreement on the records label

**Evidence**  
runs.tsv; P2; P3 Table S2; D1; calls.md "Duplicate submissions"  
Policy 22, 51

## DEC2

**Which BioSamples carry the same genome, and which record represents each?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN18354891; SAMN36866724; SAMN18354892; SAMN36866732; SAMN37118866; SAMN18354893; SAMN36866730; SAMN18354894; SAMN36866727; SAMN37118889; SAMN36866726; SAMN37118886; SAMN36866736; SAMN37118920

Same genome for six sets (one sequencing run submitted two or three times): keep SAMN36866724 (M151; over SAMN18354891 by lower missingness), SAMN37118866 (AS18), SAMN18354893 (DB13473; lower accession), SAMN37118889 (NL24), SAMN37118886 (LE42), SAMN37118920 (PE54); the other copies fail as duplicates.

**Rationale**  
identical library names and run yields; KING 0.5, no opposite homozygotes; SPEC 7.4 tie rule

**Evidence**  
runs.tsv LibraryName and bases; kinship/pairs_stats.tsv; P2 Supplementary Table 1; P3 Table S2; D1; calls.md "Duplicate submissions"  
Policy 13, 22, 34, 51

## DEC7

**Should the haploid-like (filtered F 0.95) TK animal enter the default cohort, and is its DNA quality adequate?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMN36866735

Pass with a DNA quality note and include (selection.tsv): its F is stable across filters (raw 0.92 to tv 0.95), not depth dropout, and follows the divergence gradient of a panel ascertained in other lineages (AQF 0.56, GRC 0.77, PEN 0.86, TK 0.95); allele-balance and Ti/Tv extremes rest on about 100 deep heterozygotes and track the same gradient; wild, no duplicate or relative. No divergent flag: P3 treats it as a P. muralis lineage.

**Rationale**  
POLICY 43 review; independent reviewer agreed

**Evidence**  
kinship/samples_stats.tsv; P3; calls.md "DNA quality" and "Haploid-like review"  
Policy 43, 41, 23

## DEC1

**How do filtered KING, IBS0 and k0 separate relatives from background in this cohort?**

Relatedness · Settled by an agent · 2026-12-21 · Affects species

Calibrate within genetic clusters and sampling groups, not species-wide: KING-robust and k0 are strongly biased by lineage structure (species median filtered KING -0.52, between-lineage pairs to -15) and by low heterozygosity in western Swiss and divergent animals. Outside reviewed relatives no pair exceeds filtered KING 0.08; first-degree pairs stand 0.15-0.3 above their group and have k0 at or below about 0.3 of the local unrelated level; second-degree ties have KING 0.1-0.16 with k0 about 0.4-0.5 of it. Six documented duplicate submissions give KING 0.5 and zero opposite homozygotes. In the most homozygous Swiss demes k0 is low for all pairs and cannot mark relatives alone.

**Rationale**  
within-group distributions, documented duplicates as positive controls, depth sensitivity

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/comparison_groups.tsv; known_pairs.tsv; calls.md "Kinship calibration"  
Policy 25, 34, 41

## DEC3

**Which pairs are likely first-degree relatives, to be separated in the default cohort?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMEA113594757; SAMEA113594759; SAMEA113594760; SAMEA113594762; SAMEA113594764; SAMEA113594769; SAMEA113594770; SAMEA113594773; SAMEA113594774; SAMEA113594778; SAMN49742218; SAMN49742219

Separate: SAMEA113594773-SAMEA113594778 (parent-offspring level), SAMN49742218-SAMN49742219, the full-sibling trio SAMEA113594757/SAMEA113594759/SAMEA113594760, and SAMEA113594764-SAMEA113594774 (uncertain, leans first-degree). Record only: SAMEA113594757-SAMEA113594762 and SAMEA113594769-SAMEA113594770 (uncertain, lean weaker) and 14 second-degree or weaker ties (pairs.tsv).

**Rationale**  
k0 and IBS0 against local unrelated baselines, KING excess over group, family consistency; independent review agreed

**Evidence**  
kinship/pairs_stats.tsv; [DEC1](#dec1); calls.md "Relatives"; independent review in calls.md  
Policy 41

## DEC4

**Where did the 114 Swiss animals of PRJEB63068 come from?**

Other · Settled by an agent · 2026-12-21 · Affects PRJEB63068

wild (possible): no source describes the sampling; a population-genomic resequencing project with country, field-season collection dates and 3-25 animals per date points to field sampling of free-living lizards, but a captive-held origin is not excluded.

**Rationale**  
records and BioProject only; no paper found

**Evidence**  
[BP(PRJEB63068)] records; D4; bioprojects.tsv searched; calls.md "Sample type"  
Policy 6, 19

## DEC5

**Which origin does the record named RO (P3 site Rome) describe?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN36866732

Assergi (judgement): the run is AS18's, placed at Assergi by P2, by its PRJNA1008404 record and by P1's dataset; coordinates of P1 population AS; the RO label is noted in location_notes and attention.

**Rationale**  
three agreeing accounts against one site label

**Evidence**  
P2 Supplementary Table 1; P3 Table S2; D1 PopsLocs.csv and WGS_149ind_assignment.csv; R(SAMN37118866) birth_location  
Policy 9

## DEC8

**Does PE60's allele-balance and homozygote pattern affect its use?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN37118921

Pass with a DNA quality note: the upper end of a milder pattern shared by five of six Peccoli samples, symmetric tails, ordinary heterozygosity, F, Ti/Tv and missingness, no single donor; no concern or failure. The other Peccoli samples pass without notes.

**Rationale**  
comparison with Tuscany group and site-mates; independent reviewer agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; calls.md "DNA quality"  
Policy 23, 39, 47

## DEC9

**Is the 757-763 family over-sampled enough to thin beyond separating its first-degree trio?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA113594757; SAMEA113594758; SAMEA113594759; SAMEA113594760; SAMEA113594762; SAMEA113594763

No: after one trio member is kept, three family members (758, 762, 763) remain with second-degree or weaker ties among 20 animals of that sampling day; the site is unknown and the ties are few.

**Rationale**  
POLICY 41 extended-family review; independent reviewer agreed

**Evidence**  
kinship/pairs_stats.tsv; [DEC3](#dec3); calls.md "Relatives"  
Policy 41

## DEC11

**Which biological populations can be assigned?**

Other · Settled by an agent · 2026-12-21 · Affects species

Seven: central Italian lineage (99) and Southern Alps lineage (49) from P1's lineage assignments; Ohio introduced population (22) and Lake Garda (6) from P4; three Swiss genetic clusters (western lineage 54, Italian lineage 16, Alpine 18) from the report PCA. Left unassigned: 26 admixed Swiss animals, the single-site P2/P3 lineage animals, the Pyrenean genome individual (SAMN10786390), the South Tyrol outgroup (SAMN53186228) and the failing duplicate copies.

**Rationale**  
study lineage assignments and report PCA clusters; POLICY 42

**Evidence**  
P1; D1 PopsLocs.csv and WGS_149ind_assignment.csv; P4; pca/pca.tsv; populations.tsv; calls.md "Populations"  
Policy 42

## DEC6

**Which coordinates describe P3 site KOP?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMN36866725

None: P3 gives KOP at 42.5488 N (Table S2) and 45.5488 N (Table S1) with the same decimals (Italy or Slovenia); the entry error cannot be placed, so place and coordinates stay empty.

**Rationale**  
conflicting entries in one paper, no site name

**Evidence**  
P3 Tables S1 and S2  
Policy 9
