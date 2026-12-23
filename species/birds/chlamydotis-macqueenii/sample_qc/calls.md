# Judgement calls: Chlamydotis macqueenii

Fresh review under SPEC 0.2 (v2-a6, 2026-12-20). There are 33 sheet samples in four BioProjects:
- the 2014 BGI genome bird (PRJNA212891);
- the two VGP trio parents of the reference individual bChlMac1 (PRJNA1140157, PRJNA1140158);
- 30 wild birds from Hoareau et al. 2026 (PRJNA1338100): 11 from Eastern Kazakhstan, 5 from Israel and 14 from Mongolia.

Source keys are in `sources.tsv` and the reading notes in `papers_notes.md`.

An independent reviewer (Fable) read the evidence and rules before seeing my answers, for the
consequential calls marked *[reviewed]*. Its readings are recorded with each call and summarized at
the end.

## Sample type

**PRJNA1338100, 30 birds: `wild`, basis paper (DEC1) [reviewed].**
- Each ring number (BioSample `sample name`) is a unique row of the paper's per-bird table. The
  coordinates are identical, the sex matches the genotypes, and the paper's depth is 1.09–1.12 times
  the pipeline's for every bird (`papers_notes.md`).
- The methods describe trapping wild birds on their breeding grounds. "Following capture and
  sampling, a subset of wild birds was incorporated as founders into the conservation breeding
  programmes, while the remainder were released", and "all locations were sampled prior to any known
  translocation or release of captive bred individuals" [P1:Methods].
- The records agree ("free living", "wild-origin").
- A bird later taken as a breeding founder is still wild-born.
- Competing origins considered: released captive-bred birds, which the paper excludes explicitly.
  No credible alternative remains.
- The four Israeli females were caught at one point in July 2022, after the stated breeding season.
  Kinship shows no family among them, so this does not change the type. Fable agreed, high
  confidence.

**SAMN02324157 (BGI_N324): `wild`, basis paper (DEC2) [reviewed].**
- The GigaDB dataset description published with the data note says: "DNA was collected from a male
  in the Dubai Falcon Hospital (originally wild caught)" [D1].
- The sample attributes add: "Male Houbara 12533. Private collection. No more details available."
- Link to this BioSample: the data note lists PRJNA212891 as the project of its *C. macqueenii*
  genome, and this is that project's only BioSample. The sex (male) matches the record and the Z
  genotypes.
- Competing origin: a captive-bred bird from a Gulf breeding programme held privately for falconry.
  No source suggests this. The only source on origin states wild capture, and "private collection"
  says where the bird was kept, not where it was born.
- I keep `wild` rather than `wild (possible)`.
- Fable agreed on `wild` (moderate). It read the basis as `record`, because GigaDB is a database.
  Under POLICY 12 and SPEC 5.1, an author-provided dataset description published with a study is
  `paper` evidence, so the basis stays `paper`.
- Fable noted that `wild (possible)` would be defensible if UAE private collections were treated as a
  concrete captive-bred route. I see no source for that, so it stays `wild`.
- No capture locality is known (location empty).

**SAMN39296384, SAMN39296385 (VGP trio parents): `captive`, basis record, note `captive breeding
programme` (DEC3) [reviewed].**
- Both records give `birth_location` "Rawdat Al Faras Houbara Breeding Center" and say "bred at the
  Rawdat Al Faras Houbara Breeding Center, in Qatar". They were 4 years old at sampling in 2022.
- Nothing suggests a line improved for human use, so not `bred line`.
- The records do not state the programme's purpose. The note rests on the facility name plus "bred
  at" (Fable: high on type, moderate on the note).
- No source gives the founders' origin, so provenance is empty. The record point (25.82191 N
  51.33107 E) is the centre and is not used.

## Trio parents: which record is which (DEC4) [reviewed]

**Observation.** The run of SAMN39296384 (record: "father", sex male) has a female sex-chromosome
pattern: Z at 0.58 of autosomal depth with heterozygote rate 0.007, and W called at 98% at 0.64
relative depth. The run of SAMN39296385 (record: "mother", female) has a male pattern: Z at 0.97
relative depth with heterozygote rate 0.149, and W 62% missing (`kinship/chromosome_stats.tsv`). For
all 30 PRJNA1338100 birds and the BGI male, the same pattern agrees with the recorded or published
sex, so the test behaves as expected in this species.

