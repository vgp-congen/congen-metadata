# Calls: northern bottlenose whale (*Hyperoodon ampullatus*)

Fresh review under SPEC 0.2 by v2-b45, 2026-12-21, from the sheet, congen-metadata records, the GenomeArk QC VCF, P1
(de Greef et al. 2022) with its Appendix S1, the genome note P2 and ENA records (D1). Decision IDs refer to `decisions.tsv`.
No earlier search results existed for this species.

## Sources (DEC1)

All 35 sheet samples are in PRJNA809035. P1's data statement names the project for "Raw sequence data and reference genome"; the
BioProject links P1. The 34 NovaSeq resequencing runs match P1 Table S2 row by row through each BioSample's `BKW_ID`; the one HiSeq X
run (SRR21676923, BKW0485) is P1's reference-genome individual (2.1: Scotian Shelf, dart biopsy 2016, 10x linked reads), deposited
in the same project after publication. Link `data_availability` for the whole project. Per-sample coverage checks, two table
discrepancies (BKW1345 coverage typo; the odd SRA spot count of BKW0484) and the unmatched raw-read ratio are in `papers_notes.md`.

## Sample type and provenance (DEC2)

Every sample is a skin biopsy of a free-ranging whale at sea: "collected from live wild animals (2003–2019)" (P1 2.2) and, for
BKW0485, "collected by dart biopsy from a live animal in 2016" (P1 2.1). `wild`, basis `paper`; no captive or other origin is
plausible. Place and coordinates come from each BioSample (`lat_lon`, `geo_loc_name`, basis `record`). The places are kept in the
records' INSDC form ("Atlantic Ocean: Scotian Shelf" and so on): the points are at sea and no country is recorded, and for the
Newfoundland points (about 47° W, beyond the Grand Banks) a country would be a guess. The coordinates sit inside P1's regions
(Table 1 means; the three Labrador points average exactly to the Labrador mean). The replicate biopsies of DUP3 were taken at two
positions about 10 km apart (SAMN26138195 at 64.11 N 58.58 W, SAMN26138207 at 64.11 N 58.38 W); both are wild sampling points of the
same whale, so each record keeps its own point.

## Data type of SAMN26263697 (DEC3)

`WGS: 10x`, basis `record`. The run's ENA experiment SRX17675253 reads "sequenced for 10-genomics linked reads", and P1 2.1 says the
reference individual was "sequenced ... using 10×‐genomics linked reads, and then assembled using Supernova". One sheet run, so no
mixed-library question. Consequences: the note `10x`; under criterion 3 the REV2 accepted `qc:f_miss>0.2` flag and the missingness
clause of REV1's manual flag are not counted, while REV1's PCA clause still counts (one flag, below the bar; it is published as
`flag: PCA outlier`). The full DNA-quality screen still applies (below, DEC12).

## "Pooled" in SAMN26138166 (DEC4)

The BioSample is named Hyam-2016-06-pooled, and SAMN26138173 (NBW-2016-06) is "biological replicate with Hyam-2016-06-pooled". Both
carry BKW_ID BKW0489 and the same position. P1 Table S2 lists Hyam-2016-06 as a single sample and as duplicate DUP4 of BKW0489, and
Appendix S1 says 24 samples were re-sequenced after a laboratory error and that the authors "identified sample matches and merged the
sequencing data" for two individuals. The genotypes are one genome: no opposite homozygotes against SAMN26138173 on 14,658 sites,
heterozygote concordance 0.97, ordinary allele balance (ab_shift 0.059, heterozygote ratio 0.89, F 0.13). "Pooled" is read as merged
sequence of one whale. `pool_seq = no` for both (POLICY 31). Confidence high.

## Kinship panel (DEC5)

GCA_949752795.1 (mHypAmp2.1, female) has chromosomes 1–20 and X; the X carries nine unlocalized scaffolds (sequence report D2; genome
note P2). Primary panel: the 20 autosomes (OX457056.1–OX457075.1, 45,770 filtered sites of 63,530). Sex-linked: OX457055.1 and
CATKHW010000001.1–009.1. MT organellar; 726 unplaced scaffolds in the whole panel only. No sample has a recorded sex (BioSamples carry
none; P1 gives only regional male:female counts), so X could not be checked against recorded sexes; the per-sample X depth ratios in
`chromosome_stats.tsv` are too noisy at this depth to assign sex (the duplicate copies SAMN26138166 and SAMN26138173 read 0.75 and
1.11). The X-unlocalized scaffolds show high, allele-skewed heterozygosity in every sample, consistent with their exclusion.
Primary and whole panels agree on every relationship and DNA-quality statistic used below (for example the three duplicates read
KING 0.45–0.48 in both; SAMN26138184 F −0.61 primary, −0.57 whole).

