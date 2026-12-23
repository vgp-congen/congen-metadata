# Judgement calls: Poecile atricapillus (black-capped chickadee)

Fresh review under SPEC 0.2 by v2-b47, 2026-12-21, baseline d429668. Nothing from earlier reviews of this species was consulted. Decisions are in `decisions.tsv` (DEC1-DEC17).

## Sources (DEC1, DEC2)

**PRJNA893818: 34 birds.**
- Source paper: Grabenstein et al. 2025, Evolution (P1). The article is closed and was not obtained (OUP returns 403; it is not in PMC; no preprint or thesis found).
- The authors' Dryad dataset README (D1) has the data statement naming PRJNA893818. That gives `data_availability` under the SPEC 8 rule for author-supplied supplements.
- P1's methods and its per-bird tables (Dryad files, login required) could not be checked.
- Semenov et al. 2025, Evolution Letters (P3), is open access and lists 15 of the sheet birds by band number. P3 names no SRA accession, so it is used as a second account of those birds' origin, not as the run source.

**PRJNA545868: 1 bird (OUT-0023).** Source is the B10K paper (P2). Its data statement and Supplementary Table 2 row OUT-0023 give `data_availability`.

## Sample type (DEC3, DEC4)

All 35 birds are `wild`.
- **PRJNA893818 birds:** These are banded field birds from a study the authors describe as involving "wild breeding birds" (D1). The 15 P3 birds were "trapped in the field using mist nets" in Boulder backyards in summer 2018 (P3). No captive source is plausible for banded backyard and nest-box chickadees.
  - The D1 nest-box description covers 2019-2021, so for the 2018 band-series birds the wild reading rests on P3 and on the study as a whole. That is enough under SPEC 6.1.1: they are field-caught, with no competing origin.
- **OUT-0023 (SAMN12253993):** a museum specimen (CUMV Bird 55912) of a resident wild bird collected at Sapsucker Woods, Ithaca, NY, in December 2014. Basis `record`.

## Location (DEC5-DEC7)

**15 P3 Table S1 birds:**
- Location: `USA: Colorado, Boulder`, with P3's point 40.05, -105.27.
- The point is identical for every Boulder backyard, so `location_notes` say it marks the town.
- Site names (private homes) are not copied.

**The 17 band-series birds not in P3, location by judgement** (SAMN31432627, SAMN31432628, SAMN31432629, SAMN31432705, SAMN31432706, SAMN31432707, SAMN31432708, SAMN31432717, SAMN31432719, SAMN31432722, SAMN31432723, SAMN31432724, SAMN31432726, SAMN31432727, SAMN31432729, SAMN31432730, SAMN31432733).
- Question: where were these birds sampled?
- For Boulder County:
  - They carry bands from the same consecutive federal series, 2830-31804 to 2830-31867. That series interleaves with the 15 Boulder birds of 6 June to 24 July 2018.
  - Four of them are first-degree kin of listed Boulder birds: SAMN31432706, SAMN31432707 and SAMN31432708 (offspring of 2830_31836), and SAMN31432727 (with 2830_31854).
  - The study's only Colorado sampling was Boulder County (D1, BioProject).
  - P3's Z analysis used 23 Colorado black-capped chickadees, more than the 15 it tabulates.
  - The study's other allopatric sources (Missouri, New York, Pennsylvania) use different ID formats in P3.
- Against: no record or table row gives their site.
- Call: `USA: Colorado, Boulder County`, without coordinates. Confidence moderate to high at county level.
- The D1 banding table (not obtained) would settle it.

**Hybrid SAMN31432734, location by judgement.**
- The study's sympatric sampling was Boulder County. Its allopatric birds came from places where only one of the two species occurs (D1).
- A black-capped x mountain chickadee hybrid therefore most likely comes from Boulder County. Call: `USA: Colorado, Boulder County`, confidence moderate.
- The independent reviewer noted this rests on project context.

**SAMN31432735 (2018_47).** Its site is unknown. Only `USA` is shared by every plausible source, basis paper (D1). Boulder is not extended to it.

