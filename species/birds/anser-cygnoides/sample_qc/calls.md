# anser-cygnoides: judgement calls

Fresh review under SPEC 0.2 by v2-b4, 2026-12-21. 302 sheet samples from 21 BioProjects, mapped to the
female Taihu goose assembly GCA_040182565.1. Almost all are domestic geese. Nine undomesticated swan geese of
unrecorded origin are the only wild candidates; seven form the default cohort.

## Sources and what they cover

Source papers were found for 15 of the 21 BioProjects (bioprojects.tsv). Six have none after the searches
recorded there: PRJNA813978 (the five "Wild swan goose" animals and 32 domestic geese), PRJNA835238 and
PRJNA835242 (embryos), PRJNA1103430 (Zhijin white geese), PRJNA313495 (a pooled Taihu goose sample) and
PRJNA656093 (a Lion-head genome). P13 (Zhang et al. 2025) reuses PRJNA722049, PRJNA767757 and PRJNA678815; P14
(Ni et al. 2023) describes other swan geese (PRJNA814334) and is used only as context for how "wild swan goose"
is used in Chinese goose studies. Per-sample yields match the sheet runs for P2, P3 and P5 (P2/P3 report clean
data at 0.78-0.98 of the SRA bases; P5 clean reads equal the SRA bases exactly). P1 has no per-sample table.

## Species identity and hybrid ancestry (DEC2, DEC17)

**Landes geese are Anser anser.** 36 BioSamples carry organism "Anser cygnoides" but breed "Landes" or "Landes
geese": SAMN12896844; SAMN12896845; SAMN12896846; SAMN12896847; SAMN12896848; SAMN12896849; SAMN12896850;
SAMN12896851; SAMN12896852; SAMN12896853; SAMN12896854; SAMN12896855; SAMN12896856; SAMN12896857; SAMN12896858;
SAMN12896859; SAMN12896860; SAMN12896861; SAMN12896862; SAMN12896863; SAMN12896864; SAMN12896865 (PRJNA575503);
SAMN12886251; SAMN12886252; SAMN12886253; SAMN12886254; SAMN12886255; SAMN12886256; SAMN12886257; SAMN12886258
(PRJNA575114); SAMN16538662; SAMN16538663; SAMN16538664; SAMN16538665; SAMN16538666; SAMN16538667 (PRJNA671609).

- Identification (direct route, POLICY 27): Landes is a French domestic breed of greylag origin. P5, the source of
  PRJNA671609, writes "Landes (A. anser)"; P1 "European geese (e.g., the Landaise goose, LDG) descended from the
  greylag goose"; P6 lists "three graylag goose breeds (LD, RM and HT)"; P2 "Yili and European domestic geese
  originated from the greylag goose". The organism field is the submitters' default.
- Genetics, from an exploratory kinship run with the Landes geese retained (commit 149a16f; numbers preserved
  here). Pipeline PC2: Landes 0.145 to 0.160; every other animal -0.026 to 0.074 (the 0.074 is the Tianfu hybrid,
  next 0.004). Filtered KING of Landes to non-Landes animals: median -2.44 (swan-goose-lineage animals among
  themselves -0.13, Landes among themselves -0.01). Homozygous-ALT rate against the swan-goose reference 0.09-0.11
  versus 0.03-0.06. At near-diagnostic markers, with each set of Landes held out of the reference panel
  (investigations/ancestry_markers.py; 2,056-2,455 markers), every Landes goose has a Landes-type allele share of
  0.90-0.99; Chinese breeds and swan geese 0.01-0.07. Divergence is an order of magnitude beyond the structure
  within the swan-goose lineage.
- Alternatives: the marker set is defined with the Landes panel (hence the hold-out); reference bias alone
  cannot give a coherent breed-wide shift; no greylag reference specimen is in the data, so the species name
  rests on the literature. SAMN12896850 has the lowest share (0.898, more heterozygous calls at about 7x); minor
  swan-goose admixture in that animal is not excluded and would not change the call.