## Kinship calibration (DEC6)

Read from `kinship/kinship.html`, `pairs_stats.tsv` and `samples_stats.tsv` (primary, filtered setting) with dp6/dp10 and Tv
sensitivity.

- **Background.** 558 non-duplicate scorable pairs: median KING −0.024, 95th percentile 0.018, 99th 0.054; median IBS0 0.023; median
  k0 0.99. Within the Scotian Shelf the median is 0.000 (slightly raised, as P1's ROH results lead one to expect).
- **Positive control.** The three replicate pairs documented by the submitter and P1 read KING 0.457–0.481, no opposite
  homozygotes on 6,367–17,040 joint sites, heterozygote concordance 0.955–0.970 (dp10 KING 0.476–0.488). The panel is not
  compressed: duplicates sit near the theoretical 0.5, so first degree should read about 0.23–0.25.
- **Leads.** One pair reads second degree (SAMN26138174/SAMN26138208, below). The next Scotian Shelf ties (SAMN26138174/SAMN26138176
  0.078, k0 0.61; SAMN26138175/SAMN26138176 0.062, k0 0.75) are background or distant at most. No first-degree pair.
- **Whole-row shifts.** SAMN26138184 has depressed IBS0 with every partner (median 0.0091 against 0.0215–0.0263) and so is the
  lowest-IBS0 lead of most samples; its relationships are unreadable (DEC11). SAMN26138172 (2.4×) has no genotype passing the
  filtered setting and no scorable partner: `flag: insufficient kinship information` (it fails QC on depth anyway). No other shifted
  row.
- **Records.** P1's KIN1 pair (BKW0475 = SAMN26138175 with BKW0474) and DUP2 (BKW1312 = SAMN26138194 with BKW1314) involve whales not on
  the sheet; they are recorded as notes and cost nothing here.
- Limits: a thinned 63,530-SNP panel with 6–18× coverage; joint sites per pair 2,000–17,000. Weak regional structure (below) does
  not create leads above 0.08.

## Duplicate pairs (DEC7, DEC8, DEC9)

All three pairs meet the same-genome standard of SPEC 7.4 on genetics alone, and the records document them.

- **SAMN26138166 / SAMN26138173** (Hyam-2016-06 / NBW-2016-06): same BKW0489, same position, replicate attribute, P1 DUP4. KING 0.481,
  0 opposite on 14,658 sites. Records `match`. Keep **SAMN26138173** (13.2× over 9.2×); SAMN26138166 fails as its duplicate.
- **SAMN26138188 / SAMN26138192** (Ha14-01, BKW1328 / Ha14-07, BKW1334): the replicate attribute on SAMN26138192 names Ha14-01; same
  position 69.64 N 11.69 W in 2014; P1 DUP1. KING 0.457 (0.476 at DP≥10), 0 opposite on 6,367 sites; discordance 0.10, falling to
  0.06 at DP≥10, as expected from dropout in the 7.4× member. Records `match`: two biopsy IDs, but the submitter documents the
  replicate. Keep **SAMN26138192** (11.2× over 7.4×). P1 kept BKW1328, which had the lower missingness in its own calls; SPEC 7.4
  ranks depth first.
- **SAMN26138195 / SAMN26138207** (NBW-2019-B11, BKW1313 / NBW-2019-B3, BKW1305): replicate attribute names B11; both 2019, positions
  about 10 km apart; P1 DUP3. KING 0.479, 0 opposite on 17,040 sites. Records `match`. Keep **SAMN26138195** (15.6× over 11.8×).

A parent and offspring can have few opposite homozygotes, but no non-duplicate pair has fewer than 16 or reads above KING 0.13, and
heterozygote concordance of 0.96–0.97 against a background of 0.33 rules out first degree. Confidence high. Metadata of the copies
are not merged; each keeps its own record.

## SAMN26138174 / SAMN26138208: second-degree tie (DEC10)

BKW0480 (Scotian Shelf 2016, 12.1×) and BKW0957 (Scotian Shelf 2019, 13.1×): KING 0.130 (dp6 0.129, dp10 0.136, Tv 0.104, whole
panel 0.127), IBS0 0.011, k0 0.47, 189 opposite homozygotes on 17,163 sites, heterozygote concordance 0.44. Against the duplicate
calibration, first degree would read about 0.23 with k0 0.25 (full siblings) or 0 (parent–offspring); 189 opposite homozygotes
between two 12–13× samples rule out parent–offspring, and k0 0.47 fits second degree (0.5) far better than full siblings. The raised
Scotian Shelf background (SAMN26138174 also reads 0.078 and 0.045 with two other Scotian Shelf whales) would inflate, not deflate, the
estimate. `more distant relative`, cohort effect `record`; both stay in the default cohort. Confidence moderate (a full-sibling pair
drawn several SD low cannot be excluded outright). Independent reviewer agreed.

## DNA quality

Comparison groups (`kinship/comparison_groups.tsv`): the five sampling regions (BioSample ecotype, P1 Table S2) and two depth bands
(median genotype depth 5–6, 13 samples; 10–14, 9 samples). The full cohort is always the first comparison
(`qc_comparisons.tsv`). Regional checks used `chromosome_stats.tsv`; `investigations/dna_quality_checks.py` reproduces them.

### SAMN26138184 (NBW-2017-2, BKW0452, Newfoundland 2017, 6.9×): fail by judgement (DEC11)

Observation, against the 12 other samples of median genotype depth 5–6 and against the cohort:

| measure | SAMN26138184 | depth 5–6 peers | other NovaSeq samples |
|---|---|---|---|
| filtered F | −0.605 | −0.081 to 0.149 | −0.081 to 0.149 |
| heterozygote ratio (joint sites) | 1.76 | 0.90–1.13 | 0.89–1.13 |
| allele-balance shift (median over partners) | 0.269 | 0.061–0.145 | 0.044–0.145 |
| balanced hets at DP≥15 (ab_mid) | 0.338 (n 139) | 0.46–0.64 | 0.46–0.69 |
| median IBS0 with partners | 0.0091 | 0.0219–0.0263 | 0.0215–0.0263 |
| homozygous-ALT rate | 0.0405 | 0.063–0.076 (excl. genome sample) | 0.062–0.076 (excl. genome sample) |
| c_hom slope | 0.0130 | ≤0.0031 | ≤0.0055 |

The shift is 0.22–0.34 towards each of its 32 scorable partners (median 0.27), not towards one; IBS0 is roughly halved against
every partner; the raw heterozygote excess is present on all 20 autosomes (1.11–1.28 times the peer median, skewed share 0.62–0.72
against 0.56–0.65). Whole panel the same (F −0.57).

Predictions and alternatives. Low depth removes heterozygotes and inflates F; this sample has the opposite. Population structure or
admixture between these weakly differentiated regions (FST ≤0.02) cannot produce F near −0.6, skewed allele balance or IBS0 halved
with every region. DNA damage predicts C>T excess among private skewed heterozygotes; the reviewer's check found them spread over all
six classes (264 of 292 skewed), and the C>T skew fraction (0.66) is high but not specific. A single region cannot explain an
excess on every autosome. The pattern is what DNA from more than one whale would give, but no mixing event is documented for this
library and the supporting measures are correlated consequences of the same calls, so the published reason names no cause.

Decision: the current genotypes are unsuitable for ordinary population genomics. `low_quality = yes`, `qc_basis = judgement`,
`qc_problems` "widespread excess heterozygosity with allele-balance distortion". P1 kept this whale (Table S2), which does not test
these calls. The adjacent outcome, pass with concern, fits less well: the distortion is genome-wide, large (F −0.6, about 75% more
heterozygotes than peers on the same sites) and already established; no further diagnosis is needed to decide on use. Confidence
moderate-high; independent reviewer agreed. What would change it: re-called genotypes with ordinary allele balance and
homozygous-ALT rate.

### SAMN26263697 (BKW0485, the only 10x linked-read library, 28.6×): pass with concern (DEC12)

| measure | SAMN26263697 | NovaSeq, median depth 10–14 (8) | other Scotian Shelf (8, incl. genome sample) |
|---|---|---|---|
| filtered F | −0.148 | 0.057–0.143 | −0.021 to 0.149 |
| heterozygote ratio | 1.27 | 0.95–1.03 | 0.90–1.06 |
| private sites | 1,469 | 260–655 | 326–705 |
| private hets outside 20–80% ALT | 0.61 (n 399) | 0.05–0.33 | 0–0.29 |
| shared hets outside 20–80% | 0.047 | 0.075–0.096 | 0.03–0.13 |
| het Ti/Tv (raw, DP≥10) | 1.57 | 1.98–2.25 | 1.83–2.59 |
| ALT reads at ref homozygotes (vis_homref) | 0.0124 | 0.0056–0.0076 | 0.0028–0.0056 |
| homozygous-ALT rate | 0.087 | 0.064–0.071 | 0.062–0.071 (excl. genome sample) |
| median IBS0 with partners | 0.0265 | 0.0218–0.0254 | 0.0219–0.0255 |

The excess is genome-wide (raw heterozygote rate 1.10–1.40 times the Scotian Shelf median on every autosome). Depth does not explain
it: the heterozygote ratio uses jointly callable sites, and the deepest NovaSeq samples (18×) read 0.98–1.01. A migrant from a more
diverse population would add shared, balanced heterozygotes with an ordinary Ti/Tv; here the excess is concentrated in private,
allele-imbalanced, transversion-rich calls, with more ALT reads at reference homozygotes, which points to a technical source. The
reviewer's VCF check found the shared-site heterozygote and homozygous-ALT rates also about 23% above peers, so the excess is not
confined to private sites. IBS0 is ordinary, so this is not mixed DNA. REV1 flagged it as a PCA outlier, consistent with a library
effect.

Decision: pass with concern, out of the default cohort and the report PCA fit. Note: `flag: DNA quality concern (excess heterozygous
calls, many private, allele-imbalanced and transversion-rich, in the only linked-read library). Check heterozygosity and PCA position
after re-calling with linked-read barcodes trimmed, against the NovaSeq samples`. Why not fail: the distortion is about a quarter
more heterozygous calls, allele balance at shared sites is ordinary, and it is the only sample of its protocol, so the size of the
protocol effect cannot be calibrated; a re-call could reasonably make it usable. Why not a plain pass: the excess is large enough to
bias heterozygosity, ROH and PCA. The independent reviewer reached the same outcome with low confidence between concern and fail;
the shared-site excess persisting after a linked-read-aware re-call would move it to fail.

### The rest of the cohort (DEC14)

No other sample departs materially. SAMN26138189 (Ha14-03, median depth 5) has the next highest heterozygote ratio (1.13), F −0.08
and the largest share of allele-skewed shared hets (0.28 of 50), but ordinary IBS0 (0.0224) and partner shifts (0.17 at most,
gap 0.004): within the low-depth spread, no note. SAMN26138209 (genome sample) has a slightly raised shift (0.145), expected for the
pseudo-haplotype donor. Damage screen: modern biopsies; the C>T skew fraction is 0.31–0.52 in every other sample, and in SAMN26138184 (0.66)
the skewed private heterozygotes are spread across all six classes rather than concentrated in C>T (264 of 292 skewed). All pass without a DNA quality note.

## SAMN26138209 is the mapped-assembly animal (DEC13)

Observation: 8 homozygous-ALT calls among 14,057 filtered calls (0.06%), against 6.2–8.7% in every other sample (SAMN26138184 4.1%);
0–3 per chromosome on all 20 autosomes and 0 of 1,110 on X; heterozygosity ordinary (F −0.02, 2,182 hets). Whole panel 0.05%.

Prediction: P2 says the assembly is a single pseudo-haplotype of one female; the donor carries the reference base at every site, so
it cannot be homozygous for the other allele except by error. A parent, offspring or sibling shares one haplotype only at some loci
and would read roughly half the cohort rate; dropout lowers heterozygotes, not homozygous-ALT calls. Only the donor (or an identical
twin) fits.

Records: SAMN26138209 is NBW1908 (BKW0962), Scotian Shelf, 2019, 43.89 N 58.96 W; the genome specimen (SAMEA10839125, SAN00001899)
was biopsied in the Gully on 2019-08-06 at 43.84, −58.91, an adult female, collected by L. Feyrer, a P1 author. Same year, area and
team, about 7 km apart; no date or sex on SAMN26138209 to compare. No record links the two IDs; one of three whales biopsied that
day (P2) was the genome specimen, and NBW1906 (SAMN26138198) is recorded at the genome note's exact point but is genetically an
ordinary whale, so the de Greef position of the genome whale differs from P2's. Compatible, link undocumented (stated in
`attention`).

