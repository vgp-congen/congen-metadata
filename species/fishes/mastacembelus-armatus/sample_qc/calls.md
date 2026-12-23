# Judgement calls: Mastacembelus armatus (zig-zag eel)

Fresh review under SPEC 0.2, 2026-12-21, v2-b52. The sheet holds 28 samples in three BioProjects:
- PRJEB19273: the VGP reference individual fMasArm1.
- PRJNA608290: 20 resequenced fish and one Hi-C genome individual from a Fujian aquaculture institute.
- PRJNA902934: six Zengcheng fish from Guangzhou University.

Source readings are in `papers_notes.md`. Decisions are DEC1–DEC12 in `decisions.tsv`; the POLICY 56 reassessment (2026-12-23, v2-p56-9) added DEC13–DEC15, with DEC15 restating DEC4. An independent reviewer (Fable) read the evidence and rules before seeing my calls; its readings are recorded with each call.

## Source papers

**PRJNA608290 → P1, data_availability.** P1's data statement names PRJNA608290, and its Table S8 lists all 21 sheet runs.

**PRJEB19273 → P3, sample_match (DEC11).** P3 describes generating the data for this specimen:
- ST8 lists SAMEA104026378, fMasArm1.
- ST9 lists "Chromium* (147.88x)" linked reads.
- ST10 lists the fMasArm1.2 assembly.

ENA gives ERR2204259 as this BioSample's Chromium library from the Sanger Institute. P3's data statement names only the VGP umbrella PRJNA489243. The cached PRJEB19273 record shows no parent link, so I did not use `data_availability`.

Confidence is high that P3 covers this specimen's data. The specific run is matched by specimen, method and centre. No separate genome note was found; that search was not exhaustive.

**PRJNA902934 → P2, sample_match, moderate confidence (DEC10).** These details agree:
- P2's abstract resequenced "three males and three females"; the sheet has three female and three male BioSamples.
- The BioSample contact Chong Han is P2's second author.
- Both come from Guangzhou University.
- The runs were released 2023-02; P2 is a 2023 paper.

P2 is paywalled, so its data statement, sample IDs and Methods are unchecked. Six other papers from the same group were checked and rejected (`bioprojects.tsv`). No other candidate was found.

## Data types

**SAMN14858006: non-WGS: Hi-C/Chicago (DEC8).**
- P1 Table S8 lists SRR11741519 as "Hi-C".
- The BioSample title is "Mastacembelus armatus blood for HiC".
- Only 33.90% of reads are properly paired, against 85.78–91.95% in every other sample.
- SRA's "WGS" strategy is contradicted by all three and is noted in `attention`.

The sample fails QC as non-WGS and is out of the kinship cohort. Fable agreed.

**SAMEA104026378: WGS: 10x (DEC7).** ENA's construction protocol for ERR2204259 is "Chromium genome". P3 ST9's continuation row gives Chromium linked reads (147.88x) for fMasArm1. The first ST9 row's "N/A" belongs to the agarose-plug DNA used for optical maps and Hi-C.

This call is consequential:
- **As WGS: 10x:** the REV1 fail ("high missingness, highly negative kinship coefficients") and both reviewers' accepted `qc:f_miss>0.2` flags concern missingness. Under the 10x exception they are not counted. "Negative kinship coefficients" names no QC problem. The sample therefore passes the fixed criteria.
- **As plain WGS:** the same calls would count, and it would fail on criterion 3.

Fable independently found the ST9 continuation row and agreed.

*POLICY 56 (2026-12-23).* Reviewer calls no longer set QC, so the "as plain WGS" consequence above is historical. The reference passes both numerical criteria (F_MISS 0.26, 27.1×) whatever its library type. REV1's concerns are explained by the 10x library (missingness) and the divergent lineage (negative kinship, DEC6). The DEC7 data-type call stands, and the reference's row was unchanged in the `--review-qc` preview.

All other samples are ordinary WGS:
- **Fujian fish:** P1 describes 250-bp-insert paired-end resequencing libraries, one per fish.
- **Zengcheng fish:** P2 describes "whole genome re-sequencing" of individual fish.

No pooling anywhere.

## Sample type

### Fujian institute fish: bred line (possible) (DEC3)

Covers SAMN14857986, SAMN14857987, SAMN14857988, SAMN14857989, SAMN14857990, SAMN14857991, SAMN14857992, SAMN14857993, SAMN14857994, SAMN14857995, SAMN14857996, SAMN14857997, SAMN14857998, SAMN14857999, SAMN14858000, SAMN14858001, SAMN14858002, SAMN14858003, SAMN14858004 and SAMN14858005, plus the Hi-C individual SAMN14858006.

