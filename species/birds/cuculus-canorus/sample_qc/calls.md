# Judgement calls: Cuculus canorus

Fresh review under SPEC 0.2, 2026-12-21, reviewer v2-b2. 323 sheet samples in four BioProjects. Decisions are in
`decisions.tsv`; reading notes and quotes are in `papers_notes.md`. An independent reviewer (Fable) read the evidence
and rules for every consequential call without seeing these answers; its readings are given under each topic.

## BioProject sources

- **PRJNA614488** (263 samples). 260 are listed by BioSample and run in the Science study's per-sample metadata (P2),
  whose data statement names this project (P1), so `data_availability`. SAMN16824911 (148_CC_MSH_BGR_M) is absent from
  P2 but is a row of the thesis Table S1 (P4, matched by the ID prefix, host, country and year); the thesis chapter's
  data statement names PRJNA614488, so P3 is its source.
- **PRJNA614488, SAMN18521658 and SAMN18521682 (`sample_match` to P1).** In no author table (P2, P4; P1's Table S1
  not obtained, P8). Evidence for P1: same naming scheme (222_CC_IBS_CHN_F, 246_CB_ASC_CHN_F), same provider (Liang
  Wei) and sampling year (2020) as listed Chinese nestlings, runs released on the same day (2025-09-04) as the rest of
  that series by the same submitter. Most likely sequenced for the study and left out of its analyses; SAMN18521682
  is a second sample of SAMN18520298's genome (DEC16), which would explain its omission. Moderate confidence.
- **PRJNA973617** (52). 49 are rows of the Sci Adv Table S1 (P5, `data_availability`). **SAMN18559698, SAMN18559722
  and SAMN18559723 (`sample_match` to P1):** not in P5 Table S1, but P2 lists each with exactly the sheet run
  accessions (SRR14117526; SRR14117557; SRR14117554/55) and uses them in its population analyses; P2 gives their
  BioProject as PRJNA614488, an error in the table. The runs were released with the Sci Adv data (2024-04-15) but that
  paper does not list them. High confidence that P1 analysed them; which paper's sequencing produced them cannot be
  told apart (same group, same lab).
- **PRJNA1170948** (7): `none found`. The project describes the migration study; D3 (its unpublished table) lists one
  sample. Six (060, 068, 076, 077, 099, 251) are in no author table; 077 is a second copy of SAMN14589825's genome
  (DEC14).
- **PRJNA212870** (1): GigaScience data note P6 lists the project in Additional file 2; GigaDB D1 describes the
  specimen and libraries.

## Sample type

