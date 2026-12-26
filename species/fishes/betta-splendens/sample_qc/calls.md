# Betta splendens: judgement calls

Fresh review under SPEC 0.2 by v2-b7, 2026-12-21. 150 sheet samples in eight BioProjects from six papers (P1-P6).
Decisions are in `decisions.tsv`; reading notes in `papers_notes.md`. An independent reviewer (Fable) read the evidence
and rules for the consequential calls before seeing mine; its readings are recorded under each topic.

## Overview of origins

- **Wild-caught B. splendens (P1).** 16 Kanchanaburi fish "wild-caught, imported by Aquarium Glaser, 2017" (PRJEB25124)
  and six directly wild-caught VGP fish from Phetchaburi, Bang Phlat (Bangkok) and Chiang Mai (PRJEB19273), one of
  them the genome individual. Type `wild` by paper (DEC3, DEC4). Kanchanaburi provenance comes from the importer's
  stated locality as published by P1; noted in `location_notes`.
- **Captive F1 (P1).** SAMEA5858260 (fBetSpl4, SplPhe2) is "F1 of wild-caught": `captive`, parents wild-caught,
  Phetchaburi; P1 finds about 22% ornamental ancestry in it.
- **Bred lines.** Every ornamental fish (P1 US pet stores and breeders, P2 Guangzhou pet market, P3 and P5 Singapore
  ornamental and giant strains, P6 Hong Kong varieties, P2 genome fish) is `bred line` by paper (DEC6). P2's
  "wild" B. splendens (BSP1-BSP10, PRJNA809835) are farm stock "raised in fish farms for many generations" and crossed
  with domesticated fish: `bred line` by paper (DEC7). Fable agreed (high confidence).
- **"Wild betta" fish of P3 (PRJDB7253).** See below: six `wild (possible)` and two `unknown`.

## Wild betta (SAMD00177038, SAMD00177039, SAMD00177042, SAMD00177048, SAMD00177062, SAMD00177066, SAMD00177068, SAMD00177070)

Question: what origin is supported for the eight sheet BioSamples described "Wild betta <n>"?

Evidence for wild capture: P3 sequenced "Six wild (four from Thailand and two from Cambodia, respectively)" fish
(Table S8: Wild_01, 02, 03 and 06 "Thailand, Samutsakorn", Wild_04 and 05 "Cambodia, Cambodia River") and P4's ethics statement describes fin-clipping wild animals under Thai and Cambodian
law. Against: no accession links labels to Table S8 rows; the project holds ten "Wild betta" BioSamples (1-5, 11-15;
5 and 12 off-sheet, D9) against six wild fish; P3 thanks hobbyists of the "Wild Betta Club Singapore" for samples and
"wild betta" is hobby usage for non-domestic forms; P4 also handled wild B. smaragdina, B. imbellis or B. mahachaiensis
pairs, so the label covers several taxa.

Genetics (kinship/samples_stats.tsv, pairs_stats.tsv, investigations/diagnostic_alleles.py, report PCA) split the
eight into: lineage A (SAMD00177038, SAMD00177070), lineage B (SAMD00177039, SAMD00177042), lineage C
(SAMD00177062), an F1 between B. splendens and lineage B (SAMD00177066), and two B. splendens-like fish
(SAMD00177048, SAMD00177068) that fall inside the ornamental cluster of the report PCA (PC1 0.008 and 0.009, PC2
-0.096 and -0.091; US ornamental range PC1 -0.047 to -0.009) and have median IBS0 nearest the ornamentals.

P3 Fig. 1C (viewed) shows its six wild fish far from a tight domesticated cluster as two tight pairs and two single
points. The six divergent or hybrid sheet fish reproduce that pattern (two lineage pairs, lineage C, and the F1, which
should plot between domesticated fish and its lineage-B parent, as the single at about PC1 0.18 does). SAMD00177048
and SAMD00177068 would have plotted inside the domesticated cluster, where P3 shows no wild fish.

Call (DEC8, DEC9):
- SAMD00177038, SAMD00177039, SAMD00177042, SAMD00177062, SAMD00177066, SAMD00177070: `wild (possible)`,
  `type_basis = judgement`. The inferred match to P3's six wild fish favours wild capture in Samut Sakhon or Cambodia;
  hobbyist-bred stock remains plausible and the match is not exclusive (Wild betta 5 and 12 are unmeasured). The F1
  SAMD00177066 is the weakest (an F1 could be a captive cross). Moderate confidence. No location: the two countries
  cannot be assigned to individuals, so provenance is empty with the published origins in `location_notes`.
