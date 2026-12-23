# Judgement calls: Arvicola amphibius (European water vole)

Fresh review under SPEC 0.2 by v2-b51, 2026-12-21. There are 29 sheet samples:

- 14 animals each submitted twice: the PRJEB86998 CRAM copies SAMEA117818188-SAMEA117818201 and the PRJEB94947
  FASTQ copies SAMEA118840307-SAMEA118840320;
- the genome individual mArvAmp1 (SAMEA994740, PRJEB22206).

Ten animals were wild-caught near Aberdeen, Scotland. Four were held in English captive facilities. Labels below are
the BioSample titles (AV18xx, WW_M, WW_F, DG_IOG, DG_Ash).

## Sources

- PRJEB22206: the genome note P1 (`data_availability` through the 10x experiment ranges in Table 1; DEC12).
- PRJEB86998 and PRJEB94947: no paper found, after the earlier searches and a second round on 2026-12-21
  (`bioprojects.tsv:searched`). Everything about these animals comes from the BioSample records, the project text
  and the ENA reports (D3-D5).
- P2 (Kirkland & Farré 2021) is context only. It covers the Wildwood Trust captive programme and the published
  Scottish versus English/Welsh lineages, and includes none of our animals.

## Duplicates: the two submissions are the same sequencing data (DEC2, restated as DEC16)

DEC16 restates DEC2 to name all 28 samples explicitly in `affects`. The call is unchanged.

Question: are the 14 same-label BioSamples of PRJEB86998 and PRJEB94947 the same animals?

Record evidence:

- Each pair has the same title (e.g. "AV1849" in both).
- The PRJEB94947 FASTQ names carry the same sample number as the PRJEB86998 CRAMs (`Sample_2-AV1849.cram` and
  `2-AV1849_CCGATAGTAG-GAGTTGCATA_L003_R1_001.fastq.gz`, D4). All FASTQ come from lane 3.
- The CRAMs hold 0.3-0.65% fewer reads and 4-6% fewer bases, as a trimmed copy would (D3; table in
  `papers_notes.md`).
- No field of the two records conflicts. One record has sex and region, the other the collection site.

Genetic evidence: every pair has filtered KING 0.4993-0.4999, 0-1 opposite homozygotes in 74,000-79,000 joint sites,
and discordance of at most 0.0007. The highest pair between different labels is 0.2118. Both reviewers accepted the
tool's duplicate proposals for all 14 PRJEB94947 copies.

Call: same genome, `records = match`, high confidence.

- These are not independent resequencing. The second copy adds no calls, and the two copies cannot check each
  other's label.
- The PRJEB86998 copy has the higher mean depth and lower F_MISS in every pair, so it is kept (SPEC 7.4). The
  PRJEB94947 copies fail as duplicates.
- The origin text exists only on the PRJEB94947 records. It is reused for the kept copies, with attribution.

Pairs (kept copy first):

| label | kept copy | duplicate |
|---|---|---|
| WW_M | SAMEA117818188 | SAMEA118840313 |
| AV1849 | SAMEA117818189 | SAMEA118840307 |
| AV1853 | SAMEA117818190 | SAMEA118840312 |
| AV1846 | SAMEA117818191 | SAMEA118840320 |
| AV1852 | SAMEA117818192 | SAMEA118840317 |
| AV1838 | SAMEA117818193 | SAMEA118840314 |
| AV1830 | SAMEA117818194 | SAMEA118840316 |
| AV1845 | SAMEA117818195 | SAMEA118840315 |
| AV1822 | SAMEA117818196 | SAMEA118840308 |
| WW_F | SAMEA117818197 | SAMEA118840311 |
| DG_IOG | SAMEA117818198 | SAMEA118840318 |
| AV1848 | SAMEA117818199 | SAMEA118840319 |
| AV1844 | SAMEA117818200 | SAMEA118840309 |
| DG_Ash | SAMEA117818201 | SAMEA118840310 |

The independent reviewer agreed on every point.

## Data type of the genome individual (DEC3)