P1 never says where its fish came from. What points to farm stock:
- P1 calls the species "an aquaculture fish".
- Its Discussion mentions the institute's "breeding strains".
- Its lead group is an aquaculture and genetic breeding laboratory.
- The same group's companion paper (P4, abstract) reports "4 years of artificial breeding" of the species.

The BioSample `breed` "Fuzhou" names the institute's city; it is not a breed record.

The competing origin is wild-caught adults held at the institute. This is plausible: P5 reports the industry's "over-dependence on wild broodstock". So the call is `(possible)`. This matches AGENTS' guidance for animals whose only pointer is an institution's aquaculture theme, here strengthened by the breeding-strain statements.

Genetics fits a hatchery cohort but does not set the type. Among the 20 adults there are:
- five disjoint full-sib-like pairs;
- a web of half-sib-like links;
- uniformly lower heterozygosity than the Zengcheng fish.

Twenty wild adults would rarely include five sibling pairs.

Fable: bred line (possible), judgement, moderate confidence. Only the authors could settle it. **Agreement.**

### Zengcheng fish: unknown, open (DEC4, restated as DEC15)

Covers SAMN31779408, SAMN31779409, SAMN31779410, SAMN31779411, SAMN31779412 and SAMN31779413.

| Points toward cultured stock | Points toward wild fish |
|---|---|
| BioSample age is exactly "one year", with dev_stage "mature" | `isolate` "zengcheng" names a district with Pearl River tributaries |
| P2's abstract also sexes embryos "in the cultured population" | P2 validated its markers "in different populations in the Pearl River basin" |
| The group's other papers bought or reared their fish at aquaculture companies (P6, P8) | The group has used "16 wild M. armatus" from the Tanjiang River (P7) |
| | The four passing fish are mutually unrelated and more heterozygous than the Fujian fish, unlike a single hatchery batch |

I find neither origin better supported, so I recorded `unknown` with location empty. The question stays open for a human because P2's Methods, not obtained, should answer it directly.

The decision matters. Before the POLICY 56 reassessment: if the fish are wild, ZCF5, ZCM7, ZCM12 and ZCM15 would become candidates; they are mutually unrelated, so likely all four would be selected; ZCF7 and ZCF6 failed QC. Now (DEC15, restating DEC4 with the same interim answer): ZCF7 and ZCF6 pass QC (DEC13), so wild would make all six candidates. Their pair is recorded without exclusion (DEC14), so all six would likely be selected. ZCF7 and ZCF6 share ancestry absent from the other four, so the six need not come from one source, and a human answer may need to treat them separately.

Fable: `bred line (possible)`, judgement, **low** confidence, and said `unknown` is defensible. **Disagreement (minor).** Fable weighed the exact age and the group's farm sourcing more heavily. I gave more weight to the genetic diversity, the absence of kin and the Pearl River sampling in P2. Neither reading makes these fish candidates, so the subset is the same under both; the open question is whether they are wild.

### Reference fMasArm1 (SAMEA104026378): unknown, no provenance (DEC5)

P3 ST8 gives:
- the provider, the Institute of Molecular and Cell Biology, Singapore;
- collector B. Venkatesh;
- birth date "unknown";
- collection location "Singapore" with no coordinates;
- a collection date equal to the BioSample's "date received".

Nothing says whether the fish was wild-caught, bought (aquarium or food trade) or reared. "Singapore" may be only the provider's place. Under SPEC 6.5 it gives no provenance and is kept in `location_notes`.

Fable agreed (`unknown`, no location). The sample is never a candidate anyway, as the genome sample.

## Reference lineage: genetically divergent (DEC6)

fMasArm1 is far from every Chinese fish:

| Evidence | Value |
|---|---|
| QC SNPs polymorphic only because of fMasArm1 | 64,804 of 100,714 (sensitivity run below); `private_sites` 60,363 on the primary panel |
| Chinese fish at those sites | carry the other allele |
| Homozygous-ALT rate among filtered calls, Chinese fish | about 0.83–0.87 |
| Same rate, reference | 0.00009 (by construction) |
| Median IBS0 with partners | 0.899, against 0.004–0.04 among the Chinese fish |
| Pipeline PCA, PC1 | eigenvalue 39.6, against 2.0 for PC2; fMasArm1 alone at one end |
| P3 ST18 | its mitogenome is "highly divergent (SNPs)" from NC_023977.1 |

