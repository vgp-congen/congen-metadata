# *Hyperoodon ampullatus* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

**16 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC3](#dec3) | Data type | Is the HiSeq X run of BKW0485 ordinary WGS or 10x linked reads? | settled |
| [DEC4](#dec4) | Data type | Does "pooled" in Hyam-2016-06-pooled (and its replicate SAMN26138173) mean DNA of several whales? | settled |
| [DEC12](#dec12) | Data type | Are the genotypes of the 10x linked-read sample BKW0485 usable for ordinary population genomics? | settled |
| [DEC5](#dec5) | QC or identity | Which sequences form the primary kinship and DNA-quality panel? | settled |
| [DEC14](#dec14) | QC or identity | Does the DNA-quality screen (damage, allele balance, heterozygosity) flag any other sample? | settled |
| [DEC2](#dec2) | Other | Where did the sequenced whales come from, and what is their biological provenance? | settled |
| [DEC6](#dec6) | Other | How should filtered KING and IBS0 be read in this cohort? | settled |
| [DEC7](#dec7) | Relatedness | Are Hyam-2016-06 and NBW-2016-06 the same whale, and which is kept? | settled |
| [DEC8](#dec8) | Relatedness | Are Ha14-01 (BKW1328) and Ha14-07 (BKW1334) the same whale, and which is kept? | settled |
| [DEC9](#dec9) | Relatedness | Are NBW-2019-B11 (BKW1313) and NBW-2019-B3 (BKW1305) the same whale, and which is kept? | settled |
| [DEC10](#dec10) | Relatedness | Are the Scotian Shelf whales BKW0480 and BKW0957 close relatives? | settled |
| [DEC11](#dec11) | Other | Are the genotypes of NBW-2017-2 (BKW0452) usable for ordinary population genomics? | settled |
| [DEC13](#dec13) | Other | Is NBW1908 (BKW0962) the animal the mapped assembly mHypAmp2 (SAMEA10839125) was built from? | settled |
| [DEC15](#dec15) | Other | Which biological populations should be proposed? | settled |
| [DEC16](#dec16) | Other | Does the default cohort need reviewed changes for family structure or coverage? | settled |
| [DEC1](#dec1) | Metadata | Which paper generated the 35 sheet runs of PRJNA809035? | settled |

## DEC3

**Is the HiSeq X run of BKW0485 ordinary WGS or 10x linked reads?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN26263697

WGS: 10x with the note 10x; the 10x reviewer exception applies to criterion 3 only (REV2 missingness flag not counted; REV1 PCA clause counted, below the bar)

**Rationale**  
ENA design description and P1 reference-genome methods both name 10x Genomics linked reads for this individual; single sheet run

**Evidence**  
D1 (SRX17675253 DESIGN_DESCRIPTION, run report); P1 2.1; reviews.json  
Policy 11, 32

## DEC4

**Does "pooled" in Hyam-2016-06-pooled (and its replicate SAMN26138173) mean DNA of several whales?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN26138166; SAMN26138173

No: pool_seq = no for both; "pooled" reads as merged sequencing of one whale (BKW0489)

**Rationale**  
Both records carry BKW0489; P1 lists Hyam-2016-06 as duplicate DUP4 of BKW0489 and describes merging re-sequenced reads of matched individuals; zero opposite homozygotes with SAMN26138173 on 14,658 sites and ordinary allele balance

**Evidence**  
biosamples.tsv; P1 Table S2, Appendix S1 (Merging sequence data); kinship/pairs_stats.tsv; kinship/samples_stats.tsv  
Policy 31

## DEC12

**Are the genotypes of the 10x linked-read sample BKW0485 usable for ordinary population genomics?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN26263697

Pass with concern: keep the QC pass, leave it out of the default cohort; check heterozygosity and PCA position after re-calling with linked-read barcodes trimmed, against the NovaSeq samples

**Rationale**  
Heterozygote ratio 1.27 and filtered F −0.148 against depth-matched NovaSeq peers; private heterozygotes mostly allele-imbalanced and transversion-rich; ALT reads at reference homozygotes doubled; genome-wide; IBS0 ordinary, so not mixed DNA; the only 10x library, so the protocol effect cannot be calibrated. Independent reviewer agreed (low confidence between concern and fail)

**Evidence**  
kinship/samples_stats.tsv; kinship/substitutions.tsv; kinship/chromosome_stats.tsv; kinship/qc_comparisons.tsv; investigations/dna_quality_checks.py; reviews.json  
Policy 23, 47, 11

## DEC5

**Which sequences form the primary kinship and DNA-quality panel?**

QC or identity · Settled by an agent · 2026-12-21 · Affects species

Autosomal panel of chromosomes 1-20 (OX457056.1-OX457075.1); X (OX457055.1) and the nine X-unlocalized scaffolds (CATKHW010000001.1-009.1) sex-linked; MT OX457076.1 organellar; 726 unplaced scaffolds whole panel only

**Rationale**  
XY mammal; female pseudo-haplotype assembly with 20 autosomes and X (genome note); roles from the NCBI sequence report; no recorded sexes to test X further

**Evidence**  
kinship/panel.json; D2; P2 (assembly description); reference_biosample.tsv; kinship/chromosome_stats.tsv  
Policy 25, 44

## DEC14

**Does the DNA-quality screen (damage, allele balance, heterozygosity) flag any other sample?**

QC or identity · Settled by an agent · 2026-12-21 · Affects species

No: every other sample with genotypes (32 NovaSeq samples, including the genome sample and the duplicate copies) passes without a DNA quality note; no damage signal in any sample (modern biopsies); Ha14-03 (SAMN26138189) has a mildly raised heterozygote ratio (1.13) at median depth 5 with ordinary IBS0 and is within the low-depth spread

**Rationale**  
Comparison against the full cohort, region groups and depth-matched groups for F, heterozygote ratio, allele-balance tails, private sites, Ti/Tv and C&gt;T private skew

**Evidence**  
kinship/qc_comparisons.tsv; kinship/samples_stats.tsv; kinship/substitutions.tsv; kinship/comparison_groups.tsv  
Policy 23, 47

## DEC2

**Where did the sequenced whales come from, and what is their biological provenance?**

Other · Settled by an agent · 2026-12-21 · Affects PRJNA809035

wild (basis paper) for all 35: skin biopsies of free-ranging whales at sea; place and coordinates from each BioSample (basis record), kept as recorded INSDC ocean names

**Rationale**  
P1: samples "collected from live wild animals" and the reference individual "collected by dart biopsy from a live animal"; BioSample lat_lon and geo_loc_name per animal

**Evidence**  
P1 2.1, 2.2, Table 1, Table S2; biosamples.tsv  
Policy 19, 9

## DEC6

**How should filtered KING and IBS0 be read in this cohort?**

Other · Settled by an agent · 2026-12-21 · Affects species

Unrelated pairs centre on KING −0.024 (99th percentile 0.054) with IBS0 0.023 and k0 about 1; the three documented replicate pairs read KING 0.46-0.48 with no opposite homozygotes on 6,367-17,040 sites; one Scotian Shelf pair reads second degree (KING 0.130, k0 0.47); no first-degree pair. SAMN26138184 depresses IBS0 with everyone and its pairs are unreadable; SAMN26138172 has no scorable partner. Weak regional structure (Scotian Shelf, Jan Mayen) and a slightly raised Scotian Shelf background do not create leads above 0.08

**Rationale**  
Full filtered distribution, documented duplicates as a positive control, dp6/dp10 and Tv sensitivity, per-sample IBS0 rows

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/whole/; kinship/known_pairs.tsv  
Policy 25, 34, 41

## DEC7

**Are Hyam-2016-06 and NBW-2016-06 the same whale, and which is kept?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN26138166; SAMN26138173

Same genome, records match (same BKW0489, position, documented replicate, P1 DUP4); keep SAMN26138173 (13.2× over 9.2×); SAMN26138166 fails as its duplicate

**Rationale**  
Records name the replicate; zero opposite homozygotes on 14,658 sites, KING 0.48, heterozygote concordance 0.97

**Evidence**  
biosamples.tsv; P1 Table S2; kinship/pairs_stats.tsv  
Policy 13, 22, 34

## DEC8

**Are Ha14-01 (BKW1328) and Ha14-07 (BKW1334) the same whale, and which is kept?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN26138188; SAMN26138192

Same genome, records match (the BioSample records the biological replicate and P1 lists DUP1; same position and year, two biopsy IDs); keep SAMN26138192 (11.2× over 7.4×, whereas P1 kept BKW1328); SAMN26138188 fails as its duplicate

**Rationale**  
Records name the replicate; zero opposite homozygotes on 6,367 sites, KING 0.457 (0.476 at DP≥10), heterozygote concordance 0.955

**Evidence**  
biosamples.tsv; P1 Table S2; kinship/pairs_stats.tsv  
Policy 13, 22, 34

## DEC9

**Are NBW-2019-B11 (BKW1313) and NBW-2019-B3 (BKW1305) the same whale, and which is kept?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN26138195; SAMN26138207

Same genome, records match (the BioSample records the biological replicate and P1 lists DUP3; two biopsy IDs and positions about 10 km apart in 2019); keep SAMN26138195 (15.6× over 11.8×); SAMN26138207 fails as its duplicate

**Rationale**  
Records name the replicate; zero opposite homozygotes on 17,040 sites, KING 0.479, heterozygote concordance 0.97

**Evidence**  
biosamples.tsv; P1 Table S2; kinship/pairs_stats.tsv  
Policy 13, 22, 34

## DEC10

**Are the Scotian Shelf whales BKW0480 and BKW0957 close relatives?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN26138174; SAMN26138208

more distant relative (likely second degree), cohort_effect record: both stay in the default cohort

**Rationale**  
KING 0.130 (0.104-0.136 across settings) against a duplicate-calibrated first-degree expectation near 0.23; k0 0.47; 189 opposite homozygotes on 17,163 sites

**Evidence**  
kinship/pairs_stats.tsv; kinship/kinship.html; [DEC6](#dec6)  
Policy 41, 25

## DEC11

**Are the genotypes of NBW-2017-2 (BKW0452) usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN26138184

Fail by judgement: widespread excess heterozygosity with allele-balance distortion; no cause named

**Rationale**  
Filtered F −0.605 and heterozygote ratio 1.76 against depth-matched peers; allele-balance shift 0.27 towards every partner; balanced heterozygotes 0.34; IBS0 depressed with every partner; excess on all 20 autosomes; low depth, structure and damage do not explain it. Independent reviewer agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/pairs_stats.tsv; kinship/chromosome_stats.tsv; kinship/qc_comparisons.tsv; kinship/substitutions.tsv; investigations/dna_quality_checks.py; calls.md DNA quality  
Policy 23, 47

## DEC13

**Is NBW1908 (BKW0962) the animal the mapped assembly mHypAmp2 (SAMEA10839125) was built from?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN26138209

Yes: note genome sample; never a default-cohort candidate (POLICY 38); keeps its own QC pass, type and record provenance

**Rationale**  
8 homozygous-ALT calls among 14,057 filtered calls (0.06%, every other sample 4-9%) and none or nearly none on every chromosome, with ordinary heterozygosity: only the pseudo-haplotype donor fits; a parent or sibling would show about half the cohort rate. Records compatible (Scotian Shelf 2019, about 7 km from the genome specimen point) but the link is undocumented. Independent reviewer agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; reference_biosample.tsv; P2 Methods; investigations/dna_quality_checks.py  
Policy 38, 51, 23

## DEC15

**Which biological populations should be proposed?**

Other · Settled by an agent · 2026-12-21 · Affects species

Three, following P1: Scotian Shelf (9), western North Atlantic (Labrador, Newfoundland, Canadian Arctic; 19) and Jan Mayen (7)

**Rationale**  
P1 PCA, sNMF and FST identify these three subgroups with isolation by distance; the report PCA separates the Scotian Shelf on PC1 and Jan Mayen on PC2

**Evidence**  
P1 3.3, Discussion; pca/pca.tsv; populations.tsv  
Policy 42

## DEC16

**Does the default cohort need reviewed changes for family structure or coverage?**

Other · Settled by an agent · 2026-12-21 · Affects species

No: the derived set of 28 (all candidates) stands; one second-degree tie ([DEC10](#dec10)) is recorded; no extended family is over-sampled; all five sampling regions are represented

**Rationale**  
No first-degree pairs among candidates; only one weaker tie; duplicates resolved to one representative each

**Evidence**  
unrelated.tsv; pairs.tsv; [DEC6](#dec6); [DEC10](#dec10)  
Policy 41, 14

## DEC1

**Which paper generated the 35 sheet runs of PRJNA809035?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA809035

de Greef et al. 2022 (P1) for all 35: the 34 NovaSeq resequencing runs and the 10x reference-genome run SRR21676923 (BKW0485); link data_availability; one bioprojects.tsv row

**Rationale**  
P1 data statement names PRJNA809035 for raw data and reference genome; every BioSample BKW ID is a P1 Table S2 row or the P1 reference individual

**Evidence**  
P1 Data Availability Statement, 2.1, 2.2, Table S2; D1; congen-metadata bioprojects.tsv; papers_notes.md  
Policy 2, 12
