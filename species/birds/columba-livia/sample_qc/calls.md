# Judgement calls: Columba livia (rock pigeon)

Fresh review under SPEC 0.2 by v2-b6, 2026-12-21. Decision IDs refer to `decisions.tsv`. Source keys refer to
`sources.tsv`. Passages and sample matches are in `papers_notes.md`.

## Summary

- 227 BioSamples sequenced. 220 pass QC, 7 fail:
  - five redundant libraries of one bird;
  - one other species;
  - one DNA-quality failure by judgement.
- Of the 220 passing samples:
  - 217 are domestic breeds (bred line);
  - 3 are free-living feral pigeons (wild): SAMN01057539 (Salt Lake City), SAMN01057572 (Lake Anna, Virginia) and
    SAMN28200689 (South Korea).
- The three ferals are unrelated to each other and form the whole default subset (DEC14).
- The rock pigeon data here are overwhelmingly fancy-breed and racing-pigeon resequencing. No bird from a wild
  rock-dove population was sequenced.

## Sources and attribution

- Every BioProject except the two VGP trio-parent projects has a data statement naming its accession, SRA study or
  submission (`data_availability`).
- Two projects have two claimants from the same group:
  - PRJNA680754: P5 and P6 both describe the same 54 birds as new. P5 is the source because the BioProject title
    and description are about craniofacial variation, P5's subject; P6 is recorded as co-claimant (DEC10).
  - PRJNA837397: P13 and P14 both list SRR19175028 as their own data. P13 is the source because the BioProject
    description repeats P13's title (DEC11).
- PRJNA532675: P12 is a later data note on the P11 data set, used to confirm the KIZ sample naming.
- PRJNA1145953 and PRJNA1145944 (VGP trio parents): no paper found, and no pre-publication statement, so `none found`.
- P2, the Science 2013 supplement, could not be obtained (HTTP 503/403). Its absence leaves the source of each 2013
  breed bird and the feral collection details unread. No decision depends on it: breed and feral place come from the
  BioSample breed fields.
- Per-sample volume checks (POLICY 9):
  - P9 S1 Table raw Gb matches the sheet bases for all 81 Chinese racing pigeons (to 0.005 Gb).
  - P11 supplementary table S1 read counts agree with the four KIZ runs within 2%.
  - P14 Table 1 (35.5 Gb) matches SRR19175028 (35.51 Gbp).
  - P8 (96 Gb) matches SRR25956418 (96.04 Gbp).

## Sample type

- **Domestic breeds, bred line (DEC9).**
  - Every bird with a breed field naming a domestic or racing breed is `bred line`, with `type_basis = record`.
  - The source papers confirm domestic origin: pigeon shows, breeders' homes and the Shapiro lab loft in Utah (P3,
    P4, P5, P6, P7); a Chinese racing club whose birds came from "hundreds of breeders" (P9); European breeders (P10);
    breeders in Iran (P11, P12).
  - No plausible wild origin exists for a named breed.
  - Sampling places (Utah, Davis, Panjin, the P9 "Geographic location") are kept in `location_notes`; provenance
    fields stay empty because a domestic breed has no wild founding population.
- **Reference-genome libraries.** The six reference-genome libraries (SAMN00993249-254) have no breed field. P1 and the
  submission link make them the male Danish tumbler (`type_basis = paper`).
- **Roller x Homer F2.** SAMN08286836 is a laboratory F2 of two domestic breeds. It is `bred line` with
  `flag: F2 of a deliberate cross (Parlor Roller x Racing Homer)` (SPEC 6.1.2 rule 1).
- **P1 ferals (DEC8).**
  - SAMN01057539 and SAMN01057572 have breed "Feral (Salt Lake City, Utah, USA)" and "Feral (Lake Anna, Virginia,
    USA)".
  - P1 resequenced "two feral pigeons" and defines feral populations as free-living descendants of escaped domestics.
  - Feral populations are `wild` with a `feral population (<place>)` note (SPEC 6.1).
  - A recent escapee is a hypothetical alternative only: neither bird has a relative among the 217 domestic birds,
    and both are the most heterozygous birds of their batch (filtered F -0.014 and -0.015).
  - Type basis `record`; location from the breed field (`record`).
