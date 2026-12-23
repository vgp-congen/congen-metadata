# Calls: Sus scrofa domesticus (domestic pig)

Fresh review under SPEC 0.2 by v2-b79, 2026-12-22, from the sheet, the congen-metadata records, the GenomeArk QC VCF and the papers in `sources.tsv`. No earlier review of this species was consulted.

## Summary

The sheet holds 14 samples from 9 BioProjects. They are all domestic pigs: French and Swiss Large White, Duroc, Nero Siciliano, Tongcheng, Guizhonghua, Minbeihua, Daweizi, Shaziling and Huai pigs, plus three blood colonies of two UK domestic pigs of unrecorded breed. Every sample is a `bred line`, so **no sample can enter the default wild cohort: sequenced 14, QC pass 12, passing wild 0, candidates 0, selected 0**.

Two samples fail QC:
- SAMN02646525 is a DNA pool of Tongcheng pigs.
- SAMEA115711046 duplicates SAMEA115711124. They are two blood colonies of one animal.

SAMN22234330 and SAMN22234332 (Shaziling2 and Shaziling4) are first-degree relatives. The cohort splits into a European and a Chinese domestic population.

## Sample type

**Question.** Is any sample wild-born or of uncertain origin? This bears on DEC3.

**Evidence.** Every record names a domestic breed or "domestic pig":

- **SAMEA115710963, SAMEA115711046, SAMEA115711124.** `organism` and `ArrayExpress-SPECIES` read Sus scrofa domesticus and `common name` reads domestic pig. No breed is recorded.
- **SAMEA13915333.** Strain LargeWhite. P4 describes it as a herd-book boar born in 1977.
- **SAMEA7059338.** Title "Large White", in the Swiss Large White project. P5 describes the project's boars as sampled through SUISAG. This animal is not individually matched; see *Source attribution* below.
- **SAMN02646525.** Tongcheng pigs. The provider is the Tongcheng County Animal Husbandry Bureau, and P1's abstract calls them "a typical indigenous Chinese breed".
- **SAMN08035066.** P6 identifies it as a boar in the Nero Siciliano native-breed register, ANAS ID 163347. This matches the library name IT163347.
- **SAMN20802202, SAMN20802257.** Guizhonghua and Minbeihua. P3 Table S14 lists both animals by name as "Newly generated". The bases match the runs exactly.
- **SAMN22234328, SAMN22234330, SAMN22234332.** The titles name Daweizi and Shaziling, and the strain is "Chinese indigenous pigs". The `breed` field reads "blood", a misfilled field, and is set aside.
- **SAMN28745148.** Breed Duroc. P7's newly sequenced Durocs came from Wen's Food Group.
- **SAMN43144123.** Huai pig, the assembly animal of P8.

**Alternatives considered.** A domestic pig is a bred line whatever its breed, so the missing breed of the Sanger colonies does not matter. Nothing in any record or paper points to a wild boar, a feral animal or a research colony. Three records name the organism "Sus scrofa scrofa"; see *Taxon names* below. Their breed fields and papers still describe domestic breeds.

**Call.** `bred line` for all 14 samples, with high confidence.
- `type_basis = paper` where a paper matches the animal: SAMEA13915333, SAMN08035066, SAMN20802202, SAMN20802257 and SAMN43144123.
- `type_basis = record` elsewhere.

## Pool-seq: SAMN02646525

**Question.** Is "Tongcheng_pool" DNA from several animals? This is DEC2, a QC failure.

**Evidence for a pool:**
- The authors' Dryad description for P1 (D1, `usageNotes`, author material, so `paper` under POLICY 12) lists "SNPs called from Tongcheng pool and seven Chinese wild boars".
- For the boars it gives genotypes. For the Tongcheng pool it gives "count of reference allele reads" and "count of variant allele reads identified from the Tongcheng sequencing pool".
- In other files it gives genotypes of "four Tongcheng pigs" among 54 individually sequenced pigs.
- So the authors distinguish a sequencing pool from individually sequenced Tongcheng animals. PRJNA238851 holds exactly that: the pool BioSample plus four individual Tongcheng BioSamples, SAMN02646543 to SAMN02646546 (D4). The individual BioSamples are female and have 16.6 to 24.4 Gb each. The pool's sex is "not provided" and it has 84.8 Gb.
- Both sheet runs are one experiment, SRX510749, which P1's PubMed record lists (D2). They are one pool split over two runs.
- Pipeline F is -0.60, against +0.09 to +0.49 for every other sample. That fits pooled reads called as one diploid, but it is supporting evidence only.

