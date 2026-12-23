# Calls: Phoxinus phoxinus (Eurasian minnow)

Fresh review under SPEC 0.2, 2026-12-21, v2-b39. Baseline d429668. 54 sheet samples (one run each) from two
BioProjects; 42 distinct fish. Reading notes and quotes are in `papers_notes.md`.

## Sources

- **PRJNA1166076 → P1** (Macphee et al. 2025, BMC Res Notes), `data_availability`: P1's data statement names the
  project, the BioProject links the DOI, and the sheet labels are P1's internal sample IDs (fish number + tissue).
- **PRJNA1288365 → P2** (Oriowo et al. 2026, Heredity), `data_availability`: P2's data statement names the project and
  its Supplementary Table 1 lists every voucher with its SRA run; all 26 sheet rows match in voucher, run, coordinates,
  date and sex.
- **P4** (Sternberg et al. 2025, KMAE, doi 10.1051/kmae/2025015) **not obtained** (publisher bot check). P2 cites it for
  the species' range; only its Crossref abstract (D5) was read. It is the source most likely to say which mitochondrial
  lineage lives in the PRJNA1166076 streams and whether any were stocked.
- Mapped assembly fPhoPho1.1 (GCA_949152265.1) is from a female from the River Wharfe, UK (P3); no sheet sample is the
  genome individual.

## Sample type (DEC2, DEC3)

Both collections are `wild`, `type_basis = paper`.

- PRJNA1166076: P1 caught the fish "employing single-pass electrofishing" in streams and killed them for sampling. The
  only competing account is stocking. The P4 abstract reports historical introductions of minnows in the Rhenish
  Massif as contaminants of trout stocking and from other basins. A fish of introduced stock that was born in the stream
  is still wild, and no source describes hatchery-reared minnows. No `introduced population` note: no source says it of
  these streams.
- PRJNA1288365: P2 collected "in natural populations in their known range", by electrofishing (Sieg system) or
  bottle traps, angling and dip nets (Meuse), and euthanised the fish "directly after capture". The BioSample
  `breed = wild type` is a field default and was not used.
- Confidence high. Independent reviewer: same reading.

## Species identity of the PRJNA1166076 fish (DEC4)

**Question.** Are the 16 PRJNA1166076 fish (28 samples: SAMN43956783–SAMN43956816) ordinary P. phoxinus, another species
(P. csikii), hybrids, or genetically divergent?

**Records and sources.**

- The BioSamples say `organism = Phoxinus phoxinus`. P1's text says "Eurasian minnows (Phoxinus phoxinus)", but its
  per-sample table gives "Phoxinus sp." for every row, and P1 reports no species identification.
- The funding grant on both BioProjects is "Hybrid swarm evolution of native and invasive Phoxinus spp. to the river
  Sieg" (D3).
- P2 identified its 26 P. phoxinus (our PRJNA1288365 fish) with a mitogenome phylogeny. P2 places P. csikii in the Upper
  Rhine and Danube, and says "a contact zone of both species exists in the Middle Rhine".
- P4's abstract (D5): in the Rhenish Massif, "clade 5b [P. csikii] dominates mountainous regions" of the Sieg and the
  Ahr, while clade 10 (P. phoxinus) is in the foothills. Introductions are documented.
- The PRJNA1166076 streams are Rhenish Massif mountain streams: Hahnenbach (Nahe), Ruwer and Salm (Mosel), and Holzbach
  near Seifen (Westerwald). P4's abstract does not name them.

**Genetics** (one copy per fish; `investigations/divergence.py`; GQ ≥ 20, DP ≥ 8):

| comparison | Hudson FST | sites with abs(Δp) ≥ 0.9 |
|---|---|---|
| PRJNA1288365 Sieg vs Meuse (P. phoxinus, two drainages ~300 km apart) | 0.012 | 0 |
| among the four PRJNA1166076 streams | 0.026–0.041 | 13–31 |
| PRJNA1166076 streams vs PRJNA1288365 groups | 0.091 (Holzbach–Sieg) to 0.208 (Hahnenbach–Meuse) | 30–608 |
| all PRJNA1166076 vs all PRJNA1288365 | 0.134 | 6 of 70,271 |

