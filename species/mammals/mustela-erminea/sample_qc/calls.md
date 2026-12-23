# Judgement calls: Mustela erminea

Fresh review under SPEC 0.2 by v2-b80, 2026-12-22. Samples are named by P1 label and accession:
BC SAMN08874294, POW SAMN08874295, REV SAMN08874296, VT SAMN08874297, SYT SAMN08874298, ANN SAMN08874299,
KUP SAMN08874300, NM SAMN08874301, YTAK SAMN08874302, MON SAMN08874303, genome sample (NZ) SAMN12611999,
T136 SAMN43185091, E26 SAMN43185092.

## Sources in brief

- PRJNA448954 (10 Museum of Southwestern Biology specimens): P1, Colella et al. 2018, by data statement (SRP138989).
  Every voucher matches its sheet run by sequencing volume (papers_notes.md).
- PRJNA1146985 (T136, E26 from Yakutia): P2, Totikov et al. 2026, by data statement.
- PRJNA1008644 (mMusErm1 10x run): no paper; umbrella project under a G10K-VGP publication embargo (DEC8).
- P3 (Colella et al. 2021, the ermine species revision) could not be obtained; abstract only.

## Species identity (DEC1, open; POLICY 27)

**Question.** The sheet treats all 13 animals as *Mustela erminea*. Since 2021 the ermine complex has been split into
*M. erminea* (Eurasia and Alaska), *M. richardsonii* (continental North America) and *M. haidarum* (Haida Gwaii and
the Alexander Archipelago). Nine of the ten P1 museum specimens come from North America.

**Identification (direct route).**
- GenBank records of the same MSB vouchers name the organism (D8):
  - *M. richardsonii cicognanii* for BC (MK603885), REV (MK603895), ANN (MK603883), KUP (MK603884) and VT (MK603869).
  - *M. richardsonii* for NM (MK584185) and KUP (MK584239).
  - *M. haidarum* for POW (MK603900, MK584206).
  - *M. erminea* for MON (MK603904, MK584213).
- P2 Table ST12 lists by run accession: *M. richardsonii* for BC, VT, REV, ANN, SYT, NM and KUP; *M. erminea* for MON, T136 and E26.
  P2's mitochondrial table puts POW's mitogenome under *M. haidarum*.
- P1 assigns the clades: East (BC, REV, VT, ANN, KUP), West (NM), North Pacific Coast island (POW, "subspecies: M. e. haidarum"),
  hybrid population (SYT, YTAK) and Beringia (MON).
- NCBI Taxonomy has *M. richardsonii* (2599797) and *M. haidarum* (2599796) as species (D9).
- Against: the museum records (D7) and all BioSamples still say *M. erminea*. They were identified before the
  revision; the VT museum record uses the subspecies *cicognanii*, which GenBank files under *M. richardsonii*.
  P2 notes that the original split rested on mitochondrial and morphological data. P2 itself "confirmed the hypothesis
  of multiple species" with nuclear genomes but leaves European *M. erminea* unresolved. P3 was not read.

**Genetic corroboration.** Measured in an exploratory kinship run with all 13 samples, before excluding anyone
(AGENTS "Species identity"). The numbers are kept here because the final kinship tables no longer contain these samples.

Filtered KING (upper triangle) and IBS0 (lower triangle), primary panel of 21 autosomes:

