# Calls: Dasypus novemcinctus (nine-banded armadillo)

Fresh review under SPEC 0.2, agent v2-b88, 2026-12-22. Eleven sheet samples in two BioProjects:

- PRJNA591897: five pooled-sibling quadruplet litters, Ballouz et al. 2023 (P1).
- PRJNA1333566: six Texas A&M animals, Foley et al. 2026 (P2).

Reading notes and exact passages are in `papers_notes.md`.

An independent reviewer (Fable model, read-only) was given the evidence and rules for the consequential calls. It was
not given my answers. Its reading is recorded with each call below.

## Sources

**PRJNA591897 → P1, `data_availability` (DEC7).**

- P1 deposited its sequencing under SRA study SRP233269. The ENA run report (D1) gives SRP233269 for all five sheet runs.
- The Methods describe pooling each litter's blood DNA, TruSeq Nano libraries and NovaSeq 2×150 at 30X.
- Litter IDs and sexes match Tables S1 and S4 one to one.

**PRJNA1333566 → P2, `data_availability` (DEC8).**

- P2's data statement names PRJNA1333566. The companion project PRJNA1335549 is black-footed ferret.
- Discrepancy 1: P2 says the armadillo map used five individuals, and its Supplementary Table 1 lists five unnamed rows.
  The sheet has six samples, all from one SRA submission.
- The table's read counts match no sheet run. Its mapping rates rank like the pipeline's for five samples and leave
  SAMN51799584 (74.8% mapped) without a counterpart. So SAMN51799584 was probably the unused one; this is an inference.
- Discrepancy 2: P2 says HiSeq X, while the runs say NovaSeq 6000.
- Neither discrepancy affects the link. The data statement covers the whole project.
- P3 (Childers et al. 2026, same lab) reuses P2's armadillo map. It is rejected as a source.

## Sample type

### Quadruplet litters: `wild`, basis `paper` (DEC2)

Applies to SAMN13390506, SAMN13390507, SAMN13390508, SAMN13390509 and SAMN13390510.

What P1 says:

- "Pregnant females were captured using long-handled nets at night from the wild in 2012, 2015 and 2016."
- The mothers gave birth in outdoor pens at the University of the Ozarks.
- The young went to the NHDP leprosy colony at four to five months.
- Litter names encode the mother's capture year.

Under SPEC 6.1 and POLICY 30, young conceived in the wild and born to a female caught pregnant are `wild`. P1 itself
calls them "wild monozygotic quadruplets". No competing account exists.

Independent reviewer: same call, high confidence. It noted ruling 30 settles the obvious alternative (`captive`,
born in pens).

### Texas A&M animals: `wild (possible)`, basis `judgement` (DEC5)

Applies to SAMN51799584, SAMN51799585, SAMN51799586, SAMN51799587, SAMN51799588 and SAMN51799589 (DNO0001, DNO0002,
DNO0003, DNO6, H2316, H2317).

**Question.** What origin do the evidence and circumstances favour for animals with no recorded origin at all?

**Evidence: nothing documents these animals.**

- The BioSamples carry isolate and sex only. `geo_loc_name`, `tissue` and `age` are "missing", and collection date is
  "not applicable".
- P2 says "we did not know the origin of each sample".
- The BioProject describes "Population Genomic Sequencing of Dasypus novemcinctus individuals".
- A helper searched Europe PMC, Crossref and NCBI for any account of these tissues (sample names, project, lab) and
  found none.

**Evidence: what favours wild.**

- The nine-banded armadillo has no bred lines.
- The only documented captive research stock is the NHDP colony. It is "wild-caught adult and captive-born sibling
  animals", and the captive-born are litters of wild-caught pregnant females (P4 Methods; P1 Methods). Those litters
  are wild under POLICY 30.
- So even an animal that came through the main captive source would most likely be wild-born or wild-conceived.

**Evidence: genetics, supportive only.**

- No close relatives.
- The six fall into at least three genetic groups (H2316/H2317; DNO0002/DNO0003; DNO6), which fits independent field
  sampling. Genetics cannot set a type.

**Competing origin.** An animal born from a captive mating (zoo or other holder). No provider is recorded, so this
cannot be excluded, and a provider alone gives no origin (POLICY 54). The alternative is credible but not evidenced.
That is why the call is `(possible)` rather than `wild`.

