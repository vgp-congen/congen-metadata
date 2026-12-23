# *Falco peregrinus* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

**13 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC4](#dec4) | Data type | Are the two 10x linked-read genotypes usable, and what data type are they? | settled |
| [DEC12](#dec12) | Sample type | Are the two P1 blood samples without locality wild? | settled |
| [DEC1](#dec1) | QC or identity | How should kinship be calibrated in this strongly structured species? | settled |
| [DEC11](#dec11) | QC or identity | Is the NIES cultured-cell sample a long-term cell line? | settled |
| [DEC2](#dec2) | Other | Are Kola1's current genotypes usable? | settled |
| [DEC3](#dec3) | Other | Are the seven museum toe-pad genotypes usable for ordinary work? | settled |
| [DEC5](#dec5) | Other | What is the origin of the two falconry birds? | settled |
| [DEC6](#dec6) | Relatedness | How are Yamal11 and Yamal7 related? | settled |
| [DEC7](#dec7) | Relatedness | How are the Chile cassini birds PEFABA131 and PEFABA82 related? | settled |
| [DEC8](#dec8) | Relatedness | How are the two Cape Verde birds related? | settled |
| [DEC9](#dec9) | Relatedness | How are Kola5-Kola10 and Kola9-Kola-4 related? | settled |
| [DEC10](#dec10) | Other | Should the haploid-like Fiji birds enter the default cohort? | settled |
| [DEC13](#dec13) | Other | What provenance can the 35 Eurasian Arctic birds take? | settled |

## DEC4

**Are the two 10x linked-read genotypes usable, and what data type are they?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN24625190; SAMN24625194

WGS: 10x; pass with a DNA quality note: negative F and 25% missingness come from reference-only genotypes left uncalled, called genotypes are ordinary.

**Rationale**  
tested prediction: adding back uncalled reference-only genotypes restores ordinary heterozygosity

**Evidence**  
P4 Methods; D3; D5; kinship/samples_stats.tsv; archive QC VCF; investigations/het_excess_checks.py; calls.md 10x samples  
Policy 11, 23, 47

## DEC12

**Are the two P1 blood samples without locality wild?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMN35616027; SAMN35674432

wild (paper), location empty.

**Rationale**  
the source's wild-caught statement covers every contemporary blood sample; no competing account

**Evidence**  
P1 Methods and Table S1; calls.md Sample type  
Policy 19, 6

## DEC1

**How should kinship be calibrated in this strongly structured species?**

QC or identity · Settled by an agent · 2026-12-21 · Affects species

Calibrate within populations: mainland unrelated pairs sit at filtered KING about 0 (-0.03 to 0.03) with about 1700 opposite homozygotes per 83000 sites; between-population and island comparisons give strongly negative KING, so use opposite homozygotes relative to within-population background (or per heterozygote in island populations). Kola1 has a whole-row shift from combined runs; no other whole-row shifts. Two first-degree pairs, one uncertain island pair, two second-degree Kola pairs.

**Rationale**  
within-population KING, IBS0 and opposite counts, depth sensitivity

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; P3 Supplementary Fig. 17 and Peer Review File; calls.md Kinship  
Policy 25, 34

## DEC11

**Is the NIES cultured-cell sample a long-term cell line?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMD00156794

No: DNA from cultured cells (flag), passes; wild by record.

**Rationale**  
no source calls the culture immortalised; genotypes ordinary

**Evidence**  
BP PRJDB7811; R description; kinship/samples_stats.tsv; calls.md NIES  
Policy 29, 19

## DEC2

**Are Kola1's current genotypes usable?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN17117209; SAMN17169283

Fail by judgement: reads from two animals combined (Kola1 and Yamal10). Yamal10 (SAMN17169283) is unaffected and stays eligible; the Kola1-Yamal10 pair is shared reads, not kinship.

**Rationale**  
run labelled Yamal10 under Kola1 plus excess heterozygosity and allele-balance distortion matching Yamal10

**Evidence**  
D2; D5 SRX9704325; kinship/samples_stats.tsv; kinship/pairs_stats.tsv; calls.md Kola1  
Policy 23

## DEC3

**Are the seven museum toe-pad genotypes usable for ordinary work?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN35616033; SAMN35616034; SAMN35616035; SAMN35616036; SAMN35616037; SAMN35674428; SAMN35674429

Fail by judgement for SAMN35616033, SAMN35616034, SAMN35616036, SAMN35616037, SAMN35674428 and SAMN35674429 (excess heterozygous calls in toe-pad samples with documented DNA damage); pass with concern for SAMN35616035 (allele-balance distortion and other-allele reads, no measurable heterozygote excess).

**Rationale**  
damage documented by the source, no damage-aware processing in the pipeline, genome-wide heterozygote excess and transition sensitivity beyond modern samples

**Evidence**  
P1 Methods and Figure S1; congen individuals.het; kinship/qc_comparisons.tsv; kinship/chromosome_stats.tsv; investigations/het_excess_checks.py; calls.md Museum toe-pads  
Policy 23, 47

## DEC5

**What is the origin of the two falconry birds?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN24625190; SAMN24625194

wild (paper); location the country of origin the source gives (Mongolia, Pakistan), country only; the falcon hospitals are providers.

**Rationale**  
source table gives Origins Wild per bird and Captive for others

**Evidence**  
P4 Table 1 and Methods; calls.md 10x samples  
Policy 19, 9

## DEC6

**How are Yamal11 and Yamal7 related?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN17125934; SAMN17125936

close relative (likely full siblings); separate in the default cohort.

**Rationale**  
opposite homozygotes about 20% of within-population background, stable across settings

**Evidence**  
kinship/pairs_stats.tsv; P3 Supplementary Fig. 17; calls.md Kinship  
Policy 41, 25

## DEC7

**How are the Chile cassini birds PEFABA131 and PEFABA82 related?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN35616028; SAMN35616030

close relative; separate.

**Rationale**  
opposite homozygotes about 19% of the third Chile bird's level

**Evidence**  
kinship/pairs_stats.tsv; calls.md Kinship  
Policy 41, 25

## DEC8

**How are the two Cape Verde birds related?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN35674411; SAMN35674412

uncertain, leaning first-degree; separate.

**Rationale**  
opposite per heterozygote at full-sibling level but no Cape Verde background and KING below 0.25

**Evidence**  
kinship/pairs_stats.tsv; P1 Table S1; calls.md Kinship  
Policy 41, 25

## DEC9

**How are Kola5-Kola10 and Kola9-Kola-4 related?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN17120643; SAMN17120864; SAMN17188551; SAMN17189680

more distant relatives (second degree); record only, both members of each pair stay eligible. No over-sampled Kola family.

**Rationale**  
opposite homozygotes about half the Kola background

**Evidence**  
kinship/pairs_stats.tsv; P3 Supplementary Fig. 17 and Peer Review File; calls.md Kinship  
Policy 41

## DEC10

**Should the haploid-like Fiji birds enter the default cohort?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN35674416; SAMN35674417

Include both by reviewed inclusion: homozygosity reflects naturally low diversity, coverage adequate, not duplicates. Both carry flag: insufficient kinship information; their pair is unrelated or distant with low confidence.

**Rationale**  
filtered F 0.945 at 12-14x not explained by dropout, source reports very low Fiji diversity

**Evidence**  
kinship/samples_stats.tsv; kinship/pairs_stats.tsv; P1 Discussion; calls.md Fiji  
Policy 43, 41, 14

## DEC13

**What provenance can the 35 Eurasian Arctic birds take?**

Other · Settled by an agent · 2026-12-21 · Affects PRJNA686418

Population study area by name, with the source's central coordinates for that area (paper basis); nest sites unknown.

**Rationale**  
source gives sample counts per area and central coordinates; names give the area

**Evidence**  
P3 Reporting Summary; calls.md Provenance  
Policy 9