- The pipeline PCA's PC1 (eigenvalue 5.48 against 2.81 for PC2) separates the two projects.
- With PRJNA1288365 fish as the allele-frequency background, PRJNA1166076 fish have filtered F −0.19 to −0.02 and median
  KING −0.34 to −0.17. The PRJNA1288365 fish themselves have F −0.02 to 0.08.
- Homozygous-ALT rate against the UK reference: PRJNA1166076 fish 0.079–0.100, PRJNA1288365 fish 0.070–0.074.

**Mitochondrial alleles** (`investigations/mito_alleles.py`; four QC VCF sites on OX424434.1, D6):

- At 12449 and 15000, the three P. csikii mitogenomes P2 deposited carry the ALT alleles (T, G). PV942571 is from the
  Wertach, PV942598 from the Danube and PV942612 from the Jagst/Neckar in the Rhine drainage.
- At the same two sites, the three P. phoxinus mitogenomes (PV942606, PV942579, PV942577) carry REF. All 26 PRJNA1288365
  fish are REF there.
- 15 of the 16 PRJNA1166076 fish are hom-ALT at both sites (P. csikii type).
- The exception is fish AN23 (SAMN43956801, SAMN43956802, SAMN43956803). It is REF at both sites and has a private ALT at
  8169, but in the nuclear genome it is indistinguishable from the other Salm fish (hybrid index 0.130).
- Positions 4627 and 8169 do not separate the reference sets.

**Hybrid check.** At sites with abs(Δp) ≥ 0.8 between the projects (about 30–60 called per fish), leave-one-out:

- Hahnenbach, Ruwer and Salm fish: hybrid index 0.13–0.24, interclass heterozygosity 0.17–0.33.
- Holzbach fish: hybrid index 0.26–0.43, interclass heterozygosity 0.31–0.52.
- PRJNA1288365 fish: hybrid index 0.82–1.00.
- No fish approaches the F1 expectation (about 0.5 with interclass heterozygosity near 1). The index contrasts the two
  projects, not identified species, so it cannot name a donor.

**Call.** `flag: genetically divergent (another species or a highly structured population)` on all 28 samples.

- The divergence from mitogenome-confirmed P. phoxinus is about 8–17 times the between-drainage differentiation within
  P. phoxinus, over a shorter distance inside the same river basin. It coincides with a P. csikii-type mitochondrial
  lineage, and the sources document a second Phoxinus species dominating the mountain streams of the same massif.
- **Not `other species: Phoxinus csikii`** (POLICY 27). No source identifies these individuals. The comparison with
  identified P. csikii rests on two linked mitochondrial sites, with no nuclear P. csikii in the cohort. AN23 shows that
  mitochondrial lineage and nuclear ancestry are decoupled in these streams, so mitochondrial capture or hybrid ancestry
  cannot be excluded.
- **No hybrid flag** (POLICY 48). There is no F1- or backcross-like individual, the parental species of any cross are
  unidentified, and the Holzbach gradient could be older admixture or isolation by distance.
- **No `introgression:` note.** It presumes these are P. phoxinus with a csikii donor, which is not shown.

**Confidence moderate.** The calibration rests on one within-species benchmark. An FST of 0.1–0.2 between isolated stream
populations is not unheard of within a fish species, so genetics alone would be borderline. The mtDNA and the documented
P. csikii distribution tip the balance. The alternative a reviewer could prefer is no flag plus a description of the
mitochondrial lineage. That would add 16 fish to the default cohort, mixed with P. phoxinus of uncertain conspecificity.

The Holzbach fish are the weakest case: SAMN43956809, SAMN43956811, SAMN43956813, SAMN43956814, SAMN43956815 and
SAMN43956816. They are flagged the same, and the gradient is described in their `attention`. P4 or a nuclear P. csikii
reference would settle the question.

**Independent review (Fable).** Read the same evidence and the rules before seeing this call.

