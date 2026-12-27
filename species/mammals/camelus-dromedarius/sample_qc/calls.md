# Camelus dromedarius: judgement calls

Fresh review by v2-b19, 2026-12-21, baseline d429668. 109 BioSamples from 17 BioProjects, mapped to GCA_036321535.1
(mCamDro1.pat). Decisions are in `decisions.tsv`; reading notes and quotes in `papers_notes.md`.

## Sample type (DEC1)

**Question.** Is any sequenced dromedary wild, possibly wild or captive rather than bred line?

**Evidence.** The dromedary is a domestic species whose wild form is extinct (P8, P12, P7); the only feral population
the sources mention is in Australia (P8) and no sample comes from there. Every source describes owned or farmed
animals: owners' herds in Oman, Kuwait and Saudi Arabia (P1, P2, P3), racing camels kept on ranches (P4), private US
and Qatari owners (P6), owners, a breeding centre and farms (P7), a riding school (P8), owners and farmers in Iran
(P12), research stations (P13), a slaughterhouse animal of the Targui breed (P15), a Qatari breeding farm (VGP
records), and hybrid offspring of two domestic species (PRJNA808262 records).

**Call.** All 109 are `bred line` with `paper` or `record` basis. No competing origin is plausible: free-ranging
Iranian herds (P13 Discussion) are still owned stock. The two recorded dromedary x Bactrian hybrids are captive-born
crosses of two domestic species, so rule 1 of SPEC 6.1.2 also gives `bred line`. Sample_192 (SAMN06759211) stays bred
line whatever its ancestry. The default cohort is therefore empty (DEC17): no wild samples exist to select. Confidence
high; the independent reviewer agreed.

## Provenance (DEC2)

A domestic camel has no documented wild founding population, so `location`, `latitude` and `longitude` are empty for
every sample and `location_basis` is `none` (SPEC 6.5: only a facility, holding place or provider known). The sampling,
herd, farm, station or slaughterhouse place, and the breed or population where a paper gives one, go in
`location_notes`. Record coordinates exist for the Targui animal (El Golea slaughterhouse) and the VGP trio parents
(the breeding farm); both describe holding places and are not used. Varis has parents from different places (Canary
Islands, North Africa), which would also leave the fields empty. No map is shown.

## Matching samples to paper rows (DEC16 and attention notes)

- **PRJEB67314 (P1).** 30 BioSamples named 1-30 against 29 animals with IDs S65-S121 and no accessions. An order-
  preserving depth alignment fits names 2-30 to S65-S121 (ratios 0.97-1.03) and leaves SAMEA114604919 (name 1)
  without a row, but nothing confirms it. Everything used (owned Omani camels, hair-bulb DNA, northern Oman) is shared
  by every plausible match, so no field depends on the mapping and no governorate is assigned.
- **PRJEB66318 (P2, P3).** Exact or prefix matches for 18 names; Camel-DNA-1, -3, -4 (SAMEA114626139-41) are named only
  in P3 Table S10 and are probably P2's Hadana camels (same count and depth order). The Hadana label appears only in
  `location_notes` as inferred.
- **PRJEB82798 (P4).** P4 Table S1 (obtained 2026-12-23) lists the 11 new Omani racing camels as Racing_1-3 and
  Racing_5-12, the sheet names exactly; matched by name.
- **PRJEB15365 (P6).** US names match exactly; the five Qatar records (QA45, QA48, QA49, QA69, QC70) match P6's QA1-QA5
  by country and count only.

## Data types (DEC3, DEC4)

- **SAMN04455907 (Targui).** The sheet uses only the Nextera mate-pair runs (NMP3 3-5 kb, NMP8 8-10 kb; P15 Methods
  and the ENA design descriptions). `WGS: mate pair`, basis paper, note `mate pair`. It fails by rule (missingness
  0.57, depth 3.2x); the mate-pair exception leaves REV1's missingness proposals uncounted, which changes nothing.
  It has no genotype passing the filtered setting and no scorable partner, so it also carries
  `flag: insufficient kinship information`; its identity and relationships cannot be assessed.
