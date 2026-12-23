# Calls: *Anguilla anguilla* (European eel)

Fresh review under SPEC 0.2 by v2-b37, 2026-12-21. 58 sheet samples, 57 in the kinship cohort (the Hi-C library is
excluded). Decision IDs refer to `decisions.tsv`; source keys to `sources.tsv`. An independent reviewer (Fable, read
only) was given the evidence and rules, not the lead's answers, for the consequential calls; its reading is recorded
under each topic.

## Sources and collections

- **PRJNA812038 (50):** Liu et al. 2022 (P1), checked against the accepted manuscript P2. Glass eels and silver eels from
  seven sites (Iceland to Morocco). `data_availability`.
- **PRJNA668259 (3):** Enbody et al. 2021 (P3). Glass eels from the Severn (2002) and Ringhals (2019).
  `data_availability`.
- **PRJNA554219 (2):** Nikolic et al. 2020 (P4). EU_1 (Ringhals) and EU_2 (Sargasso Sea, corrected). `data_availability`.
- **PRJNA73577 (1 sample, 3 runs):** the Lake Veere draft-genome eel AZBK. PE200 and PE600 from Henkel et al. 2012
  (P5, `sample_match`); PE280 none found (reused by P6).
- **PRJNA1007610 (1):** the VGP reference individual fAngAng1 (10x linked reads). No paper found.
- **PRJNA693699 (1):** the Grand-Lieu lake Hi-C library of Parey et al. 2023 (P7, P8). `data_availability`.

On 2026-12-23 we checked P1, Tables S1 and S3 and Note S1, and P4 Table S1. These resolve sample identities
and the locality of EU_2. DEC11–DEC14 update DEC4–DEC7 without changing QC status or cohort membership.
The separate Dryad metadata (D5) remain unavailable.

## Sample type (DEC1)

**Question.** Were any of these eels born in captivity?

**Evidence.** European eel has not been bred through its life cycle in captivity: P5 writes of "the impossibility of
breeding A. anguilla". Farmed, stocked or held eels are therefore wild-born glass eels or older fish. The sampled
animals are glass eels caught on arrival at the coast (P2, P3), silver eels on their spawning run (P2), a Lake Veere
juvenile (P5), an Elbe River adult collected in the field (record), a Grand-Lieu lake juvenile (P8, record) and two
eels sequenced for a speciation study (P4; EU_1 from Ringhals, EU_2 at sea).

**Call.** `wild` for all 58. type_basis `paper` except fAngAng1 (SAMN12623627, `record`: only its BioSample
describes the collection). No captive-born alternative is credible. Czech Elbe eels may come from stocking of
wild-caught juveniles; that does not change the type. Confidence high.

**Independent reviewer.** Agreed, and suggested `record` for the records-led cases; adopted for fAngAng1. For the
Grand-Lieu eel the paper table (P8) names the site and date, so `paper` stays.

## Data type (DEC2, DEC3)

- **SAMN12623627 (fAngAng1): `WGS: 10x`.** Both sheet runs (SRR25709964, SRR25709965) belong to experiments titled
  "Anguilla anguilla whole genome sequencing with 10x linked reads" (SRX21434614, SRX21434613; D2). Library names are
  fAngAng1_10x_1 and _2. That is explicit linked-read wording covering every sheet run. Reviewer 2's manual fail ("10x
  linked read data") names only the data type and is not counted. The independent reviewer agreed.
- **SAMN17394405 (Grand-Lieu eel): `non-WGS: Hi-C/Chicago`.** The experiment design reads "In situ Hi-C was performed
  according to Foissac et al. (2018)" (SRX9908141). The library is hic_A_anguilla with Restriction Digest selection.
  P8 describes the A. anguilla Hi-C libraries. SRA's WGS strategy is wrong for these data. The sample also fails the
  fixed criteria (depth 0.42x, F_MISS 0.99, 14% mapped). The independent reviewer agreed.