**Evidence against or missing.**
- P1 is paywalled: the Wiley PDF returned HTTP 403, and it is neither in PMC nor in Unpaywall. Its methods were not read, and the number of pooled animals is unknown.
- The record's "age 100 day" and "tissue ear" neither state nor exclude several animals.

**Call.** `pool_seq = yes`, `data_basis = paper`, with high confidence that the sample is a pool. The contributor count is in `attention` and in P1's `not obtained` note for a person.

The two pipeline reviewers flagged the excess heterozygosity:
- `REV1 flag: "het < -0.1"`.
- Tool proposal qc:het_f<-0.1, accepted, REV2.

Two flags do not meet criterion 3, so `qc_problems` records `below bar: excess heterozygosity (F -0.60)`. The sample fails as pool-seq in any case.

## Data type and cultured cells (PRJEB71922)

**Question.** These are blood colonies sequenced with "WGS-LCMB". What data type are they, and are they a long-term cell line? This is DEC6.

**Evidence.**
- The BioProject reads: "The study utilizes colonies grown from haematopoietic cells which will be sequenced via WGS-LCMB".
- The ENA experiment XML for ERX15065245, ERX15047928 and ERX15047951 gives library construction protocol "LCMB" (D3).
- SRA strategy and selection are WGS and RANDOM.
- Nothing describes a targeted, transcriptomic or chromatin assay.
- Each BioSample is one colony, titled `<subject>_lo<n>`.

**Call.**
- `WGS`, `data_basis = record`.
- The note `flag: DNA from cultured cells`. The colonies were grown in culture from single blood cells.
- Not a `long-term cell line`. No source calls the colonies immortalised or continuous. Their genotype diagnostics match other 8–12× samples; see *DNA quality* below.

Duplicate rates of 32–41% (qc_report.tsv) fit low-input libraries. No paper was found for this project.

## Taxon names

**Records involved.** SAMN02646525, SAMN08035066 and SAMN43144123 give organism "Sus scrofa scrofa", the nominate European wild boar subspecies. SAMN20802202, SAMN20802257 and SAMN28745148 give "Sus scrofa". The others give Sus scrofa domesticus. This is DEC12.

**Evidence.**
- The three "scrofa" records name domestic breeds (Tongcheng pigs, NS, Huai pig).
- Their papers describe domestic animals: P1 compares Tongcheng pigs with wild boars; P6 calls the Nero Siciliano boar "a male domestic Nero Siciliano pig"; P8 sequenced a Huai pig.
- Genetically, SAMN08035066 and SAMN43144123 sit among the other domestic pigs (PCA, `kinship/pairs_stats.tsv`).

**Call.** A naming choice of the submitter, not another taxon.
- `other_problem = none`.
- The note `recorded as Sus scrofa scrofa`.
- The draft's `recorded subspecies: scrofa` was replaced, because that subspecies conflicts with the focal taxon and with the breed fields.
- Records giving Sus scrofa domesticus keep `recorded subspecies: domesticus`.

## Provenance of domestic breeds

**Question.** Should a farm, provider, breeding company, sampling place or record country be recorded as biological provenance for a domestic pig? Examples: "United Kingdom" for the Sanger colonies, "China: Nanjing, Jiangsu" for the Huai pig, and the Hunan `isolate` places. This is DEC7.

**Evidence and rule.**
- SPEC 6.5 places a captive or bred-line animal at its founders' wild origin when that is documented. When only a facility, provider or holding is known, it leaves provenance empty, including the country.
- No domestic breed here has a documented wild founding population. A breed's home region, the farm that sold the animal and the country where blood was drawn are holdings, not wild origins.

**Call.** For all 14 samples, `location`, `latitude` and `longitude` are empty and `location_basis = none`. The useful places go in `location_notes`.

The Huai pig's two accounts disagree:
- The record and P8 say Nanjing.
- P8's coordinates, 31.5267 N 120.5875 E, do not fall at Nanjing.

Neither is used. The conflict is noted in `location_notes` and `attention`.

The SPEC does not say this explicitly for domestic breeds, so a clarification is proposed in `proposals.md`.

## Source of PRJNA531381

**Question.** Which paper generated the Daweizi7, Shaziling2 and Shaziling4 runs? This is DEC8, `sample_match`.