- It reached the same outcome, at moderate confidence.
- It reproduced the mitochondrial comparison.
- It judged the calibration thin, with the mtDNA and the P4 abstract tipping the balance.
- It named the Holzbach fish as the one place `flag: possible hybrid` could be argued.
- No disagreement on the outcome.

## Same-genome tissue copies (DEC5, DEC6)

P1 took fin clips, skin swabs and gill swabs from each fish, and the BioSample labels carry the fish number. Thirteen
documented pairs, recorded in `kinship/known_pairs.tsv`:

| fish | samples | filtered KING | opposite / joint sites | kept (mean depth) |
|---|---|---|---|---|
| AN02 | SAMN43956783 (fin), SAMN43956784 (skin) | 0.4937 | 0 / 55772 | SAMN43956784 (18.60 vs 13.64) |
| AN09 | SAMN43956789 (fin), SAMN43956790 (skin) | 0.4923 | 1 / 49637 | SAMN43956790 (14.44 vs 13.94) |
| AN10 | SAMN43956791 (fin), SAMN43956792 (skin) | 0.4926 | 1 / 55085 | SAMN43956791 (18.56 vs 15.32) |
| AN11 | SAMN43956793 (fin), SAMN43956794 (skin) | 0.4906 | 0 / 22137 | SAMN43956793 (15.78 vs 15.66) |
| AN17 | SAMN43956797 (fin), SAMN43956798 (skin) | 0.4929 | 0 / 49999 | SAMN43956797 (13.17 vs 13.05) |
| AN18 | SAMN43956799 (fin), SAMN43956800 (skin) | 0.4937 | 0 / 40887 | SAMN43956800 (13.90 vs 10.19) |
| AN23 | SAMN43956801 (fin), SAMN43956802 (gill) | 0.4945 | 1 / 58141 | SAMN43956801 (17.89 vs 14.71) |
| AN23 | SAMN43956801 (fin), SAMN43956803 (skin) | 0.4945 | 0 / 60612 | SAMN43956801 (17.89 vs 17.85) |
| AN23 | SAMN43956802 (gill), SAMN43956803 (skin) | 0.4937 | 1 / 57207 | SAMN43956803 within the pair; both resolve to SAMN43956801 |
| AN24 | SAMN43956804 (fin), SAMN43956805 (gill) | 0.4947 | 0 / 56977 | SAMN43956805 (15.69 vs 15.47) |
| AN25 | SAMN43956807 (gill), SAMN43956808 (skin) | 0.4955 | 1 / 58893 | SAMN43956807 (17.34 vs 15.06) |
| AN32 | SAMN43956813 (fin), SAMN43956814 (skin) | 0.4955 | 0 / 54745 | SAMN43956813 (15.45 vs 12.85) |
| AN33 | SAMN43956815 (fin), SAMN43956816 (skin) | 0.4939 | 1 / 37234 | SAMN43956816 (10.71 vs 10.61) |

**Genetics.** For all 13 pairs:

- Het concordance 0.985–0.992 and discordance 0.011–0.024.
- KING holds under sensitivity settings: transversions only 0.4918–0.4956, strict 0.4963–0.4985, DP ≥ 6 0.4890–0.4942,
  DP ≥ 10 0.4937–0.4972.
- No other pair exceeds 0.0198 (strict 0.037).

A first-degree relative would have KING near 0.25 and many discordant sites, so close kinship cannot explain these
pairs. The labels and P1's design document the link directly. **Same genome, `records = match`, high confidence.** The
reviewers' tool proposals `king:duplicate` were accepted for the same 12 copies by REV1 and REV2; that agreement was not used
as evidence.

**AN23 (DEC6).** BioSample sex is "female" for SAMN43956801 (fin) and "male" for SAMN43956802 (gill) and SAMN43956803
(skin).

- Every other field agrees: stream, date, collectors, identifier, age and the fish ID.
- The three copies share AN23's unique mitochondrial genotype.
- This is a recording error within one documented fish, not irreconcilable records. Sex is not used for type,
  provenance or QC, and the panel has no sex-linked sequence.
- `records = match`. Sex is left unresolved. All three rows carry it in `attention`, so the retained fin record's
  "female" should not be propagated.
