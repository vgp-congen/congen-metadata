# Calls: Balaenoptera acutorostrata (common minke whale)

Fresh review under SPEC 0.2 by v2-b93, 2026-12-22, baseline d429668. Ten sheet samples: three Korean bycatch
whales from Yim et al. 2014 (P1, PRJNA72723), four from Park et al. 2015 (P2, PRJNA274879), two pools of 36 whales
each from Malde et al. 2017 (P3, PRJNA335553) and one genome without a paper (PRJNA1018098). Mapped assembly
GCA_949987535.1 (mBalAcu1.1, female, Scotland); no sheet sample is that animal. Reading notes and quotes are in
`papers_notes.md`.

Independent review: a separate reviewer (model "fable") was given the inputs, papers, kinship tables and rules,
without this file or the draft tables, and asked the six questions summarised under "Independent review" below.

## Sources

- **PRJNA72723 → P1, `data_availability`.** The paper's accession statement names SRA090057, the submission of all
  four sheet runs; per-sample yields in Supplementary Tables 2 and 4 equal the runs exactly.
- **PRJNA274879 → P2, `sample_match` (DEC3).** P2 has no data statement and the BioProject was registered after
  publication with no paper link. The match rests on independent details that all agree: the four sample numbers
  (S30, S34, S35, S37 = MW30, MW34, MW35, MW37), every per-sample total in Table S11 equal to the run's base count
  to the base (51,959,636,648; 40,610,199,180; 47,488,854,074; 40,666,301,650) and read count, the submitter
  (Seoul National University, an author affiliation), and the platform (HiSeq 2000, 2 x 101 bp). No competing
  paper was found. Confidence high.
- **PRJNA335553 → P3, `data_availability`.** "Sequencing data is available from the Sequencing Read Archive as
  BioProject PRJNA335553."
- **PRJNA1018098 → none found (DEC4).** Searches listed in `bioprojects.tsv`; the BioProject neither links a paper
  nor says the data are unpublished.

## Pooling: PRJNA335553 (DEC2)

SAMN05447714 and SAMN05447716 are pools. P3: "36 samples considered to be of the highest quality ... were evenly
pooled into two biological replicates each for the three groups", Table 2 lists AT1, AT2, PA1 and PA2 with 18
individuals each, and the run library names are AT1, AT2 (SAMN05447714) and PA1, PA2 (SAMN05447716). Each sheet
sample combines both replicate pools of its group, so it carries DNA of 36 animals (POLICY 31). The BioProject says
the same ("Pooled sequencing of 2x18 individuals"). Read counts match Table 2 for AT2, PA1 and PA2; AT1's run is
10.2 M reads larger than the table, which does not touch the library-name link. Both fail QC as pool-seq and are
excluded from kinship. Their pipeline F (0.04 and -0.73) and the accepted REV1 heterozygosity proposal on
SAMN05447716 (REV2 rejected it) describe pooled DNA called as one diploid genotype. The animals in the pools are
wild (Norwegian commercial catch; JARPN II research catch), recorded as such with the papers' regions.

## Z 30011 sample type: SAMN37420689 (DEC5, open)

Question: wild (possible) or unknown? Nothing documents this animal's origin. The BioSample has species, name
("Common minke") and isolate ("Z 30011"); locality, date, sex and tissue are "missing". No paper was found. The
isolate has the form of Southwest Fisheries Science Center tissue-collection vouchers seen in GenBank minke records
("SWFSC Z13091"), but nothing ties Z 30011 to that collection, so even the provider is inferred.

