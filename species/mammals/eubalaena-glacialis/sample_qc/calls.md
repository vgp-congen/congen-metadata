# Calls: Eubalaena glacialis (North Atlantic right whale)

Fresh review under SPEC 0.2, started 2026-12-22 by v2-b73 from baseline `d429668`. Fifteen sheet samples from four BioProjects: 12 biopsied whales from Crossman et al. (P1, PRJNA914998), one cell culture from Árnason et al. (P2, PRJNA389516), the DNA Zoo kidney sample of the reference calf (PRJNA512907) and one tissue from an unpublished UC Riverside project (PRJNA1018098).

An independent reviewer (Fable model, read-only) was given the evidence and rules for the consequential questions below without my answers. Its reading is recorded in each section.

## Sources and BioProjects

- **PRJNA914998 → P1, data_availability.** The data statement names the BioProject and the 2023 runs. Three sheet samples also use 2024 `*_raw_fastq` runs. Their read counts equal P1 Table S1 raw reads, so they are P1's raw reads and are covered by the same statement (DEC12).
- **PRJNA389516 → P2, data_availability.**
- **PRJNA512907 → D3 (DNA Zoo dataset description), sample_match (DEC11).**
  - No paper describes this specimen.
  - The README names sample "Sample2475" and WGS library "DNA550". These match the BioSample isolate and the sheet run's LibraryName, and ENA places the run's experiment SRX7735936 on this BioSample.
  - The README does not cite accessions, so the link is a match of identifiers, not a data statement. It is convincing: the names are unique within DNA Zoo's release, and the species, tissue and sex all agree.
  - The BioProject's linked papers are umbrella DNA Zoo papers and are rejected.
- **PRJNA1018098 → none found.** Europe PMC searches by BioProject, study, BioSample and run returned 0 hits. Title and author searches found only unrelated KRTAP papers.

## Data type and pooling

All 15 are individual WGS. Methods state one PCR-free library per biopsied whale for P1, and one culture or one tissue for the others. No pooling signal was found. SRA strategy agrees.

**Repeated reads (DEC12).** For SAMN32366530, SAMN32366532 and SAMN32366536 the sheet lists both runs of one animal:
- the 2023 run: the authors' Trimmomatic-trimmed, merged, duplicate-marked alignments;
- the 2024 run: the raw reads of the same sequencing.

The pipeline therefore saw each read twice. That explains the 45–47% duplicate rates; single-run right whales have 5–10%. Data type is unaffected. The effect on genotypes is assessed under DNA quality below. `proposals.md` asks for one run per sample.

## DNA quality (POLICY 23, 47)

**Comparison basis.** The full kinship cohort is in `kinship/qc_comparisons.tsv`.
- The 12 P1 whales share protocol, lanes and caller. The nine single-run P1 whales plus SAMN14122067 and SAMN37420687 serve as the peer group.
- SAMN07201758 is divergent and is excluded from peer ranges.
- Investigation scripts are in `investigations/` (POLICY 50), rerun from the repo root:
  - `shared_site_shift.py`: allele-balance shift and low-ALT tail at private versus shared sites;
  - `private_hets_after_filters.py`: private heterozygotes surviving GQ ≥ 20, DP ≥ 8 and AB 0.2–0.8, by substitution class;
  - `sex_dosage.py`: X and Y depth relative to autosomes.

### SAMN32366534 (Egl336_1b): fail by judgement (DEC2)

**Observation.** All values are compared with the other right whales.
- **Private sites:** raw private panel sites 4,026, against 146–1,868.
- **Low-ALT private heterozygotes:** 2,407 private heterozygotes at DP ≥ 15, 71% with ALT fraction below 0.20. Peers have 131–464, mostly balanced.
- **After standard filters:** 1,461 private heterozygotes survive, against 118–462 in single-run whales. That is about 1,000–1,300 excess, roughly 15–18% of its heterozygous calls, spread over all six substitution classes (Ti/Tv about 1.6).
- **Heterozygosity and F:**
  - het_ratio 1.20 on jointly called sites;
  - filtered F 0.322, against 0.389–0.521;
  - raw F 0.137, against 0.31–0.51;
  - ab_low_tail 0.252, against 0.009–0.069;
  - ab_shift 0.135, against 0.003–0.082.