Decision: note `genome sample`; it is never a default-cohort candidate (POLICY 38); its own record keeps type and provenance; QC
pass. No sample reads like a trio parent (the next lowest homozygous-ALT rate after SAMN26138184 is 6.2%, and SAMN26138184's low rate
comes with its heterozygote excess; it reads KING 0.002 with 37 opposite homozygotes against SAMN26138209). Confidence high on
genetics; the independent reviewer agreed.

## Default cohort (DEC16)

Sequenced 35 → QC pass 30 (fails: SAMN26138172 depth; SAMN26138184 judgement; SAMN26138166, SAMN26138188, SAMN26138207 duplicate
copies) → passing wild 30 → candidates 28 (minus the genome sample SAMN26138209 and the concern SAMN26263697) → selected 28. Only one
`record` tie (DEC10), no `separate` link among candidates beyond the resolved duplicates, no extended family. Coverage of the
selection: Canadian Arctic 9, Scotian Shelf 7, Jan Mayen 6, Labrador 3, Newfoundland 3. Pruned for close relatives; members can still
be distantly related (Scotian Shelf background is raised).

## Populations and PCA (DEC15)

Three populations after P1 (3.3, Discussion): Scotian Shelf (9), western North Atlantic (Labrador, Newfoundland, Canadian Arctic;
19) and Jan Mayen (7). P1 found the Scotian Shelf distinct on PC1–2 and at K = 2 with its own recent decline and more inbreeding,
and Jan Mayen distinct on PC3 and at K = 3, with isolation by distance and FST 0.002–0.020. Membership follows each whale's sampling
region in P1 Table S2; for animals P1 left out of the population analyses (duplicates, BKW0475, BKW0484, BKW0485) it is an
extrapolation by region. The report PCA (19,561 sites, 29 fitted) agrees: PC1 (4.8%) separates five Scotian Shelf whales (the three
2019 whales, including the genome sample, lie nearer the centre), PC2 (4.3%) separates Jan Mayen from the western North Atlantic. The
two related Scotian Shelf whales (DEC10) both sit at the PC1 extreme, so family may contribute to that axis; the split itself rests
on P1. Structure is weak; the western North Atlantic group has subtle latitudinal structure inside it.

