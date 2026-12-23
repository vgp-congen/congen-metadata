# *Sprattus sprattus* · Review decisions

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

**6 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC5](#dec5) | Duplicates | Are the pools REV2 marked as king:duplicate the same genome? | settled |
| [DEC2](#dec2) | Data type | Is each sheet sample a pool of DNA from distinct individuals (pool_seq)? | settled |
| [DEC3](#dec3) | Data type | Where were the fish in the pools born (sample_type)? | settled |
| [DEC6](#dec6) | Data type | Which biological populations do the pools represent? | settled |
| [DEC4](#dec4) | QC or identity | What relationships can the kinship analysis resolve for this species? | settled |
| [DEC1](#dec1) | Metadata | Which paper generated the 19 sheet runs of PRJNA1023385? | settled |

## DEC5

**Are the pools REV2 marked as king:duplicate the same genome?**

Duplicates · Settled by an agent · 2026-12-22 · Affects SAMN37653107; SAMN37653108; SAMN37653109; SAMN37653111; SAMN37653112

No: each pair is two pools of different fish from different sampling events; relationship unrelated or distant, same_animal no, outcome not needed (both fail as pools)

**Rationale**  
The leads rest on PLINK KING 0.354-0.360, the top of a continuum of pool-pool values; records and table S1 give different fjords or years (LAND15 2015, LAND19 2019); independent review agreed

**Evidence**  
reviews.json REV2; plink.king; P1 (Table S1); biosamples.tsv; [DEC4](#dec4); calls.md Duplicate leads  
Policy 13, 22, 25

## DEC2

**Is each sheet sample a pool of DNA from distinct individuals (pool_seq)?**

Data type · Settled by an agent · 2026-12-22 · Affects species

pool_seq = yes for all 19; each fails QC as pool-seq and is excluded from kinship; data_type WGS

**Rationale**  
Methods: DNA "extracted individually and then pooled in equimolar quantities", one library per population pool; table S1 gives 50 fish per pool (42 BBS, 22 BS), the Results text 16-24; every BioSample records sample_type pool; independent review agreed

**Evidence**  
P1 (Methods, Pooled WGS; Results; Table S1); biosamples.tsv sample_type; bioprojects.tsv description; runs.tsv LibraryName; D2; calls.md Pooling  
Policy 31, 24, 26

## DEC3

**Where were the fish in the pools born (sample_type)?**

Data type · Settled by an agent · 2026-12-22 · Affects species

wild, type_basis paper, for all 19

**Rationale**  
The paper presents each pool as a population sample of a fishery species from a named sea or fjord site; no captive, hatchery or farm source is described; Landvikvannet is a natural colonization of a canal-opened lake; independent review agreed

**Evidence**  
P1 (Abstract; Fig. 1; Methods, Sample Collection; Introduction; Discussion; Table S1); calls.md Sample type  
Policy 19, 6

## DEC6

**Which biological populations do the pools represent?**

Data type · Settled by an agent · 2026-12-22 · Affects species

Five populations from the paper: Oceanic (NS1, NS3, BoB, CEL, SK1, SK5), Coastal Norwegian fjords (NOR2, NOR3, SOG2, HAR1), Baltic (AB, BBS, GD, GOTB), Black Sea (BS), Landvikvannet (LAND15, LAND19); HAN and UV unassigned as admixed between Oceanic and Coastal

**Rationale**  
The paper’s pool-seq tree and SNP-chip analyses identify these groups; the three brackish localities share inversion haplotypes but are disjunct with separate histories and separate SNP-chip clusters; populations do not change QC or the default cohort

**Evidence**  
P1 (Results, Overall Population Structure; MultiFishChip results; Discussion; Table S1 Genetic cluster); calls.md Populations  
Policy 42

## DEC4

**What relationships can the kinship analysis resolve for this species?**

QC or identity · Settled by an agent · 2026-12-22 · Affects species

None: the diagnostic cohort is empty because all 19 samples are pools (kinship/excluded.tsv); no pair statistics exist; PLINK KING among pools reflects pooled allele frequencies, not individual relationships, and is not used for relationship or identity calls

**Rationale**  
Pools are excluded before estimation (SPEC 7.1); PLINK KING runs 0.075-0.360 across all 171 pool pairs, median 0.306, including Norway-Black Sea pairs at 0.26-0.29

**Evidence**  
kinship.html; kinship/excluded.tsv; kinship/filters.md; plink.king; calls.md Kinship  
Policy 25, 24, 26

## DEC1

**Which paper generated the 19 sheet runs of PRJNA1023385?**

Metadata · Settled by an agent · 2026-12-22 · Affects PRJNA1023385

Pettersson et al. 2024 (P1), link data_availability

**Rationale**  
The data statement and Methods name PRJNA1023385 for the pooled WGS reads; the 19 run library names match the 19 PoolSeq codes of supplementary table S1 one to one; the reported totals match ENA

**Evidence**  
P1 (Data Availability; Methods, Pooled WGS; Table S1); D1; D2; D4; P2 (reuse of the PacBio run only)  
Policy 2