**Why not `unknown`.** `unknown` would mean no origin is better supported (POLICY 6). Here the species' circumstances
do favour wild.

**Effect and confidence.** Four of these animals (SAMN51799585, SAMN51799587, SAMN51799588, SAMN51799589) enter the
default cohort because of this call. SAMN51799584 fails QC and SAMN51799586 has a DNA quality concern, so neither is
affected in practice. Confidence is moderate.

**What could settle it.** The submitting lab could say where the tissues came from (proposal 1 in `proposals.md`
raises the general question).

Independent reviewer: same call (`wild (possible)`, judgement, moderate confidence). It named `unknown` as the
defensible alternative and agreed that a captive-bred origin is "hypothetical, not evidenced".

## Pooling of identical quadruplets: `pool_seq = no` (DEC3)

P1 and the SRA design text say: "We pooled DNA from all four individuals of a quadruplet, except in the case of
quadruplet 16–30 where we could not get enough DNA from individual 16–301". The purpose was "to obtain their identical
genome sequence".

Armadillo quadruplets are monozygotic, so each sample is one genome. Under POLICY 31 that is `pool_seq = no`, and each
sample carries a note naming the siblings pooled.

The genotypes agree. These five have the cleanest allele balance in the cohort:

- `ab_mid` 0.82–0.83
- `ab_low_tail` about 0.027
- `het_ratio` 0.99–1.02

Independent reviewer: same call.

## Location

**Quadruplet litters: `USA`, basis `judgement`, no coordinates (DEC4).** Applies to SAMN13390506–SAMN13390510.

- P1 gives no capture locality. Each mother was netted "from the wild" and placed "in kennels for immediate transport"
  to the holding facility at Clarksville, Arkansas.
- The NHDP colony that received the young stocked wild-caught pregnant females "from various locations in Louisiana
  and Arkansas" (P4). P4 describes the colony in general, not these litters.
- Both accounts put the capture in the USA, so I give the country only.
- Clarksville and Baton Rouge are facilities and are kept to `location_notes`.

Independent reviewer: same call (USA, judgement, moderate confidence). It named an empty location as the strict
alternative.

**Texas A&M animals: no provenance (`none`).** No record or paper gives any.

## DNA quality

### Calibration across the cohort

Comparison groups (`kinship/comparison_groups.tsv`) are the two BioProjects. They differ in library protocol and
source, and the litters are a pooled-sibling design.

The ten samples other than SAMN51799584 and SAMN51799586 look ordinary:

- `ab_shift` 0.020–0.029
- `ab_low_tail` 0.026–0.036
- `vis_homref` 0.0045–0.0055
- Ti/Tv of heterozygotes 2.05–2.08
- 98–99.8% mapped

DNO0002, DNO0003 and DNO6 have higher filtered F (0.17–0.23) and heterozygote ratios of 0.77–0.81 against peers.
They are also strongly negative in KING to the rest. This reads as population structure, not a quality problem: their
allele balance and other-allele reads are ordinary (DNO0003 apart).

The damage screen shows no excess C>T among private or skewed heterozygotes in any sample (skewed Ti fraction
0.62–0.65 throughout).

Recorded sexes agree with X-chromosome depth for all eleven samples:

- females 0.93–1.00 of primary-panel depth
- males 0.48–0.50

### SAMN51799584 (DNO0001): fail by judgement (DEC10, POLICY 23 and 56)

**History.** At the 2026-12-22 baseline this sample failed by the former reviewer rule (criterion 3): REV1 failed it
manually ("pca outlier, low mapping, low F") and both reviewers accepted the tool flags `qc:mapped<80` and
`qc:het_f<-0.1`. POLICY 56 removed that rule. The sample passes both numerical criteria (F_MISS 0.0515, mean depth
16.41), so its failure must now rest on evidence. The reviewers' three points reflect one underlying signal (the
heterozygote excess drives F, PCA position and KING) plus the mapping rate. I removed the drafted `flag: PCA outlier`
note at the baseline because it repeated a failure reason; that stays removed, since the PCA position follows from the
same genotypes.

**Question.** Are the current genotypes of SAMN51799584 (DNO0001) usable for ordinary population genomics?