Question: are SAMEA994740's three sheet runs 10x linked reads, and does the sample fail QC by rule?

- P1 Table 1 lists the reference raw data as "10X Genomics Illumina ERX3163119-ERX3163121, ERX3341539-ERX3341546".
- The sheet runs are ERR3133889 (ERX3163120), ERR3316031 (ERX3341541) and ERR3316035 (ERX3341545), all inside those
  ranges (D1).
- ENA gives "Chromium genome" for the last two (45.0 Gb).
- For ERX3163120 (23.5 Gb, a different library name, NT1249621K), ENA gives only "Pre-quality controlled", which is
  evidence neither way.

The paper covers all three runs, so this is `WGS: 10x` by `paper`, not a mixed-library case.

Consequence for QC:

- REV2's manual fail ("high missingness with respect to depth") and the accepted het_f flag proposals of REV1 and
  REV2 are reasons about missingness and heterozygosity on 10x data. They are not counted.
- Criterion 3 is therefore not met, and the sample passes by rule.
- The uncounted proposals are listed in `qc_evidence`. REV2's observation is kept as a reviewer flag note.

Contrary point: if ERR3133889 were ordinary WGS, the sample would be mixed (10x about two thirds of bases). It would
then default to `WGS` and fail by rule (one fail plus one flag). I follow the paper's explicit listing. The
independent reviewer made the same call, with moderate-high confidence.

## Panel and sex (DEC11)

The panel uses the 17 autosomes of P1 Table 2, with the exact VCF IDs (including the `.2` versions). X (LR862387.1)
is kept separate, and the assembly has no Y. Unplaced CAJEUG02 scaffolds stay unassigned. kinship.py reported no
missing panel IDs.

X behaves as sex-linked. Median called depth on X, relative to the primary panel, splits into two clusters
(`chromosome_stats.tsv`):

| group | relative X depth |
|---|---|
| Recorded males WW_M, DG_IOG, DG_Ash | 0.48-0.50 |
| Recorded female WW_F | 1.00 |
| Aberdeen AV1853, AV1846, AV1852 (look female) | 0.875-0.913 |
| The other seven Aberdeen animals (look male) | 0.44-0.50 |

The Aberdeen records give sex "Unknown". Males still carry X heterozygous calls (rate 0.12-0.15), about 80% of them
outside 35-64% alt fraction. That fits a hemizygous X with mismapped reads and no Y target. These genotype sexes are
not written to `sex.tsv`.

The reference specimen's sex conflicts between sources:

- P1 calls it male three times ("a single male", Table 1 "Male; blood sample", Methods "a live male").
- Its BioSample says `sex=female`.
- Its X depth is 0.93 of its autosomal depth, and its X heterozygotes have a female-like alt fraction (0.42).

The genotypes support the BioSample. `panel.json` records `female`, and the conflict is flagged in the sample's
`attention`. This affects no decision, because X is outside the primary panel. The independent reviewer read the
same.

## DNA quality

Every cohort member passes the numerical criteria: depth 17.9-27.8x, F_MISS 0.028-0.056, and 0.16 for the 10x genome
individual. No reviewer QC call counts.

Comparison groups (`kinship/comparison_groups.tsv`):

- Aberdeen wild-caught (20 copies);
- England captive stocks (9);
- Wildwood captive breeding (WW_M, WW_F and the genome individual).

Two cohort-wide caveats:

- Pipeline and filtered F are high for the Aberdeen animals (filtered 0.43-0.56). Allele frequencies are pooled with
  the deeply divergent English animals.
- The duplicate design hides private-site statistics. Every animal except the genome individual has a copy of itself
  in the cohort, so `private_sites` is 23-51 for them and 2,554 for SAMEA994740. These counts are not a quality
  signal here.

Within Aberdeen, heterozygosity, allele balance, homozygote purity and substitution spectra are tight, with the one
exception below.

### AV1853 (SAMEA117818190; same reads as SAMEA118840312): pass with concern (DEC14)

