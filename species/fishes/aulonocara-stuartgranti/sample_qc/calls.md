# Judgement calls: Aulonocara stuartgranti

Fresh review under SPEC 0.2 by v2-b44, 2026-12-21. Sources: P1 Malinsky et al. 2018, P2 Blumer et al. 2025,
P3 Morris et al. 2026 (with its supplementary Table S1), P4 Camacho Garcia et al. 2025 (rejected), ENA run
reports and records (D1-D8). Reading notes in `papers_notes.md`.

## The dataset in brief

- **PRJEB48145 (24 fish, unpublished):** a Cambridge laboratory stock sampled in 2024. All captive (DEC5).
  Two full-sib families plus two second-degree relatives (DEC9).
- **PRJEB1254 (6 fish, P1):**
  - The Usisya mutation-rate trio: SAMEA1920096 father, SAMEA1920097 mother, SAMEA1920098 offspring.
  - Two more offspring of the same pair: SAMEA2661292 and SAMEA2661294.
  - SAMEA1877489, labelled "maisoni", with no collection information.
- **PRJEB21343 (5 fish, P2):**
  - Four wild fish: three from Nkhata Bay and one from Thumbi West (Cape Maclear).
  - SAMEA117806133, held in Bangor aquaria.

**Default cohort: the four wild fish**, all unrelated (DEC16). Everything else is captive, possibly captive or
of unknown origin.

## Sample type

### Trio parents SAMEA1920096 and SAMEA1920097, and Bangor aquaria fish SAMEA117806133 (DEC3)

**Question.** Were these fish born in the wild or in captivity?

**Evidence.**
- All three were held in captivity:
  - P1 "reared offspring" from the pair, and AMT (Bangor University) "bred parent-offspring trios".
  - The SAMEA117806133 record names only "Bangor aquaria", with no date or country.
- No source gives a birthplace. The records give "Usisya region" (trio) or the aquarium (SAMEA117806133).
- P2 and P3 describe an A. stuartgranti lab strain "originally established from a population sourced from Lake
  Malawi near the town of Usisya", so lab-bred parents are plausible.
- Genetics lean the same way but cannot set a type:
  - Filtered F is 0.18 and 0.17 for the parents and 0.35 for SAMEA117806133. The wild Nkhata Bay fish are -0.00
    to 0.09.
  - SAMEA117806133 is a second-degree relative of the trio father (DEC10).
- The competing account (wild-caught at Usisya and then held) stays plausible. P2 also says four of its samples
  came through the UK aquarium trade, and SAMEA117806133 may be one of them.

**Call.** `captive (possible)` with "origin unknown: may be wild-born or captive-bred" (SPEC 6.1.1, captive
animal with unrecorded birthplace). **Confidence:** moderate.

**Effect.** If Tim judged the parents wild-caught, they would become `wild` candidates. They are unrelated to each
other (KING -0.008), so up to two Usisya fish could be added. That is the main way the default cohort could grow.

### SAMEA1877489, "Aulonocara stuartgranti maisoni" (DEC4)

**Evidence.**
- The record says "No collection site info".
- It is not in P1's sample tables.
- P2 lists it as specimen 430, "maisoni", with no location.
- P3 gives "Usisya", but without a basis (DEC12).

**Call.** Nothing separates wild-caught, captive-bred or aquarium-trade origin, so the type is `unknown` (basis
record: sources checked, nothing found). **Confidence:** high that no origin is supported.

### Trio offspring (DEC18) and the lab stock (DEC5)

- **Trio offspring.** SAMEA1920098 is P1's reared offspring. SAMEA2661292 and SAMEA2661294 are recorded as
  "female offspring", and kinship shows they are full sibs from the same pair (IBS0 0.0004-0.0007 against each
  parent).
  - Call: `captive` (SPEC 6.1.2 rule 1, a deliberate mating in the lab).
  - Notes: `lab stock` and a `flag:` naming the pair.
- **The 24 PRJEB48145 fish.** These are fin clips of aquarium fish from "laboratory stocks established in the UK
  before 2014" ([BP(PRJEB48145)]).
  - Call: `captive`, basis record, note `lab stock`.
  - No source links them to the Usisya strain. They are not close kin of the Usisya trio (KING -0.19 to -0.36),
    so no wild origin is assigned.

### Field fish (DEC19)

SAMEA117805487, SAMEA117805547, SAMEA117805548 and SAMEA117806099 are `wild` (basis paper). P2's 2016-2017
field collections give the site and date for each, and the records agree.

