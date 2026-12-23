# *Pan troglodytes* · Review decisions

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

**10 current decisions** · 1 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC4](#dec4) | Sample type | Were the five pedigree founders 1031, 1034, 1059, 1064 and 2003 born in the wild or in captivity? | open |
| [DEC3](#dec3) | Sample type | What is the sample type of the five pedigree offspring 2047, 2059, 2073, 1076 and 1078? | settled |
| [DEC5](#dec5) | QC or identity | Is any sample another species or a hybrid needing a flag? | settled |
| [DEC2](#dec2) | Other | Are the ten samples individual whole-genome shotgun data? | settled |
| [DEC6](#dec6) | Relatedness | How should kinship be read in this pedigree cohort? | settled |
| [DEC7](#dec7) | Relatedness | Is 2059 the father of 1076, as recorded? | settled |
| [DEC8](#dec8) | Other | Are the genotypes of all ten samples suitable for ordinary use, given the reviewers' het_f flags on 2003, 2047, 2059 and 2073? | settled |
| [DEC9](#dec9) | Other | Which biological populations are supported? | settled |
| [DEC10](#dec10) | Relatedness | What is the default cohort pruned for close relatives? | settled |
| [DEC1](#dec1) | Metadata | Which paper generated the sheet runs of PRJNA1357362? | settled |

## DEC4

**Were the five pedigree founders 1031, 1034, 1059, 1064 and 2003 born in the wild or in captivity?**

Sample type · Open by an agent · 2026-12-22 · Affects SAMN53084319; SAMN53084320; SAMN53084321; SAMN53084322; SAMN53084325

interim: captive (possible), type_basis judgement, note origin unknown: may be wild-born or captive-bred; out of the default cohort. A colony record, the North American chimpanzee studbook or the authors could give each founder's birthplace: a documented wild birth would make that founder wild and a default-cohort candidate

**Rationale**  
Adults held in 2005 at a research colony that bred chimpanzees from 1969; no birthplace or import record found; wild birth before imports ended remains plausible; independent reviewer agreed

**Evidence**  
BP(PRJNA1357362); P1:Methods; P2:Methods; P2:Results; P3; biosamples.tsv; calls.md Sample type  
Policy 19, 49, 54

## DEC3

**What is the sample type of the five pedigree offspring 2047, 2059, 2073, 1076 and 1078?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMN53084323; SAMN53084324; SAMN53084326; SAMN53084327; SAMN53084328

captive (record), note research colony; F1s and backcrosses carry a plain subspecies-cross note

**Rationale**  
Recorded as progeny of colony animals in a three-generation pedigree held at a biomedical research breeding colony; parentage confirmed by genotypes except 1076's father

**Evidence**  
BP(PRJNA1357362); P1:Supplementary Table 3; P2:Methods; P2:Results; pairs.tsv; calls.md Sample type  
Policy 19, 54

## DEC5

**Is any sample another species or a hybrid needing a flag?**

QC or identity · Settled by an agent · 2026-12-22 · Affects species

No: all Pan troglodytes. Founders carry the source's subspecies assignment as a note (four P. t. verus, one P. t. schweinfurthii); F1 and backcross offspring get a plain subspecies-cross note, not a hybrid flag

**Rationale**  
Within-species crosses get a descriptive note (POLICY 28); no other-species evidence; blood DNA, not cell lines

**Evidence**  
R:organism; P1:Methods; P1:Supplementary Table 3; kinship/pairs_stats.tsv  
Policy 27, 28, 48

## DEC2

**Are the ten samples individual whole-genome shotgun data?**

Other · Settled by an agent · 2026-12-22 · Affects species

Yes: pool_seq no and data_type WGS for all ten (one blood sample of one named animal per BioSample; PCR-free Illumina HiSeq 2500 2 x 150)

**Rationale**  
Source methods and BioProject; no pooling, linked-read or mate-pair wording; ENA protocol empty

**Evidence**  
P1:Methods; BP(PRJNA1357362); D1; runs.tsv  
Policy 11, 31

## DEC6

**How should kinship be read in this pedigree cohort?**

Relatedness · Settled by an agent · 2026-12-22 · Affects species

Use opposite homozygotes and IBS0 against same-ancestry comparisons; KING-robust is shifted by the Western/Eastern structure. Nine of ten recorded parent-offspring links confirmed (36-103 opposite homozygotes against 2118-2452 for unrelated same-ancestry pairs and 0 opposite X calls in mother-son and father-daughter pairs); full siblings, half siblings, grandparent and avuncular links in the confirmed chain fit their degrees; the six Western founder pairs look unrelated; no whole-row shifts; no duplicates

**Rationale**  
Documented pedigree as internal calibration; filtered, strict, dp6 and dp10 settings agree

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/sex_pairs.tsv; kinship/known_pairs.tsv; BP(PRJNA1357362)  
Policy 25, 34, 41

## DEC7

**Is 2059 the father of 1076, as recorded?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN53084319; SAMN53084323; SAMN53084324; SAMN53084325; SAMN53084326; SAMN53084327; SAMN53084328

No. The genotypes exclude 2059 as 1076's father (1109 opposite autosomal homozygotes against 36-103 for confirmed parent-offspring pairs; 230 opposite X calls against 0 for a confirmed father-daughter pair); the mother 1059 is confirmed. Pairs read by genetics: 2059-1076, 2047-1076 and 2073-1076 more distant relative; 2003-1076 and 1076-1078 more distant relative (low confidence); 1031-1076 unrelated or distant. Cause (pedigree record, paternity or labelling) not determined; P1's per-sample coverage matches the sheet run for 1076

**Rationale**  
Strong exclusion on autosomes and X, consistent across filter settings; independent reviewer agreed

**Evidence**  
kinship/pairs_stats.tsv; kinship/sex_pairs.tsv; BP(PRJNA1357362); P1:Supplementary Table 3; calls.md Pedigree  
Policy 25, 41

## DEC8

**Are the genotypes of all ten samples suitable for ordinary use, given the reviewers' het_f flags on 2003, 2047, 2059 and 2073?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN53084325; SAMN53084326; SAMN53084327; SAMN53084328

All ten pass with no DNA quality note. Pipeline and filtered F follow documented ancestry (Western founders about +0.40, Eastern founder and backcrosses about -0.05 to -0.19, F1s about -0.60); allele balance, damage, homozygote and missingness diagnostics are ordinary within ancestry groups

**Rationale**  
Reviewer flags explained by the documented subspecies cross; no sample-level anomaly after group comparison

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/substitutions.tsv; reviews.json; P1:Supplementary Table 3; calls.md DNA quality  
Policy 23, 32

## DEC9

**Which biological populations are supported?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN53084319; SAMN53084320; SAMN53084321; SAMN53084322; SAMN53084325

Western (P. t. verus): 1031, 1034, 1059, 1064. Eastern (P. t. schweinfurthii): 2003. F1 and backcross offspring unassigned (admixed by pedigree)

**Rationale**  
Source assigned founders by PCA with labelled reference samples; our pairwise data show the same split

**Evidence**  
P1:Methods; P1:Supplementary Table 3; kinship/pairs_stats.tsv  
Policy 42

## DEC10

**What is the default cohort pruned for close relatives?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN53084319; SAMN53084320; SAMN53084321; SAMN53084322; SAMN53084325

Empty: no sample is wild or wild (possible) under the current types ([DEC3](#dec3), [DEC4](#dec4)). If [DEC4](#dec4) found the founders wild-born, the five founders have no first-degree link among them and would all be candidates

**Rationale**  
Derived from sample types; founder pairs unrelated or distant ([DEC6](#dec6))

**Evidence**  
unrelated.tsv; pairs.tsv; calls.md Default cohort  
Policy 14, 41

## DEC1

**Which paper generated the sheet runs of PRJNA1357362?**

Metadata · Settled by an agent · 2026-12-22 · Affects PRJNA1357362

P1 (Munby &amp; Przeworski, bioRxiv 10.1101/2025.11.10.687682 v2), link data_availability

**Rationale**  
P1 Methods data statement names PRJNA1357362; sample IDs, method and per-sample coverage match

**Evidence**  
P1:Methods; P1:Supplementary Tables 3-4; BP(PRJNA1357362); D1; bioprojects.tsv  
Policy 2