- Effect: `other species: Anser anser`, QC fail, out of kinship; they are bred lines and were never candidates.

**Hybrids.** Both are bred lines, so the flags only move them to PCA projection.
- SAMN13281505 (Tianfu maternal line genome animal, P11). P5: "The Tianfu meat geese breed was a composite of
  87.5 % Landes (A. anser) and 12.5 % of Sichuan White geese". Markers: Landes-type allele share 0.56 (480
  swan-type homozygous, 985 heterozygous, 730 Landes-type homozygous), non-swan calls on 30 of 32 chromosomes in a
  mosaic (chromosome 3 mostly Landes-type, chromosome 1 mostly heterozygous). Pipeline PC2 midway. Ordinary allele balance
  and chromosomal blocks favour ancestry over a mixture. The 87.5% figure is for the meat breed; the marker share in this maternal-line animal is an approximate indicator of ancestry.
  `flag: hybrid between Anser anser and Anser cygnoides`.
- SAMN16538650 (CB01, Sichuan White, PRJNA671609). No record of a cross; the same university farm keeps Landes,
  Sichuan White and Tianfu geese (P5 Methods). Markers: share 0.19 made almost entirely of heterozygous calls
  (1391 / 792 / 9), in whole-chromosome blocks (chromosomes 4, 5 and 16, CM079380.1, CM079381.1 and CM079392.1,
  nearly all heterozygous; many chromosomes clean), consistent with recent hybrid ancestry and possible backcrossing. The pedigree is undocumented. Batch-mate CB02 scores 0.011. Highest heterozygosity in
  its batch (filtered F -0.12 against about 0.17). Ordinary allele balance and the distribution across chromosomes favour ancestry over a DNA mixture. The call rests on the marker analysis; PCA barely moves it. Same flag.
- Wild swan geese, SG geese and the zoo goose score 0.06-0.07, slightly above the domestic breeds (0.01-0.02), as
  scattered heterozygous calls with no blocks: shared ancestral variation in a more diverse lineage, not
  introgression. No note.
- LH04 and LH05 (Lianhua white) have extreme negative KING to everyone but no Landes-type alleles (0.016,
  0.019): their pattern is inbreeding (DNA quality section), not ancestry.

Independent reviewer (Fable), given the rules and evidence only: other species for all 36 (high confidence),
hybrid flag for SAMN13281505 (high) and SAMN16538650 (moderate-high). No disagreement.

## Data type and pooling (DEC8, DEC9)

- 23 Sichuan White embryo samples (PRJNA835238, PRJNA835242) and 3 tissue samples (PRJNA868424) are non-WGS.
  SRA calls every run WGS, but the library names (`_methy`, `_RNAseq`, `_ATAC`, `_lncRNA`), the BioProject texts
  (BS-seq, lncRNA-seq; Hi-C, ATAC-seq, RNA-seq), ENA design descriptions and, for PRJNA868424, the paper (P8:
  "mRNA was isolated using oligo (dT) magnetic beads") all say otherwise. The 12 bisulfite samples have pipeline F
  near -3 and dominate pipeline PC1, as bisulfite-converted reads would. Each sample with two library kinds is
  `non-WGS: RNA-seq, methylation` or `non-WGS: RNA-seq, ATAC/chromatin`.
- Pools: the ten WugangTong samples (PRJNA1152750) are five equal-sized runs from each of two 30-goose DNA pools
  (P7; ENA design "sequenced followed by fastq merge"); SAMN04562602 is recorded "pooled male and female" with
  the name "95-108taihugoose". The shared `isolate` values between the two WugangTong pool series are replicate
  labels, not one animal (pairs.tsv).

## Sample type (DEC4-DEC7)

Domestic breeds are `bred line` from breed records and the source papers (DEC7). Their farm or sampling places
are kept in `location_notes`; no domestic animal has a wild founding locality.

