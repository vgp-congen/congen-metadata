# Calls: Neofelis nebulosa (mainland clouded leopard)

Fresh review under SPEC 0.2 by v2-b50, 2026-12-21, from the original records, the five source papers
(P1–P5), three Smithsonian web pages (D1–D3), ENA run and experiment records (D4) and the GenomeArk QC VCF.
Thirty-one sheet samples come from three kinds of collection. Twenty-one are from P1 (Chinese team). They are
six China-sampled animals plus a Hi-C library of one of them, and 14 frozen-muscle specimens of National Museums
Scotland (NMS). Ten are from the Smithsonian's NZCBI clouded leopard colony (P2, P3/P4, P5 and a 2023 course
BioProject). Five of those ten are duplicate deposits of the same genomes.

An independent reviewer (Fable) was given the evidence and rules for the consequential calls marked below, but
not my answers. Its readings are recorded with each call.

## Sources and data

### Source of the PRJNA1031634 runs (sample_match)

PRJNA1031634 (George Mason University) says its data were analysed in a 10-day course in March 2023 and come
from "a subset of clouded leopards from the clouded leopard conservation breeding colony" of NZCBI. No paper
cites it. Three of its five runs, SAMN38116528 (SB1276), SAMN38116529 (SB1278) and SAMN46900642 (SB1434),
match the P3/P4 trio runs of PRJNA1092733 exactly:

| Course run | Trio run | spots | bases |
|---|---|---|---|
| SRR32042448 (SB1276) | SRR28532989 (Jao Chu) | 208240937 | 62888762974 |
| SRR32709359 (SB1278) | SRR28532990 (Hannibal) | 231787160 | 69999722320 |
| SRR32399100 (SB1434) | SRR28532997 (Ta Moon) | 169801800 | 51280143600 |

The pipeline QC is identical to four decimals. The genotypes are identical: filtered KING 0.5000 with zero
discordance and zero opposite homozygotes. The course records use the trio's studbook numbers (SB1278,
SB1276) and NZP IDs (NN114296, NN114297, NN114393), which P4 Table S2 assigns to Hannibal, Jao Chu and Ta Moon.

P4 describes generating this sequencing: Psomagen, TruSeq PCR-free, NovaSeq 6000, 2×150 bp. I therefore
attribute these three runs to P3 with `sample_match`. The course re-deposited the reads; it did not generate
them. Confidence: high. The remaining two course runs, SAMN38116526 (SB1887) and SAMN38116531 (SB1181), have
no paper (`none found`).

### Source of the PRJNA611920 run (CL1)

P5's data statement covers PRJNA611920, and Table S1 lists SAMN14352199 as "This study, provided by Koepfli
and Warren". However, P5 also says it "downloaded ... 1 genome of a clouded leopard". Genetically this genome
is Sa Ming's (DEC13 below). Its HiSeq 2500 2×101-bp reads fit P2's sequencing of Sa Ming. P2 is therefore the
probable origin of the reads, but P2 names neither this project nor this run. I keep P5 as the source
(`data_availability`) and record the provenance in the justification.

P5 gives 25.5× for this genome. The deposited run is about 10 Gb, which is 3.97× in the pipeline.

### Data types

- **SAMN12307471 (Sa Ming): `WGS: mate pair`, DEC7.** The sheet holds only SRR13774416, library
  "nebulosa2". Its ENA experiment design (SRX10160071) reads "Whole genome sequencing for Neofelis nebulosa
  with Illumina TruSeq DNA library (3Kb insert size)". P2 made one 3-kb mate-pair library per animal beside
  two 350-bp PCR-free libraries. The 350-bp run is SRR13774417 ("nebulosa1"), which is not on the sheet.
  All sheet data are therefore long-insert mate pair. In the original review, REV1's fail for "driving PC2"
  and REV2's accepted `qc:het_f<-0.1` flag met the former reviewer criterion 3, so the sample failed by rule.
  POLICY 56 removed that criterion. DEC25 keeps the data type and supersedes DEC7. QC is now a judgement
  (DEC26; see "DNA quality of Sa Ming under POLICY 56"), and the sample still fails.
  The genotype evidence fits a distorted sample whatever the cause:
  - filtered F −0.26;
  - ab_shift 0.133, against 0.005–0.041 for every other sample;
  - 59% of private heterozygotes outside 20–80% ALT;
  - heterozygote ratio 1.41 against its peers.
