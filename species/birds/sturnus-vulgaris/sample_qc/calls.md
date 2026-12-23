# Judgement calls: Sturnus vulgaris (European starling)

Fresh review under SPEC 0.2 by v2-b25, 2026-12-21, from baseline d429668. Sources: P1-P6 and D1-D6 in `sources.tsv`; reading notes in `papers_notes.md`.

The 78 sheet samples are:
- 21 Deakin University MiSeq birds from the Western Australian range edge (PRJNA214891), at about 0.1x;
- 49 TruSeq PCR-free genomes from Australia, New York and Northumberland (PRJNA935977, PRJNA938765);
- 6 New Zealand genomes (PRJNA1165315);
- two genome individuals of older assemblies: the vAU 10x bird SAMN18145494 and the vNA bird 715, SAMN04029017.

The mapped assembly's own individual, bStuVul1, is not on the sheet, so no sample gets a `genome sample` note.

## Source papers

**PRJNA935977 → P1** (data statement, au09-au33).

**PRJNA706841 → P4** (data statement).

**PRJNA938765 → P2** (Hofmeister et al.), DEC12.
- The BioProject links P2, and P1's data statement says these au01-08, us01-08 and uk01-08 reads are Hofmeister's.
- P2 was not obtained (Wiley 403). Its author preprint P3 describes sequencing eight birds each from Northumberland, New York City and Australia with TruSeq PCR-free libraries.
- One discrepancy: P3 says the Australian eight came from "four locations in New South Wales". P1 Table S1 and the records put au05/au06 in South Australia and au07/au08 in Victoria; P1 and the records are followed.

**PRJNA1165315 → P5** (bioproject_link), DEC13.
- P5 was not obtained.
- The BioProject itself says the whole genomes "was generated for some New Zealand caught individuals".
- The authors' code deposit [D6] runs PSMC on S_BAD_001M, S_BAD_007F and S_BAD_008F.

**PRJNA293892 → P4, link `sample_match`** (DEC14). The question is whether P4 is the paper that generated the bird-715 reads.

For:
- P4 Appendix S4 describes sequencing "an adult male (Sturnus vulgaris; bird ID 715) collected from North America … approx. 74x (39x fragments, and 35x 3kb)". Its data statement gives the resulting vNA assembly as GCF_001447265.1, and D5 shows that assembly belongs to this BioProject and was built from SAMN04029017.
- Bird ID 715 = isolate 715, the bird is male, and the runs are HiSeq.
- Two insert-size groups of libraries fit a fragment-plus-long-insert design.
- The WashU author Warren is on P4.

Against:
- The sheet runs total about 106x raw against the paper's 74x.
- The long-insert runs record about 800 bp, not 3 kb.
- P4 appeared seven years after the 2015 release.

No other paper describing these reads was found, and the BioProject lists none. Moderate confidence that P4 is the first paper describing the generation of these data; it may instead be a later description of a consortium dataset.

**PRJNA214891 → none found** (21 MiSeq birds).
- The only candidate, P6 (Rollins et al. 2016, mitochondrial variants in the expanding invasion), was not obtained.
- Its abstract fits low-coverage shotgun data but establishes nothing about these runs.

## Sample type

**Bird 715 (SAMN04029017): `wild`, type_basis `paper`** (DEC9).
- Evidence: P4 says "collected from North America", and the BioProject names the USDA Wildlife Services National Wildlife Research Center as provider.
- Competing origin: a research facility's bird of unrecorded birthplace.
- No source suggests captive-bred starlings, and a wild-caught bird later held at the centre is still wild. My first reading was `wild (possible)`. The independent reviewer read it as `wild` by paper, with the strict alternative noted. I adopted `wild`.
- Genetic caveat, not used to set type: the report PCA (PC2-PC4) and KING place this bird with the UK birds rather than the New York birds. Its median filtered KING is -0.002 with UK birds and -0.018 with New York birds; New York birds give +0.009 among themselves.
- That is unexpected for a North American bird, but either origin is wild. The `introduced population (North America)` note follows the paper, and the conflict is in `attention`. It is left out of the population table.

**21 MiSeq birds (SAMN04197005-SAMN04197028): `wild`, type_basis `record`** (DEC10).
- Evidence: each record gives a field locality at the Western Australian invasion front (Munglinup, Coomalbidjup or Jerdacuttup), a death date in 2003-2006 and liver tissue.
- No account read suggests a captive origin.
- P1 Appendix 1 describes the same group's Western Australian birds of 2003-2007 as trapped, shot or taken from nests. That is cited as corroboration only, since P1 does not name these BioSamples. The reviewer advised `record` rather than `paper`, which I adopted.

