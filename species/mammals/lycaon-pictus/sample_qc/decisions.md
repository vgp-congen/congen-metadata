# *Lycaon pictus* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

**15 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC1](#dec1) | Data type | Are the three PRJNA488046 libraries whole-genome 10x linked reads? | settled |
| [DEC16](#dec16) | Data type | Under POLICY 39, are the 10x findings on Sister 1 and Eureka DNA quality notes? | settled |
| [DEC2](#dec2) | Sample type | Where did the two Dog10K wild dogs come from? | settled |
| [DEC12](#dec12) | Sample type | Which paper generated the two Dog10K wild dog runs? | settled |
| [DEC18](#dec18) | Sample type | Under POLICY 54, which kind of captive animal is Eureka? | settled |
| [DEC20](#dec20) | QC or identity | Under POLICY 56, does the default cohort need reviewed changes now that SAMN04312208 and SAMN04312209 pass QC? | settled |
| [DEC3](#dec3) | Other | How do relationships appear in filtered KING and IBS0 for this cohort? | settled |
| [DEC4](#dec4) | Other | Are Sister 2's genotypes fit for ordinary use? | settled |
| [DEC6](#dec6) | Other | Are MTP07's genotypes fit for ordinary use? | settled |
| [DEC7](#dec7) | Relatedness | Are MTP04 and MTP05 one genome, and can both records describe it? | settled |
| [DEC14](#dec14) | Other | Under POLICY 41, which PRJNA1313134 relationships are likely first-degree and so restrict the default cohort? | settled |
| [DEC17](#dec17) | Other | Under POLICY 42, which populations are the broadest defensible groups? | settled |
| [DEC19](#dec19) | Other | Under POLICY 56, are the two Campana genomes (SAMN04312208, South African male Ananku; SAMN04312209, Kenyan female WDF20), formerly failed by two reviewer calls of missingness high for depth, usable for ordinary population genomics? | settled |
| [DEC11](#dec11) | Metadata | Which paper generated the PRJNA488093 run? | settled |
| [DEC13](#dec13) | Metadata | How precisely can the free-roaming samples be placed, given record conflicts? | settled |

## DEC1

**Are the three PRJNA488046 libraries whole-genome 10x linked reads?**

Data type · Settled by an agent · 2026-12-20 · Affects SAMN09917439; SAMN09917479; SAMN09917480

WGS: 10x for all three. The reviewers' missingness-for-depth calls and the accepted qc:het_f&lt;-0.1 proposals are therefore not counted, and all three pass the QC rules

**Rationale**  
Paper methods (one 10x Chromium library per animal, Supernova assemblies) and ENA DESIGN_DESCRIPTION "10x Genomics Chromium" agree for each single sheet run; independent review agreed (high)

**Evidence**  
P2:Methods; P2:Supplementary Appendix S1; D1; D2; reviews.json; calls.md Data type  
Policy 11, 32

## DEC16

**Under POLICY 39, are the 10x findings on Sister 1 and Eureka DNA quality notes?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN09917439; SAMN09917480

Yes: pass with notes for both. Like Sister 2 at a lower level, both carry the 10x libraries' excess of private, allele-imbalanced heterozygotes (private transversion heterozygotes 499 and 811 against 12-182 in every other library). Eureka's allele-balance shift (0.144) is close to Sister 2's (0.152), and her heterozygosity, the cohort's highest, falls to ordinary without the 10x-private sites; Sister 1's heterozygosity, shift and kinship are ordinary. Neither reaches a concern

**Rationale**  
Findings of the DNA quality review itself ([DEC4](#dec4), [DEC5](#dec5)), recorded until now only in qc_evidence and calls.md. A run without the 8,932 sites polymorphic only because of the three 10x genomes moves filtered F from -0.033 to 0.039 (Sister 1) and -0.095 to 0.029 (Eureka), while no pair without a 10x genome changes KING by more than 0.03. Independent review agreed (Eureka moderate to high, Sister 1 low to moderate)

**Evidence**  
kinship/samples_stats.tsv; kinship/substitutions.tsv; kinship.py --drop-private-of sensitivity run (calls.md Reassessment); calls.md DNA quality  
Policy 23, 39

<details>
<summary>Earlier decisions · DEC5</summary>

**DEC5** · 2026-12-20 · agent  
No: pass. Both carry the 10x excess of private low allele-fraction transversion heterozygotes at a lower level than Sister 2 (private Tv 499 and 811), with pipeline F -0.03 and -0.11 and ordinary filtered statistics; Eureka's mixed South African and Botswanan ancestry can explain part of its higher heterozygosity

</details>

## DEC2

**Where did the two Dog10K wild dogs come from?**

Sample type · Settled by an agent · 2026-12-20 · Affects SAMN19522958; SAMN19522959

captive (possible), with the note origin unknown: may be wild-born or captive-bred; no provenance

**Rationale**  
No source describes them; their library numbers fall in the Rennes series of French breed-dog bloods, which favours animals held in captivity in Europe over blood sent from a wild animal; independent review gave the same (low-moderate), with unknown as the fallback

**Evidence**  
R records; BP(PRJNA648123); P4:Table S1; D1; calls.md Dog10K samples  
Policy 19, 6, 9

## DEC12

**Which paper generated the two Dog10K wild dog runs?**

Sample type · Settled by an agent · 2026-12-20 · Affects SAMN19522958; SAMN19522959

None found

**Rationale**  
The Dog10K paper names the BioProject but its sample table excludes these two samples and any Lycaon; no other paper found

**Evidence**  
P4:Table S1; D3; Europe PMC searches in bioprojects.tsv  
Policy 2

## DEC18

**Under POLICY 54, which kind of captive animal is Eureka?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMN09917480

captive facility, replacing zoo animal: Eureka was born at the Endangered Wolf Center, a conservation centre rather than a zoo. The type stays captive

**Rationale**  
P2 places Eureka at the Endangered Wolf Center, Eureka, Missouri, and calls her a captive born individual; POLICY 54 gives conservation centres that are not zoos the note captive facility

**Evidence**  
P2:Data Description and Analyses; P2:Supplementary Appendix S1; samples.tsv  
Policy 54

## DEC20

**Under POLICY 56, does the default cohort need reviewed changes now that SAMN04312208 and SAMN04312209 pass QC?**

QC or identity · Settled by an agent · 2026-12-23 · Affects SAMN04312208; SAMN04312209; SAMN09917439; SAMN09924608; SAMN50885739; SAMN50885740; SAMN50885743; SAMN50885744; SAMN50885747; SAMN50885751; SAMN50885752; SAMN50885753; SAMN50885754; SAMN50885755; SAMN50885756; SAMN50885757; SAMN50885758

No reviewed changes: the derived set of 17 is [DEC15](#dec15)'s 15 (Sister 1, the Kruger female, MTP01, MTP02, MTP05, MTP06, MTP09, FRM03, FRM04, FRM05, FRM06, FRM07, FRM08, FRM09, FRM10) plus the Hluhluwe-Imfolozi male SAMN04312208 and the Kenyan female SAMN04312209. It keeps the recorded second-degree or weaker ties (FRM04 with FRM07 and FRM08, FRM05-FRM08, FRM09-FRM10, MTP02-MTP09) and needs no selection entries. Both newcomers stay unassigned to a population ([DEC17](#dec17) unchanged)

**Rationale**  
Both now pass with notes ([DEC19](#dec19)), are wild, and are unrelated to every sample (highest filtered KING -0.005 for SAMN04312208 and -0.29 for SAMN04312209), so pruning for relatives leaves the rest unchanged; notes do not exclude. They add KwaZulu-Natal and East Africa, previously unrepresented. Population assignment rechecked: SAMN04312209 is the only East African genome; SAMN04312208 belongs to the managed metapopulation by management but descends from Limpopo free-roaming parents [P1:Background] and sits below the unrelated MTP range (median KING -0.105 with MTP, -0.17 with FRM01-FRM03), so no population is supported. Every likely first-degree pair and the same genome are still kept apart ([DEC14](#dec14))

**Evidence**  
unrelated.tsv; pairs.tsv; kinship/pairs_stats.tsv; populations.tsv; [DEC14](#dec14); [DEC15](#dec15); [DEC17](#dec17); [DEC19](#dec19); calls.md POLICY 56 reassessment  
Policy 14, 41, 56

<details>
<summary>Earlier decisions · DEC15, DEC10</summary>

**DEC15** · 2026-12-21 · agent  
No reviewed changes: the derived set of 15 (Sister 1, the Kruger female, MTP01, MTP02, MTP05, MTP06, MTP09, FRM03, FRM04, FRM05, FRM06, FRM07, FRM08, FRM09, FRM10) is pruned for close relatives; it keeps the recorded second-degree or weaker ties (FRM04 with FRM07 and FRM08, FRM05-FRM08, FRM09-FRM10, MTP02-MTP09) and needs no selection entries

**DEC10** · 2026-12-20 · agent  
No changes: the derived set of 11 (Sister 1, the Kruger female, MTP01, MTP02, MTP05, MTP06, FRM03, FRM06, FRM07, FRM08, FRM10) covers each sampled wild population once per family and needs no selection entries

</details>

## DEC3

**How do relationships appear in filtered KING and IBS0 for this cohort?**

Other · Settled by an agent · 2026-12-20 · Affects species

Calibrated: same genome at KING 0.47 with no opposite homozygotes; first-degree pairs at KING 0.21-0.31 with IBS0 0.003-0.011 (including the documented Hwange sisters at 0.31); unrelated background -0.08 to +0.05 within MTP and 0.00-0.09 within the Zimbabwean FRM cluster, negative between populations; pairs at 0.09-0.15 are second- or third-degree or uncertain at 6-8x, where differences under about 0.05 are not resolvable. Whole-row shifts: MTP07 within MTP and FRM04 within its cluster; none elsewhere

**Rationale**  
kinship.html figure and tables on the primary panel, unchanged on the whole panel and under transversions; documented sisters; P5 relatedness exclusions (FRM1, FRM2, MTP1, MTP4, MTP8) agree with the first-degree pairs found here

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/whole/pairs_stats.tsv; kinship/known_pairs.tsv; P2:Supplementary Appendix S1; P5:Results; calls.md Kinship calibration  
Policy 25, 34

## DEC4

**Are Sister 2's genotypes fit for ordinary use?**

Other · Settled by an agent · 2026-12-20 · Affects SAMN09917479

Pass with concern: excess private low allele-fraction transversion heterozygotes (pipeline F -0.36 against -0.03 for her litter-mate; 1816 private transversion heterozygotes against 499); not a mixture pattern, spread over all autosomes, mostly removed by allele-balance filters but with a residual transversion excess. Check the ALT reads at these sites in the BAM for 10x barcode or read-start artefacts before use

**Rationale**  
Substantial departure from the protocol-matched litter-mate with corroboration, no satisfactory explanation, filtered data close to ordinary; independent review agreed (moderate)

**Evidence**  
kinship/samples_stats.tsv; kinship/substitutions.tsv; kinship/het_hist.tsv; kinship/chromosome_stats.tsv; kinship/qc_comparisons.tsv; individuals.het; calls.md DNA quality  
Policy 23, 11

## DEC6

**Are MTP07's genotypes fit for ordinary use?**

Other · Settled by an agent · 2026-12-20 · Affects SAMN50885745

Pass with concern: broadened heterozygote allele balance in both directions (8.7% above 0.75 ALT fraction against 3.2-5.0% in 19 batch peers, on 36 of 38 autosomes) and the batch's highest allele-balance shift (0.126 against median 0.073) against all partners, with a raised kinship row within MTP; consistent with a low-level second genome but not established. Check read-level allele fractions at homozygous sites against batch peers before use

**Rationale**  
Substantial departure from a same-protocol, same-depth batch with corroboration, small magnitude and ordinary heterozygosity; independent review agreed (low-moderate; pass with note the close alternative)

**Evidence**  
kinship/samples_stats.tsv; kinship/pairs_stats.tsv; kinship/het_hist.tsv; kinship/chromosome_stats.tsv; kinship/qc_comparisons.tsv; calls.md DNA quality  
Policy 23

## DEC7

**Are MTP04 and MTP05 one genome, and can both records describe it?**

Relatedness · Settled by an agent · 2026-12-20 · Affects SAMN50885742; SAMN50885743

Same genome; same animal yes; records compatible; keep SAMN50885743 (higher depth), SAMN50885742 fails as its duplicate. Relationships of both copies apply to SAMN50885743

**Rationale**  
KING 0.47 with no opposite homozygote in 9,003 joint sites, hetconc 0.94, stable under every depth setting, transversions and the whole panel; two libraries. Records agree on everything used (group, country, provider, tissue) and differ only in field number and date, each date matching a sampling of close relatives; independent review agreed (identity high, records moderate). P5 Table S1, not obtained, could show a conflict

**Evidence**  
kinship/pairs_stats.tsv; kinship/whole/pairs_stats.tsv; biosamples.tsv; runs.tsv; qc_report.tsv; P5:Results; P6; calls.md MTP04 and MTP05  
Policy 13, 22, 34

## DEC14

**Under POLICY 41, which PRJNA1313134 relationships are likely first-degree and so restrict the default cohort?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN50885739; SAMN50885740; SAMN50885741; SAMN50885742; SAMN50885743; SAMN50885744; SAMN50885745; SAMN50885746; SAMN50885747; SAMN50885748; SAMN50885749; SAMN50885750; SAMN50885751; SAMN50885752; SAMN50885753; SAMN50885754; SAMN50885755; SAMN50885756; SAMN50885757; SAMN50885758

Separate: MTP01-MTP10, MTP03 with MTP04/MTP05 and MTP08, FRM01-FRM02-FRM03 (close relatives); MTP04/MTP05 with MTP08 (uncertain, leaning first-degree: full siblings favoured over uncle and niece). Record at no cost: FRM04 with FRM07 and FRM08 (more distant relative, second degree favoured, so FRM04 enters the default cohort), MTP02-MTP09 and MTP03/MTP04/MTP05 with MTP07 (uncertain, leaning weaker), FRM05-FRM08 and FRM09-FRM10 (more distant relative). None: FRM04 with FRM09 and FRM10, FRM05-FRM06, FRM06-FRM09, MTP06-MTP07. No extended family is heavily over-sampled; nothing is thinned

**Rationale**  
FRM04, FRM07 and FRM08 are all male by X depth and FRM07-FRM08 are unrelated (KING 0.004), so FRM04 cannot be first-degree to both, and its two ties are indistinguishable (within-family KING 0.158 and 0.157, IBS0 0.0092 each); their KING (0.12-0.14) lies below every first-degree pair of the batch (0.21-0.29) and their IBS0 is 0.39 of the cluster background (first-degree MTP pairs 0.17-0.27). MTP03 and MTP08 are full siblings, since their raw X opposite homozygotes (0.044) exclude a parent and child sharing an X; MTP03-MTP05 opposite homozygotes (0.25-0.27 of background) fit full sisters better than mother and daughter, which makes MTP05-MTP08 full siblings, although their own KING (0.17-0.18 filtered, 0.21-0.22 at dp6 and dp10) sits midway. The Zimbabwean weaker ties form a chain (FRM07-FRM04-FRM08-FRM05) and one pair in a small population with raised background, not one over-sampled family. Independent review agreed on both calls (moderate; low to moderate)

**Evidence**  
investigations/first_degree_check.py; kinship/pairs_stats.tsv; kinship/chromosome_stats.tsv; kinship/sex_pairs.tsv; pairs.tsv; [DEC3](#dec3); calls.md Reassessment  
Policy 25, 34, 41

<details>
<summary>Earlier decisions · DEC9</summary>

**DEC9** · 2026-12-20 · agent  
Separate: MTP01-MTP10, MTP03 with MTP04/MTP05 and MTP08, MTP04/MTP05 with MTP08, FRM01-FRM02-FRM03 (close relatives), FRM04 with FRM07 and FRM08 (uncertain, first or second degree). Prefer separate: MTP02-MTP09, MTP03/MTP04/MTP05 with MTP07 (uncertain), FRM05-FRM08 and FRM09-FRM10 (more distant). None: FRM04 with FRM09 and FRM10, FRM05-FRM06, FRM06-FRM09, MTP06-MTP07

</details>

## DEC17

**Under POLICY 42, which populations are the broadest defensible groups?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN50885749; SAMN50885750; SAMN50885751; SAMN50885752; SAMN50885753; SAMN50885754; SAMN50885755; SAMN50885756; SAMN50885757; SAMN50885758; SAMN09924608

Three. MTP managed metapopulation (MTP01-MTP10). Free-roaming population of northern South Africa and southern Zimbabwe (FRM01-FRM10), P5's FRM, with the Savé Valley cluster (FRM04-FRM10) and one South African family (FRM01-FRM03) as residual structure. Kruger National Park (the Kruger female), P5's KNP, assigned from her provenance rather than by P5. Unassigned: the Hwange sisters, the Hluhluwe-Imfolozi male, the Kenyan female, Eureka and the two Dog10K animals

**Rationale**  
P5 defines MTP, KNP and FRM as its three populations (best K = 3, MTP a distinct cluster, FST 0.055-0.075) and names FRM1-FRM10 directly, with southern Zimbabwe the source of dispersers into South Africa. A separate group for FRM01-FRM03 would rest on one first-degree family, about as far from the Savé Valley cluster (KING -0.092) as from MTP (-0.069). P3 places the Kruger female's pack in Kruger. No source groups Hwange with a sampled population, and the Hluhluwe-Imfolozi male belongs to the metapopulation by management but descends from Limpopo free-roaming parents. Independent review agreed (FRM merger low, Kruger moderate)

**Evidence**  
populations.tsv; P5:Introduction; P5:Methods; P5:Results; P3:Methods; P1:Methods; kinship/pairs_stats.tsv; pca/pca.tsv; calls.md Reassessment  
Policy 42

## DEC19

**Under POLICY 56, are the two Campana genomes (SAMN04312208, South African male Ananku; SAMN04312209, Kenyan female WDF20), formerly failed by two reviewer calls of missingness high for depth, usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-23 · Affects SAMN04312208; SAMN04312209

Library type unchanged from [DEC8](#dec8): conventional double-indexed KAPA shotgun libraries, WGS; no library exception. Pass with notes for both. SAMN04312208: DNA quality note that heterozygotes are under-called at above-median depth (same-site heterozygosity against a deep control 0.95 at DP 8-9, 0.67 at DP 13-17), so heterozygosity and F depend on the depth filter, and that the raised missingness is coverage dropout. SAMN04312209: DNA quality note that read depths are counted in pairs at many sites, so effective depth is below nominal, and that heterozygotes are under-called at above-median depth (0.95 at DP 8-9, 0.60 at DP 18-30), with the raised missingness also coverage dropout. Neither is a concern or a failure; both keep low_quality = no, qc_basis = rule, and the reviewer flag

**Rationale**  
Paper methods (one double-indexed KAPA library per animal, DNA sheared to &#126;350 bp, 2 x 250 bp on a HiSeq 2500) and the ENA DESIGN_DESCRIPTION of SRX1460795 and SRX1460797 ("Double-indexed libraries using the KAPA Library Preparation Kit.") describe conventional shotgun libraries, as in [DEC8](#dec8), so no library exception applies. Both pass the numerical criteria (F_MISS 0.17 and 0.24; depth 9.0x and 10.4x). The reviewers' missingness is coverage dropout, not genotype distortion: two-thirds (SAMN04312208) and most (SAMN04312209) of missing panel sites have no reads; missingness is 0.49-0.58 at sites thinly covered in the batch and 0.03 at well-covered sites; missing sites overlap other libraries' as much as batch genomes overlap each other; and it is 1.6-2.2x (SAMN04312208) and 2.4-3.1x (SAMN04312209) the batch level on every one of the 38 autosomes. Effective depth is 6-7x (median called DP; P1 reports 5.7x and 5.8x), and 24,544 and 26,719 filtered genotypes remain, more than most passing 6-8x batch genomes. Same-site heterozygosity against SAMN19522958 rises to 0.95 at DP 8-9 in both, then falls at higher depth while the control's rate stays flat (DP &gt;= 10: 0.76 and 0.78 overall, 33 and 34 of 38 autosomes below 1.0; the Kruger genome rises to 0.95), corroborated by allele-balance dispersion at deep heterozygotes (ab_mid_def 0.167 and 0.124 against 0.016-0.065 in conventional controls). Filtered F moves 0.25-0.37 (SAMN04312208) and 0.26-0.33 (SAMN04312209) across the DP6/DP8/DP10 settings, within the sensitivity of passing batch genomes; het_ratio 0.86 and 0.85 lies inside the passing batch range 0.81-1.10. Allele-balance shift (0.039, 0.022), other-allele reads at homozygotes, Ti/Tv, the damage screen and transversion sensitivity are ordinary; there is no wrong-allele, mixture or damage signal, and kinship is coherent (unrelated to all; SAMN04312209 fits an East African animal against southern partners). SAMN04312209's depths come in pairs (even-depth excess 1.57, about 1.0 in every other genome). The level of SAMN04312209's ratio cannot be separated from East African ancestry. Pass with concern is the close alternative for both, rejected because the remaining effect is a modest, depth-dependent heterozygosity bias of the size passing peers carry, with no pair or cohort decision depending on it; what stays open is mainly mechanism. Fail is not supported. Independent review (Fable, blind to the lead's draft) gave pass with notes for both (about 65% and 70%); the lead's draft had pass with concern for SAMN04312208 and leaned to concern for SAMN04312209, and adopted the reviewer's reading (calls.md)

**Evidence**  
investigations/campana_depth_check.py; kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/pairs_stats.tsv; congen-metadata qc_report.tsv; reviews.json; P1:Methods; D1; P1:Results and discussion; calls.md POLICY 56 reassessment  
Policy 11, 23, 56

<details>
<summary>Earlier decisions · DEC8</summary>

**DEC8** · 2026-12-20 · agent  
No: conventional KAPA shotgun libraries (WGS), so one fail and one flag for missingness against depth meet criterion 3 and both fail QC

</details>

## DEC11

**Which paper generated the PRJNA488093 run?**

Metadata · Settled by an agent · 2026-12-20 · Affects SAMN09924608

P3 (Chavez et al. 2019), by sample match

**Rationale**  
The BioProject links no paper, but P3 Table S1 lists SAMN09924608 as "This Study" and its methods match the record (female, Skukuza pack, Kruger, HiSeq2000 100 bp, Berkeley QB3 library, UCLA submitter); ID spellings differ

**Evidence**  
P3:Table S1; P3:Methods; D1; D3; calls.md PRJNA488093  
Policy 2

## DEC13

**How precisely can the free-roaming samples be placed, given record conflicts?**

Metadata · Settled by an agent · 2026-12-20 · Affects SAMN50885749; SAMN50885750; SAMN50885751; SAMN50885752; SAMN50885753; SAMN50885754; SAMN50885755; SAMN50885756; SAMN50885757; SAMN50885758

FRM05-FRM10 at Savé Valley Conservancy (the paper's only Zimbabwean FRM site); FRM01-FRM04 at the recorded country, South Africa, without the paper's Waterberg/Limpopo region, because FRM01-FRM03 have record dates outside the paper's FRM sampling period and FRM04 shares its field-number series, date and close relatives with the Zimbabwean batch

**Rationale**  
Keep only detail shared by plausible accounts; genetics cannot supply a locality

**Evidence**  
biosamples.tsv; P5:Methods; P6 (not obtained); pairs.tsv; calls.md Provenance  
Policy 9
