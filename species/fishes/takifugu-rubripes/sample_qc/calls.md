# Takifugu rubripes: judgement calls

Reviewer v2-b95, 2026-12-22. Fresh review under SPEC 0.2 from the records, the papers in `sources.tsv`, the
pipeline QC files and the QC VCF. Decisions are in `decisions.tsv` (DEC1-DEC24). Collection shorthand: **UT** =
PRJDB7538 resequenced fish UT01-UT20 (SAMD00144293-SAMD00144312, no UT13); **R** = PRJNA522329 Tanghai fish
R01-R32 (SAMN10928601-SAMN10928629); **Tr** = PRJNA638440 Yellow Sea fish Tr_1-Tr_10 (SAMN15194875-SAMN15194884);
**WT/DH** = PRJDB3068; **Father** = SAMD00108306 (PRJDB6607); **fTakRub1** = SAMEA104384834 (PRJEB19273).

## Source papers

Five of six BioProjects have a data statement covering the sheet runs (DEC1-DEC5), with per-sample sequencing volumes
in the papers matching the runs exactly (papers_notes.md). PRJEB19273 is a VGP pre-publication release with no paper
for the 10x run (DEC4).

### PRJNA638440: sample_match to P3 (DEC6)

Question: did P3 (Liu et al. 2021) generate the ten T. rubripes runs of PRJNA638440?

- For: the project title "Genome Resequencing of nine Takifugu species" and its species list are exactly P3's nine newly
  sequenced species; P3 sequenced ten T. rubripes at one north Yellow Sea site and the project holds ten; P3 TableS2
  data sizes for Tr1-Tr10 equal the ten runs to 0.1 Gb in the same order (6.9 vs 6.87 Gb ... 5.5 vs 5.54 Gb); the
  submitter is Xiamen University, P3's institution (ethics statement); the runs were released in June 2020 and P3
  published in 2021.
- Against: P3's data statement points to the article and supplement, and neither names PRJNA638440 (only the
  downloaded PRJNA522329 data). P7 and P8 cite PRJNA638440 but as downloaded data.
- Call: P3 is the source, `sample_match`, high confidence. Five independent details agree and no other candidate
  exists.

## Sample type and provenance

### UT fish: wild (DEC7)

P2 resequenced "twenty commercially wild-caught fugu", in contrast to farmed fish it bought from six Nagasaki farms;
each UT record title says "wild torafugu". The records' environment fields read "fish farm", but a farmed fish of the
same submission (D8, SAMD00143651) has the same fields and project name, so they are submission boilerplate.
Genetically the 19 fish behave like a sample of a large wild population: no pair above filtered KING 0.0104 and
uniform heterozygosity. Type `wild`, basis paper. No credible competing origin. The independent reviewer agreed.

### UT fish and the Father: record geography (DEC8, open)

Question: are "Japan:Fukui" (35.74 N 136.02 E, UT01-UT10) and "Japan:Aichi" (34.59 N 137.03 E, UT11-UT20) the
biological provenance of commercially caught wild fish?

- For: within the same submission, geo_loc_name follows the source of each set of fish: the farmed fish carry the farm
  prefecture (Nagasaki, where P2 bought them), the wild fish carry Fukui or Aichi, and neither is the laboratory's
  prefecture (Shizuoka). The two prefectures split exactly by sequencing lane (UT1-UT10, UT11-UT20), consistent with
  two batches of fish from two places. Coastal commercial catches are normally landed locally.
- Against: P2 gives no catch site; the point is identical for all fish of a prefecture, so it marks a source area
  (perhaps a landing port or holding site), not a capture point; SPEC 6.5 says a landing port named only for landing
  gives no provenance. The independent reviewer would leave the provenance fields empty and keep Fukui in the notes.
- Interim call (open, DEC8): keep the prefecture and point with `location_basis = record`, and say in
  `location_notes` that the point marks the source area, possibly a landing area. A human can settle whether a
  source prefecture of commercially caught fish counts as provenance. Affects the 19 UT fish and the Father; no effect
  on QC, type or the default subset. See also proposals.md.

### Father (SAMD00108306) and UT07 (SAMD00144299): one fish (DEC9, DEC10)

Question: are the stored-sperm male of P5 and the wild-caught UT07 of P2 the same animal?