- **Missingness:** filtered call rate 0.77, against 0.84–0.996. F_MISS 0.072 at 33×, the highest among the right whales.
- **Library metrics:**
  - proper pairs 91.8%, against 96.7–99.1%;
  - P1 Table S1 shows only 83.22% of the genome at ≥10× despite 43× mean depth;
  - P1 also has the fewest variable sites passing its own filters (955,357, against about 1.2 million).
- REV2 flagged the sample: "missingness somewhat high given depth, clusters away from others".

**Checks.**
1. **Regional:** heterozygote excess and allele-balance skew are elevated on every one of the 20 autosomes and on the X (`kinship/chromosome_stats.tsv`). The excess is not regional.
2. **Mixture with another right whale:** this predicts skew at shared sites and a shift correlated with partners at shared sites.
   - At shared sites the shift is 0.020 and the low-ALT tail 4%, close to SAMN32366533 (0.018, 3%).
   - The kinship.py shift (0.135, uniform across all 14 partners) is driven by private low-fraction calls, which lower the hom-REF-partner group.
   - Homozygote other-allele reads are not distinctive (c_hom 0.0021, within peers).
   - Within-species mixture is therefore not supported.
3. **Male DNA:** `sex_dosage.py` shows X/autosome depth 0.905 and only 6 called Y sites, the same as other females. No male DNA was detected.
4. **Genuine biology** (immigrant or hybrid ancestry): this would give balanced heterozygotes. 71% of private heterozygotes below 20% ALT rules it out.
5. **Library protocol:** shared with 11 other P1 whales that look ordinary, so the protocol does not explain it.

**Call.** Compelling genome-wide distortion of the current genotypes that survives standard filters. It inflates heterozygosity by about 20% and adds about a thousand false singletons. It makes relationship estimates filter-dependent: KING with SAMN32366536 is 0.000 raw, 0.104 filtered and 0.131 strict. Its cause is unresolved; DNA from a more divergent source or a library artefact are both possible, and `mixed DNA` is not claimed. Published reason: "excess allele-imbalanced private heterozygous calls on every autosome".

**Adjacent outcome.** Pass with concern would fit if standard filters brought the calls back to the peer range. They do not: het_ratio is 1.20 and private heterozygotes are 3–12× peers. No further diagnosis is needed to decide that ordinary use is unreliable.

**Independent review:** fail by judgement (moderate confidence; pass with concern adjacent); mixed DNA not supported. The reviewer added its own check: at 20,821 sites where SAMN07201758 is hom-ALT and no other right whale carries ALT, SAMN32366534 shows an ALT read at only 1%. So the extra alleles do not come from the SAMN07201758 lineage. No disagreement.

### SAMN32366530 (Egl013-3qa): pass with concern (DEC3)

**Observation.**
- **Depth:** the shallowest right whale (median genotype DP 14).
- **Private sites:** raw private sites 1,868, the highest after SAMN32366534.
- **After standard filters:** 858 private heterozygotes survive, against 118–462 in single-run whales. They are dominated by T>G (240) and C>A (159), against 11–38 per class in single-run peers.
- **Heterozygosity:** het_ratio 1.10; filtered F 0.389.
- **Heterozygote Ti/Tv:** 1.60, the lowest in the cohort (others 1.85–2.19).
- **Transversion sensitivity:** tv_delta_het_rate +0.0087, the only clearly positive value. Extra heterozygotes are transversion-rich.
- **Allele-balance shift:** kinship.py ab_shift is 0.082. At DP ≥ 15 the shift at shared sites is ordinary (0.004).
- **P1 coverage:** Table S1 shows 81.18% of the genome at ≥10×.

