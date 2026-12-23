# *Pungitius pungitius* · Review decisions

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

**23 current decisions** · 1 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC14](#dec14) | QC or identity | Should the deeply divergent non-European lineages, especially the Canadian lakes, carry flag: genetically divergent and leave the default cohort? | open |
| [DEC2](#dec2) | Duplicates | Are these two BioSamples one animal, and which copy is kept? | settled |
| [DEC19](#dec19) | Data type | Is any of the five 2020 Pyöreälampi or Kirkasvetinen samples a DNA pool, given P3's "pool of four female individuals"? | settled |
| [DEC9](#dec9) | Sample type | What sample type are the F1 sire and F2 offspring of the mutation-rate pedigree? | settled |
| [DEC12](#dec12) | Sample type | What sample type are the population-sample fish of P1, P5 and the linkage-map parents of P2, including names with CG, B or F4M? | settled |
| [DEC13](#dec13) | Sample type | Should the ten fish with filtered F at or above 0.90 and the fish with insufficient kinship information enter the default cohort? | settled |
| [DEC1](#dec1) | QC or identity | How should filtered KING and IBS0 be read for kinship in this species, and which rows are shifted? | settled |
| [DEC20](#dec20) | QC or identity | Which biological populations should analysts use for these fish? | settled |
| [DEC21](#dec21) | QC or identity | Is the derived default cohort defensible for population analyses? | settled |
| [DEC22](#dec22) | QC or identity | Which chromosomes form the primary kinship panel? | settled |
| [DEC3](#dec3) | Relatedness | How are the four pedigree fish related? | settled |
| [DEC4](#dec4) | Relatedness | Are these two North Sea fish close relatives? | settled |
| [DEC5](#dec5) | Relatedness | Are these two pond fish close relatives? | settled |
| [DEC6](#dec6) | Relatedness | Are these two pond fish close relatives? | settled |
| [DEC7](#dec7) | Relatedness | Are the only two Floatingstone Lake fish close relatives? | settled |
| [DEC8](#dec8) | Relatedness | Do the highest FIN-PYO and FIN-UKO pairs show close relatives? | settled |
| [DEC10](#dec10) | Other | Can the current genotypes of FIN-UKO-24 be used for ordinary population genomics? | settled |
| [DEC11](#dec11) | Other | Do the allele-balance or homozygote-read outliers in these four fish affect their use? | settled |
| [DEC16](#dec16) | Other | Where were the RUS-KRU fish caught, given that their records say Bolotnoje? | settled |
| [DEC15](#dec15) | Metadata | Which coordinates represent the collection sites of the P1 data set? | settled |
| [DEC17](#dec17) | Metadata | Can the coordinates P8 gives for the Shiomi River fish be used? | settled |
| [DEC18](#dec18) | Metadata | Which paper generated the PRJEB39599 sheet runs? | settled |
| [DEC23](#dec23) | Metadata | Which paper generated the Shiomi River run, given that its full text could not be obtained? | settled |

## DEC14

**Should the deeply divergent non-European lineages, especially the Canadian lakes, carry flag: genetically divergent and leave the default cohort?**

QC or identity · Open by an agent · 2026-12-21 · Affects SAMD00197000; SAMEA110410803; SAMEA110410805; SAMEA110410821; SAMEA110411214; SAMEA110411218; SAMEA110411220; SAMEA110411229; SAMEA110411374; SAMEA110411375; SAMEA110411378; SAMEA110411635; SAMEA110411637; SAMEA110411639; SAMEA110411640; SAMN16580097; SAMN16580100

interim: No flag. The sources identify all of them as P. pungitius lineages (P1 ancestral populations, P5 North America, Alaska and Far East lineages); their distance from the European fish is documented phylogeographic structure. Populations.tsv keeps each lineage separate. The independent reviewer leaned to the divergent flag for CAN-FLO (IBS0 0.24-0.32 to every other population) and called CAN-TEM borderline.

**Rationale**  
POLICY 27/48: divergence beyond ordinary population structure gets the flag; whether 2-million-year lineages inside one named species are ordinary structure for a default cohort is a choice of scope

**Evidence**  
P1 Table S1 and Results; P5 Methods; P8 Table S1; kinship/pairs_stats.tsv; calls.md Species identity  
Policy 27, 48

## DEC2

**Are these two BioSamples one animal, and which copy is kept?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMEA110411303; SAMN16580081

Same genome, records match: one sequencing dataset deposited twice. Keep SAMEA110411303; SAMN16580081 fails as its duplicate.

**Rationale**  
Identical spots and bases in both sheet runs, same isolate name, KING 0.50 with zero opposite homozygotes; equal depth, SAMEA110411303 has lower F_MISS and a more complete record. Independent reviewer agreed

**Evidence**  
runs.tsv; qc_report.tsv; kinship/pairs_stats.tsv; P5 Supplementary Table 2; calls.md Duplicates  
Policy 13, 22

## DEC19

**Is any of the five 2020 Pyöreälampi or Kirkasvetinen samples a DNA pool, given P3's "pool of four female individuals"?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMEA7092080; SAMEA7129519; SAMEA7129522; SAMEA7129539; SAMEA7129540

No: each is one fish (pool_seq no).

**Rationale**  
P1 calls the same fish "five known females (each 10X)", P4 types each one individually for sex, each BioSample has one named run, and their filtered F (0.96) is the opposite of a pooled sample

**Evidence**  
P3 Methods; P1 Methods; P4 Table S2; kinship/samples_stats.tsv  
Policy 31

## DEC9

**What sample type are the F1 sire and F2 offspring of the mutation-rate pedigree?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMEA112785306; SAMEA112785307; SAMEA112785308; SAMEA112785315

captive, basis paper, with a flag naming the laboratory cross (F1: parents wild-caught; F2: inbred cross of two F1 siblings). Not in the default cohort.

**Rationale**  
P6: wild-caught F0 from Tvärminne crossed artificially at the University of Helsinki facility; F1 reared about 400 days; F2 from artificial crosses of F1 parents (SPEC 6.1.2 rule 1). Independent reviewer agreed

**Evidence**  
P6 Methods and DNM rate sheet; BioSample descriptions  
Policy 19

## DEC12

**What sample type are the population-sample fish of P1, P5 and the linkage-map parents of P2, including names with CG, B or F4M?**

Sample type · Settled by an agent · 2026-12-21 · Affects PRJEB39599; PRJNA672863; PRJEB39736

wild, basis paper.

**Rationale**  
P1 and P5 caught the fish with seines and minnow traps in natural populations; P4 lists them as wild-caught; the linkage-map parents were wild-caught at Helsinki (P3 and the BioProject). The CG, B and F4M series of RUS-LEV are unexplained in the sources but nothing indicates rearing, and the four are not related. Independent reviewer agreed

**Evidence**  
P1 Methods and Table S1; P4 Table S2; P5 Methods; P3 Methods; BioProject PRJEB39736; calls.md Sample type  
Policy 19

## DEC13

**Should the ten fish with filtered F at or above 0.90 and the fish with insufficient kinship information enter the default cohort?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMEA110410803; SAMEA110410805; SAMEA110410821; SAMEA110411637; SAMEA110411013; SAMEA110411029; SAMEA110411031; SAMEA7092080; SAMEA7129519; SAMEA7129522

Yes: include all ten by selection.tsv (FIN-PYO x6, CAN-FLO x2, CAN-TEM, USA-HLA-3). Their homozygosity is shared by their whole population at ordinary depth; the FIN-PYO and CAN-FLO fish keep flag: insufficient kinship information, with kinship inference limited as described.

**Rationale**  
Wild pond and lake isolates at 9-12x whose lake-mates share the same F (USA-HLA lake-mates 0.887-0.898; FIN-PYO 0.95-0.97); no laboratory manipulation; duplicates checked separately (none). Independent reviewer agreed; it raised the divergent flag for CAN-FLO separately ([DEC14](#dec14))

**Evidence**  
kinship/samples_stats.tsv; kinship/pairs_stats.tsv; P1 Discussion on isolate diversity; calls.md Default cohort  
Policy 43, 14, 41

## DEC1

**How should filtered KING and IBS0 be read for kinship in this species, and which rows are shifted?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMEA110411134; SAMEA110411013; SAMEA110411029; SAMEA110411031; SAMEA7092080; SAMEA7129519; SAMEA7129522; SAMEA110410803; SAMEA110410805

Read each pair against its own population: within-population KING backgrounds run from about 0 (marine Baltic, North Sea, White Sea) to 0.03-0.09 (small lake and pond isolates); documented parent-offspring pairs give KING 0.22-0.27 with near-zero opposite homozygotes and documented full siblings 0.14-0.21 with k0 0.22-0.36 (P6 pedigree TVA24). Likely first-degree needs KING well above the population background together with opposite homozygotes cut to about a quarter to a third of it. In nearly monomorphic ponds and lakes (FIN-PYO, CAN-FLO) too few heterozygotes remain to separate first-degree relatives from lake-mates. Between populations KING is strongly negative (structure). Whole-row shift: FIN-UKO-24 (raised with all lake-mates, [DEC10](#dec10)).

**Rationale**  
Species calibration from the full filtered KING-IBS0 distribution, within-population backgrounds, documented pedigree pairs and depth sensitivity

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; P6 DNM rate sheet; calls.md Kinship calibration  
Policy 25, 34, 41

## DEC20

**Which biological populations should analysts use for these fish?**

QC or identity · Settled by an agent · 2026-12-21 · Affects species

Eight populations: Western European lineage; Baltic and Skagerrak admixture zone; Eastern European lineage; Japan (Hokkaido); Lena River; Alaska (Hawks Lane); Central Canada (Floatingstone Lake); Eastern Canada (Lac Témiscouata). Lakes within the European lineages are strongly drifted subpopulations.

**Rationale**  
P1 and P5 lineage structure (WL, EL, admixed Baltic and North Sea, non-European ancestral populations) matched by the report PCA (PC1 European gradient, PC2-PC4 non-European lineages) and pairwise IBS0

**Evidence**  
P1 Table S1, Results, Discussion and SI qpGraph; P5 Methods; P8 Table S1; pca/pca.tsv; kinship/pairs_stats.tsv; populations.tsv; calls.md Populations  
Policy 42

## DEC21

**Is the derived default cohort defensible for population analyses?**

QC or identity · Settled by an agent · 2026-12-21 · Affects species

Yes: wild, passing fish without a DNA quality concern, with one of each of the three close-relative pairs left out, the duplicate copy removed and the ten haploid-like or insufficient-kinship fish admitted ([DEC13](#dec13)). No extended family needs thinning; FIN-UKO and USA-HLA show only lake-level background kinship. The cohort mixes deeply divergent lineages, so analyses should use populations.tsv.

**Rationale**  
derive.py output reviewed against pairs.tsv, population coverage and the within-population kinship backgrounds

**Evidence**  
unrelated.tsv; pairs.tsv; populations.tsv; calls.md Default cohort  
Policy 14, 41, 43

## DEC22

**Which chromosomes form the primary kinship panel?**

QC or identity · Settled by an agent · 2026-12-21 · Affects species

Autosomal panel of chromosomes 2-21 (OX438542.1-OX438561.1); OX438541.1 (chromosome 1) is the LG12 sex chromosome and analysed separately; MT organellar.

**Rationale**  
LG12 is XY in eastern European and non-European lineages (P4, P9, P10); in the cohort, males of LG12-system populations are heterozygous at 0.31 against 0.04 in females on OX438541.1, about 0.5 from 16 Mb to the end, and on no other chromosome

**Evidence**  
kinship/panel.json; investigations/sexchrom_scan.py; P4 Table S2; P9; P10; D2  
Policy 25, 44

## DEC3

**How are the four pedigree fish related?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMEA112785306; SAMEA112785307; SAMEA112785308; SAMEA112785315

Close relatives (separate): the F1 sire is the father of the three F2 fish, which are full siblings.

**Rationale**  
Recorded pedigree (BioSample descriptions, P6 Methods and DNM rate sheet), matched by the genetics (parent-offspring with near-zero opposite homozygotes, siblings with opposite homozygotes)

**Evidence**  
P6; kinship/pairs_stats.tsv; kinship/known_pairs.tsv  
Policy 41

## DEC4

**Are these two North Sea fish close relatives?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMEA110410840; SAMEA110410844

Close relative (likely full siblings); separate in the default cohort.

**Rationale**  
KING 0.256 against 0.005-0.014 for the third DEN-NOR fish, k0 0.24 against 0.87-0.88, stable across depth settings. Independent reviewer agreed

**Evidence**  
kinship/pairs_stats.tsv; calls.md Relatives  
Policy 41, 34

## DEC5

**Are these two pond fish close relatives?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMEA110411487; SAMEA110411488

Close relative (first-degree); separate in the default cohort.

**Rationale**  
KING 0.254 against at most 0.047 for other SWE-BYN pairs, opposite homozygotes 45 against 128-153, stable across depth settings. Independent reviewer agreed

**Evidence**  
kinship/pairs_stats.tsv; calls.md Relatives  
Policy 41, 34

## DEC6

**Are these two pond fish close relatives?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMEA110411447; SAMEA110411449

Close relative (probably full siblings); separate in the default cohort.

**Rationale**  
KING 0.213 against at most 0.043 for other SWE-ABB pairs, opposite homozygotes 78 against 208-248, within the documented full-sibling band; stable across depth settings. Independent reviewer agreed

**Evidence**  
kinship/pairs_stats.tsv; calls.md Relatives  
Policy 41, 34

## DEC7

**Are the only two Floatingstone Lake fish close relatives?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMEA110410803; SAMEA110410805

Uncertain, neither reading favoured; recorded (no exclusion), and both carry flag: insufficient kinship information.

**Rationale**  
Nearly monomorphic lake (about 150 heterozygotes each, half allele-imbalanced), no lake background, KING 0.23-0.30 across settings; independent reviewer judged that the possibility of first degree is not enough to separate

**Evidence**  
kinship/pairs_stats.tsv; kinship/samples_stats.tsv; calls.md Relatives  
Policy 41, 34, 43

## DEC8

**Do the highest FIN-PYO and FIN-UKO pairs show close relatives?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMEA110411029; SAMEA110411031; SAMEA110411013; SAMEA7129519; SAMEA110411134; SAMEA110411135

No first-degree reading: FIN-PYO-57 x FIN-PYO-59, FIN-PYO-1 x FIN-PYO-12 and FIN-UKO-24 x FIN-UKO-25 are uncertain, leaning weaker, recorded only; all other within-population leads are population background.

**Rationale**  
Opposite homozygotes not reduced against lake-mates (FIN-PYO), or a whole-row KING shift from a DNA quality concern (FIN-UKO-24). Independent reviewer agreed

**Evidence**  
kinship/pairs_stats.tsv; calls.md Relatives  
Policy 41, 25

## DEC10

**Can the current genotypes of FIN-UKO-24 be used for ordinary population genomics?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA110411134

Pass with concern: possible low-level DNA mixture. Out of the default cohort. Next check: read-level allele balance and other-allele reads at sites where the FIN-UKO lake-mates are fixed (and against adjacent sample FIN-UKO-25).

**Rationale**  
Genome-wide excess of allele-imbalanced heterozygotes (ab_mid_def 0.18 against 0.07-0.11, both tails doubled), frequency-dependent other-allele reads at homozygous sites (c_hom 0.0105 against 0.0013-0.0052), and filtered KING raised with every lake-mate (median 0.069 against 0.010-0.045); not regional. Independent reviewer agreed (adjacent outcome pass with notes)

**Evidence**  
kinship/samples_stats.tsv; kinship/hom_bins.tsv; kinship/chromosome_stats.tsv; kinship/pairs_stats.tsv; kinship/qc_comparisons.tsv; calls.md DNA quality  
Policy 23, 47

## DEC11

**Do the allele-balance or homozygote-read outliers in these four fish affect their use?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA110410961; SAMEA110411459; SAMEA110410910; SAMEA110411192

Pass with notes for FIN-KEV-36 (raw excess heterozygotes and other-allele reads, removed by standard filters), SWE-ABB-515 (high-ALT heterozygote tail) and sam_16-F (frequency-dependent other-allele reads only); plain pass for GER-RUE-24 (allele-balance excess alone).

**Rationale**  
Each signal is confined to one genotype class or removed by the standard filters; filtered heterozygosity and kinship with lake-mates are ordinary. Independent reviewer agreed (it judged SWE-ABB-515 a pass with at most a note)

**Evidence**  
kinship/samples_stats.tsv; kinship/hom_bins.tsv; kinship/chromosome_stats.tsv; kinship/pairs_stats.tsv; calls.md DNA quality  
Policy 23, 39, 47

## DEC16

**Where were the RUS-KRU fish caught, given that their records say Bolotnoje?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA110411356; SAMEA110411357; SAMEA110411360; SAMEA110411363; SAMN16580050

Russia: Krugloje, P1 site coordinates; the record locality is treated as a copy error and kept in location_notes.

**Rationale**  
P1 gives RUS-KRU as Pond Krugloje (66.298, 33.345) and Bolotnoje as the separate code RUS-BOL; the record coordinates fit Krugloje

**Evidence**  
P1 Table S1; biosamples.tsv  
Policy 9

## DEC15

**Which coordinates represent the collection sites of the P1 data set?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJEB39599; PRJNA672863

The P1 Table S1 site coordinates for every population code. The per-sample record coordinates of PRJEB39599 are not used.

**Rationale**  
Within each site the record longitudes equal the P1 site longitude shifted 0.001 degrees per consecutive BioSample accession (a spreadsheet fill series, ending in the malformed 26.1001 for NOR-KVN-339); P5 gives the PRJNA672863 sites to fewer decimals

**Evidence**  
P1 Table S1; biosamples.tsv lat lon; P5 Supplementary Table 2; calls.md Locations  
Policy 9

## DEC17

**Can the coordinates P8 gives for the Shiomi River fish be used?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMD00197000

No: keep the record place (Akkeshi, Shiomi River) without coordinates.

**Rationale**  
P8 gives 42 34 N, 141 57 E, in south-central Hokkaido, while the record, BioProject and P7 abstract place the site at Akkeshi in eastern Hokkaido; no correction stands out

**Evidence**  
biosamples.tsv; BioProject PRJDB9073; P8 Table S1; P7 abstract  
Policy 9

## DEC18

**Which paper generated the PRJEB39599 sheet runs?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJEB39599

Split: the five 2020 Kuusamo submissions (FIN-PYO-21, -12, -25, FIN-KRK-63, -66) come from P2 (data statement read in its preprint P3); the other 125 come from P1.

**Rationale**  
Submission dates (2020 against 2022) and P3 data statement naming PRJEB39599 for Pyöreälampi and Kirkasvetinen fish; P1 data statement for the rest

**Evidence**  
D1; P3 Data availability; P1 Data availability statement; bioprojects.tsv  
Policy 2, 12

## DEC23

**Which paper generated the Shiomi River run, given that its full text could not be obtained?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJDB9073

P7 (Yamasaki et al. 2020), link accession_in_text; full text not obtained.

**Rationale**  
Europe PMC finds the run's DRA submission DRA009343 only in P7; P8 credits the genome to Yamasaki et al. 2020 with DRA009343; P7 abstract matches the BioProject

**Evidence**  
D3; P8 Table S1; P7 abstract; bioprojects.tsv  
Policy 2, 12
