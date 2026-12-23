# Judgement calls: ovis-canadensis (bighorn sheep)

Fresh review by v2-b71 on 2026-12-22, from baseline commit d429668. Decision IDs refer to `decisions.tsv`. Source keys refer to `sources.tsv`, and reading notes are in `papers_notes.md`.

The sheet has 17 samples:

| BioProject | samples | what they are | outcome |
|---|---|---|---|
| PRJNA277231 | 6 | pooled-DNA libraries from Kardos et al. 2015 (P3) | fail as pools |
| PRJNA764308 | 6 | individual bighorns from Chen et al. 2021 (P1) | the default cohort |
| PRJNA160933 | 3 | individual bighorns from the International Sheep Genomics Consortium (ISGC), sequenced at Baylor in 2012 | origin unknown |
| PRJNA399410 | 1 | Zoonomia genome animal (P2) | origin unknown |
| PRJNA512907 | 1 | DNA Zoo fibroblast culture | origin unknown |

None of these is the mapped reference animal (a bighorn × Polypay F1 fetus, P4) or one of its parents.

## Sources

### PRJNA277231 source (sample_match, DEC3)

- **Question.** Which paper generated the six pooled libraries of PRJNA277231?
- **For P3 (Kardos et al. 2015, Molecular Ecology):**
  - Its abstract describes whole-genome resequencing of "wild Rocky Mountain bighorn sheep" for "signatures of directional selection (i.e. selective sweeps)" (D1). The BioProject states the same aim.
  - P3 authors include three CSIRO staff (Bunch, McWilliam, Kijas). The project was submitted by CSIRO, and McWilliam is the BioSample contact.
  - Grand Teton National Park and Wyoming Game and Fish authors and funders match the Grand Teton and Whiskey Basin pools.
  - The SRA design text is a methods paragraph pasted with manuscript line numbers ("50 ul of 127 pooled DNA was sheared").
  - The runs were released September to November 2015. P3's Dryad VCFs were released 2015-10-08 and the paper appeared in November 2015.
- **Against.**
  - P3 itself was not obtained (paywall, bot checks), so its data statement and sampling table are unread.
  - The abstract's ">50-fold coverage" cannot be matched to per-pool volumes, which are 47-143 Gb of sheet runs per pool.
  - No other candidate was found.
- **Call.** `sample_match`, moderately high confidence. The pools fail QC regardless, so nothing in the cohort depends on this link.

### PRJNA399410 source (sample_match, DEC4)

- **Question.** Did P2 (Zoonomia 2020) generate run SRR11431894?
- **For.**
  - P2 Supplementary Table 1 names BioSample SAMN07678102 (O. c. cremnobates, provider San Diego Zoo, sequenced at the Broad) and assembly GCA_004026945.1, at DISCOVAR coverage 25.2.
  - The run is the 2x250 PCR-free library "for Discovar de novo assembly". Its 64.96 Gb is 25.3x of the 2.57 Gb assembly.
  - The project is a child of "200 Mammals" (PRJNA312960).
- **Against.** P2's data statement points to Supplementary Table 1 and NCBI generally, without the BioProject or run accession.
- **Call.** `sample_match`, high confidence.

### No paper found: PRJNA160933 and PRJNA512907

- **PRJNA160933 (ISGC).**
  - The SRA experiments carry a Toronto-agreement pre-publication statement. The BioProject record does not, so the status is `none found` rather than `unpublished` (see `proposals.md`).
  - Both candidate ISGC papers were read and rejected: P5 (main text; its supplements were not obtained) and P6 (full text and supplements).
- **PRJNA512907 (DNA Zoo).** The project's linked papers concern other taxa. The DNA Zoo bucket and website hold nothing for this sample.

## Pool-seq: SAMN03387928, SAMN03387929, SAMN03387930, SAMN03387931, SAMN03387932, SAMN03387933 (DEC2)

- **Evidence.**
  - Each BioSample description reads "Pooled DNA from N animals collected at <site>" (N = 8-11), and each record carries a `pool id`.
  - The design text describes one TruSeq library from "pooled DNA".
  - Both sheet runs of each sample are the same library.