Scaling the private-site fraction to the ~20.8 M sites of the full call set gives roughly 13 M differences over ~530 Mb of covered sequence, about 2.5%. This is approximate: the QC panel is a random thin of sites with AF ≥ 0.01. It is far beyond the Fujian–Zengcheng structure.

Alternatives considered:
- **Assembly errors:** cannot explain it; P3 gives QV ≈ 39 for fMasArm1.2.
- **Contamination:** the reference shows no excess other-allele reads at its homozygous calls (`vis_homref` 0.0062, `c_hom` ≈ 0).

POLICY 27 allows `other species` only with an independent identification, and none exists. The divergent flag applies. Fable agreed (high confidence).

Two lineages are possible here. P7 notes that M. armatus and M. favus are "occasionally misidentified". Either the Singapore fish or the Chinese fish could belong to another taxon, but there is no comparison specimen to test that. This is recorded in `attention`, not as a call.

**Consequences:**
- Every Chinese fish was mapped to a reference roughly 2–3% divergent from it. Reference bias and mapping loss are species-wide caveats for these data, not sample problems.
- In this cohort the reference individual's F, KING and PLINK statistics are not interpretable: filtered F 0.904 and PLINK KING far below −1 with every fish.
- It is withheld from the default cohort as the genome sample and as divergent, and is projected, not fitted, in the report PCA.

## Panel and sex (DEC2, DEC12)

The panel is the 23 autosomes LR535833.1–LR535856.1, excluding LR535842.1. LR535842.1 (chromosome 10) is the X and is kept out whole.

P1 places the XY sex-linked region on the medaka-10 homologue but numbers chromosomes its own way. In this cohort:
- all 96 QC SNPs heterozygous in at least 90% of recorded males and at most 10% of recorded females lie on LR535842.1;
- no other chromosome has any; two unplaced scaffolds have one each and are left unassigned;
- no chromosome shows the reverse pattern;
- the result is the same with X9 and C8 left out of the site definition.

The script is `investigations/sex_scan.py`; rerun it with `python3 -I species/mastacembelus-armatus/investigations/sex_scan.py archive/genomeark/GCA_900324485.3/plink_input.vcf.gz [--leave-out SAMN14857991,SAMN14858004]`.

The reference has no recorded sex. It is homozygous REF or uncalled at all of these sites, like the females, which suggests a female (XX) reference. This is a genotype inference only.

**X9 (SAMN14857991).** P1 Table S8 lists its run as female; the BioSample says male. X9 is heterozygous at all 98 male-specific sites, so I keep the BioSample sex and note the conflict in `attention`. Table S8's 11 female and 9 male resequencing rows, against the text's ten and ten, point to an error in the table.

## QC and DNA quality

**Rule results:**
- **ZCF7 (SAMN31779409) and ZCF6 (SAMN31779410) failed on the former criterion 3 (historical; superseded by the POLICY 56 reassessment below, DEC13: both now pass with notes).** Each has a REV1 manual fail "high missingness" plus both reviewers' accepted `qc:f_miss>0.2` flags (F_MISS 0.27 and 0.24 at 10.2× and 7.0×). The original review recorded these extra findings without further judgement; the reassessment explains them:
  - the highest heterozygosity in the cohort (filtered 0.053 and 0.049, against 0.030–0.039 in the passing Zengcheng fish);
  - about 1,000 private sites each;
  - heterozygote Ti/Tv 1.88 (against 1.36–1.55);
  - outlying pipeline PC2 positions;
  - an unusually low opposite-homozygote count between the two (pairs).
- **SAMN14858006** fails as non-WGS.
- **SAMEA104026378** passes under the 10x exception (DEC7).

**DNA quality of passing samples** (primary panel; comparison groups `fujian_reseq` and `zengcheng_pass` in `kinship/qc_comparisons.tsv`).

*Fujian fish (20)* are homogeneous:

| Statistic | Range |
|---|---|
| Depth | 11.9–15.2× |
| F_MISS | 0.097–0.105 |
| ab_shift | 0.17–0.23 |
| Low AB tails | 0.05–0.11 |
| High AB tails | 0.04–0.11 |
| Heterozygote Ti/Tv | 1.24–1.57 |
| C>T private | 2–12 |
| tv_delta_het_rate | at most 0.0017 |
| het_ratio against peers | 0.92–1.08 |

No member stands apart. All pass.

*Passing Zengcheng fish (4)*:

| Statistic | Range |
|---|---|
| ab_shift | 0.11–0.18 |
| AB tails | 0.05–0.12 |
| Heterozygote Ti/Tv | 1.36–1.55 |
| Homozygote other-allele slope | at most 0.0027 |