**SAMN26533436; SAMN26533437; SAMN26533438; SAMN26533439; SAMN26533440** (G_SW_1-5, PRJNA813978): `wild
(possible)`, judgement. For: BioSample breed "Wild swan goose" and a project of "wild and domestic geese". Against:
"wild" stands opposite the domestic breeds and may name the undomesticated form rather than a birthplace (P10
calls a zoo-held swan goose a "wild goose"; P14's "wild swan geese" are reared by a licensed company), there is no
paper, place, date or holder, and swan geese are kept in captivity in China. Genetics fit either origin: the
five are mutually unrelated (filtered KING -0.03 to 0.01), ordinary in DNA quality, and cluster with the other
undomesticated swan geese. `unknown` is the adjacent alternative; the explicit label tips it to wild (possible).
Asking the submitters (South China Agricultural University) is the check that could settle it.

**SAMN21928433; SAMN21928434; SAMN21928435; SAMN21928436** (SG1-4, PRJNA767757, P2): `wild (possible)`,
judgement. P2 selected "wild populations of swan and greylag geese" and calls them "their wild ancestors, the swan
goose (A. cygnoides) (SG, n = 4)", origin "China", but gives no capture place, holder or method. Three of the four
are a parent and two offspring (DEC14), which fits a captive flock or a reared clutch at least as well as a wild
family caught together. The genetics place them with the other undomesticated swan geese and show no domestic or
greylag ancestry. Not `paper`: the paper describes the taxon's role, not a sampling event. P2 gives only "China",
which is not used as provenance for animals of uncertain origin.

**SAMN12257601** (P10): `captive (possible)` with `origin unknown: may be wild-born or captive-bred`. P10: "a
3-year-old wild goose (Anser cygnoides) provided by the Silamulun Zoo of Tong Liao"; the paper defines "wild
goose" as a name ("one female Anser cygnoides ('wild goose' hereafter") against "Anser cygnoides Linn. var
domestica ('domestic goose' hereafter)". A zoo animal with unrecorded birthplace (AGENTS, zoo rule). The record
coordinates (43.37 N 122.15 E) mark the zoo and are not provenance. Genetically it is an ordinary undomesticated
swan goose, unrelated to the others.

Independent reviewer: wild (possible) for both groups (low and low-to-moderate confidence; `unknown` defensible
for the G_SW geese), captive (possible) for the zoo bird. No disagreement.

## Chromosome panel and kinship calibration (DEC19)

- Panel: 37 autosomes (CM079377.1-CM079414.1 without CM079412.1); Z (CM079416.1) and W (CM079415.1)
  sex-linked; no organellar sequence. Among the 63 animals above 20x, Z depth relative to the autosomes is about
  0.45 in 54 (46 recorded female, 8 unrecorded) and about 0.9 in 9 (6 recorded male), as ZW predicts.
  Heterozygosity on Z is about 0.025 in both groups, so part of the Z panel is diploid or cross-mapped in
  females; Z is out of the primary panel anyway.
- DEC19 corrects the chromosome count in DEC1. Its thresholds and the pair assessments remain unchanged.
  The final panel in kinship/panel.json contains 37, with chromosome 36 excluded. The PCA uses the same panel.
- At the 156 QC SNPs on chromosome 36 (CM079412.1), the 176 birds with Z/autosome median depth below 0.7
  have 37.0–54.7% heterozygous calls. The 53 above that threshold have 0–7.34%. Recorded sexes agree with
  this grouping for all 90 birds with recorded sex in PRJNA989585 and PRJNA813978 combined.
- Of 148 individual genomes with sex recorded, 41 disagree with the genomic pattern. Of the 39 recorded
  males with a ZW-like pattern, 22 are from PRJNA722049, 16 from PRJNA662026 and one is SG3
  (SAMN21928435, PRJNA767757). The two recorded females with a ZZ-like pattern are SAMN13281505 and
  SAMN15770947. Keep submitted labels. No selected bird has a discrepancy.
- A comparison with greylag goose GCA_964211835.1 found ordered matches to W (OZ124267.1, 10.95–13.69 Mb)
  across most of chromosome 36. We checked G_GE_1, G_GE_5, G_WZ_5 and G_WZ_4 using indexed BAM intervals.
  Most male reads sampled from the first 1.5 Mb matched Z when remapped against greylag Z and W alone.
  W origin and Z cross-mapping are likely. The physical placement remains unresolved.
- Calibration over 229 individual WGS animals (kinship.html, pairs_stats.tsv): same genome at filtered KING
  0.50 with no opposite homozygotes; likely first degree at about 0.18-0.28 with IBS0 at or below 0.003-0.0045
  (parent and offspring near zero); second degree or weaker at about 0.09-0.17 with IBS0 0.004-0.007; same-breed
  background up to about 0.06-0.09 with IBS0 0.008-0.014 (domestic breeds are inbred). Pairs with under 30,000
  joint sites (most animals at 7-8x) get lower confidence. No whole-row shift apart from LH04, LH05 and the two
  hybrids, whose very negative KING to everyone follows from their heterozygosity. Primary and whole panels agree
  (largest KING difference 0.13, for LH04 against distant animals; only G_GE_2 with the failed G_GE_3 crosses
  0.09 between panels, 0.091 against 0.070).
- Leads: 280 pairs. 7 close relatives, 16 more distant relatives, 6 same-genome pairs; the rest are rank leads
  inside the background. Comparison groups (comparison_groups.tsv) follow study batches and the undomesticated
  swan geese.

## Duplicates (DEC10, DEC11)

- SAMN26740341 and SAMN36175430 (ST1, ST01); SAMN26740350 and SAMN36175366 (HY1, HY_B1); SAMN26740351 and
  SAMN36175369 (HY2, HY_B4); SAMN26740352 and SAMN36175375 (HY3, HY_Y2). The same sequencing data deposited
  twice by one group (identical spots and bases; filtered KING 0.5000, no discordance; P2 Table S2 and P3 Table
  S2 list them under both names). Same genome, records compatible (labels and replicate numbers differ; the
  PRJNA989585 records add place and sex). The PRJNA989585 records are kept by the tie rule; the PRJNA817006
  records fail as duplicates.
- SAMN16814083 and SAMN16814086 (LX06, LX09); SAMN16814082 and SAMN16814087 (LX05, LX10). Filtered KING 0.4991
  and 0.4975, no opposite homozygotes among 57,758 and 43,858 sites, heterozygote sets almost identical (3563 of
  3567/3572 shared), unchanged at dp10 and on transversions, from distinct runs. A parent and offspring would
  share about half their heterozygotes (SG1-SG2 0.50). Records compatible: breed, tissue and provider agree; names
  and numbers differ with no documented history (P1 itself removed LX09 and LX10 for "PI_HAT>0.5"). Kept for depth:
  SAMN16814086 and SAMN16814082; SAMN16814083 and SAMN16814087 fail as duplicates.
- Independent reviewer: same genome, records compatible for all six (high confidence).

## Relatives among the wild candidates (DEC14)

SG1-SG2 and SG2-SG3: filtered KING 0.230 and 0.226 with 13 opposite homozygotes among about 39,000 and 42,000
sites (2 at dp10): parent and offspring. SG1-SG3: KING 0.276, 114 opposite (IBS0 0.003, about a fifth of the
unrelated rate of 0.013): full siblings. SG2 is the shared parent (its F of -0.02 rules out an offspring of a
sibling mating). Against SG4 each has 451-502 opposite homozygotes with KING near zero. All three pairs `close
relative`, `separate`, high confidence. The five G_SW geese, SG4 and the zoo bird are unrelated to everyone.
Independent reviewer agreed.

## DNA quality (DEC18, DEC13)

Every cohort member was screened against its batch group (comparison_groups.tsv) on filtered F, F_MISS, allele
balance (ab_shift, ab_mid_def, both tails), homozygote other-allele reads, heterozygote ratio, private-site
balance, the damage screen (C>T skew and private counts) and transversion sensitivity. Outliers:

- **SAMN26533449** (G_GE_3, Gang goose, 28x): fail by judgement, "widespread allele-balance distortion and
  other-allele reads at homozygous sites (mixed DNA strongly suspected)". Against the other 62 animals above 20x: heterozygotes below
  20% ALT 0.047 (median 0.0086; second only to SAMN01830643) and above 80% ALT 0.035 (median 0.0037, highest);
  mid-band deficit 0.107 (median 0.040); median directed shift 0.030 (median 0.006); other-allele read fraction at
  homozygotes rising steadily across all 20 cohort-frequency bins to 0.03, slope 0.019 (median 0.002, next
  highest 0.006). Predictions checked: genome-wide (skew above the deep-peer median on 23 of 25 well-covered
  autosomes), a heterozygote excess (ratio 1.11, filtered F 0.027 against 0.088-0.110 in its four Gang
  batch-mates), and a strongest partner (G_GE_2, shift 0.061, gap 0.014). One NovaSeq run like its batch-mates,
  so depth and platform do not explain it; lower inbreeding alone would not raise both tails and the
  frequency-dependent homozygote signal. G_GE_2 is also a probable second-degree relative. At sites where one of the four other Gang geese uniquely carries a different allele within the comparison group, reads from G_GE_3 support alleles characteristic of all four birds. No donor is identified (investigations/scores.py).
  Reviewer: fail, moderate to high; pass with concern only if "material" is read strictly, since the mixture
  fraction is a few percent.
- **SAMN01830643** (BGI_Goose, the Zhedong genome animal of P9, 28x, four runs from two library sets of 2013 and
  2015): pass with concern, "allele-balance distortion of unknown cause"; check genotypes and allele balance
  separately in the two library sets. It has the lowest mid-band share (0.708, median 0.838), the highest deficit
  (0.152) and median shift (0.043), raised tails (0.047, 0.018) on every well-covered autosome, and filtered F
  0.051 against 0.085-0.124 in Zhedong White geese. But the homozygote slope is barely raised (0.006), no partner
  stands out (gap 0.0002) and the skew leans to low ALT fractions, so a mixture is not shown and short old
  HiSeq 2000 libraries remain a technical alternative. I first leaned to failure; the independent reviewer read
  it as a concern because the cause is open and a per-library check could change use, and I agree.
- **SAMN16814070** and **SAMN16814071** (LH04, LH05, Lianhua white, close relatives): filtered F 0.59 and 0.48,
  heterozygote ratio 0.45 and 0.57 against batch medians of 0.09 and 1.00 at similar depth, with ordinary allele
  balance and heterozygosity per chromosome ranging from near zero to normal: runs of homozygosity from
  inbreeding. `DNA quality note`. P1 lists LH05 among animals removed for relatedness, not quality.
- SAMN16538650 and SAMN13281505: heterozygosity and private-site excess explained by greylag ancestry (above).
- Small outliers left as passes: SAMN36175376, SAMN36175415 and SAMN16073403 (allele-balance tails from under
  210 deep heterozygotes at 7-8x, within or just outside their depth-matched peers); SAMN41053465 (F_MISS and C>T
  skew explained by half the depth of its batch); SAMN15770947 and SAMN19666339 (ordinary among deep animals).
- Wild candidates: the five G_SW geese match each other on every measure; SG1-SG4 match the P2 batch at 9x.
  SG4 has 51 private sites against 14-19 for SG1-SG3, which share variants within their family; its allele
  balance, damage screen and transversion change are ordinary. No concern.

No animal has filtered F at or above 0.90; none lacks kinship information.

## Default cohort (DEC15)

Candidates: the nine passing `wild (possible)` geese. Selected: SAMN26533436; SAMN26533437; SAMN26533438;
SAMN26533439; SAMN26533440; SAMN21928434; SAMN21928436. SAMN21928433 and SAMN21928435 leave as close relatives of
SAMN21928434 (the family keeps one member, the deepest). The zoo bird is captive (possible) and not a candidate.
Project, sex and coverage coincide. The five G_SW birds are ZW-like at 27–29× and SG2 and SG4 are ZZ-like at 9–10×.
Limitations: every selected animal is `wild (possible)`; no sampling place is known, so geographic coverage of the
wild swan goose range cannot be judged; the two studies' animals are unrelated across sets. The PCA fit keeps
SG3 rather than SG2 from the family (pca.py breaks ties differently from derive.py; proposals.md).

## Populations and PCA (DEC16)

- Report PCA (17,449 sites, 213 fitted): PC1 (4.9%) is a north-south gradient of the domestic breeds (Zi and
  Huoyan against the Guangdong breeds); PC2 (2.7%) separates the Lion-head geese and the Magang/Wuzong cluster;
  PC4 (2.0%) separates all ten undomesticated swan geese (-0.21 to -0.31) from every domestic animal (-0.10 to
  0.15).
- `Swan goose (undomesticated)`: the ten swan geese, a genetic cluster of unknown origin. `Chinese domestic geese`:
  211 individual WGS animals of swan-goose-derived breeds, with strong breed structure to be treated as strata.
  Landes (another species), the two hybrids, pools, non-WGS samples and duplicate copies are unassigned.

## Independent review record

Two independent reviews (Fable), each given the rules and evidence before any answer:
1. Species identity and hybrids (Landes, Tianfu, CB01): agreed with all three calls.
2. Sample types (G_SW, SG, zoo), DNA quality (G_GE_3, BGI_Goose), identity (six same-genome pairs) and the SG
   family: agreed on all except BGI_Goose, where it preferred pass with concern to my initial lean to failure; I
   adopted its reading (above).

## Sign-off

- Date: 2026-12-21. Reviewer: v2-b4. Baseline commit: d429668 (fresh review under SPEC 0.2, POLICY 1-55).
- Sources checked: P1-P14 (14 papers, all archived), ENA run reports for all 21 BioProjects (D1), ENA run and
  experiment XML for representative runs (D2), the assembly sequence report (D3), NCBI and ENA BioProject records
  (D4). No source paper for PRJNA813978, PRJNA835238, PRJNA835242, PRJNA1103430, PRJNA313495 and PRJNA656093. No
  paper was paywalled or missing; supplements not archived: P10 Fig. S1 and Tables S1-S2, P13 Supplementary Tables.
- Remaining gaps: the origin and sampling place of the nine wild candidates (no capture records); per-library
  check for SAMN01830643; recorded-sex conflicts noted above.
- Independent checks: two Fable reviews (above); no outstanding review need.
- Counts: sequenced 302; individual WGS of this species 229; QC pass 222; passing wild (wild or wild (possible))
  9; candidates 9; selected 7.
- Validation: `python3 src/validate.py anser-cygnoides` 0 errors, 0 warnings. Report built and inspected: the usable
  funnel (302 sequenced, 229 individual WGS of this species, 222 pass QC, 9 wild or possibly wild, 9 eligible, 7
  selected), collections by source paper, 16 settled decisions, QC flags and the DNA-quality follow-up row, the
  PCA (PC1-2, PC1-4), relatedness, QC and heterozygosity figures, populations and the reanalysis notes; papers.md
  lists every BioProject with its source or search record.
- Open decisions: none.

## Human review

Tim approved the seven-bird default cohort, population assignments and all existing QC outcomes on 2026-12-23.
DEC17 and DEC18 qualify the proposed backcross history and mixture interpretation. The review corrects the
sex discrepancy count and the historical chromosome count in DEC1 (DEC19). See publication/notes.md and its four
figures. The assembly follow-up remains separate from this sample review.