## Provenance

### SAMEA117806133 location (DEC11)

**Question.** Does this aquarium fish have a wild origin to record?

**Evidence.**
- P3 Table S1 gives "Usisya".
- The fish is a second-degree relative of the Usisya trio father: KING 0.097, k0 0.38, 581 opposite
  homozygotes.
- On the GenomeArk and report PCAs it groups with the Usisya trio.
- P2 gives no location.

**Call.** `Malawi: Usisya`, basis judgement. Location notes say it was held at Bangor and that the place is read
as the wild origin of its stock. The Bangor coordinates are not used. **Confidence:** moderate.

### SAMEA1877489 location (DEC12)

**Evidence against using P3's "Usisya".**
- P3 gives "Usisya" to every non-field stuartgranti row, including SAMEA1877440, which P2 leaves without a
  location.
- The record says no site, and P2 gives none.
- The fish is not related to the Usisya trio (KING -0.35 to -0.37). On PC2 it lies at the opposite end from the
  trio. Clustering is not used to assign a place; it only weighs against accepting an unsupported one.

**Call.** Provenance left empty, with both accounts in `location_notes`. **Confidence:** moderate.

### Usisya fish

The record origin of the trio parents and offspring ("Usisya region") is kept as `Malawi: Usisya` (basis record).
For a captive-bred animal this is the founders' origin. For a wild-caught parent it is the capture region. The
country comes from P3 ("near Usisya, Malawi").

## DNA quality (POLICY 23, 47)

**Comparison groups** (`kinship/comparison_groups.tsv`) are set by protocol and family:
- PRJEB48145 NovaSeq 2024 (24 fish).
- PRJEB21343 HiSeq X (5 fish).
- PRJEB1254 HiSeq 2000 2013 (the trio and SAMEA1877489).
- PRJEB1254 HiSeq 2000 2015 (2 fish).
- Lab family A (9 fish), lab family B (13 fish) and the Usisya trio family.

**Damage screen, all 35 fish.**
- Heterozygote Ti/Tv is 1.58-1.78 and the transition share among skewed heterozygotes is 0.59-0.63, both
  uniform.
- The change in heterozygote rate on transversions only is at most 0.006.
- Transversion-only and filtered median KING agree.
- No damage signal in anyone.

**Filter sensitivity (POLICY 55).** The GATK hard filters alone remove 19.9% of sites. The `site` and `gatkonly`
settings move pair KING by a median of 0.02-0.03; key pairs move by at most 0.03, and no call changes.
SAMEA115844138's F is more extreme without the allele-balance filter (-0.60), as expected for mixed DNA.

### SAMEA115844138: fail by judgement, mixed DNA (DEC6)

**Observation (against its family A sibs).**
- Heterozygote ALT fractions are trimodal:
  - About 40% of 12,298 heterozygotes at DP >= 15 fall at 10-35% ALT; sibs have about 15%.
  - 5.2% fall at 80-95%; sibs have about 0.7%.
  - `ab_mid` is 0.46; sibs are 0.68-0.75.
- `ab_shift` is 0.213, against a family A median of 0.039. It is raised against every partner (0.12-0.35).
- Other-allele reads at homozygous calls rise with cohort allele frequency: `c_hom` 0.0123, against 0.0028.
- Effect on genotypes:
  - `het_ratio` is 1.59 (sibs 1.18-1.24).
  - Filtered F is -0.39 (sibs -0.03 to -0.07).
  - There are 3,169 private sites, against 102-332 in the other 23 lab fish.

**Predictions tested.**
- **Mixed DNA.** Predicts skewed heterozygotes on both sides, frequency-dependent other-allele reads at
  homozygotes, and private alleles from a donor outside the cohort. All are seen.
- **Interspecific F1** (the project also holds stuartgranti x calliptera hybrids). Predicts excess but balanced
  heterozygotes and no other-allele reads at homozygotes. Contradicted.
- **Triploidy.** Predicts modes at 33% and 67% and no private alleles. Contradicted.
- **One region.** Every one of the 22 chromosomes shows it: skew fraction 0.56-0.66 against sib medians
  0.40-0.57, and heterozygote rate 1.22-1.62 times the sib median.
- **Damage.** Absent.

**Assessment.** Its own genome is a family A member: KING 0.20-0.25 with the sibs, the same as sib pairs. The
second source cannot be identified. The flat shift pattern rules out any cohort member as donor.

