# Calls: Zosterops lateralis (silvereye)

Fresh review under SPEC 0.2 by v2-b86, 2026-12-22. Twelve wild-caught birds from four Australian mainland states,
all from one study (P1, Estandía et al. 2025, BioProject PRJNA1264480). No reviewer made a call (`reviews.json` has
two reviewers with empty `calls` and `proposals`).

## Sources and data (DEC4, DEC3)

P1's data statement names PRJNA1264480, and its Table S1 lists all 12 sheet birds by the same names as the BioSample
`sample name`, with dates that match the BioSample isolate codes (papers_notes.md). Link `data_availability`.

Each bird has one BioSample and one sheet run, with its own dual index, so these are individual libraries, not pools.
P1 Methods 2.2 describe whole genome sequencing on NovaSeq 6000 with 150 bp paired reads. The SRA strategy agrees
(WGS/RANDOM). `pool_seq = no` and `data_type = WGS` for all 12, basis paper.

One discrepancy does not affect any call. Methods 2.2 says DNA went to Novogene UK for ~5X sequencing. Table S1 labels
these 12 birds `seq_plat` Ramaciotti and points to downsampled BAMs. Their runs are about 2.5 times larger than the
project's other runs (12.7-16.1 Gb) and give 10-13x mean depth here. The paper evidently sequenced this mainland set
separately, deeper, and downsampled it for its own analyses. Methods do not say so.

## Sample type (DEC2)

**Question.** Where were the birds born?

**Evidence.** P1 Methods 2.1: "Birds were caught in the wild using mist nets or hand‐operated traps and released at the
site of capture following processing", with a blood sample taken from the wing vein. All 12 BioSamples give tissue
Blood. Table S1 places each bird at a field locality with a capture date (none for the two WA birds).

**Alternatives.** No source mentions captivity, translocation or purchase. Nothing makes another origin plausible.

**Call.** `wild`, `type_basis = paper`, all 12. High confidence.

## Western Australian localities: SAMN48554613 (SE525), SAMN48554614 (SE526) (DEC5)

**Question.** Both BioSamples give `geo loc name` "Australia: Perth" and collection date "not applicable". P1 Table S1
gives each bird its own coordinates: SE525 at -34.077075, 118.354748 and SE526 at -34.420074, 116.131226. These points
are about 330 km and 275 km from Perth, and about 208 km from each other.

**Evidence for the table.** It is the generating study's per-bird sample table, matched by name. It gives a distinct
point for each of its three WA birds: SE527, not on our sheet, is at a third place, -33.34, 120.00. P1 says birds were
released where caught, so a table point is a capture site. The two accounts agree on Western Australia.

**Evidence for the record.** "Perth" is the only place the BioSample gives. But one city label cannot be the literal
capture site of two birds caught 208 km apart. This submission labels its other birds by state or capital city
(Queensland, Victoria, Adelaide). The Adelaide label does fit the Adelaide point.

**Call.** Place `Australia: Western Australia` with the Table S1 coordinates, `location_basis = judgement`. Both
accounts go in `location_notes` and the conflict goes in `attention`. The sources do not say what "Perth" refers to,
so I do not guess. Moderate-high confidence. If the table points were wrong, only the state would survive. Nothing
depends on this for QC or the cohort.

## DP196, SAMN48554562: recorded at Adelaide, genetically eastern (DEC6, superseded by DEC12)

**Observation.** DP196 shares one capture point and day (5 January 2006) with DP186 and DP190, near DP172. Its record
and Table S1 both say South Australia, subspecies pinarochrous. Genetically, though, it behaves like the eastern birds:

- **Filtered KING.** With the six Queensland and Victoria birds it is -0.014 to -0.055. With its three Adelaide
  site-mates it is -0.110 to -0.144, and with the WA birds -0.25 and -0.27. Its highest-KING partner is Victorian DP140.
  The three other Adelaide birds are each other's closest partners (-0.004 to -0.020).
- **Filtered F.** It is -0.079, like the eastern birds (-0.159 to -0.056). The other Adelaide birds are 0.111 to 0.146.
  `het_ratio` against its state group is 1.23.
