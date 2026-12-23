# Cervus elaphus: judgement calls

Fresh review under SPEC 0.2 by v2-a5 (2026-12-20). 94 sheet samples in three BioProjects: 92 from the range-wide
resequencing study of de Jong et al. 2025 (P1, PRJNA1187868), the reference individual Thistle (P2, PRJEB45134,
SAMEA7523615) and the CerEla1.0 stag (P3, PRJNA324173, SAMN05196248). Sample IDs in this file are BioSample
accessions; SRA sample names are given beside them for reading.

## Sample origin

### PRJNA1187868 free-ranging red deer (DEC2)

P1 sequenced "142 red deer samples ..., among them 3 zoo individuals and 139 free-ranging individuals". The three zoo
animals are identifiable in Table S1 (the Tierpark Berlin rows NorthAfrica2, NorthAfrica3, NorthAfrica5), so every
other red deer row is one of the free-ranging animals, and each has a named wild locality. The UDI-coded samples come
from the Carranza et al. 2024 collection, sampled "from culled individuals" after "hunting activities or culling"
(P4). The two Iran samples are Senckenberg museum specimens from a named locality in the Hyrcanian forests; they belong
to the free-ranging group by the count above. All 88 are `wild`, basis `paper`.

Competing origins considered: fenced estates in the Veluwe were restocked from eastern Europe a century ago (P4), but
nothing ties Netherlands1 (Harskamp) or Netherlands2 (Rozendaal) to those estates, and restocked free-living deer are
still wild. Rum and the Pyrenees have restocking histories; restocked or introduced free-living populations are wild
with a note (SPEC 6.1). Confidence high. The independent reviewer agreed (high).

### Tierpark Berlin Barbary deer: SAMN44812688 (NorthAfrica2), SAMN44812689 (NorthAfrica3) (DEC6)

P1: "Hair samples of female individuals of this subspecies, as well as a tissue sample of a deceased male, were
obtained from Tierpark Berlin". No source gives their birthplace. SPEC 6.1.1 gives `captive (possible)` for a zoo animal
whose birthplace is not recorded, with the note `origin unknown: may be wild-born or captive-bred`; captive birth is
much the more likely, but a wild-born import is not excluded by any record. Type `captive (possible)`, basis
`judgement`. No provenance: Table S1's point 36.77, 8.7 is shared by all three Berlin deer (one of them a museum
tissue) and lies in the North African range of the subspecies, not at a recorded origin of these animals; the founders
of the zoo herd are undocumented. The independent reviewer preferred `captive` (paper), calling a wild-born Barbary
deer in Berlin hypothetical; I kept the SPEC 6.1.1 reading. Either way both are outside the default subset.
**Reassessed:** Superseded 2026-12-21 by DEC19 (POLICY 49): `captive`; see Reassessment.

### Reference individual Thistle: SAMEA7523615 (DEC7)

The BioSample records the farm where blood was taken (Reediehill Deer Farm, Fife, with its coordinates). The genome
note says "Thistle was born on Rum in 1993", was rejected by her mother, hand-reared by the Rum deer project and "later
shipped to Reediehill Deer Farm". She was born free in the wild Rum population, so `wild` (SPEC 6.1: a wild-born animal
later kept in captivity is wild), basis `paper`. Provenance is the Isle of Rum; the record coordinates describe the farm
and stay out of provenance. The point used is de Jong et al.'s island point for this specimen (their Rum3 =
SAMEA7523520), labelled as such in `location_notes`. Independent reviewer agreed (high).

### CerEla1.0 stag: SAMN05196248 (DEC8)

P3: blood "was taken from a living animal ... at the Deer Farm of the Game Management and Landscape Center of Kaposvár
University (Bőszénfa, Hungary)"; "The stag was bred in the Bőszénfa Deer Farm"; born 2003 (Fig. 1). A stag bred on a
venison deer farm is a farmed stock, so `bred line`, basis `paper`. The independent reviewer read the paper as not
saying he was born there and suggested `bred line (possible)` (a wild-caught calf raised on the farm). I read "bred in
the ... Deer Farm" as a direct statement that the farm produced him, which leaves no specific competing account; the
difference does not affect any count (bred line is outside the default subset either way). No provenance: only the
farm is known. de Jong et al. reused this run as "Hungary1" at 47.93, 19.84 without explanation; that point is about
200 km from Bőszénfa and documents no founder origin, so it is not used.

## Species identity: SAMN44812730 (Sika1), SAMN44812731 (Sika2) (DEC5)

Direct identification. P1: "We additionally sequenced two Scottish sika deer (Cervus nippon), selected based on their
pureness as determined by a previous study (McFarlane et al. 2020)"; the BioProject adds "two Sika deer (Cervus
nippon)" as outgroup. The BioSample organism (Cervus elaphus) is the project-wide value given to every sample and is
recorded as a conflict in `other_evidence`.

Genetic corroboration, preserved from an exploratory kinship run that kept all 94 samples (same reviewed panel and
filters, run in a scratch folder before the sika were excluded):

| comparison | pairs | filtered IBS0 | filtered KING |
|---|---|---|---|
| sika with red deer (excluding Serbia1, Serbia2) | 180 | 0.0549-0.0785, median 0.0649 | -10.30 to -4.10 |
| red deer with red deer (excluding Serbia1, Serbia2) | 4005 | max 0.0293, median 0.0106 | median -0.26 |
| Sika1 with Sika2 | 1 | 0.0081 (58,173 sites) | -1.02 |

No red deer pair approaches the sika values, and the pipeline PCA (GenomeArk plink.eigenvec) puts the two sika alone
on PC2 (0.68, 0.72; every other sample between -0.02 and 0.00). Close kinship, duplicate sampling and batch cannot
explain a separation from all 90 red deer; the sika were sequenced in the same batch as most red deer. Sika1 and Sika2
are not one animal (IBS0 0.0081 is a between-individual value). Some red deer ancestry in Sika2 (Kintyre) cannot be
excluded but would not change the species. `other species: Cervus nippon`; excluded from kinship and recomputed. Typed
by origin as `wild`: McFarlane et al.'s deer were culled free-living animals, and sika are introduced in Scotland (note
`introduced population (Scotland)`). The individual link to McFarlane's sample set rests on P1's statement.
Independent reviewer agreed (high).

## Hybrid ancestry: SAMN44812641 (CzechiaWest), SAMN44812723 (Scotland3), SAMN44812714 (Russia1) (DEC11)

The independent reviewer found sika-like alleles in three red deer; I re-tested it with my own scripts on the QC VCF
(primary panel). Sika-diagnostic sites: both sika called homozygous for the ALT allele and at most one red deer
(excluding Serbia1, Serbia2) carrying it; 2,828 sites. Counting balanced heterozygotes (ALT fraction 0.25-0.75) per red
deer: cohort median 1, 90th percentile 3; CzechiaWest 130, Scotland3 38, Russia1 25, next CzechiaEast 6.

