# Calls: Capra hircus (domestic goat)

Fresh review under SPEC 0.2 by v2-b70, 2026-12-22, from the records, the archived papers and the GenomeArk QC VCF
of GCA_041735815.1 (T2T-goat2.0). 17 sheet samples, one run each, 15 BioProjects, 15 breeds or populations.

## Sample type: every sample is a bred line (DEC1, DEC2)

**Question.** Where did each animal come from?

**Evidence.** Every record and source paper describes domestic goats: named breeds sampled on farms, breeding
stations or breeders' and farmers' flocks (Androy and Boer, P1/AGIN; Savoie, Abergelle, P1; Icelandic, the VarGoats
early release; St. Gallen Booted, P2; Surti, P5; Yunshang black, P10; Australian Boer herd, P12; BoHuai, P14;
Xinong Saanen, P19; Shanbei cashmere, P18), indigenous village populations (Fellata, P17; Iraqi goats, P15) and a
farm dairy goat (P16). No source describes a wild, feral or released animal, and Capra hircus has no wild population
in these studies (the wild Capra in P1 are other species, none on the sheet).

**Call.** `bred line` for all 17 with basis `paper` (or `record` for the Icelandic goat, whose only description is
its record and project). High confidence: the domestic origin is direct and there is no competing account.

- **SAMN10391534** (Wm102-3) is an F1 daughter of a Yunling black dam and a Nubian sire, bred at the Guangxi
  Institute's Black Goat Farm for the P9 cross. Both parents are breed animals, so SPEC 6.1.2 rule 1 gives
  `bred line` with `flag: F1 cross ...` (DEC2). The project's dam records say "Longlin goat" where P9 says "Yunling
  black"; the flag names both. Its parents were sequenced (D5) but are not on the sheet.
- **SAMN17776788** (B34) is a BoHuai goat, a composite breed fixed after three generations of Boer x Huai crossing and
  more than 20 years of breeding (P14). It is a breed animal, not an individual made by a cross, so it gets the plain
  note `composite breed (Boer x Huai)` and no cross flag. Its record says "crossbreed(Boer goat x Huai goat)", which
  describes the breed's formation.
- **SAMN16533909** (boer0511) belongs to a Boer herd imported from Australia in 2013 and bred at the Southwest
  University farm (P12); whether this goat was imported or farm-born, it is a bred line.

**Effect.** No sample is `wild` or `wild (possible)`, so the default cohort is empty (DEC11).

## Provenance: no wild origin for domestic breeds (DEC3)

SPEC 6.5 fills `location` only with a supported wild origin: for a bred line, a documented wild founding
population. Domestic goat breeds have none, and a breed tract, farm or provider is a holding or sampling place
(POLICY 9). All 17 rows therefore have empty `location`, `latitude`, `longitude` and `location_basis = none`; the
sampling country, region, farm and record coordinates are kept in `location_notes` and cited in
`location_evidence`. Record coordinates exist for SAMEA12598460, SAMEA5555687 and SAMEA6675403 (and P1 animal
coordinates for SAMEA6619284 and the St. Gallen goats); `attention` notes that record coordinates are not used.

## B34 identity (DEC4): SAMN17776788

**Question.** P14 Table S1 prints the sheet run SRR13627443 against HB57, a Huai goat, and B34 against SRR13627468.
ENA and the BioSample say SRR13627443 is B34 (SAMN17776788), a BoHuai goat.

**Evidence.** Only B16 and B19 agree between Table S1 and ENA; the other 33 accessions are shuffled. Over all 35 runs,
P14's per-sample total reads correlate with ENA base counts when matched by sample name (r 0.88, bases per read
189-204) and not when matched by the printed accession (r 0.01, 180-233). Reproduce with
`investigations/b34_table_alignment.py`.

**Call.** The table's reads and depths belong to the named samples and its accession column is misaligned. The
sample is B34, BoHuai, as recorded (basis record and paper). High confidence. Either reading gives a female
bred-line goat from the same Shenqiu County farm, so no type, QC or provenance field depends on it.