**Call.** Fail by judgement: "mixed DNA (excess allele-imbalanced heterozygotes on all chromosomes)". Both
pipeline reviewers flagged it for het_f; their flags alone did not fail it under rule 3. **Confidence:** high for
failure, good for the mixture diagnosis.

**Why not a concern.** About a quarter or more of its heterozygous calls are artefacts, so ordinary genotypes are
unreliable now. No further check is needed to decide that.

### SAMEA115844173: pass with concern (DEC7)

**Observation.** The same signature as SAMEA115844138 at low dose:
- `c_hom` is 0.0157, the cohort maximum; the family A median is 0.0028. Other-allele fractions reach about 2% in
  high-frequency bins, against 0.3% or less in sibs.
- 4.4% of heterozygotes fall in the 10-15% ALT bin (sibs about 2.2%), and 2.4% at 85-95% (sibs about 0.3%).
- `ab_high_tail` is 0.027 and `ab_low_tail` 0.070, against medians of 0.007 and 0.043.
- `ab_shift` is 0.061 (sibs 0.039), highest against family A sibs.
- `shared_ab_out` is 0.096, against about 0.05.

**What stays ordinary.**
- Filtered heterozygosity is inside the sib range, and `het_ratio` is only modestly raised (1.33 against
  1.18-1.24).
- Private sites (156) are ordinary, so any second source carries alleles of this stock.
- No damage signal.
- Raised on most chromosomes. Heterozygosity is down on three, so the signal is not regional and is small.

**Call.** Pass with concern: a credible minor DNA mixture that could matter for heterozygosity-based analyses.
Most genotypes look ordinary, so there is no failure.

**Next check.** A read-level contamination estimate from the BAM against population allele frequencies.

**Confidence:** moderate. The adjacent outcomes are a failure (the same mechanism as SAMEA115844138) or a
DNA-quality note. The independent reviewer chose the same outcome. The fish is captive, so the cohort is
unaffected.

### SAMEA1877489: pass with concern (DEC8)

**Observation (against its protocol peers, the trio).**
- `c_hom` is 0.0153, against 0.0010-0.0023. Other-allele fraction at homozygotes reaches 2.25% in the top
  frequency bin.
- `hom_mixed` is 0.0019, the cohort maximum; peers are 0.0001-0.0003.
- `vis_homref` is 0.0176, against 0.0056-0.0068.
- `ab_high_tail` is 0.039, against 0.003-0.006.
- Shared heterozygotes are skewed (`shared_ab_out` 0.129, against 0.055). Its many private heterozygotes are
  balanced (0.07), so its distinctness is real and the distortion sits on shared alleles.

**Tests.**
- All chromosomes are involved, and no damage signal is seen.
- The shifts are flat (top 0.08, gap 0.013), so no cohort donor stands out.
- **Divergence alternative:** a divergent form mapped to the reference could raise the high tail, but it does not
  predict the frequency-dependent slope. The equally divergent Thumbi West fish is clean (`c_hom` 0.0028).

**Limits.** It has no population peer. Its heterozygosity (filtered F -0.06, `het_ratio` 1.26) cannot be judged.
The trio is a protocol peer only.

**Call.** Pass with concern, with the same next check as SAMEA115844173. **Confidence:** moderate. The reviewer
agreed and named a DNA-quality note as the alternative. Its type is unknown, so the cohort is unaffected.

### Other fish

- Allele-balance and homozygote diagnostics are ordinary for everyone else.
- SAMEA117806133's high F (0.35) comes with clean allele balance and low `c_hom` (0.0016), so it is read as
  inbreeding in a lab stock, not a quality problem.
- No DNA-quality notes are added.

## Species identity (DEC13)

**SAMEA1877489.**
- Recorded as organism A. stuartgranti, with ArrayExpress-Species "Aulonocara stuartgranti maisoni". P2 lists it
  as Aulonocara "maisoni"; P3 lists it as stuartgranti.
- No taxon maisoni exists in NCBI Taxonomy or among Eschmeyer's Aulonocara names, so no other species can be named
  (POLICY 27).
- It is about as distinct as the Thumbi West fish: median filtered KING -0.32 against -0.33. On the GenomeArk PCA
  each takes its own axis, which is consistent with single-fish populations in a family-heavy cohort.
- Call: no divergent flag. The note is `recorded subspecies: maisoni` (the literal SPEC 6.6 rule), with evidence
  that the name is unavailable and that P2 uses it at species rank.