- **Tract test.** If the allele comes from a sika ancestor, the heterozygotes should cluster in long tracts and, inside
  a tract, almost every sika-diagnostic site should be heterozygous (sika carry the allele at nearly all of them; a
  closer Cervus such as wapiti would carry only the subset where the sika allele is ancestral). CzechiaWest: six tracts
  of 7-43 Mb on six autosomes, 143 of 156 called diagnostic sites inside them heterozygous (92%). Scotland3: two tracts
  (13 and 25 Mb), 39 of 39 heterozygous. Long tracts point to admixture a few generations back.
- **Mixture alternative.** A contaminating sika library would give low-fraction ALT reads scattered over all
  chromosomes; these are balanced (median ALT fraction 0.47 and 0.55) and clustered. Turkey4, which has stray reads, shows
  the contrast: 17 heterozygotes at these sites with median ALT fraction 0.13.
- **Context.** Kintyre is the red-sika hybrid swarm studied by P5 (222 of 513 deer hybrid). No source in hand
  documents sika in western Bohemia (Český les); the identification there rests on the genetics against the two
  identified sika.
- **Russia1** has 25 balanced heterozygotes scattered singly over 13 autosomes; within 1.5 Mb of each, the other
  diagnostic sites are homozygous for the red allele, so no tract is visible. Old introgression with short tracts, from
  sika or another Cervus lineage (introduced wapiti-type deer cannot be excluded without a reference), is possible;
  shared ancestral variation is less likely given that its population neighbours have at most 3. Flag
  `possible hybrid`, low confidence.

Calls: CzechiaWest and Scotland3 `flag: hybrid between Cervus elaphus and Cervus nippon` (moderate confidence for the
donor species, high for hybrid ancestry); Russia1 `flag: possible hybrid (...)`. All three stay in the diagnostic cohort,
leave the default subset (POLICY 28) and are projected in the report PCA. Scotland2 (also Kintyre) has 9 such
heterozygotes, 1 of them balanced, within the cohort tail: no flag. The independent reviewer proposed the same three
with moderate (CzechiaWest, Scotland3) and low (Russia1) confidence.
**Reassessed:** Superseded 2026-12-21 by DEC18 (POLICY 48): CzechiaWest and Scotland3 keep the hybrid flag; Russia1 carries an `introgression:` note instead of the possible-hybrid flag and enters the default cohort; see Reassessment.

## Provenance

### P1 Table S1 (DEC3)

Each sheet sample of PRJNA1187868 matches a Table S1 row by name (NorwayCE1-3 and RumaniaCE1 add "CE"). Table S2 depth
corroborates the match (papers_notes.md). Locations are normalised from the location columns; coordinates are copied
to four decimals. Where the locality column says "unknown" (SAMN44812664 HungaryNorth, SAMN44812665 HungarySouth,
SAMN44812713 RumaniaCE1, SAMN44812725-SAMN44812727 Scotland5-7) the coordinates in the row cannot mark a known
collection point and are left out; the country is kept, plus Gemenc for HungarySouth because its population code HS is
"South/ Gemenc" in P4 and its ID is "GEM8" (the unused point lies about 100 km east of Gemenc, supporting the omission).
Where the place is "?" but coordinates are precise (Lithuania1, Russia3, Ukraine2) the coordinates are kept. The PolandWest
names are marked mislabeled in Table S1; the localities (Knyszyn and Białowieża forests, eastern Poland) are used.
**Reassessed:** Superseded 2026-12-21 by DEC21 (POLICY 52): five of the six unknown-locality points are now used; HungarySouth's stays out; see Reassessment.

### Iran2: SAMN44812667 coordinate correction (DEC4)

Table S1 prints Iran2's longitude as "5467". The three other Iran rows give the same place (Qoroq, Golestan) at 36.87,
54.67, and 5467 is out of range; the decimal point is missing. Corrected to 54.67, `location_basis = judgement`,
flagged in `attention`. Table S1 also warns that the Iran positions drawn in the paper's maps are wrong; the table
point is used.

### Recorded sex conflicts (DEC15)

BioSample sex disagrees with Table S1 for SAMN44812697 (PolandNorth2: record male, table F), SAMN44812699
(PolandSouth2: record female, table M) and SAMN44812729 (Serbia2: record female, table M). X-chromosome depth relative
to autosomes and X heterozygosity agree with Table S1 in all three (PolandNorth2 female-like: X depth ratio 1.0, X het
0.041; PolandSouth2 and Serbia2 male-like: 0.56-0.57, 0.013 and 0.008). The name match is consistent, so these look like
submission errors in the sex field, not sample swaps. Labels left as recorded (sex anomalies alone never change a label);
noted in `attention`.

## Data type

- SAMEA7523615: all three sheet runs are ENA "Chromium genome" libraries, and P2 made "10X Genomics read cloud"
  libraries: `WGS: 10x`, note `10x`. Reviewer reasons about missingness are not counted (POLICY 11).
- SAMN05196248: the single run holds both of P3's libraries (paired-end on two lanes, 1.2 kb mate pair on one lane;
  the run's 222.76 Gb equals the paper's total). Mate pairs cannot dominate, so plain `WGS` (POLICY 11 default), basis
  `paper`. No judgement needed; recorded here because it is a mixed library.
- PRJNA1187868: one individually named library per animal, short-read WGS (P1, BioProject). No pools anywhere.

## DNA quality

Fixed-criterion failures: SAMN44812728 (Serbia1; depth 4.6x, and both reviewers) and SAMN44812729 (Serbia2; one fail
and one flag naming missingness, PCA, duplicates and proper pairs). No reviewer comment needed a parser correction.
**Reassessed:** 2026-12-23, DEC25 (POLICY 56): the reviewer-dependent rule no longer applies. Serbia1 still fails by depth (reason refreshed mechanically, mapping clause dropped); Serbia2 passes with notes; see "Reassessment under POLICY 56".

### Turkey4: SAMN44812763 fails by judgement (DEC9)

Turkey4 passes the three fixed criteria (F_MISS 0.164, depth 8.4x, no reviewer calls). Comparison groups:
`yield_33_47Gb` (its sequencing batch, depth-matched, 63 samples) and `deJong_distant_populations` (isolated lineages
named in P1, 17 samples); `kinship/qc_comparisons.tsv`.

- **Observation.** Allele-balance measures are extreme on every axis: directed shift 0.195 (median over 58 scorable
  partners; cohort median 0.023, next highest 0.070, +15.6 scaled MAD within its batch), ab_mid_def 0.357 (+6.3), skewed
  fraction among heterozygotes 0.61-0.63 against a cohort median 0.33, other-allele reads at reference homozygotes
  0.42% (second highest). Per called site it has 0.0226 skewed heterozygotes against 0.006-0.009 in depth-matched isolated
  populations (Iran1-2, Mesola, Norway, Barbary), while its balanced heterozygotes (0.0131) are ordinary: about 40% of
  its heterozygous calls are extras. At depth 15 or more, 22% of its 163 heterozygotes sit in the 10-15% ALT bin (no other sample above 10%).
- **Region.** Skew exceeds the peer median on all 33 autosomes (by 0.10-0.61); not regional.
- **Damage.** The excess is the same in all six substitution classes (0.54-0.75), so not deamination.
- **Population and reference bias.** It is the only Anatolian sample, but Iran (Caspian) and even the sika (another
  species) have ordinary shifts; its filtered F (0.637) and kinship row sit at the centre of the distant-population group.
  Divergence does not explain the distortion.
