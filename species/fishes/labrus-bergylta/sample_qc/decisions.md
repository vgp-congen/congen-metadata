# *Labrus bergylta* · Review decisions

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

**18 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC9](#dec9) | Data type | What are the origin and provenance of the RAD pool? | settled |
| [DEC1](#dec1) | QC or identity | Which chromosomes form the primary kinship and DNA-quality panel? | settled |
| [DEC14](#dec14) | QC or identity | Are the spotty and plain morphs, or any fish, another species? | settled |
| [DEC15](#dec15) | QC or identity | Do informational DNA quality findings need recording on passing fish? | settled |
| [DEC2](#dec2) | Other | How should filtered KING and IBS0 be read in this cohort? | settled |
| [DEC4](#dec4) | Other | Which work generated the PRJEB6999 run? | settled |
| [DEC6](#dec6) | Other | Is SAMEA2707596 an individual WGS sample? | settled |
| [DEC7](#dec7) | Other | What is the origin of the PRJNA1197174 fish? | settled |
| [DEC8](#dec8) | Other | What are the origin and provenance of the DNAmark fish? | settled |
| [DEC10](#dec10) | Other | Are the genotypes of 047-VGO-S21 usable for ordinary population genomics? | settled |
| [DEC11](#dec11) | Other | Do 048-VGO-S30, 058-VGO-S18 and 012-CONC-P32 need investigation before use? | settled |
| [DEC12](#dec12) | Relatedness | Are 065-BRK-P6 and 066-BRK-P7 one genome, and which record is kept? | settled |
| [DEC13](#dec13) | Relatedness | Are 118-FLO-S-BG52 and 119-FLO-P-BG56 one genome, and which record is kept? | settled |
| [DEC16](#dec16) | Other | What provenance can the PRJNA1197174 fish carry? | settled |
| [DEC17](#dec17) | Other | Which biological populations should the cohort be divided into? | settled |
| [DEC18](#dec18) | Relatedness | Are 047-VGO-S21, 048-VGO-S30 and 058-VGO-S18 related? | settled |
| [DEC3](#dec3) | Metadata | Which paper generated the PRJNA1197174 runs? | settled |
| [DEC5](#dec5) | Metadata | Which paper generated the PRJNA607895 run? | settled |

## DEC9

**What are the origin and provenance of the RAD pool?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMEA2707596

wild, paper; no location (fish from four sites)

**Rationale**  
Thesis: wild fish landed by creel pots and gillnets at Rong, Shetland, Ardtoe and Machrihanish

**Evidence**  
P2:2.2.1, 2.2.3, Table 2.1  
Policy 19, 9

## DEC1

**Which chromosomes form the primary kinship and DNA-quality panel?**

QC or identity · Settled by an agent · 2026-12-21 · Affects species

Autosomal panel of chromosomes 1-24 (OZ005709.1-OZ005732.1); no sex-linked sequences; MT OZ005733.1 organellar

**Rationale**  
Protogynous hermaphrodite without sex chromosomes; assembly assigns no sex chromosome

**Evidence**  
kinship/panel.json; NCBI sequence report GCA_963930695.1; P1  
Policy 25

## DEC14

**Are the spotty and plain morphs, or any fish, another species?**

QC or identity · Settled by an agent · 2026-12-21 · Affects species

No: all fish are Labrus bergylta (other_problem none); morph divergence is within-species structure

**Rationale**  
Records name one species; P1 treats the morphs as colour morphs suggested at most to be subspecies; no named species or independent identification

**Evidence**  
P1:Abstract; P4; R:organism  
Policy 27, 48

## DEC15

**Do informational DNA quality findings need recording on passing fish?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMN14333373; SAMN45926560; SAMN45926575

DNA quality notes: SAMN14333373 wide heterozygote allele balance from a lone different library protocol; SAMN45926560 and SAMN45926575 slightly raised heterozygote ratio with ordinary allele balance. Other mildly shifted fish (for example 137-SMO-S-BG97) pass without a note.

**Rationale**  
Findings worth a user's attention that do not reach concern; independent review agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; calls.md DNA quality  
Policy 23, 39

## DEC2

**How should filtered KING and IBS0 be read in this cohort?**

Other · Settled by an agent · 2026-12-21 · Affects species

Unrelated pairs sit near KING 0 within sites (99th percentiles 0.008-0.035) and far below 0 between Scandinavia and the south (about -0.2). Two pairs at KING 0.495-0.496 with no opposite homozygotes are the same genome. No other pair exceeds 0.14; pairs involving the distorted 047-VGO-S21 and the concern samples read high from sample-level distortion, not kinship. No first-degree relatives are supported.

**Rationale**  
Full distribution within and between sites, depth and Tv sensitivity, sample-level shifts

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/whole/  
Policy 25, 34, 41

## DEC4

**Which work generated the PRJEB6999 run?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA2707596

P2 (Grant 2016 PhD thesis, chapter 2), link bioproject_link

**Rationale**  
Project record links the thesis; thesis describes this barcoded SbfI RAD pool

**Evidence**  
P2; D3; BP(PRJEB6999)  
Policy 2

## DEC6

**Is SAMEA2707596 an individual WGS sample?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA2707596

No: pool_seq yes (80 barcoded fish in one run genotyped as one sample) and non-WGS: RAD/GBS; fails QC

**Rationale**  
BioSample and thesis describe a multiplexed RAD pool; ENA protocol SbfI RAD

**Evidence**  
P2:2.2.3; D3; R(SAMEA2707596):description  
Policy 31, 11

## DEC7

**What is the origin of the PRJNA1197174 fish?**

Other · Settled by an agent · 2026-12-21 · Affects PRJNA1197174

wild, type_basis paper, for all five sites

**Rationale**  
P1: all fish caught and killed upon catch at natural sites; P4: Vigo and Concarneau collections from local fishers and commercial vessels; no hatchery or farm source mentioned

**Evidence**  
P1:Sampling; P4:Ethics statement, Table S1  
Policy 19, 49

## DEC8

**What are the origin and provenance of the DNAmark fish?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN14333373

wild, record; Denmark: Køge Bugt, Mosede with the BioSample coordinates

**Rationale**  
Museum specimen record P2395577 gives a field collection in Køge Bugt matching the BioSample point

**Evidence**  
D5; R(SAMN14333373):lat lon; P3  
Policy 19, 9, 12

## DEC10

**Are the genotypes of 047-VGO-S21 usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN45926582

Fail by judgement: widespread allele-balance distortion with excess heterozygosity (pattern of a second genome; cause not confirmed). Inferred to be the fish P1 excluded for exceptionally high heterozygosity.

**Rationale**  
6-17 robust SD departures on several genotype-level measures across all 24 chromosomes at ordinary depth; hybrid, structure and regional explanations fail; independent review agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/chromosome_stats.tsv; kinship/het_hist.tsv; P1:Data Selection; D1; calls.md DNA quality  
Policy 23, 10, 47

## DEC11

**Do 048-VGO-S30, 058-VGO-S18 and 012-CONC-P32 need investigation before use?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN45926583; SAMN45926593; SAMN45926547

Pass with concern: broad allele-balance shift with excess heterozygotes, the 047 pattern at lower strength; check read-level allele fractions at cohort-homozygous sites against same-site peers

**Rationale**  
ab_shift 7-8 robust SD above southern peers with raised allele-balance tails and heterozygote ratio on most chromosomes; independent review agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/chromosome_stats.tsv; calls.md DNA quality  
Policy 23, 47

## DEC12

**Are 065-BRK-P6 and 066-BRK-P7 one genome, and which record is kept?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN45926600; SAMN45926601

Same genome (not first-degree relatives as P1 read it); records compatible; keep SAMN45926601 (higher depth); SAMN45926600 fails as duplicate

**Rationale**  
KING 0.495, 1 opposite homozygote in 38,997 sites, heterozygote concordance 0.992, stable under all settings; all review fields agree; independent review agreed

**Evidence**  
pairs.tsv; kinship/pairs_stats.tsv; R(SAMN45926600); R(SAMN45926601); P1:Figure S2  
Policy 13, 22, 51, 34

## DEC13

**Are 118-FLO-S-BG52 and 119-FLO-P-BG56 one genome, and which record is kept?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN45926653; SAMN45926654

Same genome; records compatible (specimen number and recorded morph differ, provenance, date, tissue and type agree); keep SAMN45926653 (higher depth) with its morph marked uncertain; SAMN45926654 fails as duplicate

**Rationale**  
KING 0.496, 1 opposite homozygote in 40,300 sites, heterozygote concordance 0.994; morph is not a review field; independent review agreed (moderate on records)

**Evidence**  
pairs.tsv; kinship/pairs_stats.tsv; R(SAMN45926653); R(SAMN45926654)  
Policy 13, 22, 51

## DEC16

**What provenance can the PRJNA1197174 fish carry?**

Other · Settled by an agent · 2026-12-21 · Affects PRJNA1197174

Record place names normalized (Vigo, Barakaldo, Concarneau, Flødevigen, Smøla), no coordinates: neither the records nor P1 give them, and the other studies' site coordinates are not tied to these fish

**Rationale**  
Place from BioSample geo_loc_name; P5 coordinates describe its own sampling

**Evidence**  
R:geo loc name; P1:Sampling; P4; P5:Table 1  
Policy 9

## DEC17

**Which biological populations should the cohort be divided into?**

Other · Settled by an agent · 2026-12-21 · Affects species

Five: Smøla (northwestern Norway); Skagerrak (Flødevigen and the Danish fish); Spain plain morph; Spain spotty morph; Brittany (Concarneau). RAD pool unassigned.

**Rationale**  
P1 genetic groups (sites in Norway, morphs in Spain, France separate) confirmed by the report PCA; Danish fish added by genetics

**Evidence**  
populations.tsv; P1:Table 1, Table 2, Distribution of Variation; P5; pca/pca.tsv  
Policy 42

## DEC18

**Are 047-VGO-S21, 048-VGO-S30 and 058-VGO-S18 related?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN45926582; SAMN45926583; SAMN45926593

Uncertain, leaning away from a close tie: raised KING among three libraries with allele-balance distortion; recorded only (cohort_effect record), no samples lost

**Rationale**  
Kinship among distorted libraries is unreliable; all three are already outside the default cohort

**Evidence**  
pairs.tsv; kinship/pairs_stats.tsv; [DEC10](#dec10); [DEC11](#dec11)  
Policy 41, 25

## DEC3

**Which paper generated the PRJNA1197174 runs?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA1197174

P1 (Jansson et al. 2025), link data_availability

**Rationale**  
Data statement names the BioProject; methods and site codes match

**Evidence**  
P1; D1; D2; D6  
Policy 2

## DEC5

**Which paper generated the PRJNA607895 run?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMN14333373

P3 (Margaryan et al. 2021, DNAmark), link data_availability

**Rationale**  
Data statement names the BioProject; specimen table not obtained

**Evidence**  
P3; D4; D5  
Policy 2, 12
