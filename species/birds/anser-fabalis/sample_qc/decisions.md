# *Anser fabalis* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Reviewed by Tim on 2026-12-23** · [Summary](README.md)

**13 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC5](#dec5) | QC or identity | Should SAMEA104378310, identified as Tundra Bean Goose (Anser serrirostris), fail as another species? | settled |
| [DEC15](#dec15) | QC or identity | Which passing birds need a DNA quality note and none a concern? | settled |
| [DEC3](#dec3) | Other | Which animal do the sheet runs of SAMEA104378308 come from, and what is its origin? | settled |
| [DEC4](#dec4) | Other | What is the origin of SAMEA104378310 (Tundra Bean Goose)? | settled |
| [DEC6](#dec6) | Other | What are the origin and provenance of SAMEA6505024 (museum specimen NRM 20006268)? | settled |
| [DEC7](#dec7) | Other | What are the origin and provenance of the seven Finnish Taiga Bean Geese? | settled |
| [DEC10](#dec10) | Relatedness | How do kinship statistics calibrate in this cohort, and are any birds related? | settled |
| [DEC12](#dec12) | Other | Which biological populations are supported? | settled |
| [DEC14](#dec14) | Other | Are the genotypes of SAMEA6505025 (AnFa01U03) usable for ordinary population genomics? | settled |
| [DEC16](#dec16) | Relatedness | What is the default cohort, pruned for close relatives? | settled |
| [DEC17](#dec17) | Other | How does Z vary across birds and regions? | settled |
| [DEC1](#dec1) | Metadata | Which paper generated the PRJEB20373 sheet runs? | settled |
| [DEC2](#dec2) | Metadata | Which paper generated the PRJEB35788 sheet runs? | settled |

## DEC5

**Should SAMEA104378310, identified as Tundra Bean Goose (Anser serrirostris), fail as another species?**

QC or identity · Settled by an agent · 2026-12-22 · Affects SAMEA104378310

No: other_problem none with the note recorded as Anser serrirostris

**Rationale**  
Independent identification exists (title, P2 Table 1 and S1) but the genetics do not clearly separate it from the Taiga birds: KING, IBS0 and k0 sit at or just beyond the edge of the Taiga range, confounded with its 2016 library; P1 FST 0.033; independent review agreed

**Evidence**  
P2, P1, D6, kinship/pairs_stats.tsv, kinship/samples_stats.tsv, archive plink.eigenvec  
Policy 27, 48

## DEC15

**Which passing birds need a DNA quality note and none a concern?**

QC or identity · Settled by Tim (human) · 2026-12-23 · Affects SAMEA104378308; SAMEA6505025; SAMEA6505026; SAMEA6505031

Keep the previous notes on AnFa01U01, U04 and U09. Add a DNA quality note on U03 for severe GC-dependent depth variation and heterozygote dropout ([DEC14](#dec14)). No passing bird has a DNA quality concern.

**Rationale**  
Calls in well-covered regions can be informative. Mean depth overstates usable coverage, especially for U03.

**Evidence**  
kinship/samples_stats.tsv, kinship/chromosome_stats.tsv, investigations/ref_haplotype_scan.py, [DEC14](#dec14), investigations/balance.tsv  
Policy 23, 39, 47

<details>
<summary>Earlier decisions · DEC9</summary>

**DEC9** · 2026-12-22 · agent  
DNA quality notes on SAMEA104378308 (inbred, reference-identical haplotypes), SAMEA6505026 and SAMEA6505031 (GC-skewed coverage, chromosomes 1-7 below 10×); no concern for any passing bird

</details>

## DEC3

**Which animal do the sheet runs of SAMEA104378308 come from, and what is its origin?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA104378308

The 2016 runs come from the captive bird of P2/P3 (Collection Müskens, breeders): captive, type_basis paper, no provenance; the NRM 20006276 wild specimen (Kristianstad 1986) named in P1 belongs to the 2020 run filed under the same BioSample and is not used

**Rationale**  
Generating papers say captive birds from breeders; P1 Table S2 volume matches the 2020 run, not ours; GBIF muscle specimen vs P2 blood; genotypes inbred with whole-chromosome reference-identical haplotypes, incompatible with a 1986 wild migrant; independent review agreed (calls.md)

**Evidence**  
P2, P3, P1, P4, D1, D4, kinship/samples_stats.tsv, kinship/chromosome_stats.tsv, investigations/ref_haplotype_scan.py  
Policy 19, 9, 10, 49, 54

## DEC4

**What is the origin of SAMEA104378310 (Tundra Bean Goose)?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA104378310

captive (possible), judgement, notes captive facility and origin unknown: may be wild-born or captive-bred; no provenance

**Rationale**  
P2/P3: captive bird from breeders in Collection Müskens; birthplace not recorded; no genetic sign of captive breeding

**Evidence**  
P2, P3, kinship/samples_stats.tsv  
Policy 19, 54

## DEC6

**What are the origin and provenance of SAMEA6505024 (museum specimen NRM 20006268)?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA6505024

wild (possible), judgement; provenance empty (location_basis none); Sweden not used

**Rationale**  
P1 presents hunted migrants but its 2010-2013 collection years exclude a 1996 museum bird; museum record has no locality or country; the authors fill Country for captive museum birds too; genotypes ordinary; independent review agreed

**Evidence**  
P1, P4, D4, kinship/samples_stats.tsv  
Policy 19, 9, 12

## DEC7

**What are the origin and provenance of the seven Finnish Taiga Bean Geese?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA6505025-SAMEA6505031

wild, type_basis paper; location Finland: &lt;Table S1 locality&gt;, location_basis paper, no coordinates; note that breeding origin is unknown

**Rationale**  
P1: legally hunted geese on migration, 2010-2013, species by mtDNA; Table S1 gives locality per sample name

**Evidence**  
P1, P4  
Policy 19, 9

## DEC10

**How do kinship statistics calibrate in this cohort, and are any birds related?**

Relatedness · Settled by an agent · 2026-12-22 · Affects species

No relatives or duplicates: all 45 pairs unrelated or distant; whole-row shifts explained for SAMEA104378308 (inbreeding) and SAMEA104378310 (other taxon and library); background KING -0.002 to -0.040 among the eight PRJEB35788 birds

**Rationale**  
Filtered KING, IBS0, k0 and DP sensitivity in kinship.html and pairs_stats.tsv; no pair approaches first-degree values

**Evidence**  
kinship/kinship.html, kinship/pairs_stats.tsv, kinship/samples_stats.tsv  
Policy 25, 34, 41

## DEC12

**Which biological populations are supported?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA6505024-SAMEA6505031

One population, Taiga Bean Goose Fennoscandian migrants (the eight PRJEB35788 birds); the two captive 2016 birds unassigned

**Rationale**  
No structure among the eight; P1 weak within-taxon structure; P5 no nuclear structure in the Central flyway

**Evidence**  
P1, P5, kinship/pairs_stats.tsv, pca/  
Policy 42

## DEC14

**Are the genotypes of SAMEA6505025 (AnFa01U03) usable for ordinary population genomics?**

Other · Settled by Tim (human) · 2026-12-23 · Affects SAMEA6505025

Pass AnFa01U03 with a DNA quality note. Keep it eligible for the default cohort. Account for severe GC-related coverage variation and heterozygote dropout when selecting genotypes.

**Rationale**  
Depth and genotype retention resemble greylags AnAn01U05 and AnAn01U09. Filtered F and kinship return to the cohort range. Among 2,091 called heterozygotes with GQ ≥20 and 61–120 allele reads, 95.4% have 30–70% alternate support. This supports retaining the bird with filtering guidance. It does not establish uniform callability.

**Evidence**  
kinship/samples_stats.tsv, kinship/chromosome_stats.tsv, investigations/coverage_balance.py, investigations/balance.tsv, calls.md, D5  
Policy 23, 39, 47

<details>
<summary>Earlier decisions · DEC8</summary>

**DEC8** · 2026-12-22 · agent  
Fail by judgement: low depth across most of the genome (chromosomes 1-7 at 3-5×, median genotype depth 6× despite mean 27.1×) with heterozygote dropout

</details>

## DEC16

**What is the default cohort, pruned for close relatives?**

Relatedness · Settled by Tim (human) · 2026-12-23 · Affects SAMEA6505024-SAMEA6505031

Select all eight passing wild or possibly wild birds, including AnFa01U03 ([DEC14](#dec14)).

**Rationale**  
No first-degree or duplicate links. The two captive birds remain outside the default cohort.

**Evidence**  
unrelated.tsv, pairs.tsv, samples.tsv, [DEC14](#dec14)  
Policy 14, 41

<details>
<summary>Earlier decisions · DEC11</summary>

**DEC11** · 2026-12-22 · agent  
All seven passing wild or possibly wild birds (SAMEA6505024, SAMEA6505026-SAMEA6505031); no reviewed changes

</details>

## DEC17

**How does Z vary across birds and regions?**

Other · Settled by Tim (human) · 2026-12-23 · Affects species

Retain Z as sex-linked and outside the primary panel. AnFa01U03, AnFa01U04 and AnFa01U06 likely have ZW genotypes. The other seven are consistent with ZZ. Keep inferred and recorded sex separate.

**Rationale**  
Beyond 15 Mb these three show reduced relative depth and 6–7% heterozygous calls. At 221 of 1,532 SNPs from 2.4 to 15 Mb all three are heterozygous and the other seven homozygous reference. W cross-mapping is plausible on this male assembly.

**Evidence**  
D5, D4, kinship/sex.tsv, investigations/z_regions.py, investigations/z_regions.tsv, publication/z.png  
Policy 25, 44

<details>
<summary>Earlier decisions · DEC13</summary>

**DEC13** · 2026-12-22 · agent  
Used as Z (sex-linked) and excluded from the primary panel; every bird looks ZZ (Z depth and heterozygosity like the macroautosomes), including SAMEA6505024 recorded male by its museum record, so the label cannot be tested against a female

</details>

## DEC1

**Which paper generated the PRJEB20373 sheet runs?**

Metadata · Settled by an agent · 2026-12-22 · Affects PRJEB20373

P2 (Ottenburghs et al. 2016, A tree of geese), link bioproject_link; P3 gives the data statement for the same 19 genomes

**Rationale**  
BioProject links P2 and P3; P2 first reports sequencing the 19 genomes; Table S2 read counts match the sheet runs at a constant 84.5%

**Evidence**  
P2, P3, D7, BP(PRJEB20373), runs.tsv  
Policy 2

## DEC2

**Which paper generated the PRJEB35788 sheet runs?**

Metadata · Settled by an agent · 2026-12-22 · Affects PRJEB35788

P1 (Ottenburghs et al. 2020, Heredity), link data_availability

**Rationale**  
Data archiving names PRJEB35788; Table S1 names match the BioSample names; Table S2 volumes agree with the sheet

**Evidence**  
P1, D1, BP(PRJEB35788), runs.tsv  
Policy 2