- **SAMN03365963 (Drom820), judgement.** Two ordinary WGS runs (P7) plus SRR8352543 from PRJNA510735, labelled
  LibrarySelection `PCR`. P11 Table S1 shows SRR8352543 is a BAM of this animal's trimmed reads mapped to Bactrian Y
  contigs (48.7 Mb, 0.1% of its bases), and the experiment describes a "whole-genome seq. library". It is a subset of
  shotgun reads, not amplicon or capture data, so the sample stays `WGS`. SRA strategy/selection fields cannot decide
  alone (SPEC 6.3). Confidence moderate-high; the independent reviewer agreed.
- **PRJNA276064 samples.** Each sheet entry combines the raw-read run and the aligned-read run of the same library
  (P7 Supplementary Data 1). The same reads enter twice; duplicate marking absorbed them (duplicate rates 40-45%,
  mean depth 10.8-17.2x for 46-68 Gb), and their allele-balance diagnostics are ordinary. Kept as WGS with an
  attention note.
- **SAMN03000646 (BGI).** Only short-insert libraries (170 and 800 bp) are on the sheet; WGS.

## DNA quality (DEC5, DEC18)

All 108 samples with filtered genotypes were screened with `kinship/samples_stats.tsv` (allele balance, other-allele
reads at homozygotes, heterozygote ratios, private/shared allele-balance tails, substitution spectra, hom-ALT rate)
against the species and two comparison groups (`kinship/comparison_groups.tsv`: the 30 hair-bulb samples of
PRJEB67314; the nine Iranian samples).

**SAMEA114604943 (PRJEB67314, name 25): fail by judgement.** Against its 29 same-study peers (hair-bulb DNA, same
platform, 8.1-22.2x) at 8.6x: filtered heterozygote rate 0.215 (peers 0.121-0.157), heterozygote-count ratio 1.565
(peer maximum 1.047), allele-balance shift 0.163 (peer maximum 0.048; 19 scaled MADs above the group median),
`ab_mid_def` 0.42, low and high tails 0.166 and 0.068, `shared_ab_out` 0.234, all species maxima; other-allele reads at
homozygotes rise with cohort frequency (`c_hom` 0.0050 against a project median of 0.0008); hom-ALT rate depleted
(0.042 against 0.072-0.089); median KING +0.059, the species maximum, so it is the highest-KING partner of about 90
animals from every collection. Prediction checked: a regional cause would concentrate the excess; instead the
heterozygote rate is 1.19-1.55x the project median on all 36 autosomes and the imbalanced share is raised on each
(`chromosome_stats.tsv`). Alternatives: depth (peers at 8.1-8.7x are ordinary), hybrid ancestry (one heterozygote among
8,281 callable Bactrian-associated markers), population structure or admixture (would give balanced heterozygotes and would not raise
sharing with every population), DNA damage (private sites ordinary; the excess sits at shared sites; the C>T skew
fraction rises with every class). The pattern fits DNA from more than one camel (plausible for pooled hair bulbs) but
no mixture is documented and no donor is identified, so `qc_problems` names only the observed abnormality:
"excess heterozygosity with widespread allele-balance distortion". The genotypes are unsuitable for ordinary use now;
a donor search or reads from a fresh sample could explain it but would not rescue these calls. Independent reviewer:
fail by judgement, high confidence, same wording, keep "mixed DNA" to this file. Its 90-odd pair leads are background
(`pairs.tsv`, outcome `not needed`).

**SAMN07962211 (TrD) and SAMEA117485875 (Racing_8): pass with notes (DEC18).** `c_hom` 0.0163 and 0.0112 against a
cohort median of 0.0013; in `hom_bins.tsv` the other-read fraction rises smoothly across all 20 frequency bins to about
2% (TrD) and 1.5% (Racing_8) at common alleles, a low-level mixture pattern. At 33.6x and 20.1x such a fraction cannot
create heterozygous calls: heterozygosity (TrD 0.165 against Yazd 0.171; Racing_8 ratio 1.07), the allele-balance
tails (about 2% high tail) and median KING are ordinary. A `DNA quality note:` records the finding; no concern.

