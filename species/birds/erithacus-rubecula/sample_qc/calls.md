# Judgement calls: *Erithacus rubecula*

This is a fresh review under SPEC 0.2 by v2-b31, dated 2026-12-21. Decision IDs refer to `decisions.tsv`. Source keys refer to `sources.tsv`.

## Roster and sources

The sheet holds 65 samples from three BioProjects.

| BioProject | Samples | What they are | Source | Link |
|---|---|---|---|---|
| PRJEB71790 | 63 | Blood samples of robins from central, northern and southern Spain and Ceuta | P1, a bioRxiv preprint by Langebrake et al. 2026 | data statement names PRJEB71790 (DEC2) |
| PRJEB22206 | 1 | The genome individual bEriRub2 (SAMEA4760689) | P3, the genome note by Dunn et al. 2021 | Table 1 lists the experiments of the four sheet runs (DEC3) |
| PRJNA545868 | 1 | The B10K genome bird OUT-0015 (SAMN12253986) | P4, Feng et al. 2020 | Supplementary Table 1 lists the three sheet runs (DEC4) |

No `sample_match` links were needed.

**Gap: P1's Table S1 (P2).** Table S1 is in a separate Supplementary Information PDF. bioRxiv refused that PDF five times on 2026-12-21 with HTTP 429 (Cloudflare rate limit). It is recorded as `not obtained`. Without it:
- the birds' sites, dates and sexes come from the BioSamples;
- no coordinates are available for the Spanish samples;
- the five relatives P1 excluded cannot be identified by name;
- the southern bird that clusters with GU is matched only by inference (below).

No decision depends on Table S1 alone.

## Sample type

**63 PRJEB71790 birds: `wild` (paper; DEC5).** P1's methods describe the sampling in these words: blood samples "sampled at seventeen locations across Europe from populations that were classified as either migratory or resident", classified by "ringing and capture-recapture analyses". P1 also lists the regional fieldwork and blood-sampling permits. The BioSamples give a field site, collection date, sex, ring-style name and a population-level "Migratory phenotype" for each bird. No source mentions captivity or release, so no competing origin is plausible.

**SAMEA4760689: `wild` (paper; DEC15).** The genome note says: "A blood sample was taken from the brachael vein of a live bird during routine health checks of populations in Eagle, Lincolnshire, UK", and the birds were "caught and handled under a British Trust for Ornithology ringing licence". Its coordinates (53.193716, −0.689135) give the provenance.

**SAMN12253986: `wild` (paper; DEC12).** P4's sample table gives the following for this bird:
- source: the Mouritsen group;
- specimen ID "colour ring: ER59grey";
- Site "Botanical Garden Oldenburg", 53.15 N 8.16 E;
- blood tissue;
- an empty "Captivity details" cell.

That column is filled for the captive birds in the table (55 of 363 rows), so the blank is weak support only. Robins are not bred in captivity by that group in any source I saw. If this bird had been held in aviaries, it would still have been caught in the wild. No competing origin is more than hypothetical.

Limits:
- The collection date is not recorded.
- The subspecies is given as "rubecula (?)".
- Whether the bird bred locally or was a passage migrant is unknown. The location is the sampling site.

The independent reviewer agreed with all three type calls (see "Independent review").

## Data type

**SAMEA4760689: `WGS: 10x` (paper; DEC6).** The evidence agrees for every sheet run:
- P3's methods describe "10X Genomics read cloud sequencing libraries".
- P3's Table 1 lists the 10X Genomics Illumina data as ERX3341631–ERX3341634.
- The four sheet runs ERR3316121–ERR3316124 are exactly those experiments (ENA run report, D2).
- Each experiment's LIBRARY_CONSTRUCTION_PROTOCOL is "Chromium genome" (D1).

**SAMN12253986: `WGS` (paper; DEC13).** The sheet combines three libraries:

| Run | Library | Bases |
|---|---|---|
| SRR9853701 | 180 bp short-insert | 70.0 Gb |
| SRR9853700 | 3 kb mate-pair | 39.5 Gb |
| SRR9853703 | 5 kb mate-pair | 42.8 Gb |

Mate-pair libraries are 54% of bases. That is not clear dominance, so POLICY 11's default `WGS` applies. No reviewer calls exist on this sample, so the choice has no QC effect. Its 55% duplicate rate fits the mate-pair libraries, and its genotype statistics are ordinary.

All 63 PRJEB71790 samples are Illumina DNA PCR-free WGS (P1 methods). No pools.

## DNA quality