ZCM7 (SAMN31779411), the deepest at 36×, has fewer heterozygotes than its peers: het_ratio 0.72 and filtered F 0.27 against −0.02 to 0.06 in the reference-site sensitivity run. Its allele balance is ordinary. A deficit at the highest depth is not dropout and reads as a biological heterozygosity difference. It is not a DNA quality finding, so ZCM7 passes without a note. ZCM12 (8.8×) has slightly wider AB tails from few moderate-depth heterozygotes (175); also ordinary.

*Reference.* Pass with a DNA quality note:
- only 492 filtered heterozygotes;
- 35% of its 298 moderate-depth heterozygotes have ALT below 20%;
- heterozygote Ti/Tv 0.84.

No excess other-allele reads at homozygotes argues against a mixture. Because the panel was ascertained almost entirely in a divergent lineage, a concern about its own genotypes would not change any use. The note tells users the panel statistics are uninterpretable for it.

## ZCF7 and ZCF6: POLICY 56 reassessment (DEC13, DEC14, DEC15)

2026-12-23, v2-p56-9. This covers SAMN31779409 (ZCF7) and SAMN31779410 (ZCF6), the only `reassess` rows in `draft.py --review-qc`. Both passed the two numerical criteria: F_MISS 0.2744 and 0.2447, mean depth 10.15× and 7.04×. They had failed only on the former reviewer criterion, through REV1's manual fail "high missingness" and both reviewers' accepted `qc:f_miss>0.2` flags. No earlier decision covered that failure, so DEC13 supersedes nothing.

**Question.** Would the current genotypes support ordinary population genomics? The peers are the other four Zengcheng fish, one submission with the same NovaSeq 2×150 protocol. ZCM12 (8.8×, median genotype depth 7) is the depth match; ZCF5, ZCM7 and ZCM15 are deeper.

**Evidence.** Sources are `kinship/samples_stats.tsv`, `pairs_stats.tsv`, `substitutions.tsv`, `chromosome_stats.tsv` and `qc_report.tsv`. The custom checks are in `investigations/zengcheng_rare_alleles.py`. It covers the primary panel's 92,100 sites; a "good" call has GQ ≥ 20 and DP from 8 to 3× the sample's median. Rerun it with:

```
python3 -I species/mastacembelus-armatus/investigations/zengcheng_rare_alleles.py archive/genomeark/GCA_900324485.3/plink_input.vcf.gz species/mastacembelus-armatus/kinship/panel.json
```

| | ZCF7 | ZCF6 | ZCM12 | ZCM15 | ZCF5 / ZCM7 |
|---|---|---|---|---|---|
| Mean / median genotype depth | 10.2 / 6 | 7.0 / 5 | 8.8 / 7 | 10.1 / 9 | 27.9 / 25, 36.0 / 33 |
| Covered bases (Mb) | 453 | 477 | 525 | 528 | 536, 537 |
| Primary sites with no reads | 17,666 | 14,718 | 4,745 | 4,057 | 1,768, 1,639 |
| Filtered genotypes (call rate) | 15,951 (0.21) | 18,353 (0.24) | 37,882 (0.50) | 48,748 (0.65) | ~72,000 |
| Filtered het rate; het_ratio vs peers | 0.053; 1.27 | 0.049; 1.21 | 0.035; 0.90 | 0.038; 1.06 | 0.039, 0.030 |
| Transversion het rate | 0.050 | 0.044 | 0.036 | 0.039 | 0.039, 0.030 |
| Het Ti/Tv (raw, DP ≥ 10) | 1.88 | 1.89 | 1.36 | 1.55 | 1.40, 1.44 |
| ab_shift; ab_mid_def | 0.24; 0.38 | 0.24; 0.37 | 0.18; 0.34 | 0.16; 0.25 | 0.11–0.12; 0.21–0.25 |
| Private / shared AB deviation (n) | 0.15 / 0.17 (60 / 250) | 0.10 / 0.17 (16 / 55) | 0.20 / 0.17 (12 / 163) | 0.12 / 0.14 | 0.07–0.09 / 0.10 |
| hom_mixed; c_hom | 0.00101; 0.0009 | 0.00111; 0.0011 | 0.00102; 0.0008 | 0.00076; 0.0017 | ≤ 0.00044; 0.0022–0.0027 |
| Median KING / IBS0 over 26 partners | −1.92 / 0.036 | −2.01 / 0.037 | −0.48 / 0.009 | −0.66 / 0.011 | −0.65 / 0.012, −0.59 / 0.013 |

