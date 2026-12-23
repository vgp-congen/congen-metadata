# Judgement calls: Scatophagus argus (spotted scat)

Fresh review under SPEC 0.2 by v2-b84, 2026-12-22. Twelve sheet samples in five BioProjects; mapped assembly
GCA_020382885.1 (fScaArg1, the VGP Singapore fish). Decision IDs refer to `decisions.tsv`.

## Sources

Every BioProject was traced (bioprojects.tsv). Four have a data statement naming them: PRJNA559409 (P1), PRJNA637812
(P2, for the Hi-C run only), PRJNA688809 (P4). No source paper was found for the six PRJNA637812 blood samples,
for the Iridian Genomes sample (PRJNA936574) or for the VGP reference data (PRJNA1008551); searches are listed in
`bioprojects.tsv`. P3, P5, P6 and P7 are context papers about where the Guangdong Ocean University (GOU) fish come
from. No `sample_match` links.

## Sample type

### The nine Guangdong Ocean University fish: bred line (possible) (DEC2)

SAMN12541485, SAMN12541486 (genome survey, P1), SAMN15158754 (P2's genome female, Hi-C run) and the six blood fish
SAMN16236978, SAMN16242204, SAMN16253045, SAMN16268311, SAMN16287476, SAMN16361240.

Question: were these fish born in the wild or in aquaculture?

For a farm origin:
- Every account places them at GOU's farms: P1's pair "were obtained from the Zhanjiang Donghai Island Cultivation
  Base"; P2's female was "reared in the breeding center of Guangdong Ocean University"; P3 says the group's genome
  specimens "were originally purchased from the Yucheng Fish Fry Culture Farm in Zhuhai" and moved to the Donghai
  Island base. The records say the same (isolate "Zhanjiang Donghai Island Cultivation Base ..." or "Zhuhai").
- The group propagates its own stock: P6 says its Donghai Dao population "was artificially bred from mixed parents"
  and its Zhuhai population "was bred from two parents and twenty-four progenies"; P5 raised a hatchery-produced
  full-sib family at YuCheng Fish Fry Culture Farm and notes that efficient artificial propagation was established
  years earlier.
- The BioProject PRJNA637812 is about aquaculture and "sex control breeding".
- Genetics (lowering confidence in a wild reading, not setting the type): the six blood fish include a full-sib trio
  and a full-sib pair (DEC9). Independently caught wild fish of a broadcast-spawning marine species rarely include
  siblings; hatchery batches routinely do.

Against:
- P1 itself says "the main supply of S. argus fingerlings derives from wild capture"; a fry farm can grow on
  wild-caught fry, which would make the fish `wild`.
- No source states these particular fish were hatchery-bred. The link of the six blood fish to the Yucheng farm
  rests on the shared isolate "Zhuhai" and the project; "Zhuhai" can also label wild fish caught near Zhuhai (P7).
  P3's Yucheng sentence describes its own sequencing pair; applying it to P2's 2020 female is an inference.
- A third reading: members of an experimental cross of wild-caught parents (SPEC 6.1.2 rule 1, `captive` with a
  cross flag), like P5's mapping family. The blood fish are one trio, one pair and one singleton, mutually unrelated,
  so not one experimental family; nothing places any of the nine in such a cross. Either way they are not wild.

Call: `bred line (possible)`, judgement, for all nine; the same answer rests on slightly different evidence (records
and P1 for the survey pair; P2 and P3 for the Hi-C female; records and the group's documented Zhuhai source for the
blood fish). How sure: moderate. Effect: none of the nine is a default-cohort candidate. If a source showed they were
wild-caught fry, up to six passing fish (after separating the sibships) would become `wild` candidates.

### SAMN17189441: wild (DEC3)

P4 sequenced voucher BH201905310003, "collected in Weizhou Island (21.027201 N, 109.133285E)", as S. argus "from
Beibu Bay", comparing it with mitogenomes from other Chinese localities: a sample of a natural population, matched to
this BioSample by the data statement and specimen number. P4 gives no capture method and the depositing laboratory
works on aquaculture, but no source suggests a farm, release or hatchery origin for this fish, and P6 (another study)
treats its Beihai fish as wild. Genetically it is unrelated to every GOU fish. Call: `wild`, paper; `wild (possible)`
would be the fallback, and either keeps it a candidate. Location: China: Guangxi, Beihai, Weizhou Island at the
paper's point (on the island; used as the published collection point).

### SAMN12623616 and SAMN33355758: unknown (DEC11)

SAMN12623616 (fScaArg1): collected in Singapore in 2018 by IMCB for the VGP; the record's only origin-like text is
that the species is a "popular aquarium fish". Singapore has wild spotted scat, fish farms and a large ornamental-fish
trade; nothing favours one. The record coordinates (1.3521 N, 103.8198 E) are Singapore's national centroid, so the
provenance fields are left empty with a note (DEC12).

SAMN33355758 (Iridian Genomes): voucher "IRGN:CSIRO1", provider Ricardo Betancur, no locality, no paper. "CSIRO"
suggests material from an Australian CSIRO collection but no record says so. A collection voucher gives no origin
(POLICY 54).

## Data type

- SAMN15158754: `non-WGS: Hi-C/Chicago` (DEC5). P2's Hi-C methods, library name "muscle_genome_Hic", experiment
  title "muscle for Hic" and a 52% proper-pair rate agree; SRA's WGS/RANDOM is wrong. It fails and is outside the
  kinship cohort (`kinship/excluded.tsv`).
- SAMN17189441: `WGS` (DEC6). P4 made a TruSeq Nano library from total genomic DNA and assembled the mitogenome from
  it; the pipeline confirms genome-wide coverage. SRA OTHER/PCR and "mitochondrial analysis" describe the purpose.
- SAMN12623616: `WGS: 10x` (DEC8), from the run's library name and the ENA experiment title "Whole genome sequencing
  with 10X linked reads". It has no reviewer calls, so the 10x exceptions change nothing.

## Kinship calibration (DEC1)

Primary panel: chromosomes 1-3 and 5-24 (`kinship/panel.json`). Chromosome 4 (CM035570.1) is held out as the X/Y
pair: P3 places the Sc. argus sex-determining region (~0.7 Mb, XX/XY) on chromosome 4 around dmrt1, and in the
mapped assembly dmrt1 lies on CM035570.1 at 25.05 Mb (NCBI Gene). The reference's sex is not recorded. Whole-panel
results (`kinship/whole/`) tell the same story.

The ten South China samples (nine GOU fish and SAMN17189441) form one cluster in `kinship/kinship.html`. Every
unrelated pair has filtered KING -0.022 to -0.005 and IBS0 0.020-0.022 (about 1,560-1,680 opposite homozygotes at
59,500-78,300 joint sites). Four pairs among the blood fish stand apart at KING 0.228-0.265 with IBS0 0.0047-0.0061
(367-481 opposite homozygotes, k0 0.18-0.24): SAMN16236978-SAMN16287476, SAMN16236978-SAMN16361240,
SAMN16287476-SAMN16361240 and SAMN16242204-SAMN16253045. There are no intermediate pairs. The values do not move at
dp6_gq20, dp10_gq20 or on transversions, and all these fish are at 99-119x. Opposite homozygotes at about a quarter
of the unrelated level fit full siblings, not parent and offspring (near zero); the trio is three mutual full
siblings of mixed recorded sex, the pair two full-sib females (DEC9, `close relative`, `separate`). PLINK KING
agrees. No whole-row shift: SAMN17189441 is shallow (11x) but has 59,500 joint sites per partner and the same values
at every depth setting. Pairs with SAMN12623616 (KING about -2.5) and SAMN33355758 (about -1.1) are uninformative
about kinship; their leads are recorded as unrelated or distant.

No first-degree relationship changes the default cohort, because none of the related fish is a candidate; the
separations only move SAMN16236978, SAMN16242204 and SAMN16287476 to projection in the report PCA.

## Identity: SAMN12541485 and SAMN15158754 (DEC10)

P2's Supplementary Table S1 lists 55.81 Gb of Illumina data with its genome female's PacBio and Hi-C data; that is the
survey female's volume (P1: 55.809 GB; run SRR9936859), and P3 marks it as cited from the earlier report. So either
P2's female is the survey female, or P2 reused another fish's reads. SAMN15158754 is outside the kinship cohort and
its Hi-C genotypes have a heterozygote deficit, so KING (PLINK -0.544, the same as with every other fish) cannot
answer. Prediction: one animal shows almost no opposite homozygotes, because dropout turns heterozygotes into
homozygotes but never creates opposite homozygotes. Test (`investigations/hic_identity.py`, QC VCF, primary panel,
standard site filters, DP >= 8 and GQ >= 20 in both): 459 opposite homozygotes at 20,753 joint sites (0.0221), the
same as SAMN15158754 with every other Chinese fish (0.021-0.023) and as unrelated pairs. Different, unrelated fish;
P2 reused the survey female's reads. The records differ as well (isolate "Zhanjiang Donghai Island Cultivation Base"
vs "Zhuhai"). Outcome `not needed` (SAMN15158754 fails as Hi-C). Confidence high.