**Corroboration.**
- The same private C>A/T>G excess appears, weaker, in SAMN32366532 (80 T>G, 51 C>A) and SAMN32366536 (67, 63). These are the other two samples whose sheet input repeats the reads, and the excess is absent from all nine single-run P1 whales.
- My hypothesis, not demonstrated: the duplicate kept by marking may often be the untrimmed raw read, carrying low-quality tails. That would explain an artefact class tied to the repeated input. Depth alone cannot produce excess heterozygotes.
- Regional check: heterozygote rate exceeds the peer maximum on 17 of 20 autosomes, so the excess is broad.

**Call.** The current genotypes carry about 500 excess false singletons, roughly 7% of heterozygous calls, and about a 10% heterozygosity excess after standard filters. That matters for diversity estimates in a low-diversity species. Shared variation is ordinary, and a plausible technical cause exists that a re-call could settle. The sample passes, with the concern note and the check "Check calls made from the 2023 run SRR22863740 alone against depth-matched peers". It is out of the default cohort.

**Independent review:** pass with concern (low–moderate confidence); pass with notes is close if about 500 false singletons are judged immaterial. Same recommended check. No disagreement.

### SAMN32366532 and SAMN32366536: pass with notes (DEC4)

Raw calls show the same repeated-read artefact signature: private sites 512 and 765; ab_shift 0.026 for both; elevated T>G and C>A private skewed calls. After standard filters, private heterozygotes are 275 and 408, within the single-run range of 118–462. het_ratio is 1.00 and 1.02. Informational note only. **Independent review** agreed.

### Others

- **SAMN07201758:** genotypes look like a clean diploid genome. Allele balance is ordinary (ab_mid_def 0.023, the lowest); depth is even across autosomes. Its extreme F and KING reflect divergence (DEC5), not quality. Depth 9.9× passes the fixed criteria. REV2's flags (lowest depth; accepted proposal het_f < −0.1) are below the bar.
- **SAMN14122067:** het_ratio 0.86 and F 0.52 are the highest of the cohort. This is consistent with a more inbred calf; allele balance is ordinary. No quality concern.
- **The remaining nine:** ordinary.
- **Damage screen** (`kinship/substitutions.tsv`): no C>T-specific excess in any right whale. SAMN32366534's excess is spread over all classes. The repeated-read samples' excess is C>A/T>G.
- **REV1 fails:** REV1 failed SAMN07201758, SAMN14122067 and SAMN37420687 with the reason "Each are a bioproject with a single sample.", which is not counted (§6.4).

## Species identity and cultured cells: SAMN07201758 (Egl_F68)

**Question.** Is SAMN07201758 another species, genetically divergent, or an ordinary right whale (DEC5)? Is it a long-term cell line (DEC6)?

**Evidence.**
- **Genetic divergence:**
  - homozygous ALT at 38.6% of filtered calls, against 0–4% for the other 14;
  - heterozygous at 42%, against 7–10%;
  - 64,042 of the 96,971 filtered panel sites are polymorphic only because of it;
  - median KING −5.9;
  - uniform across all 20 autosomes.
- **Not a mixture:** heterozygote allele balance is ordinary. Its genotypes look like a clean, highly heterozygous diploid genome that differs from the North Atlantic right whale at many fixed sites.
- **Heterozygosity leads:**
  - P2 table S3 gives 2,675,248 heterozygous sites against the bowhead genome, similar to fin and humpback whales;
  - P1 Table S1 reports about 1.2 million variable sites per North Atlantic right whale and about 6 million per southern right whale;
  - P2's fig. S10 caption notes an unexplained artefact in this genome's PSMC bootstraps.
- **Records:** the record names only the species; the BioSample has no organism attribute, and ENA and P2 call it a North Atlantic right whale.

