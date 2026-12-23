# *Syngnathus typhle* · Review decisions

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

**12 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC9](#dec9) | QC or identity | Does any other sample show a DNA quality problem? | settled |
| [DEC1](#dec1) | Other | What are the origin and provenance of the 24 Knutsen et al. 2022 WGS fish? | settled |
| [DEC2](#dec2) | Other | What are the origin and provenance of the Roth et al. 2020 genome specimen? | settled |
| [DEC3](#dec3) | Other | What are the origin and provenance of the DNAmark voucher DM176? | settled |
| [DEC4](#dec4) | Other | Are all sheet samples individual whole-genome shotgun data? | settled |
| [DEC5](#dec5) | Relatedness | Which sequences form the kinship panel? | settled |
| [DEC6](#dec6) | Relatedness | How are kinship statistics calibrated, and are any relatives present? | settled |
| [DEC7](#dec7) | Other | Are the genotypes of SYN56 suitable for ordinary use? | settled |
| [DEC8](#dec8) | Other | Are the genotypes of SYN51 suitable for ordinary use? | settled |
| [DEC11](#dec11) | Other | Which samples form the default cohort? | settled |
| [DEC12](#dec12) | Other | Which biological populations are supported? | settled |
| [DEC13](#dec13) | Relatedness | Are SYN51 and SYN56, the highest-KING pair (0.034), related? | settled |

## DEC9

**Does any other sample show a DNA quality problem?**

QC or identity · Settled by an agent · 2026-12-22 · Affects species

no: the other 24 pass the DNA quality review without notes; Egersund high F and the chromosome 5 carriers' low F are population and haplotype effects

**Rationale**  
damage screen, allele balance, heterozygosity and homozygote diagnostics ordinary within comparison groups

**Evidence**  
kinship/samples_stats.tsv; kinship/substitutions.tsv; kinship/qc_comparisons.tsv; P1 Table 1 (Egersund lowest HE)  
Policy 23

## DEC1

**What are the origin and provenance of the 24 Knutsen et al. 2022 WGS fish?**

Other · Settled by an agent · 2026-12-22 · Affects PRJEB48726

wild (paper); location = Norway plus the BioSample description locality, without coordinates; Manger is the paper's Bergen locality and Sogne is Søgne

**Rationale**  
beach-seine catches from natural populations; eight record localities match the eight WGS localities of Table 1

**Evidence**  
P1 (2.1, 2.3, Table 1, data availability); biosamples.tsv description; D2; D4 not obtained  
Policy 19, 9, 2

## DEC2

**What are the origin and provenance of the Roth et al. 2020 genome specimen?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA5563360

wild (paper); Germany (Baltic Sea): Strande, 54.4317, 10.1708 from SI Table S1

**Rationale**  
nearshore hand-net collection at a named coastal site on the record's date

**Evidence**  
P2 (SI Appendix section 1, Table S1, 2.2-2.3); biosamples.tsv collection date  
Policy 19, 9, 2

## DEC3

**What are the origin and provenance of the DNAmark voucher DM176?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN14333275

wild (record); Denmark: Øresund, Helsingør Nordstrand at the record coordinates 56.0440, 12.6080

**Rationale**  
museum record matched by catalogue number, collector and year; field collection on a natural shore

**Evidence**  
biosamples.tsv isolate, lat lon, collected by; D1 GBIF 4464379258; P3 2.1-2.2  
Policy 19, 9, 12, 54

## DEC4

**Are all sheet samples individual whole-genome shotgun data?**

Other · Settled by an agent · 2026-12-22 · Affects species

yes: all 26 are WGS with pool_seq no; SAMEA5563360 uses only its 180 and 300 bp paired-end libraries (its mate-pair libraries are not on the sheet) and SAMN14333275 is a genome-skimming shotgun library

**Rationale**  
paper methods for each project; run names and yields match the papers

**Evidence**  
P1 2.3; P2 SI 2.2-2.3; P3 2.2; runs.tsv; D2  
Policy 11, 31

## DEC5

**Which sequences form the kinship panel?**

Relatedness · Settled by an agent · 2026-12-22 · Affects species

nuclear mode on the 22 chromosomes CM107665.1-CM107686.1, no sex-linked set, CM107687.1 organellar

**Rationale**  
no differentiated sex chromosome known in Syngnathus; 24 of 26 recorded male, so the cohort cannot test one

**Evidence**  
kinship/panel.json; D3; P4; P5  
Policy 25, 44

## DEC6

**How are kinship statistics calibrated, and are any relatives present?**

Relatedness · Settled by an agent · 2026-12-22 · Affects species

no first-degree, second-degree or duplicate pairs: filtered KING median -0.071, maximum 0.034, with strong negative between-region values from population structure. Positive values come from a divergent chromosome 5 haplotype shared by five Skagerrak carriers (SAMEA10921745-SAMEA10921749 0.027 falls to 0.005 without CM107669.1) and from the excess-heterozygote row of SAMEA10921795. All 28 reviewed pairs are unrelated or distant

**Rationale**  
species calibration from kinship.html, region check and sensitivity settings

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/chromosome_stats.tsv; kinship.py --check-region CM107669.1 (calls.md); gatkonly/site/raw/dp6/dp10 rankings  
Policy 25, 34, 41, 23

## DEC7

**Are the genotypes of SYN56 suitable for ordinary use?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA10921795

pass with concern: genome-wide excess of allele-imbalanced heterozygotes with frequency-dependent other-allele reads at homozygotes; next check REF-read fractions at homozygous-ALT calls in the full call set and mitochondrial reads for a second contributor

**Rationale**  
substantial departure from 23 protocol-matched peers on allele balance (8.7 scaled MAD), homozygote other-allele reads (6.6) and heterozygote excess (2.6), on all chromosomes; failure not established (modest effect, few deep sites); independent reviewer agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/het_hist.tsv; kinship/hom_bins.tsv; kinship/chromosome_stats.tsv; calls.md (DNA quality)  
Policy 23, 47

## DEC8

**Are the genotypes of SYN51 suitable for ordinary use?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA10921789

pass with a DNA quality note: raised allele-balance shift and high-ALT heterozygote tail without excess heterozygosity

**Rationale**  
same direction as SAMEA10921795 at about half the size, without a demonstrated genotype-level effect; independent reviewer favoured the note, I had leaned to concern

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/het_hist.tsv; calls.md (DNA quality)  
Policy 23, 39, 47

## DEC11

**Which samples form the default cohort?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA10921795

25 of 26: all wild, passing samples except SAMEA10921795 (DNA quality concern); no separate links, no genome individual or trio parent on the sheet, no haploid-like animal

**Rationale**  
derive.py from the reviewed tables

**Evidence**  
unrelated.tsv; pairs.tsv; [DEC7](#dec7)  
Policy 14, 41, 38

## DEC12

**Which biological populations are supported?**

Other · Settled by an agent · 2026-12-22 · Affects species

Western Norway (Stavanger, Manger, Ålesund; 9), Egersund (3), and Skagerrak and Danish Straits (Norwegian Skagerrak 12 plus Kiel and Øresund; 14)

**Rationale**  
P1 Skagerrak/west break and Egersund outsider; P4 Danish Straits cluster spanning Skagerrak to the western Baltic; cohort KING and PCA

**Evidence**  
P1 3.4 and Discussion; P4 Results; kinship/pairs_stats.tsv; pca/  
Policy 42

## DEC13

**Are SYN51 and SYN56, the highest-KING pair (0.034), related?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMEA10921789; SAMEA10921795

unrelated or distant (moderate confidence): both rows are inflated by excess allele-imbalanced heterozygotes; the pair's IBS0 (0.0278) lies within SAMEA10921795's values with its Ålesund site mates (0.0261-0.0289); they come from Manger and Ålesund

**Rationale**  
whole-row shift explains the value; no record link; corrects the IBS0 wording of [DEC10](#dec10)

**Evidence**  
kinship/pairs_stats.tsv; [DEC7](#dec7); [DEC8](#dec8)  
Policy 25, 41

<details>
<summary>Earlier decisions · DEC10</summary>

**DEC10** · 2026-12-22 · agent  
unrelated or distant (moderate confidence): both rows are inflated by excess allele-imbalanced heterozygotes; IBS0 is no lower than SAMEA10921795's pairs with its site mates; they come from Manger and Ålesund

</details>
