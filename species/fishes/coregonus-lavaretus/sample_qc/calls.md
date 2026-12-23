# Coregonus lavaretus: judgement calls

Fresh review under SPEC 0.2 by v2-b35, 2026-12-21. 61 sheet samples: 30 WGS fish of P1 (PRJNA1043102, six
Danish and German populations), 2 WGS fish of P3 (PRJEB47792, lake "Muddus"), 29 whole-genome bisulfite (WGBS)
fish of P2 (PRJNA559821, Lake Zurich and Langfjordvatn). Mapped assembly GCA_964263955.1 (fCorLav1, a Loch Lomond
powan, not on the sheet). No manual reviewer calls exist in `reviews.json`; both reviewers' only calls are accepted
tool proposals on the WGBS samples.

## Sources (DEC13)

Each BioProject has a data availability statement naming it: P1 for PRJNA1043102, P2 for PRJNA559821 (its WGS is in
PRJNA906116, not on the sheet), P3 for PRJEB47792. All three papers and P1's and P3's sample tables were read. No
paper is missing. P7 reuses PRJEB47792. Details in `papers_notes.md`.

## The QC VCF and what kinship can see (DEC5)

The pipeline called the 32 WGS fish jointly with the 29 WGBS fish. Bisulfite conversion turns unmethylated C into T,
so the joint call set is dominated by C/T and G/A "variants" carried only by the WGBS samples.
`investigations/site_ascertainment.py` (rerun from the repo root; reads the QC VCF and `samples.tsv`, writes nothing)
counts, on the 40 primary chromosomes:

| sites | n | Ti | Tv | Ti/Tv |
|---|---|---|---|---|
| all QC sites | 88,578 | 83,138 | 5,440 | 15.3 |
| polymorphic among the 32 WGS fish (raw calls) | 10,741 | 5,785 | 4,956 | 1.17 |
| ALT only in WGBS samples | 77,802 | 77,334 | 468 | 165 |

Consequences. (1) Pipeline F (`individuals.het`) is 0.83-0.89 for every WGS fish because most sites are monomorphic
among them; the draft's "High F" prompt is this ascertainment, not heterozygote dropout. Cohort-panel filtered F is
-0.13 to 0.39 and orders the populations as P1's FROH does (Glenstrup most homozygous, Achterwasser least).
(2) Kinship and DNA-quality statistics rest on about 1,100-1,600 filtered heterozygotes per fish, enough to see
first-degree relatives and genome-wide allele-balance shifts, too few for fine regional work. (3) The heterozygote
Ti/Tv of about 1.1 is the same for every fish, so it carries no sample-specific damage signal. No QC effect.

## Kinship panel

`kinship/panel.json`: mode `nuclear`, primary = chromosomes 1-40 (OZ182164.1-OZ182203.1), no sex-linked sequence,
organellar OZ182204.1 (mitochondrion, 2 QC sites). The sequence report (D9) labels no X or Y; sdY is present in both
sexes of C. lavaretus (P8), so no sex chromosome can be assigned and none is excluded. Recorded sex exists only for
the WGBS fish (outside the cohort). The whole panel (adds 10,000+ unplaced scaffolds, 106,247 sites) gives the same
top pairs and the same anomalous samples; the largest KING change is a between-population pair (P192135 vs R5,
-0.484 vs -0.397).

## Data type of the WGBS fish (DEC1)

P2: "Whole genome bisulfite sequencing data are available through SRA accession PRJNA559821" and "WGBS was performed
in this study only ... on the Illumina HiSeqX". The BioProject describes bisulfite sequencing; every sheet sample is
named `wgbs_*`; the runs are HiSeq X Ten. SRA's WGS/RANDOM is wrong (SPEC 6.3; in `attention`). All 29 are
`non-WGS: methylation` and fail; they also fail the fixed criteria (F_MISS 0.61-0.67; most below 5x), which the
reviewers' accepted tool proposals mirror. The same fish have ordinary WGS in PRJNA906116 (one run each, matched by
label; a note on each sample and a proposal). Independent reviewer: same reading, high confidence.

