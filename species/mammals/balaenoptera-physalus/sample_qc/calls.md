# Balaenoptera physalus: judgement calls

Fresh review under SPEC 0.2 by v2-b21, 2026-12-21, from baseline `d429668`. Decisions are in `decisions.tsv`
(DEC1-DEC29), sources in `sources.tsv`, reading notes in `papers_notes.md`.

The sheet has 99 fin whales from six BioProjects:
- 38 Icelandic whaling catches of 1989, 2009 and 2018 (Wolf et al. 2022 [P1], PRJNA740292);
- 50 dart biopsies from the Eastern North Pacific (30) and the Gulf of California (20) (Nigenda-Morales et al. 2023 [P2], PRJNA938516);
- 6 Mediterranean biopsies and one Sea of Cortez biopsy (Biello et al. 2026 [P3], PRJNA1268741);
- a stranded US west coast whale [P4] and a whale accidentally killed in Korea [P5] (PRJNA72723);
- a cell culture established 1969-1974 [P6] (PRJNA389516);
- a DNA Zoo stranding sample (PRJNA512907).

The mapped assembly is the DToL mBalPhy2.hap1.1 (GCA_965194825.1). Its reference animal (SAMEA114493136, a male
stranded in Orkney) is not on the sheet, so no sample is a genome sample.

## Sources (DEC3-DEC8)

Every project except DNA Zoo links to its paper through a data statement naming the BioProject or the SRA submission.
- P4 names submission SRA090057, which holds SRR935201.
- P5 names submission SRA346104, which holds SRR3161874.
- P6 names PRJNA389516.

The sheet runs match the papers row by row:
- P2 read counts equal twice the run spots for all 50 samples.
- P4's read-pair count equals the FinWhale-01 run spots.
- All 38 Icelandic records agree with P1 Table S1 on date, sex and position.

Two points need a reader's attention.
1. **The 1989 high-volume runs.** PRJNA740292 contains ten 1989 runs of 86-104 Gb deposited in 2021 under three-digit
   names. P1 describes about 24 Gbp per whale and says nothing about them. Two of them share a library name with an
   ordinary-size run of the same P1 whale: F89018 and F8918 (EDSW100007416-1A), and F89019 and F8919
   (EDSW100007417-1A; F8919 is not on the sheet). They are attributed to P1 through the project and specimen names
   (DEC3). Their DNA quality is assessed below.
2. **The cell culture.** P6 never names isolate 4966. The link to P6's only fin whale genome, Bph03, rests on there
   being one candidate and on agreeing volume: 410.1 M reads against P6's 415.6 M, insert 294 against PE300, and 11.3x
   against 10.7x (DEC7).

The DNA Zoo run has no paper (none found). The 13 PRJNA740292 BioSamples missing from the sheet all have runs of
21-34 Gb.

## Panel (DEC1)

The primary panel is the 21 autosomes OZ239510.1-OZ239530.1, from the NCBI sequence report [D8]. The X (OZ239531.1,
plus the X-unlocalized CBDAEZ010000123.1) and the Y (OZ239532.1) are analysed separately, and the MT (OZ239533.1) is
organellar. The reference is male and both sex chromosomes are assembled. Unlocalized autosomal scaffolds hold only
528 QC SNPs and stay in the whole panel. The panel produced no warnings. The GATK hard filters remove 0 sites.

The cohort's genotypes confirm the X and Y. Recorded males show X depth 0.44-0.55 of the autosomes, X
heterozygosity 0.005-0.02 and about 300 called Y sites. Recorded females show X depth about 1.0, X heterozygosity
0.06-0.08 and 60-110 Y sites. Three samples conflict with their records (DEC24, below). The whole-panel results agree
with the primary ones (key pairs within 0.01 KING; filtered F within 0.022).

## Kinship calibration (DEC2)

Filtered KING on the primary panel, from `kinship/kinship.html` and `kinship/pairs_stats.tsv`. The table excludes
the ten samples failing DNA quality, the cell line and the admixed pair.