- **Korean feral pigeon SAMN28200689 (DEC7).**
  - P13 calls it "1 wild sample of C. livia var. domestica" collected "from natural habitats in South Korea".
  - P14 calls it a "Feral pigeon", captured where feral birds had "infiltrated the habitat of hill pigeons".
  - P14 adds that captured birds were later "used for captive propagation or released". The sequenced bird was
    captured free-living, so it is `wild` (`paper`) with `feral population (South Korea)`.
  - Locality (DEC12): P13 Table 1 says Goyang, Gyeonggi-do; P14 places its feral birds in hill-pigeon habitat (its
    hill pigeons came from Gurye-gun and Goheung-gun, Jeollanam-do). The accounts conflict, so only South Korea is
    recorded and both are given in `location_notes`.
- **VGP trio parents.** Racing homers (bred line).

## Species identity

**SAMN01057534 (DEC2).**
- Direct identification, POLICY 27. The BioSample title is "Columba rupestris". The description gives a Burke Museum
  voucher (UWBM#59803), common name Eastern Rock Pigeon, and a Mongolian collecting locality.
- P1 used C. rupestris as the tree's outgroup and thanks the Burke Museum for "the C. rupestris tissue sample (UWBM
  59803)".
- The submitted organism, "Columba livia", is the project organism. It is recorded as the discrepancy in
  `other_evidence`.
- Genetics separate it from the observed C. livia range:
  - Its pipeline KING with every other sample is -4.566 to -2.523, while every C. livia bird has at least one partner
    above -0.13. This includes the two most inbred English Short Faced Tumblers, whose row medians are -3.2 and -2.7.
  - It is homozygous for alleles rare in all other samples at 13.3 per 1,000 confident homozygous calls, against a
    C. livia median of 1.2 and maximum of 7.0 (`investigations/rare_homozygotes.py`). The QC VCF's AF >= 0.01 filter
    removes sites private to it, so this understates the divergence.
- The archived pipeline PCA does not separate it on PC1-4. That is uninformative for one bird on breed-dominated axes.
- Outcome: excluded from the kinship cohort, fails QC as `other species: Columba rupestris`. Typed `wild` by origin
  (wild-collected voucher), location from the voucher record.

**All other samples.** Recorded and published as C. livia. None has a KING row beyond the breed structure of the
cohort, so `other_problem = none`. Highly inbred breeds give strongly negative KING with everyone; their maxima are
ordinary.

## Hybrid check (POLICY 48), SAMN28200689

- **Motivation.** P14 says Korean feral pigeons were captured where they "had infiltrated the habitat of hill pigeons
  and caused hybridization". An independently identified comparison specimen, C. rupestris SAMN01057534, happens to be
  in the QC VCF.
- **Prediction.** A recent hybrid or early backcross would carry the rupestris allele at most marker sites: about
  100% for an F1 and about 50% for a first backcross.
- **Test** (`investigations/rupestris_alleles.py`). 987 primary-autosome sites where the rupestris specimen is
  confidently homozygous for an allele at < 5% among C. livia comparison birds.
- **Result.**
  - The Korean bird carries it at 94 of 986 called markers (0.095).
  - The C. livia median is 0.033, 95th percentile 0.096 and maximum 0.142 (a domestic Starling, SAMN01057555). It
    ranks 13th of 226.
  - Carriage is spread across chromosomes in proportion to marker counts (chr1 16/173, chr2 17/171, chr3 7/97).
  - The US ferals are at 0.063 and 0.077.
- **Call.** No hybrid flag. No `introgression:` note either, because nothing beyond the C. livia range was seen.
- **Limits.**
  - One rupestris specimen, from eastern Mongolia.
  - Thinned QC sites, with rupestris-private sites absent.
  - The focal bird's high depth (24.9x) slightly favours carriage calls.
  - Later backcrosses and within-chromosome clustering were not tested.
  - This does not show that introgression is absent.

## DNA quality

**Screen.**
- All 226 cohort members were compared with the species and with their study/sequencing group
  (`kinship/comparison_groups.tsv`, `kinship/qc_comparisons.tsv`), on these measures:
  - filtered F and het_ratio;
  - allele balance: ab_shift, ab_mid_def, the low and high tails, shared_ab_out;
  - other-allele reads at homozygous calls: c_hom, vis_homref, hom_mixed;
  - median KING and IBS0;
  - substitution spectrum.