- **PCA.** It sits with the eastern birds on pipeline PC1 (0.015, against -0.22 to -0.25 for its site-mates) and on
  report PC1 (0.117 against -0.26 to -0.30).
- **P1 Table S3.** Its leave-one-out assignment test sends one of its four South Australia birds to New South Wales and
  three to Western Australia. The table gives counts only. That DP196 is the one bird sent east is our inference. It is
  the only SA bird whose genetics are eastern, and P1's four SA birds are exactly our four.

**Prediction and check.** If DNA quality or one genomic region explained the pattern, DP196 would show abnormal
allele balance or a local effect. Its ab_shift (0.0080), hom_mixed, Ti/Tv (2.14) and private-site balance are ordinary.
Its whole-panel results match its primary-panel results. The eastern signal is spread across the genome-wide panel.

**What cannot be settled.** It could be an eastern-type bird caught at Adelaide, or a label exchange before
sequencing. The records give no basis to choose, and no second record exists for the specimen. Genetics alone cannot
move a collection site (POLICY 9).

**Call.** Keep the recorded Adelaide provenance (`location_basis = paper`; record and table agree). Add the note
`flag: groups genetically with eastern Australian birds (Queensland, Victoria), not with its Adelaide site-mates, cause
unresolved`. Mark the inferred match to the Table S3 bird in `attention`. Assign DP196 to the Eastern Australia
population, a genetic assignment explained in populations.tsv. QC, sample type and cohort eligibility are unchanged.
The flag is not an exclusion. It is wild, and its genome is that of an ordinary eastern bird.

Only the original lab could resolve the cause, for example by checking the DP196 tube and field sheets against DP186
and DP190.

## Kinship panel and sex chromosomes (DEC9)

The assembly is GCA_965231275.1 (bZosLat1.hap1.1), built from a female (reference BioSample SAMEA112953925, not on
the sheet). It has chromosomes 1-39, Z (86.7 Mb), W (32.3 Mb) and MT. In white-eyes, part of ancestral chromosome 4A
is translocated onto the sex chromosomes (P1 Methods 2.3, citing Leroy et al. 2021). The large Z and W are taken to
carry that neo-sex segment.

- **Primary:** chromosomes 1-39 plus the unlocalized scaffolds of chromosomes 6 and 35 (CBDDMP010000001.1,
  CBDDMP010000002.1), 93,040 SNPs before filters.
- **Sex-linked:** Z and W. **Organellar:** MT.

The autosomal label is provisional. No chromosome map naming the 4A segment was read.

No sexes are recorded. The cohort's genotypes still show Z and W behaving as sex chromosomes:

| Birds | Z relative depth | Z het rate | W calls | W depth | Reading |
|---|---|---|---|---|---|
| DP190, SE525, SE526 | 0.5 | 0.014-0.019 | 597-605 of 669 | 5-7 | hemizygous for Z, carry W: likely female |
| The other nine | 1.0-1.09 | 0.15-0.23 | 253-283 | 2 (mismapped reads) | diploid Z: likely male |

No numbered chromosome shows a matching sex pattern. This supports the panel. These sexes are provisional, not
written to `sex.tsv`, and used for no decision.

## DNA quality (DEC8; SE526 DEC7, superseded by DEC13)

All 12 pass the fixed criteria: F_MISS 0.042-0.076, mean depth 9.9-12.7x, mapping 99.6-99.8%. No reviewer calls
exist. I reviewed the full screen for every bird.

**Allele balance.** ab_shift is 0.005-0.016, ab_mid 0.70-0.74, and the low and high tails are at most 0.023.

**Homozygotes.** hom_mixed is at most 0.0008 and err_hom at most 0.00024.

**Damage screen.** Ti/Tv is 2.11-2.22 for all heterozygotes and 2.03-2.20 for skewed ones. The C>T skew fraction is
0.28-0.31 for every bird, with no C>T excess among private or skewed calls.

**Transversions.** Transversion-only heterozygosity changes by at most 0.003, and the transversion-only KING medians
track the filtered ones.

