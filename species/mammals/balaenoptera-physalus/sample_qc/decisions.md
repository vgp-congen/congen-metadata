# *Balaenoptera physalus* · Review decisions

Prepared by AI review agents on 2026-12-26 · **Reviewed by Tim on 2026-12-26** · [Summary](README.md)

**26 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC16](#dec16) | Duplicates | Are F8901 and F8902 one animal, and what happens to them? | settled |
| [DEC29](#dec29) | Duplicates | Are F89018 and F8918 one animal, and which represents it? | settled |
| [DEC1](#dec1) | QC or identity | Which sequences form the primary kinship and DNA-quality panel? | settled |
| [DEC11](#dec11) | QC or identity | Is the fin whale cell culture a long-term cell line? | settled |
| [DEC15](#dec15) | QC or identity | Do F09026 and ENPOR12 need a DNA quality note? | settled |
| [DEC2](#dec2) | Other | How should filtered KING and IBS0 be read in this cohort? | settled |
| [DEC9](#dec9) | Other | What is the origin of the whaling catches, biopsied, stranded and accidentally killed whales? | settled |
| [DEC10](#dec10) | Other | What is the origin of the animal behind cell culture 4966? | settled |
| [DEC13](#dec13) | Other | Is F8908 usable for ordinary population genomics? | settled |
| [DEC14](#dec14) | Other | Is F89035, the tenth high-volume 1989 run, usable? | settled |
| [DEC19](#dec19) | Relatedness | How are GOC006 and GOC080 related? | settled |
| [DEC20](#dec20) | Relatedness | Are GOC025-GOC111 and GOC053-GOC071 first-degree relatives? | settled |
| [DEC21](#dec21) | Other | Should the P2 longitudes printed without a minus sign be corrected? | settled |
| [DEC23](#dec23) | Other | Which country is SOC01 from? | settled |
| [DEC24](#dec24) | Other | What to do with genetic sex that conflicts with the records? | settled |
| [DEC25](#dec25) | Other | Which biological populations can be assigned? | settled |
| [DEC26](#dec26) | Other | Does the default cohort need thinning for family structure? | settled |
| [DEC28](#dec28) | Other | Are the 1989 high-volume runs usable for ordinary population genomics? | settled |
| [DEC3](#dec3) | Metadata | Which paper generated the PRJNA740292 runs on the sheet? | settled |
| [DEC4](#dec4) | Metadata | Which paper generated the PRJNA938516 runs? | settled |
| [DEC5](#dec5) | Metadata | Which paper generated the PRJNA1268741 runs? | settled |
| [DEC6](#dec6) | Metadata | Which papers generated the two PRJNA72723 fin whale runs? | settled |
| [DEC7](#dec7) | Metadata | Which paper generated the PRJNA389516 fin whale run, and which P6 genome is it? | settled |
| [DEC8](#dec8) | Metadata | Which paper generated the DNA Zoo fin whale WGS run? | settled |
| [DEC22](#dec22) | Metadata | Should GOC063's P2 coordinates be used? | settled |
| [DEC27](#dec27) | Metadata | Should one copy of the F8901/F8902 genome be kept with only the facts both records share (1989 Icelandic whaling catch, female, no coordinates)? | settled |

## DEC16

**Are F8901 and F8902 one animal, and what happens to them?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN20133646; SAMN20193013

Same genome at high confidence; the records describe two different whaling catches (19 and 21 June 1989, 26.2 W and 27.8 W), so records conflict: drop both

**Rationale**  
KING 0.494, 0 opposite homozygotes in 24,669 sites, discordance 0.015; one animal cannot be two catches

**Evidence**  
kinship/pairs_stats.tsv; P1 Table S1; R; calls.md (Identity); independent reviewer  
Policy 13, 22, 51

## DEC29

**Are F89018 and F8918 one animal, and which represents it?**

Duplicates · Settled by Tim (human) · 2026-12-26 · Affects SAMN20133633; SAMN27398039

Same animal by records. SAMN20133633 fails under [DEC28](#dec28). SAMN27398039 represents the animal.

**Rationale**  
Catch records match and the runs share one opposite homozygote in 11,091 joint calls. The excess heterozygous calls in SAMN20133633 largely occur in repeats. The directed allele shift supports identity and does not establish a second donor.

**Evidence**  
R; RUN; P1 Table S1; kinship/pairs_stats.tsv; calls.md (Identity and DNA quality)  
Policy 13, 22, 23

<details>
<summary>Earlier decisions · DEC18</summary>

**DEC18** · 2026-12-21 · agent  
Same animal by records (P1 specimen F89018, same library name, date, position, sex); the SAMN20133633 run also carries other DNA and fails (DEC12); SAMN27398039 represents the animal

</details>

## DEC1

**Which sequences form the primary kinship and DNA-quality panel?**

QC or identity · Settled by an agent · 2026-12-21 · Affects species

Autosomal panel of chromosomes 1-21 (OZ239510.1-OZ239530.1); X (OZ239531.1, CBDAEZ010000123.1) and Y (OZ239532.1) analysed separately; MT OZ239533.1 organellar; unlocalized autosomal scaffolds left to the whole panel

**Rationale**  
XY mammal; male reference assembly represents both X and Y; chromosome roles from the NCBI sequence report

**Evidence**  
kinship/panel.json; D8; reference_biosample.tsv (SAMEA114493136 sex MALE); kinship/chromosome_stats.tsv  
Policy 25, 44

## DEC11

**Is the fin whale cell culture a long-term cell line?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMN07201755

yes: other_problem long-term cell line (fails). Its genotypes show culture damage: chromosome-wide copy loss with matching loss of heterozygosity on chromosomes 21, 5, 14 and 20, loss of heterozygosity on chromosome 9, and apparent gains on chromosomes 3, 8, 12 and 19

**Rationale**  
Whole-chromosome depth changes (0.27-1.36 of the autosomal median, peers 1.00) with heterozygosity 0.04-0.44 of peers on five chromosomes

**Evidence**  
kinship/chromosome_stats.tsv; kinship/samples_stats.tsv; P6; calls.md (Cell culture); independent reviewer  
Policy 29, 23

## DEC15

**Do F09026 and ENPOR12 need a DNA quality note?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMN19931250; SAMN33439364

Yes: pass with notes. F09026 shows minor excess minority-allele reads (a low-level contamination pattern that standard filters absorb); ENPOR12 has uneven coverage and fewer filtered genotypes

**Rationale**  
Small departures without genotype-level distortion

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; P2  
Policy 23, 39

## DEC2

**How should filtered KING and IBS0 be read in this cohort?**

Other · Settled by an agent · 2026-12-21 · Affects species

Four populations separate strongly (between-population KING -0.25 to -0.84). Within each, unrelated pairs sit near KING 0 (99th percentiles: Eastern North Pacific 0.023, Iceland 0.056, Gulf of California 0.169 including its relatives, 95th 0.033). One pair is the same genome (F8901/F8902, KING 0.494, no opposite homozygotes); one GOC pair is parent and offspring (KING 0.251, IBS0 near 0); two GOC pairs are second degree (KING 0.148-0.169, IBD2 at background). Leads involving F8908, the nine failed high-volume 1989 runs and the cell line reflect their distorted genotypes, not kinship. Two admixed ENP x GOC animals read related through shared admixture.

**Rationale**  
Full distribution within and between populations, depth and Tv sensitivity, within-GOC moment IBD, sample-level shifts

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/whole/; investigations/goc_pair_ibd.py  
Policy 25, 34, 41

## DEC9

**What is the origin of the whaling catches, biopsied, stranded and accidentally killed whales?**

Other · Settled by an agent · 2026-12-21 · Affects PRJNA740292; PRJNA938516; PRJNA1268741; SAMN02192672; SAMN04486080; SAMN23245407

wild for all 97 of these samples: whaling catches in Icelandic waters (P1), biopsies of free-ranging whales (P2, P3), a stranded whale (P4), an accidentally killed whale (P5) and a whale collected under a stranding permit (D7)

**Rationale**  
Each source describes sampling of free-living whales; fin whales are not bred in captivity

**Evidence**  
P1; P2; P3; P4; P5; D7  
Policy 19, 49

## DEC10

**What is the origin of the animal behind cell culture 4966?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN07201755

wild (possible): no source describes the donor; a free-living whale is by far the likelier source because fin whales are not bred in captivity

**Rationale**  
Undocumented donor; no plausible captive alternative but no record either

**Evidence**  
R; P6  
Policy 19, 29

## DEC13

**Is F8908 usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN20858611

Fail by judgement: widespread allele-balance distortion and excess heterozygosity (likely mixed DNA)

**Rationale**  
Heterozygosity 1.48-1.66 times its group on every autosome, 15% of heterozygotes below 20% ALT, F -0.17, raised KING with every partner

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/chromosome_stats.tsv; calls.md (DNA quality); independent reviewer  
Policy 23, 47

## DEC14

**Is F89035, the tenth high-volume 1989 run, usable?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN20322297

Pass with concern: flag the excess low-fraction heterozygotes and minority-allele reads; check a read-level contamination estimate before use; out of the default cohort

**Rationale**  
Diagnostics 2.5-6 times its group in the same direction as its failed batch, but filtered heterozygosity and per-chromosome values ordinary

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; calls.md (DNA quality); independent reviewer  
Policy 23, 47

## DEC19

**How are GOC006 and GOC080 related?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN33439369; SAMN33439379

Parent and offspring: close relative, separate in the default cohort

**Rationale**  
KING 0.251, 4 opposite homozygotes in 85,719 sites, within-GOC Z0 0.002, Z1 1.02

**Evidence**  
kinship/pairs_stats.tsv; investigations/goc_pair_ibd.py; calls.md (Kinship); independent reviewer  
Policy 41, 25, 50

## DEC20

**Are GOC025-GOC111 and GOC053-GOC071 first-degree relatives?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN33439371; SAMN33439384; SAMN33439374; SAMN33439377

No: second degree (more distant relative), recorded without cost to the default cohort

**Rationale**  
Hundreds of opposite homozygotes exclude parent and offspring; IBD2 at background (Z2 0.005 and -0.019) excludes full siblings

**Evidence**  
kinship/pairs_stats.tsv; investigations/goc_pair_ibd.py; calls.md (Kinship); independent reviewer  
Policy 41, 25, 50

## DEC21

**Should the P2 longitudes printed without a minus sign be corrected?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN33439376; SAMN33439377; SAMN33439378

Yes: restore the sign for GOC068, GOC071 and GOC077; the corrected points lie in Bahía de Loreto

**Rationale**  
Obvious entry error; corrected points fit the locality and the other Loreto samples

**Evidence**  
P2 Reporting Summary; R; calls.md (Provenance)  
Policy 9

## DEC23

**Which country is SOC01 from?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN48763568

Mexico (Gulf of California, Bahía de La Paz), replacing the record's USA

**Rationale**  
The Gulf of California is Mexican; P3 gives Bahía de La Paz and Mexican permits

**Evidence**  
P3 Table S2; P3 Acknowledgments; R  
Policy 9

## DEC24

**What to do with genetic sex that conflicts with the records?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN20516737; SAMN33439346; SAMN19931247

Keep record and paper values; note the conflicts in attention. F8903 (recorded male) and ENPAK27 (recorded female) look like the other sex; F09027 looks XXY-like

**Rationale**  
A sex-associated anomaly alone cannot declare a swap or fail a sample

**Evidence**  
kinship/chromosome_stats.tsv; R; P1; P2  
Policy 44, 9

## DEC25

**Which biological populations can be assigned?**

Other · Settled by an agent · 2026-12-21 · Affects species

North Pacific (outside the Gulf of California), Gulf of California, Iceland (North Atlantic) and Mediterranean; the two about 50% admixed ENP x GOC animals and the cell line unassigned

**Rationale**  
Published groupings of P2 and P3 agree with the major genetic structure here

**Evidence**  
P2; P3; kinship/pairs_stats.tsv; pca/  
Policy 42

## DEC26

**Does the default cohort need thinning for family structure?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN33439369; SAMN33439379; SAMN33439371; SAMN33439384

No. Only the GOC006-GOC080 parent-offspring pair is separated; the GOC025/GOC111/GOC080 second- and third-degree links are recorded, and four related animals among 20 GOC whales of a small population do not warrant further thinning

**Rationale**  
POLICY 41: weaker links cost no samples; one small extended family is not heavy over-sampling

**Evidence**  
pairs.tsv; unrelated.tsv; calls.md (Default cohort)  
Policy 41, 14

## DEC28

**Are the 1989 high-volume runs usable for ordinary population genomics?**

Other · Settled by Tim (human) · 2026-12-26 · Affects SAMN20133632; SAMN20133633; SAMN20192972; SAMN20193070; SAMN20193124; SAMN20322173; SAMN20322261; SAMN20325795; SAMN20516725

All nine still fail by judgement for widespread allele-balance distortion and excess heterozygous calls concentrated in repetitive sequence.

**Rationale**  
The heterozygous call rate is 1.81–2.23 times the control median in soft-masked sequence and 0.99–1.08 times elsewhere. Read evidence favours misalignment of repeat-derived reads as the main cause.

**Evidence**  
kinship/qc_comparisons.tsv; kinship/chromosome_stats.tsv; calls.md (DNA quality, T6 and BAM follow-up)  
Policy 23, 47

<details>
<summary>Earlier decisions · DEC12</summary>

**DEC12** · 2026-12-21 · agent  
Fail by judgement: widespread allele-balance distortion and excess heterozygosity (likely mixed DNA) in all nine

</details>

## DEC3

**Which paper generated the PRJNA740292 runs on the sheet?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA740292

P1 (Wolf et al. 2022), data_availability. The ten 1989 runs of 86-104 Gb deposited in 2021 under three-digit names are attributed to P1 through the project and specimen names, although P1 describes only about 24 Gbp per individual

**Rationale**  
P1 data statement names the BioProject; all 38 samples match P1 Table S1

**Evidence**  
P1; D1; bioprojects.tsv  
Policy 2

## DEC4

**Which paper generated the PRJNA938516 runs?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA938516

P2 (Nigenda-Morales et al. 2023), data_availability

**Rationale**  
P2 data statement gives the run range and BioProject; read counts match all 50 runs

**Evidence**  
P2; D2  
Policy 2

## DEC5

**Which paper generated the PRJNA1268741 runs?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA1268741

P3 (Biello et al. 2026), data_availability

**Rationale**  
P3 data statement names the BioProject; sample names match P3 Table S2

**Evidence**  
P3; D3  
Policy 2

## DEC6

**Which papers generated the two PRJNA72723 fin whale runs?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMN02192672; SAMN04486080

SAMN02192672 (SRR935201) from P4 (Yim et al. 2014) and SAMN04486080 (SRR3161874) from P5 (Nam et al. 2017), both data_availability through their SRA submissions; P7 reuses SRR935201

**Rationale**  
Each paper names the SRA submission holding the run; P4 read-pair count equals the run spots

**Evidence**  
P4; P5; P7; D4  
Policy 2

## DEC7

**Which paper generated the PRJNA389516 fin whale run, and which P6 genome is it?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMN07201755

P6 (Árnason et al. 2018), data_availability; the run is inferred to be P6 Bph03, its only fin whale (reads within 1.4%, insert and read length match)

**Rationale**  
P6 data statement names the BioProject; one candidate genome

**Evidence**  
P6; D5  
Policy 2, 9

## DEC8

**Which paper generated the DNA Zoo fin whale WGS run?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMN23245407

none found; link none

**Rationale**  
No paper reports generating SRR16970345; the BioProject does not say unpublished

**Evidence**  
D6; D7; P2; search log  
Policy 2

## DEC22

**Should GOC063's P2 coordinates be used?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMN33439375

No: even with the sign restored the point lies 120-150 km from the Bahía de Loreto samples; keep the place without coordinates

**Rationale**  
No single correction makes the point fit

**Evidence**  
P2 Reporting Summary; P2 Table S1; R; calls.md (Provenance)  
Policy 9

## DEC27

**Should one copy of the F8901/F8902 genome be kept with only the facts both records share (1989 Icelandic whaling catch, female, no coordinates)?**

Metadata · Settled by Tim (human) · 2026-12-26 · Affects SAMN20133646; SAMN20193013

Drop both records. Do not retain a copy with reduced metadata.

**Rationale**  
The dates and positions describe different catches. Neither record can be assigned reliably to the shared genome.

**Evidence**  
[DEC16](#dec16); P1 Table S1; kinship/pairs_stats.tsv; calls.md (Identity)  
Policy 22, 51

<details>
<summary>Earlier decisions · DEC17</summary>

**DEC17** · 2026-12-21 · agent  
interim: no; both stay dropped under SPEC 7.4 until a human decides that the shared facts are enough

</details>