- **Depth.** Depth-matched batch peers are ordinary.
- **Corroboration from the reads.** Properly paired reads 89.1% against a batch median of 97.4%; the highest
  missingness of any passing sample apart from the 10x reference; P1's depth after their read filters is 0.79 of the
  pipeline depth (87 of 92 P1 samples are within 0.85-1.17).
- **Source of the extra alleles.** At its 388 low-ALT heterozygotes (DP 8 or more, ALT below 0.2) the ALT allele is
  carried by the highly divergent Serbia2 at 54% of sites, against 18-28% for comparison samples (Croatia1, Iran2,
  Hungary2, Scotland1); no red deer exceeds 12%. Foreign or cross-sample reads are the likeliest source; a shared
  library or lane with Serbia2 is a hypothesis only.

Decision: fail by judgement, `widespread allele-balance distortion (excess skewed heterozygous calls)`. About 40% of the
heterozygous calls are spurious and spread genome-wide, which makes the current genotypes unsuitable for ordinary use;
no further diagnosis is needed for that (SPEC 6.4). Pass with concern was considered: the allele-balance filter in our
filtered setting removes most extras, but users of the QC VCF would not apply it, and the evidence already establishes
the distortion rather than a risk. Cause not named (no `mixed DNA`). A read-level check (read groups, lane and index
overlap with Serbia2) would only explain the failure, so it was not run (SPEC 3.1). Independent reviewer: pass with
concern at minimum, leaning fail (low-moderate confidence), same reading of the evidence.

### Thistle: SAMEA7523615 low F is not a quality problem (DEC10)

Filtered F 0.144 is the cohort's lowest (median 0.38; Rum1 and Rum2 0.38-0.40). Prediction: as the reference
individual (the assembly is her hap1), she can never be called homozygous for a non-reference allele, so at sites where
the cohort mostly carries the ALT allele she must be heterozygous or homozygous REF, inflating heterozygosity against
cohort frequencies. Test in the QC VCF (primary panel, cohort ALT frequency from other samples): by ALT-frequency bin
0-0.1, 0.1-0.3, 0.3-0.5, 0.5-0.7, 0.7-0.9, 0.9-1.0 she is homozygous ALT in 0.000, 0.001, 0.003, 0.001, 0.004, 0.004 of
calls and heterozygous in 0.014, 0.174, 0.373, 0.632, 0.749, 0.865; Rum1 is homozygous ALT in 0.001-0.651 and
heterozygous in 0.013-0.425 across the same bins. Prediction confirmed. The independent reviewer added that her absolute
heterozygote count is ordinary (about 3,500 against 3,215-3,692 for Rum1, Rum2, Scotland4 and Scotland5 on shared
sites) and that her 25% missing calls (10x) fall mostly on homozygous sites, inflating her heterozygosity rate by about a
quarter; and that the F gap persists at common variants. Both are technical consequences of being the 10x-sequenced
reference, not of DNA quality: allele balance (ab_mid_def 0.048), Ti/Tv (2.76) and C>T skew (0.34) are ordinary. Her
ab_shift (0.051) and other-allele reads at reference homozygotes (highest, 0.45%) are modestly raised, plausibly 10x
artefacts; they do not reach a concern. Pass; an informational note says she is the reference individual with inflated
heterozygosity at panel sites. Her kinship values are biased (see pairs).
**Reassessed:** 2026-12-21, DEC24 (POLICY 38, 39; Tim): the expected reference-individual pattern, not a DNA quality finding; the note stays ordinary and she stays pass.

### Other observations (pass)

- SAMN44812755 (SpainWest6): 28% of reads unmapped (both reviewers flagged mapping; two flags do not meet criterion 3).
  Mapped depth 22x; allele balance, heterozygosity and kinship diagnostics ordinary. Pass with the informational flag
  `anomalous pattern in QC review (low mapping rate)`. Likely non-deer DNA that does not map, which does not affect deer
  genotypes; not checked further.
- SAMN44812696 (PolandNorth1): 88% mapped, no reviewer call, diagnostics ordinary. Pass.
- SAMN44812661 (Hungary2) and SAMN44812721 (Scotland1): directed shift 0.065-0.067 (about 3.7 scaled MAD), broad
  across partners, with ordinary ab_mid_def, mapping, pairing and missingness. A moderate shift alone establishes
  nothing (POLICY 23). Pass.
- SAMN44812688, SAMN44812689 (Barbary zoo deer, hair DNA): ab_mid_def about 0.20 with very few heterozygotes (about 50
  at depth 15 or more) in a highly inbred herd. Weak support; pass.
- Damage screen: no sample shows a C>T-specific excess. Private heterozygote excesses are explained: CzechiaWest,
  Scotland3, Russia1 (sika alleles), Thistle (reference-retained private alleles), Turkey4 (stray reads).

### Serbia1 and Serbia2 flags (DEC12)

Both fail by rule. Serbia2 is homozygous for the non-reference allele at 63,570 of 86,014 called primary sites (74%) and
has filtered F 0.98, KING below -500 and IBS0 0.74-0.78 with every partner: far more divergent from red deer than the sika,
with poor reads (87% mapped, 70% properly paired, P1 filtered depth 0.3x). No named species is supported, so `flag:
genetically divergent` (POLICY 27), plus `insufficient kinship information`. Serbia1 has only 3,691 calls at the
filtered setting (mean depth 4.6x, half the reads unmapped) and 1,376-3,674 joint sites per pair: `insufficient kinship
information`. Neither flag changes QC.
**Reassessed:** 2026-12-23, DEC25 (POLICY 56): Serbia2 now passes QC (pass with notes); its three flags stand and keep it out of the default cohort. Its "poor reads" are reference mismatch from the divergence, and filtered F 0.98 is partly panel ascertainment; see "Reassessment under POLICY 56".

## Kinship calibration (DEC1)

Panel: autosomes 1-33 (OU343078.2-OU343110.2) plus two unlocalised autosomal scaffolds; X (OU343077.2) sex-linked; MT
organellar (`kinship/panel.json`, NCBI sequence report D5). The reference is female; there is no Y target. A first run
used a mistyped panel (chromosomes 23-33 left unassigned); it was corrected and every statistic here is from the
corrected run. Whole-panel results reproduce the primary top pairs (Sardinia1-Sardinia2 0.298, GermanyNE1-NE3 0.058,
Italy1-Italy2 0.055, Iran1-Iran2 0.039, NorwayCE2-CE3 0.039, Greece2-Greece3 0.038); filtered F changes by at most 0.027.
Autosomal F and allele-balance shift do not differ between genetic males and females (median F 0.371 and 0.380).

Patterns in `kinship/kinship.html` and the tables:

- Range-wide structure dominates: median filtered KING over all pairs about -0.27, and between distant populations
  down to -2. Within-site pairs of outbred mainland populations (Spain, Poland, Scotland mainland, France, Luxembourg,
  Slovenia, Czechia, Germany) span KING -0.11 to +0.027 and IBS0 0.0048-0.0081.
