# Calls: Tautogolabrus adspersus (cunner)

Fresh review under SPEC 0.2 by v2-b10, 2026-12-21. 150 sheet samples, all in PRJNA982083. Decisions are in
`decisions.tsv` (DEC1-DEC12); reading notes in `papers_notes.md`.

## Source paper (DEC1)

**Question.** Which paper generated the PRJNA982083 runs?

**Evidence.** The BioProject record links the authors' bioRxiv preprint (P2) and carries the published article's
title and abstract (P1, Nugent et al. 2023, Molecular Ecology). Crossref lists the same nine authors in the same
order for both. P2 describes the 2019 Atlantic Canada sampling, the 2012 Tuckerton larvae, and paired-end NovaSeq 6000
S4 sequencing at Genome Quebec. The sheet runs match: NovaSeq 6000 paired runs from Fisheries and Oceans Canada, the
authors' institution. BioSample names carry the P2 Table 1 site IDs, and per-site counts in the 808-run ENA project
equal Table 1 at 17 of 20 sites. ALD has 45, as the Table 1 legend says were sequenced. PLC (45 vs 43) and TUK (55
vs 54) have small surpluses, which may be fish P2 removed for small read files.

**Call.** `source_paper` P1, `link` bioproject_link. The BioProject links P1's study through its author version.
High confidence on the study.

**Gap.** P1 was not obtained: Wiley served a bot check, and the article is not in PMC. Its data statement and any
per-individual supplement are unread. A per-individual table would settle which two ALD fish P1 removed as
duplicates and what the site sub-codes mean.

## Sample type (DEC2)

All 150 fish are `wild` (paper).

- **Atlantic Canada fish:** caught by angling and traps at 19 sites in 2019.
- **Tuckerton fish:** caught as pelagic larvae in plankton sampling in 2012.

P2 calls all 805 analysed fish wild. It describes no hatchery, farmed or captive animals. Aquaculture appears only as
the study's motivation (cunner as cleaner fish in salmon farms) and as a funder, so no competing origin is credible.

## Provenance (DEC3, DEC4)

There are no locality fields in the BioSamples.

**Site assignment.** Each fish takes the P2 Table 1 site and site coordinates through the site code in its name
(`location_basis` paper). The points are site-level, and I checked each against its named place: all are coastal and
consistent.

**Sub-codes.** PICU, RKHM/RKHU, RODM/RODU and VALF/VALM are not explained in P2. In ENA the sub-code counts sum
exactly to the Table 1 count of the parent site (PIC 19, RKH 46, ROD 40, VAL 43). I therefore assign them to those
sites and keep the suffix unexplained.

**SAMN35437716 (judgement).** The name reads `TTUK2012-3-216-1`, and TTUK is no study code. I read it as a typing error
for TUK2012 (Tuckerton, NJ):

- its library (index UDP0146) sits in the same NS.1725.004 batch, between TUK2012 libraries UDP0144 and UDP0148;
- ENA holds 54 TUK2012 aliases plus this one, against 54 TUK fish in Table 1.

No other site is plausible: no other site was sampled in 2012 or sequenced in that batch. The point is flagged in
`attention`. Confidence: high. The fish fails QC regardless.

## Data type and pooling (DEC5)

All 150 samples are individual `WGS`, not pools:

- one fin-clip DNA extract per fish;
- one individually indexed run per BioSample (the TUK aliases show unique dual-index pairs);
- paired-end whole-genome libraries;
- no linked-read or mate-pair preparation described.

## Chromosome panel

`kinship/panel.json` uses `nuclear` mode, with the 24 numbered chromosomes as primary and the mitochondrion as
organellar.

- The assembly labels no sex chromosome.
- No source read documents the cunner sex-determination system.
- No sheet BioSample records sex.

So sex linkage is neither identified nor excluded. Any undetected sex-linked sequence sits in the panel. The whole
panel adds only a few hundred unplaced-scaffold sites, and its results match the primary panel. The GATK hard filters
alone remove 16.7% of sites (POLICY 55). The key results hold under the `site`, `gatkonly`, `raw` and `strict` settings:

- **The three DNA-quality failures** have F of -0.31 to -0.08 against a peer median near 0.08-0.10.
- **The highest KING among ordinary passing pairs** is 0.004 under `site`, 0.019 under `gatkonly` and 0.042 under
  `strict`.

## Kinship calibration (DEC6, DEC11)

**Pairs of passing fish.** Among Atlantic Canada fish that pass without a DNA quality concern (7875 pairs):