| comparison | pairs | median KING | upper tail | min IBS0 / median IBS0 |
|---|---|---|---|---|
| within Eastern North Pacific (incl. FinWhale-01, -02, Sample2549) | 406+ | -0.010 | 99th 0.023, max 0.069 | 0.0167 / 0.0240 |
| within Gulf of California | 171 | -0.009 | 95th 0.033, max 0.251 | 0.0000 / 0.0163 |
| within Iceland | 378 | 0.000 | 99th 0.056, max 0.494 | 0.0000 / 0.0202 |
| within Mediterranean | 15 | -0.009 | max 0.043 | 0.0179 / 0.0222 |
| Iceland-Mediterranean | 168 | -0.013 | max 0.024 | |
| ENP-GOC | 551 | -0.463 | max -0.218 | |
| North Pacific vs North Atlantic | | about -0.31 | | |
| GOC vs North Atlantic | | about -0.79 | | |

What the distribution shows:
- **Structure.** Population structure dominates. The Gulf of California is the most distinct and most homozygous
  group (filtered F about 0.42; ENP 0.09; Iceland and Mediterranean about 0.2).
- **Same genome.** F8901/F8902 (DEC16).
- **First degree.** One Gulf of California parent-offspring pair (DEC19).
- **Second degree.** Two Gulf of California pairs (DEC20).
- **Third degree, likely.** Two Gulf of California pairs and two ENP pairs, at KING 0.05-0.08. The ENP pairs
  ENPCA02/ENPCA03 and ENPOR13/ENPWA14 each define a minor PCA axis (PC4 and PC3), which supports real kinship.
- **One uncertain Icelandic pair.** F09026/F18008 (KING 0.064, IBS0 0.0140) is the highest pair among Icelandic
  whales with ordinary DNA. It could be third degree or slight cross-contamination, since F09026 carries a DNA quality
  note. It is recorded only.

**Whole-row shifts.** F8908, the nine failed 1989 high-volume runs and the cell line have shifted rows. F8908 has a
median KING of -0.139 against -0.32 for its group, and it is the highest-KING partner of nearly every Icelandic and
Mediterranean whale. Their leads (KING 0.03-0.13 with ordinary samples) come from distorted genotypes, not kinship.
They are written `unrelated or distant` with outcome `not needed`.

**Admixed pair.** ENPCA09 and GOC010 read KING 0.096. Both are the about 50% ENP x GOC admixed whales of P2. Two such
animals share heterozygous sites at every difference between the two populations, so KING-robust is inflated without
recent common ancestry. No relationship is supported.

**Sensitivity.** Depth sensitivity changes no call. KING at dp6_gq20, filtered and dp10_gq20 is within 0.01 for every
reviewed pair except the failing samples. Tv-only KING agrees.

**Pedigree checks.** The only pedigree check available is in the Gulf of California. GOC080 is the parent or
offspring of GOC006 and is third-degree-like to GOC025 and GOC111, which are second degree to each other. This is
consistent with one extended family (DEC26).

## DNA quality

Comparison groups are in `kinship/comparison_groups.tsv`:
- PRJNA740292 split by library series: SciLifeLab P13109 (2009, 2018; n=15), standard-volume 1989 Novogene EDSW
  (n=10), UKDSW (n=3), and 1989 high-volume runs (n=10);
- P2's ENP (30) and GOC (20);
- P3's Mediterranean (6).

The damage screen is clean for every cohort member. The Ti fraction among skewed heterozygotes is 0.64-0.70 in every
sample, failing ones included. Private C>T counts are 0-2: the AF >= 0.01 QC set removes singletons, so private counts
carry little information here. Tv-only heterozygosity changes by -0.0003 to -0.010, the same in failing and ordinary
samples.

### 1989 high-volume runs: fail by judgement (DEC28, revising DEC12)

Affected samples:
- SAMN20133632 (F89019)
- SAMN20133633 (F89018)
- SAMN20192972 (F89020)
- SAMN20193070 (F89030)
- SAMN20193124 (F89031)
- SAMN20322173 (F89032)
- SAMN20322261 (F89033)
- SAMN20325795 (F89036)
- SAMN20516725 (F89038)

All pass the fixed criteria: depth 14-19, F_MISS at most 0.24. Both pipeline reviewers flagged their negative F or
missingness through accepted tool proposals.

