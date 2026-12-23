# Arctic charr (*Salvelinus alpinus*) — judgement calls

Fresh review under SPEC 0.2 by v2-b14, 2026-12-21. Decision IDs refer to `decisions.tsv`.

The sheet has 148 samples from seven BioProjects:

- **Wild fish (91).**
  - 22 landlocked lake charr from Jämtland, Sweden: three lakes, sampled in 1976–79 and 2017–18 (PRJEB62707, P1).
  - 58 anadromous charr from six Canadian Arctic river-mouth sites (PRJNA1031558, P2).
  - 11 Loch Dughaill benthic and pelagic morphs (PRJNA808978, no paper found).
- **Bred-line fish (57).**
  - 26 farm broodfish (PRJNA860083, P5): 11 from the Swedish breeding programme and 15 from the Sigerfjord farm.
  - 7 Swedish breeding-programme males (PRJNA946925, P7).
  - 21 Swedish breeding-programme males whose sperm was sequenced by EM-seq (PRJNA803600, P6).
  - 3 Icy Waters aquaculture-strain fish (PRJNA516628, P8).

## Sources

### Source of PRJNA516628

**Question.** Which paper generated the eight-fish Icy Waters resequencing project? No data statement names it.

**Evidence for P8 (Christensen et al. 2018).** The methods describe sampling at Icy Waters Limited:

> Two Tree River (Tree River: TR, Nauyuk Lake: NL), two hybrid individuals (between a TR male and NL female), and four crosses (of various mating strategies: (TRm x (TRm x NLf)f)m x (TRm xNLf)f, …)

The same passage says "Each library was sequenced on one lane of Illumina HiSeq2500".

The project matches this description:

- It has exactly eight HiSeq 2500 runs, one per fish (D3).
- Its records carry the same cross notation (for example `(TRm x (TRm x NLf)f)m x (TRm x NLf)f`) and name Icy Waters as provider.
- It was submitted by the University of Victoria, where the P8 authors work.
- It was released in January 2019, after P8.

P9 (Nugent et al. 2019) describes "eight hybrid fish derived from crosses between the Tree River and Nauyuk strains", each on one HiSeq 2500 lane. It cites P8 (its reference 17) for them, so P9 reuses the data.

**Evidence against.** P8's own data statement lists only SRP101753 and its RNA-seq samples. P8 was retracted (P10) because its genome specimen was probably a Dolly Varden. The retraction does not concern the resequenced Icy Waters fish.

**Call.** `sample_match` to P8 (DEC3). **Confidence:** moderate to high. The design, counts, platform, provider and cross notations all agree.

### Other sources

- **Data statements name the project directly** for PRJEB62707, PRJNA1031558, PRJNA803600, PRJNA860083 and PRJNA946925.
- **PRJNA1031558.** The project also holds an earlier 2023 batch deposited by P4, but every sheet run was released in April 2025.
  - The 54 records titled "depth = 6X" come from exactly the five populations P2 resequenced at medium coverage: COP, SAT, ISU, KGJ and TJL.
  - P2 is therefore the source. P3 is a reanalysis.
- **PRJNA808978 (Glasgow, six Scottish lochs).** No paper was found that generated these runs (DEC5). The runs were released on 2025-12-31, so the paper may not be out yet. The lab's papers that I read use ddRAD or SNP panels.

## Sample type

### Sample type: Loch Dughaill

**Question.** Are the 11 Loch Dughaill fish wild-born, with no source paper to describe the sampling?

**Evidence for wild.**

- Each record gives:
  - the loch (`description` "Loch Dughaill");
  - a field morph (`ecotype` benthic or pelagic);
  - `dev_stage` adult and `tissue` muscle.
- The BioProject studies "five putatively independent divergences of Arctic charr", natural sympatric morph pairs. Its 92 fish all carry loch and morph labels.
- The same laboratory sampled Loch Dughaill benthic and pelagic charr with gill nets (P11). This is context only; the individuals cannot be matched.

**Evidence against.** No sampling description is tied to these individuals. SPEC 6.1.1 says a locality alone does not establish origin. Lab-reared offspring for common-garden work is a conceivable alternative, but no source mentions rearing or stocking for these fish or this project, so it carries no weight.

**Call.** `wild`, `type_basis = record` (DEC10). **Confidence:** moderate.

**Independent reviewer (Fable).** Agreed: wild (record), about 70% confidence. `wild (possible)` is the fallback only under a strict reading of the locality sentence.

