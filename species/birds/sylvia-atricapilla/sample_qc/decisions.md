# *Sylvia atricapilla* · Review decisions

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

**18 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC6](#dec6) | Duplicates | Are B10K OUT-0013 and PRJNA616371 bird 9130 the same animal, and which record is kept? | settled |
| [DEC3](#dec3) | Data type | What library type are the PRJEB65115 runs? | settled |
| [DEC5](#dec5) | Data type | Is the PRJNA607895 run whole-genome sequencing despite LibrarySelection PCR? | settled |
| [DEC1](#dec1) | QC or identity | How should kinship be calibrated for this species, and which rows are shifted? | settled |
| [DEC9](#dec9) | QC or identity | Which passing samples carry an informational DNA quality finding? | settled |
| [DEC17](#dec17) | QC or identity | Which biological populations are supported? | settled |
| [DEC18](#dec18) | QC or identity | Is the derived default cohort acceptable? | settled |
| [DEC2](#dec2) | Other | Are the genotypes of these four samples usable for ordinary population genomics? | settled |
| [DEC4](#dec4) | Other | Is SAMN12253985 conventional WGS or mate-pair WGS? | settled |
| [DEC7](#dec7) | Relatedness | Which pairs are likely first-degree relatives? | settled |
| [DEC8](#dec8) | Other | Which supported weaker ties are recorded? | settled |
| [DEC10](#dec10) | Other | What is the origin of the two Lund birds? | settled |
| [DEC11](#dec11) | Other | What is the origin of the Danish museum bird? | settled |
| [DEC12](#dec12) | Other | Can the Freiburg longitudes damaged by spreadsheet date conversion be restored? | settled |
| [DEC13](#dec13) | Other | Which country do the P1 "Belgium" birds from Foret de Mormal and Saint-Waast come from? | settled |
| [DEC14](#dec14) | Metadata | Which Table S4 coordinates are unreliable? | settled |
| [DEC15](#dec15) | Metadata | Which coordinates in the PRJEB65115 records are capture sites? | settled |
| [DEC16](#dec16) | Metadata | Which paper generated the PRJNA579268 blackcap runs? | settled |

## DEC6

**Are B10K OUT-0013 and PRJNA616371 bird 9130 the same animal, and which record is kept?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN12253985; SAMN14488516

Same genome, same animal, records match; keep SAMN14488516 (112.2x against 80.7x); SAMN12253985 fails as a duplicate.

**Rationale**  
B10K table names specimen 9130 for the Illumina libraries; KING 0.497 with 1 opposite homozygote in 88,980 sites; independent reviewer agreed

**Evidence**  
P9; P1; kinship/pairs_stats.tsv  
Policy 13, 22, 34

## DEC3

**What library type are the PRJEB65115 runs?**

Data type · Settled by an agent · 2026-12-21 · Affects PRJEB65115

WGS: 10x for all 79 samples, with the 10x note.

**Rationale**  
P2 Methods and data statement describe 10X Chromium libraries for every bird

**Evidence**  
P2; D1  
Policy 11

## DEC5

**Is the PRJNA607895 run whole-genome sequencing despite LibrarySelection PCR?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN14333314

WGS: genome-wide nuclear coverage (5.34x mean, about 1 Gb covered) fits a shotgun genome skim, not mitochondrial amplicons.

**Rationale**  
Coverage pattern decides where the record fields conflict

**Evidence**  
qc_report.tsv; D1; BP(PRJNA607895)  
Policy 11

## DEC1

**How should kinship be calibrated for this species, and which rows are shifted?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMEA114383948; SAMEA114383949; SAMEA114383961; SAMN14488468; SAMN14488475; SAMN14488495; SAMN14488498; SAMN14488545; SAMN14488548; SAMN14488549; SAMEA114268082; SAMEA114268110; SAMEA114268111; SAMN14488473

Calibrate filtered KING against same-population background (about -0.02 in continental and island populations; about +0.047 among 10x libraries, a protocol effect); likely first-degree pairs stand 0.2-0.3 above background with k0 0.02-0.35; second-degree ties 0.10-0.16 above with k0 0.34-0.56. Whole-row shifts: four mixed-DNA samples (raised), shallow and inbred island birds (depressed; IBS0/k0 used instead).

**Rationale**  
Species calibration from the full filtered KING-IBS0 distribution, within-population backgrounds and depth sensitivity

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; calls.md Kinship calibration  
Policy 25, 34, 41

## DEC9

**Which passing samples carry an informational DNA quality finding?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMEA114268080; SAMEA114268081; SAMEA114268083; SAMEA114268084; SAMEA114268085; SAMEA114268086; SAMEA114268087; SAMEA114268088; SAMEA114268089; SAMEA114268090; SAMEA114268091; SAMEA114268092; SAMEA114268093; SAMEA114268094; SAMEA114268095; SAMEA114268096; SAMEA114268097; SAMEA114268098; SAMEA114268099; SAMEA114268100; SAMEA114268101; SAMEA114268102; SAMEA114268103; SAMEA114268104; SAMEA114268105; SAMEA114268106; SAMEA114268107; SAMEA114268108; SAMEA114268109; SAMEA114268112; SAMEA114268113; SAMEA114268114; SAMEA114268115; SAMEA114268116; SAMEA114268117; SAMEA114268118; SAMEA114268119; SAMEA114268120; SAMEA114268121; SAMEA114268122; SAMEA114268123; SAMEA114268124; SAMEA114268125; SAMEA114268126; SAMEA114268127; SAMEA114268128; SAMEA114268129; SAMEA114268130; SAMEA114268131; SAMEA114268132; SAMEA114268133; SAMEA114268134; SAMEA114268135; SAMEA114268136; SAMEA114268137; SAMEA114268138; SAMEA114268139; SAMEA114268140; SAMEA114268141; SAMEA114268142; SAMEA114268143; SAMEA114268144; SAMEA114268145; SAMEA114268146; SAMEA114268147; SAMEA114268148; SAMEA114268149; SAMEA114268150; SAMEA114268151; SAMEA114268152; SAMEA114268153; SAMEA114268154; SAMEA114268155; SAMEA114268156; SAMEA114268157; SAMEA114268158; SAMEA114383924; SAMEA114383926; SAMEA114383928; SAMEA114383929; SAMEA114383950; SAMEA114383958; SAMEA114383959; SAMEA114383960; SAMEA114383961; SAMEA114383962; SAMN14333314; SAMN14488546; SAMN14488556; SAMN14488557; SAMN14488558; SAMN14488559; SAMN14488560

Pass with notes: 76 passing 10x libraries (batch-wide heterozygote excess; three with a further modest excess), shallow Madeira/Azores birds and the Danish skim, two Azores birds with patchy runs of homozygosity, A270592 (uniform heterozygote deficit), MADE73 (overdispersed allele balance), four unevenly covered Austrian libraries and five Swedish long-distance migrants (heterozygote deficit after filtering).

**Rationale**  
Findings worth a user's attention that leave no material unresolved concern; A270592 first read as a concern, revised after independent review (calls.md)

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; calls.md DNA quality  
Policy 23, 39

## DEC17

**Which biological populations are supported?**

QC or identity · Settled by an agent · 2026-12-21 · Affects species

Eight: continental migrants, continental residents, Azores, Cape Verde, Canary Islands (La Palma), Madeira, Mallorca, Crete.

**Rationale**  
P1 structure (islands, continental residents, migrants), P4 population labels and the report PCA

**Evidence**  
P1; P4; pca/  
Policy 42

## DEC18

**Is the derived default cohort acceptable?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMEA114383948; SAMEA114383949; SAMEA114383961; SAMN14488468; SAMN14488475; SAMN14488495; SAMN14488498; SAMN14488545; SAMN14488548; SAMN14488549

Yes: 252 of 257 candidates; one member of each of five first-degree pairs set aside by the derivation; no haploid-like animals (maximum filtered F 0.40); no over-sampled family; no selection.tsv needed.

**Rationale**  
Derived set reviewed for family structure and population coverage

**Evidence**  
unrelated.tsv; [DEC7](#dec7); [DEC8](#dec8)  
Policy 14, 41, 43

## DEC2

**Are the genotypes of these four samples usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA114268082; SAMEA114268110; SAMEA114268111; SAMN14488473

No: fail by judgement for widespread allele-balance distortion with excess heterozygosity; mixed DNA named for the three 10x libraries, where a likely second source is identified, not for UCM081.

**Rationale**  
Heterozygote excess of 16-45% made of allele-imbalanced calls on every autosome, raised other-allele reads at homozygotes and a whole-row KING shift, far outside protocol-matched peers; independent reviewer agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; kinship/pairs_stats.tsv; calls.md DNA quality  
Policy 23

## DEC4

**Is SAMN12253985 conventional WGS or mate-pair WGS?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN12253985

WGS: mate pair: three mate-pair libraries supply 77% of its sheet bases (188.5 of 245.6 Gb).

**Rationale**  
Mate-pair libraries clearly dominate sequencing volume (POLICY 11); independent reviewer agreed; no QC effect

**Evidence**  
P9; runs.tsv  
Policy 11

## DEC7

**Which pairs are likely first-degree relatives?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMEA114383948; SAMEA114383949; SAMEA114383961; SAMN14488468; SAMN14488475; SAMN14488495; SAMN14488498; SAMN14488545; SAMN14488548; SAMN14488549

Close relative (separate): UCM004 x UCM003, UCM123 x UCM114 (parent-offspring), UCM007 x UCM009, G05 x G06, UCM067 x UCM084 (moderate).

**Rationale**  
KING 0.20-0.27 against backgrounds near -0.02, low IBS0, stable at dp6/dp10/transversions; independent reviewer agreed on all five

**Evidence**  
kinship/pairs_stats.tsv; [DEC1](#dec1)  
Policy 41

## DEC8

**Which supported weaker ties are recorded?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA114383921; SAMEA114383922; SAMEA114383945; SAMEA114383947; SAMEA114383953; SAMEA114383954; SAMEA114383960; SAMEA114383962; SAMN14488543

Record (no separation): G02 x O065108 (uncertain, leans second degree), UCM006 x UCM001, A251010 x A251015, UCM002 x UCM001, G04 x O065109.

**Rationale**  
KING 0.05-0.16 above background with k0 0.34-0.77; POLICY 41 costs no samples for second-degree or weaker ties; independent reviewer agreed on the two it was asked about

**Evidence**  
kinship/pairs_stats.tsv; [DEC1](#dec1)  
Policy 41

## DEC10

**What is the origin of the two Lund birds?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN14083235; SAMN14083236

wild (possible): ringed adult blood samples from Sweden favour free-living birds; the sampling methods (P6) were not obtained.

**Rationale**  
Origin favoured but not stated in any source read; independent reviewer agreed

**Evidence**  
records; P6 (not obtained); P7  
Policy 19, 54

## DEC11

**What is the origin of the Danish museum bird?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN14333314

wild: a dated collection event with a named collector at a countryside point in Denmark; captive origin implausible.

**Rationale**  
Independent reviewer judged the collection record a sampling description; first draft had wild (possible)

**Evidence**  
record; D4  
Policy 19

## DEC12

**Can the Freiburg longitudes damaged by spreadsheet date conversion be restored?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN14488499; SAMN14488500; SAMN14488501; SAMN14488502; SAMN14488503; SAMN14488510; SAMN14488511; SAMN14488512; SAMN14488513; SAMN14488514; SAMN14488515; SAMN14488516; SAMN14488517; SAMN14488518; SAMN14488519; SAMN14488520; SAMN14488521; SAMN14488522; SAMN14488523

Yes: 1982-07-01 is the date reading of 7.82, confirmed by the B10K coordinates for the same study population; point 48.03, 7.82.

**Rationale**  
Specific entry error with an independent second source

**Evidence**  
P1:Table S4; P9:Supplementary Table 1  
Policy 9

## DEC13

**Which country do the P1 "Belgium" birds from Foret de Mormal and Saint-Waast come from?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN14488530; SAMN14488531; SAMN14488532; SAMN14488533; SAMN14488534; SAMN14488535

France: both localities are in Nord, France; the two Belgian sites (Meaurain, Angre) keep Belgium.

**Rationale**  
Specific locality outweighs a group country label; gazetteer

**Evidence**  
P1:Table S4; D5  
Policy 9

## DEC14

**Which Table S4 coordinates are unreliable?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMN14488463; SAMN14488505; SAMN14488506; SAMN14488507; SAMN14488508; SAMN14488524; SAMN14488525; SAMN14488526; SAMN14488527; SAMN14488528; SAMN14488529; SAMN14488536; SAMN14488537; SAMN14488538; SAMN14488553; SAMN14488554; SAMN14488555; SAMN14488559; SAMN14488560

Not used: Fogo (Santiago point), Brean and Plymouth (shared point in Wales), Kefermarkt (point near Vienna), Krankesjon (35 km off), Akersberga (one degree off), Radolfzell (latitude off, longitude a date), Belgian sites and Leksand (longitude a date); localities kept.

**Rationale**  
Points do not fit the named localities or cannot be decoded unambiguously

**Evidence**  
P1:Table S4; D5  
Policy 9, 52

## DEC15

**Which coordinates in the PRJEB65115 records are capture sites?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJEB65115

Summer point for summer-deployed birds, winter point for winter-deployed (UK) birds; the other point is a geolocator estimate and is not provenance.

**Rationale**  
Two-decimal points in the deployment region against 0.25-degree grid points elsewhere

**Evidence**  
records; P2  
Policy 9

## DEC16

**Which paper generated the PRJNA579268 blackcap runs?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA579268

P6 (Sigeman et al. 2020), by BioProject link; main text not obtained, supplementary methods read.

**Rationale**  
BioProject publication link plus matching design (male and female per Sylvioidea species)

**Evidence**  
D2; P6; P7  
Policy 2, 12
