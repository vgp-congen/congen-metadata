# Judgement calls: Megaptera novaeangliae (humpback whale)

Fresh review under SPEC 0.2 by v2-b72, 2026-12-22. Decision IDs refer to `decisions.tsv`.

Sixteen sheet samples: 12 historical bones from the Grytviken whaling station (PRJNA1250286, P1), the
Gulf of Maine female "Salt" (PRJNA509641, P2), the Árnason cell-culture whale Mno_8087 (PRJNA389516, P3), DNA Zoo
Sample2559 (PRJNA512907) and isolate "Z 145207" (PRJNA1018098). Every BioProject with a paper is linked by its data
statement; no `sample_match` links. The last two have no paper (`none found`).

## Sources and sample links

- **PRJNA389516 / SAMN07201759.** P3's data statement names PRJNA389516. P3 calls its only humpback "Mno00"; SRA
  calls the run and BioSample "Mno_8087". The match rests on there being one humpback in both the paper and the
  project, with read length (125), platform (HiSeq 2000) and reads (549.0 M in P3 vs 540.4 M in the sheet run, 1.6%
  fewer) agreeing (DEC14). Confidence high.
- **PRJNA509641 / SAMN10585801.** P2 prints the BioSample as SAMN1058501; name "Salt", adult female, project and
  libraries match SAMN10585801. Typo, not a different animal.
- **PRJNA1250286.** The 12 sheet isolates are exactly P1's Table S1 rows, matched by name. P1 gives no per-sample
  reads; its final depths (3–7×) are about half the pipeline's mean depth (7.2–15.6×), as expected after aDNA
  trimming, filtering and P1's higher duplicate fractions. The ranking broadly agrees.
- **PRJNA512907, PRJNA1018098.** No paper found after accession, title-word, author and record searches
  (`bioprojects.tsv:searched`).

## Sample type

- **Historical bones, SAMN47936822–SAMN47936833 (DEC6): `wild`, paper.** P1: "The Grytviken bone samples are from
  humpback whales caught during the first phase of mechanized whaling in the Southern Ocean". Whales killed by
  commercial whaling were wild-born; no alternative is credible. High.
- **Salt, SAMN10585801 (DEC9): `wild`, paper.** Biopsy of a free-ranging, individually identified adult female in the
  Gulf of Maine with a 35-year sighting history (P2). High.
- **Mno_8087, SAMN07201759 (DEC7): `wild`, paper.** P3 says only that its cell cultures were "established by the
  first author, 1969 to 1974". P2, reusing the reads, calls the animal "a second North Atlantic humpback whale
  (Árnason et al. 2018)", i.e. a whale of a natural population. Humpback whales have no captive or bred population,
  so a captive birth is not a credible alternative. The donor animal itself is undocumented and P2's statement is
  second-hand; the fallback would be `wild (possible)`, which would leave it in the default cohort. Moderate–high.
- **Sample2559, SAMN25565065, and Z 145207, SAMN37420686 (DEC8): `wild (possible)`, judgement.** Sample2559 has only a
  provider, "The Marine Mammal Center (Barbie Halaska)", skin, female; Z 145207 has only a collection-style isolate
  number, with every other field "missing". Under POLICY 54 a provider or collection accession gives no origin by
  itself, and its context can support a `(possible)` type. Here the context is that humpback whales are not kept or
  bred in captivity, so wild is strongly favoured; but no source describes how or where these animals were sampled,
  and an unqualified type needs a record or paper that establishes the origin. The qualifier records the missing
  documentation, not a credible captive alternative. Neither label changes eligibility (both are candidates). The
  general question, whether a species with no captive population lets an undocumented sample be `wild`, is in
  `proposals.md`. The independent reviewer reached the same calls and flagged the same rule gap.

## Data type