The REV1 concern is correct as a measurement but lies below the 0.50 rule. Every observation in the table is explained below.

1. **Missingness is uneven coverage.**
   - Reads are absent (DP 0) at 85% and 82% of the missing calls: 17,666 and 14,718 sites, against 4,057–4,745 for ZCM15 and ZCM12 at similar mean depth.
   - Missingness is raised on all 23 primary chromosomes: 0.17–0.28 and 0.16–0.23, against 0.02–0.11 in peers. No region accounts for it.
   - Covered bases are 453 and 477 Mb against 525–538 Mb, and fraction_passed is 0.95.
   - Fable's independent tally found the two fish's zero-read sites shared beyond chance and poorly covered in peers too. This points to library composition, plausibly GC bias, rather than lineage-specific deletion. Neither of us measured GC directly.
2. **The transition excess comes from which sites are retained, not from damage.**
   - The DP ≥ 10 sites ZCF7 and ZCF6 retain are themselves transition-rich: called Ti/Tv 1.72 and 1.73, against 1.43–1.51 in peers.
   - On the sites well called in ZCF7, the peers' own heterozygotes have Ti/Tv 1.57–1.89, against 1.68 for ZCF7. On ZCF6's sites peers have 1.73–1.82, against 1.90 for ZCF6.
   - Private C>T to T>C is 129:83 and 91:54, as in peers (1.3–1.9 : 1).
   - Skewed C>T is no more frequent than skewed T>C (0.53 vs 0.63; 0.54 vs 0.61).
   - The transversion-only heterozygote rate stays raised (0.050 and 0.044), so the heterozygosity excess is not transition-driven.
   - DNA damage is therefore contradicted.
3. **The excess heterozygous and opposite-homozygous calls reflect genuine shared ancestry.** The prediction: if these were genotype errors, rare alleles would be private to each library, skewed and spread at random; if they were ancestry, the two fish would share them and carry some cleanly homozygous.
   - Homozygotes for an allele with at most one copy among the other 22 Chinese fish occur at 15.2 and 16.6 per 1,000 good calls, against 0.9–1.7 in peers.
   - Only 2 of 270 and 0 of 326 such homozygotes have any read of the other allele.
   - They lie on all 23 chromosomes, are unclustered (7 and 8 within 10 kb of another), have ordinary relative depth, and have fewer low-MQ sites than other homozygotes.
   - Of the alleles absent from the background, ZCF6 carries 45% of ZCF7's heterozygous ones and 89% of its homozygous ones, and ZCF7 carries 49% and 90% of ZCF6's. ZCM12 and ZCM15 carry 3–13%; peer-to-peer sharing is 14–46%.
   - ZCF7–ZCF6 has 26 opposite homozygotes over 7,281 joint sites. Each fish with a Zengcheng peer has 282–641 (IBS0 0.028–0.036, k0 3.6–4.5), against 0.007–0.0095 among the four peers. About half of these opposite calls (299 of 560 for ZCF7 vs ZCM7 on good calls) involve alleles rare in the other Chinese fish (216) or reference-like alleles at sites they carry fixed for ALT (83). Between ZCM12 and ZCM7 the same classes account for 37 of 355.
   - At those fixed-ALT sites ZCF7 and ZCF6 are still more than 99% ALT. This is a differentiated Chinese stock, not the reference lineage.
   - The prediction holds. Errors cannot be replicated as clean homozygotes across two libraries. The heterozygote excess (het_ratio 1.21–1.27, which Fable found at 1.15–1.28× on matched sites) fits admixed or more diverse ancestry. So does the whole-row KING shift, since KING-robust is negative between differentiated groups and lower still when one member is more heterozygous.
   - Pipeline PC2 and the refitted report PC1 isolate the same two fish. This is a population-structure result.
4. **Mixture or contamination is not supported**, although the test has limited power at this depth.
   - Homozygote other-allele reads (hom_mixed 0.00101 and 0.00111) match ZCM12 (0.00102), and the frequency slope c_hom is among the lowest.
   - No partner stands out in the directed shifts: top excess 0.015 and 0.047, gaps 0.003 and 0.014.
   - Private heterozygotes are no more skewed than shared ones.
   - ab_shift (0.24) and ab_mid_def (0.37–0.38) are a little above ZCM12 (0.18, 0.34) at a slightly higher median depth, inside the Fujian ab_shift range (0.17–0.23 at 12–15×). They rest on few moderate-depth heterozygotes (n_het15 894 and 341).
   - A contaminant would produce skewed heterozygotes, not clean homozygotes for alleles absent from the cohort.