- filtered KING has median -0.017, 99th percentile 0.011 and maximum 0.028;
- IBS0 is never below 0.027, on at least 10,939 joint sites.

Nothing approaches the roughly 0.25 of first-degree or 0.125 of second-degree relatives, and no pair suggests a
duplicate. This fits a large marine population with a three-week pelagic larval stage.

**ARN2019_40 / ARN2019_44.** The top ordinary pair (SAMN35437320/SAMN35437324) was added to `pairs.tsv` and read as
unrelated or distant. Both fish carry the slightly raised heterozygosity of their site, which lifts sharing a little.
They are the top pair under every depth setting (0.028 filtered, 0.053 dp6, 0.040 dp10), far below second-degree
values.

**Whole-row shifts.**

- SAMN35437291 (ARN2019_14) has median KING 0.041 with all 131 scorable partners. It is therefore the highest-KING
  partner of almost every fish and produced 131 of the 168 leads.
- SAMN35437851 (RKHM2019_14) has median KING 0.030 and produced 10 leads.
- SAMN35437295, SAMN35438037 and SAMN35437859 show the same shift at smaller size.

These shifts come from the DNA problem described below, not from kinship. Excluding these fish, each passing fish's
highest partner is still at most 0.028, so the shifted rows mask no relative.

**TUK fish and ALD2019-28.** Their estimates rest on too few sites (DEC10, below).

**Not tested.** P2 removed two ALD fish as duplicates of each other but does not name them. No ALD pair on the sheet
is close (ALD pairs are ordinary), so at most one of the two can be on the sheet, and that cannot be checked.

**Genome individual (DEC11).** The genome individual (fTauAds1, male, Alderney Landing, 2019-08-12) shares site and
year with the ALD fish. No sheet fish shows its expected signature: the lowest filtered hom-ALT rate is 0.062 against a
median of 0.096. No record links one. So no `genome sample` note.

**Cohort.** No `separate` links. The default cohort loses no fish to kinship.

## DNA quality (DEC7, DEC8, DEC9)

### Comparison design

Comparison groups (`kinship/comparison_groups.tsv`) are:

- site, from the code in the name;
- P2 region;
- depth bands 7-10x, 10-13x, 13-16x and 16-25x, from pipeline mean depth.

Heterozygosity is mildly structured by region: SENL fish, ARN included, run about 3-5% above NSNB fish on
`het_ratio`. So I compared each fish with both depth-matched peers and its own site.

### Fail by judgement (DEC7)

**SAMN35437291 (ARN2019_14), SAMN35437851 (RKHM2019_14), SAMN35437295 (ARN2019_18).** All three pass the fixed
criteria.

- **Heterozygote excess.** Heterozygote ratio against peers on jointly called sites is 1.40, 1.20 and 1.15. The
  depth-band medians are 0.99-1.00, and no other fish exceeds 1.07. Filtered F is -0.23, -0.06 and -0.02, against
  depth-band medians of 0.11 and 0.10 and a band range of 0.05-0.16.
- **Allele balance.**
  - Both tails are raised. Low/high tail shares are 0.157/0.080, 0.104/0.069 and 0.075/0.048, against
    0.036/0.014 and 0.025/0.010 in the depth bands.
  - The DP≥15 histogram piles up at 10-15% and 80-90% ALT: 9.4% of ARN2019_14's hets fall in the 10-14% bin, against
    1-4% in clean fish.
- **Other-allele reads at homozygous calls.** These rise steadily with the cohort frequency of the other allele.
  `c_hom` is 0.018, 0.016 and 0.021, against about 0.0013 in peers, on 713, 868 and 1928 sites with other reads;
  clean fish are flat. This is the specific prediction of DNA from two cunner mixed in one library.
- **Sharing with every partner.** Median KING is 0.041, 0.030 and 0.009, against about -0.017; median IBS0 is lowered.
  The directed allele-balance shift is about equal across all partners (ARN2019_14: minimum 0.134, median 0.154), so
  no sheet fish is identified as a donor.
- **Breadth.** Heterozygote excess runs at 1.34-1.43x, 1.18-1.32x and 1.08-1.26x of peers on every one of the 24
  chromosomes, and allele-balance skew is raised on all of them. No region drives it.

**Alternatives checked.**