- **Salt, SAMN10585801 (DEC5): `non-WGS: Hi-C/Chicago`, fails.** Three of its six sheet runs are Chicago
  proximity-ligation libraries (megNov_chicago1, chicago3, chicago4: 32.4 of 75.4 Gb), described in P2's Methods
  ("Four Chicago libraries were prepared as described previously (Putnam et al. 2016)") and in the ENA design
  description of SRX5195788 ("Chicago libraries"). The remaining runs are a 10 kb mate-pair library (26.1 Gb) and
  300 and 500 bp paired-end libraries (16.9 Gb). SPEC 6.3: any non-WGS sheet run makes the sample non-WGS, whatever
  its share; the POLICY 11 mixed-WGS default only covers mixtures of WGS preparations. The pipeline combined these
  runs, so its genotypes include proximity-ligation reads. Salt is therefore outside the kinship cohort. High.
- **Sample2559, SAMN25565065: `WGS`, record.** The ENA design description for library DNA630 reads "Rao, Huntley et
  al., 2014", the in situ Hi-C protocol. Everything else says shotgun: experiment title "WGS of ... DNA Zoo
  Sample2559", strategy WGS, DNA Zoo lists DNA630 among its DNA-Seq samples and a separate Hi-C library HIC11438
  (not on the sheet), its draft assembly came from "short insert-size PCR-free DNA-Seq data", and the pipeline's
  proper-pair rate is 98.46%, which Hi-C reads would not reach. The design text is a generic citation on the
  submission. High.

## Provenance

- **Historical bones (DEC10): `Southern Ocean`, paper, no coordinates.** P1 assigns all 12 to the historical
  Southern Ocean population (Table S2; Results). Grytviken, South Georgia, is the shore whaling station where the
  carcasses were processed and where the bones were collected in 2001: a landing site, which cannot give the catch
  origin or even a country (SPEC 6.5). It stays in `location_notes`. Catch positions are not documented. A narrower
  region (South Georgia waters) would be our inference, not the paper's. Moderate–high.
- **Salt: `Gulf of Maine`, paper.** P2's own words; no coordinates.
- **Mno_8087 (DEC14): `North Atlantic Ocean`, paper.** From P2's description; P3 gives nothing. Ocean basin only.
- **Sample2559, Z 145207: no provenance.** Provider and isolate number only; placeholders everywhere else.

## Chromosome panel and sex (DEC1)

The NCBI sequence report for GCA_041834305.1 (D5) names 21 autosomes (CM085695.1–CM085715.1), X (CM085716.1,
135.8 Mb) and a small Y (CM085717.1, 1.6 Mb), with 1332 unplaced scaffolds and no mitochondrion. Primary panel: the
21 autosomes, holding 94,703 of the 100,947 QC SNPs (X 4,743, Y 25, unplaced scaffolds 1,476).
Check of the labels against the cohort: the one recorded female in the cohort (Sample2559) has X depth equal to its
autosomes (relative depth 1.00) and essentially no Y calls (5 of 25 sites); Mno_8087, Z 145207 and seven of the bones
(SG07, SG15, SG26, SG38, SG44 at 0.67, SG51, SG54) have X at about half depth (0.50–0.67) and call 20–25 of 25 Y
sites; five bones (SG37, SG39, SG42, SG45, and SG36 at 0.86) look female. X and Y behave as an XY pair. These genotype sexes are not written
to `sex.tsv` (no recorded source) and change no call. Reference sex is unrecorded; the assembled Y implies a male.

## DNA quality of the historical bone samples (DEC2)

**Question.** All 12 bones pass the fixed criteria (F_MISS ≤ 0.11, mean depth 7.2–15.6×; REV2 flagged SG07, SG36 and
SG45 for "depth < 10x" and SG37 and SG44 for "< 85% reads mapped", single counted calls, below the bar; REV1 and
REV2 rejected the het_f < −0.1 tool proposals). Are the pipeline genotypes usable for ordinary population genomics?

**Direct molecular evidence.** P1 reports deamination "between 5 - 15% at the ends of individual reads" in all
historical bone samples (fig. S7), made double-stranded libraries without a stated uracil-removal step, and before
calling trimmed 10 bp from each read end, rescaled base qualities with mapDamage and later dropped rare transition
variants "since they most likely reflect deamination artifacts". The pipeline called these reads untrimmed and
unrescaled, jointly with modern samples.