- SAMD00177048, SAMD00177068: `unknown`. Once P3's six wild fish are accounted for, only the ambiguous label remains;
  wild-caught, hobby-bred wild-type and ornamental origins stay open, and genetics alone cannot set a type. Moderate
  confidence. These two would otherwise have been default-cohort candidates.

Fable: first read all eight as `wild (possible)` (noting 048 and 068 sit nearest the ornamentals); after the PCA and
P3 Fig. 1C evidence, independently changed 048 and 068 to `unknown` and kept the six as `wild (possible)` with
moderate confidence. No disagreement remains.

## Divergent Wild betta samples (SAMD00177038, SAMD00177039, SAMD00177042, SAMD00177062, SAMD00177070)

Question: are these fish B. splendens, another species, or divergent B. splendens?

Evidence: filtered hom-ALT rate 0.479 and 0.450 (lineage A), 0.205 and 0.205 (lineage B), 0.355 (lineage C) against
0.009-0.04 for every other sample; median IBS0 0.468, 0.439, 0.190, 0.190, 0.349 against at most 0.027; KING rows
-7 to -126. Within each lineage pair, KING and IBS0 are at within-population levels (A: -0.146, 0.0035; B: -0.211,
0.0073). Lineage B is closest to B. splendens; lineage C is about equally distant from B. splendens and from A and B
(IBS0 0.28-0.38) and almost wholly homozygous (filtered F 0.96). Mapping rates of 80-83% (SAMD00177070,
SAMD00177062) fit divergent reads. Divergence is an order of magnitude beyond the B. splendens population structure in
this cohort (Kanchanaburi against other wild populations: IBS0 about 0.01-0.02).

Alternatives: (1) named other species: P4 and P2 mention B. mahachaiensis, B. imbellis and B. smaragdina, and Samut
Sakhon is the range of B. mahachaiensis, but no record or paper identifies these individuals and no independently
identified specimen of another Betta species is in the VCF, so POLICY 27 cannot be met; naming lineage A or B would be
a guess. (2) technical artefact: a lineage shared by two fish, consistent hom-ALT across all chromosomes and
lineage-specific diagnostic alleles (20,071 lineage-A and 7,994 lineage-B sites fixed in both members and absent from
all Kanchanaburi fish) do not fit contamination or mapping noise. (3) hybrids: lineage C is homozygous at 5,122 of
10,350 lineage-A sites with only 38 heterozygotes, and the pairs are not heterozygous at each other's diagnostic sites,
so none is an F1.

Call (DEC10): `flag: genetically divergent (another species or a highly structured population)` for all five; not
`other species`. Withheld from the default cohort and projected in the report PCA. SAMD00177062 formerly failed QC by
the reviewer rule (criterion 3); after POLICY 56 it passes with a DNA quality note (DEC28, below). High confidence in the
divergence, none in a species name. Fable agreed in every respect.

## Possible hybrid (SAMD00177066)

Question: is SAMD00177066 (Wild betta 1) a hybrid, a mixed sample or an outlier B. splendens?

Evidence: filtered heterozygosity 0.2047, about nine times its B. splendens peers (het_ratio 9.43); at the 7,994
lineage-B diagnostic sites it is called at 7,609 and heterozygous at 7,453 (98%), homozygous for the lineage-B allele
at 25, on all 20 primary chromosomes (heterozygous majority on 20 of 20), with mean ALT fraction 0.496 at those
heterozygotes; at lineage-A sites its allele fraction (0.088) is half that of lineage B (0.18). Allele balance is clean:
ab_low_tail 0.021, ab_high_tail 0.007, directed shift 0.001, ab_mid 0.76. Hom-ALT rate 0.021 and IBS0 0.006-0.011
against both B. splendens and lineage B.

Prediction tested: an F1 between B. splendens and lineage B should be heterozygous at nearly every lineage-B diagnostic
site on every chromosome with balanced allele depths (confirmed); a backcross would be homozygous-REF over roughly half
the genome (not seen); a mixture of two fish would give allele fractions near 0.25 or 0.75 and raised tails (not
seen, mean 0.496, clean tails); mapping artefacts would not produce lineage-specific alleles on every chromosome.

Call (DEC11): `flag: possible hybrid (F1-like cross between B. splendens and the divergent lineage of SAMD00177039 and
SAMD00177042, whose species status is unresolved)`. Convincing recent crossing (POLICY 48), withheld; the named
hybrid flag is not used because lineage B is unidentified. Wild or captive origin of the cross is unknown (type
`wild (possible)`). High confidence. Fable agreed.

## DNA quality

