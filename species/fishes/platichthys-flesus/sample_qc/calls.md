# Platichthys flesus: judgement calls

Fresh review under SPEC 0.2 by v2-b40, 2026-12-21. Decision IDs refer to `decisions.tsv`. Source keys refer to
`sources.tsv`. Sample labels: PUL Lake Pulmanki, TAN Tanafjord, NES Varangerfjord, KAT Kattegat, POR Figueira da
Foz (all P1, PRJEB88594). ENV1825 is SAMN31781931 (P3, PRJNA902967).

## Sources and BioProjects

Both BioProjects have a data statement naming them.
- PRJEB88594 is P1 (Ferreira-Araújo et al. 2026, Evolution). Its Table 1 counts 54 genomic samples by site. These
  match the 54 *P. flesus* BioSamples in ENA one to one by name through the thesis Table S1 (P2). 52 are on the
  sheet; PUL-13 and PUL-30 are not.
- PRJNA902967 is P3 (Curto et al. 2025, Mol Ecol Resour). Its Table S1 names the *P. flesus* assembly
  GCA_029874915, which was built from SAMN31781931 (D6).

Access limits:
- P1's OUP supplement was not obtained (bot check). P2 supplies the same sample table.
- P5 (Momigliano et al. 2017, the original sampling of the Kattegat fish) was not obtained. It is not needed for
  any call.

## Sample type

**52 P1 fish: wild, basis paper.** P1 describes gill-net (Lake Pulmanki, Tanafjord) and rod-and-line
(Varangerfjord) capture of adults that were then euthanised. The Kattegat fish are a sampled site with date and
coordinates, the same individuals as an earlier population study. The Portugal fish came "from local coastal
commercial fisheries", which is commercial catch at sea. No source mentions farming, stocking, hatchery release or
captivity. Lake Pulmanki is a natural lake population.

**SAMN31781931 (ENV1825): wild (possible), judgement (DEC2).**
- *Records.* The record gives only strain ENV1825, adult, fin clip; no place, date or collector (D5).
- *What P3 and the BioProject say.* P3 includes the species as a reference genome for "Fish families present in
  Portugal (freshwaters)". It describes the data as "newly generated whole genome sequence data from fish taxa
  present in Portuguese river drainages". The BioProject also admits "some species from other European countries".
- *For wild.*
  - A fin-clipped adult of a native estuarine species, collected for a reference database of local fish fauna.
  - The species is supplied by capture fisheries (P1) and no source read describes it as farmed.
  - Genetically it falls inside the Portugal cluster (KING with the Portugal fish median -0.0005; PCA). This is
    consistent with a wild Iberian fish, but genetics cannot set a type.
- *Against.* How the specimen was obtained is undocumented: field capture, a market, an aquarium or another
  collection. So the unqualified type is not established (SPEC 6.1.1: a project aim or a locality in range does not
  establish origin).
- *Why not `unknown`.* This is not a bare collection accession (POLICY 54). The project context and the species'
  supply favour wild.
- *Confidence:* moderate. The independent reviewer reached the same call.

## Biological provenance

**P1 sites other than Portugal: record place plus P1 Table 1 site coordinates, basis paper.** The match is by the
site code in each BioSample name and the thesis row. `location_notes` says the point marks the study site.

**Portugal fish: place only (DEC6).**
- The fish were obtained from "local coastal commercial fisheries". That supports a local coastal catch at Figueira
  da Foz, which is the region the record and P1 assign (POLICY 49), but not a capture point.
- The Table 1 point (40.1482, -8.8744) lies at the coast at Figueira da Foz and may mark the town or landing place.
- It is kept in `location_notes` only, and coordinates are left blank.
- My first reading kept the point with a study-site note. The independent reviewer recommended blank coordinates
  under SPEC 6.5 (a landing place gives no capture point). I adopted that.

**ENV1825:** no place (`none`). The project includes non-Portuguese specimens, so not even the country is
supported for this fish. Its genetic similarity to the Portugal fish is not used for provenance (POLICY 9).

## Chromosome panel (DEC3)