**Independent test (not sex-linked).** The mapped assembly bChlMac1.mat is the reference
daughter's maternal haplotype. Her mother must carry the reference allele at every autosomal site,
so she can have almost no homozygous-ALT calls.
- Method: QC VCF `archive/genomeark/GCA_036417535.1/plink_input.vcf.gz`, biallelic SNPs, genotypes
  with DP ≥ 8 and GQ ≥ 20, primary-panel autosomes, Z = CM071423.1, W = CM071422.1. Counted 1/1
  calls per sample.
- Autosomes: SAMN39296384 has 243 of 90,147 calls homozygous-ALT (0.27%). SAMN39296385 has 7,792 of
  89,273 (8.73%), and every other sample 8.8–8.9%.
- W, inherited only from the mother: SAMN39296384 has 0 of 1,639 homozygous-ALT. The other genetic
  females have 1.4–3.0%.
- Z: a daughter's single Z comes from her father, and the father carries it. SAMN39296385 has 0 of
  4,725 homozygous-ALT, while the other males have 9.0–9.2%.
- Fable added that SAMN39296384 has 15% homozygous-ALT on Z. It is therefore not the reference bird
  itself, but its dam.

**Conclusion.**
- The SAMN39296384 run comes from the trio's dam and the SAMN39296385 run from its sire.
- The records' sex and parental role appear interchanged. This could be a tube or label swap, or
  metadata entered the wrong way round; the data cannot say which.
- The autosomal test does not depend on the sex chromosomes, so this is not a sex-associated
  anomaly alone (AGENTS, "Choosing a chromosome panel").
- A mat/pat mix-up in the assembly cannot produce this pattern, because SAMN39296384 is ZW
  whichever way the haplotypes are labelled.
- Confidence high (Fable agreed, high).
- Accessions and labels are kept. Both runs remain a genome sample (trio parent) and captive, with
  the same birthplace in both records.
- Effect: none on type, QC or eligibility. The finding is recorded in `attention` for both samples.

**Calibration consequence.** The dam's run carries the reference haplotype genome-wide, which biases
its homozygote and opposite-homozygote counts. Neither parent is used as a calibration peer (Fable's
point).

**Reassessed:** 2026-12-21 (POLICY 38, 46): unchanged. The new `filtered_hom_alt_rate` confirms DEC4 (SAMN39296384 0.0028, SAMN39296385 0.0897, wild birds 0.091–0.109), and both parents stay out of the default cohort under ruling 38 as well as by type; see Reassessment.

**Divergence (DEC11) [reviewed].**
- Against the 29 wild birds other than the inbred G24813, KING is -0.103 to -0.087 for SAMN39296384
  and -0.142 to -0.125 for SAMN39296385, with IBS0 0.033–0.040. Wild between-population pairs have
  IBS0 0.028–0.031. Against each other: KING -0.056, IBS0 0.0325.
- They occupy their own PC2 in both the GenomeArk and the report PCA.
- Ordinary explanations are available:
  - an unsampled source stock (only 3 of the paper's 10 populations are on the sheet, and not the
    most divergent, Yemen);
  - mixed captive ancestry;
  - raised filtered F (0.088, 0.119);
  - for the dam, reference-haplotype carriage.
- No source names another taxon. No divergent flag: they stay in the PCA fit. Fable agreed.

## Data type and pooling

- All 33 are individual WGS libraries. No pooling: one bird per BioSample and run, and the papers
  report per-bird depth.
- BGI: 500 and 800 bp short-insert paired-end libraries, as the data note describes. Not mate pair.
- VGP: one NovaSeq library per parent.
- PRJNA1338100: one HiSeq 2500 run per bird. The paper names NovaSeq for its Illumina libraries, but
  the platform does not change the data type.
- `kinship/excluded.tsv` is empty.

## DNA quality

**Reviewer calls.**
- REV2 failed SAMN02324157, SAMN39296384 and SAMN39296385 with "trios for genome assembly; unique
  PCA patterns and parents each have higher depth than the rest of the samples".
- The parser counts the PCA reason. "Higher depth" names no QC problem, and being the genome or
  trio individuals is not a QC reason. The reading is correct and is not corrected.
- With one reviewer only, criterion 3 is not met: `below bar: PCA outlier`.
- The "unique PCA pattern" is the trio parents' own PC2 (population or stock, see DEC11). The BGI
  bird sits between Eastern Kazakhstan and Israel on PC1 (0.12 in the report PCA) and is not an
  outlier.
- REV1 made no calls or proposals.

**Damage screen, all 33.**
- The skew fraction is uniform across the six substitution classes in every sample
  (`kinship/substitutions.tsv`).
- The ratio of the C>T private rate to the transversion private rate ranges from 0.81 (P3744) to
  1.35 (P3748). The highest values are scattered across populations and depths (P3748, P3791,
  H4347, G24813, P3745), with no sample standing apart and no matching skew excess.
