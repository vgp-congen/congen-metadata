# *Betta splendens* · Review decisions

Prepared by AI review agents on 2026-12-26 · **Reviewed by Tim on 2026-12-26** · [Summary](README.md)

**28 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC15](#dec15) | Data type | Are the 10x genotypes of SAMEA104381745 (fBetSpl1) usable? | settled |
| [DEC16](#dec16) | Data type | What data type is the sheet run of SAMN14986802? | settled |
| [DEC3](#dec3) | Sample type | What are the origin and provenance of the PRJEB25124 fish? | settled |
| [DEC6](#dec6) | Sample type | What type are the ornamental fish of P1, P2, P3, P5 and P6? | settled |
| [DEC7](#dec7) | Sample type | Are the PRJNA809835 B. splendens (BSP1-BSP10) wild? | settled |
| [DEC8](#dec8) | Sample type | What type are the six divergent or hybrid fish labelled Wild betta? | settled |
| [DEC9](#dec9) | Sample type | What type are SAMD00177048 and SAMD00177068 (Wild betta 14 and 15)? | settled |
| [DEC10](#dec10) | Sample type | Are SAMD00177038, SAMD00177039, SAMD00177042, SAMD00177062 and SAMD00177070 B. splendens? | settled |
| [DEC21](#dec21) | Sample type | How are Wild betta 14 and 15 related? | settled |
| [DEC28](#dec28) | Sample type | Now that the reviewer-dependent criterion no longer applies (POLICY 56), are the genotypes of SAMD00177062 (Wild betta 4, lineage C) usable for ordinary population genomics? | settled |
| [DEC30](#dec30) | Sample type | Which wild fish form the default cohort, pruned for close relatives? | settled |
| [DEC2](#dec2) | QC or identity | How are relationship classes separated in this cohort, and which pairs are actionable? | settled |
| [DEC11](#dec11) | QC or identity | Is SAMD00177066 a hybrid? | settled |
| [DEC1](#dec1) | Relatedness | Which sequences form the primary kinship panel for GCA_900634795.4? | settled |
| [DEC4](#dec4) | Other | What are the origin and provenance of the PRJEB19273 fish? | settled |
| [DEC5](#dec5) | Other | Is SAMEA4843593 the animal the mapped assembly was built from? | settled |
| [DEC12](#dec12) | Other | Are the genotypes of the Yue-lab samples with a heavy T&gt;A heterozygote excess usable? | settled |
| [DEC13](#dec13) | Other | Are the genotypes of the Yue-lab samples with a lighter T&gt;A excess usable? | settled |
| [DEC14](#dec14) | Other | Are the genotypes of SAMN26203218 (BSP8) usable? | settled |
| [DEC17](#dec17) | Relatedness | How are the three Chiang Mai fish related? | settled |
| [DEC18](#dec18) | Relatedness | How are fBetSpl1 and fBetSpl4 related? | settled |
| [DEC19](#dec19) | Relatedness | How are the two Bang Phlat fish related? | settled |
| [DEC22](#dec22) | Relatedness | Are the two P2 genome fish full siblings? | settled |
| [DEC23](#dec23) | Relatedness | Which ornamental and farm pairs are close relatives? | settled |
| [DEC24](#dec24) | Other | Which bred-line fish carry a cross flag? | settled |
| [DEC26](#dec26) | Other | Which biological populations are supported? | settled |
| [DEC29](#dec29) | Other | Should the offspring of the genome individual stay out of the default cohort like its parents (POLICY 38)? | settled |
| [DEC27](#dec27) | Metadata | Which papers generated the PRJDB7253 sheet runs? | settled |

## DEC15

**Are the 10x genotypes of SAMEA104381745 (fBetSpl1) usable?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMEA104381745

Pass with notes: missingness 0.24 and filtered heterozygosity about 1.4 times comparable wild fish, but allele balance, Ti/Tv and its parent-offspring kinship with SAMEA5858260 are ordinary; no concern.

**Rationale**  
DNA quality diagnostics against VGP and Kanchanaburi peers; independent review agreed

**Evidence**  
kinship/samples_stats.tsv; calls.md DNA quality  
Policy 11, 23, 39

## DEC16

**What data type is the sheet run of SAMN14986802?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN14986802

non-WGS: Hi-C/Chicago (fails QC): the ENA experiment title of SRR11828901 names Hi-C, the record says the fish was used for Bionano and Hi-C data, and P2 used the second genome fish for Hi-C; SRA strategy WGS is wrong. Removed from the diagnostic cohort.

**Rationale**  
ENA experiment title, record, paper

**Evidence**  
D5; P2  
Policy 11

## DEC3

**What are the origin and provenance of the PRJEB25124 fish?**

Sample type · Settled by an agent · 2026-12-21 · Affects PRJEB25124

wild (paper), Thailand: Kanchanaburi (paper); wild-caught and imported by Aquarium Glaser in 2017, noted in location_notes.

**Rationale**  
P1 Table S1 per-fish source and population; Fig. 1A map

**Evidence**  
P1  
Policy 9, 19

## DEC6

**What type are the ornamental fish of P1, P2, P3, P5 and P6?**

Sample type · Settled by an agent · 2026-12-21 · Affects PRJNA778896; PRJNA689926; PRJNA416843; PRJNA629633; SAMD00135363; SAMD00135364; SAMD00135365; SAMD00135366; SAMD00177035; SAMD00177036; SAMD00177037; SAMD00177043; SAMD00177045; SAMD00177046; SAMD00177047; SAMD00177049; SAMD00177052; SAMD00177056; SAMD00177057; SAMD00177058; SAMD00177060; SAMD00177061; SAMD00177063; SAMD00177064; SAMD00177065; SAMD00177069; SAMD00407020; SAMD00407021; SAMD00407022; SAMD00407024; SAMD00407025; SAMD00407026; SAMD00407027

bred line (paper) for every ornamental, pet-market, giant-strain, genome-assembly and variety fish; no wild provenance. Laboratory-bred P1 offspring and the P2 genome fish keep a cross flag ([DEC24](#dec24)).

**Rationale**  
paper sampling descriptions

**Evidence**  
P1; P2; P3; P4; P5; P6  
Policy 19

## DEC7

**Are the PRJNA809835 B. splendens (BSP1-BSP10) wild?**

Sample type · Settled by an agent · 2026-12-21 · Affects PRJNA809835

No: bred line (paper). P2 says the "wild" fish came from Bangkok fish farms, were "kept and bred in fish farms", "not collected from their natural habitats" and "raised in fish farms for many generations", and are crossed with domesticated fish.

**Rationale**  
P2 Materials and Methods and Text S2

**Evidence**  
P2  
Policy 7, 19, 49

## DEC8

**What type are the six divergent or hybrid fish labelled Wild betta?**

Sample type · Settled by an agent · 2026-12-21 · Affects Wang 2021 Wild betta fish

wild (possible), judgement. P3 sequenced six wild fish from Samut Sakhon and Cambodia, and its PCA pattern (two tight pairs and two single points far from domesticated fish) matches these six sheet samples; the match is inferred and not exclusive (Wild betta 5 and 12 are unmeasured), and samples came partly from Wild Betta Club Singapore hobbyists. No location: the two countries cannot be assigned.

**Rationale**  
P3 Table S8 and Fig. 1C against our genetics; P4 ethics statement; independent review agreed

**Evidence**  
P3; P4; D9; pca/pca.tsv; calls.md Wild betta  
Policy 6, 10, 19, 54

## DEC9

**What type are SAMD00177048 and SAMD00177068 (Wild betta 14 and 15)?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMD00177048; SAMD00177068

unknown. No paper statement covers them once the six wild fish of P3 are accounted for; the label is hobby usage; their genotypes fall in the ornamental cluster. Not candidates.

**Rationale**  
record label, P3 Fig. 1C, report PCA; independent review agreed

**Evidence**  
P3; pca/pca.tsv; calls.md Wild betta  
Policy 6, 10, 19

## DEC10

**Are SAMD00177038, SAMD00177039, SAMD00177042, SAMD00177062 and SAMD00177070 B. splendens?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMD00177038; SAMD00177039; SAMD00177042; SAMD00177062; SAMD00177070

Not established: flag: genetically divergent for all five (three lineages: A = SAMD00177038 and SAMD00177070, B = SAMD00177039 and SAMD00177042, C = SAMD00177062). Hom-ALT rates 0.20-0.48 and median IBS0 0.19-0.47 against at most 0.04 and 0.027 in B. splendens. No species is named: no record or paper identifies them and no independently identified Betta specimen is in the VCF. Withheld from the default cohort and projected in the PCA.

**Rationale**  
hom-ALT rate, IBS0 and KING rows, lineage-diagnostic alleles; independent review agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/pairs_stats.tsv; investigations/diagnostic_alleles.py; calls.md Divergent Wild betta samples  
Policy 27, 48, 50

## DEC21

**How are Wild betta 14 and 15 related?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMD00177048; SAMD00177068

More distant relative (record), low confidence: KING 0.074 and IBS0 0.0029 sit between first degree and their background; shared population background may explain part of it.

**Rationale**  
pair statistics; independent review agreed

**Evidence**  
kinship/pairs_stats.tsv; calls.md Relatives  
Policy 41

## DEC28

**Now that the reviewer-dependent criterion no longer applies (POLICY 56), are the genotypes of SAMD00177062 (Wild betta 4, lineage C) usable for ordinary population genomics?**

Sample type · Settled by an agent · 2026-12-23 · Affects SAMD00177062

Pass with notes (formerly a reviewer-dependent rule failure: REV1 manual fail "high missingness for depth", REV2 accepted qc:f_miss&gt;0.2 flag). It passes both numerical criteria (F_MISS 0.303, mean depth 19.13). REV1's observation stands: 40% of primary-panel genotypes are uncalled (raw call rate 0.602), the most in the cohort. Divergence explains only part: no-calls at sites where every other divergent fish is called are 32% against 3-5%, and most of the excess is zero-confidence reference calls (GQ 0, PL 0,0,0) at ordinary depth (15,253 at DP &gt;= 6 against 1,536 for SAMD00177070), spread over all 20 autosomes and commoner at sites that differ between lineages (13-33% by class against 1-3%), with coverage gaps and the cohort's lowest proper-pair rate (64%); mechanism unresolved. The called genotypes are ordinary: other-allele reads at homozygous calls at the level of the other divergent fish, no lineage-A or B. splendens reads at diagnostic sites (0.00046 ALT fraction at 4,109 lineage-A sites where it is 0/0), hom_mixed 0.0012, heterozygous Ti/Tv 1.06 and transversion ratio ordinary. Its very low heterozygosity (filtered 0.0029, F 0.956) is genuine homozygosity, not dropout (5,122 homozygous and 38 heterozygous calls at lineage-A diagnostic sites, no mixed homozygotes, heterozygotes evenly scattered); its few heterozygotes are mostly background artefact, so the allele-balance tails and the shift toward lineage A rest on about 100 calls and carry little weight. 37,097 filtered genotypes remain on every chromosome. Not concern: an unexplained mechanism of non-calling alone does not justify it, and the called genotypes pass every test. Default cohort unchanged: the genetically divergent flag ([DEC10](#dec10)) still withholds it; it is now projected in the report PCA and its two pairs become keep both.

**Rationale**  
missingness decomposed against the other divergent fish; called genotypes ordinary; independent Fable review agreed (pass with notes, alternative concern rejected)

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; kinship/het_hist.tsv; kinship/substitutions.tsv; kinship/pairs_stats.tsv; investigations/lineage_c_check.py; qc_report.tsv; reviews.json; calls.md (SAMD00177062: POLICY 56 reassessment)  
Policy 23, 56

## DEC30

**Which wild fish form the default cohort, pruned for close relatives?**

Sample type · Settled by an agent · 2026-12-26 · Affects PRJEB25124; PRJEB19273

18 of 21 candidates selected. Retain 16 Kanchanaburi fish, SAMEA104381745 (Phetchaburi) and SAMEA5858264 (Chiang Mai). Neither Bang Phlat fish is selected.

**Rationale**  
Tim excluded the Bang Phlat juvenile ([DEC29](#dec29)). SAMEA5858262 and SAMEA5858263 remain excluded as close relatives of SAMEA5858264.

**Evidence**  
[DEC29](#dec29); kinship/selection.tsv; unrelated.tsv; pairs.tsv; calls.md (Default cohort)  
Policy 14, 41, 43

<details>
<summary>Earlier decisions · DEC25</summary>

**DEC25** · 2026-12-21 · agent  
19 of 21 candidates: the 16 Kanchanaburi fish, SAMEA104381745 (Phetchaburi), SAMEA5858261 (Bang Phlat; interim, DEC20) and SAMEA5858264 for the Chiang Mai trio (highest depth). SAMEA5858262 and SAMEA5858263 are left out as close relatives. Coverage is dominated by Kanchanaburi; no extended-family thinning was needed. No selection.tsv changes.

</details>

## DEC2

**How are relationship classes separated in this cohort, and which pairs are actionable?**

QC or identity · Settled by an agent · 2026-12-21 · Affects species

Use IBS0 and k0 with filtered KING. Documented parent-offspring pairs (P1 trio and quartet) give IBS0 0.0001-0.0002 and k0 0.016-0.024 with KING 0.12-0.22; documented full siblings give KING 0.24, IBS0 0.0011, k0 0.16; unrelated pairs within a group give IBS0 0.003-0.01 and k0 above 0.4. KING is depressed by heterozygosity differences and raised inside inbred ornamental families and small wild samples, so no KING cutoff is used. Close relatives: the Chiang Mai trio, one Phetchaburi parent-offspring pair, the genome individual and its offspring, documented ornamental families and many pet-market or farm siblings. No duplicate genome. Divergent lineages give strongly negative KING with every B. splendens sample.

**Rationale**  
distribution of filtered KING, IBS0 and k0 by collection; documented pedigrees; DP sensitivity

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/known_pairs.tsv; P1; calls.md Kinship calibration  
Policy 25, 34, 41

## DEC11

**Is SAMD00177066 a hybrid?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMD00177066

flag: possible hybrid. It is heterozygous at 98% of 7,609 lineage-B diagnostic sites on all 20 primary chromosomes with balanced allele depths (mean ALT 0.496) and clean allele-balance tails, the pattern of an F1 between B. splendens and lineage B; mixed DNA does not fit. Lineage B is unidentified, so the named-hybrid flag is not used.

**Rationale**  
lineage-diagnostic test, allele-depth diagnostics; independent review agreed

**Evidence**  
investigations/diagnostic_alleles.py; kinship/samples_stats.tsv; calls.md Possible hybrid  
Policy 28, 48, 50

## DEC1

**Which sequences form the primary kinship panel for GCA_900634795.4?**

Relatedness · Settled by an agent · 2026-12-21 · Affects species

Autosomal panel of 20 chromosomes; chromosome 9 (LR132023.3), which carries the small dmrt1 sex-determining region, is kept aside whole as a proto-sex chromosome; 14 unplaced scaffolds unassigned; no organellar sequence has QC SNPs.

**Rationale**  
assembly sequence report, dmrt1 location and the published sex-determination studies

**Evidence**  
D10; D11; P1; P4; kinship/panel.json; calls.md Kinship panel  
Policy 25, 44

## DEC4

**What are the origin and provenance of the PRJEB19273 fish?**

Other · Settled by an agent · 2026-12-21 · Affects PRJEB19273

Six directly wild-caught fish are wild with their P1 population (Phetchaburi, Bang Phlat in Bangkok, Chiang Mai); SAMEA5858260 (SplPhe2, "F1 of wild-caught") is captive with parents wild-caught, placed at Phetchaburi with its ornamental ancestry noted. Within-species ornamental admixture that P1 reports is kept as plain notes.

**Rationale**  
P1 Table S1 and Note S5

**Evidence**  
P1  
Policy 9, 19, 48

## DEC5

**Is SAMEA4843593 the animal the mapped assembly was built from?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA4843593

Yes: genome sample. Its subject id 4616STDY7556631 and title betspl5 are P1 Table S1 SplBan0 = fBetSpl5, the reference individual (reference BioSample SAMEA104381735, name fBetSpl5); filtered hom-ALT rate 0.0000 against at least 0.009 in every other sample. Never a candidate (POLICY 38).

**Rationale**  
record identifiers, P1 Table S1, genome-individual signature

**Evidence**  
P1; reference_biosample.tsv; kinship/samples_stats.tsv  
Policy 38, 51

## DEC12

**Are the genotypes of the Yue-lab samples with a heavy T&gt;A heterozygote excess usable?**

Other · Settled by an agent · 2026-12-21 · Affects SAMD00177036; SAMD00177037; SAMD00177043; SAMD00177045; SAMD00177046; SAMD00177047; SAMD00177056; SAMD00407022; SAMD00407024; SAMD00407025; SAMD00407026; SAMD00407027

Fail by judgement (excess allele-imbalanced T&gt;A heterozygotes that persist after standard filters): T&gt;A calls are 40-71% of raw heterozygotes, 89-98% of them skewed, on every primary chromosome; transversion-only heterozygosity exceeds the filtered rate (ratio 0.89-1.32 against 0.68-0.77 in every sample outside the batch), so artefactual heterozygotes survive standard filters.

**Rationale**  
substitution spectra, allele-balance tails by chromosome, filtered versus transversion and strict settings; independent review agreed

**Evidence**  
kinship/substitutions.tsv; kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; kinship/het_hist.tsv; calls.md DNA quality  
Policy 23, 47

## DEC13

**Are the genotypes of the Yue-lab samples with a lighter T&gt;A excess usable?**

Other · Settled by an agent · 2026-12-21 · Affects SAMD00407020; SAMD00407021; SAMD00177038; SAMD00177039; SAMD00177042

Pass with notes: the T&gt;A artefact is present in raw calls (28-47% of raw heterozygotes) but transversion-only heterozygosity stays within or near the range of unaffected samples, so standard filters remove most of it.

**Rationale**  
substitution spectra, filtered versus transversion settings; independent review agreed for SAMD00407020 and SAMD00407021

**Evidence**  
kinship/substitutions.tsv; kinship/samples_stats.tsv; calls.md DNA quality  
Policy 23, 39

## DEC14

**Are the genotypes of SAMN26203218 (BSP8) usable?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN26203218

Pass with concern: both allele-balance tails are raised (0.19 and 0.07), frequency-dependent other-allele reads appear at homozygous sites (c_hom 0.018 against 0.0025 in its group) and the directed shift is high, on every primary chromosome, the pattern of mixed DNA; filtered heterozygosity and call rate are ordinary. Check read-level allele fractions for a second genome before use.

**Rationale**  
allele-depth diagnostics against farm peers; independent review agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/het_hist.tsv; kinship/chromosome_stats.tsv; calls.md DNA quality  
Policy 23, 47

## DEC17

**How are the three Chiang Mai fish related?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMEA5858262; SAMEA5858263; SAMEA5858264

All three pairs close relative (separate), high confidence: IBS0 0.0006-0.0007 with KING 0.32-0.35, one adult and two juveniles collected together; not one genome.

**Rationale**  
pair statistics against the calibration

**Evidence**  
kinship/pairs_stats.tsv; P1; calls.md Relatives  
Policy 41

## DEC18

**How are fBetSpl1 and fBetSpl4 related?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMEA104381745; SAMEA5858260

Close relative (separate), parent-offspring, high confidence: IBS0 0.0004 (21 opposite homozygotes), k0 0.055; fBetSpl1 is probably the father of the captive F1.

**Rationale**  
pair statistics; P1 Table S1

**Evidence**  
kinship/pairs_stats.tsv; P1  
Policy 41

## DEC19

**How are the two Bang Phlat fish related?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMEA4843593; SAMEA5858261

Close relative (separate), parent-offspring, high confidence: 5 opposite homozygotes in 72,999 sites; SAMEA5858261 is a juvenile offspring of the genome individual.

**Rationale**  
pair statistics; P1 Table S1

**Evidence**  
kinship/pairs_stats.tsv; P1  
Policy 38, 41

## DEC22

**Are the two P2 genome fish full siblings?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN14784700; SAMN14986802

Uncertain, leaning weaker (record): P2 and the records say same brood, but an exploratory run with the Hi-C library gave background kinship; SAMN14986802 fails as non-WGS, so nothing depends on it.

**Rationale**  
paper, records, exploratory kinship

**Evidence**  
P2; calls.md Relatives  
Policy 41

## DEC23

**Which ornamental and farm pairs are close relatives?**

Relatedness · Settled by an agent · 2026-12-21 · Affects PRJNA689926; PRJNA778896; PRJNA809835; SAMD00177058; SAMD00177064; SAMD00135364; SAMD00135365; SAMD00177035; SAMEA5858260

Pairs with IBS0 at most about 0.0011 and k0 at most 0.2 (or k0 at most 0.27 with KING above 0.23) are close relatives (separate); KING 0.12-0.19 with k0 at most 0.2 uncertain leaning first degree (separate); KING above 0.09 with k0 up to 0.45 more distant (record); none affects the default cohort because all are bred line.

**Rationale**  
pair statistics against the calibration

**Evidence**  
kinship/pairs_stats.tsv; pairs.tsv  
Policy 41

## DEC24

**Which bred-line fish carry a cross flag?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN23002961; SAMN23002970; SAMN23002971; SAMN14784700; SAMN14986802

SAMN23002961, SAMN23002970 and SAMN23002971 (laboratory-bred from ornamental parents, P1) and SAMN14784700 and SAMN14986802 (F2 of a deliberate cross of two inbred solid red HMPK fish, P2) get a flag naming the cross.

**Rationale**  
paper sampling descriptions

**Evidence**  
P1; P2  
Policy 20

## DEC26

**Which biological populations are supported?**

Other · Settled by an agent · 2026-12-21 · Affects species

Kanchanaburi wild; Chiang Mai and Phetchaburi wild; Bang Phlat wild; farm-bred wild-type stock (Bangkok farms); domesticated ornamental betta. Unassigned: SAMEA5858260 (captive F1 with heavy ornamental ancestry), SAMD00177048 and SAMD00177068 (unknown origin), and the five divergent and one hybrid Wild betta fish.

**Rationale**  
P1 population structure and demography, P2 Text S2, report PCA

**Evidence**  
P1; P2; pca/pca.tsv; populations.tsv  
Policy 42

## DEC29

**Should the offspring of the genome individual stay out of the default cohort like its parents (POLICY 38)?**

Other · Settled by Tim (human) · 2026-12-26 · Affects SAMEA5858261

Exclude the probable offspring of the mapped reference fish from the default cohort for the same reason as reference parents. Keep its QC pass and Bang Phlat assignment.

**Rationale**  
The reference and juvenile have five opposite homozygotes among 72,999 joint calls. The juvenile has only 0.93% homozygous alternate calls. Sharing with the mapped animal makes this statistic unusually low for comparative analyses.

**Evidence**  
[DEC19](#dec19); P1 Table S1; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; calls.md (Relatives)  
Policy 38, 14

<details>
<summary>Earlier decisions · DEC20</summary>

**DEC20** · 2026-12-21 · agent  
interim: include. POLICY 38 names the genome individual and its parents only; SAMEA5858261 carries one reference haplotype (filtered hom-ALT rate 0.0093, about a third of its peers), which is the oddity POLICY 38 avoids. A human should decide whether the ruling extends to offspring (proposals.md).

</details>

## DEC27

**Which papers generated the PRJDB7253 sheet runs?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJDB7253

P3 for the genome-fish and 2021 resequencing submissions (DRA007259, DRA007262, DRA007263, DRA011821; 30 samples); P5 for the giant-betta submission DRA012790 (7 samples).

**Rationale**  
data statements and DRA submissions

**Evidence**  
P3; P5; D1  
Policy 2