**Evidence.**
- No paper cites PRJNA531381, its study SRP211773 or the runs as its own data. The Europe PMC hits are reuse papers such as P9.
- P2 (Ma et al. 2022, Mol Ecol Resour) matches on independent details:
  - **Institution and authors.** The BioSamples' submitting centre is Hunan Agricultural University, and P2's authors are at its College of Animal Science and Technology.
  - **Description.** The project describes "the most contiguous Chinese local pig genome so far" and "Asian specific SV". P2's title and abstract describe a highly contiguous Ningxiang genome and "Asian-specific SVs and SNPs".
  - **Design.** P2's abstract analyses "whole genome resequencing data of 73 Chinese pigs, representing 17 geographically isolated breeds". The project's resequencing submission, SRA1199155, holds 56 WGS runs: seven animals of each of eight Chinese breeds, including the three sheet animals.
  - **Timing.** The runs were released on 2021-10-18 and P2 was published online on 2021-11-10.

**Limits.** P2 is paywalled (HTTP 403, not in PMC, no Unpaywall copy). Its data statement, per-breed counts and sample table are unchecked. 56 runs fit within, but do not equal, 73 animals: P2 may have added public data.

**Call.** `source_paper = P2`, `link = sample_match`, with moderate confidence. No other candidate fits.

## Source attribution of PRJEB39374 (SAMEA7059338)

**Evidence.**
- P5's data statement names PRJEB39374, so `link = data_availability`.
- The sheet run belongs to the project's first submission, ERA2770093, with 77 samples. It was released on 2020-07-16, before P5 (2021) and before the later papers P13 and P14 that also cite the project.

**Limits.** The project holds 124 samples, more than P5's 70 boars spread over two projects. P5 gives no animal list, and its `.xls` supplements could not be opened. ETH_PIG_76 therefore cannot be tied to one of P5's boars.

**Call.** The attribution rests on the data statement and timing and is recorded in `bioprojects.tsv` with this caveat. The sample type does not depend on it.

## Kinship panel and sex chromosomes

- **Panel.** `kinship/panel.json` uses autosomes 1–18 (CM107792.1–CM107809.1). X is CM107810.1 and Y is CM107811.1. Source: the NCBI sequence report for GCA_048338725.1 (D5) and the male reference BioSample SAMN42780387.
- **X behaves as expected.**
  - Recorded males (SAMEA13915333, SAMN08035066, SAMN20802257, SAMN43144123) show X depth 0.45–0.54 of the autosomal median and X heterozygosity 0.03–0.05.
  - Recorded females (SAMN20802202, SAMN22234328, SAMN22234330, SAMN22234332) show 0.92–1.0 and 0.11–0.18.
- **Samples without a recorded sex.**
  - SAMEA7059338 and SAMN28745148 look male (X 0.45). That fits P5's boars and a Duroc.
  - The three Sanger colonies look female (X 0.9–1.0, heterozygosity 0.13).

No sex label was changed, and no `sex.tsv` was needed (`kinship/chromosome_stats.tsv`).

## Kinship calibration

This is DEC1, POLICY 25 and 34.

**Cohort.** The diagnostic cohort is 13 samples; the pool is excluded. The filtered KING–IBS0 picture in `kinship/kinship.html` is dominated by two ancestry groups.

| Comparison | Filtered KING | Filtered IBS0 |
|---|---|---|
| European pigs (Large Whites, Duroc, Nero Siciliano, UK colonies) with each other | -0.04 to -0.39 | 0.033–0.069 |
| Chinese breeds with each other | -0.21 to -0.51 | 0.074–0.103 |
| Between the European and Chinese groups | about -0.7 to -1.3 | 0.14–0.18 |
| Huai pig with all others | -0.16 to -0.59 | lowest with European pigs |

These negative values reflect breed and continental structure in a mixed cohort, not data problems. No individual shows a whole-row shift beyond its group.

**Pairs that stand out.** Two pairs stand out at every setting (dp6, filtered, dp10, strict, tv) and on both panels:
- SAMEA115711046 and SAMEA115711124: one genome.
- SAMN22234330 and SAMN22234332: first degree.

**Partners and flags.** Every sample has 12 scorable partners, so there are no insufficient-kinship flags.

