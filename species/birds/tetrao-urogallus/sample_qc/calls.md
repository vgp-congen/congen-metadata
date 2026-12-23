# Judgement calls: Tetrao urogallus (western capercaillie)

Fresh review under SPEC 0.2 by v2-b77, 2026-12-22, from the original records, the QC VCF and the sources in
`sources.tsv`. Fifteen BioSamples, one high-depth NovaSeq run each (34-50x), all in PRJEB58761 (Sanger Tree of Life).
Decision IDs refer to `decisions.tsv`.

## Source of the runs (DEC1)

No paper reporting the generation of PRJEB58761 was found. The BioProject and the ENA study link no publication;
Europe PMC full text has no hit for the project, study, run, BioSample or ToLID accessions. The one paper that uses
the runs, P2 (van der Valk et al. 2026), downloaded them as an outgroup ("previously published capercaillie genomes
(ENA: PRJEB58761)") and cites no source publication. Its counts (Austria 5, Bulgaria 5, Slovakia 4, northern Sweden 1)
match our 15 samples by record country. The BioProject does not call the data unpublished or pre-publication, so
`source_paper = none found`. Consequence: every origin and provenance call below rests on the BioSample records,
with web sources for the hatching station.

## Sample type (DEC2, DEC3)

**The 13 adults (DEC2): `wild`, `type_basis = record`.** Each record is an adult from a natural forest habitat
("old pine tree forest" in the Rhodope, "old spruce forest" in the Alps and Western Carpathians, "pine forest" in
Sweden), muscle tissue, collected in the field by wildlife and forestry researchers of the country concerned, with a
point that reverse-geocodes to a mountain or forest municipality in the range (D3). The project sampled "specimens
from the several known European populations". The decisive detail is that the same submission records two other birds
as juveniles at a "hatching station": the submitter used `habitat` per bird, so the forest values describe where these
adults lived. A captive-reared bird released into the wild is conceivable in principle (there is a release programme
in the Czech Beskydy, D4/D5), but no source points to it for any of these birds and none of them comes from the
Beskydy; I treat it as hypothetical. 12 of the 13 adults are males by Z-chromosome depth (below), consistent with
hunted or found cocks, but sex is not used for the call.

**The two hatching-station juveniles, SAMEA111437131 and SAMEA111437141 (DEC3): `captive`, `type_basis = record`,
note `captive breeding programme`.**
- Records (and parent records, D2): habitat "hatching station", lifestage "juvenile", relationship "Halfsibling?",
  country Slovakia, region Western Carpathians, coordinates 49.5804, 18.51179 (identical for both).
- The coordinates fall in Morávka, Frýdek-Místek district, Czechia, not Slovakia (D3). The Lesy ČR capercaillie
  rearing station ("Odchovna tetřevů") at Řepčonka, Krásná, lies 3.5 km away (D3 place search). It keeps a captive
  breeding flock, leaves rearing of the chicks to the hens and releases the young in the Moravian-Silesian Beskids
  each year since 2017 (D5, 2023; D4, 2026). No other capercaillie hatching facility was found near the point.
- Competing origin: an egg or chick collected in the wild and hatched or reared at a station would be `wild`
  (POLICY 30). No source describes egg or chick collection for any station here, and the local wild population was
  "a tiny remnant of an already non-viable population" (D5). I judge this alternative hypothetical for these birds.
- Genetics (supporting only, never setting the type): SAMEA111437141 lies between the Western Carpathian and Alpine
  clusters on report PC2 (-0.16 against -0.41/-0.42 for the wild Slovak adults and +0.26/+0.31 for Austria) and is the
  most heterozygous bird (filtered F -0.053) with clean allele balance; SAMEA111437131 sits with the Slovak birds on
  PC2 but apart from them on PC4 and is less related to them (k0 1.24, 1.27) than they are to each other (0.85).
  Neither looks like an ordinary member of the local wild population, which fits a breeding flock of mixed origin
  (D4: birds from the Alps, Austria, Poland and France were added from 2023).
- Certainty: the record alone establishes a juvenile at a hatching station; the identification of the station as
  Krásná is an inference (3.5 km, country mismatch, no record names it). The type does not depend on which station it
  was, only on the station breeding its own chicks, which is what both the record wording and the only candidate
  facility indicate.
- My first reading was `captive (possible)`, keeping wild-collected eggs as the alternative. The independent reviewer
  (below) read the alternative as hypothetical and gave `captive`/`record` (about 75%, with about 20% for
  `captive (possible)`); on rereading SPEC 6.1.1 ("a purely hypothetical alternative carries no weight") I agree.
  Either reading leaves both birds out of the default cohort.

## Provenance (DEC4, DEC5, DEC6)

- **Bulgaria, Slovakia (adults), Sweden, and Austria SAMEA111437130, SAMEA111437140, SAMEA111437143**: record place
  and coordinates agree (D3), `location_basis = record`. "Alps | Styria" is written "Austria: Alps, Styria".
- **SAMEA111437135 (DEC4)**: the record region is "Alps | Styria" but the point (47.194389, 9.697346) is in Nenzing,
  Vorarlberg, about 300 km west of Styria. The region value is identical on all five Austrian records while the points
  differ, so the region may be a batch value; but a longitude typo (the point would be in Styria near 14.7 E) is
  equally possible. Neither can be shown, so the place keeps only the shared "Austria: Alps" and the coordinates are
  omitted (SPEC 6.5, Disagreements). The bird is strongly inbred and genetically sits with the Austrian birds on PC2;
  population clustering cannot choose a locality.
- **SAMEA111437136 (DEC5)**: the point (46.677487, 15.005816) is in Lavamünd, Carinthia, close to the Styrian border.
  The small discrepancy is most simply a region value applied to all Austrian birds; the coordinates are kept and the
  place reduced to "Austria: Alps".
- **SAMEA111437131, SAMEA111437141 (DEC6)**: the point marks the hatching station, a facility. The flock's founding
  origin is not given and later additions came from several countries, so there is no single wild origin:
  provenance empty, `location_basis = none`, facility and country conflict in `location_notes` and `attention`.

## DNA quality (DEC9, DEC10)

All 15 pass the fixed criteria by a wide margin (F_MISS 0.029-0.037, depth 34-50x); reviewer 2 kept every bird
("kept on review", not a counted call) and reviewer 1 made no calls. Screen: `kinship/qc_comparisons.tsv` for the
species and the groups in `kinship/comparison_groups.tsv` (record country/region; hatching station).

**SAMEA111437140 (Austria): pass with notes (DEC9).**
- Observation: other-allele reads at homozygous calls rise steadily with the cohort frequency of the other allele
  (c_hom 0.0135 against a species median of 0.0011, 49 scaled MADs; `hom_bins.tsv` rises monotonically across all 19
  bins from 0.0002 to 0.0186, against at most 0.0015 for SAMEA111437136). vis_homref 0.0067 (median 0.0041),
  ab_high_tail 0.0049 and shared_ab_out 0.018 are the cohort maxima; ab_shift 0.0126 is the highest.
- Prediction tested: a small share of DNA from another capercaillie should make the excess track that bird's
  genotypes. `investigations/donor_check.py` (run `python3 species/tetrao-urogallus/investigations/donor_check.py
  SAMEA111437140 --by-chrom SAMEA111437135` from the repo root; QC VCF, primary autosomes, homozygous calls with
  AD >= 10, no site filters) splits SAMEA111437140's homozygous calls by each partner's dosage of the other allele.
  With SAMEA111437135 the other-read fraction is 0.00127 at dosage 0 (the clean-sample level: 0.0011-0.0014 for
  control SAMEA111437136 with any partner), 0.0046 at dosage 1 and 0.0093 at dosage 2, and the share of calls with any
  other read goes from 3.0% to 26.8%. Other partners give 0.0017-0.0019 at dosage 0 (they share alleles with
  SAMEA111437135). The control SAMEA111437136 shows no dose response with any partner (0.0005-0.0007 at dosage 2).
  The pattern holds on all 26 autosomes with at least 30 informative calls (dosage-2 fraction 0.007-0.017 against
  0.0006-0.0019 at dosage 0). Read: about 0.8% of SAMEA111437140's reads carry SAMEA111437135's alleles, genome-wide.
  Both libraries are on plate SQPP-6259-P (wells B2 and F2) and both birds are Kunz specimens; where the carry-over
  arose cannot be told. With SAMEA111437135 as the focal bird there is no dose response with any partner (dosage-2
  fractions 0.0007-0.0013); the independent reviewer found none for four other focal birds either.
- Effect on genotypes: small. The extra other-allele reads create a few dozen strongly unbalanced raw heterozygotes,
  all outside the 0.2-0.8 balance window and removed by the standard filters. Filtered heterozygosity (het rate
  0.2219, F 0.027, het_ratio 1.076) is just above the other three non-inbred Austrians (0.2162-0.2186) but the
  transversion-only rate (0.2174) is within the Austrian range (maximum 0.2177), private sites (2163) and private allele balance are
  ordinary, and the kinship row is ordinary (median KING -0.148; with SAMEA111437135 -0.247 against -0.259 to -0.270
  for that bird's other Austrian pairs). No region drives it.
- Why not the neighbours: a concern needs an unresolved risk that further work could change; here the mechanism is
  measured, low and removed by ordinary filtering at 47x. A plain pass would hide something users of genotype
  likelihoods, low-frequency variants or read-level methods should know. Fail is not close. The independent reviewer
  reached the same call (about 80%), noting that some would want a concern simply because mixture is demonstrated.
  What would change it: filtered heterozygotes enriched for SAMEA111437135's alleles, a much larger share, or a
  displaced kinship row.

**The other 14 (DEC10): pass.**
- SAMEA111437129 (Bulgaria, filtered F 0.31) and SAMEA111437135 (Austria, F 0.25) are strongly homozygous at 46-47x;
  depth cannot explain it, and P2 reports "some outgroup individuals show significantly higher levels of inbreeding".
  Real homozygosity, not a quality problem; their KING rows are negative with everyone because KING-robust divides by
  the smaller heterozygote count.
- SAMEA111437141 has the highest heterozygosity (F -0.053, het_ratio 1.16) with the cleanest allele-balance tails
  (ab_low_tail 0.0064) and ordinary homozygote reads: biological (mixed ancestry, above), not mixture.
- The lower-depth SAMEA111437133 and SAMEA111437143 (34-35x) and SAMEA111437128 show more skewed heterozygotes
  (ct_skew_fraction 0.09-0.11) but the lowest binomial deficit (ab_mid_def 0.020-0.025): depth, not damage. Ti/Tv of
  heterozygotes is 2.57-2.70 throughout; no C>T excess among private or skewed calls (fresh muscle tissue).
- SAMEA111437142 has the second-highest ab_shift (0.0105) with SAMEA111437134 as top partner; they are the closest
  non-Bulgarian pair (KING 0.018), which explains a directed shift, and its homozygote reads are ordinary.

## Kinship calibration (DEC7, DEC8)

Primary panel: 38 autosomes from P1 Table 2; Z (OX596297.1) separate; MT organellar. Of 91,493 QC SNPs, 79,172 pass
site filters; every pair has 76,988-77,686 jointly called sites and every bird 14 scorable partners. `plink.king` agrees with our raw recomputation
(median difference 0.0055).
- Distribution (kinship.html): three regional blocks. Within Bulgaria filtered KING 0.045-0.055 (128, 132, 133, 139)
  and -0.085 to -0.13 with the inbred SAMEA111437129; within the four non-inbred Austrians -0.036 to 0.002; the two
  wild Slovaks 0.018; between regions about -0.09 to -0.25. No pair comes near first- or second-degree values.
- Bulgarian pairs: KING-robust within a small, isolated population is raised by background kinship. Re-estimated
  against a Bulgarian-only allele-frequency background (`kinship.py --background`, members SAMEA111437128, -129,
  -132, -133, -139), k0 for the four highest pairs is 0.88-0.96 (unrelated 1, second degree about 0.5, first degree
  0.25 or less); no pair stands out from the others. Recorded as unrelated or distant.
- Depth sensitivity: dp6_gq20 and dp10_gq20 change KING by at most 0.0007; transversion-only values move by up to
  0.032 in either direction with no change of ranks that matters.
- Whole-row shifts: none beyond the inbreeding effect on SAMEA111437129 and SAMEA111437135 (median KING -0.46,
  -0.33). The whole panel gives the same picture.
- Recorded link (DEC8): both hatching-station juveniles carry relationship "Halfsibling?". Their pair (KING -0.084,
  IBS0 0.043, k0 1.14) is no closer than either is to the wild Slovak adults (KING -0.043 to -0.084, k0 1.00-1.27),
  and the same holds at tv, strict, dp10 and gatkonly settings (-0.068 to -0.099). Half siblings would show about half
  the opposite homozygotes of unrelated birds. KING-robust is depressed by their different ancestry, so a distant tie
  cannot be excluded; a second-degree one is not supported. `unrelated or distant`, moderate confidence, no cohort
  effect (neither bird is a candidate).
- Sex check of the panel: Z relative depth is 0.54 in SAMEA111437131 and SAMEA111437142 and 0.92-0.97 in the rest, so
  two females (ZW) and 13 males, matching a ZW system with Z represented in a male assembly. The females' Z
  "heterozygotes" are mostly allele-skewed (W gametolog cross-mapping). Sex is unrecorded in every BioSample; no
  `sex.tsv` was written.
- No identifiers are shared between records; no duplicates.

## Species identity and structure

All records name Tetrao urogallus only. Report PCA (50,984 sites, all 15 fitted): PC1 (17.4%) separates Bulgaria;
PC2 (10.6%) separates Austria from the Slovak birds with SAMEA111437141 between; PC3 (8.0%) isolates the inbred
SAMEA111437135; PC4 (6.9%) separates SAMEA111437131 and the Swedish bird from the two wild Slovaks. The GenomeArk PCA
agrees (Sweden on its PC3). This is ordinary population structure among the regions sampled; no bird is divergent
beyond it and none needs a hybrid or other-species flag.

## Default cohort (DEC11)

Candidates: the 13 wild adults (all pass, no DNA quality concern, no genome sample, no hybrids, filtered F well below
0.90, at least 14 scorable partners each). No `separate` links. Selected: all 13 (Balkans 5, Alps 5, Western
Carpathians 2, Sweden 1). The two captive juveniles are not candidates. Limitations: tiny per-region samples, and the
Bulgarian birds share elevated background kinship; SAMEA111437140 is included with its DNA quality note.

## Populations (DEC12)

Four populations, from the genetic structure above and the regional groups that P3 recovers across Europe at K = 5
("Alps, Balkans, Carpathians and western boreal zone"): Balkans (Rhodope, 5), Alps (5), Western Carpathians (2 wild
Slovak birds), Western boreal (Sweden, 1). Bulgaria is by far the most distinct; the Alps-Carpathians split is weaker
(between-region KING about -0.12; P2 plotted Slovakia and Austria together) and analysts may merge them. The two
captive juveniles are left unassigned: their stock's origin is unknown and SAMEA111437141 is genetically intermediate.
Membership changes no QC or cohort call.

## Independent review

A Fable reviewer, given the records, web sources, diagnostics and the rules but not my answers, read three questions
(read-only):
1. Hatching-station juveniles: `captive`, `type_basis = record`, kind note `captive breeding programme` (or
   `hatchery (conservation)` if not relying on the Krásná link); wild-collected eggs hypothetical; "Halfsibling?" not
   supported genetically. Expected a careful human might prefer `captive (possible)` because the egg origin is not
   stated and the facility link crosses a country mismatch. Adopted (see Sample type).
2. The 13 adults: `wild`, `record`, about 90%. Agreed.
3. SAMEA111437140: pass with notes, about 80%, mechanism carry-over matching SAMEA111437135 at about 0.8% of reads;
   effect removed by standard filters. Agreed; I reproduced its donor analysis in `investigations/donor_check.py`
   before citing it. It found nothing warranting a note or concern in the other 14 birds. Agreed.
No disagreement remains. Open questions for a human: none required; the most likely challenge is DEC3
(`captive` vs `captive (possible)`), which does not change the cohort.

## Sign-off

- Date 2026-12-22, reviewer v2-b77, baseline commit d429668.
- Sources checked: congen-metadata records (BioSamples, runs, BioProject, reviews.json, pipeline QC), ENA project,
  run report, experiment and parent specimen records (D1, D2), Nominatim geocoding (D3), Czech web sources on the
  Beskydy rearing station (D4, D5), the genome note (P1), the reuse paper P2 and preprint, and P3 for population
  structure. Europe PMC, PubMed, Crossref and bioRxiv searches are listed in `bioprojects.tsv`.
- Gaps: no source paper exists for PRJEB58761 (`none found`), so sampling methods (hunted, found dead) are
  unknown; the identity of the hatching station is inferred; SAMEA111437135's exact locality is unresolved;
  P2's supplements were not downloaded (not needed). Klinga et al. 2015 and 2020 were not obtained (bot check,
  paywall) and are not candidate sources.
- Independent check: Fable review of sample types and DNA quality, recorded above; no outstanding review need.
- Counts: sequenced 15; QC pass 15; passing wild 13; candidates 13; selected 13.
- Open decision IDs: none.
- Validation: 0 errors, 0 warnings (`python3 src/validate.py tetrao-urogallus`).
- Report: generated and inspected: 15 sequenced, 15 individual WGS, 15 pass QC, 13 wild (2 captive), 13 eligible, 13 in
  the default subset; five collection rows (four wild regional groups and the captive juveniles), 12 settled agent
  decisions and none open; QC shows no failures and SAMEA111437140 as pass with notes; map (3 birds without
  coordinates), PCA, heterozygosity and relatedness figures with corrected captions; three grouped attention checks.