- **Damage:** Ti/Tv of all and of skewed heterozygotes is ordinary (1.08-1.13), and transversion-only F is unchanged.
- **Depth:** depth is ordinary (11.5x, 12.9x, 18.9x).
- **Mapping:** 98.7%, 95.2% and 99.7% mapped, with other fish mapping as low as 88%.
- **Divergent or hybrid ancestry:** this would give balanced heterozygotes and fewer, not more, shared alleles; private
  sites are ordinary (8-16).

The deviation persists under every filter setting.

**Call.** Material, genome-wide distortion: 15-40% spurious heterozygotes with distorted allele balance, which would
bias diversity, kinship and inbreeding estimates. So fail by judgement with `widespread allele-balance distortion with
excess heterozygosity`. Confidence: very high for ARN2019_14, high for the other two.

The evidence is consistent with mixed DNA from more than one cunner, but no laboratory record confirms it. So the
published reason names the abnormality, and `qc_evidence` gives the mixture reading.

**Adjacent outcome.** A concern would fit only if further checks could reasonably make the current genotypes usable.
The size and breadth of the excess leave no such route without special processing.

**Reviewers.** REV2 accepted, and REV1 rejected, the tool flag `qc:het_f<-0.1` on ARN2019_14 and RKHM2019_14. That is
one counted flag each, below the rule bar. ARN2019_18 was never flagged.

### Pass with concern (DEC8)

**SAMN35438037 (WHI2019_24, 8.6x) and SAMN35437859 (RKHM2019_21, 9.7x).** Both show the same pattern at about a fifth
of the size.

- **Depth band (7-10x).** Both are at the top for:
  - shift: 0.066 and 0.055, against 0.026;
  - median KING: 0.007 and 0.005, the two highest of 37 fish, against -0.019;
  - `c_hom`: 0.0047 and 0.0062, on only 178 and 252 sites, against 0.0011.
- **WHI2019_24 against its site.**
  - heterozygote ratio 1.047, against 0.979-0.988 for the other eight WHI fish;
  - median KING 10.7 MAD above the site median.
- **Breadth.** Skew is above the depth-peer 90th percentile on 15 and 16 of 24 chromosomes. No single region drives
  it.

F (0.086, 0.075) and heterozygote ratio (1.05) stay inside the depth band, so material genotype distortion is not
shown. Low-level mixture remains a credible risk for kinship and diversity work.

**Next check.** Measure read-level other-allele fractions at homozygous calls, and het balance at all depths, in the
BAMs. Stratify by cohort allele frequency and compare with depth-matched clean fish from the same site.

### DNA quality notes (DEC9)