## Sample type (DEC2)

All 61 `wild`, basis paper. P1 net-fished six natural populations, and P4 (same group) lists Ringkøbing Fjord,
Nissum Fjord, Lake Flynder and Achterwasser as indigenous. P3's two fish are lake-caught outgroups. P2 gill-netted
its fish in two lakes, and the records say `strain` "wild". Competing origin considered: hatchery stocking, which is
common in whitefish management. No source read, and none found in the stocking searches (D8), documents stocking into
any sampled population. P5 makes Achterwasser a source of stocking elsewhere since 1992, not a stocked population.
Supportive stocking of Achterwasser or the Swiss lakes would be a credible reason for `wild (possible)` if documented;
it is not, so it carries no weight here. Independent reviewer: wild/paper for all, moderate-high confidence.

## Provenance

**WGBS lakes (DEC3), location_basis judgement.** P2's European fish come only from Langfjordvatn (Norway) and Lake
Zurich (Switzerland), eight per species per lake. The BioSamples have no place; names start Z or LF. I read Z as
Zurich and LF as Langfjordvatn: two prefixes for two lakes, with matching initials and counts (15 Z, 14 LF). The
alternative, that prefixes do not code lakes, has no support. No coordinates. Fish placed in Switzerland: Lake
Zurich: SAMN12560601, SAMN12560603, SAMN12560604, SAMN12560605, SAMN12560606, SAMN12560607, SAMN12560608,
SAMN12560617, SAMN12560618, SAMN12560619, SAMN12560620, SAMN12560621, SAMN12560622, SAMN12560623, SAMN12560624. Fish
placed in Norway: Langfjordvatn: SAMN12560609, SAMN12560611, SAMN12560612, SAMN12560614, SAMN12560615, SAMN12560616,
SAMN12560625, SAMN12560626, SAMN12560627, SAMN12560628, SAMN12560629, SAMN12560630, SAMN12560631, SAMN12560632.
Confidence high; consequence nil (all fail on data type).

**Lake Muddus fish (DEC4).** P3 gives lake "Muddus" and calls the fish Norwegian (text and supplement). P6 describes
a polymorphic whitefish lake "Muddus" in northern Finland (Muddusjärvi Research Station). P6 is about other fish and
links only by name, so it does not establish Finland. It does make Norway doubtful. Place and coordinates are left
empty; both accounts are in `location_notes` and `attention`. Independent reviewer agreed on withholding the country;
it would keep "Lake Muddus" as a locality without a country. I kept the lake name in `location_notes` only, because
place names here take the form `Country: Locality`. A human could settle this by asking P3's authors. Not an open
decision, because it changes no eligibility.

The Danish and German fish have record places (`geo_loc_name`), confirmed by P1's population table and the match
of every sample to a Table S2 individual. Neither the records nor P1 give coordinates, so no map figure.

## Species identity

All records name C. lavaretus. P1 notes the Danish lake whitefish is "by some C. maraena", and P5 uses C. maraena
for Achterwasser fish. These are nomenclature for the same populations, not independent identifications as another
species. Genetics show ordinary population structure (P1 FST 0.04-0.14).

**Lake Muddus fish not flagged as divergent (DEC14).** SAMEA13927290 and SAMEA13927291 are the most distinct fish:
they alone define report PC1 (12.1% of variance) and have filtered KING -0.20 to -0.87 with the Danish and German
fish. Against each population their median KING is -0.25 (Achterwasser) to -0.74 (Glenstrup). Glenstrup against the
other Danish and German populations is -0.29 to -0.43, and Glenstrup alone defines PC2 (9.1%), so this is the same
scale. Their heterozygosity and allele balance are ordinary, their mutual KING is -0.014, and both P3 and the records
call them C. lavaretus. Contrary evidence: 252 and 284 private sites (28-123 elsewhere), and only two fish. Under
POLICY 48 a distinct cluster alone is not divergence beyond population structure. They are a northern lake
population of the species complex and stay eligible. Independent reviewer: no flag, moderate confidence.

