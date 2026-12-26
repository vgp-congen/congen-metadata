# *Aulonocara stuartgranti* · Review decisions

Prepared by AI review agents on 2026-12-26 · **Reviewed by Tim on 2026-12-26** · [Summary](README.md)

**19 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC16](#dec16) | Sample type | Which wild, passing fish form the default cohort, and how are they grouped? | settled |
| [DEC1](#dec1) | QC or identity | How do filtered KING, IBS0 and k0 separate relationship classes in this species? | settled |
| [DEC13](#dec13) | QC or identity | Are the maisoni-labelled fish and the Cape Maclear fish another species or genetically divergent? | settled |
| [DEC2](#dec2) | Relatedness | Which chromosomes form the primary panel? | settled |
| [DEC3](#dec3) | Other | Where were the trio parents and the Bangor aquaria fish born? | settled |
| [DEC4](#dec4) | Other | What is the origin of the fish labelled Aulonocara stuartgranti maisoni? | settled |
| [DEC5](#dec5) | Other | What are the 24 PRJEB48145 fish and where did their stock come from? | settled |
| [DEC6](#dec6) | Other | Are the genotypes of SAMEA115844138 usable for ordinary population genomics? | settled |
| [DEC7](#dec7) | Other | Are the genotypes of SAMEA115844173 usable for ordinary population genomics? | settled |
| [DEC8](#dec8) | Other | Are the genotypes of SAMEA1877489 usable for ordinary population genomics? | settled |
| [DEC9](#dec9) | Relatedness | How are the 24 lab fish related? | settled |
| [DEC10](#dec10) | Relatedness | How is the Bangor aquaria fish related to the Usisya trio father? | settled |
| [DEC17](#dec17) | Relatedness | How are SAMEA115844173 and SAMEA115844220 related? | settled |
| [DEC18](#dec18) | Other | What is the origin of the trio offspring? | settled |
| [DEC19](#dec19) | Other | What is the origin of the four PRJEB21343 field samples? | settled |
| [DEC11](#dec11) | Metadata | What provenance place does the Bangor aquaria fish get? | settled |
| [DEC12](#dec12) | Metadata | Should the Usisya location in P3 Table S1 be adopted for SAMEA1877489? | settled |
| [DEC14](#dec14) | Metadata | Which paper generated the PRJEB1254 runs of the three samples absent from P1 Table S4? | settled |
| [DEC15](#dec15) | Metadata | Which paper generated the 24 A. stuartgranti runs in PRJEB48145? | settled |

## DEC16

**Which wild, passing fish form the default cohort, and how are they grouped?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMEA117805487; SAMEA117805547; SAMEA117805548; SAMEA117806099

Four wild fish: SAMEA117805487, SAMEA117805547 and SAMEA117805548 (Nkhata Bay, mutually unrelated) and SAMEA117806099 (Thumbi West, Cape Maclear). Populations: Nkhata Bay (3) and Cape Maclear (1) are kept apart (strong differentiation, separate form label in P2); lab stocks assigned as Cambridge lab stock and Usisya lab strain; SAMEA1877489 unassigned. No selection overrides.

**Rationale**  
all other fish are captive, possibly captive or of unknown origin

**Evidence**  
unrelated.tsv; populations.tsv; kinship/pairs_stats.tsv; P2 Table S1  
Policy 14, 41, 42

## DEC1

**How do filtered KING, IBS0 and k0 separate relationship classes in this species?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMEA1920096; SAMEA1920097; SAMEA1920098; SAMEA2661292; SAMEA2661294; SAMEA117806133; SAMEA115844138-SAMEA115844221; SAMEA117805487; SAMEA117805547; SAMEA117805548

Calibrated on the recorded trio: parent-offspring filtered KING 0.239-0.243 with IBS0 &lt;=0.0014 and k0 0.01-0.05; full sibs 0.26-0.27 with k0 0.21-0.26; unrelated wild fish from one site -0.04 to -0.01 with k0 0.93-1.00; unrelated breeding pair -0.008. First-degree calls need KING near 0.2-0.33 with near-zero IBS0; second-degree ties sit near 0.10-0.14 with k0 0.4-0.6. Comparisons between populations and lab stocks are strongly negative (-0.1 to -0.6) through population structure and inbreeding, so they carry no relationship information. One whole-row shift: SAMEA115844138 (mixed DNA) raises its KING against every partner.

**Rationale**  
recorded trio fits exactly; values stable across dp6_gq20, filtered and dp10_gq20 and in the whole panel

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/known_pairs.tsv; P1 Supplementary Table 4  
Policy 25, 34, 41

## DEC13

**Are the maisoni-labelled fish and the Cape Maclear fish another species or genetically divergent?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMEA1877489; SAMEA117806099

No other-species call and no divergent flag. No taxon maisoni exists in NCBI Taxonomy or Eschmeyer Aulonocara; SAMEA1877489 keeps recorded subspecies: maisoni. SAMEA117806099 (listed by P2 as stuartgranti-cape-maclear) keeps a descriptive note. Both are set apart only as much as other populations (median filtered KING -0.32 and -0.33), consistent with population structure.

**Rationale**  
no independently supported species name; divergence within population structure (POLICY 27)

**Evidence**  
D5; D6; P2 Table S1; P3 Table S1; kinship/samples_stats.tsv; GenomeArk plink.eigenvec  
Policy 27, 48

## DEC2

**Which chromosomes form the primary panel?**

Relatedness · Settled by an agent · 2026-12-21 · Affects species

Nuclear panel of all 22 assembled chromosomes (OZ245580.1-OZ245601.1); mitochondrion organellar; no sex-linked sequence assigned. The sex system of A. stuartgranti is unresolved and the assembly labels no sex chromosome. Recorded sexes in the 24 lab fish show no depth difference on any chromosome, and an apparent heterozygosity difference on chromosome 19 disappears within each full-sib family (it is family, not sex).

**Rationale**  
no documented sex chromosome; cohort check shows none

**Evidence**  
D7; kinship/chromosome_stats.tsv; P2 main text (Inversions contribute to sex determination)  
Policy 25, 44

## DEC3

**Where were the trio parents and the Bangor aquaria fish born?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA1920096; SAMEA1920097; SAMEA117806133

captive (possible) with the note origin unknown: may be wild-born or captive-bred. All three were held in captivity (lab breeding pair, Bangor aquaria) and no source records their birthplace; later papers describe a lab strain founded from Usisya, and filtered F 0.17-0.35 with a second-degree tie between SAMEA117806133 and the father lean towards lab-bred stock. Wild-caught and held remains plausible.

**Rationale**  
captive animals with unrecorded birthplace (SPEC 6.1.1); genetics lean but cannot set a type

**Evidence**  
P1 Results and Author contributions; P2 Supplementary Materials (Species cross; Sample collection); P3 Materials and methods; records; kinship/samples_stats.tsv; Fable review in calls.md  
Policy 19, 54

## DEC4

**What is the origin of the fish labelled Aulonocara stuartgranti maisoni?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA1877489

unknown. The record says No collection site info; it is not among P1 samples; P2 gives no location; P3 gives Usisya without basis ([DEC12](#dec12)). Nothing distinguishes wild-caught, captive-bred or aquarium-trade origin.

**Rationale**  
no source supports any origin over another

**Evidence**  
record; P1 Supplementary Table 4 and Methods; P2 Table S1; P3 Table S1  
Policy 6, 19, 54

## DEC5

**What are the 24 PRJEB48145 fish and where did their stock come from?**

Other · Settled by an agent · 2026-12-21 · Affects PRJEB48145

captive, note lab stock: adult fin clips taken in 2024 at the Cambridge university aquarium from laboratory stocks established in the UK before 2014; they form two full-sib families. No wild origin is assigned: no source ties these fish to the Usisya lab strain that P2 and P3 used as a cross founder, and they are not close kin of the Usisya trio.

**Rationale**  
BioProject statement and records establish lab stock; stock origin undocumented

**Evidence**  
BioProject PRJEB48145 description; records; P2 Supplementary Materials (Species cross); P3 Materials and methods; kinship/pairs_stats.tsv  
Policy 9, 19

## DEC6

**Are the genotypes of SAMEA115844138 usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA115844138

Fail by judgement: mixed DNA (excess allele-imbalanced heterozygotes on all chromosomes). About 40% of its heterozygotes sit at 10-35% ALT (sibs about 15%), allele-balance tails, ab_shift and other-allele reads at homozygotes are many times the family A values, filtered F -0.39 against -0.03 to -0.07 in sibs, 3169 private sites against 102-332 in the other lab fish, on all 22 chromosomes, with no damage signal. A balanced-allele F1 hybrid and triploidy do not fit.

**Rationale**  
compelling, widespread genotype distortion with a supported mixture signature (SPEC 6.4); independent reviewer agreed

**Evidence**  
kinship/het_hist.tsv; kinship/samples_stats.tsv; kinship/hom_bins.tsv; kinship/chromosome_stats.tsv; kinship/qc_comparisons.tsv; reviews.json (two accepted qc:het_f&lt;-0.1 flags); calls.md DNA quality  
Policy 23, 47

## DEC7

**Are the genotypes of SAMEA115844173 usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA115844173

Pass with concern: low-level second-allele reads at homozygous calls rising with allele frequency (c_hom 0.0157 against a family A median of 0.0028) and two-sided allele-balance tails, consistent with a minor DNA mixture, while filtered heterozygosity stays inside the sib range. Next check: a read-level contamination estimate from the BAM against population allele frequencies.

**Rationale**  
substantial departure from family A peers with corroboration; genotype effect modest (SPEC 6.4)

**Evidence**  
kinship/samples_stats.tsv; kinship/hom_bins.tsv; kinship/het_hist.tsv; kinship/qc_comparisons.tsv; reviews.json (two accepted qc:het_f&lt;-0.1 flags); calls.md DNA quality  
Policy 23, 47

## DEC8

**Are the genotypes of SAMEA1877489 usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA1877489

Pass with concern: other-allele reads at homozygous calls rise with allele frequency (c_hom 0.0153 against 0.0010-0.0023 in protocol peers), hom_mixed and visible ALT reads at reference homozygotes are the cohort maxima, and shared heterozygotes are skewed while private ones are balanced, consistent with a minor DNA mixture from outside the cohort. No population peer exists to judge its heterozygosity. Next check: a read-level contamination estimate from the BAM against population allele frequencies.

**Rationale**  
substantial departure from protocol peers with corroboration; magnitude modest (SPEC 6.4)

**Evidence**  
kinship/samples_stats.tsv; kinship/hom_bins.tsv; kinship/het_hist.tsv; kinship/qc_comparisons.tsv; calls.md DNA quality  
Policy 23, 47

## DEC9

**How are the 24 lab fish related?**

Relatedness · Settled by an agent · 2026-12-21 · Affects PRJEB48145

Two first-degree clusters: family A (SAMEA115844138, SAMEA115844149, SAMEA115844150, SAMEA115844160, SAMEA115844161, SAMEA115844171, SAMEA115844172, SAMEA115844173, SAMEA115844197) and family B (13 fish), filtered KING 0.15-0.33 within and about -0.1 to 0.07 between; SAMEA115844219 and SAMEA115844220 have second-degree ties. All 114 within-family pairs are listed: close relative where KING &gt;= 0.18 and k0 &lt;= 0.35, otherwise uncertain leaning first-degree (k0 for sibs spreads 0.05-0.48 in these inbred families); both separate. Ties of SAMEA115844219 (KING 0.10-0.13, k0 0.4-0.57) are more distant relatives (record); SAMEA115844173 with SAMEA115844220 is [DEC17](#dec17). All are captive, so the default cohort is unchanged; listing them keeps only one fish per family in the PCA fit.

**Rationale**  
kinship within the calibrated first-degree range

**Evidence**  
kinship/pairs_stats.tsv; kinship/kinship.html; [DEC1](#dec1)  
Policy 25, 41

## DEC10

**How is the Bangor aquaria fish related to the Usisya trio father?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMEA117806133; SAMEA1920096

more distant relative (likely second degree), cohort_effect record: filtered KING 0.097, k0 0.38, 581 opposite homozygotes (parent-offspring ruled out); unrelated to the mother. Full sibs less likely.

**Rationale**  
kinship against [DEC1](#dec1) calibration; SAMEA117806133 strongly inbred

**Evidence**  
kinship/pairs_stats.tsv; [DEC1](#dec1)  
Policy 25, 41

## DEC17

**How are SAMEA115844173 and SAMEA115844220 related?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMEA115844173; SAMEA115844220

uncertain, leaning to a distant relationship (cohort_effect record): KING 0.072 but low IBS0 (k0 0.27), which the suspected minor mixture in SAMEA115844173 ([DEC7](#dec7)) could explain. Both captive; no cohort effect.

**Rationale**  
conflicting KING and IBS0 with a known distortion in one member

**Evidence**  
kinship/pairs_stats.tsv; [DEC1](#dec1); [DEC7](#dec7)  
Policy 25, 41

## DEC18

**What is the origin of the trio offspring?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA1920098; SAMEA2661292; SAMEA2661294

captive, notes lab stock and flag: lab-bred offspring of a deliberate pair mating (SAMEA1920096 x SAMEA1920097). P1 reared the trio offspring; the two female offspring are recorded as offspring and kinship shows they are full sibs of SAMEA1920098 from the same pair.

**Rationale**  
SPEC 6.1.2 rule 1 (deliberate mating in captivity)

**Evidence**  
P1 Results, Author contributions, Supplementary Table 4; records; kinship/pairs_stats.tsv  
Policy 19, 20

## DEC19

**What is the origin of the four PRJEB21343 field samples?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA117805487; SAMEA117805547; SAMEA117805548; SAMEA117806099

wild, basis paper: P2 field collections in Malawi in 2016-2017; record sites and dates match P2 Table S1.

**Rationale**  
direct paper and record evidence

**Evidence**  
P2 Supplementary Materials (Sample collection); P2 Table S1; records  
Policy 19

## DEC11

**What provenance place does the Bangor aquaria fish get?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMEA117806133

Malawi: Usisya, basis judgement: P3 Table S1 gives Usisya; read as the wild origin of its lab stock, corroborated by second-degree kinship with the Usisya trio father ([DEC10](#dec10)). The Bangor aquaria point is a holding place and is not used.

**Rationale**  
paper value plus kinship corroboration; holding facility excluded (SPEC 6.5)

**Evidence**  
P3 Table S1; record sample_description; kinship/pairs_stats.tsv  
Policy 9

## DEC12

**Should the Usisya location in P3 Table S1 be adopted for SAMEA1877489?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMEA1877489

No: provenance left empty. P3 gives Usisya to every non-field A. stuartgranti row, including SAMEA1877440 which P2 leaves without location; the record says no collection site info and P2 gives none; the fish is unrelated to the Usisya trio. Both accounts are kept in location_notes.

**Rationale**  
unsupported blanket label conflicting with the record and P2

**Evidence**  
P3 Table S1; P2 Table S1; record; kinship/pairs_stats.tsv  
Policy 9

## DEC14

**Which paper generated the PRJEB1254 runs of the three samples absent from P1 Table S4?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMEA1877489; SAMEA2661292; SAMEA2661294

P1 by sample_match: P2 states its 118 PRJEB1254 samples (which include these three) were already sequenced as part of P1; P1 data statement names PRJEB1254; runs are Sanger HiSeq 2000 libraries with 100 bp and 125 bp reads as P1 describes. P1 does not list or analyse them.

**Rationale**  
second author statement plus matching project, centre and protocol

**Evidence**  
P1 Supplementary Methods and Table 4; P2 Supplementary Materials (Sample collection); runs.tsv  
Policy 2

## DEC15

**Which paper generated the 24 A. stuartgranti runs in PRJEB48145?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJEB48145

unpublished: the BioProject is a pre-publication release and no paper reports these 24 fish. P3 sequenced only the cross male founder and hybrid males and lists none of them; P2 Table S5 lists one A. stuartgranti G0 male without a BioSample, which cannot be matched to these fish.

**Rationale**  
searches found no generating paper

**Evidence**  
BioProject PRJEB48145; P2 Table S5; P3 Table S1 and Methods; D4; search records in bioprojects.tsv  
Policy 2