| | BC | REV | VT | ANN | KUP | SYT | YTAK | POW | NM | MON | NZ | T136 | E26 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| BC | - | -0.016 | -0.079 | -0.081 | -0.119 | -0.209 | -0.062 | -1.353 | -1.469 | -0.890 | -0.909 | -0.837 | -0.837 |
| REV | 0.029 | - | -0.088 | -0.081 | -0.136 | -0.242 | -0.077 | -1.387 | -1.452 | -0.906 | -0.925 | -0.856 | -0.857 |
| VT | 0.031 | 0.033 | - | -0.111 | -0.140 | -0.348 | -0.151 | -1.467 | -1.538 | -0.987 | -0.993 | -0.937 | -0.945 |
| ANN | 0.034 | 0.034 | 0.038 | - | -0.154 | -0.319 | -0.141 | -1.431 | -1.522 | -0.934 | -0.944 | -0.893 | -0.893 |
| KUP | 0.037 | 0.039 | 0.041 | 0.043 | - | -0.363 | -0.191 | -1.418 | -1.558 | -0.934 | -0.943 | -0.895 | -0.889 |
| SYT | 0.054 | 0.057 | 0.062 | 0.061 | 0.065 | - | -0.086 | -0.901 | -1.650 | -0.360 | -0.406 | -0.306 | -0.313 |
| YTAK | 0.033 | 0.034 | 0.036 | 0.039 | 0.042 | 0.045 | - | -1.192 | -1.511 | -0.740 | -0.723 | -0.701 | -0.690 |
| POW | 0.116 | 0.121 | 0.132 | 0.129 | 0.127 | 0.072 | 0.100 | - | -2.111 | -0.787 | -1.000 | -0.780 | -0.785 |
| NM | 0.125 | 0.125 | 0.136 | 0.132 | 0.136 | 0.135 | 0.121 | 0.198 | - | -2.058 | -2.272 | -2.056 | -2.051 |
| MON | 0.113 | 0.116 | 0.129 | 0.122 | 0.123 | 0.045 | 0.089 | 0.072 | 0.187 | - | -0.160 | -0.059 | -0.060 |
| NZ | 0.125 | 0.128 | 0.142 | 0.135 | 0.137 | 0.056 | 0.101 | 0.088 | 0.198 | 0.036 | - | -0.144 | -0.138 |
| T136 | 0.112 | 0.115 | 0.129 | 0.123 | 0.125 | 0.042 | 0.089 | 0.070 | 0.186 | 0.024 | 0.036 | - | -0.007 |
| E26 | 0.112 | 0.115 | 0.129 | 0.122 | 0.124 | 0.042 | 0.089 | 0.071 | 0.186 | 0.024 | 0.036 | 0.020 | - |

**Breadth.** `investigations/lineage_breadth.py` reads the QC VCF directly and reports, for each autosome, the mean
opposite-homozygote rate (GQ ≥ 20, DP ≥ 8). Rerun from the repo root with
`python3 species/mustela-erminea/investigations/lineage_breadth.py`.

| Comparison | All autosomes | Per-chromosome range |
|---|---|---|
| East to East (BC, REV, VT, ANN, KUP) | 0.034 | 0.029–0.041 |
| Eurasia to Eurasia (MON, T136, E26) | 0.022 | 0.018–0.029 |
| NZ to Eurasia | 0.034 | 0.029–0.044 |
| East to Eurasia | 0.117 | 0.099–0.136 |
| NM to Eurasia | 0.182 | 0.169–0.195 |
| NM to East | 0.127 | 0.110–0.140 |
| POW to Eurasia | 0.068 | 0.053–0.092 |
| POW to East | 0.120 | 0.089–0.161 |
| SYT to Eurasia | 0.041 | 0.028–0.062 |
| SYT to East | 0.058 | 0.038–0.080 |
| YTAK to Eurasia | 0.086 | 0.052–0.115 |
| YTAK to East | 0.035 | 0.029–0.050 |

- **East and NM.** On every autosome they are 3–5 times further from the Eurasian M. erminea than either group is from
  itself, and the ranges never overlap.
- **POW.** The margin is narrower but present on every chromosome: POW to Eurasia is at least 0.053, against at most
  0.044 for NZ to Eurasia. It holds at DP ≥ 10 (IBS0 0.070–0.071 to T136, E26 and MON). POW is shallow (8.9×) and has
  low heterozygosity (pipeline F 0.65).

**Alternatives checked.**
- Batch: MON was sequenced in the same P1 HiSeq/TruSeq batch as the East samples, yet groups with the NovaSeq PCR-free
  T136 and E26 (IBS0 0.024).