## Recorded sex (DEC5, DEC6)

- **SAMN25290621** (Iraq-1-11): BioSample sex missing. Its run library IRQ11 matches P15 Supplementary Table S1 row
  GIRQ11 (male, 10.53x against our 10.55x). This is an inferred match, used only for `kinship/sex.tsv`; the X
  chromosome's median depth is half the autosomal median, as for a male.
- **SAMEA5555809** (NZCH-BOE-0300): no sex in the BioSample; P1 gives declared sex M and genotype-assigned sex F. Our X
  chromosome looks female (relative depth 1.0, heterozygote rate 0.17, against 0.5 and 0.02-0.03 for the two males).
  `sex.tsv` keeps the declared M with the conflict stated; `attention` flags it. No QC or identity effect (POLICY 44).

## DNA quality

All 17 samples pass the fixed criteria (lowest depth 7.86x, highest F_MISS 0.21). Three reviewers accepted only two
tool flags: `qc:het_f<-0.1` on SAMEA117791219 and `qc:f_miss>0.2` on SAMEA6619284 (criterion 3 not met). The damage
screen (`kinship/substitutions.tsv`, Ti/Tv of all and skewed heterozygotes, C>T private skew) shows no damage pattern
in any sample: heterozygote Ti/Tv 2.08-2.41, Ti fraction among skewed heterozygotes 0.66-0.71, and skew spread evenly
across the six classes where it is high. Transversion-only heterozygosity changes are small for all samples
(`tv_delta_het_rate` -0.008 to 0.012). Apart from the three goats below, allele balance, directed shifts and
other-allele reads at homozygous calls are ordinary against depth-matched peers. Reproduce the comparisons with
`investigations/dna_quality_by_chromosome.py`.

### SUR-63, SAMEA117791219: fail by judgement (DEC7)

**Observation.** Filtered F -0.478 (others 0.003 to 0.80 apart from SAMEA6619284) and 1.73 times its peers'
heterozygotes on jointly called sites. Heterozygote balance is skewed toward low ALT fractions: ab_mid 0.34 and
ab_mid_def 0.43 against 0.63-0.75 and 0.02-0.12 in peers at median depth 7-10; ab_low_tail 0.18 against at most
0.06. Directed allele-balance shift 0.14-0.22 against every one of 16 partners (support n_alt 265-3801, n_ref
822-9296), median 0.19, against 0.005-0.044 for every other sample except SAMEA6619284. Reads of the other allele at
homozygous calls: vis_homref 0.0129 and c_hom 0.0102, the cohort maxima, with the other-read fraction rising from
0.0006 at cohort frequency 0.03 to about 0.009-0.014 above 0.57 (`hom_bins.tsv`; flat near 0.0001-0.001 in STG082).
Its KING is shifted upward with every partner (median -0.08, others -0.15 to -0.37; whole panel the same), which
makes it the closest or lowest-IBS0 partner of most samples.

**Prediction and checks.** If the genotypes are distorted sample-wide, the excess should be on every chromosome, at
high depth as at low, and not limited to transitions. Heterozygote rate is 0.29-0.33 on all 29 autosomes (others'
medians 0.17-0.20), so no region drives it. F stays at -0.50 under DP>=10 and -0.41 under strict filters. Skew is
0.64-0.68 in all six substitution classes and Ti/Tv 2.30 is ordinary: not damage. Duplicates 15.9%, mapping 99.94%,
proper pairs 93.5%: ordinary. An outbred or crossbred animal would have excess heterozygotes with balanced reads; the
true F1 in this cohort (SAMN10391534) has F 0.05 and normal balance. P7 assigns SUR63 to a single cluster (0.99993),
weakly against recent breed admixture. P8, an analysis of the same data by the authors, lists only 24 runs of
homozygosity for SUR63 against 54-831 for the other nine Surti goats: the same excess appears in their calls (this is
the same library, not independent confirmation).

