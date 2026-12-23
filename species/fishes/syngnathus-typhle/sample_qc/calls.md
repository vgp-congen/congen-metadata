# Judgement calls: Syngnathus typhle

Fresh review by v2-b56, 2026-12-22, from the sources (SPEC 0.2, POLICY rulings to 55). There are no
reviewer calls or tool-proposal responses in `reviews.json`, so criterion 3 is never met. All 26
samples pass the fixed criteria: F_MISS 0.023-0.081, mean depth 8.5-150.6x.

## Sources and sample type (DEC1-DEC4)

All three BioProjects link to their source paper through a data statement (`bioprojects.tsv`), so
there is no `sample_match`.

**PRJEB48726, 24 samples (P1, DEC1).**
- **Type.** The fish are beach-seine catches from natural eelgrass populations ("Individual fish were
  immediately killed upon catch"), so they are `wild` on a `paper` basis. No captive alternative is
  credible.
- **Place.** Each place comes from the BioSample `description`, which names the locality. P1 places
  the study in southern Norway, which supplies the country.
- **Manger.** The record says Manger where P1's eighth WGS locality is "Bergen". I matched them by
  elimination: the other seven localities correspond one to one. The record name is kept, a
  `location_notes` entry names Bergen, and `attention` flags the mismatch.
- **Coordinates.** None are available. Station coordinates are probably in the Dryad metadata
  (D4), which returned HTTP 401/403; that is the only missing source that could add provenance
  detail.

**SAMEA5563360, Roth et al. 2020 genome specimen (P2, DEC2).**
- **Type.** SI Table S1 gives "Strande, Baltic Sea, Germany" with degrees-minutes-seconds
  coordinates and 16.06.13, which matches the BioSample date. The SI says specimens were "collected
  nearshore with handnets or at local fish markets". The row names a shore site rather than a
  market, and pipefish are not sold as food, so the specimen is `wild` on a `paper` basis.
- **Coordinates.** The DMS values convert to 54.4317, 10.1708.
- **Data.** The sheet takes only the 180 and 300 bp paired-end libraries. Their yields (35.08 and
  37.21 Gbp) match the paper. The mate-pair libraries of the same BioSample are not on the sheet, so
  the data are plain `WGS`.
- **Not a genome sample here.** This specimen underlies the earlier assembly GCA_901007915.1, not the
  mapped GCA_048301445.1, so it is not a genome sample. This is noted in `attention`.

**SAMN14333275, DNAmark voucher DM176 (P3, D1, DEC3).**
- **Specimen match.** The museum record GBIF 4464379258 carries otherCatalogNumbers P2395517, which
  matches isolate ZMUCP2395517. The collector (Møller) and year (2017) also agree.
- **Place and type.** The record gives "Denmark, Øresund, Helsingør Nordstrand" on 2017-08-31. That
  makes it a field-collected shore specimen: `wild` on a `record` basis, with that place and the
  BioSample coordinates.
- **Unread table.** P3's per-specimen Table S1 was not obtained (Wiley bot check), so the paper's own
  row for DM176 is unread.
- **Data.** Genome skimming is low-coverage shotgun sequencing, so `WGS`. SRA selection "PCR" refers
  to library amplification.

**Pooling (DEC4).** None of the three studies combined DNA from several animals. Each BioSample is
one fish.

## Kinship panel (DEC5)

- The assembly has 22 chromosomes, CM107665.1-CM107686.1 (chr1-chr22), with no sex-chromosome label.
  This matches 2n=44 (P4, citing Vitturi et al. 1998). CM107687.1 is the mitogenome.
- P5 found no sex-differentiated region in S. typhle and notes that none is known in the genus. Their
  assembly was fragmented, though, and the reference specimen's sex is unknown.
- 24 of 26 sheet samples are recorded male, and the other two have no usable sex. The cohort
  therefore cannot test sex linkage, so I used `nuclear` mode with no sex-linked set.
- The whole-panel run differs from the primary run only by unplaced scaffolds. Pair KING changes by
  at most 0.0005.

## Kinship calibration (DEC6, POLICY 25)

Reviewed in `kinship/kinship.html` and the tables behind it.

- **Overall distribution.** Filtered KING has a median of -0.071 over 325 pairs, and the maximum is
  0.034. Between-region pairs are strongly negative, from population structure: Skagerrak-west
  median -0.10, and Egersund against other western sites -0.12. Within-site pairs have a median of
  -0.016 (interquartile range -0.030 to -0.002).
- **Close relatives.** There are no candidates. No pair approaches the range expected for first or
  second degree; IBS0 is at least 0.026 for every pair.
- **Duplicates.** There are none. All 25 partners of every sample are scorable.
- **Sensitivity.** The same pairs lead under `dp6_gq20`, `dp10_gq20`, `gatkonly`, `site` and `raw`.
  For F the Spearman correlation between `filtered` and `gatkonly` is 0.91. The GATK hard filters
  remove 10.9% of sites (POLICY 55), and that does not change the leads.

Two effects raise KING without kinship.

1. **Chromosome 5 haplotype.** Five Skagerrak fish carry it: SAMEA10921745 (SYN66), SAMEA10921749
   (SYN68), SAMEA10921759 (SYN90), SAMEA10921763 (SYN93) and SAMEA10921767 (SYN248).
   - Their CM107669.1 het rate is 0.284-0.296. All 21 others fall between 0.138 and 0.187, while
     their other chromosomes are ordinary (0.18-0.19). That fits heterozygosity for a divergent,
     probably structural haplotype; no homozygote for it was sampled.
   - It produces most of the positive pairs (SYN66-SYN68 0.027, SYN68-SYN248 0.025, and others). It
     lowers the carriers' filtered F (0.023-0.057) and drives axis 3 of the GenomeArk and report PCAs.
   - **Region check.** `kinship.py --check-region CM107669.1 --focus SAMEA10921745 SAMEA10921749`
     omits the chromosome for all 26 samples, keeping 81,267 of 87,426 passing sites. SYN66-SYN68 KING
     drops from 0.0271 to 0.0049, with shared heterozygotes 2084 to 1711 and opposite homozygotes 890
     to 829. SYN66's filtered F moves from 0.028 to 0.065, close to the Skagerrak median.
   - **Differentiation.** `investigations/chr5_haplotype.py` compares carriers with the other Skagerrak
     fish. CM107669.1 gives 0.24, against 0.098-0.112 on the other 21 chromosomes. An arbitrary split
     of the same 12 fish gives 0.081-0.108 everywhere.
   - All carriers are male, as are all but one of the non-carriers, so this is not sex linkage.
   - It is biology, not a quality or kinship problem. I put it in `attention` for the five, and
     not in notes.
2. **SAMEA10921795 (SYN56) row shift.** Its KING is raised against every partner (see DNA quality
   below). It is the highest-KING partner of seven western fish, and it gives the cohort's highest pair, with
   SAMEA10921789 (0.034, DEC13).
   - Against that pair stand three observations. IBS0 (0.0278) lies within SYN56's values with its
     own site mates (0.0261-0.0289). Hetconc is ordinary. The two fish come from Manger and
     Ålesund.
   - The directed allele-balance shifts do not single either fish out as the other's source. SYN56's
     shift against SYN51 is 0.092, within its own range of 0.069-0.098. SYN51's shift against SYN56
     is 0.061, its median.
   - I read the pair as `unrelated or distant` with moderate confidence. The independent reviewer
     reached the same reading.

All 28 reviewed pairs are `unrelated or distant`, with no cohort effect. Confidence is high for all
except the eight pairs that involve SYN56, which I set to moderate.

## DNA quality (DEC7, DEC8, DEC9; POLICY 23, 47)

**Comparison group.** `knutsen2022_wgs` holds the 24 PRJEB48726 samples: one protocol (TruSeq
PCR-free, HiSeq 2500), 8.5-12.8x. The full cohort, the west coast, the Skagerrak and the site groups
are in `kinship/qc_comparisons.tsv`.

### SAMEA10921795 (SYN56, Ålesund): pass with concern (DEC7)

**Observation.** Values below are against the 24-sample protocol group, with scaled-MAD departures
in brackets.
- **Allele-balance shift.** 0.084 against a median of 0.034 (+8.7). It is raised against all 25
  partners (0.069-0.098), with a gap of only 0.003 to the second partner, so no donor in the cohort
  is implied. Its three Ålesund site mates have 0.026-0.044.
- **High-ALT tail.** 0.043 against 0.013 (+9.2). At DP≥15, 43 of 1,110 heterozygotes have ALT ≥85%,
  where about 9 are expected from pooled peers. The 10-15% bin is also raised (5.3% against 3.2%).
  The central allele-balance window (`ab_mid` 0.605) is ordinary for its depth.
- **Homozygotes.** Other-allele reads rise with cohort allele frequency: `c_hom` 0.0040 against
  0.0011 (+6.6). In `hom_bins.tsv` the excess runs across frequency bins 9-18 (0.0016-0.0083 against
  peer medians of 0.0005-0.0018), so it does not come from a single bin.
- **Heterozygosity.** `het_ratio` is 1.10 (+2.6), and filtered F is -0.018, the only negative value
  (-2.4). The filtered het rate is about 7.5% above peers.
- **Breadth.** The raw het rate is above the peer median on all 22 chromosomes (0.185-0.226 against
  0.171-0.202), and the skewed fraction is higher on 19 of 22. CM107669.1 is ordinary for SYN56. No
  single region drives the signal, so the conditional region check is answered by the chromosome
  table.
- **Damage.** There is none. Ti/Tv is 1.29 for all heterozygotes and for skewed ones alike. The C>T
  skew fraction (0.444) rises with the overall skew.

**Prediction and checks.** If a second DNA source of the same population were present at a low
fraction, I would expect three things: heterozygotes skewed toward ~10-15% and ~85-95% ALT;
other-allele reads at homozygotes that scale with the other allele's population frequency; and a
modest heterozygote excess raising KING with every partner. All three are seen.

The alternatives do not account for it:
- **Depth.** At 9.2x it is mid-group, and peers at 9.0-9.3x have high tails of 1.3-1.5%.
- **Protocol or batch.** It shares the same library protocol as its peers. The run records carry no
  lane identifiers, so a lane effect cannot be tested.
- **Population.** Its Ålesund site mates are ordinary.
- **True heterozygosity.** Genuinely higher heterozygosity, for example an admixed migrant, would not
  skew allele balance or produce frequency-dependent reads at homozygotes.
- **Region.** The signal is genome-wide.

Brood-pouch embryos are a conceivable source, but sampling was in September-October, after the
brooding season (P1). I do not claim a cause.

**Why not fail.** The direct evidence rests on tens to a few hundred informative sites drawn from a
DP≥15 subset of a 9x sample. The genotype-level effect is modest (about 7-10% more heterozygotes),
and no documented problem exists. Whether ordinary use is unreliable is therefore not yet
established. Further read-level work could settle it, which is the definition of the middle
category.

**Next check.** Measure REF-read fractions at SYN56's homozygous-ALT calls, binned by cohort
frequency, in the full unthinned call set or BAM. Also pile up mitochondrial reads for a minor
second haplotype; the QC VCF has only 6 mitochondrial sites and no SYN56 heterozygote there. Compare
both with depth-matched Ålesund and Stavanger peers. I could not run this here: the machine has no
htslib tools, and the check would not change the outcome category unless it showed a clear
minor-contributor fraction.

**Effect.** The sample keeps `low_quality = no`, gets the concern note, leaves the default cohort and
is excluded from the report PCA fit.

**Independent review.** The Fable reviewer saw the evidence and rules without my call. It reached
"pass with concern" with moderate confidence on the same reasoning, and proposed the same next
check. There was no disagreement.

### SAMEA10921789 (SYN51, Manger): pass with a DNA quality note (DEC8)

**Observation.** The signal runs in the same direction as SYN56's at about half the size:
- `ab_shift` 0.060 (+4.6).
- High tail 0.038 (+7.6): 22 of 785 heterozygotes at ALT ≥85%, about 7 expected.
- `c_hom` 0.0025 (+3.1), but the read-level other-allele rate is ordinary (169 of 371,443 reads,
  4.5e-4).
- `hom_mixed` is slightly raised.
- No heterozygote excess: `het_ratio` 1.06 and filtered F 0.019, both within about 1.5 MAD. Its het
  rate is among the top two on only 4 of 22 chromosomes.
- Its strongest directed shift is against SAMEA10921749 (Sogne), with a gap of 0.011. The reverse
  direction is weak (0.054), so no specific source is indicated.
- It is the only Manger sample, so there are no site mates. The west-coast group is the nearest
  comparison.

**Call.** I first leaned toward a concern, because the allele-balance departure is clearly beyond
the rest of the group. The independent reviewer favoured a note, on the ground that no
genotype-level consequence is shown. I agree: the standard for a concern is a credible risk that
could change use, and here heterozygosity and kinship are ordinary.

**Effect.** The sample keeps `low_quality = no` with the note, so it publishes as `pass with notes`.
It stays in the default cohort. `attention` asks for re-examination if the SYN56 follow-up confirms
a second DNA source. I record the initial disagreement here.

### All other samples: pass (DEC9)

- **Egersund (SYN3, SYN4, SYN5).** These have the highest filtered F (0.139-0.155) and the lowest
  median KING. That is consistent across the site and with P1's lowest diversity (HE 0.0626 at
  Egersund), so it reflects the population, not DNA quality.
