# Symphodus melops: judgement calls

Fresh review under SPEC 0.2 by v2-b76, 2026-12-22, baseline `d429668`. Fifteen wild corkwing wrasse from one
study (BioProject PRJNA354496): one Scottish fish (ARD8), ten Swedish Skagerrak fish (GF01-GF49) and four western
Norwegian fish (SM111, ST41, ST43, ST48). Keys are those of `sources.tsv`; DEC numbers are rows of `decisions.tsv`.

## Sources and links (DEC3)

**PRJNA354496: source P2 by `sample_match`.** Neither the BioProject's linked paper (P1, the 2018 genome assembly)
nor the resequencing paper (P2, Mattingsdal et al. 2020, Molecular Ecology) could be read: Wiley, ScienceDirect and
every repository copy refused scripts or served bot checks (sources.tsv). The authors' Dryad dataset description
(D1) reproduces P2's methods and lists the sample codes of its populations, so the link rests on independent details:

- Count: P2 sequenced "Sixty-five corking wrasses … from eight coastal locations" ("595× in total across the 65
  sample libraries") [D1]; the project holds exactly 65 individual WGS samples with one run each, plus one
  genome-assembly sample [D2].
- Codes: D1's usage notes list the populations as EG*, AR*, TV*, GF* (southern), SM*, NH*, ST* (western) and ARD*
  (British Isles): the eight alias prefixes of the 65 samples [D2], our fish among them.
- Places: British Isles, western Norway and Sweden in D1; Scotland, Norway and Sweden in the BioSamples.
- Method and yield: TruSeq DNA PCR-free libraries, paired-end Illumina HiSeq, ~9.16× per fish [D1] against paired
  HiSeq runs of 4.2-15.1 Gb (413 Gb for 65 fish, ~10.4× of the 614 Mb assembly) [D2].
- Authors and institution: University of Agder is both the submitter and the first author's institution; reads were
  mapped to the authors' 2018 assembly, which is the project's other sample.

Discrepancies: D1 gives 2 × 125 bp reads, but the ten GF runs are 2 × 151 bp HiSeq 4000 runs with about 15%
duplicates (the HiSeq 2500 libraries have under 1%). The Swedish fish were sequenced in a separate batch. This
matters for DNA-quality comparisons (below), not for the attribution. P1's abstract describes only the assembly
(PacBio x28.8 plus Illumina x132.9), matching SAMN06339785. Whether P1 also mentions the resequenced fish is
unchecked; it is recorded under `rejected` with that caveat. Confidence in P2 as the source: high. The gap is that
P2's Table 1 (per-site coordinates, dates and numbers) and its data statement were not read.

## Sample type (DEC4)

All 15 are `wild` by record (`isol_growth_condt` "wild"), supported by D1: coastal sampling of natural
populations, with western Norwegian, Swedish and British fish "collected by fish pots". Competing origins considered:

- No source describes farmed corkwing.
- Corkwing used as cleaner fish are wild-caught in the Skagerrak and moved to western and northern salmon farms
  (P4, P5, P6). An escaped translocated fish would still be wild-born, so the type does not change.
- An escapee would change provenance. The genetics do not suggest one: SM111 and ST43 group with western fish,
  and P6 found no escapee hybridization at Smøla. ST48's position is distorted by its DNA quality problem (below).

## Panel (DEC1)

The DToL genome note (P3) assigns chromosomes 1-23 (OX393525.1-OX393547.1) and MT (OX393548.1), and lists no
sex chromosome ("Sex chromosomes: -"). Corkwing are gonochoristic. The note's mention of sex reversal is disputed by
its own reviewer, and no source read documents a sex-determination system. No sheet BioSample records sex, so the
cohort cannot test a candidate by recorded sex. The panel is therefore `nuclear` (chromosomes 1-23), provisional on
undetected sex linkage. The reference is male per P3 (the BioSample says NOT COLLECTED).

Chromosome 23 (OX393547.1, 2,473 SNPs, the smallest chromosome) looks unusual:

- ARD8 is far more heterozygous there than elsewhere (0.48 against 0.31-0.36), with almost no homozygous-ALT
  calls (0.017) and balanced alleles.
- Most other fish are slightly less heterozygous there than genome-wide.
- Relative depth is slightly below 1 for several fish.

The pattern is local, balanced and confined to one fish's chromosome. Possible explanations are a British-specific
haplotype, a structural variant, or sex linkage that cannot be tested here. Removing it would not change any call,
because no consequential signal concentrates there (ARD8's DNA quality is ordinary on every chromosome). The whole
panel (`kinship/whole/`) reproduces every sample statistic within ±0.01. The GATK hard filters alone remove 10.3%
of sites. `site`, `gatkonly` and `filtered` F and KING move together for every fish, and no call depends on that
choice.

## Kinship calibration (DEC2)

`kinship/kinship.html`, `pairs_stats.tsv`, `samples_stats.tsv` and the whole panel were inspected. Filtered
KING-robust is dominated by the three study populations:

- GF-GF pairs: 0.012-0.113.
- GF against western fish: -0.06 to -0.29.
- ARD8 against everyone: -0.04 (with ST48) and -0.27 to -0.90 otherwise.
- Western pairs: 0.019-0.18.

KING-robust is strongly negative between fish of very different heterozygosity. IBS0 within GF is 0.015-0.028, and
higher between populations.

Whole-row shifts matter more than single pairs here:

- **GF23, GF28 and GF49** each read about 0.03 higher than the other GF fish against every clean GF partner. For
  example GF23 gives 0.045-0.074 with clean GF fish, against 0.012-0.047 for clean-clean pairs. The three are the
  GF fish with allele-balance departures (DEC7).
- **ST48** has a large whole-row shift: its IBS0 with every partner is 0.4-0.7 of ST43's, and its KING with ARD8
  is -0.04 against -0.27 to -0.46 for other western fish.
- **ST41** has a smaller shift, about 0.72 of ST43's IBS0 to GF fish.

Leads and pairs:

- **GF23/GF28/GF49 trio** (0.102-0.113, IBS0 0.015-0.018): adding the two members' row shifts to the clean
  background reproduces most of each value. The residual is 0.02-0.035 (largest for GF23-GF49). That fits either
  a weak tie or shared technical inflation; it is not first degree. Recorded `uncertain`, `record` (costs nothing).
- **ST41-ST48** (0.182; 0.18-0.20 at dp6, dp10 and transversions; IBS0 0.0076): both members are distorted and
  each is the other's top directed-shift partner. The IBS0 is about what their row shifts predict for an unrelated
  Stavanger pair (ST41-ST43 0.0211 × ST48's factor 0.4 ≈ 0.008). KING stays 0.05-0.09 above the row-shift
  expectation: a weaker tie, shared local background or shared technical sharing. `uncertain`, `record`, outcome
  `not needed` (ST48 fails).
- **ST43-ST48** (0.104) and **ST41-ST43** (0.094): one shifted member each. The residual is about 0.04-0.05, and
  there is no clean same-site pair to calibrate a Stavanger background (the only clean western pair, SM111-ST43,
  0.019, spans 63° N and 59° N). `uncertain`, `record`.
- All other leads come from the shifts: ST48's low IBS0 with GF fish, ARD8's highest KING with ST48, and the GF
  fish's highest KING with GF23 or GF28. `unrelated or distant`, `none`.

No pair approaches a same-genome pattern; the highest pair with neither member shifted is GF03-GF04 at 0.047. No
fish lacks partners (14 scorable each), so no insufficient-kinship flag. Limits: the cohort holds one British fish,
one fish from 63° N and three from one Stavanger point, so relatedness within those groups cannot be calibrated.

## DNA quality

No fish meets a fixed criterion. F_MISS is 0.07-0.12 and depth 9.4-18.5×. Both reviewers' calls are accepted
automatic `het_f<-0.1` flags on ARD8, ST41 and ST48. Two flags do not meet criterion 3, so each is `below bar`.
Comparison groups are in `kinship/comparison_groups.tsv`:

- `GF_HiSeq4000`: the ten Swedish fish, one lane, ~15% duplicates.
- `HiSeq2500`: the other five fish.
- `western_Norway`: SM111, ST41, ST43, ST48.

The right peers for the Stavanger fish are ST43 and SM111: same study, platform and population, similar depth, and
ST43 also shares the sampling point and lane L003.

### ST48 (SAMN06046596): fail by judgement (DEC5)

Measurements against ST43 and SM111, at 9.45× against 10.75× and 9.52×:

- Filtered heterozygosity 0.382 against 0.244 and 0.235; filtered F -0.70 against -0.07 and -0.01. Pipeline F
  -0.41 on 5.6 M sites against 0.005 and 0.08.
- Balanced heterozygotes (35-64% ALT at DP ≥ 15): 0.316 against 0.599 and 0.587 (deficit 0.44). The histogram
  peaks at 10-15% ALT (15% of heterozygotes against 6-7% in peers), with a mirror excess at 80-90%.
- Low tail 0.233 against 0.087-0.101; median directed shift 0.252 against 0.072 and 0.066. ST48 is shifted toward
  every partner (0.17-0.32).
- 4,380 private sites, of whose heterozygotes 66% lie outside 20-80% (peers 17-20%).

Prediction: a sample-level problem should appear on every chromosome. It does. Chromosomes 1-22 have heterozygosity
0.33-0.40 and skew 0.63-0.68, against peers' 0.44-0.57, at flat relative depth. The whole panel agrees.

Alternatives checked:

- **Diversity or admixture.** Western-southern admixture is plausible near Stavanger (P5 reported backcrosses in
  2016 fish). Admixture would raise heterozygosity with balanced alleles, but ST48's extra heterozygous calls are
  skewed. ARD8, the most diverse fish, has the same heterozygosity (0.378) with the cohort's best balance (0.648).
  The pipeline PCA also puts ST48 on its own axis (PC3), further from the GF cluster on PC2 than its peers, not
  between the populations.
- **Depth or batch.** Depth- and lane-matched ST43 is clean.
- **Damage.** Transversion-only heterozygosity is equally raised (0.370), and Ti/Tv among skewed heterozygotes
  (1.21) matches all heterozygotes (1.22).
- **Ploidy.** There are no 33/67% peaks.
- **Region.** The signal is genome-wide.
- **Mapping.** Mapped 97.95% and properly paired 94.8% are the lowest in the cohort, but only slightly.

Standard filters do not remove the problem (filtered F -0.70). The genotypes are unsuitable for ordinary use. A
mixture of DNA from another fish is the obvious candidate, but it is not established, so the published reason names
the distortion only: `widespread allele-balance distortion with excess heterozygous calls`. A read-level check
(SPEC 3.1) was not run: the QC VCF's allele depths already cover all chromosomes, and only a showing that the full
data are balanced could reverse the call, which these per-genotype allele depths already rule out.

### ST41 (SAMN06046589): pass with concern (DEC6)

The same direction as ST48, at about a third of its size, against the same peers:

- Filtered F -0.25 against -0.07 and -0.01; heterozygote ratio to peers 0.95 against 0.74 and 0.71.
- Balanced heterozygotes 0.471 against 0.599 and 0.587; low tail 0.148 against 0.087 and 0.101; high tail 0.069
  against 0.032 and 0.012.
- Median directed shift 0.147 against 0.072 and 0.066; mixed-read homozygotes and other-allele slope two to ten
  times the peers'.
- Present on every chromosome 1-22 (heterozygosity 0.26-0.31, skew 0.57-0.63).
- ST41 shares lane L003 with ST48, and each is the other's top shift partner.
- Admixture would not skew allele balance, and its PCA position matches ST43's. Dropping only imbalanced
  heterozygotes (`ab` setting) brings its F to -0.03, near ST43's 0.06, so the excess heterozygosity is the skewed
  calls.

Why not fail: with only two clean peers, 1,841 heterozygotes at DP ≥ 15 and a moderate magnitude, the evidence
does not yet establish that ordinary use would be unreliable. Why not a note: a credible risk of mixed DNA remains,
and it would change both its heterozygosity and its kinship. Next check: full-depth allele balance from the BAM and
a contamination estimate, compared with ST43 and SM111. ST41 stays out of the default cohort and the PCA fit.

### GF23, GF28, GF49 (SAMN06046569, SAMN06046570, SAMN06046572): pass with notes (DEC7)

Within the GF lane (10.7-18.5×), these three depart consistently from the other seven fish:

| measure | GF23, GF28, GF49 | other seven GF fish |
|---|---|---|
| directed shift | 0.140, 0.134, 0.113 | 0.072-0.096 |
| high allele-balance tail | 0.061-0.071 | 0.024-0.045 |
| mixed-read homozygotes | 0.0043-0.0053 | 0.0018-0.0030 |
| other-allele slope | 0.015-0.021 | 0.004-0.011 |
| filtered F | 0.16-0.18 | 0.20-0.24 |
| balanced heterozygotes | 0.52-0.58 | 0.55-0.65 |

The departures appear on all chromosomes, and the three sit in the GF cloud of the PCA. This is the pattern
expected from low-level mixed DNA (for example index hopping within a shared HiSeq 4000 lane), but that is not
shown. Filtered heterozygosity is only 2-6% above the group, and standard filters remove most skewed calls, so
ordinary use stands. The note tells users why these fish's kinship reads high (DEC2). GF23 and GF28 are borderline
for concern; the reviewer agreed with a note.

### ARD8 (SAMN06046554): pass (DEC8)

Its pipeline F (-0.32, the reviewers' flag) reflects population structure. It is the only British Isles fish in a
cohort of Scandinavian fish, and the British population is more diverse (P7) and separated by the North Sea break.
Its allele balance is the cleanest in the cohort (balanced 0.648, shift 0.033, private heterozygotes outside 20-80%
only 4.9%), and its negative F holds on every chromosome. It is a known population, not divergence beyond
population structure, so it gets no divergent flag.

All other fish (SM111, ST43, GF01-GF07, GF38) are ordinary. There is no excess C>T or G>A among private or skewed
heterozygotes in any fish (`substitutions.tsv`).

## Provenance (DEC9)

All places and coordinates are the BioSample's own sampling points of wild-caught fish (`record`). The Swedish GF
fish read `ecotype` "Southern Norway" beside `geo loc name` "Sweden" and coordinates on the Swedish Skagerrak coast
(58.34 N 11.56 E). The study's own population list places GF* in its "Southern population" (D1), and P4 calls the
whole Skagerrak coast the southern region. The ecotype is therefore a population label, not a locality, and
`location` is Sweden. The other ecotypes ("Scotland", "Western Norway") agree with their places and add no detail.
No record names the sites. Prefixes such as ST or SM are not expanded into place names. The 2014-01-0x collection
dates are placeholders (the day equals the fish's number within its site) and are not used.

## Populations (DEC10)

The study's own population lists (D1), backed by the published breaks and our data, give three populations:

| population | fish | published basis | our data |
|---|---|---|---|
| Skagerrak (southern Scandinavia) | 10 GF | homogeneous, FST 0.003 (P4) | one cluster |
| Western Norway | SM111, ST41, ST43, ST48 | FST 0.107 to the south across Jæren (P4) | separated on pipeline PC2 |
| British Isles | ARD8 | North Sea break, FST 0.137-0.194 to the Skagerrak (P7) | defines PC1 |

SM111 (63.46° N) lies north of a weaker break near 62° N (P6) and differs on pipeline PC4. That rests on four western
fish, two of them DNA-quality-affected, and P2 itself grouped SM* with ST*, so the broadest defensible group keeps
them together.

## Default cohort (DEC11)

Fifteen sequenced; 14 pass QC (ST48 fails); 14 passing wild. ST41 is withheld as a DNA quality concern, leaving
13 candidates. There are no `separate` links, so all 13 are selected: ARD8, the ten GF fish, SM111 and ST43.

The set is uneven: ten fish from one Swedish point, two western Norwegian fish from different latitudes, and one
British fish. Users wanting a balanced design should note this. Some members may still be related weakly; the
GF23/GF28/GF49 ties are recorded.

## Report PCA

The fit uses all 13 selected fish; ST48 (failed) and ST41 (concern) are excluded. It has 37,674 sites, with PC1
27% and PC2 13%. PC1 is ARD8 against everyone, PC2 western against Skagerrak, and PC3 SM111 against ST43. With one
British fish and two western fish, PC1 and PC3 are single-fish axes. They describe sampling, not resolved structure.

## Independent review

A Fable reviewer was given the rules (SPEC 6.4, 7; POLICY 23, 25, 41, 47) and the data, without my answers.

- **ST48:** fail by judgement, with the wording adopted. It cited the same allele-balance, private-site and
  whole-row evidence. It added that hetconc is 0.58-0.61 with every Scandinavian partner (baseline 0.35-0.40), and
  that the PCA contradicts admixture. It would reconsider only if full-depth reads showed balanced heterozygotes.
- **ST41:** pass with concern ("fail is the defensible neighbour; a note is too weak"), with the next check adopted.
- **GF23, GF28, GF49:** pass with notes; GF23 and GF28 borderline.
- **ARD8:** pass. It agreed the chromosome 23 pattern is local and balanced.
- **Kinship:** no credible first-degree pair. On the GF trio it preferred `unrelated or distant`/`none` (or
  `uncertain` leaning technical, `none`), because row shifts reproduce the values with a residual of 0.01-0.02.
  My additive estimate leaves 0.02-0.035, so I kept `uncertain` with `record`. That is a costless record and the
  only disagreement. On ST41-ST48 it gave `uncertain`, `none` (`record` at most); I used `record`.

## Gaps

- P2 full text and supplements: per-site coordinates, dates and numbers, the data statement, and any exclusions.
- P1 full text: whether it mentions the resequenced fish.
- Dryad VCF and README (401/403 to scripts). These would show whether P2 retained ST48 and ST41.
- No sex for any fish.
- No read-level contamination check for ST41 (the stated next check).

## Sign-off

- **Date and reviewer:** 2026-12-22, v2-b76. Fresh review under SPEC 0.2 from baseline commit `d429668` (POLICY
  rulings 1-55).
- **Sources checked:**
  - ENA, NCBI and BioSample records of PRJNA354496 (D2) and the PubMed abstract of P1 (D3).
  - The authors' Dryad dataset description of P2 (D1).
  - The genome note (P3) and the context papers P4-P7.
  - Europe PMC, PubMed, Dryad, Crossref and OpenAlex searches (bioprojects.tsv `searched`).
- **Remaining gaps:**
  - P1 and P2 full texts were not obtained (bot checks or 403 at every host). P2 is needed for its Table 1 and
    data statement.
  - The Dryad VCF and README were not downloadable.
  - No sex is recorded for any fish.
  - No read-level check was run for ST41.
- **Independent check:** a Fable reviewer, given the rules and the data, reviewed the DNA quality calls (ST48, ST41,
  GF23/GF28/GF49, ARD8) and the kinship classes. It agreed on all outcomes. The one difference is the cohort effect
  of the uncertain GF trio and ST41-ST48 ties (`record` here, `none` preferred by the reviewer; costless either way).
  No outstanding review need beyond the ST41 follow-up check.
- **Counts:** 15 sequenced; 14 pass QC (ST48 fails by judgement); 14 passing wild; 13 candidates (ST41 withheld as a
  DNA quality concern); 13 selected.
- **Open decisions:** none.
- **Validation and report:** `validate.py` gives 0 errors and 0 warnings. `report.py` was rebuilt, and I inspected
  `report.html` and `papers.md`: the counts trace 15 → 14 → 14 → 13 → 13, the source row links P2 with the
  not-obtained notice, and the decisions, QC failure, concern flag, map, PCA (13 fitted), heterozygosity panels and
  populations display as intended. Material notes: three of the 13 fitted points sit outside the PCA display range
  and are pinned to the edge (ARD8 on PC1, SM111 and ST43 on PC2 and PC3: single-fish axes). Ten of the 13
  selected fish come from one Swedish point.