**Comparison.** Its five project peers (same submission, NEBNext fragment WGS, NovaSeq 2x150; 22.6–28.1x) and the full
cohort of 11. DNO0003 (SAMN51799586) has its own allele-balance problem (DEC6), so "ordinary peers" below means the
other nine samples.

**Observation.**

| measure | DNO0001 | other 10 |
|---|---|---|
| raw / filtered het rate | 0.461 / 0.456 | 0.212–0.269 / 0.201–0.261 |
| filtered F (dp10_gq20 F) | −0.723 (−0.760) | −0.006 to 0.228 |
| het rate after AB-only, strict and transversion-only filters | 0.422, 0.439, 0.466 | 0.186–0.252 |
| `het_ratio` to project peers | 1.94 | 0.77–1.24 |
| `ab_mid` / `ab_low_tail` | 0.558 / 0.115 | 0.71–0.83 / 0.026–0.036 (DNO0003 0.127) |
| `private_sites` | 18,977 (about 20% of the panel) | 878–2,464 |
| hom-ref calls at DP 10+ | 29,274 | 50,000–53,000 |
| percent mapped / properly paired | 74.83 / 71.05 | 95.0–99.8 / 93.2–98.8 (project) |
| het Ti/Tv | 1.85 | 2.01–2.08 |

The raw ALT-fraction histogram is flat from 10% to 55% (`kinship/het_hist.tsv`).

**Checks** (`investigations/dno0001_distortion.py`, raw genotypes on the 31 primary autosomes; rerun from the
sample-evidence-v2 root, reads only the local QC VCF and `panel.json`):

1. *Broad allele balance, split by private and shared heterozygotes (DP 15+).* 16,502 private heterozygotes (others
   613–2,243). Only 41% sit at 35–65% ALT, against 57–72% in the other nine; the mode is 10–35% ALT. Its 13,969
   shared heterozygotes are closer to ordinary (66% central against 71–78%). So an unbalanced extra component sits on
   an otherwise ordinary-looking genome. A single diploid animal, however divergent, predicts private heterozygotes
   centred near 50%. That prediction fails.
2. *Excess heterozygosity by region.* Per autosome (`kinship/chromosome_stats.tsv`), the het rate is 1.92 times the
   peer median (range 0.83–2.38), above 1.4 times on 27 of 31 autosomes. In 10-Mb windows it is at least 1.3 times
   in 257 of 325 windows (median 1.94, q90 3.01). The excess is not driven by one region. It does vary along the
   genome: the private share of DNO0001's heterozygotes ranges from near 0 to 0.9 across windows. A few windows are
   less heterozygous than peers (for example CM059774 0.20–0.41, CM059765 0.27–0.46, CM059768 0.25). Even in the 68
   windows below 1.3 times, 48% of its DP 15+ heterozygotes fall outside 35–65% ALT, against 27% in peers. This
   suggests a second component whose difference from the host genome varies regionally (with the host's runs of
   homozygosity left visible), not a uniform calling artefact. It does not identify the component.
3. *Sharing of unusual alleles.* At sites where one other sample is the only carrier (all the rest 0/0), DNO0001 is
   non-reference at 0.12–0.17 of them for every sample except DNO0003 (0.41). Other samples share each other's
   private alleles at 0.03–0.25, highest within their own groups. So DNO0001's extra alleles are not those of any
   cohort member. Its own private alleles are carried by DNO0003 at 0.071 and by every other sample at 0.006–0.014.
   This matches `investigations/dno0001_allele_sharing.py` (DEC6): DNO0003's 0/0 calls show ALT reads at 3.95% of
   DNO0001-only sites against 0.16–0.40%. The 0.41 above is the same link seen from the other side, not a separate
   finding. It shows that the unusual alleles are real DNA present in two libraries, not random errors. It does not
   say which library is the source: 1,688 of DNO0003's low-fraction heterozygotes are absent from DNO0001, so a common
   third source remains possible.
4. *Other-allele reads at homozygotes.* `vis_homref` (0.0055) and `c_hom` (+0.0009) are ordinary, and hom-ALT calls
   with REF reads are fewer than in peers (0.019 against 0.022–0.033). This does not argue against a second
   component: at a high foreign fraction those sites are called heterozygous instead. It only rules out a
   low-fraction, cohort-like contaminant.

