# *Micropterus salmoides* · Review decisions

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

**19 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC8](#dec8) | Duplicates | Are the 24 sheet pairs with identical runs the same fish, and which record is kept? | settled |
| [DEC7](#dec7) | Data type | Is the Female pool sample a pool, and what is its type? | settled |
| [DEC19](#dec19) | Data type | Can a source paper be assigned to the pool and to the 2023 larvae? | settled |
| [DEC3](#dec3) | Sample type | What is the sample type of the JDF, YL, TL and TWL fish (PRJNA856472 and their PRJNA1012887 copies)? | settled |
| [DEC4](#dec4) | Sample type | Are the WL fish, which P1 calls a "wild population introduced from the US", wild? | settled |
| [DEC5](#dec5) | Sample type | What is the sample type of the ZL1f4, AL, PL and NB (Youlu No.3) fish? | settled |
| [DEC6](#dec6) | Sample type | What is the sample type of the three LM fish and the 17 LM-D larvae of PRJNA748185? | settled |
| [DEC16](#dec16) | Sample type | Which fish form the default wild cohort? | settled |
| [DEC1](#dec1) | QC or identity | Which chromosomes form the primary panel for kinship, DNA quality and PCA? | settled |
| [DEC12](#dec12) | QC or identity | Are JDF_3, LM-D6, LM-D11 and WL_29, with filtered F well above their groups, a quality problem? | settled |
| [DEC2](#dec2) | Relatedness | How do filtered KING and IBS0 separate identity, first-degree and weaker ties in this cohort? | settled |
| [DEC9](#dec9) | Other | Is M22 (SAMN37286745, YL_12) usable for ordinary population genomics? | settled |
| [DEC10](#dec10) | Other | Are the fish with the next strongest allele-balance distortion usable? | settled |
| [DEC11](#dec11) | Other | Do fish with moderately raised allele-balance and homozygote other-allele signals need a concern? | settled |
| [DEC13](#dec13) | Other | Do the draft low-F prompts (WL, AL, PL, some YL and TL fish) indicate a problem? | settled |
| [DEC14](#dec14) | Relatedness | Which pairs are close relatives and how do weaker ties count? | settled |
| [DEC15](#dec15) | Relatedness | Are M22 and M24 first-degree relatives? | settled |
| [DEC17](#dec17) | Other | What populations do the samples form? | settled |
| [DEC18](#dec18) | Metadata | Which papers generated PRJNA856472 and PRJNA1086802, which give no accession? | settled |

## DEC8

**Are the 24 sheet pairs with identical runs the same fish, and which record is kept?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN29572937; SAMN29572942; SAMN29572949; SAMN29572954; SAMN29572957; SAMN29572960; SAMN29572968; SAMN29572972; SAMN29572974; SAMN29572975; SAMN29572982; SAMN29572984; SAMN29572986; SAMN29572988; SAMN29572989; SAMN29572994; SAMN29572995; SAMN29573001; SAMN29573003; SAMN29573005; SAMN29573015; SAMN29573035; SAMN29573036; SAMN29573042; SAMN37286727; SAMN37286733; SAMN37286735; SAMN37286740; SAMN37286750; SAMN37286756; SAMN37286757; SAMN37286763; SAMN37286764; SAMN37286766; SAMN37286768; SAMN37286773; SAMN37286785; SAMN37286786; SAMN37286788; SAMN37286796; SAMN37286800; SAMN37286803; SAMN37286805; SAMN37286806; SAMN37286807; SAMN37286810; SAMN37286811; SAMN37286822

Same fish (same sequencing run deposited twice), records compatible; keep the PRJNA1012887 record in each pair (identical depth, F_MISS equal up to noise, more complete record: sex and collection date); the PRJNA856472 copy fails as a duplicate

**Rationale**  
Identical read and base counts in ENA; KING 0.5, 0 opposite homozygotes, discordance 0; P2 resequenced the P1 populations; label difference explained by the second deposit. Independent reviewer agreed

**Evidence**  
D1; D2; P2; kinship/known_pairs.tsv; pairs.tsv  
Policy 13, 22, 34, 51

## DEC7

**Is the Female pool sample a pool, and what is its type?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN23555494

pool_seq yes (fails QC as pool-seq); type bred line (possible): fish of a university fish station, source paper not obtained

**Rationale**  
Record name Female pool, BioProject "Male DNA pools and female DNA pools were sequenced", candidate paper abstract

**Evidence**  
D6; D8; [BP(PRJNA785747)]  
Policy 31, 19

## DEC19

**Can a source paper be assigned to the pool and to the 2023 larvae?**

Data type · Settled by an agent · 2026-12-21 · Affects PRJNA785747; SAMN39584286; SAMN39584287; SAMN39584288; SAMN39584289; SAMN39584290; SAMN39584293; SAMN39584295; SAMN39584297; SAMN39584301; SAMN39584302; SAMN39584303; SAMN39584304; SAMN39584306; SAMN39584307; SAMN39584314; SAMN39584315; SAMN39584321

No: none found. The pool's leading candidate P8 was not obtained (listed for a person); no paper found for the larvae

**Rationale**  
Only an abstract matches the pool design; nothing matches the larvae

**Evidence**  
P8; D8; D11; bioprojects.tsv  
Policy 2, 12

## DEC3

**What is the sample type of the JDF, YL, TL and TWL fish (PRJNA856472 and their PRJNA1012887 copies)?**

Sample type · Settled by an agent · 2026-12-21 · Affects Jiadefeng (JDF) breeding line; Youlu (YL) breeding line; Common breeding line (TL); Taiwan breeding line (TWL)

bred line

**Rationale**  
P1 calls them breeding and farmed populations supplied by aquaculture companies; P2 says they were cultured at two aquaculture companies

**Evidence**  
P1; P2; D1; D2  
Policy 19

## DEC4

**Are the WL fish, which P1 calls a "wild population introduced from the US", wild?**

Sample type · Settled by an agent · 2026-12-21 · Affects US-introduced stock (WL), Anhui Zhanglin

bred line: unselected introduced stock held by a fishery company; the 12-month-old fish were born at the farm after founders were imported in 2016

**Rationale**  
P1: obtained from Anhui Zhanglin Fishery Co.; P6: founders introduced 2016; record age 12 months; P4 describes the same company's stock as a cultured, naturally reproducing line; "wild" in an aquaculture study means unselected stock. Independent reviewer agreed (bred line, paper)

**Evidence**  
P1; P4; P6; samples.tsv age; calls.md Sample type  
Policy 7, 19, 49

## DEC5

**What is the sample type of the ZL1f4, AL, PL and NB (Youlu No.3) fish?**

Sample type · Settled by an agent · 2026-12-21 · Affects Zhejiang Black Bass No.1 F4 (ZL1f4); Anhui cultured line (AL); Panzhihua cultured line (PL); Youlu No.3 variety (NB)

bred line for all four: ZL1f4 is a selected F4 line, AL and PL are cultured naturally reproducing lines at a fisheries station (record breed "wild" means unselected), NB is the selected variety Youlu No.3

**Rationale**  
P4 and P5 sampling descriptions; P4 matched to PRJNA1086802 by codes, counts, platform, institute, grant and age

**Evidence**  
P4; P5; D4; D5; D10  
Policy 7, 19

## DEC6

**What is the sample type of the three LM fish and the 17 LM-D larvae of PRJNA748185?**

Sample type · Settled by an agent · 2026-12-21 · Affects Dongjing Biotechnology farmed fish (GWAS batch 1); Taiwan-strain larvae, Zhangzhou

bred line (possible) for both: LM fish are a company stock sampled for a growth-breeding GWAS; LM-D larvae are recorded as the cultured Taiwan strain; neither source states how the fish were obtained

**Rationale**  
Farmed origin favoured; wild-caught or wild-spawned feral fish not excluded by the sources

**Evidence**  
P3; D3; D11; [R(SAMN39584286):strain]  
Policy 19, 49

## DEC16

**Which fish form the default wild cohort?**

Sample type · Settled by an agent · 2026-12-21 · Affects species

None: no sample is wild or possibly wild; all 150 are bred lines or possibly bred lines of Chinese aquaculture ([DEC3](#dec3)-[DEC7](#dec7)). unrelated.tsv is empty by design

**Rationale**  
Every sheet sample comes from cultured stocks of an introduced species in China

**Evidence**  
[DEC3](#dec3); [DEC4](#dec4); [DEC5](#dec5); [DEC6](#dec6); [DEC7](#dec7); unrelated.tsv  
Policy 14, 41

## DEC1

**Which chromosomes form the primary panel for kinship, DNA quality and PCA?**

QC or identity · Settled by an agent · 2026-12-21 · Affects species

Primary panel = chromosomes 1-6 and 8-23 (CM033760.1-CM033765.1, CM033767.1-CM033782.1), autosomal mode; chromosome 7 (CM033766.1), carrying the XY sex-differentiated region at about 2-5 Mb, is sex-linked; unplaced scaffolds unassigned

**Rationale**  
Literature gives XX/XY with a small sex region on "chromosome 7" or Chr10 depending on assembly; in this assembly only CM033766.1 shows SNPs heterozygous in recorded males and homozygous in recorded females (9 sites at 2-5 Mb; 0-1 on other chromosomes)

**Evidence**  
P2; P9; D7; D8; D9; investigations/sex_region_check.py; kinship/sex.tsv; kinship/chromosome_stats.tsv; kinship/filters.md  
Policy 25, 44, 50

## DEC12

**Are JDF_3, LM-D6, LM-D11 and WL_29, with filtered F well above their groups, a quality problem?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMN29572939; SAMN39584288; SAMN39584293; SAMN29573085

No: pass with a DNA quality note (long homozygous tracts consistent with inbreeding) for SAMN29572939, SAMN39584288, SAMN39584293, SAMN29573085

**Rationale**  
Deficit concentrated on some chromosomes (het rate 0.15-0.5 of peers there, near 1 elsewhere), stable across depth settings, ordinary allele balance and depth; independent reviewer agreed

**Evidence**  
kinship/chromosome_stats.tsv; kinship/samples_stats.tsv; calls.md DNA quality  
Policy 23, 39

## DEC2

**How do filtered KING and IBS0 separate identity, first-degree and weaker ties in this cohort?**

Relatedness · Settled by an agent · 2026-12-21 · Affects species

Identical genomes: KING 0.5000, 0 opposite homozygotes (24 pairs, all the same runs deposited twice). First-degree level: KING 0.21-0.28 with IBS0 0.005-0.019 (8 pairs: a WL family of four, LM-D13/LM-D15, PL-7/PL-10, and M22/M24 left uncertain). Within-line background: KING mostly below 0.08, with many second-degree-like ties at 0.08-0.16 in the P1 farmed lines. Between lines KING is negative (population structure). Rows shifted as a whole: M22 (raised, mixture, [DEC9](#dec9)); JDF_3, LM-D6, LM-D11, WL_29 (lowered, long homozygous tracts, [DEC12](#dec12)); WL fish (lowered against the farmed majority, structure)

**Rationale**  
Primary-panel filtered statistics with depth checks; all fish at 7-11x depth; the duplicate copies show the identity end; documented links only for the duplicates

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/whole/; calls.md Kinship  
Policy 25, 34, 41

## DEC9

**Is M22 (SAMN37286745, YL_12) usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN37286745

Fail by judgement: widespread allele-balance distortion consistent with DNA from a second fish

**Rationale**  
Cohort maxima for partner-specific allele-balance shift (0.199 toward SAMN37286747, gap 0.074), high allele-balance tail, other-allele reads at homozygotes rising with frequency; spread over 19 of 22 autosomes; KING raised with most partners. Depth, library and batch ordinary; first-degree pairs shift only 0.04-0.11. Independent reviewer: fail (about 60%), else pass with concern

**Evidence**  
kinship/samples_stats.tsv; kinship/pairs_stats.tsv; kinship/chromosome_stats.tsv; kinship/hom_bins.tsv; calls.md DNA quality  
Policy 23, 47

## DEC10

**Are the fish with the next strongest allele-balance distortion usable?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN37286823; SAMN37286819; SAMN37286788; SAMN29572954; SAMN29572967

Pass with concern: SAMN37286823 (F38), SAMN37286819 (F34), SAMN37286788 (F3) and its identical copy SAMN29572954 (JDF_18), SAMN29572967 (YL_1). Check for a second haplotype source with a read-level mixture test against population peers

**Rationale**  
Substantial departures from their populations in allele-balance shift, both allele-balance tails and other-allele reads at homozygous sites, spread over most autosomes; F38 and F34 shift toward Taiwan-lineage fish; no single explanation; effect on relationships not demonstrated for F3 and YL_1. Independent reviewer: concern for F38, F3, F34 and named YL_1 as at least as concerning as F34

**Evidence**  
kinship/samples_stats.tsv; kinship/pairs_stats.tsv; kinship/chromosome_stats.tsv; calls.md DNA quality  
Policy 23, 47

## DEC11

**Do fish with moderately raised allele-balance and homozygote other-allele signals need a concern?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN37286759; SAMN37286824; SAMN37286733; SAMN29572957; SAMN37286776; SAMN37286822; SAMN29573015; SAMN37286810; SAMN29572994

No: pass with a DNA quality note for SAMN37286759 (M36), SAMN37286824 (F39), SAMN37286733 (M10) and copy SAMN29572957 (JDF_21), SAMN37286776 (M53), SAMN37286822 (F37) and copy SAMN29573015 (TL_19), SAMN37286810 (F25) and copy SAMN29572994 (YL_28)

**Rationale**  
Moderate departures that sit within a continuum and cluster in neighbouring libraries of the one P1 sequencing batch (TL_15-TL_21; YL_27-29; JDF_18-23); informative but short of a credible risk for an individual

**Evidence**  
kinship/samples_stats.tsv; D1 library names; calls.md DNA quality  
Policy 23, 39

## DEC13

**Do the draft low-F prompts (WL, AL, PL, some YL and TL fish) indicate a problem?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN29573060; SAMN29573061; SAMN29573068; SAMN29573070; SAMN29573071; SAMN29573074; SAMN29573076; SAMN29573079; SAMN29573080; SAMN29573085; SAMN40411484; SAMN40411486; SAMN40411493; SAMN40411494; SAMN40411496; SAMN40411497

No: negative F reflects heterozygosity measured against cohort allele frequencies dominated by the farmed Guangdong lines; WL, AL and PL are distinct, more diverse stocks (P1, P4)

**Rationale**  
Group-wide, with ordinary allele balance; P1 and P4 report higher diversity for WL and AL

**Evidence**  
P1; P4; kinship/samples_stats.tsv; kinship/qc_comparisons.tsv  
Policy 23

## DEC14

**Which pairs are close relatives and how do weaker ties count?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN20310227; SAMN29572945; SAMN29572954; SAMN29572955; SAMN29572957; SAMN29572959; SAMN29572965; SAMN29572967; SAMN29572977; SAMN29572981; SAMN29572994; SAMN29572997; SAMN29573004; SAMN29573015; SAMN29573039; SAMN29573040; SAMN29573045; SAMN29573046; SAMN29573054; SAMN29573055; SAMN29573060; SAMN29573061; SAMN29573068; SAMN29573071; SAMN29761948; SAMN37286733; SAMN37286741; SAMN37286745; SAMN37286747; SAMN37286759; SAMN37286767; SAMN37286775; SAMN37286790; SAMN37286810; SAMN37286811; SAMN37286814; SAMN37286816; SAMN37286818; SAMN37286819; SAMN37286822; SAMN37286823; SAMN37286824; SAMN37286841; SAMN39584286; SAMN39584290; SAMN39584295; SAMN39584297; SAMN39584301; SAMN39584302; SAMN39584307; SAMN39584315; SAMN40411494; SAMN40411497

8 pairs at the first-degree level are close relatives (separate), except M22/M24 (uncertain, [DEC15](#dec15)); leads at KING 0.08-0.2 are more distant relatives (record) or uncertain where a concern fish is involved; none touches a wild fish, so no cohort change

**Rationale**  
Calibration [DEC2](#dec2)

**Evidence**  
pairs.tsv; kinship/kinship.html  
Policy 41

## DEC15

**Are M22 and M24 first-degree relatives?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN37286745; SAMN37286747

Uncertain: first-degree-like KING 0.244 and IBS0 0.0078, but M22 carries DNA that tracks M24, which inflates both; no cohort effect because M22 fails ([DEC9](#dec9))

**Rationale**  
Contamination and kinship cannot be separated with these data

**Evidence**  
kinship/pairs_stats.tsv; calls.md DNA quality  
Policy 23, 41

## DEC17

**What populations do the samples form?**

Other · Settled by an agent · 2026-12-21 · Affects species

Three groups: Taiwan-route lineage (TWL, TL, LM, LM-D), Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) and recent US-introduced stocks (WL, AL, PL); the pool is unassigned (calls.md Populations)

**Rationale**  
P1, P4 and P5 groupings; report PCA and kinship

**Evidence**  
populations.tsv; pca/; P1; P4; P5  
Policy 42

## DEC18

**Which papers generated PRJNA856472 and PRJNA1086802, which give no accession?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA856472; PRJNA1086802

P1 for PRJNA856472 and P4 for PRJNA1086802, both by sample_match

**Rationale**  
Sample counts and codes, yield, platform, institute, grant and timing agree (bioprojects.tsv)

**Evidence**  
P1; P4; D1; D4; D10  
Policy 2