- **Chromosome 5 carriers.** Their low F is the haplotype (above).
- **SAMEA5563360 (150x).** This sample has the cleanest allele-balance values.
- **SAMN14333275.** A museum voucher collected fresh in 2017: Ti/Tv 1.25, C>T skew fraction 0.367
  (cohort median 0.378) and the second-lowest allele-balance shift, so it shows no damage signal.
- **SYN68 (SAMEA10921749).** It has a mild high tail (+3.3) and nothing else, so it needs no note.
- **SYN54 (SAMEA10921777).** Two of six mitochondrial QC sites are called heterozygous. The support is
  too small to read, and its nuclear diagnostics are ordinary.
- No sample has F above 0.70 or below -0.15.

## Default cohort (DEC11)

**Result.** 25 of 26 samples are selected. All 26 are wild and pass QC, and only SAMEA10921795 is
withheld (DNA quality concern). There are no separate links. The mapped genome individual and its
parents are not on the sheet, and no animal reaches filtered F 0.90.

**Coverage.** The cohort covers eight Norwegian localities (two to four fish each), Kiel Fjord and the
Øresund. By population it holds 8 Western Norway fish (one excluded), 3 from Egersund and 14 from the
Skagerrak and Danish Straits.

**Limitations.**
- The chromosome 5 haplotype should be considered in any analysis that treats PCA axes or F at face
  value.