- No individual shows a damage pattern. Transition fraction among skewed heterozygotes is 0.655-0.722 (median
  0.691). Ti/Tv of skewed heterozygotes is 1.89-2.60. C>T private counts are 0-1. tv_delta_het_rate is -0.011 to
  0.004. Samples are modern blood, muscle and feather.
- Pipeline F prompts: two English Short Faced Tumblers have F > 0.70 (SAMN10715662 0.76, SAMN16912489 0.72) at 15x.
  - Their filtered F (0.81, 0.78) persists at adequate depth.
  - Heterozygosity is low on every chromosome.
  - They are ordinary inbred show birds, with no DNA-quality signal (allele-balance and homozygote measures near the
    species median). Pass, no note.

**SAMN17005618 (COLI0836): fail by judgement (DEC4).**
- **Observation, against its 81-bird group (one racing club, one sequencing provider).**
  - Filtered heterozygotes on jointly called sites are 54% above peers: het_ratio 1.538 (group 1.000, scaled MAD
    0.019). Filtered F is -0.363 (group 0.085).
  - Allele balance is distorted in both tails: ab_shift 0.138 (group 0.0066); low and high tails 0.151 and 0.074
    (group 0.013 and 0.008); ab_mid_def 0.43.
  - Other-allele reads at homozygous calls rise with cohort allele frequency: c_hom 0.0130 (group 0.0009).
  - Filtered KING is raised with almost every partner: median -0.107 (group -0.201). It is the top-KING partner of
    178 samples, including both US ferals.
  - Its run holds 28.2 Gbp against 13.4-22.2 Gbp for the other 80.
- **Breadth.** The skewed-heterozygote share exceeds every one of 79 group peers on 29 of 29 primary chromosomes
  (ratio to the peer median 1.47-2.07; `investigations/ab_breadth.py`). One region does not explain it.
- **Alternatives.**
  - Depth: it is the deepest bird in its group.
  - Outbreeding or admixture would raise heterozygosity but not skew allele balance or put other-allele reads into
    homozygous calls.
  - Damage: there is no transition excess.
  - Library protocol: the same as its 80 peers.
- **Call.** Ordinary use of these genotypes would be unreliable. Published wording: "widespread allele-balance
  distortion with excess heterozygosity".
- **Cause.** The pattern fits mixed DNA: raised KING with everyone, allele-frequency-dependent other-allele reads,
  and double yield. Read-level or mitochondrial checks were not done, so the published reason does not name a cause.
- **Reviewers.** REV1 flagged "High genotype missingness". REV2 accepted the tool flag het_f<-0.1. Neither reached
  the rule bar.

**SAMN12697399 (s46_KIZ-HOP16) and SAMN12697536 (s54_KIZ-SHT4): pass with concern (DEC5).**
- **Observation.** The same signature as COLI0836 at roughly 40% of its size.
  - ab_shift 0.057 and 0.051; species median 0.0043, scaled MAD 0.0029.
  - Allele-balance tails 0.070/0.071 and 0.070/0.083; species 0.009/0.007.
  - c_hom 0.0055 and 0.0056; species 0.0008.
- **Breadth.** Above every one of 92 depth-matched (8.5-11.5x) peers on 18 and 20 of 29 chromosomes; per-chromosome
  ratio 1.10-1.56.
- **Filtered calls.** The effect reaches filtered calls only partly:
  - HOP16: het_ratio 1.135 and filtered F 0.023, the lowest of its batch.
  - SHT4: het_ratio 1.010, with filtered F at the batch median.
- **Comparison group.** The iran_kiz group (n=4, at least two affected) is not a usable baseline.
- **Batch-mates.** SHT1 (SAMN12697424) is mildly raised: ab_high_tail 0.024 and ab_shift 0.013. It gets a
  `DNA quality note`. SHT2 is ordinary. HOP16's highest-KING partner is COLI0836 (0.093); two contaminated-looking
  samples share false heterozygotes.
- **Why not fail.** The genotypes are not clearly unusable: median KING is ordinary within the batch, and the
  standard filters remove much of the excess.
- **Why not pass.** The distortion is broad and consequential.
- **Next check.** A read-level contamination estimate against depth-matched controls.
- Neither call changes the default subset: both are bred line.