**SAMEA117806099.** P2's form label "stuartgranti-cape-maclear" is kept as a descriptive note. There is no other
species and no flag.

## Kinship

### Calibration (DEC1)

The recorded trio anchors the classes:
- Parent-offspring: KING 0.239-0.243, IBS0 0.0007-0.0014, k0 0.01-0.05.
- The extra offspring against each parent: IBS0 0.0004-0.0007.
- Full sibs: 0.26-0.27, k0 0.21-0.26.
- Unrelated breeding pair: -0.008.
- Unrelated wild Nkhata Bay fish: -0.04 to -0.01, k0 0.93-1.00.

Between populations and lab stocks KING is strongly negative (-0.1 to -0.6) through structure and inbreeding.
Those pairs carry no relationship information.

Checks:
- Values are stable at dp6_gq20 and dp10_gq20, within 0.01.
- The whole panel equals the primary panel, because all chromosomes are primary.
- Whole-row shift: SAMEA115844138 only (mixed DNA). It is the top KING partner of SAMEA117806099 and SAMEA1877489
  only for that reason.
- Depths are 13.7-30.5x, so dropout does not drive any call.

### Lab families (DEC9)

All 114 pairs within the two lab families are listed, so that the PCA fit and any user see the family structure.
- **Close relative:** KING >= 0.18 and k0 <= 0.35.
- **Uncertain, leaning first-degree:** the 15 pairs with KING 0.15-0.18 or k0 0.35-0.48. Within these inbred
  families k0 for sibs spreads continuously from 0.05 to 0.48, so full sibs and half sibs overlap. Both
  categories are `separate`.
- **More distant relative:** the six ties of SAMEA115844219 (KING 0.10-0.13, k0 0.4-0.57), `record`.

Pairs with SAMEA115844138 have outcome `not needed` (it fails). None of these fish is wild, so the default cohort
is unchanged.

### SAMEA115844173 and SAMEA115844220 (DEC17)

**Evidence.**
- KING is 0.072, which suggests at most a distant tie.
- IBS0 0.0070 and k0 0.27 look closer.
- SAMEA115844173's suspected minor mixture can mask opposite homozygotes. Its allele-balance shift against
  SAMEA115844220 (0.092) is the highest outside family A, so SAMEA115844220's lineage could be a donor. That is a
  pointer, not a diagnosis.

**Call.** `uncertain`, leaning distant, `record`. **Confidence:** low. No cohort effect.

### SAMEA117806133 and SAMEA1920096 (DEC10)

**Evidence.**
- 581 opposite homozygotes rule out parent and offspring; the recorded father-offspring pair has 44.
- k0 0.38 lies between full sibs (0.25) and the second-degree expectation (about 0.5).
- KING 0.097 points to second degree, with SAMEA117806133 inbred.
- Against the mother, KING is -0.27.

**Call.** `more distant relative`, `record`. **Confidence:** moderate.

### Panel (DEC2)

- Nuclear panel of the 22 chromosomes; no sex chromosome is labelled or documented.
- In the 24 sexed lab fish no chromosome shows a depth difference by sex.
- Chromosome 19 heterozygosity looks lower in females overall (0.11 against 0.19), but within each family males
  and females match. Family A is mostly male, so the difference reflects family.
- `sex_pairs.tsv` is empty (no sex-linked sequence).

## Sources

### PRJEB1254 sample_match for SAMEA1877489, SAMEA2661292 and SAMEA2661294 (DEC14)

**Question.** Which paper generated these runs? P1's data statement names PRJEB1254, but its Table S4 omits these
three.

**For P1.**
- P2, by the same group, says all 118 of its PRJEB1254 samples, these three included, "were already sequenced as
  part of our earlier study (31)" (ref 31 = P1).
- The runs are Sanger HiSeq 2000 libraries with 100 bp (2013) and 125 bp (2015) reads. That matches P1's v3 and v4
  chemistry and its 2004-2014 sampling period.

**Against.** P1 neither lists nor analyses them. They may have been sequenced in P1's project and then not used
(the extra trio offspring and the "maisoni" fish).

**Call.** Source P1 by `sample_match`. **Confidence:** moderate. No other generating paper was found.

### PRJEB48145 (DEC15)

`unpublished`. The project is a pre-publication release.
- P3 sequenced only the cross founder and hybrid males, and none of the 24 is in its Table S1.
- P2's Table S5 G0 male has no BioSample and cannot be matched.

