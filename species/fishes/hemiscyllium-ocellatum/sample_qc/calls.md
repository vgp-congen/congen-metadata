# Calls: Hemiscyllium ocellatum (epaulette shark)

Fresh review under SPEC 0.2, 2026-12-22, by v2-b82, baseline `d429668`. The sheet has twelve samples from one
captive pedigree described in P1 (Sendell-Price et al. 2023):

- two wild-caught adults, the breeding pair: sHemOce2 SAMN36403480 (mother) and sHemOce3 SAMN36403481 (father);
- nine of their embryos: ind1722-ind2046, SAMN35791144-SAMN35791152;
- their F1 male sHemOce1 SAMN22550098, the individual the mapped assembly was built from.

Every relationship in the cohort is documented, and the genetics agree with each one. The default cohort is
empty for two reasons. The offspring are captive-born. The only wild animals are the genome individual's parents,
which POLICY 38 keeps out.

## Sources

### PRJNA900175: P1 by data statement

P1's data availability statement names PRJNA900175. Supplementary Table 2 lists all eleven BioSamples by
accession with their pedigree roles. No row needs inference. See `bioprojects.tsv` and `papers_notes.md`.

The sheet uses only part of each sample's deposited runs (papers_notes.md table). ind1925 (SAMN35791148) has only
87 Gb deposited against the 61.9x depth the paper reports. Its runs in SRA may be incomplete. This changes no
call: the four runs that are deposited fit the pedigree.

### PRJNA1008657: P1 by sample match (DEC9)

**Question.** Did P1 generate the genome individual's four 10X runs in PRJNA1008657?

**Evidence for.**
- P1 generated the trio genome from "the male and the female and one of their progeny". It describes making a
  10x Chromium Genome v2 linked-read library for that F1 male, sequenced on NovaSeq S4 at 150 bp PE.
- P1 names the resulting assembly GCA_020745735.1, whose BioSample is SAMN22550098 (`reference_biosample.tsv`).
- The sheet runs are libraries `sHemOce1_10X_2/5/6/8` from G10K, NovaSeq 6000, 2 x 151.
- The VGP authors of P1 (Fedrigo, Jarvis, Phillippy, Mullikin and others) "generated the reference genome
  assembly".
- The project sits under the umbrella PRJNA776876 [D4].
- The eight deposited 10X runs total about 89x raw, against the paper's "~60x".

**Evidence against.** P1's data statement sends readers to GenomeArk for the assembly data and does not name this
BioProject. No other paper describing these runs was found (`bioprojects.tsv:searched`).

**Call.** P1, `sample_match`. High confidence: the specimen, method, institution and assembly accession all
agree.

## Sample type

### Parents: wild (DEC2)

P1 states three times that the pair were wild-caught as mature adults:

- Methods: bought from Cairns Marine, "which sourced wild-caught epaulettes".
- Reporting Summary: "because they were wild caught were of unknown age".
- Peer review response: "caught as sexually mature adults".

Supplementary Table 2 ties sHemOce2 and sHemOce3 to these accessions as Mother and Father. The only competing
account would be captive breeding by the supplier, and no source suggests it. The animals were held at Monash for
more than 10 months before breeding. They stay `wild` (SPEC 6.1). Basis `paper`.

### Offspring and genome individual: captive, deliberate cross (DEC3)

The nine embryos came from eggs laid in the Monash tank by the isolated pair, then reared to pre-hatching
stages. The genome individual's record says "The juvenile was bred in captivity", with birth location "ARMI
Monash University". P1 identifies it as "one of their progeny".

