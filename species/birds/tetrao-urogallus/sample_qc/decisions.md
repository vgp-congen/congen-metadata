# *Tetrao urogallus* · Review decisions

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

**12 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC6](#dec6) | Sample type | Do the record place and coordinates of the hatching-station juveniles give a wild origin? | settled |
| [DEC11](#dec11) | Sample type | Which passing wild birds form the default cohort pruned for close relatives? | settled |
| [DEC10](#dec10) | QC or identity | Does the DNA quality screen raise a note, concern or failure for any other sample? | settled |
| [DEC2](#dec2) | Other | What is the origin of the 13 adults from forest habitats in Bulgaria, Austria, Slovakia and Sweden? | settled |
| [DEC3](#dec3) | Other | What is the origin of the two juveniles recorded at a hatching station? | settled |
| [DEC7](#dec7) | Relatedness | How do kinship statistics calibrate in this cohort and are any first- or second-degree relatives present? | settled |
| [DEC8](#dec8) | Relatedness | Are the two hatching-station juveniles half siblings, as the records query? | settled |
| [DEC9](#dec9) | Other | Is the DNA of SAMEA111437140 usable for ordinary population genomics given its excess other-allele reads at homozygous calls? | settled |
| [DEC12](#dec12) | Other | Which biological populations can be assigned? | settled |
| [DEC1](#dec1) | Metadata | Which paper generated the 15 sheet runs of PRJEB58761? | settled |
| [DEC4](#dec4) | Metadata | Which provenance applies when the record region (Alps &#124; Styria) and coordinates (Vorarlberg) disagree? | settled |
| [DEC5](#dec5) | Metadata | Which provenance applies when the record coordinates fall just outside Styria (Lavamünd, Carinthia)? | settled |

## DEC6

**Do the record place and coordinates of the hatching-station juveniles give a wild origin?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMEA111437131; SAMEA111437141

no: provenance empty (location_basis none); the coordinates mark the facility and fall in Czechia, not Slovakia; facility details in location_notes

**Rationale**  
A facility gives no biological origin; parents and founders not traced to one wild place

**Evidence**  
biosamples.tsv; D3; D4; D5; calls.md Provenance  
Policy 9

## DEC11

**Which passing wild birds form the default cohort pruned for close relatives?**

Sample type · Settled by an agent · 2026-12-22 · Affects species

All 13 wild adults; no separate links; the two captive juveniles are not candidates

**Rationale**  
No close relatives, duplicates, concerns, genome sample or hybrids among the wild birds

**Evidence**  
unrelated.tsv; pairs.tsv; [DEC7](#dec7); calls.md Default cohort  
Policy 14, 41

## DEC10

**Does the DNA quality screen raise a note, concern or failure for any other sample?**

QC or identity · Settled by an agent · 2026-12-22 · Affects SAMEA111437128; SAMEA111437129; SAMEA111437130; SAMEA111437131; SAMEA111437132; SAMEA111437133; SAMEA111437134; SAMEA111437135; SAMEA111437136; SAMEA111437137; SAMEA111437139; SAMEA111437141; SAMEA111437142; SAMEA111437143

no: all 14 pass with ordinary DNA quality; high F in SAMEA111437129 and SAMEA111437135 is genuine homozygosity at full depth; extra heterozygosity in SAMEA111437141 has clean allele balance

**Rationale**  
Species and group comparisons, damage screen, allele-balance and homozygote diagnostics ordinary. Independent reviewer agreed

**Evidence**  
kinship/qc_comparisons.tsv; kinship/samples_stats.tsv; kinship/substitutions.tsv; calls.md DNA quality  
Policy 23

## DEC2

**What is the origin of the 13 adults from forest habitats in Bulgaria, Austria, Slovakia and Sweden?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA111437128; SAMEA111437129; SAMEA111437130; SAMEA111437132; SAMEA111437133; SAMEA111437134; SAMEA111437135; SAMEA111437136; SAMEA111437137; SAMEA111437139; SAMEA111437140; SAMEA111437142; SAMEA111437143

wild (type_basis record)

**Rationale**  
Adults from natural forest habitats, field collectors, project samples natural populations; the submission marks captive birds separately; no competing origin found. Independent reviewer agreed

**Evidence**  
biosamples.tsv habitat, lifestage, collected_by; [BP(PRJEB58761)]; P2; calls.md Sample type  
Policy 19

## DEC3

**What is the origin of the two juveniles recorded at a hatching station?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA111437131; SAMEA111437141

captive (type_basis record), note captive breeding programme

**Rationale**  
Record: juvenile at a hatching station; the only facility found near the coordinates breeds from a captive flock (D4, D5); a wild-egg origin is unsupported. Independent reviewer agreed; a captive (possible) reading was considered

**Evidence**  
biosamples.tsv habitat, lifestage, relationship; D2; D3; D4; D5; calls.md Sample type  
Policy 19, 20

## DEC7

**How do kinship statistics calibrate in this cohort and are any first- or second-degree relatives present?**

Relatedness · Settled by an agent · 2026-12-22 · Affects species

No first- or second-degree relatives or duplicates: highest filtered KING 0.055 (within Bulgaria, the population background, k0 0.88-0.96 against a Bulgarian background); no whole-row shifts; KING-robust is depressed for inbred birds (SAMEA111437129, SAMEA111437135) and between regions

**Rationale**  
Primary filtered KING/IBS0 with depth-sensitivity, transversion and background checks; 15 high-depth birds

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; Bulgarian background run (calls.md Kinship calibration)  
Policy 25, 34

## DEC8

**Are the two hatching-station juveniles half siblings, as the records query?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMEA111437131; SAMEA111437141

unrelated or distant: the genetics do not support the queried half-sibling link; cohort_effect none

**Rationale**  
KING -0.084 and k0 1.14 match unrelated Western Carpathian pairs; half siblings predict about half the opposite homozygotes

**Evidence**  
[R(SAMEA111437131):relationship]; kinship/pairs_stats.tsv; calls.md Kinship calibration  
Policy 25, 41

## DEC9

**Is the DNA of SAMEA111437140 usable for ordinary population genomics given its excess other-allele reads at homozygous calls?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA111437140

pass with notes: DNA quality note on low-level carry-over (about 0.8-1% of reads tracking SAMEA111437135); standard filters remove the affected calls

**Rationale**  
Signal explained, measured and genome-wide; filtered heterozygosity, kinship row and private variants ordinary. Independent reviewer agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/hom_bins.tsv; kinship/qc_comparisons.tsv; investigations/donor_check.py; calls.md DNA quality  
Policy 23, 47, 50

## DEC12

**Which biological populations can be assigned?**

Other · Settled by an agent · 2026-12-22 · Affects species

Four: Balkans (Rhodope, 5 birds), Alps (5), Western Carpathians (2 wild Slovak birds), Western boreal (Sweden, 1); the two captive hatching-station juveniles are left unassigned (stock of unknown origin; SAMEA111437141 genetically intermediate)

**Rationale**  
Major structure in the pipeline and report PCA and kinship, matching the regional groups of a genome-wide European study (P3); Alps-Carpathians split weaker (P2 plotted them together)

**Evidence**  
populations.tsv; archive GenomeArk plink.eigenvec; pca/; P2; P3; calls.md Populations  
Policy 42

## DEC1

**Which paper generated the 15 sheet runs of PRJEB58761?**

Metadata · Settled by an agent · 2026-12-22 · Affects PRJEB58761

none found: no publication reports generating these runs; P2 reuses them as an outgroup and P1 generated only the reference data (PRJEB57676)

**Rationale**  
BioProject and ENA study link no paper; full-text and keyword searches found only a reuse

**Evidence**  
[BP(PRJEB58761)]; D1; P1; P2; bioprojects.tsv searched  
Policy 2

## DEC4

**Which provenance applies when the record region (Alps &#124; Styria) and coordinates (Vorarlberg) disagree?**

Metadata · Settled by an agent · 2026-12-22 · Affects SAMEA111437135

location Austria: Alps; coordinates omitted; conflict described in location_notes and attention

**Rationale**  
Two record values about 300 km apart; no way to tell which is wrong; keep the shared detail

**Evidence**  
biosamples.tsv geographic fields; D3; calls.md Provenance  
Policy 9

## DEC5

**Which provenance applies when the record coordinates fall just outside Styria (Lavamünd, Carinthia)?**

Metadata · Settled by an agent · 2026-12-22 · Affects SAMEA111437136

location Austria: Alps with the record coordinates; Styria dropped from the place

**Rationale**  
Coordinates are bird-specific and lie near the Styrian border; region value identical on all Austrian records

**Evidence**  
biosamples.tsv geographic fields; D3; calls.md Provenance  
Policy 9