- The Kiel specimen is sequenced at 150x against about 9x for the rest. That matters for
  depth-sensitive statistics.

## Populations (DEC12, POLICY 42)

**Western Norway (9) vs Skagerrak.** P1 separates western from Skagerrak samples and found a western
demographic decline. In the report PCA, axis 1 separates the same two sides.

**Egersund (3).** It has its own axis (report PC2) and is "somewhat of an outsider" in P1. Its KING
with the other western sites (-0.12) is as low as across the Skagerrak/west break (-0.10). I
therefore kept it apart rather than merging it into Western Norway. Merging would hide a
differentiation as large as the major break. The three fish are not close kin, so the split is not
family sampling.

**Kiel and Øresund joined to the Norwegian Skagerrak (14).**
- **Øresund.** P4 places Helsingør in a Danish Straits cluster that reaches Kristineberg on the
  Swedish Skagerrak.
- **Kiel.** P4 did not sample Kiel, which lies within the cluster's western-Baltic range
  (Guldborgsund), so including it is extrapolation.
- **Genetics.** In this cohort the Kiel and Øresund samples are mutual closest partners. They sit
  among the Skagerrak fish on report PCA axes 1 and 3. Their KING with the Skagerrak fish (medians
  -0.040 and -0.058) is near the within-Skagerrak value (-0.034).