- Isolated inbred populations (Mesola, Sardinia, Norway, Iran, Barbary zoo deer, Killarney) have within-population KING
  from -0.40 to +0.05, driven partly by heterozygote-count imbalance (KING-robust divides by the smaller heterozygote
  count), and IBS0 0.0024-0.0075. Only first-degree relationships are resolvable there. A Mesola-only frequency background
  (`--background`, the four Italy samples) gave k0 0.69 (Italy1-Italy2), 0.91 (Italy1-Italy4), 1.12 (Italy2-Italy4),
  1.88-2.24 (Italy3 pairs) and 0.23 (Sardinia1-Sardinia2); four samples make a crude background, so this is a
  sensitivity check only.
- Whole-row shifts: Serbia2 (divergent), Serbia1 (sparse), Turkey4 (divergent lineage plus allele-balance distortion),
  Thistle (reference bias and 10x missingness). No other row is shifted.
- About 49,000 panel sites are polymorphic only because of Serbia2 (independent reviewer's count; I confirmed Serbia2 is
  homozygous ALT at 63,570 called sites). They dilute absolute IBS0 roughly twofold for every pair but add no
  heterozygotes or opposite homozygotes, so KING and all rankings are unaffected. Thresholds above are cohort-internal.
- No same-genome pair: the highest KING is 0.301 between a female and a male.
- **Reassessed:** 2026-12-21, DEC16 (POLICY 45): private-site counts and a run without Serbia2's private sites; see Reassessment.

### Pairs

- **SAMN44812717 / SAMN44812718 (Sardinia1 / Sardinia2), DEC13.** KING 0.301, IBS0 0.0008 (33 opposite homozygotes in
  38,920 sites; next lowest IBS0 0.0024), heterozygote concordance 0.68, stable at dp6, dp10 and on transversions.
  First-degree relatives (parent-offspring or full siblings; not resolved); female and male, so not one animal.
  `close relative`, `separate`, high. Both reviewers accepted the tool's relative proposal for Sardinia1. Independent
  reviewer agreed.
- **SAMN44812652 / SAMN44812654 (GermanyNE1 / GermanyNE3), DEC14.** Both Darss. KING 0.0585 (twice the outbred
  within-site maximum), IBS0 0.0046, concordance 0.385, stable across settings. `more distant relative`, `prefer separate`,
  moderate. Alternative: structure in a small coastal population.
