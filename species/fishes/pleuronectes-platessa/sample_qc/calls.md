# Calls: Pleuronectes platessa (European plaice)

Fresh review under SPEC 0.2, rulings to POLICY 55. Reviewer v2-b63, 2026-12-22, baseline `d429668`.
Sheet: 22 samples, 53 runs. 21 resequenced fish from PRJEB36564 and the draft-assembly fish from PRJEB36560, all
from one study (P1, Weist et al. 2022). Mapped assembly GCA_947347685.1 (fPlePla1.1, DToL; P2).

No answer in `samples.tsv` uses `judgement`; no pair is `unsure` or `judgement`; no BioProject is `sample_match`.
The sections below explain the paper-based calls and the reviews behind them.

## Sources (DEC1, DEC2)

Both BioProjects are children of umbrella PRJEB36682 in ENA (D3), and P1's data statement names that umbrella and
says "Individual accession numbers for samples are provided in Table S1". Table S1 lists all 22 sheet samples by
the BioSample `name` and the ERS accession each BioSample carries, so the link is `data_availability` for both
projects. P1's methods describe generating both kinds of data (350 bp insert, 2x150 bp HiSeq 4000 resequencing; a
550 bp PCR-free 2x250 bp HiSeq 2500 library for the assembly fish), matching `runs.tsv`. Per-sample depth in Table S5
tracks pipeline depth for all 21 resequenced fish (ratio 0.91–1.05; papers_notes.md), so no row is shifted. The
assembly fish's four Illumina runs total 73.9 Gb against P1's "73 ... Gb"; the sheet uses two of them.

P3 (Ciezarek et al. 2026 preprint) reuses PRJEB36564 and is listed as rejected. Europe PMC finds no paper citing
either project, study, run or BioSample accession directly; the umbrella accession finds only P1.

## Sample type (DEC3, DEC4)

**Shelf fish (13).** P1: "Adult mature individuals, either in ripening or spawning conditions were obtained during
scientific surveys and from commercial catches." Table S1 marks each fish `scientific` (10, including the assembly
fish) or `commercial` (SAMEA6519833, SAMEA6519835, SAMEA6519853), with date, coordinates at sea, length and maturity.
Commercial catch of a capture-fishery species is still a wild fish (SPEC 6.1.1, POLICY 49); no source mentions
farming, hatchery or release of plaice in these waters. `wild`, basis `paper`.

**Iceland fish (9).** Table S1 leaves `Sampling` blank and gives no site. P1 includes them "as outgroup samples,
since they are known to be divergent from plaice from the continental shelf" and analyses them as "the Icelandic
population". That presents the sequenced animals as a sample of a natural population, which SPEC 6.1.1 accepts for
`wild` by `paper` without a capture description. Length (35–44 cm), sex and maturity are recorded per fish; the
alternatives (survey or commercial catch) are both wild capture, and no source suggests captivity or farming.
`wild`, basis `paper`. Competing origin considered: fish held at a research station. Nothing points to it.

Independent review (Fable, given the evidence and rules first): Iceland `wild`/`paper`, high confidence, "Competing
origin: none concrete"; shelf fish and SAMEA6517822 `wild`/`paper`, high confidence. No disagreement.

## Provenance (DEC5)

Shelf fish: `location` is the BioSample basin name and the coordinates are the BioSample's, identical to P1 Table S1
for the same capture event; basis `record`. I checked each point lies at sea in the named basin (e.g. SAMEA6519843 at
58.1745, -3.1761 is about 20 km offshore in the outer Moray Firth, matching P1's "Moray Firth in the western North
Sea"). Names are kept as recorded (seas and basins, no country added: the points are at sea and the sources name no
country). Two pairs share a point and date (SAMEA6519827/SAMEA6519828 Belt Sea, SAMEA6519833/SAMEA6519835 Bornholm
basin), presumably the same haul; their kinship is ordinary (below).

Iceland fish: `location = Iceland` from the record; neither the record nor P1 gives a site or coordinates, so the
coordinates stay empty and `location_notes` says so.

## Pooling and data type

One BioSample per fish, and P1: "Each of these 63 individuals was ... sequenced". All sheet runs are short-insert
Illumina whole-genome libraries; no linked-read or mate-pair wording anywhere, and ENA's construction protocol is
empty (D1, D2). `pool_seq = no`, `data_type = WGS` (basis `paper`) for all 22. The PacBio runs of SAMEA6517822 are
not on the sheet. `kinship/excluded.tsv` is correctly empty.