- The transversion-only het rate differs from filtered by -0.007 to 0.000.
- No damage signal.

**H4347, P3791, P3794 (DEC9) [reviewed]: pass.**
- Observation: ab_mid is 0.827, 0.826 and 0.773, against 0.870–0.885 in the depth-matched Israeli G
  birds (34–36x). ab_mid_def is 0.104, 0.103 and 0.120 against 0.039–0.044.
- The three share a processing batch: runs submitted with trimmed reads (avgLength 271, 265 and 258
  vs 298–300). P3791 and P3794 also have 15.2% and 14.4% duplicates.
- Two are Mongolian and one Israeli, so the effect follows the batch, not the population (group
  `trimmed_read_batch` in `kinship/comparison_groups.tsv`).
- Prediction if the cause were mixed DNA: more other-allele reads at homozygotes, a directed shift
  toward a donor, and raised heterozygosity. Observed:
  - hom_mixed 0.00020–0.00031 and vis_homref 0.0020–0.0033, within the range of the G birds
    (0.00011–0.00017 and 0.0023–0.0034) and the species;
  - ab_shift 0.0052–0.0070 with no outstanding partner;
  - filtered F -0.0001, 0.016 and 0.024, within their populations;
  - median KING ordinary for their populations, and the skew is uniform across substitution classes.
- So the spread is technical over-dispersion of allele depths (consistent with PCR duplication or
  processing), and the genotypes are ordinary.
- Pass with no concern note; the batch is named in `attention`. Adjacent outcome considered: a
  concern for P3794, the most extreme. Rejected for lack of any genotype abnormality.
- Fable: pass, moderate-high, P3794 the weakest.

**Reassessed:** Superseded 2026-12-21 by DEC17 (POLICY 39): all three pass with notes (`DNA quality note:`); see Reassessment.

**G24813 (DEC10): pass, note `inbred`.**
- Filtered F 0.195 (pipeline F 0.227) is the highest of the wild birds. Depth is 33x with ordinary
  allele balance and homozygote checks.
- The paper reports 45 runs of homozygosity covering 232 Mb, fROH 19.99% [P1:Table S1], in an
  isolated population of 200–300 birds. A biological explanation is documented, so this is not a QC
  matter.
- Its KING-robust values are all strongly negative (-0.17 to -0.26), because inbreeding reduces its
  heterozygote count.
- Kinship is still assessable. The F-adjusted k0f with Israeli peers is 0.98–1.07, heterozygote
  concordance is 0.29–0.31 (Israeli background 0.29–0.32), and IBS0 is at least 0.037, so there is
  no parent-offspring or other close relative.
- Fable raised `flag: insufficient kinship information` as an option. I do not apply it, because
  these measures remain informative and it has 32 scorable partners.

## Kinship calibration (DEC5)

**Reassessed:** 2026-12-21 (POLICY 41, 45): kinship rerun with the current code, every pair statistic unchanged; the two close pairs are read against the first-degree standard in DEC14 and DEC15; see Reassessment.

Panel: primary is the 36 autosomes plus 2 unlocalized chromosome-9 scaffolds. Z and W are analysed
separately and the mitochondrion is organellar (`kinship/panel.json`, from the NCBI sequence
report D4). The primary filtered setting keeps 86,201 of 90,726 sites.

I inspected the `kinship/kinship.html` page data and the underlying tables. The rendered plot was
not viewed, because this agent has no browser.

**Backgrounds, by the paper's populations:**

| Population | Pairs | Median KING | Scaled MAD | Median IBS0 |
|---|---|---|---|---|
| Eastern Kazakhstan | 55 | -0.0154 | 0.0049 | 0.0274 |
| Mongolia | 91 | -0.0110 | 0.0076 | 0.0274 |
| Israel, 6 pairs without G24813 | 6 | -0.004 | | |

- The Israeli range is -0.0078 to 0.0233.
- Between populations, median KING is -0.026 (Eastern Kazakhstan–Mongolia), -0.037 (Eastern
  Kazakhstan–Israel) and -0.055 (Israel–Mongolia), with IBS0 0.028–0.031.

**Whole-row shifts.** None from DNA quality. Two rows are shifted for documented biological
reasons: G24813 (inbreeding) and the trio parents (stock and reference haplotype).

**Recorded links.** The only recorded link is the trio mates. They are unrelated: KING -0.056, IBS0
0.0325, 2,773 opposite homozygotes. No first-degree pair is known, so degrees are approximate.