- All other samples are ordinary individual WGS per their papers. P3's Tn5 libraries were "individually barcoded",
  so they are not pool-seq.

## PRJNA73577: which paper generated the Lake Veere runs (DEC9)

**Question.** No data statement names these runs. Which paper generated each of SRR5235521-SRR5235523?

**Evidence for P5 (PE200, PE600).**
- Library names match P5's "libraries PE200 and PE600".
- Run bases match P5 Table S1 raw data: 12.38 vs 12.4 Gbp and 8.90 vs 8.9 Gbp.
- Read structure matches: 152 bases per spot = 2x76 nt, and the instrument is GAIIx, as P5 states.
- The specimen matches: a female from Lake Veere, December 2009, blood (record and P5).
- The submitter is ZF-screens, P5's sequencing group.

**Against.** P5 gives no accession. The runs were released in 2017, alongside P6. P6, however, calls them "previously
generated" and cites P5 as the draft assembly that used them.

**Call.** `sample_match` to P5 for SRR5235522 and SRR5235523. Confidence high.

**PE280 (SRR5235521).** HiSeq 2000, 2x151. It is absent from P5's library table. P6 says it was "previously
generated" and only reuses it. **Call:** `none found` for this run. All three runs are the same animal, so typing and
provenance are unaffected.

## Hybrids: Sto_02, Sto_03, Bur_05 (DEC11)

**Question.** P2 reports "Three individuals (two from Iceland and one from Ireland) were detected as hybrids with
American eel (one F1 hybrid and two backcrosses in the direction of European eel), determined using species-diagnostic
SNPs" but names none. Which sheet samples are they? Candidates are all 23 Icelandic and Irish eels: Ell_01-05,
Sto_01-06, Bur_01-12.

**Prediction.** Hybrids should carry more heterozygous calls with normal allele balance, on many chromosomes. They
should share alleles from the American gene pool that no pure European eel carries. They should show negative median
KING with everyone else.

**Evidence.**
- **Heterozygosity.** Only SAMN26366608 (Sto_02), SAMN26366609 (Sto_03) and SAMN26366577 (Bur_05) show excess
  heterozygosity: het_ratio 1.12, 1.17 and 1.12 against a PRJNA812038 median of 1.00, and filtered F -0.063, -0.104
  and -0.056 against 0.048.
- **Allele balance.** It is ordinary: ab_shift 0.024-0.044 and c_hom ordinary. This favours hybrid ancestry over a mixture.
- **Median KING.** Theirs are the three most negative in the cohort (-0.040 to -0.057).
- **By chromosome.** Heterozygosity relative to depth-matched peers:

  | Sample | Range | Mean |
  |---|---|---|
  | Sto_03 | 1.04-1.24 on all 19 chromosomes | 1.15 |
  | Bur_05 | 1.02-1.22 | 1.12 |
  | Sto_02 | patchy: about six chromosomes near 1.0, others up to 1.24 | 1.09 |

  This spread rules out a single regional artefact.
- **Shared private alleles** (`investigations/group_only_alleles.py`). The three share 272 sites where two or three of
  them carry an allele no other eel carries, against 2-16 for 30 random trios of ordinary eels. Pair-only sharing:

  | Pair | Pair-only alleles |
  |---|---|
  | Sto_02 - Sto_03 | 114 |
  | Sto_03 - Bur_05 | 84 |
  | Sto_02 - Bur_05 | 42 |
  | 40 random pairs | median 4 (1-9) |
  | Other Icelandic trios (Ell_01-03; Sto_01, 04, 05) | 15 and 11 |

- **Pipeline PCA** (GenomeArk plink.eigenvec, all samples). PC1 separates exactly these three (0.50-0.67; everyone
  else below zero).
- **Reviewer flag.** REV2's accepted het_f<-0.1 flag on Sto_03 (REV1 rejected it) is explained by this ancestry.