- Dropping all three (`conflict`) would discard a well-documented fish over one field.
- The reviewer read it the same way and noted `compatible` as defensible.

**Representatives.** Higher mean depth decides in every case (SPEC 7.4). Two margins are narrow:

- AN11: SAMN43956793 kept over SAMN43956794 by 0.12×. The skin copy also has much weaker genotype support (DEC7), so the
  rule and the data agree.
- AN33: SAMN43956816 kept over SAMN43956815 by 0.10×. The two copies have similar statistics.

The reviewer noted that AN09's skin copy has somewhat worse allele balance than its fin (ab_mid_def 0.180 vs 0.103). The
difference was not judged large enough for an exception.

## Kinship calibration (DEC1)

- **Panel.** Mode `nuclear`, all 25 chromosomes OX424409.1–OX424433.1. The mitogenome OX424434.1 is organellar.
  - Sex chromosomes are not identified in fPhoPho1.1 (P3).
  - P2 found homomorphic sex chromosomes and small, drainage-specific XY regions on chromosomes 3 and 12. Those
    coordinates are on another assembly, so no sequence can be assigned a sex-linked role.
  - Whole-panel results are kept in `kinship/whole/` and match the primary panel for every decision here (same-genome KING 0.4906–0.4955, other pairs at most 0.0196).
- **Relatives.** All distinct-fish pairs have filtered KING ≤ 0.0198:
  - PRJNA1288365: −0.066 to 0.020.
  - Unlinked PRJNA1166076 pairs: −0.138 to −0.010.
  - Within-project IBS0 0.019–0.035, with 16k–68k joint sites per pair (between-project IBS0 0.035–0.059).
  - No first- or second-degree relationship is supported. Each sample has 53 scorable partners.
- **Structure.** The joint cohort mixes two strongly differentiated groups:
  - Between-project KING is −0.17 to −0.40.
  - The PRJNA1288365 fish show filtered F 0.16–0.25 in the joint cohort, against −0.02 to 0.08 with their own project
    as background (`--background` run). This is a Wahlund effect, not inbreeding.
  - Pairs should be read within a project.
- **Shifts and pedigree.** No whole-row shifts. No pedigree is documented or inferred.
- **Reviewer leads.** The 41 non-copy pairs in `pairs.tsv` are review leads (highest KING or lowest IBS0 per sample),
  resolved as `unrelated or distant`.

## DNA quality (DEC7)

- **Fixed criteria.** All 54 pass: F_MISS 0.080–0.150, mean depth 8.47–25.66.
- **Reviewer flags.** REV2 flagged four PRJNA1288365 fish for "Depth < 10x": SAMN49844449, SAMN49844457, SAMN49844460,
  SAMN49844462 (9.97×, 8.47×, 9.54×, 9.56×). This is one counted reviewer call each, below the bar, and recorded as
  `below bar: low depth`. These fish have fewer filtered calls (34304–46325) but ordinary allele balance and partner
  support.
- **Comparison groups.** Groups by project, stream, drainage and tissue are in `kinship/comparison_groups.tsv`.
  - ab_shift, ab_low_tail, ab_high_tail, het_ratio, Ti/Tv and C>T private counts lie within their groups.
  - Skin, gill and fin samples of PRJNA1166076 do not differ systematically (median ab_shift 0.028 / 0.024 / 0.027).
- **SAMN43956794 (AN11_skin)** stands out:
  - Median genotype depth 7 at mean depth 15.66, and 24973 filtered calls (others 34304–71841).
  - Pipeline F 0.238 against 0.084 for its own fin clip, F_MISS 0.150 (highest), properly paired 85.0% (lowest).
  - Het Ti/Tv 1.19 (others 0.88–1.00), and raw KING 0.38 to its own fin, recovering to 0.4906 after filters.
  - The pattern fits uneven coverage of a degraded swab extract. It fails anyway as a duplicate copy of SAMN43956793, so
    no DNA quality outcome is published for it and none was needed.