- Genetics: filtered KING 0.4980, no opposite homozygote among 48,455 jointly called sites, 10,252 of 10,295 and
  10,292 heterozygotes shared, discordance 0.0053; the same under Tv-only, strict, dp6 and dp10 settings (0.497-0.500)
  and on the whole panel (0.4978). A parent, offspring or full sibling would share about half the heterozygotes and be
  discordant at roughly half the non-reference sites; neither fish has any other relative among the 19 UT fish. Both
  pipeline reviewers accepted the king:duplicate proposal. Prediction for a duplicate: identical sex-linked genotypes
  too: on chromosome 19 heterozygosity is 0.187 and 0.188 and there is no filtered opposite homozygote
  among 2,239 joint sites (sex_pairs.tsv); no relationship appears on only one panel.
- Records: the Father record holds only sex male and title "Father (Takifugu rubripes)"; UT07's holds Fukui, 2015 and
  "wild". P5 obtained the sperm "from a T. rubripes male in 2014"; a wild-caught male whose sperm was stored in 2014
  and whose fin was sampled for P2 later fits both. Both submissions come from the University of Tokyo. No field
  conflicts; the link is undocumented. `records = compatible` (POLICY 51), with the 2014/2015 date difference in
  `attention`.
- Kept: SAMD00108306 (54.0x vs 10.9x). SAMD00144299 fails QC as its duplicate.
- Facts carried over: as one animal, UT07's paper and record describe the Father too, so SAMD00108306 is `wild`
  (basis paper, P2) and takes UT07's Fukui geography (basis record, subject to DEC8). Its notes keep its own facts
  (hybrid-family father, DNA from stored sperm). High confidence on identity, moderate on the record history. The
  independent reviewer agreed on identity, `compatible`, the kept sample and `wild`.

### Tr fish: wild (possible) (DEC11)

Samples: SAMN15194875 (Tr_1), SAMN15194876 (Tr_2), SAMN15194877 (Tr_3), SAMN15194878 (Tr_4), SAMN15194879 (Tr_5),
SAMN15194880 (Tr_6), SAMN15194881 (Tr_7), SAMN15194882 (Tr_8), SAMN15194883 (Tr_9), SAMN15194884 (Tr_10).

- For wild: P3 describes them as wild fish sampled at sea in the north Yellow Sea in 2018 (Table S1 point
  38°18′N 123°12′E; TableS2 "70 wild Takifugu individuals").
- Against (a credible hatchery origin, released or escaped): four of the ten are one full-sib family and a fifth (Tr_7)
  is a near-sibling of them; every Tr fish is kin of the cultured fish R07 of the Tanghai breeding base (filtered KING
  0.18 with Tr_8, 0.14 Tr_4, 0.12 Tr_5, 0.12 Tr_1, 0.10 Tr_2 and Tr_6, 0.08-0.09 Tr_7, Tr_9, Tr_10), and Tr_3 is kin of
  the Tanghai siblings R12 and R17 (0.16, 0.17); Tr_4, Tr_7 and Tr_8 are inbred (filtered F 0.15, 0.09, 0.19 with
  near-homozygous chromosomes). By contrast 19 wild-caught Japanese fish have no relatives at all (max 0.0104). A
  random sample of ten fish from a large wild marine population is not expected to hold a sibship and kin of a
  breeding stock about 350 km away. On both PCAs the Tr fish overlap R07, R04, R10, R14 and R15.
- Call: `wild (possible)`, basis judgement, the SPEC 6.1 example of "wild" fish that are close kin of a farmed group.
  Genetics cannot make them `bred line` or `captive`. Moderate confidence on the label, high that unqualified `wild`
  is wrong. The independent reviewer reached the same answer. They stay default-subset candidates.
- Location (DEC16): "China (Yellow Sea)", 38.3000, 123.2000 from P3 Table S1, basis paper.

### R fish: bred line (DEC12)

P1 sampled all 29 T. rubripes at the Tanghai breeding base of the Chinese Academy of Fishery Sciences and lists them
as "cultured" (Table S1), while its wild T. niphobles are listed as "wild". A breeding-base stock is `bred line`
(SPEC 6.1.1), basis paper. No provenance: only the facility is known. Several sibships and inbred fish fit a farmed
stock.

### Market fish and doubled haploids (DEC14, open)

Samples: SAMD00019954 (WT-1), SAMD00019986 (WT-2), SAMD00019987 (WT-3), SAMD00019953 (DH-1), SAMD00019985 (DH-2).

- P4 bought the three females at markets (Akita 2010 and 2012, Shimonoseki 2010) and made DH-1 and DH-2 from WT-1's
  eggs by mitotic gynogenesis. P2 says aquaculture is about 90% of Japanese torafugu production, so a market fish is
  most likely farmed: `bred line (possible)` (SPEC 6.1.1, POLICY 8, 49). A wild-caught market fish is credible too:
  Japan has a commercial wild catch (P2 used one), and Shimonoseki is a fugu market. Genetically WT-2 and WT-3 sit in
  the Japanese cluster with no relatives, which fits both farmed fish from Japanese stock and wild fish.
