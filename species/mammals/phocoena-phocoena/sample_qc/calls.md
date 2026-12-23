# Judgement calls: harbour porpoise (Phocoena phocoena)

Fresh review under SPEC 0.2 by v2-b29, 2026-12-21. Decision IDs refer to `decisions.tsv`; source keys to `sources.tsv`.

The sheet has 70 samples: 63 from Celemín et al. 2023 (P1, PRJNA997110), five libraries of one stranded porpoise from Cagan et al. 2022 (P2, PRJEB32375), the Zoonomia DISCOVAR genome BS71 (P3, PRJNA399454) and the DNA Zoo specimen Sample2486 (PRJNA512907, no paper). All are individual WGS of the focal species; none is the mapped reference animal (mPhoPho1, a Scottish stranding, P4).

## Sources and BioProject links

### PRJEB32375: link by sample match (DEC2)

Question: did P2 generate the five PRJEB32375 libraries? P2's data statement points to EGA (EGAD00001008032), not to this ENA project, so `data_availability` cannot be used. For the match: the BioSample titles PORPD0001d_lo0004, lo0005 and lo0007 are exactly the crypt and matched-normal names P2 lists for individual PORPD0001 in Supplementary Table 2; the project title and description are the Sanger "Cross species somatic mutation rate project" aims that P2 reports; the submitter is the Wellcome Sanger Institute; the runs (HiSeq X Ten, 2 x 151) were released in 2020, before P2 (2022). Against: lo0001 and lo0002 are not in P2's tables. They share the PORPD0001d prefix and the DN531410W library plate, so they are libraries of the same animal that P2 did not analyse (probably crypts that failed P2's monoclonality filter). P2's median depths (52 and 63) exceed the pipeline depths because ENA holds third runs of lo0005 and lo0007 that the sheet omits and because P2 counts differently. Call: P2 is the source, `sample_match`, high confidence for lo0004/5/7 and moderate for lo0001/2.

### PRJNA399454: link by sample match (DEC3)

P3's data statement refers to Supplementary Table 1, which lists BioSample SAMN07678060 (the sheet sample), the MVZ provider, Broad sequencing and assembly GCA_004363495.1; P3 describes one lane of 2 x 250 bp PCR-free sequencing per DISCOVAR genome, which matches the run's design text. The statement names the BioSample, not the BioProject, so I record `sample_match` rather than `data_availability`. High confidence that P3 is the source.

## Sample type

PRJNA997110: P1 states all animals were bycaught or stranded carcasses; each sheet sample is matched to its P1 row by name and exact read count. `wild`, paper.

PORPD0001 (five libraries): P2 gives the source as the Cetacean Strandings Investigation Programme and sampled colon at necropsy; a strandings-programme necropsy is a stranded wild animal, and no captive harbour porpoise alternative is suggested anywhere. `wild`, paper. No place: the programme name gives no locality.

BS71 (SAMN07678060): P3's Source Data Fig. 2 gives its birth population as "wild". `wild`, paper.

### SAMN14122076 (Sample2486): wild (possible) (DEC12)

Evidence for wild: the specimen came from the NIST National Marine Mammal Tissue Bank and the work was done under a Marine Mammal Health and Stranding Response Program permit (D6), and P1 calls the animal a Pacific harbour porpoise, P. p. vomerina. Against an unqualified type: a tissue bank is a provider (POLICY 54), and no source says how this individual was obtained (stranding, bycatch, or a rehabilitated or held animal). Call: `wild (possible)`, judgement; the preference for wild is strong but rests on context. Its eligibility is the same either way.

## Data type: SAMN14122076 is shotgun WGS (DEC13)

The ENA experiment SRX7735922 has the design text "Rao, Huntley et al., 2014", which is the Hi-C method paper. But DNA Zoo lists two libraries from this animal, the PCR-free shotgun library DNA610 and the Hi-C library HIC11582, and the sheet run is DNA610. A Hi-C library mapped as ordinary pairs would show many improper pairs; this run has 97.97% properly paired reads and 3.6% duplicates, like other shotgun libraries. Call: `WGS`, high confidence; the design text is noted in `attention`.

## Provenance

### P1 and P5 coordinates (DEC14)

P5 (the same group, 2026) republishes coordinates for 51 of these animals. For twelve sheet animals the two differ by 2-19 km (listed in `decisions.tsv` DEC14 and each sample's `location_notes`). Both are author accounts of the same bycatch or stranding; neither says it corrects the other. I keep P1, the paper that generated the data, because it gives finer values in several cases (P5 places four Kiel Bight animals at exactly 10.2 E where P1 has 9.92-10.039 E). Positions are approximate in both: many are rounded to 0.1 degree. The choice does not move any animal between regions.

### SAMN36664777 (C1990-03105): P5 coordinates by judgement (DEC15)

P1 gives 56.5 N, 14.0 E with region BES and death "Bycatch"; that point is inland in southern Sweden (between Osby and Älmhult), about 50 km from the sea. P5 gives 55.9 N, 14.4 E, in Hanö Bay, labelled BES-PBS. Only the P5 point can be the position of a bycaught porpoise, and it fits both papers' regions. I use the P5 point, `location_basis` judgement, and name it "Sweden (Hanö Bay)". If P5's point were also wrong the animal would still be from the Hanö Bay area of the southern Swedish coast.

### Iberian samples SAMN36664785 (No-2) and SAMN36664786 (No-5) (DEC16)

P1 says one of its two Iberian animals stands apart on PC1 with the Black Sea animals and may belong to the proposed Iberian subspecies. In these data that animal is No-2 (SAMN36664785): filtered KING about -0.45 with No-5 and about -0.5 with every Atlantic animal, filtered F 0.42, and on the report PCA slightly towards the Black Sea on axis 1 and beyond the Atlantic end of axis 3; No-5 sits among the Atlantic animals. The record `ecotype` field, which elsewhere holds the authors' genetic assignment, says "Atlantic" for No-2 and "Iberia" for No-5. Could the runs be swapped? The P1 raw-read counts tie each run to its own row (No-2 256,844,150 = 2 x 128,422,075 spots; No-5 313,099,214 = 2 x 156,549,607), so the data under each BioSample are those P1 analysed under that name. Most likely the ecotype labels were swapped at submission; the alternative, a mislabelled sample in P1 itself, cannot be tested. Both animals were bycaught off Galicia about 6 km apart, so provenance is unaffected. Call: keep IDs and labels, assign populations by genotype, record the conflict in both samples' `attention`. Moderate confidence.

### SAMN36664783 (NHV1-2019-29-11): sex conflict (DEC17)

Recorded male (P1 marks it as SATC-inferred, "M*"), but X relative depth 0.75 and X heterozygote rate 0.102 (balanced, mean ALT fraction 0.50) look female; recorded males show 0.044-0.058. A sex-associated anomaly alone cannot change a label (POLICY 44); its other diagnostics are ordinary, so this is noted in `attention` only.

## Kinship calibration (DEC5)

Panel: 21 autosomes of GCA_963924675.1 (primary), X (OZ004762.1) separate, MT organellar (P4, D10). 92,214 QC SNPs; site filters remove 1.2%; GATK hard filters alone remove none. Primary and whole panels agree (median |change| in filtered KING 0.003; the reviewed pairs below change by at most 0.003, except the Pacific pair, -0.031 to -0.053 because one is male and the whole panel includes X).

Patterns in `kinship/kinship.html` and `pairs_stats.tsv`:
- Unrelated Atlantic and Baltic pairs: filtered KING -0.05 to +0.01, IBS0 0.020-0.025, k0 about 0.95-1.1. Atlantic, Belt Sea and Proper Baltic animals are barely distinguishable by these statistics.
- Same genome: only the ten pairs among the five PORPD0001 libraries (KING 0.4988-0.4993, IBS0 0, 0-2 opposite homozygotes among about 87,000-89,000 sites).
- First degree: one pair, A2020-05733 / B41-14 (KING 0.232, IBS0 0.0008, k0 0.04). Nothing lies between it and the same-genome cluster, and the next pair is at 0.11.
- Second or weaker: A1984-05087 / A1993-05175 (0.11), A1993-05175 / Pol-72 (0.054), 20565 / B34-13 (0.056), 5092 / C2004-5009 (0.034).
- Whole-row shifts: the five Black Sea animals (median KING -0.87 to -1.01), the two Pacific-like samples (-0.54, -0.59) and No-2 (-0.48) are set apart from everyone by population divergence; inbred Pol-58 (filtered F 0.28, median -0.29) and Pol-72 (0.21, -0.20) have depressed rows because KING-robust penalises their deficit of heterozygotes. Their heterozygosity is patchy across chromosomes (Pol-58 0.067-0.145 by chromosome), which fits runs of homozygosity, not quality or divergence. No other sample's row is shifted.
- Within the Black Sea group pairs sit at KING -0.02 to -0.10 with IBS0 0.014-0.017 (their own low-diversity background); the two Pacific-like samples are at -0.031, IBS0 0.023: unrelated within their populations.
- Depth: most PRJNA997110 samples are 8.5-14x. For the shallow pairs I compared DP6 and DP10 settings and transversions; ranks and classes held (e.g. 20565 / B34-13 at 0.056, 0.083, 0.073, 0.071).
- Known links tested: the PORPD0001 records (all confirmed), and P1's report of one first-degree pair including B41-14 (confirmed, partner A2020-05733).
- Limits: the cohort is dominated by Atlantic and Baltic animals, so KING and F for the Black Sea, Pacific and Iberian animals are measured against foreign allele frequencies; relationships within the Black Sea and Pacific groups are assessed only roughly. A2016-05698 has no filtered calls.

## Identity: PORPD0001 (DEC6)

SAMEA5533081, SAMEA5533082, SAMEA5533084, SAMEA5533085 and SAMEA5533087 are five libraries of one animal. Records: all titles carry the individual ID PORPD0001 (PORPD0001d_lo0001, lo0002, lo0004, lo0005, lo0007), and P2 lists lo0004 and lo0005 as crypts of PORPD0001 with matched normal lo0007. Genetics: every pair at KING 0.499 with 0-2 opposite homozygotes and 0.2-0.3% discordance on about 87,000 joint sites, stable at DP6, DP10 and transversions. A crypt is a clonal patch of the same animal's cells; somatic differences (about 1,000 mutations per crypt in P2) are invisible at this scale. A close relative cannot give zero IBS0 with 99.9% heterozygote concordance. Records match, so one copy is kept: SAMEA5533082 (41.24x, the deepest; SAMEA5533081 is 40.55x). The other four fail as duplicates of SAMEA5533082. All five copies have female X dosage and the same genotype; the kept library's tissue (crypt or muscle) is not stated by P2. High confidence. The independent reviewer agreed.

## Relatives

### SAMN36664766 / SAMN36664770 (A2020-05733 and B41-14): close relative (DEC7)

KING 0.232 (0.238 at DP6 and DP10, 0.231 on transversions), IBS0 0.0008 with 31 opposite homozygotes on 37,201 sites, k0 0.04, heterozygote concordance 0.50. Near-zero IBS0 with KING about 0.25 is the parent-offspring pattern; full siblings would show IBS0 near a quarter of the background. P1 independently found exactly one first-degree pair and dropped B41-14 from it. A2020-05733 is a male found in 2020 in Sweden, B41-14 a female found in 2014 in Germany, both Belt Sea animals: a mother and her son is the obvious reading, though the direction does not matter here. `close relative`, `separate`, high confidence. `derive.py` keeps A2020-05733 (11.52x against 10.35x), as P1 did.

### Distant ties recorded (DEC8)

- SAMN36664754 / SAMN36664759 (A1984-05087 and A1993-05175, both males): KING 0.110 (0.126 at DP6, 0.120 at DP10), IBS0 0.0121, k0 0.56. A second-degree tie (half-siblings, grandparent or avuncular), not first degree: IBS0 is fifteen times that of the parent-offspring pair. Both are in the small Proper Baltic cluster, where shared ancestry inflates kinship. Moderate confidence.
- SAMN36664759 / SAMN36664789 (A1993-05175 and Pol-72): KING 0.054, but Pol-72 is inbred, which pulls KING-robust down; IBS0 0.0137 and k0 0.63 are well below unrelated pairs. Second or third degree within the Proper Baltic cluster; low confidence.
- SAMN36664733 / SAMN36664769 (20565 and B34-13): both shallow (9.75x, 8.54x); KING 0.056-0.083 across settings, IBS0 0.0156, k0 0.74. A distant tie; low confidence.

All are `more distant relative`, `record`: they cost no samples (POLICY 41). The three Proper Baltic animals are linked by these ties; I did not thin them, since they are the only representatives of that population and the ties are not first degree.

## DNA quality

Fixed criteria: only A2016-05698 (SAMN36664763) fails (2.95x, f_miss 0.58; both reviewers' tool proposals accepted). P1 also discarded it.

### SAMN36664762, SAMN36664767, SAMN36664773: pass with concern (DEC9)

Observation. Against the 43 PRJNA997110 Atlantic-Baltic samples at 8.5-14x (comparison group in `kinship/comparison_groups.tsv`), A2016-05647 (SAMN36664762, 9.9x) and B58-15 (SAMN36664773, 11.9x) are the two extreme samples on every allele-balance and homozygote diagnostic: `ab_shift` 0.085 and 0.077 (group median 0.018, 12.7 and 11.1 scaled MAD), `ab_low_tail` 0.116 and 0.095 (0.038), `hom_mixed` 0.0023 and 0.0016 (0.00045), `vis_homref` 0.0035 and 0.0063 (0.0014), `c_hom` 0.0029 and 0.0035 (0.0012). Their X chromosomes (both female) show the highest heterozygote rates (0.142, 0.139; other females 0.10-0.13) with low mean ALT fraction (0.41, 0.40; others 0.45-0.50). Pipeline F is -0.22 and -0.06 against a group median of about +0.12; REV1 accepted the tool's het_f<-0.1 flag for SAMN36664762, REV2 rejected it (one counted flag: criterion 3 not met). P1 kept only 28.96% and 29.88% of their raw reads after filtering, the two lowest values among usable animals (most 37-43%).
B22-15 (SAMN36664767, 18x, male): against the 13 PRJNA997110 samples at 15-48x, `ab_shift` 0.038 (7.3 scaled MAD), `ab_low_tail` 0.066 (8.8), `c_hom` 0.0028 (9.2). Decisively, it is X-hemizygous (relative X depth 0.56) yet has an X heterozygote rate of 0.076 with mean ALT fraction 0.38 (277 heterozygotes); the other 20 X-hemizygous samples have 0.042-0.058, including deeper ones (24.9x: 0.058; 46x: 0.045). A single male genome cannot carry that many low-fraction X heterozygotes.

Regional check. `investigations/ab_skew_by_chromosome.py` compares the skewed share of heterozygotes per autosome with depth-matched peers: SAMN36664762 lies above the peers' 90th percentile on 20 of 21 autosomes and SAMN36664773 on 16; SAMN36664767 lies above every 15-48x peer on 17 of 21. Mean ALT fraction is lowered on nearly every chromosome. One region does not explain it.

Prediction and alternatives. DNA from a second porpoise predicts: extra heterozygotes with low ALT fractions; other-allele reads at homozygous calls rising with the cohort frequency of that allele (the `c_hom` slope); in a male, false X heterozygotes. All three are seen. Dropout would lower heterozygosity, not raise it; DNA damage would concentrate in transitions, but Ti/Tv and the transversion-only heterozygosity change are ordinary; population admixture gives balanced heterozygotes; library kit is not shared (CTAB, NucleoSpin, NucleoSpin, with many unaffected samples on each). The allele-balance shift is the same against every partner (no donor identifiable). Index hopping or cross-sample carry-over at the sequencing provider are possible mechanisms; I do not assign one.

Decision. Under the standard filters (GQ 20, DP 8, allele balance 0.2-0.8) these samples look nearly ordinary: filtered heterozygosity 0.1418, 0.1410 and 0.1392 against a median of about 0.139, median KING and IBS0 within range. The distortion is in the raw calls and anything that uses them without allele-balance filtering (pipeline F, genotype likelihoods). That is a credible risk to ordinary use, not a demonstrated failure: `pass with concern`, left out of the default cohort, with the next check being a read-level mixture estimate (minor mitochondrial haplotype fraction or a contamination estimate from the BAM). A clear second mitochondrial haplotype at more than a few percent would make SAMN36664762 and SAMN36664773 failures; under 1-2% would reduce all three to notes. Confidence: moderate; SAMN36664762 is the closest to a failure. I did not run the GenomeArk read check: either result leaves these animals out of the default cohort, and it would only refine a QC label.

Independent reviewer: same call for all three (SAMN36664762 borderline fail; SAMN36664767 low-to-moderate, alternative a note), with the same comparison groups; it added that these two have the lowest mapped depth per raw read (38.6 and 40.3 against a median of 47.3).

### Milder departures (DEC10)

- SAMN36664725 (4996, 11.7x): `ab_shift` 0.035 (3.2 scaled MAD) and `hom_mixed` 0.0013 (4.8), but ordinary `ab_low_tail`, X chromosome (0.114, balanced) and heterozygosity; skewed share above peers on only 6 of 21 autosomes. `DNA quality note`.
- SAMN36664737 (02001, Black Sea, 9.3x): `ab_shift` 0.070 against 0.028-0.032 in the other four Black Sea animals, but from only 514 heterozygotes at DP 15 or more in a low-diversity animal; filtered F (0.534) and X heterozygosity (0.044) match the others. `DNA quality note`.
- Pol-58 (SAMN36664787) and Pol-72 (SAMN36664789): high F (0.28, 0.21) with patchy heterozygosity across chromosomes, the signature of inbreeding; Pol-58's `ab_shift` (0.028, 4.8 MAD in the deep group) follows from its smaller number of true heterozygotes. Pass, no note.
- The PORPD0001 libraries were made from laser-microdissected, PAXgene-fixed tissue with a low-input protocol (P2). Their damage screen is clean: lowest allele-balance shifts in the cohort (0.0046-0.0066) and ordinary transition shares. Pass; the library type is a plain note.

The independent reviewer agreed on all four.

### SAMN36664763: insufficient kinship information (DEC18)

At 2.95x it has no genotype passing DP 8, so no filtered comparison exists; it fails on depth and missingness anyway.

## Divergence: Black Sea, Pacific and Iberian animals (DEC11, open)

Question: should the five Black Sea animals (SAMN36664737, SAMN36664738, SAMN36664739, SAMN36664740, SAMN36664741), the two Pacific-like samples (SAMN07678060, SAMN14122076) and No-2 (SAMN36664785) carry `flag: genetically divergent (another species or a highly structured population)`, which would withhold all eight from the default cohort?

Evidence. All are strongly set apart from the Atlantic-Baltic majority: median KING -0.87 to -1.01 (Black Sea), -0.54 and -0.59 (Pacific-like), -0.48 (No-2), with IBS0 two to three times background; report PCA axes 1, 2 and the end of axis 3 respectively. But each group is a documented population of the focal species: the Black Sea records name the subspecies relicta and P1 reports the relicta / phocoena / meridionalis split; P1 names the DNA Zoo animal a Pacific P. p. vomerina, and BS71 is an unrelated member of the same population as that animal (KING -0.031, IBS0 0.023), not an outlier of its own; P1 reports one Iberian animal set apart on PC1, which in these data is No-2. None of the eight is in doubt as P. phocoena, and none shows hybrid signals or quality problems.

My reading: SPEC 6.1.2 reserves the flag for divergence "by genetics alone" that goes "beyond ordinary population structure"; here the divergence is the documented subspecies and ocean-basin structure of the species, so it belongs in `populations.tsv`, not in a flag that removes three endangered or distinct populations from the default cohort. Interim answer: no flag.

Independent reviewer (disagrees): would flag all eight. It reads the Black Sea and Pacific differences as the same magnitude, so treating them differently would be inconsistent; it calls No-2 "genetics alone" because the record says Atlantic and subspecies phocoena, and BS71 because no record names its subspecies. It named the underlying rule question itself: whether a documented subspecies counts as ordinary structure handled by populations.

Why open: this is a reading of the rule that changes eight samples' eligibility and applies to every species with deep subspecies structure; only a human can settle it. If the flag is chosen, the default cohort falls from 61 to 53 and the report PCA would project these eight. Proposal 1 in `proposals.md` asks for a ruling.

## Populations (DEC19)

Six populations, following P1 and P5 and checked against the kinship statistics and the report PCA:
- North Atlantic (26): Canada, Iceland, Barents Sea, North Sea, Skagerrak animals with the authors' "Atlantic" assignment, the Latvian bycatch P1 reports as Atlantic, No-5 and the PORPD0001 genome by genotype (Atlantic end of axis 3). P1 found no resolvable structure among Canada, Iceland and the Barents Sea, and P5 cites evidence that the two sides of the Atlantic are one panmictic unit, so one group.
- Belt Sea (26) and Proper Baltic Sea (3): kept separate from the Atlantic and from each other because P1 and P5 report independent demographic histories and differentiation (Fst about 0.015 to 0.04), and they are separate conservation units. Membership follows the authors' assignments recorded in `ecotype`; animals sampled in Proper Baltic waters but assigned Belt Sea (Pol-58, Pol-68, C2004-5009, A1986-05229, A1993-05153, A1997-05187) stay in the Belt Sea. Limitation: the three Proper Baltic animals share distant kinship (DEC8), and report PCA axis 4, which separates them, may partly reflect that family tie; the population rests on P1 and P5, not on axis 4.
- Black Sea (5), North Pacific (2) and Iberia (1, No-2): see DEC11 and DEC16.
- Unassigned (7): the six animals the authors call "Atlantic-Belt Sea" (admixed, intermediate on axis 3: 98-028, A1984-05062, A1986-05214, A2016-05647, A2019-05574, C1989-05720) and A2016-05698 (no usable genotypes).

## Default cohort (DEC20)

Sequenced 70; QC pass 65 (four PORPD0001 duplicate copies and A2016-05698 fail); passing wild or possibly wild 65; candidates 62 (three DNA quality concerns withheld); selected 61 (B41-14 set aside for its parent-offspring tie with A2020-05733). No selection overrides. The set is pruned for close relatives only: three distant ties remain (the Proper Baltic trio and 20565 / B34-13). No family is over-sampled. It spans all six populations, so users should split by population for most analyses; if DEC11 is resolved for the flag, eight animals leave it.

## Independent review

A Fable reviewer read the rules and the kinship and input files, without my answers, on: DNA quality of the three concern samples and others (agreed), PORPD0001 identity (agreed), the four relationship pairs (agreed) and divergence (disagreed; recorded under DEC11). It also flagged the SAMN36664783 sex conflict, which I had noted (DEC17).

## Sign-off

- Date: 2026-12-21. Reviewer: v2-b29. Baseline commit: d429668 (SPEC 0.2, POLICY rulings up to 55).
- Sources checked: P1 (full text and Supporting Information, Table S1 matched for all 63 samples), P2 (full text and Supplementary Tables 1-5), P3 (full text, Supplementary Tables, Source Data Fig. 2), P4 (genome note, for the panel), P5 (full text and Table S1, as a second account), DNA Zoo description (D6), ENA run reports and experiment XML (D1-D5), NCBI BioProject and BioSample XML (D7, D8), Europe PMC accession searches (D9). All papers were obtained; nothing is missing. Remaining gaps: no paper for the DNA Zoo data; no locality for BS71, Sample2486 or PORPD0001; P1 Figure S3 labels illegible.
- Independent check: Fable reviewer on DNA quality, identity, relatives and divergence; disagreement on divergence left open as DEC11.
- Counts: sequenced 70; QC pass 65; passing wild 65 (one of them wild (possible)); candidates 62; selected 61.
- Open decisions: DEC11.
- Validation: `python3 src/validate.py phocoena-phocoena` reports 0 errors and 0 warnings. Material notes: the PCA pins five fitted points (the Pacific pair on axis 2, the Proper Baltic trio on axis 4) to the plot edge; the default cohort spans six populations.
- Report: `report.html` and `papers.md` rebuilt and inspected (counts 70 → 70 → 65 → 65 → 62 → 61, collections by paper, the one open decision first, flags, map, PCA, relatedness, QC and heterozygosity figures, notes for reanalysis).