- **Call.** `pool_seq = yes`, so all six fail. High confidence; the independent reviewer agreed.
- **Other QC on these samples.** Reviewer 1's accepted het_f proposal is the only counted call, so criterion 3 is not met. Their excess-heterozygosity flag is listed as `below bar`. The pools are excluded from kinship (`kinship/excluded.tsv`).
- **Joint VCF.** The pools are 35% of the joint VCF. `kinship.py` therefore drops INFO/ExcessHet and uses the cohort's summed FORMAT/DP for the site depth filter (POLICY 45, 55).
  - The GATK hard filters alone remove 7.2% of sites.
  - The `gatkonly` and `site` settings give the same pair ranking as `filtered` for the leads below. KING of SAMN21500166-SAMN21500168 is 0.146 (site), 0.151 (gatkonly) and 0.134-0.152 across all settings.

## Sample type

### SAMN21500164, SAMN21500165, SAMN21500166, SAMN21500167, SAMN21500168, SAMN21500169: wild (possible) (DEC5)

- **What P1 says.**
  - P1 sequenced these six "in this study" and lists each with sampling point 47.37, -114.26 (western Montana, inside the native range), category "Wild type" and collector David W. Coltman.
  - The BioSamples add `strain` "Wild sheep", blood, and an age of "12 months" for all six.
- **For wild.**
  - Field coordinates in the native range.
  - A wild-sheep population geneticist as collector.
  - Nothing mentions captivity.
  - Five of the six form one herd-like cluster.
- **Against an unqualified wild.**
  - P1 never describes the sampling.
  - Its "Wild type" column is a taxon class set against "Native breed": every wild-species row has it, including European mouflon sampled in Finland, outside their native range.
  - The coordinates are one point per species group, and several group points are town centres.
  - The identical age and sex for all six look templated. Two of the six are female by genotype, although the table, which says sex came from Plink sexcheck, calls them male.
  - A held or enclosure herd at that point cannot be excluded from the sources.
- **Call.** `wild (possible)`, judgement, moderate confidence. The independent reviewer reached the same answer independently. The default cohort is the same under `wild`.

### SAMN01000746, SAMN01000747, SAMN01000748: unknown (DEC6)

- **Sources checked.** BioSample, SRA, BioProject, ISGC run3 metadata (D4), and searches for an ISGC paper.
- **What they say.** Only "Sheep breed Ovis canadensis" and "blood". The consortium's curated metadata gives origin "unknown".
- **Genetics.**
  - In both the pipeline PCA and the report PCA, these animals fall among the Rocky Mountain samples. In the pipeline PCA, SAMN01000747 is near the Wyoming pools.
  - Genetics cannot set a type or a place (SPEC 6.1, POLICY 9). Bighorn are also held in zoos and research herds.
- **Call.** `unknown`, record basis, moderate confidence. The independent reviewer agreed. This removes three animals from the default cohort.
- **What would change it.** A record from the ISGC (Kijas, McEwan or Worley) or Baylor stating where the blood came from.

### SAMN07678102: unknown (DEC7); the independent reviewer preferred captive (possible)

- **Evidence.**
  - Zoonomia (P2) classes every genome's birth population as wild, captive or unknown. For this animal it says "unknown" (Supplementary Table 3).
  - The record names only the San Diego Zoo Institute for Conservation Research as provider, with Frozen Zoo number KB11339, adult male.
- **Reviewer's view.** The independent reviewer read "zoo-provided, birthplace unrecorded" as the SPEC definition of `captive (possible)`.
- **Why the call stands.**
  - SPEC 6.1.1 reserves `captive (possible)` for an animal held in captivity whose birthplace is unrecorded. Nothing shows this animal was held at the zoo, since the Frozen Zoo also banks samples from wild animals.
  - To test this I tabulated P2's own classes for the 61 genomes the San Diego Zoo provided (`investigations/zoonomia_provider_population.py`): 36 captive, 19 wild, 5 unknown. Provision by the zoo therefore does not imply a zoo-held animal. The authors, who knew the provider, still chose "unknown".
  - POLICY 54 makes a biobank accession a provider with no origin unless documented context favours one. None does here.
- **Call.** `unknown`, paper basis, moderate confidence. Either reading keeps the animal out of the default cohort.

### SAMN37320017: unknown, cultured cells, not a long-term cell line (DEC8)