**Alternatives.**
- *Relatives?* KING among the three is 0.035-0.066 but k0 is 0.86-0.96, so opposite homozygotes are at the unrelated
  level. Bur_05 (Ireland, 2010) and Sto_03 (Iceland, 2016) are as "close" as the two Stokkseyri glass eels; shared
  ancestry fits, kinship does not.
- *Contamination?* Contamination would distort allele balance, and theirs is ordinary.
- *Another Icelandic or Irish fish instead?* None of the other 20 shows any of these signals.

**Source confirmation (DEC11, supersedes DEC4).** The initial review inferred the three identities without
the supplement. P1 Table S1 independently names Sto_03 as the F1 and Sto_02 and Bur_05 as backcrosses towards
European eel. The table and sample record both identify Bur_05 as a 2010 adult. The aggregate count of 32
non-hybrid glass eels in the paper's RDA section does not override the individual record.

**Call.** All three pass QC, remain wild and are flagged as hybrids between Anguilla anguilla and Anguilla rostrata.
The study used diagnostic SNPs. We withhold all three from the default cohort and project them in the PCA.

**Independent reviewer.** Agreed on the group and flag before Table S1 was available and raised the stage question.

## DNA quality

Screen applied to all 57 cohort samples (SPEC 6.4, 7.1), comparing within depth bands, PRJNA812038 and site groups
(`kinship/comparison_groups.tsv`, `kinship/qc_comparisons.tsv`). Allele-balance measures depend strongly on depth: the
ab_shift median is 0.039 at 8-13x and 0.019 at 15-25x, so comparisons are depth-matched.

**Damage screen.** No sample shows a damage pattern:
- Ti/Tv among skewed heterozygotes is 1.67-2.33 (median 2.02).
- C>T private counts are small (0-41).
- Transversion-only heterozygosity moves the same way in every sample (tv_delta_het_rate -0.011 to -0.002).

### Seb_03, Seb_05, Seb_06, Seb_07: fail by judgement (DEC12)

**Question.** P2 reports "Four individuals from Morocco showed higher heterozygosity (0.01161 to 0.01229) ... most
likely due to cross-sample contamination ... with contamination rate ranging from 3.4% to 6.0%. We therefore excluded
these individuals from all subsequent analyses." Which four of the seven Oved Sebou fish, and are their genotypes
usable?

**Evidence.** Exactly four Seb fish stand apart: SAMN26366602 (Seb_03), SAMN26366604 (Seb_05), SAMN26366605 (Seb_06)
and SAMN26366606 (Seb_07). Seb_01, Seb_02 and Seb_04 are ordinary.
- **ab_shift** 0.103-0.131, the four highest in the cohort. The next highest is 0.075 (Bur_02); the 8-13x median is
  0.039.
- **c_hom** 0.0061-0.0106 against 0.0018 (cohort). The rise is steady across frequency bins (`kinship/hom_bins.tsv`),
  as a mixture predicts.
- **vis_homref** raised (0.007-0.010 against 0.004).
- **het_ratio** 1.07-1.10. Filtered F -0.045 to -0.013 against 0.048.
- **By chromosome.** Heterozygosity is 4-31% above depth-matched peers on every one of the 19 chromosomes, so no
  region drives it (regional check).
- **Kinship.** The six pairs among the four hold six of the eight highest filtered KING values (0.041-0.060, cohort
  median -0.019), with lowered IBS0 (k0 0.52-0.78). They also appear as lowest-IBS0 partner for most of the cohort.
  So the distortion reaches pairwise statistics.
- **Private sites** are not raised (92-139), as expected for a same-species contaminant.
- **Other screens.** Damage screen ordinary (Ti/Tv of skewed hets 2.0-2.1). The C>T skew fraction is highest in these
  four (0.41-0.46), part of the general skew.
- **Pipeline PCA.** PC3 separates Seb_05 and Seb_07; Seb_03 sits at the opposite end with Seb_04 and Bur_05. Seb_04's
  own measures are ordinary.