All ten are captive-born offspring of a deliberate captive pairing of wild-caught parents. That makes them
`captive` under SPEC 6.1.2 rule 1. Each gets the flag `flag: deliberate cross (offspring of one isolated
breeding pair of wild-caught parents)`, plus `research colony` (P1: "the Monash University epaulette breeding
colony") and `parents wild-caught`.

Basis is `paper` for the nine and `record` for SAMN22550098, whose own record states captive birth.

## Data type: linked reads (DEC4)

**Question.** Are the sheet libraries of the ten offspring whole-genome 10x linked reads? The sheet holds nine
embryos plus the genome individual.

- **SAMN22550098.** P1 Methods describe "a linked-reads library on the 10× Genomics Chromium platform (Genome
  Library Kit & Gel Bead Kit v2 ...)". All four sheet runs are libraries named `sHemOce1_10X_n`. Their ENA
  experiments are titled "whole genome sequencing with 10X linked reads" [D2]. The PacBio and Hi-C runs are not
  on the sheet. This meets SPEC 6.3 for every sheet run.
- **Nine embryos.** P1 Methods give one protocol for the offspring: Nanobind HMW DNA, "10× genomic linked read
  sequencing ... Chromium Reagent Kit v2", with molecules barcoded in gel bead emulsions. The authors' review
  response says "10X Genomics linked-reads sequencing data for nine F1 progeny". The runs themselves carry no
  protocol: ENA says "See publication" and the library construction field is empty. Two naming schemes exist,
  `S1_L00x` for ind1722 and ind1835 and `L5xxxx/L6xxxx_Track` for the rest. P1 describes no second preparation,
  and both groups share the linked-read profile. Proper pairs are 77.8-83.3% in all ten linked-read samples,
  against 97.7-98.0% in the PCR-free parents, and the genotype error profile is the same (below). Residual
  uncertainty is noted in `attention`.
- **Parents.** Illumina DNA PCR-Free Prep, ordinary `WGS`.

The 10x reviewer exception (POLICY 11) changes nothing here. No reviewer failed any sample, and the accepted
`qc:f_miss>0.2` and `qc:het_f<-0.1` proposals were flags. Under the exception they are listed in `qc_evidence`
as not counted (POLICY 54).

## Provenance (DEC8)

The only documented wild origin is the supplier's collection area: "100 nM south, 200 nM north and 150 nM East of
Cairns (Queensland, Australia)". This is a region of several hundred kilometres. It is not a capture site.

For the parents I give `Australia: Queensland` with no coordinates, basis `paper`, and quote the area in
`location_notes`. Both parents share that origin, so their captive-born offspring take the same place under SPEC
6.5, with a note saying it is the parents' origin.

The BioSample coordinates 37.9105 S 145.1293 E (offspring and genome individual) and the genome individual's "Australia: Clayton,
Melbourne, Victoria" are the Monash University breeding facility. They are not provenance, and `attention` says
so.

The independent reviewer suggested "Great Barrier Reef waters off Cairns" at region precision. I kept the state
alone. The paper does not say Great Barrier Reef, and an area of 150 nautical miles offshore by 300 along the
coast is better stated in the note than as a locality.

## Chromosome panel and sex

`kinship/panel.json` sets the panel as follows:

- **Primary autosomes:** chromosomes 1-52, CM036659.1-CM036710.1, from the NCBI sequence report [D3].
- **Sex-linked:** X CM036711.1 and Y CM036712.1, excluded in full.
- **Organellar:** MT CM036752.1.

The karyotype is 53, XY (P1 Fig. 3), and the male reference (`pat.X`) carries both X and Y.

Cohort checks against recorded sex (`kinship/chromosome_stats.tsv`):

- **X relative depth:** 0.92 in the mother, 0.47 in the father and 0.54 in the male genome individual.
- **Y relative depth:** 0.15 in the mother, against 0.58 and 0.73 in the two males.

The nine embryos have no recorded sex. Four look male: ind1722, ind1895, ind1923 and ind1983, with X 0.45-0.60
and Y 0.70-0.80. Five look female: ind1835, ind1925, ind2023, ind2024 and ind2046, with X 0.90-1.00 and Y
0.17-0.43 at high missingness.

That matches the Reporting Summary's "Four male and five female offspring". The assignment is provisional, from
genotypes only. It is recorded in `attention`, not in `sex.tsv`, because no record gives per-animal sex. It
changes no call.

Chromosome 52 (CM036710.1) is 317 kb with 10 QC SNPs. It is kept in the primary panel as an assigned autosome.