### Species screen

All samples are blood or modern tissue. The damage screen shows nothing unusual:
- heterozygote Ti/Tv is 1.73–1.88, median 1.82;
- the C>T skew fraction is 0.10–0.34, with the high end only in the shallow PN1886.

Two comparison groups were defined from the BioSample "Migratory phenotype" (`kinship/comparison_groups.tsv`):

| Group | Birds | Median filtered F | Median het_ratio |
|---|---|---|---|
| Resident-site birds (Sierra Ojén, Ceuta) | 26 | 0.059 | 0.95 |
| Migrant-site birds | 37 | 0.007 | 1.01 |

Allele-balance tails and shifts do not differ between the groups. The residents' higher homozygosity is a population difference that P1 also reports ("Homozygosity in all resident groups is significantly higher"). It is not a quality signal.

### SAMEA4760689 (genome individual)

The call is **fail by judgement**, `qc_problems` = "genotype-dependent missingness (high-depth homozygous-reference genotypes missing)" (DEC7).

**Rule result: pass.** The reviewers' records are:
- REV1 manual fail: "aberrant correlation between missingness and coverage".
- REV2 manual fail: "aberrant depth vs missingness relationship".
- Both reviewers accepted the `qc:f_miss>0.2` and `qc:het_f<-0.1` flags.

All of these name missingness judged against depth, or heterozygosity. On `WGS: 10x` data those are disregarded (§6.4). "Aberrant" names nothing more specific than the missingness, so it adds no problem. The rule result is therefore pass, and the data type decides it: as plain WGS, both reviewers' fails would count.