**Alternatives.**
- *Population difference?* No: the other three Moroccan glass eels are ordinary.
- *Hybrid ancestry?* P2's diagnostic SNPs excluded it. Our trio shares few private alleles (21 against 2-16), and the
  allele balance is distorted, unlike the hybrids.
- *Low depth?* No: they are 10-13x, deeper than many ordinary fish.

**Call.** P1 Note S1 confirms all four identities inferred in DEC5 (updated in DEC12). **Fail by judgement:**
`excess heterozygosity with widespread allele-balance distortion (cross-sample contamination reported by the source
study)`.
- *Why not pass with concern?* The problem is documented for these data by the study that generated them, and our
  genotypes show the corresponding widespread abnormality in heterozygosity and kinship. No further check would make
  ordinary use reliable.
- *Why not pass with a note?* Both heterozygosity and kinship are materially biased.
- The cause stays the authors' attribution. "Mixed DNA" is not used as our own diagnosis.

**Independent reviewer.** Agreed on failure. The estimated fractions of mixed DNA come from simulations.

**Directional check (DEC12).** P1 Note S1 proposed two sources. Across 56 candidates the strongest matches
to minority reads were Seb_04 for Seb_03 (+15.6 percentage points) and Seb_07 for Seb_05 (+18.6 points).
Both signals span all 19 chromosomes and persist at depths 8–40 with at most 12.5% minority reads and
5–40 with at most 25%. Neither reverse comparison shows an overall excess. Seb_06 and Seb_07 have no such
clear source. The strict private-allele screen yielded too few matching sites to identify a source on its own.
See the publication note for the dosage comparison and its limitations.

### SAMN12623627 (fAngAng1, genome individual): pass with a DNA quality note (DEC13)

**Observation.** het_ratio 1.13 and filtered F -0.039. It has 593 private sites against 92-222 for others, and
ab_shift 0.061. Its median genotype depth is 8 despite a mean depth of 18 (10x library), and F_MISS is 0.18.

**Lead's first reading.** Pass with concern: an unexplained 13% excess of heterozygous calls.

**Independent reviewer's reading.** Pass with a note: a reference-ascertainment effect. The assembly was built from
this animal, so its own rare alleles are REF. Where it alone carries one, every other eel is homozygous ALT and it is
the lone heterozygote. That raises its heterozygote and private-site counts.

**Check** (`investigations/sole_carriers.py`). It is the sole carrier of the REF allele at 275 sites, against a cohort
median of 2. It is the sole carrier of an ALT allele at only 32 sites (median 92), which offers little support for a general excess of
private ALT calls. Further support:
- lowest c_hom in the cohort (0.0007);
- balanced private heterozygotes;
- pair-only sharing with the hybrids at control level (4, 9, 2), so no American ancestry;
- ab_shift ordinary for its genotype depth of 8 (8-13x peers 0.03-0.05; Burrishoole adults 0.052).

**Frequency sensitivity (DEC13, supersedes DEC6).** The median co-called heterozygosity ratio drops from
1.129 to 1.061 at 1% minor allele frequency and 1.035 at 20%. The sole-carrier result supports a contribution
from rare reference alleles. The remaining excess is unresolved. Pass with a DNA quality note. The reference
individual remains outside the default cohort (POLICY 38) and in the PCA fit.

**Reproduction.** From the repository root run
`python3 species/anguilla-anguilla/investigations/eel_diagnostics.py OUTPUT_DIRECTORY` with a new directory.
The script uses the kinship filters on 100,007 nuclear SNPs. At 20% minor allele frequency the three hybrids
have ratios 0.99–1.01 and the four suspected mixtures 1.105–1.156. In a sensitivity analysis we estimated
frequencies in the other 49 fish with at least 35 calls per site and compared against those peers.
The respective ranges are 0.97–0.99 and 1.09–1.12. These comparisons are exploratory.

### SAMN26366575 (Bur_03) and SAMN26366613 (Val_01): DNA quality notes

