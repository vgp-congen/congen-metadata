# *Hirundo rustica* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

**18 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC3](#dec3) | Data type | What data type are the two sheet runs of bHirRus1, and how do the reviewer calls count? | settled |
| [DEC1](#dec1) | Sample type | What is the sample type of the 147 PRJNA323498 barn swallows (adult blood samples from the Safran lab subspecies and hybrid-zone studies)? | settled |
| [DEC2](#dec2) | Sample type | What is the sample type of the reference individual bHirRus1 and the B10K specimen USNM 626475? | settled |
| [DEC4](#dec4) | Other | Is the B10K sample WGS, WGS: mate pair or mixed? | settled |
| [DEC8](#dec8) | Other | Where do the per-bird localities of the PRJNA323498 birds come from, and is the reuse table of Lombardo et al. 2026 usable? | settled |
| [DEC9](#dec9) | Relatedness | How do kinship statistics calibrate in this cohort, and which samples have shifted rows? | settled |
| [DEC10](#dec10) | Other | Are the genotypes of VN96118 and VN96116, which carry the strongest read-level signs of a second genome, usable for ordinary population genomics? | settled |
| [DEC11](#dec11) | Other | Are the genotypes of the four weaker birds with the same read-level mixture pattern usable? | settled |
| [DEC12](#dec12) | Relatedness | Which pairs are likely first-degree relatives? | settled |
| [DEC13](#dec13) | Relatedness | Which further pairs carry a weaker relationship? | settled |
| [DEC14](#dec14) | Relatedness | Do the high-KING leads among and around the six mixture-affected birds show relatives? | settled |
| [DEC15](#dec15) | Other | Can relationships of the two shallowest birds be assessed? | settled |
| [DEC16](#dec16) | Other | Does the row-wide downward KING shift of 2171-28179 affect its use? | settled |
| [DEC17](#dec17) | Other | Does the default cohort need reviewed changes beyond the derived pruning? | settled |
| [DEC18](#dec18) | Other | Which biological populations can be proposed? | settled |
| [DEC5](#dec5) | Metadata | Which paper generated the 145 PRJNA323498 sheet runs released in September-October 2024? | settled |
| [DEC6](#dec6) | Metadata | Which paper generated the 2021 sheet runs of samples 265 and 1341? | settled |
| [DEC7](#dec7) | Metadata | Which paper generated sheet run SRR25726874? | settled |

## DEC3

**What data type are the two sheet runs of bHirRus1, and how do the reviewer calls count?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN14675488

WGS: 10x (note 10x). SRR25726874 is a second deposit of the same data as SRR22566725. REV2 fail "10x linked reads" names no QC problem; the accepted REV2 f_miss&gt;0.2 proposal is a missingness reason, left uncounted on 10x data: rule pass

**Rationale**  
ENA titles and the paper's methods describe 10x Genomics Chromium linked reads for these runs; identical spots and bases show one dataset deposited twice. Independent review agreed

**Evidence**  
D2:SRX18530000 TITLE; D2:SRX21450952 TITLE; P4:STAR Methods; P4:Key resources table; runs.tsv; reviews.json  
Policy 11, 54

## DEC1

**What is the sample type of the 147 PRJNA323498 barn swallows (adult blood samples from the Safran lab subspecies and hybrid-zone studies)?**

Sample type · Settled by an agent · 2026-12-21 · Affects PRJNA323498

wild; type_basis paper

**Rationale**  
The authors' companion dataset and later Table S1 place each bird at a breeding site, as a museum specimen or as a banded bird in natural populations and hybrid-zone transects; no source suggests captivity and no captive stock of this species is plausible. Independent review agreed

**Evidence**  
D1:analysis/hzar/data.*.csv; D1:analysis/gemma/popmap.all; P3:Table S1; D3; biosamples.tsv; calls.md "Sample type"  
Policy 19, 12

## DEC2

**What is the sample type of the reference individual bHirRus1 and the B10K specimen USNM 626475?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMN14675488; SAMN12253817

wild for both; type_basis paper

**Rationale**  
bHirRus1 is a ringed free-living female caught and recaptured at its breeding farm near Milan; USNM 626475 was collected at Eglin AFB, Florida, in May 2001. Independent review agreed

**Evidence**  
P5:Data description; P4:STAR Methods; P6:Supplementary Table 1; D3:USNM 626475  
Policy 19

## DEC4

**Is the B10K sample WGS, WGS: mate pair or mixed?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN12253817

WGS: 27.9 Gb from a 500-bp insert library and 15.2 Gb from a 2-kb insert (mate-pair type) library; the long-insert library does not dominate

**Rationale**  
POLICY 11: mixed WGS preparations default to WGS unless the special library clearly dominates; 65% of bases are conventional. Independent review agreed

**Evidence**  
D2:SRX6695082, SRX6695307, SRX6695308 DESIGN_DESCRIPTION; runs.tsv bases  
Policy 11

## DEC8

**Where do the per-bird localities of the PRJNA323498 birds come from, and is the reuse table of Lombardo et al. 2026 usable?**

Other · Settled by an agent · 2026-12-21 · Affects PRJNA323498

Use the authors' per-bird site codes and coordinates (D1, basis paper) for 129 birds, museum records (D3, basis record) for four museum birds, country only from P3 Table S1 for six birds, and no provenance for six unlisted birds. Lombardo et al. 2026 Table S5 is not used: its run-to-locality mapping disagrees with the authors' data for 91 of 110 comparable runs

**Rationale**  
D1 country agrees with P3 Table S1 for all 87 overlapping birds; P7 does not (e.g. Russian birds placed in Morocco). ID-series inference (savignii 1602-1611, band 2171-28179) is not carried over to unlisted birds

**Evidence**  
D1:analysis/hzar/data.*.csv; P3:Table S1; D3; P7:Table S5; calls.md "Provenance"  
Policy 9, 12, 52

## DEC9

**How do kinship statistics calibrate in this cohort, and which samples have shifted rows?**

Relatedness · Settled by an agent · 2026-12-21 · Affects species

Within-population filtered KING background is centred at -0.06 to -0.01 (99th percentiles at most 0.024); first-degree pairs stand at 0.24-0.27 with IBS0 at most 0.0027; second- and third-degree ties fall at 0.04-0.14. Shifted rows: six birds with a mixture signal (raised KING, lowered IBS0 against all partners), SAMN43946524 (lowered KING against all), SAMN14675488 (10x data); SAMN43946467 and SAMN43946469 cannot be assessed

**Rationale**  
Filtered KING, IBS0, opposite homozygotes, dp6/dp10 sensitivity and comparison groups in kinship.html and the tables; within-group distributions; independent review agreed

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/comparison_groups.tsv; calls.md "Kinship"  
Policy 25, 34

## DEC10

**Are the genotypes of VN96118 and VN96116, which carry the strongest read-level signs of a second genome, usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN43946393; SAMN43946391

Fail by judgement: widespread allele-balance distortion with excess heterozygous calls (mixed DNA); for SAMN43946393 also excess heterozygosity on the hemizygous Z

**Rationale**  
Strongest of six birds on every mixture measure (ab_shift 0.14 and 0.11, c_hom 10x the median, het_ratio 1.14 and 1.10, filtered F 0.08-0.12 below the group); genome-wide, not regional; female Z test (SAMN43946393, z about 18) and male W excess (SAMN43946391) corroborate; no damage or depth explanation. Independent review agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/chromosome_stats.tsv; calls.md "DNA quality"  
Policy 23, 47

## DEC11

**Are the genotypes of the four weaker birds with the same read-level mixture pattern usable?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN43946409; SAMN43946445; SAMN43946390; SAMN43946395

Pass with concern: keep the QC pass, leave out of the default cohort, check a read-level contamination estimate (e.g. VerifyBamID2) before use

**Rationale**  
Same pattern as [DEC10](#dec10) but weaker (ab_shift 0.045-0.086, het_ratio 1.05-1.09); female Z excess in SAMN43946409 and SAMN43946390 corroborates; a contamination estimate could settle usability. Independent review agreed (SAMN43946409 and SAMN43946445 leaning fail)

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/chromosome_stats.tsv; calls.md "DNA quality"  
Policy 23, 47

## DEC12

**Which pairs are likely first-degree relatives?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN43946412; SAMN43946413; SAMN43946517; SAMN43946520; SAMN43946521; SAMN43946478; SAMN43946480

Close relative, separate: SAMN43946412-SAMN43946413 (full siblings), SAMN43946478-SAMN43946480 (parent-offspring) and a trio in which SAMN43946520 is the son of SAMN43946517 and SAMN43946521

**Rationale**  
KING 0.24-0.27 with IBS0 at most 0.0027, stable at dp6 and dp10; SAMN43946517-SAMN43946521 unrelated; far above the background. Independent review agreed

**Evidence**  
kinship/pairs_stats.tsv; kinship.html; D3; calls.md "Kinship"  
Policy 41, 25

## DEC13

**Which further pairs carry a weaker relationship?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN43946424; SAMN43946436; SAMN43946416; SAMN43946420; SAMN43946399; SAMN43946403; SAMN18196739; SAMN43946414; SAMN43946379; SAMN43946385

More distant relative, record (no cost to the default cohort)

**Rationale**  
KING 0.04-0.14, above within-group 99th percentiles, IBS0 well above first-degree pairs. Independent review agreed; it also placed SAMN43946434-SAMN43946448 in the background (transversion KING 0.014)

**Evidence**  
kinship/pairs_stats.tsv; calls.md "Kinship"  
Policy 41

## DEC14

**Do the high-KING leads among and around the six mixture-affected birds show relatives?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN43946393; SAMN43946391; SAMN43946409; SAMN43946445; SAMN43946390; SAMN43946395

No: they are technical; SAMN43946391-SAMN43946393 is recorded as uncertain (leans technical), all others as unrelated or distant

**Rationale**  
Each of the six has raised KING and lowered IBS0 against nearly every partner; pairs of two affected birds add their excesses (e.g. SAMN43946391-SAMN43946409 across subspecies at 0.062)

**Evidence**  
kinship/pairs_stats.tsv; kinship/samples_stats.tsv; calls.md "Kinship"  
Policy 23, 25

## DEC15

**Can relationships of the two shallowest birds be assessed?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN43946467; SAMN43946469

No: flag: insufficient kinship information (both fail QC on depth)

**Rationale**  
SAMN43946467 has no filtered genotypes and no scorable partner; SAMN43946469 has about 800 joint sites per partner with KING below -1 against all

**Evidence**  
kinship/samples_stats.tsv; kinship/pairs_stats.tsv  
Policy 14, 25

## DEC16

**Does the row-wide downward KING shift of 2171-28179 affect its use?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN43946524

Pass with a DNA quality note; no concern

**Rationale**  
Median KING -0.069 against -0.034 in its group with a slight heterozygote deficit (het_ratio 0.95) at 8.6x; allele balance and other-allele reads ordinary; consistent with heterozygote dropout or drift, not distortion; no close relative could be hidden in its row

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv  
Policy 23

## DEC17

**Does the default cohort need reviewed changes beyond the derived pruning?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN43946412; SAMN43946413; SAMN43946478; SAMN43946480; SAMN43946517; SAMN43946520; SAMN43946521

No selection.tsv changes: no bird has filtered F at or above 0.90, no extended family is over-sampled (one trio, two pairs and five weaker ties among 139 candidates), every population keeps its birds; derive keeps 136 of 139 candidates

**Rationale**  
Families checked across sites; dropped birds are SAMN43946412, SAMN43946478 and SAMN43946520 (both trio parents kept)

**Evidence**  
unrelated.tsv; pairs.tsv; calls.md "Default cohort"  
Policy 41, 14

## DEC18

**Which biological populations can be proposed?**

Other · Settled by an agent · 2026-12-21 · Affects species

Six subspecies groups (rustica, tytleri, gutturalis, erythrogaster, savignii, transitiva) and three hybrid-zone groups (rustica x tytleri, rustica x gutturalis, tytleri x gutturalis)

**Rationale**  
Subspecies are published distinct genomic clusters with low FST; the report PCA separates them weakly; hybrid-zone birds are the sampled admixed transects of the source studies

**Evidence**  
populations.tsv; pca/pca.tsv; P3; P4:Table S12; D1  
Policy 42

## DEC5

**Which paper generated the 145 PRJNA323498 sheet runs released in September-October 2024?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMN43946367; SAMN43946368; SAMN43946369; SAMN43946370; SAMN43946371; SAMN43946372; SAMN43946373; SAMN43946374; SAMN43946375; SAMN43946376; SAMN43946377; SAMN43946378; SAMN43946379; SAMN43946380; SAMN43946381; SAMN43946382; SAMN43946383; SAMN43946384; SAMN43946385; SAMN43946386; SAMN43946387; SAMN43946388; SAMN43946389; SAMN43946390; SAMN43946391; SAMN43946392; SAMN43946393; SAMN43946394; SAMN43946395; SAMN43946396; SAMN43946397; SAMN43946398; SAMN43946399; SAMN43946400; SAMN43946401; SAMN43946402; SAMN43946403; SAMN43946404; SAMN43946405; SAMN43946406; SAMN43946407; SAMN43946408; SAMN43946409; SAMN43946410; SAMN43946411; SAMN43946412; SAMN43946413; SAMN43946414; SAMN43946415; SAMN43946416; SAMN43946417; SAMN43946418; SAMN43946420; SAMN43946421; SAMN43946422; SAMN43946423; SAMN43946424; SAMN43946425; SAMN43946426; SAMN43946427; SAMN43946428; SAMN43946429; SAMN43946430; SAMN43946431; SAMN43946432; SAMN43946433; SAMN43946434; SAMN43946435; SAMN43946436; SAMN43946437; SAMN43946438; SAMN43946439; SAMN43946440; SAMN43946441; SAMN43946443; SAMN43946444; SAMN43946445; SAMN43946446; SAMN43946447; SAMN43946448; SAMN43946449; SAMN43946450; SAMN43946451; SAMN43946452; SAMN43946453; SAMN43946454; SAMN43946455; SAMN43946456; SAMN43946457; SAMN43946458; SAMN43946459; SAMN43946460; SAMN43946461; SAMN43946462; SAMN43946463; SAMN43946464; SAMN43946465; SAMN43946466; SAMN43946467; SAMN43946468; SAMN43946469; SAMN43946470; SAMN43946471; SAMN43946472; SAMN43946473; SAMN43946475; SAMN43946476; SAMN43946477; SAMN43946478; SAMN43946479; SAMN43946480; SAMN43946481; SAMN43946483; SAMN43946484; SAMN43946486; SAMN43946487; SAMN43946488; SAMN43946489; SAMN43946490; SAMN43946492; SAMN43946493; SAMN43946494; SAMN43946495; SAMN43946496; SAMN43946497; SAMN43946501; SAMN43946502; SAMN43946505; SAMN43946506; SAMN43946507; SAMN43946517; SAMN43946519; SAMN43946520; SAMN43946521; SAMN43946523; SAMN43946524; SAMN43946527; SAMN43946528; SAMN43946529; SAMN43946530; SAMN43946531; SAMN43946532; SAMN43946533; SAMN43946534; SAMN43946541

P1 (Schield et al. 2024 Science), link sample_match; P1 not obtained

**Rationale**  
Authors' companion repository to P1 names PRJNA323498 and lists all 145 birds; P3 Table S1 attributes the pure-population birds to Schield et al. 2024; release two months before P1. Three birds listed as "Schield et al. 2021" in P3 stay on this row (released in 2024)

**Evidence**  
D1:README; D1:analysis files; P3:Table S1; P4:Table S12; D2:filereport_PRJNA323498.tsv; calls.md "Sources"  
Policy 2, 12

## DEC6

**Which paper generated the 2021 sheet runs of samples 265 and 1341?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMN18196739; SAMN18196781

P2 (Schield et al. 2021 Molecular Ecology), link sample_match; P2 not obtained

**Rationale**  
Released 2021-04-02 with the 144-run 2021 batch; Secomandi et al. Table S12 lists the 2021 PRJNA323498 WGS dataset, with Russian and Mongolian hybrid-zone groups, as Schield et al. 2021; Lombardo's "Smith 2018" label contradicts the release date

**Evidence**  
D2:filereport_PRJNA323498.tsv; P4:Table S12; P7:Table S5; calls.md "Sources"  
Policy 2

## DEC7

**Which paper generated sheet run SRR25726874?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMN14675488

P4 (Secomandi et al. 2023), link sample_match

**Rationale**  
Same BioSample, library, spot and base count as SRR22566725, which P4 lists as its own 10x data; a later deposit of the same data

**Evidence**  
P4:Key resources table; runs.tsv; D2; D5  
Policy 2