For wild: the project sequenced one tissue each of five free-ranging mysticetes (minke, North Atlantic right whale,
pygmy right whale, Rice's whale, humpback) for a comparative gene study. A minke whale tissue in such work comes
from a stranded, bycaught, biopsied or harvested animal. I know of no captive-born minke whale, so a captive origin
is a hypothetical alternative rather than a credible one; that is general knowledge, not a source in the archive.
Genetics agrees but cannot set a type: the genome fits the documented wild western North Pacific pool best of all
individuals (below).

Against: POLICY 54 says a collection accession gives no origin by itself, and that without documented context
(a pet or breed series, a country with no wild population) the type is `unknown`. The context here is the species'
biology and the project's design, not a collection record.

Call: `wild (possible)`, `type_basis = judgement`. Not unqualified `wild`, because no record or paper describes this
individual. Left **open** for Tim because it turns on how POLICY 54's "otherwise unknown" applies to a species with no
captive population, and it changes the default subset (8 → 7 if unknown). Interim answer: wild (possible). The
independent reviewer reached the same label (moderate confidence on the label, high that a captive origin is not
credible) and flagged the same POLICY 54 reading. Proposal 1 in `proposals.md`.

## Z 30011 genetic placement: SAMN37420689 (DEC6)

Observation. Against the seven Korean whales SAMN37420689 has median filtered KING -0.155 (all partners -0.13 to
-0.27), median IBS0 0.053 (Korean whales 0.036-0.043), 7,358 private sites (others 1,713-2,507) and filtered F
-0.196 (others -0.054 to 0.102). It separates on PC1 of the report PCA (23% of variance).

Hypotheses. (a) another taxon (Antarctic minke, dwarf minke) or a hybrid; (b) a common minke from another
population, read against a cohort dominated by one local group; (c) mixed or damaged DNA. Predictions: (a) and (b)
differ in which documented pool it resembles; (c) predicts allele-balance distortion, excess private
transitions or C>T among skewed heterozygotes.

Test (investigations/pool_affinity.py, POLICY 50; rerun with
`python3 -I species/balaenoptera-acutorostrata/investigations/pool_affinity.py`). The two pools in the same joint
VCF are documented reference groups: 36 NE Atlantic B. a. acutorostrata and 36 western North Pacific B. a. scammoni
(P3 Table 2). Pool allele frequencies come from the pool AD (pool genotype calls ignored); sites are the 65,780
primary-panel SNPs with pool AD total ≥ 15 in both; individual genotypes need GQ ≥ 20 and DP ≥ 8. For each
individual, mean |g/2 - p| against each pool and a Hardy-Weinberg log-likelihood ratio (Atlantic vs Pacific):

| sample | genotypes | mean dist. to Atlantic pool | mean dist. to Pacific pool | LLR per site |
|---|---|---|---|---|
| SAMN02192642 | 64,314 | 0.3615 | 0.1767 | -1.50 |
| SAMN02192644 | 61,766 | 0.3612 | 0.1764 | -1.51 |
| SAMN02192670 | 63,566 | 0.3623 | 0.1729 | -1.51 |
| SAMN03339797 | 52,950 | 0.3654 | 0.1731 | -1.53 |
| SAMN03339798 | 38,914 | 0.3712 | 0.1731 | -1.57 |
| SAMN03339799 | 40,549 | 0.3646 | 0.1730 | -1.52 |
| SAMN03339800 | 27,204 | 0.3773 | 0.1749 | -1.60 |
| SAMN37420689 | 65,369 | 0.3582 | 0.1587 | -1.53 |

Result. Every individual is strongly North Pacific-like; SAMN37420689 is the closest of all to the documented
western North Pacific pool. A different species would fit neither pool, and a recent cross with a divergent lineage
would show far more heterozygosity than its 1.16x het ratio. Its heterozygosity excess is spread over every
autosome (ratio to the deep Korean whales 1.17-1.59 per chromosome), not one region. DNA quality diagnostics are
ordinary or better than the cohort: ab_mid 0.865, ab_low_tail 0.012 and ab_high_tail 0.004 (cohort medians 0.015
and 0.005), private_ab_out 0.023, C>T skew fraction 0.13 with no class standing out, Ti/Tv of heterozygotes 2.06,
c_hom 0.0006 like the others; its higher vis_homref and err_hom (0.0045, 0.0009) go with its greater depth
(41.9x) and a different platform and library (HiSeq 2500, Neoprep). Reading: (b). The negative F arises because its
variants are rare in a cohort of seven Korean whales, so expected heterozygosity is understated for it.

Call: no other-species, divergent or hybrid flag (POLICY 27, 48); DNA quality pass with no note. Its origin within
the North Pacific is unknown and genetics cannot supply a locality. The independent reviewer reached the same
reading (high confidence).

## Genome animal of an earlier assembly: SAMN02192642 (DEC7)

MinkeWhale-00 is the male Yim et al. used for the BalAcu1.0 assembly (ATDI01). Here all reads are mapped to
mBalAcu1.1 from SAMEA111380540, a different animal, so POLICY 38 does not apply: MinkeWhale-00 has ordinary
homozygous-ALT calls (filtered rate 0.289; cohort 0.263-0.300). It stays a candidate. A note names the earlier
assembly so users who map to BalAcu1.0 can treat it accordingly. Its sheet runs are only the 500 bp and 800 bp
paired-end libraries, so `WGS`.

## Chromosome panel and sex

Primary panel: the 21 autosomes of mBalAcu1.1 (D7); X = OX465355.1 analysed separately; MT = OX465372.1; unlocalized
scaffolds unassigned. No panel warnings. X relative depth agrees with recorded sex: the recorded male SAMN02192642
0.50, the recorded females SAMN02192644 and SAMN02192670 1.04 and 1.00 (also P1 Supplementary Table 1). For animals
without a recorded sex, X depth suggests SAMN03339797, SAMN03339798 and SAMN37420689 are male (0.55-0.63) and
SAMN03339799 and SAMN03339800 female (1.13, 1.00); informational only, no `sex.tsv` written. Primary and whole
panels agree (same top pair, filtered F within 0.02).

## Kinship (DEC1)

Pools at 20% of the joint VCF: ExcessHet not applied and the site depth filter uses summed FORMAT/DP (filters.md,
POLICY 45, 55); GATK hard filters alone remove 6.9% of sites, a moderate share. Under the raw-genotype `site` and `gatkonly`
settings no pair exceeds KING -0.028 and SAMN37420689 stays at -0.15 to -0.29 with everyone, so the conclusions
below do not depend on those filters (the shallow pairs rank lower there because raw genotypes keep dropout).

Calibration. Among the seven Korean whales filtered KING runs from -0.124 to 0.012 and IBS0 from 0.032 to 0.045;
SAMN37420689's row is shifted to -0.13 to -0.27 by population structure (above). SAMN02192642 and SAMN02192644
also have lowered rows (median KING -0.078 and -0.109; -0.012 to -0.038 for the other Korean whales) and pair with
each other (-0.025): weak substructure among the Korean bycatch, also visible on PC2 of the report PCA (14%,
close to the noise level for eight samples). SAMN02192670, from the same paper and sequencing centre, sits with the
Park whales, so this is not a batch. No documented cause; not a QC matter. No record links any two animals.

Pairs. The highest pair is SAMN03339798-SAMN03339799 (filtered KING 0.0121, IBS0 0.032, k0 0.90, 24,528 joint
sites; 0.0286 at dp6_gq20, 0.0140 at dp10_gq20, 0.0134 on transversions). Both are shallow (10.7x and 12.5x), but
a first-degree pair would sit near 0.25 with a much lower IBS0, and every sensitivity setting stays near zero:
unrelated or distant, moderate confidence. All seven lead pairs are `unrelated or distant` with `cohort_effect`
`none`. GQ-only settings inflate shallow pairs (for example 0.10 for SAMN03339799-SAMN03339800) because GQ filtering
drops homozygous calls at low depth (gq20_F to -0.48); they are not read as kinship. No pair is a possible duplicate,
including across the two Korean projects.

Reliability. The four Park whales are shallow (mean depth 10.6-14.2x; SAMN03339800 has filtered genotypes at 36%
of panel sites), which limits precision but leaves 18,645 or more joint sites per pair and 7 scorable partners each;
no insufficient-kinship flag.

## DNA quality

Fixed criteria: all eight individuals pass (F_MISS 0.037-0.136; depth 10.6-41.9x); no manual reviewer calls.
Damage screen: Ti/Tv of heterozygotes 1.95-2.15; C>T skew and private fractions track the other classes in every
sample (no C>T excess). The four Park whales have higher skew in every class (0.26-0.35 against 0.13-0.18) and higher
ab_shift (0.018-0.020) and ab_low_tail (0.018-0.036 on few heterozygotes), as expected from their depth; their
het_ratio against project peers is 0.96-1.01 and filtered heterozygosity matches SAMN02192670. Nothing reaches a
concern. All pass with no DNA quality note.

## Default cohort (DEC8)

Eight passing individuals, all selected: SAMN02192642, SAMN02192644, SAMN02192670, SAMN03339797-SAMN03339800 (wild)
and SAMN37420689 (wild (possible), open DEC5). No `separate` links, no concerns, no filtered F ≥ 0.90, no
insufficient-kinship flags, no extended family. Coverage: North Pacific only; the Korean east coast dominates (7 of
8). No individual North Atlantic or Southern Hemisphere genome passes; the Atlantic data are a pool. Users wanting a
single-region set can drop SAMN37420689.

## Populations (DEC9)

One population, "North Pacific" (B. a. scammoni), with all eight individuals. The subspecies split is the major
contemporary structure of the common minke (P3 Background). Three whales are assigned directly by P1's mtDNA
identification; the four Park whales by shared east-coast origin and genetic cohesion with them; SAMN37420689 by
genetic affinity to the documented western North Pacific pool (extrapolation, origin unknown). Splitting
SAMN37420689 off would rest on one animal of unknown origin; the residual structure is described in
`populations.tsv`. Pools left unassigned.

## Report PCA

Fit on all eight passing individuals (48,706 sites at ≥ 5 kb spacing). PC1 (22.8%) separates SAMN37420689; PC2
(14.3%) the weak Korean substructure; PC3 and PC4 (13.5%, 13.3%) are at the level expected from individual noise in
an 8-sample fit. The pipeline PCA, which includes the pools, places the Atlantic pool alone on PC1 and
SAMN37420689 next to the Pacific pool on PC2, consistent with the pool-affinity test.

## Independent review

Reviewer (fable), read-only, given evidence and rules first. Its readings: (1) pools: pool_seq yes for both, link
secure, high confidence; (2) Z 30011: `wild (possible)`, judgement, moderate confidence on the label, a captive
origin purely hypothetical, POLICY 54's literal "otherwise unknown" worth one question to Tim; (3) Z 30011 genetics:
no other-species, divergent or hybrid flag and no DNA quality concern, negative F a panel effect of a cohort that is
7/8 Korean, high confidence; (4) POLICY 38 does not apply to SAMN02192642, high confidence; (5) no first-degree or
same-genome pairs, row shifts for SAMN37420689 (structure) and SAMN02192642/SAMN02192644 (substructure, not batch);
(6) the investigation script's docstring named "SWFSC" as fact (corrected), X depth suggests sexes as above,
Park whales' shallow depth limits kinship resolution. No disagreement with the calls above.

## Sign-off

- 2026-12-22, v2-b93, fresh review from baseline d429668 (SPEC 0.2, POLICY rulings to 55).
- Sources checked: P1 Yim et al. 2014 (text and Supplementary Information), P2 Park et al. 2015 (text and Table S11),
  P3 Malde et al. 2017 (text, Tables 1-2, data statement), P4 Westbury et al. 2019 (rejected as reuse); ENA run reports
  for all four projects, ENA experiment XML SRX21793496, NCBI BioProject records, NCBI assembly sequence report,
  GenBank SWFSC minke vouchers. Gaps: no paper or collection record for PRJNA1018098 / SAMN37420689 (origin unknown);
  no per-whale locality in P2; no individual catch positions for the pools.
- Independent check: one read-only reviewer (fable) on pooling, Z 30011 type and genetics, POLICY 38, kinship; it
  agreed with every call (see "Independent review"). Outstanding review need: DEC5 for Tim (POLICY 54 reading).
- Counts: sequenced 10; QC pass 8 (2 pools fail); passing wild 8 (7 wild, 1 wild (possible)); candidates 8;
  selected 8.
- Open decisions: DEC5.
- Validation: `python3 src/validate.py balaenoptera-acutorostrata` 0 errors, 0 warnings. Material warnings: none.
- Report: `report.html` and `papers.md` rebuilt and inspected (counts 10 → 8 → 8 → 8, pool failures, open DEC5 first,
  PCA, heterozygosity and relatedness figures, notes for reanalysis).
