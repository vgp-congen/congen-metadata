# American mink (Neovison vison): judgement calls

Fresh review under SPEC 0.2 by v2-b68, 2026-12-22. Nineteen sheet samples in six BioProjects: twelve farm
animals, two pooled phenotype groups, and seven field-collected Maine mink. Only the Maine mink are wild,
so the default cohort comes from PRJNA1164432 alone.

## Sources

- **PRJEB15663, PRJEB16307.** Cai et al. 2017 (P1), the first mink draft genome. Its data statement
  covers both: "ERR1676595-ERR1676603 for Pearl mink; project PRJEB16307 for brown mink". Both animals came
  from Danish farms: "a male pearl American mink ... from the Aarhus University farm, Denmark" and "a brown mink
  female individual obtained from a private farm". Only paired-end libraries are on the sheet. The
  mate-pair and long-jump runs are on other BioSamples or are not sheet runs, so both samples are plain `WGS`.
- **PRJNA660737.** This BioProject holds Russian fur-farm colour types from Manakhov et al. It is split
  by paper:
  - Violet mink_7-317 (SAMN15959011) is from P2 (data statement names PRJNA660737). Its row in
    Supplementary Table 1 gives 815,276,506 reads, which equals 2 × the sheet run's 407,638,253 spots and the
    pipeline's reads_before_filtering.
  - Shadow Silverblue (SAMN22819223) is from P3 and the five Royal pastel mink (SAMN38466837-SAMN38466841)
    are from P4. Both are `bioproject_link`: the BioProject links each paper, and each abstract (D4)
    describes sequencing exactly these phenotypes. P4: "five American minks with Royal pastel (b/b) phenotypes
    originating from two distinct mink populations", which matches four ICG Novosibirsk samples and one Tver
    sample.
  - P3 and P4 (Animal Genetics, Wiley) were **not obtained**. Their methods, per-sample tables and any pedigree
    are unread.
  - P5 and P6 are linked from the BioProject but generated none of the sheet samples. P6 reuses the Violet
    sample.
- **PRJNA687044.** GEO GSE163677. No paper was found (searches in bioprojects.tsv).
- **PRJNA741394.** Karimi et al. 2022 (P7). The data statement covers SRX11368813-SRX11368817.
- **PRJNA1164432.** Fur Trade Project, University of Oklahoma, NSF award 2109168 (D6). No paper, preprint or
  thesis found. Searches covered Europe PMC by accession and topic, preprints, Crossref and the NSF award.

## Sample type