**Others.** No other sample departs materially from its comparison group. High filtered F in the Awarik camels
(0.24-0.39) at about 20x reflects a homozygous population (P2 finds them a distinct, inbred group), not dropout. Low F
in the Iranian samples and very low F in the hybrids reflect Bactrian ancestry with balanced allele ratios (next
section). The hair-bulb samples have slightly higher skewed-heterozygote fractions than the deep blood samples,
consistent with their lower depth; no sample shows a C>T excess among private or skewed calls beyond its group.

## Hybrid ancestry (DEC6, DEC7, DEC8, DEC9)

No Bactrian camel is in the cohort. Reproducible test: `investigations/bactrian_markers.py` (reads the QC VCF;
autosomes; INFO/DP 0.25-2x median; genotypes DP >= 8, GQ >= 20). Markers are sites where both recorded hybrids,
SAMN26082892 (Hybrid3) and SAMN26082893 (Hybrid4), are heterozygous and the 98 non-Iranian, non-hybrid dromedaries
carry no ALT allele among at least 40 calls: 15,530 sites. Controls: 27,119 sites polymorphic in those dromedaries.

| sample | called markers | het | hom marker | hom ref | marker-allele tracts |
|---|---|---|---|---|---|
| SAMN26082892 Hybrid3 | 15,530 | 100% | 0 | 0 | all 36 autosomes |
| SAMN26082893 Hybrid4 | 15,530 | 100% | 0 | 0 | all 36 autosomes |
| SAMN06759211 Sample_192 | 15,162 | 72.6% | 17.0% | 10.3% | 1,479 Mb on 36, longest 114 Mb |
| SAMN06759212 / 06759214 | 14,889 / 14,988 | 7.5% | ~0 | 92.5% | 144 / 122 Mb on 12, longest 35 / 18 Mb |
| SAMN06759213 / SAMN25390691 | 15,104 / 14,646 | 9.8% | ~0.1% | 90% | 228 / 229 Mb on 22 / 21, longest 55 Mb |
| SAMN07962184 YaD | 15,498 | 6.5% | 0 | 93.5% | 108 Mb on 14, longest 23 Mb |
| SAMN07962211 TrD | 15,444 | 5.7% | ~0 | 94.3% | 93 Mb on 15, longest 17 Mb |
| non-Iranian controls (4 tested) | 14,400-15,507 | 0 | 0 | 100% | none |

(Tracts: windows of 20 consecutive called markers with at least 80% marker alleles, merged.) On markers defined by
one hybrid, the other is heterozygous at about 91%. The same marker definition applied to the Omani hair
sample SAMEA114604943, excluded from marker selection, gives 8,280 homozygous reference calls and one
heterozygote. The four non-Iranian controls in the table helped define the markers.