## Data type (DEC8)

**SAMN12253993 is `WGS: mate pair`.**
- The only sheet run is SRR9853729, library `Chickadee_3k_NoIndex_L003`.
- P2 lists this genome's libraries as "short fragment libraries: 180bp; mate-pair libraries: 3kb, 8kb".
- The ENA experiment design is "insert size 3000".
- The 180-bp and 8-kb runs of the BioSample are not on the sheet.
- Effect on QC: REV2's flag "slightly anomalous missingness by depth" is a missingness reason, so it is not counted for mate-pair data. REV1's fail ("Data generated for reference genome assembly - single sample.") names no QC problem. QC passes, and it would pass under plain `WGS` too.

**All other birds are `WGS`.** They are Nextera XT whole-genome libraries ("569 whole genomes", D1; Nextera XT design on ENA; P3 methods).

## Hybrid: SAMN31432734 (10_Hybrid_2130_17976) (DEC9)

Question: is this bird a hybrid, and which flag applies under POLICY 27, 28 and 48?

**Evidence for a recent cross.**
- The record label is `10_Hybrid_2130_17976`, in a project on black-capped x mountain chickadee hybridization (BioProject; D1 abstract).
- Pipeline F is -0.415. Filtered F is -0.548, and its heterozygote count on jointly called sites is 1.67 times its peers'.
- `investigations/divergent_sites.py` checked 2,856 autosomal sites where the 32-bird cluster is fixed and the divergent bird SAMN31432735 is homozygous for the other allele. Of the hybrid's 2,773 calls there:
  - 80.0% are heterozygous, 19.8% cluster-homozygous and 0.1% homozygous for the divergent allele;
  - every chromosome with data is het-rich;
  - all 79 10-Mb windows with at least 10 calls are het-rich (het fraction 0.44-1.0, none below 0.4).
- This is one divergent haplotype across the genome, as in an F1. A backcross would show windows near zero heterozygosity. An F2 or later cross would show homozygous-divergent blocks. Scattered introgression would show low heterozygosity overall.
- The 20% cluster-homozygous calls fit the way the sites were chosen: they were defined from a single divergent bird, so some of its alleles are not fixed in its lineage.
- The Dryad README mentions "six first generation backcrosses" among nestlings, so early-generation hybrids occur in this population.

**Mixed DNA considered.** A mixture of two birds would place heterozygotes for within-cluster alleles near 25% or 75% allele fraction. The hybrid shows no such excess:
- At cluster-polymorphic sites, 27.0% of its heterozygotes fall in 15-35% or 65-85%, against 27.7% in a depth-matched control (2830_31840).
- Its set-A heterozygotes average 0.508 divergent-allele reads.
- Its allele-balance histogram matches peers of similar depth.

**Sex chromosomes.**
- Z depth is 0.47 of autosomal and W reads are present, so the bird is female.
- Its Z and W carry about three times the heterozygous calls of other females. The independent reviewer's tally explains this: at 923 Z sites diagnostic for the divergent bird, it carries the cluster allele at 92%, so its single Z is black-capped. Its W is mostly heterozygous at W-diagnostic sites, as expected for a divergent (mountain chickadee) W mapped to a black-capped W with gametolog cross-mapping.
- So this looks like an F1 female with a black-capped father and a heterospecific mother. That fits one bird, not a mixture, which would show two Z haplotypes.

**Call.** `flag: hybrid between Poecile atricapillus and Poecile gambeli`. QC pass, and no DNA-quality problem: 15.5x, F_MISS 0.05, ordinary Ti/Tv and allele balance.
- The species name of the second parent rests on the record label and study scope, because no independently identified mountain chickadee is in this VCF.
- The alternative flag, `possible hybrid`, would apply only if the other lineage's species were unresolved. In a Boulder County study of these two species, it is not: Carolina chickadees do not occur there.
- Confidence: high for a recent cross, moderate-high for the species names.

## Divergent bird: SAMN31432735 (2018_47) (DEC10)