**Call.** The present genotypes are unsuitable for ordinary population genomics: widespread allele-balance
distortion with excess heterozygosity, `low_quality = yes`, `qc_basis = judgement`. The pattern (skewed heterozygotes,
partner-dependent shifts, frequency-dependent minor reads) fits DNA from two animals, but no donor or documented
mixture supports naming a cause, so the published reason names only the abnormality. Alternatives weighed: a
protocol effect cannot be tested because it is the only PRJEB86514 sample here; the X chromosome (relative depth 0.78,
heterozygote rate 0.27, sex unrecorded) is ambiguous with integer medians and was not used. High confidence. A
same-batch Surti library showing the same pattern would point to a protocol effect and reopen the call.

### ETCH-ABR-0034, SAMEA6619284: fail by judgement (DEC15, superseding DEC8)

**Observation.** Mean depth 9.36x by the pipeline, but median genotype depth 4, P1 MeanDP 6.43 and only 63.2%
proper pairs (others 93-99%). It keeps 8,567 filtered genotypes (others 37,921-86,855) and 901 under strict filters.
At the sites it does keep, which are its upper depth tail (DP>=8 is twice its median, DP>=15 nearly four times),
heterozygote balance is distorted: directed shift 0.16-0.23 against every partner (n_alt 90-507, n_ref 882-2212), median 0.19;
ab_mid_def 0.25 (844 heterozygotes at DP>=15); filtered F -0.19 and het_ratio 1.42; 88% of private DP>=10
heterozygotes skewed. vis_homref 0.0116 and err_hom 0.00037 are high.

**Prediction and checks.** If the whole sample were distorted like SUR-63, the depth-robust measures should show
excess heterozygosity too. They do not: raw heterozygote rate 0.144 and raw F +0.33 (dropout-like), per-chromosome
heterozygote rates 0.12-0.16, median KING -0.27 within the cohort range, and P1 counts fewer heterozygous calls for it than for its other rows here (3.47 million against 4.65-5.15 million).
Other-allele reads at homozygous calls show a raised error floor (err_hom) more than a frequency-dependent slope
(c_hom 0.0054, similar to two ordinary samples). No damage signal (Ti/Tv 2.08, skew even across classes). No
depth-matched peer exists: the 7-8x samples keep 38-48 thousand calls with shifts of at most 0.02.

**Repeat screen and human review (DEC15).** The initial review recorded a concern because only the
upper depth tail showed excess heterozygosity. A separate analysis of the thinned autosomal QC panel
shows how unrepresentative those retained sites are.

| Sequence class | Retained calls | Heterozygotes | Heterozygous | Peer median |
|---|---:|---:|---:|---:|
| Soft-masked | 6,761 | 2,175 | 32.2% | 18.2% |
| Unmasked with less than 20% masking in the flanks | 832 | 92 | 11.1% | 19.4% |

Soft masking is a proxy for repetitive sequence. Of the 7,593 calls in these two classes, 89.0% are at
soft-masked sites. The other 16 goats range from 52.8% to 56.3%. The screen uses GQ ≥20, depth from 8
to three times the sample median, and sites called in at least half of comparison animals. It omits
unmasked sites with substantial masking within 100 bp. These filters differ from the main QC panel
filters, which retain 8,567 genotypes. Counts come from the mixed-dna project, file
`results/strata/raw/capra-hircus.0.tsv`, using `scripts/strata/strata_lib.py`.

Tim judged that low effective depth, distorted allele balance and the severe bias in the remaining sites
make the current calls unsuitable for ordinary genome-wide analysis. The data do not distinguish
preferential recovery of repetitive sequence from mapping or library problems. No mixture is inferred.
The three missingness flags alone remain below the automatic failure threshold.

### Icelandic goat, SAMEA12598460: pass (DEC9)