**Call.**
- **Species name:** POLICY 27 needs an independently supported name: either a reliable source identifying this individual, or an identified reference specimen of another taxon in the cohort. Neither exists; no southern or North Pacific right whale is in the VCF. Genetic divergence alone gives `flag: genetically divergent (another species or a highly structured population)`. It stays in the diagnostic cohort, is excluded from the default cohort and is projected in the PCA. A southern right whale origin is a lead for a human, not a finding.
- **Cell line:** P2 says the cultures were "established by the first author, 1969 to 1974"; no source calls them immortalised or continuous. Genotypes show no culture damage: allele balance and relative depth are ordinary on every autosome, and there is no loss-of-heterozygosity pattern. So this is `flag: DNA from cultured cells`, not a long-term cell line (POLICY 29).
- **Sex:** X/autosome depth 0.48 suggests a male (record "not determined"). This is recorded in `attention` only.

**Confidence:** high for the divergent flag; high that no name can be assigned.

**Independent review:** same calls. It added that the sample makes about two-thirds of the panel polymorphic, so absolute k0 is distorted and opposite counts and k0n should be read instead. That was done, with a right-whale-only background check under Kinship.

## Sample type

- **P1 whales (12):** `wild`, basis paper. P1 describes field biopsies of free-ranging whales across the western North Atlantic range. Each sample is matched to its Table S1 row by run accession and sample name.
- **SAMN14122067:** `wild`, basis record. It is the same animal as the reference specimen (DEC8), whose record describes "a male calf that beach-stranded".
- **SAMN07201758 and SAMN37420687:** `wild (possible)`, basis judgement (DEC7).
  - **What the sources say:**
    - SAMN07201758: only that DNA came from a 1969–1974 culture;
    - SAMN37420687: only "Atlantic Ocean" and a collection-style isolate number "Z 28311", with age, date, sex and tissue missing;
    - neither has a paper.
  - **Why wild is favoured:** a free-living right whale, biopsied, stranded or taken, is the only realistic origin for a baleen whale culture or tissue.
  - **Why only "possible":** no source documents the animal or how it was sampled. SPEC 6.1.1 reserves an unqualified type for an origin a source establishes. A collection number alone is a provider (POLICY 54).
  - **Effect:** `wild (possible)` keeps SAMN37420687 eligible for the default cohort. SAMN07201758 is excluded by its divergent flag regardless.
  - **Independent review:** `wild (possible)`, judgement, for both. My initial leaning was unqualified `wild` on the biological argument alone. I adopted the reviewer's reading as the better fit to SPEC 6.1.1, since no source states origin; the count is unchanged.

## Genome sample and provenance: SAMN14122067 (DEC8)

**Question.** Is the DNA Zoo kidney sample the reference individual of GCA_028564815.2 (VGP mEubGla1, BioSample SAMN32746534)?

**For:**
- The reference record says the DNA Zoo Hi-C data SRX7735937 and SRX7735938 come "from the same animal". ENA assigns those experiments to SAMN14122067.
- The DNA Zoo storage ID "NM15K569C" equals the reference Field ID "NMMTB_NM15K569C".
- Locality agrees (Amelia Island, Florida). Field collectors agree (NOAA/T. Rowles/B. Bonde in the DNA Zoo notes; Teri Rowles and Bob Bonde in the reference record).
- Species, tissue (kidney) and sex (male) agree.
- **Decisive genetic prediction:** the assembly individual should carry almost no homozygous ALT calls against its own genome. SAMN14122067 has 0 filtered hom-ALT calls in 96,552, against 1,986–3,826 for every other right whale.

**Against:**
- The reference record's collection_date 2020-03-08 postdates the DNA Zoo BioSample's release (2020-02-17), and the DNA Zoo fastq names carry 2019 dates. 2020-03-08 cannot be the collection date; it may be a later handling date.
- The DNA Zoo BioSample lists other collectors (Julia Jones, Liz McCrae) and a placeholder date.

These are record inconsistencies, not evidence of a second animal. An identical twin is implausible and would not reconcile the dates either.

**Call:** same animal, high confidence. Consequences:
- note `genome sample`;
- never a default-cohort candidate (POLICY 38);
- records of the reference specimen count for it, so the stranding locality and coordinates are used (location_basis record). The conflicting date is not used, and the conflict is in `attention`.

