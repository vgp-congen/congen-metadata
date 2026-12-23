# *Platichthys flesus* · Review decisions

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

**9 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC2](#dec2) | Sample type | What is the sample type of ENV1825, whose source is undocumented? | settled |
| [DEC9](#dec9) | Sample type | Which passing wild samples form the default cohort, pruned for close relatives? | settled |
| [DEC1](#dec1) | Relatedness | How do kinship statistics calibrate in this cohort, and does any pair show a second-degree or closer relationship or a shared genome? | settled |
| [DEC3](#dec3) | Relatedness | Which sequences form the primary kinship panel, given no known sex chromosomes? | settled |
| [DEC4](#dec4) | Other | Are the Portugal samples' genotypes suitable for ordinary use, given excess other-allele reads at their homozygous calls? | settled |
| [DEC5](#dec5) | Other | Are NES-1 and NES-2 the two intermediate Varangerfjord individuals P1 describes without naming them? | settled |
| [DEC7](#dec7) | Other | Are PUL-22's genotypes suitable for ordinary use given its heterozygote deficit? | settled |
| [DEC8](#dec8) | Other | Which biological populations are supported? | settled |
| [DEC6](#dec6) | Metadata | Can the Table 1 coordinates of the Portugal site serve as the provenance of fish obtained from local coastal commercial fisheries? | settled |

## DEC2

**What is the sample type of ENV1825, whose source is undocumented?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMN31781931

wild (possible): an adult fin clip sequenced for an eDNA reference database of fish taxa of Portuguese rivers; no source describes how it was obtained, so a held or captive animal cannot be excluded. Location left empty. Independent reviewer (Fable) reached the same reading.

**Rationale**  
Project context and species biology favour wild; provenance undocumented

**Evidence**  
D5; D6; P3 (Table S1, section 2.6); BP PRJNA902967 description; P1 (Portuguese flounder from commercial fisheries); kinship/pairs_stats.tsv  
Policy 19, 49, 54, 9

## DEC9

**Which passing wild samples form the default cohort, pruned for close relatives?**

Sample type · Settled by an agent · 2026-12-21 · Affects species

All 53: every sample passes QC and is wild or wild (possible), none is the genome individual (the reference specimen fPlaFle2 is not on the sheet), none has a DNA quality concern, divergent or hybrid flag, filtered F &gt;= 0.90 or insufficient kinship information, and no pair is separate. Coverage: northern sites 30 (28 in the northern lineage plus the admixed NES-1 and NES-2), Kattegat 12, Iberian lineage 11.

**Rationale**  
No exclusions apply; no relatives

**Evidence**  
unrelated.tsv; sample_qc.tsv; kinship/samples_stats.tsv; [DEC1](#dec1)  
Policy 41, 14, 38

## DEC1

**How do kinship statistics calibrate in this cohort, and does any pair show a second-degree or closer relationship or a shared genome?**

Relatedness · Settled by an agent · 2026-12-21 · Affects species

No pair is a relative or duplicate: maximum filtered KING 0.0375 (POR-3 with POR-9), within-site medians -0.046 to 0.012, no pair near second-degree values under filtered, dp6_gq20, dp10_gq20, strict, Tv-only or whole-panel settings; all 69 leads are unrelated or distant. Lake Pulmanki rows are shifted downward (low depth and a heterozygote deficit); Portugal pairs are shifted upward by low-level shared Iberian-lineage reads ([DEC4](#dec4)).

**Rationale**  
Calibrated within and between sites, depth settings and panels; no documented links exist

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/whole/pairs_stats.tsv; kinship/samples_stats.tsv; P1 (no relatives reported)  
Policy 25, 34, 41

## DEC3

**Which sequences form the primary kinship panel, given no known sex chromosomes?**

Relatedness · Settled by an agent · 2026-12-21 · Affects species

nuclear panel of chromosomes 1-24 (OX438716.1-OX438739.1), no sex-linked sequence, MT (OX438740.1) organellar. No chromosome shows sex-associated bimodality in depth or heterozygosity across the cohort (ratios to each fish's genome-wide rate 0.78-1.12, relative depth 0.88-1.14); no sample has a recorded sex.

**Rationale**  
Genome note reports sex chromosomes not identified; no cohort evidence of a differentiated sex chromosome

**Evidence**  
P4 (Table 1); D7; kinship/chromosome_stats.tsv; kinship/filters.md  
Policy 25, 44

## DEC4

**Are the Portugal samples' genotypes suitable for ordinary use, given excess other-allele reads at their homozygous calls?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA118444206; SAMEA118444207; SAMEA118444208; SAMEA118444209; SAMEA118444210; SAMEA118444211; SAMEA118444212; SAMEA118444213; SAMEA118444214; SAMEA118444215

pass with notes for all ten: raw homozygous calls carry 3-7 times more other-allele reads than any other collection, concentrated at alleles common only in Portugal (pooled 110 of 34,025 reads against 0 of 9,263 in the Iberian-lineage ENV1825), consistent with low-level DNA from other Iberian-lineage fish; filtered heterozygosity, het_ratio and F are ordinary and the effect is genome-wide. Within-Portugal KING is likely inflated (the most affected fish form the top pairs, KING at most 0.0375). Independent reviewer (Fable): pass with notes, adjacent call pass with concern for POR-3, POR-9 and POR-4.

**Rationale**  
Clear group-level anomaly without material distortion of filtered genotypes

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/hom_bins.tsv; kinship/chromosome_stats.tsv; investigations/hom_other_reads_by_lineage.py; P1  
Policy 23, 47, 39, 50

## DEC5

**Are NES-1 and NES-2 the two intermediate Varangerfjord individuals P1 describes without naming them?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA118444190; SAMEA118444191

Yes, inferred: P1 sequenced exactly four Varangerfjord fish, all on the sheet, and reports two with intermediate genotypes between Lake Pulmanki and Kattegat; NES-1 and NES-2 are the only two between the northern and Kattegat clusters in both the pipeline and report PCA (NES-3 and NES-4 sit with the northern cluster). Noted as admixed individuals; no effect on QC or the default cohort; left out of population assignments.

**Rationale**  
Paper count and site plus a distinctive genetic position identify a unique pair

**Evidence**  
P1 (Results and Discussion); P2 (Table S1); archive/genomeark/GCA_949316205.1/plink.eigenvec; pca/pca.tsv  
Policy 10, 42

## DEC7

**Are PUL-22's genotypes suitable for ordinary use given its heterozygote deficit?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA118444170

pass with notes: filtered F 0.1465 against a Lake Pulmanki median of 0.077 (het_ratio 0.915), spread over all chromosomes and persisting at DP&gt;=10, at a depth where other Lake Pulmanki fish have ordinary F; allele balance, other-allele reads and the substitution spectrum are ordinary. Cause unresolved (inbreeding in a lake population with a reported heterozygote deficit, or library-related dropout; proper-pair rate 94.3% is the cohort low). Independent reviewer (Fable) agreed.

**Rationale**  
Moderate, unexplained deficit without corroborating genotype abnormality

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/chromosome_stats.tsv; qc_report.tsv; P1 (Discussion)  
Policy 23, 47, 39

## DEC8

**Which biological populations are supported?**

Other · Settled by an agent · 2026-12-21 · Affects species

Three, following P1's three lineages and our PCA: northern lineage (Lake Pulmanki, Tanafjord, NES-3, NES-4; 28), Kattegat lineage (12) and Iberian lineage (10 Portugal fish plus ENV1825 by genetics alone; 11). NES-1 and NES-2 (admixed intermediates) unassigned. Lake Pulmanki is not split from the fjords (FST 0.000-0.004, no clear structure in P1).

**Rationale**  
Published lineages with FST support, concordant with our PCA and kinship

**Evidence**  
P1 (Table 2, Results, Discussion); pca/pca.tsv; kinship/pairs_stats.tsv  
Policy 42

## DEC6

**Can the Table 1 coordinates of the Portugal site serve as the provenance of fish obtained from local coastal commercial fisheries?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMEA118444206-SAMEA118444215

No: keep the place Portugal, North Atlantic Ocean, Figueira Foz (record and P1 regional assignment; the fishery is local and coastal) and leave coordinates blank; the paper's point is given in location_notes because it may mark the town or landing place rather than the catch. Independent reviewer (Fable) recommended the same.

**Rationale**  
Landing or reference point is not a capture point

**Evidence**  
P1 (Sampling, Table 1); P2 (Table S1)  
Policy 9, 49