## Achterwasser DNA quality (DEC7, DEC8, DEC9)

**Observation.** Three of the five Achterwasser fish show the cohort's most extreme genotype-level allele-balance
measures, and four show raised other-allele reads at homozygous calls. Values from `kinship/samples_stats.tsv`; the
non-ACHT column gives the range of the other 27 fish.

| measure | R3 SAMN38331681 | R33 SAMN38331678 | R45 SAMN38331679 | R5 SAMN38331682 | R50 SAMN38331680 | non-ACHT |
|---|---|---|---|---|---|---|
| ab_shift | 0.142 | 0.088 | 0.111 | 0.069 | 0.057 | 0.035-0.089 |
| ab_low_tail | 0.171 | 0.092 | 0.123 | 0.075 | 0.072 | 0.054-0.132 |
| ab_high_tail | 0.093 | 0.064 | 0.032 | 0.029 | 0.013 | 0.006-0.025 |
| shared_ab_out | 0.267 | 0.158 | 0.147 | 0.100 | 0.085 | 0.065-0.145 |
| c_hom | 0.029 | 0.019 | 0.018 | 0.0135 | 0.0042 | 0.0018-0.0096 |
| vis_homref | 0.0035 | 0.0030 | 0.0026 | 0.0022 | 0.0019 | 0.0010-0.0022 |
| het_ratio | 1.19 | 1.08 | 1.04 | 0.90 | 0.89 | 0.93-1.12 |
| raw F / filtered F | -0.30 / -0.13 | -0.15 / -0.06 | -0.15 / -0.03 | -0.05 / 0.04 | -0.03 / 0.05 | |
| chromosomes with skew above non-ACHT median (of 40) | 39 | 29 | 35 | 20 | 15 | |
| chromosomes with skew above every non-ACHT fish | 19 | 3 | 7 | 1 | 0 | |
| homozygous calls at cohort freq >= 0.25 with an other-allele read | 19.5% | 14.4% | 11.1% | 10.1% | 3.9% | 1.7-6.8% |

Against the species distribution R3 is 29 scaled MADs above the median in ab_high_tail, 13 in c_hom, 12 in
shared_ab_out and 8 in ab_shift (`src/qc_comparisons.py coregonus-lavaretus --sample SAMN38331681`). In
`hom_bins.tsv` the other-read fraction of R3, R33, R45 and R5 rises steadily across allele-frequency bins, so no
single bin drives it; R50 is flat. R3 is the lowest-IBS0 partner of 12 fish from other populations, a whole-row
shift. Its filtered KING with all four Achterwasser peers is raised (0.08-0.16).

**Predictions and checks.**
- *Conspecific DNA mixture* predicts allele-imbalanced heterozygotes in both tails, reads of the other allele at
  homozygous calls rising with that allele's population frequency, excess raw heterozygotes removed partly by the
  0.2-0.8 balance filter, lower IBS0 with everyone and raised KING with population-mates. All are observed for R3,
  and weaker for R33 and R45. The directed shift tilts toward every partner (top excess only 0.045), so no donor is
  identifiable.
