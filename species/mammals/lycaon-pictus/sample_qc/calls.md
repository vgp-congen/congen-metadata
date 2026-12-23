# Lycaon pictus: judgement calls

Fresh review under SPEC 0.2 by v2-a7 on 2026-12-20, from baseline commit `7a0d082`.

Decision IDs refer to `decisions.tsv`. Source keys refer to `sources.tsv`. "Batch" means the 20 PRJNA1313134 samples (P5):
- MTP01–MTP10 are SAMN50885739–SAMN50885748.
- FRM01–FRM10 are SAMN50885749–SAMN50885758.

**Independent review.** A separate reviewer (Fable) read the rules and the evidence without seeing these answers. It returned its own reading of six consequential questions, summarised under "Independent review" at the end.

## Data type: linked reads and conventional libraries (DEC1, DEC8; DEC19 since 2026-12-23)

**Question.** Are the PRJNA488046 libraries whole-genome 10x linked reads? The samples are SAMN09917439 (Sister 1), SAMN09917479 (Sister 2) and SAMN09917480 (Eureka). The answer decides whether the reviewers' calls count.
- Both reviewers called "missingness for depth" on all five pre-2019 genomes: REV1 flagged, REV2 failed.
- On plain WGS that is one fail plus one flag, which meets criterion 3.
- On WGS: 10x the missingness reasons are not counted (POLICY 11). Nor are REV2's accepted `qc:het_f<-0.1` proposals on SAMN09917479 and SAMN09917480.

**Evidence for 10x.**
- P2 Methods: "We constructed one sequencing library per individual using the 10x Genomics Chromium System with 1.2 ng of HMW input DNA". The genomes were assembled with Supernova.
- Each sample has one sheet run. Each run's experiment (SRX4713674, SRX4713675, SRX4713676) carries DESIGN_DESCRIPTION "10x Genomics Chromium".
- The instruments match P2 (HiSeq 4000 for Sister 1, HiSeq X for the others).
- The supplement's read counts equal the runs for Sister 2 and Eureka.

**Evidence against.**
- "10x Genomics Chromium" alone is the bare label POLICY 11 warns about. Here the paper's description of HMW input and linked-read assembly removes that doubt.
- Sister 1's supplement yield (1,200 million read pairs) does not match its run (724 million spots). There is only one run, so no mix of preparations is possible.

**Call.** `WGS: 10x` for all three, with high confidence. All three pass the QC rules, and the reviewers' comments stay in `reviewer_comments`.

**Campana genomes (DEC8; library finding now carried by DEC19).**
- SAMN04312208 and SAMN04312209 are conventional double-indexed KAPA libraries: P1 Methods, and DESIGN_DESCRIPTION for SRX1460795 and SRX1460797.
- No exception applies, so the same two reviewer calls make both fail by rule: "missingness high for its depth".
- Their own data agree with the reviewers:
  - F_MISS is 0.17 and 0.24 at 9–10×.
  - The Kruger and Dog10K conventional genomes have F_MISS 0.03–0.05 at 13–20×.
  - Pipeline F is 0.54–0.55, from 2 × 250 bp reads with low effective depth.

**Reassessed:** Superseded 2026-12-23 by DEC19 (POLICY 11, 23, 56). DEC19 restates the library finding unchanged: conventional double-indexed KAPA shotgun libraries, WGS, with no library exception. The reviewer calls no longer fail a sample automatically. Both genomes now pass with notes; the missingness is coverage dropout, and heterozygotes are under-called at above-median depth; see Reassessment under POLICY 56.

## Sample type and provenance

### Dog10K samples SAMN19522958 and SAMN19522959 (DEC2)

**Question.** Where did these two wild dogs come from?

**What is known.**
- The records give provider "The Dog Genome Project, university Rennes", tissue blood and breed "lycaon pictus". There is no place, date or age.
- BioProject PRJNA648123 is the Dog10K resequencing project and links no paper.
- The Dog10K paper (P4) names the BioProject, but its sample table does not list them or any Lycaon.
- Their library numbers (FAM006558, FAM006566) fall inside the Rennes series FAM006540–FAM006589. P4 Table S1 lists the rest of that series as French breed-dog samples, for example FAM006557 Leonberger and FAM006559 Irish Setter.

**Alternatives.**
1. **Animals held in captivity in Europe**, bled through the same veterinary channel as the pet dogs. Wild dogs do not live wild in Europe; birthplace unknown.
2. **Blood sent to Rennes from wild animals in Africa.** Nothing describes this, but nothing excludes it.

**Call.** `captive (possible)`, `type_basis = judgement`, with the note "origin unknown: may be wild-born or captive-bred". Provenance is empty and `location_notes` describes the collection. Confidence is low to moderate; `unknown` would be the fallback.

**Effect.** Both values keep the two out of the passing wild count. Neither the QC result nor the PCA fit depends on the choice.

**Genetics, context only.** The two are unrelated to each other (KING −0.06 over 62,180 sites). Neither is close kin to any other sample.

**Reassessed:** 2026-12-21 (POLICY 49, 54): unchanged. The Rennes accession gives no origin by itself, but its documented context, a French breed-dog sample series in a country with no wild population, supports `captive (possible)` under ruling 54; see Reassessment.

### Other types (paper basis)

- **Eureka** (SAMN09917480) is `captive` with the note "zoo animal": "a captive born individual" at the Endangered Wolf Center [P2].
  - Its mother descends from a wild-caught Limpopo male and a wild-caught Botswana female. The father is not described.
  - With no single wild origin, provenance is empty and `location_notes` gives the ancestry (SPEC 6.5).
  - "Zoo animal" is the nearest SPEC term for a captive-born animal of a conservation centre.
  - **Reassessed:** Superseded 2026-12-21 by DEC18 (POLICY 54): the note is now `captive facility`; see Reassessment.
- **Hwange sisters** (SAMN09917439, SAMN09917479) are `wild`, sampled from a wild pack during collaring [P2].
- **Kruger female** (SAMN09924608) is `wild`, a member of the Skukuza pack [P3; record].
- **Hluhluwe-Imfolozi male** (SAMN04312208) is `wild`: born in a reintroduced park population to parents translocated from Limpopo [P1]. Note `reintroduced population`.
- **Laikipia female** (SAMN04312209) is `wild`, from a naturally recolonized population [P1].
- **MTP01–MTP10** are `wild` with the note `reintroduced population (managed metapopulation, South African private reserves)`.
  - They are free-living reserve animals of a population founded from Kruger and Botswana wild dogs, bled during translocations [P5].
  - No source suggests captive-bred animals among them.
- **FRM01–FRM10** are `wild`: free-roaming animals bled during de-snaring [P5].

### Free-roaming provenance (DEC13)

**FRM05–FRM10.** The records say Zimbabwe, provider AWCF.
- P5's only Zimbabwean FRM locality is the Savé Valley Conservancy.
- Location is therefore "Zimbabwe: Savé Valley Conservancy", basis paper, with no coordinates.

**FRM01–FRM04.** The records say South Africa, provider EWT. P5 places South African FRM sampling "in Waterberg and Limpopo". The region is not used, for two reasons:
- **FRM01–FRM03.** Their record dates (2020–2021) lie outside P5's FRM sampling period (2010–2015). Their field-number series (EWT230/231/234) matches the MTP samples (EWT235–EWT349). Genetically they are one first-degree family, distinct from both MTP and the Zimbabwean cluster.
- **FRM04.** Its field number (S6) and date (2015-10-07) match the Zimbabwean S-series batch. Its closest relatives are the Zimbabwean FRM07 and FRM08.
- So the record country is kept and the region is left out. Genetics cannot supply a locality, and Zimbabwe supplies dispersers into South Africa [P5].
- P5 Table S1 [P6, not obtained] should settle both questions.

