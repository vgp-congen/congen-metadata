# *Grus americana* · Review decisions

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

**19 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC10](#dec10) | Data type | What is the library type and DNA quality of the reference bird bGruAme1? | settled |
| [DEC1](#dec1) | Sample type | What is the sample type of the 19 birds P1 lists as Wild? | settled |
| [DEC2](#dec2) | Sample type | Are birds hatched in captivity from eggs collected in Wood Buffalo National Park wild or captive? | settled |
| [DEC3](#dec3) | Sample type | Is bGruAme2, recorded as collected as an egg in WBNP, wild? | settled |
| [DEC4](#dec4) | Sample type | Are the four 2019 birds whose parents lived at Necedah NWR (Eastern Migratory Population) wild or captive? | settled |
| [DEC5](#dec5) | Sample type | What is the sample type of captive-bred ICF birds (P1 Early_captive and Late_captive with captive parents) and of the reference bird? | settled |
| [DEC7](#dec7) | Sample type | What is the sample type and provenance of the 16 museum toe pads? | settled |
| [DEC14](#dec14) | Sample type | Are the wild birds EB16_S89 and EB18_S91 first-degree relatives? | settled |
| [DEC16](#dec16) | Sample type | What provenance do captive-bred ICF birds take? | settled |
| [DEC17](#dec17) | Sample type | BioSample country USA or paper locality WBNP, Canada for the four 2010 breeding-ground birds? | settled |
| [DEC8](#dec8) | QC or identity | Are the QC-VCF genotypes of the 16 museum toe pads usable for ordinary population genomics? | settled |
| [DEC6](#dec6) | Other | What is the origin of the B10K Florida bird? | settled |
| [DEC9](#dec9) | Other | Is EB31_S103 usable given its allele-depth anomalies? | settled |
| [DEC11](#dec11) | Relatedness | How are kinship statistics calibrated for whooping cranes in this cohort? | settled |
| [DEC12](#dec12) | Relatedness | Are EB13_S86 and EB7_S118 the same bird, and which record is kept? | settled |
| [DEC13](#dec13) | Relatedness | Is EB28_S100 the VGP trio father bGruAme3, and which record is kept? | settled |
| [DEC15](#dec15) | Relatedness | Are the founders EB30_S102 and EB31_S103 first-degree relatives? | settled |
| [DEC19](#dec19) | Other | Which populations are defensible? | settled |
| [DEC18](#dec18) | Metadata | Which paper generated the VGP trio reads? | settled |

## DEC10

**What is the library type and DNA quality of the reference bird bGruAme1?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN32775697

WGS: 10x (paper and ENA title); pass with notes: high missingness and more heterozygotes than its parents and sibling, without excess Mendelian-impossible heterozygotes

**Rationale**  
10x exception removes the accepted f_miss proposal from criterion 3; trio Mendelian check against a full-sibling control shows no spurious-het excess

**Evidence**  
D1:SRX21452201 TITLE; P1:Table S1; investigations/trio_mendel.py; calls.md "DNA quality: bGruAme1"  
Policy 11, 23, 38

## DEC1

**What is the sample type of the 19 birds P1 lists as Wild?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMEA116096693; SAMEA116096694; SAMEA116096695; SAMEA116096696; SAMEA116096697; SAMEA116096698; SAMEA116096699; SAMEA116096700; SAMEA116096701; SAMEA116096702; SAMEA116096703; SAMEA116096704; SAMEA116096705; SAMEA116096712; SAMEA116096722; SAMEA116096726; SAMEA116096727; SAMEA116096728; SAMEA116096729

wild, type_basis paper

**Rationale**  
Banded free-living birds of the Aransas–Wood Buffalo population, sampled at Aransas NWR or WBNP; the population has had no captive supplementation. Independent review agreed (high)

**Evidence**  
P1:Methods 2.2.1; P1:Table S2; biosamples.tsv; calls.md "Sample type"  
Policy 19

## DEC2

**Are birds hatched in captivity from eggs collected in Wood Buffalo National Park wild or captive?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMEA116096707; SAMEA116096710; SAMEA116096713; SAMEA116096714; SAMEA116096715; SAMEA116096718; SAMN32775745

wild, type_basis paper (founders) or record (bGruAme3): eggs collected in the wild (SPEC 6.1); note that they were hatched and held at ICF

**Rationale**  
P1 defines Founders_wildborn as birds of wild origin hatched from eggs collected from the AWBP; BioSample of bGruAme3 says collected as an egg in WBNP and it is genetically EB28 (a P1 founder). Independent review agreed (high)

**Evidence**  
P1:Methods 2.2.1; P1:Table S2; biosamples.tsv SAMN32775745; kinship/pairs_stats.tsv; calls.md "Sample type"  
Policy 19, 30

## DEC3

**Is bGruAme2, recorded as collected as an egg in WBNP, wild?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMN32775744

wild (possible), type_basis judgement: the record states a wild-collected egg, but P1 classes her genetically identified offspring SAMEA116096725 as Late_captive (three or more captive generations), which fits a captive-bred mother

**Rationale**  
Record favours wild; P1 category of her offspring is a credible competing account. Independent review: wild at moderate confidence, noting the same tension

**Evidence**  
biosamples.tsv SAMN32775744; P1:Table S2 EB42_S113; kinship/pairs_stats.tsv; calls.md "Sample type"  
Policy 19, 30

## DEC4

**Are the four 2019 birds whose parents lived at Necedah NWR (Eastern Migratory Population) wild or captive?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMEA116096720; SAMEA116096721; SAMEA116096723; SAMEA116096724

wild (possible), type_basis judgement, with notes reintroduced population (Eastern Migratory Population, Wisconsin) and captive-bred parents (reintroduced population); place Necedah NWR by judgement

**Rationale**  
Parents were free-living reintroduced birds at Necedah; EMP eggs were collected there for captive rearing in 2014–2024 (P3), so the eggs were most likely laid in the wild; P1 nevertheless calls them captive-born Late_captive and no source documents these eggs individually. Independent review: wild (moderate); (possible) if P1 wording is a competing account

**Evidence**  
P1:Table S2; P1:Methods 2.2.1; P3:Methods; calls.md "Sample type"  
Policy 19, 20, 30

## DEC5

**What is the sample type of captive-bred ICF birds (P1 Early_captive and Late_captive with captive parents) and of the reference bird?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMEA116096706; SAMEA116096708; SAMEA116096709; SAMEA116096711; SAMEA116096716; SAMEA116096717; SAMEA116096719; SAMEA116096725; SAMN32775697

captive, type_basis paper (P1 birds) or record (bGruAme1), note captive breeding programme

**Rationale**  
P1 categories and records state captive birth at ICF/PWRC

**Evidence**  
P1:Methods 2.2.1; P1:Table S2; biosamples.tsv SAMN32775697  
Policy 19, 49

## DEC7

**What is the sample type and provenance of the 16 museum toe pads?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMEA116096730; SAMEA116096731; SAMEA116096732; SAMEA116096733; SAMEA116096734; SAMEA116096735; SAMEA116096736; SAMEA116096737; SAMEA116096738; SAMEA116096739; SAMEA116096740; SAMEA116096741; SAMEA116096742; SAMEA116096743; SAMEA116096744; SAMEA116096745

wild, type_basis paper; place and coordinates from P1 Table S2 (basis paper)

**Rationale**  
P1: 1867–1893 KU and MCZ specimens representing the pre-bottleneck population; records say Museum specimen; Wild

**Evidence**  
P1:Methods 2.2.2; P1:Table S2; biosamples.tsv  
Policy 19, 9, 52

## DEC14

**Are the wild birds EB16_S89 and EB18_S91 first-degree relatives?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMEA116096698; SAMEA116096700

close relative (likely full siblings), moderate confidence, cohort_effect separate

**Rationale**  
KING 0.242, k0 0.27, 76 opposite homozygotes: matches the inferred full-sibling pair and not parent–offspring; stable across settings. Independent review agreed

**Evidence**  
kinship/pairs_stats.tsv; calls.md "Relatives"  
Policy 41

## DEC16

**What provenance do captive-bred ICF birds take?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMEA116096706; SAMEA116096708; SAMEA116096709; SAMEA116096711; SAMEA116096716; SAMEA116096717; SAMEA116096719; SAMEA116096725

Founders' wild origin: Canada: Northwest Territories, Wood Buffalo National Park (no coordinates), with a location note; basis paper

**Rationale**  
P1: the captive breeding population was founded by birds hatched from AWBP eggs collected at WBNP; SPEC 6.5 founders' origin rule

**Evidence**  
P1:Methods 2.2.1; P1:Table S2  
Policy 9

## DEC17

**BioSample country USA or paper locality WBNP, Canada for the four 2010 breeding-ground birds?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMEA116096701; SAMEA116096703; SAMEA116096704; SAMEA116096705

Use the paper locality (Wood Buffalo National Park, named basin); record the conflict in attention and location_notes

**Rationale**  
P1 Table S2 gives Locality WBNP, NWT Canada and a named basin for each; the BioSample country is a single submission-wide value

**Evidence**  
P1:Table S2; biosamples.tsv  
Policy 9

## DEC8

**Are the QC-VCF genotypes of the 16 museum toe pads usable for ordinary population genomics?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMEA116096730; SAMEA116096731; SAMEA116096732; SAMEA116096733; SAMEA116096734; SAMEA116096735; SAMEA116096736; SAMEA116096737; SAMEA116096738; SAMEA116096739; SAMEA116096740; SAMEA116096741; SAMEA116096742; SAMEA116096743; SAMEA116096744; SAMEA116096745

fail by judgement: pervasive spurious transition heterozygotes consistent with DNA damage

**Rationale**  
Het Ti/Tv 9–34 vs 2.5–3.1 in modern birds, 84–89% of skewed hets C&gt;T/G&gt;A, 36–45% of hets below 20% ALT, excess on every autosome and absent at transversions; P1 reports deamination and used damage-aware calls. Independent review agreed (fail, all 16)

**Evidence**  
kinship/samples_stats.tsv; kinship/substitutions.tsv; kinship/chromosome_stats.tsv; P1:Methods 2.2.2; P1:Methods 2.4; P1:Methods 2.8; calls.md "DNA quality: museum specimens"  
Policy 23, 5

## DEC6

**What is the origin of the B10K Florida bird?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN12253918

captive, type_basis record, notes captive breeding programme and released in Florida; location empty

**Rationale**  
Voucher chain BioSample → P2 table → UF 43054, whose record says released in Polk Co. with a USFWS band; a released whooping crane of the Florida reintroduction was captive-reared. Independent review: captive (moderate)

**Evidence**  
biosamples.tsv; P2:Supplementary Table 1; D2:UF 43054; calls.md "Sample type"  
Policy 19, 12

## DEC9

**Is EB31_S103 usable given its allele-depth anomalies?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA116096714

pass with concern: flag: DNA quality concern (allele depths suggest a small share of reads from another whooping crane). Check a read-based contamination estimate on the BAM before use

**Rationale**  
Other-allele reads at homozygous calls rise with cohort frequency (slope 0.021 vs at most 0.0025), on every chromosome group; high-ALT het tail, highest median KING and lowest IBS0; het rate and F ordinary, so distortion is not shown to be material. Independent review agreed (pass with concern)

**Evidence**  
kinship/hom_bins.tsv; kinship/samples_stats.tsv; investigations/hom_other_reads.py; calls.md "DNA quality: EB31_S103"  
Policy 23, 37

## DEC11

**How are kinship statistics calibrated for whooping cranes in this cohort?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMEA116096698; SAMEA116096700; SAMEA116096713; SAMEA116096714

Parent–offspring: filtered KING 0.21–0.27 with 0–4 opposite homozygotes (recorded trio and inferred captive families); full siblings about 0.24 with k0 about 0.26; a known non-first-degree pair reaches 0.185 with k0 0.20; modern background median -0.006, 95th percentile about 0.07–0.10. Museum specimens cannot be assessed (damage). Results are unchanged without the sites polymorphic only because of the museum birds

**Rationale**  
Recorded trio, pedigree-consistent captive families, records excluding first degree for SAMEA116096711/SAMEA116096721; sensitivity run

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/known_pairs.tsv; calls.md "Kinship calibration"  
Policy 25, 34, 41, 45

## DEC12

**Are EB13_S86 and EB7_S118 the same bird, and which record is kept?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMEA116096695; SAMEA116096727

same genome, records compatible (bands 7C and 8F and sampling dates differ, no documented link); keep SAMEA116096695 (higher depth); SAMEA116096727 fails as duplicate

**Rationale**  
KING 0.498, 0 opposite of 51,386, disc 0.004; type, population and locality agree (POLICY 51). Independent review agreed (high)

**Evidence**  
kinship/pairs_stats.tsv; P1:Table S2; calls.md "Identity"  
Policy 13, 22, 51, 34

## DEC13

**Is EB28_S100 the VGP trio father bGruAme3, and which record is kept?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMEA116096710; SAMN32775745

same genome, records compatible (birth year 1985 and sampling date 2019-12-03 agree; no shared identifier); keep SAMN32775745 (higher depth); SAMEA116096710 fails as duplicate

**Rationale**  
KING 0.497, 0 opposite of 50,816; same parent–offspring tie to bGruAme1. Independent review agreed (high)

**Evidence**  
kinship/pairs_stats.tsv; P1:Table S2; biosamples.tsv SAMN32775745; calls.md "Identity"  
Policy 13, 22, 51, 34

## DEC15

**Are the founders EB30_S102 and EB31_S103 first-degree relatives?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMEA116096713; SAMEA116096714; SAMEA116096710; SAMN32775745

uncertain, leaning second-degree; cohort_effect record (also for SAMEA116096714 with SAMEA116096710 and SAMN32775745)

**Rationale**  
KING 0.18 below the full-sibling level and level with a known non-first-degree pair; SAMEA116096714 kinship row inflated ([DEC9](#dec9)); eggs collected 20 years apart. Independent review: more distant relative or uncertain leaning weaker

**Evidence**  
kinship/pairs_stats.tsv; P1:Table S2; calls.md "Relatives"  
Policy 41

## DEC19

**Which populations are defensible?**

Other · Settled by an agent · 2026-12-21 · Affects species

Two: modern (all post-bottleneck birds, AWBP-derived wild, captive and reintroduced) and historical (1867–1893 museum specimens)

**Rationale**  
All modern birds descend from the AWBP remnant (P1); the historical birds represent the pre-bottleneck population (P1); no structure within the modern set beyond families in our PCA

**Evidence**  
P1:Introduction; P1:Methods 2.2.2; pca/pca.tsv; calls.md "Populations"  
Policy 42

## DEC18

**Which paper generated the VGP trio reads?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMN32775697; SAMN32775744; SAMN32775745

P1 (Fontsere et al. 2025), link sample_match

**Rationale**  
P1 describes generating the trio reference genome (10x for the child, Illumina for each parent) from the same ICF birds and gives the assembly accession built from SAMN32775697; its data statement names only PRJEB80530

**Evidence**  
P1:Methods 2.1; P1:Table S1; bioprojects.tsv; calls.md "Source papers"  
Policy 2