- **Alternative.** A narrower "Norwegian Skagerrak" population plus an unassigned or two-sample
  "Danish Straits" group is also defensible. I chose the broader group because the genetics show no
  break.

**Within-Skagerrak axis 3.** It is the chromosome 5 haplotype, not a population boundary.

**Western internal structure.** Report PC4 runs as a Stavanger-Manger-Ålesund gradient, kept within
Western Norway.

## Report figures

- **PCA**, coloured by population. Axes 1-2 show the regions and Egersund; axes 1-3 show the
  haplotype.
- **Heterozygosity** with a pipeline-F comparison. It shows Egersund's homozygosity and SYN56's
  excess.
- **QC**, for depth and missingness.
- **Map left out.** Only 2 of 26 samples have coordinates.
- **Relatedness left out.** No relative is excluded.

## Sign-off

2026-12-22, v2-b56. Fresh review under SPEC 0.2 from baseline commit `d429668`, with POLICY rulings up
to 55 applied.

**Sources checked.**
- P1, Knutsen et al. 2022: full text and supplement. It is the source of PRJEB48726 by data statement.
- P2, Roth et al. 2020: full text and SI Appendix. It is the source of PRJEB32126 by data statement.
- P3, Margaryan et al. 2021: article only. It is the source of PRJNA607895 by data statement.
- P4, Drewalowski et al. 2026 preprint: used for the assembly and population structure.
- P5, Dubin et al. 2025: used for sex chromosomes.
- D1: the GBIF/NHMD record of voucher P2395517.
- D2: ENA run and sample reports.
- D3: the NCBI assembly sequence report.

