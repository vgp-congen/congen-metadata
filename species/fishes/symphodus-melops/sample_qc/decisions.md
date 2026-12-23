# *Symphodus melops* · Review decisions

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

**11 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC11](#dec11) | Sample type | Which passing wild fish form the default cohort, pruned for close relatives? | settled |
| [DEC1](#dec1) | QC or identity | Which sequences form the primary kinship and DNA-quality panel? | settled |
| [DEC7](#dec7) | QC or identity | Do GF23, GF28 and GF49 need a DNA quality outcome other than pass? | settled |
| [DEC8](#dec8) | QC or identity | Is ARD8's strongly negative F a DNA quality problem or a divergent individual? | settled |
| [DEC2](#dec2) | Other | How should filtered KING and IBS0 be read in this cohort? | settled |
| [DEC4](#dec4) | Other | Where did the 15 fish come from? | settled |
| [DEC5](#dec5) | Other | Can ST48's genotypes be used for ordinary population genomics? | settled |
| [DEC6](#dec6) | Other | Can ST41's genotypes be used for ordinary population genomics? | settled |
| [DEC10](#dec10) | Other | Which biological populations should the samples be assigned to? | settled |
| [DEC3](#dec3) | Metadata | Which paper generated the 15 sheet runs? | settled |
| [DEC9](#dec9) | Metadata | Which place applies to the Swedish GF fish whose record ecotype reads 'Southern Norway'? | settled |

## DEC11

**Which passing wild fish form the default cohort, pruned for close relatives?**

Sample type · Settled by an agent · 2026-12-22 · Affects species

All 13 candidates: ARD8, the ten GF fish, SM111 and ST43; ST48 fails and ST41 is a DNA quality concern; no separate links

**Rationale**  
No first-degree or duplicate pair ([DEC2](#dec2)); weaker uncertain ties cost no samples

**Evidence**  
unrelated.tsv; pairs.tsv; [DEC2](#dec2)  
Policy 14, 41

## DEC1

**Which sequences form the primary kinship and DNA-quality panel?**

QC or identity · Settled by an agent · 2026-12-22 · Affects species

Nuclear panel of chromosomes 1-23 (OX393525.1-OX393547.1); no sex-linked sequences assigned; OX393548.1 (MT) organellar; unplaced CANSXB01 scaffolds in the whole panel only

**Rationale**  
The genome note assigns 23 chromosomes and no sex chromosome; no sex-determination system is documented and no sheet fish records sex, so the panel is labelled nuclear and provisional

**Evidence**  
kinship/panel.json; P3; kinship/chromosome_stats.tsv; kinship/filters.md  
Policy 25, 44

## DEC7

**Do GF23, GF28 and GF49 need a DNA quality outcome other than pass?**

QC or identity · Settled by an agent · 2026-12-22 · Affects SAMN06046569; SAMN06046570; SAMN06046572

Pass with notes: mild excess allele-imbalanced heterozygotes and other-allele reads at homozygotes versus the other GF fish of the same lane; standard filters remove most

**Rationale**  
Consistent departures within the GF group (shift 0.11-0.14 vs 0.07-0.10, hom_mixed and c_hom about twice the group) but filtered heterozygosity only 2-6% above the group; independent reviewer agreed (GF23 and GF28 borderline)

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; calls.md DNA quality  
Policy 23, 39, 47

## DEC8

**Is ARD8's strongly negative F a DNA quality problem or a divergent individual?**

QC or identity · Settled by an agent · 2026-12-22 · Affects SAMN06046554

Neither: population structure of the only British Isles fish; pass, no divergent flag

**Rationale**  
Cleanest allele balance in the cohort; the study and P7 document the British Isles population and the North Sea break; distinct population, not divergence beyond population structure

**Evidence**  
kinship/samples_stats.tsv; D1; P7  
Policy 23, 27

## DEC2

**How should filtered KING and IBS0 be read in this cohort?**

Other · Settled by an agent · 2026-12-22 · Affects species

Three study populations dominate the scale: KING between Swedish GF fish and western Norwegian fish is -0.08 to -0.29 and between ARD8 and everyone -0.75 to -0.90. Clean GF-GF pairs sit at 0.01-0.05; GF23, GF28 and GF49 each read about 0.03 higher against every partner and ST41 and ST48 carry larger whole-row shifts from allele-balance distortion. After allowing for those shifts no pair is a credible first-degree relative or duplicate; the GF23/GF28/GF49 trio and the Stavanger pairs are uncertain, leaning weaker (record).

**Rationale**  
Full distribution within and between populations, depth and transversion sensitivity, directed shifts and whole-row shifts; independent reviewer agreed no first-degree pair

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/whole/; archive genomeark plink.eigenvec  
Policy 25, 34, 41

## DEC4

**Where did the 15 fish come from?**

Other · Settled by an agent · 2026-12-22 · Affects PRJNA354496

wild, by record and study description, for all 15

**Rationale**  
BioSamples record isol_growth_condt wild; the authors describe coastal sampling with fish pots; no farmed corkwing stock in any source, and translocated cleaner fish are themselves wild-caught

**Evidence**  
R isol_growth_condt; D1; P4  
Policy 19, 49

## DEC5

**Can ST48's genotypes be used for ordinary population genomics?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN06046596

No: fail by judgement, qc_problems 'widespread allele-balance distortion with excess heterozygous calls'

**Rationale**  
Against depth-, platform-, lane- and population-matched peers: balanced heterozygotes 0.32 vs 0.59-0.60, filtered F -0.70 vs -0.07/-0.01, low allele-balance tail 0.23, every partner shifted, on all chromosomes; admixture, diversity, depth, region, damage and ploidy do not explain it; independent reviewer agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/het_hist.tsv; kinship/chromosome_stats.tsv; kinship/pairs_stats.tsv; kinship/whole/; calls.md DNA quality  
Policy 23, 47

## DEC6

**Can ST41's genotypes be used for ordinary population genomics?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN06046589

Pass with concern: allele-balance distortion with excess heterozygous calls across chromosomes; check full-depth allele balance and a contamination estimate against ST43 and SM111

**Rationale**  
About a third of ST48's departure against the same peers (balanced heterozygotes 0.47 vs 0.59-0.60, shift 0.147 vs 0.066-0.072, F -0.25), on all chromosomes, same lane as ST48; only two clean peers and modest magnitude stop short of failure; independent reviewer agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/het_hist.tsv; kinship/chromosome_stats.tsv; calls.md DNA quality  
Policy 23, 47

## DEC10

**Which biological populations should the samples be assigned to?**

Other · Settled by an agent · 2026-12-22 · Affects species

Three: Skagerrak (southern Scandinavia, 10 GF fish), Western Norway (SM111, ST41, ST43, ST48), British Isles (ARD8)

**Rationale**  
The study's own population lists, the published western/southern and North Sea breaks, and our pipeline PCA and KING

**Evidence**  
D1; P4; P6; P7; populations.tsv  
Policy 42

## DEC3

**Which paper generated the 15 sheet runs?**

Metadata · Settled by an agent · 2026-12-22 · Affects PRJNA354496

P2 (Mattingsdal et al. 2020 Molecular Ecology), by sample match; P1, the BioProject-linked assembly paper, describes the project's genome-assembly sample

**Rationale**  
65 individual WGS samples match the paper's 65 libraries; the eight sample-code prefixes match the authors' population lists; same institution, platform family and library protocol; P1 and P2 full texts were not obtainable

**Evidence**  
D1; D2; D3; bioprojects.tsv  
Policy 2, 12

## DEC9

**Which place applies to the Swedish GF fish whose record ecotype reads 'Southern Norway'?**

Metadata · Settled by an agent · 2026-12-22 · Affects SAMN06046563-SAMN06046572

Sweden with the record coordinates; ecotype is the study's southern (Skagerrak) population label

**Rationale**  
geo loc name and coordinates agree on the Swedish Skagerrak coast; the study's own population list puts GF* in its southern population

**Evidence**  
R geo loc name; R lat lon; R ecotype; D1; P4  
Policy 9
