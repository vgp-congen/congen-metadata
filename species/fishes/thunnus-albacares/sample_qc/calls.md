# Calls: Thunnus albacares (yellowfin tuna)

Fresh review under SPEC 0.2, 2026-12-22, v2-b91. Eleven sheet samples from three BioProjects; mapped assembly
GCA_914725855.1 (fThuAlb1). Decisions are in `decisions.tsv`; reading notes in `papers_notes.md`.

## Sources and BioProjects (DEC1-DEC3)

- **PRJEB14402** (8 samples): P1 deposits the project under PRJEB14402 (`data_availability`); each sheet sample is a
  Table S1 row matched by BioSample name and ENA alias. CAP248's extra runs fit the paper's high-coverage Atlantic genome.
- **PRJEB45133** (SAMEA8654761): Tree of Life reference project. No genome note found; P4 reuses the specimen and
  assembly and generated only extra PacBio runs, so it is rejected as the source of the Chromium sheet runs and used only
  for the specimen's origin. The BioProject does not call the data unpublished, so `none found`.
- **PRJNA504596** (SAMN36466073, SAMN36466074): P2's data statement, read on the publisher page (D7), names the project
  for the "PacBio and Illumina sequences used in assembly" (`data_availability`). P2's full text is paywalled: the
  methods on how the genome fish was obtained and on the libraries are unread (listed for a human in `sources.tsv`).

## Kinship panel

All 24 assembled chromosomes (OU607592.1-OU607615.1) form a `nuclear` primary panel; OU607616.1 is the mitogenome;
the 44 unplaced scaffolds (about 300 QC SNPs) stay in the whole comparison only. Tunas are XY with weakly
differentiated sex chromosomes: P5 places a 142 kb male-specific region (within a 259 kb hemizygous region) on the
chromosome it calls chr14 in its own assembly, the rest pseudo-autosomal. That chromosome cannot be identified in
fThuAlb1 numbering from P5, no fThuAlb1 sequence is labelled X or Y, the reference sex was not collected, and no sheet
sample has a recorded sex, so no sequence is set apart. The small sex-linked region (perhaps 20-30 thinned SNPs) stays
in the panel; interpretation is provisional with respect to sex linkage, which cannot matter at this scale for any call
below. Primary and whole panels agree for every sample and pair used below (filtered F, `c_hom`, `het_ratio` and both
key pairs differ only in the fourth decimal).

## Kinship calibration (DEC4, POLICY 25)

Primary panel: 100,117 QC SNPs, 91,515 after site filters; 11 samples, each with 10 scorable partners. Read from
`kinship/kinship.html`, `pairs_stats.tsv` and `samples_stats.tsv`.

- **Ordinary pairs.** Among the nine samples without the distortion described below, unrelated pairs span filtered
  KING -0.10 to 0.00, IBS0 0.029-0.043. Between-ocean pairs sit lowest (OMA004 and JAP004 with others, OMA004-154
  -0.101), within-Atlantic pairs nearest zero: population structure, as P1 describes.
- **One same-genome pair**: SAMN36466073 / SAMN36466074 (below).
- **Whole-row shifts**: SAMEA4032497 (IVO014) is the highest-KING partner of 6 of the 10 others and has median KING
  +0.011 (others -0.007 to -0.050); SAMEA4032484 (CAP247) is raised too (-0.007). The eleven highest non-duplicate KING
  pairs all include one of them. This follows from their DNA quality problem (below), not from kinship.
- No first- or second-degree pair is supported among the other samples. No pedigree is documented. No sample needs
  `flag: insufficient kinship information`.

## DNA quality (DEC5, DEC6; POLICY 23, 47)

All 11 samples pass the three fixed criteria (F_MISS 0.018-0.182; mean depth 10.7-134.7; no counted reviewer calls).
Comparison groups: the whole cohort, and `PRJEB14402 TruSeq PCR-free` (8 fish, one protocol, centre and sequencing
design), plus that group without CAP247 and IVO014 as a clean baseline (`kinship/comparison_groups.tsv`).

### SAMEA4032484 (CAP247) and SAMEA4032497 (IVO014): fail by judgement

