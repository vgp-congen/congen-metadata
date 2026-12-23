# Calls: Trachurus trachurus (Atlantic horse mackerel)

Fresh review under SPEC 0.2, 2026-12-22, v2-b85. Twelve sheet samples: eleven pool-seq samples from P1
(PRJNA957442) and the genome individual fTraTra1 (SAMEA7524436, PRJEB42236, P2). No answer in `samples.tsv` has
basis `judgement`; the calls below are the ones a reader should be able to check.

## Pooling

Question: are SAMN34252018-SAMN34252028 individuals or pools? (DEC3)

Evidence: P1 2.2, "DNA pools were prepared by mixing equal amounts of DNA of 30–96 individuals collected in close
spatial and temporal proximity (Table S1)", sequenced as "a single-barcoded library prepared from a mixture (pool) of
DNA of individuals". Each BioSample has `sample_type = pool` and `number_of_individuals` equal to the P1 Table 1
sample size (30-96); each has one sheet run named `<pool>_SH-2275`. P1 genotyped individual fish only with small SNP
panels, not in this project. Nothing points the other way.

Call: `pool_seq = yes` for all eleven, high confidence. They fail QC (`pool-seq`) and `kinship.py` excludes them
(`kinship/excluded.tsv`). Their pipeline F (−0.43 to −0.60) and their reviewer flags are recorded but not reviewed
further. The data type is `WGS` (whole-genome pool-seq; SPLAT libraries for NPT2 and SPT2, still shotgun).

## Data type

Question: what library is SAMEA7524436's only sheet run, ERR6002554? (DEC4)

Evidence: the run belongs to experiment ERX5643310 (D1 run report and run XML), whose
`LIBRARY_CONSTRUCTION_PROTOCOL` is "Chromium genome"; P2 Table 1 lists ERX5643310 among the "10X Genomics Illumina"
raw data, and P2 Methods describe "10X Genomics read cloud sequencing libraries". Evidence is specific to this run's
experiment (POLICY 11). One run, so no mixture of preparations.

Call: `WGS: 10x`, note `10x`, high confidence. Effect on criterion 3: the 10x exception removes only missingness and
heterozygosity reasons, so REV2's fail "outlier in PCA and kinship analysis" still counts (PCA). It is the only
counted call (REV1 made no call and no proposal for this sample), so criterion 3 is not met.

## Sample type

Question: where did the fish come from? (DEC5)

- Pools: P1 2.1, "collected opportunistically between 2015 and 2017 through existing fishery surveys, fisheries
  targeted to horse mackerel, and as bycatch". Each pool is matched to its BioSample by Pool ID, position, year and
  size. Fish caught at sea; no source mentions farming, holding or release. `wild`, `type_basis = paper`.
- SAMEA7524436: P2 Methods, "collected in January 2017 from near Marchwood Power Station in Southampton Water"; the
  BioSample gives the same site and date, habitat pelagic, adult. `wild`, `type_basis = paper` (the independent
  reviewer would use `record` with the paper supporting; both sources say the same, and the paper describes the
  capture event, so `paper` is kept).

No credible alternative origin for either group, so no `(possible)`.

## Provenance

Pools take the position given by the BioSample `lat_lon`, which equals P1 Table 1 (`location_basis = record`). P1
Table S1 shows that six pools combine several hauls (DEC12): WIE2 (two hauls 50.20 N and 53.93 N), NOS2 (three, within
about 25 km), SPT2 (two, about 25 km apart), NAF (ten, 17.10-20.50 N off Mauritania), NES (five) and MED (five). For
these the hauls are listed in `location_notes` and the point is described as the pool position, not a capture point.
For WIE2 (SAMN34252019) and NES (SAMN34252027) the pool position matches none of the hauls; it is kept as the
submitters' position for the pool and flagged in `attention`. No correction stands out and the pools fail QC, so the
choice changes no count. Place names follow the record `geo_loc_name` (for example `Ireland: west`,
`North Sea: south`).

SAMEA7524436: `United Kingdom: Southampton Water`, 50.9016, −1.4408 from the BioSample, confirmed by P2.

## Panel

`kinship/panel.json` uses `nuclear` mode (DEC10): chromosomes 1-24 (LR991628.1-LR991651.1) primary, no sex-linked
sequence, LR991652.1 (MT) organellar. P2 calls the 24 scaffolds "autosomes" by synteny numbering only; the specimen's
sex is unknown and no source read describes sex determination in T. trachurus, so the absence of a sex chromosome is
a lack of information. MT has no SNP in the QC VCF (it is in the header). With one individual of unknown sex nothing
could be checked by sex; per-chromosome depth, heterozygote rate and missingness for SAMEA7524436 are uniform across
the 24 chromosomes (`chromosome_stats.tsv`: relative depth 0.875-1.0, raw het rate 0.21-0.26, missing rate
0.15-0.18).