Screen (SPEC 6.4, POLICY 23, 47): substitution spectra, allele-balance histograms and tails, homozygote other-allele
reads, filtered, transversion and strict settings, chromosome breadth, compared within collection groups
(`kinship/comparison_groups.tsv`, `qc_comparisons.tsv`) and against the 104 samples outside the Yue-lab batch. Private
heterozygote counts are near zero everywhere because the QC VCF keeps AF >= 0.01 sites only, so private-based tests
are uninformative. No C>T excess in any passing sample (C>T/T>C heterozygote ratio median 0.96, highest 1.16); no
damage signal.

### Yue-lab T>A artefact

Observation: 19 Yue-lab samples (DRA011821 and DRA012790, NextSeq) carry excess heterozygous T>A (A/T) calls with
skewed allele depth, absent from every other collection (T>A heterozygote rate median 0.017; T>A about 11% of
heterozygotes elsewhere). In the heaviest, T>A calls are 40-71% of all raw heterozygotes and 89-98% of them have ALT
outside 35-64%; the allele-balance histogram peaks at 10-15% ALT; raw heterozygosity is 0.073-0.103 against filtered
0.023-0.044 and pipeline F is -0.07 to -0.66. The excess is on all 20 primary chromosomes (SAMD00177036 skew 0.80-0.95
per chromosome). A single substitution class at low allele fraction points to a library or sequencing artefact, not
contamination by another fish (a second genome would raise all classes and both tails, and c_hom is ordinary).

Test of usability: do standard filters remove it? For a clean sample the transversion-only heterozygote rate is
0.68-0.77 of the filtered rate (every sample outside the batch). In the heavy group it is 0.89-1.32 and the strict
setting removes further heterozygotes (SAMD00177036: filtered 0.0232, strict 0.0162; clean samples have strict at or
above filtered): artefactual heterozygotes with ALT 20-35% pass the 0.2-0.8 balance filter, perhaps 10-30% of filtered
heterozygotes. In the light group (SAMD00407020, SAMD00407021) the ratio is 0.83-0.84 and strict is not below filtered;
in SAMD00177038, SAMD00177039, SAMD00177042 it is 0.86-0.92, close to the artefact-free lineage-A fish SAMD00177070
(0.88), so the divergent lineages' own spectrum explains most of it.

Calls:
- DEC12, fail by judgement (`excess allele-imbalanced T>A heterozygotes that persist after standard filters`):
  SAMD00177036, SAMD00177037, SAMD00177043, SAMD00177045, SAMD00177046, SAMD00177047, SAMD00177056, SAMD00407022,
  SAMD00407024, SAMD00407025, SAMD00407026, SAMD00407027. The distortion is direct, genome-wide and survives ordinary
  filtering, so current genotypes are unsuitable for ordinary use; a strict re-calling might recover them. Pass with
  notes fits less well because the artefact is not removed by standard filters; concern fits worst because nothing
  further is needed to decide. SAMD00407025 (T>A share 0.40, ratio 0.92) is the borderline case. All are bred-line
  ornamentals, so the default cohort is unaffected. Reviewer calls: REV2 accepted the het_f proposals and REV1
  rejected them, one counted reviewer, below the rule bar.
- DEC13, pass with notes (`DNA quality note: raw calls carry an excess of allele-imbalanced T>A heterozygotes ...`):
  SAMD00407020, SAMD00407021, SAMD00177038, SAMD00177039, SAMD00177042.

Fable independently read the same twelve as fail by judgement (calling SAMD00407025 borderline) and SAMD00407020 and
SAMD00407021 as pass with notes; it did not address the three divergent fish. I had first leaned to pass with notes
for the whole group on the SPEC example ("standard filters remove most"); Fable's point that transversion
heterozygosity stays elevated after filtering, which I confirmed with the strict setting, decided the failures.

### SAMN26203218 (BSP8) concern

Observation: both allele-balance tails raised (ab_low_tail 0.193, ab_high_tail 0.075 against farm-group medians 0.040
and 0.008), ab_mid 0.54 against about 0.88, ab_mid_def 0.26, other-allele reads at homozygous sites rising with
cohort allele frequency (c_hom 0.018 against 0.0025), directed shift 0.129 (peers 0.02-0.04), strongest with
SAMN17222517, a P2 pet-market fish from the same laboratory (excess 0.084, gap 0.043); histogram modes near 10% and
85-90% ALT; per-chromosome skew 0.49-0.70 on all 20 chromosomes against 0.24-0.45 for BSP1. Predicted for a
within-species mixture: both tails, frequency-dependent other-allele reads, a whole-row kinship shift (median KING
-0.25 against -0.4 to -0.9 for farm peers): all seen. Filtered heterozygosity (0.0298) and call rate (0.91) are
ordinary, so filtered genotypes are not shown to be unusable.