- The genome note reports "Sex chromosomes Not identified", and no sequence is labelled X/Y/Z/W (D7).
- No sheet sample has a recorded sex.
- Panel: `nuclear`, primary chromosomes 1–24 (OX438716.1–OX438739.1), no sex-linked sequence, MT organellar.
- Every panel ID has SNPs in the QC VCF (2,891–5,271 per chromosome).
- Check for an undetected sex chromosome: on every chromosome, each fish's heterozygosity relative to its
  genome-wide rate is unimodal (5th–95th percentile 0.91–1.08), and relative depth stays within 0.88–1.14. No
  chromosome shows the bimodal pattern a differentiated XY or ZW pair would give.
- A small sex-determining region cannot be excluded. The congener *P. stellatus* has an XX/XY chr23, but its
  homology to a *P. flesus* chromosome is not established here.
- Whole-panel results match the primary panel: filtered F differs by at most 0.0003, and the same top pairs appear.

## Kinship calibration (DEC1)

**Cohort and coverage.** 53 individual WGS samples, none excluded (`excluded.tsv` is empty). 100,261 QC SNPs,
95,130 after site filters. Every sample has 52 scorable partners, and the minimum joint sites per pair is 18,131.
There are no documented links (no known pairs, no shared identifiers).

**Distribution (filtered KING, 1,378 pairs).**
- Within-site medians: Lake Pulmanki -0.037, Tanafjord -0.013, Varangerfjord -0.046, Kattegat 0.007, Portugal
  0.012, Lake Pulmanki with Tanafjord -0.026.
- Between-lineage pairs are negative, down to -0.166 (Lake Pulmanki with ENV1825).
- Maximum 0.0375 (POR-3/POR-9). Within-site IBS0 never falls below 0.0218.
- The same top pairs and maxima hold under dp6_gq20 (max 0.036), dp10_gq20 (0.043), strict (0.034), Tv-only (0.036)
  and the whole panel (0.037).
- No pair approaches the values of second-degree (~0.125) or first-degree (~0.25) relatives, and none has the low
  IBS0 of a parent–offspring pair.

**Whole-row shifts.**
- *Lake Pulmanki rows sit low* (median KING per sample down to -0.084 for PUL-22). These are the shallowest
  samples (8–10x), and P1 reports a heterozygote deficit in this population. Both push KING-robust down. A
  first-degree pair would still stand far above this background.
- *Portugal rows sit high within the site.* The most affected samples in DEC4 (POR-3, POR-9, POR-4) form the three
  highest pairs. This fits shared low-level Iberian-lineage reads inflating their similarity. At face value it is
  still below second degree.

**Pairs.** All 69 review leads are recorded as `unrelated or distant`. Confidence is high, or moderate for the eight
within-Portugal pairs above 0.02 because of DEC4. No `flag: insufficient kinship information` is needed.

## DNA quality review

**Screen of all 53 fish.**
- All pass the fixed criteria: depth 8.1–28.2x, F_MISS at most 0.071, mapping at least 98.9%.
- Damage screen: Ti/Tv of all heterozygotes 0.90–1.02 and of skewed heterozygotes 0.87–1.05, with the skewed Ti
  fraction 0.46–0.51 in every fish. There is no C>T excess among private or skewed calls (C>T private counts 0–27).
  Tv-only minus filtered heterozygosity is -0.004 to 0.001.
- `ab_shift` is 0.011–0.051, with Portugal and Kattegat highest. No other sample stands out beyond the two findings
  below.

**Reviewer comments.**
- REV2 flagged 16 samples "Depth < 10x". This is counted as low depth, but a single flag does not meet criterion 3,
  so it is shown as `below bar`.
- REV1 failed ENV1825 because it is "the only sample in the project" and is "Higher than others" (deeper). Neither
  is a counted QC problem.
- No parser corrections were needed.

### Portugal fish: other-allele reads at homozygous calls (DEC4)

- *Observation.* All ten Portugal fish carry more reads of the other allele at their homozygous calls than any other
  collection:
  - `hom_mixed` 0.0031–0.0078, against a species median of 0.0011 and a maximum of 0.0019 outside Portugal.
  - `c_hom` 0.0063–0.0156, against 0.0044–0.0058 for the depth-matched KAT-10, PUL-3 and KAT-2.
  - In `hom_bins.tsv` the other-read fraction rises with cohort allele frequency, to about 2% at the highest bins
    for POR-3, against 0.5% for KAT-10.