- The doubled haploids are born in captivity by a laboratory manipulation (SPEC 6.1.2 rule 1); their only genetic
  parent is WT-1, so they take WT-1's line: `bred line (possible)`, or `captive` if WT-1 was wild-caught. They carry
  `flag: doubled haploid ...`.
- Interim (open): `bred line (possible)` for all five, low confidence. If a human reads the market fish as
  `wild (possible)`, WT-1, WT-2 and WT-3 become default-subset candidates (WT-1 is a mother of the doubled haploids,
  not a cohort problem since they are not candidates). The independent reviewer reached the same interim answer and
  also suggested putting it to Tim. Location empty: a purchase place gives no provenance; the record points are not
  used.

### fTakRub1 (SAMEA104384834): unknown (DEC15)

The record names a provider, the VGP and HMW DNA, nothing about origin; no paper describes the specimen. `unknown`,
basis record. It is the genome sample and never enters the default subset (POLICY 38). The independent reviewer
agreed.

## Kinship

### Panel (DEC13)

Primary panel: 21 autosomes. Chromosome 19 (LR584235.1) carries the Amhr2 sex-determining SNP (D10) and is an
undifferentiated X/Y pair (P11); it is analysed separately as sex-linked. Its heterozygosity and relative depth are
the same in recorded females (WT-1 0.186, depth ratio 0.98) and males (Father 0.187, 0.98), as expected. MT is
organellar. No panel sequence lacks SNPs. Whole-panel and primary results agree: the largest change in filtered KING
for any non-doubled-haploid pair is 0.024 and no relationship appears on one panel only. The GATK hard filters alone
remove 12.6% of sites; the `site` and `gatkonly` settings lower every KING by about 0.03-0.04 without changing ranks
(e.g. Tr_2/Tr_6 0.248, Tr_6/Tr_7 0.150, Father/UT07 0.474).

### Calibration (DEC17; kinship.html)

- Background: UT-UT pairs (19 wild-caught Japanese fish) median -0.013, maximum 0.0104 filtered KING; R-R median
  -0.009; Tr-Tr median 0.027 (raised by its family); Japanese-Chinese pairs median -0.03 to -0.04 (population
  structure).
- First degree: the Tr sibship (0.238-0.284, IBS0 0.0058-0.0098) and Tanghai pairs R28/R29 0.273, R09/R10 0.258,
  R12/R17 0.240, all with IBS0 below 0.010, k0 near 0.25 and hetconc 0.55-0.64. Non-zero IBS0 points to full siblings.
- The 0.16-0.235 band is read with k0 and IBS0: sibling-like k0 (at most 0.35) gives `uncertain`, leaning
  first-degree, kept apart (R26/R32, R03/R15, R07/Tr_8, Tr_7 with the sibship); k0 near the half-sibling value gives
  `more distant relative` (R18/R31, R24/R32, R24/R26, R18/R23, R17/Tr_3, R12/Tr_3). Inbreeding (R24, R26, R32, Tr_7,
  Tr_8) and family background move KING, so these are low-confidence readings.
- 0.06-0.16: `more distant relative`, `record`. Pairs below 0.06 are background.
- Leads: the assembly individual fTakRub1 is the lowest-IBS0 partner of most UT fish only because it has almost no
  homozygous ALT calls (filtered hom-ALT rate 0.0004), so it seldom forms opposite homozygotes; those leads are
  background.
- Doubled haploids: KING-robust is meaningless (below -24); IBS0 reads parentage (WT-1 with DH-1 0.0002, with DH-2
  0.0001) but cannot separate the two DH siblings (0.093) from unrelated fish (0.10-0.11).
- pairs.tsv holds all leads, every pair at filtered KING 0.0995 or more and Tr-Tr pairs from 0.06. Other pairs of
  0.06-0.10 among Tanghai fish (bred line, not candidates) are not listed and carry no restriction.

### The Yellow Sea sibship and Tr_7 (DEC18, DEC19)

- Tr_2, Tr_6, Tr_9, Tr_10 (SAMN15194876, SAMN15194880, SAMN15194883, SAMN15194884): one full-sib family, `close
  relative`, `separate`, high confidence.