**Independent review:** same, high confidence; leave the date out. Agreed.

## Kinship calibration and relationships (DEC1, DEC9, DEC10)

**Panel.**
- Primary: autosomes CM053039.1–CM053058.1 plus the chr5 unlocalized scaffold.
- Sex-linked: X CM053059.1 and Y CM053080.1 plus Y unlocalized scaffolds. JAQRBJ010000047.1 has no VCF records and was left out after checking its ID.
- Organellar: none in the GenBank assembly (D4).
- Sex chromosomes behave as expected: recorded males and the two male-like unrecorded samples have X/autosome depth about 0.5 and few X heterozygotes; females about 0.9–1.0.
- The whole panel gives the same picture.

**Calibration** (`kinship/kinship.html`, `pairs_stats.tsv`). Among the 13 right whales other than SAMN07201758 and SAMN32366534:
- **Background:** median filtered KING −0.005 (interquartile −0.020 to 0.023); median opposite-homozygote rate 0.0136 (interquartile 0.0124–0.0144).
- **Parent–offspring:**
  - SAMN32366532–SAMN32366538: KING 0.243, 3 opposite homozygotes in 94,545 sites;
  - SAMN32366533–SAMN32366537: KING 0.239, 5 opposite homozygotes;
  - stable at strict (1 and 3 opposite), tv, dp6 and dp10 settings, and in the whole panel;
  - hetconc about 0.5 and the records (different catalogue IDs and sexes) exclude duplicates.
- **Second degree:**
  - SAMN14122067–SAMN32366537: KING 0.120, 586 opposite;
  - SAMN32366527–SAMN32366532: KING 0.119, 682 opposite;
  - about half the background opposite rate.
- **Weaker ties:** SAMN32366530–SAMN32366533 (0.079) and SAMN32366529–SAMN32366530 (0.061), at about two-thirds of background.
- **Background tail, unrelated or distant:** SAMN32366529–SAMN37420687 (0.058), SAMN32366528–SAMN37420687, SAMN32366531–SAMN32366535 and SAMN32366531–SAMN37420687.

**Background check.** SAMN07201758 dominates allele frequencies, so `kinship.py --background` was run with the 13 right whales other than SAMN07201758 and SAMN32366534 (temporary file; membership as listed). k0 against that background:
- parent–offspring 0.002–0.004 (expected 0);
- second-degree pairs 0.45 and 0.53 (expected 0.5);
- SAMN32366534–SAMN32366536 0.43;
- SAMN32366530–SAMN32366533 0.64 and SAMN32366529–SAMN32366530 0.66;
- SAMN32366529–SAMN37420687 0.78;
- SAMN32366528–SAMN37420687 0.84.

This confirms the classes.

**Whole-row shifts:** none among the 13. SAMN07201758 (divergent) and SAMN32366534 (distorted genotypes, median KING −0.043) are shifted for the reasons above.

**Pedigree consistency.** P1 removed Egl 276-1 (SAMN32366532), Egl 312-1a (SAMN32366533) and SID 181803 (SAMN32366536) as first-degree relatives, without naming partners. The first two match our parent–offspring pairs. The records suggest SAMN32366538, an adult male sampled 1997, is the father of SAMN32366532, a juvenile female sampled 1997. That is not needed for any decision.

**SAMN32366534–SAMN32366536 (DEC10): uncertain, leaning second degree.**
- SAMN32366536 has no elevated partner except SAMN32366534, so this is presumably P1's pair.
- Our KING is 0.104 filtered and 0.131 strict, but 0.000 raw, because SAMN32366534's false heterozygotes depress it.
- 450 opposite homozygotes exclude parent–offspring. Background k0 0.43 is nearer second degree (0.5) than full siblings (0.25).
- P1's φ > 0.177 leans the other way.
- Cohort effect `record`. This is moot because SAMN32366534 fails; SAMN32366536 keeps no first-degree link to any eligible animal.