Against the standard 1989 group (medians in brackets):
- 25-41% of heterozygotes at DP 15 or more have under 20% ALT reads (0.026).
- ab_mid is 0.28-0.45 (0.68).
- Visible ALT reads at homozygous-REF calls are 0.03-0.05 (0.0014).
- hom_mixed is 0.003-0.009 (0.0003).
- Filtered F is -0.13 to 0.11 (0.21).
- het_ratio is 1.09-1.41.

Only 17,000-60,000 genotypes pass filters, because the median genotype depth is 6-12 despite mean depth 14-19. The
pipeline duplicate rate is 22-27% and proper pairs are 93-96%.

**Why the nine still fail (DEC28).** All 21 autosomes show excess heterozygosity and skew in every run.
Repetitive sequence occurs on every chromosome, so this pattern alone cannot distinguish mapping errors from
a mixture. The follow-up estimates that excess calls account for 22–41% of filtered heterozygotes in these runs.
That is enough to compromise ordinary analyses of the current genotypes.

**T6 and BAM follow-up.** At 93,640 primary-autosome QC SNPs, 43% soft-masked in the reference, we compared
heterozygous calls per called site to the median among control whales from PRJNA740292, separately in each
sequence class. Soft masking is a proxy for repeats. T6 required GQ ≥20 and depth from 8 to three times the
sample's median positive depth.

| Run | Soft-masked / control | Unmasked / control |
|---|---:|---:|
| F89019 | 2.21 | 1.07 |
| F89018 | 2.21 | 1.02 |
| F89020 | 1.94 | 1.05 |
| F89030 | 1.98 | 1.06 |
| F89031 | 2.03 | 1.08 |
| F89032 | 2.02 | 1.02 |
| F89033 | 1.81 | 0.99 |
| F89036 | 2.23 | 1.03 |
| F89038 | 1.92 | 1.02 |

The soft-masked sites account for 87–100% of the excess. For comparison, F8908 shows elevated rates in both
classes (1.51 and 1.53 times control). In the nine runs, the same unusual bases recur at the same repeat
positions, and reads carrying them also occur at low levels in controls under relaxed mapping. The best
explanation is that these libraries overrepresent repeat-derived reads that align to the wrong copy.
A small contribution from another whale remains possible.

The initial mixture hypothesis also drew on two observations that have other explanations.

- Five recorded males (F89019, F89030, F89031, F89032 and F89038) show X heterozygosity of 0.13–0.15.
  The excess is concentrated at positions monomorphic in controls. At the stricter panel of polymorphic X
  sites even F89038 has a minor-read fraction within the male control range (0.46% against 0.36–1.4%, only
  20 sites for F89038).
- At F89018 heterozygotes, the ALT fraction is 0.656 higher where F8918 is homozygous ALT than where it is
  homozygous REF (147 and 1,751 sites). That supports the shared specimen ID. Misaligned reads can introduce
  the minor allele in either direction, so the shift alone cannot identify a second donor.

Follow-up evidence from the mixed-dna project (24 December 2026) is in `notes/FINWHALE.md` (T2–T6 and the
X addendum), `scripts/whale/t6_qcvcf.py` and `results/whale/t6_qcvcf.tsv`.

### F8908 (SAMN20858611): fail by judgement (DEC13)

F8908 is a standard-volume EDSW library (EDSW100007409-1A, 41.6 Gb, depth 10.7, duplicates 9.5%, proper pairs 98.5%).

| measure | F8908 | standard 1989 group median |
|---|---|---|
| raw heterozygosity | 0.192 | 0.12-0.13 |
| het_ratio | 1.48 | 0.966 |
| filtered F | -0.169 | 0.206 |
| ab_mid | 0.367 | ~0.68 |
| ab_low_tail | 0.149 | 0.026 |
| ab_high_tail | 0.058 | 0.011 |

- Excess heterozygosity is 1.48-1.66 times on every autosome.
- Its median KING with all partners is -0.139 (group -0.32). It is the top partner of most Icelandic and
  Mediterranean whales, as expected when one sample carries alleles of more than one animal.
- Visible ALT reads at homozygotes are only 2.5 times the group, consistent with a near-even mixture that turns most
  such sites into heterozygotes.
- A blue x fin hybrid would raise heterozygosity with balanced alleles and lower KING with fin whales, so it does not
  fit.
- It is female, so there is no X test.

Fail by judgement for widespread allele-balance distortion and excess heterozygosity (likely mixed DNA). Pass with concern was considered and rejected, because no further check could make
the present genotypes usable.

