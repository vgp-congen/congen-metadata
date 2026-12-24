# *Archocentrus centrarchus* · Review decisions

Prepared by AI review agents on 2026-12-22 · **Reviewed by Tim on 2026-12-23** · [Summary](README.md)

**10 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC1](#dec1) | Duplicates | How do filtered KING and IBS0 separate relatives in this cohort, and is any pair a duplicate or close relative? | settled |
| [DEC2](#dec2) | Other | Are the three quaddRAD BioSamples individual whole genomes? | settled |
| [DEC4](#dec4) | Other | What kind of sequencing is SAMN16988351's sheet run? | settled |
| [DEC5](#dec5) | Other | Where was SAMN16988351 born? | settled |
| [DEC6](#dec6) | Other | Where were the 20 resequenced fish born? | settled |
| [DEC7](#dec7) | Other | Are SAMN16988351's genotypes usable for ordinary population genomics? | settled |
| [DEC8](#dec8) | Other | Does SAMN16993261's raised other-allele read signal at homozygous calls affect use? | settled |
| [DEC9](#dec9) | Relatedness | Which samples form the default cohort, pruned for close relatives? | settled |
| [DEC10](#dec10) | Other | What biological populations should analysts use? | settled |
| [DEC3](#dec3) | Metadata | Which paper generated the PRJNA376394 runs? | settled |

## DEC1

**How do filtered KING and IBS0 separate relatives in this cohort, and is any pair a duplicate or close relative?**

Duplicates · Settled by an agent · 2026-12-22 · Affects species

Calibrated within each lake. The 45 within-Lake-Managua pairs give filtered KING -0.011 to 0.007 and IBS0 0.038-0.041; the 45 within-Lake-Xiloá pairs KING -0.028 to 0.024 and IBS0 0.033-0.039; the 100 between-lake pairs KING -0.155 to -0.097 and IBS0 0.048-0.054 (population structure). No pair approaches first degree (KING about 0.25 with few opposite homozygotes) or second degree (KING about 0.125, k0 about 0.5); the top pair SAMN16993273-SAMN16993276 (KING 0.024, k0 0.84) sits at the edge of a continuous within-Xiloá distribution. SAMN16988351 has a whole-row downward shift in KING caused by its heterozygote excess; its IBS0 to every lake fish (0.042-0.054) still rules out a close relative. All 25 lead pairs are unrelated or distant; no same genome.

**Rationale**  
Within-lake and between-lake distributions, stable at dp6_gq20, dp10_gq20, tv and on the whole panel

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/whole/pairs_stats.tsv; pairs.tsv  
Policy 25, 34, 41

## DEC2

**Are the three quaddRAD BioSamples individual whole genomes?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN06379698; SAMN06379700; SAMN06379701

No: each is a whole outer-barcode pool of 9 or 12 fish from a double-digest RAD library, so pool_seq yes and data_type non-WGS: RAD/GBS. All three fail (they also fail on depth and missingness) and are excluded from kinship.

**Rationale**  
P2 describes six biological pools of 12 or 9 fish told apart only by inner barcodes; the submitted runs are the pools

**Evidence**  
P2:Results; P2:Materials and methods; D3; R name; runs.tsv  
Policy 31, 24, 26

## DEC4

**What kind of sequencing is SAMN16988351's sheet run?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN16988351

WGS: mate pair. The sheet uses only SRR13192255, P1's Nextera/iMate mate-pair library ArcCen.MP.225 (7-10 kb, insert 8344 bp); the animal's paired-end runs are not on the sheet. Missingness reasons are disregarded for criterion 3; no reviewer fail exists anyway.

**Rationale**  
Library name and read count match P1 Table S1; ENA design says mate-pair

**Evidence**  
P1:Methods; P1:Table S1; D1; runs.tsv  
Policy 11

## DEC5

**Where was SAMN16988351 born?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN16988351

captive, with the note parents wild-caught: P1 calls its assembly female an F1 individual from wild-caught fish. Parents' capture site not stated, so no provenance.

**Rationale**  
Direct statement in the source paper about this individual

**Evidence**  
P1:Methods; P1:Table S1; R sex  
Policy 19, 9

## DEC6

**Where were the 20 resequenced fish born?**

Other · Settled by an agent · 2026-12-22 · Affects PRJNA682530

wild (paper): P1 resequenced 10 fish from each of Lake Managua and crater Lake Xiloá as samples of the lake populations for demographic inference; each run is titled from its lake and each fish has a collection voucher. No captive origin is described; lake recorded from the BioSample name and run title, country from geo_loc_name, no coordinates.

**Rationale**  
Paper presents them as natural lake population samples; records give the lake

**Evidence**  
P1:Methods; BP(PRJNA682530); D2; R name, geo loc name, specimen voucher  
Policy 19, 9

## DEC7

**Are SAMN16988351's genotypes usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN16988351

pass with concern: genome-wide heterozygote excess (filtered F -0.50, het rate 0.357 vs 0.228-0.235 in Lake Managua fish) on 23 of 24 chromosomes, on the cohort's only mate-pair library. Mixed DNA, damage and a regional effect are contradicted; reduced, chromosome-variable homozygous-ALT calls suggest part is genuine ancestry, but that model is untested (parents' origin unrecorded) and F's strong dependence on genotype quality (raw -0.27, GQ20 -0.70) on the cohort's only mate-pair library leaves a library effect open. Check heterozygosity in the same female's paired-end runs SRR13192256-SRR13192260. Captive, so outside the default cohort either way.

**Rationale**  
Substantial departure with partial corroboration of an artefact and no protocol-matched control; the independent reviewer read pass with concern

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; kinship/qc_comparisons.tsv; qc_report.tsv; D1; calls.md (DNA quality)  
Policy 23, 47, 11

## DEC8

**Does SAMN16993261's raised other-allele read signal at homozygous calls affect use?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN16993261

pass with notes: c_hom 0.0083 (other lake fish 0.0015-0.0035) rises steadily across frequency bins, as trace DNA from another fish would predict, but heterozygosity, allele balance, hom_mixed and its KING row are ordinary; the signal does not reach the genotype calls. Informational DNA quality note; stays eligible.

**Rationale**  
Supporting homozygote measure only, with ordinary genotype-level diagnostics

**Evidence**  
kinship/samples_stats.tsv; kinship/hom_bins.tsv; kinship/qc_comparisons.tsv  
Policy 23, 39, 47

## DEC9

**Which samples form the default cohort, pruned for close relatives?**

Relatedness · Settled by an agent · 2026-12-22 · Affects PRJNA682530

All 20 passing wild lake fish (10 Lake Managua, 10 Lake Xiloá): no separate links exist, so nothing is pruned. The pools fail and SAMN16988351 is captive with a DNA quality concern.

**Rationale**  
derive.py result checked against pairs.tsv and sample types

**Evidence**  
unrelated.tsv; pairs.tsv; [DEC1](#dec1)  
Policy 41, 14

## DEC10

**What biological populations should analysts use?**

Other · Settled by an agent · 2026-12-22 · Affects PRJNA682530

Two: Lake Managua and Lake Xiloá. P2 found allopatric interlake divergence and no within-lake structure, P1 models Xiloá as colonised from Managua about 5,000 generations ago with later admixture, and our genetics agree (between-lake KING -0.155 to -0.097 against -0.028 to 0.024 within lakes). SAMN16988351 and the pools are left unassigned.

**Rationale**  
Published grouping and clear genetic separation

**Evidence**  
P1:Results; P2:Abstract; kinship/pairs_stats.tsv; pca/  
Policy 42

## DEC3

**Which paper generated the PRJNA376394 runs?**

Metadata · Settled by an agent · 2026-12-22 · Affects PRJNA376394

P2 (Franchini et al. 2017), by sample_match: title, design (pools A-F and 1-6), platform and read length, total reads (501.5 M vs 502 M), institution and date all agree; no data statement was found.

**Rationale**  
Several independent matching details; no competing candidate

**Evidence**  
P2; D3; D4; bioprojects.tsv  
Policy 2