- Depth: BC at 62× and KUP at 13× behave alike; the dp10_gq20 and transversion-only matrices give the same picture.
- Mapping: every sample was mapped to the same reference.
- Kinship: no close pairs (below).
- Hybrid ancestry: P2 finds at most 2.3% local admixture in the East samples and NM.

**Call (interim).** Under the rules (SPEC 6.1.2 direct identification, NCBI naming):
- BC, REV, VT, ANN, KUP and NM are `other species: Mustela richardsonii`.
- POW is `other species: Mustela haidarum`.
- All fail QC and leave the diagnostic cohort.

Confidence:
- **High** for the five East samples.
- **Moderate to high** for NM: it is as far from the East samples as they are from Eurasia, so its name rests on the
  sources.
- **Moderate** for POW: narrower genetic margin, at low depth.

**Why open.** The mechanics are settled by the rules. Whether this dataset's focal taxon is *M. erminea* in the strict
sense (following the split) or in the broad sense is a project-level choice with large effect:
- 7 of 13 samples fail, and 2 more are withheld as hybrids.
- The museum and BioSample names remain *M. erminea*, and P3 could not be read.

The interim answer applies the split. If Tim keeps the broad sense, these nine samples would pass, with lineage notes
(SYT and YTAK as admixed between lineages); the kinship cohort, default cohort and populations would then need rebuilding.

## Hybrids: SYT and YTAK (DEC2; POLICY 28, 48)

**Question.** Recent crossing (named hybrid flag) or scattered or historical introgression (`introgression:` note)?

**SYT (SAMN08874298).**
- P1: ADMIXTURE K=3 gives 66% East and 34% Beringia; f3 Z -48.66; MixMapper date 0 years; P1 describes "contemporaneous"
  gene flow along the Alaska-Yukon border.
- P2: global admixture of 34.3%; its PCA places SYT between the clusters, nearer *M. erminea*.
- Our data:
  - IBS0 is intermediate between the two groups (0.041 to Eurasia, 0.058 to East).
  - The per-chromosome values alternate between the two parental levels: SYT to Eurasia ranges 0.028–0.062 and
    SYT to East 0.038–0.080 per chromosome, and the two are anticorrelated (the independent reviewer computed r = -0.65).
    Whole chromosomes leaning one way is what a cross a few generations back produces.
  - SYT has the highest heterozygosity in the cohort: filtered F -0.16 in the final run, 0.06 in the exploratory run.
- Call: recent crossing, high confidence.

**YTAK (SAMN08874302).**
- P1: 74% East and 19% Beringia; date range 0–394,000 years; the admixture graph places YTAK as admixed from East and
  "an unsampled ancestor".
- Our data:
  - Overall YTAK is East-like (IBS0 0.035 to East, the same as within East).
  - It is nearer to Eurasia than the East samples are (0.086 against 0.117).
  - The excess sits on particular chromosomes (to Eurasia: 0.052 on CM020584.1 and 0.060 on CM020580.1, against 0.115
    on CM020586.1).
  - Heterozygosity is high (filtered F -0.15).
- Call: a backcross towards the East lineage, moderate confidence. It is shallower (11×), absent from P2's nuclear set,
  and has no GenBank record.

**Alternatives.** Mixed DNA is not supported in either animal:
- ordinary allele balance (ab_low_tail 0.010 and 0.015, private_ab_out 0.015 and 0.023);
- ordinary heterozygote Ti/Tv (2.15 and 2.07).

YTAK's species is not identified independently (no record, not in P2's nuclear set), and SYT, although P2 lists it under
*M. richardsonii*, carries a third of Beringian ancestry. Neither is clearly separated from the focal species, so neither
gets `other species`.

**Result.** Under the DEC1 interim both carry `flag: hybrid between Mustela erminea and Mustela richardsonii`. They pass
QC, are withheld from the default cohort and are projected in PCA. A window-level analysis showing only short scattered
tracts would turn this into an `introgression:` note.