- **SAMN44812659 / SAMN44812660 (Greece2 / Greece3), DEC14.** KING 0.040 against -0.12 and -0.13 for the Greece1 pairs,
  stable across settings, in a moderately inbred population. `more distant relative`, `prefer separate`, low (the
  independent reviewer said moderate; I lowered it because Parnitha's inbreeding can lift within-population KING).
- **SAMN44812673 / SAMN44812674 (Italy1 / Italy2), DEC14.** Highest Mesola KING (0.047) and lowest IBS0 (0.0024),
  Mesola-background k0 0.69; but transversion KING drops to 0.015. `uncertain`, leaning related, `prefer separate`, low.
- **SAMN44812673 / SAMN44812676 (Italy1 / Italy4), DEC14.** KING 0.033 but 0.012 at dp10 and 0.002 on transversions;
  k0 0.91. `uncertain`, leaning population background, `none`, low.
- **SAMN44812692 / SAMN44812693 (NorwayCE2 / NorwayCE3), DEC14.** KING 0.038 against 0.005 and -0.031 for the other
  Norway pairs, lower IBS0, stable. `uncertain`, leaning related, `prefer separate`, low.
- **SAMN44812666 / SAMN44812667 (Iran1 / Iran2), DEC14.** The only two Caspian samples; no within-population contrast;
  values typical of the top pairs in other isolated populations. `uncertain`, `none`, low.
- **SAMN44812688 / SAMN44812689 (NorthAfrica2 / NorthAfrica3), DEC14.** One zoo herd, very inbred, genetics
  uninformative (KING 0.005, 0.044 at dp10). A herd relationship is likely: `uncertain`, `prefer separate`, low. No effect on
  the subset (captive).
- **SAMEA7523615 / SAMN44812711 and SAMEA7523615 / SAMN44812712 (Thistle with Rum1, Rum2), DEC14.** Thistle's top
  partners, both from Rum; no first-degree signal (IBS0 0.0058 and 0.0055). Her reference bias and 10x missingness bias her
  KING and IBS0 (the independent reviewer estimated KING biased upward by about 0.03 from missed homozygous calls), so
  weaker relationships cannot be resolved. `unrelated or distant`, low. Not a reason for an insufficient-kinship flag: a
  first-degree relationship would still show.
- All other leads (78 pairs): within or below the outbred within-site range, or involving failing samples (Serbia1,
  Serbia2, Turkey4: `not needed`). `unrelated or distant`, `none`. Slovenia2-Slovenia3 (0.025) and SpainCenter4-5
  (0.027) are at the top of the outbred range; Scotland2-Scotland3 (0.010; 0.039 at dp10, -0.013 on transversions) is
  noisy but within range.
  **Reassessed:** 2026-12-23, DEC25 (POLICY 56): Croatia1 (SAMN44812634) / Serbia2 is now `keep both` (Serbia2 passes QC); Serbia1 / Serbia2 stays `not needed` (Serbia1 fails by depth). Relationship calls unchanged.
- **Reassessed:** 2026-12-21, DEC17 (POLICY 41): the `prefer separate` pairs are now `record` (weaker ties at no cost); only
  Sardinia1-Sardinia2 is separated; see Reassessment.

## Default population subset (POLICY 14)

Derived without manual selection: 78 of 83 candidates. Candidates are the passing wild samples (89 pass; minus the
bred-line stag and the two captive (possible) zoo deer = 86 wild; minus the three hybrid-flagged = 83). Left out by
relationships: Sardinia1 (close relative of Sardinia2, which has higher depth), GermanyNE3, Greece3, Italy1 and
NorwayCE3 (prefer-separate links; the partner kept on depth). Coverage: every sampled wild population keeps at least one
animal (Iberia 12 of 12, Mesola 3 of 4, Sardinia 2 of 3, Scandinavia 3 of 4, Killarney 3 of 3, Isle of Rum 3 of 3
including Thistle, mainland Scotland 6 of 7, Greece 2 of 3, Iran 2 of 2). Limitations:
inbred-population relationships are only resolved to first degree, so the kept Mesola, Norway and Iran deer may
include distant relatives; Thistle's relationships are reference-biased; Turkey4's failure leaves no Anatolian
sample. Ten is far below the set size, so no weaker ties were relaxed.
**Reassessed:** Superseded 2026-12-21 by DEC22: 82 of 83 candidates; see Reassessment.
**Reassessed:** 2026-12-23, DEC26 supersedes DEC22 (POLICY 56): Serbia2 now passes QC but stays out as genetically divergent (and, in the derived reason, haploid-like); still 82 of 83 candidates.

## PCA and populations

Report PCA (`pca/`): 85 fitted samples, 12,152 sites; projected: CzechiaWest, Scotland3, Russia1 (hybrid flags) and
Sardinia1 (separate from Sardinia2). PC1 (6.0%) runs from western Iberia to Mesola and Sardinia, PC2 (4.3%) puts Greek
and south-eastern deer opposite Mesola, PC3 (4.0%) separates Norway, PC4 (3.5%) Killarney. Populations in
`populations.tsv` follow groupings P1 and P4 identify as genetic units (Iberia, Mesola, Sardinia, Barbary zoo deer,
Killarney, Scandinavia, Isle of Rum, mainland Scotland); the continental mainland, which P1 describes as intermediate
without pronounced discontinuities, and the Iran pair are left unassigned.
**Reassessed:** Superseded 2026-12-21 by DEC23 (POLICY 42) and the rerun PCA (86 fitted); see Reassessment.

## Independent review

A separate reviewer (Fable) read the rules and evidence for items A-G without my answers. Agreements: sika identity
(high), wild type for the free-ranging deer (high), Thistle wild and from Rum (high), Turkey4 at least a concern and
leaning fail, Sardinia1-Sardinia2 close relatives (high), the pair classes in DEC14. Disagreements recorded above: zoo
deer `captive` (paper) rather than `captive (possible)`; the stag `bred line (possible)`; Greece2-Greece3 confidence.
New findings it contributed, which I re-tested before using: sika introgression in CzechiaWest, Scotland3 and Russia1;
Serbia2's extreme divergence and its dilution of IBS0; Serbia2 alleles at Turkey4's low-fraction heterozygotes; the
missing-call contribution to Thistle's low F. Its scripts ran outside the review folder and wrote nothing in it.

## Reassessment under POLICY 38-55 (v2-r2, 2026-12-21)

An update within the current review (POLICY 40), baseline 7a0d082. Only what each ruling touches was reread; every
other call stands. Kinship was rerun with the current code (`python3 src/kinship.py cervus-elaphus`): pair statistics
are unchanged, and the tables gain private-site counts and the genotype-level diagnostics. `draft.py` changed nothing.

### POLICY 45 and 55: joint-VCF composition and private sites (DEC16)

No pools, so ExcessHet stays and the cohort depth filter of POLICY 55 does not apply; the GATK hard filters alone
remove no site under the standard setting (`kinship/filters.md`). One sample dominates private sites: Serbia2 has
57,298 of the cohort's 58,916 (next CzechiaWest 172, Turkey4 141). Sensitivity run, in a scratch folder with
`panel.json`, `comparison_groups.tsv` and `excluded.tsv` copied in:
`python3 src/kinship.py cervus-elaphus --out <scratch> --drop-private-of SAMN44812729 --no-html`
(removes 59,412 of 100,741 QC SNPs). Over the 4,005 scorable pairs without Serbia1 and Serbia2:

| statistic | full panel | without Serbia2's private sites |
|---|---|---|
| filtered KING | median -0.2626 | identical for every pair (Spearman 1.0) |
| filtered IBS0 | median 0.0106 | median 0.0276, ranks kept (Spearman 0.999) |
| joint sites per pair | median 54,795 | median 20,963 |
| Sardinia1-Sardinia2 IBS0 | 0.0008 (lowest) | 0.0022 (still lowest) |
| filtered F per sample | median 0.380 | median 0.180; every sample lower by 0.08-0.24, ranks kept (Spearman 0.998) |

So the earlier reading holds (rankings and KING unaffected), and one thing is added: absolute filtered F here is
inflated by sites variable only in Serbia2, because they add expected heterozygosity that nobody else realises. F values
quoted in this file are from the full panel and are comparable with each other only. No call changes.

The POLICY 47 diagnostics (`het_ratio`, allele-balance tails, private and shared allele balance,
`filtered_hom_alt_rate`) reproduce the known picture: Turkey4 is the most extreme on both tails (`ab_low_tail` 0.26,
`shared_ab_out` 0.31); Thistle has the highest `het_ratio` (1.27) and no homozygous ALT calls; the inbred Barbary,
Sardinian and Mesola deer have wide tails on 64-268 heterozygotes. Nothing new reaches a concern (POLICY 47: no
reassessment required).

### POLICY 39: DNA quality notes (DEC20, superseded by DEC24)

I first re-marked Thistle's inflated heterozygosity (DEC10) as a `DNA quality note:` (DEC20). Tim had already ruled
the same evening: "Thistle is not a dna quality concern is it? this is the expected pattern in a reference
individual?" It is the expected reference-individual pattern, not a DNA quality finding, so her note stays ordinary and
she stays pass (DEC24, decided by Tim). No change for POLICY 39 here.
Not re-marked: SpainWest6's low mapping rate is a reviewer flag, and its genotype diagnostics were ordinary; the
Barbary deer's weak allele-balance signal and the moderate shifts of Hungary2 and Scotland1 did not amount to a finding
worth a user's attention. Fable had favoured the note (about 70%), with plain pass as its alternative because the
cause is her reference status; Tim's ruling settles it as plain pass.

### POLICY 41: close relatives (DEC17)

The first-degree standard is calibrated on the cohort itself: Sardinia1-Sardinia2 is the one pair that meets it (KING
0.301, five times the next pair; 33 opposite homozygotes in 38,920 sites; stable at dp6, dp10 and on transversions;
Sardinian-background k0 0.23; still the lowest IBS0 without Serbia2's sites). It stays `close relative`, `separate`
(DEC13); parent-offspring and full siblings are not told apart. The four weak within-site pairs are 0.038-0.059 with
103-219 opposite homozygotes, far from that: GermanyNE1-GermanyNE3 and Greece2-Greece3 stay `more distant relative`,
Italy1-Italy2 and NorwayCE2-NorwayCE3 `uncertain` leaning a weaker relationship; all four `record`. NorthAfrica2-
NorthAfrica3 `record` (captive). Extended families: none. The weak links are isolated pairs (Darss, Parnitha, Mesola,
Stjørdal) or within the outbred background (Cáceres SpainWest5 with three partners at 0.015-0.021, Slovenia2-3,
SpainCenter4-5), and elevated background kinship in the small isolates is not enough (POLICY 41). Nothing is thinned.

### POLICY 43: filtered F >= 0.90 (DEC22)

Only Serbia2 (0.977) reaches it, and it fails QC independently and is flagged divergent. The highest passing animal is
NorthAfrica2 (0.754, captive); the highest wild candidate is Italy2 (0.733). No change.
**Reassessed:** 2026-12-23, DEC25 (POLICY 56): Serbia2 now passes QC; the haploid-like prompt now names it in `unrelated.tsv`, but its F reflects divergence and panel ascertainment, not haploidy, and the divergent flag keeps it out regardless. No inclusion is proposed (proposals.md item 8).

### POLICY 48: hybrid ancestry (DEC18)

Re-run as `investigations/sika_diagnostic_tracts.py` (sites where both identified sika are 1/1 and at most one red
deer carries the ALT allele; balanced heterozygote = ALT fraction 0.25-0.75 at DP >= 4; tract = at least 5
heterozygous sites with gaps of at most 5 Mb). 2,829 sites; per red deer median 1, 90th percentile 3.

- CzechiaWest: 130 balanced heterozygotes; 7 tracts of 5.7-28.8 Mb on 6 autosomes, 126 of 148 called diagnostic sites
  inside them heterozygous (the original split gave six tracts and 92%; the gap rule differs).
- Scotland3: 35; 2 tracts of 12.6 and 11.6 Mb, 29 of 30 heterozygous. Kintyre is a documented hybrid swarm (P5).
- Russia1: 25 on 13 autosomes, median ALT fraction 0.56, no tract. 99 other called diagnostic sites lie within 1.5 Mb
  of them, and 95 are homozygous for the red allele; the other 4 are two pairs of its own heterozygotes (42 kb apart on
  OU343093.2, 1.3 Mb apart on OU343105.2). Its population neighbours have at most 3. Private sites (43), KING and PCA
  position are ordinary.

CzechiaWest and Scotland3 show convincing recent crossing (coherent multi-Mb tracts in which nearly every diagnostic
site is heterozygous, with balanced allele fractions): they keep `flag: hybrid between Cervus elaphus and Cervus
nippon`, stay withheld and projected. Russia1 shows only scattered signal, which fits old introgression or shared
variation with a donor that cannot be named (sika or another eastern Cervus lineage), not a recent cross: it gets
`introgression: …`, is fitted in the PCA and enters the default cohort. A thinned QC panel can miss short tracts, so
no absence of recent ancestry is claimed beyond what the panel shows. Fable, given the rule and the counts without my
answer: introgression note (about 75%), possible-hybrid flag about 20%, named flag about 5%; it suggested naming no
donor, which the note follows.

### POLICY 49: the Tierpark Berlin herd (DEC19)

P1 obtained "Hair samples of female individuals of this subspecies, as well as a tissue sample of a deceased male" from
Tierpark Berlin and counts them among "3 zoo individuals": a zoo herd of several animals. No source mentions a
birthplace or an import, and nothing suggests a recent wild import; the two sampled females are the most inbred
animals in the cohort (filtered F 0.73-0.75), as expected of a closed captive herd. `captive`, basis `paper`, note
`zoo animal`; the origin-unknown note is removed. Founders undocumented, so still no provenance. Fable: captive
(about 80%); alternative `captive (possible)` on the older wording, since the wild Barbary population is also
bottlenecked. No count changes (captive either way).

### POLICY 52: coordinates with an "unknown" locality (DEC21)

Each point was judged against the population code, the study's sampling and any site named in the row:

| sample | Table S1 point | check | call |
|---|---|---|---|
| HungaryNorth | 47.96, 19.63 | northern Hungarian hills; fits population HN (North) | used |
| Scotland5-7 | 56.55, -4.35 (shared) | central Scottish Highlands, inside the mainland range that population SC samples | used |
| RumaniaCE1 | 46.24, 23.09 | Romania, forested mountains; the ID "C.e. brasov spec" may name Brașov (about 200 km east) or only a specimen collection there, so no firm conflict | used, uncertainty in `location_notes` and `attention` |
| HungarySouth | 46.39, 20.17 | about 100 km east of Gemenc, which both the population code (HS, "South/ Gemenc" in P4) and the ID "GEM8_QG1" name | odd: left out; place stays Hungary: Gemenc |

De Jong et al. sometimes use approximate points (their Hungary1 point for the Bőszénfa stag, the Chambord point for two
Pyrenees deer), so a used point marks the collection area at best; that applies equally to rows with a named locality.

### POLICY 42: populations (DEC23)

P1 describes the structure: the largest distances are between the peripheral Spanish and Caspian deer, and "other
populations cluster intermediate, suggesting a longitudinal isolation-by-distance trend without pronounced genetic
discontinuities"; Ireland, Scandinavia, the Italian deer and the Caucasus and Turkey "stand out as genetically
distant"; British, Irish and Scandinavian deer were shielded from eastern gene flow by water. To test the boundaries in
our own data, `investigations/group_fst.py` computes Hudson F_ST and mean pairwise differences (dxy, on the QC SNPs only,
so relative) between geographic test groups on 12,802 sites (GQ >= 20, DP >= 8, minor allele count >= 2, 80% called;
Serbia1, Serbia2, Turkey4 and Thistle left out):

| comparison | F_ST |
|---|---|
| continental west - north-east, north-east - south-east | 0.026, 0.026 |
| continental west - south-east (end to end) | 0.050 |
| Iberia - continental groups | 0.090-0.115 (dxy raised: 14.6-14.9 against 13.1-13.7 within) |
| Greece (Parnitha) - continental groups | 0.134-0.175 (dxy to south-east 13.9, low; within-group diversity 7.5 against 13.1) |
| Iran - continental groups | 0.273-0.295 (dxy 14.3-14.9, as high as Iberia's) |
| Mainland Scotland - continental groups | 0.048-0.079; Rum - mainland Scotland 0.045, Rum - continental 0.041-0.048 |
| Norway - Sweden (one Skåne animal) | 0.353, yet their dxy (13.3) is the lowest either has with any group |

Calls:

- **Continental Europe (new, 46 animals):** France and the Low Countries to western Russia, south to Slovenia, Croatia,
  Hungary and Romania. One PCA arc and small F_ST steps along it match P1's gradient; the central European contact zone
  and isolation by distance are residual structure, stated in the evidence. It includes the farm-bred CerEla1.0 stag
  (P1's Hungary1; PCA among Pannonian deer) and CzechiaWest and Russia1 (membership ignores hybrid status and QC).
- **Greece (Parnitha) (new):** kept apart. It sits at the south-eastern end of the arc, but its F_ST to its continental
  neighbours is nearly three times the end-to-end continental value and its diversity is half theirs: an isolated,
  drift-dominated population with its own demographic history, which P1 analyses as its own population. This is not a
  sampling gap (the gap alone would not reduce diversity) nor family sampling (Greece1 is unrelated to the other two).
  Its absolute divergence from south-eastern deer is low, which the evidence states.
- **Caspian (Iran) (new):** P1's Caspian lineage (C. e. maral) is one of its two most divergent peripheral lineages,
  and our data agree on F_ST and dxy. Two animals cannot pull a PCA axis, which is why they sit inside the arc. P1 names
  no Iran population; its pooling them with "Caucasus" is inferred, as stated.
- **Anatolia (Turkey) (new):** Turkey4 alone, by P1's direct assignment to its distinct "Turkey" population; our
  genotypes for it are distorted (DEC9). P1 also groups Caucasus and Turkey as Caspian red deer, but its autosomal tree
  sets Anatolian deer apart, and our data cannot test it, so the two are not merged.
- **Kept:** Iberia, Mainland Scotland, Isle of Rum, Killarney, Scandinavia, Mesola, Sardinia, Barbary deer (zoo).
  Mainland Scotland's F_ST to the continent is modest, but the sea separates it and P1 and P4 place British deer apart.
  Rum is about as far from mainland Scotland as from the continent, consistent with restocking (P4), and stays its own
  island group rather than a branch of Scotland. Norway and Skåne are separately bottlenecked (F_ST 0.35) but share
  the most alleles with each other, so P1's Scandinavian unit is kept with that residual structure stated.
- **Unassigned:** Serbia1 (3,691 filtered calls; too sparse to place), Serbia2 (divergent, DEC12) and the two sika.

90 of 94 samples are assigned; of the 82 animals in the default cohort, all 82 have a population (33 of 81 before).

### Counts

94 sequenced; 89 pass QC; 86 passing wild; 83 candidates (was 82: Russia1 added); 82 selected (was 81). Report PCA:
86 fitted, 12,233 sites; projected CzechiaWest, Scotland3 and Sardinia1.

## Reassessment under POLICY 56 (v2-p56-5, 2026-12-23)

An update within the current review (REASSESS_POLICY_56.md). Before the change Serbia1 and Serbia2 failed by a rule
that counted pipeline reviewer calls. `draft.py --review-qc` gave one `reassess` row (SAMN44812729, Serbia2) and one
`refresh numerical` row (SAMN44812728, Serbia1), matching the worklist. Serbia1 was refreshed with
`draft.py --refresh-qc`: it still fails on depth (4.62x), and the mapping clause was dropped from its reason. Its
QC, notes and default membership are unchanged. Turkey4's failure (DEC9) was already a judgement and is preserved.
Every other row is unchanged.

### Serbia2: SAMN44812729 passes with notes (DEC25)

**Standing.** Serbia2 passes both numerical criteria (F_MISS 0.2582, mean depth 5.98x). REV1 failed it: "clusters
separately in PCA, high missingness, highest % of duplicates, lowest % of properly paired reads". REV2 flagged
"missingness > 0.2". The question here is whether its current genotypes are reliable. Its identity is a separate
matter, already covered by DEC12: `flag: genetically divergent`, which keeps it out of the default cohort.

**Read metrics** (qc_report.tsv, 94 samples):

| metric | Serbia2 | cohort range and median |
|---|---|---|
| mapped | 87.3% | 3rd lowest |
| properly paired | 70.2% | 2nd lowest; median 97.5% |
| duplicates | 28.1% | highest; median 15.5% |
| covered bases | 2.24 Gb | lowest; median 3.16 Gb |
| mean read-pair length | 287 bp | other runs in the project 297-300 bp |

Comparators: Serbia1 covers 2.92 Gb at 4.62x, and Turkey4 2.94 Gb at 8.36x.

**Separating divergence from effective depth** (`investigations/serbia2_depth_divergence.py`, run from the
project root; reads the QC VCF and writes nothing). Serbia2's genotype depth at its called sites is not low:
median FORMAT/DP 7 on the panel and 7.27 over the pipeline's called sites (`individuals.idepth`). Turkey4 has 7 and
7.24, the cohort median is 10, and Serbia1 has 3.

Stratifying its calls by genotype depth (DP 3-5, 6-8, 9-12 and 13 or more):

| site class | homozygous ALT | heterozygous | calls per bin |
|---|---|---|---|
| Serbia2-private | 1.000 in every bin | (none) | 12,846, 19,830, 16,375, 5,103 |
| shared with red deer | 0.217, 0.236, 0.261, 0.261 | 0.0069-0.0089, flat | |

In depth-matched red deer (Sweden3, PolandNorth1, Greece3, Hungary2), the heterozygote share rises from 0.05-0.08
to 0.10-0.15 as depth increases (dropout recovering). Serbia2's does not rise, so its lack of heterozygotes is not
dropout. Its homozygous-ALT pattern persists at depth 13 or more.

The pattern is the same on all 33 autosomes (filtered homozygous-ALT rate 0.75-0.80, `chromosome_stats.tsv`). The
private sites have an ordinary Ti/Tv of 2.06 over 56,494 sites.

An independent phylogenetic prediction holds. At 1,929 called sites where both sika are 1/1 and no red deer
carries ALT, Serbia2 carries the sika allele at 30.0% (574 of them 1/1); Serbia1 does so at 0.2%. Random error or
mismapping would not share alleles with a sister species. A real lineage outside the red deer does.

Missingness is site loss rather than thin coverage. Serbia2 is uncalled at 11,546 of the 42,263 sites (27.3%) that
are variable in other deer (the independent reviewer's count, which I rechecked; it matches F_MISS 0.258). Sika are also missing at
20.6% of Serbia2's missing sites, against 0.9% elsewhere. Serbia1 has lower depth but covers 0.7 Gb more.

The divergence therefore belongs to the sequenced genome. The missingness, the 70% proper pairs, the 87% mapping
and the narrow covered breadth are what a genome far more divergent than sika predicts when mapped to the red deer
assembly. Shallow effective depth does not explain them.

**P1's filtered depth.** de Jong et al. report 0.3x after filtering [P1:Table S2]. Their reads were mapped to a
wapiti genome and filtered for MAPQ 20, alignment score 100 and concordant pairs, with duplicates removed (P1
Methods). Our pipeline calls apply no alignment-score or concordant-pair filter, and their FORMAT/DP is about 7, so
P1's figure does not describe these calls. Instead, it shows that about 95% of the reads align poorly to a Cervus
genome. That corroborates the divergence. P1's text does not say whether it analysed Serbia2.

**Genotype reliability.** There is no sign of a second genome. Only 0.35% of its 17,756 homozygous-ALT calls at
DP 10 or more have any REF read, with a mean REF fraction of 0.0003. Clean red deer (Sweden3, Greece3) show the
same, while Turkey4 shows 2.6%. At its 4,976 homozygous-REF calls at DP 10 or more, 0.24% have ALT reads (ordinary
red deer 0.09-0.17%, Turkey4 0.45%).

The panel's near-absence of heterozygotes is partly ascertainment. A variant on one allele copy fails the panel's
AF of at least 0.01, so Serbia2's own heterozygotes cannot enter the panel. Filtered F 0.977, het_ratio 0.044 and
the 1.000 homozygous-ALT share at private sites are therefore by construction. The unfiltered pipeline F (0.632)
lies inside the cohort range.

For the same reason, allele-balance tests have little power. Of its 91-96 heterozygotes at DP 8 or more, 48% are
skewed: about 45 sites in some 40,000 calls. Per call, that is fewer skewed heterozygotes than ordinary red deer
show, and nothing like Turkey4's excess (DEC9). The damage screen cannot be read on so few heterozygotes. No
region drives anything.

**Decision: pass with notes.** The note says that the missingness and the poor pairing and coverage breadth
reflect reference mismatch from the divergence, not low depth, and that the calls show no second genome.

REV1's points resolve as follows:
- **PCA separation:** identity, kept as `flag: PCA outlier` and the divergent flag.
- **Missingness and proper pairs:** reference mismatch, now the DNA quality note.
- **Duplicates:** already reflected in the 5.98x depth that passes the rule.
- **Mapping:** reference mismatch, like the proper pairs.

Alternatives:
- **Pass with concern** (the nearest outcome). The case for it: heterozygote accuracy at about 7x cannot be
  verified on this panel, cross-species reference bias is likely (the shared-site homozygous-ALT share rises
  slightly with depth, 0.217 to 0.261), and the library is unusual (the shortest reads and most duplicates in the
  project). It was not chosen because no departure remains unexplained once ascertainment and divergence are
  allowed for. Use is already excluded by identity, so no further check would change it. SPEC 6.4 also says that a
  need to explain the mechanism alone does not justify the middle category.
- **Fail by judgement** is not supported. The divergence explains every anomaly, and no genotype-level distortion
  is demonstrated.

One check was not run: the allele balance of Serbia2's roughly 3.1 million heterozygotes in the unfiltered pipeline
callset. That would directly test heterozygote accuracy and contamination from a third source. The QC VCF cannot
supply it, and it would need a GenomeArk download (SPEC 3.1). It was not sought because the sample is withheld by
its divergence whatever the result. The panel tests above (other-allele reads at about 22,700 homozygous calls)
already argue against a material second genome.

**Downstream.** The kinship panel and pair statistics are unchanged. Croatia1 / Serbia2 changes from `not needed`
to `keep both`, with relationship `unrelated or distant` as before. Serbia1 / Serbia2 stays `not needed` because
Serbia1 fails.

In `unrelated.tsv` Serbia2 is now blocked as `haploid-like`, a prompt evaluated before the ancestry flags. The
divergent flag would exclude it anyway (proposals.md item 8). No duplicate, population, selection or provenance
call changes. Serbia2 stays without a population.

The report PCA now projects Serbia2 (9,262 calls). The fit is unchanged: 86 samples, 12,233 sites, the same axes.
Serbia2 projects near the centre because its private variation is absent from the fitted sites. Its position does
not mean it resembles central European deer.

**Independent check.** Fable read the standard first and then the evidence, without my answer. It returned pass
with notes, about 70%, with pass with concern as the alternative. It recomputed the ascertainment point (58,477
private homozygous-ALT sites and one private heterozygote in the full QC VCF), the 27% missingness at sites
variable in other deer, and the sika co-missingness. It corrected two points of my packet: panel missingness
understates site loss, and filtered F needs the ascertainment caveat. Both are adopted above. It also proposed the
unfiltered allele-balance check, recorded above as not run. There was no disagreement on the outcome.

**POLICY 53 re-derive.** `derive.py` was run on the current code. Apart from the two POLICY 56 rows, it changed
nothing in `sample_qc.tsv` or `unrelated.tsv`: no QC or DNA quality label, membership or count. Validation now
gives 0 errors.

### Counts

94 sequenced; 90 pass QC (was 89: Serbia2); 87 passing wild (was 86); 83 candidates and 82 selected (unchanged). DEC26 restates the default-cohort decision (DEC22) with these counts and Serbia2's exclusion.
Report PCA: 86 fitted, 12,233 sites; projected CzechiaWest, Scotland3, Sardinia1 and Serbia2.

## Sign-off

- Date 2026-12-20; reviewer v2-a5; baseline commit 7a0d082.
- Sources checked: P1 (main text and Supplementary Tables S1-S2), P2, P3 (PDF supplied by Tim), P4 (HAL copy), P5, P6;
  ENA run reports D1-D3; BioProject records D4; NCBI sequence report D5; congen-metadata inputs, reviews.json, GenomeArk
  QC VCF and PCA. Gaps: P4's Supporting Information (sample tables) not obtained; PMC12409278 not read; no source on sika
  in western Bohemia.
- Independent check: Fable on all consequential calls (above). Outstanding: none required; a human may wish to confirm
  the hybrid flags (CzechiaWest, Scotland3, Russia1) and the Turkey4 failure.
- Counts: 94 sequenced; 89 pass QC; 86 passing wild; 83 candidates; 78 selected.
- Open decisions: none.
- Validation: `python3 src/validate.py cervus-elaphus` gives 0 errors and 0 warnings. Material warnings: none.
- Report: `report.html` and `papers.md` regenerated and inspected (usable-count cascade 94 > 92 > 89 > 86 > 83 > 78,
  collections by source paper, 15 decisions, QC failures and flags, figure captions checked against the plotted data).
- Coordinator, 2026-12-20 (after release): re-derived under POLICY 38 (the genome individual is never in the default
  unrelated set). Thistle (SAMEA7523615) is withheld; nothing else changed. Counts now: 94 sequenced; 89 pass QC;
  86 passing wild; 82 candidates; 77 selected. Validation 0 errors, 0 warnings; report rebuilt.
- Coordinator, 2026-12-21 (after release): re-derived under POLICY 41 and 43, mechanical part only. 5 legacy `prefer separate` pair row(s) now read `record`: weaker ties no longer cost samples. Candidates 82; selected 77 → 81 (now in: GermanyNE3 (SAMN44812654), Greece3 (SAMN44812660), Italy1 (SAMN44812673), NorwayCE3 (SAMN44812693)). The judgement parts of POLICY 39 and 41–49 are pending (`python3 src/reassess.py`).
- Reassessed: POLICY 39, 41, 42, 43, 45, 48, 49, 52, 55 (judgement), 2026-12-21, v2-r2: kinship rerun, Serbia2 holds 97% of private sites and a run without them leaves KING and every ranking unchanged while lowering absolute filtered F by 0.08-0.24, no call changes (POLICY 45, DEC16); no change for POLICY 55 (no pools) or 43 (no passing animal at filtered F >= 0.90); no change for POLICY 39: Thistle stays pass with an ordinary note (per Tim, DEC24, superseding DEC20); Sardinia1-Sardinia2 stays the only first-degree pair, the four weaker within-site ties and the zoo herd tie are recorded, no extended family (POLICY 41, DEC17); CzechiaWest and Scotland3 keep the hybrid flag, Russia1 possible-hybrid flag → `introgression:` note and enters the cohort (POLICY 48, DEC18); Tierpark Berlin Barbary deer captive (possible) → captive (POLICY 49, DEC19); Table S1 points restored for HungaryNorth, RumaniaCE1 and Scotland5-7, HungarySouth's left out as about 100 km from Gemenc (POLICY 52, DEC21); populations Continental Europe, Greece (Parnitha), Caspian (Iran) and Anatolia added, 90 of 94 samples and all 82 selected assigned (POLICY 42, DEC23); Fable independent on Russia1 and the Barbary deer, agreeing (75-80%); validation 0 errors, 0 warnings; report rebuilt (PCA 86 fitted); counts candidates 82 → 83, selected 81 → 82 (94 sequenced, 89 pass QC, 86 passing wild unchanged).
- Reassessed: POLICY 56 (judgement), 2026-12-23, v2-p56-5: Serbia2 (SAMN44812729) fail (reviewer-dependent rule) → pass with notes (DEC25): its divergence is genomic, not depth (genotype depth 7, homozygous-ALT and heterozygote shares flat across depth and all autosomes, sika allele at 30% of sika-diagnostic sites), missingness and poor pairing are reference mismatch, no second genome; P1's 0.3x reflects alignment-score and concordant-pair filters against wapiti, not these calls; flags (DEC12) stand and keep it out of the default cohort; Croatia1/Serbia2 pair keep both; Serbia1 (SAMN44812728) refreshed mechanically, still fails by depth; POLICY 53 re-derive changed nothing else; DEC26 supersedes DEC22 (default cohort restated, still 82 of 83); Fable independent, pass with notes (about 70%), agreeing; validation 0 errors, 0 warnings; counts pass QC 89 → 90, passing wild 86 → 87, candidates 83 and selected 82 unchanged.
