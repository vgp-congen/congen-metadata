# *Trachurus trachurus* · Review decisions

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

**13 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC8](#dec8) | Duplicates | Do the high PLINK KING values among the pools (0.31-0.38) and REV1's accepted king:duplicate and king:relative-first proposals need pair review? | settled |
| [DEC1](#dec1) | Data type | Which paper generated the 11 pool-seq runs of PRJNA957442? | settled |
| [DEC3](#dec3) | Data type | Are the 11 PRJNA957442 samples pools of distinct individuals? | settled |
| [DEC4](#dec4) | Data type | What data type is the genome individual's sheet run ERR6002554? | settled |
| [DEC12](#dec12) | Data type | Which provenance do pools built from several hauls get? | settled |
| [DEC9](#dec9) | QC or identity | Is the genome individual's DNA quality adequate, given REV2's fail 'outlier in PCA and kinship analysis'? | settled |
| [DEC5](#dec5) | Other | What is the biological origin of the sampled fish? | settled |
| [DEC6](#dec6) | Other | Is SAMEA7524436 the animal the mapped assembly was built from? | settled |
| [DEC7](#dec7) | Relatedness | What relationships can the kinship data resolve? | settled |
| [DEC10](#dec10) | Relatedness | Which sequences form the primary kinship panel? | settled |
| [DEC11](#dec11) | Other | Which biological populations does the evidence support? | settled |
| [DEC13](#dec13) | Other | Which samples form the default cohort? | settled |
| [DEC2](#dec2) | Metadata | Which paper generated the sheet run ERR6002554 of PRJEB42236? | settled |

## DEC8

**Do the high PLINK KING values among the pools (0.31-0.38) and REV1's accepted king:duplicate and king:relative-first proposals need pair review?**

Duplicates · Settled by an agent · 2026-12-22 · Affects SAMN34252018-SAMN34252028

No pair rows: every pool already fails as pool-seq, so any outcome would be not needed; P1 documents a different set of fish for each pool

**Rationale**  
Pools are excluded from kinship (SPEC 7.1); pooled genotype calls are heterozygous at most variable sites (pipeline F -0.43 to -0.60); distinct hauls, years and sizes in P1

**Evidence**  
plink.king; individuals.het; reviews.json; P1:Table 1; P1:Table S1; calls.md#pool-pairs  
Policy 13, 24, 32

## DEC1

**Which paper generated the 11 pool-seq runs of PRJNA957442?**

Data type · Settled by an agent · 2026-12-22 · Affects PRJNA957442

P1 (Fuentes-Pardo et al. 2023, Evolutionary Applications), link data_availability

**Rationale**  
P1's data statement names PRJNA957442; P1 Table 1 pool IDs, positions, years and sizes match all 11 BioSamples; read totals agree within 1-6%

**Evidence**  
P1:Data availability statement; P1:Table 1; P1:Table S6; D2; D3; biosamples.tsv; runs.tsv  
Policy 2

## DEC3

**Are the 11 PRJNA957442 samples pools of distinct individuals?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN34252018-SAMN34252028

pool_seq = yes for all 11: each is one library from DNA of 30-96 wild fish; they fail QC as pool-seq and are excluded from kinship

**Rationale**  
P1 methods and Table 1, BioSample sample_type pool and number_of_individuals; independent reviewer agreed

**Evidence**  
P1:2.2 Pool library preparation and sequencing; P1:Table 1; P1:Table S1; biosamples.tsv; calls.md#pooling  
Policy 31, 24, 26

## DEC4

**What data type is the genome individual's sheet run ERR6002554?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMEA7524436

WGS: 10x (note 10x); the 10x reviewer exception does not remove REV2's PCA reason

**Rationale**  
ENA protocol 'Chromium genome' on the run's own experiment ERX5643310; P2 lists ERX5643310 as 10X Genomics read-cloud data; one run only; independent reviewer agreed

**Evidence**  
D1; P2:Table 1; P2:Methods; calls.md#data-type  
Policy 11

## DEC12

**Which provenance do pools built from several hauls get?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN34252019; SAMN34252021; SAMN34252025; SAMN34252026; SAMN34252027; SAMN34252028

Keep the record position (equal to P1 Table 1) with location_basis record, and list the hauls in location_notes; flag WIE2 and NES, whose position matches no haul in Table S1

**Rationale**  
The record and Table 1 give one position per pool; Table S1 gives the hauls; no correction stands out

**Evidence**  
biosamples.tsv; P1:Table 1; P1:Table S1; calls.md#provenance  
Policy 9

## DEC9

**Is the genome individual's DNA quality adequate, given REV2's fail 'outlier in PCA and kinship analysis'?**

QC or identity · Settled by an agent · 2026-12-22 · Affects SAMEA7524436

pass: below the review bar (one counted fail); no flag: PCA outlier, because the reviewer's comparison set was eleven pools; no individual peers to calibrate allele-balance diagnostics

**Rationale**  
Numerical criteria pass (depth 19.26, F_MISS 0.163); uniform per-chromosome measurements; no comparison group exists, which is a limit, not a concern

**Evidence**  
reviews.json; qc_report.tsv; kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; calls.md#dna-quality  
Policy 23, 32

## DEC5

**What is the biological origin of the sampled fish?**

Other · Settled by an agent · 2026-12-22 · Affects species

wild for all 12 (type_basis paper): pools of fish caught at sea in fishery surveys, directed fisheries and bycatch; the genome individual caught in Southampton Water

**Rationale**  
Both source papers describe capture from natural populations; no source mentions farming, holding or release; independent reviewer agreed

**Evidence**  
P1:2.1 Sampling and DNA isolation; P2:Methods; biosamples.tsv; calls.md#sample-type  
Policy 19, 6

## DEC6

**Is SAMEA7524436 the animal the mapped assembly was built from?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA7524436

yes: note genome sample; never a candidate for the default cohort

**Rationale**  
BioSample derived from the reference BioSample SAMEA7524396, same specimen id and ToLID fTraTra1; 20 homozygous-ALT calls among 20,837 filtered calls

**Evidence**  
biosamples.tsv; reference_biosample.tsv; P2:Table 1; kinship/samples_stats.tsv  
Policy 38

## DEC7

**What relationships can the kinship data resolve?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMEA7524436

None: the diagnostic cohort is one individual (SAMEA7524436), so there are no pairs; SAMEA7524436 gets flag: insufficient kinship information

**Rationale**  
All other samples are pools and excluded; no partner with finite filtered KING

**Evidence**  
kinship/kinship.html; kinship/excluded.tsv; kinship/samples_stats.tsv; calls.md#kinship  
Policy 25, 34, 14

## DEC10

**Which sequences form the primary kinship panel?**

Relatedness · Settled by an agent · 2026-12-22 · Affects species

nuclear mode: chromosomes 1-24 (LR991628.1-LR991651.1) primary; no sex-linked sequence; LR991652.1 (MT) organellar; unplaced scaffolds unassigned

**Rationale**  
Sex determination of T. trachurus is not described in any source read and the reference specimen's sex is unknown

**Evidence**  
P2:Table 2; D4; kinship/panel.json; calls.md#panel  
Policy 25, 44

## DEC11

**Which biological populations does the evidence support?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN34252018-SAMN34252028; SAMEA7524436

Atlantic (10 pools) and Western Mediterranean (Alboran Sea) (MED); SAMEA7524436 unassigned

**Rationale**  
P1: low structure; the Atlantic north-south pattern is a cline driven mainly by one inversion; MED differs genome-wide; the genome individual is not in P1 and geography alone cannot place it

**Evidence**  
P1:3.1 Population genetic structure; P1:Discussion; P1:Figure 4; calls.md#populations  
Policy 42

## DEC13

**Which samples form the default cohort?**

Other · Settled by an agent · 2026-12-22 · Affects species

None: the eleven pools fail QC and the only individual is the genome sample

**Rationale**  
No passing wild individual other than the genome individual

**Evidence**  
[DEC3](#dec3); [DEC6](#dec6); unrelated.tsv; calls.md#default-cohort  
Policy 14, 38, 41

## DEC2

**Which paper generated the sheet run ERR6002554 of PRJEB42236?**

Metadata · Settled by an agent · 2026-12-22 · Affects SAMEA7524436

P2 (Genner et al. 2022 genome note), link data_availability

**Rationale**  
P2's data statement names umbrella PRJEB42240, of which PRJEB42236 is a verified member, and its Table 1 lists the run's experiment ERX5643310 as 10X Genomics Illumina data

**Evidence**  
P2:Data availability; P2:Table 1; D1; D3  
Policy 2