- **SAMN32324429 (S20_HIC): `non-WGS: Hi-C/Chicago`, DEC8.** The library and sample names say HIC. P1
  sequenced Hi-C reads for the assembly of animal S20. Its proper-pair rate is 51%, against 97–99% for the
  shotgun libraries of the same submission. SRA's WGS/RANDOM label does not decide the type. The sample is
  outside the kinship cohort.

## Sample types

### Smithsonian NZCBI animals: `captive` (DEC16)

The SAMN numbers below are what the tables use; each animal's role is given beside it.

- **Hannibal (SAMN40727539) and Jao Chu (SAMN40727540), and their course copies (SAMN38116529,
  SAMN38116528).** D1 says they "were born in Thailand in a collaborative research program with the
  Zoological Park Organization of Thailand". D2 says they were among the hand-raised cubs of the Thailand
  Clouded Leopard Consortium at Khao Kheow Open Zoo, a consortium founded on confiscated clouded leopards. They
  were born in captivity, so they are captive. Their founders' wild origin is not documented, so provenance
  is empty.
- **Ta Moon (SAMN40727541; course copy SAMN46900642) and Sa Ming (SAMN12307471).** Both were born at SCBI,
  Front Royal, on 24 March 2009 (D3), sons of Hannibal and Jao Chu (P4 Table S2). P2 calls Sa Ming "a captive
  bred individual".
- **SB1887 (SAMN38116526) and SB1181 (SAMN38116531).** Both are animals of the established NZCBI breeding
  colony (BioProject text; record titles "Captive Neofelis nebulosa"). POLICY 49 applies; nothing suggests a
  recent wild import. For SB1181, P4 says the mNeoNeb1 animal (see below) is from the colony's population
  "from Thailand", which describes ancestry, not a wild import.

Two record conflicts were resolved:
- P2 gives Sa Ming's DOB as 03/29/2009 and calls him "15-year old" in 2014. His record (03/24/2009, 5 years)
  and D3 agree with each other, and I follow them.
- The course record SAMN38116529 says female, but Hannibal is male. That copy's X-chromosome depth is
  male-like (0.50 relative), so the record sex is an entry error.

### NMS museum animals: `captive (possible)` (DEC17)

These are SAMN32324412, SAMN32324413, SAMN32324414, SAMN32324415, SAMN32324416, SAMN32324417,
SAMN32324418, SAMN32324419, SAMN32324420, SAMN32324421, SAMN32324422, SAMN32324423, SAMN32324424 and
SAMN32324425.

P1 Table S1 gives each an NMS catalogue number, Country of origin "United Kingdom" and Sample origin place
"National Museums Scotland". The tissue is frozen muscle supplied through CryoArks. A museum accession gives
no origin by itself (POLICY 54). The documented context, a specimen held in the United Kingdom where there are
no wild clouded leopards, favours an animal that lived and died in captivity, most likely in a zoo.

The competing account is a wild-born import, since no birthplace is recorded. These animals are inbred
(filtered F 0.09–0.46) and include close kin, which fits a captive stock but does not set the type. No NMS
specimen record could be found online (GBIF has no NMS Neofelis records).

**Fable:** `captive (possible)`, moderate to high confidence; same reading.

### Chinese zoo animals: `captive (possible)` (DEC18)

These are SAMN32324407 (S1, Kunming Zoo) and SAMN32324426 with its Hi-C library SAMN32324429 (S20, Guangzhou
Zoo; the female P1 assembled). P1 names the zoo as the sample origin place, and no birthplace is recorded
(SPEC 6.1.1). The competing account is a wild-born animal later kept at the zoo. Chinese zoo clouded leopards
can be rescued or confiscated animals, but nothing recorded says so.

**Fable:** same, high confidence.

### Hekou and Ruili animals: `wild (possible)`, OPEN (DEC19)

These are SAMN32324409 (S3, liver, "Hekou, Yunnan, China"), its same-genome copy SAMN32324408 (S2, liver,
"China") and SAMN32324411 (S5, blood, "Ruili, Yunnan, China").