## Populations and default cohort (DEC16)

**Populations.**
- **Nkhata Bay (3).** Tightly clustered and mutually unrelated.
- **Cape Maclear (1).** P2 treats it as a separate form. It is as differentiated from Nkhata Bay (KING -0.24 to
  -0.29) as the lab stocks are, and has its own PCA axis.
- **Cambridge lab stock (24)** and **Usisya lab strain (6).** Kept as practical groups for users. Both are
  dominated by families.
- SAMEA1877489 is unassigned.

**Default cohort:** SAMEA117805487, SAMEA117805547, SAMEA117805548 and SAMEA117806099. None is related to another
(KING -0.04 to -0.29). No `selection.tsv`.

**Limits.**
- Only two localities.
- Three fish come from one reef complex.
- The Cape Maclear form is a single fish.

**Report PCA.**
- Fit: 11 fish after removing `separate` links.
- Projected: the remaining lab-family members and trio offspring.
- PC1 (22%) separates the Cambridge lab stock; PC2 (17%) separates Nkhata Bay from the Usisya strain; PC3 (13%) is
  the Cape Maclear fish.

## Independent review

A Fable reviewer was given the rules and the evidence, not the lead's answers.

**Its readings:**
- SAMEA115844138: fail, wording "mixed DNA" (about 95% for failure, about 85% for the mixture diagnosis).
- SAMEA115844173: pass with concern (about 65%).
- SAMEA1877489: pass with concern (about 60%; alternative a DNA-quality note).
- Lab stock: captive (record).
- Trio parents: captive (possible), judgement; alternative wild (possible).
- Trio offspring: captive by rule 1 with a flag.
- SAMEA117806133: captive (possible).
- SAMEA1877489: unknown.
- Field fish: wild (paper).
- Naming: no other species, note `recorded subspecies: maisoni`.
- P3's Usisya: rejected for SAMEA1877489, accepted only as stock origin for SAMEA117806133.

**Agreement.** The review agrees with every call. Two of its suggestions were adopted:
- The offspring flag.
- The `recorded subspecies` note. The lead had first preferred `recorded as`.

**Open point it raised.** P3's male founder is among P3's 25 Aulonocara. SAMEA117806133 is the only plausible row.
If so, it would be "lab-reared" and `captive`. This is untested, so the call stays `captive (possible)`; the
cohort is unaffected either way.

## Sign-off

- **Date and reviewer:** 2026-12-21, v2-b44. Baseline commit `d429668`. Fresh review under SPEC 0.2, POLICY
  rulings up to 55.
- **Sources checked:**
  - P1, P2 (text and Tables S1 and S5), P3 (text and supplementary Table S1), P4.
  - The other PMC hits for PRJEB1254 (all reuse).
  - ENA run reports with library protocols for all three projects.
  - NCBI Taxonomy and Eschmeyer for "maisoni".
  - The NCBI sequence report for the panel.
- **Gaps:**
  - No paper for the 24 PRJEB48145 fish.
  - P1 does not describe SAMEA1877489, SAMEA2661292 or SAMEA2661294 (source by inference, DEC14).
  - The trio parents' birthplace is unrecorded.
  - SAMEA1877489's origin is unknown.
  - The concerns on SAMEA115844173 and SAMEA1877489 await read-level checks.
- **Independent check:** Fable review as above, with no disagreement. A human could reconsider DEC3: parents
  judged wild would add up to two candidates.
- **Counts:**
  - Sequenced: 35.
  - QC pass: 34.
  - Passing wild: 4.
  - Candidates: 4.
  - Selected: 4.
- **Open decisions:** none.
- **Validation:** `python3 src/validate.py aulonocara-stuartgranti` gives 0 errors and 0 warnings.
- **Report:** `report.html` and `papers.md` were rebuilt and inspected. Checked:
  - The usable count traces from 35 sequenced to 34 passing to 4 wild to 4 selected; the 30 non-wild are 26
    captive, 3 captive (possible) and 1 unknown.
  - The four collections and their source links.
  - The 19 settled decisions.
  - The QC failure, SAMEA115844138, and the two concerns with their next check.
  - The figures: PCA with 11 fitted fish, relatedness, heterozygosity and map.
  - The population table.
- **Material warnings:** none. Proposals for the coordinator are in `proposals.md`: pairs for large families,
  unavailable subspecies epithets, and haplotagging.