### F89035 (SAMN20322297): pass with concern (DEC14)

The tenth high-volume run (FSFP library, 94.9 Gb). Each measure is 2.5-6 times the standard group, in the same
direction as its failed batch-mates:

| measure | F89035 | standard group median |
|---|---|---|
| ab_low_tail | 0.065 | 0.026 |
| ab_shift | 0.044 | 0.012 |
| hom_mixed | 0.00195 | 0.00033 |
| vis_homref | 0.0046 | 0.0014 |
| ab_mid_def | 0.18 | 0.085 |

But filtered F (0.24), het_ratio (0.93), filtered calls (68,867) and per-chromosome heterozygosity (0.90-1.07) are
ordinary. A low-level contamination is a credible risk that a read-level estimate could settle. The sample passes
with the concern flag and stays out of the default cohort. The independent reviewer agreed, at low-moderate
confidence; the alternative was pass with a note.

### Notes (DEC15)

- **SAMN19931250 (F09026).** Against the SciLifeLab group: vis_homref 0.0081 (group 0.0021), hom_mixed 0.0011
  (0.00046), ab_low_tail 0.036 (0.019), het_ratio 1.06. Filtered F is 0.153 (group 0.185). This is a low-level
  contamination pattern, about 1% of reads by its size, that standard filters absorb. It gets a DNA quality note.
- **SAMN33439364 (ENPOR12).** Median genotype depth is 9 at a mean of 13.6, with 37,616 filtered calls; P2 dropped it
  for "low genotyping rate". Its allele-balance diagnostics are ordinary. It gets a DNA quality note.
- **Not noted.** F18008, F09027 and F18009 have ab_shift 0.038-0.047 (SciLifeLab median 0.022) without other
  departures, so they get no note.

## Cell culture SAMN07201755: long-term cell line (DEC11) and type (DEC10)

P6 says only that the cultures were "established by the first author, 1969 to 1974". No source calls the culture
immortalised. The genotypes show culture damage (`kinship/chromosome_stats.tsv`, against 10 North Atlantic peers,
whose relative depth is 1.00 on every autosome):

| chromosome | relative depth | heterozygosity / peers |
|---|---|---|
| 21 (OZ239530.1) | 0.27 | 0.04 (10 hets in 1,578 calls) |
| 5 (OZ239514.1) | 0.73 | 0.30 |
| 14 (OZ239523.1) | 0.73 | 0.36 |
| 20 (OZ239529.1) | 0.82 | 0.44 |
| 9 (OZ239518.1) | 0.91 | 0.23 |
| 3, 8, 12, 19 | 1.27-1.36 | 0.86-0.99 |

What the table shows:
- **Copy loss.** Depth falls together with heterozygosity on several chromosomes. That is chromosome-scale copy loss
  of the kind long cultures acquire.
- **Alternatives ruled out.** Inbreeding lowers heterozygosity but not depth. A library effect does not remove
  heterozygotes.
- **One prediction fails.** The apparent gains show no extra allele-balance skew, and depth is coarse at a median of
  11, so the gains are less certain than the losses.
- **Breadth.** Five or more chromosomes are affected, so the regional safeguard is met.
- **Result.** other_problem `long-term cell line`, which fails. The sample also carries `flag: DNA from cultured cells`.

The independent reviewer agreed (moderate-high confidence). It noted that SPEC gives no operational definition of
culture damage (proposals.md).

**Type.** No source describes the donor animal. Fin whales are not bred in captivity, so a free-living donor is far
likelier. With nothing documented about the animal, the type is `wild (possible)` by judgement and the location is
empty. The genotypes place it nearer the North Atlantic whales (KING about -0.12 with Icelandic whales) than the
Pacific (-0.50). The culture damage biases this, and genetics cannot supply a locality, so it stays unassigned to a
population.

## Identity

### F8901 (SAMN20133646) and F8902 (SAMN20193013): same genome, records conflict, drop both (DEC16, DEC27)

**Genetics.** Filtered KING 0.4941, 0 opposite homozygotes in 24,669 sites, heterozygote concordance 0.992,
discordance 0.015. The values are stable at dp6 (0.4937), dp10 (0.4977) and Tv-only (0.491). Both are shallow (7.6x
and 8.9x), but shallow depth turns shared heterozygotes into opposite homozygotes, not the reverse. A parent and
offspring would differ at a large share of heterozygous sites. This is the same genome at high confidence.