Evidence for wild origin:
- P1 says its 20 animals came from "museum collections and wild or captive living individuals".
- The rows it took from zoos and the museum name those facilities; these rows name towns in the range.
- S5 is blood from a living animal; S3 is liver from a dead one.

Evidence against:
- P1 Methods speak only of "specimens in zoos and museums".
- A locality in the range does not by itself establish wild origin.
- Hekou and Ruili are border towns, on the Viet Nam and Myanmar borders. An animal seized from trade there
  would most likely be wild-born but of unknown origin; an animal held in a local facility could be captive-born.

My call is `wild (possible)` at low confidence. Both of the trade and local-wild accounts point to a wild-born
animal, and only a local captive birth would not. This decision alone makes these two animals the default
cohort; reading them as `unknown` would leave it empty. It is therefore left **open** for a human, who could
ask the P1 authors (corresponding authors Gang Li and Dongdong Wu) how S3 and S5 were obtained.

**Fable:** `wild (possible)` at low confidence. It calls `unknown` defensible and would give at most a place
name, no coordinates.

### SAMN32324410 (S4): `unknown` (DEC20)

P1 gives only "China" (country and sample origin place). There is no zoo, museum or place. Nothing favours
any origin.

**Fable:** `unknown`, moderate confidence.

### SAMN14352199 (CL1): `captive` through identity (DEC13)

See "Same genomes". Sa Ming's records count for this animal. P5 says only "present-day".

## Provenance (DEC21)

Every sample has empty provenance.

- **Smithsonian animals.** The record places (Washington, DC; Front Royal) are holding institutions. The
  parents' or founders' wild origin is undocumented; the Thai consortium was built on confiscated animals.
- **NMS and zoo animals.** Only holding places are known.
- **P1 China-sampled animals.** The BioSample field `birth_location` holds the sample origin place, not a
  birthplace:
  - For S1 it is Kunming Zoo itself (25.0605 N, 102.7153 E), and P1 gives the same place.
  - For S3 and S5 it is a point at Hekou and at Ruili town, matching P1's place.
  - For S2 it is an unexplained point south-east of central Kunming (24.8878 N, 102.8402 E).

  S2 and S3 are one animal, yet their points are about 280 km apart. The field cannot be read as provenance
  and these points are not capture sites. For S3 and S5, how the animal came to be sampled at the town is not
  stated, and an origin elsewhere through trade remains plausible. Only detail shared by the plausible accounts
  may be kept (SPEC 6.5), so the places are recorded in `location_notes`, not as provenance.

**Fable:** independently read S1's point as a geocode of the zoo and advised against coordinates.

## Same genomes (DEC10–DEC14)

Calibration (DEC9): identical data give filtered KING 0.5000 with discordance 0. Documented parent–offspring
pairs give KING 0.236–0.244 with discordance 0.55–0.56.

### SAMN32324408 / SAMN32324409 (P1 S2 / S3): same genome, keep SAMN32324409 (DEC10)

The genetics are decisive:
- one opposite homozygote in 81,166 joint sites;
- heterozygote concordance 0.996, discordance 0.0073;
- discordance 0.0009 at the strict setting and 0.0048 at dp10_gq20;
- the same at depth 24× and 33×.

A relative, dropout or batch effect cannot produce this. Both records are female liver samples of one
submission. P1 lists them as distinct animals: S2 "China" and S3 "Hekou, Yunnan, China", with depths 24.9 and
33.7.

Their `birth_location` points disagree. That field records where a sample came from, though, so neither point
is provenance (DEC21). The fields used in review then agree: sex, type, empty provenance and QC. The link
between the records is undocumented, so the records are `compatible` (POLICY 51).

I keep SAMN32324409 for its higher depth and more specific record. SAMN32324408 fails as its duplicate.

**Fable:** same genome, high confidence. Records `compatible` only if provenance is empty for both, otherwise
`conflict`. Keep S3. This matches what was done.

### SAMN32324417 / SAMN32324421 (P1 S11 NMS.Z.2000.143 / S15 NMS.Z.2015.75): same genome, keep SAMN32324417 (DEC11)