**Other mild departures, pass.**
- COLI1808 (SAMN17005675): low tail 0.027 vs group 0.013. Its median genotype depth is only 7x, so the tails
  measured at DP >= 15 come from its deepest, least typical sites. It is above all peers on only 3 of 28 chromosomes.
- COLI1331 (SAMN17005639): ab_mid_def 0.099.
- COLI1866 (SAMN17005684): ab_shift 0.017.
- These are small, unsupported by the homozygote measures, and leave no material concern.

**Independent review (Fable).** Given the evidence and rules, without my calls:
- A1, COLI0836: fail by judgement, high confidence. It suggested the descriptive wording over "mixed DNA".
- HOP16 and SHT4: pass with concern. Medium confidence for HOP16; low-to-medium for SHT4, where it called a pass with
  a DNA quality note defensible and leaned to concern because of the batch-mate and filtered call rate 0.69.
- No disagreement with the outcomes. Its wording suggestion was adopted.

## Duplicates (SAMN00993249, SAMN00993250, SAMN00993251, SAMN00993252, SAMN00993253, SAMN00993254)

- **Question.** Are the six BGI_PI BioSamples one animal?
- **Records.**
  - All six runs lie in submission SRA052637. P1 gives SRA052637 as the raw reads of its reference genome,
    "sequenced from a male Danish tumbler".
  - Library names come in three pairs (PIGikpDAWD-BAAPE, -IAAPE, -MAAPE; insert sizes 163, 475/481, 740/755): short
    insert libraries of one sequencing project.
  - The BioSamples carry no conflicting field (all "Generic sample from Columba livia").
- **Genetics.** All 15 pairs have filtered KING 0.4955-0.4985 with 0-1 opposite homozygotes in 17,000-37,000 joint
  sites and 0.2-0.6% discordance, stable at DP >= 6, >= 10 and transversions only. The next-highest pair in the
  species is 0.24.
- **Alternatives.** Relatives would give KING about 0.25 and many opposite homozygotes. Six-way identity with matching
  F (0.50-0.53) leaves no alternative.
- **Call.** Same genome, high confidence, records `match` (one documented bird). SAMN00993251 is kept as the highest
  depth (10.16x). The other five fail as duplicates of SAMN00993251 (DEC3).
- **No genome sample note.** The bird is not the mapped assembly's animal (bColLiv1).
- **Other Danish tumbler.** 11263X1_DAT_F (SAMN11518949) is a female and genetically unrelated to these libraries
  (KING far below any lead).
- **Fable.** Agreed: same animal, records match, keep SAMN00993251, high confidence. It noted `compatible` as the
  fallback if the submission-to-animal link were judged undocumented.

## Kinship calibration (DEC1)

**Panel.**
- Primary panel: autosomes 1-39 of GCA_036013475.2 (D3).
- Z (CM070378.1) and W (CM070389.2) are kept out of the primary panel.
- The Z label checks out by dosage: recorded females have median Z relative depth 0.50 with Z heterozygosity 0.007;
  males have 1.00 and 0.129.
- Recorded-sex conflicts (labels unchanged, no QC effect):
  - SAMN10715662 is recorded male but shows the female pattern (Z depth 0.5, Z heterozygosity 0.009).
  - Six recorded females show the male pattern: SAMN10715669, SAMN10715670, SAMN35842929, SAMN35842935,
    SAMN35842937, SAMN35842938.
- The whole panel agrees with the primary on every key pair and sample measure. The largest pair changes are among
  the strongly negative KING values of inbred birds.

**Distribution.** See `kinship/kinship.html`.
- Between-breed pairs are strongly negative (median -0.51) because of breed structure and inbreeding.
- Pairs within the large Chinese racing sample reach at most 0.026, with k0 >= 0.83.
- There are three recognisable classes:
  - same genome: the six reference libraries, about 0.50, IBS0 0;
  - first degree: SAMN16912478 with SAMN16912479 (0.239) and with SAMN16912480 (0.242), IBS0 <= 0.0003, stable at
    DP >= 6, >= 10 and transversions only;
  - everything else: at most 0.082.

**Racing-homer trio (DEC6).**
- SAMN16912479 (female, DS1710) and SAMN16912480 (male, DS1711) are unrelated to each other (KING -0.007, IBS0
  0.040).