- *Not the lineage.* ENV1825, an Iberian-lineage fish from another study at 28x, is flat at about 0.05%. So the
  excess is not a property of the lineage or of divergence from the reference.
- *Prediction tested.* If the extra reads come from DNA of other Iberian-lineage fish, they should concentrate at
  alleles common in Portugal and absent in the north. `investigations/hom_other_reads_by_lineage.py` (rerun:
  `python3 -I species/platichthys-flesus/investigations/hom_other_reads_by_lineage.py` from the repo root) found:
  - At Portugal-private alleles: pooled 110 of 34,025 reads (0.32%) in the ten Portugal fish, against 0 of 9,263 in
    ENV1825 and 1 or 7 reads of about 8,600 in PUL-3 and KAT-10.
  - At north-private alleles: 31 of 83,524 (0.04%), baseline.
  - At alleles rare in both: about 0.03% in every fish, so there is no excess sequencing error.
  - The source is therefore Iberian-lineage DNA, not northern libraries and not random error. Per-sample counts are
    small (4–23 reads), so only the pooled contrast is robust.
- *Effect on genotypes.* The prediction of corrupted filtered genotypes is not borne out:
  - Filtered heterozygosity is 0.174–0.180 (ENV1825 0.177), `het_ratio` 0.97–1.03, filtered F 0.03–0.07.
  - Allele-balance tails and `ab_mid_def` (0.15–0.19) are moderately raised against depth-matched fish
    (0.08–0.12).
  - Allele skew by chromosome is uniform, so no region drives it.
- *What remains unknown.* The stage at which the foreign DNA entered (handling at landing, extraction, library, index
  misassignment). Run records carry no lane or library identifiers.
- *Call.* Pass with notes for all ten. The `DNA quality note:` says that within-Portugal kinship may be inflated.
  - Pass with concern was considered: the deviation is clear and group-wide. It was not chosen because the filtered
    genotypes show no material distortion, and the mixture is with conspecific DNA of the same population.
- *Independent reviewer (Fable).* Pass with notes, about 65% confident. It named pass with concern for POR-3, POR-9
  and POR-4 as the adjacent call, and asked that the note mention inflated within-Portugal kinship (done).
- *What could change use.* A read-level check of the two Portugal runs per sample for cross-sample reads (read
  groups, index pairs) would locate the source. It would only matter for analyses sensitive to low-frequency reads
  or to kinship among the Portugal fish.

### PUL-22 (SAMEA118444170): heterozygote deficit (DEC7)

- *Observation.*
  - Filtered F 0.1465, against a Lake Pulmanki median of 0.077 (scaled MAD 0.028); `het_ratio` 0.915.
  - Other fish at the same depth have ordinary F: PUL-29 at 8.1x has 0.071.
  - The deficit persists at DP≥10 (F about 0.13). Raw heterozygosity is below the Lake Pulmanki median on all 24
    chromosomes (0.78–0.96 of it), so it is genome-wide, not regional.
  - Allele balance, other-allele reads (`hom_mixed` 0.0007) and the substitution spectrum are ordinary.
  - Its proper-pair rate (94.3%) and F_MISS (0.071) are the cohort's worst, but both are mild.
- *Explanations.* Inbreeding in a lake population that P1 reports as heterozygote-deficient, or library-related
  dropout. The data do not separate them.
- *Report PCA.* PC3 is a single-sample axis for PUL-22, as PC4 is for PUL-24. Both eigenvalues are at noise level
  (about 2% of variance each, about 1/53), so the figure shows PC1–PC2 only.
- *Call.* Pass with notes. The independent reviewer agreed (about 75% confident).

## Admixed Varangerfjord fish: inferred match (DEC5)

- *What P1 reports.* P1 sequenced four Varangerfjord fish and reports that "Two individuals from Varangerfjord show
  clearly intermediate genotypes between individuals from Lake Pulmanki and individuals from the Kattegat Strait".
  It does not name them.