- **SAMN26082892, SAMN26082893 (DEC6).** Direct identification by record ("the offspring of dromedary and Bactrian
  camels"), corroborated by genetics: heterozygous at every marker on every autosome, filtered F -2.33 and -2.45 with
  balanced allele ratios (`ab_shift` 0.007, 0.005), so not mixed DNA. Bactrians in Iran are domestic (P14). Note
  `flag: hybrid between Camelus dromedarius and Camelus bactrianus`; type bred line; `other_problem` none (a hybrid
  is not another species). Confidence high.
- **SAMN06759211, Sample_192 (DEC7), inferred.** P12 reports Bactrian introgression "at least in one dromedary" of its
  four Iranian dromedaries without naming it. Prediction: that animal should carry the hybrids' non-dromedary alleles
  in long tracts and stand apart from the other three. Result: about half its marker-site alleles are non-dromedary,
  in tracts on all 36 autosomes covering 1,479 Mb, with high proportions of homozygous marker calls
  (CM070328.1, 304 of 353; CM070336.1, 340 of 454) and fewer elsewhere (CM070330.1, 193 hom-ref and 188 heterozygous): a multi-generation
  cross (an F2-like mosaic), not old introgression. The other three P12 animals carry markers at 7.5-9.9% only.
  Alternatives: kinship to the hybrids cannot place markers absent from 98 dromedaries on every chromosome; mixed DNA
  is excluded by balanced allele ratios (`ab_shift` 0.005, normal `c_hom`); batch is excluded because the three
  batch-mates lack the pattern; mapping artefacts would affect every sample. The identification route is comparison
  with record-identified specimens (the two hybrids) plus the paper's group statement (POLICY 10); the comparison
  specimens are themselves hybrids, so the donor lineage is identified as Bactrian through their records and P12, not
  through pure Bactrian genomes. Flag `hybrid between Camelus dromedarius and Camelus bactrianus` rather than
  `possible hybrid`, because the donor's species is not unresolved. Confidence moderate-high. Independent reviewer: same
  flag, moderate-high.
- **Other Iranian dromedaries (DEC8).** SAMN06759212/06759214, SAMN06759213/SAMN25390691, SAMN07962184 and SAMN07962211
  carry marker alleles at 5.7-9.9% of sites, almost all heterozygous, 72-87% of them in dense tracts (93-229 Mb on
  12-22 autosomes). Within a tract they carry the non-dromedary haplotype at most markers, which Iranian-private
  dromedary variation would not produce at sites where both hybrids are heterozygous; so these are introgressed
  tracts, consistent with hybridisation being "commonplace" in Iran (P7). These genomes carry the marker allele at a minority of sites, almost
  always in heterozygous calls. We record introgression under POLICY 48. Timing remains uncertain.
- **Sample_199 and ID2 (DEC20, settling DEC9).** Tim retained the introgression note for both records of this
  genome (DEC13). Sample_199 carries the marker allele at 1,495 of 15,104 callable sites (9.9%), ID2 at
  1,441 of 14,646 (9.8%). Only 13 calls in each are homozygous for that allele. The pattern resembles the
  other introgressed Iranian genomes and falls well short of Sample_192.
- **Sensitivity to gaps.** The apparent 55 Mb run on chromosome 14 includes a gap of about 10 Mb between
  called markers. After merging the dense windows described above, split each span wherever consecutive
  called markers are more than 2 Mb apart. The longest remaining span anywhere in Sample_199 is 11.1 Mb
  (13.5 Mb in ID2), compared with 14.9 Mb in Sample_194. This check illustrates uncertainty about tract
  continuity on the thinned panel. It does not establish a tract boundary or date a cross.

## Kinship calibration (DEC10)

Panel: autosomes CM070310.1-CM070345.1 (chromosomes 1-36, NCBI sequence report D4); X CM070346.1 and Y CM070347.1
sex-linked (Y has no SNP in the QC VCF, so it contributes nothing); MT organellar. X behaves as X: recorded males
have X heterozygosity 0.04 and relative depth 0.47, females 0.112 and 1.0. 80,533 sites pass the filtered setting;
108 of 109 samples have scorable partners (SAMN04455907 has none).

Calibration from `kinship/kinship.html` and `pairs_stats.tsv`: excluding SAMEA114604943 and the three hybrids, 5,356
pairs have median filtered KING -0.049 and IBS0 0.032; the 99th percentile is 0.017. Above it: six same-genome pairs at
0.496-0.499 with 0-1 opposite homozygotes, then 0.126 (SAMEA115577328-SAMEA115577329) and 0.121
(SAMEA114626142-SAMEA114626146), then three Awarik pairs at 0.072-0.077 and nothing else above 0.05. No non-hybrid
pair lies between 0.13 and 0.49, so no first-degree relatives are supported. The two pairs at 0.12-0.13 (IBS0
0.011-0.014, about 40% of background) read as second-degree (`more distant relative`, record); the Awarik pairs at
0.07-0.08 sit above the within-Awarik background (median about 0.02 over 21 pairs) and are recorded as weaker ties with
low confidence. Whole-row shifts: SAMEA114604943 (positive, DNA quality) and the hybrids and Sample_192 (negative
against dromedaries, positive among themselves, from shared Bactrian ancestry). The whole panel agrees: same-genome
pairs 0.497-0.498, second-degree pairs 0.122-0.132. Values are stable at dp6_gq20 and dp10_gq20.

## Same genomes (DEC11-DEC15)

Identity standard: broad overlap, KING about 0.5, more than 99% of heterozygotes shared, 0-1 opposite homozygotes,
stable under depth settings. A parent-offspring or full-sib pair would share far fewer heterozygotes (the closest
non-duplicate pairs share 45-46%). Twins are rare in camels and none is documented; none of the records conflict.

- **SAMN03252735 (Varis) and SAMN03365959 (Drom800), DEC11.** Records match: both carry isolate Drom800, date
  2013-01-13 and Eithental, Austria; P7 gives Drom800 the alternate ID "Waris", the animal of P8; P7's raw run for
  Drom800 has exactly the bases of Varis run SRR1693815. Genotypes identical (1 opposite homozygote of 67,375 sites).
  Keep SAMN03252735 (31.4x over 17.2x).
- **SAMN06759212 (Sample_194) and SAMN06759214 (Sample_200), DEC12.** Identical (0 of 47,159; 10,049 of about 10,080
  heterozygotes shared). P12 called them close relatives (KING 0.3205, zero-IBS 0.0002) on a Bactrian reference, and
  P14 used both as different animals; P12's scale is inflated or compressed relative to ours (its 0.1775 for 199-200
  is background here), so its value does not contradict identity. Both records say female, Iran, Ardabili; the labels
  differ with no documented history: `compatible` (POLICY 51). Keep SAMN06759212 (15.9x over 13.1x). The independent
  reviewer agreed.
