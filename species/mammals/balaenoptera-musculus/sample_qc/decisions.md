# *Balaenoptera musculus* · Review decisions

Prepared by AI review agents on 2026-12-26 · **Reviewed by Tim on 2026-12-26** · [Summary](README.md)

**14 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC2](#dec2) | Data type | What data type is the reference individual's sheet run SRR25748645? | settled |
| [DEC4](#dec4) | Data type | Are the reference individual's 10x genotypes usable for ordinary work, given two reviewer fails, F -0.20 and missingness 0.18? | settled |
| [DEC12](#dec12) | Data type | Which paper generated the reference individual's 10x run SRR25748645? | settled |
| [DEC3](#dec3) | Sample type | What sample type and other_problem apply to the two genomes sequenced from cultured cells? | settled |
| [DEC14](#dec14) | Sample type | Is the default cohort (passing wild animals, pruned for close relatives) defensible as derived? | settled |
| [DEC1](#dec1) | Other | How do filtered KING and IBS0 separate relationship classes in this cohort, and which relationships can be resolved? | settled |
| [DEC5](#dec5) | Other | Are the genotypes of SAMN34171317 (23982) usable for ordinary work given its excess of private C&gt;A/G&gt;T heterozygotes? | settled |
| [DEC6](#dec6) | Other | Do the smaller excesses of private C&gt;A/G&gt;T heterozygotes in 5810, 23984 and 42284 affect ordinary use? | settled |
| [DEC7](#dec7) | Other | Which hemisphere is right for the three equatorial Pacific biopsies whose records say N but whose published latitudes are negative? | settled |
| [DEC8](#dec8) | Other | Should the record country Mexico be kept for two biopsies whose points lie far out in the eastern tropical Pacific? | settled |
| [DEC10](#dec10) | Other | What provenance is supported for the 1970s cell-culture whale of P2? | settled |
| [DEC11](#dec11) | Relatedness | How should the two Pacific pairs above background kinship be treated? | settled |
| [DEC13](#dec13) | Other | Which biological populations are supported? | settled |
| [DEC9](#dec9) | Metadata | Are the reference BioSample's coordinates (34.41938 N 119.69905 W) the biopsy position? | settled |

## DEC2

**What data type is the reference individual's sheet run SRR25748645?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN12287136

WGS: 10x (linked reads); single sheet run, so no mixed preparation; note 10x and apply the 10x reviewer exceptions.

**Rationale**  
library name, experiment title and the genome paper's Chromium Genome protocol

**Evidence**  
P3 Supplementary Methods; D4 (SRX21471870); runs.tsv  
Policy 11

## DEC4

**Are the reference individual's 10x genotypes usable for ordinary work, given two reviewer fails, F -0.20 and missingness 0.18?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN12287136

Pass with notes (DNA quality note). The heterozygote excess comes mainly from sites where the assembly carries the rarer allele (het rate 0.82-0.94 where Pacific ALT frequency is above 0.7, against 0.13-0.37 in peers; below peers at low frequency), as expected for the reference individual; excess allele-imbalanced private heterozygotes of all classes are mostly removed by standard filters; no region drives it. Not a concern or failure. Never a default-cohort candidate (genome sample).

**Rationale**  
reference-individual construction explains the F signal; residual 10x noise is filtered; independent reviewer agreed

**Evidence**  
investigations/het_by_frequency.py; investigations/het_by_class.py; kinship/samples_stats.tsv; kinship/substitutions.tsv; kinship/chromosome_stats.tsv; reviews.json; calls.md DNA quality  
Policy 23, 38, 47, 11

## DEC12

**Which paper generated the reference individual's 10x run SRR25748645?**

Data type · Settled by an agent · 2026-12-22 · Affects PRJNA1008646

P3 (Bukhman et al. 2024) by sample match: same specimen and BioSample, 10x Chromium libraries from BW-04 DNA, three 10x runs of 2 x 170 bases as in P3; data statement points to GenomeArk and the SRA instrument (NovaSeq 6000) differs from P3 (HiSeq 3000).

**Rationale**  
specimen, library type, run count and read length agree; no data statement for the BioProject

**Evidence**  
P3; D3; D4; D6; runs.tsv  
Policy 2

## DEC3

**What sample type and other_problem apply to the two genomes sequenced from cultured cells?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMN07201754; SAMN12287136

Both wild, other_problem none, with the note flag: DNA from cultured cells. Neither culture is called immortalised or continuous and neither genome shows chromosome-level depth or allele-balance shifts, so neither is a long-term cell line.

**Rationale**  
sources describe primary cultures of free-ranging whales; no culture damage in chromosome_stats

**Evidence**  
P2 Materials and Methods; P3 Supplementary Methods; P4 Table 1; kinship/chromosome_stats.tsv  
Policy 19, 29

## DEC14

**Is the default cohort (passing wild animals, pruned for close relatives) defensible as derived?**

Sample type · Settled by an agent · 2026-12-22 · Affects species

Yes, without selection changes: no separate links exist, the genome sample and the DNA quality concern SAMN34171317 are excluded by rule, and the set covers all three populations (one North Atlantic animal only).

**Rationale**  
no first-degree relatives; two record-only distant pairs; population coverage reviewed

**Evidence**  
unrelated.tsv; pairs.tsv; populations.tsv  
Policy 14, 41, 38

## DEC1

**How do filtered KING and IBS0 separate relationship classes in this cohort, and which relationships can be resolved?**

Other · Settled by an agent · 2026-12-22 · Affects species

Within-ocean background pairs centre near KING 0 (Pacific median -0.017 over 91 pairs, Western Australia -0.010 over 15); between-ocean pairs are -0.085 to -0.31. No pair approaches first degree or identity (maximum 0.053). Two Pacific pairs stand above background and are recorded as more distant relatives; all leads involving the reference individual reflect its inflated heterozygosity. Relationships are resolvable within the Pacific and Western Australian groups; the single North Atlantic animal has no within-ocean partner.

**Rationale**  
primary filtered KING, IBS0 and k0 with dp6/dp10 and transversion sensitivity; whole-panel comparison

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/whole/; pairs.tsv  
Policy 25, 34, 41

## DEC5

**Are the genotypes of SAMN34171317 (23982) usable for ordinary work given its excess of private C&gt;A/G&gt;T heterozygotes?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN34171317

Pass with concern: about 1,000 spurious-looking private C&gt;A/G&gt;T heterozygotes survive standard filters and raise filtered heterozygosity by about 6% over its Western Australian peers, while its other genotypes look ordinary. Kept out of the default cohort; next check: read-orientation bias of these calls, or removal of private C&gt;A/G&gt;T calls before heterozygosity, ROH or rare-variant work.

**Rationale**  
class-specific, allele-imbalanced private excess with a material effect on filtered heterozygosity; corroborated by P1's independent heterozygosity and distance outlier; independent reviewer agreed

**Evidence**  
kinship/substitutions.tsv; investigations/het_by_class.py; kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; P1 Results; calls.md DNA quality  
Policy 23, 10, 47

## DEC6

**Do the smaller excesses of private C&gt;A/G&gt;T heterozygotes in 5810, 23984 and 42284 affect ordinary use?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN34171308; SAMN34171318; SAMN34171325

Pass with notes (DNA quality note) for all three: 153-224 private C&gt;A heterozygotes survive filters against 36-76 in peers, but filtered heterozygosity stays within the range of their population peers. P1's exclusion of 5810 and 42284 from heterozygosity reflects the same artefact in unfiltered calls, not hybridisation (allele-imbalanced, one substitution class).

**Rationale**  
1.0-1.8% of filtered heterozygotes are suspect calls; filtered heterozygosity within the peer range

**Evidence**  
kinship/substitutions.tsv; investigations/het_by_class.py; P1 Results; calls.md DNA quality  
Policy 23, 39, 10

## DEC7

**Which hemisphere is right for the three equatorial Pacific biopsies whose records say N but whose published latitudes are negative?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN34171310; SAMN34171311; SAMN34171312

South: use the published points (P1 Table S1, Fig. S1) with basis paper; the record hemisphere is an entry error (7.1 N would put the Peru record off Panama). Flagged in attention.

**Rationale**  
published table and map agree; record country fits only the southern point

**Evidence**  
P1 Table S1; P1 Fig. S1; biosamples.tsv lat_lon, geo_loc_name  
Policy 9

## DEC8

**Should the record country Mexico be kept for two biopsies whose points lie far out in the eastern tropical Pacific?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN34171313; SAMN34171314

No: place given as Pacific Ocean with the published points; location_notes keeps the record country and the distance (about 640-690 km from the nearest mainland coast).

**Rationale**  
record lat_lon and P1 agree on the point; the country cannot describe it

**Evidence**  
P1 Table S1; P1 Fig. S1; biosamples.tsv; archive/naturalearth/ne_110m_land.geojson  
Policy 9

## DEC10

**What provenance is supported for the 1970s cell-culture whale of P2?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN07201754

North Atlantic Ocean (paper: P3 "Atlantic blue whale reads", P4 Northeast Atlantic sample); Iceland, given only by P4 without a source, is kept in location_notes, not in location.

**Rationale**  
two reanalyses agree on the ocean; Iceland single unsourced statement; independent reviewer recommended the same

**Evidence**  
P2; P3 Results; P4 Table 1; D8  
Policy 9, 12

## DEC11

**How should the two Pacific pairs above background kinship be treated?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN34171315; SAMN34171319; SAMN34171323; SAMN34171326

More distant relative, cohort_effect record, for both (second or third degree at most); they cost no samples. All other reviewed pairs are unrelated or distant.

**Rationale**  
KING 0.053 and 0.041, IBS0 and k0 about 23-27% below Pacific medians, stable across depth and transversion settings; far from first degree

**Evidence**  
kinship/pairs_stats.tsv; kinship/kinship.html; pairs.tsv; [DEC1](#dec1)  
Policy 41, 25

## DEC13

**Which biological populations are supported?**

Other · Settled by an agent · 2026-12-22 · Affects species

Three: Eastern Pacific (14 P1 Pacific animals plus the reference individual), Western Australia (pygmy blue whales, 6), North Atlantic (SAMN07201754). P1 recovers exactly these clusters (LEA K = 3, PCoA) and finds no further structure; our PCA agrees.

**Rationale**  
published genetic clusters confirmed by the report PCA

**Evidence**  
P1 Results; P3 Results; P4 Table 1 and Results; pca/  
Policy 42

## DEC9

**Are the reference BioSample's coordinates (34.41938 N 119.69905 W) the biopsy position?**

Metadata · Settled by an agent · 2026-12-22 · Affects SAMN12287136

No: they mark the centre of the city of Santa Barbara, on land; the whale was biopsied offshore. Coordinates omitted; place kept as USA: California, off Santa Barbara (record).

**Rationale**  
point is a geocoded town, not a sea position

**Evidence**  
biosamples.tsv; P3 Supplementary Methods  
Policy 9
