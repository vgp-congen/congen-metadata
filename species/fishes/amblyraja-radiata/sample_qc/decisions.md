# *Amblyraja radiata* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Reviewed by Tim on 2026-12-23** · [Summary](README.md)

**13 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC3](#dec3) | Data type | What data type is the reference individual, and which reviewer calls count? | settled |
| [DEC9](#dec9) | Data type | Which paper generated the reference individual's 10x runs? | settled |
| [DEC10](#dec10) | Sample type | Where were these animals born? | settled |
| [DEC2](#dec2) | Relatedness | What do kinship values look like here, and are any relationships resolvable? | settled |
| [DEC4](#dec4) | Other | Can the reference individual's current genotypes be used for ordinary population genomics? | settled |
| [DEC5](#dec5) | Other | Can GN17945's current genotypes be used for ordinary population genomics? | settled |
| [DEC6](#dec6) | Other | Can GN19413's current genotypes be used for ordinary population genomics? | settled |
| [DEC7](#dec7) | Other | Which P1 animals are GN21821, GN21822 and GN21823, and where is GN21823 from? | settled |
| [DEC11](#dec11) | Other | Which biological populations are supported? | settled |
| [DEC12](#dec12) | Relatedness | What is the default unrelated subset? | settled |
| [DEC14](#dec14) | Other | Which chromosome should autosome-only analyses exclude? | settled |
| [DEC15](#dec15) | Other | Where should the inferred genotypes and their effect on population structure be reported? | settled |
| [DEC8](#dec8) | Metadata | Should GN21821 and GN21822 keep the record's Gulf of Maine coordinates? | settled |

## DEC3

**What data type is the reference individual, and which reviewer calls count?**

Data type · Settled by an agent · 2026-12-20 · Affects SAMN09948523

WGS: 10x (all six sheet runs). Reviewer missingness calls (REV2 fail "high missingness"; accepted qc:f_miss&gt;0.2 flags of REV1 and REV2) and REV1's data-type fail are not counted, so criterion 3 is not met and the sample passes the rules.

**Rationale**  
Library names sAmbRad1_10X_n, ENA experiment titles "Whole genome sequencing with 10X linked reads" for each run, and P2 Methods and Supplementary Table 9 (Chromium linked reads for this BioSample).

**Evidence**  
runs.tsv; D2; D3; P2; reviews.json [REV1] [REV2]  
Policy 11, 32

## DEC9

**Which paper generated the reference individual's 10x runs?**

Data type · Settled by an agent · 2026-12-20 · Affects PRJNA1008113

Rhie et al. 2021 (P2), link sample_match.

**Rationale**  
P2 describes 10X Chromium libraries for SAMN09948523; runs are 10x libraries of that BioSample; project hierarchy verified to P2's umbrella; but the project was registered after P2 and holds data P2 does not list, so the link to these runs is inferred.

**Evidence**  
P2:Methods; P2:Supplementary Table 9; D2; D3; D4; D6; calls.md "Source of the reference 10x runs"  
Policy 2

## DEC10

**Where were these animals born?**

Sample type · Settled by an agent · 2026-12-20 · Affects species

All 50 wild: 49 from P1's range-wide sampling of natural populations (46 of them traced to P3's fisheries-survey tissues), and the reference caught at sea in the Gulf of Maine.

**Rationale**  
P1 Methods and Reporting Summary; P3 2.2; reference record and P2 Supplementary Table 8. No source suggests captivity; thorny skate is not farmed.

**Evidence**  
P1; P2; P3; D1  
Policy 19

## DEC2

**What do kinship values look like here, and are any relationships resolvable?**

Relatedness · Settled by an agent · 2026-12-20 · Affects species

Two regional clusters (NEA, NWA). Within-region filtered KING median -0.023 (max 0.005 among ordinary rows), between regions -0.21 (-0.27 to -0.165). No pair exceeds 0.036 and every lead is explained by a shifted row (GN17945 raised, GN19413 raised, reference lowered); no relatives or duplicates are supported. First-degree relatives (expected near 0.25 or above) would be detectable for every sample, including the reference.

**Rationale**  
Full filtered KING versus IBS0 distribution and whole rows inspected on both panels and three depth settings.

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; whole/pairs_stats.tsv; calls.md "Kinship calibration"  
Policy 25, 34

## DEC4

**Can the reference individual's current genotypes be used for ordinary population genomics?**

Other · Settled by an agent · 2026-12-20 · Affects SAMN09948523

Pass with concern: keep the rule pass; flag the DNA quality concern and leave it out of the default subset. Next check: re-call with linked-read barcodes trimmed, or compare with peers downsampled to the same depth at called sites.

**Rationale**  
Effective depth about 5x at QC SNPs (proper pairs 74.7%); heterozygote-based F swings from -0.78 to 0.35 with the genotype filter (NWA peers 0.05-0.11 filtered); KING row low with ordinary IBS0; no mixture signal; no protocol-matched comparison. Not a failure: nothing shows distortion beyond low information, and the fixed depth and missingness criteria pass.

**Evidence**  
kinship/samples_stats.tsv; kinship/pairs_stats.tsv; qc_report.tsv; calls.md "DNA quality: reference individual"; independent review (Fable) agreed  
Policy 23, 11

## DEC5

**Can GN17945's current genotypes be used for ordinary population genomics?**

Other · Settled by an agent · 2026-12-20 · Affects SAMN44979951

Fail by judgement: widespread allele-balance distortion with other-allele reads at homozygous calls; excess heterozygosity (F -0.08).

**Rationale**  
Directed allele-balance shift 0.110 against every partner (cohort median 0.0215); other-allele reads at homozygous calls rise with cohort allele frequency (slope 10x cohort median); heterozygosity raised on 42 of 47 autosomes; filtered F 0.059 against NEA 0.12-0.19; KING raised with every partner. Not regional, not damage, not another species, not depth; true admixture would give balanced heterozygotes. Consistent with DNA from a second thorny skate.

**Evidence**  
kinship/samples_stats.tsv; kinship/hom_bins.tsv; kinship/chromosome_stats.tsv; kinship/substitutions.tsv; kinship/pairs_stats.tsv; calls.md "DNA quality: GN17945"; independent review (Fable) agreed  
Policy 23

## DEC6

**Can GN19413's current genotypes be used for ordinary population genomics?**

Other · Settled by an agent · 2026-12-20 · Affects SAMN44979980

Pass with concern: keep the rule pass; flag and leave out of the default subset. Next check: read-level allele fractions at deep homozygous sites, or mitochondrial reads for a second haplotype.

**Rationale**  
A weaker version of GN17945's signature (other-allele reads at homozygous calls rising with frequency, slope 0.0125 against median 0.0023; most mixed homozygotes in the cohort; shift 0.044; KING row mildly raised) with little genotype-level effect (filtered F within NWA peers; skew not concentrated).

**Evidence**  
kinship/samples_stats.tsv; kinship/hom_bins.tsv; kinship/chromosome_stats.tsv; calls.md "DNA quality: GN19413"; independent review (Fable) agreed  
Policy 23

## DEC7

**Which P1 animals are GN21821, GN21822 and GN21823, and where is GN21823 from?**

Other · Settled by an agent · 2026-12-20 · Affects SAMN44979991; SAMN44979992; SAMN44979993

They are P1 Table S1 sAmbRad2, sAmbRad3 and sAmbRad5 (GN21823 = sAmbRad5; the order of the other two tentative). GN21823 is P1's single Western Norway animal: publish location "Norway: Western Norway", no coordinates, basis judgement, replacing the record's Gulf of Maine. GN21821 and GN21822 are P1's two remaining Gulf of Maine animals.

**Rationale**  
Table S1 names 46 sheet samples; the three unnamed rows match the three remaining runs by GenomeArk volume; the 46 named animals account for every P1 region except GoM 2 and W-NW 1; only GN21823 clusters with NEA, and only then do the clusters reproduce P1's NWA 21 / NEA 28 split. Count and sampling frame, not clustering alone.

**Evidence**  
P1:Methods; P1:Table S1; P1:Supplementary Data 1; D1; D6; D8; kinship/pairs_stats.tsv; papers_notes.md; calls.md "GN21821-GN21823 and the Western Norway animal"; independent review (Fable) agreed  
Policy 9, 10

## DEC11

**Which biological populations are supported?**

Other · Settled by an agent · 2026-12-20 · Affects species

Two: Northeast Atlantic (28: Norway, Greenland, Iceland and GN21823) and Northwest Atlantic (22: Gulf of Maine, Canada and the reference).

**Rationale**  
P1 finds two clusters with ancestry perfectly matching the NEA/NWA split, FST 0.17-0.19 between and 0.002-0.004 within, K = 1 within each; our KING shows the same split with no overlap.

**Evidence**  
P1:Results; kinship/kinship.html; populations.tsv  
Policy 36

## DEC12

**What is the default unrelated subset?**

Relatedness · Settled by an agent · 2026-12-20 · Affects species

All 47 eligible passing wild samples, with no kinship restriction; GN17945 fails, and the reference and GN19413 are withheld as DNA quality concerns.

**Rationale**  
No relationship supported ([DEC2](#dec2)); both populations well represented (Northeast Atlantic 27, Northwest Atlantic 20).

**Evidence**  
unrelated.tsv; [DEC2](#dec2); [DEC4](#dec4); [DEC5](#dec5); [DEC6](#dec6)  
Policy 14

## DEC14

**Which chromosome should autosome-only analyses exclude?**

Other · Settled by Tim (human) · 2026-12-23 · Affects species

Exclude chromosome 46 (CM021411.1) as X. The assembly-labelled X (CM021409.1, SUPER_44) is autosomal. Flag this in the species notes. Reproducing the original QC panel requires omitting both, leaving 47 primary chromosomes. All other panel choices stand.

**Rationale**  
Niwa et al. resolve the label discrepancy. Depth and heterozygosity separate the 26 males and 21 females only on chromosome 46.

**Evidence**  
P5:Results and SI Appendix Fig. S2; D5; kinship/sex.tsv; kinship/chromosome_stats.tsv; publication/notes.md  
Policy 44

<details>
<summary>Earlier decisions · DEC1</summary>

**DEC1** · 2026-12-20 · agent  
Primary panel: the 47 numbered chromosomes other than 44 and 46 (CM021366.1-CM021414.1 except CM021409.1 and CM021411.1). CM021409.1 (assembly label X, SUPER_44) and CM021411.1 (chromosome 46, X-like in this cohort) are analysed separately as sex-linked; CM021416.1 (MT) organellar; unlocalized and unplaced scaffolds unassigned.

</details>

## DEC15

**Where should the inferred genotypes and their effect on population structure be reported?**

Other · Settled by Tim (human) · 2026-12-23 · Affects species

Include individual QC VCF inferences and the PCA comparison in the publication notes only. Retain both populations and all QC and cohort decisions. No hybrid flag or individual introgression note.

**Rationale**  
Historical introgression at one segregating locus. Local PC1 tracks report PC2 within the Northwest. Both interval halves give the same assignments. P1 supports all three counts and names both heterozygotes.

**Evidence**  
P1:Fig. 2, Methods, Discussion, Supplementary Data 1; investigations/skate_chromosomes.py; publication/notes.md  
Policy 42, 48

<details>
<summary>Earlier decisions · DEC13</summary>

**DEC13** · 2026-12-21 · agent  
No flag and no per-sample note. The HB allele is historical introgression at one locus, segregating as a common polymorphism of the Northwest Atlantic population, not recent crossing of any animal. It is described at population level in populations.tsv (Northwest Atlantic) and calls.md. No animal shows evidence of recent interspecific crossing.

</details>

## DEC8

**Should GN21821 and GN21822 keep the record's Gulf of Maine coordinates?**

Metadata · Settled by an agent · 2026-12-20 · Affects SAMN44979991; SAMN44979992

No. Keep "USA: Gulf of Maine" (record, supported by P1 counts) and leave coordinates empty, with a note.

**Rationale**  
The point 42.4343 N 70.4812 W was submitted identically for all three sAmbRad animals with date "missing" and is wrong for GN21823, so it cannot be trusted for either of the others; no correction stands out.

**Evidence**  
biosamples.tsv; D8; [DEC7](#dec7); independent review (Fable) leaned the same way at low-moderate confidence  
Policy 9