Observation: within the Aberdeen group, AV1853 departs on several measures (`qc_comparisons.py --sample`):

| measure | AV1853 | Aberdeen median | scaled MADs |
|---|---|---|---|
| c_hom | 0.0071 | 0.0016 | about 23 |
| hom_mixed | 0.0013 | 0.0006 | 9 |
| vis_homref | 0.0098 | 0.0058 | 4 |
| ab_shift (highest in Aberdeen) | 0.044 | — | 3.7 |
| ab_high_tail | 0.0247 | 0.0133 | 3 |

AV1853 also has the highest filtered heterozygosity in Aberdeen (0.143 against 0.111-0.134) and the lowest filtered F
(0.435). In `hom_bins.tsv` the other-read fraction rises to 0.003-0.005 in frequency bins 5-15, against
0.0008-0.0013 in peers. Bins 3-6 have 230-285 sites with other reads each, against about 90-100 in peers.

Predictions and checks:

1. **Regional or genome-wide?** A local artefact predicts a few chromosomes. Instead, on every primary chromosome
   2.4-3.65% of AV1853's homozygous calls at DP ≥ 10 carry an other-allele read. Four peers range 0.8-2.5% per
   chromosome, 1.3-2.0% overall. The signal is genome-wide.
2. **Where do the stray alleles come from?** This was tested with `investigations/av1853_english_alleles.py`.
   - At homozygous sites whose missing allele occurs only in the English animals, AV1853 has other-allele reads at
     2.53% of sites and 1.34 per mille of reads. The nine other Aberdeen animals have 0.58-1.00% and 0.36-0.46.
   - At sites whose allele occurs only in other Aberdeen animals, AV1853 is ordinary (3.17%, 2.16 per mille).
   - Generic error or DNA damage would not predict this asymmetry, and err_hom, Ti/Tv and C>T skew are ordinary.
3. **Real English ancestry?** Ancestry would add balanced heterozygotes at English-only alleles. Those are ordinary
   (about 326, against 307-412 in non-family peers). The excess lies in allele-imbalanced heterozygotes: 34.8% of
   686, about 240, against about 65-95 in peers.
4. **Index hopping on the shared lane?** Hopping would shift all 14 libraries on L003, which carry unique dual
   indexes. Only AV1853 is shifted.
5. **Corroboration from the duplicate?** None is possible. The PRJEB94947 copy is the same reads.

Call: pass with concern. The flag reads: "flag: DNA quality concern (low-level reads carrying alleles otherwise seen
only in the English animals). Check a contamination estimate from the BAM, or recompute heterozygosity and F without
allele-imbalanced heterozygotes".

- **Why not a note?** The stray alleles come from the other population in this dataset. The bias therefore falls on
  structure, admixture and rare-allele sharing, and AV1853's heterozygosity is at the top of its group. A
  read-level contamination estimate (SPEC 3.1) could settle use. If heterozygosity and F return to the peer range
  without imbalanced heterozygotes, the concern should become a note.
- **Why not a failure?** The identifiable excess is small, roughly 1-2% of heterozygotes. Standard allele-balance
  filters remove most of it. Median KING (-0.054), depth (23.3x) and F_MISS (0.041) are ordinary.
- **Wording.** I do not write "mixed DNA". The evidence shows foreign reads, not whether DNA or reads were mixed.

The independent reviewer reached the same call, confidence and wording. It also gave the strongest contrary point: a
note with the sample kept would be defensible, because the 0.2-0.8 balance filter already removes most of the
excess. The effect is to leave AV1853 out of the default cohort and the PCA fit.

### SAMEA994740 (genome individual): pass with notes (DEC10)

Observation: filtered F is -0.41 (Wildwood peers -0.06 to 0.00) and F_MISS 0.16. Median genotype depth is 14 at a
21.5x mean, and the filtered call rate is 0.65.

Test: if the low F came from spurious heterozygotes, its heterozygote count would exceed its colony mates'. It does
not. It has about 24,850 raw heterozygous calls of 79,466, against 23,380 of 93,648 for WW_M and 24,610 of 93,613 for
WW_F (`filters.md`). The roughly 14,000 missing calls are homozygous sites. Their absence inflates the
heterozygosity *rate*.