**Prediction.** If deamination drives the calls, excess heterozygotes should be (1) transitions of the C>T/G>A
class, (2) private to single samples and allele-imbalanced (few damaged reads), (3) spread over every chromosome,
and (4) absent at transversions.

**Observed** (`kinship/samples_stats.tsv`, `substitutions.tsv`, `chromosome_stats.tsv`;
`investigations/damage_summary.py` reproduces the table):

| | modern WGS (3) | historical bones (12) |
|---|---|---|
| heterozygote Ti/Tv | 2.42–2.58 | 14.5 (SG54) – 82.0 (SG15) |
| C>T : T>C heterozygote ratio | 1.15–1.22 | 9.8 (SG54) – 35.4 (SG45) |
| share of C>T hets in excess of the modern ratio | 0–1% | 88% (SG54) – 97% |
| private C>T heterozygotes | 31–36 | 603 – 3,844 |
| C>T heterozygotes outside 35–64% ALT | 0.11–0.28 | 0.92–0.96 |
| heterozygotes at DP ≥ 15 with balanced reads (`ab_mid`) | 0.81–0.89 | 0.05–0.21 |
| low allele-balance tail (`ab_low_tail`) | 0.010–0.019 | 0.57–0.68 |
| transversion het rate (`tv_het_rate`) | 0.166–0.173 | 0.156–0.246 (median 0.17) |
| autosomal het rate, min–max over 21 chromosomes | 0.009–0.023 | 0.052–0.266; every chromosome elevated |

All four predictions hold. The QC panel itself is shaped by the damage: 81,605 of the ~87,000 sites called in
Mno_8087 are C>T-class against 3,469 T>C-class (normally near parity), and 97,391 of 100,947 QC SNPs are polymorphic
only because of the bones (`--drop-private-of` run; that count also removes genuine Southern Ocean variants absent
from three modern whales, so it overstates the artefact share, but the class imbalance does not depend on it).

**Alternatives.** Population structure, low depth and inbreeding cannot create transition-only heterozygotes and do
not alter Ti/Tv this way; low depth removes heterozygotes. Mixed DNA or contamination by another whale would raise
transversion heterozygosity and produce balanced extra heterozygotes; transversion rates are ordinary and the extra
heterozygotes sit at low ALT fractions. Mapping problems would not be class-specific; mapping quality in P1 is
ordinary. Regional cause: every one of the 21 autosomes is elevated in every bone (lowest bone chromosome 0.052 vs
highest modern 0.023), and X of the hemizygous bones (expected near zero) carries heterozygote rates of 0.066–0.21, as only
spurious calls can. Not regional, not biological.

**Decision.** Fail by judgement, all 12: SAMN47936822 (SG07), SAMN47936823 (SG15), SAMN47936824 (SG26),
SAMN47936825 (SG36), SAMN47936826 (SG37), SAMN47936827 (SG38), SAMN47936828 (SG39), SAMN47936829 (SG42),
SAMN47936830 (SG44), SAMN47936831 (SG45), SAMN47936832 (SG51), SAMN47936833 (SG54). The SPEC 6.4 route is "direct
molecular evidence accompanied by corresponding genotype abnormalities": the damage is documented for these libraries
by their authors and the genotypes show pervasive spurious transition heterozygotes. SG26 and SG54 are milder but not
different in kind (88–92% of their C>T heterozygotes are excess). Pass with concern fits less well: no further
diagnosis is needed to know the current calls are unreliable for heterozygosity, kinship, PCA or SFS work. The
published reason names the cause because P1's damage profiles support it. The bones are not worthless: P1 used them
after trimming, rescaling and transition filtering, and a damage-aware recall (or transversions only) could be
assessed afresh. Confidence high.

**Read-level check (§3.1, POLICY 37) not done.** Provisional call: fail. A BAM read-end comparison would only
reconfirm damage that P1 already measured on these reads (fig. S7); no outcome would change the call, because the
genotype abnormality stands on its own.