## Divergence (DEC7)

SAMN12623616 (the reference) and SAMN33355758 are each far from the South China cluster and from each other:

- Every Chinese fish is homozygous for the non-reference allele at about 33% of filtered QC sites
  (`filtered_hom_alt_rate` 0.334) where the reference, by construction, has almost none; the reference's median IBS0
  with its partners is 0.254 (0.02 within the cluster). Scaled to the full pipeline VCF (24.4 M SNPs on 571 Mb), a
  Chinese fish differs homozygously from the reference haplotype at roughly 1.4% of sites, several times the
  within-fish heterozygosity reported for Chinese fish (0.37%, P1). The GenomeArk PCA puts the reference alone on
  PC1 (eigenvalue 6.2) and SAMN33355758 alone on PC2 (5.0).
- SAMN33355758 has IBS0 about 0.15 with the Chinese fish and 0.29 with the reference after filtering (0.135 at
  DP >= 8, GQ >= 20). Its allele balance is distorted (below), but distortion makes false heterozygotes, not opposite
  homozygotes; the size of its divergence is still uncertain.

With one sample of each and nothing in between, genetics cannot say whether these are deep phylogeographic lineages
of S. argus (Singapore; probably Australia for "CSIRO") or other species; no independent identification exists
(POLICY 27). Both get `flag: genetically divergent (another species or a highly structured population)`. For
SAMN12623616 the flag changes nothing in the cohort (genome sample) but projects it in the report PCA; SAMN33355758
already fails. Users should know the whole cohort is mapped to a reference from a divergent lineage: reference bias
and hom-ALT counts in the Chinese fish reflect that, not their quality.