**Comparison groups.** Groups are the four recorded states (`comparison_groups.tsv`). Within them no bird stands out
on ab_shift, hom_mixed or het_ratio. The exception is DP196's het_ratio (1.23), explained above by ancestry.

**Elevated F in the Adelaide and WA birds.** Filtered F is 0.11-0.15 at Adelaide and 0.26-0.28 in WA. This is
population structure, not DNA quality. F is measured against cohort allele frequencies dominated by eastern birds. It
is stable across depth settings (SE525: raw 0.273, filtered 0.280, DP10 0.275). These birds' depth is ordinary
(11.7-12.7x) and their allele balance is normal. P1 also reports these populations as a separate cluster.

**SE526 (SAMN48554614).** Its depth is uneven by chromosome class, the reverse of the other birds:

| | Chromosomes 1-6 | Chromosomes 23-39 |
|---|---|---|
| SE526 relative depth | about 0.8 | 1.55 |
| SE526 median genotype depth | 6 | 12 |
| Other 11 birds, relative depth | about 1.0 | 0.6-0.8 |

As a result only 41,931 genotypes pass filters, against 61,377-75,684 in the others. DP129 has similar mean depth and
has 61,377. On macrochromosomes only 35% of panel sites pass filters, against 84% for SE525. Unfiltered calls
under-call heterozygotes: raw F is 0.352 and pipeline F 0.406, against SE525's 0.273 and 0.337. Its pipeline KING row
is correspondingly more negative.

After depth filtering SE526 matches SE525: filtered F 0.257 against 0.280, DP10 0.253 against 0.275, a parallel KING
row, ab_shift 0.0136 against 0.0134, and ordinary hom_mixed and C>T fraction. The effect is genome-wide by chromosome
class, not regional, and looks like a library coverage bias.

**Call for SE526.** Pass with a `DNA quality note:`. A concern would need a credible risk that further investigation
could change use. Here the cause of the reduced data is visible (coverage), and filtered genotypes are ordinary.
Users of unfiltered genotypes should know heterozygotes are under-called on macrochromosomes, which is what the note
says. Moderate confidence. Fable read it the same way and named concern as the adjacent outcome.

## Kinship calibration (DEC1)

The figure and tables are in `kinship/kinship.html` and `kinship/pairs_stats.tsv`: 66 pairs, 29,355-66,101 joint
filtered sites.

| Comparison | Filtered KING |
|---|---|
| Queensland pairs | -0.073 to -0.020 |
| Victoria pairs | -0.024 to -0.006 |
| Adelaide trio pairs | -0.020 to -0.004 |
| WA pair | -0.011 |
| DP196 with eastern birds | -0.055 to -0.014 |
| East with Adelaide trio | -0.25 to -0.11 |
| East with WA | -0.41 to -0.25 |

The maximum over all 66 pairs is -0.0036 (DP186-DP190). IBS0 is never near zero: the minimum is 0.023 (WA pair),
0.027 in the Adelaide trio and 0.033-0.041 in the east. k0 within groups is 0.70-1.28, against near 0 expected for
parent-offspring and about 0.25 for full siblings. DP6 and DP10 settings and the whole panel agree; the whole-panel
maximum is -0.0043.

No bird's row is shifted beyond what its population explains. SE526's pipeline KING row is shifted by its
under-called heterozygotes, but its filtered row is ordinary.

**Results.** All nine leads, the highest KING and lowest IBS0 per bird, are `unrelated or distant` with
`cohort_effect none`. DP186 and DP190 were caught the same day at the same point, and are genetically no closer than
other Adelaide pairs. The WA pair has moderate confidence: there is no within-population comparison pair, and SE526 is
the shallowest bird. Its IBS0 (0.023) and k0 (0.70) are the lowest values, but its KING (-0.011) is far from any
relative class. Fable agreed.

## Default cohort (DEC11)

**Exclusions.** None apply. All 12 are wild and pass QC. None has a DNA quality concern, an ancestry flag or a
`separate` link. The genome individual and its parents are not on the sheet. No bird has filtered F ≥ 0.90; the
maximum is 0.28.