5. **Regional check.** The signals are genome-wide: missingness on all 23 primary chromosomes, and rare homozygotes on all 23 with at most 20 and 26 on any one. No chromosome drives the result, so `--check-region` was not needed for a pass.

**Usable residual data.** There are 15,951 and 18,353 filtered genotypes with 850 and 892 filtered heterozygotes, and 26 scorable partners each. That is less than half of ZCM12 but adequate: the calls that survive are ordinary for their depth. Users applying standard filters keep about a fifth to a quarter of sites.

**Call (DEC13): pass with notes for both**, moderate confidence (ZCF6 slightly lower: median depth 5 and few tail heterozygotes). Each sample gets one `DNA quality note` on the uneven coverage and the explained statistics.
- Fail by judgement: not supported. No genotype distortion is demonstrated, and the unusual statistics have tested explanations.
- Pass with concern, the nearest alternative given call rates of 0.21–0.24 and biased site retention: rejected. The mechanism is identified and the surviving genotypes behave ordinarily, so no specific check could reasonably change use. A read-level GC or coverage profile would explain the library but would not change the call.

**Independent check.** A Fable reviewer received the POLICY 23/47/56 and SPEC 6.4/6.6 standard and this evidence without my answer. It ran its own print-only tallies.
- Outcome: pass with notes for both, moderate to high confidence for ZCF7 and moderate for ZCF6. It rejected concern because no check would change use, and rejected failure.
- Explanations: it judged uneven coverage and distinct ancestry supported, damage contradicted, and mixture unsupported but weakly tested.
- Its finding that the transition excess is site retention is now verified by section 5 of the script.
- It suggested recording the ancestry in `calls.md` rather than as a quality issue.
- **No disagreement.** It did not test whether biased site retention alone could move the two fish on PCA. My genotype-level sharing test addresses that: the separation does not depend on missingness.

**Downstream.**
- **Pair (DEC14).** ZCF7–ZCF6 stays `uncertain`, low confidence, with `cohort_effect` changed from `none` to `record`. Filtered KING is 0.081 (dp6 0.119, dp10 0.058, transversions 0.092), below the Fujian first-degree tier (0.198–0.243) and within its weaker-tie range. Opposite homozygotes are about half the unrelated-peer rate, not near zero. With no calibration group for their shared ancestry, shared stock and a second- or third-degree tie cannot be separated. Fable gave the same reading. Both pairs of ZCF7 (with ZCF6 and with fMasArm1) change their `outcome` from `not needed` to `keep both`, since neither member now fails.
- **Origin (DEC15, open; restates DEC4).** The interim answer `unknown` is unchanged, but the consequence now covers all six fish. Their distinct ancestry suggests ZCF7 and ZCF6 may not share the other four's source.
- **Populations.** ZCF7 and ZCF6 are left unassigned (see Populations).
- **PCA.** The report PCA is refitted with them (see Report PCA).
- **Other changes.** The `zengcheng_pass` comparison group keeps its membership and name. Its basis text was updated, which changes no statistic. The QC figure caption was updated. No kinship rerun was needed: panel, cohort, links and inputs are unchanged.
- **Default cohort.** Unchanged at 0 while DEC15 is open.

## Kinship calibration (DEC1, DEC9)

`kinship/kinship.html` and `pairs_stats.tsv`, filtered setting, primary panel.

**Fujian group (190 pairs).** Filtered KING has a bulk from −0.18 to 0.04 (median −0.039; median 221 opposite homozygotes over ~51–57k joint sites), then a gap, then three tiers:

| Tier | KING | Pairs | Opposite homozygotes | Reading |
|---|---|---|---|---|
| 1 | 0.198–0.243 | X8–X9, X3–C3, X7–X10, C2–C4, X1–C7 (disjoint) | 45–57, about a quarter of background | full siblings rather than parent–offspring (which would be near zero); `close relative`, `separate`, moderate confidence |
| 2 | 0.12–0.15 | X8–X2, X10–C9, X5–X9, X9–X2, X5–X8 | 70–106 | half-sib-like; `more distant relative`, `record` |
| 3 | 0.06–0.10 | 9 pairs | 114–170 | weaker ties; `more distant relative`, `record`, low confidence |

The tier 1 values are stable at dp6, dp10 and transversion settings; X1–C7 is weakest on transversions (0.173).

The pedigree is coherent: X2 and X5 are each half-sib-like to both X8 and X9 but unrelated to each other (0.036), as for half-sibs through different parents of the X8/X9 full-sib pair.