**Alternatives considered.**

- *Biology (divergent ancestry, hybrid).* Predicts balanced private heterozygotes and more private hom-ALT calls.
  Instead private heterozygotes are imbalanced, nearly all private sites are heterozygous, and the filtered hom-ALT
  rate is ordinary (0.125 against 0.108–0.136).
- *Depth.* 16.4x is adequate; F is −0.76 at DP 10 and GQ 20.
- *Calling and filters.* The excess survives standard, strict, allele-balance and transversion-only filters.
- *Damage.* No C>T excess (skewed-het Ti fraction 0.627, as in peers).
- *Library and sex.* Ordinary fragment WGS, the same as its peers; recorded female with female X depth (0.94). The
  X shows the same excess (het 0.474 against 0.13–0.235 in other females).
- *One region.* Ruled out (check 2).

**Decision: fail by judgement.** The heterozygote excess is genome-wide, material (about double), not diploid-balanced
and survives every filter set. It meets the third limb of SPEC 6.4: compelling genetic evidence of widespread,
material distortion after the biological, regional and technical checks above. `qc_problems`: "widespread
allele-balance distortion with excess heterozygosity and many sample-only alleles". The cause is not established. A
second, non-cohort DNA component fits best, with 25% of reads unmapped. I do not write `mixed DNA`: the source is
unidentified and there is no direct molecular confirmation.

*Why not pass with concern.* No plausible result of further checks would make these genotypes usable. Under any
explanation offered, the current calls carry a near doubling of heterozygotes that filtering does not remove. A need to
explain the mechanism alone does not justify the middle category. *Why not a pass:* untenable, since F, KING and PCA
position are all distorted by the same calls.

*Checks that could explain the mechanism but not change the outcome:* classify the unmapped reads, look for a second
mitochondrial haplotype, and compare depth at private and shared heterozygotes.

**Downstream.** No change. The sample was already a QC failure, out of the default cohort and the report PCA fit. It
stays in the kinship panel (QC failures are kept there), so DEC1 and DEC6 are unaffected. Counts are unchanged.

**Independent reviewer** (Fable model, read-only, 2026-12-23). It was given the standard first and then the evidence,
not my answer. It reached **fail by judgement**, with the cause left unstated rather than `mixed DNA`, and named pass
with concern as the strongest alternative, rejected because no further check would restore usability. It reran both
investigation scripts and confirmed the figures. Its additional points are adopted above:

- the regional heterogeneity;
- the direction-ambiguity of the DNO0003 link;
- ordinary homozygote measures do not clear the sample;
- F, KING, PCA and the reviewer flags are one correlated signal.

No disagreement.

### SAMN51799586 (DNO0003): pass with concern (DEC6)

**Observation.** The sample passes all three fixed criteria. Against its four other project peers and the species,
measured on the primary panel:

| measure | DNO0003 | other samples (excluding SAMN51799584) |
|---|---|---|
| `ab_low_tail` (raw hets below 20% ALT at DP 15+) | 0.127 | 0.026–0.036 |
| `ab_shift` | 0.098 | 0.020–0.029 |
| `ab_mid_def` | 0.173 | 0.051–0.089 |
| `vis_homref` | 0.0181 | 0.0045–0.0055 |
| `err_hom` | 0.0011 | 0.0002 |
| `private_ab_out` | 0.615 | 0.04–0.12 |
| percent mapped / properly paired | 95.03 / 93.23 | 98.2–99.8 / 96.9–98.8 (project) |

Further detail:

- The raw heterozygote histogram has 2,407 heterozygotes in the 5–20% ALT bins, against 530–640 in peers.
- The directed allele-balance shift is broad. The top partner exceeds the median by only 0.005, so no cohort member
  stands out as a donor.

**Regional check.** The share of heterozygotes outside 35–64% ALT, per autosome, was compared with the median of the
nine ordinary samples (`kinship/chromosome_stats.tsv`). DNO0003 is above the peer median on 29 of 31 autosomes:

- ratio median 1.46
- minimum 0.84
- maximum 2.12

No single region drives the signal. The whole panel gives the same values (`ab_shift` 0.099).