- *Admixture between populations* (P1's suggestion for two unnamed Achterwasser fish) predicts more heterozygosity
  but ordinary allele balance, no other-allele reads at homozygous calls and lower KING with population-mates. These
  predictions fail.
- *Kinship* cannot create allele imbalance or homozygote other-reads.
- *Region*: skew is genome-wide (39/40 chromosomes for R3), so no region drives it. Chromosomes 35 and 38 have high
  skew in every fish (paralogous regions), which is not sample-specific.
- *Batch*: Achterwasser and Flynder DNA were both phenol-chloroform extracted and are the same age (1995-96), and the
  Flynder fish are ordinary. The population baseline (R50, R5 balance) is ordinary.
- *Damage*: Ti/Tv of all heterozygotes (1.10-1.23) and of skewed heterozygotes (1.06-1.33) is within the cohort
  range for these fish, with no transition excess. Not supported.
- *Low-diversity artefact*: Glenstrup P192140 has a raised low tail (0.132) only, with ordinary high tail and c_hom.
  The two-tailed plus homozygote pattern is specific to Achterwasser.
- P1 independently reports the highest HO in R33, R45 and R3 (0.00394, 0.00362, 0.00346 against 0.00308-0.00317) and
  the lowest FROH, consistent with excess heterozygous calls.

**Calls.**
- **SAMN38331681 (R3): fail by judgement** (DEC7), `widespread allele-balance distortion with excess heterozygous
  calls`. The distortion is genome-wide, survives the regional, biological and technical checks, and materially
  distorts the standard genotype-based measures: raw heterozygotes are 1.43x non-Achterwasser peers per chromosome (median over chromosomes; R50 and R5, the
  population baseline, are 1.14x),
  and KING and IBS0 are shifted against every partner even after filtering. Mixed DNA is the likeliest mechanism but
  is not diagnosed. The adjacent outcome, pass with concern, fits less well because further investigation is not
  needed to see that the current calls are distorted. Confidence moderate. The independent reviewer read fail
  (moderate), with pass with concern the defensible minimum.
- **SAMN38331678 (R33) and SAMN38331679 (R45): pass with concern** (DEC8). The same pattern at lower strength, on most
  but not all chromosomes, with raised homozygote other-reads. That is a credible risk, but not established
  unreliability. They stay out of the default cohort and the PCA fit. Next check: read-level minor-allele fractions
  (or a contamination estimate) at sites homozygous in peers R50 and R5. A clean result would clear them; a clear
  mixture fraction would fail them. Independent reviewer: concern.
- **SAMN38331682 (R5): pass with notes** (DEC9). Homozygote other-reads are raised, but heterozygote balance, het
  ratio and chromosome skew are ordinary, so the called genotypes are not distorted. Independent reviewer: note.
- **SAMN38331680 (R50): pass.**

No GenomeArk read-level check was run (SPEC 3.1). It would not change R3, and for R33/R45 it is the stated next check.

## Kinship calibration and pairs (DEC6, DEC10)

Calibrated within P1's populations, with Nissum and Ringkøbing fjords as one population. Outside Achterwasser, the 76
within-population pairs have filtered KING -0.049 to 0.033 and k0 0.64-1.04. Lake Glenstrup pairs reach 0.033 under
FROH 0.35, and NIS/RIN cross-fjord pairs reach 0.033. Between-population pairs run -0.87 to 0.03 (median -0.18). No
pair anywhere approaches first degree, and none is a duplicate. Ranks and values are stable at dp6_gq20, filtered and
dp10_gq20, and tv KING agrees. The panel is limited (DEC5). Achterwasser is different: every pair above 0.06 involves
R3, R33 or R45, while pairs among the less affected fish sit at background (R50-R5 0.028, R33-R5 0.031, R45-R5
0.031, R45-R50 0.038).

Pairs with basis judgement:
- **SAMN38331678-SAMN38331681** (R33-R3, KING 0.158, k0 0.39), **SAMN38331679-SAMN38331681** (R45-R3, 0.131),
  **SAMN38331678-SAMN38331679** (R33-R45, 0.123), **SAMN38331680-SAMN38331681** (R50-R3, 0.093) and
  **SAMN38331681-SAMN38331682** (R3-R5, 0.081): `uncertain`, low confidence, cohort_effect `record`. Alternatives are
  second- or third-degree kin, or an artefact of mixed reads, which lowers opposite homozygotes and raises KING. The
  evidence leans to artefact, with weaker kinship not excluded. First degree is unlikely, since even the inflated
  values sit below it. R33-R45 was not a draft lead and was added.
- **SAMN38331678-SAMN38331680** (R33-R50, 0.060): `uncertain`, cohort_effect `none`. Slightly above background,
  with one anomalous member. Added.

Other leads are `unrelated or distant`. The 12 leads pairing R3 with Danish fish arise from R3's row shift. The
independent reviewer agreed on every category and on "no separate".

## Default cohort (DEC11) and populations (DEC12)

Candidates: 31 QC-passing wild WGS fish, minus 2 DNA quality concerns, gives 29. All 29 are selected: 25 Danish, 2
Achterwasser (R5, R50) and 2 Lake Muddus. There are no separate links, no haploid-like fish (maximum filtered F 0.39)
and no over-sampled families. Population coverage is uneven: Achterwasser keeps 2 of 5 fish. Limits: relatedness is
judged on a small cohort-polymorphic panel, and only five fish per population were sequenced.

Populations follow P1's genetic structure, which the report PCA confirms (PC1 Muddus, PC2 Glenstrup, PC3 Flynder, PC4
Achterwasser, NIS/RIN overlapping). The six populations are Lake Muddus, Lake Glenstrup, Lake Flynder, Lake Nors,
Nissum and Ringkøbing fjords, and Achterwasser. The isolated lakes are kept apart because lake-lake FST (0.057-0.128)
equals lake-fjord FST, and P1 separates them at K=6-7. Merging the fjords follows P1 (FST 0). The WGBS fish are not
assigned, because they have no usable genotypes.