Call (DEC14): pass with concern, `flag: DNA quality concern (allele-balance distortion in both tails ...). Check
read-level allele fractions for a second genome before use`. Fail fits less well because the filtered calls look
ordinary; a plain pass ignores a credible mixture. Fable agreed. Bred line, so no cohort effect.

### SAMEA104381745 (fBetSpl1, 10x)

Observation: the only sheet run is a 10x Chromium library (ERR3332436, "Chromium genome"); F_MISS 0.24 at 34x mean
depth (median genotype depth 19); filtered heterozygosity 0.062, about 1.4 times its VGP peers (0.044) and highest of
the wild fish; strict setting raises rather than lowers it (0.0735), so it is not driven by low-quality calls. Allele
balance is ordinary for its depth (ab_low_tail 0.049, ab_high_tail 0.014, ab_mid 0.71 against 0.73-0.78 for
Kanchanaburi fish at similar depth), Ti/Tv 1.58, T>A share 0.11, and its parent-offspring pair with SAMEA5858260
behaves as expected (KING 0.246, 21 opposite homozygotes). Reviewer calls: REV1 manual fail "high missingness for
depth" and REV2's accepted qc:f_miss>0.2 flag are both missingness reasons, not counted on 10x data (POLICY 11).

Call (DEC15): pass with a DNA quality note. Concern would need a credible risk to use; the elevated heterozygosity is
modest, survives strict filtering and its kinship behaves. Fable agreed. Stays a default-cohort member.

### SAMD00177062 (Wild betta 4, lineage C): POLICY 56 reassessment

Question: SAMD00177062 failed QC only through the former reviewer rule (REV1 manual fail "high missingness for depth";
tool proposal qc:f_miss>0.2, rejected [REV1] and accepted [REV2]). It passes both numerical criteria (F_MISS 0.303,
mean depth 19.13). After allowing for its divergent ancestry and poor read pairing, do its current genotypes show
residual distortion that rules out ordinary use? Analysis: `investigations/lineage_c_check.py` (reads the archived QC
VCF, `panel.json` and `comparison_groups.tsv`; rerun from the sample-evidence-v2 root, prints TSV, about 15 s),
with `kinship/samples_stats.tsv`, `chromosome_stats.tsv`, `het_hist.tsv`, `substitutions.tsv` and the pipeline QC report.
Comparators share instrument (NextSeq 500), 500-bp insert library, submission DRA011821 and centre: lineage A
(SAMD00177038, SAMD00177070; more divergent from the reference, hom-ALT 0.45-0.48), lineage B (SAMD00177039,
SAMD00177042), the F1 SAMD00177066 and the B. splendens-like SAMD00177048 and SAMD00177068.

Observation (REV1 confirmed): 40% of primary-panel genotypes are no-calls (raw call rate 0.602; the pipeline's
F_MISS of 0.303 uses a different denominator), the most in the cohort; 37,097 filtered genotypes (call rate 0.50)
against 53,979-58,245 for the other divergent fish. Proper pairs 64.2% (SAMD00177070 71.1%, others 87-95%), mapped
83.4% (SAMD00177070 80.1%), covered bases 311 Mb against 393 Mb for both lineage-A fish at similar depth.

How much divergence explains: some. Missingness ranks across chromosomes resemble SAMD00177070's and 11,457 of its
36,847 no-calls are shared with a lineage-A fish. Most of the excess is its own: at the 70,971 sites called in all four
lineage-A and lineage-B fish it is uncalled at 32% (other divergent fish 3-5%), and at high-MQ (>= 58) sites at 33%
(5-7%). About 19,300 no-calls have no reads (lineage A about 8,700-9,000) and about 17,500 have reads: these carry AD =
DP,0, GQ 0 and PL 0,0,0, the form of a zero-confidence reference block (15,253 at DP >= 6, against 1,536 for
SAMD00177070 and 2,114 for SAMD00177038). They lie on every chromosome at ordinary depth (Fable: median DP 16, not
clustered) and are commoner where the other divergent fish carry ALT (27% of such sites against 14% where all are
0/0; SAMD00177070 and SAMD00177038 1-3% throughout). Fable's finer split by Kanchanaburi, lineage A and B genotypes
(12% all REF, 20% B-only ALT, 25% A-only ALT, 30% both ALT; my rerun without site filters 13%, 23%, 28%, 33%) shows the enrichment follows divergence between lineages,
not this fish's own allele (at B-only sites it is called 0/0 at 62%). The mechanism (library, pairing, or lineage C's
own divergence from the reference, which panel hom-ALT rates understate) is unresolved; read-level data were not checked.

