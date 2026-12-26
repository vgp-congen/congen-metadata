# *Balaenoptera acutorostrata* · Review decisions

Prepared by AI review agents on 2026-12-26 · **Reviewed by Tim on 2026-12-26** · [Summary](README.md)

**9 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC2](#dec2) | Data type | Are SAMN05447714 (AT) and SAMN05447716 (PA) pools of distinct animals? | settled |
| [DEC10](#dec10) | Sample type | With no record, collection entry or paper giving its origin, is the minke whale genome Z 30011 wild (possible) or unknown? | settled |
| [DEC11](#dec11) | Sample type | Which passing wild individuals form the default cohort, pruned for close relatives? | settled |
| [DEC6](#dec6) | QC or identity | Does the genetic distinctness and negative F of SAMN37420689 indicate another taxon, a divergent individual, hybrid ancestry or a DNA quality problem? | settled |
| [DEC1](#dec1) | Relatedness | How do relationships calibrate in this 8-genome cohort, and are any likely first-degree or same-genome pairs present? | settled |
| [DEC7](#dec7) | Relatedness | Does POLICY 38 keep MinkeWhale-00, the animal behind the earlier assembly BalAcu1.0, out of the default subset? | settled |
| [DEC9](#dec9) | Other | Which biological populations do the individual genomes form? | settled |
| [DEC3](#dec3) | Metadata | Which paper generated the four PRJNA274879 genomes? | settled |
| [DEC4](#dec4) | Metadata | Which paper generated SAMN37420689 (isolate Z 30011)? | settled |

## DEC2

**Are SAMN05447714 (AT) and SAMN05447716 (PA) pools of distinct animals?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN05447714; SAMN05447716

Yes: each BioSample joins two replicate pools of 18 whales (AT1+AT2: 36 NE Atlantic B. a. acutorostrata; PA1+PA2: 36 western North Pacific B. a. scammoni). pool_seq yes; both fail QC as pool-seq and leave the kinship cohort.

**Rationale**  
Paper methods and Table 2 give 18 animals per pool; run library names identify the pools; BioProject says pooled 2x18

**Evidence**  
P3:Sample preparation; P3:Table 2; runs.tsv LibraryName; BP(PRJNA335553); independent review agreed (calls.md)  
Policy 31, 24, 26

## DEC10

**With no record, collection entry or paper giving its origin, is the minke whale genome Z 30011 wild (possible) or unknown?**

Sample type · Settled by Tim (human) · 2026-12-26 · Affects SAMN37420689

Retain wild (possible) by judgement for Z 30011. Leave its location blank and retain it in the default cohort.

**Rationale**  
Species biology and the comparative sampling design favour wild origin. Acquisition is undocumented. Genetic affinity cannot establish a collection locality.

**Evidence**  
samples.tsv type_evidence, BP(PRJNA1018098), D4, calls.md Z 30011 sample type  
Policy 19, 54

<details>
<summary>Earlier decisions · DEC5</summary>

**DEC5** · 2026-12-22 · agent  
interim: wild (possible), type_basis judgement. Nothing documents how the tissue was obtained, but a minke whale tissue held for a five-species mysticete comparative study is expected to come from a stranded, bycaught, biopsied or harvested wild animal, and no captive origin is credible. A literal reading of POLICY 54 (a provider with no documented context gives unknown) would make it unknown and remove it from the default subset (selected 8 would become 7).

</details>

## DEC11

**Which passing wild individuals form the default cohort, pruned for close relatives?**

Sample type · Settled by an agent · 2026-12-26 · Affects SAMN02192642; SAMN02192644; SAMN02192670; SAMN03339797; SAMN03339798; SAMN03339799; SAMN03339800; SAMN37420689

Retain all eight passing individuals in the North Pacific cohort, including Z 30011 under [DEC10](#dec10). The other seven are Korean bycatch whales.

**Rationale**  
The origin decision is settled without a change to eligibility. No close relatives, duplicates or DNA quality concerns.

**Evidence**  
unrelated.tsv, sample_qc.tsv, [DEC1](#dec1), [DEC6](#dec6), [DEC10](#dec10)  
Policy 14, 41

<details>
<summary>Earlier decisions · DEC8</summary>

**DEC8** · 2026-12-22 · agent  
All eight passing individual genomes (seven Korean bycatch whales, wild; SAMN37420689, wild (possible) under open DEC5). No close relatives, duplicates, concerns or withheld animals; no extended family. Coverage is the North Pacific only: no individual North Atlantic genome passes (the Atlantic data are a pool).

</details>

## DEC6

**Does the genetic distinctness and negative F of SAMN37420689 indicate another taxon, a divergent individual, hybrid ancestry or a DNA quality problem?**

QC or identity · Settled by an agent · 2026-12-22 · Affects SAMN37420689

No: it is a North Pacific common minke from outside the sampled Korean group (closest of all individuals to the documented western North Pacific pool, far from the Atlantic pool). Filtered F -0.196 reflects its variants being rare in a cohort of seven Korean whales; allele balance and the damage screen are ordinary. No other-species, divergent or hybrid flag; DNA quality pass.

**Rationale**  
Pool-affinity likelihoods, private sites, allele-balance and substitution diagnostics against the cohort

**Evidence**  
investigations/pool_affinity.py; kinship/samples_stats.tsv; kinship/substitutions.tsv; kinship/pairs_stats.tsv; P3:Table 2; calls.md Z 30011 genetic placement  
Policy 27, 48, 23

## DEC1

**How do relationships calibrate in this 8-genome cohort, and are any likely first-degree or same-genome pairs present?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN02192642; SAMN02192644; SAMN02192670; SAMN03339797; SAMN03339798; SAMN03339799; SAMN03339800; SAMN37420689

None: all 28 filtered KING values lie between -0.274 and 0.012 (Korean pairs -0.124 to 0.012, IBS0 0.032-0.045; all pairs on 18,645-76,270 joint sites), stable at dp6_gq20, dp10_gq20, on transversions and on the whole panel. Row shifts: SAMN37420689 lower against everyone (KING -0.13 to -0.27, IBS0 0.051-0.060) from population structure; SAMN02192642 and SAMN02192644 lower against the other Korean whales from weak substructure. Seven lead pairs recorded as unrelated or distant.

**Rationale**  
Filtered KING, IBS0, k0 and DP sensitivity against the cohort background; no record links any pair

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/whole/pairs_stats.tsv; investigations/pool_affinity.py; calls.md Kinship  
Policy 25, 34, 41

## DEC7

**Does POLICY 38 keep MinkeWhale-00, the animal behind the earlier assembly BalAcu1.0, out of the default subset?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN02192642

No: POLICY 38 covers the animal the mapped assembly was built from, here SAMEA111380540 (mBalAcu1.1, a Scottish female). MinkeWhale-00 is mapped like any other individual (filtered hom-ALT rate 0.289, within the cohort range 0.263-0.300). It stays a candidate, with a plain note naming the earlier assembly.

**Rationale**  
Different reference animal; the ruling's rationale does not apply

**Evidence**  
P1:Supplementary Table 1; P1:Accession codes; reference_biosample.tsv; kinship/samples_stats.tsv filtered_hom_alt_rate  
Policy 38

## DEC9

**Which biological populations do the individual genomes form?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN02192642; SAMN02192644; SAMN02192670; SAMN03339797; SAMN03339798; SAMN03339799; SAMN03339800; SAMN37420689

One population, North Pacific (B. a. scammoni), holding all eight individual genomes: three by the paper's mtDNA identification, four by shared Korean east-coast origin and genetic cohesion, SAMN37420689 by genetic affinity to the documented western North Pacific pool. Residual structure (SAMN37420689 versus the Korean whales; weak Korean substructure) is described in populations.tsv. Pools left unassigned.

**Rationale**  
Subspecies-level structure is the major contemporary structure; one outlying individual of unknown origin does not define a population

**Evidence**  
P1:main text; P2:Methods; P3:Background; P3:Table 2; investigations/pool_affinity.py; pca/pca_axes.tsv  
Policy 42

## DEC3

**Which paper generated the four PRJNA274879 genomes?**

Metadata · Settled by an agent · 2026-12-22 · Affects PRJNA274879

P2 (Park et al. 2015), link sample_match: sample numbers S30/S34/S35/S37 = MW30/MW34/MW35/MW37 and every per-sample base total in Table S11 equals the run to the base.

**Rationale**  
Several independent details agree; no data statement exists

**Evidence**  
P2:Methods; P2:Additional file 1 Table S11; runs.tsv bases; D2; D6  
Policy 2

## DEC4

**Which paper generated SAMN37420689 (isolate Z 30011)?**

Metadata · Settled by an agent · 2026-12-22 · Affects SAMN37420689

None found: no article or preprint cites the project, study, run or sample accessions or its title; the BioProject links none and does not say unpublished.

**Rationale**  
Full-text, PubMed, PMC, Crossref and GenBank searches in bioprojects.tsv

**Evidence**  
bioprojects.tsv PRJNA1018098 searched; D4; D5; D6; D8  
Policy 2