## Independent review

An independent Fable reviewer read the rules and evidence without seeing my answers (read-only; it did not open
`calls.md`, `decisions.tsv`, `samples.tsv` or `pairs.tsv`). Its readings:
- WGBS data type: non-WGS: methylation.
- Sample type: wild/paper for all 61.
- R3: fail by judgement.
- R33 and R45: pass with concern.
- R5: pass with a DNA quality note; R50: pass.
- Achterwasser pairs: uncertain/record for the five involving R3 or R33-R45, uncertain/none for R33-R50, no separate
  link anywhere.
- Muddus: no divergent flag, and no country.

Two points differed:
- My own first lean for R3 was pass with concern. I adopted fail after weighing the material KING and IBS0 distortion
  that persists after filtering.
- The reviewer would keep "Lake Muddus" as a locality without a country; I left the place empty (see Provenance).

## Sign-off

- **Date and reviewer:** 2026-12-21, v2-b35. Fresh review under SPEC 0.2, rulings to POLICY 55. Baseline commit
  `d429668`.
- **Sources checked:**
  - P1-P3: the source papers, each with its data statement read. P1 Tables S1-S14 and Appendix S1 were read, as were
    P3 Supplementary Data 1 and its Supplementary Information.
  - P4 and P5: population history. P6: the lake Muddus location question. P7: reuse. P8: the sex system.
  - D1-D4: ENA run reports. D5-D7: BioProject records. D8: stocking and Muddus searches. D9: the assembly sequence
    report.
  - No paper is missing.
- **Remaining gaps:**
  - Per-fish lake for the WGBS fish is inferred from name prefixes. P2's supplementary tables were not fetched, and
    these fish fail regardless.
  - The country of lake Muddus is unresolved: P3 says Norway, but the known lake is in Finland.
  - No read-level check was run for R33 and R45; it is the stated next check.
  - Kinship rests on a small cohort-polymorphic panel (DEC5).
- **Independent check:** a Fable reviewer read evidence and rules first, without my answers. It agreed on data type,
  sample type, the DNA-quality outcomes (fail for R3, concern for R33 and R45, note for R5), the pairs and the Muddus
  calls. My first lean for R3 was concern; I adopted fail. It would keep "Lake Muddus" without a country; I left the
  place empty. Outstanding review needs: the R33/R45 read-level check, and the Muddus country (ask P3's authors).
- **Counts:** sequenced 61; individual WGS 32; QC pass 31; passing wild 31; candidates 29; selected 29.
- **Open decisions:** none.
- **Validation:** `python3 src/validate.py coregonus-lavaretus` gives 0 errors and 0 warnings.
- **Report:** `report.html` and `papers.md` were rebuilt and inspected. The funnel reads 61 → 32 individual WGS → 31
  pass QC → 31 wild → 29 eligible → 29 selected. The figures are PCA, QC, heterozygosity and relatedness (no map:
  no coordinates exist). Six populations; 14 settled decisions.