## Genome sample SAMN12611999: data type and QC (DEC3; POLICY 11, 32, 54)

- **Data type.** The only sheet run, SRR25745556 (library mMusErm1_10X_2), belongs to experiment SRX21468846, titled
  "Mustela erminea whole genome sequencing with 10X linked reads" (D3, D4). The umbrella project describes 10X Genomics
  libraries (D6). That is whole-genome linked-read wording, so `WGS: 10x` by record.
- **Reviewer calls.**
  - REV1's manual fail ("aberrant correlation between missingness and coverage") judges missingness against depth.
    The 10x exception removes it ("aberrant" names a specific problem here, so it is not counted separately).
  - REV2's manual flag ("10x genome sample") names no QC problem.
  - REV2 accepted, and REV1 rejected, the tool proposal qc:f_miss>0.2. The acceptance is missingness on 10x data and is
    listed as uncounted (POLICY 54).
- **Result.** Criterion 3 is not met, and the sample passes the rule criteria (F_MISS 0.23 < 0.5; depth 21.1×).
  Without the 10x reading it would fail on a fail plus a flag, so the call rests on the library evidence, which is
  direct.

## Genome sample DNA quality (DEC4; POLICY 23, 39, 47)

**Observation.** Values from the final cohort of six; the exploratory 13-sample run gave the same picture.

| Measure | Genome sample | Other five cohort members |
|---|---|---|
| ab_low_tail | 0.087 | 0.009–0.015 |
| private_ab_out | 0.180 | 0.012–0.023 |
| shared_ab_out | 0.032 | 0.012–0.020 |
| heterozygote Ti/Tv | 1.77 | 2.07–2.20 |
| skewed-heterozygote Ti/Tv | 1.33 | 1.86–2.11 |
| ab_shift | 0.085 | 0.002–0.009 |
| filtered calls | 51,767 | 59,123–89,555 |

- The anomaly is concentrated in private heterozygotes.
- The ab_shift is spread evenly across partners (top_excess 0.003), not tied to any one partner.
- F_MISS is 0.23 at 21×.
- The skew is spread over all 21 autosomes: per-chromosome skew fraction 0.40–0.50, against 0.27–0.38 for MON at a
  similar depth.

**Damage.** Not indicated. In substitutions.tsv the skew excess is largest in transversions (T>A 0.53, C>G 0.47, C>A 0.46)
and smaller in C>T (0.37) and T>C (0.34). There is no C>T-specific private excess. The tissue is a recent frozen sample (BioSample store_cond frozen).

**Mixture.** Not supported. A second stoat's DNA would add reads of the other allele at homozygous sites. This sample has
the lowest c_hom in the cohort (0.0001; others 0.0009–0.0013), and its hom_mixed (0.00016) is ordinary. The imbalanced
heterozygotes are private, low-ALT-fraction and transversion-rich, not shared-site. The directed shift arises because
these private low-fraction heterozygotes fall in the partner-hom-REF split for every partner.

**After filtering.** Filtered F is 0.21, against 0.22–0.25 for the Eurasian peers, and het_ratio is 0.99. Filtered
kinship to the Eurasian peers (IBS0 0.036–0.037) is ordinary for a British-origin animal against Asian ones. The
transversion-only heterozygote rate is slightly higher than the filtered rate (+0.008, the only positive value), so a
small residue of spurious heterozygotes survives the filters. The independent reviewer estimated about 5%.

**Comparison limits.** There is no protocol-matched comparison: this is the only 10x sample. Missingness and allele
balance distortions are known for linked-read libraries, but this review does not test that cause.

**Call.** Pass with notes: `DNA quality note: raw calls show excess allele-imbalanced private heterozygotes with low Ti/Tv
(10x library), most removed by standard filters`.
- Concern was considered. Standard filters leave ordinary heterozygosity and kinship, so further investigation is
  unlikely to change ordinary use.