- **Record.** "primary fibroblast CL" from the T.C. Hsu Cryo-Zoo (a cell collection), collected 1977-03-28, `geo_loc_name` "missing". There is no paper. Type is `unknown` under POLICY 54. The independent reviewer agreed and named `captive (possible)` as the alternative if a 1977 biopsy implies a zoo animal; nothing in the sources says so.
- **Long-term cell line?** No (POLICY 29). No source calls the culture immortalised or continuous, and the genotypes show no culture damage:
  - autosomal depth is even across chromosomes (relative depth 0.92-1.00);
  - allele balance is ordinary (ab_mid 0.82, the highest in the cohort);
  - ab_mid_def is 0.045.
  - Chromosome 4 (CM090649.1) has low heterozygosity (0.055 against a median of 0.129), which fits a long run of homozygosity as well as loss of heterozygosity. One chromosome is not culture damage.
- **Result.** It passes with `flag: DNA from cultured cells`.

## Location of the PRJNA764308 bighorns (DEC12)

- **The point.** P1's table gives 47.37, -114.26 for each of the six, with country "America". The country is read from the coordinates (USA), because the same table also gives "America" for thinhorn sheep at 64.28, -135, which is in Yukon, Canada.
- **Checks (POLICY 52).**
  - The point is on land in the native range and is not a named town.
  - The table's group points are sometimes town centres: argali at Kashgar, snow sheep at Yakutsk.
  - SAMN21500165 shares the point but is genetically apart from the other five.
- **Conclusion.** The point is a group reference, not an animal-level capture site. It is kept with that caution in `location_notes`, basis `paper`. No region or place name is added beyond the country.

## Kinship calibration (DEC1)

- **Cohort.** 11 individually sequenced animals on the autosomal primary panel: 26 chromosomes, 84,214 filtered sites.
- **Background.** Within the five clustered PRJNA764308 animals (about 18x), unrelated pairs have filtered KING -0.014 to 0.028, IBS0 0.026-0.032 and k0 0.88-1.05.
- **Structure.** Every other pair is strongly negative and reflects population or subspecies structure, not unrelatedness:
  - SAMN21500165 with the other five: -0.23 to -0.29.
  - ISGC animals with each other and with the others: -0.17 to -0.46.
  - Desert bighorns with everyone: -0.59 to -1.05.
  - So relationships between groups cannot be resolved. None is suggested.
- **Background re-estimation.** I reran `kinship.py --background` with allele frequencies from the six PRJNA764308 animals (and, separately, the five clustered ones). k0 of the two related pairs barely moved: 0.409 and 0.416 for SAMN21500166-SAMN21500168; 0.607 and 0.617 for SAMN21500167-SAMN21500168.
- **Whole panel.** Whole-panel values match the primary ones. KING is 0.150 and 0.098 for the two related pairs.
- **Row shifts.** No whole-row shift beyond structure.
- **Scorable partners.** Every sample has 10 scorable partners, so no `insufficient kinship information` flags.
- **Limits.** Within-group relationships can be judged only for PRJNA764308. The ISGC animals (about 10x, structured) and the two desert animals have no group mates of comparable background.

### SAMN21500166 and SAMN21500168: more distant relative, record (DEC9)

- **Measures.** Filtered KING 0.1455; IBS0 0.0123 (965 opposite homozygotes on 78,626 joint sites); k0 0.41; heterozygote concordance 0.43 against 0.34-0.37 in the background.
- **Stability.** dp6 0.1455, dp10 0.1456, transversions 0.1466, whole panel 0.150.
- **Parent-offspring?** Excluded: IBS0 is about 40% of background, not near zero, and 933 opposite homozygotes remain at dp10.
- **Full siblings or second degree?** Full siblings expect KING about 0.25 and k0 0.25. Second degree expects 0.125 and 0.5. Both measures sit nearer second degree.
- **Call.** `more distant relative`, cohort_effect `record`, moderate confidence. A low-sharing full-sib pair is the remaining alternative, and the independent reviewer named it too. The reviewer still agreed on a weaker tie.

### SAMN21500167 and SAMN21500168: more distant relative, record (DEC10)

- **Measures.** KING 0.107, IBS0 0.0182, k0 0.61. This fits second to third degree.
- **Family check.** SAMN21500166 and SAMN21500167 are at background (0.028). So SAMN21500168 links two otherwise unrelated animals; this is not a sibling trio.
- **Call.** `record`. One animal with two weaker ties is not an over-sampled family, so no thinning (POLICY 41).

### Sex (DEC13)