### Other types

- **Swedish lakes (DEC8).** P1 samples three natural landlocked lake populations. The 1979 introduction into Lilla Bävervattnet was brown trout, not charr.
- **Canadian fish (DEC9).** P2 collected adipose fins from anadromous fish at river mouths.
- **Farmed fish (DEC11, DEC12).** All are bred line:
  - Swedish fish are broodfish or 8th–9th-generation males of the closed national breeding programme.
  - Norwegian fish are broodfish of the Sigerfjord commercial farm.
  - Icy Waters fish belong to commercial strains.
- **Icy Waters cross (DEC12).** SAMN10792177 descends from deliberate crosses of the Tree River and Nauyuk Lake strains and gets the cross flag. The two Tree River × Tree River fish are ordinary strain production.
- **Data type (DEC13).** PRJNA803600 is EM-seq, so `non-WGS: methylation`. Those samples also fail the missingness rule.

## Provenance

- **Swedish lakes (DEC14).**
  - The lake comes from the P1 ESM row matched by sample name.
  - All 22 sheet volumes are a constant 1.12× (P13257 batch) or 1.16× (P9721 batch) of the ESM sequenced bases.
  - Coordinates are the record's single point per lake.
  - The record `description` gives each fish a different Natura 2000 code. P1 gives one code per area, so these numbers are a fill-down artefact and are not used.
- **Canadian sites (DEC15).**
  - Each record's site code matches a site in P2 Table S1, which gives the site name and river-mouth point.
  - IPI and SPI share the TJL point.
  - COP records give 2009 (sample names end `-09`); Table S1 gives 2019. The place is the same, so only attention is flagged.
  - Four records are titled "depth = 2X" but hold 9–12× of sequence (DEC24).
- **Loch Dughaill (DEC16).** The loch comes from the record and the country from P11. No coordinates are available.
- **Bred lines (DEC17).**
  - Swedish programme fish carry the founders' origin, Lake Hornavan (P5: "no external breeders have been introduced ever since").
  - Sigerfjord fish have founders from several places, so no provenance is given.
  - The Icy Waters Tree River fish carry Tree River, Nunavut (P9).
  - The strain cross has no provenance.

## Chromosome panel

All 40 chromosomes form a `nuclear` primary panel, with the mitochondrion (CM134157.1) as organellar (DEC18).

- **Sex system.** Salmonid sex is determined by sdY. In Arctic charr the sex-determining region lies on linkage group AC04q of the Fraser-strain map (P8, P9), which has not been mapped to fSalAlp3. The assembly labels no chromosome X or Y.
- **Reference sex.** The reference record says `sex` male but describes "a female individual", so reference sex is given as unknown.
- **Check by recorded sex.** I compared male/female heterozygote rate and relative depth per chromosome in the Sigerfjord (6 males, 9 females) and Swedish programme (11 males, 7 females) fish. Ratios were about 0.8–1.3 on every chromosome, and no chromosome shows a consistent male excess of the size an XY region would give; the largest pair is 1.17 and 1.25 on CM134125.1. Dughaill (2 + 2) is too small to read. No differentiated sex chromosome is detectable, which fits a small sex-determining region.
- **Paralogues.** Residual tetrasomy produces paralogous "deviant" SNPs (P4). The cohort site filters remove some of them, and this is a property of the genome, not of individual samples.
- **Filter share.** The GATK hard filters alone remove 16.8% of sites. There are no pools in the VCF, so the joint-VCF concern of POLICY 55 does not arise. Relationship ranks were checked at DP ≥ 6 and DP ≥ 10.

## DNA quality

### DNA quality: SAMN47767038

SAMN47767038 is COPs_074-09 from the Coppermine River: 13.1× depth, F_MISS 0.104, mapping 98.96%. It passes the three rule criteria.

**Observation against its 13 COP peers** (kinship/qc_comparisons.tsv, group COP):

| Measure | SAMN47767038 | COP peers (median) |
|---|---|---|
| Filtered F | 0.027 | 0.56 (−10.5 scaled MAD) |
| Filtered het rate | 0.0198 | 0.0097 (+8.8 MAD) |
| `het_ratio` against peers on joint sites | 1.85 | 0.77 |
| Raw het-rate ratio to peers, per chromosome | 1.21–2.74 (median 1.99), >1.3 on 35 of 40 | — |
| Share of hets with ALT below 20% | 0.346 | 0.17 |
| `shared_ab_out` | 0.41 | 0.22 |
| `ab_shift` | 0.408 (cohort maximum) | 0.21 |
| Other-allele reads at hom-ref calls (`vis_homref`) | 0.0024 (highest at COP) | — |
| Median KING with COP partners | −0.235 | +0.044 among the others |