**Records.** Each record matches its own P1 row:
- F89001: female, 63.6 N 26.2 W, 19 Jun 1989.
- F89002: female, 63.6 N 27.8 W, 21 Jun 1989.

These are two different whaling catches about 80 km and two days apart, and one animal cannot be both. Any history
that keeps one record (a tube or library swap in the UKDSW05338-05340 series) is unverified. The next library,
UKDSW05340 (F8903, recorded and published male), is genetically female, which fits a shifted series but does not show
which record is right. SPEC 7.4 therefore gives `records = conflict` and `drop both`.

**Human review (DEC27, settling DEC17).** Tim confirmed both exclusions. Keeping one copy with only the
shared year, area and sex would still leave its catch identity unresolved.

### F89018 (SAMN20133633) and F8918 (SAMN27398039): same animal by records (DEC29, revising DEC18)

**Records.** Both records are P1 specimen F89018, with the same date, position, sex and library name
(EDSW100007416-1A).

**Genetics.** On genetics alone the pair falls short of the identity bar: KING 0.347, discordance 0.30, heterozygote
concordance 0.91. The excess heterozygous calls in F89018 concentrate in repeats (DEC28).
The directed allele shift and one opposite homozygote in 11,091 sites support the record match. The runs
share a submitted library name, but the read comparison found no evidence of shared library molecules.

**Outcome.** `same genome`, `same_animal = yes`, `records = match`. The outcome is `not needed`, because SAMN20133633
already fails. SAMN27398039 represents the animal.

The same situation exists for F89019, whose clean copy F8919 (SAMN27398045) is not on the sheet (proposals.md).

## Kinship decisions (DEC19, DEC20, DEC26)

Within-Gulf-of-California method-of-moments IBD, using GOC allele frequencies:
- Script: `investigations/goc_pair_ibd.py`. Rerun from the root with
  `python3 -I species/balaenoptera-physalus/investigations/goc_pair_ibd.py`.
- Data: 24,014 sites.
- Reference set: 19 GOC whales without the admixed GOC010.
- Filters: GQ >= 20, DP >= 8, heterozygote balance 0.2-0.8, within-GOC MAF >= 0.05.
- Background: unrelated pairs have Z0 median 1.00 and Z2 median -0.04 (95th 0.016).

| pair | KING | opposite / sites | Z0 | Z1 | Z2 | call |
|---|---|---|---|---|---|---|
| GOC006 SAMN33439369 - GOC080 SAMN33439379 | 0.251 | 4 / 85,719 | 0.002 | 1.024 | -0.026 | parent-offspring: close relative, separate |
| GOC025 SAMN33439371 - GOC111 SAMN33439384 | 0.169 | 514 / 87,904 | 0.359 | 0.637 | 0.005 | second degree: more distant relative, record |
| GOC053 SAMN33439374 - GOC071 SAMN33439377 | 0.148 | 640 / 86,418 | 0.454 | 0.565 | -0.019 | second degree: record |
| GOC025 - GOC080 | 0.078 | 999 / 86,052 | 0.710 | 0.339 | -0.050 | third degree (low): record |
| GOC080 - GOC111 | 0.059 | 1,059 / 85,196 | 0.767 | 0.291 | -0.059 | third degree (low): record |
| GOC006 - GOC068 SAMN33439376 | 0.052 | | 0.810 | 0.232 | -0.042 | distant (low): record |
| GOC063 SAMN33439375 - GOC125 SAMN33439387 | 0.052 | | 0.822 | 0.282 | -0.104 | distant (low): record |

**GOC025-GOC111.** This is the consequential one. KING lies just below the conventional first/second-degree boundary
and IBS0 is 0.36 of the within-GOC median. That leaves first and second degree overlapping.
- Parent and offspring are excluded by the hundreds of opposite homozygotes.
- Full siblings are excluded by IBD2 at background (Z2 0.005, against an expected 0.25).
- What remains is second degree, with extra sharing from background relatedness in a population of a few hundred.
- P2's "Kinship > 0.15" exclusion of GOC111 is a fixed cutoff and does not decide degree.