- **Conflict for SAMN21500166 and SAMN21500168.** P1 records all six as male, noting the sex was inferred with Plink sexcheck. On the X (CM090947.1), these two have heterozygous fractions of 0.215 and 0.203, relative depth 0.83 and 0.95, and about 75 Y calls. The four others have X heterozygous fractions of about 0.025, relative depth about 0.47 and about 315 Y calls.
- **Corroboration.** Their whole-panel F does not rise when the X is added, while the males' F does.
- **Handling.** I kept the paper's sex in `kinship/sex.tsv` and recorded the conflict in `attention`. A sex-associated anomaly alone changes no label and implies no swap (SPEC 7.1).
- **ISGC animals.** No sex is recorded. Their genotypes look male for SAMN01000746 and SAMN01000748 and female for SAMN01000747.

## DNA quality (DEC11)

### PRJNA764308 animals

All six are ordinary on every diagnostic:

| diagnostic | range |
|---|---|
| ab_mid | 0.77-0.79 |
| ab_mid_def | 0.03-0.04 |
| ab_low_tail | 0.017-0.021 |
| hom_mixed | 0.0002-0.0003 |
| private_ab_out | 0.02-0.04 |
| het_ratio | 0.85-1.03 |

SAMN21500165 has filtered F 0.21 (others 0.05-0.07) and het_ratio 0.85. Its allele balance is ordinary, and it is distant from the other five (KING -0.23 to -0.29). That points to a different herd or inbreeding, not DNA quality. Pass.

### ISGC animals (SAMN01000746, SAMN01000747, SAMN01000748)

- **Observation.** At DP 15 or more they show ab_mid_def 0.15-0.16 and low tails of 0.047-0.057.
- **Depth confound.** At their median depth of 9, DP 15 or more covers only sites at 1.7-3 times the median, where collapsed repeats concentrate imbalance. `investigations/ab_depth_matched.py` repeats the comparison in windows centred on each sample's own median depth:
  - the deficit is 0.076-0.093 against 0.039-0.054 for PRJNA764308;
  - at the same absolute DP 8-12, the ISGC samples (0.089-0.109) look better than the PRJNA764308 animals at that depth (0.10-0.16).
- **Shape.** The broadening is modest, skewed toward the reference allele (low tail about three times the high tail) and shared by all three 2012 libraries with 101-bp reads.
- **Prediction for mixed DNA, and the test.** Mixed DNA would predict other-allele reads at homozygotes. hom_mixed (0.0003-0.0005), vis_homref and c_hom are ordinary.
- **Damage screen.** Within each sample the C>T skew fraction matches the other classes, and the transition share among skewed heterozygotes is 0.69-0.71 against 0.68-0.70 in PRJNA764308. Transversion-only heterozygosity changes by less than 0.004.
- **Call.** Pass with a `DNA quality note`, not a concern. Nothing suggests the calls are unreliable for ordinary use, and the pattern fits shorter reads and reference bias.

### SAMN07678102

- **Observation.** Broader balance than the other animals at similar depth: ab_mid 0.71 and ab_mid_def 0.11 at DP 15 or more; 0.125 in its median-depth window. P2 also measured its allelic balance above its median (0.328, median 0.228) but under its 0.36 exclusion limit.
- **Checks.** Homozygote diagnostics, ab_shift, private and shared tails, and the substitution spectrum are ordinary.
- **Call.** Pass with a `DNA quality note`.

### No regional check

No concern or judgement failure was considered, so no regional check was needed (SPEC 7.1). No GenomeArk follow-up (SPEC 3.1) was used.

## Species identity

- **SAMN01000746 relabel.** Its SRA experiment was corrected from "CHU1". A real Churra sample, OARI_CHU1 (SAMN01000796), exists in the same project.
- **Genetics fit bighorn.**
  - KING with the PRJNA764308 bighorns is -0.30 to -0.34 filtered, close to the other ISGC animals.
  - Its hom-ALT rate (0.132, cohort 0.110-0.140) and private sites (2,682, cohort 1,070-6,217) are within range.
  - A domestic sheep mapped to the bighorn reference would stand far outside the cohort.
- **Subspecies.** The two desert bighorns (`recorded subspecies: nelsoni`; cremnobates per P2) are strongly differentiated, as subspecies of the focal species. This is ordinary structure, so they get no `genetically divergent` flag.
- **Other species.** None.

## Default cohort (DEC14) and populations (DEC15)