## DNA quality

### SAMN17189441: pass with a DNA quality note (DEC4)

Observation: allele-balance shift `ab_shift` 0.067 against 0.009-0.018 for the other Chinese fish (0.019 for the 15x
reference), uniform over all eight Chinese partners (0.065-0.074, about 1,170 alt and 2,800 ref informative sites
each), so no single partner stands out. Its low `ab_mid` (0.71) and high `het_ab_skew` match the 15x reference and a
read-thinned 10x copy (0.69), so those are depth effects.

Checks:
1. Depth. `investigations/depth_shift.py` thins three high-depth Chinese fish to 10x and 15x and computes the same
   shift: 0.003-0.017. Depth alone (under kinship.py's simple re-caller, not GATK) does not produce 0.067.
2. Mixture with a same-population animal predicts other-allele reads at homozygous calls rising with cohort
   frequency (about c x p) and excess heterozygotes. `investigations/het_balance_by_frequency.py`: alt reads at its
   hom-ref calls are 0.0003-0.0006 (13 of 23,122 reads at p 0.3-0.7), ref reads at hom-alt calls 0.0000-0.0021
   (0.0008 at p >= 0.9), as in high-depth peers; a mixture of even 1% would give about 0.005 at p 0.3-0.7. Raw
   heterozygote rate 0.114 (peers 0.116-0.120), `het_ratio` 1.003, filtered F 0.358, `c_hom` 0.0014 (peers
   0.0014-0.0044). The prediction fails with adequate power: no evidence of mixed DNA.
3. What the shift is: its heterozygote alt fraction rises with the cohort's alt frequency, 0.465 at p < 0.1 to 0.627
   at p >= 0.9 (362 heterozygotes; 2.8% of its hom-alt calls there against 0.9-1.9% in peers). The independent
   reviewer read this as a minority of heterozygous calls that are probably miscalled homozygotes, cause unknown.
4. Region: the skew is spread evenly over all chromosomes (`chromosome_stats.tsv`), so no single region drives it.
5. Kinship row: filtered KING -0.010 to -0.022 and IBS0 0.020-0.021 with every Chinese partner, like unrelated
   peers; no displaced row.

Call: pass, with the note in `samples.tsv`. Every measure of the calls a user would use (heterozygosity, F, kinship,
hom-alt rate) is ordinary; the anomaly is limited to the balance of a minority of heterozygous calls, and the
standard allele-balance filter removes the most skewed. A pass with concern was considered: the shift is a clear
departure that thinning does not reproduce, but the corroborating predictions failed and further investigation is
unlikely to change ordinary use. A useful follow-up: re-call it with stricter heterozygote support (for example at
least three reads per allele) and compare `het_ratio`. The cohort having one or zero members did not enter the call.

### SAMN33355758: POLICY 56 reassessment, fail by judgement (DEC14)

Reassessed 2026-12-23 by v2-p56-14 (targeted POLICY 56 update; the earlier text of this section recorded a failure
under the former reviewer rule, criterion 3, with the distortion described below as supporting evidence only).

Question: SAMN33355758 (Iridian Genomes, voucher IRGN:CSIRO1) passes both numerical criteria (F_MISS 0.0210, mean
depth 81.47). Are its current genotypes fit for ordinary population genomics?

Reviewers (supplementary, POLICY 56): REV1 tool flag `qc:het_f<-0.1` (accepted), REV2 manual fail "suspcious, weird
PCA and low het_f" (and accepted the tool flag), REV3 manual flag on the same F of -0.704 (rejected the tool
proposal). All three react to one measurement, the pipeline F; REV2 adds the GenomeArk PCA, which sets this sample
alone on PC2. The PCA position is explained by divergence (DEC7) and by the distortion below; it is not separate
evidence. I agree with REV2's outcome on different grounds: the failure rests on the genotype evidence here, not on
the reviewers' agreement.