Question: is this bird another species, a hybrid, unusable, or ordinary?

**Observations.**
- With every other bird: median filtered KING -0.86 and median IBS0 0.112. Within the Colorado cluster the IBS0 is 0.022-0.025, and the New York bird is at 0.029.
- Homozygous-ALT rate 0.169 against 0.067-0.081.
- 6,390 private sites.
- First axis of the pipeline PCA, alone.
- Mapping rate 99.38% and proper pairs 97.48%, against 99.9% and 99.5% for the cluster.
- Filtered F 0.18, with a low heterozygote count, so it is not itself a hybrid. At the hybrid's private heterozygous sites (set B) its heterozygous fraction is 0-0.33 in 99 of 100 10-Mb windows; the one exception (chromosome 19, 0-10 Mb) has only 10 calls. There are no het-rich blocks.
- The hybrid carries this bird's alleles on one haplotype genome-wide.
- Allele balance, damage spectrum and depth (11.6x, F_MISS 0.086) are ordinary.
- The authors removed a bird "2018-47" from their hybrid-index table for an "erroneous Hybrid Index" (D1 change log). The log does not say what the bird is.

**Reading.** The divergence is far beyond population structure: the New York bird, from a population P3 puts at Fst about 0.05 from Colorado, is barely displaced. The genotypes fit a mountain chickadee, or a sample mislabelled as black-capped.

