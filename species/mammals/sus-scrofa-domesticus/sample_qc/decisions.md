# *Sus scrofa domesticus* · Review decisions

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

**12 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC4](#dec4) | Duplicates | Are the two SSCRD0032b colonies the same animal, and which is kept? | settled |
| [DEC2](#dec2) | Data type | Is SAMN02646525 (Tongcheng_pool) DNA pooled from several animals? | settled |
| [DEC6](#dec6) | Data type | What data type are the Sanger haematopoietic colonies, and are they a long-term cell line? | settled |
| [DEC3](#dec3) | Sample type | Is any sample wild-born or of uncertain origin? | settled |
| [DEC10](#dec10) | Sample type | What is the default wild cohort, pruned for close relatives? | settled |
| [DEC9](#dec9) | QC or identity | Does any passing sample need a DNA quality note, concern or failure? | settled |
| [DEC1](#dec1) | Relatedness | How should filtered KING and IBS0 be read for relationships in this cohort? | settled |
| [DEC5](#dec5) | Relatedness | How are Shaziling2 and Shaziling4 related? | settled |
| [DEC11](#dec11) | Other | Which populations are supported? | settled |
| [DEC12](#dec12) | Other | Do the records naming "Sus scrofa scrofa" identify another taxon? | settled |
| [DEC7](#dec7) | Metadata | Should the place where a domestic pig was sampled, bought or bred be recorded as biological provenance? | settled |
| [DEC8](#dec8) | Metadata | Which paper generated the Daweizi and Shaziling runs of PRJNA531381? | settled |

## DEC4

**Are the two SSCRD0032b colonies the same animal, and which is kept?**

Duplicates · Settled by an agent · 2026-12-22 · Affects SAMEA115711046; SAMEA115711124

Same genome and same animal with matching records (two blood colonies of subject SSCRD0032b); keep SAMEA115711124 (higher depth); SAMEA115711046 fails as its duplicate.

**Rationale**  
0 opposite homozygotes over 39134 sites, KING 0.49 and hetconc 0.99 at every setting; shared SUBJECT_ID

**Evidence**  
pairs.tsv; kinship/pairs_stats.tsv; kinship/whole/pairs_stats.tsv; reviews.json; calls.md "Same genome: SSCRD0032b colonies" (independent review agreed)  
Policy 13, 22, 34

## DEC2

**Is SAMN02646525 (Tongcheng_pool) DNA pooled from several animals?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN02646525

pool_seq = yes: a pool of an unstated number of Tongcheng pigs, sequenced as one experiment over two runs; fails QC as pool-seq and is excluded from kinship.

**Rationale**  
authors' dataset description names the "Tongcheng sequencing pool" beside individually genotyped Tongcheng pigs; pool BioSample distinct from four individual BioSamples; F -0.60 supports

**Evidence**  
D1; D2; D3; D4; samples.tsv data_evidence; calls.md "Pool-seq: SAMN02646525" (independent review agreed)  
Policy 31, 12

## DEC6

**What data type are the Sanger haematopoietic colonies, and are they a long-term cell line?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMEA115710963; SAMEA115711046; SAMEA115711124

WGS (low-input "LCMB" whole-genome libraries) with flag: DNA from cultured cells; not a long-term cell line (no source calls the colonies immortalised or continuous; genotype diagnostics ordinary).

**Rationale**  
BioProject "sequenced via WGS-LCMB"; ENA protocol LCMB; colonies grown from haematopoietic cells

**Evidence**  
D3; samples.tsv data_evidence and other_evidence; kinship/samples_stats.tsv; calls.md "Data type and cultured cells" (independent review agreed)  
Policy 29

## DEC3

**Is any sample wild-born or of uncertain origin?**

Sample type · Settled by an agent · 2026-12-22 · Affects species

No. All 14 are bred line: domestic pigs of named breeds (Large White, Duroc, Nero Siciliano, Tongcheng, Guizhonghua, Minbeihua, Daweizi, Shaziling, Huai) or, for the three Sanger colonies, domestic pigs of unrecorded breed. No wild or possibly wild sample exists in this dataset.

**Rationale**  
records name domestic breeds or "domestic pig"; source papers describe breed animals; no credible alternative origin

**Evidence**  
samples.tsv type_evidence; P3; P4; P5; P6; P7; P8; D1; D2; calls.md "Sample type" (independent review agreed)  
Policy 19

## DEC10

**What is the default wild cohort, pruned for close relatives?**

Sample type · Settled by an agent · 2026-12-22 · Affects species

Empty: the dataset holds no wild or possibly wild sample ([DEC3](#dec3)), so there are no candidates. Not a pending selection.

**Rationale**  
follows from sample type

**Evidence**  
unrelated.tsv; [DEC3](#dec3); calls.md "Default cohort"  
Policy 14, 41

## DEC9

**Does any passing sample need a DNA quality note, concern or failure?**

QC or identity · Settled by an agent · 2026-12-22 · Affects SAMEA115710963; SAMEA115711046; SAMEA115711124; SAMEA13915333; SAMEA7059338; SAMN08035066; SAMN20802202; SAMN20802257; SAMN22234328; SAMN22234330; SAMN22234332; SAMN28745148; SAMN43144123

No. All 12 passing samples pass DNA quality without notes; the low-input colony libraries, the 1977 boar and SAMEA7059338 (92% mapping) show allele balance, private heterozygotes and substitution spectra in line with samples of similar depth.

**Rationale**  
genotype-level diagnostics compared within depth-matched peers; no damage pattern

**Evidence**  
kinship/samples_stats.tsv; kinship/substitutions.tsv; kinship/qc_comparisons.tsv; calls.md "DNA quality"  
Policy 23, 47

## DEC1

**How should filtered KING and IBS0 be read for relationships in this cohort?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMEA115710963; SAMEA115711046; SAMEA115711124; SAMEA13915333; SAMEA7059338; SAMN08035066; SAMN20802202; SAMN20802257; SAMN22234328; SAMN22234330; SAMN22234332; SAMN28745148; SAMN43144123

Read relationships within the two ancestry groups that dominate the cohort (European and Chinese domestic breeds): KING is strongly negative between groups (about -0.7 to -1.3) and -0.04 to -0.5 within them; unrelated within-group IBS0 is 0.03-0.07 (European) and 0.07-0.10 (Chinese). Two pairs stand out at every setting and on both panels: SAMEA115711046/SAMEA115711124 (one genome) and SAMN22234330/SAMN22234332 (first degree). No whole-row shifts; every animal has 12 scorable partners, so no insufficient-kinship flags.

**Rationale**  
full KING-IBS0 distribution, sensitivity settings and whole panel inspected; population structure explains the negative values

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/whole/pairs_stats.tsv; calls.md "Kinship calibration"  
Policy 25, 34

## DEC5

**How are Shaziling2 and Shaziling4 related?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN22234330; SAMN22234332

Close relative (first degree, most likely full siblings); cohort_effect separate. Neither is a cohort candidate (bred line), so the default cohort is unchanged.

**Rationale**  
KING 0.25, IBS0 0.0097 (about one eighth of their level with other Chinese breeds), k0 0.21, stable across settings and panels

**Evidence**  
pairs.tsv; kinship/pairs_stats.tsv; kinship/whole/pairs_stats.tsv; calls.md "Close relatives: Shaziling2 and Shaziling4"  
Policy 41

## DEC11

**Which populations are supported?**

Other · Settled by an agent · 2026-12-22 · Affects species

European domestic (7 samples) and Chinese domestic (5 samples), the major split on PC1 and in IBS0, matching P3's Western and Eastern domestic groups; the Huai pig (intermediate) and the Tongcheng pool are unassigned.

**Rationale**  
major genetic structure plus published grouping; Huai pig position conflicts with its published group

**Evidence**  
populations.tsv; pca/pca.tsv; kinship/pairs_stats.tsv; P3; calls.md "Populations"  
Policy 42

## DEC12

**Do the records naming "Sus scrofa scrofa" identify another taxon?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN02646525; SAMN08035066; SAMN43144123

No: SAMN02646525, SAMN08035066 and SAMN43144123 are domestic breed animals by their breed fields and papers; keep other_problem = none with the note "recorded as Sus scrofa scrofa".

**Rationale**  
breed fields and papers identify domestic pigs; genetics place the animals with other domestic pigs

**Evidence**  
samples.tsv other_evidence; P1; P6; P8; D2; calls.md "Taxon names"  
Policy 27

## DEC7

**Should the place where a domestic pig was sampled, bought or bred be recorded as biological provenance?**

Metadata · Settled by an agent · 2026-12-22 · Affects species

No. A domestic breed has no documented wild founding population, so location, latitude and longitude stay empty (basis none) for all 14; sampling places, providers, breeding companies and breed registers go in location_notes.

**Rationale**  
SPEC 6.5: only a facility, provider or holding known gives empty provenance; breed and farm places are not wild origins

**Evidence**  
samples.tsv location_evidence; calls.md "Provenance of domestic breeds"; proposals.md  
Policy 9

## DEC8

**Which paper generated the Daweizi and Shaziling runs of PRJNA531381?**

Metadata · Settled by an agent · 2026-12-22 · Affects PRJNA531381

P2 (Ma et al. 2022, Ningxiang genome), by sample_match with moderate confidence; P2 was not obtained, so its data statement and sample table are unchecked.

**Rationale**  
same institution and authors, project description matches title and abstract, resequencing of Chinese breeds, release one month before publication

**Evidence**  
P2; D2; D3; bioprojects.tsv; calls.md "Source of PRJNA531381"  
Policy 2, 12
