# Judgement calls: Monodon monoceros (narwhal)

Fresh review under SPEC 0.2 by v2-b32, 2026-12-21, baseline `d429668`. Decisions are in `decisions.tsv` (DEC1-DEC14);
reading notes with quotations are in `papers_notes.md`. Sixty-five samples from five BioProjects: 60 Inuit-harvested
narwhals from the eastern Canadian Arctic (de Greef et al., PRJNA1026538) and five single-animal genome projects.

## Sources

**PRJNA1026538: published article not obtained, preprint read (DEC10).** The source paper is P1 (de Greef et al. 2024,
Global Change Biology). Wiley served a bot check and the article is not in PMC, so it is listed as not obtained. The
bioRxiv preprint P2 is by the same eight authors with the same design, and its data statement names PRJNA1026538. All
60 sheet sample names are rows of its Table S2, so `link = data_availability` rests on P2. Every sample-level fact
taken from the paper (harvest by Inuit hunters, communities, sexes, removals) is from P2. A published version could
differ in Table S2. Nothing here depends on a detail that is likely to change.

**PRJNA399349 / SAMN07678023: `sample_match` to Zoonomia P6 (DEC11).** No data statement names the project or run.
The match rests on four independent details:

- P6 Supplementary Table 1 lists this BioSample accession.
- The provider is the same (Ocean Genome Legacy, Dan Distel).
- The library is a Broad DISCOVAR library, ~450 bp inserts with 2x250 bp reads on a HiSeq 2500, the protocol P6
  describes.
- The yield (320 million reads) is within P6's range.

The run was released in 2021, after the paper. That fits later deposition of the raw reads. Confidence high.

**PRJNA520934: no source paper (DEC12).** The linked paper P5 (Damas et al. 2022) describes this specimen's PacBio and
Omni-C data and uses "previously generated Hi-C data". It does not report generating the 2019 Chicago and Hi-C runs on
the sheet. The white narwhal run (2022) is not mentioned in any paper found. Both rows are `none found`. P4 reused the
narwhal Hi-C data and is listed as reuse.

**PRJNA508363 (P3) and PRJNA925093 (P4)** have direct data statements and exact sample-table matches (see
`bioprojects.tsv`).

## Sample types

All 65 are `wild`.

- **The 60 de Greef samples** are `wild` by paper: P2 Methods says they were taken in Inuit subsistence hunts.
- **SAMN33394077** (S_20_00708) is `wild` by paper: P4 says it was harvested by Nunavut or Nunavik communities.
- **SAMN10519625** is `wild` by paper: P3 says it was sampled in Uummannaq, West Greenland, in 1993.
- **SAMN10872456**, the genome individual, is `wild` by paper: P5 says it was collected at Milne Inlet.
- **SAMN07678023, the Zoonomia narwhal (DEC7): `wild`, basis paper.** Zoonomia's per-genome table (MOESM3) gives the
  narwhal's birth population as wild. The figure legend defines that column as wild versus captive birth
  population.
  - That row carries no accession, and Zoonomia has two narwhals. The species label matches this sample's row in
    Supplementary Table 1, and both narwhals came from the same provider.
  - No captive narwhal population exists that could supply another origin. A biobank provider alone would have
    given `unknown` (POLICY 54); here the paper supplies the origin.
  - The alternative, `wild (possible)`, would rest only on a hypothetical captive birth.
  - No locality is recorded. Zoonomia's figure legend about a hunt near Pond Inlet is kept in `location_notes`, not
    used as provenance.
- **SAMN29855413, the white narwhal (DEC8): `wild`, basis record.** No paper was found. The record places it at
  Naujaat, at a point at sea.
  - Its field ID ARRB-XX-2065 follows the Repulse Bay harvest numbering of the DFO samples in P2 (ARRB_xx_1421,
    ARRB_xx_1457). That is supporting context, not a link to P2.
  - The record never says "harvested", so `wild (possible)` was considered. No captive-born origin is plausible for
    a narwhal, so `wild` stands.