The independent reviewer agreed (moderate confidence). Both deep samples (17-22x) give identical KING at all depth
settings.

**GOC006-GOC080.** Parent and offspring, sampled 1995 and 2005. derive.py keeps GOC006, which has the higher depth.

**Extended family (DEC26).** GOC006, GOC080, GOC025 and GOC111 form one extended family among 20 GOC whales. After the
parent-offspring separation, three related animals remain, linked only by second- and third-degree ties. That is not
heavy over-sampling of one family, and POLICY 41 says such ties cost no samples. No further thinning.

## Provenance

**Iceland.** Positions come from the BioSample `lat_lon`, which equals P1 Table S1, and are catch positions in
Icelandic waters.

**Eastern North Pacific and Gulf of California.** Coordinates come from P2's Reporting Summary. They are biopsy
positions, matched by isolate.
- Seven ENP records give only "Pacific Ocean". Their country and state come from P2's location code.
- GOC100 and GOC116 have no published coordinates.

**DEC21: GOC068, GOC071, GOC077.** Longitudes are printed without a minus sign, which would place them in Asia. With
the sign restored they fall in Bahía de Loreto within 20 km of GOC050 (25.8926, -111.1343), matching the location code
BLO and the record place. The location basis is `judgement`.
- SAMN33439376 GOC068: 25.7756, -111.1126
- SAMN33439377 GOC071: 25.7700, -111.1147
- SAMN33439378 GOC077: 25.9118, -111.1053

**DEC22: GOC063 (SAMN33439375).** The point is printed 24.73563, 110.11558. Even with the sign restored it lies about
120 km from GOC053 and about 150 km from the other Loreto points, so the coordinates are omitted and the place kept.

**DEC23: SOC01 (SAMN48763568).** The record says "USA: Gulf of California". The Gulf is Mexican, and P3 gives
"Bahía de La Paz, Sea of Cortez" with Mexican permits, so the country is corrected to Mexico. Location basis `paper`.

**No place.**
- FinWhale-02: P5 gives only "accidentally killed and investigated by the Korean maritime police". That implies, but
  does not state, Korean waters, so no place is given.
- DNA Zoo Sample2549: a stranding response by The Marine Mammal Center; the stranding locality is not recorded.
- Cell culture: nothing is known.

**FinWhale-01.** Place is "USA: west coast" (record and P4), with no coordinates.

**Sex conflicts (DEC24).** Record values are kept for all three. A sex anomaly alone cannot declare a swap.
- F8903 (SAMN20516737): recorded and published male, genetically female (X depth 1.0, X heterozygosity 0.063, no Y
  support). It is in the same library series as the F8901/F8902 duplicate.
- ENPAK27 (SAMN33439346): recorded and published female, genetically male (X depth 0.47, X heterozygosity 0.013, about
  300 Y sites).
- F09027 (SAMN19931247): recorded male. X depth and heterozygosity look female and Y support is at male level, an
  XXY-like pattern that is still consistent with a male record. There is no autosomal anomaly.

The F8903 and ENPAK27 conflicts may mean label errors, but their coordinates are within the same sampling areas as
the alternatives, so provenance is kept with attention notes.

## Sample type (DEC9, DEC10)

All whales except the culture are `wild`:
- whaling catches at sea [P1];
- dart biopsies of free-ranging whales [P2, P3];
- a dead stranded whale [P4];
- an accidentally killed whale [P5];
- a sample collected under a stranding-response permit [D7].

For each, the source describes sampling of free-living animals, and fin whales are not bred in captivity. The culture
is `wild (possible)` (above).

## Populations (DEC25) and PCA

Four populations are assigned:

| population | members | basis |
|---|---|---|
| North Pacific (outside the Gulf of California) | 32 | P2 ENP plus the US west coast stranding, the Korean whale and the DNA Zoo sample, by genetics (KING about 0 with ENP whales) |
| Gulf of California | 20 | P2 GOC plus SOC01 |
| Iceland (North Atlantic) | 38 | P1 |
| Mediterranean | 6 | P3's distinct cluster |

Notes on the assignments:
- **Mediterranean.** Our KING separates it only weakly from Iceland (between -0.013, within Iceland 0.000), so it
  rests on P3's larger sample and demographic analysis.