- Tr_7 (SAMN15194881) with each of them: filtered KING 0.172-0.185, IBS0 0.0088-0.0115, k0 0.26-0.34, hetconc
  0.49-0.52. KING is below the sibship with no overlap, but IBS0 and k0 are sibling-like (half siblings would have k0
  near 0.5). Tr_7 is inbred (F 0.094) with three near-homozygous chromosomes (4, 7, 16). Prediction: if Tr_7 is a
  full sibling depressed by inbreeding, KING without those chromosomes rises to the sibship level. Test
  (investigations/tr7_king_by_chromosome.py; primary-panel sites, approximate `filtered` settings): without chr4/7/16
  Tr_7's KING rises only to 0.190-0.205 while the sibship pairs read 0.240-0.298. Neither full siblings nor ordinary
  half siblings fit cleanly (a three-quarter sibling, or a half sibling with related parents, would). Call:
  `uncertain`, leaning first-degree on IBS0/k0, `separate`, low confidence. The independent reviewer leaned the same
  way. Effect: Tr_7 and the four siblings contribute one fish to the default subset.
- R07 (SAMN10928605) with Tr_8 (SAMN15194882): KING 0.179 with IBS0 0.0084 and k0 0.25, the same pattern, Tr_8 inbred
  (F 0.19). `uncertain`, `separate`. R07 is bred line, so this affects only the report PCA fit.

### Doubled haploids: insufficient kinship information (DEC20)

SAMD00019953 (DH-1) and SAMD00019985 (DH-2) have filtered F 0.986 and 0.985. Their relationships to anyone but a
parent cannot be read, so both carry `flag: insufficient kinship information`. Parentage (WT-1) and their sibship
come from P4 and are recorded as `close relative` pairs with basis paper. They are not candidates.

## DNA quality

Fixed criteria: every sample passes (depth 8.2-54.0x, F_MISS at most 0.19); no counted reviewer fails. fTakRub1 has
reviewer flags on missingness against depth (REV1, manual) and heterozygosity (REV2, accepted proposal) that are not
counted on 10x data.

Screen of every cohort member: no damage signal (Ti/Tv of heterozygotes 1.58-1.79 in every collection; C>T share of
skewed heterozygotes tracks depth; Tv-only minus filtered heterozygosity within ±0.008). Allele-balance and
homozygote measures differ by batch: the HiSeq X Ten collections (R, Tr) have higher ab_shift and other-allele reads
at homozygotes than the HiSeq 2000 UT fish (median c_hom 0.0042 Tr, 0.0015 R, 0.0008 UT), so each sample was judged
within its comparison group (kinship/comparison_groups.tsv).

### R08 (SAMN10928606): pass with a DNA quality note (DEC21)

- Observation: within the Tanghai group R08 has the highest ab_shift (0.067; group median 0.019, 10 scaled MADs), low
  and high allele-balance tails (0.089, 0.051; medians 0.035, 0.013), shared heterozygotes outside 20-80% (0.140;
  median 0.049), het_ratio 0.81 and filtered F 0.199, at 8.6x.
- Checks: depth peers R31 (8.2x), R04, R12 and R14 lack the excess, so depth alone does not explain it. The F excess
  is regional (heterozygosity 0.075-0.098 on chromosomes 7, 12, 13, 18, ordinary 0.12-0.20 elsewhere), i.e.
  inbreeding, not genome-wide dropout. The skew is genome-wide but strongest on those low-heterozygosity chromosomes
  (0.67-0.72 vs 0.51-0.62), as expected when artefact heterozygotes are a larger share of few real ones. A mixture
  would add heterozygotes and other-allele reads at homozygotes: hom_bins rise with frequency like its sibling R09's,
  and c_hom (0.0043) and vis_homref are within the group range. The shift is broad across all partners (no donor).
- Call: pass with a DNA quality note, low-moderate confidence. Pass with concern was considered: the departure is
  large but rests on 672 deep heterozygotes and lacks corroboration from homozygote measures. A read-level
  contamination or library-complexity check would settle it. R08 is bred line, so the default subset is unaffected.
  The independent reviewer leaned the same way.

### Tr_1 (SAMN15194875) and Tr_3 (SAMN15194877): DNA quality notes (DEC22)

Other-allele reads at homozygous calls rise with cohort allele frequency at about twice the Yellow Sea batch level
(c_hom 0.0080 and 0.0090; batch median 0.0042, 8-10 scaled MADs), with vis_homref and hom_mixed at the batch top;
the rise is smooth across frequency bins, not one bin. Heterozygote balance (tails, ab_shift) and F are within the
batch range. A low level of foreign reads (under about 1%) would explain it; it does not create false heterozygotes
at 12x. Pass with notes; both remain default-subset candidates (Tr_1 and Tr_3 are selected).

### fTakRub1 and the doubled haploids (DEC22)

