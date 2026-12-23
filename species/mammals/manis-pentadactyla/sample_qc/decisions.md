# *Manis pentadactyla* · Review decisions

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

**14 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC9](#dec9) | Duplicates | Are zh01 (SAMN04155648) and MP11 (SAMN11464727) one animal, and which is kept? | settled |
| [DEC10](#dec10) | Duplicates | Are MP09 (SAMN11464725) and MP10 (SAMN11464726) one animal, and which is kept? | settled |
| [DEC11](#dec11) | Duplicates | Are MPP11 (SAMN43044518) and MPP12 (SAMN43044519) one animal, and which is kept? | settled |
| [DEC6](#dec6) | Sample type | What is the sample type of pangolins seized from illegal wildlife trade (Hu et al. seizure rows, and the genome-assembly animals)? | settled |
| [DEC7](#dec7) | Sample type | Is MPE899 (Choo et al. 2016) wild-born? | settled |
| [DEC1](#dec1) | QC or identity | How are relationships calibrated in this cohort, and which can be resolved? | settled |
| [DEC2](#dec2) | QC or identity | Do the sheet runs of SAMN11464812 come from another species? | settled |
| [DEC3](#dec3) | Other | Is SAMN11464812 ordinary WGS or mate-pair WGS? | settled |
| [DEC4](#dec4) | Other | Are the libraries named MP01-MP23, MP-LG_WGS, MP95 and MP96 mate-pair libraries, as the draft proposed? | settled |
| [DEC8](#dec8) | Other | Are published Taiwan sampling points that several animals share usable as provenance? | settled |
| [DEC12](#dec12) | Other | Are the genotypes of MPP29 (SAMN43044536) usable for ordinary work? | settled |
| [DEC13](#dec13) | Relatedness | How are MPP17 (SAMN43044524) and MPP26 (SAMN43044533) related, and does it restrict the default cohort? | settled |
| [DEC14](#dec14) | Other | Do the low call rates of MPP01-MPP03 make their genotypes unsuitable or a concern? | settled |
| [DEC5](#dec5) | Metadata | Which paper generated the PRJNA298142 run (zh01)? | settled |

## DEC9

**Are zh01 (SAMN04155648) and MP11 (SAMN11464727) one animal, and which is kept?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN04155648; SAMN11464727

Same genome at high confidence; records compatible (2005, Yunnan, same research group; link undocumented). Keep SAMN11464727 (higher depth); SAMN04155648 fails as its duplicate.

**Rationale**  
filtered KING 0.4996, 0 opposite of 89,169, 5,156 of 5,156/5,164 hets shared, same at dp6/dp10; records

**Evidence**  
pairs.tsv; kinship/pairs_stats.tsv; P1:Table S3; R(SAMN04155648)  
Policy 13, 22, 34, 51

## DEC10

**Are MP09 (SAMN11464725) and MP10 (SAMN11464726) one animal, and which is kept?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN11464725; SAMN11464726

Same genome at high confidence; records compatible (both 2017 Yunnan seizures; link undocumented). Keep SAMN11464725 (higher depth); SAMN11464726 fails as its duplicate.

**Rationale**  
filtered KING 0.4980, 0 opposite of 84,614, 5,132 of 5,148/5,157 hets shared, same at dp6/dp10

**Evidence**  
pairs.tsv; kinship/pairs_stats.tsv; P1:Table S3  
Policy 13, 22, 34, 51

## DEC11

**Are MPP11 (SAMN43044518) and MPP12 (SAMN43044519) one animal, and which is kept?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN43044518; SAMN43044519

Same genome at high confidence; records compatible (same date 2011-05-18, sex, tissue and published point). Keep SAMN43044519 (depth 10.02 against 9.73); SAMN43044518 fails as its duplicate.

**Rationale**  
filtered KING 0.4945, 0 opposite of 42,447, 807 of 816/816 hets shared; dp10 shares 444 of 446

**Evidence**  
pairs.tsv; kinship/pairs_stats.tsv; P3:Table S1  
Policy 13, 22, 34, 51

## DEC6

**What is the sample type of pangolins seized from illegal wildlife trade (Hu et al. seizure rows, and the genome-assembly animals)?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMN11464725; SAMN11464726; SAMN11464728-SAMN11464738; SAMN11464812

wild (basis paper): Hu et al. present them as poached animals from trade and analyse them as samples of natural source populations; no source describes farmed or captive-bred supply. Provenance stays empty: a seizure place is not an origin.

**Rationale**  
Hu et al. Introduction, Methods (Sample collection), Results (Revealing population identity), Table S3; POLICY 49 applied to traded animals

**Evidence**  
P1  
Policy 19, 49

## DEC7

**Is MPE899 (Choo et al. 2016) wild-born?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMN01943338

wild (possible), judgement: "collected in the island of Taiwan" favours a wild-collected animal, but no holder or capture is stated (the same paragraph calls the Malayan animal "wild") and a zoo-held Taiwan pangolin is plausible, as the mapped assembly specimen came from Taipei Zoo.

**Rationale**  
Choo et al. supplement 1.1; record country Taiwan; reference BioSample collected by Taipei Zoo

**Evidence**  
P4:Supplement 1.1; REF:collected_by  
Policy 19

## DEC1

**How are relationships calibrated in this cohort, and which can be resolved?**

QC or identity · Settled by an agent · 2026-12-21 · Affects species

Calibrate within comparison groups: filtered KING medians are -0.305 (taiwan_northern), -0.302 (taiwan_non_northern), -0.121 (mainland_MPB1) and -0.07 (mainland_MPA) because Taiwan animals carry little of the mainland-dominated panel variation. Same genome is unambiguous (KING 0.49-0.50, no opposite homozygotes at any depth setting). First- versus second-degree is judged from opposite homozygotes against the local background together with heterozygote sharing. No whole-row shifts remain once the M. javanica sample is excluded, except SAMN43044536, whose distorted genotypes lower IBS0 with every partner ([DEC12](#dec12)). Low-call samples SAMN43044508-SAMN43044510 give sparse pair statistics.

**Rationale**  
within-group calibration of filtered KING, k0, opposite homozygotes and hetconc at filtered, dp6_gq20, dp10_gq20 and tv settings

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/comparison_groups.tsv; P3:Table S1-S2  
Policy 25, 34

## DEC2

**Do the sheet runs of SAMN11464812 come from another species?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMN11464812

Yes: other species: Manis javanica. The nine sheet runs are libraries of the Malayan pangolin MJ74 registered to the MP20 BioSample; direct identification by records and paper, with genetics far outside the focal range.

**Rationale**  
MJ74 library names, M. javanica experiment titles and BioProject, 8 of 9 base counts equal Hu et al. Table S1 MJ rows, MJ74 BioSample without runs; exploratory kinship: 59,225 private sites, hom-ALT rate 0.808, median IBS0 0.800

**Evidence**  
P1:Table S1; P1:Methods; D1:SRX5783437, SRX5783422, filereport_PRJNA529512, filereport_PRJNA529513; D2:SAMN11464811; BP(PRJNA529512); exploratory kinship run (calls.md)  
Policy 27, 48

## DEC3

**Is SAMN11464812 ordinary WGS or mate-pair WGS?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN11464812

WGS: mate pair by judgement: eight mate-pair libraries carry 80,969,097,885 of 89,824,737,080 sheet bases (90%); one 500 bp library carries the rest.

**Rationale**  
library names with insert labels; Hu et al. library design; base counts by preparation

**Evidence**  
P1:Methods, De novo genome sequencing and assembly; runs.tsv  
Policy 11

## DEC4

**Are the libraries named MP01-MP23, MP-LG_WGS, MP95 and MP96 mate-pair libraries, as the draft proposed?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN11464718-SAMN11464738; SAMN41491307; SAMN43044541; SAMN43044542

No: WGS. "MP" is the study code for Manis pentadactyla; the papers describe individual 500 bp resequencing libraries (Hu et al.), resequencing short reads (Zhai et al.) and paired-end HiSeq X Ten WGS (Lan et al.).

**Rationale**  
library names are sample codes; paper methods

**Evidence**  
P1:Methods, Genome re-sequencing; P2:Data and code availability; P5:Methods  
Policy 11

## DEC8

**Are published Taiwan sampling points that several animals share usable as provenance?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN43044508-SAMN43044510; SAMN43044514; SAMN43044515; SAMN43044518; SAMN43044519; SAMN43044534

MPP01-MPP03: omit the point (a street in central Kaohsiung shared by three animals of unknown date; likely a place reference in a municipality reaching far into the mountains) and keep Taiwan: Kaohsiung. MPP07/MPP08 (Hsinchu) and MPP11/MPP12/MPP27 (Chiayi): keep the published points with a note that they may mark a locality reference.

**Rationale**  
POLICY 52 oddness check: identical points for animals of different or unknown dates; reverse geocoding of each point

**Evidence**  
P3:Table S1; D5  
Policy 9, 52

## DEC12

**Are the genotypes of MPP29 (SAMN43044536) usable for ordinary work?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN43044536

Fail by judgement: widespread allele-balance distortion. Against the taiwan_non_northern group it has the lowest mid-range allele balance, both tails raised, the highest frequency-dependent other-allele reads at homozygotes, 1.5 times the peers' heterozygotes and the lowest IBS0, on every chromosome; not explained by depth, region or damage; pattern fits mixed DNA, cause not established.

**Rationale**  
kinship diagnostics against comparison groups and chromosomes; directional shifts

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/chromosome_stats.tsv; kinship/pairs_stats.tsv; kinship/substitutions.tsv  
Policy 23, 47

## DEC13

**How are MPP17 (SAMN43044524) and MPP26 (SAMN43044533) related, and does it restrict the default cohort?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN43044524; SAMN43044533

uncertain, leaning weaker than first-degree; cohort_effect record. Opposite homozygotes at about 0.27 of the local background exclude parent-offspring and fit full siblings, but heterozygote sharing (0.457) fits no IBD2 and is below the full-sibling expectation (about 0.58); kinship about 0.18.

**Rationale**  
within-group calibration at four settings; independent reviewer reading

**Evidence**  
pairs.tsv; kinship/pairs_stats.tsv; [DEC1](#dec1)  
Policy 41, 25

## DEC14

**Do the low call rates of MPP01-MPP03 make their genotypes unsuitable or a concern?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN43044508-SAMN43044510

Pass with a DNA quality note: uneven coverage leaves 13-22% of sites with filtered genotypes, but the called genotypes have ordinary allele balance and other-allele reads; the high allele-balance shift and low tail rest on too few informative sites to support a concern.

**Rationale**  
filtered call rate, median genotype depth, allele-balance diagnostics against taiwan_non_northern

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/pairs_stats.tsv  
Policy 23, 39

## DEC5

**Which paper generated the PRJNA298142 run (zh01)?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMN04155648

none found: no paper names PRJNA298142, its study, run or BioSample, and the project does not say the data are unpublished.

**Rationale**  
searches listed in bioprojects.tsv

**Evidence**  
D4; D2:manPen_bioproject_PRJNA298142; BP(PRJNA298142)  
Policy 2