Other measures are ordinary:

- ab_mid_def 0.058, the lowest deficit in the cohort;
- hom_mixed 0.0006, c_hom about 0;
- heterozygote Ti/Tv 2.15;
- allele-balance tails in the Wildwood range.

The pattern is uniform over all 17 autosomes: raw het rate 0.29-0.34 and missingness 0.15-0.18 on each. The sample
has 34 homozygous-ALT filtered calls, as expected for the animal the assembly was built from.

Call: pass, with a DNA quality note to compare heterozygosity within protocol. It is never a cohort candidate, being
the genome sample. Contrary point: there is no second 10x library in the cohort to calibrate the protocol effect.
The independent reviewer reached the same call and explanation.

## Sample type and provenance

### Aberdeen animals: wild (DEC4)

Each PRJEB94947 record says "Wild caught, Aberdeen Scotland". The PRJEB86998 record of the same animal says
"Scotland".

Call: `wild` by record, location `United Kingdom: Scotland, Aberdeen`, no coordinates. This applies to both copies of
AV1822, AV1830, AV1838, AV1844, AV1845, AV1846, AV1848, AV1849, AV1852 and AV1853.

### Wildwood animals and the genome individual: captive (possible) (DEC5)

Samples: SAMEA117818188 and SAMEA118840313 (WW_M), SAMEA117818197 and SAMEA118840311 (WW_F), SAMEA994740
(mArvAmp1).

Question: were these animals born in captivity?

Evidence:

- WW_M and WW_F: "Captive - Wildwood captive breeding facility, Kent, England".
- mArvAmp1: P1 says "part of the captive breeding population of Wildwood Trust".
- No birthplace is recorded for any of them.
- P2 says Wildwood "offers mitigation services, a captive breeding program, and reintroductions", and that its
  captive voles "were obtained or bred with water voles from the East of England".
- The Wildwood web page the helper read (not archived) describes housing voles from developments and breeding them
  "for longer stays".

So the facility takes wild-born voles into its colony, and a sampled animal could be one of them.

Call: `captive (possible)`, judgement, with notes `captive breeding programme` and `origin unknown: may be wild-born
or captive-bred`. Captive birth is favoured because the animals were sampled from a breeding population. There is no
provenance: only the facility is known, and P1's coordinates (51.33181, 1.11443) are the facility.

Disagreement: the independent reviewer read `captive` (record/paper) under POLICY 49, on the ground that nothing ties
wild intake to these individuals. I keep `(possible)` because the sources document wild intake into this colony,
which makes the alternative concrete rather than hypothetical. Either way, none of these animals is a default-cohort
candidate, so the type cannot change the counts.

### Coombeshead animals DG_Ash and DG_IOG: captive (possible), open (DEC6)

Samples: SAMEA117818201 and SAMEA118840310 (DG_Ash), SAMEA117818198 and SAMEA118840318 (DG_IOG).

Evidence:

- The PRJEB94947 records say "Captive – Coombeshead Rewilding, Devon, England, originally from Ashford, Kent" and
  "... originally from Isle of Grain, Kent".
- The PRJEB86998 records say England, and male.
- The same submitter wrote "Wild caught" for the Aberdeen animals. Here, though, "Captive" describes where the animal
  was sampled, so the contrast does not settle where it was born.

Two readings fit, and nothing found documents either:

1. The animal was rescued from the wild at that place and held at Coombeshead.
2. It was bred at Coombeshead from stock taken from that place.

Genetics cannot set type, but they do not contradict a separately founded line. DG_Ash is distant from all other
English animals (filtered KING -0.60 to -0.65) and less heterozygous (filtered F 0.30), as a small founded line would
be.

Call: `captive (possible)`, judgement, with notes `captive facility` and `origin unknown: may be wild-born or
captive-bred`, low-moderate confidence. Provenance is the same under both readings: `United Kingdom: England, Kent,
Ashford` and `United Kingdom: England, Kent, Isle of Grain`, basis record, no coordinates. `location_notes` explains
the Coombeshead holding.

