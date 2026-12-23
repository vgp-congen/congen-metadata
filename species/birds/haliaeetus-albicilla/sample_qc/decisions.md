# *Haliaeetus albicilla* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

**23 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC19](#dec19) | Duplicates | Are the near-identical samples in the reviewers' king duplicate cluster the same genome? | settled |
| [DEC13](#dec13) | Sample type | Is the Korean bird, recorded as "captive individual", wild or captive? | settled |
| [DEC20](#dec20) | QC or identity | Is the NIES cultured-cell DNA a long-term cell line? | settled |
| [DEC1](#dec1) | Relatedness | How are kinship statistics calibrated in this cohort, and which relationships can be read? | settled |
| [DEC2](#dec2) | Other | Are the genotypes of these samples usable for ordinary population genomics? | settled |
| [DEC3](#dec3) | Other | Do these samples, with a weaker mixed-DNA signal, need investigation before use? | settled |
| [DEC4](#dec4) | Other | Do trace mixture signals affect use of these samples? | settled |
| [DEC7](#dec7) | Other | What is the biological provenance of the East Coast Scotland juveniles of 2008-2012? | settled |
| [DEC8](#dec8) | Other | What is the biological provenance of the Isle of Wight juveniles of 2019, 2021 and 2023? | settled |
| [DEC9](#dec9) | Other | Can the Scottish origin of the Isle of Wight programme be applied to SAMEA117070486? | settled |
| [DEC10](#dec10) | Other | What is the biological provenance of the 2023 County Kerry birds? | settled |
| [DEC11](#dec11) | Other | Do the recorded Stjørdal Municipality point and name describe the nests of the NINA juveniles? | settled |
| [DEC12](#dec12) | Other | Are the eastern longitudes recorded for these West Coast Scotland birds entry errors? | settled |
| [DEC14](#dec14) | Relatedness | How are these two East Scotland birds related? | settled |
| [DEC15](#dec15) | Relatedness | How are these two birds (Norway 2021, East Scotland 2008) related? | settled |
| [DEC16](#dec16) | Relatedness | How are these two shallow birds (Norway 2021, East Scotland 2009) related? | settled |
| [DEC17](#dec17) | Relatedness | How are these two East Scotland birds related? | settled |
| [DEC18](#dec18) | Other | Which biological populations are supported? | settled |
| [DEC21](#dec21) | Other | Under POLICY 56, are the genotypes of these former reviewer-dependent failures usable for ordinary population genomics? | settled |
| [DEC22](#dec22) | Other | Under POLICY 56, are the genotypes of this former reviewer-dependent failure usable for ordinary population genomics? | settled |
| [DEC23](#dec23) | Other | Under POLICY 56, are the genotypes of these former low-mapping-rate failures usable for ordinary population genomics? | settled |
| [DEC5](#dec5) | Metadata | Which paper generated the 94 PRJEB57283 resequencing runs? | settled |
| [DEC6](#dec6) | Metadata | Which paper generated the NIES run DRR191146? | settled |

## DEC19

**Are the near-identical samples in the reviewers' king duplicate cluster the same genome?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMEA117070546; SAMEA117070549; SAMEA117070565; SAMEA117070570; SAMEA117070573

Not established and not needed: they are different juveniles by record (2009, 2009, 2010, 2023, 2012) whose data are near-identical mixtures (each carries the heterozygotes of SAMEA117070541); all five fail ([DEC2](#dec2) or the fixed criteria). No duplicate drop and no note on SAMEA117070541, which is ordinary.

**Rationale**  
mixture explains the near-identity; same_animal unsure, outcome not needed

**Evidence**  
pairs.tsv; investigations/mixture_screen.py; reviews.json  
Policy 13, 22, 23

## DEC13

**Is the Korean bird, recorded as "captive individual", wild or captive?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMN08398476

wild (paper): P5 says all blood samples came from rescued animals euthanized during wound treatment except three named species; the record label describes its status in care. Independent reviewer agreed.

**Rationale**  
specific sampling statement in P5; no captive-bred account

**Evidence**  
P5; biosamples.tsv  
Policy 19

## DEC20

**Is the NIES cultured-cell DNA a long-term cell line?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMD00156790

No: no source calls the culture immortalised or continuous and the genotypes are ordinary; pass with flag: DNA from cultured cells.

**Rationale**  
POLICY 29 definition not met

**Evidence**  
biosamples.tsv; kinship/samples_stats.tsv  
Policy 29

## DEC1

**How are kinship statistics calibrated in this cohort, and which relationships can be read?**

Relatedness · Settled by an agent · 2026-12-21 · Affects species

Calibrate on the 55 birds without a mixed-DNA signal: unrelated filtered KING median -0.045 (99th percentile 0.040), IBS0 median 0.035; first-degree pairs show KING 0.22-0.26 with k0 0.21-0.33, second-degree about 0.10-0.13 with k0 0.45-0.6. Mixed-DNA samples raise KING and remove opposite homozygotes with every partner, so their leads (including the reviewers' king duplicate and relative calls) are artefacts and their relationships are not testable.

**Rationale**  
kinship calibration on clean birds; whole-row shifts in mixed samples

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; background run in calls.md (Kinship)  
Policy 25, 34, 41

## DEC2

**Are the genotypes of these samples usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA117070483; SAMEA117070484; SAMEA117070487; SAMEA117070489; SAMEA117070490; SAMEA117070491; SAMEA117070492; SAMEA117070494; SAMEA117070498; SAMEA117070499; SAMEA117070501; SAMEA117070502; SAMEA117070503; SAMEA117070507; SAMEA117070517; SAMEA117070522; SAMEA117070546; SAMEA117070549; SAMEA117070556; SAMEA117070560; SAMEA117070561; SAMEA117070565; SAMEA117070573; SAMEA117070574; SAMEA117070575

No: fail by judgement, qc_problems "mixed DNA (genome-wide allele-balance distortion)". Each shows secondary heterozygote allele-balance modes near 10-15% and 85-95% ALT (10-38% of deep heterozygotes outside 20-80% against at most 1.9% in ordinary birds), other-allele reads at homozygous calls, excess or distorted heterozygosity across 26-32 of 32 autosomes, and in many a sex-chromosome dosage that no single bird can have or near-complete containment of another sampled bird's heterozygotes.

**Rationale**  
genome-wide, corroborated by independent lines; independent reviewer agreed (517, 503, 492 at moderate confidence)

**Evidence**  
kinship/samples_stats.tsv; kinship/het_hist.tsv; kinship/chromosome_stats.tsv; investigations/mixture_screen.py; calls.md (DNA quality)  
Policy 23, 47

## DEC3

**Do these samples, with a weaker mixed-DNA signal, need investigation before use?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA117070488; SAMEA117070525; SAMEA117070566

Pass with concern: low-level mixed DNA (secondary allele-balance modes, other-allele reads at homozygous calls, slight heterozygote excess). Next check: a read-based contamination estimate. Left out of the default cohort.

**Rationale**  
credible but smaller distortion; a contamination estimate could change use

**Evidence**  
kinship/samples_stats.tsv; kinship/het_hist.tsv; investigations/mixture_screen.py; calls.md (DNA quality)  
Policy 23, 39

## DEC4

**Do trace mixture signals affect use of these samples?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA117070500; SAMEA117070511; SAMEA117070520; SAMEA117070553; SAMEA117070555; SAMEA117070568

No: pass with a DNA quality note; heterozygosity and the 20-80% balance window are ordinary.

**Rationale**  
trace signal only

**Evidence**  
kinship/samples_stats.tsv; kinship/het_hist.tsv; calls.md (DNA quality)  
Policy 23, 39

## DEC7

**What is the biological provenance of the East Coast Scotland juveniles of 2008-2012?**

Other · Settled by an agent · 2026-12-21 · Affects East Scotland release birds from western Norway (Natural Research)

Norway: western Norway (judgement): they are the nestlings translocated from wild nests in Møre og Romsdal, Hordaland and Sogn og Fjordane to the Fife hacking site, where they were blood-sampled; the record point (56.208, 3.149, in the North Sea; Fife with the sign reversed) is the release site and is not used. Type wild.

**Rationale**  
P1 sampling description, D2 no east-coast breeding before 2013, match by collector, region, life stage and years

**Evidence**  
P1; D2; biosamples.tsv  
Policy 9, 19

## DEC8

**What is the biological provenance of the Isle of Wight juveniles of 2019, 2021 and 2023?**

Other · Settled by an agent · 2026-12-21 · Affects Isle of Wight release birds from Scottish nests (Forestry England)

United Kingdom: Scotland (judgement), no coordinates: the programme translocates nestlings from wild nests in Scotland; the record point is the Isle of Wight release area. Type wild. Except SAMEA117070486 ([DEC9](#dec9)).

**Rationale**  
programme statement D3, D4; match by collector, place, life stage and years

**Evidence**  
D3; D4; biosamples.tsv  
Policy 9, 19

## DEC9

**Can the Scottish origin of the Isle of Wight programme be applied to SAMEA117070486?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA117070486; SAMEA117070512; SAMEA117070537

No: it is a full sibling of SAMEA117070512 (County Kerry 2023) and SAMEA117070537 (Norway 2023), which contradicts a Scottish nest unless records were exchanged; natal origin left empty with the conflict in location_notes. Kept as a wild passing sample.

**Rationale**  
first-degree trio across three collections (pairs.tsv); genetics cannot set a locality but removes confidence in the programme account

**Evidence**  
D4; D6; pairs.tsv  
Policy 9, 25

## DEC10

**What is the biological provenance of the 2023 County Kerry birds?**

Other · Settled by an agent · 2026-12-21 · Affects County Kerry birds of the Irish reintroduction (NPWS)

Unresolved: either Norwegian donor chicks or chicks hatched in Ireland; no origin given, the record point kept in location_notes. Type wild either way.

**Rationale**  
two plausible accounts with different countries

**Evidence**  
D5; D6; biosamples.tsv  
Policy 9, 19

## DEC11

**Do the recorded Stjørdal Municipality point and name describe the nests of the NINA juveniles?**

Other · Settled by an agent · 2026-12-21 · Affects Norwegian nestlings (NINA)

Not shown: the same point for all 22 birds of 2021 and 2023, and two birds are full siblings of nestlings taken from western Norway; keep the country only.

**Rationale**  
identical coordinates; sibling links to western Norway

**Evidence**  
biosamples.tsv; P1; D5; pairs.tsv  
Policy 9

## DEC12

**Are the eastern longitudes recorded for these West Coast Scotland birds entry errors?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA117070569; SAMEA117070575; SAMEA117070576

Yes: 56.439, 6 and 57.273, 6.215 lie in the North Sea; with the longitude sign restored they lie on the west coast of Scotland as recorded; corrected points used with judgement basis.

**Rationale**  
sign omission is the only fix matching the recorded region

**Evidence**  
biosamples.tsv  
Policy 9

## DEC14

**How are these two East Scotland birds related?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMEA117070551; SAMEA117070559

close relative (full-sibling pattern), separate; SAMEA117070551 kept by depth.

**Rationale**  
KING 0.251, k0 0.246, stable across depth settings

**Evidence**  
pairs.tsv; kinship/kinship.html  
Policy 41, 25

## DEC15

**How are these two birds (Norway 2021, East Scotland 2008) related?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMEA117070516; SAMEA117070539

close relative (first degree), separate; SAMEA117070539 kept by depth.

**Rationale**  
KING 0.220, k0 0.283

**Evidence**  
pairs.tsv; kinship/kinship.html  
Policy 41, 25

## DEC16

**How are these two shallow birds (Norway 2021, East Scotland 2009) related?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMEA117070519; SAMEA117070545

close relative (first degree, moderate confidence), separate; SAMEA117070545 kept by depth.

**Rationale**  
KING 0.244, k0 0.294 on 11,464 joint sites; dropout biases against relatedness

**Evidence**  
pairs.tsv; kinship/kinship.html  
Policy 41, 25, 34

## DEC17

**How are these two East Scotland birds related?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMEA117070544; SAMEA117070572

uncertain, leaning first degree: separate; SAMEA117070572 kept by depth.

**Rationale**  
KING 0.179, k0 0.331; both rows sit low, so the excess over background matches the full-sibling pairs

**Evidence**  
pairs.tsv; kinship/kinship.html  
Policy 41, 25

## DEC18

**Which biological populations are supported?**

Other · Settled by an agent · 2026-12-21 · Affects species

Three: Northwest Europe (all 93 PRJEB57283 birds), East Asia (SAMD00156790, SAMN08398476) and Greenland (SAMN02333670).

**Rationale**  
sources on the Norwegian origin of all British and Irish releases; report PCA; kinship links across collections

**Evidence**  
D2; P1; D4; D5; D6; D1; pca/pca.tsv; pairs.tsv  
Policy 42

## DEC21

**Under POLICY 56, are the genotypes of these former reviewer-dependent failures usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-23 · Affects SAMEA117070495; SAMEA117070557; SAMEA117070558; SAMEA117070570

No: fail by judgement, qc_problems "mixed DNA (genome-wide allele-balance distortion)", the [DEC2](#dec2) pattern. Each passes both fixed criteria and previously failed only on reviewer 1's "low mapping rate". Each shows secondary heterozygote allele-balance modes near 10-15% and 85-95% ALT, heterozygote excess (het_ratio 1.19-1.66, filtered F -0.06 to -0.55) and other-allele reads at homozygous calls rising with cohort frequency, on 23-31 of 32 autosomes. SAMEA117070557 and SAMEA117070570 also show male-plus-female sex-chromosome dosage and near-complete containment of a [DEC2](#dec2) bird. SAMEA117070558 (95663) misses the kinship.html shift mark (ab_shift 0.076) but exceeds the weakest [DEC2](#dec2) failures on het_ratio, tails and c_hom; the regional check and its GC-biased coverage do not explain it. Low mapping rate is not the cause.

**Rationale**  
genome-wide, corroborated; independent reviewer (Fable) agreed (570 high, 557 and 495 moderate-high, 558 moderate confidence)

**Evidence**  
kinship/samples_stats.tsv; kinship/het_hist.tsv; kinship/hom_bins.tsv; kinship/chromosome_stats.tsv; kinship/substitutions.tsv; investigations/mixture_screen.py; calls.md (POLICY 56 reassessment)  
Policy 23, 56

## DEC22

**Under POLICY 56, are the genotypes of this former reviewer-dependent failure usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-23 · Affects SAMEA117070512

Pass with concern: heterozygote excess (het_ratio 1.11, filtered F -0.034 against 1.00-1.03 and 0.041-0.078 in its full siblings SAMEA117070486 and SAMEA117070537) and more W-chromosome calls at lower relative depth than any clean male, suggesting a minority female contributor, but deep-heterozygote tails and the homozygote other-read slope are within peer noise at 7x. Next check: a read-based contamination estimate against cohort allele frequencies and read depth at female-specific W positions. Left out of the default cohort.

**Rationale**  
credible but uncorroborated by allele-balance tails; a contamination estimate could change use; independent reviewer (Fable) agreed (low-moderate confidence; pass with notes nearly as defensible)

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; kinship/hom_bins.tsv; kinship/het_hist.tsv; calls.md (POLICY 56 reassessment)  
Policy 23, 56

## DEC23

**Under POLICY 56, are the genotypes of these former low-mapping-rate failures usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-23 · Affects SAMEA117070537; SAMEA117070552; SAMEA117070576

Yes. SAMEA117070552 and SAMEA117070576: pass; heterozygosity, allele-balance tails, homozygote other-allele reads and sex chromosomes are within the range of ordinary birds. SAMEA117070537: pass with a DNA quality note for a trace 85-95% ALT mode (ab_high_tail 0.0154 against at most 0.0067 in clean 10-15x birds) with ordinary heterozygosity, as in [DEC4](#dec4). All three keep the reviewer's low mapping rate as a flag. SAMEA117070537 is a full sibling of SAMEA117070486, so the separate pair now restricts the default cohort.

**Rationale**  
mapped genotypes ordinary at 10-17x; independent reviewer (Fable) agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/het_hist.tsv; kinship/hom_bins.tsv; kinship/chromosome_stats.tsv; investigations/mixture_screen.py; calls.md (POLICY 56 reassessment)  
Policy 23, 56

## DEC5

**Which paper generated the 94 PRJEB57283 resequencing runs?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJEB57283

none found: no paper or preprint cites the project, study, runs, BioSamples or BLAX_000107; the genome note P2 covers only the reference assembly data.

**Rationale**  
searches in bioprojects.tsv

**Evidence**  
P2; D7; bioprojects.tsv searched  
Policy 2

## DEC6

**Which paper generated the NIES run DRR191146?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJDB7806

none found; the NIES draft assembly GCA_004320185.1 from the same BioSample carries no publication.

**Rationale**  
searches in bioprojects.tsv

**Evidence**  
D8; bioprojects.tsv searched  
Policy 2
