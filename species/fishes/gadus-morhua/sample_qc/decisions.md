# *Gadus morhua* · Review decisions

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

**10 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC10](#dec10) | Duplicates | Are Sample_1 (2016 submission) and Sample_1_NEAC (2018 submission) the same fish? | settled |
| [DEC8](#dec8) | Sample type | What sample type are the National cod breeding programme fish? | settled |
| [DEC1](#dec1) | QC or identity | Which chromosomes form the primary panel for kinship, DNA quality and PCA? | settled |
| [DEC2](#dec2) | Relatedness | How do filtered KING and IBS0 separate relationships in this cohort? | settled |
| [DEC3](#dec3) | Other | Are the genotypes of the 79 Þistilfjörður fish (one sequencing batch) usable for ordinary population genomics? | settled |
| [DEC4](#dec4) | Other | Are the genotypes of RIS_27 usable for ordinary population genomics? | settled |
| [DEC5](#dec5) | Other | Do RIS_28 and TVE1105170101 need investigation before use? | settled |
| [DEC6](#dec6) | Other | Is GOM0907020 usable for ordinary population genomics? | settled |
| [DEC7](#dec7) | Other | Do the milder allele-balance shifts of Sample_494_NEAC, LOF1408003, TWI1307007 and 3080Ice affect use? | settled |
| [DEC9](#dec9) | Metadata | Can coordinates be given for fish of the TWI1307, LOF1106 and LOF1103 sampling events? | settled |

## DEC10

**Are Sample_1 (2016 submission) and Sample_1_NEAC (2018 submission) the same fish?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMEA104694532; SAMEA3878038

No: two different, unrelated fish; both kept

**Rationale**  
Shared sample number only; filtered KING -0.017 with IBS0 0.0157 (unrelated background)

**Evidence**  
pairs.tsv; kinship/pairs_stats.tsv; record names  
Policy 13, 22

## DEC8

**What sample type are the National cod breeding programme fish?**

Sample type · Settled by an agent · 2026-12-21 · Affects PRJEB12803

bred line (paper basis) for all 104; the 43 NEAC x NCC offspring carry flag: NEAC x NCC cross (breeding programme); NEAC/NCC fish carry a note of their stock origin; provenance Norway (country of the base-population founders) with a location note

**Rationale**  
BioProject description and P3: fish of the National cod breeding programme (Nofima), second generation produced in captivity; an aquaculture breeding nucleus is a bred line; the crosses are deliberate between-origin crosses within the line (SPEC 6.1.2 rule 1). Independent reviewer agreed

**Evidence**  
[BP(PRJEB12803)]; P3 Methods and Supplementary File 8; record names  
Policy 19, 20, 9

## DEC1

**Which chromosomes form the primary panel for kinship, DNA quality and PCA?**

QC or identity · Settled by an agent · 2026-12-21 · Affects species

Primary panel = the 18 chromosomes 3-6, 8-10 and 13-23 (autosomal mode). Chromosome 11 (LR633953.1, carrying the 9 kb male-specific region) is the sex chromosome; chromosomes 1, 2, 7 and 12 (large polymorphic inversions) are left unassigned and appear in the whole-panel comparison only

**Rationale**  
XX/XY with a small Y-specific region on LG11 (P3); the four supergene inversions differ between ecotypes and would dominate kinship, heterozygosity and PCA, and the source studies exclude them for structure analyses (P4, P6)

**Evidence**  
P3; P4; P6; P8; archive/api/ncbi/gadmor_datasets_sequence_reports_GCA_902167405.1.json; kinship/filters.md; kinship/chromosome_stats.tsv  
Policy 25, 44

## DEC2

**How do filtered KING and IBS0 separate relationships in this cohort?**

Relatedness · Settled by an agent · 2026-12-21 · Affects species

Breeding programme (PRJEB12803): a first-degree mode at KING 0.20-0.34 with IBS0 0.0014-0.0055 = close relative; 0.16-0.20 uncertain, called individually; a second-degree tail at 0.10-0.16 (IBS0 0.005-0.009) = more distant relative; below 0.10 background of a closed population. Wild groups: no relatives; clean wild groups reach at most about 0.03; pairs at 0.05-0.16 all involve fish with allele-balance distortion ([DEC3](#dec3)-[DEC7](#dec7)) and are artefact. The 79 Þistilfjörður fish cannot be assessed (median pair KING 0.126 from shared spurious heterozygotes)

**Rationale**  
KING/IBS0 distribution by group, dp6/dp10 and transversion sensitivity, whole-row shifts (Þistilfjörður batch; GOM0907020 and Sample_164_NEAC negative rows from low genotype depth and inbreeding); independent reviewer agreed

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; calls.md (Kinship calibration)  
Policy 25, 34, 41

## DEC3

**Are the genotypes of the 79 Þistilfjörður fish (one sequencing batch) usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN16170834; SAMN16170835; SAMN16170836; SAMN16170837; SAMN16170838; SAMN16170839; SAMN16170842; SAMN16170843; SAMN16170844; SAMN16170845; SAMN16170846; SAMN16170847; SAMN16170848; SAMN16170849; SAMN16170850; SAMN16170851; SAMN16170852; SAMN16170853; SAMN16170854; SAMN16170855; SAMN16170856; SAMN16170858; SAMN16170859; SAMN16170860; SAMN16170861; SAMN16170862; SAMN16170863; SAMN16170864; SAMN16170865; SAMN16170866; SAMN16170867; SAMN16170868; SAMN16170869; SAMN16170870; SAMN16170871; SAMN16170872; SAMN16170873; SAMN16170874; SAMN16170875; SAMN16170876; SAMN16170877; SAMN16170878; SAMN16170879; SAMN16170880; SAMN16170881; SAMN16170882; SAMN16170883; SAMN16170884; SAMN16170885; SAMN16170886; SAMN16170887; SAMN16170888; SAMN16170889; SAMN16170890; SAMN16170892; SAMN16170893; SAMN16170894; SAMN16170895; SAMN16170896; SAMN16170897; SAMN16170898; SAMN16170899; SAMN16170900; SAMN16170901; SAMN16170902; SAMN16170905; SAMN16170906; SAMN16170907; SAMN16170908; SAMN16170909; SAMN16170910; SAMN16170911; SAMN16170913; SAMN16170914; SAMN16170915; SAMN16170916; SAMN16170917; SAMN16170919; SAMN16170921

Fail by judgement, all 79: excess heterozygosity with widespread allele-balance distortion across the sequencing batch. Cause unresolved

**Rationale**  
Every fish lies outside all other groups on allele balance (ab_shift, low tail), filtered F -0.23 to -0.08 vs +0.05 to +0.14 for the same study's south-coast fish, rising other-allele reads at homozygotes, on all chromosomes, with batch-wide spurious relatedness (median KING 0.126); biology, depth and a single region fit poorly; no further check would make these calls usable. Independent reviewer agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; kinship/pairs_stats.tsv; kinship/qc_comparisons.tsv; P1 Molecular analysis; reviews.json; calls.md (DNA quality)  
Policy 23, 47

## DEC4

**Are the genotypes of RIS_27 usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN17207308

Fail by judgement: excess heterozygosity with widespread allele-balance distortion

**Rationale**  
35% more heterozygotes than its 17 ordinary group peers on joint sites, filtered F -0.24, allele-balance shift and low tail as severe as the failed Þistilfjörður batch, on every chromosome, with KING 0.13 to that batch from another lab; independent reviewer agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; kinship/pairs_stats.tsv; calls.md (DNA quality)  
Policy 23, 47

## DEC5

**Do RIS_28 and TVE1105170101 need investigation before use?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN17207307; SAMEA4984633

Pass with concern for both: excess allele-imbalanced heterozygotes; check allele fractions at confidently homozygous sites in the full reads against peers before use

**Rationale**  
The same signature as [DEC3](#dec3)/[DEC4](#dec4) at about half strength (14-15% excess heterozygotes, allele-balance shift about 3x peers, raised other-allele reads at homozygotes, every chromosome, KING 0.07-0.09 to the failed batch); filtered heterozygosity is less distorted, so a read-level check could settle use. Independent reviewer agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; kinship/pairs_stats.tsv; calls.md (DNA quality)  
Policy 23, 47

## DEC6

**Is GOM0907020 usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA117628968

Pass with concern: low depth at called genotypes and few proper pairs; check insert sizes and pairing in the BAM and compare genotypes at matched depth before use

**Rationale**  
60% proper pairs (peers &#126;93%), median genotype depth 4 at a mean depth of 9.2, 6,845 filtered calls (peers &#126;45,000), F unstable across filters; P5 retained 14 of 15 GOM fish (which one was dropped is not stated). Independent reviewer agreed

**Evidence**  
qc_report.tsv; kinship/samples_stats.tsv; P5 Table 1; reviews.json; calls.md (DNA quality)  
Policy 23

## DEC7

**Do the milder allele-balance shifts of Sample_494_NEAC, LOF1408003, TWI1307007 and 3080Ice affect use?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA104694560; SAMEA117628929; SAMEA7588001; SAMN16170974

Pass with a DNA quality note (mild excess of allele-imbalanced heterozygotes; heterozygosity ordinary after filters)

**Rationale**  
Allele-balance shift about twice the comparison group but heterozygote counts within 10% of peers and filtered F inside the group range; independent reviewer agreed. Sample_164_NEAC (low heterozygosity, ordinary allele balance) is a plain pass

**Evidence**  
kinship/samples_stats.tsv; calls.md (DNA quality)  
Policy 23, 39

## DEC9

**Can coordinates be given for fish of the TWI1307, LOF1106 and LOF1103 sampling events?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMEA117628901; SAMEA117628903; SAMEA117628905; SAMEA117628906; SAMEA117628908; SAMEA117628912; SAMEA117628913; SAMEA117628915; SAMEA117628919; SAMEA117628921; SAMEA117628922; SAMEA117628923; SAMEA117628926; SAMEA7587993; SAMEA7587994; SAMEA7587995; SAMEA7587996; SAMEA7588001; SAMEA7588002; SAMEA7588003; SAMEA7588004; SAMEA7588005; SAMEA7588006; SAMEA7588011; SAMEA7588012; SAMEA7588013; SAMEA7588014; SAMEA7588015; SAMEA7588016; SAMEA7588022

Yes: the site coordinates P8 Supplementary Table 4 gives for other specimens of the same sampling event (TWI1307 49.68, -54.80; LOF1106 68.07, 13.69; LOF1103 68.07, 13.58), with a location note that they mark the event site

**Rationale**  
Same research group and specimen series (site + year-month code); four TWI1307 specimens in P8 are demonstrably sheet fish (identical IDs and read counts); P8 gives one point per event

**Evidence**  
P8 Supplementary Table 4; P6 Table S2; P5 Supplementary data; papers_notes.md  
Policy 9
