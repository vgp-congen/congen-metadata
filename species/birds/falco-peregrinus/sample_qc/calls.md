# Judgement calls: falco-peregrinus

Fresh review under SPEC 0.2 by v2-b23, 2026-12-21. 91 sheet samples in four BioProjects: PRJNA686418 (35 Eurasian Arctic birds, Gu et al. 2021, P2/P3), PRJNA979930 (53 birds of all subspecies, Johnson et al. 2023, P1), PRJNA794321 (2 falconry birds, Wilcox et al. 2022, P4) and PRJDB7811 (1 NIES cultured-cell sample, no paper found). Reading notes are in `papers_notes.md`; decisions in `decisions.tsv`. Mapped assembly GCA_023634155.1 (bFalPer1, female); the reference animal is not on the sheet.

An independent reviewer (Fable) was given the rules and evidence for questions 1-6 below before seeing my answers; its readings are recorded under each topic and summarised in "Independent review".

## Sample type

All 91 samples are `wild`.

- **PRJNA686418 (35 birds)**, `paper`: "Blood samples were collected for the genome resequencing of 35 peregrines across the Eurasian Arctic range (10 from Kola, 5 from Kolguev, 11 from Yamal and 9 from Kolyma)" from "56 wild peregrine falcons", adults trapped at nests and nestlings tagged before fledging (P3 Reporting Summary, Supplementary Information). The BioSample names carry the area and the counts match.
- **PRJNA979930 contemporary blood (46)**, `paper`: P1 "56 blood samples and seven toe‐pad tissues were obtained from wild caught peregrine falcons or museum specimens", and P1 avoided areas where captive-reared birds were released. Each bird matches a Table S1 row.
- **DEC12: SAMN35616027 (Fp_brookei_unknown_Falco54) and SAMN35674432 (Fp_peregrinator_unknown_FALCO8)** have no locality in the record or Table S1. The "Falco#" codes form a collector's series that also contains a Dubai bird, so a falconry origin is conceivable, but no source says so and P1's wild-caught statement covers every contemporary blood sample. Genetically Falco54 sits with the Spanish brookei (KING 0.004-0.008) and FALCO8 with the South Asian peregrinator birds; neither looks like mixed-subspecies stock. `wild`, `paper`; a record that the series came from falconers' or breeders' birds would change this to `wild (possible)`. Fable agreed (moderate-high confidence).
- **Museum toe-pads (7)**, `paper`: AMNH study skins collected 1884-1959 at wild localities (P1 Table S1 §, BioSample isolates AMNH_...).
- **DEC5: SAMN24625190 ("Peregrine") and SAMN24625194 ("Black Shaheen")**, `paper`: falconry birds sampled "during the course of normal veterinary care" at UAE falcon hospitals. P4 Table 1 gives Origins "Wild" for each of them, against "Captive" for the two gyrfalcons, so the source separates wild-origin from captive-bred birds bird by bird. A wild-born bird later kept by falconers stays `wild` (POLICY 19); no `(possible)` because the per-bird statement leaves no credible competing account. Fable agreed.
- **SAMD00156794 (NIES)**, `record`: the BioProject says the skin came from "accidentally killed individuals"; the BioSample gives biotic relationship "free living". The cells were cultured afterwards.
- **Fpj-4 SAMN36403199 and Fpj-5 SAMN36403200**: wild by P1. The Japan Falconiformes Center submitted them, and their environment fields (urban biome, paved parking lot) describe birds found in town. They fail on depth anyway.

## Data type and pooling

No pools; every sample is one bird. All `WGS` except the two PRJNA794321 birds: these are `WGS: 10x`, from P4 Methods ("10X Chromium Genome") and ENA design text "10X Genomics Chromium Linked-Reads" (DEC4, POLICY 11). P3 reports 10x phasing data for ten of the PRJNA686418 birds (Supplementary Table 12). However, no sheet run of that project has linked-read wording in ENA, and their proper-pair rates (about 98%) and missingness match the project's other runs, so they stay `WGS`. The two Fpj runs have SRA LibrarySelection "DNase", but P1 and the ENA design text describe an ordinary NEB Next Ultra shotgun library, so they are `WGS`; this is noted in `attention`.

## Provenance