Called genotypes, tested against predictions:
- A second genome (B. splendens or lineage A) predicts other-allele reads at homozygous calls. Not seen: ALT fraction
  0.00046 at its 4,109 0/0 calls at lineage-A-only sites and 0.0002-0.0009 at other 0/0 classes (other fish
  0.0001-0.0005); REF fraction 0.0022-0.0025 at its 1/1 calls where Kanchanaburi fish are 0/0 (lineage A and B
  0.0014-0.0029); hom_mixed 0.0012 (divergent fish 0.0011-0.0013); vis_homref 0.014 (0.019-0.041).
- Heterozygote dropout predicts mixed reads at homozygous calls and residual heterozygotes concentrated in
  non-dropped segments. Not seen: hom_mixed ordinary, 107 filtered heterozygotes in 60 of 81 5-Mb windows with
  variance-to-mean 1.13 (other fish 2.0-14.3). Its near-complete homozygosity (filtered heterozygosity 0.0029, a tenth
  of the other divergent fish; filtered F 0.956) is genuine: 5,122 homozygous and 38 heterozygous calls at lineage-A
  diagnostic sites (DEC10), and Fable counted 180 1/1 and 5 0/1 at the 185 sites where no other fish carries the ALT.
  Panel sites were ascertained in B. splendens, so a distinct singleton lineage is expected to be homozygous at most.
- With so few genuine heterozygotes, background artefacts dominate the 127 raw heterozygotes at DP >= 15: ab_mid
  0.39, tails 0.14 and 0.27 (the 85-95% bins look like 1/1 calls with a stray REF read, as in SAMD00177070's
  40 and 63), skewed fraction 0.71-0.95 by class. In absolute terms it has fewer skewed heterozygotes per call (about
  190 in 37,000, 0.5%) than SAMD00177070 (about 850 in 54,000). The directed shift toward lineage A (0.27 with
  SAMD00177070, 0.19 with SAMD00177038; about 95-109 sites per split, the only two scorable partners) rests on these
  calls and its direct prediction, lineage-A reads at its 0/0 calls, fails with good power.
- Ti/Tv of heterozygotes 1.06 (SAMD00177070 1.10), transversion-only/filtered heterozygosity 0.75 (clean samples
  0.68-0.77), no C>T excess; relative depth 0.94-1.06 on every chromosome; no region drives any of this.
- Usable data: 37,097 filtered genotypes on all 20 autosomes (2,200-4,900 per chromosome), 30,865-34,050 joint
  sites with the other divergent fish, pairwise IBS0 0.28-0.38 coherent with its lineage placement.

Call (DEC28): pass with notes. `DNA quality note: about 40% of panel genotypes are uncalled, several times the other
divergent fish, mostly zero-confidence reference calls at ordinary depth on every chromosome and commoner at sites
that differ between lineages, while called genotypes show no foreign reads or mixed homozygotes and its near-complete
homozygosity appears genuine, so divergence and sharing estimates involving it are approximate`. The reviewer flag
`flag: anomalous pattern in QC review (missingness high for depth)` and the divergence flag (DEC10) stay. Pass with
concern is the nearest alternative: a tenfold, unexplained excess of zero-confidence reference calls that is not random
with respect to site class. It fits less well because the called genotypes pass every test, the enrichment tracks
divergence between lineages rather than this fish's allele, ample data remain and an unexplained mechanism alone does
not justify the middle category; a read-level check showing ALT reads at those no-calls, or a damaged gVCF, would
reopen it. Fail fits worst: no distortion of the called genotypes is shown. Moderate confidence. The fish stays out
of the default cohort by its divergence flag; it is now projected in the report PCA and its two pairs (with
SAMD00177066 and SAMD00407021) become `keep both`. Its filtered F of 0.956 makes it haploid-like under SPEC 7.5, so
`unrelated.tsv` now gives "haploid-like ... withheld until reviewed" as its reason: reviewed here, the homozygosity
is genuine for a divergent singleton lineage at B. splendens-ascertained sites, not dropout or a doubled haploid; no
`selection.tsv` inclusion is made because the divergence flag (DEC10) independently keeps it out (proposals.md 6).

Independent check: Fable (model fable), given the standard and the evidence without my reading, chose pass with notes
(about 70%; the rest on concern, none on fail), the same outcome as my draft. Its additional checks (depth and
clustering of the zero-confidence no-calls, the finer site-class split, the 185 private-ALT sites) are recorded above;
it noted that the earlier site-class contrast could be over-read as allele-linked, which I accept, and that the
possible bias of its hom-ALT rate and IBS0 is unquantified. No disagreement remains.