- **Bur_03.** c_hom 0.0065: 4.4 MAD above the other Burrishoole adults (0.0030) and 6 above the cohort. It rests on
  153 other-allele reads at 28,440 homozygous sites. Also raised: hom_mixed, vis_homref (3.1 MAD in group),
  het_ratio 1.04 and ab_shift 0.068. Its median genotype depth is 6, the lowest in the cohort.
- **Val_01.** c_hom 0.0055 against 0.0024 for 15-25x samples: 743 other-allele reads at 72,781 sites, rising with
  frequency. ab_shift 0.028 against 0.019. het_ratio 1.01 (ordinary).

Both are far milder than the Seb four, and P2's contamination screen reported only the Moroccan fish. A trace mixture
is possible but would not materially change ordinary use. Hence `DNA quality note`, not concern; both stay eligible.

**Not given notes.** Bur_02 and Bur_04 (ab_shift 0.075 and 0.066) sit within the Burrishoole adults' range (group
median 0.052; 1.2 MAD). Their other measures are ordinary. The Burrishoole adults as a group run slightly high on
ab_shift and c_hom (adult muscle, 2010). P2 reports degraded DNA among samples that failed WGBS, a group pattern rather
than an individual one.

## Kinship calibration (DEC8)

**Panel.** Nuclear panel of the 19 assembled chromosomes CM023565.1-CM023583.1 (D6). There are no sex-chromosome
labels, sex determination is described as environmental (P2), and sex is unrecorded for 56 of 57 cohort fish. So no
sex-linked or sex-associated checks were possible. No panel warnings. The QC VCF holds 100,007 biallelic SNPs on the panel.

**Calibration** (`kinship/kinship.html`, filtered KING against IBS0).
- **Ordinary pairs** (1,176 among the 49 ordinary eels): KING -0.060 to 0.021 (median -0.019), IBS0 at least 0.0125,
  k0 at least 0.82.
- **Whole panel** gives the same values.
- **DP sensitivity.** dp6/dp10 move the top pairs by at most 0.022, without changing their order of magnitude.
- **Whole-row shifts:**
  - the four contaminated Seb fish raise KING and lower IBS0 with everyone; Seb_05 and Seb_06 are the lead partner for
    most eels;
  - the three hybrids have the most negative median KING;
  - the genome individual's row is shifted by its reference effect.
- **All 82 leads** are `unrelated or distant` with no cohort effect. The highest pairs (0.04-0.066) are contamination
  pairs (both fail) and hybrid pairs (both withheld).
- Both papers describe a panmictic species, and no relatives are documented. With KING never above 0.07, no
  first-degree reading is possible.

## Provenance

- **PRJNA812038.** Places from `geo_loc_name`; coordinates are P2 Table 1's site coordinates, matched by isolate
  prefix (`paper`). P1 Table S1 supports the record years for Burrishoole glass eels (2005) and Ringhals (2008).
  The aggregate dates in P2 Table 1 differ. This does not change either locality.
- **SAMN12257744 (EU_2), DEC14.**
  - *Problem.* The record's lat_lon "24.67 N 62.50 E" with no place field puts the fish in the Arabian Sea, far outside
    the species' range.
  - *Correction.* Reversing the hemisphere gives 24.67 N, 62.50 W, in the Sargasso Sea spawning area named in P4.
  - *Support.* It lies 7 degrees from the same submission's 2014 American eel AM_2 (26.99 N 68.48 W, geo_loc_name "not
    applicable"; D4). No other single-entry error gives a plausible European eel site.
  - *Call.* Correct to Sargasso Sea, 24.6700, -62.5000, `location_basis = judgement`. Moderate-high confidence.
  - *Source check (DEC14).* P4 Table S1 identifies a Sargasso Sea larva caught in 2014 and repeats 62.50 E.
    The inferred sign correction remains necessary. The independent reviewer agreed.
- **SAMN12623627 (fAngAng1).** The draft set its record origin aside because the BioSample description mentions
  captivity. That sentence is about the species' lifespan, so the Elbe River origin (record point on the Elbe north of
  Prague) is restored with basis `record`.