DEC1. Nestlings, eggs and embryos from host nests (the thesis version of P1: host known "by direct observation of a
nestling within a host species' nest"), adult blood from trapped or tagged birds, museum muscle and lung from field
specimens, feathers shed during BTO tagging, Apaj adult females (P5) and Berlin museum skins (P5): `wild`, basis
`paper` where a P1/P5 table lists the bird, `record` for the eight birds in no table (chicks, eggs or embryos recorded
with their host species, and the Tyva adult). No source suggests a captive origin for any of these. DEC2: the BGI
genome bird SAMN02298149 is `wild` (D1: "Wild caught in Denmark"; museum voucher 137750). Fable agreed with both
(it would accept basis `record` for D1).

### Captive-held birds

DEC3. SAMN18559698 (252), SAMN18559704 (258), SAMN18559749 (303) and SAMN18559750 (304) were blood-sampled on
2020-01-29, when common cuckoos are in Africa, by the same providers (Boeme, Goretskaia). They were in captivity.
For wild origin: each record names a wild locality (Krasnoyarsk Krai with coordinates; Kaliningrad Oblast; Voronezh
Oblast); P2 gives a host for all four and a known egg morph for 252 and 258, which implies the bird came from an
observed egg in a wild host nest; an obligate brood parasite is not known to be bred in captivity. Against: P5 took
feathers "from gray and rufous captive-bred cuckoos ... (C. canorus, n = 4 ...)", the same count, though the birds are
not identified, and "captive-bred" may mean captive-reared. Record inconsistencies: 252's host is Luscinia calliope in
the record but Carpodacus erythrinus in P2, and its age is adult in the record, Young in P2 and Adult in D3; the P1 code
remarks on 252 "uncertainty about age (captive cuckoo?)". Call: `wild (possible)`, judgement; provenance is the
recorded locality read as the wild origin (`location_basis` judgement), with the captivity noted in `location_notes`.
Moderate confidence. Fable: same call, moderate.

## Species identity

DEC4, DEC5. Exploratory kinship run with all 323 samples (before the roster change; numbers preserved here):

| | SAMN18559748 (302) | SAMN18559697 (251) |
|---|---|---|
| record | C. canorus, adult muscle, Tyva 2009 | C. canorus, embryo (brambling nest), Perm Krai 2014 |
| author table | D3: 302_CO_UNK_RUS_F, "C. optatus", AncestryK1 0.00001 | none |
| median filtered KING with partners | -0.4933 | -0.5473 |
| highest KING with any canorus | -0.370 | -0.415 |
| filtered KING / IBS0 with each other | -0.0291 / 0.0270 (51,678 sites) | same |
| het_ratio, hom-ALT rate | 0.737, 0.148 | 0.709, 0.155 |
| depth, F_MISS, ab_shift | 13.3x, 0.038, 0.008 | 9.7x, 0.044, -0.0002 |
| GenomeArk PCA PC2 | -0.682 | -0.687 (all others near 0) |

Canorus medians range -0.239 to +0.033 (species median -0.063). Nothing is intermediate, so recent hybrid ancestry is
not indicated; both are clean, so a technical artefact does not explain the divergence; their mutual KING is
unrelated-level, so they are neither duplicates nor relatives. 302: `other species: Cuculus optatus` by direct
identification (the authors' later table relabels it C. optatus; the relabelling probably rests on their own
genetics, and D3 is unpublished). 251: the same name by comparison with 302 as the identified reference. Limitations:
one reference whose name rests on an unpublished author table; an oriental cuckoo embryo in a brambling nest is
unusual, so the field record of 251 may be a misidentified nest. Both were then removed from the diagnostic cohort
(`kinship/excluded.tsv`) and kinship rerun. Fable: 302 fairly high, 251 moderate, same calls.

## Data type

DEC6. SAMN02298149 combines four short-insert runs (170-800 bp, 84.5 Gb) and six long-insert runs (2-20 kb, 97.1
Gb, 53%). Mixed WGS preparations default to `WGS`; 53% is not clear dominance. Fable agreed.

## Coordinates

- DEC10, SAMN16824928 (143): the record point (53.20808 N, 150.38725 E) is in the Sea of Okhotsk; P2 gives 53.164419
  N, 158.416757 E on Kamchatka, where another adult of the same tagging series (SAMN16824927) was caught. An adult
  caught for tagging was on land, so the authors' point is used (`location_basis` judgement).
- DEC11, SAMN14427322 (001), SAMN14427323 (002), SAMN14427326 (005): record and author points differ by 99 km and 16
  km with no entry error to explain it; country only.

## DNA quality

Comparison groups (`kinship/comparison_groups.tsv`) follow tissue and sampling series. The script
`investigations/breadth.py` reproduces the female Z test, the chromosome breadth counts and the high-depth control
comparison. Females are ZW, so heterozygous Z calls in a female mean a second Z haplotype: across 180 females the Z
heterozygosity median is 0.0084 and the 95th percentile 0.0135. Species median allele-balance shift is 0.004.

**Fail by judgement (DEC7).**

- SAMN02298149 (BGI genome, 90x): shift 0.225, mid-balance deficit 0.61, filtered F -0.44, heterozygote ratio 1.50;
  skew above all three clean high-depth controls (34-68x, shifts 0.0004-0.0034) on 28/28 autosomes, so neither depth
  nor a region explains it. W depth 0.04 (male-like), so any second contributor is male. D1's sample entry names three
  specimens ("Cuckoo -B-45971, TG7, TG8"). Cause left descriptive. A recall from the short-insert libraries alone could
  test whether one library set is a different bird.
- SAMN14427344 (023) and SAMN14427349 (028), Finnish nestling females: shifts 0.207 and 0.213, F -0.60 and -0.65,
  heterozygote ratios 1.68 and 1.73, every autosome affected. Predictions checked: Z heterozygosity 0.228 and 0.236
  (second genome present); the authors' yields (13.68 and 22.98 Gb) equal the three HiSeq runs and leave out the
  NovaSeq run the sheet adds; if that run came from a male, Z depth should be 0.82 and 0.77 of autosomal, observed 0.84
  and 0.75 (Fable's check). So each sheet sample combines the bird with a different male. A recall from the HiSeq runs
  could recover both.
- SAMN16824930 (122), BTO feather: shift 0.113, F -0.23, heterozygote ratio 1.29 against clean feathers (0.008,
  -0.008, 1.05); 23/27 autosomes above depth-matched peers; no single donor in the cohort. Same pattern as the
  rule-failed feathers SAMN15783695, SAMN16824945 and SAMN16824947. Fable: fail, moderate (concern defensible).
- SAMN16824936 (128), BTO feather: shift 0.113, heterozygote ratio 1.32; its heterozygotes lean toward SAMN16824937
  (directed shift 0.369, gap 0.20 to the next partner) and vice versa; 27/27 autosomes.
- SAMN18521673 (237), Heilongjiang nestling female: shift 0.073, filtered F -0.005 against 0.139 for 50 clean
  Heilongjiang nestlings, Z heterozygosity 0.056, heterozygotes leaning toward SAMN18521677 (directed shift 0.173);
  24/27 autosomes. Two independent signals of a second genome. Fable: fail, moderate.

The adjacent outcome (pass with concern) fits less well: in each case the distortion is genome-wide and large, and
for five of six a second test (Z, donor, author yields) confirms a second genome; no further check is needed to know
the current genotypes are unsuitable. SAMN15783695, SAMN16824937, SAMN16824945, SAMN16824947 (feathers) and
SAMN18521675 (mixed with SAMN18520290's genome, Z heterozygosity 0.062) failed at this review under the former
reviewer rule (low mapping rate); under POLICY 56 they now fail by judgement on the same genotype evidence (DEC23,
see "POLICY 56 reassessment").

**Pass with concern (DEC8).**

- SAMN15783693 (115), BTO feather: shift 0.049, heterozygote ratio 1.12 (clean feathers 1.05), other-allele reads at
  homozygotes 0.0011 (species 0.0003); 18/27 autosomes. No donor identified. Next check: read allele fractions in the
  BAM against clean feathers.
- SAMN18559718 (272), embryo female: Z heterozygosity 0.043 (3x the 95th percentile) with shift 0.031; only 8/27
  autosomes. A single strong anomaly. Next check: Z-linked read allele fractions.
- SAMN18559738 (292), Sakhalin muscle male: shift 0.031 and other-allele reads at homozygotes 0.0010 (clean Sakhalin
  0.004 and 0.0002); 12/26 autosomes; no Z test in a male. Fable leaned to a note (low confidence); kept as concern
  because two independent read-level signals agree.

A failure would overstate these (partial breadth, modest shifts); a plain pass would hide a credible risk of low-level
mixture.

**Pass with notes (DEC9).** The 16 museum toepads (SAMN35327847-SAMN35327862) show a damage-type signature: C>T skew
fraction 0.52 and skewed-heterozygote Ti/Tv 3.08 against 0.33 and 2.52 for 22 low-depth modern blood samples, shift
0.045 and low-balance tail 0.080. Their heterozygosity against peers is ordinary (0.99), transversion-only
heterozygosity changes little (-0.0076 against -0.0037 in controls) and median KING moves from -0.089 to -0.095 without
transitions, as in controls. Usable with a note; specimen age alone is not evidence of failure. SAMN35327849 (Qinghai,
F 0.20) reflects its eastern origin, not DNA quality. SAMN18521678 (242) and SAMN35327839 (411) have mild shifts (0.030,
0.025) with ordinary Z heterozygosity and homozygote reads: notes. Fable agreed.

Regional check: for every concern or failure the signal is spread across autosomes (counts above), so no single
chromosome drives it; no `--check-region` run was needed beyond these per-chromosome comparisons.

## Kinship panel and sex

Panel: chromosomes 1-39 plus SUPER_2_unloc_1 primary; Z (CM030677.1) and W (CM030676.1) separate; mitochondrion
organellar (D2). Recorded sexes behave as expected (male Z heterozygosity median 0.143, female 0.008; female Z depth
0.5), except SAMN14427348 (027): recorded female, but Z heterozygosity 0.173 and Z depth 1.0 are male-like and the
authors list it as M (P2). Sex label conflict noted in `attention`; it affects no call. Primary and whole-panel KING
agree (two pairs differ by more than 0.04, both between deep samples; three pairs move across 0.08 or 0.20 by less
than 0.015).

## Kinship calibration

DEC13 (see `kinship/kinship.html`). 321 samples, 51,360 pairs, about 93,000 filtered SNPs. Clean pairs fall in clear
bands: same genome at KING 0.498-0.499 with no opposite homozygotes and discordance 0.003-0.004 (4 pairs);
first-degree at KING 0.20-0.30 with k0 0.10-0.38 (full siblings, the usual case among nestlings of one female and
male), with two parent-offspring pairs at k0 below 0.015 that fit their dates (021, a 2006 Finnish nestling female,
and 093, a 2007 nestling at the same site; 142, a 2017 Kamchatka adult male, and 394, a 2018 subadult male there);
second-degree at KING 0.08-0.18 with k0 0.38-0.62 (maternal or paternal half-siblings). A sparse trough at 0.16-0.20
holds 13 pairs; the six with k0 below 0.40 are `uncertain` leaning first-degree and kept apart (SAMN14427343-
SAMN14589854, SAMN14589849-SAMN14589852, SAMN14589862-SAMN14589863, SAMN14589867-SAMN14589869, SAMN18520293-
SAMN18520297, SAMN18520296-SAMN18521681), the rest are second-degree. KING below 0.08 is treated as background:
densely sampled local nestling series (Finland, Hungary, Heilongjiang, Guizhou) carry many 0.02-0.08 values. All bands
are stable at dp6, dp10 and transversions only. Whole-row shifts: the mixed-genotype samples (DEC7) have inflated
KING with many partners (for example 023, 028 and the BGI sample show 0.23-0.26 with each other and dominate the
"highest KING" leads); their pairs are recorded as `uncertain` or background with no cohort effect and no kinship is
read from them. No documented pedigree links exist in the sources (P2 flags "Related" per sample only). Limitations:
full siblings and parent-offspring are not separated except at k0 near 0; second- and third-degree overlap below 0.10.

## Duplicates

- DEC14, SAMN14589825 (064) and SAMN14589838 (077): same genome. Records: both male eggs from Bulgaria in 2006, but
  from different host nests (great reed warbler 2006-06-24 vs marsh warbler 2006-06-05) with different isolates; the
  authors kept 064 and omitted 077 (moved to PRJNA1170948). Every field used here for type (wild), provenance (Bulgaria;
  077 carries no coordinates) and QC agrees, so `compatible` under POLICY 51 with the label difference unresolved;
  SAMN14589838 kept by higher mean depth (15.43x vs 15.38x). Fable read the labels as two different eggs and strictly a
  conflict; the gap (coarse agreement, fine-scale disagreement) is raised in `proposals.md`.
- DEC15, SAMN18520269 (188) and SAMN18520273 (192): same genome; same site, year, host, sex and egg description;
  isolates B24/B20. Compatible; keep SAMN18520269.
- DEC16, SAMN18520298 (217, blood) and SAMN18521682 (246, foot tissue): same genome; same site, year, host and sex;
  isolate and recorded egg type differ. Blood and tissue of one nestling is a plausible history. Compatible; keep
  SAMN18520298.
- DEC17 and open DEC22, SAMN18520290 (209) and SAMN18520291 (210): same genome; same year, host, sex and egg description, but
  nest points 13 km apart, and mixed sample SAMN18521675 carrying the same genome gives a third point. Kept:
  SAMN18520290 with country-only provenance (DEC17). Whether a field may be dropped to make records compatible is
  left to Tim (DEC22, interim yes); the alternative is to drop both as irreconcilable records. Fable: strictly a
  conflict; if kept, 209 without coordinates.

### Mixed samples and identity

DEC19. Four pairs are `same_animal unsure`: SAMN16824936-SAMN16824937 (KING 0.453, discordance 0.12; both mixed,
each leaning toward the other; feathers from one day a few km apart), SAMN16824938-SAMN16824945 (0.384, discordance
0.26; 137 mixed toward 130), SAMN18520290-SAMN18521675 and SAMN18520291-SAMN18521675 (0.48, discordance 0.046-0.047;
239 mixed toward 209's genome). Shared DNA in a mixed sample explains the high KING; identity cannot be assessed. The
mixed member fails QC in each, so the outcome is `not needed`; SAMN16824938 and the 209/210 genome are not penalised.
Fable would record no relationship; the outcome is the same.

## Genome individual's relatives

DEC18 (open). SAMN16824915 (152) and SAMN16824919 (156), full siblings sampled in 2020 at Hodonín, where the genome
individual bCucCan1 was caught in 2018, have homozygous-ALT rates 0.046 and 0.047 against 0.097-0.099 for other Czech
nestlings, with ordinary allele balance and heterozygosity. Carrying one haplotype of the mapped individual predicts
exactly half the rate, so each is a first-degree relative of bCucCan1, most likely its offspring. POLICY 38 names only
the genome individual and its parents; interim, they stay eligible and sibling pruning keeps SAMN16824919. Tim's
rationale for POLICY 38 (animals with few homozygous-ALT sites) applies to them; see `proposals.md`.

## Default cohort

DEC21. 296 pass QC, all wild or wild (possible); 3 concerns leave 293 candidates; first-degree and uncertain-leaning-
first pruning selects 239. Family components among candidates were checked: the largest (Heilongjiang nestling
sibships of up to 9 birds) keep at most four birds with up to three second-degree links among them; no extended family
dominates a population, so no thinning beyond first-degree pruning. The 2-3 genomes of each duplicate set appear once.
Second-degree ties (62 among passing birds) cost no samples and are recorded for stricter pruning. Some selected
members are related at second degree or weaker.

After the POLICY 56 reassessment (2026-12-23): 306 pass QC, 303 candidates, 248 selected. The nine newly selected
birds are SAMN15783692, SAMN15783698, SAMN16824929, SAMN16824940, SAMN16824941, SAMN16824943, SAMN18521658,
SAMN18521663 and SAMN18521680. SAMN18521677 passes but is pruned: it is a first-degree relative of seven
Heilongjiang nestlings and `derive.py` keeps SAMN18520278. SAMN18521663's only tie is second-degree (SAMN18520265, `record`).
DEC21's family check still holds.

## Populations

DEC20. The Science study's five autosomal clusters (ACC1-5, maximum FST 0.085, strong isolation by distance) are the
starting point. On the report PCA (239 fitted birds, 44,381 sites) PC1 (4.8% of variance) separates a western cluster
(PC1 -0.07 to -0.03) from an eastern one (0.055 to 0.11), with 19 intermediate birds from the Urals to the Yenisei and
Xinjiang; PC2 separates the Guizhou bakeri nestlings. ACC4 and ACC5 overlap completely and are merged as Western
Eurasia; ACC2 and ACC3 overlap and are geographically continuous, merged as Eastern Asia; ACC1 stays separate as
Southwest China (bakeri). 199 birds take the authors' direct assignment, 102 the cluster of their PCA position, 10 QC
failures the GenomeArk PCA, 5 intermediate birds the assignment of published birds at the same site, 3 duplicate
copies their genome's group. Unassigned: SAMN35327849 (Qinghai toepad at the edge of the bakeri cluster) and
SAMN35327851 (Crimean toepad, PC1 -0.002). The east-west split is not a sharp boundary: the intermediate birds show
contact, and residual structure within each population (PC2 in the east, PC3 Finnish and Hungarian series in the west)
may matter for fine-scale analyses.

## Independent review

Fable reviewed A (species identity), B (sample type), C (DNA quality), D (identity), E (data type) and F (genome
individual's relatives) from the evidence and rules alone. Agreement on every call except: SAMN18559738 (Fable: note,
low confidence; kept as concern); DEC14 and DEC17 (Fable: strictly conflicts under the current wording; DEC17 kept
with the rule question open as DEC22, DEC14 kept compatible with the rule question raised); DEC19 (Fable: record no relationship; outcome identical).
Fable added the Z-depth prediction for 023/028 and the W-depth reading for the BGI sample, both used.

## POLICY 56 reassessment

2026-12-23, v2-p56-2. Scope: the 15 samples whose QC failure depended on reviewer 1's manual fail "low mapping rate".
That reviewer failed every sample below 90% mapping, and no other sample in the species is below 90%. The samples are
SAMN15783692 (114), SAMN15783695 (117), SAMN15783698 (120), SAMN16824929 (121), SAMN16824937 (129), SAMN16824940 (132),
SAMN16824941 (133), SAMN16824943 (135), SAMN16824945 (137), SAMN16824947 (139), SAMN18521658 (222), SAMN18521663
(227), SAMN18521675 (239), SAMN18521677 (241) and SAMN18521680 (244). All pass both numerical criteria (depth
5.56-12.29x, F_MISS 0.047-0.098). Reviewer 2 only accepted tool flags (percent_mapped below 80 or 95; het_f below
-0.1 for 117, 129, 137 and 139). No reviewer comment goes beyond the mapping rate. Under POLICY 56 the mapping rate is
not a QC criterion, so each sample was judged on its genotypes. Reproduce the checks with
`python3 species/cuculus-canorus/investigations/policy56_mapping.py`. It reads `kinship/`, `samples.tsv` and
congen-metadata and prints six sections. Peers are 279 clean QC-passing samples (no DNA quality note or concern, no
toepads, not these 15). They are depth-matched (within 20%, at least the 15 nearest) or tissue-matched (15 clean BTO
feathers; 48 clean Heilongjiang nestlings; the four other Xinjiang nestlings of 2020).

**Does mapping loss predict distortion?** Barely. Among clean samples, the Spearman rho of percent mapped with
ab_shift is -0.12 and with het_ratio -0.23. Among clean feathers it is -0.31 and -0.22. Within the 15 there is no
dose-response: the failures span 69-87% mapped and the passes 75-89%. The reads that do map behave as their depth
predicts. Filtered calls are 79-97% of the depth-matched median (passes 86-97%; for example 114: 44.8k against 52.2k; 244:
62.4k against 64.0k), and the shortfall largely follows each sample's lower depth within its band (calls need DP >= 8). SAMN18521658 (222, 5.56x)
keeps 16.1k, against 17.1k for SAMN35327846, the clean sample at the same depth.

**Distinct imbalance patterns.**

- *Genome-wide distortion (fail by judgement, DEC23).* Allele-balance shift 0.106-0.178 against at most 0.012 in
  clean feathers and 0.009 in clean Heilongjiang nestlings. Heterozygote ratio 1.33-1.54 in the feathers (clean
  1.04-1.07), and for 239 1.07 against 0.88-0.92 in its group. Filtered F -0.27 to -0.47 in the feathers. Raw-heterozygote
  skew lies above depth-matched peers on 26-27 of 27 autosomes, so no region drives it. The signal persists without
  transitions (tv_F -0.26 to -0.48) and the skewed-heterozygote Ti/Tv is ordinary (2.45-2.62), so the cause is
  neither calling nor damage. A second genome is shown for four samples:
  - SAMN16824937 (129) and SAMN16824936 (128) lean toward each other (0.369 each way; KING 0.453, discordance 0.12).
  - SAMN16824945 (137) leans toward SAMN16824938 (130) (0.525, gap 0.258).
  - SAMN18521675 (239) carries the SAMN18520290/SAMN18520291 genome (lean 0.720; KING 0.48, discordance 0.047). This
    female also has Z heterozygosity 0.062.
  - SAMN15783695 (117), a recorded male, has 477 W-linked called sites. 124 clean males have a median of 124 and a
    maximum of 164, so DNA from a female is present.

  SAMN16824947 (139) has no identified contributor and ordinary W calls (104). Its top partners are only the other
  distorted samples. Its failure phrase is therefore descriptive, not "mixed DNA". The 8-9 partners with KING >= 0.08
  for 117, 129, 137 and 139 are the same distorted set (023, 028, BGI, 122, 128 and each other). That is correlated
  inflation from shared excess heterozygotes, not independent evidence. The authors' per-sample metadata (P2) leaves
  exactly the six distorted BTO feathers (117, 122, 128, 129, 137, 139) out of their population-genetic analysis and
  includes every other feather. The reason is unstated, so this is consistent with the call but carries little weight.
  The adjacent outcome, pass with concern, fits less well: the distortion is genome-wide and large, and nothing
  remains to diagnose before deciding use.
- *Shallow library with a damage-type signature (pass with notes, DEC24).* SAMN18521658 (222), 5.56x, 41% duplicates,
  tissue unrecorded, in no author table:
  - Skewed-heterozygote Ti/Tv is 3.26, against 2.45 for SAMN35327846 at the same depth, 2.39-2.47 for the Xinjiang
    site-mates and 3.08 for the toepads (DEC9). Heterozygosity is low (filtered F 0.171 against 0.08-0.12 for its site-mates).
  - The heterozygote deficit persists without transitions (tv_F 0.200), so it is dropout, not spurious transition
    heterozygotes.
  - No sign of a second genome: female Z heterozygosity 0.0071, no partner lean (gap 0.006), homozygote other-allele
    reads ordinary (0.0005).
  - Its filtered median KING (-0.151) is below its site-mates (-0.076 to -0.102). The filtered setting needs DP >= 8,
    which in a 5.6x sample keeps only the deeper tail of sites. At dp6_gq20 the median is -0.066, and its filtered
    KING with each of the five Xinjiang birds is -0.064 to -0.073 (10.8k-14.6k joint sites).
  - Its p100 percentiles, ab_mid_def 0.233 (116 heterozygotes at DP >= 15) and raw-skew breadth (16/23 autosomes) are
    measured against peers at a median of 7.4x. They carry little weight.

  My draft was pass with concern on the heterozygote deficit and kinship row. I revised it after the independent
  review, because both are explained by depth and the DP >= 8 filter and no distortion beyond what depth and damage
  predict was corroborated. This matches the toepads.
- *Ordinary (pass, DEC25).*
  - SAMN15783692 (114), SAMN15783698 (120) and SAMN16824943 (135) are within or at the edge of clean feathers (shift
    0.008-0.011, het_ratio 1.03-1.07), with skew above peers on 1-3 of 27 autosomes. Female 120 has ordinary Z
    heterozygosity (0.0070).
  - SAMN16824940 (132) and SAMN16824941 (133) have shift 0.015 and 0.017, at the depth-matched 97th and 95th
    percentiles. They show no breadth (0/27 and 1/27), no partner lean, male-like W calls and homozygote other-allele
    reads resting on 20 and 18 sites. They are far below the concern case SAMN15783693 (0.049, 18/27).
  - SAMN16824929 (121) has lower heterozygosity than every clean feather (F +0.068, het_ratio 0.967, hom-ALT rate
    0.109). Its allele balance, homozygote reads and breadth (0/27) are ordinary. Ancestry or inbreeding explains this
    as well as any quality problem, so it is not a DNA quality finding.
  - SAMN18521663 (227) and SAMN18521680 (244) are ordinary for their groups.
  - SAMN18521677 (241) is the bird the mixed SAMN18521673 leans toward (0.173). The reverse lean is not seen, and
    241's own allele balance, homozygote reads and shifts are ordinary for Heilongjiang nestlings. Its 10 partners with
    KING >= 0.08 are seven first-degree and two second-degree Heilongjiang relatives, plus SAMN18521673.

  The nine keep reviewer 1's observation as `flag: anomalous pattern in QC review (low mapping rate)`, as for the
  other feathers below 95% mapped. A note would add nothing a user needs beyond the mapping rate.

**Z and partner evidence by tissue and depth.** In the feathers, the three females tested (120 here; 113 and 119
earlier) have ordinary Z. Among the male feathers, W calls flag only 117, and partner leans identify contributors only
for 129 and 137. In the Heilongjiang blood series, only 239 has Z heterozygosity or a donor lean. At 5.6x, 222's Z test
(3,370 Z calls) has less power, but no other signal points to a second genome.

**Downstream.** Kinship needs no rerun: QC failures were already in the diagnostic cohort, and its panel and inputs
are unchanged. DEC13 and DEC19 stand. DEC19 records identity as `unsure` for pairs involving 129, 137 and 239, and
these still fail. SAMN16824938 (130) leans 0.10 toward 137, the highest among clean feathers. That is most likely an
echo of 137 carrying 130's DNA, and 130 stays a plain pass (DEC19). SAMN18521675 also leans 0.297 toward SAMN18521678
(242; KING 0.282), which may be its minor contributor or a relative. 242 keeps its DNA quality note (DEC9). The report
PCA was rerun (248 fitted, 44,351 sites). The nine newly fitted birds sit with their assigned populations:
- The feathers are at PC1 -0.058 to -0.063 (Western Eurasia).
- 222 and 227 are at PC1 0.011 and 0.018, intermediate like the other Xinjiang birds, which the authors assign to
  ACC4 (Western Eurasia).
- 244 and 241 are at PC1 0.088-0.090 (Eastern Asia).

With six Xinjiang birds now fitted, PC2 sets them apart along with the bakeri, and PC3 separates the two groups; the
figure caption says so. The DEC20 populations and their counts are unchanged. Its evidence text still describes how
each bird was assigned at the original review: the GenomeArk PCA for former failures, now matched by the report PCA.

**Independent review.** Fable received the standard first and then the evidence, without my outcomes. It agreed on
the five failures (high confidence) and advised the descriptive phrase for 139, which I used. It gave 222 pass with
notes, where my draft said concern; I accepted that for the reasons above. It agreed on the nine passes (132 and 133
moderate; nearest alternative a note). Points it raised that I adopted:
- The C>T skew fraction is high in the mixed samples too, so it is not specific to damage. 222 rests on skewed-het
  Ti/Tv instead.
- 117's W calls are the strongest evidence of its cause.
- The partner counts of the failures are correlated, not independent evidence.
- 222's percentiles are over-weighted.
- 130 and 239 deserved the lines above.

## Sign-off

- 2026-12-21, v2-b2. Fresh review under SPEC 0.2 from baseline commit d429668 (rulings to POLICY 55).
- Sources checked: P1 (Science 2025, author copy), P2 (its per-sample metadata), P3/P4 (thesis chapter and Table S1),
  P5 (Sci Adv 2024 with Table S1), P6/P7 and D1 (BGI genome data note, Science 2014, GigaDB), D2 (assembly sequence
  report), D3 (unpublished migration-study metadata), D4/D5 (ENA run reports, BioProject records), all sheet records.
  Not obtained: P8, the Science 2025 supplement (science.org bot check); it would confirm Table S1's BioSample list
  (SAMN18521658, SAMN18521682) and the sampling methods, for which the thesis chapter and P2 were used.
- Remaining gaps: PRJNA1170948 has no paper; two C. optatus identifications rest on one unpublished author table;
  identity of the four mixed-sample pairs cannot be assessed; full siblings and parent-offspring are not separated.
- Independent check: Fable reviewed species identity, sample type, DNA quality, identity, data type and the genome
  individual's relatives (section "Independent review"); disagreements recorded. No further review is required beyond
  Tim's two open questions.
- Counts: sequenced 323; individual WGS of this species 321; QC pass 296; passing wild (wild or wild (possible)) 296;
  candidates 293; selected 239.
- Open decisions: DEC18 (offspring of the genome individual and POLICY 38), DEC22 (keeping a same-genome
  representative with reduced provenance).
- Validation: `python3 src/validate.py cuculus-canorus` 0 errors, 0 warnings. Material notes: 27 QC failures (15 by
  reviewers' low mapping rate, 6 mixed or distorted genotypes by judgement, 2 other species, 4 duplicate copies); 3
  DNA quality concerns; 18 DNA quality notes (16 toepads).
- Report inspected (`report.html` text and `papers.md`): usable-sample chain 323 → 321 → 296 → 296 → 293 → 239, 7
  collection groups, 22 decisions with 2 open, three populations, notes for reanalysis consistent with `attention`.
- Reassessed: POLICY 56 (judgement), 2026-12-23, v2-p56-2: the 15 former reviewer failures for low mapping rate judged on their genotypes (section "POLICY 56 reassessment"). Fail by judgement 5 (SAMN15783695, SAMN16824937, SAMN16824945, SAMN16824947, SAMN18521675; DEC23). Pass with notes 1 (SAMN18521658; DEC24). Pass 9 (SAMN15783692, SAMN15783698, SAMN16824929, SAMN16824940, SAMN16824941, SAMN16824943, SAMN18521663, SAMN18521677, SAMN18521680; DEC25). Ten pair outcomes are now keep both. PCA rerun and two figure captions updated. Independent check by Fable, which agreed except SAMN18521658 (it gave notes where my draft gave concern; notes adopted). Open: DEC18, DEC22. Validation 0 errors, 0 warnings; report inspected. Counts: sequenced 323, individual WGS 321, QC pass 296 -> 306, passing wild 296 -> 306, candidates 293 -> 303, selected 239 -> 248.
