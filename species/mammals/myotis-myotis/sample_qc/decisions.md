# *Myotis myotis* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

**12 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC2](#dec2) | Duplicates | Is SAMN07678038 (US100, Zoonomia DISCOVAR) the same animal as the reference individual SAMN14734277 (mMyoMyo1, MMY2607), and what follows? | settled |
| [DEC1](#dec1) | Relatedness | How does kinship calibrate in this cohort, and are any measured pairs related closely enough to matter? | settled |
| [DEC3](#dec3) | Other | What kind of sequencing is the sheet run SRR11732436 of the reference individual? | settled |
| [DEC4](#dec4) | Other | Are the current genotypes of MMY243 (SAMN37977959) usable for ordinary population genomics? | settled |
| [DEC5](#dec5) | Other | What do the genotypes of MMY4 (SAMN37977960) say about its identity and relationships? | settled |
| [DEC6](#dec6) | Other | Which sex and roost apply to the two Brittany recombination-map bats, given that P3 and the BioSamples disagree? | settled |
| [DEC7](#dec7) | Other | Where were the seven Czech bats born? | settled |
| [DEC8](#dec8) | Other | Where were the two Brittany recombination-map bats born? | settled |
| [DEC9](#dec9) | Other | Where was the reference bat (sequenced twice, as US100 and mMyoMyo1) born? | settled |
| [DEC10](#dec10) | Other | Does the X-chromosome signal of Myomyo_12 (recorded female) change its record? | settled |
| [DEC12](#dec12) | Other | Which biological populations can be assigned? | settled |
| [DEC11](#dec11) | Metadata | Which papers generated the runs of PRJNA399444 and PRJNA1031993, which no data statement names? | settled |

## DEC2

**Is SAMN07678038 (US100, Zoonomia DISCOVAR) the same animal as the reference individual SAMN14734277 (mMyoMyo1, MMY2607), and what follows?**

Duplicates · Settled by an agent · 2026-12-22 · Affects SAMN07678038; SAMN14734277

Same genome, high confidence: same_animal yes, records compatible, outcome not needed because SAMN14734277 fails independently as non-WGS ([DEC3](#dec3)). SAMN07678038 keeps its QC pass, takes the genome sample note and so leaves the default cohort (POLICY 38); its provenance is the reference bat's (France: Limerzel, basis judgement).

**Rationale**  
plink KING 0.452; scratch run with the Hi-C library: 0 opposite homozygotes on 57,235 filtered joint sites, KING 0.490, hetconc 0.984, discordance 0.038; both have almost no homozygous-ALT calls against the assembly (0.0004 vs about 0.085), which a parent or offspring could not show; X depth female; no record conflicts. P3 calls the run another individual, an untested assumption. Independent reviewer agreed.

**Evidence**  
plink.king; kinship/samples_stats.tsv; scratch run (calls.md Identity of US100); P1:Supplementary Table 1; P2:Supplementary Information 1.1; P3:STAR Methods; biosamples.tsv  
Policy 13, 22, 38, 46, 51

## DEC1

**How does kinship calibrate in this cohort, and are any measured pairs related closely enough to matter?**

Relatedness · Settled by an agent · 2026-12-22 · Affects species

No relatives among the measured bats. The seven Czech bats from one hibernation site give filtered KING -0.043 to -0.024 and IBS0 0.029-0.032 for all 21 pairs with no pair set apart at DP6, filtered or DP10; France-Czech pairs are -0.059 to -0.072 (SAMN07678038) and SAMN37977959 pairs are pushed lower (-0.059 to -0.089) by its heterozygote excess. SAMN37977960 pairs are uninterpretable (divergent genotypes, 3.7x). The only same-genome pair (SAMN07678038 with the Hi-C library SAMN14734277) lies outside the cohort ([DEC2](#dec2)). About 36% of the QC SNPs are polymorphic only because of SAMN37977960; without them KING and allele-balance measures are unchanged and filtered F of ordinary bats falls from about 0.29 to 0.00-0.07, so the high pipeline F is a panel artefact, not inbreeding.

**Rationale**  
Filtered KING, IBS0, hetconc, discordance and DP sensitivity for all 45 pairs, compared within the Czech site and between regions; private-site sensitivity run

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/whole/pairs_stats.tsv; plink.king; sensitivity run --drop-private-of SAMN37977960 (calls.md Kinship calibration)  
Policy 25, 34, 41, 45

## DEC3

**What kind of sequencing is the sheet run SRR11732436 of the reference individual?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN14734277

non-WGS: Hi-C/Chicago (Phase Genomics Hi-C); fails QC and is left out of the kinship cohort. SRA strategy WGS is wrong for this run.

**Rationale**  
Library name mMyoMyo1_HIC_Phase, ENA experiment title and design description name Hi-C from Phase Genomics, and P2 Supplementary Table 28 Hi-C statistics match the run volume; P3 lists the run as Hi-C data. Independent reviewer agreed.

**Evidence**  
runs.tsv; D2:SRX8291577; P2:Supplementary Information 1.2.6; P2:Supplementary Table 28; P3:Key resources table  
Policy 4, 24

## DEC4

**Are the current genotypes of MMY243 (SAMN37977959) usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN37977959

Fail by judgement: widespread allele-balance distortion with excess low-fraction private heterozygotes. Cause unknown; mixed DNA is not established.

**Rationale**  
Against six depth-matched bats: allele-balance shift 0.146 vs 0.018-0.030, low tail 0.169 vs 0.032-0.046, second mode at 10-25% ALT, private sites 6,156 vs 1,775-1,940 with 45% of private heterozygotes outside 20-80%, filtered heterozygosity 0.203 vs 0.160-0.165 (het_ratio 1.18), F well below peers; on every autosome, at DP10, strict and Tv-only settings; not damage, not the population (the other Brittany bat is ordinary), not hybrid ancestry (unbalanced, private). Independent reviewer agreed (moderate confidence; pass with concern the alternative).

**Evidence**  
kinship/samples_stats.tsv; kinship/het_hist.tsv; kinship/chromosome_stats.tsv; kinship/substitutions.tsv; kinship/hom_bins.tsv; kinship/qc_comparisons.tsv; investigations/divergent_allele_sharing.py; reviews.json; calls.md MMY243 DNA quality  
Policy 23, 47

## DEC5

**What do the genotypes of MMY4 (SAMN37977960) say about its identity and relationships?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN37977960

flag: genetically divergent (another species or a highly structured population) and flag: insufficient kinship information; no other species named; it already fails the fixed criteria (depth, missingness).

**Rationale**  
Homozygous ALT at 88% of filtered calls (others 8.5%), IBS0 0.87 with every partner, 34,332 private panel sites, 75% mapping and 0.88 Gb covered; no independent identification of another species (organism Myotis myotis; the M. blythii title is a project-wide template fill). Independent reviewer agreed.

**Evidence**  
kinship/samples_stats.tsv; kinship/pairs_stats.tsv; qc_report.tsv; D1:filereport_PRJNA1031993.tsv; P3:STAR Methods  
Policy 25, 27, 48

## DEC6

**Which sex and roost apply to the two Brittany recombination-map bats, given that P3 and the BioSamples disagree?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN37977959; SAMN37977960

Keep the record labels and sexes; record only the region common to both accounts (France: Brittany) for both bats, with both roost accounts in location_notes and the sex conflict in attention.

**Rationale**  
P3 gives MMY243 male from Beganne and MMY4 female; the BioSamples give MMY243 female from Ferel and MMY4 male from Beganne; X depth of SAMN37977959 (0.93) indicates two X copies as its record says, SAMN37977960 is too shallow; a sex-associated signal alone cannot correct a label. Neither bat passes QC, so no eligibility changes.

**Evidence**  
P3:STAR Methods; biosamples.tsv; kinship/chromosome_stats.tsv  
Policy 9, 44

## DEC7

**Where were the seven Czech bats born?**

Other · Settled by an agent · 2026-12-22 · Affects PRJNA1051501

wild, type_basis paper: P4 Table S1 lists each by code and run with collection location Simon a Juda Mine, Moravia; the records give wing punches taken at the mine on 2018-03-20.

**Rationale**  
Field sampling at a hibernation site described per sample by the generating paper and records; no source suggests captivity

**Evidence**  
P4:Table S1; P4:Methods; biosamples.tsv  
Policy 19

## DEC8

**Where were the two Brittany recombination-map bats born?**

Other · Settled by an agent · 2026-12-22 · Affects PRJNA1031993

wild, type_basis paper: P3 caught the bats in harp traps leaving their roosts in 2013, took wing biopsies and released them; MMY243 and MMY4 are named.

**Rationale**  
Direct sampling description in the generating paper, matched by bat ID

**Evidence**  
P3:STAR Methods; biosamples.tsv; D2  
Policy 19

## DEC9

**Where was the reference bat (sequenced twice, as US100 and mMyoMyo1) born?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN07678038; SAMN14734277

wild, type_basis paper: P2 describes a female from Limerzel taken to a bat rescue centre and euthanized in 2015, the BioProject says wild caught, and P1 lists the US100 genome as from a wild population.

**Rationale**  
Paper and BioProject statements for the same animal ([DEC2](#dec2))

**Evidence**  
P1:Supplementary Table 3; P2:Reporting Summary; P2:Supplementary Information 1.1; BP(PRJNA628559)  
Policy 19, 30

## DEC10

**Does the X-chromosome signal of Myomyo_12 (recorded female) change its record?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN38777296

No change: keep the recorded sex and note in attention that X depth (0.50) and heterozygosity (0.073) match the recorded male SAMN38777305, a possible sex-record error.

**Rationale**  
A sex-associated signal alone never changes a sex label or declares a swap; the bat is otherwise ordinary and from the same site, so eligibility is unaffected

**Evidence**  
kinship/chromosome_stats.tsv; biosamples.tsv; P4:Table S1  
Policy 44

## DEC12

**Which biological populations can be assigned?**

Other · Settled by an agent · 2026-12-22 · Affects PRJNA1051501

One population, Moravia (Czech Republic), for the seven Czech bats; the French bats stay unassigned.

**Rationale**  
Single sampling site and no internal genetic structure (PCA, uniform KING); one passing French bat cannot test a France-Czech split and no source gives a published grouping; geography alone is not enough

**Evidence**  
pca/pca.tsv; pca/pca_axes.tsv; kinship/pairs_stats.tsv; P4:Table S1  
Policy 42

## DEC11

**Which papers generated the runs of PRJNA399444 and PRJNA1031993, which no data statement names?**

Metadata · Settled by an agent · 2026-12-22 · Affects PRJNA399444; PRJNA1031993

PRJNA399444: P1 (Zoonomia) by sample match. PRJNA1031993: P3 (Foley et al. 2024) by sample match, although P3 names PRJNA1035163.

**Rationale**  
P1 lists the BioSample and DISCOVAR method matching the run; P3 has the project title, names MMY243 and MMY4 for the recombination map, and matches platform, library, year and collectors

**Evidence**  
P1:Supplementary Table 1; P1:Methods; P3:Data and code availability; P3:STAR Methods; D1; D2; D3  
Policy 2