Its median KING to every other Canadian site is −0.13 to −0.26.

**Test** (`investigations/private_hets.py`, raw calls at DP 10–40):

| | SAMN47767038 | Depth-matched peers 031, 033, 034 |
|---|---|---|
| Hets private to it within COP | 504 | 64–72 |
| Private-allele read fraction in tenths | 100, 195, 111, 38, 25, 15, 15, 3, 0, 2 (peak at 0.1–0.2) | — |
| Hets where all other COP fish are hom-ALT | 63 | 1–5 |
| Private alleles also carried by the Icy Waters fish | 414 | 10–13 |

**Alternatives.**

- **Admixed, stray or interspecific hybrid fish.** These predict extra heterozygotes with balanced read fractions near 0.5. The observed fractions peak at 0.1–0.2, which contradicts this.
- **Triploidy.** This predicts peaks near 0.33 and 0.67, which are not seen.
- **Regional cause.** All chromosomes are raised, which excludes it.
- **DNA damage.** The substitution spectrum is ordinary: het Ti/Tv 1.34 against COP 1.31, and private C>T 18 within the COP range of 3–19.
- **Library batch.** No other fish from the same library plate shows the pattern.

The pattern fits a minor second genome in the library. The extra alleles are shared mostly with the Icy Waters strains, which descend from Kitikmeot fish. The cause is not established, so `mixed DNA` is not published.

**Call.** Fail by judgement: `excess heterozygosity with widespread allele-balance distortion` (DEC20, SPEC 6.4 third route).

- Pass with concern fits less well. Heterozygosity, F and the kinship row are already materially wrong, and no further check would make the current genotypes usable.
- The fish keeps its wild type and provenance.
- Its kinship leads, including the +0.086 KING with the Icy Waters cross SAMN10792177, are artefacts and are recorded as unrelated.

**Confidence:** moderate to high.

**Independent reviewer (Fable).** Same call, from its own read of the QC VCF: 435 private hets against 53–63 in peers, the same read-fraction peak, and 353 private alleles shared with the Icy Waters fish. It proposed the same wording.

### Other fish (DEC21)

- **SAMN47767296 (ISU, 8.9×, record titled 2X).** Modestly raised `het_ratio` (1.37 against 1.16), `hom_mixed` and row shift (+0.06). Its raw per-chromosome het rate is 1.05× peers, and its private hets (79) and their carriers match peer SAMN47767063 (84). The row shift is within the cohort range (−0.09 to +0.08). Being SAMN47767038's top shift partner is uninformative, because SAMN47767038 is shifted against every Canadian fish. **Call:** pass with no note. The independent reviewer agreed.
- **1970s Swedish fish.** Frozen muscle from a tissue bank. Het Ti/Tv, private C>T counts and skew fractions match the 2010s fish of the same lakes, so there is no damage signal.
- **Other fish.** No other fish departs from its population in heterozygosity, allele-balance tails or kinship row.
- **High plink F.** Pipeline F (0.6–0.86) reflects the cohort-wide allele frequencies of a strongly structured cohort, not inbreeding of individuals. No fish has filtered F ≥ 0.90.

## Relationships

### Calibration (DEC19)

Population structure is extreme: the median filtered KING to all partners is −1 to −4. All pairs were therefore read within populations, against the median of the other within-group pairs. Groups are in `kinship/comparison_groups.tsv`. The two Loch Dughaill morphs are separate groups because they differ genetically.

For a pair, expectations are:

| Relationship | KING excess | Opposite-homozygote rate (share of background) |
|---|---|---|
| Second degree | about +0.11 | about 0.5 |
| Full sibs | about +0.22 | about 0.25 |
| Parent and offspring | about +0.22 | about 0 |

Three features of the data limit how far these can be read:

- **Few heterozygotes.** Swedish and Scottish fish carry only about 50–160 filtered heterozygotes each on jointly called sites, so KING is noisy.
- **Tiny lakes.** In Lilla Stensjön, pairs between 1977 and 2018 fish cannot be first degree: the 1970s fish were killed for tissue, 41 years separate them, and generations are about 7 years (P1, BioProject). Yet such pairs reach KING 0.277 (lake median 0.19). For example, 312–316 is +0.074 with an opposite ratio of 0.37, and 0 of 6,480 sites at DP ≥ 10. In these lakes, low opposite counts and KING up to about 0.28 are therefore lake background.
- **Depth sensitivity.** Every candidate first-degree reading weakened at DP ≥ 10.