- **Candidates.** The six passing `wild (possible)` PRJNA764308 bighorns. There are no `separate` links, so all six are selected.
- **Coverage limit.** Five of the six are one herd-like cluster sampled at one point. SAMN21500165 is from a different, unidentified group.
- **The usable set.** Six from western Montana. The 58 animals in the pools and the three ISGC animals with unknown origin add nothing to it.
- **PCA.** The report PCA fits all 11 passing animals: PC1 21%, PC2 13%.
- **Populations.**
  - Rocky Mountain bighorn (the PRJNA764308, ISGC and pooled samples) against Desert bighorn (the two subspecies samples), separated on PC1.
  - Within the Rocky Mountain group, herds are differentiated: PC2 separates SAMN01000746, SAMN01000748 and SAMN21500165, and PC4 separates SAMN01000747. This is recorded as residual structure.
  - The ISGC animals are assigned on genetics alone. This does not touch provenance.

## Independent review

A Fable reviewer read the rules and evidence without seeing my answers. Its readings by question:

| question | reviewer's reading | agreement |
|---|---|---|
| pool-seq | yes, high confidence | agrees |
| ISGC type | unknown, moderate | agrees |
| PRJNA764308 type | wild (possible), moderate | agrees |
| SAMN37320017 type | unknown, moderate | agrees |
| SAMN37320017 long-term cell line | not one, high | agrees |
| SAMN21500166-SAMN21500168 | more distant relative, record, moderate; noted a low-sharing full-sib pair cannot be fully excluded | agrees |
| SAMN21500167-SAMN21500168 | more distant relative, moderate-high | agrees |
| SAMN07678102 type | captive (possible) | disagrees |

- **The disagreement.** I kept `unknown` after the provider tabulation above. Neither reading changes QC or the cohort.
- **Additional facts the reviewer supplied:**
  - the Plink sexcheck note in P1;
  - the Churra OARI_CHU1 record;
  - the female-looking X and Y genotypes. I had found these independently.

## Gaps

- **P3 not obtained.** Kardos et al. 2015 (paywall and bot checks). Expected to settle herd composition, years, translocation history and the data statement for the pools. No cohort effect, because the pools fail.
- **ISGC origin unknown.** No source describes where the three animals came from. A provider record could make them eligible.
- **P5 supplements.** Not obtained (a PMC proof-of-work page). Unlikely to concern bighorn.
- **DNA Zoo.** No metadata beyond the BioSample.

## Sign-off

- **Date and reviewer.** 2026-12-22, v2-b71.
- **Baseline.** Commit d429668. Fresh review under SPEC 0.2 with POLICY rulings 1-55.
- **Sources checked:**
  - P1 (full text and Supplementary Data 1), P2 (full text and Supplementary Tables 1 and 3), P4 (preprint, for the panel), P5 and P6 (rejected candidates);
  - the P3 abstract and grants (D1) and Dryad record (D5);
  - ENA and SRA run and experiment records (D2), BioProject records (D3), ISGC run3 metadata (D4), NCBI assembly reports (D6);
  - the DNA Zoo bucket and website.
- **Missing paper.** P3 (Kardos et al. 2015).
- **Independent check.** Fable reviewer on pool-seq, all sample types, the cell-line question and both relative pairs. It agrees except on SAMN07678102 (captive (possible) against my unknown; no effect on counts). No outstanding review need beyond a human reading DEC5-DEC7.
- **Counts:**

  | stage | count |
  |---|---|
  | sequenced | 17 |
  | QC pass | 11 (6 pools fail) |
  | passing wild or wild (possible) | 6 |
  | candidates | 6 |
  | selected | 6 |

- **Open decisions.** None.
- **Validation.** `validate.py` reports 0 errors and 0 warnings.
- **Report inspected** (`report.html`, `papers.md`):
  - The usable-count chain reads 17 sequenced, then 11 individual WGS (6 pools removed), 11 passing QC, 6 wild or possibly wild (5 unknown), 6 eligible and 6 selected.
  - Collections are listed by source paper, with P3 shown as not obtained.
  - 15 settled decisions, none open.
  - QC lists the six pool-seq failures and the cultured-cells flag.
  - The PCA fits 11 animals (PC1 20.8%, PC2 12.7%).
  - The relatedness, heterozygosity (11 of 17 with filtered F) and map figures render. The map has one shared point and lists the 11 samples without coordinates.
  - The populations table and the notes for reanalysis (A1-A6) are present.
