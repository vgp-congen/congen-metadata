# *Pogoniulus pusillus* · Review decisions

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

**12 current decisions** · 1 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC5](#dec5) | QC or identity | Should the East African P. p. affinis and uropygialis birds share the default cohort with southern P. p. pusillus, given their deep genetic split and P2's remark that species limits may not follow the two-species taxonomy? | open |
| [DEC2](#dec2) | Data type | What data type is the genome sample's sheet run SRR25748939? | settled |
| [DEC8](#dec8) | Data type | Which paper generated the genome sample's 10x run? | settled |
| [DEC10](#dec10) | Sample type | Which passing wild birds form the default cohort? | settled |
| [DEC12](#dec12) | QC or identity | Do any population birds show a DNA quality problem? | settled |
| [DEC1](#dec1) | Other | How should filtered KING and IBS0 be read for relationships in this cohort? | settled |
| [DEC3](#dec3) | Other | Are the genome sample's current genotypes usable for ordinary population genomics? | settled |
| [DEC4](#dec4) | Other | Does the genome sample carry recent interspecific ancestry? | settled |
| [DEC7](#dec7) | Other | What sex should be recorded for K38705 and t132482, whose genotypes look female but whose P2 record says male? | settled |
| [DEC9](#dec9) | Other | Which populations do the samples form? | settled |
| [DEC11](#dec11) | Other | Where were the sequenced birds born? | settled |
| [DEC6](#dec6) | Metadata | Which coordinates describe R19tink's origin? | settled |

## DEC5

**Should the East African P. p. affinis and uropygialis birds share the default cohort with southern P. p. pusillus, given their deep genetic split and P2's remark that species limits may not follow the two-species taxonomy?**

QC or identity · Open by an agent · 2026-12-22 · Affects PRJNA1241442

interim: yes. No other-species assignment (no independent identification: records, P2 and NCBI Taxonomy name them P. pusillus subspecies) and no divergent flag (the split matches documented subspecies, not genetics alone). Both lineages stay eligible and are separate populations. A human should confirm the taxonomic scope; flagging them would remove these ten from the default cohort.

**Rationale**  
Rules point to populations, but whether to treat a possibly distinct species as the focal species is a scope question

**Evidence**  
P2 Introduction and Results; P2 Table S1; kinship/pairs_stats.tsv; pca/pca.tsv; calls.md "Lineages"  
Policy 27, 42

## DEC2

**What data type is the genome sample's sheet run SRR25748939?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN15098508

WGS: 10x (note 10x). The run's experiment is titled "Whole genome sequencing with 10X linked reads" and P1 describes 10X Genomics Chromium linked reads for the reference individual. Reviewer missingness and heterozygosity reasons are therefore not counted; the sample passes the three rule criteria.

**Rationale**  
Run-specific ENA title and library name plus the paper's methods; single preparation

**Evidence**  
D3 (SRX21472217.xml); P1 Supplementary Methods 2; runs.tsv; reviews.json; independent reviewer agreed (calls.md)  
Policy 11

## DEC8

**Which paper generated the genome sample's 10x run?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN15098508

P1, by sample_match: P1 describes generating 10x linked reads from the female reference bird sampled at Mlawula in July 2019, names the assembly built from SAMN15098508 in its data statement, and the record, library and yield agree. The statement does not name this raw-data BioProject.

**Rationale**  
Specimen, method and assembly match; no BioProject in the statement

**Evidence**  
P1 Methods, Supplementary Methods 1-2, Data availability; reference_biosample.tsv; runs.tsv; D6  
Policy 2

## DEC10

**Which passing wild birds form the default cohort?**

Sample type · Settled by an agent · 2026-12-22 · Affects PRJNA987636; PRJNA1241442

All 20 population birds: none is related to another, none has a DNA quality concern, none is haploid-like. The genome sample is excluded as the genome individual and as a flagged hybrid.

**Rationale**  
No separate links; derive.py selection reviewed

**Evidence**  
unrelated.tsv; pairs.tsv; [DEC1](#dec1); calls.md "Default cohort"  
Policy 41, 38

## DEC12

**Do any population birds show a DNA quality problem?**

QC or identity · Settled by an agent · 2026-12-22 · Affects PRJNA987636; PRJNA1241442

No. Allele balance, homozygote other-allele reads, substitution spectra and heterozygosity are ordinary within each comparison group. The four uropygialis birds share a higher allele-balance shift (0.011-0.022) as a group, a lineage-level pattern, with none apart from its group.

**Rationale**  
Within-group comparisons ordinary

**Evidence**  
kinship/qc_comparisons.tsv; kinship/samples_stats.tsv; kinship/substitutions.tsv; calls.md "DNA quality"  
Policy 23, 47

## DEC1

**How should filtered KING and IBS0 be read for relationships in this cohort?**

Other · Settled by an agent · 2026-12-22 · Affects species

No pair is related enough to act on. Within-population filtered KING ranges from -0.09 to 0.0009 (KwaZulu-Natal), -0.017 to -0.003 (Big Bend) and -0.25 to -0.03 (East Africa), each a continuous background with no outlier; first- or second-degree relatives would stand far above these. Between-lineage pairs are strongly negative (structure), and the genome sample's row is depressed. All 23 review leads are unrelated or distant.

**Rationale**  
Calibrated within each population; no outlying pair on either panel or at dp6/dp10 settings

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/whole/pairs_stats.tsv; calls.md "Kinship calibration"  
Policy 25, 34, 41

## DEC3

**Are the genome sample's current genotypes usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN15098508

Pass with a DNA quality note. About a fifth of its genotypes are uncalled where the reads show only the reference allele (GQ 0, on every autosome), which inflates heterozygosity among its called genotypes (0.185 against 0.147 with those sites restored); the called genotypes themselves are ordinary in allele balance and substitution spectrum. Not a concern or failure: the mechanism is shown at genotype level and missingness alone does not fail a 10x sample.

**Rationale**  
Uncalled sites are deep reference-only GQ 0 calls; called genotypes ordinary

**Evidence**  
investigations/genome_sample_calls.py; kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; calls.md "Genome sample DNA quality"  
Policy 23, 47, 11, 50

## DEC4

**Does the genome sample carry recent interspecific ancestry?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN15098508

Yes: flag: hybrid between Pogoniulus pusillus and Pogoniulus chrysoconus. P1 gives this hybrid-zone bird a pusillus ancestry proportion of 0.8981 (the rest P. chrysoconus extoni), and its heterozygosity here is raised 1.6- to 5.6-fold in long blocks (up to 15-20 Mb) on many autosomes while matching Big Bend birds elsewhere, the pattern of a recent backcross rather than scattered old introgression. No cohort effect: the genome sample is never a candidate (POLICY 38). It is projected, not fitted, in the PCA.

**Rationale**  
Published individual ancestry plus long heterozygous blocks in our data

**Evidence**  
P1 Table S16; investigations/genome_sample_calls.py; calls.md "Genome sample ancestry"  
Policy 28, 48, 27, 50

## DEC7

**What sex should be recorded for K38705 and t132482, whose genotypes look female but whose P2 record says male?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN47555433; SAMN47555438

Keep the recorded sex (male, P2 Table S1) in kinship/sex.tsv and flag the conflict in attention. Z depth half the autosomal level and W sites called at female depth point to females, but a sex-associated pattern alone does not change a label. No other evidence of a sample swap; nothing else depends on sex.

**Rationale**  
Genotype sex conflicts with source; label kept

**Evidence**  
kinship/chromosome_stats.tsv; kinship/sex.tsv; P2 Table S1; calls.md "Sex"  
Policy 44

## DEC9

**Which populations do the samples form?**

Other · Settled by an agent · 2026-12-22 · Affects PRJNA987636; PRJNA1241442

Two: Southern Africa P. p. pusillus (six KwaZulu-Natal and four Big Bend birds) and East Africa P. p. affinis-uropygialis (ten birds). Uropygialis and the Kenyan birds form internal structure, and Big Bend birds are about twice as heterozygous as KwaZulu-Natal birds. The genome sample (hybrid) is left unassigned.

**Rationale**  
Major genetic split matching P2's lineages; finer structure recorded, not split

**Evidence**  
P1; P2 Results, Table S1, Appendix 1; pca/pca.tsv; kinship/pairs_stats.tsv; calls.md "Populations"  
Policy 42

## DEC11

**Where were the sequenced birds born?**

Other · Settled by an agent · 2026-12-22 · Affects species

All 21 are wild: field-caught, banded and released birds (P1), field samples and one museum specimen from natural populations (P2), and the reference bird sampled in Mlawula Game Reserve (P1).

**Rationale**  
Papers describe sampling of natural populations

**Evidence**  
P1 Methods and Supplementary Methods 1; P2 Methods and Table S1  
Policy 19

## DEC6

**Which coordinates describe R19tink's origin?**

Metadata · Settled by an agent · 2026-12-22 · Affects SAMN35984780

South Africa: Shongweni at -29.8562, 30.7299, from the R19 row of P2 Appendix 1 and P1 Table S17. The record's lat_lon (copied into P1 Table S16) duplicates R14tink's Harold Johnson point 95 km away, while its geo_loc_name, P1 and P2 all say Shongweni.

**Rationale**  
Duplicated coordinate entry; same-study row for the same label at the recorded locality

**Evidence**  
biosamples.tsv (SAMN35984780, SAMN35984779); P1 Table S16, S17; P2 Table S1, Appendix 1; calls.md "R19tink coordinates"  
Policy 9