**Whole-row shifts.** SAMN47767038 is shifted down (DNA quality, above). SAMN47767296 is shifted +0.06, within the ordinary range. No other fish is shifted.

**Result.** No pair of wild fish is supported as first degree. Pair calls:

| Call | Count | Pairs |
|---|---|---|
| More distant relative (`record`) | 30 | Includes COP 025–030, TJL, KGJ, SAT and bred-line pairs |
| Uncertain, leaning weaker (`record`) | 9 | Listed below |
| Unrelated or distant | 101 | All other leads, including all cross-population leads |

### Uncertain pairs (`record`, cost no samples)

**Lilla Bävervattnet: SAMEA113579339 with SAMEA113579336, SAMEA113579338 and SAMEA113579343.**

- **For first degree.**
  - SAMEA113579339 has only 2, 2 and 4 opposite homozygotes with the other three 2017 fish, 0.14–0.24 of the lake rate.
  - Its KING excess is +0.09 to +0.135. The pair with SAMEA113579343 holds KING 0.27–0.30 at every setting.
  - The other three 2017 fish are ordinary among themselves (opposite ratio 0.6–0.7). So SAMEA113579339 as parent or full sib of all three is a coherent family hypothesis.
- **Against.**
  - KING is second-degree sized.
  - At DP ≥ 10 the excess drops to +0.05–0.06.
  - The Stensjön cross-decade pair 312–316, which cannot be first degree, shows the same KING and opposite counts as 338–339 and 336–339.
- **Call.** `uncertain`, leaning weaker, `record`. **Confidence:** low.
- If a user prefers the cautious reading, excluding SAMEA113579339 alone separates all three pairs at a cost of one fish.
- **Independent reviewer.** Same call. It noted 339–343 as the one pair where `separate` would be defensible.

**Loch Dughaill benthic: SAMN26135496–SAMN26135498.**

- At the filtered setting: +0.10 KING, 2 opposite homozygotes on 10,930 sites (ratio 0.28).
- At DP ≥ 6: +0.07, ratio 0.21. At DP ≥ 10: 0 of 3,504 sites.
- With only about 80 heterozygotes per fish, first and second degree both fit, and KING leans second.
- **Call.** `uncertain`, `record`. The reviewer agreed.
- SAMN26135495–SAMN26135501 is `unrelated or distant` (low confidence). Its single opposite homozygote on 5,995 sites is uninformative (4 expected), and at DP ≥ 6 the excess is +0.05 with ratio 0.57.

**ISU: SAMN47767296 with SAMN47767063, SAMN47767072 and SAMN47767299.**

- Excess +0.07 to +0.10, opposite ratio 0.42–0.61.
- Part of the excess is SAMN47767296's +0.06 row shift, so second degree and background both fit.
- **Call.** `uncertain`, `record`.

**Bred-line pairs** (no effect on the default cohort):

- **SAMN33866676–SAMN33866679 (Swedish programme males).** Excess +0.11 to +0.12, ratio 0.31–0.37. P7 Table S1 shows several sampled males per full-sib family, so full sibs are possible. **Call:** `uncertain`, `record`.
- **SAMN29827607–SAMN29827612 (Sigerfjord broodfish; farm with mass selection and no pedigree).** Excess +0.16 to +0.17, ratio 0.32–0.38, between the two classes. **Call:** `uncertain`, `record`.

### Notable pairs called more distant relative

- **COP SAMN47767025–SAMN47767030.**
  - KING across DP ≥ 6 / filtered / DP ≥ 10: 0.175 / 0.169 / 0.157, against a COP background of 0.03.
  - Opposite ratio across the same settings: 0.49 / 0.25 / 0.29, on counts of 9, 3 and 1.
  - Het concordance 0.44.
  - Second degree fits better than first. **Confidence:** moderate. The reviewer agreed.
- **Swedish programme SAMN29827594–SAMN29827601.**
  - KING excess about +0.2 at every setting, but the opposite ratio is 0.42–0.44.
  - Both are 2017-year-class broodfish, which P5 places in different full-sib families. The same year class rules out parent and offspring.
  - Half sibs in a closed nucleus fit.
