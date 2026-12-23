# *Cyanistes caeruleus* · Review decisions

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

**8 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC2](#dec2) | Data type | What data type are the 75 PRJNA759394 samples? | settled |
| [DEC4](#dec4) | Data type | Are the genotypes of SAMN03734925 (BT333_1, the only conventional library) usable, given its higher F and lower missingness than the 10x birds? | settled |
| [DEC5](#dec5) | QC or identity | Do the shared allele-balance, missingness and F patterns of the 75 linked-read birds make any of them unsuitable, and do they need a per-sample DNA quality note? | settled |
| [DEC1](#dec1) | Other | Where were the 76 sequenced blue tits born? | settled |
| [DEC3](#dec3) | Relatedness | How are kinship statistics calibrated in this cohort, and which relationships can be read? | settled |
| [DEC6](#dec6) | Relatedness | Are the genotypes of SAMN21168690 (filtered F 0.063, shifted kinship row) usable? | settled |
| [DEC7](#dec7) | Other | Which birds of the 18 first-degree pairs stay in the default cohort, and does any extended family need thinning? | settled |
| [DEC8](#dec8) | Other | Should the 40 birds P1 selected for extreme microsatellite homozygosity-by-locus stay in the default cohort, and which category labels apply? | settled |

## DEC2

**What data type are the 75 PRJNA759394 samples?**

Data type · Settled by an agent · 2026-12-21 · Affects PRJNA759394

WGS: 10x for all 75 (one run each, whole-genome 10x Chromium linked reads), with the note 10x; SAMN03734925 is conventional paired-end WGS (1000-bp insert TruSeq library).

**Rationale**  
paper methods name the linked-read method for every bird; ENA design description agrees for every run; independent reviewer agreed

**Evidence**  
P1:2.2; P1:Abstract; D1; D3 (75 experiments, DESIGN_DESCRIPTION "linked-read (10x Genomics)"); P2:DNA/RNA extraction and sequencing; D3 SRX1038904  
Policy 11

## DEC4

**Are the genotypes of SAMN03734925 (BT333_1, the only conventional library) usable, given its higher F and lower missingness than the 10x birds?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN03734925

Pass with a note: DNA quality note "lone conventional (non-10x) library, its F, missingness and KING against the 10x birds are not comparable across protocols". Its heterozygote deficit against the 10x birds is uniform across chromosomes (0.72-0.81), its absolute heterozygote count lies within the 10x range, its allele balance is the cleanest in the cohort and its call rate 0.97 against 0.79-0.83; at matched depth its balanced heterozygotes per call equal the 10x birds. The difference is carried by the 10x libraries, not a defect of this sample. Reviewer 1 flag ("completeness is too good") names no QC problem and is answered by the same comparison.

**Rationale**  
protocol comparison with regional and allele-balance checks; independent reviewer agreed (pass with note, moderate confidence)

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; investigations/protocol_het_balance.py; reviews.json REV1; calls.md (DNA quality)  
Policy 23, 39, 47

## DEC5

**Do the shared allele-balance, missingness and F patterns of the 75 linked-read birds make any of them unsuitable, and do they need a per-sample DNA quality note?**

QC or identity · Settled by an agent · 2026-12-21 · Affects PRJNA759394

No. All 75 pass on DNA quality. Their elevated allele-balance diagnostics, missingness about 0.25 at every depth, negative F and positive background KING are shared by the protocol and track depth smoothly (ab_shift 0.076 at 14x down to 0.013 at 50x), with no batch (NGI P11159, P11557, P14757) or sampling-category outlier; the only individual outlier, SAMN21168690, is explained by homozygous stretches ([DEC6](#dec6)). The protocol effect is stated once at species level (calls.md, report) and by the existing 10x note rather than as 75 identical DNA quality notes.

**Rationale**  
within-protocol comparison groups; independent reviewer recommended a species-level remark

**Evidence**  
kinship/qc_comparisons.tsv; kinship/samples_stats.tsv; reviews.json REV1 (SAMN21168625), REV2; calls.md (DNA quality)  
Policy 23, 47

## DEC1

**Where were the 76 sequenced blue tits born?**

Other · Settled by an agent · 2026-12-21 · Affects species

wild (type_basis paper) for all 76: the 75 PRJNA759394 birds are adults of the monitored Westerholz nestbox population sampled 2015-2017 (P1 2.1); SAMN03734925 (BT333_1) is an adult caught in a Westerholz nestbox in spring 2012 (P2 Sampling). No source suggests captivity, release or translocation.

**Rationale**  
papers describe free-living birds of a natural forest population; BioSample ring numbers, age and tissue match

**Evidence**  
P1:2.1; P1:Introduction; P2:Sampling; P4:2.1-2.2; biosamples.tsv isolate, age, tissue, collection date, geo loc name  
Policy 19

## DEC3

**How are kinship statistics calibrated in this cohort, and which relationships can be read?**

Relatedness · Settled by an agent · 2026-12-21 · Affects species

Unrelated 10x pairs sit at filtered KING about 0.053 (IQR 0.047-0.059) and k0 about 0.80 (ratio to the birds' median k0 0.92-1.06); the shift is shared by the linked-read protocol (the conventional SAMN03734925 sits at median KING -0.032 against the same birds). Relationships are read as excess KING over the mean of the two birds' median KING with k0 relative to their median k0. 18 first-degree pairs (KING 0.27-0.32, k0 &lt;=0.23; 13 parent-offspring-like with k0 &lt;=0.015 and &lt;=20 opposite homozygotes, 5 full-sibling-like with k0 0.12-0.23) are separated from everything else by a gap (next pair 0.197), stable at dp6_gq20, dp10_gq20 and on transversions; none is a duplicate (concordance &lt;=0.69). 73 further pairs with excess &gt;=0.04 and k0 &lt;=0.86 of baseline are more distant relatives (24 likely second-degree with excess &gt;=0.095), recorded without cost; 19 other review leads are background. Whole-row shifts: SAMN03734925 (protocol, [DEC4](#dec4)) and SAMN21168690 (homozygous stretches, [DEC6](#dec6)); both still assessable (75 scorable partners each). Multi-member families are pedigree-consistent; no family is over-sampled enough to thin ([DEC7](#dec7)).

**Rationale**  
within-protocol background, excess over row medians, k0, IBS0 and opposite counts, depth and transversion sensitivity, family consistency; independent reviewer agreed on the 18 first-degree pairs and the boundary

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; calls.md (Kinship)  
Policy 25, 34, 41

## DEC6

**Are the genotypes of SAMN21168690 (filtered F 0.063, shifted kinship row) usable?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN21168690

Pass with a note: DNA quality note "heterozygote deficit (filtered F 0.06) concentrated on chromosomes 10 and 11 with partial deficits on 2 and 3, ordinary elsewhere". The deficit is concentrated (0.28 and 0.52 of depth-matched peers on OZ310528.1 and OZ310527.1, about 1 on most other chromosomes; omitting chromosome 11 lowers F to 0.0475) and allele balance is ordinary for its depth: long homozygous stretches, not a genotype defect. Relationships remain assessable (75 scorable partners); its one lead (SAMN21168679) reads as second-degree.

**Rationale**  
regional check of a consequential signal; independent reviewer agreed (genuine autozygosity, pass)

**Evidence**  
kinship/chromosome_stats.tsv; kinship/samples_stats.tsv; kinship.py --check-region OZ310528.1 --focus SAMN21168690; calls.md (DNA quality)  
Policy 23, 37, 39

## DEC7

**Which birds of the 18 first-degree pairs stay in the default cohort, and does any extended family need thinning?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN21168617; SAMN21168619; SAMN21168621; SAMN21168623; SAMN21168625; SAMN21168626; SAMN21168627; SAMN21168629; SAMN21168633; SAMN21168635; SAMN21168637; SAMN21168640; SAMN21168642; SAMN21168647; SAMN21168648; SAMN21168658; SAMN21168661; SAMN21168663; SAMN21168669; SAMN21168672; SAMN21168673; SAMN21168675; SAMN21168677; SAMN21168678; SAMN21168680; SAMN21168683; SAMN21168684; SAMN21168685; SAMN21168686; SAMN21168689; SAMN21168691

Keep the separate links of the 18 first-degree pairs (31 birds in 13 families) and let derive.py choose the largest independent set with its tie-breaks (16 of the 31 kept, 15 set aside). No extended-family thinning: the largest cluster of second-degree ties (SAMN21168673 and its full sibling SAMN21168686 with two unrelated half-sibling lines) adds about 5 birds to a cohort of about 61; no parent has more than 4 sampled offspring. More distant ties are recorded without cost.

**Rationale**  
POLICY 41 pruning of likely first-degree relatives; family structure reviewed as a group; independent reviewer agreed

**Evidence**  
pairs.tsv; kinship/pairs_stats.tsv; unrelated.tsv; calls.md (Default cohort)  
Policy 14, 41

## DEC8

**Should the 40 birds P1 selected for extreme microsatellite homozygosity-by-locus stay in the default cohort, and which category labels apply?**

Other · Settled by an agent · 2026-12-21 · Affects Westerholz 2015–2017: highest HL (selected); Westerholz 2015–2017: lowest HL (selected)

Keep them: genome-wide heterozygosity does not differ between categories (median filtered F random -0.057, highHL -0.059, lowHL -0.057; filtered heterozygote rate medians 0.199 in all three), so the selection on 83 microsatellites leaves no measurable genome-wide bias. Each bird carries its category as a note and the report groups them by category, so users can restrict to the 35 random birds as P1 did for demography. Categories follow the BioSample description (21 highHL, 19 lowHL) where P1 text says 20 and 20; Table S1 (P3) was not obtained to resolve the one-bird difference.

**Rationale**  
sampling design weighed against genome-wide heterozygosity by category; independent reviewer agreed

**Evidence**  
P1:2.1; P3 (not obtained); kinship/qc_comparisons.tsv; groups.tsv  
Policy 14, 9