**Relatives.**
- Two clear relatives stand out above the populations: P3744–P3800 and N12078–N12108.
- A weaker tier sits 0.02–0.04 above the population medians, with an opposite-homozygote deficit
  of at least 4.6 SD.
- The next pairs are at most 0.016 above the median, with deficits of 2.4 SD or less. These are
  treated as background.

**Sensitivity.**
- dp6_gq20, dp10_gq20 and transversion-only KING change these pairs by at most 0.01, with no rank
  change.
- The whole panel (adding Z and W) matches for male-male pairs. It lowers female-female and mixed
  pairs (G24814–G24819 0.023 to -0.025; N12064–P2538 0.015 to -0.003), because females are
  hemizygous for Z. The primary panel is the decision panel.

**Low depth.** Most wild birds are at 15–19x. Both members of the two close pairs are at 15–19x, but
their joint support is broad (67,015 and 74,090 joint sites), and stricter DP settings leave them
unchanged.

## Pairs (DEC6–DEC8) [reviewed]

| Pair | KING | IBS0 | k0 | Call | Confidence | cohort_effect |
|---|---|---|---|---|---|---|
| P3744–P3800 (SAMN52655206–SAMN52655218) | 0.131 | 0.0126 | 0.47 | close relative, about second degree | high | separate |
| N12078–N12108 (SAMN52655191–SAMN52655193) | 0.099 | 0.0155 | 0.58 | close relative, second to third degree | moderate | separate |
| P3752–P3800 (SAMN52655212–SAMN52655218) | 0.030 | 0.0226 | 0.84 | more distant relative | moderate | prefer separate |
| P3744–P3752 (SAMN52655206–SAMN52655212) | 0.022 | 0.0242 | 0.90 | more distant relative | moderate | prefer separate |
| N12064–P2538 (SAMN52655189–SAMN52655198) | 0.015 | 0.0244 | 0.91 | more distant relative | moderate | prefer separate |
| G24814–G24819 (SAMN52655202–SAMN52655203) | 0.023 | 0.0233 | 0.87 | more distant relative | low | prefer separate |

- **P3744–P3800.** Heterozygote concordance is 0.41. IBS0 is too high for parent-offspring and
  sharing too low for full sibs.
- **N12078–N12108.** Both are females trapped 4 days and under 10 km apart in 2010. The pair
  co-loads on GenomeArk PC4. Second degree is likelier than third, given KING 0.114 above the
  population median and k0 0.58, so `separate` rather than `prefer separate`. The alternative,
  more distant relative, would make only one bird's difference.
- **The weaker tier.** P3744–P3752 was not a draft lead. It was added as the third side of the
  P3744–P3800–P3752 cluster.
- **G24814–G24819.** Both females were caught at the same point on 18 July 2022. With only five
  Israeli birds from a small population, raised background relatedness is the alternative, hence
  low confidence.
- **Fable's confidence.** Fable agreed on every category and effect. It gave lower confidence for
  P3744–P3752 (low-moderate) and N12064–P2538 (low); it said `uncertain`/`prefer separate` was
  equally acceptable for the latter. The effect on selection is the same either way.

All other leads are `unrelated or distant` / `none`:
- G24810–H4347: top of the Israeli background.
- G24810–G24813: a lead only because of inbreeding, see DEC10.
- The trio mates.
- The rest are within background, including N12071–N12108 and N4373–P2538, which Fable also read as
  unrelated.

No pair approaches same-genome values, so there are no duplicates.

**Reassessed:** Superseded 2026-12-21 by DEC14, DEC15 and DEC16 (POLICY 41): P3744–P3800 and N12078–N12108 are `more distant relative` (second degree favoured, `record`), and the weaker four are `record`; see Reassessment.

## Default subset (POLICY 14)

`derive.py` selects 26 of the 31 candidates (all wild and passing; the trio parents are captive).

**Left out:**
- N12078 (SAMN52655191), close to N12108;
- P3744 (SAMN52655206), close to P3800;
- P3752 (SAMN52655212), prefer separate with P3800;
- P2538 (SAMN52655198), prefer separate with N12064;
- G24814 (SAMN52655202), prefer separate with G24819.

**Kept:** Mongolia 12 of 14, Eastern Kazakhstan 9 of 11, Israel 4 of 5, and the BGI bird.

Within the P3744/P3800/P3752 cluster any choice keeps one of three. The derived choice keeps P3800.

**Limitations:**
- The BGI bird has no known wild locality and belongs to no sampled population. Users of
  population-level analyses may want to drop it.
- Israel is represented by four birds of a small, inbred population, including the highly inbred
  G24813.