- **Ånnsjön.** The 1976 fish's leads with 2017 fish (+0.06 to +0.07) are within background and are recorded as unrelated. Forty-one years rules out first degree.

## Default cohort

The default cohort is all 90 passing wild fish (DEC22), pruned for close relatives:

| Population | Fish |
|---|---|
| Swedish lakes | 22 |
| Canadian sites (58 minus SAMN47767038) | 57 |
| Loch Dughaill | 11 |

- No `separate` link exists among wild fish, no fish is withheld for haploid-like homozygosity, and none has insufficient kinship information.
- **Family check.** The four 2017 Lilla Bävervattnet fish are more related among themselves than the lake background. With four fish this is not an over-sampled family, so no thinning is warranted. Lake-wide shared ancestry in the two Hotagen lakes is a property of tiny populations and is not a reason to thin.
- **Temporal samples.** Users should note that 11 of the 22 Swedish fish are 1970s samples from the same lakes (note `collected <year>`).

## Population structure

Populations follow the broadest defensible groups (DEC23, POLICY 42):

- **Swedish lakes.** The three lakes are separate populations: no migratory contact (P1), median KING between lakes −0.5 to −1.15 against 0.08–0.19 within, and separation on PC2.
- **Loch Dughaill.** Benthic and pelagic morphs are separate. Every fish is closer to its own recorded morph (within +0.05 to +0.18, between −0.07 to −0.34).
- **Canada.**
  - Canadian sites follow P3's two main genetic groups, North (COP, SAT, SAM) and South (ISU, KGJ, TJL).
  - Our data agree: each site is closer to its own group (North to North −0.04 to −0.10, against −0.10 to −0.26 to the South; South to South −0.06 to −0.09, against −0.16 to −0.23 to the North).
  - On PC1 the South sits between the North and the European fish, matching the Atlantic-lineage admixture in P2.
  - Site-level structure remains within both groups.
- **Farmed stocks.** These are their own closed lines.
  - The 21 EM-seq fish join the Swedish programme population from the source alone.
  - The Icy Waters strain cross is unassigned.

**Report PCA.** Fitted on 126 QC-passing fish of all types at 4,925 sites. PC1 (40%) separates the Canadian Arctic lineage from the European fish. PC2 separates the Swedish lakes from Loch Dughaill. PC3 separates the Swedish breeding programme. PC4 separates the Icy Waters strain and the Nunavik (TJL) fish.

## Sign-off

- **Date and reviewer.** 2026-12-21, v2-b14. Baseline commit `d429668` (coordinator's assignment). Fresh review; there were no earlier search results for this species.
- **Sources checked.**
  - Papers P1–P12, plus P13 by abstract only.
  - ENA run reports for all seven projects and experiment XML for all PRJNA803600 and PRJNA946925 sheet runs (D1–D8).
  - NCBI BioProject and BioSample records, and the assembly sequence report (D9).
- **Gaps.**
  - P1's ESM Table S1 (PDF/DOCX) returned HTTP 403. The xlsx with lake and year per fish was obtained, so nothing depends on the missing table.
  - P13 full text was not obtained (bioRxiv HTTP 429). It is a SNP-panel study and would not change the "none found" status of PRJNA808978.
  - 10.1111/mec.17305 was not obtained; it was an incidental search hit.
  - PRJNA808978 has no source paper (data released 2025-12-31).
- **Independent check.** Fable reviewed the DNA quality calls, the relationship calls for wild pairs, the Loch Dughaill type, the EM-seq data type and the bred-line types. It agreed with every call recorded here; its differences in emphasis are noted above. No further review is needed beyond Tim's acceptance.
- **Counts.**

| Stage | Count |
|---|---|
| Sequenced | 148 |
| QC pass | 126 |
| Passing wild | 90 |
| Candidates | 90 |
| Selected | 90 |

- **QC failures (22).**
  - 21 EM-seq fish (non-WGS, and above 0.50 missingness).
  - SAMN47767038 (judgement).
- **Open decisions.** None.
- **Validation.** `validate.py`: 0 errors, 0 warnings.
- **Report.** `report.html` and `papers.md` were generated and inspected. They show 90 usable fish in 10 groups, the counts from sequenced to selected, all 24 decisions, the QC failure groups, the figure captions, and the notes for reanalysis. The relatedness panel labels Canadian fish by their template titles (proposals.md 1).