- **Unassigned.** ENPCA09 and GOC010 are about 50% admixed between ENP and GOC. The cell culture is damaged and of
  unknown origin.

In the report PCA (84 fitted, 39,507 sites), PC1 (21.4%) separates the North Atlantic from the North Pacific, and PC2
(8.7%) separates the Gulf of California from the ENP. The admixed pair lies between. PC3 and PC4 (1.2% and 1.1%) each
isolate one third-degree ENP pair (ENPOR13/ENPWA14 and ENPCA02/ENPCA03), so they are family axes and are not shown.
The archived GenomeArk PCA was not needed for any call.

## Default cohort (DEC26)

| step | count |
|---|---|
| sequenced | 99 |
| pass QC | 86 |
| fail QC | 13 |
| passing wild (all wild) | 86 |
| candidates | 85 |
| selected | 84 |

The 13 failures:
- 9 high-volume runs and F8908, for DNA quality;
- the cell line;
- F8901 and F8902, a same genome with conflicting records.

The one passing wild sample left out of the candidates is F89035 (DNA quality concern). The one candidate not
selected is GOC080, separated from its parent or offspring GOC006.

By population (selected of members):
- North Pacific: 32 of 32.
- Gulf of California: 19 of 20, with GOC080 out.
- Iceland: 25 of 38 (minus 10 DNA quality failures, the dropped pair and F89035).
- Mediterranean: 6 of 6.
- Unassigned: 2 (the admixed ENPCA09 and GOC010).

The set is pruned for close relatives only. Second- and third-degree GOC and ENP pairs remain.

## Independent review

A separate reviewer (Fable) was given the evidence and rules, not this review's answers, for six questions. It
recomputed the figures from the kinship tables and agreed on every call:

| question | reviewer's answer |
|---|---|
| Q1 | Nine high-volume runs fail by judgement. The reviewer initially favoured mixed DNA. The follow-up revised the explanation (DEC28). F89035 pass with concern at low-moderate confidence (alternative: pass with note) |
| Q2 | F8908 fail by judgement |
| Q3 | Cell culture is a long-term cell line |
| Q4 | Same genome, conflict, drop both; confirmed by Tim (DEC27) |
| Q5 | Same animal by records, F8918 represents it; `match` preferred over `compatible` |
| Q6 | GOC006-GOC080 close relative, separate; GOC025-GOC111, GOC053-GOC071 and GOC025-GOC080 more distant relative, record |

Its extra observations:
- The high-volume runs' base counts are not multiples of 300, suggesting trimmed or merged reads.
- Females in that batch show X depth 1.2-1.5.
- The cell-line gains lack allele-balance support.

None changes a call.

## Sign-off

- **Date and reviewer:** 2026-12-21, v2-b21. Fresh review under SPEC 0.2 from baseline commit `d429668`.
- **Sources checked:** P1-P7 (full text and supplements from the archive) and ENA run reports D1-D6. Also the DNA
  Zoo record D7, the assembly sequence report D8, the BioSample records and `reviews.json` (two reviewers; no manual
  calls, only tool proposals).
- **Papers not obtained:** none; every paper needed was in the archive.
- **Remaining gaps:**
  - P1 does not describe the 1989 high-volume runs.
  - P6 does not name culture 4966, so the Bph03 link is inferred.
  - No paper covers the DNA Zoo run.
  - No source gives a locality for FinWhale-02, the DNA Zoo whale or the culture donor.
  - GOC100 and GOC116 have no published coordinates.
  - P3's ngsRelate pairs involve animals not on the sheet.
- **Independent check:** a Fable reviewer given evidence and rules, not this review's answers, agreed on all six
  consequential questions (DNA quality failures, F89035 concern, cell line, both identity pairs, GOC relationships).
  Tim confirmed the exclusions on 26 December 2026. DEC28 and DEC29 update the explanations above.
- **Counts:**

  | stage | count |
  |---|---|
  | sequenced | 99 |
  | QC pass | 86 |
  | passing wild | 86 |
  | candidates | 85 |
  | selected | 84 |

- **Open decisions:** none.
- **Validation:** `python3 src/validate.py balaenoptera-physalus` gives 0 errors, 0 warnings.
- **Report:** I inspected the generated `report.html` (counts, collections, decisions, QC, figures, populations,
  notes) and `papers.md`.