- **DEC13 (PRJNA686418)**: the birds take their study area from their names. Coordinates are the source's "central locations" for each area (Reporting Summary), converted from degrees, minutes and seconds, with basis `paper`. `location_notes` says the nest site is unknown.
- **PRJNA979930**: `geo_loc_name` is normalised to Country: Region, Locality. The coordinates come from `lat_lon` where given: the three ernesti specimens, Sri Lanka, Madagascar, Fpj-4 and Fpj-5. The record's "Straits of Magellen" is spelled Magellan.
  - SAMN35674444 (JJ002) was trapped on migration at South Padre Island, Texas. That is its wild sampling locality; its breeding origin is unknown and is said so in `location_notes`.
  - Fpj-4 and Fpj-5 carry two different points in Aichi, so each describes where that bird was found, not a facility.
  - Falco54 and FALCO8 have no provenance.
- **DEC5**: the falconry birds get the country P4 gives as their origin, Mongolia and Pakistan, at country level only. The hospitals are providers.
- **SAMD00156794**: Japan: Gifu from the record. The NIES Time Capsule is the cell bank.

## Sex labels (no decision)

The Z/W pattern in `kinship/chromosome_stats.tsv` splits the cohort into two clear groups.

- **ZW group (female).** Z is at about half the autosomal depth and W is called at most sites. This group holds all four birds recorded as female: SAMN24625190 and SAMN24625194 (BioSample sex), and SAMN36403200 and the reference (title or record).
- **ZZ group (male).** Z is at autosomal depth and W is mostly uncalled. This group holds the recorded male SAMN36403199.
- **Conflict with P3.** P3 Supplementary Information names Kola2, Kola4 and Kola6 as males and Kola3, Kola5 and Kola7 as females. In these calls SAMN17118395 (Kola2), SAMN17189680 (Kola-4) and SAMN17126931 (Kola6) fall in the female group. SAMN17118869 (Kola3), SAMN17120643 (Kola5) and SAMN17125946 (Kola7) fall in the male group.

I did not enter P3's six labels in `kinship/sex.tsv`. I did not change any label, and I did not treat the conflict as a swap of sample identity. A sex-associated pattern alone cannot do either (AGENTS), and the cause is unresolved: possibly the paper's labels, possibly naming. Nothing in QC or the cohort depends on it. It is noted in `attention` for the six birds.

## DNA quality

Comparison groups (`kinship/comparison_groups.tsv`) are by protocol: modern NovaSeq blood (PRJNA979930), PRJNA686418 blood, museum toe-pads, 10x, MiSeq japonensis and cultured cells. Population structure is strong: island subspecies have filtered F of 0.6-0.95. Heterozygosity is therefore always compared within population or against panel-to-pipeline consistency, never against a species median. Eight samples fail the depth rule: SAMN17120983, SAMN17125938, SAMN17141518, SAMN17141580, SAMN35674410, SAMN35674430, SAMN36403199 and SAMN36403200. Their reviewer calls were tool depth fails accepted by both reviewers.

### Kola1, SAMN17117209 (DEC2): fail by judgement