**Prediction tested: mixture with another armadillo of these populations.** Such a mixture predicts that other-allele
reads at homozygotes rise with the other allele's cohort frequency (a positive `c_hom`). That prediction fails:

- `c_hom` is −0.0011, against +0.0008 to +0.0013 in peers.
- The excess other-allele reads sit almost entirely in the lowest-frequency bin: 692 of 24,163 sites against 64 in
  DNO6 (`kinship/hom_bins.tsv`).

The extra alleles are rare in this cohort.

**Prediction tested: the same foreign component as SAMN51799584** (`investigations/dno0001_allele_sharing.py`, raw
genotypes, primary autosomes).

- At the 18,829 sites where only SAMN51799584 is heterozygous and everyone else is called 0/0, DNO0003's 0/0 calls
  (DP ≥ 10) show ALT reads at 3.95% of sites. The other nine samples show 0.16–0.40%.
- At sites where another single sample is the only heterozygote, DNO0003 is ordinary: 2.1%, against 1.6–2.2%.
- Of DNO0003's 4,131 heterozygotes below 20% ALT, 1,159 carry an allele seen only in SAMN51799584 and 1,688 are
  private. Among its 14,176 heterozygotes at 35–65% ALT, only 78 do.

So DNO0003 carries, at a low fraction, the non-cohort alleles that SAMN51799584 carries at a high fraction. Its
mapping loss fits: 95% mapped against 75% for SAMN51799584. I do not name a mechanism. Cross-contamination from
SAMN51799584 and a contaminant common to both are both possible.

**Effect on genotypes.**

- Standard filters (GQ 20, DP 8–3× median, allele balance 0.2–0.8) remove most of the imbalanced calls.
- After filtering, the heterozygote rate is 0.219 and F 0.174, in line with DNO0002 (0.201, 0.228) and DNO6 (0.210,
  0.189).
- About 5% more of its genotypes are masked than in peers (filtered call rate 0.925 against 0.97).
- Raw calls carry roughly 13% extra, allele-imbalanced heterozygotes: raw rate 0.251 against filtered 0.219, while
  peers lose 0.01.

**Decision.** Pass with concern, not a failure and not a plain pass.

- Why not a fail: the filtered genotypes look usable, and the evidence does not show that ordinary filtered use would
  be unreliable.
- Why not a plain pass: the signal is compelling, widespread and specifically matched to a failed sample's foreign
  alleles, and it changes raw genotypes materially. Someone should check before using the animal.
- Next check: estimate the contaminating fraction and identify its source from the reads (unmapped reads, and reads
  carrying SAMN51799584-only alleles). Test whether filtered heterozygotes at 20–35% ALT are enriched for those
  alleles; 89 of 2,512 are, in raw calls.
- Effect: the sample stays a QC pass, stays out of the default cohort and is excluded from the report PCA.

Independent reviewer: pass with concern, about 65% confidence. It named pass with a `DNA quality note:` as the adjacent
call and ruled out a failure. It independently found the SAMN51799584-only allele sharing (its VCF check: ALT reads at
3.9% of 18,198 sites against 0.15–0.4%). I reproduced that in the investigation script before relying on it.

## Kinship (DEC1)

**Calibration.**

- Filtered KING, IBS0 and k0 on the primary panel of 31 autosomes (82,852 sites after site filters); `kinship.html`
  inspected.
- No documented links exist. The five litters are each one genome and P1 calls them "unrelated".
- The highest filtered KING anywhere is 0.0165 (SAMN51799588–SAMN51799589, H2316–H2317). Among litters it is
  0.015–0.016.
- Every review lead has opposite homozygotes at 0.89–1.25 of the unrelated expectation (k0). First-degree pairs would
  sit near 0–0.25 and second-degree pairs near 0.5.
- The whole panel gives the same picture (highest KING 0.0095; minimum k0 0.91).

**Structure.**

- The litters are near zero among themselves.
- H2316 and H2317 sit at about −0.05 to −0.09 to the litters.
- DNO0002, DNO0003 and DNO6 sit at −0.11 to −0.24 to everyone except DNO0002–DNO0003 (−0.034).
- SAMN51799584's row is shifted down against everyone, from its mixed-looking genotypes.
- No other whole-row shift.