**Comparison groups.** `kinship/comparison_groups.tsv` separates "historical bone" (12) and "modern WGS" (3) by
documented specimen type and library. The species median is dominated by the bones, so species-wide medians (e.g.
`ab_low_tail` 0.64, `het_ratio` 0.91) describe the damaged group, and the modern whales look like outliers against
it. Read the group rows, not the species row.

## DNA quality of the modern samples (DEC3)

SAMN07201759, SAMN25565065 and SAMN37420686 have pipeline F 0.894–0.898 and filtered F 0.890–0.894 at 20–36× with
call rates 0.92–1.00, so dropout is not the cause. Prediction: if the high F comes from a panel of bone-specific
damage sites, F should fall to ordinary values on transversions and with a modern-only frequency background.
Observed: transversion F 0.09–0.13; with the three modern whales as background (`kinship.py --background`), F
−0.10 to −0.12 (three animals from at least two ocean basins); after dropping bone-private sites, −0.29 to −0.31.
Allele balance (`ab_mid` 0.81–0.89, `ab_mid_def` 0.017–0.036), heterozygote Ti/Tv (2.42–2.58), `hom_mixed` (≈0) and
per-chromosome heterozygosity are ordinary. Mno_8087 has slightly more skewed heterozygotes than the two deeper
whales, as expected at 20× against 30–36×; its `ab_mid_def` is the lowest of the three. Pass, no note. The pipeline
F, KING and PCA for these samples inherit the damaged panel; this is stated in their `attention`.

## Cultured cells: Mno_8087, SAMN07201759 (DEC4)

BioSample tissue "cell culture"; P3: cultures "established by the first author, 1969 to 1974", grown in DMEM. Nothing
calls the culture immortalised, continuous or a cell line, and age alone does not make it one (POLICY 29). Genotype
signs of culture damage would be loss of heterozygosity on whole chromosomes or arms, aneuploid depth or allele
imbalance: autosomal heterozygosity 0.0093–0.0208 per chromosome (other modern whales 0.0100–0.0231), autosomal
relative depth near 1, `hom_mixed` ≈ 0. A thinned panel cannot exclude small LOH or CNV. `flag: DNA from cultured
cells`, `other_problem = none`. Moderate–high.

## Kinship calibration (DEC11)

Reviewed in `kinship/kinship.html` and the pair tables on both panels. The cohort is 15 (Salt excluded as
non-WGS). Two regimes:

- **Modern pairs** (3): filtered KING −0.124 (Mno_8087–Z 145207), −0.118 (Mno_8087–Sample2559), −0.022
  (Sample2559–Z 145207); IBS0 0.0025–0.0032 on 87,000–94,000 joint sites with 1,100–1,250 heterozygotes each. All
  far from first degree (~0.25). The same KING holds with the modern background and after dropping bone-private
  sites (the modern heterozygotes are unchanged). Sample2559 and Z 145207 are more alike than either is to
  Mno_8087, consistent with different ocean basins; it is no evidence of kinship.
- **Bone pairs and bone–modern pairs**: KING is deflated by the damage heterozygotes (KING-robust divides by
  heterozygote counts), down to −4.1 against modern whales; it cannot calibrate degrees. Deamination does not
  create opposite homozygotes, so IBS0 stays informative: 0.0016–0.0033 for every pair, the same range as the modern
  pairs, so no duplicate (IBS0 ≈ 0) and no parent–offspring pair (IBS0 ≈ 0). Full siblings (expected about a quarter
  of the unrelated IBS0) are not seen. The lowest, SG39–SG44 (0.0016, k0n 0.65), involves the shallowest bone, whose
  other pairs are also low (0.78–0.80), and its transversion IBS0 is ordinary; weaker kinship cannot be excluded on
  these calls. Transversion-only KING for bone pairs (200–960 sites) is at most 0.031.
- Whole-panel results match the primary panel (e.g. Mno_8087 filtered F 0.897 vs 0.894; SG15 −0.499 vs −0.481).