## Kinship calibration (DEC1) and pairs (DEC6)

### Calibration

All 66 pairs were read on the primary panel, filtered setting (`kinship/kinship.html`, `pairs_stats.tsv`). The
documented pedigree was entered in `kinship/known_pairs.tsv` from P1 Supplementary Table 2 and the trio
statement.

| Relationship | Pairs | Filtered KING | IBS0 | Opposite homozygotes |
|---|---|---|---|---|
| Parent-offspring | 20 | 0.2159-0.2553 | 0.0004-0.0039 | 15-173 |
| Full siblings | 45 | 0.1500-0.2712 | 0.0083-0.0207 | 56-583 |
| The two parents | 1 | see below | | |

- **Parent-offspring.** The 18 pairs with the nine embryos and the 2 with the genome individual. Opposite
  homozygotes are higher with the mother than with the father. The father carries the reference haplotype and has
  almost no homozygous ALT calls.
- **Full siblings.** Among the ten offspring. The lowest KING values (0.15-0.18) all involve the three shallowest
  embryos: ind1925, ind2023 and ind2024, with median genotype depth 6-7. Their dp10_gq20 values move the same
  way.

IBS0 separates the two first-degree classes cleanly. Every pair sits in the class its documented role predicts.

No sample shows a whole-row shift beyond these depth effects. The higher F_MISS of the linked-read samples does
not move their KING rows away from the PCR-free parents. PLINK KING is lower for parent-offspring pairs
(0.146-0.208) than for siblings. This is a raw-call artifact of mixing protocols and depths, not a relationship
difference.

### The parents

Filtered KING for the two parents is 0.0508 (IBS0 0.0308), which would read as a weak tie. It is produced by the
cohort heterozygote-fraction site filter.

Where the parents are opposite homozygotes, all ten offspring are heterozygous. Ten of twelve is 0.83, above the
0.75 cut, so those sites are removed. The parents' opposite count falls from 5634 (depth filter only) to 2627
(heterozygote filter only).

Without that filter the parents are unrelated:

- raw KING -0.0357;
- depth-only KING -0.0440;
- genotype-filtered KING -0.0499;
- PLINK -0.036.

Allele frequencies here are effectively the pair's own, so a distant relationship cannot be excluded. Call:
`unrelated or distant`, moderate confidence, no cohort effect. A proposal is filed for this filter behaviour in
single-family cohorts.

### Pairs

The 65 documented pairs are `close relative`, `separate`, high confidence, basis `paper`. Genetics agree with
each. None is a duplicate: the highest KING is 0.2712, and every pair has at least 15 opposite homozygotes on tens
of thousands of joint sites. The separations cost no samples, because no offspring is a candidate.

## DNA quality (DEC5)

**What prompted it.**
- Reviewers accepted `qc:het_f<-0.1` flags on nine of the ten linked-read samples (pipeline F -0.09 to -0.32) and
  `qc:f_miss>0.2` flags on nine of them.
- REV1 flagged every sample "inflated relatedness coefficients?". REV2 flagged every sample "pedigree based
  study". Neither reason is counted.
- Against the PCR-free parents, the kinship tables show for the ten linked-read samples:
  - lower `ab_mid`: 0.37-0.61 against 0.79;
  - higher `ab_mid_def` and `ab_low_tail`: 0.13-0.31 against 0.05-0.07;
  - more private sites: 1359-2888 against 567-749.

The protocol is completely confounded with pedigree role: every linked-read sample is an offspring, and both
PCR-free samples are parents. So a group comparison cannot separate the two. The pedigree gives a stronger test.

**Test** (`investigations/mendelian_check.py`, rerun with `python3 -I
species/hemiscyllium-ocellatum/investigations/mendelian_check.py` and `... --private`). In one breeding pair
every offspring allele must come from a parent. The script uses the primary panel with the standard genotype
filters plus the depth and GATK site filters. It leaves out the heterozygote-fraction filter, for the reason
given above.