## Data types (DEC4, DEC5)

**SAMN10872456** (genome individual) is `non-WGS: Hi-C/Chicago`.

- Both of its sheet runs are Dovetail proximity-ligation libraries: Chicago and Hi-C (library names and ENA titles).
- SRA's WGS strategy is wrong for both runs.
- Its low pipeline F (-1.33) and 69% proper pairs are what such libraries give. REV1's flag "inbreeding too low"
  reflects this.
- It fails QC and stays outside the kinship cohort. It keeps the `genome sample` note. Its PacBio, 10x, Omni-C and
  RNA-seq runs were not on the sheet.

**SAMN10519625** (Westbury genome animal) is `WGS: mate pair`.

- The pipeline used only its 5 kb and 10 kb mate-pair runs. Their spot counts equal P3 Table S1 exactly.
- It fails by rule either way: depth 1.6x and F_MISS 0.63. The mate-pair exception only removes REV1's missingness
  reason from criterion 3.
- With no filtered genotypes it has zero scorable partners: `flag: insufficient kinship information`.

## Species identity (DEC9)

**SAMN33394077** stays `other_problem = none`.

- Its ENA experiment title names Delphinapterus leucas. The BioSample organism, the ENA run report and P4 Table S1
  all say Monodon monoceros.
- Its mapping rate (99.70%), heterozygosity, F and kinship row sit at the narwhal cohort centre.
- The title is evidently carried over from the project's three beluga submissions. It is recorded in `attention`.

## Provenance (DEC13)

**De Greef samples.** The BioSample `ecotype` holds the harvesting community. These are the same names P2 Table S1
lists as sampling sites. Every sample from a community has the same `lat_lon`. The published place is therefore
`Canada: Nunavut, <community>` with the record point, basis `record`. `location_notes` says the point is shared by
the community and the harvest site is unknown.

The points were checked only against the general position of each named community (no gazetteer is archived):
each lies on the nearby coast or in nearby waters, and none is implausible for a hunt from that community. They were
kept as recorded.

**Duplicate pair SAMN37748525/SAMN37748583.** Its two records disagree on the community. Both rows publish only
`Canada: Nunavut`, the territory both records share (see DEC2).

**SAMN29855413.** The ecotype "Hudson Bay, South Shore" does not fit Naujaat in northern Hudson Bay. Place and
coordinates agree with each other, so they are used. The ecotype is quoted in `location_notes`.