Filters (`filters.md`): 11 of 12 joint-VCF samples are pools (92%), so INFO/ExcessHet is not applied and the site
depth filter uses the cohort's summed FORMAT/DP (POLICY 45, 55). The GATK hard filters alone remove 33.5% of sites
(computed by the caller over the pool-dominated VCF). With a cohort of one, comparing `gatkonly` and `site` with
`filtered` has no pairwise use; for the single sample, filtered het rate 0.416 against raw 0.235 and gatkonly 0.334.

## Kinship

Species calibration (DEC7, POLICY 25; `kinship/kinship.html`): the diagnostic cohort is SAMEA7524436 alone, because
all eleven other samples are pools. There are no pairs, no scorable partners and no relationships to resolve.
SAMEA7524436 gets `flag: insufficient kinship information` (no partner with finite filtered KING). This leaves QC
unchanged. Nothing about identity can be tested genetically, and no record suggests a second sample of fTraTra1 on
the sheet.

The genome-individual call (DEC6) is supported by records (`sample derived from` SAMEA7524396, the reference
BioSample; same specimen id SAN0001273 and ToLID fTraTra1) and is consistent with the genotypes: 20 homozygous-ALT
calls among 20,837 filtered calls (0.001), as expected for the animal the reference was built from (POLICY 38).

### Pool pairs

PLINK KING between every pair of pools is 0.31-0.38, and REV1 accepted the tool's `king:duplicate` proposals for six
pools and `king:relative-first` proposals for four (REV2 rejected all of them). Genotype calls on pooled DNA are
heterozygous at most variable sites (pipeline F −0.43 to −0.60), and the values are near-uniform across all 55 pairs.
P1 documents a different set of fish for each pool (different hauls, years and sizes). Every pool already fails as
pool-seq, so a pair outcome would be `not needed`. No pair rows are written (DEC8). PLINK KING between SAMEA7524436 and
the pools is −0.057 to −0.002.

## DNA quality

SAMEA7524436 (DEC9). Fixed criteria: mean depth 19.26, F_MISS 0.163, both pass. Mapping 94.13% and proper pairs
76.54% are lower than the pools' (98-99%, 84-91%), but these are a different library type, read length and
sequencing centre; P3 reports low-level Kudoa (myxozoan parasite) infection of this specimen's muscle, which would
add unmappable reads, but P3 does not say whether the 10x run contains them.

Genotype diagnostics on the primary panel: median genotype DP 8; 20,837 filtered calls; filtered F is −1.0 by
construction (allele frequencies estimated from this one sample) and the SNP panel was ascertained in a
pool-dominated call set, so heterozygosity and F cannot be interpreted. Allele balance at DP ≥15 rests on 701
heterozygotes: ab_mid 0.598, ab_mid_def 0.138, low tail 0.063, high tail 0.020; homozygote other-allele reads are
rare (hom_mixed 0.0011, vis_homref 0.0041). Ti/Tv among heterozygotes 1.38 (skewed 1.29); private-site and damage
comparisons need peers and are empty. There is no comparison group: no other individual exists in this dataset, and
pool-seq allele balance is not comparable. The low-tail share is above binomial expectation for true heterozygotes,
but whether it is ordinary for this library type, depth and panel cannot be judged here. A missing comparison is a
limit, not evidence of a problem (SPEC 7.1 regional table: inconclusive).

REV2 failed this sample as an "outlier in PCA and kinship analysis". The reviewer's PCA and KING compared one
individual's diploid calls with eleven pools, against which any individual stands apart (KING near zero against
pools that are all ~0.35 to each other). One counted fail does not meet criterion 3; `qc_problems` keeps
`below bar: PCA outlier`. The draft proposed the note `flag: PCA outlier`; it is not used, because the outlier position
describes the comparison set rather than this animal, and the flag would tell users something about the sample that
the evidence does not show.

Call: pass, no DNA quality note. The genome individual never enters the default cohort (POLICY 38), so this call
changes no count.

## Populations

