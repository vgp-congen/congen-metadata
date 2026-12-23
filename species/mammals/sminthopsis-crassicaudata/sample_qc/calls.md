# Calls: Sminthopsis crassicaudata (fat-tailed dunnart)

Fresh review under SPEC 0.2, 2026-12-22, v2-b81. Decisions are logged in `decisions.tsv`; reading notes and quotes
are in `papers_notes.md`.

## Summary

The sheet has 13 BioSamples from two research colonies. Twelve (PRJEB102787, Angeloni et al. 2026, P1) are enzymatic
methyl-seq (EM-seq) libraries from the Macquarie University breeding colony: two adult female livers, eight pools of
staged embryos and two sperm samples. They fail as `non-WGS: methylation`, the eight embryo samples also as pools.
The thirteenth, SAMN26430055 ("Scras1", PRJNA812859, Feigin et al. 2022, P2), is an ordinary whole-genome library of a
University of Melbourne colony animal. It passes QC but is captive. No sample is wild or possibly wild, so the default
cohort is empty (DEC10): sequenced 13, QC pass 1, passing wild 0, candidates 0, selected 0.

## Source papers (DEC11, DEC12)

Both links are `data_availability`. P1's data statement names ArrayExpress E-MTAB-16076; the BioStudies record links
ENA study ERP184181, which is PRJEB102787's study accession for all 48 runs (D1, D2), and each sheet sample matches one
row of P1 Supplementary Data 2 exactly by read pairs (table in `papers_notes.md`). P2's statement names PRJNA812859
directly and its acknowledgements say the authors collected and sequenced the dunnart samples. P3 (Ibeh et al. 2024)
reuses the PRJNA812859 reads. No paper describes the mapped assembly GCA_048593235.1 or its animal (SCR6).

## Data type: EM-seq libraries (DEC2)