All other birds are `wild` by paper (P1, P3 or P4) or record (New Zealand BioProject), as sampled natural populations.

## Data type

**SAMN18145494 (sv1000_unsw): `WGS: 10x`** (DEC3).
- Evidence: P4 Appendix S2 and the ENA design description of its experiment SRX10301361 both name "10x Chromium linked-read sequencing … Chromium Genome Reagent Kits (v2 Chemistry)". The one sheet run's library name SI-GA-E4 is a Chromium index.
- Consequence: the reviewer reasons on this sample (REV1 manual fail "aberrant correlation between missingness and coverage"; REV2 and REV3 accepted `qc:f_miss>0.2` flags) are all about missingness. Under POLICY 11 they do not count, so the rule result is a pass.
- As plain WGS it would have failed criterion 3, so the 10x evidence decides QC. The reviewer agreed with high confidence.

**SAMN04029017 (bird 715): `WGS`** (DEC11).
- P4 reports fragment plus 3 kb libraries.
- The sheet has two libraries at about 320 bp (47.6 Gb) and three at about 800 bp (64.2 Gb). Which runs are 3 kb is not recorded.
- Neither preparation clearly dominates, so the mixed default applies. No reviewer call depends on it.

**21 MiSeq birds: `WGS`.**
- Evidence: the BioProject is a "Random survey", and SRA lists WGS/RANDOM.
- The reads cover the nuclear genome: for example SAMN04197005 covers 87 Mb at 0.09x, with 99.7% mapped to an assembly that has no mitochondrial sequence. So they are not mitochondrial amplicons.
- Their methods are unread (P6). They fail on depth either way.

## Panel and sex (DEC2, DEC17)

**Panel.**
- Primary: chromosomes 1-39 plus five unlocalized autosomal scaffolds.
- Sex-linked: Z = CM125342.1; W = CM125341.1 plus six unlocalized W scaffolds. JBQCBZ010000104.1 has no QC SNP; its ID is present in the VCF header, so the warning is not a typo.
- Organellar: none in the assembly.