Observation, against high-depth Chinese peers (67-109x) and the separately divergent reference SAMN12623616:
- Raw heterozygote rate 0.326 (peers 0.116-0.120), raw F -0.79. `ab_mid` 0.374 (others 0.71-0.95); `ab_low_tail`
  0.406 and `ab_high_tail` 0.105 (peers 0.011-0.014 and 0.006-0.008); `ab_shift` 0.397 over 9 partners with
  `top_excess` 0.009, so no partner stands out. Library ordinary: mapped 98.48%, properly paired 94.50%,
  duplicates 11.76%.
- The skewed calls form a discrete mode: minority-allele fraction at DP 40-120 peaks at 12-14% (2,836 and 2,110
  calls in those 2% bins; the high-depth control SAMN12541485 has 19-30 per bin there), beside an ordinary 50% mode.
- Private allele balance against the divergent reference (the comparison this worklist row asked for): the
  reference has 24,857 private sites but keeps its private heterozygotes balanced (`private_ab_out` 0.033, 4,490
  private hets); SAMN33355758 has 30,917 private sites with `private_ab_out` 0.528 (14,812) and `shared_ab_out`
  0.444. In `investigations/iridian_balance.py` (A) 94% of its 7,650 low-tail (<20% alt) heterozygotes carry a
  minority allele that no other cohort member carries; its own balanced heterozygotes carry such alleles at 41%,
  like the reference's (43%). Its genuine divergence therefore shows as balanced calls; the skewed calls are
  something else.
- Filter sensitivity, again against the reference: the reference's heterozygote excess survives filtering (raw F
  -0.13, filtered -0.33). SAMN33355758's disappears: raw -0.79, GATK site filters only -0.25, allele-balance filter
  only +0.32 (call rate 0.768 against 0.98 in peers), filtered +0.32, strict +0.40. But the filtered calls are not
  clean: 23% of heterozygotes retained by the standard genotype filter lie outside 35-65% alt (2,046 of 8,965)
  against 3-5% in high-depth peers (B), so roughly 1,600 of them are probably spurious; the 15x reference (0.29) and
  10x SAMN17189441 (0.30) are high only from binomial spread at low depth.
- Homozygous calls: excess other-allele reads (`c_hom` 0.0057, peers 0.0014-0.0044; 10,432 other-allele reads in
  4.06 M at slope sites, 0.0026 against 0.0003-0.0005), concentrated in the extreme cohort-frequency bins of
  `hom_bins.tsv`. At Chinese-fixed sites the minority source is not cohort-like, so the frequency-slope test is
  uninformative about a within-population mixture here.