These relationships do not change the default cohort while the Fujian fish are `bred line (possible)`. They would matter if that call were reversed: then one of each tier 1 pair would be left out. Fable read tier 1 as likely first-degree (full sibs) and agreed the tiers separate.

**Zengcheng group.**
- The four passing fish are mutually unrelated (−0.09 to −0.25).
- ZCF7–ZCF6 is `uncertain`. It has KING 0.08 but very few opposite homozygotes (k0n 0.098) on thin support (7,281 joint sites; about 1,500 after removing reference-only sites). The original review suggested shared artefacts and noted no effect because both failed QC. **Revised under POLICY 56 (DEC14):** both now pass. Their shared rare alleles are genuine ancestry, not artefacts (see the reassessment section below). The pair stays `uncertain`, low confidence, but with `cohort_effect` `record`, because it leans weaker than first degree.

**Across groups and with the reference.** Fujian–Zengcheng KING has median −0.67 and a maximum of −0.37, which reflects population differentiation. Pairs with the reference are uninterpretable (DEC6).

**Sensitivity to the reference.** Removing the 64,804 sites polymorphic only because of fMasArm1 changes the filtered KING of every reviewed pair other than the reference's by at most 0.004. Fujian filtered F falls from about 0.78 to 0.41–0.50, and Zengcheng from about 0.6 to −0.26 to 0.27. The primary F values are inflated by the reference-driven allele frequencies, but ranks and relationships are unchanged (POLICY 45). Run: `python3 src/kinship.py mastacembelus-armatus --drop-private-of SAMEA104026378 --out <scratch>` with `panel.json` and `excluded.tsv` copied in.

## Default cohort

No candidates:

| Samples | Why not a candidate |
|---|---|
| 20 Fujian fish | `bred line (possible)` (DEC3) |
| 6 Zengcheng fish | `unknown` (DEC15, open; restates DEC4) |
| The reference | `unknown`, genome sample, divergent |
| Hi-C individual SAMN14858006 | fails QC (non-WGS) |

The unrelated set is therefore empty, because no wild or possibly wild individual has been identified. Before the POLICY 56 reassessment the table listed four passing Zengcheng fish and three QC failures. ZCF7 and ZCF6 now pass (DEC13). If DEC15 is settled as wild, all six Zengcheng fish would be candidates. ZCF7–ZCF6 is recorded but not separated (DEC14), and there are no close relatives among the six.

## Populations

Two groups are proposed in `populations.tsv`:
- **fujian_stock:** the 20 resequenced fish.
- **zengcheng:** four Zengcheng fish: ZCF5, ZCM7, ZCM12 and ZCM15. The original review listed all six. ZCF7 and ZCF6 were removed in the POLICY 56 reassessment, see below.

The two groups separate on report PC2 (10.7% of variance), and every cross-group pair has strongly negative KING. The split is not family sampling: unrelated Fujian fish cluster as tightly as relatives. It is confounded with sequencing batch (HiSeq X vs NovaSeq), but genotype differentiation of this size is not a batch pattern.

The Fujian group may be one hatchery stock of unknown founder origin, so it is a practical analysis group, not a demonstrated natural population. The Hi-C individual and the reference are unassigned.

**ZCF7 and ZCF6 are unassigned (POLICY 56 reassessment, 2026-12-23).** The original assignment rested on the submission and on their negative KING with the Fujian fish, while their outlying statistics were read as possible artefacts. The reassessment shows those statistics reflect genuine shared ancestry (section below):
- they carry many alleles absent from the other four Zengcheng fish and from the Fujian fish;
- they are about three times as distant from the four (IBS0 0.028–0.036) as the four are from the Fujian fish (0.009–0.013);
- now that they are in the fit, they alone define report PC1 (28.1%).

SPEC 11.2 asks to separate substantially differentiated groups, so grouping them with the four is not supported. Two possibly related fish of unknown source are too few to define a population of their own. Membership changes no QC, cohort or PCA role.

## Report PCA

Refitted in the POLICY 56 reassessment (2026-12-23) after ZCF7 and ZCF6 passed QC. The fit uses 12,059 sites from the 21 QC-passing Chinese fish that remain after one member of each tier 1 pair is projected (15 Fujian, 6 Zengcheng). fMasArm1 is projected (divergent; filtered F ≥ 0.90). The projection roles are otherwise unchanged.