The genetics:
- zero opposite homozygotes in 77,222 sites;
- heterozygote concordance 0.987, discordance 0.0185;
- discordance 0.0016 at the strict setting and 0.0109 at dp10_gq20.

This is far from any first-degree value, even in this inbred group. Both are female with no other recorded
field, and the two catalogue numbers are an unresolved label difference. P1's catalogue column is error-prone:
S7 and S8 share NMS.Z.1996.140.1 but are a female and a male with KING −0.23 (pair row recorded).

Twins would need documentation, and none exists. Records are `compatible`. I keep SAMN32324417 for its higher
depth (22.22 against 21.50). SAMN32324421 fails as its duplicate.

**Fable:** same, high confidence.

### NZCBI course copies (DEC12)

Each pair carries identical run data (table above).

- **SAMN40727539 (Hannibal) is kept over SAMN38116529.** The rule gives this: equal depth, lower F_MISS
  (0.0494489 against 0.0494491). Records are `compatible` because the course sex entry is wrong.
- **SAMN40727540 (Jao Chu) is kept over SAMN38116528.** The rule gives this too: lower F_MISS 0.0571324
  against 0.0571335. Records `match`.
- **SAMN40727541 (Ta Moon) is kept over SAMN46900642 by a stated exception.** Depth and F_MISS tie, and the
  rule would then prefer SAMN46900642 for its collection date. That record's name, SB1434, is the studbook
  number of Ta Moon's littermate Sa Ming (P2 and P4 give Ta Moon SB1433), while its isolate NN114393 and its
  data are Ta Moon's. SAMN40727541 is the submitting laboratory's own record and agrees with P4. Records are
  `compatible`: a label error in a re-deposit.

### SAMN12307471 / SAMN14352199 (Sa Ming / CL1): same genome, outcome not needed (DEC13)

The evidence:
- 478 of CL1's 482 filtered heterozygotes are shared with Sa Ming.
- Zero opposite homozygotes in 1,527 joint sites; discordance 0.061, almost all Sa Ming heterozygotes called
  homozygous in the 4× CL1.
- dp6_gq20 gives KING 0.4818 on 4,475 sites.
- CL1 repeats Sa Ming's row against his documented relatives:

  | Relative | CL1 | Sa Ming |
  |---|---|---|
  | dam Jao Chu | KING 0.2777, 0 opposite | 0.2222 |
  | sire Hannibal | 0.2238, 1 opposite | 0.2021 |
  | full sib Ta Moon | 0.2165, IBS0 0.0132 | 0.1888, IBS0 0.0130 |

  First-degree pairs in this cohort share only 0.48–0.62 of heterozygotes, so a sibling cannot explain 99%.
  A monozygotic twin is excluded: the 2009 litter was two cubs, and Ta Moon is a distinct genome.
- The provider link fits: P5's genome came from Koepfli and Warren (W. E. Johnson), who sequenced Sa Ming in P2.

Limits: only 1,527 joint filtered sites, and the strict and dp10 settings have no joint sites. The transversion
setting gives discordance 0.15 on 526 sites. Sa Ming's own genotypes are distorted (mate pair). Both fail QC
independently, so the outcome is `not needed`. The identity is used only to type CL1 as captive.

**Fable:** accepts high confidence on genetics plus records, and notes the limited sites; recorded in `attention`.

### SAMN32324426 / SAMN32324429 (S20 and S20_HIC): same animal by record (DEC14)

Both descriptions carry S20. The Hi-C sample fails as non-WGS and is not measured. Outcome `not needed`.

## Genome individual (DEC15)

SAMN38116531 (SB1181) has 6 homozygous ALT calls among 81,386 filtered autosomal calls (0.0074%). Every other
cohort member has 7.4–14.0%, and SB1181 has 0 of 1,799 on chromosome X, where other males have 7–17%. This is
the signature of the animal the mapped assembly was built from (POLICY 38). The mNeoNeb1 reference BioSample is
a male "at the Smithsonian National Zoo", and SB1181 is a male of the same colony.

No record links studbook SB1181 or NN114798 to mNeoNeb1, so the note rests on genotypes. It changes nothing
else: the animal is captive and not a candidate. No parent of SB1181 is identified among the samples; its
highest KING partners are unrelated.

## Kinship calibration (DEC9) and relationships

