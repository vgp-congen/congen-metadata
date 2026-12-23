# *Megaptera novaeangliae* · Review decisions

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

**14 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC11](#dec11) | Duplicates | How can relationships be read in this cohort, and are any pairs related or duplicated? | settled |
| [DEC5](#dec5) | Data type | What data type is Salt's sheet run set? | settled |
| [DEC12](#dec12) | Sample type | Which wild passing samples form the default cohort? | settled |
| [DEC3](#dec3) | QC or identity | Does the high F (0.89) of the three modern WGS samples indicate a DNA quality problem? | settled |
| [DEC4](#dec4) | QC or identity | Is the cell-culture DNA of Mno_8087 a long-term cell line? | settled |
| [DEC1](#dec1) | Relatedness | Which sequences form the primary, sex-linked and organellar sets? | settled |
| [DEC2](#dec2) | Other | Are the pipeline genotypes of the 12 historical bone samples usable for ordinary population genomics? | settled |
| [DEC6](#dec6) | Other | What is the origin of the 12 historical bone samples? | settled |
| [DEC7](#dec7) | Other | What is the origin of the Mno_8087 cell-culture donor? | settled |
| [DEC8](#dec8) | Other | What is the origin of the two modern humpbacks with no sampling description? | settled |
| [DEC9](#dec9) | Other | What is the origin of Salt? | settled |
| [DEC10](#dec10) | Other | What provenance can the bone samples carry? | settled |
| [DEC13](#dec13) | Other | Which populations are supported? | settled |
| [DEC14](#dec14) | Other | Is the sheet sample Mno_8087 the humpback Mno00 of P3, and what provenance does it carry? | settled |

## DEC11

**How can relationships be read in this cohort, and are any pairs related or duplicated?**

Duplicates · Settled by an agent · 2026-12-22 · Affects species

No relatives or duplicates supported. Modern pairs are clearly unrelated; historical pairs are compromised by damage-inflated heterozygote counts (KING deflated), but IBS0 excludes duplicates and parent-offspring pairs

**Rationale**  
Whole KING/IBS0 distribution, transversion-only and sensitivity runs; no pair near first-degree; IBS0 0.0016-0.0033 throughout

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/whole/pairs_stats.tsv; calls.md "Kinship calibration"  
Policy 25, 34, 41

## DEC5

**What data type is Salt's sheet run set?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN10585801

non-WGS: Hi-C/Chicago (fails QC)

**Rationale**  
Three of six sheet runs are Chicago proximity-ligation libraries (32.4 of 75.4 Gb); any non-WGS run decides

**Evidence**  
P2:Methods, Table 1; D3; runs.tsv LibraryName  
Policy 11

## DEC12

**Which wild passing samples form the default cohort?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMN07201759; SAMN25565065; SAMN37420686

The three modern WGS whales (SAMN07201759, SAMN25565065, SAMN37420686), all unrelated; no selection.tsv change

**Rationale**  
All other samples fail QC (historical bone damage; Salt non-WGS)

**Evidence**  
unrelated.tsv; [DEC2](#dec2); [DEC5](#dec5); [DEC11](#dec11)  
Policy 14, 41

## DEC3

**Does the high F (0.89) of the three modern WGS samples indicate a DNA quality problem?**

QC or identity · Settled by an agent · 2026-12-22 · Affects SAMN07201759; SAMN25565065; SAMN37420686

Pass, no note: the high F is an artefact of a QC panel dominated by transition sites polymorphic only in the damaged historical samples

**Rationale**  
Transversion F 0.09-0.13; F -0.10 to -0.12 with the modern whales as frequency background; ordinary allele balance and het Ti/Tv

**Evidence**  
kinship/samples_stats.tsv; scratch --background and --drop-private-of runs (calls.md "DNA quality of the modern samples")  
Policy 23, 45

## DEC4

**Is the cell-culture DNA of Mno_8087 a long-term cell line?**

QC or identity · Settled by an agent · 2026-12-22 · Affects SAMN07201759

No: flag: DNA from cultured cells; other_problem none

**Rationale**  
No source calls the culture immortalised or continuous; no genotype sign of culture damage; age alone does not count

**Evidence**  
P3:Methods; R:tissue; kinship/chromosome_stats.tsv; kinship/samples_stats.tsv  
Policy 29

## DEC1

**Which sequences form the primary, sex-linked and organellar sets?**

Relatedness · Settled by an agent · 2026-12-22 · Affects species

Primary autosomal panel of chromosomes 1-21 (CM085695.1-CM085715.1); X (CM085716.1) and Y (CM085717.1) analysed separately; no organellar sequence in the assembly; unplaced scaffolds unassigned

**Rationale**  
Assembly sequence report names the chromosomes; cohort X depth and Y calls behave as expected for an XY system

**Evidence**  
D5; kinship/panel.json; kinship/chromosome_stats.tsv; calls.md "Chromosome panel"  
Policy 25, 44

## DEC2

**Are the pipeline genotypes of the 12 historical bone samples usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN47936822; SAMN47936823; SAMN47936824; SAMN47936825; SAMN47936826; SAMN47936827; SAMN47936828; SAMN47936829; SAMN47936830; SAMN47936831; SAMN47936832; SAMN47936833

Fail by judgement, all 12: pervasive spurious C&gt;T/G&gt;A heterozygotes consistent with post-mortem DNA damage

**Rationale**  
Documented deamination in these libraries (P1 fig. S7) with matching genotype abnormality: transition-only excess heterozygosity on every autosome (het Ti/Tv 14-82 vs 2.4-2.6; C&gt;T:T&gt;C het ratio 9.8-35 vs 1.2; transversion heterozygosity ordinary); read-level check not needed (POLICY 37)

**Evidence**  
P1:Methods, Supplementary Text, fig. S7; kinship/samples_stats.tsv; kinship/substitutions.tsv; kinship/chromosome_stats.tsv; investigations/damage_summary.py; calls.md "DNA quality of the historical bone samples"; independent review (Fable) agreed  
Policy 23, 47, 37

## DEC6

**What is the origin of the 12 historical bone samples?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN47936822; SAMN47936823; SAMN47936824; SAMN47936825; SAMN47936826; SAMN47936827; SAMN47936828; SAMN47936829; SAMN47936830; SAMN47936831; SAMN47936832; SAMN47936833

wild (paper)

**Rationale**  
Skull bones of humpback whales caught in early 20th-century mechanized whaling, landed at Grytviken

**Evidence**  
P1:Results, Table S1, Table S2  
Policy 19

## DEC7

**What is the origin of the Mno_8087 cell-culture donor?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN07201759

wild (paper)

**Rationale**  
P2 identifies it as a North Atlantic humpback whale; the species has no captive or bred population, so no credible alternative remains

**Evidence**  
P2:Results, Methods; P3:Methods, table S1  
Policy 19

## DEC8

**What is the origin of the two modern humpbacks with no sampling description?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN25565065; SAMN37420686

wild (possible), judgement

**Rationale**  
Provider or collection number only (POLICY 54); wild strongly preferred because humpback whales have no captive or bred population, but no source describes these animals; independent review (Fable) agreed; rule gap sent to proposals.md

**Evidence**  
R:biomaterial provider; D1; D6; calls.md "Sample type"  
Policy 19, 54

## DEC9

**What is the origin of Salt?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN10585801

wild (paper), Gulf of Maine

**Rationale**  
Biopsy of a free-ranging, individually identified adult female in the Gulf of Maine

**Evidence**  
P2:Methods  
Policy 19, 9

## DEC10

**What provenance can the bone samples carry?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN47936822; SAMN47936823; SAMN47936824; SAMN47936825; SAMN47936826; SAMN47936827; SAMN47936828; SAMN47936829; SAMN47936830; SAMN47936831; SAMN47936832; SAMN47936833

location Southern Ocean (paper), no coordinates; Grytviken and South Georgia kept in location_notes as the landing and collection site

**Rationale**  
P1 assigns the bones to the historical Southern Ocean population; the whaling station is the landing site, not the catch origin

**Evidence**  
P1:Results, Table S1, Table S2; R:env broad scale  
Policy 9, 49

## DEC13

**Which populations are supported?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN07201759; SAMN10585801; SAMN25565065; SAMN37420686; SAMN47936822; SAMN47936823; SAMN47936824; SAMN47936825; SAMN47936826; SAMN47936827; SAMN47936828; SAMN47936829; SAMN47936830; SAMN47936831; SAMN47936832; SAMN47936833

North Atlantic (SAMN07201759, SAMN10585801) and Southern Ocean (12 historical bones); SAMN25565065 and SAMN37420686 unassigned

**Rationale**  
P1 finds ocean-basin clusters (North Atlantic vs Southern Ocean) on PC1; ocean basin of the two undocumented modern whales unknown

**Evidence**  
P1:Supplementary Text, fig. S4; P2:Results; populations.tsv  
Policy 42

## DEC14

**Is the sheet sample Mno_8087 the humpback Mno00 of P3, and what provenance does it carry?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN07201759

Yes (only humpback in P3 and PRJNA389516; volumes agree within 1.6%); location North Atlantic Ocean (paper, from P2), no coordinates

**Rationale**  
Data statement names PRJNA389516; single humpback in both; P2 calls it a North Atlantic humpback

**Evidence**  
P3:Data and materials availability, table S1; P2:Results; runs.tsv  
Policy 2, 9