- Only three of the species' ten sampled populations in P1 are on this sheet: the paper's other 84
  birds are MGISEQ runs not included. No selection changes were made (no `kinship/selection.tsv`).

**Reassessed:** Superseded 2026-12-21 by DEC18: all 31 candidates (P3744 and N12078 added); see Reassessment.

## Provenance

**P3793 (SAMN52655214), location basis judgement (DEC12).**
- The record gives "Mongolia:Omnogovi Province" and the point 44.878 N 97.062 E. The other 13
  Mongolian birds share the same province name, with points at 42.72–43.81 N, 107.30–109.23 E.
- A point at 97.06 E lies about 840 km west, in western Mongolia, so the province and the point
  cannot both be right.
- Reasons to keep the point:
  - it is specific to this bird;
  - the paper repeats it [P1:Table S1];
  - the paper's Mongolian mean (43.14, 107.09; Table 1) is reproduced only with it included;
  - the province is a blanket label for the group.
- No single entry error restores the province: 107.062 E at 44.878 N is still north of the
  cluster.
- Result: location `Mongolia` with the recorded point. The conflict is in `location_notes` and
  `attention`.
- Alternative: drop the point and keep only `Mongolia`. Rejected because two author accounts give
  the point.
- The bird is genetically ordinary for Mongolia (report PC1 -0.125). This is not used for
  provenance.

**Collection dates (DEC13).** Ten records read an ambiguous date in the paper's table as month/day,
where the table otherwise uses day/month. Read as day/month the dates fall in early May, as the
methods describe; read as recorded, three Mongolian migrants were sampled in January or September.
This is flagged in `attention`; no field depends on the date.

**Other provenance.**
- The other PRJNA1338100 birds use their record locality and point, which match P1, with basis
  record.
- "Israel: Be'er Sheva" is the record's district name. H4347's point is about 45 km south of the
  other Israeli birds, within the same district name.

## Populations and figures

**Populations.** `populations.tsv` assigns Eastern Kazakhstan (11), Israel (5) and Mongolia (14),
the paper's ESU7, ESU2 and ESU8. These are distinct in the paper's Fst, DAPC and ADMIXTURE results,
and separate on PC1 and PC3 of the report PCA. The trio parents and the BGI bird are unassigned.

**Report PCA:**
- 31 birds fitted; P3744 and N12078 projected (`separate` links); 42,378 sites.
- PC1 (5.3%) runs Israel to Mongolia, with Eastern Kazakhstan, the BGI bird and the trio parents
  in between.
- PC2 (4.2%) separates the trio parents (positive) from G24813 (negative).
- PC3 (3.9%) separates Eastern Kazakhstan from Mongolia. Its extremes are the related birds
  N12064/P2538 and P3752/P3800, so relatives pull this axis.

**Figures:** map, PCA (1-2, 1-3), relatedness, and heterozygosity with pipeline F for comparison.

**Reassessed:** 2026-12-21 (POLICY 42): populations unchanged. The PCA rerun fits all 33 birds, and the second-degree pairs now pull PC2; see Reassessment.

## Independent review

Fable (independent, read-only, given the evidence and rules but not my answers) answered seven
questions. Fable agreed with every call. The remaining differences are minor:
- the type basis for SAMN02324157 (`record` vs `paper`; kept `paper` under POLICY 12);
- slightly lower confidence on two weak pairs;
- the option of an insufficient-kinship flag on G24813 (not applied, see DEC10).

Fable's other points were adopted:
- the dam's Z homozygous-ALT rate (15%) shows SAMN39296384 is not the reference bird itself;
- the trio parents are excluded as calibration peers;
- the date transposition is noted.

No consequential call is left without independent review.

## Reassessment under POLICY 38-55 (v2-r5, 2026-12-21)

This is an update within the current review (POLICY 40), from baseline 7a0d082. It follows the coordinator's mechanical re-derivation (POLICY 38, 41, 43, 53), which had already returned P2538, G24814 and P3752 to the cohort (26 → 29). Only what each ruling touches was reread; every other call stands.

Kinship was rerun with the current `kinship.py`. Every pair statistic is unchanged. The run adds private-site counts, homozygous-ALT rates and the genotype-level diagnostics (POLICY 45–47). The new analysis is in `investigations/first_degree_check.py` (POLICY 50). It reads the QC VCF and the kinship tables and runs in about 20 seconds.

### POLICY 41: the first-degree standard (DEC14, DEC15, DEC16)

The sheet holds no known first-degree pair, so the check uses two calibrations that need none.