- **SAMN35437451 (BVA2019-5).**
  - It has the highest allele-balance tails at 7-10x.
  - But other-allele reads at homozygous sites are modest (`c_hom` 0.0027, sixth highest of 37 at 7-10x but below the band's 90th percentile of 0.0036, on only 162 sites), median KING is -0.006,
    and F is 0.084.
  - So it gets a note, not a concern.
  - I initially leaned towards concern. The independent reviewer judged the corroboration too weak, and I agree after
    checking `c_hom`.
- **SAMN35437879 (RKHU2019_17).**
  - `c_hom` is 0.0095, fourth highest in the cohort, on 1368 well-supported sites.
  - Genotypes are ordinary: heterozygote ratio 1.03, F 0.074, ordinary tails, and no chromosome stands out.
  - The reviewer added it, and I agree.

**Passing without a note.** SAMN35437320 and SAMN35437324 (ARN2019_40 and ARN2019_44) have heterozygote ratios near
1.07. That matches the ARN site baseline (median 1.048) and comes without allele-balance excess, so they pass.

### Independent review

A separate reviewer was given the rules and the tables, not my answer. Its calls:

- the same three failures, with the same reason wording, and the same view that mixture belongs in the evidence, not
  the published reason;
- the same two concerns;
- notes for BVA2019-5 and RKHU2019_17;
- passes for ARN2019_40 and ARN2019_44.

It noted that KING among the affected fish reaches 0.15 (ARN2019_14 with RKHM2019_14), 0.125 and 0.107. It reads
these as artefacts of excess heterozygotes on both sides, not kinship, and I agree. There are no remaining
disagreements.

## Tuckerton larvae and ALD2019-28 (DEC10)

**Tuckerton larvae.** All 17 fish fail the fixed criteria: depth 1.0-2.0x, F_MISS above 0.90 and mapping below 50%,
with both reviewers concurring. They are SAMN35437671 (TUK2012-1-512-2), SAMN35437676 (TUK2012-2-412-6), SAMN35437677 (TUK2012-2-58-82), SAMN35437680 (TUK2012-2-812-2), SAMN35437682 (TUK2012-2-1011-2), SAMN35437683 (TUK2012-2-1128-1), SAMN35437689 (TUK2012-2-1710-3), SAMN35437690 (TUK2012-2-1811-9), SAMN35437693 (TUK2012-2-218-34), SAMN35437697 (TUK2012-2-2511-6), SAMN35437707 (TUK2012-2-3518-6), SAMN35437708 (TUK2012-2-3611-6), SAMN35437711 (TUK2012-2-395-89), SAMN35437712 (TUK2012-2-4017-0), SAMN35437714 (TUK2012-2-4212-1), SAMN35437716 (TTUK2012-3-216-1), SAMN35437718 (TUK2012-3-414-3).

**Mapping observation.** ENA lists 11-23 Gb of raw sequence per fish, more than the Canadian median of 8.8 Gb. Yet the
pipeline maps only 31-40% of reads and covers only 65-113 Mb of the 0.72 Gb assembly. P2 attributes its own low TUK
depth (2.4x) to small, older larval samples. Mapped reads concentrated on about a tenth of the genome could also fit
DNA from a more divergent source, but no source identifies another taxon. This is recorded in `attention` without a
diagnosis, and no other-species call is made (POLICY 27). It changes nothing, because the fish fail regardless.

**Kinship.** The TUK fish have 0-537 filtered calls.

- Nine have no partner with finite filtered KING.
- The other eight share at most 72 jointly called sites with another TUK fish. There, every pair shows KING 0.31-0.47
  with IBS0 near 0: a batch-wide pattern, not a relationship or identity signal.
- Against Atlantic Canada fish, KING estimates are meaningless: median -74, from near-zero heterozygote counts at 1-2x.

So all 17 get `flag: insufficient kinship information`, and their pairs are `uncertain` (basis judgement, cohort
effect none, outcome not needed).

**ALD2019-28 (SAMN35437261).** It fails on depth (2.84x) and has only 1062 filtered calls, with 178-1049 joint sites
per partner. It also gets the flag, and its two lead pairs are uncertain.

**TUK pairs read by judgement:** SAMN35437677/SAMN35437680, SAMN35437677/SAMN35437682, SAMN35437677/SAMN35437690, SAMN35437677/SAMN35437708, SAMN35437677/SAMN35437711, SAMN35437677/SAMN35437714, SAMN35437677/SAMN35437718, SAMN35437680/SAMN35437682, SAMN35437680/SAMN35437690, SAMN35437680/SAMN35437708, SAMN35437680/SAMN35437711, SAMN35437680/SAMN35437714, SAMN35437682/SAMN35437690, SAMN35437682/SAMN35437708, SAMN35437682/SAMN35437711, SAMN35437682/SAMN35437714, SAMN35437682/SAMN35437718, SAMN35437690/SAMN35437708, SAMN35437690/SAMN35437714, SAMN35437690/SAMN35437718, SAMN35437708/SAMN35437711, SAMN35437708/SAMN35437714, SAMN35437708/SAMN35437718, SAMN35437711/SAMN35437714, SAMN35437711/SAMN35437718.

## Pairs among fish with the mixture pattern

The pairs SAMN35437291/SAMN35437295, SAMN35437291/SAMN35437851, SAMN35437291/SAMN35437859 and
SAMN35437291/SAMN35438037 are `uncertain` (basis judgement, leaning unrelated, cohort effect none, outcome not needed).
In each, both members carry excess unbalanced heterozygotes that raise sharing with every partner, so KING
(0.07-0.15) does not indicate a relationship or identify a donor.

All other leads involving SAMN35437291 or SAMN35437851 are `unrelated or distant`, because the partner's own row is
ordinary.

## PCA observation: GBA2019_9

SAMN35437623 (GBA2019_9, 7.3x) alone defines report PC2 (score -0.61). PC2 explains 0.91%, barely above PC3 and PC4
(0.90% and 0.89%). The fish is also extreme on pipeline PCs 3-5.

Its other measures are ordinary for its depth:

- heterozygosity, hom-ALT and missingness on every chromosome;
- heterozygote ratio 1.03 and F 0.114;
- no other-allele excess at homozygous calls.

The low allele-balance tail is mildly raised, as in other shallow fish. A PCA position alone is no QC evidence, so it
passes without a note. The observation is in `attention` for anyone running PCA.

## Default cohort

The cohort is the 126 passing wild fish, after removing:

- the 22 QC failures: 17 TUK, ALD2019-28, BTN2019_43 and the three judgement failures;
- the two DNA quality concerns.

No haploid-like fish (filtered F ≥ 0.90) and no genome sample are present, and there are no kinship exclusions, so all
126 candidates are selected.

**Coverage.** All 17 sheet sites (counting sub-coded sites once) and all four P2 regions: NSNB 35, NWNL 26, NENL 39 and SENL 26
fitted in the PCA. Coverage per site is uneven (2-12 fish), as on the sheet. Tuckerton is unrepresented because all
its fish fail.

## Populations (DEC12)

POLICY 42 asks for the broadest defensible populations. I assign two.

**Atlantic Canada (133 fish).** P2 found four regional k-means clusters, but:

- genome-wide differentiation among them is low (mean FST 3.2e-3; PC1 0.64%);
- it is concentrated in a few adaptive regions;
- individuals cross cluster boundaries at nine sites;
- the species has a pelagic larval stage;
- nothing suggests independent demographic histories.

The report PCA here recovers the same order along PC1 (1.3%), with NWNL and NENL overlapping. I keep the four
clusters as internal structure. The collection groups in `groups.tsv` use them, so the PCA and map show them.

**New Jersey (Tuckerton, 17 fish).** P2 published them as a separate, highly divergent group. Here their calls are too
sparse to test.

**Alternative.** The four published regional clusters could instead be used as populations. That would split
connected, weakly differentiated groups along a gradient. Membership by site would also misassign some fish (P2
Table S2). This choice affects no QC or cohort decision.

## Figures

- **Map:** sites, coloured by collection group.
- **PCA (1-2, 1-3):** coloured by group, to show the regional gradient on PC1 and the single-fish PC2.
- **Heterozygosity (filtered):** shows the three failures and two concerns.
- **QC plot:** shows the Tuckerton depth and missingness failures.

There is no relatedness plot, because no relatives are left out.

## Sign-off

- **Review.** 2026-12-21, v2-b10. Fresh review from baseline commit `d429668`, under rulings up to POLICY 55.
- **Sources checked.**
  - Records: the NCBI BioProject record (ExternalLink) and the ENA run report for PRJNA982083 (808 runs).
  - Searches: Europe PMC full-text searches for the BioProject, SRA study, a run and a BioSample (0 hits each), and
    two subject searches.
  - Paper metadata: Crossref and OpenAlex for the published article, and PMC idconv.
  - Read in full: the bioRxiv preprint P2, its Table 1 image and Supplementary File 1 (Tables S1-S2), and the NCBI
    sequence report of GCA_020745685.1.
- **Gaps.**
  - The published article P1 is not obtained: Wiley served a bot check, and it is not in PMC. It is listed for a person.
  - No per-individual table exists in the preprint, so individual rows were not checked against sequencing volume.
  - The site sub-codes (M/U, F/U suffixes) are unexplained.
  - The two ALD fish P1 removed as duplicates are unnamed.
  - The ENA library construction protocol request failed; it is not needed, since the methods settle WGS.
- **Helpers.** A Sonnet helper did the source search and downloads under the same boundaries.
- **Independent check.** A separate reviewer reviewed DNA quality (DEC7-DEC9) from the rules and tables, without my
  answer. It agreed on the three failures, the two concerns and the passes. It added RKHU2019_17 as a note and moved
  BVA2019-5 from my provisional concern to a note; I accepted both. No disagreement remains.
- **GenomeArk follow-up.** None was made. The concern's next check (read-level allele fractions in the BAMs) is left
  for a user.
- **Counts.** Sequenced 150; QC pass 128; passing wild 128; candidates 126; selected 126.
- **Open decisions.** None.
- **Validation.** `validate.py`: 0 errors, 0 warnings.
- **Report.** Generated and inspected as extracted text. No browser was used, per the run boundaries. I checked:
  - collection rows: 39, 26, 35, 26 and 0 usable, summing to 126;
  - decisions;
  - QC failure groups;
  - flags;
  - figure captions and legends;
  - population counts;
  - notes for reanalysis;
  - per-sample evidence for ARN2019_14, WHI2019_24 and the TTUK fish;
  - `papers.md`.
- **Material warnings.** None from validation. The 17 Tuckerton fish map only 31-40% of reads (unexplained, recorded
  in `attention`), and GBA2019_9 alone defines PC2.