- The sample is never a default-cohort candidate anyway (genome individual, POLICY 38).
- Moderate confidence; the independent reviewer agreed and called concern "defensible" only if the filter
  sensitivity is weighed more heavily.

## Kinship calibration (DEC5; POLICY 25, 34, 41)

**Final run.**
- The primary panel holds 21 autosomes. X (CM020589.1) and Y (CM020590.1) are separate and behave as expected: males
  show about half relative X depth and called Y; females show about 96% missing Y.
- Recorded sexes all agree with the depth pattern.
- The six-sample cohort is SYT, YTAK, MON, NZ, T136 and E26. Seven samples were excluded as other species
  (kinship/excluded.tsv).

**Exploratory 13-sample run.** Same-lineage unrelated pairs give IBS0 0.020–0.024 among the Asian *M. erminea* and
0.029–0.043 within the East clade. Between-lineage pairs give 0.07–0.20. KING is negative everywhere because the cohort
mixes divergent lineages.

**Closest pairs.**
- T136–E26 (both Sakha): filtered KING -0.026, IBS0 0.0205, 1,815 opposite homozygotes over 88,656 sites. That compares
  with 1,831–1,863 to MON. Against an Eurasian-only background (MON, T136, E26, NZ) in the exploratory run, k0 was 0.92.
  Parent-offspring would show near-zero opposite homozygotes and full siblings about a quarter of background.
  Call: unrelated or distant, high confidence.
- BC–REV (exploratory run): KING -0.016, IBS0 0.029, k0 1.02 against an East background. Unrelated.
- SYT–YTAK: KING -0.098, raised by their shared admixed ancestry; IBS0 0.045 equals SYT's IBS0 to MON. Unrelated.

**Robustness.**
- The whole panel (kinship/whole) and the dp6_gq20 and dp10_gq20 settings change no ranks.
- The whole panel's lowest IBS0 is T136–E26 at 0.023.
- The transversion-only medians move with the filtered ones.

**Leads and calls.**
- No whole-row shifts apart from the genome sample, which carries almost no homozygous ALT calls by construction (its
  pair values are compared only among its own partners).
- No documented relationships and no shared identifiers.
- All 13 reviewed pairs are `unrelated or distant`. No cohort restrictions.
- No sample lacks kinship information: each cohort member has 5 scorable partners.

## Provenance (DEC6, DEC7; POLICY 9)

**SYT and YTAK.**
- P1 calls SYT "Southern Yukon Territory" and YTAK the "northern Yukon-Alaska border".
- The museum records and BioSample coordinates place SYT on the North Fork of the Klondike River (64.03 N) and YTAK
  52 km NW of Whitehorse (60.95 N), on trapline RTC283.
- P1's Table 9 volumes fix which voucher is which run, so the specimens are not swapped. The genetics also fit the
  records: the northern animal (SYT) carries more Beringian ancestry.
- Call: record localities used, with P1's labels kept in location_notes.

**REV.**
- The BioSample, P1 and P2 give Revillagigedo Island. The museum record gives "Southern Mainland Coast circa Boca de
  Quadra, Ketchikan Quad".
- Both records carry the point 55.0833, -131.7833 (museum uncertainty 10 km), a coarse georeference. I did not geocode
  either name, and the point cannot be tied to either place.
- Call: location "USA: Alaska" only, with no coordinates. Low stakes under the DEC1 interim (the sample fails as other
  species).

**Others.**
- BC has no coordinates in any source; the museum locality is "jims mountain".
- T136 and E26 have no coordinates.
- All other localities and coordinates agree between BioSample and museum record.

## BioProject PRJNA1008644 (DEC8)

- No paper reports generating the mMusErm1 sequence data; Europe PMC hits are reuses of the assembly.
- The umbrella project PRJNA562223 is the parent in both ENA records. It states a G10K-VGP publication embargo.
- The run project's own description is silent, so `unpublished` rests on the umbrella's statement.