- PC1 (28.1%) separates ZCF7 (0.63) and ZCF6 (0.67) from every other fish (−0.11 to 0.08). This is their shared distinct ancestry, not missingness: the analysis of called genotypes below shows the same separation, and imputing missing calls would pull them towards the centre, not apart.
- PC2 (10.7%) separates the other four Zengcheng fish (0.33–0.49) from the Fujian fish (−0.11 to −0.07). This is the Fujian–Zengcheng split that was PC1 (19.1%) before.
- PC3 (6.4%) separates ZCF7 from ZCF6, and PC4 (5.4%) isolates ZCM12. This reflects individual diversity, not structure.
- fMasArm1's projection (PC1 0.24) means nothing, since the axes were fitted to Chinese variation only.

Before the reassessment the fit used 10,699 sites from 19 fish (`pca_cohort.tsv`; the earlier text said 18). PC1 (19.1%) then separated the four passing Zengcheng fish from the Fujian fish, and PC2–PC4 each isolated one Zengcheng fish.

## Sign-off

- **Date and reviewer:** 2026-12-21, v2-b52. Fresh review from baseline commit `d429668`.
- **Sources checked:**
  - P1 (full text and Additional files 1–10; bioRxiv preprint compared).
  - P3 (article and Supplementary Tables).
  - P2 and P4: abstracts only.
  - P5–P8: full text, for context on fish sources and supply.
  - D1–D6: ENA run reports, assembly sequence report, BioProject and BioSample XML.
  - Searches are logged in `bioprojects.tsv`.
- **Gaps:**
  - P2 (Qin et al. 2023, Aquaculture 571:739498) not obtained (paywalled). It is needed for DEC4, the Zengcheng fish's origin.
  - P4 not obtained; it would show the Fujian institute's broodstock origin.
  - No fMasArm1 genome note found (not exhaustive).
  - No PRJEB19273 → PRJNA489243 parent link in the cached records.
- **Independent check:** Fable reviewed the type, data-type, divergence and first-degree calls from evidence and rules. It agreed on all but DEC4, where it preferred `bred line (possible)` with low confidence and judged `unknown` defensible. Either reading gives the same subset. Fable also corrected my reading of P3 ST9, which has a Chromium continuation row. No further review is outstanding beyond the human answer to DEC4.
- **Counts:**

  | Stage | Count |
  |---|---|
  | Sequenced | 28 |
  | Individual WGS of the species | 27 |
  | QC pass | 25 |
  | Passing wild or possibly wild | 0 |
  | Candidates | 0 |
  | Selected | 0 |

  If DEC4 is settled as wild, the four passing Zengcheng fish would likely all be selected.
- **Open decisions:** DEC4.
- **Validation:** 0 errors, 0 warnings.
- **Material caveat:** every Chinese fish is mapped to a reference from a lineage roughly 2–3% divergent (DEC6).
- **Report:** `report.html` and `papers.md` generated and inspected. Usable counts, collections, decisions (DEC3 is displayed under "Data type"; see proposals), QC failures, flags, figures, populations and per-sample notes all checked.
- Reassessed: POLICY 56 (judgement), 2026-12-23, v2-p56-9: SAMN31779409 (ZCF7) and SAMN31779410 (ZCF6), the two former reviewer-dependent failures (REV1 "high missingness"; F_MISS 0.27 and 0.24 at 10.2x and 7.0x), are pass with notes (DEC13, new; no prior decision to supersede). The missingness is uneven coverage (DP 0 at 19% and 16% of primary sites, all 23 chromosomes). Their excess heterozygous, transition-rich and opposite-homozygous calls are explained by site retention and by genuine ancestry the two share and the other Chinese fish lack (investigations/zengcheng_rare_alleles.py). There is no damage, mixture or regional signal. ZCF7-ZCF6 pair: uncertain, low, cohort_effect none -> record (DEC14); both ZCF7 pair outcomes not needed -> keep both. DEC4 restated as DEC15 (open, same interim answer; wild would now make six candidates). ZCF7 and ZCF6 removed from the zengcheng population (now four). The report PCA was refitted with 21 fish (19 before) and 12,059 sites; ZCF7 and ZCF6 define PC1 (28.1%). The QC and PCA captions and the zengcheng_pass basis text were updated. Independent check: Fable reviewer, given the standard and evidence without my answer, reached the same outcomes and pair reading; no disagreement. Validation 0 errors, 0 warnings; report rebuilt and inspected. Counts: sequenced 28, QC pass 25 -> 27, DNA quality pass with notes 1 -> 3, pass 24, fail 3 -> 1; passing wild 0, candidates 0, selected 0 (unchanged). Open decisions: DEC15 (replaces DEC4).