- **The run record.** The sheet combines SRR13320258 (library BDSW200013093, 51.3 Gb, titled Kola-1) with SRR13274499. ENA gives SRR13274499 sample alias Kola1 but experiment title "Yamal10" (D5 SRX9704325, D2). It is 45.1 Gb with flow-cell-style library name H3C5MDSXY, shared with the Kolguev birds.
- **Genotypes.** Filtered F is -0.578 (pipeline -0.463, flagged by both reviewers' accepted tool proposals). ab_shift is 0.219 against 0.0001-0.008 in project peers, ab_mid_def 0.695 against about 0.02, and het_ratio 1.73. Skew is raised in all six substitution classes. The top shift partner is Yamal10, SAMN17169283 (0.333).
- **Against Yamal10.** Across 80,187 joint sites there are 0 opposite homozygotes, and 9,549 of Yamal10's 9,565 heterozygotes are heterozygous in Kola1. Kola1 has 18,352 heterozygotes, so it holds Yamal10's genome plus about 8,800 further heterozygotes. KING is 0.2695, unchanged at dp6, dp10 and transversions.
- **Sex chromosomes.** Fable's check: Kola1 has Z at 0.77 relative depth and W at 0.35 with W called at 95% of sites, while Yamal10 is ZZ. This fits a roughly even mix of a ZW and a ZZ bird.
- **Not regional.** Every autosome shows the skew.

The genotypes are calls from reads of two animals. A run label that names another bird plus a matching, genome-wide abnormality is a documented problem tied to these data, so this is a fail, not a concern: nothing more is needed to know the calls are unusable.

The wording "reads from two animals combined (Kola1 and Yamal10)" follows Fable. Where the mixing happened (a mis-attached run or a mixed tube) cannot be told from these files, so `mixed DNA` is not used. Calls from SRR13320258 alone would need a fresh assessment.

**Yamal10, SAMN17169283.** Its own row is ordinary (filtered F 0.046, ab_shift 0.008, best other KING 0.017). It passes and stays eligible.

**The SAMN17117209-SAMN17169283 pair.** It reflects shared reads, not kinship: `unrelated or distant` (no relationship supported, none testable), same_animal `no`, outcome `not needed`, cohort `none`. The pair has basis `judgement`. The reviewers' tool "relative" call on Yamal10 rested on this artefact (PLINK 0.271). Fable agreed on every point.

### Museum toe-pads (DEC3): six fail, one concern

The samples are SAMN35616033 (BN1-137), SAMN35616034 (BN140), SAMN35616035 (BN142), SAMN35616036 (BN135), SAMN35616037 (BN136), SAMN35674428 (BN144) and SAMN35674429 (BN145).

**Documented damage.** P1 verified "nucleotide misincorporation patterns typical of degraded DNA" in all seven libraries with mapDamage (Fig. S1). P1 then trimmed 5 bp from read ends and rescaled base qualities before calling. The pipeline behind our genotypes did neither.

**Panel diagnostics against modern NovaSeq blood** (`qc_comparisons.tsv`, medians, museum range in brackets):

| Diagnostic | Museum | Modern |
|---|---|---|
| ab_shift | 0.106 (0.040-0.136) | 0.014 |
| ab_mid_def | 0.275 (0.20-0.31) | 0.041 |
| vis_homref | 0.024 | 0.0025 |
| hom_mixed | 0.0073 | 0.0006 |
| skew_ti_fraction | 0.76 | 0.67 |
| ct_skew_fraction | 0.54 | 0.29 |
| ab_low_tail | 0.114 | 0.014 |

The museum birds are deeper than the modern ones, which should make them cleaner, not dirtier.

**Full call set.** `investigations/het_excess_checks.py`, check 1, regresses pipeline heterozygosity (individuals.het, about 22 M sites) on panel filtered heterozygosity across 72 modern samples. Kola1, the 10x pair and the museum samples are left out of the fit. Residual sd is 0.0037 and the modern maximum is +0.0067.

| Sample | Excess heterozygous calls | tv_delta_het_rate |
|---|---|---|
| BN140 | 58% | -0.0076 |
| BN136 | 52% | -0.0084 |
| BN135 | 48% | -0.0096 |
| BN1-137 | 44% | -0.0080 |
| BN145 | 39% | -0.0123 |
| BN144 | 23% (residual 0.021, more than 5 sd) | -0.0107 |
| BN142 | 2% | -0.0058 |

The modern tv_delta_het_rate range is -0.0068 to +0.0046.

**Checks.**
- **Not regional.** Skewed-heterozygote fractions are raised on every autosome with usable counts (`chromosome_stats.tsv`).
- **Not population.** BN142 is the same subspecies and island as BN1-137 and BN140 and shows no excess. BN144 and BN145 come from the same locality and differ by 0.5 M heterozygotes.
- **Panel limit.** Private heterozygotes on the AF ≥ 0.01 panel are too few to test (44 Ti, 6 Tv in total), so the panel cannot see singleton damage directly.

**Call.**
- **Fail by judgement: BN1-137, BN140, BN135, BN136, BN145 and BN144.** Damage is documented for these libraries, and the genotype abnormality matches it: about 23-58% of heterozygous calls in the full call set are in excess, transition sensitivity is beyond every modern sample, and allele balance is distorted on every chromosome. That meets the "direct molecular evidence accompanied by corresponding genotype abnormalities" standard. The phrase used is "excess heterozygous calls in a toe-pad sample with documented DNA damage".
- **Pass with concern: BN142.** It has no measurable heterozygote excess and its transition sensitivity is inside the modern range. Its read-level other-allele signal, however, is 5-8 times modern (vis_homref 0.018, hom_mixed 0.003). Its ab_shift of 0.046 is above every non-Fiji modern bird, and damage is documented for its library. Next check: singleton heterozygote Ti/Tv in the full call set or read-end C>T against modern controls, or recall with damage-aware processing.

**Disagreement with Fable.** My first reading put BN144 at pass with concern and the other five at fail. Fable read BN144 as a weaker fail, on the full-call-set excess (16-23%, against modern FALCO8 as a direct peer) and transition sensitivity beyond the modern range. I reproduced both numbers (check 1: 23%, residual more than 5 sd beyond the modern maximum) and changed BN144 to fail, with moderate confidence. Concern remains the adjacent outcome if one requires the excess to be shown transition-specific in the full call set; these files cannot show that. Fable and I agree on BN142.

The consequence: no ernesti, furuitii or museum peregrinator bird enters the default cohort.

### 10x linked reads (DEC4): pass with notes

SAMN24625190 and SAMN24625194 show filtered F -0.128 and -0.094, pipeline F -0.185 and -0.125, F_MISS 0.25 and proper pairs 88-89%. Both reviewers' accepted tool flags for missingness and F are not counted, under the 10x exception.

**First reading.** I considered a concern for protocol-driven excess heterozygosity, because both birds sit below every other modern bird in F.

**Fable's explanation.** Fable found that almost all uncalled genotypes in these two birds carry reference-only reads (AD n,0). I reproduced this with `investigations/het_excess_checks.py`, check 2:
- **Uncalled reference-only genotypes.** On the primary panel there are 19,119 and 19,369 such genotypes, against 699 for Yamal11 and 1,640 for FALCO8.
- **Prediction test.** Counting them as reference homozygotes moves the heterozygosity rate from 0.168 to 0.132 and from 0.165 to 0.128, matching FALCO8 (0.128) and the Yamal birds (0.138).
- **Called genotypes are ordinary.** ab_shift is 0.018-0.020, ab_mid_def 0.043-0.055 and hom_mixed 0.0006-0.0009.

**Call: pass with a DNA quality note.** The negative F and the missingness are a calling artefact: reference homozygotes are dropped non-randomly. No concern is needed because the explanation was tested and what remains is small; users need the note because heterozygosity from called genotypes is biased upward by about 1.28 times.

**Residual observation, left in `attention`.** SAMN24625194 has the highest other-allele slope at homozygotes in the cohort (c_hom 0.016; about 1.9% in the top frequency bin), a small foreign-read signal that does not reach heterozygote balance. The mechanism of the missingness (for example untrimmed barcodes) is not established.

### Other DNA-quality findings

- **SAMN35674422 (pealei JJ037): DNA quality note.** Coverage is uneven: median genotype depth 8× at 11.2× mean, and 31,488 filtered calls against 64-72 k in depth-matched peers. P1 also reports 15.85% missing calls for this bird. Allele balance and other-allele reads are ordinary for its group.
- **SAMD00156794 (DEC11): DNA from cultured cells, not a long-term cell line.** No source calls the culture immortalised or continuous, and its genotypes are among the cleanest in the cohort (ab_shift 0.0013). It gets `flag: DNA from cultured cells` and passes (POLICY 29).
- **Damage screen and transversion sensitivity for the rest.** Modern samples show no excess C>T among skewed heterozygotes beyond their group. Shallow samples below 5× have high ab_mid_def and skew from sampling noise, and all fail on depth. SAMN35674432 (FALCO8) has a pipeline mapping rate of 94% but ordinary genotype diagnostics; no note.

## Kinship

### Calibration (DEC1, kinship.html)

- **Mainland populations.** Within the large mainland populations (Kola, Kolguev, Yamal, Kolyma, tundrius, brookei, minor), unrelated pairs have filtered KING about 0 (-0.03 to 0.03), IBS0 about 0.021 (about 1,700 opposite homozygotes per 83 k joint sites) and hetconc 0.31-0.33.
- **Between populations and in island populations.** Between-population comparisons and island populations give strongly negative KING (to -20). There, opposite homozygotes relative to within-population background are the yardstick, or opposite homozygotes per heterozygote. Unrelated values per heterozygote are about 0.15 on the mainland, 0.165 in Fiji, 0.23 in the Falklands, 0.25 in Vanuatu and 0.27 in Chile.
- **Whole-row shifts.** Only Kola1 (DEC2). No other sample has a shifted row.
- **Depth.** Depth sensitivity (dp6, dp10) and transversions leave the pair calls below unchanged. Shallow samples' leads are noise and they fail on depth.

### Pairs

- **DEC6: SAMN17125934 (Yamal11) and SAMN17125936 (Yamal7). Close relative, high confidence, separate.** KING 0.277, 344 opposite homozygotes (about 20% of background), hetconc 0.62, both about 37×. This fits full siblings; a parent and offspring would show almost no opposites. P3 excluded Yamal11 for close relatedness. Fable agreed.
- **DEC7: SAMN35616028 and SAMN35616030 (Chile cassini). Close relative, moderate confidence, separate.** KING 0.270, 121 opposite homozygotes at 48,586 sites. The third Chile bird has 621-665 opposites with each, so this pair is at about 19% of that background, with equal F. Dropout at 10× would inflate opposites, not hide them. Fable agreed.
- **DEC8: SAMN35674411 and SAMN35674412 (Cape Verde madens). Uncertain, leaning first-degree, low confidence, separate.** These are the only two Cape Verde birds, so there is no background.
  - For a close relationship: 48 opposite homozygotes at 60,157 sites, 0.028 per heterozygote. That equals the Yamal siblings and is 6-10 times below unrelated pairs in four other island populations.
  - Against: KING is only 0.179, and hetconc of 0.50 is only modestly above island background.
  - Not the same genome: 1,838 and 1,586 heterozygotes with 791 shared, and different Z/W patterns.
  - P1 Table S1 labels both "CV3B" while the records say PEFA_CV-3 and PEFA_CV-4. Field records or a third Cape Verde bird would settle it.
  - The pair has basis `judgement`. Fable read it the same way.
- **DEC9: SAMN17120643 (Kola5) and SAMN17120864 (Kola10); SAMN17188551 (Kola9) and SAMN17189680 (Kola-4). More distant relatives, record.**
  - Kola5 and Kola10: KING 0.125, 886 opposite homozygotes (about half of background).
  - Kola9 and Kola-4: KING 0.111, 988 opposite homozygotes (about 56%).
  - Both are second-degree patterns at about 35×. Both members of each pair stay eligible (POLICY 41).
  - P3 excluded Kola9 and Kola10 for relatedness and spoke of "two pairs of related birds" among the first ten Kola genomes. That matches these two pairs. The paper's threshold of "IBS > 10%" is not a first-degree criterion.
  - No extended Kola family: the next Kola pairs are at or below 0.05.
- **DEC10: SAMN35674416 and SAMN35674417 (Fiji). Unrelated or distant, low confidence.** 86 opposite homozygotes at 65,162 sites, 0.165 per heterozygote, the unrelated level in other populations. That rules out a duplicate and parent-offspring and makes full siblings unlikely. Second degree cannot be separated on about 520 heterozygotes each, and KING moves 0.036-0.064 across settings. The reviewers' PLINK 0.255 comes from raw calls.
- **Other leads (91 rows).** All are `unrelated or distant`. Leads from Kola1 come from its shifted row. Leads from samples below 5× are noise (low confidence, outcome `not needed`).

### Insufficient kinship information

- **SAMN35674410 (PEFAVIC206).** It has no scorable partner (2.4×), so the flag is required. It fails on depth.
- **SAMN35674416 and SAMN35674417 (Fiji).** They have 89 scorable partners each, but the only relevant comparison rests on about 520 heterozygotes, is unstable, and has no Fiji background (median KING with the cohort -15.6). This is POLICY 43's "too few informative variants" case, so both carry the flag. Fable agreed, with moderate confidence on the flag.

### Haploid-like animals (DEC10)

The Fiji pair has filtered F 0.945. That is not dropout: they are at 12-14×, raw F is 0.885-0.889 and dp10 F is 0.946. The full call set shows no heterozygote excess. P1 reports extreme homozygosity for wild Fiji nesiotes. Both are admitted by reviewed inclusion (`kinship/selection.tsv`, POLICY 43), with the flag above and duplicates checked separately (86 opposite homozygotes, so they are not duplicates). Fable agreed.

## Default cohort

- **Totals.** 91 sequenced, 76 pass QC, all 76 wild, 75 candidates. SAMN35616035 is held out by its concern.
- **Selected: 72.** One member each of the Yamal, Chile and Cape Verde pairs is set aside: SAMN17125934, SAMN35616030 and SAMN35674411, kept apart from SAMN17125936, SAMN35616028 and SAMN35674412.
- **Members can still be related.** The set is pruned for close relatives, so second-degree Kola relatives remain in it.
- **Missing coverage.** The cohort has no ernesti, furuitii or japonensis bird (museum and MiSeq failures), and no peregrinator from India or China.
- **Many small groups.** Several island subspecies are represented by two or three birds each.

## Populations (`populations.tsv`)

Nine groups come from the report PCA, which is fitted on 72 passing birds. One member of each of the three separated pairs is projected (the PCA's own tie-break projects SAMN35616028 of the Chile pair, the cohort sets aside SAMN35616030); the concern is excluded. The groups also follow P1's regional clades:

| Group | Birds |
|---|---|
| Northern Palearctic | 41 |
| North America | 13 |
| South America | 5 |
| Australia | 5 |
| Fiji | 2 |
| Vanuatu | 2 |
| South Asia peregrinator | 3 |
| Afrotropical | 6 |
| Mediterranean brookei | 3 |

- **Northern Palearctic.** One tight cluster of the Eurasian Arctic birds, the Swedish and Scottish F. p. peregrinus, the NIES bird and the Mongolian-origin falconry bird. P3's distinction of Kolguev is kept as internal structure.
- **North America.** P1 reports no differentiation between anatum and tundrius; pealei sits slightly offset.
- **Fiji and Vanuatu.** Kept apart despite one subspecies name, because of extreme between-island KING and different homozygosity.
- **Afrotropical.** Includes two high-F island populations (Cape Verde, Madagascar) as internal structure.
- **Unassigned.** Museum, japonensis MiSeq, India and PEFAVIC206 samples, which have no usable genotypes.

## Independent review

Fable reviewed questions 1-6 from the rules and evidence, read-only, without my answers.

- **Kola1.** Agreed fail. It supplied the wording and the sex-chromosome depth check.
- **Museum toe-pads.** Agreed five fails and BN142 as a concern. It read BN144 as a fail where I had a concern; I adopted fail after reproducing its numbers (see above).
- **10x samples.** Its missingness explanation changed my provisional concern to a pass with notes; I reproduced it.
- **Pairs, Fiji and the unknown-locality birds.** Agreed.

The two custom analyses are in `investigations/het_excess_checks.py`; run it from the repository root, it reads only repository files and prints to stdout.

## Open questions

None needing a human. Gaps a person could close:
- **P2 main text.** The Nature Methods may give per-bird nest, age and sex, and say how the 10x and deeper data were deposited.
- **Cape Verde field records.** They would settle DEC8.
- **Fpj and Falco-series records.** These would confirm the origin of the "Falco#" birds.

## Sign-off

- Date and reviewer: 2026-12-21, v2-b23. Baseline commit d429668.
- **Sources checked.**
  - P1: full text, Data S1 and Table S1.
  - P3: Nature landing page, Supplementary Information, Reporting Summary and Peer Review File.
  - P4: full text and supplements.
  - P5-P7: rejected candidates for PRJDB7811.
  - Databases: ENA run reports and experiment XML, NCBI BioProject and BioSample XML, assembly sequence report.
  - Europe PMC accession and text searches as listed in `bioprojects.tsv`.
- **Gaps.**
  - P2 main text not obtained (paywall). The data statement and sampling were read in the supplements.
  - No paper found for PRJDB7811.
  - The P3 sex labels for six Kola birds conflict with the Z/W genotype pattern, unresolved.
  - The Cape Verde pair needs field records.
- **Independent check.** Fable, as recorded above; BN144 changed to fail after its review.
- **Counts.** 91 sequenced, 76 QC pass, 76 passing wild, 75 candidates, 72 selected.
- **Open decisions.** None.
- **Validation and report.** `validate.py`: 0 errors; warnings reviewed. Report built and inspected (`report.html`, `papers.md`).