Question: are the 12 PRJEB102787 samples whole-genome shotgun? Evidence: P1 Methods "EM-seq library preparation"
("Whole-genome methylation libraries were generated using NEBNext Enzymatic Methyl-seq ... TET2 oxidation of 5mC and
5hmC, APOBEC deamination of unmodified cytosine to uracil"); the ENA library construction protocol of the runs is the
same text (D1); library names and titles begin "Enzymatic methyl-seq"; SRA strategy OTHER. Every sample matches a P1
row by read pairs, so the description applies to these runs. In EM-seq reads unmethylated cytosines read as thymine,
so ordinary genotype calls are systematically distorted. Call: `non-WGS: methylation`, `data_basis = paper`, high
confidence. The pipeline genotyped them alongside the one WGS animal; that joint call set explains the pipeline's F
of 0.946 for SAMN26430055 (below). The 12 are excluded from kinship (`kinship/excluded.tsv`).

## Pool-seq (DEC3, DEC4)

- **Embryo samples SAMEA120519483-SAMEA120519490: yes.** P1: "our embryonic EM-seq data was generated from pooled
  embryos of undetermined sex" (Results, Paternal X section) and the Reporting Summary says the same; each record is
  titled "E<n> pooled embryos, biological replicate <r>". Embryos from mated females are distinct genomes. Embryos per
  pool and whether a pool is one litter are not stated anywhere.
- **Sperm SAMEA120519491, SAMEA120519492: no, uncertain.** Sperm came from "the cauda epididymis ... dissected from
  adult male testes after culling"; nothing says how many males contributed. SPEC 6.2 uses `no` when pooling remains
  uncertain; one male's sperm carry one diploid genome. No consequence: both fail as non-WGS.
- **Liver SAMEA120519481, SAMEA120519482: no.** "Liver EM-seq data from adult female" (Reporting Summary); records
  sex female.

## Sample type (DEC5, DEC6)

- **Macquarie colony (all 12 PRJEB102787 samples): `captive`, basis paper, note `research colony`.** P1: "a
  long-term breeding colony of fat-tailed dunnarts at Macquarie University" and "the inbred nature of the dunnart
  colony". Embryos come from timed matings of paired colony females, a captive mating. The adults (liver, sperm) are
  members of a long-term closed colony; no source mentions wild intake, so POLICY 49 gives plain `captive`. "Wild-type"
  in the records and Reporting Summary means unmodified genotype, not wild birth.
- **SAMN26430055: `captive`, basis record, note `research colony`.** The record's isolate, ecotype and cultivar are
  "research colony", collected 2016 by the University of Melbourne, with a husbandry guideline as growth conditions.
  P4 describes the University's breeding colony ("Animals are bred using the Poiley outbreeding system"). No source
  gives the colony's founding or any wild intake. Alternative considered: a wild-caught animal held in the colony,
  which would make it `captive (possible)` (or wild if documented). Nothing points that way, so an animal of an
  established breeding colony is `captive` (POLICY 49). A source showing wild intake around 2016 would change this.

## Identity: is SAMN26430055 the genome animal? (DEC7)

Reviewer REV1 failed SAMN26430055 with "This is illumina data from the single reference individual." The mapped
assembly GCA_048593235.1 was built from BioSample SAMN47327922 (mSmiCra1F, isolate SCR6, fibroblast, female, provider
A. Pask, University of Melbourne). Records: SAMN26430055 (Scras1, 2016) has no animal ID, sex, tissue or
`derived from`; neither record mentions the other; they share only the Melbourne colony (D4). No paper describes SCR6.

Prediction if they were one animal: almost no homozygous-ALT calls, because the animal would be mapped to its own
haplotype (POLICY 38, 46). Test: filtered hom-ALT / filtered heterozygote calls on the primary panel,
calibrated against the reference animal of every other species with current kinship statistics
(`investigations/homalt_calibration.py`, run 2026-12-22 from the repo root).

| | filtered het | filtered hom-ALT | ratio |
|---|---|---|---|
| SAMN26430055 | 1,628 | 595 | 0.3655 |
| Genome animals, 18 other species | | | min 0.0000, median 0.0014, max 0.0102 |
| Other animals, species medians (same 18) | | | 0.47 to 41.5 |

Per chromosome (`kinship/chromosome_stats.tsv`) the hom-ALT rate is 0.0051-0.0093 of filtered calls on all six
autosomes and 0.0057 on X, so the excess is genome-wide, at a median genotype depth of 39x with ordinary allele
balance (`ab_mid` 0.889). Alternatives: consensus errors in the assembly (would have to be far worse than any of 18
assemblies; low weight); ascertainment by EM-seq artefacts (adds sites where this sample is homozygous REF but cannot
create ALT/ALT calls in a 39x WGS sample; heterozygote Ti/Tv is an ordinary 2.86; low weight); a different colony
animal, possibly related to SCR6 (fits; the ratio is below every other species' median, but the comparison is across
species and ascertainment, so relatedness is not claimed). X heterozygosity matches the autosomes, as for a female
like SCR6; that is compatible with identity but not diagnostic. Call: not shown to be the genome animal, and the
genotypes contradict identity; no `genome sample` note. REV1's remark may describe an earlier Pask-lab assembly that
used these reads (P3), not the mapped one. REV1's reason names no QC problem and is not counted (SPEC 6.4); the
outcome does not change the counts because the animal is captive. High confidence.

## DNA quality of SAMN26430055 (DEC8)

It passes all three criteria (depth 49.5x, F_MISS 0.007; REV1's fail names no QC problem). It is the only member of
the kinship cohort, so no peer comparison or filtered F is possible (`filtered_F` -1.0 reflects one-sample allele
frequencies). Pipeline F is 0.946: the joint VCF's allele frequencies come mostly from 12 EM-seq libraries, and at
92,947 of 95,170 filtered calls this animal is homozygous REF, so a high F is expected whatever its DNA. Within-sample
diagnostics look ordinary: 1,628 filtered heterozygotes with `ab_mid` 0.889 and tails of 1.0% and 0.9% below 20% and
above 80% ALT; 2 of 93,702 homozygotes with mixed reads; 66 of 93,105 REF homozygotes with any ALT read; heterozygote
Ti/Tv 2.86; mapping 98.7%, proper pairs 94.5%. Call: pass, with the note `DNA quality note: pipeline F (0.946) reflects
a joint call set dominated by EM-seq libraries, and this sample's own allele balance and homozygote calls look
ordinary` so a user seeing that F knows it was examined. The damage screen has no peers; the substitution spectrum
(skewed-het Ti fraction 0.72, no private heterozygotes in a one-sample cohort) gives no sign of damage but has no
power. No regional check was needed (no concern or failure proposed).

## Kinship (DEC1, DEC9)

Panel: autosomal, chromosomes 1-6 (CM109181.1-CM109186.1) primary; X (CM109187.1) sex-linked; the assembly has no Y,
mitochondrion or unplaced sequence (D5). Only SAMN26430055 is in the diagnostic cohort, so there are no pairs, no
calibration and no comparison groups. SAMN26430055 gets `flag: insufficient kinship information` (zero scorable
partners, SPEC 7.2). Possible relatedness among the EM-seq samples (P1: adult tissues came "either from the same
pregnant females or during tissue collections for other projects", so a liver donor may be a mother of pooled
embryos) cannot be tested and has no consequence, since all 12 fail. `pairs.tsv` is empty.

## Reviewer calls

REV1 flagged all 12 EM-seq samples: "This is one bioproject where approximately half the samples have greater than 50%
missingness". It names genotype missingness, so the parser counts it as a missingness flag on each sample; that is
the comment's plain reading and is not corrected. REV2's accepted tool proposals (qc:f_miss>0.2 flag on all 12;
qc:f_miss>0.5 fail on SAMEA120519488, SAMEA120519489, SAMEA120519490, SAMEA120519492) add a counted fail on those four,
which also exceed 0.50 missingness (criterion 1). The other EM-seq samples have two counted flags and no fail, so
criterion 3 is not met for them. All 12 fail on data type regardless.

## Provenance (DEC13)

Both groups are colony animals and only the holding colonies are known; no source documents either colony's wild
founders. All provenance fields are empty. SAMN26430055's record coordinates (37.7983 S 144.9610 E, inner Melbourne)
and country mark the University of Melbourne colony and are kept out of provenance (noted in `attention`).

## Default cohort and figures (DEC10)

No sample is `wild` or `wild (possible)`; `unrelated.tsv` lists no candidates. Populations are not assigned (two
captive colonies, one WGS animal). Figures: only `qc` (depth against missingness, coloured by group). `map` has no
coordinates, and `pca` and `relatedness` need at least three fitted samples or one pair, which one WGS animal cannot
give, so PCA was not run.

## Independent review

A separate reviewer (Fable) was given the rules (SPEC 6.1-6.3, 6.6, 7.5; POLICY 19, 31, 38, 49; AGENTS pool-seq and
judgement guidance), the source files and the hom-ALT calibration numbers, without my answers. Its reading matched on
every question: `non-WGS: methylation` for the 12 (confident); embryo pools yes (fairly sure; pool size unstated),
sperm no with uncertainty, liver no; Macquarie samples `captive` (paper), SAMN26430055 `captive` (record), with wild
intake around 2016 as the thing that would change it; SAMN26430055 not shown to be the reference animal and the
genome-wide hom-ALT excess arguing against it (it weighed assembly error and EM-seq ascertainment low and a related
colony animal highest); no wild individual for the default cohort. It noted P3's 447.5 Gb of Illumina reads does not
match this run's 229 Gb; PRJNA812859 holds a second run of identical size (SRR18319995), which may account for it, but
this was not resolved and affects no call. No disagreements.

## Sign-off

- Date 2026-12-22; reviewer v2-b81; baseline commit `d429668`.
- Sources checked: P1 (full text, Supplementary Data 2, Reporting Summary, Peer Review file), P2 (full text and
  supplementary tables), P3, P4, Scicluna et al. 2025; ENA run reports and experiment XMLs for both BioProjects (D1,
  D3); ArrayExpress E-MTAB-16076 (D2); NCBI BioSample, BioProject and assembly records (D4, D5); Europe PMC searches
  listed in `bioprojects.tsv`.
- Remaining gaps: embryos per pool and males per sperm replicate are unstated; no source describes the SCR6 reference
  animal or either colony's founders; the sheet omits public run ERR15843760 (SAMEA120519492) and run SRR18319995
  (SAMN26430055). None changes a call.
- Independent check: Fable review of data type, pooling, sample type and identity (above); no outstanding review need.
- Counts: sequenced 13, QC pass 1, passing wild 0, candidates 0, selected 0.
- Open decisions: none.
- Validation: 0 errors, 0 warnings (`python3 src/validate.py sminthopsis-crassicaudata`).
- Report: `report.html` and `papers.md` rebuilt and inspected (counts 13 → 1 individual WGS → 1 pass → 0 wild → 0 selected; QC failure groups, flags, decisions, the qc figure and source short citations checked).