## Independent review

A Fable reviewer, given the evidence, rules and five questions but not these answers, read only. Its readings: SAMN26138184 fail by
judgement (moderate-high), suggested wording "widespread excess heterozygosity with allele-balance distortion", would not publish
"mixed DNA"; SAMN26263697 `WGS: 10x` (high) and pass with concern (low confidence between concern and fail); SAMN26138209 genome
sample (high on genetics, records compatible); all three duplicate pairs meet the standard, keep SAMN26138173, SAMN26138192,
SAMN26138195, records `match` for the first and leaning `match` for the other two (`compatible` defensible because the biopsy IDs
differ); `pool_seq = no` for SAMN26138166; SAMN26138174/SAMN26138208 more distant relative (moderate-high). No disagreement with the
calls above. It added a private/shared split of the raw VCF (shared-site excess in SAMN26263697; damage classes in SAMN26138184),
cited above as the reviewer's check.

## Sign-off

- Date 2026-12-21; reviewer v2-b45; baseline commit d429668 (SPEC 0.2, POLICY rulings to 55).
- Sources checked: congen-metadata inputs (sheet, runs, BioSamples, BioProject, reference BioSample, reviews.json, GenomeArk QC files
  with checksums); GenomeArk QC VCF and archived PCA; P1 de Greef et al. 2022 full text and Appendix S1 (Table S2 matched for all 34
  resequenced samples); P2 genome note; D1 ENA run report and experiment XMLs; D2 NCBI sequence report; Europe PMC accession and topic
  searches. No paper missing: P1 and P2 are open access and archived. Not read: Feyrer et al. 2019 (biopsy methods only) and the P1
  Zenodo genotypes (not needed).
