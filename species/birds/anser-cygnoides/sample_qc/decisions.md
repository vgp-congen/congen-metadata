# *Anser cygnoides* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Reviewed by Tim on 2026-12-23** · [Summary](README.md)

**16 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC10](#dec10) | Duplicates | Are the four PRJNA817006 records and their PRJNA989585 counterparts the same animals? | settled |
| [DEC11](#dec11) | Duplicates | Are LX06/LX09 and LX05/LX10 two records of one animal each? | settled |
| [DEC9](#dec9) | Data type | Are the WugangTong and Taihu samples pools of several geese? | settled |
| [DEC4](#dec4) | Sample type | What is the origin of the five geese recorded as "Wild swan goose" (PRJNA813978)? | settled |
| [DEC7](#dec7) | Sample type | What is the sample type of the domestic-breed geese? | settled |
| [DEC2](#dec2) | QC or identity | Are the geese recorded as Landes another species? | settled |
| [DEC15](#dec15) | QC or identity | What is the default cohort, pruned for close relatives? | settled |
| [DEC16](#dec16) | QC or identity | Which populations can be assigned? | settled |
| [DEC19](#dec19) | QC or identity | How are relationships calibrated in this cohort of 229 individual WGS geese? | settled |
| [DEC5](#dec5) | Other | What is the origin of the four swan geese of P2 (PRJNA767757)? | settled |
| [DEC6](#dec6) | Other | What is the origin of the zoo-held swan goose of P10? | settled |
| [DEC8](#dec8) | Other | Are the Sichuan White embryo and tissue runs whole-genome sequencing? | settled |
| [DEC13](#dec13) | Other | Are the genotypes of the Zhedong genome goose (BGI_Goose) usable? | settled |
| [DEC14](#dec14) | Relatedness | How are the swan geese SG1, SG2 and SG3 related? | settled |
| [DEC17](#dec17) | Other | Do the Tianfu genome goose and Sichuan White CB01 carry recent greylag ancestry? | settled |
| [DEC18](#dec18) | Other | Are the genotypes of Gang goose G_GE_3 usable? | settled |

## DEC10

**Are the four PRJNA817006 records and their PRJNA989585 counterparts the same animals?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN26740341; SAMN36175430; SAMN26740350; SAMN36175366; SAMN26740351; SAMN36175369; SAMN26740352; SAMN36175375

Yes: identical sequencing data deposited twice by the same group (same spots and bases; filtered KING 0.5000, no discordance). same genome, records compatible; keep the PRJNA989585 records (SAMN36175430, SAMN36175366, SAMN36175369, SAMN36175375) by the tie rule; the PRJNA817006 copies fail as duplicates. Independent reviewer agreed.

**Rationale**  
identical runs and genotypes

**Evidence**  
runs.tsv; P2 Table S2; P3 Table S2; kinship/pairs_stats.tsv  
Policy 13, 22, 51

## DEC11

**Are LX06/LX09 and LX05/LX10 two records of one animal each?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN16814083; SAMN16814086; SAMN16814082; SAMN16814087

Yes: same genome (filtered KING 0.499 and 0.498, no opposite homozygotes, near-identical heterozygote sets, stable at dp10 and on transversions) from distinct runs; records compatible (only names and numbers differ; P1 itself removed LX09 and LX10 for PI_HAT &gt; 0.5). Keep LX09 (SAMN16814086) and LX05 (SAMN16814082) for depth; LX06 and LX10 fail as duplicates. Independent reviewer agreed.

**Rationale**  
exceptional genetic identity with compatible records

**Evidence**  
kinship/pairs_stats.tsv; P1 Supplementary Data 3  
Policy 13, 22, 51

## DEC9

**Are the WugangTong and Taihu samples pools of several geese?**

Data type · Settled by an agent · 2026-12-21 · Affects PRJNA1152750; SAMN04562602

Yes: pool_seq yes. P7 mixed DNA of 30 geese per plumage group and the ENA design says reads were merged; the Taihu sample is recorded as "pooled male and female" with a numbered range of birds. QC fail, out of kinship.

**Rationale**  
paper methods and record

**Evidence**  
P7; D2; biosamples.tsv SAMN04562602 sex and name  
Policy 31, 24

## DEC4

**What is the origin of the five geese recorded as "Wild swan goose" (PRJNA813978)?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMN26533436-SAMN26533440

wild (possible): the record labels them wild against the domestic breeds of the same project, but the label may name the undomesticated form, no paper, place, date or holder exists, and captive or farm-held swan geese are a plausible source. Independent reviewer agreed (low confidence; unknown is the defensible alternative).

**Rationale**  
explicit wild label without sampling details; plausible captive alternative

**Evidence**  
biosamples.tsv breed; bioprojects.tsv PRJNA813978; P10; P14; kinship/pairs_stats.tsv  
Policy 6, 19

## DEC7

**What is the sample type of the domestic-breed geese?**

Sample type · Settled by an agent · 2026-12-21 · Affects PRJNA678815; PRJNA989585; SAMN26533441-SAMN26533472; PRJNA722049; PRJNA575503; PRJNA662026; PRJNA671609; PRJNA835238; PRJNA835242; PRJNA1103430; PRJNA1152750; PRJNA575114; PRJNA817006; PRJNA868424; PRJNA183603; PRJNA313495; PRJNA589208; PRJNA656093; PRJNA736831

bred line for every animal of a named domestic breed (Chinese breeds, Landes, the Tianfu composite), from breed records and the source papers; no wild founding locality, so no provenance; farm or sampling places kept in location_notes.

**Rationale**  
domestic breeds by record and paper

**Evidence**  
P1; P2; P3; P4; P5; P6; P7; P8; P9; P11; P12; biosamples.tsv breed fields  
Policy 19, 9

## DEC2

**Are the geese recorded as Landes another species?**

QC or identity · Settled by an agent · 2026-12-21 · Affects PRJNA575503; PRJNA575114; SAMN16538662-SAMN16538667

Yes: other species: Anser anser (QC fail). A European domestic breed of greylag origin by P1, P2, P5 and P6, and genetically separate from every swan-goose-lineage animal (pipeline PC2, filtered KING about -2.4 to all non-Landes, held-out diagnostic markers 0.90-0.99 Landes-type). Independent reviewer agreed (high confidence).

**Rationale**  
documented breed origin plus clear genetic separation (direct identification)

**Evidence**  
P1; P2; P5; P6; P4; archive/genomeark/GCA_040182565.1/plink.eigenvec; investigations/ancestry_markers.py; exploratory kinship at commit 149a16f  
Policy 27, 48

## DEC15

**What is the default cohort, pruned for close relatives?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMN26533436-SAMN26533440; SAMN21928433-SAMN21928436

Seven of nine candidates: the five "Wild swan goose" animals and SG2 and SG4 of P2; SG1 and SG3 leave as close relatives of SG2. All are wild (possible), of unknown sampling place, mutually unrelated, with ordinary DNA quality. No population coverage can be stated because no sampling places are known.

**Rationale**  
derive.py default selection reviewed

**Evidence**  
unrelated.tsv; pairs.tsv; [DEC4](#dec4); [DEC5](#dec5); [DEC14](#dec14)  
Policy 14, 41

## DEC16

**Which populations can be assigned?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMN26533436-SAMN26533440; SAMN21928433-SAMN21928436; SAMN12257601

Two: undomesticated swan geese (10, a genetic cluster of unknown origin) and Chinese domestic geese (211 individual WGS animals, one broad group with strong breed structure). Landes (another species), hybrids, pools, non-WGS samples and duplicate copies are unassigned.

**Rationale**  
major genetic structure and published origin of the domestic breeds

**Evidence**  
populations.tsv; pca/; P1; P2; P3  
Policy 42

## DEC19

**How are relationships calibrated in this cohort of 229 individual WGS geese?**

QC or identity · Settled by an agent · 2026-12-23 · Affects species

Filtered KING on 37 autosomes (chromosome 36 excluded): same genome at 0.50 with no opposite homozygotes; likely first degree at about 0.18-0.28 with IBS0 at or below 0.003-0.0045 (parent and offspring near 0); second degree or weaker at about 0.09-0.17 with IBS0 0.004-0.007; same-breed background up to about 0.06-0.09 with IBS0 0.008-0.014 in inbred breeds. No whole-row shifts apart from inbred LH04 and LH05 and the two greylag hybrids, which have very negative KING to everyone. Shallow pairs (under 30,000 joint sites) get lower confidence.

**Rationale**  
Panel count correction from the committed chromosome list. All thresholds and relationship calls are unchanged. Pair evidence now cites this correction.

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/known_pairs.tsv; kinship/whole/; kinship/panel.json; pca/pca_meta.json  
Policy 25, 34, 41

<details>
<summary>Earlier decisions · DEC1</summary>

**DEC1** · 2026-12-21 · agent  
Filtered KING on 38 autosomes: same genome at 0.50 with no opposite homozygotes; likely first degree at about 0.18-0.28 with IBS0 at or below 0.003-0.0045 (parent and offspring near 0); second degree or weaker at about 0.09-0.17 with IBS0 0.004-0.007; same-breed background up to about 0.06-0.09 with IBS0 0.008-0.014 in inbred breeds. No whole-row shifts apart from inbred LH04 and LH05 and the two greylag hybrids, which have very negative KING to everyone. Shallow pairs (under 30,000 joint sites) get lower confidence.

</details>

## DEC5

**What is the origin of the four swan geese of P2 (PRJNA767757)?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN21928433-SAMN21928436

wild (possible): P2 presents them as "wild populations of swan and greylag geese" but gives no capture place, holder or method, and three of the four are a parent and two offspring, which fits a captive flock or a reared clutch at least as well. Independent reviewer agreed (low to moderate confidence).

**Rationale**  
paper describes a wild population without sampling details; family structure lowers confidence

**Evidence**  
P2; bioprojects.tsv PRJNA767757; kinship/pairs_stats.tsv  
Policy 6, 19

## DEC6

**What is the origin of the zoo-held swan goose of P10?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN12257601

captive (possible) with origin unknown: P10 uses "wild goose" as a name for the undomesticated species; the bird was provided by Silamulun Zoo and its birthplace is unrecorded. Recorded coordinates mark the zoo and are not provenance. Independent reviewer agreed.

**Rationale**  
zoo animal with unrecorded birthplace

**Evidence**  
P10; biosamples.tsv isolate, lat lon  
Policy 19

## DEC8

**Are the Sichuan White embryo and tissue runs whole-genome sequencing?**

Other · Settled by an agent · 2026-12-21 · Affects PRJNA835238; PRJNA835242; PRJNA868424

No: non-WGS. Library names (_methy, _RNAseq, _ATAC, _lncRNA), BioProject descriptions (BS-seq, lncRNA-seq, Hi-C, ATAC-seq, RNA-seq) and ENA design text identify bisulfite, ATAC and RNA libraries despite SRA strategy WGS; P8 describes PRJNA868424 as RNA-seq. The pipeline QC agrees (F about -3 for the bisulfite samples). QC fail, out of kinship.

**Rationale**  
library names, project text, ENA design and paper

**Evidence**  
D2; bioprojects.tsv PRJNA835238 and PRJNA835242; P8; runs.tsv  
Policy 24, 26

## DEC13

**Are the genotypes of the Zhedong genome goose (BGI_Goose) usable?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN01830643

Pass with concern: the strongest allele-balance distortion among deep animals (lowest mid-band share, highest shift, raised tails on every large autosome) but no clear mixture signature (homozygote other-allele slope barely raised, no partner stands out); the four runs come from two 2013/2015 library sets. Check genotypes and allele balance separately per library set. The lead first leaned to failure; the independent reviewer read it as a concern and the lead agreed.

**Rationale**  
material distortion with an unresolved technical alternative

**Evidence**  
kinship/samples_stats.tsv; kinship/hom_bins.tsv; kinship/chromosome_stats.tsv; runs.tsv  
Policy 23, 47

## DEC14

**How are the swan geese SG1, SG2 and SG3 related?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN21928433; SAMN21928434; SAMN21928435

close relative (separate) for all three pairs: SG2 is a parent of SG1 and SG3 (KING 0.23 with 13 opposite homozygotes of about 40,000 sites), and SG1 and SG3 are full siblings (KING 0.28, IBS0 about a fifth of unrelated). Stable at dp10 and on transversions. One of the three enters the default cohort. Independent reviewer agreed (high).

**Rationale**  
opposite-homozygote and KING calibration within the swan geese

**Evidence**  
kinship/pairs_stats.tsv; kinship/kinship.html  
Policy 41, 25

## DEC17

**Do the Tianfu genome goose and Sichuan White CB01 carry recent greylag ancestry?**

Other · Settled by Tim (human) · 2026-12-23 · Affects SAMN13281505; SAMN16538650

Keep both hybrid flags and PCA projections. The Tianfu maternal line shows a mosaic of both ancestries. CB01 has long heterozygous blocks and only nine Landes-type homozygotes at the diagnostic markers. The pattern fits recent greylag ancestry with possible backcrossing. The pedigree is undocumented. Normal allele balance and the block structure favour ancestry over a mixture.

**Rationale**  
Published breed history and the genomic distribution of ancestry markers. The exact crossing history remains uncertain.

**Evidence**  
P5; P11; investigations/ancestry_markers.py; kinship/samples_stats.tsv; publication/notes.md; publication/swan-hybrids.png  
Policy 28, 48

<details>
<summary>Earlier decisions · DEC3</summary>

**DEC3** · 2026-12-21 · agent  
Yes for both: flag: hybrid between Anser anser and Anser cygnoides. Tianfu is a composite Landes x Sichuan White breed (P5) with Landes-type alleles across 30 of 32 chromosomes (share 0.56); CB01 has heterozygous Landes-type blocks on whole chromosomes (share 0.19, almost no Landes-type homozygotes), a recent backcross pattern, while its batch-mates show none. Mixed DNA excluded by ordinary allele balance. Independent reviewer agreed. Both bred lines; projected in the PCA.

</details>

## DEC18

**Are the genotypes of Gang goose G_GE_3 usable?**

Other · Settled by Tim (human) · 2026-12-23 · Affects SAMN26533449

Keep the DNA quality failure. Widespread allele-balance distortion and frequency-dependent other-allele reads at homozygotes strongly suggest mixed DNA. G_GE_2 is related to G_GE_3 and the comparison within the breed does not identify a donor.

**Rationale**  
Multiple autosomal indicators support a failure for ordinary use. The cause remains inferential.

**Evidence**  
kinship/samples_stats.tsv; kinship/hom_bins.tsv; kinship/chromosome_stats.tsv; kinship/qc_comparisons.tsv; investigations/scores.py; publication/swan-dna.png  
Policy 23, 47

<details>
<summary>Earlier decisions · DEC12</summary>

**DEC12** · 2026-12-21 · agent  
No: fail by judgement. Widespread allele-balance distortion in both tails, other-allele reads at homozygotes rising with cohort allele frequency, a heterozygote excess and a raised directed shift to every partner, on 23 of 25 well-covered autosomes, against the other 62 animals above 20x: mixed DNA from another goose. Independent reviewer agreed (moderate to high).

</details>
