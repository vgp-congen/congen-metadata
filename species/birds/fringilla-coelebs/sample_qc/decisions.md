# *Fringilla coelebs* · Review decisions

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

**9 current decisions** · 1 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC2](#dec2) | QC or identity | Should the 15 La Palma chaffinches, recorded as Fringilla coelebs palmae, be treated as another species (Canary Islands chaffinch, Fringilla canariensis), as genetically divergent members of F. coelebs, or as an ordinary F. coelebs population? | open |
| [DEC3](#dec3) | Duplicates | Are CHASE3 (SAMN16094453) and CHASE8 (SAMN16094458) the same animal, and which copy is kept? | settled |
| [DEC5](#dec5) | Data type | What data type is the sheet run of SAMN16636146? | settled |
| [DEC8](#dec8) | Sample type | Which passing wild birds form the default cohort, pruned for close relatives? | settled |
| [DEC1](#dec1) | Relatedness | How are kinship statistics calibrated in this cohort, and which relationships can be read? | settled |
| [DEC4](#dec4) | Relatedness | Which La Palma pairs are likely first-degree relatives, and which are weaker ties? | settled |
| [DEC6](#dec6) | Other | Where did the sequenced birds come from? | settled |
| [DEC7](#dec7) | Other | Are the genotypes of the 24 WGS birds suitable for ordinary population genomics? | settled |
| [DEC9](#dec9) | Other | Which biological populations do the birds belong to? | settled |

## DEC2

**Should the 15 La Palma chaffinches, recorded as Fringilla coelebs palmae, be treated as another species (Canary Islands chaffinch, Fringilla canariensis), as genetically divergent members of F. coelebs, or as an ordinary F. coelebs population?**

QC or identity · Open by an agent · 2026-12-22 · Affects SAMN16094436-SAMN16094450

interim: not another species: NCBI Taxonomy, the records and the source paper P1 place palmae in F. coelebs, so other_problem stays none and the birds keep their QC pass with the note recorded subspecies: palmae. Because they are set apart far beyond ordinary population structure (filtered heterozygosity 0.034-0.040 against 0.216-0.219 in Segovia; mean Fst 0.44 [P3:Table 1]) and Birds of the World 2022 (cited by P3) and P5 place the Canary Islands lineage in a separate species, they carry flag: genetically divergent (another species or a highly structured population) and stay out of the default cohort, which becomes Segovia-only. A human should decide which taxonomy the project follows; if F. canariensis, these 15 fail as other species: Fringilla canariensis; if F. coelebs sensu lato, the flag is removed and up to 13 La Palma birds join the cohort.

**Rationale**  
Taxonomic authorities disagree; strong genetic separation; naming authority (NCBI) keeps palmae in F. coelebs

**Evidence**  
D1; P1; P2:Table S3; P3; P5; kinship/samples_stats.tsv; kinship/pairs_stats.tsv; calls.md (Species identity of the La Palma birds)  
Policy 27, 28, 48

## DEC3

**Are CHASE3 (SAMN16094453) and CHASE8 (SAMN16094458) the same animal, and which copy is kept?**

Duplicates · Settled by an agent · 2026-12-22 · Affects SAMN16094453; SAMN16094458

Same genome (same_animal yes), records compatible; keep SAMN16094453, SAMN16094458 fails as duplicate of SAMN16094453.

**Rationale**  
Filtered KING 0.4987, 1 opposite homozygote in 78266 joint sites, discordance 0.0036, shared heterozygotes 99.8%; both male Segovia birds from the same site, collector and study; different field IDs (16-100, 18-816) and MNCN IDs, history undocumented (POLICY 51); 453 has higher depth

**Evidence**  
kinship/pairs_stats.tsv; R; P2:Table S3; P3:Table S1; calls.md (CHASE3 and CHASE8)  
Policy 13, 22, 34, 51

## DEC5

**What data type is the sheet run of SAMN16636146?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN16636146

non-WGS: Hi-C/Chicago; the sample fails QC and is left out of kinship.

**Rationale**  
Sheet run SRR12998621 is the Dovetail Chicago proximity-ligation library of the P4 assembly specimen

**Evidence**  
D2 (SRX9450047); P4:Supplementary Methods; runs.tsv  
Policy 4, 24

## DEC8

**Which passing wild birds form the default cohort, pruned for close relatives?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMN16094436-SAMN16094459; SAMN16636146

The 8 distinct Segovia genomes (SAMN16094451-SAMN16094457, SAMN16094459). They show no relationships beyond the background. The 15 La Palma birds are withheld by the divergence flag while [DEC2](#dec2) is open. SAMN16094458 fails as a duplicate of SAMN16094453 and SAMN16636146 fails as non-WGS. No selection.tsv changes.

**Rationale**  
Derived by derive.py from samples.tsv and pairs.tsv; reviewed for family structure and coverage

**Evidence**  
unrelated.tsv; pairs.tsv; [DEC2](#dec2); [DEC3](#dec3); [DEC4](#dec4)  
Policy 14, 41

## DEC1

**How are kinship statistics calibrated in this cohort, and which relationships can be read?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN16094436-SAMN16094459

Calibrate within each population. The cohort is two strongly differentiated populations (La Palma, 15 birds; Segovia, 9), so between-population filtered KING is meaningless (-3.8 to -4.8) and every within-population reading uses its own background. La Palma unrelated pairs sit at filtered KING about -0.09 to 0.04 (median -0.017) with k0 near 1 on La Palma allele frequencies (median 1.003); Segovia pairs at -0.015 to 0.010 (median -0.006). Parent-offspring reads KING 0.23-0.26 with almost no opposite homozygotes (k0 0.006-0.016); second-degree ties read KING 0.076-0.157 with k0 0.36-0.75; a same-genome pair reads KING 0.499 with 1 opposite homozygote. Readings are stable at dp6, dp10, strict and transversion-only settings and on the whole panel. No whole-row shifts; every bird has 23 scorable partners.

**Rationale**  
Two-population cohort; within-population backgrounds; known-relationship patterns consistent

**Evidence**  
kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/comparison_groups.tsv; La Palma background run (calls.md, Kinship calibration)  
Policy 25, 34

## DEC4

**Which La Palma pairs are likely first-degree relatives, and which are weaker ties?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN16094438; SAMN16094439; SAMN16094441; SAMN16094442; SAMN16094443; SAMN16094444; SAMN16094447

CHAFU9 (SAMN16094444) is parent or offspring of CHAFU3 (SAMN16094438) and CHAFU6 (SAMN16094441): close relative, separate. CHAFU4-CHAFU12 (SAMN16094439-SAMN16094447) is second-degree (more distant relative, record). CHAFU8-CHAFU9 (SAMN16094443-SAMN16094444) is uncertain between full and half siblings and leans second-degree (record). A tier of weaker ties at KING 0.076-0.090 (CHAFU3-CHAFU6, CHAFU3-CHAFU8, CHAFU6-CHAFU8, CHAFU4-CHAFU7, CHAFU7-CHAFU12) is recorded. If the La Palma birds rejoin the cohort, dropping CHAFU9 resolves both separate links.

**Rationale**  
IBS0 near zero for the two parent-offspring pairs; k0 0.36-0.46 for the two intermediate pairs; family consistency (three males cannot share one offspring; CHAFU8's ties to CHAFU9's relatives fit a half-sibling)

**Evidence**  
kinship.html; kinship/pairs_stats.tsv; La Palma background run; chromosome_stats.tsv (Z); calls.md (La Palma relationships)  
Policy 25, 34, 41

## DEC6

**Where did the sequenced birds come from?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN16094436-SAMN16094459; SAMN16636146

All 25 are wild: the 24 PRJNA661201 birds were mist-netted and blood-sampled in natural populations at Segovia and on La Palma (P1, P2:Table S3, records breed wild); SAMN16636146 was a female captured at Torreiglesias, Segovia (P4).

**Rationale**  
Source papers describe field capture of these individuals; no captive alternative

**Evidence**  
P1:STAR Methods; P2:Table S3; P3:Methods; P4:Materials and Methods; R  
Policy 19

## DEC7

**Are the genotypes of the 24 WGS birds suitable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN16094436-SAMN16094459

All pass without notes. Every diagnostic sits inside its population's range: allele-balance shift, tails, private and shared allele balance, homozygote other-read measures, Ti/Tv and C&gt;T among skewed and private heterozygotes, transversion sensitivity. The highest La Palma values (CHAFU12 SAMN16094447: ab_shift 0.0285, c_hom 0.0030) are small, rest on few reads and match other 14x birds. Pipeline F (0.71-0.73 La Palma, -0.21 to -0.28 Segovia) reflects the two populations against cohort-wide allele frequencies; within La Palma, filtered F on La Palma frequencies is -0.10 to 0.07.

**Rationale**  
Comparison within population groups; no widespread anomaly

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/substitutions.tsv; kinship/hom_bins.tsv; calls.md (DNA quality)  
Policy 23, 47

## DEC9

**Which biological populations do the birds belong to?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN16094436-SAMN16094459; SAMN16636146

Two populations: La Palma (15 birds, Canary Islands; see [DEC2](#dec2) for its taxonomic status) and Iberian mainland, Segovia (10 birds including the assembly specimen SAMN16636146 from Torreiglesias). They are strongly differentiated (mean Fst 0.44, P3) and island versus mainland (P1).

**Rationale**  
Published island and continental groups and strong genetic separation

**Evidence**  
P1; P3:Table 1; kinship/pairs_stats.tsv; populations.tsv  
Policy 42