- **SAMN06759213 (Sample_199) and SAMN25390691 (ID2), DEC13.** Identical (0 of 45,060). P14 sequenced ID2 as a new
  Iranian dromedary while reusing Sample_199 as ID3; blood for both came from the same group's Iranian camels. ID2's
  record has no sex or locality; nothing conflicts: `compatible`. Keep SAMN06759213 (16.0x over 13.4x).
- **SAMEA117485871 (Racing_3), SAMEA117485876 (Racing_9), SAMEA117485877 (Racing_10), DEC14.** All three pairs
  identical (0 opposite homozygotes, KING 0.496-0.498). Same collection date and country, no sex; labels differ:
  `compatible`. P4 excluded two racing samples for IBS > 95% and one for low call rate, which fits these duplicates and
  Racing_3's lower depth (11.2x). Path: SAMEA117485871-SAMEA117485877 keeps SAMEA117485877, then
  SAMEA117485876-SAMEA117485877 and SAMEA117485871-SAMEA117485876 keep SAMEA117485876; the final representative is
  SAMEA117485876 (21.4x). Update 2026-12-23: P4 Table S3 (per-sample FROH of the analysed set) omits exactly
  Racing_3, Racing_10 and Racing_11, so P4's three exclusions are the three copies failed here (DEC14, DEC15
  confirmed; no new decision).
- **SAMEA117485872 (Racing_5) and SAMEA117485878 (Racing_11), DEC15.** Identical; `compatible`; keep
  SAMEA117485872 (21.0x over 20.9x).

## Hybrid pairs (uncertain)

- **SAMN26082892 and SAMN26082893.** KING 0.383 with 447 opposite homozygotes of 43,972 sites and 20,252 shared
  heterozygotes, most of them species differences carried by both. KING-robust assumes one population, so shared
  Bactrian ancestry inflates it; not one genome (hetconc 0.81), parent-offspring unlikely (447 opposite
  homozygotes), siblings neither shown nor excluded. `uncertain`, low confidence, `cohort_effect none` (both are
  flagged hybrids of a bred line, outside any default cohort).
- **SAMN06759211 with SAMN26082892 (0.241) and with SAMN26082893 (0.260).** Same inflation from shared non-dromedary
  tracts; over 1,000 opposite homozygotes each. `uncertain`, low, `none`.