- **SAMN02777865 and SAMN17394405.** Place only (Lake Veere; Grand-Lieu lake), with no coordinates in record or paper.

## Populations (DEC10) and PCA

- **Population.** One population, European eel (panmictic), for the 55 non-hybrid eels (`populations.tsv`). P2 and P3
  find no geographic genetic structure. The three hybrids are unassigned.
- **Report PCA.** 29,939 sites; 50 fitted, 3 hybrids projected, 5 failures excluded.
  - Each of PC1-PC4 explains 2.2-2.3% of variance.
  - The axes are driven by single low-depth fish: PC1 by Bur_03 and Bur_01, PC2 by Gir_04. They are not driven by
    sites, as panmixia predicts.
  - The projected hybrids sit at the centre because the fitted axes carry no American-eel signal. The pipeline PCA,
    which includes them, separates them on PC1.

## Default cohort

- **Counts.** 58 sequenced. 5 fail QC: the Hi-C library and the four contaminated Seb fish. 53 pass, all wild.
- **Exclusions.** The three hybrids and the genome individual are excluded. That leaves **49 candidates, all selected**.
  There are no `separate` links, no haploid-like animals and no insufficient-kinship flags.
- **Notes.** Bur_03 and Val_01 carry DNA quality notes but remain in the cohort.
- **Coverage.** Selected fish span all seven P2 sites (Seb 3, Sto 4, Bur 11), plus the Severn, Ringhals, Lake Veere
  and Sargasso eels.

## Independent review

Fable reviewed Q1-Q6: the Seb four, the hybrids, the genome individual, the data types, sample type and EU_2.
- **Agreed:** fail for the Seb four; named hybrid flag with roles unresolved; both data types; `wild` for all;
  EU_2 correction.
- **Disagreed with the lead's first reading:** the genome individual. Fable proposed the reference-ascertainment
  explanation, which the sole-carrier check supported, so the call became pass with a note (DEC6).
- **Raised and recorded:** the Bur_05 stage conflict, and a look at Bur_02-04 (done: note for Bur_03 only).

The subsequent review of P1 and P4 resolved the identity and stage questions. The source of each mixture remains uncertain.

## Sign-off

- **Date and reviewer:** 2026-12-21, v2-b37. Fresh review under SPEC 0.2 against baseline commit `d429668`
  (POLICY rulings 1-55).
- **Sources checked:**
  - Papers P2 (author version of P1), P3 with SI Appendix, P4, P5 with Table S1, P6, P7 and P8 with supplement.
  - ENA run reports and experiment XML (D1, D2), BioProject and companion BioSample records (D3, D4), and the NCBI
    sequence report (D6).
  - Pipeline reviews.json, the QC VCF and the GenomeArk PCA.
- **Update on 2026-12-23.** Tim approved the evidence updates and both publication figures. See DEC11–DEC14
  and the source checks above. All 49 selections stand.
- **Remaining gaps.** Dryad metadata (D5) were unavailable. No paper was found for the PRJNA1007610
  10x runs or for run SRR5235521.
- **Independent check:** Fable reviewed DEC1-DEC7 (see "Independent review"). It agreed on all but DEC6, where its
  reading (pass with note) was adopted after a confirming check. No outstanding review need.
- **Counts:**

  | Stage | Count |
  |---|---|
  | Sequenced | 58 |
  | QC pass | 53 |
  | Passing wild | 53 |
  | Candidates | 49 |
  | Selected | 49 |

- **Open decisions:** none.
- **Validation:** `python3 src/validate.py anguilla-anguilla` gives 0 errors and 0 warnings. Material notes:
  - five QC failures: the Hi-C library and the four contaminated Oved Sebou fish;
  - three hybrids and the genome individual are withheld from the default cohort;
  - DNA quality notes on SAMN12623627, SAMN26366575 and SAMN26366613.
- **Report:** I inspected the generated `report.html` (text, counts, decisions, QC table, notes for reanalysis and
  captions) and `papers.md`.