- *What we observe.* All four are on the sheet. In both the pipeline PCA and the report PCA, NES-1 (SAMEA118444190)
  and NES-2 (SAMEA118444191) sit between the northern and Kattegat clusters (report PC1 0.02, PC2 -0.165; northern
  about -0.12/+0.06, Kattegat about +0.05/-0.23). NES-3 and NES-4 sit with the northern cluster.
- *Why the match is unique.* The count, the site and the distinctive position together identify the pair; no other
  NES assignment fits.
- *Effect.* They get the plain note `admixed individual (...)`. This is within-species admixture, so there is no
  flag and no cohort effect. They are left out of `populations.tsv`.
- *Others.* PUL-32, TAN-10 and NES-3 are mildly shifted toward Kattegat, matching P1's "variable levels of
  admixture". They are not noted individually.

## Populations (DEC8)

Following P1's three lineages and FST (Table 2), confirmed by our PCA:
- northern lineage (Lake Pulmanki, Tanafjord, NES-3, NES-4; 28)
- Kattegat lineage (12)
- Iberian lineage (the ten Portugal fish plus ENV1825, by genetics alone; 11)

Lake Pulmanki is not split from the fjords: FST is 0.000–0.004 and P1 finds no clear structure among the northern
sites. Its distinct diversity statistics and freshwater reproduction are noted for analysts. NES-1 and NES-2 are
unassigned.

## Default cohort (DEC9)

- All 53 samples pass QC and are wild or wild (possible).
- No exclusion applies:
  - the reference specimen fPlaFle2 is not on the sheet;
  - no DNA quality concern, divergent or hybrid flag;
  - filtered F is at most 0.147;
  - every fish has 52 scorable partners;
  - there are no `separate` links.
- `unrelated.tsv` keeps all 53: 28 northern lineage, 2 admixed Varangerfjord, 12 Kattegat, 11 Iberian.
- Limits:
  - ENV1825's origin is undocumented.
  - The Portugal fish carry low-level foreign Iberian-lineage reads, so their mutual kinship is probably inflated
    but unactionable.

## Independent review

A Fable reviewer received the evidence and rules but not my answers. It reviewed four questions: ENV1825's type,
the Portugal DNA quality, PUL-22, and the Portugal coordinates.
- It agreed on ENV1825 (wild (possible), location empty), on the Portugal fish (pass with notes) and on PUL-22
  (pass with notes).
- It disagreed with my first reading on the Portugal coordinates (keep the place, leave the point blank). I
  adopted its reading (DEC6).
- On the Portugal fish it named pass with concern for POR-3, POR-9 and POR-4 as the adjacent call. I kept pass
  with notes and added the kinship caveat to the note.

## Sign-off

- **Date and reviewer:** 2026-12-21, v2-b40.
- **Baseline commit:** d429668.
- **Sources checked:**
  - P1 (publisher version via HELDA) and P2 (thesis, Table S1).
  - P3 with all supplements.
  - P4 (genome note).
  - ENA run reports and study XML (D1–D3), NCBI BioProject and BioSample records (D4, D5), assembly reports (D6, D7).
- **Remaining gaps:**
  - P1's OUP supplement (equivalent read in P2).
  - P5 full text (capture details of the Kattegat fish; not decision-relevant).
  - No specimen metadata for ENV1825 anywhere.
- **Independent check:** Fable on DEC2, DEC4, DEC6 and DEC7, recorded above. No further review is outstanding.
  DEC4 is the call a human may want to look at.
- **Counts:** sequenced 53; QC pass 53; passing wild 53 (52 wild, 1 wild (possible)); candidates 53; selected 53.
- **Open decisions:** none.
- **Validation:** 0 errors, 0 warnings.
- **Report:** generated and inspected (report.html and papers.md).
  - Counts trace 53 -> 53 at every step.
  - The map shows 42 samples (the 10 Portugal fish and ENV1825 lack coordinates).
  - The PCA (PC1-PC2) shows the three lineages with NES-1 and NES-2 between the northern and Kattegat clusters.
  - The relatedness and heterozygosity figures, decisions and sources (P5 listed as not obtained) display as intended.
- **Proposals:** two, in proposals.md.
