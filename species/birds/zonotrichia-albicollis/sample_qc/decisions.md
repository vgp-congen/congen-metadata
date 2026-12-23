# *Zonotrichia albicollis* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

**15 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC3](#dec3) | Duplicates | Are the seven P2 adult females and their PRJNA818012 namesakes the same genome, and which record represents each? | settled |
| [DEC4](#dec4) | Duplicates | Are the two Bird 1128 records the same genome, and which is kept? | settled |
| [DEC5](#dec5) | Data type | Is the Tan Morph sample a pool of distinct genomes? | settled |
| [DEC15](#dec15) | Sample type | Which QC-passing wild birds form the default cohort, pruned for close relatives? | settled |
| [DEC2](#dec2) | QC or identity | Which sequences form the primary panel for kinship, DNA quality and PCA? | settled |
| [DEC1](#dec1) | Relatedness | How do filtered KING and IBS0 separate relationships in this cohort, and are any relatives present? | settled |
| [DEC6](#dec6) | Other | Are the genotypes of 1108 usable for ordinary population genomics? | settled |
| [DEC7](#dec7) | Other | Do the REV1 manual fails "Very few samples in this bioproject had depth &gt;5x" count toward criterion 3 for the six PRJNA1130443 samples at 5x or more? | settled |
| [DEC8](#dec8) | Other | Are the five passing 5-7x museum and blood libraries usable for ordinary population genomics? | settled |
| [DEC9](#dec9) | Relatedness | Can close relatedness be assessed for the 60 PRJNA1130443 libraries below 5x? | settled |
| [DEC10](#dec10) | Other | What is the origin of the sequenced birds? | settled |
| [DEC11](#dec11) | Other | Where were the three P3 individually resequenced birds sampled? | settled |
| [DEC12](#dec12) | Other | Where were the five P2 nestlings collected? | settled |
| [DEC14](#dec14) | Other | Do the recorded sexes agree with Z and W coverage, and does a disagreement change any call? | settled |
| [DEC13](#dec13) | Metadata | Which paper generated the second run of SAMN42204289 (SRR32479967)? | settled |

## DEC3

**Are the seven P2 adult females and their PRJNA818012 namesakes the same genome, and which record represents each?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN15417026; SAMN15417027; SAMN15417028; SAMN15417029; SAMN15417032; SAMN15417033; SAMN15417034; SAMN26814211; SAMN26814212; SAMN26814213; SAMN26814216; SAMN26814218; SAMN26814221; SAMN26814234

Same genome and same animal for all seven pairs (records compatible). Keep the PRJNA643514 copies SAMN15417026, SAMN15417027, SAMN15417028, SAMN15417029, SAMN15417032, SAMN15417033 and SAMN15417034; the PRJNA818012 copies fail as duplicates

**Rationale**  
Identical run bases and read totals (the same reads deposited twice), reordered field IDs, same sex; KING 0.5000 with 0 opposite homozygotes on 58,034-67,759 sites. Depth identical and F_MISS differs only at the 6th-7th decimal from joint calling, so treated as tied; record scores tie; lower accession (the original P2 deposition) kept. Independent reviewer agreed

**Evidence**  
pairs.tsv; runs.tsv; qc_report.tsv; P1:Supplementary file 1; P2:2.2; calls.md Identity  
Policy 13, 22, 34, 51

## DEC4

**Are the two Bird 1128 records the same genome, and which is kept?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN05726874; SAMN26857749

Same genome and same animal (records match); keep SAMN26857749, SAMN05726874 fails as a duplicate

**Rationale**  
P1 states the PRJNA818012 reads are additional reads of the same super-white individual sequenced by P5; KING 0.4981, 0 opposite homozygotes on 66,373 sites; higher depth 66.22x vs 25.23x

**Evidence**  
pairs.tsv; P1:Materials and methods; P5; P13; calls.md Identity  
Policy 13, 22, 34

## DEC5

**Is the Tan Morph sample a pool of distinct genomes?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN03604158

Yes: pool of 24 tan-morph males; pool_seq = yes, fails QC and is excluded from kinship

**Rationale**  
BioSample description and P3 both state pooled resequencing of 24 tan males; the single sheet run SRR2012823 is that pool. Independent reviewer agreed

**Evidence**  
R:description; P3:Results; P3:Acknowledgments  
Policy 31

## DEC15

**Which QC-passing wild birds form the default cohort, pruned for close relatives?**

Sample type · Settled by an agent · 2026-12-21 · Affects species

All eligible candidates: no separate links remain after the eight same-genome pairs are resolved (one representative each), so no reviewed inclusions or exclusions are needed

**Rationale**  
[DEC1](#dec1) found no close relatives; duplicates are failed copies; the DNA quality concern ([DEC6](#dec6)) is excluded by rule

**Evidence**  
unrelated.tsv; pairs.tsv; calls.md Default cohort  
Policy 14, 41

## DEC2

**Which sequences form the primary panel for kinship, DNA quality and PCA?**

QC or identity · Settled by an agent · 2026-12-21 · Affects species

Primary = autosomes 1 and 4-40 (NC_133819.1, NC_133822.1-NC_133858.1) plus unlocalized scaffolds of chromosomes 6 and 34; sex-linked Z (NC_133860.1, NW_027428339.1) and W (NC_133859.1); chromosomes 3 (ZAL2/ZAL2m supergene) and 2 (ZAL3/ZAL3a inversion) and unplaced scaffolds are left unassigned (whole panel only)

**Rationale**  
Chromosome 3 raw het fraction 0.487 in white-morph vs 0.065 in tan-morph birds; with chromosome 2 included, 3a/3 pairs had median filtered KING 0.056 vs -0.011 for 3a/3a pairs, an inversion artefact that disappears when both are excluded

**Evidence**  
D4; P1:Supplementary file 1; P3; P10:Dataset S1; kinship/panel.json; kinship/chromosome_stats.tsv; calls.md Chromosome panel  
Policy 25, 44

## DEC1

**How do filtered KING and IBS0 separate relationships in this cohort, and are any relatives present?**

Relatedness · Settled by an agent · 2026-12-21 · Affects species

Unrelated background: among the 61 samples of 20x or more, filtered KING has median -0.012 and never exceeds 0.011 outside eight same-genome pairs (KING 0.498-0.500, no opposite homozygotes); no pair approaches the first-degree range (KING near 0.25 with IBS0 near 0). No close or more distant relatives are supported among QC-passing birds. Pairs involving the low-coverage PRJNA1130443 libraries (below 5x) rest on tens to a few thousand joint sites and are uninformative; the 5-7x libraries can be assessed for first-degree ties only

**Rationale**  
Primary-panel filtered KING/IBS0 distributions by depth group and pair class, ranks under dp6_gq20 and dp10_gq20, P2 report of unrelated birds, no records of parentage among sequenced birds

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/whole/; P2; calls.md Kinship calibration  
Policy 25, 34, 41

## DEC6

**Are the genotypes of 1108 usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN26814193

Pass with concern: low-level within-species mixed DNA is the likely explanation of genome-wide excess other-allele reads at homozygous calls and extreme allele-balance tails; genotype-level statistics are near ordinary. Out of the default cohort until a read-level contamination estimate is made

**Rationale**  
c_hom 0.0124 (40 scaled MADs above the 20x group, next highest 0.0035), vis_homref, hom_mixed, ab_shift, ab_low_tail, ab_high_tail and shared_ab_out all the maximum of 61 deep samples and of its 15-bird batch; other-allele fraction rises with population frequency across all 20 bins; above the batch median on every well-supported chromosome; filtered F, het rate, het_ratio and Ti/Tv ordinary; median KING the batch maximum. Independent reviewer preferred pass with a note (concern defensible)

**Evidence**  
kinship/samples_stats.tsv; kinship/hom_bins.tsv; kinship/chromosome_stats.tsv; kinship/qc_comparisons.tsv; calls.md DNA quality  
Policy 23, 47

## DEC7

**Do the REV1 manual fails "Very few samples in this bioproject had depth &gt;5x" count toward criterion 3 for the six PRJNA1130443 samples at 5x or more?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN42204289; SAMN42231341; SAMN42231346; SAMN42231510; SAMN42231515; SAMN42231517

No: the reason concerns the BioProject, not a QC problem of the sample, and is not counted (no parser correction). With no other counted fail, the six pass the rule; SAMN42231510 and SAMN42231517 carry only two counted flags (called depth just under 5)

**Rationale**  
SPEC 6.4 excludes reasons about few samples in the BioProject; mean depths 5.20-22.62 and F_MISS 0.088-0.179 pass criteria 1-2

**Evidence**  
reviews.json REV1, REV2; qc_report.tsv; individuals.imiss  
Policy 5, 32

## DEC8

**Are the five passing 5-7x museum and blood libraries usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN42231341; SAMN42231346; SAMN42231510; SAMN42231515; SAMN42231517

Pass with a DNA quality note (low coverage, fewer filtered genotypes, some heterozygote dropout); they remain default-cohort candidates

**Rationale**  
11,038-20,802 filtered genotypes vs about 67,000 in deep samples; filtered F up to 0.088 vs at most 0.053 in deep samples, as expected from heterozygote dropout; no allele-balance or other-allele anomaly with adequate support; pairwise KING among them and with deep birds shows no first-degree tie

**Evidence**  
kinship/samples_stats.tsv; kinship/pairs_stats.tsv; calls.md DNA quality  
Policy 23, 39

## DEC9

**Can close relatedness be assessed for the 60 PRJNA1130443 libraries below 5x?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN42204066-SAMN42204097; SAMN42204277-SAMN42204288; SAMN42231342-SAMN42231345; SAMN42231347-SAMN42231349; SAMN42231506-SAMN42231509; SAMN42231511-SAMN42231514; SAMN42231516

No: flag insufficient kinship information on all 60 (they also fail QC on depth)

**Rationale**  
0-6,208 filtered genotypes (13 with none and therefore no scorable partner); joint filtered sites with other low-coverage birds from the same localities at most a few hundred; extreme KING leads (up to 0.5) rest on 20-200 sites

**Evidence**  
kinship/samples_stats.tsv; kinship/pairs_stats.tsv; calls.md Kinship calibration  
Policy 14, 25

## DEC10

**What is the origin of the sequenced birds?**

Other · Settled by an agent · 2026-12-21 · Affects species

All 146 wild (basis paper): breeding birds mist-netted in Maine, migrants captured in Atlanta, migrants killed by building strikes in Chicago, nestlings taken from wild nests, Bird 1128 (wild-caught, then held), the P3 field-population pool, and breeding-season museum specimens and blood samples from Alberta to Quebec

**Rationale**  
Each source describes free-living birds of natural populations; no captive breeding stock exists in any source. Independent reviewer agreed for every group

**Evidence**  
P1; P2; P3; P5; P7; P8; P12; P13; P14; calls.md Sample type  
Policy 19, 30

## DEC11

**Where were the three P3 individually resequenced birds sampled?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN03609997; SAMN03609998; SAMN03609999

USA: Illinois, Chicago (basis record): migrants killed at McCormick Place in spring 2010; P1 NY rejected

**Rationale**  
BioSample geo "USA: Chicago"; P12 specimens 10-083, 10-092, 10-093 (McCormick Place, spring 2010, brain) match by ID, morph, sex, tissue and laboratory; P3 says these birds came from a different population than the pool; P1 is a reuse. Independent reviewer agreed

**Evidence**  
R:geo loc name; P12:Methods; P3:Results; P1:Supplementary file 1  
Policy 9

## DEC12

**Where were the five P2 nestlings collected?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN15417023; SAMN15417024; SAMN15417025; SAMN15417030; SAMN15417031

USA: Maine, near Argyle (basis judgement, no coordinates)

**Rationale**  
P2 names the Argyle, Maine field site for its adults and cites P14 for nestling collection; P14 nestlings were offspring of free-living adults collected near Argyle, Maine; the species nests only in its breeding range. Independent reviewer agreed (moderate confidence)

**Evidence**  
P2:2.1 Sample collection; P14:Methods; calls.md Provenance  
Policy 9

## DEC14

**Do the recorded sexes agree with Z and W coverage, and does a disagreement change any call?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN26814188; SAMN26814189; SAMN26814201; SAMN26814203; SAMN26814204; SAMN26814217

Six birds disagree: SAMN26814188, SAMN26814189, SAMN26814201, SAMN26814203 and SAMN26814204 are recorded male (BioSample and P1) but show female Z depth (about half) and W coverage; SAMN26814217 is recorded female but shows male Z depth and almost no W. Recorded sex is kept, the conflict is flagged for checking, and no type, provenance, QC or kinship call changes

**Rationale**  
Z relative depth 0.48-0.55 and W relative depth 0.44-0.50 in the five recorded males (other males 0.90-1.04 and 0.05-0.15); 13-05-WSF Z 1.00, W 0.08 with 72% W calls missing. A sex anomaly alone cannot establish a sex error or sample swap (AGENTS); possible swaps would lie within the same field collection, whose provenance all candidates share

**Evidence**  
kinship/chromosome_stats.tsv; R:sex; P1:Supplementary file 1; calls.md Recorded sex  
Policy 44

## DEC13

**Which paper generated the second run of SAMN42204289 (SRR32479967)?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMN42204289

None found: a 29.4 Gb NovaSeq X run from a separate submission of one high-coverage bird per species, not counted in P7; its runs row has source none found. The first run is attributed to P6

**Rationale**  
P7 Dataset S1 total bases match the low-coverage run only; accession and keyword searches found no paper

**Evidence**  
bioprojects.tsv; P7:Dataset S1; D1; D3  
Policy 2
