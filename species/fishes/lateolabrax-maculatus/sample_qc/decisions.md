# *Lateolabrax maculatus* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

**19 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC19](#dec19) | Duplicates | Are the two BSA pools duplicates, as the reviewers' accepted king:duplicate proposal says? | settled |
| [DEC3](#dec3) | Data type | Which paper generated the PRJNA506801 Hi-C run? | settled |
| [DEC4](#dec4) | Data type | Is a source paper known for the BSA pools (PRJNA625614) and the Shanghai Ocean University genome survey (PRJNA320912)? | settled |
| [DEC12](#dec12) | Data type | Are the PRJNA625614 samples pools, and what is their sample type? | settled |
| [DEC14](#dec14) | Data type | What are the data type and sample type of the Hi-C sample? | settled |
| [DEC5](#dec5) | Sample type | What is the sample type of the 95 PRJNA701455 fish from the 13 sites other than Shenzhen? | settled |
| [DEC6](#dec6) | Sample type | What are the sample type and provenance of the five Shenzhen fish? | settled |
| [DEC9](#dec9) | Sample type | What are the sample type and provenance of the Xiamen Bay genome fish? | settled |
| [DEC13](#dec13) | Sample type | What is the sample type of the Shanghai Ocean University testis fish? | settled |
| [DEC16](#dec16) | QC or identity | How do kinship statistics calibrate in this species and are any pairs related? | settled |
| [DEC18](#dec18) | QC or identity | Do the reviewers' accepted heterozygosity flags on WZ1 and ZS19 indicate a DNA quality problem? | settled |
| [DEC7](#dec7) | Other | Are the two sheet libraries of SAMN07654063 ordinary WGS or mate-pair WGS? | settled |
| [DEC8](#dec8) | Other | Are the current genotypes of SAMN07654063 usable for ordinary population genomics? | settled |
| [DEC10](#dec10) | Other | Are the genotypes of YT15 usable for ordinary population genomics? | settled |
| [DEC11](#dec11) | Other | Do TS23, FC26 and FC29, next in the allele-depth tail, need more than a pass? | settled |
| [DEC15](#dec15) | Relatedness | Which chromosomes form the kinship panel and how is sex linkage handled? | settled |
| [DEC17](#dec17) | Other | Which populations should be proposed? | settled |
| [DEC1](#dec1) | Metadata | Which paper generated the PRJNA701455 runs? | settled |
| [DEC2](#dec2) | Metadata | Which paper generated the PRJNA407434 runs? | settled |

## DEC19

**Are the two BSA pools duplicates, as the reviewers' accepted king:duplicate proposal says?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN14603947; SAMN14603948

No: different fish of one full-sib family in each pool; outcome not needed (both fail as pools)

**Rationale**  
The ENA design text gives two disjoint sets of 24 siblings; a high PLINK KING between two pools of one family is expected

**Evidence**  
D1 (SRX8121108, SRX8121109); plink.king; reviews.json; calls.md (BSA pools)  
Policy 13, 22

## DEC3

**Which paper generated the PRJNA506801 Hi-C run?**

Data type · Settled by an agent · 2026-12-21 · Affects PRJNA506801

Chen et al. 2019 Frontiers in Genetics (P2), link sample_match

**Rationale**  
Hi-C from muscle with the paper's exact storage wording, same SRA submitter account as the genome libraries, matching platform and volume, OUC co-authors

**Evidence**  
P2 (Methods, Data); D1 (SRX5058818, SRX3189061 SUBMITTER_ID); D2; calls.md (Source of PRJNA407434 and PRJNA506801)  
Policy 2

## DEC4

**Is a source paper known for the BSA pools (PRJNA625614) and the Shanghai Ocean University genome survey (PRJNA320912)?**

Data type · Settled by an agent · 2026-12-21 · Affects PRJNA625614; PRJNA320912

none found for either; neither BioProject says unpublished

**Rationale**  
Accession, run and BioSample searches in Europe PMC, PubMed topic and affiliation searches and BioProject links found no paper

**Evidence**  
bioprojects.tsv searched; archive api/europepmc and api/ncbi latMac_* caches  
Policy 2

## DEC12

**Are the PRJNA625614 samples pools, and what is their sample type?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN14603947; SAMN14603948

pool_seq yes (24 juveniles each); bred line (possible) with flag: deliberate cross; no provenance

**Rationale**  
ENA design text says the DNA of 24 juveniles of a full-sib family was mixed as a pool; artificial breeding for an aquaculture trait points to farm broodstock but the parents are undescribed

**Evidence**  
D1 (SRX8121108, SRX8121109 DESIGN_DESCRIPTION); biosamples.tsv; P3 (Introduction); calls.md (BSA pools); independent reviewer concurred  
Policy 31, 19, 20

## DEC14

**What are the data type and sample type of the Hi-C sample?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN10473954

non-WGS: Hi-C/Chicago (fails); wild (possible), no provenance

**Rationale**  
Hi-C library by name, design text and paper; probably the wild genome fish of P2 but the paper does not say the Hi-C muscle came from it, and Hi-C genotypes cannot test identity

**Evidence**  
D1 (SRX5058818); P2 (Methods); biosamples.tsv; calls.md (Hi-C sample); independent reviewer concurred  
Policy 19

## DEC5

**What is the sample type of the 95 PRJNA701455 fish from the 13 sites other than Shenzhen?**

Sample type · Settled by an agent · 2026-12-21 · Affects Chen et al. 2023 coastal sites

wild (type_basis paper), located at their Table S1 site

**Rationale**  
The study sampled these fish as natural populations at coastal sites and suspects escape only at Shenzhen; genetics follow geography site by site; capture method unstated, which SPEC 6.1.1 allows

**Evidence**  
P1 (Methods, Table S1, Figure 1, Discussion); P3 (Methods); calls.md (Sample type of the resequenced fish); independent reviewer concurred  
Policy 19, 9

## DEC6

**What are the sample type and provenance of the five Shenzhen fish?**

Sample type · Settled by an agent · 2026-12-21 · Affects Chen et al. 2023 Shenzhen site

wild (possible), type_basis judgement; location China only, Shenzhen collection point in location_notes

**Rationale**  
Authors suspect aquaculture escapees or their offspring with Bohai-like ancestry (confirmed in our PCA); wild-born escapees or offspring are wild, but a hatchery-bred escapee remains credible, and the birthplace may be far from Shenzhen

**Evidence**  
P1 (Figure 1 legend, Discussion, Table S1); P3 (Introduction); pca/pca.tsv; calls.md (Shenzhen fish); independent reviewer concurred  
Policy 19, 49, 9

## DEC9

**What are the sample type and provenance of the Xiamen Bay genome fish?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMN07654063

wild (possible), type_basis judgement; location China, Xiamen Bay kept in location_notes

**Rationale**  
The paper calls it wild-caught in Xiamen Bay, but its ancestry is Bohai-like on the pipeline PCA while wild fish from nearby sites are intermediate, the pattern the same group reads as possible escape at Shenzhen

**Evidence**  
P2 (Methods); P1 (Discussion); archive genomeark plink.eigenvec; calls.md (Origin of the Xiamen Bay genome fish); raised by the independent reviewer  
Policy 19, 10, 9

## DEC13

**What is the sample type of the Shanghai Ocean University testis fish?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMN04959071

bred line (possible), type_basis judgement; no provenance

**Rationale**  
No source states its origin; exact age 1, a fisheries university, a mostly hatchery-supplied farmed species and Bohai-like ancestry in the Shanghai (IM) range favour farm stock; a wild-caught fish or farmed wild fry remain plausible. The lead first read unknown; the independent reviewer argued bred line (possible) and the lead agreed

**Evidence**  
biosamples.tsv; D1 (SRX1766395); P1 (Discussion); P3 (Introduction); pca/pca.tsv; calls.md (Origin of the Shanghai Ocean University testis fish)  
Policy 19, 6, 54

## DEC16

**How do kinship statistics calibrate in this species and are any pairs related?**

QC or identity · Settled by an agent · 2026-12-21 · Affects species

No pair is related beyond background: largest filtered KING 0.0346 (k0 0.79), all leads unrelated or distant; whole-row shifts explained by DNA quality (YT15 up, TS23 up mildly, SAMN07654063 down); no family structure

**Rationale**  
Population samples of 5-10 fish per site; filtered KING median -0.021 with within-population positive shifts (BH and BB rows higher within group); no pair approaches second degree; PLINK agrees (max 0.035 among individuals)

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; plink.king; calls.md (Kinship calibration)  
Policy 25, 34, 41

## DEC18

**Do the reviewers' accepted heterozygosity flags on WZ1 and ZS19 indicate a DNA quality problem?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMN17882425; SAMN17882445

No: pass, with the flag shown as a note

**Rationale**  
Pipeline F about -0.10 but filtered F -0.008 and -0.030 with ordinary allele balance and other-allele reads; one reviewer's flag does not meet criterion 3

**Evidence**  
reviews.json; kinship/samples_stats.tsv; calls.md (Reviewer heterozygosity flags)  
Policy 23, 32

## DEC7

**Are the two sheet libraries of SAMN07654063 ordinary WGS or mate-pair WGS?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN07654063

WGS: mate pair (data_basis judgement); under the mate-pair exception criterion 3 is not met

**Rationale**  
Paper made three mate-pair libraries; lib_05 volume equals the 10 Kbp library; a BAM read check found 45-55% outward-facing pairs of about 8-9 kb in both read groups against 0.3% in a 250 bp control

**Evidence**  
P2 (Methods, Data); D1; D4; reviews.json; calls.md (Library type of SAMN07654063); independent reviewer concurred  
Policy 11, 37, 32

## DEC8

**Are the current genotypes of SAMN07654063 usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN07654063

fail by judgement: reference homozygotes preferentially uncalled; spurious excess heterozygosity (F -0.20)

**Rationale**  
Missing rate falls from 0.30 at rare-ALT sites to 0.02 at common-ALT sites (control flat 0.03 to 0.003), most missing calls have DP &gt;= 12, and hets per site are ordinary; the lost reference homozygotes create F -0.20, het_ratio 1.23, the highest IBS0 and hom-ALT rate on all chromosomes. Genotype-dependent missingness biases any analysis that treats missing calls as random

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; investigations/missing_by_af.py; archive genomeark plink_input.vcf.gz; calls.md (DNA quality of SAMN07654063); independent reviewer found the missingness gradient first and concurred  
Policy 23, 47

## DEC10

**Are the genotypes of YT15 usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN17882437

pass with concern: flag: DNA quality concern (allele-imbalanced excess heterozygotes and other-allele reads at homozygous calls); next check a read-level estimate of foreign reads against Bohai controls; withheld from the default cohort

**Rationale**  
Extreme of its group on every allele-depth measure (ab_shift +5.8, c_hom +7.5, both tails +7 to +8.5 MAD) with responding calls (het +4.9, F -6.1, KING +4.4, IBS0 -8.5 MAD); excess heterozygosity on all 24 chromosomes; effect size modest (about 4-7% more hets), so not a failure

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/chromosome_stats.tsv; investigations/missing_by_af.py; calls.md (DNA quality of YT15 and the tail); independent reviewer concurred (moderate-low)  
Policy 23, 47

## DEC11

**Do TS23, FC26 and FC29, next in the allele-depth tail, need more than a pass?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN17882408; SAMN17882361; SAMN17882362

pass with DNA quality notes (informational); stay eligible

**Rationale**  
TS23 shows a milder version of the YT15 pattern with het at the species median and no region of excess; FC26 and FC29 have extra other-allele reads but ordinary heterozygosity, F and KING

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/chromosome_stats.tsv; calls.md (DNA quality of YT15 and the tail); independent reviewer concurred  
Policy 23, 39, 47

## DEC15

**Which chromosomes form the kinship panel and how is sex linkage handled?**

Relatedness · Settled by an agent · 2026-12-21 · Affects species

nuclear panel of chromosomes 1-24 (CM062196.1-CM062219.1); no sex-linked or organellar sequences assigned

**Rationale**  
No source on sex determination in this species; the mapped assembly labels no sex chromosome; sex is unrecorded for the resequenced fish, so no cohort test is possible

**Evidence**  
D3; P4; kinship/panel.json; kinship/filters.md; calls.md (Kinship panel)  
Policy 25, 44

## DEC17

**Which populations should be proposed?**

Other · Settled by an agent · 2026-12-21 · Affects species

Three populations after Chen et al. 2023: Bohai (37, incl. the Shenzhen fish, LY14 and SAMN04959071 by genetics), Intermediate (34) and Beibu Gulf (30); failing genome, Hi-C and pool samples unassigned

**Rationale**  
The study finds three highly differentiated clusters, confirmed by the report PCA; membership follows genetic structure, kept separate from provenance

**Evidence**  
P1 (Results, Discussion); pca/pca.tsv; populations.tsv; calls.md (Populations)  
Policy 42

## DEC1

**Which paper generated the PRJNA701455 runs?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA701455

Chen et al. 2023 Evolutionary Applications (P1), link data_availability

**Rationale**  
The data statement names PRJNA701455 and SRP305917; all 100 samples match Table S2 by name and base count

**Evidence**  
P1 (Data availability statement, Table S1, Table S2); D2; runs.tsv  
Policy 2

## DEC2

**Which paper generated the PRJNA407434 runs?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA407434

Chen et al. 2019 Frontiers in Genetics (P2), link sample_match

**Rationale**  
Same wild female from Xiamen Bay (sex, tissue, ecotype), same institution and grants, same platform; the 10 Kbp library volume equals SRR6040929; no data statement in the paper

**Evidence**  
P2 (Methods, Data, Funding); D1; D2; biosamples.tsv; calls.md (Source of PRJNA407434 and PRJNA506801)  
Policy 2