This stays open because the submitters (Liverpool / NEOF) or Coombeshead could say which history is true, and the
answer matters. If wild-caught, DG_Ash and DG_IOG would be the only wild-origin English animals and would enter the
candidate pool. They are not close relatives of each other. The independent reviewer agreed with the interim call.

## Kinship calibration (DEC1)

Inputs: `kinship.html`, `pairs_stats.tsv` and `samples_stats.tsv` in both panels, plus a background run with allele
frequencies from the ten Aberdeen animals only (one copy each: `kinship.py --background`, membership
SAMEA117818189-196, 199, 200).

- **Two groups.** Between Aberdeen and English animals, filtered KING is -1.5 to -2.3 and IBS0 0.17-0.26. This is
  the Scottish/English split described in P2.
- **Within Aberdeen** (45 pairs, Aberdeen frequencies): median KING -0.031, IBS0 0.0245, k0 1.05. The interquartile
  ranges are KING -0.099 to 0.031 and IBS0 0.0185 to 0.029. AV1822 is the most differentiated animal: KING -0.11 to
  -0.20 with most others, and the most private homozygous sites (200, against 9-75).
- **Within England** there is no usable calibration: five genomes from at least three stocks. DG_Ash is -0.48 to
  -0.65 to the rest.
- **Genome individual.** Its KING-robust is raised by its near-absence of homozygous-ALT calls: WW_M-mArvAmp1 is
  -0.0035, against WW_M-WW_F -0.0459.
- **Stability.** Ranks and values are stable at dp6_gq20, dp10_gq20 and on transversions for every pair discussed
  below. No whole row is shifted. The duplicates stand apart at 0.4993-0.4999. The primary and whole panels agree on
  every lead.

## Relatives

### AV1845, AV1846 and AV1848: close relatives (DEC7)

Pairs (kept copies): SAMEA117818195-SAMEA117818199 (AV1845-AV1848), SAMEA117818191-SAMEA117818195 (AV1846-AV1845),
SAMEA117818191-SAMEA117818199 (AV1846-AV1848).

| pair | filtered KING | IBS0 (opposite) | k0, Aberdeen freq. | hetconc |
|---|---|---|---|---|
| AV1845-AV1848 | 0.2118 | 0.0056 (433) | 0.24 | 0.517 |
| AV1846-AV1845 | 0.1773 | 0.0080 (587) | 0.34 | 0.548 |
| AV1846-AV1848 | 0.1626 | 0.0090 (664) | 0.39 | 0.538 |
| AV1849-AV1844, for comparison | 0.1371 | 0.0102 (755) | 0.44 | 0.445 |
| AV1838-AV1848, for comparison | 0.1141 | 0.0121 (908) | 0.52 | 0.469 |

Expected k0 is 0.25 for full siblings, 0.5 for second-degree relatives and about 0 for parent and offspring.

- None of the three pairs is parent-offspring. They have hundreds of opposite homozygotes, against about 1,800 for
  unrelated pairs.
- AV1845-AV1848 fits full siblings on every measure.
- The two AV1846 pairs sit between first and second degree on KING and k0.

Three points favour first degree for the AV1846 pairs:

1. **Heterozygote sharing.** Their concordance (0.548, 0.538) matches or exceeds the full-sibling pair's. It is well
   above the second-degree pairs (0.412-0.469) and above AV1846's and AV1845's baselines with unrelated partners
   (about 0.38-0.39). Shared heterozygotes need both haplotypes shared, which second-degree relatives lack.
2. **Per chromosome** (`investigations/aberdeen_family_by_chromosome.py`). All three pairs have a chromosome where
   both haplotypes look shared (LR862393.1, KING 0.46-0.49), alongside background-like chromosomes (IBS0
   0.02-0.03), as siblings do. The second-degree comparison pairs have no such chromosome (maximum 0.30-0.33).