**Autosomal windows.** For each pair, the opposite-homozygote rate in each 5 Mb window is divided by the median of untied pairs of the same population in that window. Windows near zero are shared by descent; windows near one are IBD0. Parent and offspring have no IBD0 windows, full siblings about a quarter, and second-degree relatives about half. Shares are of joint sites.

| Pairs | Shared windows (< 0.3) | IBD0 windows (≥ 0.6) | Genome-wide IBS0 / background | KING |
|---|---|---|---|---|
| P3744–P3800 | 0.51 | 0.38 | 0.46 | 0.131 |
| N12078–N12108 | 0.40 | 0.50 | 0.57 | 0.099 |
| Weaker four | 0.11–0.18 | 0.71–0.75 | 0.82–0.89 | 0.015–0.030 |
| Untied controls (6) | 0.01–0.04 | 0.86–0.94 | about 1 | |

In the shared windows of the two focus pairs the rate is 0.03 of background, so genotype error adds little at 15–19x.

**Sex chromosomes.** Z is diploid in males and hemizygous in females, and W passes from mother to daughter (`kinship/sex_pairs.tsv`). Genetic sex is from Z depth relative to the autosomes.

**P3744–P3800: more distant relative, second degree favoured, record, high.**
- **Z.** Both are males. They differ at background rate over 1.8–9.1 Mb and 75.1–81.5 Mb (23 opposite homozygotes on about 800 joint sites), and share Z over 9.1–75.1 Mb (none on about 2,400 sites).
  - These stretches are not pseudoautosomal: female heterozygosity there is 0.002–0.003, against 0.19 in males.
  - A father and son, or two full brothers, share a Z by descent along its whole length, because a mother has one Z and passes it to every son. So the pair is neither.
  - The pattern fits a paternal link, such as paternal half-brothers.
- **Autosomes.** About 45% IBD0 (k0 0.47), against 0.25 for full siblings and 0.5 for second degree. KING is 0.131–0.135 at every setting.
- **Effect.** P3744 enters the default cohort.

**N12078–N12108: more distant relative, second degree favoured, record, high** (was `close relative`, moderate).
- **Autosomes.** Half of the joint sites lie in IBD0 windows, and IBS0 is 0.57 of background (k0 0.58). That excludes parent and offspring and is about twice the full-sibling expectation. KING is 0.095–0.100 at every setting.
- **Z.** Both are females. Their single Z differs at background rate over 11–17 Mb and 55–80 Mb and agrees elsewhere. A daughter's Z comes from her father, so a mother and daughter would differ along the whole Z; this excludes them. Full sisters remain possible on Z alone; the autosomes decide against them.
- **W.** One difference in 252 sites, below the untied range (0.0072–0.0324). It may hint at a shared maternal line, but it is too sparse to separate full from half sisters.
- **Effect.** N12078 enters the default cohort.

**The weaker four: more distant relative, record.** P3752–P3800, P3744–P3752, N12064–P2538 and G24814–G24819 have 11–18% shared windows against 1–4% in untied controls, which fits third or fourth degree. Confidence is unchanged (G24814–G24819 low, because raised background relatedness in the small Israeli population remains the alternative).

**Families reviewed as a group.**
- **Mongolia.** P3744, P3800 and P3752 form one family: one second-degree pair and two weaker links, with P3752 third degree or weaker to both (its Z is near background with each). They are 3 of 14 Mongolian birds, sampled at points about 45–145 km apart. That is not one heavily over-sampled family, so nothing is thinned.
- **Eastern Kazakhstan.** N12078–N12108 and N12064–P2538 share no member.
- **Israel.** G24814–G24819 is the only tie.

**Default cohort (DEC18).** `derive.py` selects all 31 candidates. It needs no `selection.tsv`. The cohort is pruned for close relatives, and it keeps the recorded second-degree pairs P3744–P3800 and N12078–N12108 and the four weaker ties. Analysts who want stricter pruning can drop one bird of each `record` pair in `pairs.tsv`.

### POLICY 38 and 46: the trio parents

Both parents are `genome sample (trio parent)` and stay out of the default cohort under ruling 38, as well as by their `captive` type.

The new `filtered_hom_alt_rate` confirms the dam and sire reading of DEC4:
- SAMN39296384 (record: father) 0.0028: it carries the maternal reference haplotype, so it is the dam;
- SAMN39296385 (record: mother) 0.0897;
- the wild birds 0.091–0.109.

### POLICY 39: DNA quality notes (DEC17)

