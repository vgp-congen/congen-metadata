# *Phoxinus phoxinus* · Review decisions

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

**9 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC5](#dec5) | Duplicates | Are the fin-clip, skin-swab and gill-swab samples of one fish the same genome, and which copy is retained? | settled |
| [DEC6](#dec6) | Duplicates | Can the three AN23 records describe one fish when the fin record says female and the gill and skin records say male? | settled |
| [DEC2](#dec2) | Sample type | What is the sample type of the PRJNA1166076 fish? | settled |
| [DEC3](#dec3) | Sample type | What is the sample type of the PRJNA1288365 fish? | settled |
| [DEC9](#dec9) | Sample type | Which passing wild fish form the default cohort, pruned for close relatives? | settled |
| [DEC4](#dec4) | QC or identity | Are the PRJNA1166076 fish ordinary Phoxinus phoxinus, another species, hybrids, or genetically divergent? | settled |
| [DEC7](#dec7) | QC or identity | Does any sample need a DNA quality concern or a failure by judgement? | settled |
| [DEC1](#dec1) | Relatedness | How do relationships read in this cohort, and which can be resolved? | settled |
| [DEC8](#dec8) | Other | Which biological populations can be assigned? | settled |

## DEC5

**Are the fin-clip, skin-swab and gill-swab samples of one fish the same genome, and which copy is retained?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN43956783; SAMN43956784; SAMN43956789; SAMN43956790; SAMN43956791; SAMN43956792; SAMN43956793; SAMN43956794; SAMN43956797; SAMN43956798; SAMN43956799; SAMN43956800; SAMN43956801; SAMN43956802; SAMN43956803; SAMN43956804; SAMN43956805; SAMN43956807; SAMN43956808; SAMN43956813; SAMN43956814; SAMN43956815; SAMN43956816

Same genome at high confidence for all 13 documented pairs; records match. Retained by higher mean depth: SAMN43956784 (AN02_skin), SAMN43956790 (AN09_skin), SAMN43956791 (AN10_fin), SAMN43956793 (AN11_fin), SAMN43956797 (AN17_fin), SAMN43956800 (AN18_skin), SAMN43956801 (AN23_fin), SAMN43956805 (AN24_gill), SAMN43956807 (AN25_gill), SAMN43956813 (AN32_fin), SAMN43956816 (AN33_skin); the other 12 copies fail as duplicates.

**Rationale**  
documented same-fish sampling and identical genotypes

**Evidence**  
P1 Methods and Supplementary material 1; BioSample isolate; kinship/known_pairs.tsv; pairs.tsv; kinship/pairs_stats.tsv; qc_report.tsv mean_depth; Fable review (calls.md)  
Policy 13, 22, 34

## DEC6

**Can the three AN23 records describe one fish when the fin record says female and the gill and skin records say male?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN43956801; SAMN43956802; SAMN43956803

Yes: records match by fish ID and P1's documented design, with every other field identical; the sex discrepancy is a recording error in one or two records, left unresolved (not used in type, provenance or QC). Keep SAMN43956801 by depth; its record's sex is the minority value, flagged in attention.

**Rationale**  
shared fish ID and documented design; sex unused in review

**Evidence**  
BioSample sex, isolate, geo_loc_name, collection_date; P1 Methods; pairs.tsv  
Policy 22, 51

## DEC2

**What is the sample type of the PRJNA1166076 fish?**

Sample type · Settled by an agent · 2026-12-21 · Affects PRJNA1166076

wild (type_basis paper): P1 electrofished them in streams and killed them for sampling; no source mentions hatchery-reared minnows, and fish of introduced stock born in a stream would still be wild. No introduced-population note: no source states one for these streams.

**Rationale**  
paper sampling description

**Evidence**  
P1 Methods; P1 Supplementary material 1; BioSample isolate and geo_loc_name; D5 abstract  
Policy 19

## DEC3

**What is the sample type of the PRJNA1288365 fish?**

Sample type · Settled by an agent · 2026-12-21 · Affects PRJNA1288365

wild (type_basis paper): P2 caught them "in natural populations in their known range" by electrofishing (Sieg system) or bottle traps, angling and dip nets (Meuse) and euthanised them directly after capture; P2 Supplementary Table 1 matches every voucher and run.

**Rationale**  
paper sampling description

**Evidence**  
P2 Methods; P2 Supplementary Table 1; BioSample specimen voucher, lat lon, geo loc name  
Policy 19

## DEC9

**Which passing wild fish form the default cohort, pruned for close relatives?**

Sample type · Settled by an agent · 2026-12-21 · Affects species

The 26 PRJNA1288365 fish: all pass QC, are wild and unrelated at the first-degree level; the 16 retained PRJNA1166076 fish are withheld by the genetically divergent flag ([DEC4](#dec4)). No extended-family thinning is needed.

**Rationale**  
eligibility rules; no separate links among distinct fish

**Evidence**  
unrelated.tsv; [DEC1](#dec1); [DEC4](#dec4); [DEC5](#dec5)  
Policy 14, 41

## DEC4

**Are the PRJNA1166076 fish ordinary Phoxinus phoxinus, another species, hybrids, or genetically divergent?**

QC or identity · Settled by an agent · 2026-12-21 · Affects PRJNA1166076

flag: genetically divergent (another species or a highly structured population) on all 28 samples (16 fish). Not other species: no source identifies these fish (record P. phoxinus; P1 table "Phoxinus sp."), and the comparison with identified P. csikii is mitochondrial only, with mitochondrial capture shown possible by AN23. No hybrid flag: no fish shows an F1- or backcross-like pattern; the Holzbach fish are intermediate but cluster with the other streams.

**Rationale**  
divergence beyond the within-species structure calibrated on mitogenome-confirmed P. phoxinus; P. csikii-type mtDNA; species identity unresolved

**Evidence**  
investigations/divergence.py (FST 0.09–0.21 vs 0.012); investigations/mito_alleles.py with D6; P2 Results and Discussion; D5 abstract; P1 Supplementary material 1; pipeline PCA; Fable review (calls.md)  
Policy 27, 28, 48, 50

## DEC7

**Does any sample need a DNA quality concern or a failure by judgement?**

QC or identity · Settled by an agent · 2026-12-21 · Affects species

No. All 54 pass the fixed criteria (F_MISS ≤ 0.150, mean depth ≥ 8.47) and the genotype-level diagnostics lie within their comparison groups. SAMN43956794 (AN11_skin) has weak genotype support (median genotype depth 7 at mean depth 15.66; 24973 filtered calls) but fails anyway as a duplicate copy of SAMN43956793, so no separate DNA quality outcome is needed.

**Rationale**  
fixed criteria and comparison groups

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/comparison_groups.tsv; kinship/substitutions.tsv; qc_report.tsv  
Policy 23, 47

## DEC1

**How do relationships read in this cohort, and which can be resolved?**

Relatedness · Settled by an agent · 2026-12-21 · Affects species

Same-genome copies stand apart (filtered KING 0.4906–0.4955, 0–1 opposite homozygotes in 22137–60612 joint sites); every other pair has filtered KING ≤ 0.0198 with within-project IBS0 0.019–0.035, so no first- or second-degree relative is supported among distinct fish. The two BioProjects are strongly differentiated, which pushes between-project KING to −0.17 to −0.40 and inflates filtered F of PRJNA1288365 fish in the joint cohort (0.16–0.25; 0.02 against their own background); compare pairs within a project. No whole-row shifts.

**Rationale**  
kinship calibration

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/whole/; --background runs on each project (calls.md, kinship); P1; P2  
Policy 25, 34

## DEC8

**Which biological populations can be assigned?**

Other · Settled by an agent · 2026-12-21 · Affects species

Three: Sieg-system P. phoxinus (20 PRJNA1288365 fish from Agger, Naafbach and Sülz), Meuse P. phoxinus (6 fish from Anger and Mouzon), and the Rhenish Massif streams lineage (16 PRJNA1166076 fish, one population with stream-level structure; Holzbach fish intermediate).

**Rationale**  
P2 drainage clustering and drainage-specific sex loci; FST and PCA

**Evidence**  
P2 Results; investigations/divergence.py; pca/; populations.tsv  
Policy 42