3. **Pedigree consistency.** AV1846 relates to AV1845 and AV1848 alike, as a third sibling would. If AV1845 and AV1848
   are full siblings, AV1846 cannot be a full sibling of one and a half-sibling of the other.

Contrary points: genome-wide KING of 0.16-0.18 overlaps the upper second-degree range. AV1846 is the shallowest of
the three (18.2x), though its depth-filtered values do not move.

Call: `close relative`, `separate`, for all three pairs. AV1845-AV1848 has high confidence and the AV1846 pairs
moderate. This is probably one sibship. Both reviewers accepted the tool's relative proposal on AV1845, and the
independent reviewer agreed with all three calls. The cohort keeps one of the three.

### Weaker Aberdeen ties (DEC8, superseded by DEC15)

DEC15 restates DEC8 with the selected count after DEC14; the reasoning is unchanged.

Recorded as `more distant relative` (`record`):

| pair | samples | KING | k0 |
|---|---|---|---|
| AV1849-AV1844 | SAMEA117818189-SAMEA117818200 | 0.1371 | 0.44 |
| AV1838-AV1848 | SAMEA117818193-SAMEA117818199 | 0.1141 | 0.52 |
| AV1838-AV1845 | SAMEA117818193-SAMEA117818195 | 0.0946 | 0.60 |
| AV1838-AV1844 | SAMEA117818193-SAMEA117818200 | 0.0937 | 0.48 |
| AV1846-AV1838 | SAMEA117818191-SAMEA117818193 | 0.0923 | 0.54 |

Recorded as `uncertain`, leaning weaker (`record`):

| pair | samples | KING | k0 |
|---|---|---|---|
| AV1845-AV1844 | SAMEA117818195-SAMEA117818200 | 0.0655 | 0.69 |
| AV1848-AV1844 | SAMEA117818199-SAMEA117818200 | 0.0587 | 0.72 |

Six of the ten Aberdeen animals belong to this extended family. Once one sibling is kept, the rest is a chain of
second-degree ties: the kept sibling with AV1838, AV1838 with AV1844, and AV1844 with AV1849. That is not one heavily
over-sampled sibship. Elevated background kinship in one sampled population is not enough to thin it (POLICY 41), so
there are no further exclusions. Users who want animals unrelated at second degree can prune with these records. The
independent reviewer agreed.

### WW_F and the genome individual: uncertain, record (DEC9)