DEC11. P1 finds low differentiation (global mean pool-FST 0.007). Within the Atlantic it reports a latitudinal
pattern breaking near mid-Portugal, driven mainly by one 9.9 Mb putative inversion on chr 21 that P1 itself calls a
"latitudinal genetic cline", plus a North Sea signal at seven putatively adaptive loci; Portuguese samples are a mix
of northern and southern types. Under POLICY 42 a gradient can be one group and a split should not rest on one
region, so the ten Atlantic pools form one population, `Atlantic`, with that internal structure described. The
western Mediterranean pool (MED) differs from all Atlantic pools genome-wide (pool-FST 0.010-0.012), the largest
difference in P1, and is its own population; P1 notes it may be a mix of Atlantic and Mediterranean fish, which is
stated in the evidence. P1's own five "distinguishable genetic groups" are a finer published alternative; a human
preferring them would split `Atlantic` into North Sea, west of Ireland to northern Portugal, southern Portugal and
north Africa. SAMEA7524436 (Southampton Water) is not in P1 and has no comparable genetic data, so it is unassigned.
All assigned samples are pools.

## Default cohort

DEC13. Twelve sequenced; eleven fail as pools; the one passing wild sample, SAMEA7524436, is the genome individual
and is never a candidate (POLICY 38). `unrelated.tsv`: 0 candidates, 0 selected. This is a completed empty set, not
a pending one: the dataset holds no individual wild genome other than the reference animal.

## Report PCA

Not selected. After excluding the pools only one sample could be fitted, below the three the report PCA needs
(SPEC 11.1). Figures: `map` and `qc`.

## Independent review

A separate reviewer (Fable), given the rules and sources but not these answers, read the same evidence:

- Pooling: all eleven `pool_seq = yes`, none an individual, high confidence. Agrees.
- Data type: SAMEA7524436 `WGS: 10x` from the run-specific ENA protocol and P2 Table 1; pools `WGS`. Agrees.
- Sample type: `wild` for all twelve, no `(possible)`. Agrees; it would give SAMEA7524436 `type_basis = record`
  with the paper supporting (kept `paper`, see above).
- Reviewer counting: criterion 3 not met for any sample; the pools fail only through pooling. Agrees.
- Genome sample and cohort: SAMEA7524436 is the genome individual; default cohort empty. Agrees.
- Populations: "at most one Atlantic group of 10 pools with MED separate or unassigned (moderate-to-low
  confidence)", noting the north-south split rests on one region; SAMEA7524436 unassigned. Consistent with the call
  (MED kept separate).
- Other flags it raised, all recorded: NPT2 and SPT2 excluded by the authors (notes on SAMN34252024 and
  SAMN34252025); composite pools and the WIE2 position (DEC12); NPT2 48 vs 47 fish and MED dated 2018; NAF GC and MED
  mapping quality in P1 Table S6 (papers_notes.md); Kudoa infection of the genome specimen (note on SAMEA7524436);
  assembly version .1 in P1 vs .2 here; P1 coverage 25.7-46.3× vs pipeline 69-122×.

No disagreement on any consequential call.

## Sign-off

- Date 2026-12-22; reviewer v2-b85; baseline commit d429668 (fresh review under SPEC 0.2, POLICY rulings up to 55).
- Sources checked: P1 (Fuentes-Pardo et al. 2023, full text and Supporting Information), P2 (Genner et al. 2022
  genome note, full text), P3 (Weber et al. 2025, read as a rejected candidate and for the specimen's parasite);
  ENA run reports and run/experiment XML (D1, D2), NCBI BioProject XML (D3), NCBI Datasets assembly reports (D4);
  Europe PMC accession searches for both projects, their runs, BioSamples, study, assembly and ToLID. No paper is
  missing; no source was paywalled or blocked.
- Remaining gaps: whether the 10x run ERR6002554 carries Kudoa reads (P3 examined the CLR data); the pool positions
  for WIE2 and NES match no haul in P1 Table S1; no individual peers exist, so the genome individual's allele-balance
  diagnostics are uncalibrated and its kinship cannot be assessed.
- Independent check: Fable reviewer on pooling, data type, sample type, reviewer counting, genome sample, cohort and
  populations; no disagreement on any consequential call (see "Independent review"). No outstanding review need.
- Counts: sequenced 12; QC pass 1; passing wild 1; candidates 0; selected 0.
- Open decisions: none.
- Validation: `validate.py` 0 errors, 0 warnings. Material warnings: none.
- Report: `report.html` and `papers.md` generated and inspected (usable count trace 12 → 1 individual WGS → 1 pass
  → 1 wild → 0 eligible (genome individual) → 0 selected; collections, decisions, QC, map, depth/missingness,
  populations, notes for reanalysis and per-sample evidence checked).