Alternatives checked:
1. Divergent lineage: contradicted by the reference comparison above.
2. Depth: 71x median genotype depth; high-depth peers are clean.
3. One region: skewed share of raw heterozygotes 0.454-0.550 on all 23 primary chromosomes (reference
   0.016-0.052; C); `chromosome_stats.tsv` gives raw het rate 0.307-0.346 and relative depth 0.99-1.03 on every
   chromosome including chromosome 4. The independent reviewer found low-tail calls in all 271 2-Mb windows.
4. Damage or error: Ti fraction among skewed heterozygotes 0.654, the same as among all its heterozygotes (0.64);
   skewed Ti/Tv 1.89. These are real variant alleles, not C>T lesions.
5. Collapsed paralogues / reference mismatch: skewed calls sit at raised total depth (median 1.23x the sample median,
   balanced 1.00x), but the focal allele's own depth is ordinary and the minority fraction stays at 14-15% at every
   depth (E), so the minority reads are additive where they map. A duplicated copy would give about 50% minority
   reads at about twice the depth; 14% would need about seven copies. My first draft predicted ordinary depth under
   mixture; the reviewer pointed out that this prediction fails as stated, and (E) shows the additive form instead,
   which fits a minority source that maps to only part of the genome (for example a distant taxon) better than
   lineage-specific duplication. This weakens neither the failure nor the regional result, but it leaves the cause
   unconfirmed.
6. Mitochondrion (small n, F): two of five mitochondrial QC sites carry minority alleles in SAMN33355758 at 10.7%
   (736 of 6,862 reads) and 19% (396 of 2,088); the reference and two Chinese controls have none. At this depth a
   nuclear copy cannot supply 10%, so this suggests a second mitochondrial haplotype at about the nuclear minority
   fraction. Five sites are too few to name a mixture.

Call: fail by judgement (POLICY 23: widespread, material distortion that survives checks for biological, regional
and technical alternatives). The current calls are clearly unsuitable for ordinary use: more than half of the raw
heterozygotes are not ordinary diploid calls, and the standard filters both keep a large excess of off-centre
heterozygotes and drop about a quarter of calls non-randomly at sites where the minority source differs. Published
problem: "widespread allele-balance distortion (minority reads at about 14% in half of heterozygous calls)". A
second DNA source at about 10-15% is the leading explanation, but `mixed DNA` is not named: it is unconfirmed.

Nearest alternative, pass with concern: it would rest on the ordinary filtered F (0.32), `het_ratio` (0.989) and
KING row. It fits less well because those statistics have no same-lineage calibration for a lone divergent sample
and the filtered set demonstrably retains distorted calls. No further check could make these calls usable:
recovery would need special processing and new calls, which would need a fresh assessment. Checks that could
support naming a mixture (none would change the failure): mitochondrial minority alleles over the full VCF or BAM,
a taxonomic screen of the reads or SPAdes assembly, a k-mer spectrum.

Effects: QC pass 10 -> 10 (it still fails, now by judgement). Default cohort unchanged: as a QC failure it stays
out, and it would stay out anyway as genetically divergent and of unknown origin. It stays in the kinship cohort
(a QC failure does not remove it, SPEC 7.1), so no kinship rerun. The distortion makes its private-site count and
its KING and IBS0 with other fish uncertain (DEC7 already says the size of its divergence is uncertain); the
divergence flag is not revisited here.

Independent check: a Fable reviewer, given the standard and evidence but not my outcome, chose fail by judgement and
preferred neutral wording over `mixed DNA`; pass with concern was its strongest alternative, rejected for the
reasons above. It added the depth-dependence table, the window count and the mitochondrial check; I reproduced the
depth and mitochondrial results and added them to `investigations/iridian_balance.py` (sections E and F). No
disagreement remains.

Rerun: `python3 species/scatophagus-argus/investigations/iridian_balance.py` from the repository root (local QC VCF,
about 4 s, writes nothing).

### Others

The reference SAMN12623616 has filtered F -0.33 and `het_ratio` 2.15 because it carries 24,857 private sites (its
divergent lineage), with ordinary private allele balance (`private_ab_out` 0.033) and depth-typical `ab_mid`; pass.
The eight high-depth GOU WGS fish are ordinary on every diagnostic; no damage pattern (C>T private and skewed counts
in line with depth) in any sample.

## Default cohort (DEC13)