**Observation.** Against the six other PRJEB14402 fish:

| metric | CAP247 | IVO014 | six peers |
|---|---|---|---|
| `c_hom` (other-allele read fraction at homozygotes regressed on cohort frequency) | 0.0178 | 0.0208 | 0.0015-0.0025 |
| `vis_homref` (hom-REF DP 10+ with ALT reads) | 0.0221 (399/18,070) | 0.0269 (585/21,721) | 0.0048-0.0074 |
| `ab_shift` (median of 10 partners) | 0.075 | 0.101 | 0.009-0.023 |
| `ab_low_tail` (het ALT% < 20) | 0.056 | 0.093 | 0.019-0.027 |
| `shared_ab_out` | 0.100 | 0.156 | 0.026-0.041 |
| `het_ratio` (joint filtered sites, BioProject peers) | 1.121 | 1.124 | 0.962-1.056 |
| filtered F / strict F | -0.139 / -0.145 | -0.160 / -0.155 | -0.073 to -0.008 / -0.131 to 0.006 |

**Prediction and test.** If these libraries carry DNA from another yellowfin, reads of the other allele at homozygous
calls should rise with that allele's cohort frequency (a contaminant carries common alleles more often); sequencing
error, damage or paralogy predict a flat profile. `hom_bins.tsv` shows a steady rise over all 19 occupied bins for both
(CAP247 0.0008 to 0.025; IVO014 0.0011 to 0.030; 26,335 and 31,508 sites), and flat profiles near 0.0003-0.004 in every
peer. The prediction holds. The mixture should also produce low-ALT spurious heterozygotes and raise similarity with
every partner: both are seen (low tail, broad shift with no dominant partner, whole-row KING elevation).

**Alternatives checked.**
- *Depth*: USA002 has the same median genotype depth (7) and mean depth (11.1x) and is ordinary on every read-level
  measure (`c_hom` 0.0025, `vis_homref` 0.0053, `ab_shift` 0.010). Part of the heterozygosity excess is depth
  selection, though: USA002's strict F is -0.131 and its `het_ratio` 1.056, so the mixture-specific heterozygote
  increment is nearer 7% than 12%. The case rests on the read-level and pairwise evidence, not on F.
- *Protocol and batch*: same library kit, centre and three-run design as the peers (P1); no batch identifiers separate
  them in the run records.
- *Population*: CAP248 (same locality as CAP247) and IVO016 (same locality as IVO014) are ordinary.
- *Region* (SPEC 7.1): `investigations/homref_altreads_by_chromosome.py` (raw DP 10+, all 24 chromosomes): CAP247
  `vis_homref` per chromosome 0.012-0.034 (median 0.024), low tail 0.057-0.122; IVO014 0.020-0.048 (median 0.028), low
  tail 0.093-0.163; the peers' per-chromosome medians are 0.006-0.0095 and 0.042-0.055. Every chromosome is affected; no
  region drives it. Primary and whole panels agree.
- *Damage*: skewed-het Ti fraction 0.688 / 0.674 against 0.650-0.681; all skew classes rise together, not C>T alone.
  The transversion-only setting gives F -0.115 / -0.154, so the excess is not transition-specific.
- *Mapping*: percent mapped 98.9 / 96.2, proper pairs 80.9 / 86.3, inside the project range.

**Call.** Fail by judgement under the third route of SPEC 6.4: compelling genetic evidence of widespread, material
distortion (foreign alleles at homozygotes on every chromosome and at every frequency, spurious heterozygotes surviving
standard filters, and pairwise statistics raised against every partner) that survives the depth, protocol, population,
regional and damage checks. A read-level contamination estimate would only quantify the problem; it would not make the
present calls usable, and only 26% / 35% of sites keep a filtered genotype. The pattern is consistent with DNA from
another yellowfin tuna; the source is unidentified (no dominant partner in the directed shifts, small excess over
median for each other: CAP247 with IVO014 +0.011). The published reason describes the observation rather than a cause.
Confidence: moderate-high for IVO014, moderate for CAP247 (same pattern, smaller denominators). P1 excluded neither fish.