**Lead examined: SAMEA115710963 with the SSCRD0032b colonies.** At the permissive gq20 setting, with no depth or balance filter, KING rises to +0.06 and +0.09. Explanation:
- SAMEA115710963 is the shallowest sample (8.2×) and gains many low-depth heterozygotes there.
- Its heterozygote sharing at gq20 with the colonies (0.436) equals that with its other European partners (0.42–0.48).
- Every filtered setting is negative.

Read as unrelated.

**Limits.** No breed has more than two animals in the cohort, so within-breed background kinship cannot be calibrated.

## Same genome: SSCRD0032b colonies

**Pair.** SAMEA115711046 and SAMEA115711124. This is DEC4, POLICY 13, 22 and 34.

**Evidence.**
- Primary panel: 39,134 joint sites with 0 opposite homozygotes.
- KING 0.4934, hetconc 0.987 (6,968 shared of 7,061 and 7,062 heterozygotes), discordance 0.011.
- KING 0.491–0.499 and IBS0 0 at dp6, dp10, tv and strict. The whole panel gives the same.
- By contrast, the first-degree Shaziling pair has 812 opposite homozygotes and hetconc 0.58. A relative or heterozygote dropout cannot explain the colonies' pattern.
- The records share subject SSCRD0032b (colonies lo0006 and lo0049), with the same project, plate and tissue.
- Both pipeline reviewers accepted the tool proposal king:duplicate for SAMEA115711046.

**Call.** `same genome`, `same_animal = yes`, `records = match`, with high confidence.
- Keep SAMEA115711124, which has the higher mean depth (10.75 against 9.62×).
- SAMEA115711046 fails as `duplicate of SAMEA115711124`.

## Close relatives: Shaziling2 and Shaziling4

**Pair.** SAMN22234330 and SAMN22234332. This is DEC5, POLICY 41.

**Evidence.**
- Filtered KING 0.2529, with 0.249–0.257 across settings and panels.
- IBS0 0.0097 (812 opposite of 83,497). That is about one eighth of each animal's IBS0 with the other Chinese breeds (0.074–0.078).
- k0 0.21. Full siblings expect about 0.25.
- 812 opposite homozygotes at 23–25× depth argue against parent and offspring, but both readings are first degree.
- Not one genome: hetconc 0.58, discordance 0.475.
- Both are female Shaziling pigs from Xiangtan.
- Tool proposal king:relative-first, accepted, REV1.

**Call.** `close relative`, `separate`, with high confidence in first degree. Neither animal is a cohort candidate, so the default cohort is unchanged.

**Limit.** No third Shaziling animal is in the cohort to calibrate background kinship within the breed.

## DNA quality

This is DEC9, POLICY 23 and 47. All 13 cohort members were screened. The comparison groups in `kinship/comparison_groups.tsv` are depth 8–13×, depth 23–57× and the three LCMB colonies. Results are in `kinship/qc_comparisons.tsv`.

- **LCMB colonies.** Allele-balance tails and private-heterozygote balance are slightly wider than in the depth-matched group:
  - `ab_low_tail` 0.022–0.042 against a median of 0.025.
  - `private_ab_out` 0.11–0.75, but on only 9–18 private heterozygotes.
  - `ab_shift` 0.018–0.025 against 0.017.
  - Shared heterozygote balance matches (`shared_ab_out` 0.035–0.057 against 0.035).

  Ti/Tv (2.41–2.48), the C>T skew fraction (0.33–0.37) and `het_ratio` (0.94–1.03) are ordinary. Nothing here would change ordinary use, so these samples pass with no note.
- **SAMEA7059338 (92.32% mapped, against 99.31–99.95% for the others).** Every genotype diagnostic sits at or near the depth-matched median, so the unmapped reads do not affect the calls. Pass, no note.
- **SAMEA13915333.** A 1977 boar whose DNA may come from semen frozen many years ago. Ti/Tv 2.47 and a C>T skew fraction of 0.35 match its depth peers, with no damage pattern. Pass.
- **Higher-depth samples.** The 23–57× samples have lower allele-balance tails, as depth predicts.

**Call.** All 12 QC-passing samples pass DNA quality, with no notes and no concerns.

## Default cohort

This is DEC10. There are no wild or possibly wild samples (DEC3), so `unrelated.tsv` has no candidates and the default cohort is empty. This is a completed empty set, not a pending selection. The zero comes from the dataset: it is a domestic taxon, and every sequenced animal is a breed animal.

## Populations

This is DEC11, POLICY 42.