**What the genotypes show.** I checked these in the QC VCF; the independent reviewer reproduced them.
- **Missing genotypes carry reads.** Of its `./.` genotypes, 20,878 carry reads. Their median DP is 58, ALT depth is 0 and GQ is 0 with PL "0,0,x". Other samples have about 1,300 such genotypes each, at median DP about 10.
- **Missingness tracks genotype.** On the primary autosomes its missing rate falls with cohort ALT frequency: 24.6% below 0.1, 20% at 0.2–0.3, 13.6% at 0.5–0.6 and 2.1% at 0.9 and above. It also rises with depth: 6–10% below DP 40 and 33–39% at DP 50–100 (independent reviewer's count).
- **Missingness is not regional.** It is 0.17–0.23 on every autosome (`chromosome_stats.tsv`), and 0.29 on Z.
- **The missing calls are homozygous reference.** It has 16,666 heterozygotes on the autosomes, the same absolute number as its peers. Restoring the no-calls as 0/0 gives a heterozygote rate of 0.194, against a cohort median of 0.193.
- **So called-site heterozygosity is inflated.** Raw heterozygote rate is 0.2455 against about 0.19. Filtered F is −0.284; het_ratio is 1.32.
- **Called genotypes otherwise look ordinary.** Allele-balance tails are 0.0072 and 0.0018, and ab_shift is 0.0053, all inside the cohort range. ab_mid_def (0.059) and vis_homref (0.0062) are the highest among deep samples, but small.

**Alternatives checked.**
- *Genome-sample construction (POLICY 38).* This explains the absence of homozygous-ALT calls: 10 on the autosomes, filtered_hom_alt_rate 0.00006. It also explains its 419 private sites: the independent reviewer counted 441 where it is the only REF carrier. It does not explain missing homozygous-REF calls that carry 50–60 reference-only reads.
- *Allele-frequency ascertainment of the thinned VCF.* Not the driver; the missingness follows depth and genotype.
- *A regional or sex-chromosome effect.* Ruled out by the uniform rate across autosomes.
- *Low depth.* Ruled out: the missing calls are the deepest.

The cause is unknown. The calls behave like a caller artefact specific to this 10x sample. A lone 10x sample cannot test the protocol.

**Why fail rather than pass with notes.** Roughly a quarter of its homozygous-reference genotypes are absent in a genotype-dependent way, across the whole genome. Any ordinary per-individual statistic from these calls is biased:
- heterozygosity is inflated by about 27%;
- F reads as strong excess heterozygosity;
- allele counts lean toward ALT.

This is genotype-level evidence of widespread, material distortion (POLICY 47), not missingness or F alone. Recovering usable calls would need re-genotyping, which counts as special processing with new calls.

**Practical effect.** The sample is the genome individual, so it never enters the default cohort (POLICY 38). The call changes only its published `qc` column.

**Independent reviewer's reading.** The reviewer reached **pass with notes** (about 60%; fail by judgement about 30%; concern about 10%). Its reasoning was that the called genotypes are ordinary and the bias is fully described by a note. It said a ruling that "genotype-dependent missingness on this scale is itself material distortion" would move it to fail, with similar wording. The disagreement is about where that line lies, not about the facts. I record it here and put the general question in `proposals.md`.

### SAMEA115094667 (PN1886)

The call is **pass with notes** (DEC8). It passes the fixed criteria: mean depth 7.27×, F_MISS 0.094, no reviewer calls.
- **Depth explains pipeline F.** Its median genotype DP is 5. Pipeline F (0.18) and raw F (0.17) come from heterozygote dropout. Filtered F is −0.035 on the 14,132 sites that pass DP ≥ 8; that is 17% of the panel, against about 97% for peers.
- **The dp6 F (−0.27) carries little weight.** It is a GQ selection effect at DP 6–7.
- **Allele-balance diagnostics rest on very little.** There are only 25 heterozygotes at DP ≥ 15. Its ab_shift (0.0023) is ordinary.
- **Its Ti/Tv (1.73) is the cohort minimum.** It is computed on few heterozygotes and is not a damage signal for blood.
- **The kinship signal is clear.** It is the first-degree pair with PN1890 below.

P1 excluded it "with a high proportion of missing genotypes". That is the same low-coverage fact, and it is not a failure here. The published note records both. The independent reviewer agreed.

No other sample needed a DNA-quality note or concern.

## Species identity

All birds are recorded as *Erithacus rubecula*. On the primary panel every sample has 64 scorable partners. Median KING runs from −0.097 to −0.011 and follows the resident/migrant split. No sample is divergent beyond that structure.

P4 gives SAMN12253986's subspecies as "rubecula (?)". This is uncertain and comes from a paper, not the record, so no subspecies note is added.

## Sex checks

Recorded BioSample sexes (M/F/m/f/male/female) agree with the Z and W data for all 65 samples:
- females have Z heterozygote rate about 0.01, Z relative depth about 0.5, and W called;
- males have Z heterozygote rate about 0.16–0.20, relative depth about 1.0, and W mostly missing.

The panel uses the NCBI sequence report:
- **primary:** 31 autosomes plus the chr33 unlocalized scaffold;
- **sex-linked:** Z (LR812112.1 plus 8 unlocalized scaffolds) and W (LR812130.2 plus 6 unlocalized scaffolds);
- **organellar:** none in the assembly.

## Kinship calibration

DEC1, POLICY 25; `kinship/kinship.html`.

**Background.** The cohort has two genetic clusters:
- migrant sites: Guadarrama, northern Spain, the north coast and the German bird;
- resident sites: Sierra Ojén and Ceuta.

| Comparison | Median filtered KING |
|---|---|
| Within Guadarrama | −0.005 |
| Within northern Spain | −0.010 |
| Within Sierra Ojén | −0.008 (99th percentile about 0.026) |
| Migrant–resident pairs | about −0.06 to −0.09 |

IBS0 is about 0.03 within sites.

**Genome-sample leads.** The genome individual SAMEA4760689 is the lowest-IBS0 partner of many birds (IBS0 about 0.026–0.028). It lacks homozygous-ALT calls, and its homozygous-REF calls are often missing (DEC7). Its KING with everyone is background. These leads are recorded as `unrelated or distant`.

**First-degree pairs.** Three pairs stand far apart from the background. All are stable at `dp6_gq20`, `dp10_gq20` and transversions only, and all appear in the whole panel.

- **SAMEA115094667–SAMEA115094669** (PN1886–PN1890, DEC9): KING 0.248, 7 opposite homozygotes in 14,082 joint sites (IBS0 0.0005, k0 0.016).
  - Shared heterozygosity is 0.51, so this is not a duplicate.
  - The shallow PN1886 does not create the signal. With unrelated partners on the same calls it shows ordinary background, e.g. SAMEA115094641: 416 opposite, IBS0 0.030.
  - Raw PLINK KING (0.101) is depressed by its dropout.
  - Both are female, sampled on the same day at Mirador del Fito.
  - Their Z opposite fraction (0.19) is typical of unrelated females (median 0.186). That fits mother and daughter, whose Z chromosomes come from different fathers' lines, rather than sisters. Parent–offspring is the reading.
- **SAMEA115094644–SAMEA115094646** (N328777–N328798, DEC10): KING 0.243, 10 opposite in 81,666 sites (k0 0.004).
  - Both are female, sampled on consecutive days at two Sierra Ojén sub-sites.
  - Z opposite fraction is 0.155, female background, consistent with mother and daughter.
- **SAMEA115094618–SAMEA115094620** (N790315–N790318, DEC11): KING 0.231, IBS0 0.0057 (k0 0.19). That is the full-sibling pattern; first degree either way.
  - A male and a female sampled together at Sierra de la Demanda.
  - Z opposite fraction is 0.003, against a male–female median of 0.097. This fits a shared paternal Z.

**Weaker ties.** These are recorded and cost no samples (POLICY 41):
- **SAMEA115094632–SAMEA115094645:** KING 0.088, k0 0.64; second to third degree; both male, Sierra Ojén.
- **SAMEA115094611–SAMEA115094612:** KING 0.053, k0 0.76; about third degree; Guadarrama. KING falls to 0.013 on the whole panel. These two are male and female, so sex-linked sites lower the whole-panel value.

**Background tail.** SAMEA115094647–SAMEA115094648 (KING 0.0255, k0 0.87, strict 0.016) tops a continuous Sierra Ojén tail. It is called `unrelated or distant` with low confidence. The next pairs (0.016 and below) are background. The Ceuta pair SAMEA115094671–SAMEA115094672 (0.015) also sits in the resident tail; Ceuta has only three birds.

**Whole panel.** The same three first-degree pairs lead. No relationship appears on only one panel.

**Agreement with other evidence.**
- P1 excluded five relatives among its 125 birds. This fits three first-degree pairs here, though the birds are not named.
- The pipeline reviewers' tool caught 618–620 and 644–646 but missed 667–669, because raw PLINK KING is depressed by PN1886's depth.

No sample needs `flag: insufficient kinship information`.

## SAMEA115094643 (inferred match to P1's southern-site migrant)

DEC14, POLICY 10.

**P1's statement.** "One individual from the southern sample site clusters in all of the analyses within the GU individuals ... sampled in mid-August". P1 reads this as early dispersal or migration.

**The candidates.** All 23 Sierra Ojén samples were considered. Only SAMEA115094643 (N328758, collected 2005-08-26) groups with the migrants:
- its median KING is −0.005 with the Guadarrama birds and −0.058 with the other Ojén birds;
- it lies on the migrant side of report PC1 and the Guadarrama side of PC3;
- every other Ojén bird has median KING of −0.002 to −0.015 within Ojén and −0.040 to −0.070 with Guadarrama.

**The match.** It is among the August Ojén samples (2005-08-26 to 08-30). The count (one) and the site agree, and the genetic pattern is unique. The one discrepancy is that P1 says "mid-August" and the record says 26 August. Its ring number sits within the Ojén 2005 ring series (N328758 alongside N328777 and N328798), which argues against a label swap.

**What follows from the match.**
- The location stays the recorded sampling site (record basis).
- A location note says it may have been a dispersing or migrating bird.
- A note states the genetic grouping.
- It is assigned to the migrant population.
- It stays wild and passing, and it stays in the default cohort. Geography is not reassigned from clustering.

Confidence in the match is moderate to high. It is marked inferred in `attention`.

## Populations

DEC16, POLICY 42.

**Two populations are assigned.**
1. **Continental migrants (39 birds):** Guadarrama, northern Spain, the north coast, SAMN12253986 (Germany) and SAMEA115094643.
2. **Continental residents (25 birds):** Sierra Ojén and Ceuta.

**Basis.**
- P1 reports "clear population separation between all continental migrants, continental residents" and Macaronesia, and treats its continental residents (southern Spain, Ceuta, Morocco) as one group.
- In our report PCA (46,204 sites, 61 fitted), PC1 (5.3% of variance) splits the two groups with no overlap: migrants −0.124 to −0.073, residents 0.138 to 0.177.
- The KING distributions above agree.

**Residual structure.**
- PC2 separates the three Ceuta birds from Sierra Ojén. P1 sees an Africa–Europe split in its phylogeny only.
- PC3 separates Guadarrama from the northern migrant sites. P1 says Guadarrama is differentiated and sister to the southern residents.

Both are within-population structure, not grounds to split.

**Germany.** The German bird is placed with the migrants by extrapolation: P1's German migrants (MG) group with Iberian migrants, and this bird's KING profile matches the migrant background.

**Unassigned.** The UK genome individual is left unassigned. It is a single bird of a different region, its genotypes are distorted (DEC7), and no source places it.

## Default cohort

DEC17, POLICY 41.

| Step | Count |
|---|---|
| Sequenced | 65 |
| Pass QC (SAMEA4760689 fails, DEC7) | 64 |
| Passing wild | 64 |
| Candidates | 64 |
| Selected | 61 |

The standard selection leaves out one bird of each first-degree pair:
- SAMEA115094618 (27.3×, kept SAMEA115094620 at 28.2×);
- SAMEA115094646 (kept SAMEA115094644);
- SAMEA115094667 (7.3×, kept SAMEA115094669 at 48.4×).

The two weaker ties cost nothing. There is no extended family: the three pairs are isolated, and the next ties are second degree or weaker. No haploid-like samples (maximum filtered F 0.10), no concerns and no `selection.tsv` changes.

**Coverage of the 61.** Both populations and every site are covered:
- 37 migrants (Guadarrama 10, northern Spain 19, north coast 6, Germany 1, plus SAMEA115094643);
- 24 residents (Sierra Ojén 21, Ceuta 3).

**Limitations.**
- The resident group is mostly one site, Sierra Ojén.
- Ceuta has three birds.
- The set is pruned for close relatives only; the two weaker ties remain.

## Independent review

A separate reviewer was given the evidence files and rules before my answers and read only. Its results:
- **Agreed:**
  - all data types (SAMEA4760689 `WGS: 10x`, SAMN12253986 `WGS`);
  - all sample types (`wild`, paper, for the 63 PRJEB71790 birds, SAMEA4760689 and SAMN12253986);
  - PN1886 pass with notes;
  - the three first-degree pairs (high confidence);
  - 632–645 and 611–612 as weaker ties;
  - 647–648 as background (low confidence).
- **Raised:** the SAMEA115094643 match, the "Covadonga"/"covadonga" case difference (normalized) and the genome-sample IBS0 leads. All three are handled above.
- **Disagreed:** on SAMEA4760689's DNA-quality outcome (pass with notes against my fail by judgement), as described in that section.

## Figures

The report shows four figures:
- **PCA** coloured by population;
- **relatedness**;
- **heterozygosity**, comparing filtered F with pipeline F, coloured by population;
- **QC**, depth against missingness, coloured by group.

The map is left out: only 2 of 65 samples have coordinates. The 63 Spanish birds have no coordinates, because P1 Table S1 (P2) was not obtained.

## Sign-off

- **Date and reviewer:** 2026-12-21, v2-b31. Fresh review under SPEC 0.2 from baseline commit `d429668`. POLICY rulings 1–55 applied.
- **Sources checked:**
  - congen-metadata inputs for the species (sheet, runs, BioSamples, BioProjects, reference BioSample, GenomeArk QC files, reviews.json, sources.json);
  - the GenomeArk QC VCF and diagnostic PCA;
  - P1 (bioRxiv preprint, full text);
  - P3 (genome note v1, full text);
  - P4 (B10K paper and Supplementary Tables 1–2);
  - ENA experiment XMLs and run reports (D1, D2);
  - ENA and NCBI project records (D3);
  - NCBI sequence report for GCA_903797595.2;
  - Europe PMC, Crossref and bioRxiv searches as logged in `bioprojects.tsv`.
- **Remaining gaps:**
  - P2 (P1's Supplementary Information, Table S1) was not obtained: HTTP 429 five times. Consequences: no coordinates for the Spanish samples; the SAMEA115094643 match is inferred; the paper's five excluded relatives are unnamed.
  - P1 is a preprint; no journal version found.
  - The later version of P3 was not read.
- **Independent check:** a Fable reviewer read the evidence and rules before my answers, read-only. It agreed on all data types, sample types, PN1886 and the relationships. It disagreed on SAMEA4760689: pass with notes against my fail by judgement (DEC7). The general question is in `proposals.md`. A human may wish to confirm DEC7; it affects only the genome individual's published QC column.
- **Counts:**

  | Stage | Count |
  |---|---|
  | Sequenced | 65 |
  | QC pass | 64 |
  | Passing wild | 64 |
  | Candidates | 64 |
  | Selected | 61 |

- **Open decisions:** none.
- **Validation:** `python3 src/validate.py erithacus-rubecula` gives 0 errors, 0 warnings.
- **Report:** I inspected the generated report (text extraction of `report.html` and `papers.md`):
  - the usable count and loss steps (65 → 64 → 61);
  - collections by source paper;
  - the decisions list (17 settled, 0 open);
  - the QC failure and flag tables;
  - PCA, relatedness, heterozygosity and QC figure captions and legends;
  - the population table;
  - reanalysis notes A1–A5.
