# *Sturnus vulgaris* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

**18 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC3](#dec3) | Data type | What data type is the 10x bird sv1000_unsw? | settled |
| [DEC4](#dec4) | Data type | Are the current genotypes of the 10x bird usable for ordinary population genomics? | settled |
| [DEC10](#dec10) | Data type | What are the type and data type of the 21 Deakin MiSeq birds? | settled |
| [DEC11](#dec11) | Data type | Does bird 715's mix of fragment and 3 kb libraries change its data type? | settled |
| [DEC1](#dec1) | QC or identity | How should kinship be calibrated in this species? | settled |
| [DEC2](#dec2) | Other | Which sequences form the primary panel and which are sex-linked? | settled |
| [DEC5](#dec5) | Other | Are the current genotypes of uk02_nwc usable for ordinary population genomics? | settled |
| [DEC6](#dec6) | Relatedness | How are au09_mun and au16_mun related? | settled |
| [DEC7](#dec7) | Relatedness | How are au17_mun and au28_mun related? | settled |
| [DEC8](#dec8) | Other | Does the Munglinup sample over-represent one extended family? | settled |
| [DEC9](#dec9) | Other | What is the origin of bird 715, the vNA genome individual? | settled |
| [DEC16](#dec16) | Other | Which state is the Lemon Tree site in? | settled |
| [DEC17](#dec17) | Other | What is the recorded sex of sv1000_unsw? | settled |
| [DEC18](#dec18) | Other | Which biological populations do the samples form? | settled |
| [DEC12](#dec12) | Metadata | Which paper generated the Hofmeister batch (au01-08, us01-08, uk01-08)? | settled |
| [DEC13](#dec13) | Metadata | Which paper generated the six New Zealand genomes? | settled |
| [DEC14](#dec14) | Metadata | Which paper generated the bird 715 reads? | settled |
| [DEC15](#dec15) | Metadata | Are au31_mun's recorded coordinates its provenance? | settled |

## DEC3

**What data type is the 10x bird sv1000_unsw?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN18145494

WGS: 10x (one sheet run, whole-genome Chromium linked reads). The reviewer missingness reasons (REV1 fail, REV2 and REV3 accepted f_miss flags) are therefore not counted and the rule result is a pass.

**Rationale**  
paper methods and ENA design description name Chromium Genome linked reads for this run

**Evidence**  
P4 Appendix S2; D3 SRX10301361 DESIGN_DESCRIPTION; D2; reviews.json  
Policy 11, 32, 54

## DEC4

**Are the current genotypes of the 10x bird usable for ordinary population genomics?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN18145494

Pass with a DNA quality note. Its missing genotypes (F_MISS 0.21) are REF calls left uncalled at full depth: missing rate 21% where ALT is rare in other birds and 0.8% where ALT is near fixed, and within frequency bins its heterozygote share matches peers once those are counted as REF. This explains its filtered F of -0.12, het_ratio 1.13 and raised hom-ALT rate. Read-level and allele-balance diagnostics are ordinary and its KING row is ordinary.

**Rationale**  
genotype-dependent missingness explains the excess heterozygosity; called genotypes ordinary

**Evidence**  
investigations/missing_by_af.py; kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/chromosome_stats.tsv; independent review (calls.md DNA quality)  
Policy 23, 47, 50

## DEC10

**What are the type and data type of the 21 Deakin MiSeq birds?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN04197005-SAMN04197028

wild (record: field localities at the Western Australian range edge, death dates 2003-2006, liver), WGS (random shotgun survey with genome-wide nuclear coverage). All fail QC on depth and missingness and have insufficient kinship information. Their source paper is not identified (candidate P6 not obtained).

**Rationale**  
records and pipeline coverage; source paper unavailable

**Evidence**  
R records; BP PRJNA214891; qc_report.tsv covered_bases; D1; D2; P1 Appendix 1; P6 (not obtained)  
Policy 19, 11, 25

## DEC11

**Does bird 715's mix of fragment and 3 kb libraries change its data type?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN04029017

WGS. P4 reports fragment and 3 kb libraries (39x and 35x); the sheet has two libraries at about 320 bp (47.6 Gb) and three at about 800 bp (64.2 Gb), and which runs are the 3 kb libraries is not recorded. Neither preparation clearly dominates, so the mixed default applies. No reviewer call depends on it.

**Rationale**  
mixed WGS libraries, no clear dominance

**Evidence**  
P4 Appendix S4; runs.tsv; D2  
Policy 11

## DEC1

**How should kinship be calibrated in this species?**

QC or identity · Settled by an agent · 2026-12-21 · Affects species

Calibrate within populations. Unrelated pairs within the outbred UK, New York, New Zealand and eastern/southern Australian samples sit at filtered KING about -0.04 to 0.035 with k0 near 0.9; between-continent pairs are negative. Munglinup (Western Australian range edge, bottlenecked, F 0.09-0.22) has elevated background: against Munglinup allele frequencies its unrelated-looking pairs sit at KING -0.05 to 0.05 (k0 0.85-1.18), with a continuum of 0.04-0.09 below two stand-out pairs (0.172, 0.127). One whole-row shift: uk02_nwc (SAMN33443923), raised against every partner with allele-balance distortion ([DEC5](#dec5)). The 10x bird SAMN18145494 has an ordinary KING row despite uncalled REF genotypes. The 21 MiSeq birds (about 0.1x) have no filtered calls and cannot be assessed. No first-degree pair and no duplicate is supported.

**Rationale**  
filtered KING with IBS0, k0 and opposite counts by population; Munglinup background run; depth and Tv sensitivity

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; Munglinup background run (calls.md Kinship); P1 Appendix 1  
Policy 25, 34

## DEC2

**Which sequences form the primary panel and which are sex-linked?**

Other · Settled by an agent · 2026-12-21 · Affects species

Primary: chromosomes 1-39 and five unlocalized scaffolds assigned to autosomes. Sex-linked: Z (CM125342.1) and W (CM125341.1 plus six unlocalized W scaffolds; JBQCBZ010000104.1 has no QC SNP but its ID is in the VCF header). No organellar sequence. Cohort check fits ZW: six birds (au05, au12, au23, S_BAD_002, 007, 008) have Z at half autosomal depth, low Z heterozygosity and W called at most sites; all three New Zealand females by library name are among them and the three New Zealand males are not.

**Rationale**  
assembly sequence report and Z/W depth and heterozygosity by recorded sex

**Evidence**  
D1; kinship/panel.json; kinship/chromosome_stats.tsv; kinship/sex.tsv; kinship/filters.md  
Policy 25, 44

## DEC5

**Are the current genotypes of uk02_nwc usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN33443923

Pass with concern. Against UK, batch-1 and depth-matched peers it is the cohort maximum for allele-balance shift and both tails, mid-balance deficit, minor-allele reads at homozygous calls (hom_mixed, vis_homref, c_hom), with about 6% excess heterozygosity on nearly all chromosomes and kinship raised against every partner; lower-depth peers show none of the homozygote-read signals. Consistent with low-level mixed DNA, but untested at read level. Next check: a read-level contamination estimate from the BAM against UK peers.

**Rationale**  
coherent genome-wide departure from appropriate peers, no regional or depth explanation, cause unconfirmed

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/chromosome_stats.tsv; kinship/pairs_stats.tsv; independent review (calls.md DNA quality)  
Policy 23, 47

## DEC6

**How are au09_mun and au16_mun related?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN33331017; SAMN33331024

Uncertain, leaning second degree (cohort_effect record, both kept). KING 0.172 is near the first-degree boundary, but IBS0 and k0 against Munglinup frequencies (k0 0.50) are about half the background, not the quarter expected for full siblings, and parent-offspring is excluded; inbreeding (F 0.20-0.22) in a bottlenecked population can add sharing. The pipeline reviewers' acceptance rests on a PLINK cutoff (0.179).

**Rationale**  
IBS0 and k0 against a Munglinup background with depth and Tv sensitivity

**Evidence**  
kinship/pairs_stats.tsv; Munglinup background run (calls.md Kinship); P1 Appendix 1; reviews.json  
Policy 41, 25

## DEC7

**How are au17_mun and au28_mun related?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN33331025; SAMN33331036

More distant relative (second degree), cohort_effect record, both kept.

**Rationale**  
KING 0.127, IBS0 and k0 (0.45) about half the Munglinup background

**Evidence**  
kinship/pairs_stats.tsv; Munglinup background run (calls.md Kinship)  
Policy 41, 25

## DEC8

**Does the Munglinup sample over-represent one extended family?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN33331017; SAMN33331019; SAMN33331024; SAMN33331025; SAMN33331036; SAMN33331037; SAMN33331039; SAMN33331040; SAMN33331041

No thinning. Apart from the two pairs in [DEC6](#dec6) and [DEC7](#dec7) (which share no bird), Munglinup links form a continuum of KING 0.04-0.09 spread over most of the nine birds, without a single family hub; this is elevated background in a bottlenecked range-edge population. All nine stay candidates.

**Rationale**  
continuum of weak links across the site, no hub family

**Evidence**  
kinship/pairs_stats.tsv; Munglinup background run; P1 Appendix 1  
Policy 41, 14

## DEC9

**What is the origin of bird 715, the vNA genome individual?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN04029017

wild (paper): "an adult male (Sturnus vulgaris; bird ID 715) collected from North America", provided by the USDA National Wildlife Research Center. A strict reading could give wild (possible) because the provider holds birds and the statement is brief; no source suggests captive-bred starlings. No locality.

**Rationale**  
paper states collection from the introduced North American population

**Evidence**  
P4 Appendix S4; D4 PRJNA293892 Provider; D5  
Policy 19, 9

## DEC16

**Which state is the Lemon Tree site in?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN33443906; SAMN33443907; SAMN33331034

Unresolved: P1 Table S1 and one record ecotype say New South Wales, but the recorded point (27.79 S, 151.28 E) and P1 Fig. 1a put the site at Lemontree, Queensland. Keep the locality and the point, leave the state out, explain in location_notes.

**Rationale**  
sources disagree on state; point consistent with the paper map

**Evidence**  
P1 Table S1 and Fig. 1a; R lat_lon and ecotype  
Policy 9

## DEC17

**What is the recorded sex of sv1000_unsw?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN18145494

Male, from P4 ("juvenile male"); the BioSample and ENA title say female. The genotypes agree with male (Z at autosomal depth, Z heterozygosity like other males). Recorded in kinship/sex.tsv with the conflict.

**Rationale**  
paper plus Z depth and heterozygosity

**Evidence**  
P4 Appendix S2; D3; kinship/chromosome_stats.tsv; kinship/filters.md  
Policy 44

## DEC18

**Which biological populations do the samples form?**

Other · Settled by an agent · 2026-12-21 · Affects species

Five: UK native range (8), North America (New York, 8), Australia eastern and southern range (25, with east-south and Tasmanian substructure), Western Australia range edge (Munglinup, 9) and New Zealand (6). Unassigned: bird 715 (labelled North American but genetically with the UK birds) and the 21 MiSeq birds (no usable genotypes).

**Rationale**  
published groupings (P1, P3) and report PCA and kinship structure

**Evidence**  
P1 Introduction, Fig. 1a and Discussion; P3; BP PRJNA1165315; pca/pca.tsv; kinship/pairs_stats.tsv  
Policy 42

## DEC12

**Which paper generated the Hofmeister batch (au01-08, us01-08, uk01-08)?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA938765

P2 (Hofmeister et al.), linked by the BioProject and confirmed by P1's data statement; read through its preprint P3 because P2 was not obtained.

**Rationale**  
BioProject link, P1 data statement, author preprint

**Evidence**  
BP PRJNA938765; P1 Data Availability; P3; P2 (not obtained)  
Policy 2, 12

## DEC13

**Which paper generated the six New Zealand genomes?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA1165315

P5 (Thompson et al. 2025), linked by the BioProject, whose description says the data were generated for New Zealand caught birds; the authors' code [D6] uses these S_BAD birds. P5 itself was not obtained.

**Rationale**  
BioProject link and author code deposit

**Evidence**  
BP PRJNA1165315; D6; P5 (not obtained)  
Policy 2, 12

## DEC14

**Which paper generated the bird 715 reads?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA293892

P4 by sample match: its Appendix S4 describes sequencing bird 715 (fragments and 3 kb libraries) and its data statement gives the assembly GCF_001447265.1 built from this BioProject; coverage and insert sizes do not match exactly.

**Rationale**  
bird ID, sex, platform, libraries, assembly accession chain

**Evidence**  
P4 Appendix S4 and Data availability; D5; runs.tsv  
Policy 2

## DEC15

**Are au31_mun's recorded coordinates its provenance?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMN33331039

No. The record point (33.3839 S, 115.7437 E) is about 470 km west of Munglinup, where the ecotype and P1 Table S1 place the bird; no entry error explains it. Keep Munglinup, Western Australia without coordinates.

**Rationale**  
point conflicts with the stated locality and the paper

**Evidence**  
R ecotype and lat_lon; P1 Table S1  
Policy 9
