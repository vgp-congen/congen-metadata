# *Acridotheres tristis* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Reviewed by Tim on 2026-12-23** · [Summary](README.md)

**12 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC6](#dec6) | Duplicates | Are J774 and J775 the same animal, and which record is kept? | settled |
| [DEC9](#dec9) | Data type | What is AcTrisAU's data type, and do the reviewers' fails count? | settled |
| [DEC7](#dec7) | Sample type | Are the eight South African birds collected at Johannesburg Zoo wild? | settled |
| [DEC1](#dec1) | Relatedness | How are kinship statistics calibrated in this cohort, and which relationships can be read? | settled |
| [DEC2](#dec2) | Other | Are the genotypes of J800 usable for ordinary population genomics? | settled |
| [DEC3](#dec3) | Other | Are the genotypes of J749 usable for ordinary population genomics? | settled |
| [DEC4](#dec4) | Other | Are the genotypes of J753 usable for ordinary population genomics? | settled |
| [DEC12](#dec12) | Other | What default cohort does the evidence support? | settled |
| [DEC13](#dec13) | Other | Does J799's allele-balance link to J800 affect its use? | settled |
| [DEC14](#dec14) | Other | Which biological populations can be assigned? | settled |
| [DEC10](#dec10) | Metadata | Which paper produced the PRJNA1054049 runs? | settled |
| [DEC15](#dec15) | Metadata | What is J772's origin, given the source study could not confirm it? | settled |

## DEC6

**Are J774 and J775 the same animal, and which record is kept?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN43980036; SAMN43980037

Same genome (high confidence); records compatible: both are Cairns birds of the 2014-2015 Australian Museum series and differ only in museum number and trapping point, with no documented link. Keep SAMN43980036 (higher depth); SAMN43980037 fails as its duplicate. Both rows keep Cairns without coordinates.

**Rationale**  
exceptional identity across two libraries; every field used for type, date and place agrees except the point; independent reviewer agreed (compatible, keep J774)

**Evidence**  
pairs.tsv; kinship/pairs_stats.tsv; P2:Table S1.2; P3:Table S1.2; calls.md (Identity)  
Policy 13, 22, 34, 51

## DEC9

**What is AcTrisAU's data type, and do the reviewers' fails count?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN32935147

WGS: 10x (record: the run's SRA experiment is 10x Chromium Genome v2 linked reads). REV1's fail and both accepted f_miss proposals concern missingness and are disregarded on 10x data; REV2's fail "Reference genome (HiC)" names no QC problem and misdescribes the sample (it is the specimen of a different, non-Hi-C assembly, not of the mapped VGP assembly). Pass; not a genome sample. Published specimen coordinates used over the record point (about 3 km apart).

**Rationale**  
run-specific protocol evidence; SPEC 6.4 library exceptions; independent reviewer agreed

**Evidence**  
D1; P1:2.1; P1:Table 1; reviews.json; kinship/chromosome_stats.tsv; calls.md (Data type and QC)  
Policy 11, 32, 54, 9

## DEC7

**Are the eight South African birds collected at Johannesburg Zoo wild?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMN43980046; SAMN43980047; SAMN43980048; SAMN43980049; SAMN43980050; SAMN43980051; SAMN43980052; SAMN43980053

Yes: wild, type_basis paper. They are Baker and Moeed's Johannesburg sample of the introduced population (JOHA 1982); the zoo is the collecting place of free-living birds, and nothing suggests captive mynas. Location Johannesburg with the zoo-grounds point, explained in location_notes.

**Rationale**  
population sample of an introduced population; no captive account; independent reviewer agreed

**Evidence**  
P3:Table S1.2; P5:Table I; P3:Methods; calls.md (Sample type)  
Policy 19, 49, 9

## DEC1

**How are kinship statistics calibrated in this cohort, and which relationships can be read?**

Relatedness · Settled by an agent · 2026-12-21 · Affects species

Calibrate within collections: unrelated pairs within a site sit at filtered KING about -0.03 to 0.045 (site medians -0.012 to 0.011; South Africa, strongly inbred, shifted down to median -0.049) with k0 0.75-1.1; between collections KING is negative. One same-genome pair (J774/J775, KING 0.498, 1 opposite homozygote). Six second-degree or weaker ties (KING 0.043-0.109, k0 0.64-0.85), all recorded without cost; no pair reaches first degree (KING near 0.25 with k0 near 0 or 0.25). Rows of J800 (mixed DNA) are inflated against every partner and cannot be read; J749 and J753 carry milder whole-row shifts. Every bird has 83 scorable partners; no insufficient-kinship flag.

**Rationale**  
within-site background, k0 against site allele frequencies, whole-row checks, DP sensitivity

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; South Africa background run (calls.md, Kinship)  
Policy 25, 34, 41

## DEC2

**Are the genotypes of J800 usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN43980060

No: fail by judgement, qc_problems "mixed DNA (widespread allele-balance distortion with excess heterozygosity)". Genome-wide allele-balance distortion (ab_shift 0.108, ten times the species median; a second heterozygote mode at 10-15% and 85-90% ALT), other-allele reads at homozygotes rising with allele frequency, excess heterozygosity (raw F -0.195), on 20 of 22 well-supported autosomes; directed shifts single out J799 as the likely source; the source study removed it as a possible sample mixture. Damage does not explain it (ordinary Ti/Tv).

**Rationale**  
widespread distortion with corroboration; independent reviewer agreed (fail, mixed DNA supported)

**Evidence**  
kinship/samples_stats.tsv; kinship/het_hist.tsv; kinship/chromosome_stats.tsv; kinship/pairs_stats.tsv; P2:2.2; calls.md (DNA quality)  
Policy 23, 47

## DEC3

**Are the genotypes of J749 usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN43980028

Pass with concern: a small second heterozygote allele-balance mode (2.7% of deep heterozygotes at 10-15% ALT against a cohort median of 0.8%), raised ab_shift (0.042), other-allele reads at homozygotes, and excess heterozygosity that survives standard filters (filtered F -0.040, het_ratio 1.11 against Maharashtra peers at 0.025-0.043 and about 1.03); lowest-input library but one. Low-level mixed DNA is suspected; check a read-based contamination estimate before use. Out of the default cohort.

**Rationale**  
departure from site peers with corroboration; independent reviewer agreed (concern)

**Evidence**  
kinship/samples_stats.tsv; kinship/het_hist.tsv; kinship/qc_comparisons.tsv; P2:Table S1.2; calls.md (DNA quality)  
Policy 23, 47

## DEC4

**Are the genotypes of J753 usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN38881494

Pass with a DNA quality note: the same small second allele-balance mode as J749 (2.6%) from the lowest-input library (0.418 ng), but its filtered genotypes are barely affected (filtered F 0.027, het_ratio 1.03 against Tamil Nadu peers at 0.037-0.054 and 1.00-1.02); its KING row is slightly raised. Stays in the default cohort.

**Rationale**  
signal confined to raw allele-balance tails; filtered genotypes ordinary; independent reviewer agreed (note)

**Evidence**  
kinship/samples_stats.tsv; kinship/het_hist.tsv; kinship/qc_comparisons.tsv; P2:Table S1.2; calls.md (DNA quality)  
Policy 23, 39

## DEC12

**What default cohort does the evidence support?**

Other · Settled by an agent · 2026-12-21 · Affects species

All 81 candidates (wild, QC pass, no DNA quality concern) are selected: no first-degree pairs among them; six second-degree or weaker ties are recorded at no cost; no extended family is heavily over-sampled (at most one bird, J741, has several weak ties). Native and invasive collections are all represented.

**Rationale**  
no separate links among candidates; family check

**Evidence**  
unrelated.tsv; pairs.tsv; calls.md (Default cohort)  
Policy 14, 41

## DEC13

**Does J799's allele-balance link to J800 affect its use?**

Other · Settled by Tim (human) · 2026-12-23 · Affects SAMN43980059

Keep J799 in the default cohort with a DNA quality note. Record its shift against J800 without inferring that J800 contributed DNA to J799.

**Rationale**  
Only 2 of 897 informative sites in J799 match J800 at low levels, within the Fiji background. The reverse comparison gives 191 of 905 across 27 autosomes. J799 has ordinary heterozygosity.

**Evidence**  
kinship/samples_stats.tsv; kinship/pairs_stats.tsv; investigations/fiji_alleles.py; calls.md (DNA quality)  
Policy 23, 39

<details>
<summary>Earlier decisions · DEC5</summary>

**DEC5** · 2026-12-21 · agent  
Pass with a DNA quality note: its heterozygote allele balance shifts toward J800's genotypes (shift 0.044, the largest excess over a sample median in the cohort), suggesting a trace of cross-contamination; its own heterozygosity, allele-balance histogram and other diagnostics are ordinary. Stays in the default cohort.

</details>

## DEC14

**Which biological populations can be assigned?**

Other · Settled by Tim (human) · 2026-12-23 · Affects species

Assign all 84 birds to five broad groups. Native India includes CM_2 and all Indian birds except Maharashtra A. The Maharashtra A lineage includes Melbourne, Fiji, Napier, AcTrisAU and J772. Keep Cairns, New Zealand Other (Leigh and Great Barrier Island) and South Africa separate.

**Rationale**  
Broad PCA affinity and Indian isolation by distance. Against the same 16 birds, Hudson FST is 0.034 for Napier and 0.066 for Cairns. Separate founder histories matter for recent demography.

**Evidence**  
P2:Fig. 1; P3:Results and Fig. 4; P4:Methods; P6:Discussion; pca/pca.tsv; investigations/population_fst.py; populations.tsv; calls.md (Populations)  
Policy 42

<details>
<summary>Earlier decisions · DEC11</summary>

**DEC11** · 2026-12-21 · agent  
Five: India native (IND: Other; Tamil Nadu, Madhya Pradesh, Maharashtra 1983), the Maharashtra A lineage (Maharashtra subpopulation A with its introductions Melbourne, Fiji and Napier), New Zealand Other (Leigh, Great Barrier Island), Cairns, and South Africa. CM_2 (Assam), AcTrisAU (Newcastle) and J772 (unknown Australian origin) are left unassigned.

</details>

## DEC10

**Which paper produced the PRJNA1054049 runs?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA1054049

Split by sample: the 30 BioSamples SAMN38881494-SAMN38881523 (released 2023-12-18) to Stuart et al. 2024 (P1, data availability and its Table S1); the 52 BioSamples SAMN43980009-SAMN43980060 (released 2024-12-06) to Atsawawaranunt et al. 2025 (P2, data availability and Table S1.2).

**Rationale**  
data statements and sample tables of both papers

**Evidence**  
P1; P2; bioprojects.tsv  
Policy 2

## DEC15

**What is J772's origin, given the source study could not confirm it?**

Metadata · Settled by Tim (human) · 2026-12-23 · Affects SAMN43980035

J772 is wild. Keep Australia only and leave coordinates empty. Assign J772 to the broad Maharashtra A lineage ([DEC14](#dec14)). Its exact capture location remains unknown. No taxon or divergence flag. Retain in the default cohort.

**Rationale**  
The source tables dispute the Cairns label and J772 falls outside the Cairns cluster. Its proximity to AcTrisAU supports a broad grouping only.

**Evidence**  
P2:Table S1.2; P3:Table S1.2; P6:2.1; pca/pca.tsv; kinship/samples_stats.tsv; calls.md (Provenance and Populations); [DEC14](#dec14)  
Policy 9, 19, 27, 42

<details>
<summary>Earlier decisions · DEC8</summary>

**DEC8** · 2026-12-21 · agent  
Wild (paper: an Australian Museum culled bird of the 2014-2015 control-programme series); location Australia only, coordinates empty (judgement), because the record's Cairns place and point are contradicted by the authors' own tables and the bird does not cluster with Cairns. No other-species, divergent or hybrid flag: its distinctness and high homozygosity stay within population structure. Eligible for the default cohort; no population assigned.

</details>
