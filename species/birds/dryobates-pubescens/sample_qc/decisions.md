# *Dryobates pubescens* · Review decisions

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

**11 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC2](#dec2) | Data type | What library type is the single sheet run SRR25382985? | settled |
| [DEC3](#dec3) | Data type | Are the genotypes of the genome individual, a 10x sample with F_MISS 0.19 at 23.6x and filtered F -0.32, suitable for ordinary use? | settled |
| [DEC11](#dec11) | QC or identity | Do any other samples show a DNA quality problem, including the elevated homozygosity of SAMN32543619, the old LSUMZ tissues and the high SNP count reported for SAMN48575287? | settled |
| [DEC1](#dec1) | Relatedness | How are relationships calibrated in this cohort and which pairs are related? | settled |
| [DEC5](#dec5) | Other | Which county is the origin of the B10K genome female: Cowell County (dataset description) or Powell County (specimen record)? | settled |
| [DEC6](#dec6) | Other | Does the male-like Z and W pattern of a bird recorded as female undermine its record provenance? | settled |
| [DEC9](#dec9) | Other | Which biological populations are supported? | settled |
| [DEC10](#dec10) | Other | What is the default cohort? | settled |
| [DEC4](#dec4) | Metadata | What is the origin of KU tissue 15939, which has no specimen record or locality? | settled |
| [DEC7](#dec7) | Metadata | Which paper is cited as the source of PRJNA917637: the Science Advances paper whose data statement names it, or the earlier Molecular Ecology paper on the same 140 genomes? | settled |
| [DEC8](#dec8) | Metadata | Are record coordinates that coincide with a city or town named in the museum record usable as provenance? | settled |

## DEC2

**What library type is the single sheet run SRR25382985?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN12629497

WGS: 10x (notes 10x; reviewer exceptions for missingness and heterozygosity apply)

**Rationale**  
Run-specific experiment title states whole-genome sequencing with 10X linked reads; library name and BioProject agree; protocol field empty

**Evidence**  
D2 (SRX21121214 TITLE, DESIGN_DESCRIPTION); D1 (filereport_PRJNA1462765); BP(PRJNA1462765); independent reviewer agreed (calls.md)  
Policy 11

## DEC3

**Are the genotypes of the genome individual, a 10x sample with F_MISS 0.19 at 23.6x and filtered F -0.32, suitable for ordinary use?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN12629497

Pass with notes: DNA quality note that missing genotypes fall almost entirely at homozygous sites while the heterozygote count is ordinary, so heterozygosity per called site and F are biased; drop the draft reviewer-derived flag note

**Rationale**  
Absolute heterozygote counts match the ten PRJNA1264660 peers (15,436 raw vs 15,093-15,439; 6.13 million genome-wide vs 5.9-6.4 million); missingness uniform across all autosomes; called genotypes ordinary (unimodal allele balance, lowest c_hom); small excess of imbalanced private heterozygotes only

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; kinship/het_hist.tsv; kinship/hom_bins.tsv; qc_report.tsv; individuals.het; individuals.imiss; reviews.json REV1; independent reviewer (calls.md)  
Policy 23, 47, 11, 39

## DEC11

**Do any other samples show a DNA quality problem, including the elevated homozygosity of SAMN32543619, the old LSUMZ tissues and the high SNP count reported for SAMN48575287?**

QC or identity · Settled by an agent · 2026-12-22 · Affects species

All other 20 samples pass with no DNA quality note

**Rationale**  
Allele balance, homozygote reads, private heterozygotes and substitution spectra are within their depth-matched groups; SAMN32543619 heterozygosity deficit (filtered F 0.19) is uneven across chromosomes (0.45-0.96 of peers) with ordinary allele balance, as expected for runs of homozygosity; no C&gt;T excess in the 1998-2006 tissues; SAMN48575287 is ordinary in our genotypes

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/chromosome_stats.tsv; kinship/substitutions.tsv; P9:Supplementary Table 2  
Policy 23, 47

## DEC1

**How are relationships calibrated in this cohort and which pairs are related?**

Relatedness · Settled by an agent · 2026-12-22 · Affects species

No pair is related: all 210 pairs have filtered KING -0.2198 to 0.0026 and k0 0.82-1.58, the unrelated background with population structure; all 34 rank leads are unrelated or distant (high confidence), and no first- or second-degree relative is present

**Rationale**  
Filtered KING and IBS0 for all pairs show no value above zero; structure (East vs Rocky Mountains vs Pacific Northwest) and low heterozygosity of SAMN32543619 push KING negative; genome-individual effect lowers IBS0 for SAMN12629497 pairs; same picture at dp6_gq20 and dp10_gq20 and on the whole panel

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/whole/pairs_stats.tsv; P10:Methods (the authors excluded first- and second-degree relatives and kept all ten PRJNA1264660 downy woodpeckers)  
Policy 25, 34, 41

## DEC5

**Which county is the origin of the B10K genome female: Cowell County (dataset description) or Powell County (specimen record)?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN02314405

USA: Montana, Powell County, Marcum Mountain; no coordinates

**Rationale**  
The LSUMZ record for tissue no. 21955 gives Marcum Mountain, Powell County, Montana, female, matching the tissue number, locality name and sex in the dataset description; Montana has no Cowell County

**Evidence**  
D3:description; D4 (LSUMZ 213028); R:country  
Policy 9, 12

## DEC6

**Does the male-like Z and W pattern of a bird recorded as female undermine its record provenance?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN32543607

Keep the record provenance and female record; flag the discrepancy in attention; no change to type, QC or eligibility

**Rationale**  
Z depth 0.89 and Z heterozygosity 0.197 match the males and W depth is low, but a sex-associated anomaly alone cannot change a label or declare a swap; the bird clusters with the Midwest and East birds in the PCA and kinship, so a swap with a western bird is excluded; the FMNH record gives no sex

**Evidence**  
kinship/chromosome_stats.tsv; kinship/sex.tsv; P3:Table S1; D4 (FMNH 485368); pca/pca.tsv  
Policy 44, 9

## DEC9

**Which biological populations are supported?**

Other · Settled by an agent · 2026-12-22 · Affects species

East (16), Rocky Mountains (2), Pacific Northwest (2); SAMN02314405 (Montana) unassigned

**Rationale**  
P3 recovers four clusters (East, Pacific Northwest, Rocky Mountains, Alaska); our PCA separates the same three sampled groups on PC1 and PC2; extrapolation to unsampled localities only where genetics agree

**Evidence**  
P3:Results; populations.tsv; pca/pca.tsv; kinship/pairs_stats.tsv  
Policy 42

## DEC10

**What is the default cohort?**

Other · Settled by an agent · 2026-12-22 · Affects species

All 20 passing wild or possibly wild candidates; no close relatives, duplicates, divergent individuals, hybrids or DNA concerns; the genome individual SAMN12629497 is excluded by rule

**Rationale**  
No separate links exist ([DEC1](#dec1)); no sample has filtered F &gt;= 0.90 or insufficient kinship information; population coverage East 15, Rocky Mountains 2, Pacific Northwest 2, unassigned 1

**Evidence**  
unrelated.tsv; pairs.tsv; kinship/samples_stats.tsv  
Policy 14, 41, 38

## DEC4

**What is the origin of KU tissue 15939, which has no specimen record or locality?**

Metadata · Settled by an agent · 2026-12-22 · Affects SAMN09081280

wild (possible), type_basis judgement; no location

**Rationale**  
P6 names only the provider (University of Kansas Biodiversity Institute); no specimen record found; a museum tissue of a native wild woodpecker favours wild origin but a collection accession alone gives no origin

**Evidence**  
P6:Methods; P6:Table 1; D4 (KU queries); D6; independent reviewer agreed (calls.md)  
Policy 19, 54

## DEC7

**Which paper is cited as the source of PRJNA917637: the Science Advances paper whose data statement names it, or the earlier Molecular Ecology paper on the same 140 genomes?**

Metadata · Settled by an agent · 2026-12-22 · Affects PRJNA917637

Source P1 (data_availability); P2 and its preprint P3 recorded as a companion source for the same sequencing

**Rationale**  
P1 names the BioProject and reports sequencing the 140 genomes; P3 has the same sample IDs but leaves the accession blank and P2 could not be read

**Evidence**  
P1:Data and materials availability; P3:Table S1; R(SAMN32543607):isol_growth_condt  
Policy 2, 12

## DEC8

**Are record coordinates that coincide with a city or town named in the museum record usable as provenance?**

Metadata · Settled by an agent · 2026-12-22 · Affects SAMN32543625; SAMN32543631

Keep them, with location_notes saying they mark the named city or town (Seattle, uncertainty 13.5 km in the museum record; Buckley), not a recorded capture point

**Rationale**  
The BioSample points equal the museum georeference of Seattle and fall at Buckley; the place agrees across sources and the precision is adequate for population work; nothing is odd beyond the coarse precision

**Evidence**  
D4 (UWBM 85226, UWBM 121544); R:lat_lon  
Policy 9, 52