## Default cohort, PCA and populations (DEC17, DEC21)

No sample is wild or possibly wild, so `unrelated.tsv` has no candidates and the default cohort is empty by
derivation, not by exclusion. Sequenced 109; individual WGS of the species 109; QC pass 101 (fails: one mate-pair-only
sample, one judgement failure, six duplicate copies); passing wild 0; selected 0.

The report PCA fits the 98 passing non-hybrid samples (33,585 sites) and projects the three flagged hybrids. PC1
(4.0%) separates the seven Awarik camels; PC2 (2.5%) runs from Kuwaiti and Saudi to Omani camels; PC3 (1.6%) separates
four Omani camels of PRJEB66318 (S26, S42, S43, S45). This matches P2 and P4. Tim separated the seven Awarik camels
(PRJEB66318) as their own population (DEC21). They occupy PC1 scores of 0.306–0.368, while the next highest
score is 0.020. P2 also distinguishes them on PC1. The other 83 Arabian Peninsula samples remain together
and 19 samples remain unassigned. Membership counts include all records before QC and duplicate removal.

## Independent review

A Fable reviewer, given the rules and evidence but not these calls, answered six questions (2026-12-21):
DNA quality of SAMEA114604943 (fail by judgement, same wording, high confidence); hybrid flags for the two recorded
hybrids and Sample_192 (agreed; it re-ran the marker test and a contiguity analysis, reproduced here); introgression
notes for the other Iranian samples (agreed, low-moderate, and suggested Tim decide the Sample_199 case: DEC9); the four
same-genome sets with the same representatives (agreed, high); all samples bred line (agreed, high); data types for
SAMN04455907, SAMN03365963 and the PRJNA276064 double runs (agreed); the Hybrid3-Hybrid4 relationship uncertain
(agreed). Tim resolved DEC9 in DEC20.

## Sign-off

- Date 2026-12-21; reviewer v2-b19; baseline commit d429668 (POLICY rulings up to 55 applied).
- Sources checked: all 17 BioProjects traced; source papers read for 14 (P1-P4, P6-P8, P10-P15) with supplements where
  archived; P5, P9 and P16 read and rejected as reuse; ENA run reports and experiment XML, NCBI BioProject records and
  the assembly sequence report. P2 and P4 were supplied by a person on 2026-12-20. P4 Supplementary Table S1
  was obtained on 2026-12-23 (see update below). Gaps: no paper found for PRJNA808262 (hybrids) or the VGP trio-parent
  projects PRJNA1141624/PRJNA1141699; P1 gives no per-sample link between its S-IDs and the 30 BioSamples.
- Independent check: a Fable reviewer read the evidence and rules for the six consequential questions and agreed with
  every call; it suggested a human decide DEC9.
- Counts: sequenced 109; individual WGS of the species 109; QC pass 101; passing wild 0; candidates 0; selected 0.
  The default cohort is empty because the species is domestic (wild form extinct).
- Open decisions: none. DEC20 and DEC21 record human review of ancestry and populations.
- Validation: `python3 src/validate.py camelus-dromedarius` reports 0 errors and 0 warnings.
- Material warnings and caveats: the Targui genome fails only because the sheet omits its PCR-free runs; the PRJNA276064
  sheet entries double-count reads (proposals.md).
- Report: `report.html` and `papers.md` regenerated and inspected (usable-sample summary, collections, decisions,
  QC failures and flags, QC, heterozygosity, PCA and relatedness figures, populations, notes for reanalysis).
- Updated: new papers (P4), 2026-12-23, f-13: P4 Supplementary Tables S1-S11 filed; Table S1 matches the 11 PRJEB82798 BioSamples by name (was by count) and Table S3 shows P4's three excluded racing samples are Racing_3, Racing_10 and Racing_11, the copies failed under DEC14/DEC15 (confirmed); racing status added to PRJEB75021 notes and Dhofar mountains to six PRJEB66318 notes; no change to calls; counts unchanged.
