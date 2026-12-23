# *Ovis canadensis* · Review decisions

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

**15 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC2](#dec2) | Data type | Were the six PRJNA277231 samples pooled from several animals? | settled |
| [DEC5](#dec5) | Sample type | What is the sample type of the six PRJNA764308 bighorns? | settled |
| [DEC6](#dec6) | Sample type | What is the sample type of the three PRJNA160933 (ISGC) bighorns? | settled |
| [DEC7](#dec7) | Sample type | What is the sample type of the Zoonomia BS48 animal (San Diego Zoo Frozen Zoo KB11339)? | settled |
| [DEC8](#dec8) | Sample type | What is the sample type of the DNA Zoo Cryo-Zoo fibroblast sample, and is it a long-term cell line? | settled |
| [DEC1](#dec1) | QC or identity | How are kinship values calibrated for this species, and which relationships can be resolved? | settled |
| [DEC9](#dec9) | Relatedness | Are SAMN21500166 and SAMN21500168 likely first-degree relatives? | settled |
| [DEC10](#dec10) | Relatedness | Are SAMN21500167 and SAMN21500168 likely first-degree relatives? | settled |
| [DEC11](#dec11) | Other | Does the broader heterozygote allele balance of the ISGC samples and of BS48 affect their use? | settled |
| [DEC14](#dec14) | Relatedness | What default cohort, pruned for close relatives, is proposed? | settled |
| [DEC15](#dec15) | Other | Which biological populations are supported? | settled |
| [DEC3](#dec3) | Metadata | Which paper generated the PRJNA277231 runs? | settled |
| [DEC4](#dec4) | Metadata | Which paper generated the PRJNA399410 run? | settled |
| [DEC12](#dec12) | Metadata | Which provenance does the source paper support for the six PRJNA764308 bighorns? | settled |
| [DEC13](#dec13) | Metadata | How should the conflict between the source's recorded sex (male) and female-like X and Y genotypes be handled? | settled |

## DEC2

**Were the six PRJNA277231 samples pooled from several animals?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN03387928-SAMN03387933

Yes: each BioSample is pooled DNA of 8-11 animals sequenced as one library, so pool_seq = yes and the samples fail QC.

**Rationale**  
Direct per-sample description plus pooled library design text

**Evidence**  
biosamples.tsv descriptions and pool id; D2 SRX899955 DESIGN_DESCRIPTION; runs.tsv LibraryName  
Policy 31

## DEC5

**What is the sample type of the six PRJNA764308 bighorns?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMN21500164-SAMN21500169

wild (possible): sampled at one point in the native range by a wild-sheep researcher, but the source gives no capture or herd description and uses "Wild type" for every wild species, including animals outside the native range.

**Rationale**  
Evidence favours a natural population; a held herd is not excluded; independent reviewer agreed

**Evidence**  
P1 Supplementary Data 1 (sample info) and Methods; BioSample strain, age; calls.md  
Policy 6, 19

## DEC6

**What is the sample type of the three PRJNA160933 (ISGC) bighorns?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMN01000746-SAMN01000748

unknown: no record, paper or consortium metadata gives an origin, and nothing favours wild over captive.

**Rationale**  
No origin evidence after searching; consortium metadata says unknown; independent reviewer agreed

**Evidence**  
biosamples.tsv; BP(PRJNA160933); D2; D4; bioprojects.tsv searched  
Policy 6, 54

## DEC7

**What is the sample type of the Zoonomia BS48 animal (San Diego Zoo Frozen Zoo KB11339)?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMN07678102

unknown: the source study gives birth population "unknown", and the zoo biobank that provided it also supplied many wild-born animals, so provision does not show a zoo-held animal.

**Rationale**  
Source classes origin unknown; biobank provider gives no origin; independent reviewer preferred captive (possible) (calls.md)

**Evidence**  
P2 Supplementary Tables 1 and 3; investigations/zoonomia_provider_population.py; BioSample provider and description  
Policy 54, 6, 19

## DEC8

**What is the sample type of the DNA Zoo Cryo-Zoo fibroblast sample, and is it a long-term cell line?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMN37320017

unknown, with flag: DNA from cultured cells; not a long-term cell line (primary fibroblast culture, never called immortalised or continuous, and no culture damage seen in depth or allele balance).

**Rationale**  
Biobank provider gives no origin; POLICY 29 criteria for a long-term line not met; independent reviewer agreed

**Evidence**  
BioSample tissue, provider, collection date; kinship/chromosome_stats.tsv; kinship/samples_stats.tsv  
Policy 54, 29

## DEC1

**How are kinship values calibrated for this species, and which relationships can be resolved?**

QC or identity · Settled by an agent · 2026-12-22 · Affects species

Calibrate within the six PRJNA764308 bighorns (one herd-like cluster at about 18x): background pairs have filtered KING -0.014 to 0.028 and IBS0 0.026-0.032 (k0 0.88-1.05). Two pairs stand clearly above this (SAMN21500166-SAMN21500168, SAMN21500167-SAMN21500168). All other pairs are distant because of population or subspecies structure (KING -0.17 to -1.05), so no relationship between groups is resolvable or suggested. No whole-row shifts beyond that structure.

**Rationale**  
Within-group background with stable values across depth settings; structure explains all negative values

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; background re-estimation with PRJNA764308 animals only (calls.md)  
Policy 25, 34, 41

## DEC9

**Are SAMN21500166 and SAMN21500168 likely first-degree relatives?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN21500166; SAMN21500168

No: a supported second-degree tie (more distant relative, cohort_effect record); both stay eligible.

**Rationale**  
KING 0.146 and k0 0.41 sit nearer second degree than full siblings; parent-offspring excluded by IBS0; stable across settings; independent reviewer agreed

**Evidence**  
kinship/pairs_stats.tsv; background re-estimation (calls.md); [DEC1](#dec1)  
Policy 41, 25

## DEC10

**Are SAMN21500167 and SAMN21500168 likely first-degree relatives?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN21500167; SAMN21500168

No: a second- or third-degree tie (more distant relative, cohort_effect record).

**Rationale**  
KING 0.107 and k0 0.61; independent reviewer agreed

**Evidence**  
kinship/pairs_stats.tsv; [DEC1](#dec1)  
Policy 41, 25

## DEC11

**Does the broader heterozygote allele balance of the ISGC samples and of BS48 affect their use?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN01000746-SAMN01000748; SAMN07678102

Pass with a DNA quality note: the broadening is modest at typical depth, skewed toward the reference allele and shared by each library batch, and homozygote other-allele reads, private-site counts and the substitution spectrum are ordinary, so there is no evidence of mixed or damaged DNA.

**Rationale**  
Depth-matched comparison and homozygote diagnostics show no corroborating abnormality

**Evidence**  
kinship/samples_stats.tsv; kinship/het_hist.tsv; kinship/substitutions.tsv; investigations/ab_depth_matched.py; P2 Supplementary Table 3  
Policy 23, 39, 47

## DEC14

**What default cohort, pruned for close relatives, is proposed?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN21500164-SAMN21500169

All six passing wild (possible) PRJNA764308 bighorns; no separate links and no family thinning needed (one animal has two weaker ties).

**Rationale**  
No likely first-degree pairs, duplicates or concerns among candidates

**Evidence**  
unrelated.tsv; pairs.tsv; [DEC9](#dec9); [DEC10](#dec10)  
Policy 14, 41

## DEC15

**Which biological populations are supported?**

Other · Settled by an agent · 2026-12-22 · Affects species

Two: Rocky Mountain bighorn (the PRJNA764308, ISGC and PRJNA277231 samples) and Desert bighorn (SAMN07678102, SAMN37320017), with residual herd structure within the Rocky Mountain group recorded.

**Rationale**  
PC1 of the report PCA, recorded subspecies and the source study of the pools

**Evidence**  
pca/pca.tsv; P2 Supplementary Table 1; D1; populations.tsv  
Policy 42

## DEC3

**Which paper generated the PRJNA277231 runs?**

Metadata · Settled by an agent · 2026-12-22 · Affects SAMN03387928-SAMN03387933

Kardos et al. 2015 (P3), linked by sample_match; P3 full text not obtained.

**Rationale**  
Project aims, authors and institution, places, release timing and pasted methods text agree; no data statement read

**Evidence**  
BP(PRJNA277231); D1; D2 SRX899955; D5  
Policy 2, 12

## DEC4

**Which paper generated the PRJNA399410 run?**

Metadata · Settled by an agent · 2026-12-22 · Affects SAMN07678102

Zoonomia Consortium 2020 (P2), linked by sample_match.

**Rationale**  
BioSample named in Supplementary Table 1 with matching method, platform and coverage

**Evidence**  
P2 Supplementary Table 1, Methods, Data availability; D2 SRX8010126; D3 PRJNA399410  
Policy 2

## DEC12

**Which provenance does the source paper support for the six PRJNA764308 bighorns?**

Metadata · Settled by an agent · 2026-12-22 · Affects SAMN21500164-SAMN21500169

location USA with the paper's point 47.3700, -114.2600, basis paper, with a note that the point is shared by all six and may mark a sampling area.

**Rationale**  
Per-animal coordinates in the source table, checked against the table's other groups

**Evidence**  
P1 Supplementary Data 1 (sample info)  
Policy 9, 52

## DEC13

**How should the conflict between the source's recorded sex (male) and female-like X and Y genotypes be handled?**

Metadata · Settled by an agent · 2026-12-22 · Affects SAMN21500166; SAMN21500168

Keep the recorded sex, record the conflict in attention and calls.md; no label change, swap or QC effect.

**Rationale**  
A sex-associated anomaly alone never changes a sex label (SPEC 7.1); the source's sex was itself genotype-inferred

**Evidence**  
P1 Supplementary Data 1 note on Plink sexcheck; kinship/chromosome_stats.tsv  
Policy 44