- **Mendelian conflicts.** At well-called sites (at least 9 of 12 samples passing filters), conflicts with both
  parents' calls are 0.41% and 0.46% of informative genotypes in the two deepest embryos (ind1722, ind1835). They
  rise to 1.0-2.3% in the others and are highest in the shallow ind2023, ind1925 and ind2024.
- **Where the conflicts are.** Nearly all conflicts are heterozygous calls at sites where both parents are
  confidently homozygous for the same allele. The parents carry no read of the other allele at 98.5% of these
  sites. Most of these calls are private to one offspring: of 9757 such sites, 4707 have a single non-parental
  offspring and 240 have two. Most sit at sites where few other samples pass filters, on average 2-4 of the
  other 9 offspring.
- **What the false heterozygotes look like.** Median minor-allele fraction is 0.22, against 0.40 for true
  heterozygotes at opposite-homozygote parental sites.
- **Private heterozygotes.** Counted as filtered heterozygotes where every other called sample (at least 8)
  is homozygous for one allele. They are 0.09-0.15% of heterozygous calls in the deep embryos and 0.10-0.12% in
  the PCR-free parents. In the shallowest embryos they are 0.5-1.8%.
- **Genotypes true to the pedigree.** Offspring are heterozygous at most sites where the parents are opposite
  homozygotes. The remainder are mostly calls removed by filters, with a small dropout share in the shallow three.
  The independent reviewer found 86-97% heterozygous with median balance 0.50, and single-heterozygote classes
  segregating near 0.5.

**Alternatives.**
- **DNA damage.** Not supported. Skewed heterozygotes are not transition-enriched (skewed Ti/Tv 0.94-1.25 against
  1.23-1.28 in the parents), and private calls are transversion-rich (private Ti/Tv 0.31-0.55). The tissue was
  fresh-frozen embryos.
- **Mixed DNA or contamination.** Unlikely:
  - a contaminant from within the family would add no non-parental alleles;
  - an outside conspecific would give population-like Ti/Tv and shared variants, not scattered transversions;
  - the same profile appears in the genome individual, whose library was made by the VGP, not Uppsala.
- **Mapping or paralogy.** Not supported. The parents are clean at the same sites.
- **Pedigree structure.** This explains much of the negative pipeline F. With allele frequencies from one family,
  F1 offspring are expected to be heterozygous above HWE, and every offspring is heterozygous at the roughly
  5,500 opposite-homozygote parental sites. It does not explain the non-parental heterozygotes.
- **Linked-read library plus depth.** Left standing. Molecule-level amplification in gel beads gives
  overdispersed allele balance and errors that recur within a molecule, and low depth lets them through filters.
  The two deep embryos are as clean as the PCR-free parents.

**Call.** All ten pass. Each carries `DNA quality note: linked-read calls include excess low-allele-fraction
heterozygotes absent from both parents (x% of genotypes at well-called sites conflict with the parents)`, with
its own figure. The genotypes true to the pedigree are ordinary, and the artifact is mostly removed by routine
call-rate and allele-balance filters.

A concern would need a credible risk that further work could change. Here the cause and size are already
measured, and no sample's usable calls are in doubt. A failure would need genotypes clearly unsuitable for
ordinary work. Kinship and pedigree tests show they are not.

The independent reviewer noted that a stricter reader might call concern for the three shallowest embryos,
ind1925, ind2023 and ind2024, at about 2% conflicts. I kept a note: their conflicts are of the same kind, and
their true genotypes still segregate correctly.

Regional check: not required, since no concern or failure rests on genetic evidence. The independent reviewer
found the false-heterozygote rate even across 49 chromosomes (0.20-0.23 of hom-ref-parent sites), so no single
region drives it.

## Default cohort (DEC7)

There are two candidates by type, the wild parents, and neither enters the cohort. P1 built the trio assembly
from the isolated pair and one of their progeny, and GCA_020745735.1 was built from SAMN22550098. Genetics
confirm the parent-offspring links. The father has almost no homozygous ALT calls (0.0015, as in the genome
individual, against 0.1268 in the mother), as expected for the parent who transmitted the reference haplotype.
So both are `genome sample (trio parent)` and are never candidates (POLICY 38).