**Result.** `unrelated.tsv` selects all 12 with no `selection.tsv`. That covers both populations: Eastern Australia 7,
South and Western Australia 5.

**Limitations.** WA has only two birds. DP196 is flagged but eligible. Users grouping by locality should read its
flag.

## Populations (DEC10)

**East versus south and west.** P1 reports South and Western Australia clustering together, and eastern sites
(Queensland, New South Wales, Victoria) overlapping. Its assignment test exchanges SA and WA birds both ways, and mixes
the eastern states.

**FST here.** Hudson FST on the primary panel (`investigations/fst_groups.py`; DP196 kept out of the groups):

| Comparison | FST |
|---|---|
| Queensland-Victoria | 0.011 |
| Adelaide-WA | 0.031 |
| Victoria-Adelaide | 0.048 |
| East-Adelaide | 0.060 |
| East-(Adelaide + WA) | 0.072 |
| East-WA | 0.115 |

The southern-western birds also have lower heterozygosity.

**Call.** Two populations. **Eastern Australia:** 3 Queensland, 3 Victoria and DP196. **South and Western
Australia:** 3 Adelaide and 2 WA. Moderate confidence.

**Alternatives.** One mainland population would follow P1's headline of low mainland structure and gene flow. With
only 12 birds the boundary may be a broad cline, and the evidence text says so. A three-way split (Adelaide apart from
WA) has weaker support: FST is 0.031, n is 2 and P1 cannot separate them. Fable reached the same two groups,
independently.

I also tried a leave-one-out likelihood assignment while drafting the script. I dropped it as uninformative: groups of
2-3 birds gave biased frequencies, and Victoria birds "assigned" to Adelaide. Removed from the committed script.

## Independent review (Fable)

A Fable reviewer read the inputs, the paper and supplement, and the kinship, PCA and FST outputs, but not my tables. It
was given the rules first and six questions. Its readings:

1. **Sample type.** `wild` by paper for all 12, match sound, high confidence. Agrees.
2. **Kinship.** No first-degree or weaker relative, high confidence. Agrees.
3. **DNA quality.** All pass. SE526 passes with a `DNA quality note:` (moderate), concern adjacent. Elevated Adelaide
   and WA F is structure, not quality. Agrees. I adopted its point that the note should say unfiltered calls
   under-call heterozygotes (DEC13 supersedes DEC7).
4. **DP196.** Keep the recorded provenance, flag the genetic grouping with cause unresolved, assign to the eastern
   population. Agrees. I adopted its suggestion to make the note a `flag:` rather than a plain note (DEC12 supersedes DEC6).
5. **WA locations.** Table S1 coordinates, place Western Australia, conflict in notes and attention. **Disagreement on
   basis:** Fable proposed `paper`; I kept `judgement`. Using the table coordinates rests on my reading that the
   record's "Perth" is not a capture locality, and the spec reserves `paper` for a supported match without an inference
   between conflicting accounts. The fields are otherwise identical.
6. **Populations.** Two (east; south and west), moderate confidence. Agrees.

## Sign-off

- **Date and reviewer:** 2026-12-22, v2-b86. Baseline commit `d429668`.
- **Sources checked:**
  - P1, full text and Table S1-S4 supplement workbook. Figure S1 PDF archived but not read: it covers banding
    records, which no decision needs.
  - P2, data statement only. Rejected as a source.
  - D1: ENA run report and project XML, NCBI BioProject XML.
  - D2: NCBI Datasets reports for the assembly.
  - Europe PMC searches (bioprojects.tsv `searched`).
- **Gaps:**
  - The Dryad dataset (VCF/BEAGLE only) could not be listed through its API. It is not needed for any decision.
  - The sources do not explain DP196's genetics or the Perth label.
  - No chromosome map of the 4A neo-sex segment was read.
  - No paper is missing.
- **Independent check:** Fable review above. One disagreement, on the location basis for SE525/SE526, recorded.
- **Counts:** sequenced 12; QC pass 12; passing wild 12; candidates 12; selected 12.
- **Open decisions:** none.
- **Validation and report:** validation finished with 0 errors and 0 warnings. I inspected the generated report.