## PRJNA488093: link to Chavez et al. 2019 by sample match (DEC11)

**Question.** Which paper generated SRR7759802 (SAMN09924608)?

**Evidence.**
- The BioProject has no publication, and Europe PMC finds neither PRJNA488093 nor SRP158944.
- P3 Table S1 lists SAMN09924608 as "This Study" (27.93×, 65 Gbp). Its Data Availability points to Table S1.
- P3 Methods describe the animal and the library, matching the record and BioProject on several independent details:
  - a female of the Skukuza pack in Kruger;
  - 100 bp paired reads on a HiSeq2000;
  - library and sequencing by the Berkeley QB3 laboratory.
- The submitting centre (UCLA) is the first author's institution.

**Discrepancies.**
- P3 writes "LPI_RKW 4881" and "SF581" where the record has RKW481_SF5.
- P3's 65 Gbp covers both libraries of the BioSample, but the sheet uses one.

**Call.** P3 is the source, `link = sample_match`, with high confidence. The BioSample accession in a "This Study" row is close to a data statement.

## DNA quality (DEC4, DEC5, DEC6)

### Comparisons used

`kinship/comparison_groups.tsv` defines three protocol groups:
- the 10x group (3 samples);
- the PRJNA1313134 batch (20 samples; HiSeq 2500 2 × 150, 6–8×, duplicates 32–51%);
- the conventional libraries outside PRJNA1313134 (5 samples).

It also defines MTP and FRM subgroups. The full cohort summary is in `qc_comparisons.tsv`.

The lead also computed raw allele-balance tails directly from the QC VCF:
- calls: autosomes, raw 0/1 calls with AD total ≥ 8;
- measure: fraction with ALT fraction < 0.25 or > 0.75.

The tails by group:

| group | below 0.25 | above 0.75 |
|---|---|---|
| conventional | 0.05–0.13 | 0.02–0.08 |
| batch peers of MTP07 | 0.28–0.36 | 0.032–0.050 |
| Sister 1 | 0.233 | 0.021 |
| Sister 2 | 0.384 | 0.022 |
| Eureka | 0.281 | 0.041 |
| MTP07 | 0.331 | 0.087 |

The batch's large low tail is shared by all 20 samples. It reflects low-depth, high-duplicate libraries and is not individual.

**Damage screen** (`substitutions.tsv`). No sample shows a C>T excess among private or skewed heterozygotes against comparable samples, and all are modern blood samples. No damage concern was raised.
- In every sample the C>T skew fraction is within 0.06 of T>C, the transition class that damage does not produce.
- C>T private counts are 1.0–2.5 times T>C private counts in every group, the Kruger and Dog10K controls included.
- The 10x genomes' excess lies in the transversion classes, not in C>T.

### Sister 2 (SAMN09917479): pass with concern (DEC4)

**Observation.** Sister 2 carries a large excess of heterozygous calls at low ALT fraction. They are mostly private and rich in transversions.
- Pipeline F is −0.36 against −0.03 for her litter-mate Sister 1 on the same call set, about 30% more heterozygous calls.
- Private transversion heterozygotes number 1,816; Sister 1 has 499, Eureka 811, and every non-10x library 12–182.
- Ti/Tv of heterozygotes is 1.26 (Sister 1 1.70, Eureka 1.47, species median 2.23).
- 26% of DP ≥ 15 heterozygotes sit at 10–25% ALT (Sister 1 11%, Eureka 14%).
- `ab_mid` is 0.57 (Sister 1 0.72) and `ab_shift` 0.152 (Sister 1 0.072).

**Breadth.** The excess of skewed heterozygotes over Sister 1 is spread over all 38 autosomes, the largest share 4.3% (`chromosome_stats.tsv`). The X chromosome shows the same pattern. No regional explanation applies.

**Explanations tested.**
- **Mixture of another wild dog.** This would raise the > 0.75 tail and add segregating, transition-rich alleles. Sister 2's high tail (0.022) equals Sister 1's, and the excess is private and transversion-rich. Contradicted.
- **The partner-specific shift toward Sister 1** (+0.063) is within the range seen for other first-degree pairs (+0.02 to +0.08). It is explained by relatedness.
- **Deamination damage.** Contradicted: C>T is the least skewed class.
- **10x protocol.** All three 10x libraries carry the same artefact class; Sister 2 is the extreme.
- **Facility (HudsonAlpha) versus platform (HiSeq X).** Not separable. Eureka was made at 10x Genomics, sequenced on HiSeq X, and resembles Sister 2 on `ab_shift` (0.144) and skew by chromosome.

**Effect on use.**
- After the standard depth, genotype-quality and allele-balance filters, her heterozygosity matches her sister's: filtered het rate 0.176 against 0.179, filtered F −0.054 against −0.033. Her KING with Sister 1 (0.31) fits sisters.
- A residue survives filtering:
  - `tv_delta_het_rate` is +0.001, the only positive value in the cohort (Sister 1 −0.013).
  - Her filtered KING against the same 26 partners averages 0.033 lower than Sister 1's.
- Anyone using the pipeline genotypes without allele-balance filtering would see inflated heterozygosity.

**Call.** Pass with concern. The concern is a substantial departure from the protocol-matched litter-mate, corroborated by several measures, with no satisfactory explanation. A read-level check could settle use: are the ALT reads at about 200 of these sites confined to the 10x barcode region or to shared read starts?
- **Not fail.** The filtered data are close to ordinary, and the cause is plausibly a removable library artefact.
- **Not pass.** The delivered genotypes carry a demonstrated non-biological excess that partly survives filtering.

**Default subset.** No effect, because Sister 1 represents the sister pair either way.

### Sister 1 and Eureka: pass (DEC5)

Both share the 10x artefact at a lower level: private Tv 499 and 811, against 12–182 in the non-10x libraries.

**Sister 1.**
- Its pipeline F (−0.03), filtered F and kinship are ordinary.
- It is the least affected 10x genome.

**Eureka.**
- Pipeline F is −0.11. REV1 rejected the `qc:het_f<-0.1` proposal, and REV2 accepted it, a reason not counted on 10x data.
- Its filtered heterozygosity is the cohort's highest (0.194).
- Part of this is plausibly biological: its ancestry joins South Africa and Botswana [P2].
- No litter-mate control exists to separate artefact from biology.

**Call.** Pass for both. The line falls between Eureka and Sister 2 because only Sister 2 has a direct control: her litter-mate on the same calls shows the excess is not biological. She is also the only sample whose transversion heterozygosity stays raised after filtering. Eureka is the borderline case.

**Effect.** Eureka is captive and outside the default subset; only its place in the PCA fit depends on this call. The common protocol is shown by the `10x` note.

**Reassessed:** Superseded 2026-12-21 by DEC16 (POLICY 39): both pass with notes (`DNA quality note:`); see Reassessment.

### MTP07 (SAMN50885745): pass with concern (DEC6)