**ZW check.** Six birds have Z at about half autosomal depth (relative 0.43-0.52) and Z heterozygosity of 0.01-0.04: au05_men, au12_con, au23_dub, S_BAD_002, S_BAD_007 and S_BAD_008. All other genomes have Z at autosomal depth with heterozygosity 0.08-0.25, the lowest in Munglinup. W, with only 76 QC SNPs, is called at 55-95% in these females and at 42-78% in males, so W calls are not used as a sex test. The New Zealand library-name sexes (M/F suffix, confirmed as sex labels by the authors' code "mix male and female") match all six New Zealand birds.

**SAMN18145494 sex conflict.**
- The BioSample says female and the ENA title says "juvenille female", but P4 says "juvenile male".
- Its Z is at autosomal depth (1.05) with heterozygosity 0.216, like the males, so `kinship/sex.tsv` records male from P4.
- The conflict appears in `filters.md` and in `attention`.

## Kinship calibration (DEC1)

The primary panel gives 75,000-90,000 filtered calls per 11-70x bird. The 21 MiSeq birds have no filtered calls and no scorable partner.

**Background levels.**
- Within the outbred groups (UK, New York, New Zealand, eastern and southern Australia), unrelated pairs sit at filtered KING about -0.04 to 0.035, IBS0 about 0.030-0.037 and k0 about 0.85-1.05.
- Between continents KING is negative.
- Munglinup (range edge, filtered F 0.09-0.22) has elevated background. It was run against a Munglinup background with `kinship.py --background` and its nine birds: 90,650 sites with raw calls in those birds.
- Against Munglinup frequencies, most Munglinup pairs sit at KING -0.055 to 0.05, k0 0.85-1.18 and IBS0 0.027-0.037.
- Above that are a continuum of 0.04-0.09 (au11-au29 0.090, au28-au31 0.085, au11-au28 0.081, au29-au31 0.069, au28-au33 0.065, …) and two stand-out pairs (0.172 and 0.127).

**Sensitivity.** Ranks and values are stable across the dp6, dp10, strict and Tv settings, for example au09-au16 at 0.172, 0.173, 0.168 and 0.171. The whole panel gives the same leading pairs, slightly higher with Z included (0.186 and 0.134).

**Whole-row shifts.** One: uk02_nwc (SAMN33443923) is raised against every partner (see DNA quality). The 10x bird's row is ordinary (median KING -0.042) despite its uncalled REF genotypes.

**Duplicates.** None. No pair approaches identity, and no identifier is shared across records.

## Pairs

**au09_mun-au16_mun (SAMN33331017-SAMN33331024): `uncertain`, leaning second degree, cohort_effect `record`** (DEC6).

For first degree:
- KING 0.172 (PLINK 0.179) is near the first-degree boundary.
- All three pipeline reviewers accepted the tool proposal `king:relative-first`, but that is a PLINK cutoff.

For second degree:
- 1,314 opposite homozygotes on 85,667 sites rule out parent-offspring.
- IBS0 0.0153 is about half the Munglinup background (0.027-0.037), and k0 against Munglinup frequencies is 0.50 (k0f 0.56). Full siblings would leave about a quarter.
- Both birds are among the most inbred (F 0.22 and 0.20), and inbreeding in a bottlenecked population can raise KING above the pedigree value.
- P1 says only one bird per family was included.

Call: leans second degree; both kept, tie recorded. The reviewer reached the same reading. I first considered `more distant relative`, which has the same effect.

**au17_mun-au28_mun (SAMN33331025-SAMN33331036): `more distant relative`, `record`** (DEC7).
- KING 0.127, IBS0 0.0141, and k0 0.45 against Munglinup frequencies.
- Second degree; moderate confidence. The reviewer agreed.

**Munglinup extended family** (DEC8).
- The two pairs above share no bird.
- The 0.04-0.09 links spread over au11, au28, au29, au31, au32 and au33. au28 appears in several, but it is not a hub of strong ties.
- This reads as elevated background in a bottlenecked population, which POLICY 41 says is not enough to thin. No thinning; all nine stay candidates. The reviewer agreed.
- The four Munglinup leads in this band (au11-au29, au28-au31, au28-au32, au28-au33) are `unrelated or distant` with low confidence. Analysts wanting stricter pruning can use `kinship/pairs_stats.tsv`.

**Other leads.** They are ordinary background pairs: same-site Australian, New York, New Zealand and UK pairs below 0.035, plus Condingup au12-au18 at 0.048, k0 0.77.

**uk02's leads** (to us, uk, NZ and AU birds) follow from its row shift. Its 0.041 with uk04 is above the other UK pairs' maximum of 0.024, consistent with that shift.

## DNA quality

**Screen of every cohort member.**
- Transition/transversion ratio of heterozygotes is 1.73-1.83.
- Skewed-heterozygote Ti/Tv is 1.44-1.85; the lowest is bird 715, the deepest sample.
- C>T private counts are at most 8.
- The Tv-minus-filtered heterozygosity difference is -0.003 to 0.004.
- No damage signal.

High filtered F appears only in Munglinup (0.09-0.22), consistent with P1's bottlenecked range edge at 14-64x. It is not a dropout effect: the deepest Munglinup birds (au32 at 63.6x, au33 at 50.8x) have F of 0.21.

**SAMN18145494 (10x): pass with a DNA quality note** (DEC4).

Observation:
- F_MISS 0.214 against peers at 0.08-0.11, at 56x (median genotype depth 37x).
- Filtered F -0.123 against AU-east median 0.009; het_ratio 1.13; hom-ALT rate 0.139 against about 0.11.
- Allele-balance shift, both tails, hom_mixed, c_hom and vis_homref are all ordinary.
- Missingness is uniform at 15-17% on every chromosome, so it is not regional.

Test (`investigations/missing_by_af.py`, rerun with `python3 species/sturnus-vulgaris/investigations/missing_by_af.py SAMN18145494 SAMN33331032 SAMN43910173 SAMN33331039 SAMN04029017`):
- Its missing rate is 21.2% at sites where ALT is below 5% in the other 56 birds, 19.1% at 5-15%, 14.1% at 15-35%, 7.4% at 35-65%, 2.4% at 65-85% and 0.8% above 85%. Controls are at 0.0-1.6% in every bin.
- Within each bin, its heterozygote share equals the peers' share divided by its call rate. For example, at ALT below 5%: 0.064/(1-0.212) = 0.081 predicted against 0.082 observed.

Independent check by the reviewer, every 4th site:
- 94% of its missing genotypes carry REF-only reads with GQ 0 at full depth (3,832 of them at DP ≥ 20), and none carries an ALT read. The same class occurs at 1.1% of sites in controls.

Conclusion:
- The missing calls are REF genotypes the caller left uncalled. The excess heterozygosity is a denominator effect, and the called genotypes are ordinary.
- Per-sample heterozygosity, F or ROH computed over called sites will be biased for this bird. That is stated in the note.
- Why not concern: the mechanism is demonstrated and the called genotypes show no distortion, so no further check could change the decision to use it. Missing data that are genotype-dependent is the case for concern, recorded here and argued by the reviewer as the alternative. No 10x peer exists for a protocol-matched comparison.

**SAMN33443923 (uk02_nwc, 13.9x): pass with concern** (DEC5).

Observation against UK, batch-1 and 10-16x peers:
- It is the cohort maximum (of 57) for allele-balance shift (0.043; next 0.030), mid-balance deficit (0.072), both allele-balance tails (0.028/0.035 against about 0.012), hom_mixed (0.0014), vis_homref (0.020; next 0.012) and c_hom (0.015; next 0.0087).
- Filtered F is -0.058 against UK median 0.000; het_ratio is 1.07.
- Its kinship is raised against every partner, by about 0.01-0.02 relative to the other UK birds (and vs non-UK birds, median -0.021 against -0.045 for uk03).

Prediction for low-level mixed DNA from a conspecific: minor-allele reads at homozygous calls should rise with the other allele's population frequency, heterozygotes should be added with skewed balance, and KING should rise and IBS0 fall against everyone. All are seen. shift_gap is about 0, so no specific donor stands out.

Checks:
- Not depth: the lower-depth uk03, uk05 and au14 show none of the homozygote-read signals.
- Not regional: its heterozygosity is above the UK median on 24 of the 29 autosomes with 500 or more SNPs, and the reviewer found it the highest UK bird on 11 of 16.
- Not damage: Ti/Tv is ordinary.
- Primary and whole panels agree (F -0.058 and -0.058; shift 0.043 and 0.045).
- It is male (ZZ), so there is no hemizygous-Z test.

Why not fail: the evidence is coherent and genome-wide, but the effect sizes are small (about 6% excess heterozygosity; c_hom 1.5%), all genotype-level measures derive from the same calls, and the cause is unconfirmed.

Next check: a read-level contamination estimate from the BAM against UK peers, for example minor-read fraction at sites fixed in the cohort. The reviewer independently chose pass with concern.

All other passing birds are ordinary for their group.

## Insufficient kinship information

The 21 MiSeq birds are SAMN04197005, SAMN04197009, SAMN04197010, SAMN04197011, SAMN04197012, SAMN04197013, SAMN04197014, SAMN04197015, SAMN04197016, SAMN04197017, SAMN04197018, SAMN04197019, SAMN04197020, SAMN04197021, SAMN04197022, SAMN04197023, SAMN04197024, SAMN04197025, SAMN04197026, SAMN04197027 and SAMN04197028.
- At 0.02-0.23x they have no genotype passing the kinship filters and no scorable partner, so they carry `flag: insufficient kinship information`.
- They fail QC on depth and missingness regardless.
- They come from the same group, sites and years as P1's 2005 Munglinup birds. Some may be the same animals as au09-au33, which cannot be tested. It changes nothing, since all 21 fail.

## Locations

**au31_mun (SAMN33331039)** (DEC15).
- Its record point (33.3839 S, 115.7437 E) is about 470 km west of Munglinup. The ecotype and P1 Table S1 both say Munglinup; the other eight Munglinup birds record about 33.70 S, 120.86 E.
- No sign, axis or degree-minute error maps the point to Munglinup. Coordinates were left out and the locality kept.

**Lemon Tree (SAMN33443906, SAMN33443907, SAMN33331034)** (DEC16).
- P1 Table S1 and au26's ecotype say NSW, but the recorded point 27.79 S, 151.28 E is Lemontree, Queensland.
- P1 Fig. 1a plots Lemon Tree north of Dubbo, by the 1869 introduction point near the Queensland border, consistent with the point and not with Lemon Tree Passage near Maitland.
- The point was kept, the state left out, and both accounts given in location_notes.

**Shared reference points.** New York (eight birds), Northumberland (eight) and Marlborough (six) records each share one reference point, so these mark places, not capture sites.

**UK locality.** P1 says Newcastle upon Tyne; P3 and the point say Northumberland. Northumberland is used and Newcastle is noted.

## Default cohort

Steps from 78 samples:
- 21 fail QC (MiSeq depth).
- 57 pass, all wild.
- 1 is excluded for the DNA quality concern (uk02).

That leaves 56 candidates, all selected. No `separate` links exist; two `record` ties cost nothing.

The set covers:

| Group | Birds |
|---|---|
| Eastern and southern Australia | 25 |
| Munglinup | 9 |
| New York | 8 |
| UK | 7 |
| New Zealand | 6 |
| Bird 715 | 1 |

Limitations:
- Munglinup birds share elevated background kinship, and two pairs are probably second-degree relatives.
- Bird 715's stated North American origin is at odds with its UK-like genetics.
- The 10x bird's per-sample heterozygosity is biased by uncalled REF genotypes.

## Populations (DEC18)

Five populations, with these lines of evidence:
- **UK native range:** P1 and P3; a tight cluster on PC2.
- **North America (New York):** P1 and P3; a tight cluster next to but distinct from the UK birds on PC2.
- **Australia, eastern and southern range:** P1's AU-EAST and AU-SOUTH subclusters within one continuous range. In the PCA they spread along PC3/PC4, with Hobart most distinct. Kept as one population because P1 treats it as one range with substructure. Condingup goes with the southern birds as in P1 and the PCA.
- **Western Australia range edge (Munglinup):** P1's "extreme levels of genetic divergence"; it separates on PC1 (6.9% of variance).
- **New Zealand:** a separate introduction; a cluster between Australia and the UK on PC2.

Unassigned:
- Bird 715, because the genetics and the label disagree.
- The 21 MiSeq birds, which have no genotypes. Assigning them by site name alone would be a geographic label.

## Independent review

A Fable reviewer read the evidence and the rules (SPEC 6.1, 6.3, 6.4, 7; POLICY 11, 19, 23, 25, 41, 47, 54) before seeing my answers, read only, and ran two read-only checks.

| Question | Reviewer's reading | Outcome |
|---|---|---|
| SAMN18145494 data type and QC | `WGS: 10x` by paper; criterion 3 not met | Adopted |
| SAMN18145494 DNA quality | Pass with note, moderate-high confidence; argued concern as the alternative (genotype-dependent missingness, no protocol peer). Its check confirmed the missing calls are REF-only reads with GQ 0 | Adopted |
| uk02 DNA quality | Pass with concern, moderate confidence | Agreed |
| au09-au16 | `uncertain` leaning weaker, `record` | Adopted over my first reading `more distant relative`, which has the same effect |
| au17-au28 | `more distant relative`, `record` | Agreed |
| Munglinup thinning | No thinning | Agreed |
| Bird 715 type | `wild` by paper, moderate-high confidence | Adopted over my first reading `wild (possible)` |
| MiSeq birds type basis | `wild` with basis `record`, not `paper` | Adopted |
| MiSeq birds data type | Unverified | Addressed with the nuclear-coverage evidence above |

The reviewer also flagged the sv1000 sex conflict and the bird-715 library mix; both are recorded. It did not see the bird-715 PCA/KING placement, found afterwards.

## Sign-off

- **Date and reviewer:** 2026-12-21, v2-b25. Fresh review under SPEC 0.2 from baseline commit d429668; POLICY rulings 1-55 applied.

**Sources checked:**
- Read: P1 (full text, supplement, Fig. 1), P3 (Hofmeister preprint, for P2), P4 (full text and Supporting Information) and P7 (rejected candidate).
- Databases: D1-D5 (sequence report, ENA run reports and SRX10301361, BioProject XML, assembly report) and D6 (authors' code for P5).
- Searches: Europe PMC full-text searches for every BioProject, SRA study, a run and a BioSample (recorded in `bioprojects.tsv`).

**Gaps:**
- P2 (Hofmeister et al., Mol Ecol) not obtained; its preprint was read.
- P5 (Thompson et al., Mol Ecol) not obtained; the BioProject text and the authors' code were read instead.
- P6 (Rollins et al. 2016 MBE), the unverified candidate source of PRJNA214891, not obtained. PRJNA214891 stays `none found`.
- Collection methods for the New York and UK birds are unread (they would be in P2).

**Independent check:** a Fable reviewer read the evidence for the consequential calls (10x data type and QC, two DNA quality calls, two Munglinup pairs and thinning, two sample-type calls). Its readings are recorded above; three of mine were changed to match it, and none remain in disagreement.

**Outstanding review needs:**
- uk02_nwc (SAMN33443923) needs a read-level contamination check before use.
- Bird 715's (SAMN04029017) stated North American origin conflicts with its UK-like genetics.
- Lemon Tree state (NSW vs Queensland) is unresolved.

**Counts:**

| Stage | Count |
|---|---|
| Sequenced | 78 |
| QC pass | 57 |
| Passing wild | 57 |
| Candidates | 56 |
| Selected | 56 |

- **Open decisions:** none.
- **Validation:** `validate.py` reports 0 errors and 0 warnings.
- **Report:** `report.py` rebuilt `report.html` and `papers.md`, and I inspected both: the usable-count path (78 → 57 → 57 → 56 → 56), collection rows and their source links, the 18 decisions (0 open), the map, PCA, relatedness, QC and heterozygosity figures with captions, and the population counts. The report was read as extracted text and SVG presence, since no browser was used.