`unrelated.tsv` holds one fish, SAMN17189441 (wild, Beibu Bay, 11x). Losses: SAMN15158754 (Hi-C) and SAMN33355758
(DNA quality, judgement, DEC14) fail; the nine GOU fish are bred line (possible); SAMN12623616 is the genome sample of unknown origin.
A single shallow wild fish supports little beyond an individual heterozygosity estimate. The type call on the GOU
fish (DEC2) is the one that could change this count.

## Populations

`populations.tsv`: one population, South China, for the ten fish of the cluster, including the wild Beibu Bay fish;
the report PCA (six fitted fish) shows nearly equal eigenvalues (PC1-PC4 20-21% each) with PC1 only setting the
shallow Beibu Bay fish apart, so no internal structure is supported. The two divergent samples stay unassigned.

## Independent review

A Fable reviewer, given the evidence and rules but not my answers, read the papers, kinship tables and the three
investigation scripts (it ran them; outputs matched). Its readings:

1. Nine GOU fish: `bred line (possible)`, judgement, moderate confidence (~70%); same answer on different evidence;
   would keep "(possible)" even for the Hi-C female; `captive` a minor alternative only for the Zhuhai fish. It
   corrected my summary on two points that I adopted: P3's Yucheng sentence describes the 2025 pair, so its use for
   SAMN15158754 is an inference; and the review should say P3's 60 market-bought resequenced fish were checked
   against the six blood fish (they do not match). It also confirmed the Hi-C female is not the survey female.
2. SAMN17189441: `wild`, paper (~65%); `wild (possible)` the defensible fallback (no capture method; island point).
3. Data types: agreed for all three; noted P2's identical 121x for PacBio and Hi-C, making the Hi-C volume mismatch
   weak evidence.
4. SAMN17189441 DNA quality: pass with a note (~60%); pass with concern the real alternative; suggested the
   stricter re-call as the next check if concern were chosen.
5. Divergent flags: yes for SAMN12623616 (high confidence the divergence is real); yes for SAMN33355758 at lower
   confidence (~65%), keeping the flag separate from the QC failure and naming no species or hybrid.

No disagreement remained.

## Sign-off

- Date 2026-12-22, reviewer v2-b84, baseline commit d429668 (fresh review under SPEC 0.2; POLICY rulings to 55).
- Sources checked: P1-P4 (source papers, full text and supplements), P5-P7 (context), ENA run reports and experiment
  XML for all five projects [D1], NCBI BioProject [D2], assembly and gene records [D3], BioSamples [D4], Zenodo [D5];
  Europe PMC and Crossref searches listed in `bioprojects.tsv`.
- Remaining gaps: no paper for the six blood fish, the reference fScaArg1 or the Iridian sample; no source says
  whether the Yucheng farm's fish are hatchery-bred or wild-caught fry; the origin of voucher IRGN:CSIRO1 is unknown;
  SAMN16268311's record sex (female) conflicts with its name (male_1). Not fetched and not needed: Mustapha et al.
  2018 (dmrt1 marker) and a paywalled paper on wild-caught broodstock (10.1007/s10695-022-01099-9).
- Independent check: Fable review of DEC2-DEC7 (above), no outstanding disagreement.
- Counts: sequenced 12; QC pass 10; passing wild 1; candidates 1; selected 1.
- Open decisions: none.
- Validation: `validate.py` 0 errors, 0 warnings (2026-12-22). Proposals for the coordinator in `proposals.md` (shift for synthetic depth copies; 10x wording in ENA experiment titles).
- Report: built and inspected (report.html, papers.md): usable count 1 traced from 12 sequenced (11 individual WGS, 10 pass QC, 1 wild); collections, decisions, QC flags, figures and notes read; captions checked against the plots' data.
- Reassessed: POLICY 56 (judgement), 2026-12-23, v2-p56-14: SAMN33355758, a former reviewer-dependent failure, now fails by judgement for widespread allele-balance distortion (DEC14, new; nothing superseded): about half its raw heterozygotes carry 12-14% minority reads on all 23 primary chromosomes, unlike the separately divergent reference, and the standard filters leave 23% of retained heterozygotes off-centre; cause unconfirmed, no mixture named. Independent check: Fable reviewer agreed (fail by judgement, neutral wording). Validation 0 errors, 0 warnings; report rebuilt and inspected; counts unchanged (sequenced 12, QC pass 10, passing wild 1, candidates 1, selected 1); open decisions none.