**SAMN10519625.** Published as `Greenland: Uummannaq` (P3's sampling place). P3's assignment to the Somerset Island
summering stock is kept in `location_notes`.

## Kinship calibration (DEC1)

**Panel.** Primary autosomal panel: chromosomes 1-21 of GCA_005190385.4, from the NCBI sequence report.

- X, Y and the unlocalized Y scaffolds are kept apart.
- Recorded sexes come from P2 Table S2 for the 60 de Greef animals and from the BioSample for the other five. All 64
  cohort animals match X relative depth (about 0.5 in males, 1.0 in females) and Y calls. There are no sex conflicts.
- `kinship.html` and the tables show three classes:

| class | pairs | filtered KING | IBS0 / opposite homozygotes |
|---|---|---|---|
| same genome | SAMN37748525/SAMN37748583 | 0.498 | 0 of 80,914 sites |
| first degree | SAMN37748574/SAMN37748575 | 0.253 | 3 of 82,088 sites (k0 0.001) |
| background | 1,951 other scorable pairs | -0.056 to 0.020, median -0.008 | IBS0 0.0248 or more (about 2,000 opposite) |

**Background.** There is no second-degree tier. The highest background pairs (0.014-0.020) are mostly Grise Fiord,
Resolute and Spence Bay animals, the western Baffin Island subgroup of P2.

**Low KING with everyone.** Northern Hudson Bay animals and SAMN07678023 have lower KING with every partner. That is
population structure, not a sample problem.

**Sensitivity.**

- Both flagged pairs are unchanged at dp6_gq20 and dp10_gq20 (0.4988 with 0 opposite; 0.2527 with 1 opposite at DP10).
- The whole panel agrees (0.498 and 0.252; next pair 0.014).
- The transversion-only setting moves heterozygosity by -0.014 to 0 for every animal and changes no relationship.

**Not testable.** SAMN10519625 has no filtered genotypes. SAMN10872456 is outside the cohort.

## Duplicate 94_RAHM_IQ_162 / RA_HM_IQ_121 (DEC2)

SAMN37748525 (94_RAHM_IQ_162) and SAMN37748583 (RA_HM_IQ_121) are the same genome, with high confidence.

**Genetic evidence.**

- Filtered KING is 0.498 with zero opposite homozygotes on 80,914 joint sites.
- They share 14,718 of 14,767 and 14,773 heterozygotes (99.7%). The parent-offspring pair in this cohort shares 51%,
  so no relative explains it.
- The result holds at every depth filter and on the whole panel.
- They are separate libraries and runs at 20.6x and 17.7x. Both are male.
- The source paper calls them duplicates of each other (P2 Table S2), and REV2 accepted the king:duplicate proposal.

**Records.** They agree on Nunavut, 1994, harvested tissue and sex. They disagree on the harvesting community:
Broughton Island (67.64 N 64.05 W) versus Igloolik (69.52 N 81.15 W), 722 km apart.

- A harvested animal comes from one place, so one label is wrong.
- Nothing says which. Both IDs belong to the same 1994 "RAHM_IQ" series, which also includes Broughton Island and
  Grise Fiord animals, so the ID does not identify the site.
- P2 Table S1 counts each under its own community.
- P2 removed both copies rather than keeping one.

**Outcome.** The community is a provenance field and the records give irreconcilable values for it. Under SPEC 7.4
this is `same_animal = yes`, `records = conflict`, `outcome = drop both`. POLICY 51 `compatible` does not apply,
because a provenance field disagrees.

**Alternative considered.** Keep the deeper copy (SAMN37748525) with provenance coarsened to "Canada: Nunavut".
SPEC 6.5 allows reporting only the shared detail, but the SPEC 7.4 table and POLICY 22 call for dropping both when
neither record can be trusted on a provenance field. Both readings place the animal in P2's eastern Baffin Island
subgroup, so its population is not in doubt.

**Cost and confidence.** Dropping both costs one wild animal in the default cohort. Identity: high. Drop both:
moderate. A proposal asks whether a locality-only conflict should keep one representative.

## First-degree pair B96_392_SB / B96_393_SB (DEC3)

SAMN37748574 and SAMN37748575 are `close relative`, `separate`, with high confidence.

- Filtered KING is 0.253 with 3 opposite homozygotes in 82,088 sites (k0 0.001). They share 7,423 heterozygotes,
  about half of each animal's.
- Unrelated pairs have about 2,000 opposite homozygotes. Full siblings (k0 about 0.25) would have about 500, and
  second degree about 1,000.
- Near-zero IBS0 therefore fits parent and offspring.
- Both are female, from Spence Bay in 1996, with consecutive field numbers. That is consistent with a mother and
  daughter taken together. No ages are recorded, so the direction is unknown.
- P2 removed B96_393_SB as kin.
- `derive.py` keeps SAMN37748574 (21.1x vs 19.2x).

**Extended families.** No other pair rises above background, so there is no family cluster to thin.

## Insufficient kinship information: SAMN10519625

At a mean depth of 1.6x, no genotype passes the DP ≥ 8 filter. It has zero scorable partners, so identity and
relatedness cannot be assessed. It already fails QC. The flag is recorded for completeness.

## DNA quality (DEC6)

### Screen and checks for every cohort member

**Damage.** There is no damage signal in any animal, including the 1982-1999 samples.

- Heterozygote Ti/Tv is 2.13-2.36 across the cohort.
- Private C>T counts are small.
- Transversion-only heterozygosity shifts are uniform (-0.014 to 0).

**Rule checks.** No rule criterion fails for any de Greef sample. Mapping is 99% or higher and proper pairs about 98%.

**Comparison groups.** Two technical batches visible in duplicate rate (about 7% vs 13-18%) and P2's three subgroups
are defined in `kinship/comparison_groups.tsv`.

### Samples with wider allele balance

Four samples have a wider heterozygote allele-balance distribution than depth-matched peers.

- **RBMM01 (SAMN37748584, 14.3x).** ab_mid_def 0.063 vs 0.016-0.036 in peers; low-tail share 0.035 vs 0.014-0.020.
- **RBMM02 (SAMN37748585, 18.6x).** ab_mid_def 0.075 vs 0.010-0.034; low tail 0.033 vs 0.012-0.020. It is also the
  highest median directed shift (0.023 vs cohort median 0.013).
- **SAMN07678023 (Zoonomia DISCOVAR, 29.1x).** ab_mid_def 0.111 vs 0.012-0.031; low tail 0.027 vs 0.012-0.017.
- **SAMN33394077 (47.7x).** ab_mid_def 0.082. The only depth-comparable animal, the 61x white narwhal, has 0.028.

**Tests.** If DNA from a second narwhal were mixed in, we would expect:

- excess heterozygotes;
- other-allele reads at homozygous sites rising with that allele's population frequency;
- a directed shift that stands out for one partner if the contaminant were sampled.

None is seen:

- het_ratio is 0.97-1.01;
- vis_homref and the homozygote slope c_hom are within peers;
- the top shift partner stands only 0.005-0.008 above each sample's own median, with gaps of 0.0002-0.002;
- median KING and IBS0 are ordinary for each animal's population.

**Regional check.** Per-chromosome skew is raised on all 21 autosomes for RBMM01 (1.0-1.4x the de Greef median) and
RBMM02 (1.1-1.4x). It is not concentrated in any region.

### Weaker signs of a technical difference

- RBMM02 has 48 private sites (peer maximum 39), 13% duplicates and P2 SNP missingness of 0.053, about twice its
  peers. It also has the highest hom_mixed among depth peers (0.00081).
- RBMM01 and RBMM02 carry no collection date and a different naming series. This suggests a separate tissue or
  library batch, but nothing documents it.
- SAMN07678023 is the only 2x250 bp PCR-free DISCOVAR library. Overlapping mates and an older chemistry can widen
  allele balance. It also has fewer heterozygotes than peers (het_ratio 0.968, filtered F 0.043) and the lowest
  median KING (-0.038). Fewer heterozygotes argues against contamination. With no protocol-matched peer,
  heterozygote under-calling by the library cannot be separated from an unsampled stock.

### Call

- **SAMN37748584, SAMN37748585 and SAMN07678023: pass with notes.** Each gets a `DNA quality note:` describing the
  observation.
- **SAMN33394077: pass, no note.** Every genotype-level measure is ordinary, and its 17% duplicate rate is a
  sufficient technical reading.

A concern was considered for RBMM02, the nearest case. The departure is about twofold on allele-balance tails only,
with no corroborating genotype consequence. The concrete check, should anyone want it, is a read-level contamination
estimate from its BAM. No sample meets the failure standard.

## Default cohort

Sixty-five samples were sequenced and 61 pass QC. The four failures:

- SAMN10872456: non-WGS.
- SAMN10519625: depth and missingness.
- SAMN37748525 and SAMN37748583: duplicate with conflicting metadata.

All 61 passing samples are wild, and all are candidates. The default cohort, pruned for close relatives, has 60:
SAMN37748575 is set apart from its parent or offspring SAMN37748574. No `selection.tsv` changes were needed:

- No animal has filtered F ≥ 0.90; the maximum is 0.047.
- The genome individual already fails.
- No hybrid, divergent or concern flags.

Coverage: 48 Baffin Bay and 11 northern Hudson Bay animals (the latter including S_20_00708 and the white narwhal)
from 11 Canadian communities, plus the unassigned Zoonomia animal.

## Populations (DEC14)

Two populations are assigned.

- **Baffin Bay (51 samples).** P2's western and eastern Baffin Island subgroups combined.
- **Northern Hudson Bay (11).** Naujaat/Repulse Bay.

**Why northern Hudson Bay is separate.** P2 finds it distinct, with higher inbreeding and a contemporary Ne of 395
against thousands. Canada assesses it as a separate population. In the report PCA, PC1 (2.0% of variance) separates
the Repulse Bay animals (mean -0.19) from both Baffin Island subgroups (0.02 and 0.05).

**Why the Baffin Island subgroups are combined.** FST is at most 0.007, there is isolation by distance, Kugaaruk and
Igloolik look admixed, and they overlap in our PCA. Grise Fiord sits at one end of PC2. Users studying fine-scale
structure should keep the west-east split in mind.

**Added by locality.** S_20_00708 and the white narwhal are not in P2. They were added to northern Hudson Bay by
locality, and both fall with the Repulse Bay animals on PC1 (-0.20 and -0.13).

**Unassigned.**

- SAMN07678023: no locality; it is an outlier on PC1 and PC2 of the report PCA.
- SAMN10519625: no usable genotypes. P3 assigns it to the Somerset Island stock, part of the Baffin Bay summering
  stocks, but it is left unassigned.
- SAMN10872456: non-WGS.

## Independent review

A separate reviewer was given the evidence and the rules first, without the lead's answers, and read the same files.
It covered DEC2-DEC9 and agreed on every call:

- **Duplicate (DEC2).** Same genome, records conflict, drop both. It rated identity high and the drop-both outcome
  moderate. It named the keep-one-with-coarsened-provenance alternative and preferred drop both under SPEC 7.4 and
  POLICY 22.
- **First-degree pair (DEC3).** Parent-offspring favoured; close relative, separate; high.
- **Data types (DEC4, DEC5).** Hi-C/Chicago for SAMN10872456 and mate pair for SAMN10519625; high.
- **Sample types (DEC7, DEC8).** `wild` by paper for SAMN07678023 and `wild` by record for SAMN29855413;
  moderate-high. It saw no need to record the ecotype as a conflict; it is quoted in `location_notes`.
- **DNA quality (DEC6).** Pass with notes for RBMM01, RBMM02 and SAMN07678023, and pass for SAMN33394077; moderate.
  It flagged RBMM02 as nearest to concern and named the same BAM contamination check.
- **Species identity (DEC9).** S_20_00708 is a narwhal; high.

There were no disagreements.

## Sign-off

- 2026-12-21, v2-b32, fresh review under SPEC 0.2 from baseline `d429668` (POLICY rulings up to 55).
- **Sources checked:** P2 (preprint of P1), P3, P4, P5 and P6 read with their supplements. ENA run reports and
  experiment XML, BioProject and BioSample records and the NCBI assembly sequence report are cached under `archive/api/`.
- **Gaps:**
  - P1, the published de Greef et al. 2024 article, was not obtained (Wiley bot check). The preprint was used and is
    listed for a human.
  - 10.1086/738889, a later paper by the same group, was not read. It would at most reuse the data.
  - No paper exists for the NGI Chicago/Hi-C runs or the white narwhal.
- **Independent check:** a separate reviewer covered DEC2-DEC9 with no disagreement (see "Independent review").
  - No further review is needed for release.
  - RBMM02's DNA quality note is the call nearest to a concern. A BAM contamination estimate would settle it.
- **Counts:**
  - 65 sequenced, 64 individual WGS of the species and 61 passing QC.
  - All 61 passing samples are wild and all are candidates.
  - 60 selected in the default cohort, pruned for close relatives.
- **Open decisions:** none.
- **Validation:** `validate.py` reports 0 errors and 0 warnings.
- **Report:** `report.html` and `papers.md` were generated and inspected (counts, collections, decisions, QC
  failures and flags, attention notes, map, PCA, relatedness and heterozygosity figures). The Zoonomia genome
  SAMN07678023 is pinned at the edge of the PCA.