## SAMEA6517822 is not the genome sample (DEC6)

Its BioSample title reads "Reference individual for whole-genome sequencing and de-novo assembly of a reference
genome", but that is P1's own draft assembly (583 Mb, 4,512 scaffolds), not the assembly the pipeline mapped to.
GCA_947347685.1 comes from DToL specimen SAMEA13853390, caught at Looe Ground, Cornwall in 2021 (P2), not on the
sheet. SAMEA6517822 has no homozygous-ALT deficit (`filtered_hom_alt_rate` 0.092, in the cohort's range 0.085–0.101),
as expected for an animal that is not the mapped haplotype. So no `genome sample` note and no POLICY 38 exclusion;
it gets a plain note saying whose assembly it is and that its library (PCR-free, 2x250 bp, about 45x) differs from the
cohort's. It is a default-cohort candidate.

## DNA quality (DEC7, DEC8; POLICY 23, 39, 47)

All 22 pass the fixed criteria (depth 6.6–44.8x, F_MISS at most 0.139); `reviews.json` has two reviewers with no calls
and no proposals, so criterion 3 cannot be met.

Screen of every cohort member (primary panel, `qc_comparisons.tsv` with groups ICE, NS, BS_KAT and the 21 resequenced
HiSeq 4000 fish): filtered F -0.040 to 0.059; `ab_shift` 0.011–0.063 (species median 0.031); `vis_homref`
0.0035–0.0088; `c_hom` 0.0008–0.0044; het Ti/Tv 0.95–1.15. No sample shows an excess of C>T among private or skewed
heterozygotes against its peers; the Iceland fish (2018, frozen tissue era) and the 2015–16 shelf fish look alike.
Transversion-only heterozygosity changes by at most 0.003. Pipeline F (0.02–0.29) rises as depth falls and is not
mirrored by filtered F, so it reflects heterozygote dropout at 6–12x, not inbreeding.

**SAMEA6519833 (Sample_30), pass with note.** Observation: `fraction_passed` 0.757 against 0.93–0.96 for the other 21
(a quarter of reads removed by the pipeline's read filtering), and in P1's own mapping only 0.794 of reads mapped and
0.747 properly paired against 0.979–0.990 and 0.926–0.946 for the others (Table S5). Two pipelines independently show
the same library problem. The retained reads are ordinary: 98.98% mapped, 96.12% properly paired, 9.9% duplicates.
Prediction if the only effect is lost depth: filtered F ordinary and the raw deficit spread over all chromosomes.
Both held (filtered F 0.015; raw heterozygote rate lowest on every chromosome). Prediction if contaminated or damaged:
raised `ab_shift`, other-allele reads at homozygotes, or C>T excess. None seen (`ab_shift` 0.035, `c_hom` 0.0029,
`vis_homref` 0.0049, C>T skew fraction 0.415 within the 0.38–0.46 range of its other classes). Limit: only 19,184
filtered calls (call rate 0.21) and 157 tail heterozygotes, so the allele-balance tests have little power. It also
drives PC3 of the report PCA alone (call support 34,210 of 36,971 sites, the lowest). Outcome: pass, with a
`DNA quality note:` so users see the library loss and low depth. Not a concern: nothing in the genotypes is abnormal
beyond depth, and no further check would plausibly change its use.

**SAMEA6519843 (Sample_40), pass.** Observation: the cohort's highest `ab_shift` (0.063; 4.1 scaled MADs above the
species median, 2.7 within the four North Sea fish, whose others are 0.040–0.048) and highest median KING (0.0009).
Predictions of mixed DNA from another plaice: more other-allele reads at homozygous calls, a heterozygote excess against
peers on jointly called sites, and a shift concentrated on some partners. None held: `c_hom` 0.0029 and `vis_homref`
0.0060 sit with North Sea peers; `het_ratio` 1.037 equals the North Sea median; `ab_mid_def` 0.124 is the cohort
median; the shift is 0.049–0.076 against all 21 partners (`top_excess` 0.013). Heterozygote rate ranks high on
nearly all chromosomes, as for its North Sea peers, so no region drives it (no `--check-region` run: no concern or
failure was being considered). The North Sea fish as a group have higher heterozygosity and `ab_shift`, so with n = 4
the within-group calibration is weak. Outcome: pass, no note. The raised median KING is a correlated consequence of the
same calls, not independent evidence.

Independent review (Fable): SAMEA6519833 "pass with `DNA quality note:`", moderate-high confidence; SAMEA6519843 "pass,
with a `DNA quality note:` at most. Not concern", moderate confidence, after checking the same three predictions. I
chose no note for SAMEA6519843 because the one departing metric is uncorroborated; this is a difference of emphasis,
not of outcome.

## Kinship (DEC9, DEC10; POLICY 25, 34, 41)

**Panel.** `nuclear` mode: chromosomes 1–24 (OX374648.1–OX374671.1) primary, MT (OX374672.1) organellar, no sex-linked
sequence. P2 lists no sex chromosomes and the reference specimen's sex was not collected; P1 states "females are
expected to be the heterogametic sex in plaice (Purdom, 1972)", a ZW expectation with no identified W or Z sequence.
Comparing 9 recorded females with 13 recorded males chromosome by chromosome, relative depth is 1.0 everywhere and
heterozygosity and missingness differ by at most 0.014 and 0.009, so no chromosome behaves as differentiated
sex-linked. Linkage of a small region cannot be excluded; the panel is provisional in that respect. All 24 panel
sequences have SNPs (98,581 panel sites; 91,017 after site filters). The whole panel (100,382 sites) gives the same
sample and pair statistics (largest change in a pair's filtered KING 0.003; whole-panel maximum 0.031).

**Calibration.** 231 pairs, every sample with 21 scorable partners. Filtered KING runs from -0.081 to 0.032 (median
-0.032). Structure is clear: Iceland–shelf pairs median -0.053 (range -0.081 to -0.020), within Iceland -0.020, within
shelf -0.005. No pair approaches a second-degree value (about 0.125) let alone first-degree (0.25, with IBS0 near zero
for parent–offspring); the lowest IBS0 is 0.0226. No documented links exist (P1 reports none; no shared identifiers),
so `known_pairs.tsv` is absent. Shallow pairs were checked at `dp6_gq20` and `dp10_gq20` and on transversions: the
top pairs keep their rank and stay below 0.05. Mildly raised rows: SAMEA6519843 (median KING 0.0009), SAMEA6519835
(-0.005) and SAMEA6519828; no row shift is partner-specific.

**Highest pair SAMEA6519835–SAMEA6519843.** Filtered KING 0.032 (dp10 0.037, Tv 0.035), IBS0 0.0226, 510 opposite
homozygotes on 22,599 joint sites. Because nine Iceland fish shift pooled allele frequencies, I re-estimated against
the 13 shelf fish alone (`kinship.py --background`, members SAMEA6517822, SAMEA6519818, SAMEA6519822, SAMEA6519827,
SAMEA6519828, SAMEA6519829, SAMEA6519833, SAMEA6519835, SAMEA6519836, SAMEA6519839, SAMEA6519841, SAMEA6519843,
SAMEA6519853): the pair's k0 is 0.79 against a shelf median of 0.98, and its KING is unchanged. Alternatives: a distant
(fourth-degree or weaker) relationship; shared technical similarity between two fish that both have raised rows and
above-median `ab_shift` (0.063 and 0.045; the species median is 0.031); or chance in thin data. The fish were caught about
1,200 km apart (Bornholm basin, commercial; Moray Firth, survey) in spring 2016. None of these readings is actionable
and a first- or second-degree tie is excluded, so `unrelated or distant` at moderate confidence, cohort effect none.

**Other leads.** All 30 leads are `unrelated or distant`, keep both. The same-haul pairs SAMEA6519827/SAMEA6519828
(KING -0.017) and SAMEA6519833/SAMEA6519835 (0.004) are ordinary. SAMEA6517822's highest KING is 0.005, so the
assembly fish is not a copy of any resequenced fish. No `insufficient kinship information` flags.

## Populations (DEC11; POLICY 42)

Two populations. **Iceland** (9): P1 assigns these fish directly (PCA, ADMIXTURE k = 2, FST 0.02), P3 calls the
split long established, and our PCA PC1 (7.1%) separates them with no intermediates. **Continental shelf (North Sea to
Baltic)** (13): P1 finds no clear North Sea–Baltic differentiation at neutral SNPs; our within-shelf PC2 follows depth
(r = -0.89 with mean depth), and PC3 is one low-depth fish, so I see no geographic split to defend. Residual structure
recorded in `populations.tsv`: subtle North Sea–Baltic differentiation and Kattegat clusters at outlier loci (P1);
inversion karyotype frequencies on chromosomes 4, 5 and 7 (P3). The assembly fish (Belt Sea) is a shelf member; it
sits with the shelf on PC1 in our PCA (it dominated PC3 in the pipeline's PCA, reflecting its different library and
depth).

## Default cohort (DEC12; POLICY 14, 41)

22 sequenced → 22 pass QC → 22 wild → 22 candidates → 22 selected. No relatives, duplicates, concerns, hybrids,
divergent fish, haploid-like fish (maximum filtered F 0.059) or genome individual. The subset is therefore the whole
sheet: 9 Iceland fish (one population) and 13 shelf fish spread over North Sea, Kattegat and Baltic. Users should
keep the two populations apart and should expect the assembly fish SAMEA6517822 (45x, different library) to behave
differently in depth-sensitive analyses.

## Report PCA

Fitted on all 22 fish, 36,971 sites (MAF 0.05, call rate 0.9, 5 kb thinning); PC1 7.1%, PC2 5.3%, PC3 5.1%. Within
the shelf, PC2 correlates with mean depth (r = -0.89) and PC3 is driven by SAMEA6519833 (score 0.82), so axes beyond
PC1 mostly show depth and genotype-calling differences. The original GenomeArk PCA agrees on PC1.

## Gaps

- P3's sample workbook (media-2.xlsx) returned HTTP 429; it would only show which PRJEB36564 fish P3 used.
- Iceland capture sites are unreported anywhere found.
- No published sex-linked region for this assembly; sex linkage of a small region cannot be excluded.
- Le Moan et al. 2019/2021 (RAD-seq, other data) were not read; they bear on no sample here.

## Independent review

Fable reviewer, read-only, given the rules (SPEC 6.1, 6.4; POLICY 19, 23, 39, 47, 49) and the evidence before any of
my answers, and told not to read `samples.tsv`, `calls.md` or `decisions.tsv`. Its readings: Iceland fish `wild` by
`paper` (high); shelf fish and SAMEA6517822 `wild` by `paper` (high); SAMEA6519833 pass with `DNA quality note:`
(moderate-high); SAMEA6519843 pass, a note at most, not a concern (moderate). It also flagged that the paper's tenth
Iceland fish (ERS4284273) is absent from the sheet, that pipeline F tracks depth, and that the North Sea group's
raised heterozygosity and `ab_shift` weaken within-group calibration (n = 4). All are reflected above. The only
difference is the optional note on SAMEA6519843, which I omitted.

## Sign-off

- Date 2026-12-22; reviewer v2-b63; baseline commit `d429668`; SPEC 0.2, POLICY rulings to 55.
- Sources checked: P1 Weist et al. 2022 (full text, Table S1, Table S5; source of both BioProjects by data
  availability through umbrella PRJEB36682), P2 genome note of the mapped assembly, P3 reuse preprint; ENA run reports
  and project XML (D1–D3); NCBI sequence report (D4); Europe PMC, PubMed and OpenAlex searches (bioprojects.tsv).
- Remaining gaps: P3's sample workbook not obtained (HTTP 429; not needed for any decision); Iceland capture sites
  unreported; no published sex-linked region for the mapped assembly. No paper is missing for a human to fetch.
- Independent check: Fable reviewed sample type and DNA quality (above); no outstanding review need.
- Counts: sequenced 22; QC pass 22; passing wild 22; candidates 22; selected 22 (Iceland 9, continental shelf 13).
- Open decisions: none. Settled: DEC1–DEC12.
- Validation: `python3 src/validate.py pleuronectes-platessa` 0 errors, 0 warnings.
- Report: `report.html` and `papers.md` rebuilt and inspected (usable-count trace 22 → 22, collections by source
  paper and group, decisions list, QC column with SAMEA6519833 as pass with notes, map, PCA, heterozygosity and
  relatedness figures, notes for reanalysis).