- **Unpaired skin swabs.** SAMN43956786, SAMN43956788 and SAMN43956796 (AN05, AN07, AN14) have more private sites (334,
  295, 211 against about 60–230 in other PRJNA1166076 samples) and a lower het_ratio (0.90–0.94). Their private
  heterozygotes have ordinary allele balance (private_ab_out 0.08–0.17) and normal substitution spectra. This reads as
  genuine variation, not error, so no concern.
- **Damage screen.** No excess C>T among private or skewed heterozygotes in any sample: the C>T skew fraction tracks the
  transversion skew fraction in every sample (medians 0.346 and 0.347; highest C>T 0.413 against Tv 0.412 in the same fish).
- **Regional check.** Not needed: no genetic concern or failure was considered.

## Populations (DEC8) and PCA

The report PCA is fitted on the 26 PRJNA1288365 fish, with the 16 PRJNA1166076 representatives projected because of the
divergent flag (33,325 sites).

- PC1 (4.8%) separates the six Meuse fish (0.31 to 0.37) from the 20 Sieg-system fish (−0.26 to 0.02).
- PC3 spreads the three Sülz fish.
- P2 reports genome-wide clustering by drainage and drainage-specific sex loci.

Populations assigned:

- **Sieg system (Rhine)**: 20 fish.
- **Meuse**: 6 fish. FST to the Sieg fish is low (0.012), but this is a separate drainage with its own cluster.
- **Rhenish Massif streams lineage**: all 28 PRJNA1166076 samples (16 fish). One group, with stream-level structure
  (FST 0.026–0.041) and the Holzbach fish intermediate.

Membership changes no QC or cohort outcome. Projections of the divergent fish onto the within-P. phoxinus axes carry
little information, as the PCA caption says.

## Default cohort (DEC9)

- 54 sequenced. 42 pass QC (12 duplicate copies fail). All 42 are wild.
- 26 candidates: the 16 retained PRJNA1166076 fish are withheld by the divergent flag.
- 26 selected, all PRJNA1288365 P. phoxinus (20 Sieg, 6 Meuse). There are no `separate` links among distinct fish and no
  extended family to thin.
- If the divergent flag were withdrawn, the 16 PRJNA1166076 representatives would become candidates, with no relatives
  among them.

## Gaps and limits

- P4 not obtained (bot check). It would settle the lineage and stocking history of the PRJNA1166076 streams.
- P1 gives no per-sample sequencing volumes and no stream-level coordinates. The streams come from the records alone,
  without coordinates.
- The six PRJNA1166076 runs not on the sheet were not reviewed.
- Mitochondrial evidence is four thinned sites, two of them diagnostic.

## Sign-off

- 2026-12-21, v2-b39. Fresh review under SPEC 0.2. Baseline commit d429668. POLICY rulings up to 55 applied.
- **Sources checked:**
  - P1 and P2 full text and supplements, both linked by their data statements.
  - P3 (genome note, for the panel).
  - ENA run reports (D1, D2), BioProject records (D3), the assembly sequence report (D4) and P2 mitogenome records (D6).
  - Europe PMC and Crossref searches as logged in `bioprojects.tsv`.
- **Gaps:**
  - P4 not obtained (bot check). It is listed for a person and bears on DEC4 and populations.
  - The PRJNA1166076 streams lack coordinates.
  - The mitochondrial comparison rests on two diagnostic sites.
- **Independent check:** Fable reviewed the consequential calls (species identity DEC4, same-genome copies and the AN23
  sex discrepancy DEC5/DEC6, sample type DEC2/DEC3) from evidence and rules first. It agreed on every outcome, rated DEC4
  moderate confidence and named the Holzbach fish as the weakest case. No outstanding review need beyond P4.
- **Counts:**
  - 54 sequenced. 42 pass QC (12 fail as duplicate tissue copies). 42 passing wild.
  - 26 candidates: 16 withheld by the genetically divergent flag. 26 selected.
- **Open decisions:** none.
- **Validation:** 0 errors, 0 warnings.
- **Report:** `report.html` and `papers.md` were generated and inspected. I checked the headline counts, collections,
  decisions, QC failures, PCA, relatedness and map captions, populations and the notes for reanalysis.
