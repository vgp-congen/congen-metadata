# *Monodon monoceros* · Review decisions

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

**14 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC2](#dec2) | Duplicates | Are 94_RAHM_IQ_162 and RA_HM_IQ_121 the same animal, and can both records describe it? | settled |
| [DEC12](#dec12) | Data type | Which papers generated the NGI genome-individual Chicago/Hi-C runs and the white narwhal run? | settled |
| [DEC5](#dec5) | QC or identity | What kind of data are the sheet runs of the Westbury genome individual, and does it change QC? | settled |
| [DEC1](#dec1) | Relatedness | How do the kinship statistics separate relationships in this cohort? | settled |
| [DEC3](#dec3) | Relatedness | How are B96_392_SB and B96_393_SB related, and what does it mean for the default cohort? | settled |
| [DEC4](#dec4) | Other | What kind of data are the sheet runs of the genome individual? | settled |
| [DEC6](#dec6) | Other | Do the wider heterozygote allele-balance distributions of these samples make their genotypes unsuitable or a concern for ordinary use? | settled |
| [DEC7](#dec7) | Other | Where was the Zoonomia narwhal born? | settled |
| [DEC8](#dec8) | Other | Where was the white narwhal born? | settled |
| [DEC9](#dec9) | Other | Is S_20_00708 a narwhal despite the beluga name in its ENA experiment title? | settled |
| [DEC13](#dec13) | Other | What provenance do the de Greef samples carry? | settled |
| [DEC14](#dec14) | Other | Which biological populations should the samples be assigned to? | settled |
| [DEC10](#dec10) | Metadata | Which paper generated the 60 University of Manitoba resequencing samples, given that the published article could not be obtained? | settled |
| [DEC11](#dec11) | Metadata | Which paper generated the Broad DISCOVAR run of SAMN07678023? | settled |

## DEC2

**Are 94_RAHM_IQ_162 and RA_HM_IQ_121 the same animal, and can both records describe it?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN37748525; SAMN37748583

Same genome (high confidence); records conflict on the harvesting community (Broughton Island vs Igloolik) with no reconciling history, so both copies fail as duplicate with conflicting metadata; published provenance for both is Canada: Nunavut only.

**Rationale**  
KING 0.498, 0 opposite of 80,914 sites, 99.7% shared heterozygotes; separate libraries; source paper marks both as duplicates and removed both; community conflict; independent reviewer agreed

**Evidence**  
kinship/pairs_stats.tsv; P2 Table S1, Table S2; biosamples.tsv ecotype and lat_lon; REV2 king:duplicate accepted; calls.md Duplicate 94_RAHM_IQ_162 / RA_HM_IQ_121  
Policy 13, 22, 51

## DEC12

**Which papers generated the NGI genome-individual Chicago/Hi-C runs and the white narwhal run?**

Data type · Settled by an agent · 2026-12-21 · Affects PRJNA520934

none found for either: the linked paper P5 uses the Hi-C as previously generated and does not cover the white narwhal.

**Rationale**  
P5 SI Appendix and data availability; release dates; searches found nothing else

**Evidence**  
P5; P4; bioprojects.tsv; calls.md Sources  
Policy 2

## DEC5

**What kind of data are the sheet runs of the Westbury genome individual, and does it change QC?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMN10519625

WGS: mate pair (both sheet runs are long-insert mate-pair libraries); QC fails by rule anyway (depth 1.6x, F_MISS 0.63); insufficient kinship information.

**Rationale**  
library names and P3 Table S1 read counts match the runs exactly; no filtered genotypes; independent reviewer agreed

**Evidence**  
runs.tsv; P3 Table S1; qc_report.tsv; individuals.imiss; calls.md Data types  
Policy 11, 5, 14

## DEC1

**How do the kinship statistics separate relationships in this cohort?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN37748525; SAMN37748583; SAMN37748574; SAMN37748575; SAMN10519625

Three classes are resolved on the primary autosomal panel: one same-genome pair (filtered KING 0.498, IBS0 0), one first-degree pair (KING 0.253, 3 opposite homozygotes) and 1,951 other scorable pairs at KING -0.056 to 0.020 with IBS0 at least 0.0248 (median KING -0.008), read as unrelated or distant. No second-degree tier is visible. Northern Hudson Bay animals and SAMN07678023 have lower KING with everyone, read as population structure. SAMN10519625 has no filtered genotypes and cannot be assessed.

**Rationale**  
KING, IBS0, opposite and shared-heterozygote counts stable at dp6/dp10; whole panel agrees; sexes match X depth

**Evidence**  
kinship.html; kinship/pairs_stats.tsv; kinship/whole/pairs_stats.tsv; kinship/samples_stats.tsv; calls.md Kinship calibration  
Policy 25, 34, 41

## DEC3

**How are B96_392_SB and B96_393_SB related, and what does it mean for the default cohort?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN37748574; SAMN37748575

Close relative (parent and offspring favoured; first-degree), cohort_effect separate; derive keeps SAMN37748574 (higher depth).

**Rationale**  
KING 0.253 with 3 opposite homozygotes of 82,088 sites (k0 0.001) against about 2,000 for unrelated pairs; both female, Spence Bay 1996, consecutive field numbers; source paper removed B96_393_SB as kin; independent reviewer agreed

**Evidence**  
kinship/pairs_stats.tsv; P2 Table S2; biosamples.tsv; REV2 king:relative-first accepted; calls.md First-degree pair B96_392_SB / B96_393_SB  
Policy 41, 25, 34

## DEC4

**What kind of data are the sheet runs of the genome individual?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN10872456

non-WGS: Hi-C/Chicago (both sheet runs are Dovetail proximity-ligation libraries); the sample fails QC and is outside the kinship cohort. It remains the genome sample.

**Rationale**  
library names CP-4190-Chic and CP-6144-HiC; ENA titles Dovetail Chicago and Dovetail Hi-C; SRA strategy WGS overridden; independent reviewer agreed

**Evidence**  
runs.tsv; D1 (SRX5370174, SRX5370169); reference_biosample.tsv; calls.md Data types  
Policy 11, 24

## DEC6

**Do the wider heterozygote allele-balance distributions of these samples make their genotypes unsuitable or a concern for ordinary use?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN07678023; SAMN37748584; SAMN37748585

Pass with notes: each gets a DNA quality note; no concern and no failure. SAMN33394077 passes without a note.

**Rationale**  
allele-balance tails about twice depth-matched peers, genome-wide; no excess heterozygotes, no partner association, ordinary other-allele reads at homozygotes, ordinary kinship rows; independent reviewer agreed (RBMM02 nearest to concern)

**Evidence**  
kinship/samples_stats.tsv; kinship/het_hist.tsv; kinship/chromosome_stats.tsv; kinship/qc_comparisons.tsv; P2 Table S2; calls.md DNA quality  
Policy 23, 39, 47

## DEC7

**Where was the Zoonomia narwhal born?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN07678023

wild (paper): Zoonomia records the narwhal genome as from a wild birth population; no captive source of narwhals exists; no locality.

**Rationale**  
P6 Supplementary Table 1 and MOESM3 population = wild; provider is a biobank; independent reviewer agreed

**Evidence**  
P6; D3; calls.md Sample types  
Policy 19, 54

## DEC8

**Where was the white narwhal born?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN29855413

wild (record): sampled at Naujaat with a Repulse Bay harvest-series field ID; no paper; no plausible captive origin.

**Rationale**  
BioSample title, geo_loc_name and lat_lon; ID format of P2 harvest samples; independent reviewer agreed

**Evidence**  
biosamples.tsv; D1 SRX18114961; P2 Table S2; calls.md Sample types  
Policy 19

## DEC9

**Is S_20_00708 a narwhal despite the beluga name in its ENA experiment title?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN33394077

Yes: other_problem none; the beluga name is a title carried over from the project's beluga submissions.

**Rationale**  
BioSample organism, ENA scientific_name and P4 Table S1 say Monodon monoceros; mapping, heterozygosity and kinship sit at the cohort centre; independent reviewer agreed

**Evidence**  
biosamples.tsv; D1 SRX19522842; P4 Table S1; qc_report.tsv; kinship/samples_stats.tsv; calls.md Species identity  
Policy 27

## DEC13

**What provenance do the de Greef samples carry?**

Other · Settled by an agent · 2026-12-21 · Affects PRJNA1026538

The harvesting community recorded in the BioSample ecotype field, with the single coordinate recorded for that community (basis record); the duplicate pair keeps only Canada: Nunavut ([DEC2](#dec2)).

**Rationale**  
ecotype holds community names that match P2 Table S1 sites; every sample from a community shares one lat_lon

**Evidence**  
biosamples.tsv; P2 Table S1; calls.md Provenance  
Policy 9, 52

## DEC14

**Which biological populations should the samples be assigned to?**

Other · Settled by an agent · 2026-12-21 · Affects PRJNA1026538; SAMN33394077; SAMN29855413

Two: Baffin Bay (western and eastern Baffin Island subgroups of P2 combined) and Northern Hudson Bay (Naujaat/Repulse Bay); SAMN07678023 (no locality), SAMN10519625 (no usable genotypes) and SAMN10872456 (non-WGS) unassigned.

**Rationale**  
P2 PCA/admixture subgroups with low FST and isolation by distance within Baffin Island; northern Hudson Bay distinct in P2 with higher inbreeding and separate Ne and management; report PCA checked

**Evidence**  
P2 Results, Population structure; pca/pca.tsv; calls.md Populations  
Policy 42

## DEC10

**Which paper generated the 60 University of Manitoba resequencing samples, given that the published article could not be obtained?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA1026538

P1 (de Greef et al. 2024, Global Change Biology), link data_availability, read through its bioRxiv preprint P2; P1 stays listed as not obtained.

**Rationale**  
P2 data statement names PRJNA1026538; all 60 sample IDs in P2 Table S2; same authors and study

**Evidence**  
P1; P2; bioprojects.tsv; calls.md Sources  
Policy 2, 12

## DEC11

**Which paper generated the Broad DISCOVAR run of SAMN07678023?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMN07678023

P6 (Zoonomia Consortium 2020), link sample_match.

**Rationale**  
BioSample in Supplementary Table 1, same provider, DISCOVAR 2x250 PCR-free library at the Broad, yield within the paper's range

**Evidence**  
P6; D1 SRX10914524; runs.tsv; calls.md Sources  
Policy 2