## Default cohort (POLICY 14, 38, 41, 43)

Six samples pass QC, all wild. They are out of the default cohort for these reasons:
- SYT and YTAK: hybrid flags (DEC2).
- NZ: genome individual (POLICY 38).

The remaining three, MON, T136 and E26, are unrelated and all selected. None is haploid-like: filtered F is 0.25, 0.22
and 0.22.

**Limitation.** Three animals from two regions (Mongolia and Yakutia) sample only the Asian part of *M. erminea*'s range.
No European wild animal is in the dataset; the British-origin New Zealand animal is the reference.

**PCA.** The report PCA would fit only four samples (MON, T136, E26, NZ) and give three axes of near-equal variance,
each separating one animal, so it is left out of figures.tsv.

## Populations (DEC9; POLICY 42)

Populations follow P1's refugial clades and P2's *M. erminea* cluster, which our IBS0 structure reproduces:
- Asian *M. erminea* (Beringian lineage): MON, T136, E26.
- East: five samples.
- West: NM.
- North Pacific Coast island: POW.

The two admixed animals are left unassigned, as is the New Zealand animal (a single British-origin animal; P2 leaves
European *M. erminea* unresolved). Membership is independent of QC.

## Independent review

A separate reviewer was given the rules and evidence without my answers. Its readings:
1. **North American samples.** `other species: Mustela richardsonii` for BC, REV, VT, ANN, KUP (high confidence) and NM
   (moderate to high); `other species: Mustela haidarum` for POW (moderate). If the POW record were judged too thin, the
   fallback would be `flag: genetically divergent`.
2. **SYT and YTAK.** Named hybrid flag for both, recent crossing (SYT high confidence, YTAK moderate).
3. **Settled or open.** Record DEC1 as `open` with this interim, because the strict-or-broad taxon choice is
   project-level.
4. **Genome sample.** `WGS: 10x` justified (I confirmed that SRR25745556 maps to SRX21468846 in D3); no counted reviewer
   calls; pass with notes, not concern (moderate).
5. **Relatives.** No first-degree pairs or duplicates (high).
6. **Localities.** Use the museum localities for SYT and YTAK; do not publish REV's point.

I followed all six. There were no disagreements.

## Sign-off

- **Date and reviewer.** 2026-12-22, v2-b80. Fresh review under SPEC 0.2 against baseline commit `d429668`.
- **Sources checked.**
  - Papers: P1 (full text and Supplementary Information) and P2 (full text and all supplements).
  - Records: ENA run reports, experiment and project records (D1-D6); MSB museum records via GBIF (D7); GenBank voucher
    records (D8); NCBI Taxonomy (D9); Dryad metadata (D11).
  - Searches: Europe PMC accession and keyword searches for all three BioProjects.
- **Gaps.**
  - P3 (Colella et al. 2021, the species revision) was not obtained (HTTP 403); only its abstract (D10) was read.
  - No source paper exists for the mMusErm1 10x run.
  - P2 gives no capture details for T136 and E26.
- **Independent check.** A separate reviewer assessed species identity, hybrids, the open/settled question, the genome
  sample's data type and DNA quality, and relationships. It agreed with every call; details are under "Independent
  review". DEC1 needs a human decision.
- **Counts.** Sequenced 13; QC pass 6; passing wild 6; default-cohort candidates 3; selected 3 (MON, T136, E26).
- **Open decisions.** DEC1 (whether to follow the 2021 split of *M. erminea* sensu lato). Its interim fails 7 samples
  as other species and flags 2 as hybrids.
- **Validation.** `python3 src/validate.py mustela-erminea`: 0 errors, 0 warnings.
- **Report.** `report.html` and `papers.md` were rebuilt and inspected: usable count and funnel, collections by
  source, decisions, QC reasons, figures (map, heterozygosity, qc, relatedness; PCA omitted, see "Default cohort"),
  populations and reanalysis notes.