Pair SAMEA118840311-SAMEA994740 (WW_F's FASTQ copy; the link carries to SAMEA117818197): KING 0.1737, IBS0 0.0147,
765 opposite homozygotes, so not parent and offspring.

I first leaned first-degree on the raw numbers. The independent reviewer pointed out two problems with that:

- the genome individual's lack of homozygous-ALT calls raises its KING against everyone;
- no chromosome shows the bilineal sharing seen in the Aberdeen siblings.

With no English calibration, I record the pair as `uncertain`, leaning second-degree, `record`, low confidence.
Neither animal is a cohort candidate.

## Default cohort

There are no wild candidates outside Aberdeen, and nine of the ten Aberdeen animals (kept copies) are candidates.
AV1853 is left out for its DNA quality concern (DEC14). The sibship AV1845/AV1846/AV1848 is pruned to AV1848, the
deepest, so AV1845 and AV1846 drop out as close relatives.

Selected (7): AV1822, AV1830, AV1838, AV1844, AV1848, AV1849, AV1852.

Limitations:

- The set is pruned for close relatives only. AV1848, AV1838, AV1844 and AV1849 remain linked by second-degree ties.
- All selected animals come from one sampled population near Aberdeen.
- No wild English water vole is represented. DEC6 could add two.

## PCA

The report PCA fits 12 animals on the primary panel (64,978 sites); AV1845 and AV1846 are projected.

- PC1 (46%) separates Aberdeen from England.
- PC2 (13%) separates DG_Ash from the Wildwood animals.
- PC3 separates DG_IOG, and PC4 separates WW_M from WW_F and the genome individual.

The Aberdeen animals cluster tightly on PC2-PC4. In a first fit that included AV1853 (before DEC14), PC3 had put
AV1852 at -2.0. With AV1853 out of the fit this disappears. AV1852's depth, call count, heterozygosity and allele
balance were ordinary, and it is not an outlier in the GenomeArk PCA of all 29 samples, so I read that as an
instability of a small fit. The report shows PC1-PC2.

## Populations (DEC13)

There are two populations, each listing the retained copies:

- **Scotland (Aberdeen):** the ten Aberdeen animals.
- **England (south-east captive stocks):** the five English genomes. They belong to the published English/Welsh
  lineage (P2), but they are captive stocks with internal substructure (DG_Ash), and how well they represent wild
  English populations is unknown.

The split is the major genetic structure: PC1, and KING about -1.5 to -2.3 between the groups. It is not a batch,
since all 14 resequenced animals share one lane, and not one region, since it holds on every chromosome.

## Independent review

A separate reviewer (Fable) read the evidence and rules before seeing my calls, on seven questions:

1. identity of the 14 pairs;
2. reference data type;
3. sample types of the English animals;
4. the Aberdeen relatives;
5. WW_F with the genome individual;
6. DNA quality and sex of the genome individual;
7. AV1853's DNA quality.

It agreed on 1, 2, 4, 6 and 7. On 3 it read Wildwood and the genome individual as `captive` rather than
`captive (possible)`; I kept `(possible)` (above), and this does not change counts. On 5 I adopted its reading (from
`separate` to `record`). Its per-chromosome check of the Aberdeen sibship and its explanation of the genome
individual's low F are reflected above.

## Sign-off

- Date: 2026-12-21.
- Reviewer: v2-b51, a fresh review under SPEC 0.2.
- Baseline commit: `d429668`. POLICY rulings 1-55 were applied.

### Sources checked

- **Papers.** P1, the genome note (PMC full text). P2, Kirkland & Farré 2021 (open-access PDF), used for context.
- **ENA records.** Run reports, submitted-file reports, experiment XMLs and project XMLs (D1-D5).
- **Inputs.** All congen-metadata inputs, including `reviews.json` (two reviewers).
- **Searches.** The earlier search log, plus a second literature and provenance search on 2026-12-21 by a Sonnet
  helper.

### Remaining gaps

- No paper, preprint or thesis was found for PRJEB86998 or PRJEB94947. Everything about those 28 copies rests on the
  records.
- The birth histories of the Wildwood and Coombeshead animals are undocumented. DEC6 is open on the Coombeshead
  pair.
- The read-level contamination check for AV1853 was not run. It is the next check named in its concern note.
- The Wildwood Trust web page was read by the helper but not archived.

### Independent check

A Fable reviewer answered seven consequential questions from the evidence and rules (section above). It agreed on
identity, data type, the Aberdeen relatives, the genome individual's DNA quality and sex, and AV1853's concern. It
differed on two points:

- It read the Wildwood animals and the genome individual as `captive` rather than `captive (possible)`. I kept
  `(possible)`; this does not change the counts.
- It read WW_F with the genome individual as `record` rather than `separate`. I adopted its reading.

Outstanding need: a human or the submitters for DEC6.

### Counts

| step | count |
|---|---|
| Sequenced | 29 |
| QC pass | 15 (14 PRJEB94947 duplicate copies fail) |
| Passing wild | 10 (all Aberdeen) |
| Candidates | 9 (AV1853 withheld for a DNA quality concern) |
| Selected | 7 (AV1822, AV1830, AV1838, AV1844, AV1848, AV1849, AV1852) |

### Status

- Open decisions: DEC6.
- Validation: `validate.py`, 0 errors and 0 warnings.
- Material notes:
  - the genome individual's sex conflict (P1 male against BioSample and genotypes female);
  - all selected animals come from one population, with second-degree ties among four of them.
- Report: `report.html` and `papers.md` generated and inspected (counts, collections, decisions, QC, figures and
  calls).