Pipeline F 0.75 prompted review. Median genotype depth 14 rules out dropout, and filtered F is stable (0.80 filtered,
0.80 at DP>=10, 0.82 strict). Reads at homozygous calls are ordinary (vis_homref 0.0021, c_hom 0.0019). Its
allele-balance ratios are raised (ab_mid_def 0.15, ab_shift 0.044) because few true heterozygotes remain, the
denominator effect AGENTS warns about; in absolute terms it has fewer unbalanced heterozygotes than a normal goat at
the same depth. KING of -3.1 to -3.7 with every partner is arithmetic: its small heterozygote count is the KING-robust
denominator. P21 reports that the island breeds, Icelandic goats among them, carry the highest genomic inbreeding of
the north-western European breeds it studied. Plain pass with no `DNA quality note:`, because low heterozygosity is a
published metric and biology, not a data finding (agreed with the independent reviewer). Filtered F is below 0.90, so
no haploid-like review is needed.

## Kinship calibration (DEC10)

`kinship/kinship.html`, `pairs_stats.tsv` and the whole-panel tables were reviewed. The cohort is one or two animals
from each of 15 breeds on four continents, so relatedness is expected to be near zero and population structure large.
All 136 pairs have filtered KING at most 0.043; the highest values all involve SAMEA117791219, whose distorted
genotypes raise KING with everyone (0.043 with SAMEA6619284 on only 4,976 joint sites, 0.036 with SAMN10391534,
0.025 with SAMN25290621). The only same-breed pair, STG012 and STG082 (SAMN10743912, SAMN10743927), is -0.069 with
IBS0 0.040 on 83,781 sites; P2 excluded first-degree relatives among its Swiss goats. Other pairs within a breed
group (the three Boer-derived goats, the two Chinese dairy goats) lie between -0.02 and -0.07. SAMEA12598460's low
heterozygosity drives its KING to -3.1 to -3.7 with everyone. No pair approaches a first-degree value, the whole
panel agrees (same top pairs, KING within 0.004), and the same pairs lead at the DP>=6 and DP>=10 settings. All 21 draft leads are
`unrelated or distant`: high confidence except pairs with SAMEA117791219 (moderate; its values are distorted, and
it fails independently, so their outcome is `not needed`). Whole-row shifts: SAMEA117791219 (up) and SAMEA12598460
(down), both explained above. No `flag: insufficient kinship information` is needed: every sample has 16 scorable
partners.

## Default cohort and populations (DEC11, DEC13)

With no wild or possibly wild sample the default cohort is empty: sequenced 17, QC pass 15, passing wild 0,
candidates 0, selected 0. This is the expected result for a domestic species, not a loss of samples. No populations
are assigned: the animals are one or two per breed, all bred lines outside the cohort, and no study places them in a
shared biological population. The report PCA (15 fitted goats, 58,788 sites) shows the expected breed geography:
PC1 separates European breeds (Savoie, St. Gallen, Saanen-type dairy goats, Icelandic) from Boer, African and Asian
goats, PC2 isolates the Icelandic goat, PC3 the Chinese breeds and PC4 the African indigenous goats.

## PRJEB50463 source: sample_match to P20 (DEC14, superseding DEC12)

**Question.** Which paper generated the Icelandic VarGoats genome of PRJEB50463 (sheet sample SAMEA12598460)?

**Evidence.** No paper names PRJEB50463 or ERP135040 (Europe PMC and PMC full-text searches). The project calls itself
"an early release of the data". ENA lists PRJEB37507, the VarGoats umbrella, as its parent (D3), and PRJEB37507 lists
it as a child. P20, by the VarGoats Consortium, analyses Y chromosomes of 386 male domestic genomes "generated by the
VarGoats goat genome project", uses 1372 VarGoats genomes (more than P1's 1159), points to "PRJEB37507 for the fastq
files", and lists the Icelandic breed (ICL) and Iceland (IS). The sheet animal is a male Icelandic VarGoats genome
released in February 2022, before P20. P1 has no Icelandic animal.

**Update 2026-12-23 (f-48).** P20's supporting information (P26), now obtained, settles the point left open: Table S4,
"Y-chromosomal haplotypes in domestic goats ... used for Figs. 1b and 2", lists `ISCH-ICE-8100` with haplotype `Y1AB-21`,
and the Figure 1 legend says those haplotypes come from "hemizygous male-specific SNPs extracted from the VarGoats WGSs".
So P20 analysed this animal's genome by the sheet label. No other sheet animal appears in Tables S1-S7.

