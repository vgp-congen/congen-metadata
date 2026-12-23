# *Petromyzon marinus* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

**17 current decisions** · 1 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC4](#dec4) | Other | Where did larva Pm#1 come from, given that P2 lists it from the River Rhine but its genotypes group with the Great Lakes samples? | open |
| [DEC6](#dec6) | Data type | Is the "larvae" sample a pool? | settled |
| [DEC10](#dec10) | Data type | The SRA strategy of the liver run is WCS: what data type is it? | settled |
| [DEC5](#dec5) | Sample type | What sample type is the Maryland larva? | settled |
| [DEC7](#dec7) | Sample type | What sample type are the four adults fin-clipped at the Oir river in June 2020? | settled |
| [DEC8](#dec8) | Sample type | What sample type are the Great Lakes adults, and do they get a population note? | settled |
| [DEC9](#dec9) | Sample type | What sample type and origin does larva #144 get? | settled |
| [DEC17](#dec17) | Sample type | What sample type are the USNM voucher skims? | settled |
| [DEC1](#dec1) | QC or identity | Which sequences form the primary kinship and DNA-quality panel? | settled |
| [DEC11](#dec11) | QC or identity | Do any passing samples need a DNA quality note, concern or judgement failure? | settled |
| [DEC2](#dec2) | Other | How are relationships calibrated in this cohort? | settled |
| [DEC3](#dec3) | Relatedness | Are the blood and liver samples of Male7219 one genome, and which copy is kept? | settled |
| [DEC12](#dec12) | Relatedness | Can kinship be assessed for the four 2.4-2.9x genome skims? | settled |
| [DEC13](#dec13) | Other | Which samples form the default cohort? | settled |
| [DEC14](#dec14) | Other | Which biological populations are supported? | settled |
| [DEC16](#dec16) | Other | Does P2 generate the two P. marinus runs? | settled |
| [DEC15](#dec15) | Metadata | Which papers generated the two Male7219 runs? | settled |

## DEC4

**Where did larva Pm#1 come from, given that P2 lists it from the River Rhine but its genotypes group with the Great Lakes samples?**

Other · Open by an agent · 2026-12-22 · Affects SAMN08109817

interim: wild (possible); location left empty with both accounts in location_notes; stays a default-cohort candidate. Only the authors (or a human with access to their sample records) can settle the source.

**Rationale**  
P2 Table S1 row matched by tissue; genetics contradict the river (KING about 0 with Great Lakes adults, -0.84 to -0.92 with all European samples). Independent review agreed with the interim call.

**Evidence**  
P2:SI Table S1; kinship/pairs_stats.tsv; calls.md "Pm#1"  
Policy 9, 10, 19

## DEC6

**Is the "larvae" sample a pool?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN37687933

pool_seq = no.

**Rationale**  
One named BioSample and library, no pooling statement, and allele balance like single animals at similar depth (ab_mid 0.864, tails 0.031/0.009, private_ab_out 0.044).

**Evidence**  
R:tissue; kinship/samples_stats.tsv; kinship/qc_comparisons.tsv  
Policy 31, 23

## DEC10

**The SRA strategy of the liver run is WCS: what data type is it?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN44282437

WGS.

**Rationale**  
P4 used the liver reads as genome-wide somatic reads for depth comparison; GENOMIC/RANDOM library of 162 Gb; genotype-identical to the blood WGS. Disagreement noted in attention.

**Evidence**  
P4:Results; runs.tsv  
Policy 11

## DEC5

**What sample type is the Maryland larva?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMN37687933

wild (possible); location USA: Maryland, Leonardtown from the record.

**Rationale**  
Native-range locality and native Atlantic genotypes favour a field-caught ammocoete, but no source describes how it was obtained.

**Evidence**  
R:geo_loc_name; R:tissue; kinship/pairs_stats.tsv  
Policy 19

## DEC7

**What sample type are the four adults fin-clipped at the Oir river in June 2020?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMN37687925; SAMN37687927; SAMN37687929; SAMN37687931

wild, basis record; location France: Oir river.

**Rationale**  
Adults sampled at a named river on recorded dates; no account of captivity; no paper found.

**Evidence**  
R:geo_loc_name; R:collection_date; R:dev_stage; R:tissue  
Policy 19

## DEC8

**What sample type are the Great Lakes adults, and do they get a population note?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMN06921184; SAMN23067069; SAMN44282437

wild, basis record, with the note introduced population (Great Lakes).

**Rationale**  
Records say strain Wild and a Great Lakes spawning run; P3 states sea lampreys invaded the Great Lakes in the 1930s.

**Evidence**  
R:strain; D2 (PRJNA385973 target); P3:Introduction  
Policy 19

## DEC9

**What sample type and origin does larva #144 get?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMN08109816

wild, basis paper; location Rhine River (no country), basis paper.

**Rationale**  
P2 Table S1 row #144 matched by name and tissue; genotypes agree with the European samples. The same column fails for Pm#1 ([DEC4](#dec4)), which lowers but does not remove confidence here.

**Evidence**  
P2:SI Table S1; kinship/pairs_stats.tsv  
Policy 9, 19

## DEC17

**What sample type are the USNM voucher skims?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMN52826238; SAMN55037059; SAMN55037060; SAMN57239938

wild, basis record, with the recorded collection localities and coordinates.

**Rationale**  
Field-collected museum vouchers (trawl or electrofishing surveys).

**Evidence**  
R:samplingProtocol; R:collected_by; BP(PRJNA720393)  
Policy 19

## DEC1

**Which sequences form the primary kinship and DNA-quality panel?**

QC or identity · Settled by an agent · 2026-12-22 · Affects species

Nuclear panel of the 84 assembled chromosomes CM110116.1-CM110199.1; no sex-linked or organellar sequences; unplaced and unlocalized scaffolds in the whole panel only.

**Rationale**  
The 84 chromosomes match the somatic karyotype (1N = 84); no sex-specific somatic chromosomes are known; germline-specific chromosome G1 (old chr81) is absent; all samples are somatic tissue or whole larvae.

**Evidence**  
D3; P3; P4; kinship/panel.json; kinship/chromosome_stats.tsv  
Policy 25, 44

## DEC11

**Do any passing samples need a DNA quality note, concern or judgement failure?**

QC or identity · Settled by an agent · 2026-12-22 · Affects SAMN06921184; SAMN08109816; SAMN08109817; SAMN44282437; SAMN37687925; SAMN37687927; SAMN37687929; SAMN37687931; SAMN37687933

No. All nine passing samples pass without notes.

**Rationale**  
Allele balance, homozygote other-allele reads, Ti/Tv and transversion checks are ordinary within comparison groups; the Oir adults share mildly wider allele-balance tails as a group, explained by their low heterozygosity; the two 13-19x larvae show depth-expected spread.

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/substitutions.tsv  
Policy 23, 47

## DEC2

**How are relationships calibrated in this cohort?**

Other · Settled by an agent · 2026-12-22 · Affects species

Three genetic clusters (Great Lakes, Europe, native Atlantic North America). Distinct animals within a cluster score filtered KING -0.028 to 0.004 (IBS0 0.031-0.043); between clusters -0.24 to -0.92. One same-genome pair (0.4956, IBS0 0.0001); no first- or second-degree relatives among the deep samples. The four USNM skims share too few sites to assess.

**Rationale**  
Within-cluster background is tight and stable across depth settings and panels; a first-degree pair would stand far above it.

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/whole/pairs_stats.tsv  
Policy 25, 34, 41

## DEC3

**Are the blood and liver samples of Male7219 one genome, and which copy is kept?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN23067069; SAMN44282437

Same animal, records match; keep SAMN44282437 (higher mean depth 65.93 vs 57.98); SAMN23067069 fails as a duplicate.

**Rationale**  
Shared animal ID Male7219 in both records, P4 statement, filtered KING 0.4956 with 10 opposite homozygotes in 83,818 sites. Independent review agreed.

**Evidence**  
R(SAMN23067069):name; R(SAMN44282437):isolate; P4; kinship/pairs_stats.tsv; reviews.json REV1 REV2  
Policy 13, 22, 34

## DEC12

**Can kinship be assessed for the four 2.4-2.9x genome skims?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN52826238; SAMN55037059; SAMN55037060; SAMN57239938

No: flag: insufficient kinship information on all four (they also fail QC on depth).

**Rationale**  
SAMN55037059 has no scorable partner; the others share only 54-2,800 filtered sites per pair.

**Evidence**  
kinship/samples_stats.tsv; kinship/pairs_stats.tsv  
Policy 25, 14

## DEC13

**Which samples form the default cohort?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN06921184; SAMN08109816; SAMN08109817; SAMN44282437; SAMN37687925; SAMN37687927; SAMN37687929; SAMN37687931; SAMN37687933

All nine passing wild or possibly wild samples, none removed for relatives: three Great Lakes-type, five European, one native Atlantic.

**Rationale**  
No close relatives; the duplicate copy fails QC; no genome sample, haploid-like or insufficient-kinship animal among the passing samples.

**Evidence**  
unrelated.tsv; pairs.tsv; [DEC2](#dec2); [DEC3](#dec3)  
Policy 14, 41, 38

## DEC14

**Which biological populations are supported?**

Other · Settled by an agent · 2026-12-22 · Affects species

Three: Great Lakes landlocked (introduced), Europe, native North American Atlantic; SAMN55037059 unassigned.

**Rationale**  
Major genetic structure with tight within-group background and deep between-group differentiation; Great Lakes population has an independent recent history (P3). Pm#1 placed by genotype only, with its provenance conflict noted.

**Evidence**  
kinship/pairs_stats.tsv; P3; pca/  
Policy 42

## DEC16

**Does P2 generate the two P. marinus runs?**

Other · Settled by an agent · 2026-12-22 · Affects PRJNA420358

Yes, data_availability: the data statement gives the BioSample range SAMN08109814-SAMN08109820 that holds both sheet samples.

**Rationale**  
BioSample range rather than BioProject or run range; corroborated by Table S1 and read volumes.

**Evidence**  
P2; D1  
Policy 2

## DEC15

**Which papers generated the two Male7219 runs?**

Metadata · Settled by an agent · 2026-12-22 · Affects SAMN23067069; SAMN44282437

Blood run SRR16928913: P3 (data_availability). Liver run SRR30991392: P4 (accession_in_text).

**Rationale**  
P3 deposits comparative data under PRJNA779416 and reports the 486 M blood read pairs; P4 names the liver run and is the only paper found that does.

**Evidence**  
P3; P4; D1  
Policy 2
