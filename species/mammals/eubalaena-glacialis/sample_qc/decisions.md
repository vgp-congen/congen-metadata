# *Eubalaena glacialis* · Review decisions

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

**14 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC7](#dec7) | Sample type | What is the sample type of the two right whales with no documented origin? | settled |
| [DEC5](#dec5) | QC or identity | Is SAMN07201758 another species, a genetically divergent individual or an ordinary North Atlantic right whale? | settled |
| [DEC6](#dec6) | QC or identity | Is the cultured-cell DNA of SAMN07201758 a long-term cell line? | settled |
| [DEC1](#dec1) | Relatedness | How are kinship statistics calibrated for these right whales, and which relationships can be resolved? | settled |
| [DEC2](#dec2) | Other | Are the current genotypes of SAMN32366534 usable for ordinary population genomics? | settled |
| [DEC3](#dec3) | Other | Are the current genotypes of SAMN32366530 usable for ordinary population genomics? | settled |
| [DEC4](#dec4) | Other | Do the repeated-read artefacts in SAMN32366532 and SAMN32366536 affect use? | settled |
| [DEC8](#dec8) | Other | Is SAMN14122067 the genome individual of the mapped assembly, and can the reference record's provenance be used for it? | settled |
| [DEC9](#dec9) | Relatedness | Are these pairs likely first-degree relatives to be separated in the default cohort? | settled |
| [DEC10](#dec10) | Relatedness | How are SAMN32366534 and SAMN32366536 related, given P1 removed SAMN32366536 as a first-degree relative of an unnamed sample? | settled |
| [DEC12](#dec12) | Other | Are the 2024 raw_fastq runs on the sheet data from P1, and what does their inclusion mean? | settled |
| [DEC13](#dec13) | Other | Which biological populations can be assigned? | settled |
| [DEC14](#dec14) | Relatedness | Is the default cohort, pruned for close relatives, defensible as derived? | settled |
| [DEC11](#dec11) | Metadata | Which source produced the DNA Zoo right whale WGS run SRR11097130? | settled |

## DEC7

**What is the sample type of the two right whales with no documented origin?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMN07201758; SAMN37420687

wild (possible): a free-living whale is the only plausible origin, but no source describes where or how either animal was sampled (a 1969-1974 cell culture; a tissue recorded only as "Atlantic Ocean", isolate Z 28311).

**Rationale**  
origin favoured by biology and record context, not documented

**Evidence**  
R:title, R:tissue (SAMN07201758); R:geo_loc_name, R:isolate (SAMN37420687); P2 Methods; D6; D8; independent review (calls.md)  
Policy 6, 19, 54

## DEC5

**Is SAMN07201758 another species, a genetically divergent individual or an ordinary North Atlantic right whale?**

QC or identity · Settled by an agent · 2026-12-22 · Affects SAMN07201758

Genetically divergent (flag: genetically divergent (another species or a highly structured population)); no other-species name is supportable because no source identifies it as another species and no independently identified reference specimen is in the cohort.

**Rationale**  
POLICY 27 requires an independently supported name; genetics alone give the divergent flag

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; P2 Methods, table S1, table S3; P1 Table S1; D7; independent review (calls.md)  
Policy 27, 48

## DEC6

**Is the cultured-cell DNA of SAMN07201758 a long-term cell line?**

QC or identity · Settled by an agent · 2026-12-22 · Affects SAMN07201758

No: flag: DNA from cultured cells only. No source calls the culture immortalised or continuous, and genotypes show no culture damage (ordinary allele balance and autosomal depth).

**Rationale**  
POLICY 29 definition

**Evidence**  
P2 Methods; kinship/samples_stats.tsv; kinship/chromosome_stats.tsv  
Policy 29

## DEC1

**How are kinship statistics calibrated for these right whales, and which relationships can be resolved?**

Relatedness · Settled by an agent · 2026-12-22 · Affects species

Filtered KING with opposite-homozygote counts (k0n) on the autosomal panel: two parent-offspring pairs (KING about 0.24, 3-5 opposite homozygotes); second-degree pairs at KING about 0.10-0.12 with about half the background opposite homozygotes; weaker ties at KING 0.06-0.08 with about two thirds; background median KING -0.005, opposite-homozygote rate 0.0136. SAMN07201758 is divergent and has no interpretable kinship; SAMN32366534 has distorted genotypes. No whole-row shifts among the other 13 right whales.

**Rationale**  
within-species calibration; stable across filtered, strict, tv, dp6 and dp10 settings and the whole panel

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/whole/pairs_stats.tsv; P1 Table S1  
Policy 25, 34, 41

## DEC2

**Are the current genotypes of SAMN32366534 usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN32366534

Fail by judgement: excess allele-imbalanced private heterozygous calls on every autosome; cause unresolved (mixed DNA not supported).

**Rationale**  
widespread, material genotype distortion surviving standard filters; regional, biological and within-species-mixture explanations checked

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; kinship/substitutions.tsv; investigations/shared_site_shift.py; investigations/private_hets_after_filters.py; qc_report.tsv; P1 Table S1; independent review (calls.md)  
Policy 23, 47

## DEC3

**Are the current genotypes of SAMN32366530 usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN32366530

Pass with concern: excess private allele-imbalanced C&gt;A and T&gt;G heterozygotes (about 10% more heterozygous calls than peers after standard filters), associated with the sheet repeating this animal's reads; check calls from the 2023 run SRR22863740 alone against depth-matched peers. Left out of the default cohort.

**Rationale**  
substantial departure from single-run peers with corroboration (substitution classes shared with the other repeated-read samples, low het Ti/Tv); plausible technical cause that a re-call could settle

**Evidence**  
kinship/samples_stats.tsv; kinship/substitutions.tsv; investigations/private_hets_after_filters.py; investigations/shared_site_shift.py; D1; P1 Table S1; independent review (calls.md)  
Policy 23, 47

## DEC4

**Do the repeated-read artefacts in SAMN32366532 and SAMN32366536 affect use?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN32366532; SAMN32366536

Pass with notes: raw calls show the same C&gt;A/T&gt;G private heterozygote excess, but after standard filters private and total heterozygote counts are in the peer range.

**Rationale**  
informational finding; no material effect after standard filters

**Evidence**  
kinship/samples_stats.tsv; kinship/substitutions.tsv; investigations/private_hets_after_filters.py; D1  
Policy 23, 39

## DEC8

**Is SAMN14122067 the genome individual of the mapped assembly, and can the reference record's provenance be used for it?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN14122067

Yes: same animal as reference BioSample SAMN32746534 (note genome sample; out of the default cohort). Location from the reference record (Amelia Island, Florida; 30.5917, -81.4417); the reference record's collection date conflicts with this BioSample's release and is not used.

**Rationale**  
explicit record link plus matching storage ID plus zero homozygous ALT calls

**Evidence**  
REF:description; REF:Field ID; D2; D3; kinship/samples_stats.tsv (filtered_hom_alt); independent review (calls.md)  
Policy 38, 9, 51

## DEC9

**Are these pairs likely first-degree relatives to be separated in the default cohort?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN32366532; SAMN32366533; SAMN32366537; SAMN32366538

Yes, parent-offspring (close relative, separate); keep SAMN32366538 over SAMN32366532 and SAMN32366533 over SAMN32366537 by the depth rule.

**Rationale**  
KING about 0.24 with 3 and 5 opposite homozygotes, stable across settings; P1 removed SAMN32366532 and SAMN32366533 as first-degree relatives

**Evidence**  
kinship/pairs_stats.tsv; kinship/kinship.html; P1 Methods, Table S1; independent review (calls.md)  
Policy 41, 25, 34

## DEC10

**How are SAMN32366534 and SAMN32366536 related, given P1 removed SAMN32366536 as a first-degree relative of an unnamed sample?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN32366534; SAMN32366536

uncertain, leaning second degree (cohort_effect record); SAMN32366534's distorted genotypes make the estimate unreliable; moot for the cohort because SAMN32366534 fails ([DEC2](#dec2)). SAMN32366536 has no first-degree partner among eligible samples.

**Rationale**  
450 opposite homozygotes exclude parent-offspring; KING depends on filtering (0.000 raw, 0.104 filtered, 0.131 strict)

**Evidence**  
kinship/pairs_stats.tsv; P1 Methods, Table S1; independent review (calls.md)  
Policy 41, 25, 13

## DEC12

**Are the 2024 raw_fastq runs on the sheet data from P1, and what does their inclusion mean?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN32366530; SAMN32366532; SAMN32366536

Yes: raw reads of P1's sequencing (read counts equal P1 Table S1 raw reads), covered by P1's data statement naming the BioProject. For SAMN32366530, SAMN32366532 and SAMN32366536 the sheet therefore enters the same reads twice (45-47% duplicates); see [DEC3](#dec3) and [DEC4](#dec4) and proposals.md.

**Rationale**  
exact read-count match and shared sample accessions

**Evidence**  
D1; D5; P1 Data availability, Methods, Table S1  
Policy 2

## DEC13

**Which biological populations can be assigned?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN07201758; SAMN14122067-SAMN37420687

One population, western North Atlantic right whale, for all 14 right whales except the divergent SAMN07201758 (unassigned).

**Rationale**  
P1: only one extant population; no structure among our samples beyond families

**Evidence**  
P1 Introduction, Discussion; kinship/pairs_stats.tsv; pca/  
Policy 42

## DEC14

**Is the default cohort, pruned for close relatives, defensible as derived?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN32366527-SAMN32366538; SAMN37420687

Yes, without reviewed changes: 9 of 11 candidates after separating the two parent-offspring pairs; remaining weaker ties recorded at no cost; no over-sampled extended family.

**Rationale**  
POLICY 41 pruning; family structure reviewed

**Evidence**  
unrelated.tsv; pairs.tsv; kinship/pairs_stats.tsv  
Policy 41, 38

## DEC11

**Which source produced the DNA Zoo right whale WGS run SRR11097130?**

Metadata · Settled by an agent · 2026-12-22 · Affects PRJNA512907

The DNA Zoo dataset description D3 (sample Sample2475, library DNA550), linked by sample match; no paper describes this specimen.

**Rationale**  
identical sample and library names; README does not cite accessions

**Evidence**  
D2; D3; BP(PRJNA512907)  
Policy 2, 12
