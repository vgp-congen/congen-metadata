# *Rhamphochromis sp* · Review decisions

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

**8 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC4](#dec4) | Duplicates | How should kinship be calibrated in this cohort, and are any pairs relatives or duplicates? | settled |
| [DEC2](#dec2) | Sample type | Are the eight June-2009 Blumer et al. samples wild, given that P3 counts only seven wild Blumer specimens where Table S1 lists nine? | settled |
| [DEC9](#dec9) | QC or identity | Do the unusual diagnostics of SAMN47584600, SAMN47584601 (allele-balance tails, pipeline F) or SAMEA117806297 (low heterozygosity) amount to a DNA quality concern or failure? | settled |
| [DEC1](#dec1) | Other | Where was SAMEA117806297 (Blumer et al. specimen aqm) born, and what kind of stock is it? | settled |
| [DEC3](#dec3) | Other | What provenance do SAMN47584600 and SAMN47584601 have, given BioSample geo_loc_name 'Tanzania: Lake Chilingali'? | settled |
| [DEC6](#dec6) | Other | Which biological populations should be proposed? | settled |
| [DEC7](#dec7) | Metadata | Which paper generated the nine PRJEB21343 runs on the sheet? | settled |
| [DEC8](#dec8) | Metadata | Which paper generated the two PRJNA1241418 runs on the sheet? | settled |

## DEC4

**How should kinship be calibrated in this cohort, and are any pairs relatives or duplicates?**

Duplicates · Settled by an agent · 2026-12-22 · Affects species

Calibrated on the ten wild Lake Chilingali fish: filtered KING -0.015 to 0.036, IBS0 0.026-0.033, k0 0.76-0.97; no pair approaches second degree (about 0.125) or a same-genome pattern; all 15 reviewed pairs unrelated or distant, none affecting the cohort. The aquarium-strain fish's negative row (-0.054 to -0.079) is population differentiation. PLINK's negative KING for the two 9x Yang et al. fish is heterozygote dropout; filtered values are ordinary. Nuclear 22-chromosome panel (sex system unknown).

**Rationale**  
Filtered statistics on about 57,000 joint sites per Sanger pair and 20,000-35,000 with the shallow fish; ranks stable at dp6, dp10 and transversions; same-batch tissue pairs are distinct unrelated fish

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/whole/pairs_stats.tsv; kinship/panel.json; calls.md 'Kinship'  
Policy 25, 34, 41

## DEC2

**Are the eight June-2009 Blumer et al. samples wild, given that P3 counts only seven wild Blumer specimens where Table S1 lists nine?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMEA117806289-SAMEA117806296

wild (type_basis paper) for all eight; P3's count is treated as a miscount that singles out none of them

**Rationale**  
All eight carry the 2009-06-01 collection date of the documented June 2009 field visit and batch-style field IDs; P3's total of 11 genomes (8 Blumer + 3 Yang) is one short of the 12 published (9 in P2 Table S1, 3 in P1 Table S3), so its Blumer count is the one in error; genetically homogeneous with the 2004 wild fish; the alternative is hypothetical; independent reviewer (Fable) agreed

**Evidence**  
P3:MC858; P4:Part 1; P6:Materials and methods; P2:Table S1; biosamples.tsv; kinship/pairs_stats.tsv; calls.md 'Sample types'  
Policy 19, 6

## DEC9

**Do the unusual diagnostics of SAMN47584600, SAMN47584601 (allele-balance tails, pipeline F) or SAMEA117806297 (low heterozygosity) amount to a DNA quality concern or failure?**

QC or identity · Settled by an agent · 2026-12-22 · Affects SAMN47584600; SAMN47584601; SAMEA117806297

No: all three pass with no DNA quality note. The Yang et al. allele-balance values rest on about 800-875 heterozygotes at twice their median depth and their pipeline F disappears after depth filtering; SAMEA117806297's lower heterozygosity at ordinary depth is coherent with a captive stock and shows no mixture or damage signal

**Rationale**  
Damage predicts a transition excess among skewed or private heterozygotes: absent (skewed Ti fraction 0.59 and 0.61 against 0.61-0.62, private Ti/Tv 1.45 and 1.60 against 1.71-1.88); mixture predicts excess heterozygosity and inflated sharing: absent; filtered heterozygosity and kinship ordinary; batch and depth explain the remaining differences; independent reviewer (Fable) agreed. Restates [DEC5](#dec5) with its damage test worded correctly

**Evidence**  
kinship/samples_stats.tsv; kinship/substitutions.tsv; kinship/qc_comparisons.tsv; calls.md 'DNA quality'  
Policy 23

<details>
<summary>Earlier decisions · DEC5</summary>

**DEC5** · 2026-12-22 · agent  
No: all three pass with no DNA quality note. The Yang et al. allele-balance values rest on about 800-875 heterozygotes at twice their median depth and their pipeline F disappears after depth filtering; SAMEA117806297's lower heterozygosity at ordinary depth is coherent with a captive stock and shows no mixture or damage signal

</details>

## DEC1

**Where was SAMEA117806297 (Blumer et al. specimen aqm) born, and what kind of stock is it?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA117806297

captive, note lab stock: the one aquarium-strain specimen among the Blumer et al. genomes; captive-born; research stock favoured over an ornamental (bred line) strain; provenance Lake Chilingali as the founders' origin

**Rationale**  
Only sample with a non-field specimen ID (aqm) and no collection date; P3 says one Blumer specimen came from an aquarium strain; genetically set apart from all ten wild fish with lower heterozygosity in the same batch; no wild collection after January 2011; P2's four aquarium-trade samples fit the D16-A01-A04 series better; independent reviewer (Fable) agreed

**Evidence**  
P3:MC858; P2:Table S1; P2:Supplementary Materials (Sample collection); P4:p. 10; biosamples.tsv collection date; kinship/samples_stats.tsv; kinship/pairs_stats.tsv; calls.md 'Sample types'  
Policy 19, 49, 54

## DEC3

**What provenance do SAMN47584600 and SAMN47584601 have, given BioSample geo_loc_name 'Tanzania: Lake Chilingali'?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN47584600; SAMN47584601

Malawi: Lake Chilingali, -12.9400, 34.2100 (published lake position from P6 used as site coordinates), location_basis paper; the record's country is an error

**Rationale**  
P1 Table S3 gives Lake Chilingali for both; P4 places the lake in the Malawian part of the catchment west of Nkhotakota; the species is known only from this lake; P6 gives the lake's position; independent reviewer (Fable) agreed

**Evidence**  
P1:Table S3; P4:Part 1; P3:MC858; P6:Holotype; biosamples.tsv geo loc name  
Policy 9

## DEC6

**Which biological populations should be proposed?**

Other · Settled by an agent · 2026-12-22 · Affects species

One population, Lake Chilingali, for the ten wild fish (2004 and 2009); the aquarium-strain fish left unassigned

**Rationale**  
Single small lake, the species' only known locality; 2004 and 2009 samples genetically homogeneous (filtered KING -0.015 to 0.036 across years and batches; report PCA nearly flat, the 2004 pair at one edge as expected of a separate shallower batch); the captive strain is a separate, drifted demographic unit represented by one fish

**Evidence**  
P3:MC858; P4:Part 1; kinship/pairs_stats.tsv; pca/pca.tsv; calls.md 'Populations'  
Policy 42

## DEC7

**Which paper generated the nine PRJEB21343 runs on the sheet?**

Metadata · Settled by an agent · 2026-12-22 · Affects PRJEB21343

P2 (Blumer et al. 2025 Science), link data_availability via Table S1

**Rationale**  
Data statement points to Table S1, which lists all nine BioSamples and sequence IDs; methods describe the Sanger WGS libraries; single ENA submission released 2025-03-14

**Evidence**  
P2:Data and materials availability; P2:Table S1; D1  
Policy 2

## DEC8

**Which paper generated the two PRJNA1241418 runs on the sheet?**

Metadata · Settled by an agent · 2026-12-22 · Affects PRJNA1241418

P1 (Yang et al. 2026 Genome Research), link data_availability

**Rationale**  
Data statement names PRJNA1241418; Table S3 rows BR_6A and BR_6C match the isolates and raw read counts exactly

**Evidence**  
P1:Data access; P1:Table S3; D2  
Policy 2