**Independent review:** same classes for all pairs; 534–536 uncertain, leaning second degree. Agreed.

## Default cohort (DEC14)

- **Candidates:** 11 passing wild or wild (possible) whales, after excluding:
  - SAMN07201758 (divergent);
  - SAMN14122067 (genome sample);
  - SAMN32366530 (DNA quality concern);
  - SAMN32366534 (fail).
- **Separate links:** SAMN32366538 is kept over SAMN32366532 and SAMN32366533 over SAMN32366537, by higher depth.
- **Result:** 9 selected.
- **Remaining ties:** recorded weaker ties cost nothing. Of the second-degree pairs, SAMN32366527–SAMN32366532 lost SAMN32366532 to its parent–offspring link, and SAMN14122067–SAMN32366537 has neither member selected. SAMN32366529–SAMN32366530 and SAMN32366530–SAMN32366533 involve the excluded SAMN32366530.
- **Family structure:** no extended family is over-sampled. The two parent–offspring pairs are separate families, and the other ties are scattered single links.
- **Coverage:** the set covers Bay of Fundy (five), Florida (two), the Atlantic Ocean sample (one) and Roseway Basin (none; SAMN32366537 is removed as a relative). Cape Cod Bay is covered only by SAMN32366530, which is out on its concern.
- **Limitations:**
  - the species is one small population with elevated background relatedness, so members are pruned for close relatives only;
  - re-calling SAMN32366530 from one run could add it back.

## Populations (DEC13)

One population, "Western North Atlantic right whale", for all 14 right whales except SAMN07201758.
- **Source:** P1 states the species survives as a single population.
- **Genetics:** in the report PCA (12 fitted samples, 24,329 SNPs) the first four axes explain 14.8%, 12.9%, 12.0% and 11.6% of variance. Each axis is driven by one or two individuals or a family (for example PC1 by the related SAMN14122067 and SAMN32366537), not by sampling area.
- **Sampling areas:** Bay of Fundy, Roseway Basin and Cape Cod Bay samples do not separate from the Florida calving-ground samples. These are seasonal habitats of one migratory population.
- SAMN07201758 is unassigned (divergent).

## Records and labels

- Labels follow the record rule. Several P1 samples use catalogue-style isolate values (NEA####), which match P1's "Ind ID".
- No coordinates were corrected. Countries were added from P1 coordinates (Bay of Fundy and Roseway Basin in Canadian waters; Cape Cod Bay and Florida in the USA).
- The Florida points are offshore, on the calving ground.

## Sign-off

- **Date:** 2026-12-22. **Reviewer:** v2-b73. **Baseline commit:** `d429668`.
- **Sources checked:**
  - P1 (full text and supplement Table S1/S3);
  - P2 (full text and supplementary tables);
  - P3 (reuse);
  - DNA Zoo README (D3);
  - ENA reports and XML (D1, D2, D7, D8);
  - BioProject records (D5, D6);
  - assembly sequence report (D4);
  - reference BioSample.
- **Remaining gaps:**
  - no paper for PRJNA1018098 (SAMN37420687);
  - no source for the origin of the SAMN07201758 culture (earlier Árnason papers not open access);
  - P3's Table S1 (reproductive histories) not downloaded;
  - the cause of SAMN32366534's distortion is unresolved.
- **Independent check:** Fable reviewer on DEC2, DEC3, DEC4, DEC5, DEC6, DEC7, DEC8, DEC9 and DEC10. It agreed throughout; its sample-type reading (`wild (possible)`) was adopted. No outstanding review need beyond a human look at the SAMN32366530 concern (re-call from one run).
- **Counts:**
  - sequenced: 15;
  - QC pass: 14;
  - passing wild (including wild (possible)): 14;
  - default-cohort candidates: 11;
  - selected: 9.
- **Open decisions:** none.
- **Validation:** `validate.py` 0 errors, 0 warnings (2026-12-22).
- **Report:** generated `report.html` and `papers.md` were inspected.