**Farm animals (bred line, record or paper).** The Danish animals (P1) and M4711 (P7, "commercial mink farm
of Millbank Fur Farm") are farm-bred by the papers' own words. The Russian colour types are named farm "breeds"
in BioProject PRJNA660737. Their BioSamples name the colour type (`breed`) and a fur-farm provider: the ICG
experimental fur farm, which P2 describes as holding "farm-bred American minks", or the Mermeriny fur farm.
No competing origin is credible for named fur-farm colour mutants. None has a documented wild founding
population, so provenance is empty and the farm is in `location_notes`. The draft took
`Russia: Novosibirsk` and `Russia: Tver` from `geo_loc_name`. I removed them because they are farm locations
(POLICY 9).

**SAMN17132130, SAMN17132131 (PRJNA687044): `bred line (possible)`, judgement (DEC6).** The project studies
"serologically confirmed ADV infected mink", about 97 per group, typed by MALDI-TOF albumin:IgG ratio. It
offers "the basis for assisted breeding for disease resistance". That points to farmed breeding stock. But
no record names a farm, country or origin; GEO gives only a University of Copenhagen contact. So the
farm origin is inferred, not stated. Wild-caught infected mink are an unlikely alternative that the records do
not exclude. Hence `(possible)`. Both fail anyway (pool, non-WGS, fixed criteria).

**Maine mink (PRJNA1164432): `wild`, record (DEC3).** The evidence:
- The BioProject studies "keystone fur-bearing mammals (mink, muskrat, and beaver)" and "compares coastal
  fur-bearing mammals in Maine and Oregon". The grant (D6) uses "modern data and specimens to study
  populations of beaver, muskrat, and mink".
- Each of the seven adults has its own Maine locality and date: Big Nash Island 2006, Newport 2022 (two),
  Fish River Lake 2021, Holden 2022, Bucksport 2022 and Albion 2020. This is a field-sampling design.
- Sample-name prefixes (USFWS, MDIFW, 9T, 17T) suggest agency and other field sources, but no record
  explains them. I did not rely on them.
- Nothing mentions a farm, captivity, escape or release.

Competing account: escaped or released farm mink exist in the wild, and no record says "wild" or how the
animals were obtained. SPEC 6.1.1 gives a hypothetical alternative no weight without concrete evidence for
these animals, and field samples ordinarily qualify as wild. Genetics is consistent but sets nothing: all
Maine mink lie apart from every farm mink on PC1. The independent reviewer reached the same call
(`wild`, record, about 70%), with `wild (possible)` as the adjacent outcome. A paper or record describing
acquisition from a farm area or a release would reopen it.

## Pooling and data type

**SAMN17132130, SAMN17132131: pool `yes`, `non-WGS: other: multiplexed reduced representation`, data_basis
judgement (DEC4).**
- Each BioSample is a phenotype group ("Group A", ADS susceptible; "Group B", ADS resistant), not an animal.
- GEO processing reads "bowtie producing bam file for 97 group A animals", and each group is one SRA run.
- The series supplementary table gives, at each of 43,609 sites, four counts per group. In almost every
  typed row these sum to 102 (A) or 107 (B). They are per-animal genotype-class counts, so the study
  told the animals apart. But the deposited run, and so the pipeline's sheet sample, mixes about 100 genomes.
  POLICY 31 counts genomes in the genotype sample, so the answer is `yes`. The individually-indexed exception
  needs the sheet sample to be one animal after demultiplexing, and here it is not.
- Data type is a judgement because no method is stated (protocol "none provided by the submitter"; SRA
  OTHER/other). About 33 Gb per run would be 12x as shotgun WGS. Instead the pipeline shows 0.45-0.53x,
  94-95% duplicates and only 316-387 Mb covered (12-14% of the genome). Together with 43,609 typed sites,
  that is the signature of a reduced-representation library (reads stacked at fixed loci) multiplexed over
  about 100 animals. GBS is the likely method. I wrote `other: multiplexed reduced representation` rather
  than `RAD/GBS` because nothing names the method.
- Headcount conflict: the text says 97 per group, the table 102 and 107. This is noted in attention.
- Both samples also fail the fixed criteria (F_MISS 0.92-0.94, depth 0.45-0.53x).
- The independent reviewer agreed on pool and non-WGS, and offered `RAD/GBS` or `other` for the kind.

**SAMN19764019 (M4711): `non-WGS: Hi-C/Chicago`, paper (DEC5).**
- The only sheet run is library "mink-Hi-C". The ENA design reads "Proximo Hi-C (Animal) Kit Protocol and
  generated by PHASE genomics".
- P7 reports the Hi-C library with "760,556,698 paired-end reads", exactly the pipeline's reads_before_filtering.
- The 39.7% proper-pair rate fits Hi-C.
- The SRA strategy "WGS/RANDOM" is wrong for this run; noted in attention. The project's BGISEQ shotgun run
  (SRR15058519) is not on the sheet.
- REV1's manual fail on this sample counts once (proper pairs, missingness against depth) and does not
  meet criterion 3. The sample fails as non-WGS regardless.

**Taxon names.** Records use `Neogale vison` (current NCBI name, also the mapped assembly's organism) or
`Neovison vison`. They are the same species, so no note applies.

## Chromosome panel and sex

Assembly GCA_964106545.1 (mNeoVis2, a female feral mink from Arundel, England, not on the sheet). The NCBI
sequence report (D5) gives OZ067083.1-OZ067093.1 and OZ067095.1-OZ067097.1 as chromosomes 1-14,
OZ067094.1 as X and OZ067098.1 as MT. The genome note (P8) says: "14 autosomes and the X sex chromosome".
No Y is assembled. The primary panel holds the 14 autosomes, X is sex-linked, and MT (2 QC SNPs) is organellar.
All panel sequences have QC SNPs.

Sex check on X (kinship/chromosome_stats.tsv, relative depth and heterozygosity):
- **Recorded males.** SAMN15959011, SAMN22819223, SAMN38466839, SAMN38466840, SAMN38466841 and SAMN43901134
  show depth ratio 0.50-0.57 and X heterozygosity 0.04-0.08.
- **Recorded females.** SAMN38466837, SAMN38466838, SAMN43901130, SAMN43901136, and SAMEA4516831 (female from
  P1, entered in kinship/sex.tsv) show 0.88-1.00.
- **Unrecorded.** SAMN43901138, SAMN43901139 and SAMN43901140 look male (0.46-0.56); SAMN43901137 looks female
  (1.00). I did not add these to sex.tsv because no decision needs them.
- Male X heterozygosity (about 0.08) is above that of the two Maine females (0.02-0.04). This is consistent
  with Y-derived reads cross-mapping to a female reference that lacks a Y. X is excluded from the primary
  panel anyway.

**SAMEA4493343 (DEC9).** Recorded male (BioSample; P1 "male pearl"), but X depth ratio 1.00 and X
heterozygosity 0.172, like the farm females and unlike the farm males. A sex-associated anomaly alone cannot
change a sex label or declare a swap (AGENTS, "Choosing a chromosome panel"). It is not SAMEA4516831 (filtered
KING -0.169), and both P1 animals are Danish farm mink, so type and use are unaffected. Noted in attention.

## Kinship calibration (DEC1)

Diagnostic cohort: 16 individual WGS samples. SAMN17132130, SAMN17132131 (pools, non-WGS) and SAMN19764019
(Hi-C) are excluded (kinship/excluded.tsv). Pools are 2 of 19 VCF samples (10.5%), so under POLICY 45/55
ExcessHet was not applied and site depth used summed FORMAT/DP. Their depth is tiny (0.45-0.53x), so this
barely moves the site set.

Filtered KING-robust is negative for most pairs because the cohort mixes Maine and farm mink and many
animals are inbred. Pipeline F runs 0.03-0.40; SAMN43901136 has filtered F 0.36 and SAMN38466839 0.34.
I therefore calibrated within collections, using k0n (IBS0 relative to the pair's own background) beside
KING:
- **Farm mink from different farms or colour lines** (10 pairs among SAMEA4493343, SAMEA4516831,
  SAMN15959011, SAMN22819223, SAMN38466841): KING -0.180 to -0.094, k0n 0.70-0.86.
- **Passing Maine mink** (15 pairs): KING -0.495 to -0.048, k0n 0.61-0.95. The low end is SAMN43901136's whole
  row (median KING -0.62), from its high homozygosity; it is not a quality problem.
- **Maine against farm**: KING -0.71 to -0.15, k0n 0.97-1.39.

Royal pastel family (Novosibirsk ICG; SAMN38466837-SAMN38466840):
- SAMN38466837 with SAMN38466838, SAMN38466839 and SAMN38466840: KING 0.140, 0.073 and 0.108; IBS0 about
  0.013; k0n 0.20-0.21. That is about a quarter of the unrelated farm level, as expected for full siblings.
  These pairs are stable at dp6/dp10 and Tv settings, and in the whole panel. About 1.3% opposite
  homozygotes at 9-43x depth is too many for parent and offspring.
- The other three pairs: k0n 0.30-0.37 (KING 0.017-0.086), second-degree-like.
- One sibship cannot hold all four, since SAMN38466837 cannot be a full sibling of three animals that are
  only second-degree to each other. Multiple shared ancestry in an inbred farm line is the likely reason.
  The pedigree is undocumented and P4 is unread.
- I recorded the three SAMN38466837 pairs as `uncertain`, leaning first-degree (`separate`, low confidence),
  and the others as `more distant relative` (`record`). All four are bred line, so the default cohort is
  unaffected. In the report PCA, SAMN38466837 is projected.

Maine: no pair rises above the Maine background. The top pair is SAMN43901134-SAMN43901140 (KING -0.048,
k0n 0.63, -0.033 at dp10_gq20). All Maine samples are 8.6-13.4x, so second-degree or weaker ties cannot be
ruled out. Pairs with SAMN43901137 are `not needed`: it fails (DEC2) and its distorted genotypes make its
kinship unreliable. No same-genome pairs exist, and no shared identifiers.

Whole-row shifts:
- SAMN43901137: allele-balance shift against all 15 partners (DEC2).
- SAMN43901136: most negative KING row, from homozygosity.
- SAMN38466839: inbred, KING row -0.43.
- No row shift points to a duplicate.

## DNA quality

**Screen of all 16 cohort members.**
- Heterozygote Ti/Tv is 1.85-2.10 and the Ti share of skewed heterozygotes is 0.59-0.67, with no excess C>T
  among private or skewed heterozygotes (SAMN43901137's private Ti/Tv is 1.58, below its overall 2.02).
- Tv sensitivity is uniform (tv_delta_het_rate -0.006 to -0.019; Tv KING medians follow filtered).
- No damage signal.
- At similar depth, Maine low-coverage libraries show broader allele balance than the farm WGS. At DP 10-14,
  14-17% of Maine heterozygotes have ALT ≤ 0.25 against 9% for farm SAMN38466840. This is a collection-wide
  protocol or depth feature, so I compared Maine samples with each other.
- SAMN43901130 and SAMN43901140 sit at the top of the Maine range (ab_shift 0.043, 0.046), but within it.
- Filtered F ≥ 0.90: none.

**SAMN43901137 (Maine 17T19, "Unknown gland"): fail by judgement, `widespread allele-balance distortion`
(DEC2, POLICY 23).**

It passes the fixed criteria: 6.77x, F_MISS 0.124. REV1's manual fail ("highest missingness, lowest depth
sample") is the only reviewer call, and counts as `low depth`, below bar.

Observation, against the six other Maine samples of the same project, protocol and similar depth (comparison
group maine_wild_without_SAMN43901137) and the low-depth farm sample SAMN38466840:

| measure | SAMN43901137 | Maine peers | SAMN38466840 |
|---|---|---|---|
| ab_shift (median over 15 partners) | 0.119 | 0.021-0.046 | 0.029 |
| ab_low_tail (DP 15+) | 0.181 | 0.043-0.091 | 0.028 |
| ab_high_tail | 0.026 | 0.015-0.029 | 0.012 |
| private_ab_out (179 private hets) | 0.497 | 0.062-0.194 | 0.091 |
| private_sites | 4003 | 1445-2432 | 688 |
| filtered F | -0.078 | 0.033-0.363 | 0.250 |
| het_ratio | 1.29 | 0.73-1.19 | 0.91 |
| hom_mixed (35/13,331) | 0.0026 | 0.0006-0.0017 | 0.0014 |
| percent mapped / properly paired | 90.4 / 89.7 | 99.0-99.9 / 98.5-99.4 | 99.2 / 98.4 |

The distortion is one-sided: an excess of low-ALT heterozygotes, with an ordinary high tail. The het
histogram (DP 15+) has 11.3% of calls at 10-15% ALT, against 2.3-5.7% in peers. The sample has the most
private sites despite the lowest depth.

Tests of the explanation:
- **Depth (POLICY 23).** The DP 15+ window is 2.5-3x this sample's median depth, so it could select repeats.
  investigations/allele_balance_depth_matched.py (run from the repo root; reads the QC VCF, panel and
  exclusions; prints a table) compares all samples in an absolute window and in a window relative to each
  sample's own median. Heterozygotes with ALT ≤ 0.25:

  | window | SAMN43901137 | Maine peers | SAMN38466840 |
  |---|---|---|---|
  | DP 10-14 | 0.366 (n=4141) | 0.123-0.173 | 0.091 |
  | 1-2x own median | 0.384 | 0.117-0.178 | 0.110 |

  Share outside 20-80% at DP 10-14 is 0.27 against 0.107-0.148 (binomial expectation about 0.034). The
  independent reviewer repeated this at 1.2-1.67x and 1.67-2.34x of each median and found 0.386 and 0.370
  against peer maxima of 0.176 and 0.165. Depth does not explain the excess.
- **Region (SPEC 7.1).** Skewed-heterozygote fraction is 0.52-0.63 on every one of the 14 autosomes, with
  370-1,605 heterozygotes per chromosome. It is above the Maine peer maximum on 12, equal on chromosome 5, and
  below on chromosome 14, where SAMN43901130 reaches 0.69 from few heterozygotes. Missingness is raised on all of them. The departure is genome-wide, not regional.
- **Biology.** Genuine farm or other admixed ancestry would raise heterozygosity with balanced alleles, not a
  one-sided low-ALT excess, and would not leave 10% of reads unmapped. The sample sits with Maine on PC1 of
  the pipeline PCA, and its KING and IBS0 to farm mink are within the Maine range. Its X heterozygosity (0.169,
  female-like depth) is far above the two recorded Maine females (0.02-0.04). That fits spurious
  heterozygotes, but the comparison is small and I treat it as weak.
- **Damage.** Not indicated (above).
- **Homozygote prediction.** A mixture predicts unexpected reads at homozygous calls rising with the other
  allele's frequency. c_hom is 0.0025, the cohort maximum, and hom_mixed is the cohort maximum. But the counts
  are small and the depth-matched homref check is ordinary (0.00012), so this is weak or uninformative. The
  caller's handling limits the test.
- **Consequence.** About a third of this sample's heterozygote calls are allele-imbalanced against a sixth in
  its peers. The excess survives standard filters: filtered F is the cohort minimum, and F swings from +0.27
  to -0.57 with the genotype filter. Heterozygosity, kinship and allele frequencies from these genotypes would
  be biased. The pipeline PCA shows the effect, with this sample alone defining PC3. Little remains after
  stricter filtering: strict call rate 0.14.

Why fail rather than pass with concern: the evidence already establishes widespread, material distortion
across all autosomes. It survives depth, regional and biological checks and is corroborated by independent
read-level metrics (the only mapping and proper-pair rates below 98% in the cohort). Ordinary use of the
current calls would be unreliable whatever the cause. A further check could identify the cause, for example
classifying the unmapped reads or looking for a second mitochondrial haplotype, but would not make these
genotypes usable. The cause is not established, so `mixed DNA` and contamination are not published.

Strongest case for pass with concern (from the independent reviewer): pipeline-level summaries (PLINK F 0.23,
raw het rate, median KING) are inside the peer range; the homozygote prediction is not confirmed; the Maine
baseline itself is not clean. I weighed this and kept the failure because the allele-balance evidence is
large, depth-matched, genome-wide and independent of the pipeline summaries.

No GenomeArk follow-up (SPEC 3.1) was made: a read-level check could explain the cause but would not change
the decision.

## Default cohort (DEC8)

Wild samples: 7, all Maine. QC pass: 6, since SAMN43901137 fails. Candidates: 6. Selected: 6. There are no
`separate` links, duplicates, flags or haploid-like animals among them, and no selection.tsv.

Limitations:
- Seven animals from one state.
- Low coverage (8.6-13.4x), which leaves weaker relationships unresolved.
- Two candidates have high filtered F (SAMN43901136 0.36, SAMN43901130 0.26), with lower heterozygosity
  concentrated on a few chromosomes. Analysts may want to note this for diversity estimates.
- The farm mink (bred line) are not candidates. They are useful as a domestic comparison only.

## Report PCA and populations (DEC7)

The report PCA fits 12 passing samples on 55,182 sites. SAMN38466837 is projected as the Royal pastel
`separate` link.
- **PC1 (17.7%)** separates the six Maine mink (+0.26 to +0.32) from all farm mink (-0.12 to -0.38).
- **PC2 (10.9%)** separates the related Novosibirsk Royal pastel family from the other farm mink: family
  sampling.
- **PC3 and PC4 (8.4%, 8.0%)** each pick out single Maine animals with reduced heterozygosity on a few
  chromosomes: individual inbreeding, not subgroups.

Populations:
- **Maine** (seven; SAMN43901137 sits with them on PC1 of the pipeline PCA).
- **Farm mink** (nine Danish and Russian WGS farm samples). The Royal pastel split is not a population.

The pooled groups and M4711 have no usable genotypes here and are unassigned. No map: no sample has
coordinates. The Maine localities are named places only, and I did not geocode them.

## Independent review

A Fable reviewer, read-only, received the rules and evidence before any answer. It read:
- **SAMN43901137.** Fail by judgement, about 65%, `widespread allele-balance distortion`, no causal wording.
  It repeated the depth matching at two relative windows and confirmed the regional breadth. It treats X and
  homozygote evidence as weak.
- **Maine type.** `wild`, record, about 70%.
- **PRJNA687044.** Pool `yes` and non-WGS, high confidence; kind `RAD/GBS` or `other`, moderate.
- **SAMN19764019.** Hi-C, high confidence.

It disagreed with nothing. Its suggested further checks are listed under DEC2 above. No outstanding review
need beyond a human check of DEC2 and DEC3.

## Missing papers

- P3 (Manakhov et al. 2022, Animal Genetics, doi 10.1111/age.13202): methods and animal for SAMN22819223.
- P4 (Manakhov et al. 2024, Animal Genetics, doi 10.1111/age.13461): farm and pedigree of the five Royal pastel
  mink, which would test the family reading in DEC1.
- No paper exists yet for PRJNA687044 or PRJNA1164432. For the Maine mink, a paper would settle how the
  animals were obtained (DEC3).

## Sign-off

- **When and who.** 2026-12-22, v2-b68. Fresh review under SPEC 0.2 from baseline commit d429668. POLICY
  rulings up to 55 applied.
- **Sources checked.** P1, P2, P5, P6, P7 and P8 read in full, with supplements where relevant. P3 and P4 seen as
  abstracts only (D4). Also read: ENA run reports and experiment XML (D1), the GEO series with its table (D2),
  SRA, BioProject and BioSample XML (D3), the assembly sequence report (D5) and the NSF award (D6). Europe PMC
  accession and topic searches are listed in bioprojects.tsv.
- **Remaining gaps.**
  - P3 and P4 not obtained.
  - No paper for PRJNA687044 or PRJNA1164432.
  - How the Maine mink were obtained is unrecorded.
  - The Royal pastel pedigree is undocumented.
  - The SAMEA4493343 sex discrepancy is unresolved.
- **Independent check.** A Fable reviewer, read-only, reviewed DEC2, DEC3, DEC4 and DEC5 and concurred with
  each. Its readings are under "Independent review". A human should still check DEC2 (DNA quality failure)
  and DEC3 (wild type with no paper).
- **Counts.** Sequenced 19; QC pass 15; passing wild 6; candidates 6; selected 6.
- **Open decisions.** None.
- **Validation.** `python3 src/validate.py neovison-vison`: 0 errors, 0 warnings.
- **Report.** report.html and papers.md generated and inspected:
  - Usable-count trace: 19 → 16 → 15 → 6 → 6 → 6.
  - Collections, decisions, QC flags, PCA, QC, heterozygosity and relatedness figures, populations, and notes
    for reanalysis.