No relatives or duplicates are supported. All bone pairs are moot for QC and the cohort because both members fail
independently (`outcome = not needed`). No sample lacks scorable partners. The bones' kinship information is poor,
but they fail anyway, so no insufficient-kinship flag is added.

## Default cohort (DEC12)

Sequenced 16; individual WGS of the species 15 (Salt non-WGS); QC pass 3; passing wild or possibly wild 3; candidates
3; selected 3: SAMN07201759 (Mno_8087), SAMN25565065 (Sample2559), SAMN37420686 (Z 145207). The three are unrelated.
Limitations: three animals, probably from at least two ocean basins (one North Atlantic; the other two of unknown
basin), and two of them of undocumented origin. This is not a population sample. No `selection.tsv`.

## Populations (DEC13)

P1's PCA separates North Atlantic from Southern Ocean humpbacks on PC1, with historical and contemporary Southern
Ocean samples together. "Southern Ocean": the 12 bones, by P1's direct assignment. "North Atlantic": Salt (Gulf of
Maine, P2) and Mno_8087 (P2's "North Atlantic humpback whale"), extrapolated from the published ocean-basin
grouping, not tested with our data (Salt is outside the kinship cohort and the panel is damage-dominated).
Sample2559 and Z 145207 stay unassigned: no documented basin. Humpback ocean-basin populations are the broadest
defensible units here; finer breeding-stock structure is beyond this cohort.

## Figures

No sample has coordinates (no map). The report PCA would fit only the three modern whales on a damage-dominated
panel (no PCA). Chosen: `qc` (all samples clear the numerical criteria, so the failures do not come from depth or
missingness) and `heterozygosity` with `compare` (the bones' depressed F and the modern whales' panel-inflated F).
No relatives are left out (no relatedness plot).

## Independent review

A separate reviewer (Fable), given the evidence and rules but not these answers, read the same files and reached:
fail by judgement for all 12 bones (high confidence; suggested wording naming DNA damage and untrimmed deamination;
no read-level check needed); pass for the three modern whales, with the high F a panel artefact; `flag: DNA from
cultured cells` only for Mno_8087; `non-WGS: Hi-C/Chicago` for Salt; `wild` (paper) for the bones and Salt;
`wild` (paper) for Mno_8087 via P2's "a second North Atlantic humpback whale", with `wild (possible)` as fallback;
`wild (possible)` (judgement) for Sample2559 and Z 145207, noting that the qualifier overstates the doubt and that
the rules lack a provision for species with no captive population; `Southern Ocean` (paper), no coordinates, for the
bones. It found P2's statement about Mno_8087, which this review adopted after checking the passage. No
disagreements.

## Sign-off

- Date 2026-12-22; reviewer v2-b72; baseline commit d429668 (SPEC 0.2; POLICY rulings to 55).
- Sources checked: P1 (full text and supplement), P2 (full text and supplement), P3 (full text and supplement), DNA
  Zoo README (D1), ENA experiments and run reports (D2–D4), assembly sequence report (D5), BioSample SAMN37420686
  (D6); GBIF and literature searches for PRJNA512907 and PRJNA1018098 (no paper).
- Remaining gaps: no paper for PRJNA512907 (Sample2559) or PRJNA1018098 (Z 145207), so their sampling and origin
  are undocumented; the Árnason donor animal is described only second-hand (P2); P1's Dryad dataset not downloaded
  (not needed); no read-level damage check (not needed for the decision).
- Independent check: Fable review of all consequential calls, no disagreement. Outstanding human question: only the
  rule gap in `proposals.md` (undocumented samples of a species with no captive population).
- Counts: sequenced 16; QC pass 3; passing wild (incl. possible) 3; candidates 3; selected 3.
- Open decisions: none.
- Validation: `validate.py` 0 errors, 0 warnings. Material notes: the QC panel and species-wide medians are dominated by the damaged historical bones (`proposals.md` 2).
- Report: `report.html` and `papers.md` rebuilt and inspected as extracted text (counts 16 → 15 → 3 → 3 → 3 → 3, failure reasons, decisions, notes for reanalysis, figures and captions); no browser used.