- SAMN16912478 (DS1707) is therefore most simply their offspring.
- REV1 called two of them "first degree relatives from same project".
- All bred line: `close relative` / `separate`, no effect on the default subset.

**Budapest Tumblers.** SAMN16912476 with SAMN16912486, KING 0.082, k0 0.62. Second degree or weaker, or close
breed-level kinship. Recorded as `more distant relative` (`record`), low confidence.

**Row shifts.**
- SAMN17005618 has a whole-row shift caused by its excess heterozygosity (see DNA quality). Its 178 leads are
  recorded as `unrelated or distant`, low confidence, `not needed`.
- SAMN12697399 and SAMN12697536 are mildly shifted.
- No other row shifts.

**Remaining leads.** All other draft leads are background (KING <= 0.046). No sample lacks scorable partners (225
each).

**Ferals.** The three are unrelated to each other:
- SAMN01057539 with SAMN01057572: KING 0.006, IBS0 0.042;
- each with SAMN28200689: about -0.09.

## Genome individual (DEC13)

- The mapped assembly is bColLiv1 (SAMN38891892), not on the sheet.
- SAMN43039852 (bColLiv2) and SAMN43039853 (bColLiv3) are its parents and carry `genome sample (trio parent)`.
- The PRJNA1145953 description calls bColLiv2 "father", against both BioSample titles, the BioSample sexes and the
  sister project.
- The genotypes settle it. The assembly is the paternal haplotype (bColLiv1.pat.W), so the true father cannot be
  homozygous-ALT against it. bColLiv3 has filtered_hom_alt_rate 0.0001 (species median 0.139); bColLiv2 has 0.102.
- So bColLiv3 is the father and bColLiv2 the mother.
- The Homer SAMN36892106 is the sire of a different assembly's F1 hybrid (P8), not of bColLiv1; it gets no note.

## Default subset (DEC14)

- Candidates: the three wild passing birds, SAMN01057539, SAMN01057572 and SAMN28200689. All have ordinary DNA
  quality and 225 scorable partners, none is haploid-like, and they have no links between them.
- All three are selected; no selection changes.
- Population coverage is three single feral birds from separate feral populations on two continents.
- All three descend from domestic pigeons (P1, P13). They are not samples of a native wild rock-dove population.
  Users wanting wild C. livia will find none here.

## Populations (DEC15)

- One broad population, "domestic and feral rock pigeon", for all 226 C. livia birds.
- P1 found the ADMIXTURE best fit at K=1. Ferals group with homers (P1) and originate from domestic stock (P13).
- In the report PCA (217 fitted birds, 54,262 sites), PC1 (4.5%) separates racing homers of every study from most
  fancy breeds, with the ferals between. Later PCs spread fancy breeds.
- Breed structure is strong (inbreeding to F 0.81, negative between-breed KING), so analysts should stratify by breed
  or breed group.
- The racing-homer cluster was not made a separate population. It is a breed defined by human selection; the ferals
  sit between it and the fancy breeds; and splitting would leave many single-breed groups.
- C. rupestris is unassigned.

## Sign-off

- **Date and reviewer.** 2026-12-21, v2-b6. Fresh review under SPEC 0.2, baseline commit d429668 (POLICY rulings up
  to 55).
- **Sources checked.**
  - P1, P3-P16; P9 and P4 S1 tables, P6 and P11 supplements.
  - ENA run reports (D1), BioProject XML (D2), assembly sequence report (D3), VGP experiment XML (D4).
- **Gaps.**
  - P2 (Science 2013 supplement) not obtained.
  - P10 table S1 and P7 per-sample names not in archive. Not needed for any call.
- **Independent check.** Fable reviewed the DNA quality calls, duplicates, species identity and feral types and
  agreed with all outcomes. No outstanding review need.
- **Counts.** Sequenced 227; QC pass 220; passing wild 3; candidates 3; selected 3.
- **Open decisions.** None.
- **Validation.** `validate.py`: 0 errors, 0 warnings.
- **Report.** `report.html` and `papers.md` regenerated and inspected: funnel 227 -> 226 -> 220 -> 3 -> 3 -> 3, collections table, 15 decisions (none open), QC failures and flags, PCA, heterozygosity, relatedness and QC figures, populations.