- Remaining gaps: no recorded sex for any sample, so the X assignment and sex-linked behaviour could not be checked against sexes;
  no record links SAMN26138209 to the genome specimen (genetic identification only); the cause of SAMN26138184's distortion is
  unknown; the 10x library effect in SAMN26263697 cannot be calibrated with one sample. No GenomeArk BAM or full-VCF check was run:
  none would change a decision (SAMN26138184 already fails; SAMN26263697's next check is a re-call, not a small extract).
- Independent check: a Fable reviewer read the evidence for the five consequential questions (DNA quality of SAMN26138184 and
  SAMN26263697, data type of SAMN26263697, genome-sample identity of SAMN26138209, the three duplicate pairs and pooling, the
  SAMN26138174/SAMN26138208 tie) and agreed with every call (see "Independent review"). No outstanding review need beyond Tim's
  acceptance.
- Counts: sequenced 35; QC pass 30; passing wild 30; candidates 28; selected 28.
- Open decisions: none.
- Validation: `validate.py` 0 errors, 0 warnings. Report (`report.html`, `papers.md`) generated and inspected: counts trace
  35 → 30 → 30 → 28 → 28; failures grouped (three duplicate copies, one on depth, one by judgement); flags, the 10x data type and the
  DNA concern shown; map (all 35 with coordinates), PCA (29 fitted, 19,561 SNPs), heterozygosity and relatedness figures render;
  populations 7 / 15 / 6 in the subset; source links resolve to P1.