### Other observations

- SAMD00177068 (unknown type): ab_low_tail 0.142, about twice SAMD00177048 at similar depth, proper pairs 82.5%. Fable
  read it as an ordinary pass within the Yue batch; I agree and gave no note.
- SAMN08972859 (Fan Halfmoon plakat): pipeline F 0.79, filtered F 0.83 at 26x: an inbred ornamental, not dropout.
- Yue-lab ornamentals as a group have higher directed shifts (median 0.15) than other collections; with low depth and
  few informative sites this alone is not a sample problem (POLICY 23).
- c_hom is raised alone in SAMD00135365, SAMD00135364, SAMN23002954 and SAMN26203215 with ordinary tails: supporting
  measure only, no note.

## Genome sample (SAMEA4843593)

SAMEA4843593 (title betspl5, subject id 4616STDY7556631) is P1 Table S1 SplBan0, VGP_ID fBetSpl5, the reference
individual (reference BioSample SAMEA104381735, name fBetSpl5; Table S1 lists its SRA sample ERS3147220). Prediction:
the genome individual has almost no homozygous ALT calls against its own assembly; observed 0.0000 (one call among
filtered sites) against at least 0.009 in every other sample. Call (DEC5): `genome sample`, never a candidate. Fable
agreed. The pipeline VGP individual fBetSpl1 (SAMEA104381745) is the 10x assembly fish of P1 but not the mapped
reference.

## Kinship panel

Chromosome 9 (LR132023.3) carries dmrt1 (D11). P1 finds "only a small genomic region <30 kb within otherwise
nonsexually differentiated chromosomes (autosomes)" distinguishes ornamental males and females and lower penetrance in
wild fish; P4 places the master sex-determining locus in about 80 kb around dmrt1. With no differentiated sex
chromosome, chromosome 9 is still kept out of the primary panel whole (SPEC 7.1) as a proto-sex chromosome; the other
20 chromosomes are the autosomal primary panel (DEC1). No panel sequence lacks VCF records. The 14 unplaced scaffolds
hold about 450 SNPs and are whole-panel only. Primary and whole panels agree for the decisive pairs. GATK hard filters
alone remove 15.6% of sites: KING and IBS0 for the decisive pairs barely move between `site`, `gatkonly` and
`filtered` (Chiang Mai 0.345-0.355; Orn37-Orn38 0.209-0.230; genome individual and offspring 0.243-0.254).

## Kinship calibration

Documented pedigrees in this cohort (P1 Table S1): parent-offspring Orn37-Orn38 and Orn37-Orn39 (KING 0.218, IBS0
0.0002, k0 0.022-0.024) and Orn3-Orn29 (KING 0.121, IBS0 0.0001, k0 0.016; KING depressed because the offspring of the
strongly admixed Orn5 is far more heterozygous than its mother, 2645 against 1754 heterozygotes); full siblings
Orn38-Orn39 (KING 0.241, IBS0 0.0011, k0 0.16). Unrelated pairs within a collection: IBS0 0.003-0.01, k0 above 0.4
(Kanchanaburi: KING median -0.14, maximum 0.068, k0 0.67-1.38). Between populations KING is strongly negative
(Kanchanaburi against ornamentals about -0.6) and the divergent lineages give -7 to -126. IBS0 with k0 is therefore the
main guide; KING is read with heterozygosity. No whole-row shift except the mixture-like SAMN26203218 (above) and the
divergent and hybrid fish. DP settings (dp6, dp10) do not change any decisive call. Low-depth Yue-lab pairs (5-12x)
rest on few joint sites. Decision DEC2 cites `kinship/kinship.html`.

## Relatives

- Chiang Mai (SAMEA5858262, SAMEA5858263, SAMEA5858264; DEC17): all three pairs KING 0.32-0.355, IBS0 0.0006-0.0007
  (40-53 opposite homozygotes in about 72,000 sites), above the Chiang Mai-Phetchaburi background (KING about 0.10,
  IBS0 0.0034-0.0038); one adult and two juveniles collected together. First degree (a nest family); not one genome
  (discordance 0.31-0.37). Close relatives; SAMEA5858264 (highest depth) is kept. Fable agreed.
- SAMEA104381745-SAMEA5858260 (DEC18): 21 opposite homozygotes, k0 0.055: parent-offspring; fBetSpl1 is probably the
  father of the captive F1. Close relative; only SAMEA104381745 is a candidate.
