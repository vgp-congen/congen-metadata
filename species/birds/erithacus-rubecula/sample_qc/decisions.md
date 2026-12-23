# *Erithacus rubecula* · Review decisions

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

**17 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC6](#dec6) | Data type | What library type are the reference individual's sheet runs, and do the reviewers' calls count? | settled |
| [DEC1](#dec1) | QC or identity | How do kinship statistics calibrate in this cohort, and which pairs are related? | settled |
| [DEC16](#dec16) | QC or identity | Which biological populations can be assigned? | settled |
| [DEC17](#dec17) | QC or identity | Is the default cohort, pruned for close relatives, acceptable without reviewed changes? | settled |
| [DEC5](#dec5) | Other | Where did the 63 PRJEB71790 birds come from? | settled |
| [DEC7](#dec7) | Other | Are the reference individual's genotypes suitable for ordinary use? | settled |
| [DEC8](#dec8) | Other | Are the genotypes of the shallow sample PN1886 suitable for ordinary use? | settled |
| [DEC9](#dec9) | Relatedness | How are PN1886 and PN1890 related? | settled |
| [DEC10](#dec10) | Relatedness | How are N328777 and N328798 related? | settled |
| [DEC11](#dec11) | Relatedness | How are N790315 and N790318 related? | settled |
| [DEC12](#dec12) | Other | Where did the B10K robin OUT-0015 come from? | settled |
| [DEC13](#dec13) | Other | How is a sample with short-insert and mate-pair libraries classified? | settled |
| [DEC14](#dec14) | Other | Is SAMEA115094643 the southern-site bird P1 says clusters with the GU migrants, and what follows? | settled |
| [DEC15](#dec15) | Other | Where did the reference individual come from? | settled |
| [DEC2](#dec2) | Metadata | Which paper generated the PRJEB71790 runs? | settled |
| [DEC3](#dec3) | Metadata | Which paper generated the reference individual's sheet runs? | settled |
| [DEC4](#dec4) | Metadata | Which paper generated the B10K robin runs? | settled |

## DEC6

**What library type are the reference individual's sheet runs, and do the reviewers' calls count?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMEA4760689

WGS: 10x (data_basis paper); the reviewers' manual fails and accepted f_miss and het_f flags name missingness and heterozygosity, which are disregarded on 10x data, so the rule result is pass

**Rationale**  
genome note and ENA protocol agree for all four runs

**Evidence**  
P3:Methods; P3:Table 1; D1; D2; reviews.json  
Policy 11, 32

## DEC1

**How do kinship statistics calibrate in this cohort, and which pairs are related?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMEA115094611; SAMEA115094612; SAMEA115094618; SAMEA115094620; SAMEA115094632; SAMEA115094644; SAMEA115094645; SAMEA115094646; SAMEA115094667; SAMEA115094669

Filtered KING-robust and IBS0 on the 32-sequence autosomal panel separate three first-degree pairs (KING 0.23-0.25, IBS0 0.0001-0.0057) from a background whose within-site medians are about -0.01 to -0.005 (IBS0 about 0.03); two weaker ties (KING 0.088 and 0.053) are recorded; KING is depressed between the resident (Sierra Ojén, Ceuta) and migrant clusters (median about -0.06); the genome sample lowers IBS0 with every partner

**Rationale**  
within- and between-group distributions, sensitivity settings, Z-chromosome checks and records agree

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/sex_pairs.tsv; biosamples.tsv; calls.md (Kinship calibration)  
Policy 25, 34, 41

## DEC16

**Which biological populations can be assigned?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMEA115094610-SAMEA115094672; SAMN12253986

two: continental migrants (central and northern Spain, north coast, Germany, plus SAMEA115094643) and continental residents (Sierra Ojén and Ceuta); the UK genome sample is left unassigned

**Rationale**  
P1 reports clear separation of continental migrants and residents; our kinship distributions agree

**Evidence**  
P1:Results; kinship/pairs_stats.tsv; pca/; populations.tsv  
Policy 42

## DEC17

**Is the default cohort, pruned for close relatives, acceptable without reviewed changes?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMEA115094618; SAMEA115094620; SAMEA115094644; SAMEA115094646; SAMEA115094667; SAMEA115094669

yes: one member of each first-degree pair is left out by the standard selection; weaker ties cost nothing; no reviewed inclusions or exclusions

**Rationale**  
three isolated first-degree pairs, no extended family over-sampled, no haploid-like or concern samples

**Evidence**  
unrelated.tsv; pairs.tsv; calls.md (Default cohort)  
Policy 41, 14

## DEC5

**Where did the 63 PRJEB71790 birds come from?**

Other · Settled by an agent · 2026-12-21 · Affects PRJEB71790

wild (type_basis paper); provenance from each BioSample locality (record), no coordinates

**Rationale**  
P1 describes blood samples from wild breeding populations, classified by ringing and capture-recapture, taken under fieldwork permits; no competing origin

**Evidence**  
P1:Methods; P1:Permits; biosamples.tsv  
Policy 6, 9, 19

## DEC7

**Are the reference individual's genotypes suitable for ordinary use?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA4760689

fail by judgement: genotype-dependent missingness (high-depth homozygous-reference genotypes missing)

**Rationale**  
about a quarter of its homozygous-reference genotypes are no-calls despite reference-only reads, genome-wide; called-site heterozygosity and F are biased; independent reviewer leaned pass with notes (calls.md)

**Evidence**  
QC VCF (plink_input.vcf.gz); kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; calls.md (SAMEA4760689)  
Policy 23, 47, 38, 37

## DEC8

**Are the genotypes of the shallow sample PN1886 suitable for ordinary use?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA115094667

pass with notes: low-depth heterozygote dropout explains its pipeline F; filtered genotypes are ordinary but few (14,132 sites)

**Rationale**  
depth explains the pattern; filtered F, allele-balance shift and a clear kinship signal are ordinary

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; P1:Methods  
Policy 23

## DEC9

**How are PN1886 and PN1890 related?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMEA115094667; SAMEA115094669

close relative (parent-offspring pattern), separate

**Rationale**  
KING 0.248 with 7 opposite homozygotes in 14,082 sites, stable across depth settings; both female, same site and day

**Evidence**  
kinship/pairs_stats.tsv; kinship/sex_pairs.tsv; biosamples.tsv  
Policy 41, 25

## DEC10

**How are N328777 and N328798 related?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMEA115094644; SAMEA115094646

close relative (parent-offspring pattern), separate

**Rationale**  
KING 0.243 with 10 opposite homozygotes in 81,666 sites; both female, consecutive days at Sierra Ojén

**Evidence**  
kinship/pairs_stats.tsv; kinship/sex_pairs.tsv; biosamples.tsv  
Policy 41, 25

## DEC11

**How are N790315 and N790318 related?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMEA115094618; SAMEA115094620

close relative (full-sibling pattern), separate

**Rationale**  
KING 0.231, IBS0 about a fifth of background; sampled together; near-zero Z opposite homozygotes

**Evidence**  
kinship/pairs_stats.tsv; kinship/sex_pairs.tsv; biosamples.tsv  
Policy 41, 25

## DEC12

**Where did the B10K robin OUT-0015 come from?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN12253986

wild (type_basis paper); location Germany: Lower Saxony, Botanical Garden Oldenburg, 53.15 N 8.16 E (paper)

**Rationale**  
colour-ringed bird from a field site, no captivity recorded in a table that records it; no competing origin

**Evidence**  
P4:Supplementary Table 1; biosamples.tsv  
Policy 19, 9

## DEC13

**How is a sample with short-insert and mate-pair libraries classified?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN12253986

WGS: mate-pair libraries are 54% of bases, not clearly dominant

**Rationale**  
POLICY 11 default for mixed WGS preparations

**Evidence**  
P4:Supplementary Table 2; runs.tsv; D1  
Policy 11

## DEC14

**Is SAMEA115094643 the southern-site bird P1 says clusters with the GU migrants, and what follows?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA115094643

yes, inferred: the only Sierra Ojén sample that groups genetically with central-Spain migrants, sampled in August; keep the record locality as the sampling site with a note and location note; assign it to the migrant population

**Rationale**  
count, site, season and the distinctive genetic pattern agree; no other candidate among the 23 Sierra Ojén samples

**Evidence**  
P1:Results; kinship/pairs_stats.tsv; biosamples.tsv; calls.md (SAMEA115094643)  
Policy 9, 10, 42

## DEC15

**Where did the reference individual come from?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA4760689

wild (type_basis paper); location United Kingdom: Lincolnshire, Eagle, 53.1937, -0.6891 (paper)

**Rationale**  
genome note: blood from a live free-living bird caught under a ringing licence

**Evidence**  
P3:Methods; P3:Table 1  
Policy 19, 9

## DEC2

**Which paper generated the PRJEB71790 runs?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJEB71790

P1 (Langebrake et al. 2026 bioRxiv preprint), link data_availability

**Rationale**  
the data statement names PRJEB71790 and the methods match the runs

**Evidence**  
P1; D2; D3  
Policy 2, 12

## DEC3

**Which paper generated the reference individual's sheet runs?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMEA4760689

P3 (Dunn et al. 2021 genome note), link data_availability: Table 1 lists the four experiments of the sheet runs

**Rationale**  
Table 1 lists ERX3341631-ERX3341634, the sheet runs' experiments

**Evidence**  
P3:Table 1; D1; D2  
Policy 2

## DEC4

**Which paper generated the B10K robin runs?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMN12253986

P4 (Feng et al. 2020 Nature), link data_availability: Supplementary Table 1 lists the three sheet runs

**Rationale**  
supplement lists SRR9853700, SRR9853701, SRR9853703 and the BioProject links the paper

**Evidence**  
P4:Supplementary Table 1; P4:Supplementary Table 2; BP(PRJNA545868)  
Policy 2