The cohort has three genetically distinct collections:
- the P1 China-sampled animals;
- the P1 NMS animals;
- the NZCBI Thai-derived colony.

Between collections KING is strongly negative (species median −0.19), so calibration is read within groups
and against the documented pedigree:

| Pair class | Filtered KING | Other statistics |
|---|---|---|
| Parent–offspring: Hannibal–Ta Moon, Jao Chu–Ta Moon (P4) | 0.236, 0.244 | IBS0 ≤ 0.0002, k0 0.003–0.006 |
| Full sibs: Sa Ming–Ta Moon (D3, P4) | 0.189 (depressed by Sa Ming's distortion) | 496 opposite, k0 0.32 |
| Unrelated mates: Hannibal–Jao Chu | −0.011 | IBS0 0.036, k0 0.99 |
| Same-genome copies | 0.49–0.50 | discordance < 0.02 |

I call first degree when KING is near 0.24 and k0 is at or below about 0.3, and second degree near 0.125 with
k0 near 0.5.

There are no whole-row shifts among passing samples. Two samples are shifted:
- Sa Ming (failing, mate pair) is shifted by excess heterozygotes.
- CL1 (failing, 4×) has few joint sites (about 2,700); its KING against unrelated animals is very negative.

Primary and whole panels agree: filtered F changes by at most 0.02, higher in males on the whole panel because
of X; median KING changes by at most 0.03. Every sample has 29 scorable partners. No sample is haploid-like
(maximum filtered F 0.46). No insufficient-kinship flag is needed.

### NMS relationships (DEC22)

All of these animals are captive (possible), so none are candidates and the calls cost no samples.

- **SAMN32324423 / SAMN32324424: `close relative`, likely full siblings.** KING 0.2487, 454 opposite
  homozygotes, k0 0.16.
- **SAMN32324415 / SAMN32324422: `uncertain`, leaning first degree (`separate`).** KING 0.1783, k0 0.34.
  This lies between the full-sibling (0.25) and second-degree (0.5) expectations, and inbreeding raises KING
  throughout this group.
- **The other members of that family cluster** (SAMN32324415, SAMN32324417, SAMN32324421, SAMN32324422):
  KING 0.155–0.158, k0 0.39–0.50, `more distant relative`.
- **SAMN32324412–SAMN32324424 and SAMN32324424–SAMN32324425:** `more distant relative`.

The two default-cohort animals, SAMN32324409 and SAMN32324411, are unrelated: KING −0.0438, k0 1.12. Neither
has a relative in the data.

## DNA quality (DEC23)

Every passing sample is a plain pass. I compared allele balance (ab_shift, ab_mid deficit, low and high
tails), heterozygote ratios, other-allele reads at homozygotes (hom_mixed, vis_homref, c_hom) and the
substitution spectrum within groups.

- **Passing samples are in ordinary ranges:** ab_shift 0.005–0.041, shared_ab_out 0.016–0.026, hom_mixed
  0.0014–0.0026.
- **High `private_ab_out` is explained by copies and kin in the cohort.** SAMN32324408/409 (0.75 and 0.59),
  SAMN32324417/421 (0.72 and 0.69) and several NMS animals (0.2–0.4) have high values. These are
  same-genome copies or animals with close kin in the cohort, so their genuine private variants are not
  private, and what remains private is enriched for errors. Their shared-heterozygote balance is ordinary.
- **The larger ab_mid deficit of S2 and S3 (0.10, 0.09) follows depth.** Their heterozygote histograms match
  those of Hannibal and SAMN32324416, and the deficit grows with depth (median genotype depth 20 and 28).
- **No damage signal in the frozen NMS muscle.** The C>T skew fraction among private heterozygotes is
  0.16–0.24, as in the NZCBI blood samples, and Ti/Tv of all heterozygotes is 1.69–2.13.

The only distorted genotypes belong to the failing mate-pair sample SAMN12307471.

## DNA quality of Sa Ming under POLICY 56 (DEC25, DEC26)

**Question.** SAMN12307471 (Sa Ming) passes both numerical rules: F_MISS 0.204 and mean depth 10.58. It had
failed only through the former reviewer criterion: REV1 failed it for "high missingness; driving PC2", and REV2
accepted the `qc:f_miss>0.2` and `qc:het_f<-0.1` flags, which REV1 rejected. Do its current genotypes support
ordinary population genomics? Its sheet data are a single 3-kb mate-pair library (DEC25).

**Known relationships make a direct test possible.**
- His sire Hannibal (SAMN40727539) and dam Jao Chu (SAMN40727540) are in the cohort, documented by P4 Table S2.
- So is his littermate and full sibling Ta Moon (SAMN40727541). Ta Moon's library is TruSeq PCR-free at 17×,
  which makes him the control.
- CL1 (SAMN14352199) is the same animal (DEC13). It is a separate 2×101 library at 4×, so it gives an
  independent read-level check.

**Script.** `investigations/trio_mendel.py` reads the QC VCF on the 18 primary autosomes, after the standard site
filters of `kinship/filters.md`. It writes nothing. To rerun it, from the sample-evidence-v2 root:
`python3 -I species/neofelis-nebulosa/investigations/trio_mendel.py`.

**Prediction.** If Sa Ming's excess heterozygosity were real, his heterozygotes would follow Mendelian inheritance
from his parents. If it comes from spurious calls, three things should hold:
- there would be heterozygotes at sites where both parents are homozygous for the same allele;
- they would appear on every chromosome;
- they would be absent from CL1's reads.

**Results.** Standard genotype filters are GQ ≥ 20, DP 8 to 3× the median, and het allele fraction 0.2–0.8.

| Check | Sa Ming | Ta Moon (control) |
|---|---|---|
| Heterozygotes with an allele neither parent has | 1,276 of 11,321 (11.3%) | 123 of 15,775 (0.78%) |
| Same, per site where both parents are homozygous alike | 6.0% of 21,158 | 0.27% of 45,145 |
| Same, child genotype depth 8–12 only | 7.9% | 1.2% |
| Same, strict filter (GQ ≥ 30, DP ≥ 10, allele fraction 0.25–0.75) | 1.1% of sites (1.8% of hets), on 21,006 trio sites | 0.04% (0.12%), on 65,766 sites |
| Opposite homozygotes per trio site | 0.0009 | 0.0003 |

- **Every autosome is affected.** Per-chromosome rates run from 4.1% to 7.3%, with a median of 6.1%. The sibling's
  rates are 0–0.44%. No region accounts for the signal.
- **The impossible heterozygotes look like artefacts.** Their median read fraction for the non-parental allele is
  0.22, and only 2.6% fall at 35–65%. Their Ti/Tv is 0.39, against 1.23 for the panel sites. In 1,269 of 1,276
  cases both parents are 0/0. His Mendelian-consistent heterozygotes are ordinary: median 0.50 and Ti/Tv 2.4.
- **CL1 lacks the false alleles.**
  - At 1,080 of the impossible sites CL1 has at least 2 reads, and only 2 of its 4,508 reads carry the
    non-parental allele. The background at Sa Ming's parent-matching homozygotes is 51 of 69,278 reads.
  - At Sa Ming's obligate heterozygotes (parents opposite homozygotes), 47.5% of CL1's reads carry ALT. The test
    therefore has ample power.
  - The false alleles are therefore specific to the mate-pair data, not to the animal.
- **The false alleles create sites of their own.** They make 3,818 panel sites polymorphic only because of him
  (`private_sites`; his sibling has 1). They also produce his ab_shift of 0.133, against 0.005–0.041 for every
  other sample. His low allele-balance tail (0.053) and his heterozygote Ti/Tv of 1.53 have the same source.
- **Removing his private sites removes most of the distortion.** This is a scratch run of
  `kinship.py --drop-private-of SAMN12307471`, which removes 3,982 of 100,340 QC SNPs:
  - ab_shift falls to 0.028 and the low allele-balance tail to 0.011;
  - heterozygote Ti/Tv rises to 2.26;
  - impossible heterozygotes fall to 26 (0.13% of parents-homozygous sites).

  The 0.13% is not a fair comparison with the sibling (0.30%). Ta Moon's exact re-deposit SAMN46900642 is in the
  cohort, so his errors are never private (reviewer's point, accepted).
- **Filtered F stays low after that restriction.** It is −0.13 on the restricted sites. On 36,769 shared
  non-private sites Sa Ming has F −0.149 and Ta Moon −0.048. Most of this is selection by the genotype filter. At
  crosses of a homozygous and a heterozygous parent, his raw het fraction is 0.516, near Mendelian. The standard
  filter removes 43% of his raw homozygotes but 33% of his heterozygotes, mostly for GQ < 20 at a median depth of 9,
  and that raises his passing het fraction to 0.555. CL1 confirms these heterozygotes: 49.6% of its reads carry
  the other allele.
- **Homozygote other-allele reads do not discriminate.** His hom_mixed is 0.0024 and vis_homref 0.0064, within
  peer ranges. His c_hom of 0.0042 comes from sparse high-frequency bins. The false heterozygotes absorb these
  reads, so the measure has little power.
- **The pipeline PCA is affected too.** It uses all QC SNPs, including singletons, and places him beyond his own
  family on PC1 and PC2 (−0.42 and 0.36, against −0.19 to −0.23 and 0.09 to 0.17). REV1's "driving PC2" is the
  same artefact. REV1's "high missingness" reflects his depth (median genotype depth 9). Missingness is not
  part of this judgement.

**Call: fail by judgement (DEC26).** `qc_problems` reads "widespread false heterozygous calls absent from both
parents (11% of filtered heterozygotes, all autosomes)".
- The evidence is compelling genetic evidence of widespread, material distortion. It survives the biological,
  regional and technical checks:
  - biological: documented parents and sibling, and the animal's second library;
  - regional: all 18 autosomes;
  - technical: depth-matched sibling calls and the strict filter.
- About one in nine of his standard-filtered heterozygotes is false. This inflates heterozygosity, private
  alleles and the site frequency spectrum, and it moves him in a PCA that keeps rare variants.
- The cause is not established. The mate-pair library is the likely source, because the other library lacks the
  artefacts. This is not `mixed DNA`: the false alleles are cohort-private and transversion-rich, not real
  variants of another animal.
- His genotypes at sites shared with the cohort are sound. A user could recover them only by removing the sites
  polymorphic in this sample alone, and that is sample-specific processing. New calls from the animal's 350-bp
  PCR-free run (SRR13774417, not on the sheet) would need a fresh assessment.

**Nearest alternative: pass with notes.**
- The distortion is confined to a definable class of sites, and his other genotypes are accurate.
- It fits less well for three reasons:
  - standard filters, and even strict ones, leave false heterozygotes at about 15 to 27 times the sibling's rate;
  - the SPEC example of such a note assumes standard filters remove most of the problem;
  - heterozygosity stays biased after the restriction.
- Pass with concern fits worst, because no further check would change the use of the current calls.

**Independent check.** A Fable reviewer received the standard first and then this evidence, without my call. It
reached fail by judgement independently, at about 75% confidence, and named pass with notes as the strongest
alternative, for the same reasons. Its caveats are recorded above:
- the comparison at non-private sites is biased by Ta Moon's re-deposit;
- the Mendelian test cannot see sites where a parent is heterozygous, and only CL1 covers those;
- no PCR-free peer near 10× exists to separate the depth effect on homozygote filtering from a library effect.

There was no disagreement.

**Consequences.**
- Sa Ming stays low quality, now `qc_basis = judgement`.
- He is captive and was never a default-cohort candidate, so the default cohort (SAMN32324409, SAMN32324411) is
  unchanged.
- The report PCA fit is unchanged. Only his exclusion wording changes.
- The CL1 duplicate outcome stays `not needed` (DEC13), because both copies fail independently: CL1 on depth
  (3.97×). The decision is therefore not consequential and is not revisited.
- The same-genome finding now also supports this judgement, through the CL1 read check.
- Kinship inputs, panel and links are unchanged, so no rerun is needed.

## Default cohort (DEC24) and populations

`derive.py` selects SAMN32324409 (S3, Hekou) and SAMN32324411 (S5, Ruili). They are the only passing
`wild (possible)` animals and are unrelated to each other. This rests entirely on open DEC19.

The cohort is very small and of uncertain origin. It is not a sample of a defined wild population. Every other
passing animal is captive, captive (possible) or unknown.

No populations are proposed. The genetic clusters follow source collections and captive families:
- the China-sampled animals form one cluster;
- the NMS animals split into family clusters;
- the NZCBI colony sits apart.

The China-sampled animals have no supported provenance. The NMS and NZCBI groups are captive stocks whose
founder origins are undocumented. One NMS animal, SAMN32324419, clusters with the China-sampled animals; this
is genetic ancestry only and says nothing about where it came from. Geographic or collection labels would not
make these biological populations (POLICY 42).

## Report PCA

The fit uses 23 passing animals of all types except the three projected for `separate` links: SAMN32324415,
SAMN32324423 and SAMN40727541. It uses 58,560 sites; PC1 explains 14.0% of variance and PC2 9.4%.

PC1/PC2 separate the NMS family clusters from the NZCBI colony and the China-sampled animals. PC3 is driven by
the single NMS animal SAMN32324420. The two default-cohort animals sit inside the China-sampled cluster.

## Sign-off

- **Date and reviewer:** 2026-12-21, v2-b50. Baseline commit `d429668` (rulings up to POLICY 55).
- **Sources checked:**
  - P1 Yuan et al. 2023 Sci Adv: text and Tables S1–S26.
  - P2 Bursell et al. 2022 iScience: text and supplement.
  - P3 Armstrong et al. 2025 GBE, **not obtained** (OUP 403; PMC front matter only). Read through P4, its
    bioRxiv version with supplementary tables.
  - P5 de Manuel et al. 2020 PNAS: text and SI.
  - D1–D3 Smithsonian pages.
  - D4 ENA run reports and experiment XML for all sheet runs.
  - D5 NCBI assembly reports; D6 BioProject XML.
  - Europe PMC accession and keyword searches.
  - GBIF and NMS online search for the NMS specimens (none found).
- **Remaining gaps:**
  - How P1's S2–S5 were obtained (DEC19, open).
  - NMS specimen histories.
  - The origin of studbook SB1181 and SB1887.
  - P3 full text.
- **Independent check:** a Fable reviewer, given evidence and rules but not my answers, independently reached
  the same calls on sample types, the S2/S3 and S11/S15 duplicates and the CL1 = Sa Ming identity. It rated
  S3/S5 `wild (possible)` at low confidence and `unknown` defensible, which is why DEC19 is open. A human
  should decide DEC19.
- **Counts:**

  | Stage | Count |
  |---|---|
  | Sequenced | 31 samples (24 distinct animals) |
  | QC pass | 23 |
  | Passing wild (incl. possible) | 2 |
  | Candidates | 2 |
  | Selected | 2 |

- **Open decisions:** DEC19.
- **Validation:** `python3 src/validate.py neofelis-nebulosa` reports 0 errors and 0 warnings (2026-12-21).
- **Report:** I inspected the generated `report.html`. It shows 2 usable from 31 sequenced, and its counts match `unrelated.tsv` and `sample_qc.tsv`: 8 failures (1 non-WGS, 2 by QC rule, 5 duplicates) and 21 passing non-wild (5 captive, 15 captive (possible), 1 unknown). DEC19 appears as the single open question with its interim answer. The PCA, relatedness, heterozygosity and QC figures render; no map is shown because no sample has provenance coordinates.
- **Material warnings:** none from validation. The default cohort of two rests on open DEC19; P3 was not obtained, so P4 was read in its place.
- Reassessed: POLICY 56 (judgement), 2026-12-23, v2-p56-6: SAMN12307471 (Sa Ming) is now a fail by judgement (DEC26) instead of the former reviewer-rule failure. Against his documented parents, 11% of his filtered heterozygotes are false, against 0.8% for his full sibling, on all autosomes. The false alleles are absent from his second library SAMN14352199 (investigations/trio_mendel.py). DEC25 supersedes DEC7 for the data type. SAMN14352199 had a mechanical qc_evidence refresh, still failing on depth. The CL1 duplicate outcome (DEC13) is unchanged and not consequential. Independent check: a Fable reviewer agreed. Validation: 0 errors, 0 warnings; report inspected. Counts unchanged: 31 sequenced, 23 QC pass, 2 passing wild, 2 candidates, 2 selected; open DEC19.