fTakRub1's filtered F -0.22, het_ratio 1.30 and 388 private sites follow from being the assembly individual (almost
no homozygous ALT calls, so wherever it carries an ALT allele it is heterozygous); its 10x coverage is uneven (median
genotype depth 19x at 38.6x mean, F_MISS 0.19); allele-balance tails are ordinary. The doubled haploids' few
heterozygous calls are mostly allele-imbalanced, as expected. Notes only.

## Populations (DEC23)

Two broad populations. **Japan** (26): the UT fish, the Father, the market fish, the doubled haploids and fTakRub1.
**China** (36): the Tanghai fish and the Yellow Sea fish. PC1 of the report PCA (5.6% of variance) and of the
pipeline PCA separates them; the Japanese fish form one tight cluster in which Fukui and Aichi fish do not separate.
The Chinese fish spread on PC2-PC4 by family (R24/R26/R32, R28/R29, the Tr sibship), and the Yellow Sea fish overlap
several Tanghai fish; direct kin links connect the two collections, so they are one group. Market fish and fTakRub1
are placed by genetics only (fTakRub1 sits nearer the centre, as the assembly individual is expected to). Membership
says nothing about type or provenance.

## Default subset (DEC24)

Candidates: 29 passing wild or wild (possible) fish: 18 UT (UT07 fails as the Father's duplicate), the Father and the
10 Tr fish. Separate links among candidates exist only in the Yellow Sea family (the four siblings and Tr_7), which
contribute one fish (Tr_2, highest depth). Selected: 25 (19 Japanese wild-caught, 6 Yellow Sea wild (possible)).
Recorded weaker ties among the selected: Tr_1/Tr_3 (0.140), Tr_4/Tr_8 (0.100), Tr_4/Tr_5 (0.079), Tr_1/Tr_5 (0.068),
in different pairs rather than one over-sampled family, so no further thinning. Limitations: the six Yellow Sea fish
may be of hatchery origin (DEC11) and are related to a cultured stock; the 19 Japanese fish come from two source
prefectures (DEC8). If DEC14 changes to wild (possible), WT-1, WT-2 and WT-3 would join the candidates.

## Independent review

A Fable reviewer received the rules, the source files and the measurements but not my answers, and answered eight
questions (identity of Father/UT07; types of the Tr, UT, WT/DH, R fish and fTakRub1; Tr_7's relationship; R08's DNA
quality). Agreement on all types, the identity and kept sample, `compatible` records, the sibship, Tr_7 (it leaned
first-degree with low confidence and suggested the per-chromosome check run above) and R08 (pass with note, leaning).
Disagreement: it would leave the UT geography empty (a shared point plausibly marking a landing or holding site);
I keep it as an open question (DEC8) with the interim record reading. It also suggested putting the market-fish type
to Tim, done as DEC14.

## Sign-off

- 2026-12-22, v2-b95, fresh review under SPEC 0.2 from baseline commit d429668 (POLICY rulings to 55).
- Sources checked: P1-P5 with supplements (P1 PDF supplied by a person), P7-P10 for reuse, P11 for the sex system,
  ENA run reports and experiment XML (D1-D7), one farmed-fish BioSample (D8), the assembly sequence report (D9) and
  NCBI Gene (D10); the earlier search log was reused and extended. Gaps: P6 (Zhang et al. 2013, Aquaculture; the
  gynogenesis trial) not obtained, paywalled; nothing in it is needed for a decision. No paper describes fTakRub1 or
  its 10x run. No catch locality for the commercially caught Japanese fish (DEC8).
- Independent check: Fable reviewer on the identity, all type calls, Tr_7 and R08 DNA quality (see "Independent
  review"); one disagreement kept open (DEC8). No GenomeArk follow-up was needed; one custom check
  (investigations/tr7_king_by_chromosome.py) and one diagnostic (investigations/private_het_balance.py, uninformative
  because the QC VCF's AF >= 0.01 filter removes almost all private heterozygotes).
- Counts: 62 sequenced; 61 pass QC (SAMD00144299 fails as a duplicate of SAMD00108306); 29 passing wild or wild
  (possible); 29 candidates; 25 selected (19 Japanese wild-caught, 6 Yellow Sea wild (possible)). DNA quality: 55 pass,
  6 pass with notes, 0 concerns.
- Open decisions: DEC8 (provenance of the commercially caught fish), DEC14 (type of the market fish and their
  doubled haploids).
- Validation: 0 errors, 0 warnings. Report built and inspected (counts, collections, decisions, QC, map, PCA,
  relatedness, heterozygosity, populations, reanalysis notes).