The ten offspring are captive. Final count: 12 sequenced, 12 pass QC, 2 passing wild, 0 candidates, 0 selected.
This is a completed empty set, not a pending one.

## Populations (DEC10)

No population is assigned. The cohort is two founders and their offspring. One family cannot show population
structure, and the supplier's collection area is a place, not a demonstrated population.

## Figures

- **Relatedness:** the pedigree.
- **QC:** the protocol difference in missingness.
- **Heterozygosity, with PLINK F:** why the offspring's F is negative.

No map, because no coordinates are supported. No PCA: under SPEC 11.1 the fit would keep at most the two
unlinked parents, and one family gives no population structure.

## Independent review

A Fable reviewer was given the evidence and the rules before my answers, and read the files only. It agreed on
every consequential call:

- the parents are `wild` (paper, high confidence) and `genome sample (trio parent)`;
- the nine embryos and SAMN22550098 are `captive`, with the cross flag, `research colony` and
  `parents wild-caught`;
- SAMN22550098 is demonstrably an offspring of the pair, independently checked from segregation classes;
- all ten offspring are `WGS: 10x`. The genome individual's evidence is high confidence. For the embryos it rated
  medium-high, because nothing ties each run to a preparation;
- the parents are `WGS`;
- all ten linked-read samples pass with a `DNA quality note:`, not a concern or failure.

Differences:
1. **Place wording.** It suggested "Great Barrier Reef waters off Cairns". I kept `Australia: Queensland` with
   the area in the note (see Provenance).
2. **Shallow embryos.** It flagged that a stricter reader could call concern for the three shallowest embryos. I
   kept the note (see DNA quality).

Its numbers on false heterozygotes came from its own tabulation at confident hom-ref parental sites. They are
16-27% of raw offspring calls at those sites, with minor-allele fraction mostly below 0.3, Ti/Tv 0.47, and an even
spread across chromosomes. They agree with mine.

## Sign-off

- **Date and reviewer:** 2026-12-22, v2-b82. Baseline commit `d429668`.
- **Sources checked:**
  - P1, full text, Supplementary Information, Reporting Summary and Peer Review File.
  - ENA run reports and experiment XML for both projects [D1] [D2].
  - NCBI BioProject records [D4] and the assembly sequence report [D3].
  - Europe PMC searches listed in `bioprojects.tsv`.
  - Two follow-up papers on the Monash colony, which add nothing on origin.
- **Remaining gaps:**
  - No per-run protocol for the embryo libraries; the paper covers them.
  - ind1925's deposited data are less than the paper reports.
  - The parents' exact capture sites are unknown.
  - The bioRxiv staging atlas (10.64898/2026.04.27.721166) was not read.
  - No paper was missing.
- **Independent check:** Fable review recorded above. No outstanding review need.
- **Counts:** 12 sequenced, 12 QC pass, 2 passing wild, 0 candidates, 0 selected.
- **Open decisions:** none.
- **Validation:** `python3 src/validate.py hemiscyllium-ocellatum` gives 0 errors and 0 warnings.
- **Report:** `report.html` and `papers.md` were rebuilt and inspected.
  - Headline: 0 usable of 12 sequenced. The funnel reads 12 individual WGS, 12 pass QC, 2 wild, 0 eligible
    (both withheld as trio parents), 0 selected.
  - Collections: three groups under P1.
  - Decisions: 10 settled agent decisions, 0 open.
  - Figures: relatedness, qc and heterozygosity render with their captions.
  - Reanalysis checks: grouped by clause.
  - Source links: both BioProjects point to P1.
- **Material warnings:** none from validation. For users: the ten linked-read samples carry DNA quality notes.
  The default cohort is empty by design, not because of failures.
- **Proposals:** two, in `proposals.md`:
  - how the het-fraction site filter behaves in single-family cohorts;
  - a Mendelian check for pedigrees.