**Call.** `flag: genetically divergent (another species or a highly structured population)`. `other_problem none`, QC pass, withheld from the default cohort.
- POLICY 27 is not met for `other species`. The record says *P. atricapillus*. No record, paper or independently identified reference specimen names it as *P. gambeli*, and matching the hybrid's foreign haplotype is an inference chain.
- An author table or record calling it a mountain chickadee (D1's BirdsBanded or gghybrid files) would change this to `other species: Poecile gambeli` and a QC failure.
- Confidence moderate on the identity; the flag itself is secure.

## DNA quality (DEC14)

Nothing fails by judgement and there are no concerns.
- Allele balance, homozygote other-allele reads, the substitution spectrum and transversion sensitivity are ordinary for all 35 birds (`kinship/qc_comparisons.tsv`, `substitutions.tsv`). The checks were made within the species cohort and the two comparison groups (Boulder band series; PRJNA893818 Nextera libraries).

**SAMN12253993 (OUT-0023).**
- REV2 flagged it. Its raw missingness is higher than the PRJNA893818 birds': F_MISS 0.186 at 18.6x, against 0.05-0.11 at 8.6-16x.
- It is the only sample from a single 3-kb mate-pair library sequenced 2x100 on HiSeq 2500. Its filtered call count (60,931) is in the cohort range, and its allele-balance tails (0.009, 0.007) are the cohort's lowest.
- Its excess heterozygosity (het ratio 1.32, filtered F -0.21) comes from its private sites. A primary-panel sensitivity run (`kinship.py --drop-private-of SAMN12253993`, scratch output) removed the 3,638 sites polymorphic only because of it. Its het ratio fell to 1.034, against 0.967-1.031 for the cluster, and filtered F to 0.043. At hybrid-diagnostic sites it carries the cluster allele at 98%, so its private alleles are its own eastern-population variation, not mountain chickadee alleles.
- Result: pass with the note `DNA quality note: raw missingness higher than in the other birds ...`. The missingness is ascribed to the library and platform; the cause is not demonstrated.

**SAMN31432734 and SAMN31432735** depart from the cohort for ancestry reasons (above). Their genotype-level quality is ordinary.

## Kinship calibration (DEC11)

`kinship/kinship.html`, `pairs_stats.tsv` and `samples_stats.tsv` were read for the primary panel: autosomes 1-39 (CM059930.1-CM059968.1) of the female reference assembly, with Z = CM059970.1 and W = CM059969.1 analysed separately.
- **Background:** within the 32 Colorado birds, unrelated pairs have filtered KING median -0.028 (90th percentile -0.010) and IBS0 about 0.022 (k0 about 0.9-1.0).
- **Parent-offspring:** five pairs at KING 0.232-0.244 with 21-45 opposite homozygotes (k0 0.018-0.042).
- **Full siblings:** two pairs at KING 0.265 and 0.281 with k0 0.20-0.25.
- **Second degree:** KING 0.09-0.14, k0 0.38-0.56. Third degree: about 0.06-0.08, k0 0.66-0.72.
- All first-degree values are stable at dp6_gq20, dp10_gq20 and transversions only (e.g. 2830_31820-2830_31836: 0.235, 0.239, 0.243). That includes the shallowest bird, 2830_31820, at 8.75x.
- **No duplicates:** maximum KING 0.281, heterozygote concordance 0.63 and hundreds of discordant sites.
- **No whole-row shift** within the cluster.
- **Cross-lineage pairs:** KING-robust is not interpretable as kinship between the hybrid, the divergent bird and black-capped birds. Their leads (lowest IBS0 or highest KING) are artefacts of shared haplotype lineage and are recorded as `unrelated or distant`. The hybrid and the divergent bird have 1,166 opposite homozygotes, which excludes parent and offspring.
- **The New York bird** reads slightly negative against everyone, as expected for an outsider population.

## Pairs (DEC12, DEC13)

**The 2830_31836 family.**
- 2830_31836 (SAMN31432703, P3 male) is a parent of 2830_31839 (SAMN31432706), 2830_31840 (SAMN31432707) and 2830_31841 (SAMN31432708). Those three are female by Z.
- 2830_31836 is also a parent or offspring of 2830_31820 (SAMN31432630).
- 2830_31820 is second-degree to the three daughters. That fits a half-sibling (a son of 2830_31836 by another mate) or a grandparent.
- 2830_31839 is a full sibling of 2830_31840 and of 2830_31841.

**2830_31840-2830_31841: likely full siblings.**
- KING is 0.186 with k0 0.39, between this family's full-sibling and second-degree values.
- Both are offspring of 2830_31836 and both are full siblings of 2830_31839, so the pedigree favours full siblings. Half siblings remain possible if one 2830_31839 pair over-reads.
- Called `close relative`, confidence moderate. The cohort effect is the same under either reading only through the other links. The independent reviewer agreed.

**2830_31854 (SAMN31432720) and 2830_31861 (SAMN31432727):** parent-offspring.

**Recorded weaker ties (`more distant relative`, cost nothing):**
- 2830_31838 with the three daughters (second or third degree);
- 2830_31849-2830_31850;
- 2830_31845 with 2830_31836 and 2830_31839.

**Leads for 2830_31867** with 2830_31820 and 2830_31841 (KING 0.024, k0 0.85) are left `unrelated or distant`: barely above background.

## Default cohort (DEC16)

There are 33 candidates (35 passing wild birds minus the hybrid and the divergent bird). `derive.py` selects 29.
- **Family component** {2830_31820, 2830_31836, 2830_31839, 2830_31840, 2830_31841}: the largest independent set has two birds. Depth broke the tie: 2830_31820 and 2830_31840 are kept; 2830_31836, 2830_31839 and 2830_31841 are left out.
- **2830_31861** is kept over 2830_31854 (11.58x against 10.01x).
- No extended family remains over-sampled. The weaker ties are few and isolated, so no further thinning is warranted.
- The subset is 28 Colorado birds and the New York bird, pruned for close relatives. Some members are still distantly related, for example 2830_31820 with 2830_31840 at second degree.

## Populations (DEC15)

**"Colorado Front Range (Boulder)":** the 32 band-series birds. They are one genetic cluster from one study area, and P3 uses the Boulder birds as a single reference population.
- The report PCA axes among fitted birds follow families, not geography.
- OUT-0023 is left unassigned. It is one eastern bird, and P3 reports Colorado and New York birds as only weakly differentiated (Fst 0.052).
- The hybrid and the divergent bird are unassigned.
- Whether the Boulder birds carry mountain chickadee ancestry (P1: every sympatric bird did) could not be checked without P1.

## Sex chromosomes and recorded sex (DEC17)

**Sex labels.** `kinship/sex.tsv` gives P3's field-assigned sex for 15 birds. The B10K bird is male by BioSample. The other 19 are unrecorded.

**Z and W assignments.**
- The Z (CM059970.1) splits the cohort cleanly. Low heterozygosity (0.027-0.043) with relative depth about 0.45 marks hemizygous females. Heterozygosity 0.07-0.15 with depth about 0.8 marks males.
- The W (CM059969.1) has more calls in Z-female birds.
- The assembly's Z and W labels are therefore consistent with sex dosage.

**Conflicts.**
- 2830_31820 (SAMN31432630) and 2830_31862 (SAMN31432728) are recorded female by P3 but have male-like Z. Both were caught in July, when young birds are hard to sex in the field.
- Labels are left as recorded (POLICY 44) and the conflict is noted in `attention`. Sex affects no decision here.

## Independent review

A Fable reviewer read the rules and evidence. It was not given these answers and wrote nothing. Its readings, by question:
- **SAMN31432734:** named hybrid flag. High confidence for a recent cross, moderate-high for the species names. No DNA-quality problem. It ruled out mixed DNA by allele balance and by its own Z tally (92% cluster allele on Z: one black-capped Z).
- **SAMN31432735:** `flag: genetically divergent`, not `other species` (POLICY 27 unmet), not a hybrid, quality ordinary. Moderate confidence. Do not extend Boulder to it.
- **Relationships:** the same first-degree and second-degree calls. 2830_31840-2830_31841 is a close relative with moderate confidence (half siblings the alternative). No duplicates.
- **OUT-0023:** `WGS: mate pair`; `wild` by record. It suggested pass with a DNA quality note rather than a plain pass. I adopted the note.
- **Sample type and location:** `wild` by paper for the PRJNA893818 birds. Boulder County for the 17 unlisted birds is a defensible inference at county level. For the hybrid, the location rests on project context only.

No disagreement remains.

## Sign-off

- **Date and reviewer:** 2026-12-21, v2-b47. Fresh review under SPEC 0.2, baseline commit d429668.
- **Sources checked:**
  - P2 (B10K, Feng et al. 2020): full text and Supplementary Table 2.
  - P3 (Semenov et al. 2025, Evolution Letters): full text and supplement Table S1.
  - D1 (the authors' Dryad README for P1).
  - D2 (ENA run reports and experiment XML).
  - D3 (assembly sequence report).
  - D4 (CUMV specimen record via GBIF).
  - D5 (the P1 GitHub workflow).
  - D6 (BioProject and BioSample XML).
- **Gaps:**
  - P1 (Grabenstein et al. 2025, Evolution, doi:10.1093/evolut/qpaf198) was not obtained: closed, with OUP returning 403.
  - Its Dryad data files (doi:10.5061/dryad.n2z34tnbc: BirdsBanded.csv, wgs_gghybrid_loci_1.csv and others) need a login. They would give each bird's site, date, age, phenotype species and hybrid index. They could change:
    - the county-level judgement locations of 17 band-series birds and the hybrid (DEC6, DEC7);
    - the identity of SAMN31432735, which would become `other species` if the authors record it as a mountain chickadee (DEC10).
- **Independent check:** a Fable reviewer independently reached the same calls on the hybrid flag, the divergent flag, the first-degree relationships, the data type, the sample type and the locations. I adopted its suggested DNA quality note for SAMN12253993. No outstanding review need.
- **Counts:** 35 sequenced; 35 pass QC; 35 passing wild; 33 candidates (hybrid and divergent bird withheld); 29 selected (4 left out as first-degree relatives).
- **Open decisions:** none.
- **Validation:** 0 errors, 0 warnings.
- **Report:** I inspected `report.html` and `papers.md`: the usable-count chain 35 → 33 → 29, the collections by source paper, the 17 decisions, and the figures (map, PCA, relatedness, heterozygosity).