**Targeted GenomeArk check (SPEC 3.1)**: not run. A BAM-level contamination estimate could size the mixture but no
plausible result would make the current genotypes usable, so it cannot change the decision (POLICY 37).

### SAMEA8654761 (fThuAlb1 reference specimen, 10x): pass with concern

**Observation.** The largest heterozygote excess in the cohort: filtered het rate 0.279 (others 0.217-0.242),
`het_ratio` 1.209 (species basis), filtered F -0.264, strict -0.330, dp10 -0.220, transversions -0.252; highest raw
heterozygosity on 18 of 24 chromosomes. Corroboration is modest: lowest `ab_mid` (0.649), `private_ab_out` 0.096
(others 0.021-0.070), low tail 0.044. **No** foreign-allele signal: `c_hom` 0.0011 and `vis_homref` 0.0042 are cohort
minima; KING and IBS0 with all partners are ordinary.

**Explanations considered.** Being the genome individual explains its 24 hom-ALT calls and its PCA position (REV2 flagged
"PCA outlier"), but by itself not a heterozygote excess on jointly called sites against a 116x sample (13,832 against
11,392 hets on 49,402 joint sites with YFTg_1). The Chromium libraries (17.7% duplicates) are a plausible source of
allele-skewed private heterozygotes, but it is the only linked-read sample and has no protocol-matched peer (SPEC 6.4).
Population: JAP004, the other Pacific fish, shows no excess. Mixture: contradicted by the homozygote evidence.

**Call.** Pass with concern: a broad, filter-robust excess of heterozygous calls whose cause is unresolved would bias
heterozygosity-based use of these genotypes, and a check against the specimen's own PacBio HiFi reads (ERR7012643-5,
D2) or a k-mer heterozygosity estimate could settle it. Not a failure: no evidence of foreign DNA, ordinary kinship,
and the cause may be a protocol artefact confined to heterozygote calling. The sample is never a default-cohort
candidate anyway (genome sample, POLICY 38). Confidence low-moderate; pass with a DNA quality note was the alternative.

### Other samples

CAP248, IVO016, JAP004, OMA004, USA002, USA004 and both YFTg records are ordinary within their groups on every
diagnostic above. The YFTg records' high `private_ab_out` (0.58 / 0.49) rests on 86 / 73 private heterozygotes only:
as one genome sequenced twice they share their genuine private variants, so the few left are errors.

## Identity: SAMN36466073 and SAMN36466074 (DEC7, POLICY 13, 22, 51)

**Question.** Are YFTg_1 and YFTg_2 the same fish, and can both records describe it?

**Genetics.** 89,478 joint filtered sites; heterozygotes 20,639 / 20,628 with 20,565 shared (hetconc 0.997); 10
opposite homozygotes; discordance 0.0048; KING 0.498 at filtered, dp10_gq20 and transversion settings; PLINK 0.484.
At 110-116x median depth, dropout cannot create this, and parent-offspring or full siblings would share far fewer
heterozygotes. Ordinary pairs here sit at KING -0.10 to 0.00.

**Records.** Both BioSamples: strain "Wild-caught", adult, "USA: Gulf of Mexico", tissue "muscle and fin", no date or
sex. Replicate "Genome_1" / "Genome_2". All four experiments (two Illumina, two PacBio) are titled "... yellowfin tuna
specimen 1". The labels YFTg_1 / YFTg_2 differ; read with the Replicate field and the titles, the history is two
replicate genome libraries of one specimen.

**Call.** Same individual, high confidence; `records = compatible` (the titles could be template text, so not `match`);
keep SAMN36466073 for its higher mean depth (134.69 against 127.50); SAMN36466074 fails as a duplicate. Both
reviewers accepted the king:duplicate tool proposal on SAMN36466074.

## Pair SAMEA4032484 (CAP247) / SAMEA4032497 (IVO014) (DEC12)

