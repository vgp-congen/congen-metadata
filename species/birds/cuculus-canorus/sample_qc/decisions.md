# *Cuculus canorus* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

**25 current decisions** · 2 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC22](#dec22) | Duplicates | May a same-genome pair whose records disagree on nest coordinates (13 km) keep one representative with provenance reduced to the shared detail, or are the records irreconcilable (drop both)? | open |
| [DEC18](#dec18) | Relatedness | Should first-degree relatives (likely offspring) of the genome individual be kept out of the default cohort like its parents? | open |
| [DEC14](#dec14) | Duplicates | Are 064 and 077 the same animal, and which record is kept? | settled |
| [DEC15](#dec15) | Duplicates | Are 188 and 192 the same animal? | settled |
| [DEC16](#dec16) | Duplicates | Are 217 and 246 the same animal? | settled |
| [DEC17](#dec17) | Duplicates | Are 209 and 210 the same animal, and which record is kept? | settled |
| [DEC1](#dec1) | Sample type | What is the sample type of the field-collected cuckoos (nestlings, eggs and embryos from host nests; adults trapped, tagged or collected; museum skins)? | settled |
| [DEC2](#dec2) | Sample type | Is the BGI genome bird (BGI_N303) wild, captive or unknown? | settled |
| [DEC3](#dec3) | Sample type | What is the sample type of the four birds blood-sampled in captivity on 2020-01-29? | settled |
| [DEC13](#dec13) | QC or identity | How do filtered KING and IBS0 map to relationships in this species? | settled |
| [DEC4](#dec4) | Other | Is SAMN18559748 (302) Cuculus canorus? | settled |
| [DEC5](#dec5) | Other | Is SAMN18559697 (251) Cuculus canorus? | settled |
| [DEC6](#dec6) | Other | Is the BGI genome sample WGS, WGS: mate pair or other? | settled |
| [DEC7](#dec7) | Other | Are these samples' genotypes usable for ordinary population genomics? | settled |
| [DEC8](#dec8) | Other | Are these samples' genotypes usable without further checks? | settled |
| [DEC9](#dec9) | Other | Do the 16 museum toepads and two mildly shifted samples need more than a note? | settled |
| [DEC19](#dec19) | Other | How is identity recorded for pairs in which a mixed sample carries another bird's DNA? | settled |
| [DEC20](#dec20) | Other | Which populations should analysts use? | settled |
| [DEC21](#dec21) | Other | Does the default cohort need thinning beyond first-degree pruning? | settled |
| [DEC23](#dec23) | Other | Under POLICY 56, are the genotypes of these five former reviewer failures (low mapping rate) usable for ordinary population genomics? | settled |
| [DEC24](#dec24) | Other | Under POLICY 56, are the genotypes of SAMN18521658 (222, a 5.6x Xinjiang nestling, former reviewer failure for low mapping rate) usable for ordinary population genomics? | settled |
| [DEC25](#dec25) | Other | Under POLICY 56, are the genotypes of these nine former reviewer failures (low mapping rate only) usable for ordinary population genomics? | settled |
| [DEC10](#dec10) | Metadata | Which coordinates describe SAMN16824928 (143)? | settled |
| [DEC11](#dec11) | Metadata | Which coordinates describe these three Chinese nestlings? | settled |
| [DEC12](#dec12) | Metadata | Which paper generated the sheet runs not listed in the matching paper's per-sample table? | settled |

## DEC22

**May a same-genome pair whose records disagree on nest coordinates (13 km) keep one representative with provenance reduced to the shared detail, or are the records irreconcilable (drop both)?**

Duplicates · Open by an agent · 2026-12-21 · Affects SAMN18520290; SAMN18520291

interim: keep SAMN18520290 with country-only provenance ([DEC17](#dec17))

**Rationale**  
POLICY 51 requires every field used in provenance to agree for compatible records; SPEC 7.4 does not say whether a field may be dropped to reach agreement. A rule question for Tim (proposals.md item 2)

**Evidence**  
calls.md "Duplicates"; proposals.md  
Policy 13, 22, 51

## DEC18

**Should first-degree relatives (likely offspring) of the genome individual be kept out of the default cohort like its parents?**

Relatedness · Open by an agent · 2026-12-21 · Affects SAMN16824915; SAMN16824919

interim: no; POLICY 38 names only the genome individual and its parents, so they stay eligible and ordinary sibling pruning keeps one (SAMN16824919)

**Rationale**  
Both full siblings have half the cohort's homozygous-ALT rate with ordinary allele balance, the signature of carrying one haplotype of the mapped individual; sampled at its site two years later. Tim's rationale for POLICY 38 applies to them. Independent review agreed with the reading

**Evidence**  
kinship/samples_stats.tsv filtered_hom_alt_rate; reference_biosample.tsv; calls.md "Genome individual's relatives"  
Policy 38

## DEC14

**Are 064 and 077 the same animal, and which record is kept?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN14589825; SAMN14589838

same genome, records compatible (fields used for type, provenance and QC agree; host nest, date and isolate differ, unresolved); keep SAMN14589838 by higher mean depth

**Rationale**  
KING 0.499, no opposite homozygotes, discordance 0.003. Independent review read the labels as two different eggs and called this strictly a conflict, with a rule gap for coarse agreement (proposals.md)

**Evidence**  
pairs.tsv; biosamples.tsv; P2; calls.md "Duplicates"  
Policy 13, 22, 51

## DEC15

**Are 188 and 192 the same animal?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN18520269; SAMN18520273

same genome, records compatible (only isolate differs); keep SAMN18520269 by higher mean depth

**Rationale**  
KING 0.499, no opposite homozygotes; same site, year, host, sex and egg type. Independent review agreed

**Evidence**  
pairs.tsv; biosamples.tsv; calls.md "Duplicates"  
Policy 13, 22, 51

## DEC16

**Are 217 and 246 the same animal?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN18520298; SAMN18521682

same genome, records compatible (blood and foot tissue of one nestling; isolate and egg description differ); keep SAMN18520298 by higher mean depth

**Rationale**  
KING 0.499, one opposite homozygote; same site, year, host and sex. Independent review agreed

**Evidence**  
pairs.tsv; biosamples.tsv; calls.md "Duplicates"  
Policy 13, 22, 51

## DEC17

**Are 209 and 210 the same animal, and which record is kept?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN18520290; SAMN18520291

same genome; keep SAMN18520290 (higher mean depth) with country-only provenance; SAMN18520291 fails as its duplicate

**Rationale**  
Same genome (KING 0.498, no opposite homozygotes); all fields used for type and QC and the country agree; the nest points (13 km apart, a third from mixed SAMN18521675) are not used. Whether this reading of POLICY 51 stands is open ([DEC22](#dec22)). Independent review: strictly conflict; if kept, 209 without coordinates

**Evidence**  
pairs.tsv; biosamples.tsv; calls.md "Duplicates"  
Policy 13, 22, 51

## DEC1

**What is the sample type of the field-collected cuckoos (nestlings, eggs and embryos from host nests; adults trapped, tagged or collected; museum skins)?**

Sample type · Settled by an agent · 2026-12-21 · Affects PRJNA614488; PRJNA973617; PRJNA1170948

wild; type_basis paper where an author table lists the bird (P2, P4, P5), record for the eight birds in no table

**Rationale**  
The study describes field sampling of nestlings in host nests and of adults across Eurasia; Sci Adv describes live adult females at Apaj and historical museum skins; records name host species and wild localities. No source suggests captivity except for four birds handled under [DEC3](#dec3). Independent review agreed

**Evidence**  
P3:Host chapter, Sample Collection &amp; Sequencing; P1:Acknowledgments; P5:Materials and Methods; P2; P5:Table S1; biosamples.tsv; calls.md "Sample type"  
Policy 19

## DEC2

**Is the BGI genome bird (BGI_N303) wild, captive or unknown?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMN02298149

wild, type_basis paper

**Rationale**  
GigaDB dataset description: a male specimen from Denmark with a museum voucher; sample source "Wild caught in Denmark". Independent review agreed (would accept basis record)

**Evidence**  
D1 dataset description and sample entry; biosamples.tsv; calls.md "Sample type"  
Policy 19, 12

## DEC3

**What is the sample type of the four birds blood-sampled in captivity on 2020-01-29?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMN18559698; SAMN18559704; SAMN18559749; SAMN18559750

wild (possible), type_basis judgement; provenance = recorded locality, location_basis judgement

**Rationale**  
In captivity when sampled (January, cuckoos winter in Africa); each record names a wild locality and the authors give a host (and egg morph for two), consistent with young taken from wild nests and hand-reared. Competing: Sci Adv used feathers of "captive-bred" canorus (n = 4), not identified. Independent review agreed (moderate)

**Evidence**  
biosamples.tsv; P2; P5:Materials and Methods; P5:Table S1; calls.md "Captive-held birds"  
Policy 19, 9

## DEC13

**How do filtered KING and IBS0 map to relationships in this species?**

QC or identity · Settled by an agent · 2026-12-21 · Affects species

same genome KING &gt;= 0.45 with no opposite homozygotes and discordance &lt; 0.01; first-degree KING 0.20-0.30 with k0 0.10-0.38 (parent-offspring k0 &lt; 0.05); second-degree KING 0.08-0.20 with k0 near 0.5; 0.16-0.20 with k0 &lt; 0.40 uncertain leaning first-degree (separate); below 0.08 background; pairs involving mixed-genotype samples not interpretable

**Rationale**  
Clusters in the KING-IBS0 plot and k0 bands (kinship.html); stable across dp6, dp10 and transversion settings

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; calls.md "Kinship calibration"  
Policy 25, 34, 41

## DEC4

**Is SAMN18559748 (302) Cuculus canorus?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN18559748

other species: Cuculus optatus (direct identification); fails QC; removed from the diagnostic cohort after the exploratory run

**Rationale**  
The authors' migration-study table names it C. optatus (ID 302_CO); the genetics place it far outside the canorus range (median KING -0.49 against -0.24 to +0.03) with no intermediates. Independent review agreed (fairly high)

**Evidence**  
D3:Full_Metadata.txt 302_CO_UNK_RUS_F; exploratory kinship run (calls.md "Species identity"); archive/genomeark/GCA_017976375.1/plink.eigenvec  
Policy 27, 24, 26

## DEC5

**Is SAMN18559697 (251) Cuculus canorus?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN18559697

other species: Cuculus optatus (identification by comparison with SAMN18559748); fails QC; removed from the diagnostic cohort

**Rationale**  
Unrelated-level kinship with the identified optatus (KING -0.029) while both sit far outside canorus (median KING -0.55 and -0.49); no artefact, duplicate or hybrid explains it. Limitation: one reference whose name rests on an unpublished author table. Independent review agreed (moderate)

**Evidence**  
D3:Full_Metadata.txt 302_CO_UNK_RUS_F; exploratory kinship run (calls.md "Species identity")  
Policy 27, 24, 26

## DEC6

**Is the BGI genome sample WGS, WGS: mate pair or other?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN02298149

WGS (mixed short- and long-insert libraries; long-insert 53% of bases does not clearly dominate)

**Rationale**  
POLICY 11 default for mixed WGS preparations. Independent review agreed

**Evidence**  
D1 dataset description; P6:Methods; runs.tsv InsertSize and bases  
Policy 11

## DEC7

**Are these samples' genotypes usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN02298149; SAMN14427344; SAMN14427349; SAMN16824930; SAMN16824936; SAMN18521673

fail by judgement (low_quality yes, qc_basis judgement)

**Rationale**  
Genome-wide allele-balance distortion with excess heterozygosity far beyond comparable peers on most or all autosomes; corroborated by Z heterozygosity in females (023, 028, 237), a specific in-cohort donor (128, 237), a male second contributor (BGI W depth; Z depth matching an added male run in 023/028) and author yields excluding the added runs (023, 028). Independent review agreed for all six (122 and 237 moderate)

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; kinship/qc_comparisons.tsv; P2; D1; investigations/breadth.py; calls.md "DNA quality"  
Policy 23, 47

## DEC8

**Are these samples' genotypes usable without further checks?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN15783693; SAMN18559718; SAMN18559738

pass with concern (flag: DNA quality concern) and out of the default cohort

**Rationale**  
Moderate allele-balance shifts with one corroborating signal each (excess heterozygosity; Z heterozygosity in a female; other-allele reads at homozygous calls) and partial breadth. Independent review agreed for 115 and 272 and leaned to a note for 292 (low confidence)

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; investigations/breadth.py; calls.md "DNA quality"  
Policy 23, 39

## DEC9

**Do the 16 museum toepads and two mildly shifted samples need more than a note?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN35327847-SAMN35327862; SAMN18521678; SAMN35327839

pass with notes (DNA quality note)

**Rationale**  
Toepads show a damage-type transition excess among allele-imbalanced heterozygotes but ordinary heterozygosity against peers and little change in transversion-only heterozygosity or kinship; 242 and 411 have mild shifts with no corroboration. Independent review agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/substitutions.tsv; kinship/qc_comparisons.tsv; calls.md "DNA quality"  
Policy 23, 39

## DEC19

**How is identity recorded for pairs in which a mixed sample carries another bird's DNA?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN16824936; SAMN16824937; SAMN16824938; SAMN16824945; SAMN18520290; SAMN18520291; SAMN18521675

same_animal unsure, relationship uncertain, outcome not needed (the mixed member fails QC); no effect on SAMN16824938, SAMN18520290 or SAMN18520291

**Rationale**  
High KING with high discordance (0.05-0.26) is explained by shared DNA in a mixed sample; identity cannot be assessed. Independent review would record no relationship; outcome the same

**Evidence**  
pairs.tsv; kinship/samples_stats.tsv; calls.md "Mixed samples and identity"  
Policy 13, 23

## DEC20

**Which populations should analysts use?**

Other · Settled by an agent · 2026-12-21 · Affects species

Western Eurasia (193), Eastern Asia (105), Southwest China (bakeri) (21); 2 unassigned

**Rationale**  
The study's five autosomal clusters merged where they overlap on the report PCA (ACC4 with ACC5, ACC2 with ACC3); the east-west split is the major axis

**Evidence**  
P1:Results; P2 AncestryA5; pca/; calls.md "Populations"  
Policy 42

## DEC21

**Does the default cohort need thinning beyond first-degree pruning?**

Other · Settled by an agent · 2026-12-21 · Affects species

no: largest family component keeps at most four birds with up to three second-degree links; no extended family dominates

**Rationale**  
Family components reviewed after derivation

**Evidence**  
unrelated.tsv; pairs.tsv; calls.md "Default cohort"  
Policy 41, 14

## DEC23

**Under POLICY 56, are the genotypes of these five former reviewer failures (low mapping rate) usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-23 · Affects SAMN15783695; SAMN16824937; SAMN16824945; SAMN16824947; SAMN18521675

fail by judgement (low_quality yes, qc_basis judgement): SAMN15783695 mixed DNA (W-linked calls in a male); SAMN16824937 mixed DNA toward SAMN16824936; SAMN16824945 mixed DNA toward SAMN16824938; SAMN16824947 widespread allele-balance distortion with excess heterozygosity (cause not shown); SAMN18521675 mixed DNA toward SAMN18520290 with Z heterozygosity in a female

**Rationale**  
Genome-wide allele-balance distortion and heterozygote excess far outside clean BTO feathers or Heilongjiang nestlings on 26-27 of 27 autosomes, unchanged without transitions; corroborated by a specific in-cohort contributor (129, 137, 239), Z heterozygosity in a female (239) or W-linked calls in a male (117); 139 has no corroborating cause. Mapping rate is not the reason. Independent review (Fable) agreed on all five (high confidence) and advised the descriptive phrase for 139

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; kinship/pairs_stats.tsv; investigations/policy56_mapping.py; reviews.json; calls.md "POLICY 56 reassessment"  
Policy 23, 56

## DEC24

**Under POLICY 56, are the genotypes of SAMN18521658 (222, a 5.6x Xinjiang nestling, former reviewer failure for low mapping rate) usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-23 · Affects SAMN18521658

pass with notes (DNA quality note: shallow, low-complexity library with a damage-type transition excess among allele-imbalanced heterozygotes and a heterozygote deficit consistent with dropout; kinship ordinary at depth-appropriate filters)

**Rationale**  
Residual calls match the clean sample at the same depth; no sign of a second genome (female Z heterozygosity ordinary, no partner lean); kinship with its five Xinjiang site-mates and at dp6_gq20 ordinary, the low filtered-KING median reflecting the DP&gt;=8 tail of a 5.6x sample; the transition excess matches the toepads given notes ([DEC9](#dec9)) and the heterozygote deficit persists without transitions (dropout, not spurious transitions). Nearest alternative pass with concern considered and rejected. Independent review (Fable) gave pass with notes (low-moderate confidence); the lead draft had concern and was revised

**Evidence**  
kinship/samples_stats.tsv; kinship/pairs_stats.tsv; kinship/chromosome_stats.tsv; investigations/policy56_mapping.py; calls.md "POLICY 56 reassessment"  
Policy 23, 56, 39

## DEC25

**Under POLICY 56, are the genotypes of these nine former reviewer failures (low mapping rate only) usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-23 · Affects SAMN15783692; SAMN15783698; SAMN16824929; SAMN16824940; SAMN16824941; SAMN16824943; SAMN18521663; SAMN18521677; SAMN18521680

pass (low_quality no, qc_basis rule); the reviewer observation kept as flag: anomalous pattern in QC review (low mapping rate)

**Rationale**  
Residual data in line with depth-matched peers (the shortfall in filtered calls follows depth); allele balance, heterozygosity and homozygote other-allele reads within or at the edge of tissue- and depth-matched peers, skew above peers on 0-3 of 27 autosomes, no partner lean, ordinary Z (120) and W calls; mapping rate barely predicts distortion among clean samples. 132 and 133 sit at the upper edge for allele-balance shift without breadth; 121 has lower heterozygosity with ordinary allele balance (biological reading); 241 is the bird 237 leans toward, not the reverse. Independent review (Fable) agreed on all nine (132 and 133 moderate)

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; kinship/pairs_stats.tsv; investigations/policy56_mapping.py; reviews.json; calls.md "POLICY 56 reassessment"  
Policy 23, 56

## DEC10

**Which coordinates describe SAMN16824928 (143)?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMN16824928

use the authors' point 53.1644 N 158.4168 E (location_basis judgement)

**Rationale**  
The record point lies in the Sea of Okhotsk, about 530 km from the authors' point on Kamchatka, where this tagging series caught other adults

**Evidence**  
biosamples.tsv; P2:Metadata_Host.txt 143_CC_UNK_RUS_M; calls.md "Coordinates"  
Policy 9

## DEC11

**Which coordinates describe these three Chinese nestlings?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMN14427322; SAMN14427323; SAMN14427326

none: keep country only

**Rationale**  
Record and author coordinates disagree by 99 km (001, 002) and 16 km (005) with no entry error to explain it

**Evidence**  
biosamples.tsv; P2; calls.md "Coordinates"  
Policy 9

## DEC12

**Which paper generated the sheet runs not listed in the matching paper's per-sample table?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMN18521658; SAMN18521682; SAMN18559698; SAMN18559722; SAMN18559723; SAMN16824911

PRJNA614488 SAMN18521658 and SAMN18521682: P1 by sample_match; PRJNA973617 SAMN18559698, SAMN18559722 and SAMN18559723: P1 by sample_match (P2 lists their runs); SAMN16824911: thesis P3 by its Table S1

**Rationale**  
Naming scheme, provider and release date (222, 246); run accessions in the authors' metadata (252, 276, 277); thesis table row (148)

**Evidence**  
P1:Data and materials availability; P2; P3; P4; P5:Table S1; runs.tsv; calls.md "BioProject sources"  
Policy 2