**Evidence.**
- PC1 of the report PCA explains 31% of the variance. It separates the European pigs (PC1 0.24–0.26) from the Chinese breeds (-0.35 to -0.42).
- IBS0 shows the same split.
- P3 Table S13 assigns Duroc and Large White to its Western domestic group, and Guizhonghua, Minbeihua, Daweizi, Huaizhu and Tongcheng to its Eastern domestic group.

**Call.** Two populations: "European domestic" (7 samples) and "Chinese domestic" (5 samples).

**Left unassigned:**
- The Huai pig SAMN43144123. It sits between the groups on PC1 (0.07) and shares fewer opposite homozygotes with the European pigs than with the Chinese breeds, despite P3's published grouping of Huai pigs. No cause is claimed.
- The Tongcheng pool, which has no individual genotype.

**Residual structure.** Strong breed structure remains within both groups. PC2–PC4 separate single Chinese breeds.

## Independent review

A separate reviewer (Fable) was given the inputs and rules, not these calls. It read only, and gave its own reading on four questions:
1. Pool-seq.
2. Sample type for all 14 samples.
3. Data type and cultured cells.
4. The SSCRD0032b identity.

**Where it agreed:**
- **Pool-seq.** `pool_seq = yes`, basis `paper`, with high confidence. The decisive evidence is the Dryad pool description beside the four individual Tongcheng pigs. The contributor count is unknown.
- **Sample type.** `bred line` for all 14, with no `(possible)` or `unknown`.
- **Data type and cultured cells.** `WGS` with `flag: DNA from cultured cells` and no basis for a long-term cell line.
- **SSCRD0032b colonies.** Same genome, `records = match`, keep SAMEA115711124.

**Differences in basis:**
- **SAMN20802202 and SAMN20802257.** Fable used `paper`. This review agrees.
- **SAMN28745148.** Fable preferred `record`, because no per-sample match was checked. Adopted.

**Other points Fable raised, all checked and recorded:**
- Shaziling2 and Shaziling4 form a full-sibling pattern.
- The gq20 rise in KING for SAMEA115710963.
- Taxon names in `organism`.
- Misfilled fields: "host scientific name", sub_strain 1977 and "biological replicate".
- The Huai coordinates conflict.
- The low mapping rate of SAMEA7059338.

**No disagreement remains.** The close-relative call did not change the default cohort, so it was not sent for separate review.

## Sign-off

- **Review.** 2026-12-22, v2-b79. Fresh review under SPEC 0.2 from baseline commit `d429668`, applying POLICY rulings 1–55.
- **Sources checked.**
  - Papers P3–P8, read in full with their supplements where needed.
  - The Dryad dataset description for P1 (D1).
  - PubMed records for P1 and P2 (D2).
  - ENA run reports and experiment and sample XML for all nine projects (D3).
  - NCBI BioProject and BioSample XML (D4).
  - The assembly sequence report (D5).
  - Reuse and later papers P9–P15, read and rejected.
- **Gaps.**
  - P1 (Tongcheng; would give the number of pooled pigs) is paywalled.
  - P2 (Ningxiang; would give the data statement and sample table for PRJNA531381) is paywalled.
  - No paper was found for PRJEB71922 (Sanger blood colonies).
  - P5's `.xls` supplements were not opened, so ETH_PIG_76 is attributed to P5 at project level only.
  - None of these gaps can change a QC or type call.
- **Independent check.** A Fable reviewer, given the evidence and rules first, agreed on the pool-seq call, on `bred line` for all 14, on WGS with the cultured-cells flag, and on the same-genome pair and its kept copy (see *Independent review*). No human review is needed for any call. The two paywalled papers are listed for a person.
- **Counts.**

  | Stage | Count |
  |---|---|
  | Sequenced | 14 |
  | QC pass | 12 |
  | Passing wild | 0 |
  | Candidates | 0 |
  | Selected | 0 |

  The two QC failures are SAMN02646525 (pool-seq) and SAMEA115711046 (duplicate of SAMEA115711124).
- **Open decisions.** None.
- **Validation.** `src/validate.py`: 0 errors, 0 warnings.
- **Report.** `report.html` and `papers.md` were generated and inspected. The usable count traces 14 sequenced, then 13 individual WGS (minus the pool), then 12 passing QC (minus the duplicate), then 0 wild (12 bred line), then 0 selected. The decisions, QC failures, flags, PCA (11 fitted, Shaziling2 projected), relatedness and QC figures, source rows and reanalysis notes were checked.