- SAMEA4843593 and SAMEA5858261 (DEC19, DEC29) have five opposite homozygotes in 72,999 joint calls.
  Both were caught in Bang Phlat. The adult male is the mapped reference fish and the juvenile is its
  probable offspring. Of 683 filtered homozygous alternate calls in the juvenile (0.93% of 73,268 calls),
  674 have a filtered genotype in the reference fish. The reference fish is heterozygous at 669 of these
  sites and homozygous reference at five. For comparison, the Kanchanaburi fish have 2.37–3.24% homozygous
  alternate calls. For this pair, Tim applied the rationale for excluding reference parents (POLICY 38)
  to the juvenile. The close relationship to the reference affects allele counts relative to the assembly.
  Both fish retain their QC passes and population assignments.
- SAMD00177048-SAMD00177068 (DEC21): KING 0.074, IBS0 0.0029, k0 0.41: between first degree and their background
  (IBS0 0.008 or more with everyone else); part may be shared population background. `more distant relative`,
  `record`, judgement, low confidence (Fable: more distant or uncertain leaning weaker). Neither is a candidate.
- SAMN14784700-SAMN14986802 (DEC22): P2 and both records say the two genome fish are from the same F2 brood, but an
  exploratory run that still included the Hi-C library gave KING -0.25 and IBS0 0.0076, and the pipeline KING is
  -0.193. Hi-C reads may distort genotypes; `uncertain`, leaning weaker, judgement. SAMN14986802 fails as non-WGS
  (DEC16), so nothing depends on it.
- SAMD00407022-SAMD00407024: only 4,441 joint sites, IBS0 0.0007 but KING 0.059 and negative pipeline KING; both fail
  (DEC12). `uncertain`, judgement, no cohort effect.
- SAMN17223062-SAMN17223063: KING 0.176 with k0 0.19 (full-sibling-like IBS0 0.0014) inside a large Guangzhou HMPK
  family; `uncertain` leaning first degree (`separate`), judgement. Bred line, so only the PCA fit is affected.
- Ornamental and farm families (DEC23): 31 close-relative pairs in total, mostly Guangzhou HMPK sibships, the US
  ornamental trio and quartet and convention-bought sisters (Orn22-Orn23), farm sibships (BSP3-BSP4, BSP5-BSP9,
  BSP7-BSP9) and two Yue elephant-ear fish (SAMD00177058-SAMD00177064, 2 opposite homozygotes in 13,649 sites). A
  captive F1 (SAMEA5858260) is a more distant relative of the farm fish BSP10 (KING 0.141, k0 0.26), consistent with
  its ornamental ancestry. No duplicate genomes anywhere: the highest KING is 0.355 with discordance above 0.3.

## Default cohort

The default cohort contains 18 of 21 candidates (DEC30). The 16 Kanchanaburi fish have no close relatives
among themselves (maximum KING 0.068). Phetchaburi and Chiang Mai contribute one individual each.
SAMEA5858264 represents the Chiang Mai family, with SAMEA5858262 and SAMEA5858263 excluded as close relatives.
The reviewed exclusion of SAMEA5858261 in `kinship/selection.tsv` (DEC29) leaves Bang Phlat unrepresented.

The genome individual, captive F1, bred lines, two Wild betta fish of unknown origin, five divergent fish
and possible hybrid are ineligible.

## Populations

Assigned (DEC26, populations.tsv): Kanchanaburi wild (16); Chiang Mai and Phetchaburi wild (4), merged because P1
finds them "clearly closest" and we hold only one Phetchaburi fish and one Chiang Mai family; Bang Phlat wild (2),
kept apart because P1 places it as an outgroup with ornamental introgression; Bangkok farm wild-type stock (10),
which P2 and our PCA place between ornamentals and wild fish; domesticated ornamental betta (109), one domestication
with interbred breeds. Unassigned: SAMEA5858260 (captive F1 with about 22% ornamental ancestry), SAMD00177048 and
SAMD00177068 (unknown origin; genetically ornamental-like, but assigning them from clustering would prejudge their
origin), the five divergent fish and the F1 hybrid.

## Report PCA

107 fitted samples, 9,206 sites; PC1 13.1% separates Kanchanaburi from ornamentals with the other wild and farm fish
between; PC2 6.8%. Projected: the five divergent and one hybrid fish and 23 relatives set aside under SPEC 11.1
(SAMEA104381745 is projected because the tie with its offspring SAMEA5858260 breaks to the lower accession). The
projected divergent fish sit at PC2 0.20-0.33 (lineage B highest), the hybrid between them and the B. splendens fish.
SAMD00177062 (lineage C), projected since its POLICY 56 pass (DEC28; PCA refitted 2026-12-23 with the fit unchanged at
107 samples and 9,206 sites), is called at 5,331 of the 9,206 PCA sites and lies nearer the centre (PC1 0.018, PC2
0.101); with that many missing sites its projected position is not comparable with the other divergent fish.

