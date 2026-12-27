# *Camelus dromedarius* · Review decisions

Prepared by AI review agents on 2026-12-27 · **Reviewed by Tim on 2026-12-27** · [Summary](README.md)

**19 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC11](#dec11) | Duplicates | Are Varis and Drom800 one animal? | settled |
| [DEC3](#dec3) | Data type | What data type is the Targui genome on the sheet? | settled |
| [DEC4](#dec4) | Data type | Does the PRJNA510735 run (LibrarySelection PCR) make Drom820 non-WGS? | settled |
| [DEC1](#dec1) | Sample type | What sample type do the sequenced dromedaries have? | settled |
| [DEC6](#dec6) | QC or identity | How are the two recorded dromedary x Bactrian hybrids classified? | settled |
| [DEC7](#dec7) | QC or identity | Is Sample_192 a recent dromedary x Bactrian hybrid? | settled |
| [DEC2](#dec2) | Other | What biological provenance do domestic camels get? | settled |
| [DEC5](#dec5) | Other | Are the genotypes of SAMEA114604943 usable for ordinary population genomics? | settled |
| [DEC8](#dec8) | Other | How are the minority Bactrian-marker tracts in the other Iranian dromedaries recorded? | settled |
| [DEC10](#dec10) | Relatedness | How are relationships read in this cohort? | settled |
| [DEC12](#dec12) | Relatedness | Are Sample_194 and Sample_200 one genome? | settled |
| [DEC13](#dec13) | Relatedness | Are Sample_199 and ID2 one genome? | settled |
| [DEC14](#dec14) | Other | Are Racing_3, Racing_9 and Racing_10 one genome? | settled |
| [DEC15](#dec15) | Relatedness | Are Racing_5 and Racing_11 one genome? | settled |
| [DEC16](#dec16) | Other | Can the 30 PRJEB67314 BioSamples be matched to the 29 animals of P1? | settled |
| [DEC17](#dec17) | Relatedness | Which samples form the default cohort pruned for close relatives? | settled |
| [DEC18](#dec18) | Other | Do the raised other-allele read slopes of TrD and Racing_8 affect use? | settled |
| [DEC20](#dec20) | Other | Should the Sample_199 genome (also SAMN25390691), whose Bactrian-marker tracts cover about 228 Mb with a 55 Mb tract, be flagged as a recent backcross rather than noted as introgression? | settled |
| [DEC21](#dec21) | Other | Which biological populations can be assigned? | settled |

## DEC11

**Are Varis and Drom800 one animal?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN03252735; SAMN03365959

Yes, records match; keep SAMN03252735 (31.4x), SAMN03365959 fails as its duplicate.

**Rationale**  
Shared isolate Drom800, date and place; P7 alternate ID Waris; identical genotypes

**Evidence**  
pairs.tsv; biosamples.tsv; P7:Supplementary Data 1; P8:Methods  
Policy 13, 22

## DEC3

**What data type is the Targui genome on the sheet?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN04455907

WGS: mate pair (note mate pair); it fails QC by rule anyway (missingness 0.57, depth 3.2x).

**Rationale**  
The sheet holds only the NMP3 and NMP8 Nextera mate-pair runs; the PCR-free runs of the same animal are not on the sheet

**Evidence**  
P15:Methods; D3 SRX1600073, SRX1600077; runs.tsv  
Policy 11

## DEC4

**Does the PRJNA510735 run (LibrarySelection PCR) make Drom820 non-WGS?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN03365963

No: data_type WGS. SRR8352543 is a 48.7 Mb BAM of the animal's whole-genome reads mapped to Bactrian Y contigs, a subset of shotgun reads, not amplicons.

**Rationale**  
Design description "whole-genome seq. library"; P11 Table S1 file name and methods; strategy/selection fields cannot decide alone

**Evidence**  
D3 SRX5163468; P11:Table S1; P11:Methods  
Policy 11

## DEC1

**What sample type do the sequenced dromedaries have?**

Sample type · Settled by an agent · 2026-12-21 · Affects species

All 109 are bred line (domestic camels, including the dromedary x Bactrian crosses); none is wild, possibly wild or captive.

**Rationale**  
Domestic species whose wild form is extinct; every source describes owned herds, farms, a breeding centre, stations, a riding school, racing ranches or a slaughterhouse animal; no feral (Australian) samples

**Evidence**  
P1; P2; P3; P4; P6; P7; P8; P10; P12; P13; P14; P15; samples.tsv type_evidence; biosamples.tsv; calls.md "Sample type"  
Policy 6, 19, 49

## DEC6

**How are the two recorded dromedary x Bactrian hybrids classified?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMN26082892; SAMN26082893

bred line with flag: hybrid between Camelus dromedarius and Camelus bactrianus; other_problem none.

**Rationale**  
Records state they are offspring of dromedary and Bactrian camels; genotypes heterozygous at every two-hybrid marker on all autosomes with balanced allele ratios; both parent species domestic

**Evidence**  
biosamples.tsv description; investigations/bactrian_markers.py; P14:Methods; P7:Results; calls.md "Hybrid ancestry"  
Policy 27, 28, 48

## DEC7

**Is Sample_192 a recent dromedary x Bactrian hybrid?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMN06759211

Yes, inferred: flag: hybrid between Camelus dromedarius and Camelus bactrianus; type stays bred line.

**Rationale**  
About half its alleles at 15,162 two-hybrid marker sites are the hybrids' non-dromedary alleles, in tracts on all 36 autosomes including homozygous whole chromosomes (a multi-generation cross); balanced allele ratios rule out mixture; P12 reports Bactrian introgression in at least one of its four Iranian dromedaries and this is the only one with the pattern; independent reviewer agreed

**Evidence**  
P12:Results; investigations/bactrian_markers.py; kinship/samples_stats.tsv; calls.md "Hybrid ancestry"  
Policy 10, 27, 28, 48

## DEC2

**What biological provenance do domestic camels get?**

Other · Settled by an agent · 2026-12-21 · Affects species

location, latitude and longitude stay empty for every sample (location_basis none); the sampling, holding or farm place and any breed or population go in location_notes.

**Rationale**  
A domestic animal has no documented wild founding population; farm, herd, station and slaughterhouse places are holding places (SPEC 6.5)

**Evidence**  
samples.tsv location_evidence; calls.md "Provenance"  
Policy 9

## DEC5

**Are the genotypes of SAMEA114604943 usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA114604943

No: fail by judgement, qc_problems "excess heterozygosity with widespread allele-balance distortion".

**Rationale**  
Genome-wide excess heterozygosity with allele-balance distortion and raised KING against every partner, far outside its 29 same-study peers at similar depth; not regional, depth, hybrid ancestry or structure; a mixture is likely but undocumented; independent reviewer agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; kinship/qc_comparisons.tsv; investigations/bactrian_markers.py; calls.md "DNA quality"  
Policy 23, 47

## DEC8

**How are the minority Bactrian-marker tracts in the other Iranian dromedaries recorded?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN06759212; SAMN06759213; SAMN06759214; SAMN25390691; SAMN07962184; SAMN07962211

Descriptive note introgression: (no flag, no exclusion, no projection).

**Rationale**  
Marker alleles at 5.7-9.8% of sites, almost all heterozygous, in tracts on 12-22 autosomes; consistent with older introgression; Iranian hybridisation is commonplace (P7)

**Evidence**  
investigations/bactrian_markers.py; P7:Results; calls.md "Hybrid ancestry"  
Policy 48

## DEC10

**How are relationships read in this cohort?**

Relatedness · Settled by an agent · 2026-12-21 · Affects species

Unrelated dromedaries: median filtered KING -0.049, IBS0 0.032; six same-genome pairs at KING 0.496-0.499 with 0-1 opposite homozygotes; no non-hybrid pair between 0.13 and 0.49, so no first-degree relatives; two pairs at 0.12-0.13 read as second-degree; KING is uninterpretable for hybrids and for SAMEA114604943.

**Rationale**  
Full filtered KING-IBS0 distribution, dp6/dp10 sensitivity and whole-panel comparison

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/whole/pairs_stats.tsv; calls.md "Kinship calibration"  
Policy 25, 34, 41

## DEC12

**Are Sample_194 and Sample_200 one genome?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN06759212; SAMN06759214

Yes, records compatible; keep SAMN06759212 (15.9x), SAMN06759214 fails as its duplicate.

**Rationale**  
Identical genotypes (0 opposite homozygotes, 99.7% shared heterozygotes) over 47,159 sites; P12 treated them as close kin and P14 as two animals, without a documented history; no record conflict

**Evidence**  
pairs.tsv; P12:Supplementary Table 5; P14:Table S11  
Policy 13, 22, 51

## DEC13

**Are Sample_199 and ID2 one genome?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN06759213; SAMN25390691

Yes, records compatible; keep SAMN06759213 (16.0x), SAMN25390691 fails as its duplicate.

**Rationale**  
Identical genotypes over 45,060 sites; P14 sequenced ID2 as new while reusing Sample_199 as ID3; no record conflict

**Evidence**  
pairs.tsv; P14:Table S11  
Policy 13, 22, 51

## DEC14

**Are Racing_3, Racing_9 and Racing_10 one genome?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA117485871; SAMEA117485876; SAMEA117485877

Yes, records compatible; keep SAMEA117485876 (21.4x); SAMEA117485871 and SAMEA117485877 fail as duplicates.

**Rationale**  
Identical genotypes in all three pairs; same collection date; P4 excluded two racing samples for IBS &gt; 95% and one for missing genotypes

**Evidence**  
pairs.tsv; P4:Results  
Policy 13, 22, 51

## DEC15

**Are Racing_5 and Racing_11 one genome?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMEA117485872; SAMEA117485878

Yes, records compatible; keep SAMEA117485872 (21.0x), SAMEA117485878 fails as its duplicate.

**Rationale**  
Identical genotypes; same collection date; consistent with P4's IBS exclusions

**Evidence**  
pairs.tsv; P4:Results  
Policy 13, 22, 51

## DEC16

**Can the 30 PRJEB67314 BioSamples be matched to the 29 animals of P1?**

Other · Settled by an agent · 2026-12-21 · Affects PRJEB67314

Only at project level: all facts used (owned domestic camels from northern Oman, hair-bulb DNA) are shared by every plausible match; no per-sample governorate is assigned.

**Rationale**  
P1 IDs S65-S121 carry no accessions; a depth-order alignment fits 29 of 30 but is inferred and leaves BioSample "1" unmatched

**Evidence**  
P1:Table S1; P1:Methods; papers_notes.md  
Policy 9, 10

## DEC17

**Which samples form the default cohort pruned for close relatives?**

Relatedness · Settled by an agent · 2026-12-21 · Affects species

None: the default cohort is empty because no sample is wild or possibly wild.

**Rationale**  
All samples are bred line ([DEC1](#dec1)); the wild dromedary is extinct

**Evidence**  
unrelated.tsv; [DEC1](#dec1)  
Policy 14, 41

## DEC18

**Do the raised other-allele read slopes of TrD and Racing_8 affect use?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN07962211; SAMEA117485875

Pass with notes: DNA quality note on each; no concern, no failure.

**Rationale**  
Other-allele reads at homozygotes rise smoothly with cohort frequency to about 1.5-2% (low-level mixture likely), but at 20-34x such a fraction cannot create heterozygous calls; heterozygosity, allele-balance tails and KING are ordinary against peers

**Evidence**  
kinship/samples_stats.tsv; kinship/hom_bins.tsv; calls.md "DNA quality"  
Policy 23, 39, 47

## DEC20

**Should the Sample_199 genome (also SAMN25390691), whose Bactrian-marker tracts cover about 228 Mb with a 55 Mb tract, be flagged as a recent backcross rather than noted as introgression?**

Other · Settled by Tim (human) · 2026-12-27 · Affects SAMN06759213; SAMN25390691

Keep the introgression note for Sample_199 and its duplicate ID2. Do not assign a recent hybrid flag.

**Rationale**  
The pattern resembles the other introgressed Iranian genomes. Apparent tract lengths depend on gaps between markers. The QC panel cannot reliably date a backcross.

**Evidence**  
[DEC8](#dec8); [DEC13](#dec13); investigations/bactrian_markers.py; calls.md (Hybrid ancestry)  
Policy 48

<details>
<summary>Earlier decisions · DEC9</summary>

**DEC9** · 2026-12-21 · agent  
interim: introgression note only, no hybrid flag.

</details>

## DEC21

**Which biological populations can be assigned?**

Other · Settled by Tim (human) · 2026-12-27 · Affects species

Separate the seven Awarik camels from the remaining 83 Arabian Peninsula samples. Leave 19 samples unassigned.

**Rationale**  
All seven Awarik camels separate on PC1 in this panel and in P2. The broader gradient among the remaining Arabian animals does not justify further subdivision.

**Evidence**  
P2:Results and Supplementary Table S1; P4; pca/pca.tsv; populations.tsv  
Policy 42

<details>
<summary>Earlier decisions · DEC19</summary>

**DEC19** · 2026-12-21 · agent  
One population, Arabian Peninsula (90 samples), with internal Awarik and Omani substructure noted; all other samples unassigned.

</details>