**Remaining gaps.**
- P3 Supporting Tables S1/S2, the DM176 specimen row: not obtained, Wiley bot check.
- D4, the Dryad ddRAD metadata of P1, which may hold station coordinates for the 24 Norwegian fish:
  not obtained, HTTP 401/403.
- Vitturi et al. 1998, the karyotype: cited only through P4.
- No coordinates exist for the 24 PRJEB48726 samples.

**Independent check.** A Fable reviewer read the DNA quality and kinship evidence and rules without
my calls.
- It agreed on pass with concern for SAMEA10921795.
- It agreed on unrelated for SAMEA10921789-SAMEA10921795.
- It independently found the chromosome 5 haplotype.
- On SAMEA10921789 we first differed: I leaned to a concern and it favoured a DNA quality note. I
  adopted the note (DEC8).

**Outstanding review need.** The read-level follow-up for SAMEA10921795 named in its concern note. If
that confirms a second DNA source, SAMEA10921789 needs the same test.

**Counts.**

| Stage | Count |
|---|---|
| Sequenced | 26 |
| QC pass | 26 |
| Passing wild | 26 |
| Candidates | 25 |
| Selected | 25 |

**Decisions.** Open decision IDs: none.

**Validation.** `validate.py` gives 0 errors and 0 warnings.

**Report inspection.** I inspected the generated `report.html` and `papers.md`:
- Usable counts trace from 26 to 25.
- The collections table, source links and decisions are as intended. Decisions show 12 current,
  with DEC10 as history of DEC13.
- The PCA has 25 fitted, with SAMEA10921795 omitted as a concern.
- The heterozygosity and QC figures, the populations and the notes are as intended.