All nine review-lead pairs are `unrelated or distant` with high confidence and no cohort effect. No duplicates.
Limitation: with 10 usable animals from several populations the background is thin, but no pair comes near a
relative.

## Default cohort

- Candidates: nine passing wild or wild-possible samples. SAMN51799584 fails and SAMN51799586 has a DNA quality
  concern.
- No `separate` links, no genome sample (the reference animal is not on the sheet) and no haploid-like animals
  (filtered F at most 0.23).
- All nine are selected: the five litters and four Texas A&M animals.
- The selection rests on DEC5 for the four Texas A&M animals. If they were `unknown`, five would remain.
- No `selection.tsv`.

## Populations (DEC9)

**"Arkansas–Louisiana (USA)": the five litters.**

- Shared documented source: wild mothers of the Arkansas facility that stocks the NHDP colony.
- They form one tight genetic cluster (KING about 0; tight group in the report PCA).

**The Texas A&M animals stay unassigned.**

- Their origin is unknown.
- They split into at least three small groups. In the report PCA each of H2316, H2317, DNO6 and DNO0002 takes its own
  axis, with nearly equal variance shares (15%, 14%, 13%, 13%).
- H2316/H2317 are nearest the litters genetically, but geography is unknown and the group is too thin to define.

## Report PCA

- Fitted on nine samples (63,531 sites). SAMN51799584 and SAMN51799586 are excluded (QC failure, DNA quality concern).
- The litters cluster tightly. The Texas A&M animals each sit apart.
- Variance is spread almost evenly over the first four axes, so there is no dominant structure to interpret beyond
  "litters together, others scattered".

## Sign-off

- Date 2026-12-22; agent v2-b88; baseline commit d429668 (as given by the coordinator).
- Sources checked:
  - P1 (full text and Supplementary Information Tables S1–S7, Reporting Summary).
  - P2 (article PDF text, Supplementary Information, Reporting Summary, Peer Review File).
  - P3 (bioRxiv full text, rejected as reuse).
  - P4 (full text, colony stocking).
  - ENA run reports for both projects.
  - SRA experiment records SRX7217097–SRX7217101 and SRX30649005.
  - BioProject records PRJNA1333566, PRJNA591897 and PRJNA1335549.
  - Zenodo record 15131985 (metadata).
  - NCBI Datasets sequence report for GCA_030445035.2 (panel).
- Gaps:
  - No capture locality for the litters' mothers. Power et al. 2018, J Mammal, is closed access and probably would not
    settle it.
  - No source at all for the Texas A&M tissues' origin.
  - P2's platform statement (HiSeq X) conflicts with the SRA records (NovaSeq 6000).
- Independent check: Fable reviewer on sample types, pooling, quadruplet location and DNO0003 DNA quality. It agreed
  on every call; its confidence was moderate on DEC4, DEC5 and DEC6. No outstanding review need beyond the open
  questions below.
- Counts:
  - sequenced 11
  - QC pass 10
  - passing wild (wild or wild (possible)) 10
  - candidates 9
  - selected 9
- Open decisions: none.
- Validation: `validate.py` reports 0 errors and 0 warnings (2026-12-22).
- Report: `report.html` and `papers.md` built and inspected. Checked: the count trail 11 → 11 → 10 → 10 → 9 → 9; both
  collection rows and their source links; the nine settled decisions; the reanalysis notes; and the PCA,
  heterozygosity, QC and relatedness figures with their captions.
- Reassessed: POLICY 56 (judgement), 2026-12-23, v2-p56-13: SAMN51799584 (DNO0001), the only reviewer-dependent failure, re-decided on evidence as fail by judgement (DEC10, new; no prior decision to supersede): widespread allele-balance distortion with excess heterozygosity and many sample-only alleles, on 27 of 31 autosomes and surviving all filter sets (investigations/dno0001_distortion.py); cause not established. Independent check: Fable reviewer, given the standard and evidence without my answer, reached the same outcome with the cause unstated; no disagreement. Downstream unchanged (DEC1, DEC6, kinship panel, PCA fit); validate 0 errors, 0 warnings; report rebuilt and inspected; counts unchanged (sequenced 11, QC pass 10, passing wild 10, candidates 9, selected 9).
