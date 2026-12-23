# *Thunnus albacares* · Review decisions

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

**16 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC7](#dec7) | Duplicates | Are YFTg_1 and YFTg_2 the same fish, and which record is kept? | settled |
| [DEC8](#dec8) | Data type | Do the ENA design descriptions reading CHIP-Seq make the YFTg Illumina runs non-WGS? | settled |
| [DEC13](#dec13) | Data type | Which data type are the SAMEA8654761 sheet runs? | settled |
| [DEC9](#dec9) | Sample type | What is the sample type of the three fish bought at local fish markets? | settled |
| [DEC14](#dec14) | Sample type | What is the sample type of the YFTg genome fish? | settled |
| [DEC4](#dec4) | Other | How do filtered KING and IBS0 behave in this cohort, and which relationships can be resolved? | settled |
| [DEC5](#dec5) | Other | Are the current genotypes of CAP247 and IVO014 usable for ordinary population genomics? | settled |
| [DEC6](#dec6) | Other | Are the current genotypes of the reference specimen SAMEA8654761 usable for ordinary population genomics? | settled |
| [DEC10](#dec10) | Other | What provenance can be recorded for the market fish? | settled |
| [DEC12](#dec12) | Relatedness | Are CAP247 and IVO014 related? | settled |
| [DEC15](#dec15) | Other | Which biological populations are supported? | settled |
| [DEC16](#dec16) | Other | Is the derived default cohort defensible without reviewed changes? | settled |
| [DEC1](#dec1) | Metadata | Which paper generated the PRJEB14402 sheet runs? | settled |
| [DEC2](#dec2) | Metadata | Which paper generated the PRJEB45133 Chromium sheet runs? | settled |
| [DEC3](#dec3) | Metadata | Which paper generated the PRJNA504596 Illumina genome runs? | settled |
| [DEC11](#dec11) | Metadata | Can the paper's sampling localities (Mindelo, Abidjan, Sagami Bay) be recorded as provenance? | settled |

## DEC7

**Are YFTg_1 and YFTg_2 the same fish, and which record is kept?**

Duplicates · Settled by an agent · 2026-12-22 · Affects SAMN36466073; SAMN36466074

Same genome, same_animal yes, records compatible; keep SAMN36466073 (higher depth); SAMN36466074 fails as a duplicate

**Rationale**  
KING 0.498, 10 opposite homozygotes in 89,478 sites at 110-116x; all experiments titled specimen 1; Replicate Genome_1/Genome_2; other fields agree

**Evidence**  
kinship/pairs_stats.tsv; D3; D5; reviews.json  
Policy 13, 22, 51

## DEC8

**Do the ENA design descriptions reading CHIP-Seq make the YFTg Illumina runs non-WGS?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN36466073; SAMN36466074

No: WGS. The CHIP-Seq text is a submission-form error contradicted by the title, strategy, source, yield, coverage and the paper data statement

**Rationale**  
Experiment title Illumina genome sequencing; WGS strategy; 115-120 Gb; covered bases like other samples; P2 says Illumina reads were used for the assembly

**Evidence**  
D3; D7; qc_report.tsv  
Policy 4

## DEC13

**Which data type are the SAMEA8654761 sheet runs?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMEA8654761

WGS: 10x (note 10x)

**Rationale**  
ENA library_construction_protocol "Chromium genome" for both sheet runs in run report and experiment XML

**Evidence**  
D2  
Policy 11

## DEC9

**What is the sample type of the three fish bought at local fish markets?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMEA4032512; SAMEA4032524; SAMEA4032525

wild (basis paper): capture fishery documented, farmed origin implausible

**Rationale**  
P1 documents a fishery catch above 1.2 million tons; aquaculture only emerging (BioProject PRJNA504596); market in a fishing region

**Evidence**  
P1:Table S1; P1:Introduction; BioProject PRJEB14402; BioProject PRJNA504596  
Policy 49, 19

## DEC14

**What is the sample type of the YFTg genome fish?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMN36466073; SAMN36466074

wild (basis record): strain Wild-caught, adult, Gulf of Mexico

**Rationale**  
Direct record statement; the breeding cross in P2 concerns other fish; methods paywalled

**Evidence**  
D5; D7; BioProject PRJNA504596  
Policy 19

## DEC4

**How do filtered KING and IBS0 behave in this cohort, and which relationships can be resolved?**

Other · Settled by an agent · 2026-12-22 · Affects species

Unaffected unrelated pairs span filtered KING -0.10 to 0.00 (between-ocean pairs lowest); one same-genome pair (SAMN36466073/SAMN36466074, KING 0.498); no first- or second-degree pairs among unaffected samples; SAMEA4032484 and SAMEA4032497 show whole-row KING elevation from a DNA quality problem; every sample has 10 scorable partners

**Rationale**  
Primary nuclear panel, 91,515 filtered sites, 11 samples; distributions and rows inspected

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; calls.md Kinship calibration  
Policy 25, 34

## DEC5

**Are the current genotypes of CAP247 and IVO014 usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA4032484; SAMEA4032497

Fail by judgement: frequency-dependent other-allele reads at homozygotes and allele-balance distortion genome-wide

**Rationale**  
Widespread material distortion consistent with DNA from another yellowfin; depth, protocol, locality, region and damage alternatives checked; independent review agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/hom_bins.tsv; kinship/qc_comparisons.tsv; investigations/homref_altreads_by_chromosome.py; calls.md DNA quality  
Policy 23, 47, 35

## DEC6

**Are the current genotypes of the reference specimen SAMEA8654761 usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA8654761

Pass with concern: unexplained heterozygous-call excess with reduced allele balance; check against the specimen's PacBio HiFi data or a k-mer heterozygosity estimate

**Rationale**  
Large, filter-robust, broad heterozygote excess without foreign-allele signal; lone 10x library has no protocol-matched peer; genome-individual status does not explain it; independent review agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; D2; calls.md DNA quality  
Policy 23, 47, 11

## DEC10

**What provenance can be recorded for the market fish?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA4032512; SAMEA4032524; SAMEA4032525

The FAO fishing area the paper assigns (Northwest Atlantic Ocean; Western Indian Ocean), no country or coordinates; purchase place and uncertainty in location_notes

**Rationale**  
A market gives no country of origin; the paper's regional assignment has a defensible basis (local market in a fished region)

**Evidence**  
P1:Table S1  
Policy 49, 9

## DEC12

**Are CAP247 and IVO014 related?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMEA4032484; SAMEA4032497

unrelated or distant (low confidence); elevated filtered KING explained by the shared DNA quality distortion; identity and cohort questions not needed (both fail)

**Rationale**  
Both carry the same foreign-allele distortion that inflates KING with every partner; PLINK KING -0.095; different localities

**Evidence**  
kinship/pairs_stats.tsv; [DEC5](#dec5); P1:Table S1  
Policy 25, 41

## DEC15

**Which biological populations are supported?**

Other · Settled by an agent · 2026-12-22 · Affects species

Atlantic (Barth USA, CAP and IVO fish directly; Gulf of Mexico fish by extrapolation), Indo-Pacific (JAP004 directly; Coral Sea reference fish by extrapolation), Arabian Sea (OMA004, tentative per the paper)

**Rationale**  
Published grouping of P1 (PCA, FST, STRUCTURE); our 11 samples are too few to recover it

**Evidence**  
P1:Genetic Differentiation; P1:Discussion  
Policy 42

## DEC16

**Is the derived default cohort defensible without reviewed changes?**

Other · Settled by an agent · 2026-12-22 · Affects species

Yes: 7 selected (CAP248, IVO016, JAP004, OMA004, USA002, USA004, SAMN36466073); no separate links among candidates; no selection.tsv changes

**Rationale**  
Failures and the concern removed; the genome specimen excluded by POLICY 38; duplicate copy represented once; no relatives among candidates

**Evidence**  
unrelated.tsv; pairs.tsv; [DEC4](#dec4)  
Policy 14, 41, 38

## DEC1

**Which paper generated the PRJEB14402 sheet runs?**

Metadata · Settled by an agent · 2026-12-22 · Affects PRJEB14402

P1 (Barth et al. 2017 GBE), link data_availability

**Rationale**  
The paper deposits the project under PRJEB14402; sampling and sequencing match the eight sheet samples by name

**Evidence**  
P1; D1; D4; D6  
Policy 2

## DEC2

**Which paper generated the PRJEB45133 Chromium sheet runs?**

Metadata · Settled by an agent · 2026-12-22 · Affects PRJEB45133

none found; link none

**Rationale**  
Tree of Life reference-genome project; no genome note found; P4 reuses the specimen and adds only PacBio runs; BioProject does not say unpublished

**Evidence**  
D2; D4; D6; P4  
Policy 2

## DEC3

**Which paper generated the PRJNA504596 Illumina genome runs?**

Metadata · Settled by an agent · 2026-12-22 · Affects PRJNA504596

P2 (Dimens et al. 2024 Mol Biol Rep), link data_availability; full text not obtained

**Rationale**  
Publisher-page data statement names PRJNA504596 for the Illumina assembly reads

**Evidence**  
D7; D3; D4; P3  
Policy 2, 12

## DEC11

**Can the paper's sampling localities (Mindelo, Abidjan, Sagami Bay) be recorded as provenance?**

Metadata · Settled by an agent · 2026-12-22 · Affects SAMEA4032484; SAMEA4032485; SAMEA4032497; SAMEA4032499; SAMEA4032503

Yes, as the paper's sampling locality without coordinates; location_notes say Mindelo and Abidjan are port cities and that capture positions are not reported

**Rationale**  
The paper gives them as sampling localities, not as purchase or landing places; no coordinates given or inferred

**Evidence**  
P1:Table S1; P1:Sample Collection  
Policy 9