## Other notes

- SAMN14986802: the sheet run SRR11828901 is the Hi-C library ("Hi-C Illumina paired-end sequencing data", D5; P2:
  "the other fish for Hi-C and BioNano data"): `non-WGS: Hi-C/Chicago`, fails (DEC16); SRA's WGS strategy is wrong.
  Removed from kinship; the roster change was rerun.
- SAMN07955939: two short-insert Giant libraries (800 and 500 bp; P6 Table S1), conventional WGS.
- Laboratory crosses flagged (DEC24): SAMN23002961, SAMN23002970, SAMN23002971 (P1 trio and quartet offspring) and
  the P2 genome fish SAMN14784700, SAMN14986802 (F2 of a deliberate cross).
- Within-species ornamental admixture that P1 reports is kept as plain notes (SAMEA5858260, the two Bang Phlat fish,
  SAMEA104381745, and the "strongly admixed" Orn21 as an `introgression:` note). Ornamental fish carry 5-7% of
  lineage-B diagnostic alleles (investigations/diagnostic_alleles.py), consistent with the B. imbellis and
  B. mahachaiensis introgression P1 and P2 report; not noted per fish (bred lines, no routine search).
- Investigation script: `investigations/diagnostic_alleles.py` (rerun from the sample-evidence-v2 root; reads only the
  archived QC VCF, panel.json and comparison_groups.tsv; prints TSV).

## Sign-off

- Date 2026-12-21; reviewer v2-b7; baseline commit d429668 (coordinator-given); SPEC 0.2, POLICY rulings to 55.
- Sources checked: P1-P6 full texts and supplements (P6 supplementary tables obtained this review; P4 Table S1 not
  readable from its docx), ENA run reports for all eight BioProjects (D1-D8), off-sheet PRJDB7253 BioSamples (D9),
  assembly sequence report (D10), dmrt1 Gene record (D11), congen-metadata records and pipeline QC. No paper is
  missing. Remaining gaps: no key links P3's "Wild betta" labels to Table S8 rows (the inferred match rests on
  genetics and P3 Fig. 1C); the divergent lineages cannot be named without an identified reference specimen;
  BSP8's mixture needs a read-level check.
- Independent check: Fable reviewed the consequential calls (Wild betta types, species identity, hybrid, farm-fish type,
  DNA quality outcomes, relationships, genome sample, Hi-C data type) from the evidence and rules; its readings and the
  one change it prompted (T>A failures) are recorded above. No outstanding disagreement.
- Original review counts (2026-12-21): sequenced 150; QC pass 136 (14 fail: 12 T>A judgement failures, SAMD00177062 by rule, SAMN14986802 non-WGS);
  passing wild or possibly wild 27 (22 wild, 5 wild (possible)); candidates 21; selected 19.
- Originally open: DEC20 (settled by DEC29) on whether the genome individual's offspring SAMEA5858261 should be withheld like trio parents.
- Validation: `python3 src/validate.py betta-splendens` gives 0 errors and 0 warnings. Material notes: 12 judgement failures rest on a batch artefact (DEC12); the initial cohort was 84% Kanchanaburi. Report built and inspected (report.html text, decisions, QC, figure captions and counts; papers.md).
- Reassessed: POLICY 56 (judgement), 2026-12-23, v2-p56-11: SAMD00177062 (Wild betta 4, lineage C), a former reviewer-dependent rule failure (REV1 fail "high missingness for depth"), is pass with notes (DEC28; no decision superseded, DEC10 divergence flag unchanged): its 40% no-calls exceed the other divergent fish mainly through zero-confidence reference calls at ordinary depth on every chromosome, while called genotypes show no foreign reads, no dropout and genuine near-complete homozygosity (investigations/lineage_c_check.py); its two pairs `not needed` -> `keep both`; PCA refitted (fit unchanged, 107 samples, 9,206 sites; SAMD00177062 now projected); QC figure caption updated; independent Fable review agreed (pass with notes, alternative concern rejected); validation 0 errors, 0 warnings; report rebuilt and inspected; counts sequenced 150, QC pass 136 -> 137, passing wild or possibly wild 27 -> 28, candidates 21 and selected 19 unchanged (default membership unchanged); DNA quality 6 -> 7 pass with notes, 1 concern, 14 -> 13 fail; DEC20 was still open at reassessment.
- Human review, 2026-12-26 (DEC29, DEC30). Tim excluded the Bang Phlat juvenile. QC remains 137 pass and 13 fail. The default cohort has 18 fish, including 16 from Kanchanaburi. No open decisions remain.