Filtered KING 0.071, IBS0 0.0168 (cohort lowest), k0 0.578, 14,902 joint sites; dp10 0.091, tv 0.060; PLINK -0.095.
Both carry the same foreign-allele distortion, which adds shared heterozygotes and removes opposite homozygotes against
every partner, so the pair is the two affected samples together. The estimate holds under strict filters (0.069) while
their KING with others mostly falls, which could reflect a shared or mutual source of foreign DNA; the directed shifts are
too small to show it. Different localities (Mindelo, Abidjan). Call: `unrelated or distant`, low confidence, basis
judgement; a genuine distant relationship cannot be excluded but nothing actionable supports it. Both fail, so outcome
`not needed`. Other leads (IVO014 with CAP248, IVO016, JAP004, USA002, USA004 and 154; CAP247 with OMA004) are
ordinary-range values raised by the same row shift: `unrelated or distant`, `not needed`.

## Data type (DEC8, DEC13)

- **SAMEA8654761**: both sheet runs have ENA protocol "Chromium genome" in the run report and the experiment XML:
  `WGS: 10x` by record, with the note `10x`. REV2's "PCA outlier" flag is not a missingness or heterozygosity reason, so
  the 10x exception does not apply; it is one counted flag, below the bar.
- **SAMN36466073 / SAMN36466074**: the experiment DESIGN_DESCRIPTION reads "CHIP-Seq", but the titles ("Illumina genome
  sequencing"), WGS strategy, GENOMIC source, 115-120 Gb yields, covered bases like every other sample (787.8 M), ordinary
  heterozygosity and P2's statement that the Illumina reads were used for the assembly all show whole-genome libraries.
  `WGS`, basis paper; the record conflict is in `attention`. Confidence high.

## Sample type (DEC9, DEC14; POLICY 19, 49)

- **Five non-market Barth fish** (CAP247, CAP248, IVO014, IVO016, JAP004): P1 presents them as samples of natural
  populations across the range of a fished species; `wild`, basis paper.
- **Three market fish** (USA002, USA004, OMA004): Table S1 says "local fish market". Market fish are a weak signal, but
  P1 documents a capture fishery above 1.2 million t and the only aquaculture mention is "emerging" (PRJNA504596, 2018
  onward, for fish bought in 2014); a farmed origin is implausible, so `wild` under POLICY 49, basis paper. No
  `(possible)`: no credible alternative origin remains.
- **SAMEA8654761**: wild-caught adult at sea in the Coral Sea (record; P4 agrees): `wild`, record.
- **YFTg genome fish**: strain "Wild-caught", adult, Gulf of Mexico: `wild`, record. P2's controlled breeding cross
  concerns the ddRAD parents and F1 (other BioSamples); a wild-caught adult cannot be one of those F1, and wild-caught
  broodstock would still be wild. P2's methods could add detail but are unlikely to change the type.

Independent review agreed with each type.

## Provenance (DEC10, DEC11; POLICY 9, 49)

- **Market fish**: a market gives no country of origin, so no country is written. P1 assigns each fish an FAO fishing
  area; that regional assignment has a defensible basis (a local market in a region with an established fishery) and is
  recorded as the location (`Northwest Atlantic Ocean` for the Rhode Island fish, `Western Indian Ocean` for Barka),
  basis paper, with the purchase place and the undocumented catch location in `location_notes`. The Oman assignment is
  the firmer of the two; Rhode Island markets may sell fish landed from elsewhere in the region.
- **Mindelo and Abidjan** are port cities. P1 gives them as sampling localities and does not describe purchase or
  landing, so the locality is kept (`Cabo Verde: Mindelo`, `Cote d'Ivoire: Abidjan`) with a note that the capture
  position is not reported, and the FAO area. No coordinates are given or inferred. Sagami Bay is a sea area.
- **SAMEA8654761**: Coral Sea point -21.5, 154.5 from the BioSample, matching the reference BioSample and P4; open sea
  east of Queensland, consistent with habitat "Sea".
- **YFTg**: "USA: Gulf of Mexico" as recorded, no coordinates.

## Populations (DEC15, POLICY 42)

P1's grouping: Atlantic (USA, CAP, IVO) against Indo-Pacific (JAP, IND, ELS), with the Arabian Sea (OMA)
differentiated from all other sites. Assigned: **Atlantic** (the six USA, CAP and IVO fish directly; the Gulf of Mexico
fish by extrapolation), **Indo-Pacific** (JAP004 directly; the Coral Sea reference fish by extrapolation within the
span of P1's undifferentiated Pacific group), **Arabian Sea** (OMA004; P1 calls it "the possibility of a third diverged
yellowfin tuna group", so tentative). Our report PCA (7 fitted fish, 53,080 sites) has four near-equal eigenvalues
(variance shares 0.177, 0.169, 0.165, 0.164): each axis isolates one or two fish (PC1 OMA004, PC2 JAP004), which is
what one or two fish per site predicts and neither supports nor contradicts the published groups.

## Default cohort (DEC16; POLICY 14, 38, 41)

Eight samples pass QC, all wild. Out of the candidate set: SAMEA8654761 (genome sample and DNA quality concern).
Failures: CAP247 and IVO014 (DNA quality) and SAMN36466074 (duplicate of SAMN36466073). Candidates: 7 (CAP248, IVO016,
JAP004, OMA004, USA002, USA004, SAMN36466073), with no `separate` or `record` links among them; all 7 are selected.
Coverage: four Atlantic fish from three sites plus the Gulf of Mexico fish, one Indo-Pacific fish (Japan) and one
Arabian Sea fish. The set is small and dominated by the Atlantic; no `selection.tsv` changes.

## Independent review

A Fable reviewer received the rules and the evidence (not these calls) on 2026-12-22 and checked the files itself.
Its readings: CAP247 and IVO014 fail by judgement (agreed); SAMEA8654761 pass with concern, low-moderate confidence,
with a note as the defensible alternative (adopted); YFTg same individual, `compatible`, keep SAMN36466073 (adopted; I
had leaned `compatible` too); data types as above (agreed); all types `wild`, no `(possible)` (agreed); market FAO
regions may be recorded (adopted). Disagreements and additions it raised, all taken up: the F and `het_ratio` excess of
CAP247/IVO014 is partly depth selection (now stated above); `c_hom` understates the foreign fraction because heavily
affected sites are called heterozygous; the CAP247-IVO014 pair estimate holds under strict filters; Mindelo and
Abidjan are ports (now addressed in Provenance). It proposed the `qc_problems` wording "foreign-allele reads at
homozygous sites genome-wide, with allele-balance distortion"; I kept a near-equivalent that names the frequency
dependence.

## Gaps

- P2 full text (methods on the genome fish and libraries) not obtained; listed in `sources.tsv`.
- No genome note for fThuAlb1.
- The fThuAlb1 sex chromosome is not identified (P5 uses another assembly).

## Sign-off

- Date 2026-12-22; reviewer v2-b91; fresh review under SPEC 0.2 from baseline commit `d429668` (POLICY rulings up to 55).
- Sources checked: P1 (full text and supplement, PMC), P2 (publisher page and ESM1 only; full text paywalled, listed as
  `not obtained`), P4 and P5 (full text, PMC/Europe PMC), ENA run reports and experiment XML for all three projects
  (D1-D3), NCBI BioProject and BioSample records (D4, D5), Europe PMC accession searches (D6), the assembly sequence
  report. Gaps: P2 methods (origin of the genome fish, library protocol, identity of the two records), no genome note for
  fThuAlb1, the fThuAlb1 sex chromosome unidentified.
- Independent check: a Fable reviewer read the rules and evidence for the DNA quality, identity, data type, sample type
  and pair calls; its readings and the points it raised are recorded under "Independent review". No outstanding
  review need beyond a human's acceptance.
- Counts: sequenced 11; QC pass 8; passing wild 8; candidates 7; selected 7.
- Open decisions: none.
- Validation: `python3 src/validate.py thunnus-albacares` reports 0 errors, 0 warnings.
- Report: `report.html` and `papers.md` rebuilt and inspected (as extracted text: counts from sequenced to usable,
  collections, decisions, QC failures and flags, figure captions, populations, notes for reanalysis and sample rows);
  no browser was used, so the plots were checked through their source tables rather than visually.
