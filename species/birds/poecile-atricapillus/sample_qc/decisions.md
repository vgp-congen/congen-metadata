# *Poecile atricapillus* · Review decisions

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

**17 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC8](#dec8) | Data type | What kind of library is the single sheet run SRR9853729? | settled |
| [DEC3](#dec3) | Sample type | Where were the PRJNA893818 birds born: are they wild? | settled |
| [DEC7](#dec7) | QC or identity | Where do the hybrid 10_Hybrid_2130_17976 and bird 2018_47 come from? | settled |
| [DEC9](#dec9) | QC or identity | Is 10_Hybrid_2130_17976 a hybrid, and which flag applies? | settled |
| [DEC10](#dec10) | QC or identity | Is 2018_47 another species, a hybrid, divergent, or unusable? | settled |
| [DEC14](#dec14) | QC or identity | Does any bird have a DNA quality concern or failure by judgement? | settled |
| [DEC4](#dec4) | Other | What are the origin and provenance of the B10K bird OUT-0023? | settled |
| [DEC5](#dec5) | Other | Where do the 15 band-matched P3 Table S1 birds come from? | settled |
| [DEC6](#dec6) | Other | Where do the 17 birds of band series 2830-318xx that P3 does not list come from? | settled |
| [DEC11](#dec11) | Relatedness | How do kinship statistics calibrate in this cohort? | settled |
| [DEC12](#dec12) | Relatedness | Which pairs are likely first-degree relatives? | settled |
| [DEC13](#dec13) | Relatedness | Which weaker relationships are recorded? | settled |
| [DEC15](#dec15) | Other | Which biological populations can be proposed? | settled |
| [DEC16](#dec16) | Other | Is the default cohort over-sampled for one family? | settled |
| [DEC17](#dec17) | Other | Which sex labels feed the sex-chromosome tables, and are the Z and W assignments sound? | settled |
| [DEC1](#dec1) | Metadata | Which paper generated the 34 sheet runs of PRJNA893818? | settled |
| [DEC2](#dec2) | Metadata | Which paper generated the sheet run of PRJNA545868 (OUT-0023)? | settled |

## DEC8

**What kind of library is the single sheet run SRR9853729?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN12253993

WGS: mate pair (basis paper): the 3-kb mate-pair library of the B10K genome; note "mate pair". The reviewer flag on its missingness is therefore not counted; QC passes either way.

**Rationale**  
Paper library table, library name and ENA design description agree

**Evidence**  
P2 Supplementary Table 2; runs.tsv LibraryName; D2 SRX6608210 DESIGN_DESCRIPTION  
Policy 11

## DEC3

**Where were the PRJNA893818 birds born: are they wild?**

Sample type · Settled by an agent · 2026-12-21 · Affects PRJNA893818

wild (type_basis paper) for all 34: banded free-living birds of a field study of wild breeding chickadees; 15 are listed in P3 as mist-netted in Boulder in 2018.

**Rationale**  
Study descriptions of the sampled birds; no captive alternative is plausible for banded backyard and nest-box chickadees

**Evidence**  
D1 (README: wild breeding birds, nest-box monitoring, field-site allopatric birds); P3 (Methods, Sampling; Table S1); BioSample Banding Number  
Policy 19

## DEC7

**Where do the hybrid 10_Hybrid_2130_17976 and bird 2018_47 come from?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMN31432734; SAMN31432735

Hybrid: USA: Colorado, Boulder County by judgement (a black-capped x mountain chickadee hybrid in a study whose only sympatric sampling was Boulder County). 2018_47: USA only, basis paper (every study source is in the USA; its site is not given).

**Rationale**  
Study design (D1) and BioProject description; precision limited to what every plausible source shares

**Evidence**  
D1 README; BioProject PRJNA893818; calls.md (location)  
Policy 9

## DEC9

**Is 10_Hybrid_2130_17976 a hybrid, and which flag applies?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMN31432734

flag: hybrid between Poecile atricapillus and Poecile gambeli (withheld from the default cohort; QC passes). The record names a hybrid in a black-capped x mountain chickadee study and the genotypes show one divergent haplotype genome-wide (F1-like), with diploid allele balance (no mixture).

**Rationale**  
Record label and study scope name the cross; genome-wide F1-like heterozygosity at divergent sites; independent reviewer agreed

**Evidence**  
BioSample Banding Number; BioProject PRJNA893818; D1 abstract; investigations/divergent_sites.py; kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; calls.md (hybrid)  
Policy 28, 48, 27

## DEC10

**Is 2018_47 another species, a hybrid, divergent, or unusable?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMN31432735

flag: genetically divergent (another species or a highly structured population); other_problem none and QC pass: it is far outside the black-capped cohort (likely a mountain chickadee or a mislabelled sample) but no record, paper or independently identified reference names its species. Withheld from the default cohort.

**Rationale**  
POLICY 27: divergence without independent identification; DNA quality ordinary; independent reviewer agreed

**Evidence**  
kinship/samples_stats.tsv; pipeline PCA; investigations/divergent_sites.py; D1 change log; calls.md (divergent bird)  
Policy 27

## DEC14

**Does any bird have a DNA quality concern or failure by judgement?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMN12253993; SAMN31432734; SAMN31432735

No concern or judgement failure. OUT-0023 passes with a DNA quality note (higher raw missingness from its mate-pair library; its excess heterozygosity is its own population variation). The hybrid and 2018_47 depart for ancestry, not DNA quality. Damage screen ordinary for all.

**Rationale**  
Genotype-level diagnostics within comparison groups and a private-site sensitivity run

**Evidence**  
kinship/qc_comparisons.tsv; kinship/samples_stats.tsv; kinship/substitutions.tsv; kinship.py --drop-private-of SAMN12253993 (calls.md, DNA quality)  
Policy 23

## DEC4

**What are the origin and provenance of the B10K bird OUT-0023?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN12253993

wild (record): CUMV Bird 55912, a museum specimen collected at Sapsucker Woods, Ithaca, New York, on 2014-12-09; location USA: New York, Tompkins County, Sapsucker Woods, coordinates from the BioSample (42.48, -76.45), basis record. Not the mapped-assembly individual.

**Rationale**  
Matched museum catalogue record (voucher, date, sex and point agree with the BioSample)

**Evidence**  
D4; BioSample specimen voucher, lat lon, collection date; P2 Supplementary Table 2; reference_biosample.tsv  
Policy 19, 9, 12

## DEC5

**Where do the 15 band-matched P3 Table S1 birds come from?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN31432630; SAMN31432703; SAMN31432709; SAMN31432710; SAMN31432711; SAMN31432712; SAMN31432713; SAMN31432714; SAMN31432715; SAMN31432716; SAMN31432718; SAMN31432720; SAMN31432721; SAMN31432725; SAMN31432728

USA: Colorado, Boulder with P3's coordinates 40.05, -105.27 (basis paper); location_notes say the point is the one P3 gives for every Boulder site, so it marks the town.

**Rationale**  
Per-bird table row matched by band number

**Evidence**  
P3 Supplementary Table S1  
Policy 9

## DEC6

**Where do the 17 birds of band series 2830-318xx that P3 does not list come from?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN31432627; SAMN31432628; SAMN31432629; SAMN31432705; SAMN31432706; SAMN31432707; SAMN31432708; SAMN31432717; SAMN31432719; SAMN31432722; SAMN31432723; SAMN31432724; SAMN31432726; SAMN31432727; SAMN31432729; SAMN31432730; SAMN31432733

USA: Colorado, Boulder County, no coordinates, location_basis judgement: their bands interleave with the 15 Boulder birds of June-July 2018 and the study sampled Colorado only in Boulder County; four are first-degree kin of listed Boulder birds.

**Rationale**  
Inference from the federal band series and study design; independent reviewer agreed it is defensible at county level

**Evidence**  
P3 Supplementary Table S1; D1 README; BioProject PRJNA893818 description; pairs.tsv; calls.md (location)  
Policy 9

## DEC11

**How do kinship statistics calibrate in this cohort?**

Relatedness · Settled by an agent · 2026-12-21 · Affects species

Within the 32 Colorado birds unrelated pairs have filtered KING median -0.028 (90th percentile -0.010) and IBS0 about 0.022; first-degree pairs read 0.19-0.28 with parent-offspring IBS0 near zero (k0 0.02-0.04) and full siblings k0 0.20-0.25; second-degree 0.09-0.14 (k0 0.38-0.56). KING-robust is not interpretable as kinship between the hybrid, the divergent bird and black-capped birds. No duplicates, no whole-row shifts within the cluster.

**Rationale**  
Full filtered KING versus IBS0 distribution and depth sensitivity

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; calls.md (kinship)  
Policy 25, 34

## DEC12

**Which pairs are likely first-degree relatives?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN31432630; SAMN31432703; SAMN31432706; SAMN31432707; SAMN31432708; SAMN31432720; SAMN31432727

close relative (separate): parent-offspring 2830_31836 with 2830_31820, 2830_31839, 2830_31840 and 2830_31841, and 2830_31854 with 2830_31861; full siblings 2830_31839-2830_31840 and 2830_31839-2830_31841; likely full siblings 2830_31840-2830_31841 (moderate).

**Rationale**  
Calibrated KING, IBS0 and k0, stable at dp6_gq20, dp10_gq20 and transversions; pedigree consistency; independent reviewer agreed

**Evidence**  
pairs.tsv; kinship/pairs_stats.tsv; [DEC11](#dec11)  
Policy 41

## DEC13

**Which weaker relationships are recorded?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN31432630; SAMN31432703; SAMN31432705; SAMN31432706; SAMN31432707; SAMN31432708; SAMN31432711; SAMN31432715; SAMN31432716

more distant relative (record): 2830_31820 with 2830_31839, 2830_31840 and 2830_31841; 2830_31838 with 2830_31839, 2830_31840 and 2830_31841; 2830_31849-2830_31850; 2830_31845 with 2830_31836 and 2830_31839. They cost no samples.

**Rationale**  
KING and IBS0 between the first-degree and unrelated ranges

**Evidence**  
pairs.tsv; [DEC11](#dec11)  
Policy 41

## DEC15

**Which biological populations can be proposed?**

Other · Settled by an agent · 2026-12-21 · Affects species

One population, "Colorado Front Range (Boulder)", for the 32 black-capped birds of the 2830-318xx series; OUT-0023 (New York), the hybrid and 2018_47 unassigned.

**Rationale**  
Single genetic cluster from one study area; P3 treats the Boulder birds as one reference population

**Evidence**  
populations.tsv; pipeline PCA; report PCA; P3  
Policy 42

## DEC16

**Is the default cohort over-sampled for one family?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN31432630; SAMN31432703; SAMN31432706; SAMN31432707; SAMN31432708; SAMN31432720; SAMN31432727

No further thinning: after separating first-degree pairs one member of the 2830_31836 family remains with 2830_31820 (recorded half-sibling or grandparent tie) and one of 2830_31854/2830_31861; the remaining weak ties are few and isolated.

**Rationale**  
Family structure reviewed after derivation

**Evidence**  
unrelated.tsv; pairs.tsv; calls.md (default cohort)  
Policy 41, 14

## DEC17

**Which sex labels feed the sex-chromosome tables, and are the Z and W assignments sound?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN31432630; SAMN31432728

kinship/sex.tsv carries P3 field-assigned sex for 15 birds. Z (CM059970.1) and W (CM059969.1) behave as expected by recorded sex, except that 2830_31820 and 2830_31862, recorded female, show male-like Z depth and heterozygosity; labels left as recorded and the conflict noted in attention.

**Rationale**  
Depth and heterozygosity by recorded sex on Z and W

**Evidence**  
kinship/sex.tsv; kinship/chromosome_stats.tsv; P3 Table S1  
Policy 44

## DEC1

**Which paper generated the 34 sheet runs of PRJNA893818?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA893818

P1 (Grabenstein et al. 2025, Evolution), link data_availability: the authors' Dryad dataset for P1 states the raw reads "generated in this study" are in PRJNA893818. P1 itself not obtained (closed).

**Rationale**  
Author-supplied data statement naming the BioProject; abstract and BioProject text match

**Evidence**  
D1 (README, Access information); P1 abstract via Crossref; D2; D6; P3 (second paper on 15 of the birds, no accession)  
Policy 2, 12

## DEC2

**Which paper generated the sheet run of PRJNA545868 (OUT-0023)?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA545868

P2 (Feng et al. 2020, B10K), link data_availability: data statement names PRJNA545868 and Supplementary Table 2 lists OUT-0023 as released in that paper.

**Rationale**  
Data statement plus a per-genome table row matching the sample

**Evidence**  
P2 (Data availability, Supplementary Table 2); D2 (SRX6608210)  
Policy 2