H4347, P3791 and P3794 change from pass to pass with notes. The finding was already part of the DNA quality review (DEC9), but was recorded only in `attention` and here.
- **The finding.** These are the three runs submitted with trimmed reads. Against the four Israeli G birds at 33–36x:
  - ab_mid is 0.77–0.83, against 0.87–0.89;
  - the low and high allele-balance tails, and the share of out-of-range shared heterozygotes, are about twice as high.
- **Not a concern.** het_ratio (1.006–1.018), filtered F, hom_mixed, vis_homref and ab_shift are ordinary, and no partner stands out.
- **Effect.** Notes do not exclude, so all three stay in the default cohort.

G24813's `inbred` note is biological, not a DNA quality finding, and is unchanged. No other sample carries an informational DNA quality finding.

**Checked at Fable's prompt, no change:**
- **P3800 and N12078.** Their top shift partner is SAMN39296384 (top_shift 0.045 and 0.030), as it is for 10 of the 33 samples. The dam's run carries the reference haplotype, so her hom-ALT calls are few (238 genome-wide; 71–228 sites usable for a given partner, against about 1,700–2,100 for the sire) and atypical. Shifts toward her rest on those few sites. Both birds have ordinary heterozygosity, hom_mixed and median shift.
- **N12064.** Its median shift (0.018) and hom_mixed (0.0009) are the highest in the species. Its het_ratio (1.009) and filtered F (0.018) are ordinary, and no partner stands out (gap 0.005). The outcome stays a pass.

### POLICY 42: populations, no change

