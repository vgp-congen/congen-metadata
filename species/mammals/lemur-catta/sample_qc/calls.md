# Lemur catta: judgement calls

Fresh review under SPEC 0.2 by v2-b83, 2026-12-22. Twelve sheet BioSamples are four animals: two zoo ring-tailed
lemurs from Cagan et al. 2022 (P1) sequenced as five libraries each, one Kuderna et al. 2023 sample (PD_0620) and the
mapped-assembly reference specimen mLemCat1. None is wild or wild (possible), so the default cohort is empty.

## Sources and BioProject links

**PRJEB32376 (sample_match, DEC2).** P1's data statement names EGA (EGAD00001008032), not this ENA project, so the
link rests on independent matches: the project title and description are P1's design (cross-species somatic mutation
rates from laser-capture microdissected colonic crypts); eight sheet titles are P1 sample IDs verbatim
(Supplementary Table 2: crypts RTLD0001b_lo0010-0013, RTLD0001d_lo0004 and _lo0006, matched normals
RTLD0001b_lo0016 and RTLD0001d_lo0011); Wellcome Sanger submitter (P1's CASM group); HiSeq X Ten 150 bp pairs (P1:
"Illumina XTEN and Novaseq 6000 ... 150 base pair (bp) paired-end reads"); ENA yields of 112.7-125.9 Gb per listed crypt
(44-49x on P1's 2.56 Gb reference) against P1's median depths of 45-51; release 2020-21, paper 2022. Two samples are
in no P1 table: SAMEA5533100 (RTLD0001d_lo0001) and SAMEA5533102 (RTLD0001d_lo0003). They share the RTLD0001d
prefix, library plate DN531410W and genome with P1's RTLD0001d samples; P1 excluded 41 of 249 crypt samples by
somatic-mutation filters and lists only the retained ones, so these are most likely excluded crypts. Confidence: high
for the project, moderate for the two unlisted samples' role (their tissue type is unknown; noted per sample).

**PRJEB59576 (bioproject_link, DEC3).** The project title names "Kuderna et al., 2023" and P2 describes NovaSeq
paired-end sequencing to at least 100 Gb; the run (125.9 Gb, NovaSeq 6000, IBE CSIC-UPF, public 2023-06-01) fits. P2's
own data statement names PRJEB49549 instead, and its per-sample table (Data S1, P3) could not be obtained, so PD_0620's
row is unconfirmed. Companion papers named in the project description (Gao, Hamp et al.; Sørensen, Harris et al.)
were not read; P2 is the catalogue that describes generating the sequence data. ENA records the run as SINGLE layout
with no library name or protocol, though P2/P4 describe paired-end reads and the pipeline mapped it as pairs
(97.35% properly paired); recorded in SAMEA112483149's attention.

**PRJNA1008634 (data_availability).** P5 (mLemCat1 genome paper) names PRJNA562215, the TopAdmin parent of
PRJNA1008634 in the NCBI record, and describes the 10X Chromium library of the same specimen (spleen, male, Copenhagen
Zoo, 2015). The runs were released in 2023, after P5; the release date does not date the sequencing.

## Sample type

**The two P1 zoo lemurs: captive (possible), judgement (DEC7).** Samples SAMEA5533100, SAMEA5533102, SAMEA5533103,
SAMEA5533105, SAMEA5533110 (animal RTLD0001d) and SAMEA5533120, SAMEA5533121, SAMEA5533122, SAMEA5533123,
SAMEA5533126 (animal RTLD0001b). P1 gives only the source institution ("Zoological Society of London", Supplementary
Table 1) and necropsy sampling; the BioSamples have no origin fields. Under the zoo rule (AGENTS "Judgement
guidance") a zoo animal whose birthplace is unrecorded is captive (possible) with the note "origin unknown: may be
wild-born or captive-bred". For: zoo holding; a precise age (26.69 years) is used for the RTLD0001b animal, which
suggests a known birth date and so probably a zoo birth. Against: no source says where either animal was born; a
known age does not prove captive birth, and the RTLD0001d animal has no usable age at all. A plain `captive` under
POLICY 49 would need a source placing the animals in an established breeding herd; none was found. Confidence
moderate. REV2's manual comment ("All samples are from captive zoo individuals") names no source and is not used as
origin evidence (SPEC 1); it is quoted in `reviewer_comments`.

**PD_0620 (SAMEA112483149): unknown, paper (DEC8).** The BioSample has only an identifier. P2/P4 mix field, zoo and
biobank samples ("Some samples were collected in the field or from zoos"; "Many of the samples ... provided by zoos,
universities or other institutions with relevant biobanks"); "More than 72% of individuals in this study are
wild-born" is a study-wide share and says nothing about this animal. Ring-tailed lemurs are very common in zoos, and
Madagascar granted export permits to the study, so both origins remain open with nothing favouring either: `unknown`,
not a `(possible)` type. This is a settled call with a source gap rather than a question for a human: when Data S1 (P3)
is filed, its row for PD_0620 should settle the type and, if it records a wild-born animal with a locality, make
PD_0620 the only default-cohort candidate.

**mLemCat1 (SAMN12621102): captive, record (DEC9).** BioSample birth location "Copenhagen Zoo", birth date
11-Mar-2015, sampled at 9 months; P5 agrees. Zoo animal and genome sample; record coordinates mark the zoo and are not
provenance.

## Identity: two animals sequenced five times each

**RTLD0001d set (DEC4): SAMEA5533100, SAMEA5533102, SAMEA5533103, SAMEA5533105, SAMEA5533110 are one animal.** All
ten pairs: filtered KING 0.4980-0.4985, 0-1 opposite homozygotes of 79,500-81,400 jointly called sites, heterozygote
concordance 0.996-0.998, discordance 0.003-0.004; the same in the geno, raw, dp6_gq20 and dp10_gq20 settings; PLINK
KING 0.493-0.494. All five are 21-33x, so dropout cannot create the identity. A first-degree relative is excluded by
comparison with the RTLD0001b animal, sequenced with the same protocol on the same plate: about 4,700 opposite
homozygotes and concordance about 0.40 against these. Records match: one specimen prefix (RTLD0001d) and, for the
listed crypts, one matched normal in P1. These are separate microdissections (crypts, muscle) of one animal.
SAMEA5533100 is retained by highest mean depth (33.0x); SAMEA5533102, SAMEA5533103, SAMEA5533105 and SAMEA5533110 fail
as duplicates. REV1 accepted the tool's duplicate proposals for the same four.

**RTLD0001b set (DEC5): SAMEA5533120, SAMEA5533121, SAMEA5533122, SAMEA5533123, SAMEA5533126 are one animal.** Same
evidence (filtered KING 0.4978-0.4986, 0 opposite homozygotes of 80,500-81,200 sites, concordance 0.996-0.998), one
prefix (RTLD0001b) and one matched normal (RTLD0001b_lo0016). SAMEA5533122 is retained (30.5x); SAMEA5533120,
SAMEA5533121, SAMEA5533123 and SAMEA5533126 fail as duplicates, as REV1's accepted proposals also had it.

Replicate concordance of five independent libraries per animal (99.5-99.7% of non-reference genotypes identical)
is itself good evidence that these low-input libraries give reliable germline genotypes.

**RTLD0001b vs RTLD0001d: two animals, more distant relative (low confidence), recorded only (DEC6).** P1
Supplementary Tables 2 and 4 put every lemur sample under individual "RTLD0001", but Table 1 counts 2 ring-tailed
lemurs, each set has its own matched normal, and the genotypes settle it: every b-d pair has 4,630-4,850 opposite
homozygotes (IBS0 0.050) where same-genome pairs have none. In Table 4 only the four b crypts have per-year rates
(the two d crypts are NA, as for P1's porpoise of unknown age), and their mean equals P1's species rate (103.50,
Table 3), so P1's age of 26.69 years belongs to the RTLD0001b animal and the RTLD0001d animal's age was evidently not
used. Relationship: without site filters (geno) KING 0.049-0.051 and k0 about 0.83, against -0.046 to 0.017 for the
other four distinct-genome comparisons, and far from first degree (KING near 0.25, k0 0.25 or less). A third-degree or
weaker tie, or shared ancestry in a zoo population, fits; four genomes give no basis for calibration, so confidence is
low and the tie costs nothing (`record`). Neither animal is a cohort candidate in any case.

## Kinship calibration and the site-filter problem (DEC1)

`kinship/kinship.html`, `pairs_stats.tsv` and `filters.md` were read. Four distinct genomes give six informative
comparisons plus twenty same-genome pairs.

The primary `filtered` setting is unreliable for comparisons between distinct genomes in this cohort. Ten of the
twelve samples are copies of two animals, so at sites where both duplicated animals are heterozygous ten of twelve
calls are heterozygous: the cohort filter (heterozygote fraction above 0.75) removes them, and the caller's INFO
ExcessHet, computed over the same twelve samples, is inflated there too. Prediction: shared heterozygotes between the
b and d animals should collapse under filtering but not without site filters. Observed: about 14,000 shared
heterozygotes per b-d pair in `geno` (genotype filters only), `depthonly` and `raw`, but 38-70 in `filtered`, `site` and
`hetonly`, turning KING from +0.05 into -0.24; PD_0620 and mLemCat1 pairs shift from about 0 to -0.20 to -0.30 for the
same reason. A scratch run keeping one copy per genome (`--exclude` in a temporary folder; nothing in `kinship/`
changed) removes the cohort-fraction filter but still loses most b-d shared heterozygotes (1,184 of about 14,000) to
INFO/ExcessHet, confirming that the caller annotation alone carries the distortion. Relationship calls among distinct
genomes therefore use `geno`, checked against `raw` and `depthonly`; same-genome calls hold in every setting. Filtered
F, filtered heterozygosity rates, `het_ratio` and partner medians are affected in the same way and are not read as
sample properties. Proposal 1 in `proposals.md`.

Patterns: no first-degree pair; one weak tie (b-d); PD_0620 and mLemCat1 unrelated to each other and to both zoo
animals (geno KING -0.046 to 0.017). No whole-row shift beyond the explained filter effect. Sex is recorded only for
mLemCat1 (male); X depth relative to autosomes is 0.59-0.64 in the other three animals against 0.71 in mLemCat1, and all
call Y sites, so all four look male; not recorded, so no `kinship/sex.tsv`. The RTLD0001d animal has low
heterozygosity on chromosomes 19 (0.19) and 23 (0.14) against about 0.38 elsewhere, consistent with long runs of
homozygosity; informational only.

## DNA quality

**mLemCat1 (SAMN12621102): pass with notes (DEC10).** Observations against the other three animals: F_MISS 0.165
(others 0.023-0.036); pipeline F -0.43, filtered F -0.76; heterozygote rate on called sites 0.466 (others 0.37-0.40);
allele-balance skew (outside 35-64% ALT) 0.25-0.29 on every autosome against 0.06-0.10 for PCR-free PD_0620 and
0.11-0.17 for the low-input LCM libraries; ab_shift 0.033 (others 0.003-0.008), ab_low_tail 0.039 (others
0.007-0.014), 9.8% of private heterozygotes outside 20-80% (PD_0620 0.6%).
- Prediction if the missingness biases heterozygosity: the missing genotypes should be reference-homozygous sites.
  `investigations/missing_genotypes.py` (reads the QC VCF, primary autosomes; rerun from the repo root) shows 16,449 of
  16,585 missing autosomal genotypes have at least 8 reads, all reference, with GQ 0. Heterozygotes per autosomal site
  are 0.387, between PD_0620 (0.398), RTLD0001b (0.391) and RTLD0001d (0.370). So the high heterozygote rate, the very
  negative F and the 20-35% excess `het_ratio` come from uncalled homozygous genotypes in the denominator, not from extra
  heterozygotes. Independent reviewer reached the same result from the VCF.
- Prediction if mixture caused the allele imbalance: other-allele reads at homozygous sites. Observed ordinary
  (hom_mixed 0.0002, vis_homref 0.0070, both within the other samples' range); top partner shift 0.038 is with
  PD_0620, an unrelated sample, with no partner standing out. Not supported.
- Prediction if the 10x library causes it: a uniform genome-wide effect without regional concentration and without
  homozygote contamination. Observed on all 27 autosomes. There is no protocol-matched comparison in this species, so
  the mechanism is plausible rather than demonstrated; the standard allele-balance filter removes most of the
  excess (5.2% of its raw heterozygotes against 1.1% for PD_0620 and 1.5-2.2% for the LCM libraries).
Outcome: usable for ordinary work with standard filters; users estimating heterozygosity should count sites rather
than called genotypes. Not a concern because the main anomaly has a demonstrated mechanism and the residual skew is
filterable; not a failure. It is the genome individual and never a cohort candidate (POLICY 38).

**LCM libraries and PD_0620: pass (DEC11).** The ten LCM libraries' skew tracks depth as sampling predicts (0.05 at
33x to 0.10 at 21x) and is the same within each animal's five libraries; homozygote other-allele reads ordinary
(hom_mixed 0.0002-0.0006); Ti/Tv of heterozygotes 2.49-2.57; no sign of mixture or damage. Their few private
heterozygotes (20-59 per library) differ between copies of one genome and are mostly allele-imbalanced, as expected
for library-specific errors or somatic variants; negligible against about 36,000-38,500 heterozygotes. Crypts carry
2,000-3,300 somatic substitutions each (P1 Table 4), noted per sample, negligible for germline use. P1's exclusion of
crypts concerns somatic calling, not germline genotypes. PD_0620 (PCR-free, 48x) is the cleanest sample. The draft's
low-F prompts (pipeline F -0.13 to -0.19) reflect allele frequencies estimated from four genomes, ten of whose
twelve samples are copies; in the one-copy scratch run PD_0620's raw F is -0.16. No region check was needed: no
concern or failure rests on genetic evidence.

## Default cohort (DEC12)

No sample is wild or wild (possible): candidates 0, selected 0. Sequenced 12; QC pass 4 (SAMEA112483149, SAMEA5533100,
SAMEA5533122, SAMN12621102); passing wild 0. The count changes only if Data S1 shows PD_0620 was wild-born. No
populations are proposed: four animals of zoo or unknown origin give no basis for a biological population.

## Independent review

A separate reviewer (Fable) was given the evidence and rules without these calls and checked the P1 tables, pair
statistics and VCF directly. Its readings:
1. RTLD0001d and RTLD0001b sets each one animal, high confidence, records `match`; it noted `compatible` would also be
   defensible for the two samples absent from P1's tables. Kept as `match`: their titles carry the same specimen
   prefix, which is a matching identifier.
2. b and d are different animals, high confidence; `more distant relative`, low confidence, `record` (or `uncertain`
   leaning weaker, equally defensible); `geno` is the trustworthy setting and `filtered` is structurally invalid here.
   It found the Table 4 evidence that the 26.69-year age belongs to the b animal; adopted.
3. ZSL animals `captive (possible)` (moderate; plain `captive` arguable for b from its exact age, the rules leave room);
   PD_0620 `unknown`, high confidence, a settled call with a source gap, not a human question; mLemCat1 `captive`.
4. mLemCat1 pass with notes, moderate confidence: it identified the uncalled reference-homozygous genotypes as the
   source of the heterozygosity excess, which I had first read as excess heterozygosity; confirmed and adopted.
5. LCM libraries and PD_0620 plain pass.
No remaining disagreement.

## Sign-off

- Date 2026-12-22; reviewer v2-b83; baseline commit d429668 (SPEC 0.2, POLICY rulings to 55).
- Sources checked: P1 (with Supplementary Tables 1-5 and peer review file), P2 (author manuscript), P4 (bioRxiv with
  Supplementary Materials), P5, ENA run, experiment and project records (D1), NCBI BioProject and assembly records
  (D2); Europe PMC accession searches recorded in `bioprojects.tsv`.
- Gaps: Kuderna et al. 2023 Data S1 (P3) not obtained (bot check and paywall); it decides PD_0620's type and so the
  usable count. No sex records for three of four animals.
- Independent check: Fable review of identity, relationships, sample type and DNA quality (above); no outstanding
  review need beyond P3.
- Counts: sequenced 12; QC pass 4; passing wild 0; candidates 0; selected 0.
- Open decisions: none.
- Validation: `python3 src/validate.py lemur-catta` gives 0 errors and 0 warnings. `report.html` and `papers.md` were
  generated and inspected: usable count 0 of 12 (no wild or possibly wild samples), 8 duplicate failures, 12 settled
  decisions and no open questions; figures are relatedness, QC and heterozygosity (no PCA or map: no coordinates and
  only four distinct genomes, none eligible). Material caveat shown in the report: the filtered setting behind the
  relatedness and heterozygosity plots is distorted by the duplicate copies (DEC1).