**Observation.** Measured against its 19 batch peers (same protocol and depth):
- Allele-balance shift is 0.126 (peer median 0.073, scaled MAD 0.011, next highest 0.092). It is raised against all 27 partners, with no single donor.
- `het_ab_skew` is 0.499 (peer maximum 0.440).
- Raw heterozygotes above 0.75 ALT fraction are 8.7% (peers 3.2–5.0%), with a matching low tail and the lowest central fraction (0.341). That is about 255 excess sites of 5,351.
- The excess is spread over 36 of 38 autosomes, the largest single share 7.7% (lead's per-chromosome count from the VCF).
- The skewed heterozygotes have an ordinary Ti/Tv (2.42) and ordinary private counts. They look like real segregating alleles, unlike the 10x artefact.
- MTP07's KING row is positive with 8 of 9 MTP partners (0.05–0.11), where unrelated MTP pairs sit at −0.08 to +0.05.

**Alternatives.**
- **Genuine second-degree kinship to the MTP03/MTP04/MTP05/MTP08 family.** This explains part of the row but not the broadened allele balance, nor the lift with MTP02, MTP06 and MTP09.
- **Library over-dispersion.** This would not raise the directed shift.
- **Low depth.** Shared by the whole batch.

**Against the concern.**
- The magnitude is small (3–5% of heterozygotes).
- Heterozygosity (filtered het rate 0.167), `hom_mixed` and `vis_homref` are ordinary.
- The supporting statistics are consequences of the same calls.

**Call.** Pass with concern, low to moderate confidence; pass with a note is the close alternative. The pattern is consistent with a low-level second genome but does not establish one. A mixture would bias MTP07's kinship with relatives and its heterozygosity, so investigation could change its use.

**Next check.** Compare read-level other-allele fractions at MTP07's confident homozygous sites where the cohort is polymorphic against monomorphic sites, using batch peers as controls.

**Effect.** MTP07 leaves the default subset and the PCA fit. MTP07 carries only `prefer separate` links, so no other sample's selection depends on it.

### Other observations, no action

- **Batch duplicates and coverage.** The batch has 32–51% duplicates and pipeline depth 6–8×, against P5's target of ~15×. All samples pass the rules.
  - REV2 accepted the `qc:called_depth<5` flag on FRM02 (SAMN50885750); REV1 rejected it. Shown as "below bar: low depth".
- **FRM04 (SAMN50885752)** has the batch's lowest mapping rate (85.7%) and proper-pair rate (84.5%). Its genotype statistics are ordinary: allele balance, heterozygosity, shift. Recorded in `attention` only.
- **Kruger and Dog10K genomes.** Filtered F of 0.24 (SAMN09924608, SAMN19522958) and 0.35 (SAMN19522959) at adequate depth. This means a heterozygosity deficit relative to a cohort dominated by Tensen samples. The Kruger population is known for low diversity, and the Dog10K animals' population is unknown. It is not a QC problem.

## Kinship calibration (DEC3)

**Reassessed:** 2026-12-21 (POLICY 41, 45): kinship rerun with the current code, every pair statistic unchanged; FRM04 with FRM07 and FRM08 and MTP04/MTP05–MTP08 are read against the first-degree standard in DEC14; see Reassessment.

**Panel.**
- Primary: autosomes CM082672.1–CM082709.1. X (CM082710.1) is analysed separately. Unplaced scaffolds are whole-panel only [D5].
- The reference is male, with X represented and no Y target.
- Primary and whole-panel results agree for every reviewed pair (KING differences ≤ 0.015; no relationship appears on one panel only).

**Sex.** X depth relative to autosomes (`chromosome_stats.tsv`) is bimodal, about 0.5–0.67 against 1.0–1.2.
- Every recorded sex in the other projects agrees with it.
- For the batch, where sex is unrecorded, it was used only to test the MTP04/MTP05 prediction below. No sex label was changed.

**Cohort.** All 28 samples are in the diagnostic cohort (no pools, non-WGS or other species). Every sample has 27 scorable partners.

**Reading of `kinship/kinship.html` and the tables.**

| Class | Pairs | KING | IBS0 | k0 | hetconc | Other |
|---|---|---|---|---|---|---|
| Same genome | MTP04–MTP05 | 0.47 | 0 | — | 0.94 | discordance 0.08 |
| First-degree | MTP01–MTP10, MTP03 with MTP04/MTP05/MTP08, FRM01–FRM02–FRM03 trio | 0.21–0.29 | 0.005–0.011 | 0.16–0.35 | 0.56–0.66 | discordance 0.43–0.51 |
| Documented sisters | Sister 1–Sister 2 | 0.31 | 0.003 | 0.10 | — | 33–49× |
| Unrelated, within MTP | | −0.08 to +0.05 | 0.026–0.036 | — | — | |
| Unrelated, Zimbabwean FRM cluster | | 0.00 to 0.09 | — | — | — | small population, raised background |
| Unrelated, between populations | | negative | — | — | — | Kenya near −0.3 |

- The documented sisters are the one independent pedigree anchor. They sit at full-sibling level, so the paternity is probably shared.

**Depth limits.**
- The batch pairs have 3,000–10,000 joint filtered sites.
- The duplicate pair gives an empirical noise measure. MTP04 and MTP05 against the same 26 partners differ in KING by a mean of 0.022 (SD 0.024).
- So differences under about 0.05 are not resolvable here: first against second degree for FRM04–FRM07/08 and MTP04/MTP05–MTP08, and third degree against background for MTP02–MTP09 and FRM05–FRM08.
- dp6_gq20 reads 0.03–0.06 higher than filtered, and dp10_gq20 rests on 500–3,000 sites. Ranks are stable across the three settings.

**Whole-row shifts.**
- MTP07 is raised within MTP; see DEC6.
- FRM04 is raised within its cluster (0.05–0.14). It has the batch's lowest mapping rate, so its weaker ties are read cautiously.
- No other row is shifted.

**External agreement.** P5 removed FRM1, FRM2, MTP1, MTP4 and MTP8 for relatedness r > 0.15. That matches the first-degree structure here and supports the label mapping.

### MTP04 (SAMN50885742) and MTP05 (SAMN50885743): same genome (DEC7)

**Genetics.**

| Setting | KING | Opposite homozygotes / joint sites | hetconc |
|---|---|---|---|
| filtered | 0.469 | 0 / 9,003 | 0.94 |
| dp6_gq20 | 0.466 | 0 / 14,310 | — |
| dp10_gq20 | 0.483 | 0 / 2,966 | — |
| transversions | 0.471 | 0 / 3,088 | — |

- The whole panel is unchanged. First-degree pairs have hetconc 0.56–0.67 and discordance 0.40–0.51; this pair has 0.94 and 0.08.
- **Predictions that held.**
  - Equal KING with third parties: MTP03 0.241/0.231, MTP08 0.167/0.180, MTP07 0.092/0.086.
  - The same X dosage: both female-like, with no opposite X homozygote.
  - Ordinary allele balance in both, so no mixture.
- PLINK's 0.229 is depressed by heterozygote dropout at 7×.
- These are two libraries, not one file twice: different runs, read counts (233.6 M against 202.4 M), duplicate rates (45.7% against 31.9%) and mapping rates.
- Parent–offspring or siblings cannot produce this pattern. Documented monozygotic twins do not exist here.

**Records.**
- The records agree on group (MTP), country, provider (EWT), tissue and unrecorded sex.
- They differ only in field number (EWT283 against EWT284) and collection date (2019-06-01 against 2018-12-12).
- Each date matches a sampling of close relatives: MTP03 on 2019-06-01 and MTP08 on 2018-12-07.
- Two histories fit:
  1. One dog was bled at two translocation events. P5 bled MTP animals "during translocation operations".
  2. One blood sample was processed twice under adjacent numbers.
- Under either history, every field used here (type, place, group) is right for the retained sample. Only the date and field number of the kept record may belong to the other label.
- P5 counts MTP4 and MTP5 as two animals and removed MTP4 for relatedness.

**Call.** `same genome`, `same_animal = yes`, `records = compatible`, keep SAMN50885743 (depth 8.42 against 7.40). SAMN50885742 fails as its duplicate. Confidence: identity high, records moderate.
- **Drop both** (POLICY 22) is not warranted, because nothing the review publishes depends on which record is right.
- **Would change it:** if P5 Table S1 [P6] gives the two different sexes, reserves or packs, the records conflict and both should be dropped.

### Weaker and family ties (DEC9)

Each pair's evidence is in `pairs.tsv`.

**Separate.** All first-degree pairs, plus two uncertain pairs:
- MTP04/MTP05 with MTP08: KING 0.17–0.18, dp6 and dp10 0.20–0.22; first or second degree.
- FRM04 with FRM07 and FRM08: IBS0 0.009, as low as the first-degree FRM trio, but KING only 0.12–0.14. First-degree with dropout or second-degree. FRM07 and FRM08 are unrelated to each other.

**Prefer separate.**
- MTP02–MTP09 (0.075): about three spreads above the MTP background.
- MTP03, MTP04 and MTP05 with MTP07 (0.09–0.11): second-degree-like, but MTP07's row is raised.
- FRM05–FRM08 and FRM09–FRM10 (0.095, k0 0.48–0.53).

**None.**
- FRM04–FRM09 and FRM04–FRM10 (0.08–0.09): inside FRM04's raised row.
- FRM05–FRM06 and FRM06–FRM09 (0.08): the cluster background.
- MTP06–MTP07 (0.07): inside MTP07's row.

**Insufficient kinship information.** No sample is flagged: all have 27 scorable partners and at least 3,000 joint sites with relevant peers.

**Reassessed:** Superseded 2026-12-21 by DEC14 (POLICY 41): FRM04 with FRM07 and FRM08 are `more distant relative` (`record`); MTP04/MTP05–MTP08 are `uncertain`, leaning first-degree (`separate`); the former `prefer separate` pairs are `record`; see Reassessment.

## Default subset (DEC10)

`derive.py` selects 11 of 20 candidates:

| Group | Selected |
|---|---|
| Hwange | Sister 1 (SAMN09917439) |
| Kruger | SAMN09924608 |
| MTP | MTP01, MTP02, MTP05, MTP06 |
| South African FRM family | FRM03 |
| Zimbabwean FRM cluster | FRM06, FRM07, FRM08, FRM10 |

**Families.** Each is represented once.
- MTP01 over MTP10; MTP05 over MTP03 and MTP08; FRM03 over FRM01 and FRM02. In each case the deeper genome wins.
- MTP02 is kept over MTP09 and FRM10 over FRM09 by depth. FRM08 is kept over FRM05, and FRM07 and FRM08 over FRM04.

**Excluded.**
- Sister 2 and MTP07: DNA quality concerns.
- MTP04: duplicate.
- The two failing Campana genomes (reassessed 2026-12-23: both now pass with notes and are selected, DEC19, DEC20).
- Eureka and the two Dog10K animals: not wild.

**Coverage and limitations.**
- No Kenyan or Hluhluwe-Imfolozi genome passes, so East Africa is unrepresented.
- Hwange and Kruger have one animal each.
- All batch members are 6–8×, and their weaker ties are uncertain (see the depth limits above).
- The Zimbabwean cluster has raised background kinship, so its four selected animals are the least related available, not demonstrably unrelated.

No selection changes are needed.

**Reassessed:** Superseded 2026-12-21 by DEC15: 15 of 20 candidates (FRM04 added); see Reassessment.

## Populations

`populations.tsv` assigns three groups:
- MTP;
- the Zimbabwean free-roaming cluster, FRM04–FRM10;
- the South African free-roaming family, FRM01–FRM03.

FRM04 joins the Zimbabwean cluster on genetics only; its provenance stays South Africa. The single animals from Kenya, Hluhluwe-Imfolozi, Hwange, Kruger, the US centre and the Rennes collection are left unassigned.

**Reassessed:** Superseded 2026-12-21 by DEC17 (POLICY 42): FRM01–FRM10 form one free-roaming (FRM) population and the Kruger female joins Kruger National Park (KNP); see Reassessment.

## Report PCA

- **Fit:** 17 passing animals on 35,778 thinned sites, retained at call rate ≥ 90%, minor allele frequency ≥ 0.05 and 5 kb spacing.
- **Projected:** 6 first-degree relatives set aside by `separate` links.
- **Excluded:** 5 samples, the two failures, the duplicate and the two concerns.
- PC1 (11.6%) separates the Zimbabwean cluster, and PC2 (8.0%) separates MTP.
- PC3 and PC4 (7.3%, 7.2%) are driven by single families (MTP08, FRM03, MTP10). They show family structure, not populations.

**Reassessed:** 2026-12-21: the rerun fits 18 animals, FRM04 among them; see Reassessment.

## Independent review (Fable)

**Q1, data type.** `WGS: 10x` for all three, high confidence. Fable also confirmed the reviewer-counting consequence. It noted Sister 1's yield mismatch and judged it immaterial. **Agrees.**

**Q2, 10x DNA quality.** Sister 2 pass with concern (moderate); Sister 1 pass with note; Eureka pass, low confidence and borderline. **Agrees.**
- Fable warned that the library facility cannot be the reason for flagging Sister 2 alone, because Eureka (10x Genomics facility) resembles her on some measures. The call above rests instead on pipeline F and the litter-mate control.
- Fable's suggested next check (barcode region and read starts in the BAM) is adopted in the note.
- Fable noted that POLICY 23's fail description could arguably fit. The lead keeps concern because filtered data are close to ordinary.

**Q3, MTP07.** Pass with concern (low-moderate), pass with note being the close alternative. **Agrees.** Fable added that the skewed heterozygotes have ordinary Ti/Tv, consistent with real alleles from a second genome rather than an artefact. Its next check is adopted.

**Q4, MTP04 and MTP05.** Same genome, `same_animal = yes`, `records = compatible`, keep SAMN50885743, separate; identity high, records moderate. **Agrees.** Fable found the date coincidence with MTP03 and MTP08 that supports resampling, which the lead verified in the records. Both flag P5 Table S1 as the evidence that could turn this into a conflict.

**Q5, Dog10K origin.** `captive (possible)`, low-moderate, fallback `unknown`. **Agrees.** Fable found the Rennes FAM series in P4 Table S1, which the lead then verified; the lead had first leaned `unknown`.

**Q6, weaker ties.** The lead adopted the categories Fable gave for MTP04/MTP05–MTP08 (close, separate), MTP03–MTP07 and MTP02–MTP09 (uncertain, prefer separate), FRM09–FRM10 and FRM05–FRM08 (more distant, prefer separate). Fable's depth-noise estimate from the duplicate pair is used in the calibration.

**Minor difference.** For FRM04–FRM07 and FRM04–FRM08, Fable chose "close relative" (moderate-low). The lead records "uncertain" with the same `separate` effect, because first- against second-degree is not resolvable.

**Not reviewed by Fable.** The FRM provenance precision (DEC13) is metadata only. The Campana rule failures are rule-based.

## Reassessment under POLICY 38-55 (v2-r4, 2026-12-21)

This is an update within the current review (POLICY 40), from baseline 7a0d082. It follows the coordinator's mechanical re-derivation (POLICY 38, 41, 43, 53), which had already returned MTP09, FRM05 and FRM09 to the cohort. Only what each ruling touches was reread; every other call stands.

Kinship was rerun with the current `kinship.py`. Every pair statistic is unchanged. The run adds private-site counts, homozygous-ALT rates and the genotype-level diagnostics (POLICY 45–47). The new analysis is in `investigations/first_degree_check.py` (POLICY 50). It reads the kinship tables and prints its tables in about a second.

### POLICY 41: the first-degree standard (DEC14, DEC15)

**Calibration (filtered).** IBS0 is shown as a share of the median for untied pairs in the same population (MTP 0.0293; Zimbabwean cluster 0.0235).

| Pairs | KING | IBS0 / background | hetconc |
|---|---|---|---|
| First-degree MTP: MTP01–MTP10, MTP03 with MTP04, MTP05 and MTP08 | 0.23–0.29 | 0.17–0.27 | 0.56–0.66 |
| First-degree FRM01–FRM03 trio | 0.21–0.23 | — | 0.57–0.63 |
| FRM04–FRM07, FRM04–FRM08 | 0.142, 0.120 | 0.39, 0.39 | 0.45, 0.48 |
| MTP04–MTP08, MTP05–MTP08 | 0.167, 0.180 | 0.39, 0.37 | 0.51, 0.50 |
| Weaker: MTP03–MTP07, FRM05–FRM08, FRM09–FRM10 | 0.10–0.11 | 0.46–0.68 | 0.42–0.47 |

The four questioned pairs sit between the classes on their own numbers, so the family structure decides them. Genetic sex comes from X depth relative to the autosomes, which is bimodal (`chromosome_stats.tsv`).

**FRM04 with FRM07 and FRM08: more distant relative, record, moderate.**
- **Sex.** FRM04, FRM07 and FRM08 are all male (X depth 0.5–0.6), and FRM07–FRM08 are unrelated (KING 0.004). The only pedigree that makes FRM04 first-degree to both is a pup with its two parents, and two males cannot be its parents.
- **The two ties match.** Within-family KING is 0.158 and 0.157, and IBS0 is 0.0092 for each. Nothing marks either one as the first-degree tie.
- **Against first degree.** Both lie below every first-degree pair on KING and heterozygote sharing, and above them on IBS0 relative to background. At dp6 (0.20, 0.14) and dp10 (0.14, 0.17) they swap order and move with the cluster background.
- **X chromosome.** Raw X calls show no shared X with either partner: 0.043 and 0.040, against a male–male median of 0.041 in the cluster. That leaves father and son as the only first-degree form for either tie, and father and son would have far fewer opposite homozygotes.
- **Alternative.** One tie could be first-degree with dropout.
- **Effect.** FRM04 has no other `separate` link, so it enters the default cohort.

**MTP04/MTP05 with MTP08: uncertain, leaning first-degree, separate, low** (was `close relative`, moderate).
- **The pair's own values are midway:** KING 0.17–0.18 (0.21–0.22 at dp6 and dp10), IBS0 0.37–0.39 of background, hetconc 0.50–0.51.
- **MTP03 and MTP08 are full siblings.** MTP03 (female) is first-degree to both MTP05 (female) and MTP08 (male).
  - Her raw X opposite homozygotes with MTP08 are 0.044. That is the unrelated level: female–male pairs in MTP run 0.019–0.047.
  - Mother and son, or father and daughter, share a whole X and would sit near the floor. For comparison, MTP03–MTP05 is 0.0085 and the same-genome pair is 0.0056.
  - So MTP03 and MTP08 are not parent and offspring.
- **MTP05 is most likely MTP03's full sister.** She could also be MTP03's daughter. If she were MTP03's mother, MTP05–MTP08 would be parent and offspring, and neither their opposite homozygotes nor their X fits that.
  - MTP03–MTP05 has IBS0 at 0.25–0.27 of background in both libraries. That is above the full-sibling pair MTP03–MTP08 (0.20), and fits full sisters better than mother and daughter.
  - Full sisters make MTP05–MTP08 full siblings.
- **Alternatives.** MTP05 is MTP03's daughter, which makes MTP08 her uncle (second degree). Or the two are three-quarter siblings.
- **Effect.** MTP08 (6.1×) stays out. A `record` call would return it.

**Families reviewed as a group.** No extended family is heavily over-sampled.
- **MTP.** MTP05 represents the full-sibling family MTP03, MTP05 (with its copy MTP04) and MTP08. MTP07's weaker ties to the family are recorded, and MTP07 is withheld for DNA quality anyway.
- **Zimbabwean cluster.** Its recorded ties form a chain (FRM07–FRM04–FRM08–FRM05) and one pair (FRM09–FRM10). P5 estimates this population at 70–90 animals [P5:Methods], and its background kinship is raised. That is not one heavily over-sampled family, so all seven are kept.
- **Unchanged separate links.** MTP01–MTP10, MTP03 with MTP04/MTP05 and MTP08, the FRM01–FRM03 trio, the Hwange sisters, and the MTP04–MTP05 same genome.
- **Former prefer-separate pairs.** These now read `record`, and their evidence says so.

**Default cohort (DEC15).** `derive.py` selects 15 of 20 candidates: Sister 1, the Kruger female, MTP01, MTP02, MTP05, MTP06, MTP09, FRM03 and FRM04–FRM10. The cohort is pruned for close relatives, and some recorded ties remain within it: FRM04 with FRM07 and FRM08, FRM05–FRM08, FRM09–FRM10 and MTP02–MTP09. The Zimbabwean cluster supplies 7 of the 15.

**Reassessed:** Superseded 2026-12-23 by DEC20 (POLICY 56): 17 of 22 candidates, adding SAMN04312208 and SAMN04312209; see Reassessment under POLICY 56.

### POLICY 39: DNA quality notes (DEC16)

Sister 1 and Eureka change from pass to pass with notes.
- **The finding.** Both share the 10x excess of private, allele-imbalanced heterozygotes that gave Sister 2 her concern, at a lower level. Private transversion heterozygotes number 499 (Sister 1) and 811 (Eureka), against 1,816 for Sister 2 and 12–182 for every other library.
- **Eureka.** Her allele-balance shift (0.144) is close to Sister 2's (0.152). Her heterozygosity, the cohort's highest, falls to ordinary once the 10x-private sites are removed (POLICY 45 below).
- **Sister 1.** Her heterozygosity, shift and kinship are ordinary.
- **Not a concern.** Neither reaches one. Sister 1 stays in the default cohort, because notes do not exclude.

No other sample carries an informational DNA quality finding. FRM04's low mapping rate stays in `attention`: its genotype statistics are ordinary, and its median mixture shift as a receiver is −0.005. Reviewer flags do not count.

### POLICY 42: populations (DEC17)

There are three populations, following P5's three: MTP, KNP and FRM. P5 found best K = 3, MTP a distinct cluster, and FST 0.055–0.075 between them [P5:Results].
- **MTP (MTP01–MTP10).** Unchanged. Residual family structure is noted in `populations.tsv`.
- **Free-roaming (FRM), northern South Africa and southern Zimbabwe (FRM01–FRM10).** This merges the former Zimbabwean cluster with the northern South African family.
  - **Why merge.** P5 names these animals FRM1–FRM10 and documents connectivity: southern Zimbabwe supplies dispersers into South Africa [P5:Methods].
  - **Why not split.** The old split rested on one first-degree family, which POLICY 42 warns against. FRM01–FRM03 are about as far from the Savé Valley cluster (median KING −0.092, k0 1.14) as from MTP (−0.069, k0 1.16).
  - **Confidence: low.** P6 Table S1, or P5's per-individual results, could place FRM01–FRM03 apart from the Zimbabwean animals. That would leave them unassigned.
- **Kruger National Park (KNP): the Kruger female.** This is P5's KNP population, assigned from her provenance in the Skukuza pack [P3:Methods]. P5's own Kruger genomes are not on the sheet, and one genome cannot test the group here.
- **Unassigned:**
  - **The Hwange sisters.** No source groups Hwange with a sampled population, and they are strongly differentiated from the Savé Valley cluster (median KING −0.23).
  - **The Hluhluwe-Imfolozi male.** He was born into the managed metapopulation [P1], but his parents were free-roaming dogs from Limpopo, and his genome fails QC.
  - **The Kenyan female.** A single genome that fails QC. P5 attributes its own Kenyan genome to Armstrong et al. 2019 (P2), whose animals came from Hwange and a US centre, so P5's Kenya results are not used.
  - **Eureka and the two Dog10K animals.** All captive, of unknown or mixed origin.

**Reassessed:** 2026-12-23 (POLICY 56): both Campana genomes now pass QC, but they stay unassigned for the other reasons given, a single East African genome and a male of mixed management and Limpopo origin who sits below the unrelated MTP range; see Reassessment under POLICY 56.

### POLICY 45 and 55

**No pools.** Pools are 0% of the joint VCF, so POLICY 55 needs no change, and INFO/ExcessHet and INFO/DP stay.

**Private sites.** The three 10x genomes hold 32% of the 21,734 private sites:
- Sister 2: 3,754 (17%);
- Eureka: 1,843 (8.5%);
- Sister 1: 1,427 (6.6%);
- next highest: Kenya 1,200 and MTP06 855.

**Sensitivity run without their private sites.** The command was `python3 src/kinship.py lycaon-pictus --out SCRATCH --drop-private-of SAMN09917439,SAMN09917479,SAMN09917480`, with the species' `panel.json`, `comparison_groups.tsv` and `known_pairs.tsv` copied into SCRATCH. It removed 8,932 SNPs.
- **KING.** No pair without a 10x genome changes by more than 0.03 (largest: Kenya–MTP07). The DEC14 pairs are unchanged to four decimals. Sister 1–Sister 2 moves from 0.311 to 0.325.
- **Filtered F.**
  - Sister 2: −0.054 → 0.139.
  - Eureka: −0.095 → 0.029.
  - Sister 1: −0.033 → 0.039.
  - Every other sample moves by at most 0.045 (Kenya).
- **Effect.** No call changes. The run supports DEC16.

### POLICY 54 and 49: sample types (DEC18)

- **Eureka.** The note changes from `zoo animal` to `captive facility`, because she was born at the Endangered Wolf Center, a conservation centre.
- **The Dog10K pair.** They stay `captive (possible)`, with `type_basis = judgement`, which is consistent with ruling 54.
- **POLICY 49.** No animal has a market or herd origin.

### POLICY 43, 48 and 52: no change

- **POLICY 43.** The highest filtered F is 0.35 (LPIC000002). No animal reaches 0.90.
- **POLICY 48.** There is no hybrid flag, possible-hybrid flag or evidence of introgression.
- **POLICY 52.** No record or paper gives coordinates for any sample. The BioSamples carry country only.

### Report PCA

The rerun fits 18 animals on 36,139 sites.
- **Projected (5):** MTP01, MTP03, MTP05, FRM01 and FRM02. `pca.py` chooses its own fit set within each `separate` family, here MTP08 and MTP10 rather than MTP05 and MTP01.
- **Excluded (5):** the two QC failures, the duplicate and the two concerns.
- **Axes.**
  - PC1 (11.3%) separates the Zimbabwean cluster, with FRM04 inside it (0.28).
  - PC2 (7.5%) separates MTP from the non-batch genomes.
  - PC3 and PC4 (6.9% each) follow single families (MTP08, FRM03, MTP10, MTP02).

### Independent review

A Fable reviewer was given the rules and the evidence, but not the lead's answers. It agreed with every change:
- **FRM04 ties:** `record`, moderate.
- **MTP04/MTP05–MTP08:** `uncertain`, `separate`, leaning full siblings, low to moderate. It added that three-quarter siblings fit as well.
- **The two 10x genomes:** both pass with notes. Eureka moderate to high; Sister 1 low to moderate, because her depth and unique lineage inflate her real private sites.
- **FRM01–FRM10 as one FRM population:** low. It would make FRM01–FRM03 unassigned if P5's per-individual results place them away from the Zimbabwean animals.
- **The Kruger female to KNP:** moderate, as an extrapolation from provenance.
- **Hwange, Hluhluwe-Imfolozi and the rest:** unassigned.

It also noted a calibration point for the X argument: the male–female first-degree pair FRM01–FRM03 does share X (0.0124).

### Counts

| Stage | Review | Coordinator re-derivation | Now |
|---|---|---|---|
| Sequenced | 28 | 28 | 28 |
| QC pass | 25 | 25 | 25 |
| Passing wild | 22 | 22 | 22 |
| Candidates | 20 | 20 | 20 |
| Selected | 11 | 14 | 15 |

DNA quality among the 25 QC passes:
- pass: 23 → 21;
- pass with notes: 0 → 2;
- pass with concern: 2, unchanged.

The open gaps are unchanged:
- **P6 Table S1** would also test the FRM population.
- **An EWT pedigree** would settle MTP05–MTP08.

## Reassessment under POLICY 56 (v2-p56-7, 2026-12-23)

This is an update within the current review, scoped by `REASSESS_POLICY_56.md`. Before POLICY 56, two pipeline reviewer calls failed both Campana genomes automatically (DEC8): REV1 flagged "high missingness for depth, but not many samples so flag not fail" and REV2 failed "unusually high missingness given depth". On SAMN04312209, REV2 also accepted a `qc:f_miss>0.2` proposal, which REV1 rejected. Those calls are now supplementary evidence only.
- `draft.py --review-qc` listed exactly two `reassess` rows: **SAMN04312208** (the Hluhluwe-Imfolozi male "Ananku") and **SAMN04312209** (the Laikipia, Kenya female "WDF20"). This matches the worklist.
- Every other row is `unchanged`. No earlier POLICY 56 work existed. Every other decision stands.

Both pass the numerical criteria: F_MISS 0.17 and 0.24, depth 9.0× and 10.4×. The worklist asks about effective depth, dropout and sensitivity to filtering. The diagnostics are reproducible with `investigations/campana_depth_check.py` (POLICY 50). It reads only the QC VCF and `panel.json` and runs in about 10 seconds. No GenomeArk data beyond the local QC VCF were fetched (§3.1): no outcome hinged on a read-level test.

### Comparisons

**Conventional libraries outside the batch.**
- The Kruger female (SAMN09924608, 2 × 100, 12.9×) is the South African control.
- The two Dog10K genomes are deep (SAMN19522958 at about 18× median called depth is the same-site control).

**Batch.** The PRJNA1313134 batch (20 genomes, 6–8×) supplies depth peers. The 10x genomes have their own artefacts and are not depth peers.

### Effective depth and dropout

| | SAMN04312208 | SAMN04312209 | Kruger | Dog10K | batch |
|---|---|---|---|---|---|
| missing on the panel | 0.148 | 0.214 | 0.033 | 0.022 | 0.073–0.090 |
| of which no reads at all | 0.101 | 0.186 | 0.013 | 0.006 | 0.012–0.020 |
| median called DP | 6 | 7 | 10 | 18 | 5–7 |
| DP variance / mean | 3.2 | 6.8 | 2.2 | 2.5–3.9 | 1.4–2.8 |
| filtered genotypes | 24,544 | 26,719 | 50,446 | ~65,000 | 10,940–25,780 |

- **Effective depth.** It is 6–7×, not the nominal 9–10×. P1 itself reports 5.7× and 5.8× against the dog genome, with about 93% and 90% of the genome covered.
- **Paired depths in SAMN04312209.**
  - Its depths come in pairs at many sites: even depths are 1.57 times as frequent as their odd neighbours, against about 1.0 in every other genome.
  - So its nominal depth overstates independent reads.
  - Overlapping or fully overlapping mates of short 2 × 250 bp inserts would do this. No fragment-level evidence was checked.
  - SAMN04312208 shows no such pattern.
- **Where the missing sites are.**
  - They are sites that every library covers thinly. Where the batch's summed depth is below half its median, 49% (SAMN04312208) and 58% (SAMN04312209) are missing, against 22–24% in batch genomes.
  - At sites 1.2–1.6× the batch median, only 3.4% and 2.7% are missing, as in the batch (2.4%).
  - Missing sites overlap other libraries' as much as batch genomes overlap one another (lift 2.3–3.3 against a batch median of 2.5).
- **Breadth.** Missingness is 1.6–2.2× (SAMN04312208) and 2.4–3.1× (SAMN04312209) the batch level on every one of the 38 autosomes. No region explains it.
- **Reading.** The reviewers' observation is real, but it is coverage dropout in unevenly covered libraries. It costs sites; it does not itself distort genotypes. Enough data remain.

### Heterozygosity, allele balance and sensitivity to filtering

**Pipeline F.** Pipeline F of 0.54–0.55 comes from unfiltered calls. In those calls 24–26% of genotypes rest on three reads or fewer, so it is not used as biology.

**Same-site heterozygosity against SAMN19522958** (focal heterozygote rate / control heterozygote rate on the same filtered sites, control DP ≥ 10, GQ ≥ 20):

| focal DP | 1–3 | 4–5 | 6–7 | 8–9 | 10–12 | 13–17 | 18–30 |
|---|---|---|---|---|---|---|---|
| SAMN04312208 | 0.32 | 0.70 | 0.82 | 0.95 | 0.83 | 0.67 | 0.53 |
| SAMN04312209 | 0.18 | 0.53 | 0.72 | 0.95 | 0.80 | 0.85 | 0.60 |
| Kruger | 0.43 | 0.69 | 0.77 | 0.83 | 0.93 | 0.97 | 0.97 |
| batch (MTP05, FRM03) | | | | 1.06 | 1.01–1.09 | 0.99–1.01 | |

- **Below DP 8.** Ordinary low-depth dropout, as in the Kruger genome.
- **Above DP 8–9.** Both Campana genomes lose heterozygotes as their own depth rises, while the control's heterozygote rate on those sites stays flat (0.14–0.16). That is library-specific: the same sites are not copy-number sites in the control.
- **Breadth.** At DP 10 up to 3× the median called depth:
  - SAMN04312208 is 0.76 overall, with 33 of 38 autosomes below 1.0.
  - SAMN04312209 is 0.78, with 34 of 38 below 1.0.
  - The Kruger genome is 0.95.
- **Corroboration.** Deep heterozygotes have broadened allele balance:
  - `ab_mid_def` is 0.167 and 0.124, against 0.016–0.065 in the conventional controls.
  - At DP 12–17, 9.7% of SAMN04312208's heterozygotes lie outside 20–80% ALT; the Kruger genome has 2.0% at the same depth.
  - This fits fewer independent molecules than reads at those sites.
- **The mechanism is unresolved.**
  - For SAMN04312209, paired counting is one candidate.
  - For SAMN04312208, no mechanism is named: duplicates are 2.5% and its depths are not paired.
- **Sensitivity to filtering.**
  - Filtered F at the DP6 / standard DP8 / DP10 settings is 0.25 / 0.32 / 0.37 (SAMN04312208) and 0.26 / 0.32 / 0.33 (SAMN04312209).
  - The Kruger genome gives 0.23 / 0.24 / 0.20.
  - Passing batch genomes move as much: medians −0.07 / 0.10 / 0.08.
  - `het_ratio` (0.86, 0.85) lies inside the passing batch range (0.81–1.10).
  - A user estimating heterozygosity for these two libraries should cap depth near 2× the median called depth (about 12 and 14).
- **Level of SAMN04312209's ratio.** It cannot be separated from East African ancestry, because every control is southern African. Only its trend with depth is interpretable.

**What looks ordinary.**
- `ab_shift`: 0.039 and 0.022.
- Allele-balance tails: 0.030 / 0.011 and 0.030 / 0.013.
- Other-allele reads at homozygotes: `hom_mixed` is 0.0013 and 0.0016. At sites where a deep control is heterozygous, other-allele reads appear in 0.5–1.1% of homozygotes, as in the Kruger genome, with no rise at depth. So there is no hidden-allele or mixture signal.
- Heterozygote Ti/Tv (2.33, 2.47), the C>T screen and transversion sensitivity (`tv_delta_het_rate` −0.022, −0.017) are ordinary. There is no damage signal.

**Kinship.**
- SAMN04312208 is unrelated to all (highest KING −0.005). Its KING with MTP is slightly below the Kruger female's (−0.105 against −0.057), consistent with the heterozygosity bias. Its IBS0 is not raised (0.028 against 0.031).
- SAMN04312209's KING (−0.35) and IBS0 (0.05–0.06) are what an East African animal shows against southern partners.

### Call (DEC19, superseding DEC8)

**Both pass with notes**, with moderate confidence. The current genotypes support ordinary population genomics.
- The reviewers' concern is explained by effective depth and coverage dropout, and enough filtered data remain.
- The residual finding is a genome-wide, depth-dependent under-calling of heterozygotes above the median depth. It is worth a user's attention, because heterozygosity and F depend on the depth filter, so it is recorded as a `DNA quality note`.

**Not pass with concern** (the close alternative, and the lead's first draft for SAMN04312208):
- The effect is a modest heterozygosity bias of the size passing low-depth peers already carry.
- There is no wrong-allele, mixture or damage signal.
- No pair, population or cohort decision depends on it.
- What stays open is mainly mechanism, which alone does not justify the middle category (SPEC §6.4).
- A read-level check (fragment counts and duplicate structure at deep sites) could explain it, but would be unlikely to change use beyond the depth cap.

**Not fail:** nothing establishes widespread, material distortion.

**The reviewer flag** `anomalous pattern in QC review (missingness high for depth)` stays on both.

### Downstream (DEC20, superseding DEC15)

- **Cohort.** Both are wild and unrelated to every sample, so `derive.py` adds both to the default cohort: 17 of 22 candidates. Nothing else changes. They represent KwaZulu-Natal and East Africa, which were previously absent.
- **Populations.** Both stay unassigned (DEC17 unchanged).
  - SAMN04312209 is the only East African genome.
  - SAMN04312208 belongs to the metapopulation by management, but descends from Limpopo free-roaming parents. Its genetics sit below the unrelated MTP range (median KING −0.105 with MTP, −0.17 with FRM01–FRM03).
- **Kinship and pairs.** Kinship was not rerun: its cohort, panel, links and inputs are unchanged, and both were already in it. The two `not needed` pair rows only had their "fails QC" wording updated.
- **PCA.** The report PCA was rerun, because its cohort records exclusion reasons.
  - It fits 20 animals on 41,343 sites; both newcomers are fitted. The same 5 are projected, and 3 are excluded (the duplicate and the two concerns).
  - PC1 (10.5%) still separates the Zimbabwean cluster from the non-batch genomes.
  - PC2 (7.2%) separates MTP from the non-batch genomes, with the Kenyan female the most extreme (0.34). The Hluhluwe-Imfolozi male sits beside the Kruger female.
  - PC3 and PC4 (6.3% each) follow single families (FRM03, MTP10, MTP08, MTP02). Neither newcomer defines an axis.

### Independent review

**Who and what.** A Fable reviewer (general-purpose agent, read-only) was given:
- the standard first: SPEC §6.4 and §6.6, POLICY 23, 47 and 56, and `REASSESS_POLICY_56.md`;
- then the measurements, peer comparisons and diagnostics above.

It did not see the lead's draft.

**Its reading.** Pass with notes for both: SAMN04312208 about 65%, SAMN04312209 about 70%. Pass with concern was the alternative it rejected, for the reasons adopted above.

**Its additions.**
- It reran the same-site comparison without the focal GQ20 filter. This showed the low-depth bins as ordinary dropout and confirmed the fall above DP 8–9. The lead reproduced the result, and the committed script uses that form.
- It advised against naming a mechanism for SAMN04312208.
- It advised against reading SAMN04312209's ratio level as technical.
- It advised against citing the paper's 5.7×/5.8× as more than loosely comparable, since those figures are against the dog genome.
- It suggested the depth cap.

**Disagreement and resolution.**
- The lead's draft, written before the review, was pass with concern for SAMN04312208 (moderate) and leaned to concern for SAMN04312209.
- The lead accepts the reviewer's argument: the bias's size in the filtered set sits within what passing peers carry, and the open question is mechanism rather than usability.
- The outcome is therefore pass with notes for both, with concern recorded here as the near alternative.

### POLICY 38 and 53 mechanical re-derive

`reassess.py` listed both as "mechanical re-derive needed (validate: 4 errors)". The four errors were these two rows' obsolete reviewer-failure evidence.
- A scratch `derive.py` on the unchanged inputs changed nothing in `sample_qc.tsv` or `unrelated.tsv` (25 pass, 15 of 20 selected).
- So the re-derive itself changed no QC classification, DNA quality label, default membership or count.
- Every change below comes from DEC19 and DEC20.

### Counts

| Stage | Before | Now |
|---|---|---|
| Sequenced | 28 | 28 |
| QC pass | 25 | 27 |
| Passing wild | 22 | 24 |
| Candidates | 20 | 22 |
| Selected | 15 | 17 |

DNA quality among QC passes:
- pass: 21, unchanged;
- pass with notes: 2 → 4;
- pass with concern: 2, unchanged.

The only remaining QC failure is the duplicate SAMN50885742.

## Sign-off

**Review.** 2026-12-20, v2-a7, baseline commit `7a0d082`, SPEC 0.2.

### Sources checked

- **Papers read in full:**
  - P1, Campana et al. 2016;
  - P2, Armstrong et al. 2019, with Supplementary Appendix S1;
  - P3, Chavez et al. 2019, with Table S1;
  - P4, Meadows et al. 2023 (Dog10K), with Table S1 (rejected as source);
  - P5, Tensen et al. 2026.
- **Records:**
  - ENA experiment XML and run reports for every sheet run [D1, D2];
  - NCBI BioProject XML [D3];
  - ENA PRJEB93976 [D4];
  - the assembly sequence report [D5].
- **Searches:** Europe PMC searches by BioProject, study, run, BioSample and sample name, plus Crossref, Dryad, Zenodo and figshare. All are listed in `bioprojects.tsv`.

### Remaining gaps

- **P6, the P5 Supporting Information, was not obtained** (Cloudflare bot check). Its Table S1 would settle three things:
  - the reserve or site of each MTP and FRM sample;
  - the FRM01–FRM04 collection-date and origin conflicts (DEC13);
  - whether MTP4 and MTP5 differ in any record field, which could turn DEC7 into a conflict.
- **10.1080/24701394.2025.2558612**, the Tensen et al. 2025 mitogenome paper, was not obtained. It is not a source of sheet runs.
- **No paper describes the two Dog10K wild dogs** (PRJNA648123).

### Independent check

A Fable reviewer answered six consequential questions from the evidence and rules alone; see "Independent review" above.
- It agreed with every call that changes sample use.
- The one wording difference, FRM04 with FRM07 and FRM08, has the same `separate` effect.
- Not independently reviewed: the DEC13 metadata precision and the rule failures.

### Outstanding review needs

These are the targeted follow-up checks in the two concern notes:
- the Sister 2 BAM read-position and barcode check;
- the MTP07 read-level allele-fraction check.
Neither blocks release.

### Counts

| Stage | Count |
|---|---|
| Sequenced | 28 |
| QC pass | 25 |
| Passing wild | 22 |
| Candidates | 20 |
| Selected | 11 |

- **QC failures:** two Campana genomes by rule, and one duplicate (SAMN50885742).
- **Passing but not wild:** Eureka (captive) and the two Dog10K animals (captive (possible)).
- **Withheld as candidates:** two DNA quality concerns (SAMN09917479, SAMN50885745).
- **Not selected:** 9 candidates, for kinship.

### Result

- **Open decisions:** none.
- **Validation:** `python3 src/validate.py lycaon-pictus` gives 0 errors and 0 warnings.
- **Report inspected:** `report.html` and `papers.md` were rebuilt and read.
  - The usable-count chain matches the counts above.
  - Each source row links to its `papers.md` section.
  - The QC failures, the six flagged samples and both concern notes appear.
  - The relatedness and PCA figures show the reviewed restrictions: 17 animals fitted, 6 projected, 5 omitted.
- Coordinator, 2026-12-21 (after release): re-derived under POLICY 41 and 43, mechanical part only. 6 legacy `prefer separate` pair row(s) now read `record`: weaker ties no longer cost samples. Candidates 20; selected 11 → 14 (now in: MTP09 (SAMN50885747), FRM05 (SAMN50885753), FRM09 (SAMN50885757)). The judgement parts of POLICY 39 and 41–49 are pending (`python3 src/reassess.py`).
- Reassessed: POLICY 39, 41, 42, 43, 45, 48, 49, 52, 55 (judgement), 2026-12-21, v2-r4: POLICY 41: FRM04–FRM07 and FRM04–FRM08 uncertain/separate → more distant relative/record (FRM04 and both partners are male and the partners unrelated, so second degree is favoured; FRM04 enters the cohort); MTP04/MTP05–MTP08 close relative → uncertain leaning first-degree, still separate (X shows MTP03–MTP08 are full siblings); the former prefer-separate pairs are record; no extended family to thin (DEC14, DEC15); POLICY 39: Sister 1 and Eureka pass → pass with notes (DEC16); POLICY 42: FRM01–FRM10 become one FRM population (was two) and the Kruger female joins KNP (DEC17); POLICY 45: kinship rerun with values unchanged; the 10x genomes hold 32% of private sites, and a run without them changes no call; POLICY 54 (as directed): Eureka zoo animal → captive facility (DEC18), and the Dog10K captive (possible) type is confirmed; no change for POLICY 43, 48, 49, 52 or 55; Fable reviewed independently and agreed; validation 0 errors, 0 warnings; report rebuilt (PCA 18 fitted); counts selected 14 → 15 (11 at the review; sequenced 28, QC pass 25, passing wild 22 and candidates 20 unchanged).
- Reassessed: POLICY 56 (judgement), 2026-12-23, v2-p56-7: the two Campana genomes SAMN04312208 (Hluhluwe-Imfolozi male) and SAMN04312209 (Kenyan female), formerly failed by the reviewer missingness calls, now pass with notes (DEC19, superseding DEC8): the missingness is coverage dropout at about 6-7x effective depth, uniform over 38 autosomes, with 24,544 and 26,719 filtered genotypes left; heterozygotes are under-called above the median depth (same-site ratio 0.95 at DP 8-9 falling to 0.67 and 0.60), so F depends on the depth filter; SAMN04312209's depths also come in pairs; no mixture, wrong-allele or damage signal; both join the default cohort and the PCA fit, and stay unassigned to a population (DEC20, superseding DEC15); independent check by Fable (blind) gave pass with notes for both, and the lead's draft of pass with concern for SAMN04312208 was revised to agree; the POLICY 38/53 mechanical re-derive alone changed nothing; validation 0 errors, 0 warnings; report rebuilt (PCA 20 fitted, 5 projected, 3 omitted); counts QC pass 25 -> 27, passing wild 22 -> 24, candidates 20 -> 22, selected 15 -> 17 (sequenced 28 unchanged).