The three populations stay: Eastern Kazakhstan, Israel and Mongolia (P1's ESU7, ESU2 and ESU8).
- **The paper's grouping.** P1 finds Mongolia and Eastern Kazakhstan distinct from the Greater Western and Central Asian units in Fst, DAPC and ADMIXTURE. Israel is a further DAPC cluster within that region, and is a small, isolated, non-migratory population [P1:Results].
- **The sheet.** It holds only these three of P1's ten sites. A broader group would merge substantially differentiated groups, which the paper keeps apart.
- **Here.** The three separate on PC1 and PC2 of the report PCA.
- **Unassigned.**
  - The BGI bird: no locality, and it sits between Eastern Kazakhstan and Israel.
  - The trio parents: captive stock of unknown founders, apart on PC3.
- **Residual structure.** The family ties now noted in `populations.tsv`.

### POLICY 43, 45, 48, 49, 52 and 55: no change

- **POLICY 43.** The highest filtered F is G24813's 0.195; the trio parents are 0.088 and 0.119. No animal reaches 0.90.
- **POLICY 45 and 55.** Pools are 0% of the joint VCF, so INFO/ExcessHet and INFO/DP stay.
  - Private sites (23,931) follow the groups: Eastern Kazakhstan 34%, Mongolia 29%, Israel 24% and the trio parents 8%.
  - The highest single bird is H4347, at 5.3%, so no sensitivity run is needed.
- **POLICY 48.** There is no hybrid flag, possible-hybrid flag or evidence of introgression. The trio parents' own axis stays unflagged (DEC11), since a distinct cluster alone is no evidence of crossing.
- **POLICY 49.** The trio parents come from an established captive breeding centre, with nothing suggesting a recent wild import, and stay `captive` (DEC3).
  - The BGI bird's only origin statement is the data authors' "originally wild caught" [D1]. That addresses the captive-bred alternative directly, so it stays `wild` (DEC2).
  - `wild (possible)` would not change its eligibility.
- **POLICY 52.** No record gives coordinates with an "unknown" locality.
  - The trio parents' point is the named breeding centre.
  - The BGI bird has no coordinates.
  - P3793's province and point conflict was settled in DEC12.

### Report PCA

The rerun fits all 33 birds on 42,656 sites, with none projected.
- **PC1 (5.1%)** runs from Israel, with the trio parents beside it, through the BGI bird and Eastern Kazakhstan to Mongolia. The Mongolian family sits at the high end.
- **PC2 (4.1%)** separates Israel (positive) from Eastern Kazakhstan. Its extremes are the two second-degree pairs: N12078/N12108 at −0.36, and P3744/P3800 at +0.42.
- **PC3 (3.9%)** separates the trio parents from G24813.
- **PC4 (3.8%)** again follows the two pairs.

Axes 2 and 4 show family structure, not populations.

### Independent review

A Fable reviewer was given the rules and the evidence, but not the lead's answers. It agreed with every change:
- **P3744–P3800:** `more distant relative`, second degree, high. It noted that the shared Z middle and unshared ends rule out maternal half-brothers too, and fit a paternal link.
- **N12078–N12108:** `more distant relative`, second degree (low end), high. It placed little weight on the W.
- **Families:** no exclusion. The Mongolian family is one second-degree pair plus one distant bird.
- **H4347, P3791 and P3794:** pass with notes.

It also cautioned on several points:
- the shared-window class cannot detect IBD2, so the full-sibling test rests on the IBD0 share and KING;
- female Z rates must be compared only within the same sex combination;
- the Israeli female Z background has only two pairs.

### Counts

| Stage | Review | Coordinator re-derivation | Now |
|---|---|---|---|
| Sequenced | 33 | 33 | 33 |
| QC pass | 33 | 33 | 33 |
| Passing wild | 31 | 31 | 31 |
| Candidates | 31 | 31 | 31 |
| Selected | 26 | 29 | 31 |

DNA quality among the 33 QC passes:
- pass: 33 → 30;
- pass with notes: 0 → 3;
- pass with concern: 0.

The open gaps are unchanged.

## Sign-off

- Date and reviewer: 2026-12-20, v2-a6.
- Baseline commit: `7a0d082`.

**Sources checked:**
- P1 (article, Table 1, per-bird supplement table, data statement), P2 (data note, Additional file
  2), D1 (GigaDB description and sample attributes), P4 (VGP Phase I text and supplementary
  tables);
- BioProject records including the umbrella PRJNA1067650 (D2), ENA run reports (D3), the NCBI
  sequence report (D4), and ENA PRJNA1346667 (D5);
- all congen-metadata inputs, reviews.json, and the QC VCF.

**Remaining gaps:**
- P3 and P5 supplements were not read; they were not needed for any call.
- The origin of the Rawdat Al Faras founders is unknown.
- The BGI bird's capture locality is unknown.
- Which trio record is right is settled genetically, but the cause of the interchange is unknown.

**Independent check:** Fable reviewed DEC1–DEC4, DEC6–DEC11; no outstanding review need.

**Counts:**

| Stage | Count |
|---|---|
| Sequenced | 33 |
| QC pass | 33 |
| Passing wild | 31 |
| Candidates | 31 |
| Selected | 26 |

**Open decisions:** none.

**Validation:** `validate.py` gives 0 errors and 0 warnings. No material warnings.

**Report:** `report.html` and `papers.md` were generated and inspected as text. The rendered SVGs
were not viewed (no browser). Checked:
- the usable chain 33 → 33 → 33 → 31 → 31 → 26;
- collections sorted by source paper, with P3793 as its own Mongolia row;
- the 13 settled decisions and 0 open;
- the QC section: 0 failures;
- the map with 3 samples lacking coordinates;
- the PCA (31 fitted, 2 projected, 3 pinned to the edge);
- the relatedness table of the 5 birds left out;
- the heterozygosity panels (33 of 33 with filtered F);
- the populations and the notes for reanalysis.
- Coordinator, 2026-12-21 (after release): re-derived under POLICY 41 and 43, mechanical part only. 4 legacy `prefer separate` pair row(s) now read `record`: weaker ties no longer cost samples. Candidates 31; selected 26 → 29 (now in: P2538 (SAMN52655198), G24814 (SAMN52655202), P3752 (SAMN52655212)). The judgement parts of POLICY 39 and 41–49 are pending (`python3 src/reassess.py`).
- Reassessed: POLICY 39, 41, 42, 43, 45, 48, 49, 52, 55 (judgement), 2026-12-21, v2-r5: POLICY 41: P3744–P3800 close relative/separate → more distant relative/record (both males differ on two non-pseudoautosomal Z stretches, which full brothers or father and son cannot; autosomal IBD0 about 0.45) and N12078–N12108 close relative/separate → more distant relative/record (autosomal IBD0 about 0.5; Z excludes mother and daughter), second degree favoured for both, so P3744 and N12078 enter the cohort; the weaker four are record (third or fourth degree); the Mongolian family of three is not heavily over-sampled, nothing thinned (DEC14–DEC16, DEC18); POLICY 38/46: trio parents excluded under ruling 38 as well as by type, filtered_hom_alt_rate confirms DEC4 (dam 0.0028); POLICY 39: H4347, P3791, P3794 pass → pass with notes (DEC17); POLICY 43: no animal at filtered F ≥ 0.90 (G24813 0.195), no change; POLICY 42, 45, 48, 49, 52, 55: no change (no pools, private sites spread by group); kinship rerun with pair values unchanged; Fable reviewed independently and agreed; validation 0 errors, 0 warnings; report rebuilt (PCA 33 fitted); counts selected 29 → 31 (26 at the review; sequenced 33, QC pass 33, passing wild 31 and candidates 31 unchanged).