**Against.** P20 describes no sequencing and credits the data to P1; the project holds five Icelandic animals, so
(before P26) P20's use of Icelandic genomes could not be tied to ISCH-ICE-8100; P26 now ties it. Still: P26 gives codes,
not accessions, and no data statement names PRJEB50463; the project has a second parent, PRJEB90141, not examined.

**Call.** `sample_match` to P20, now at moderate confidence (DEC14; DEC12 had low): consortium, breed, sex, umbrella and
timing agree, and P20 names the animal. It stays `sample_match`, not `data_availability`, because P20 credits the
sequencing to the VarGoats project and no statement names PRJEB50463; `unpublished` with `link = none` remains the
alternative under the "early release" wording, now less likely. Not a consequential change (no QC, type, kinship or
count effect); no independent reviewer was run in this filing run.

## Independent review

A separate reviewer (Fable) was given the rules, the data files and the source facts, without my answers, and asked
about the DNA quality of SAMEA117791219, SAMEA6619284 and SAMEA12598460, the sample types (including the F1, the
BoHuai composite and the imported Boer herd), provenance for breed animals and the PRJEB50463 attribution.

- SAMEA117791219: fail by judgement, high confidence, suggested wording "widespread allele-balance distortion with
  excess heterozygosity (F -0.48)" and no "mixed DNA". Agreed and adopted.
- SAMEA6619284: pass with concern, moderate confidence, adjacent outcome pass with a note. My first reading leaned to
  failure; the reviewer showed that every distorted measure samples the upper depth tail while depth-robust measures
  look like dropout. This was the basis of DEC8, superseded after the repeat screen in DEC15.
- SAMEA12598460: plain pass without a DNA quality note. I had considered an informational note; adopted the plain pass.
- Sample types: `bred line` for all, the F1 with a cross flag (rule 1), the BoHuai without a cross flag, the Boer
  herd without notes. Agreed.
- Provenance: provenance fields empty with details in `location_notes` (SPEC 6.5, POLICY 9). Agreed.
- PRJEB50463: `sample_match` to P20 at about 55% confidence, with `unpublished` (not `none found`) as the
  alternative. Agreed and recorded.

## Sign-off

- Date 2026-12-22; reviewer v2-b70; baseline commit d429668 (fresh review under SPEC 0.2, POLICY rulings to 55).
- Sources checked: P1-P25 read (P6 as an author manuscript, P7 as preview and supplements, P8 as abstract and
  supplement), ENA run reports and project hierarchy (D1, D3), BioSample XMLs (D4, D5), BioProject records (D2),
  assembly sequence report (D6), searches (D7).
- Gaps: P26 (P20 supporting tables) not obtained, HTTP 403; it would confirm or reject the PRJEB50463 attribution.
  P20's second parent project PRJEB90141 not examined. No breed or farm is given for the dairy goat SAMN33620009.
- Independent check: Fable reviewed the DNA quality, sample type, provenance and PRJEB50463 calls (above); one
  disagreement (SAMEA6619284, fail vs concern) resolved toward the reviewer's reading. Tim revisited that decision with the repeat screen in DEC15.
- Counts: sequenced 17; QC pass 15; passing wild 0; candidates 0; selected 0.
- Open decisions: none.
- Validation: `python3 src/validate.py capra-hircus` gives 0 errors and 0 warnings. SUR-63 and ETCH-ABR-0034 fail by judgement.
- Updated: new papers (P26), 2026-12-23, f-48: P26 (P20 supporting tables) filed; Table S4 names ISCH-ICE-8100, so DEC14 supersedes DEC12 and raises the PRJEB50463 sample_match to P20 from low to moderate confidence; no other change to calls; counts unchanged.
- Human review, 2026-12-27. DEC15 supersedes DEC8. ETCH-ABR-0034 was already outside the PCA and the default cohort.
