# *Sardina pilchardus* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

**10 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC2](#dec2) | Data type | Are the 34 PRJNA1215307 samples pools of several fish? | settled |
| [DEC3](#dec3) | Data type | What is the data type of SAMEA4809152? | settled |
| [DEC8](#dec8) | Data type | Which paper generated the PRJNA1215307 pool-seq runs? | settled |
| [DEC10](#dec10) | Data type | With INFO/ExcessHet no longer applied and the site depth filter on the cohort's own FORMAT/DP (pools are 79% of the joint VCF), what relationships can the kinship data resolve, and are any supported? | settled |
| [DEC12](#dec12) | Sample type | Under POLICY 49, what sample type applies to the six PRJNA688514 fish bought at fish markets? | settled |
| [DEC13](#dec13) | Sample type | Which passing wild individuals form the default cohort under POLICY 41 and 43? | settled |
| [DEC11](#dec11) | QC or identity | On the rerun statistics and the POLICY 47 diagnostics, what DNA quality outcome does each scorable individual get under POLICY 39? | settled |
| [DEC5](#dec5) | Other | What biological provenance can be given for the six market fish? | settled |
| [DEC14](#dec14) | Other | Which broadest biologically defensible populations can the individuals be assigned to under POLICY 42? | settled |
| [DEC7](#dec7) | Metadata | Which paper generated run SRR20668430 of SAMN29996646? | settled |

## DEC2

**Are the 34 PRJNA1215307 samples pools of several fish?**

Data type · Settled by an agent · 2026-12-20 · Affects PRJNA1215307

Yes: each is a pool of 25 fish (pool_seq yes, fails QC).

**Rationale**  
Direct methods statement plus BioProject description and records

**Evidence**  
P5 Methods; BP(PRJNA1215307); biosamples.tsv sex "pooled male and female"; runs.tsv Pool1-Pool34; calls.md Pools  
Policy 31, 24

## DEC3

**What is the data type of SAMEA4809152?**

Data type · Settled by an agent · 2026-12-20 · Affects SAMEA4809152

WGS: 10x (whole-genome 10x Chromium linked reads; single run).

**Rationale**  
Run-specific method in the source paper; ENA protocol empty

**Evidence**  
P1 Genome sequencing; runs.tsv ERR2719953; D1; calls.md Data type  
Policy 11

## DEC8

**Which paper generated the PRJNA1215307 pool-seq runs?**

Data type · Settled by an agent · 2026-12-20 · Affects PRJNA1215307

P4 (Sabatino et al. 2025, Mol Ecol; not obtained), read through its author version P5; link sample_match.

**Rationale**  
Design, grant, stage counts and population codes match; P5 data statement gives no accession

**Evidence**  
P5; P4 abstract; D2 grant; BP(PRJNA1215307); biosamples.tsv; calls.md PRJNA1215307 source  
Policy 2, 12

## DEC10

**With INFO/ExcessHet no longer applied and the site depth filter on the cohort's own FORMAT/DP (pools are 79% of the joint VCF), what relationships can the kinship data resolve, and are any supported?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMEA4809152; SAMN09664902; SAMN17179014; SAMN17179031; SAMN17179034; SAMN17179037; SAMN17179057; SAMN17179062; SAMN29996646

No pair supports a close relative, more distant relative or same genome. 58,615 panel sites now pass the site filters (40,105 before), so filtered heterozygosity (0.175-0.232) and IBS0 (0.029-0.048) rise for everyone; all 28 scorable pairs keep negative filtered KING (-0.215 to -0.033), with the same picture at dp6_gq20, dp10_gq20, tv and strict. The top pair is between basins (SAMN17179014 Azores - SAMN17179031 Aegean), so ranks track heterozygosity, not kinship or structure. The GATK hard filters alone remove 28.6% of sites (mostly low-frequency sites, het rate 0.06), but leave sample and pair ranks unchanged (pair KING Spearman 0.995 between gatkonly and site, 0.96-0.97 against filtered), so that comparison changes no call. Private sites are spread across samples (3,836-5,202); removing the 5,070 of SAMEA4809152 leaves the other samples' median KING and the top pairs unchanged. First- and second-degree kin and duplicates would be detectable; more distant relationships are not resolvable. SAMN29996646 has no scorable partner.

**Rationale**  
Whole distribution, every row, filter settings and private-site sensitivity runs inspected

**Evidence**  
kinship/filters.md; kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship.py --drop-private-of runs (calls.md Kinship); P3 Table 1  
Policy 25, 34, 41, 45, 55

<details>
<summary>Earlier decisions · DEC1</summary>

**DEC1** · 2026-12-20 · agent  
No pair supports a close relative, more distant relative or same genome: all 28 scorable pairs have negative filtered KING (-0.229 to -0.044), IBS0 0.0099-0.0203, stable at dp6_gq20, dp10_gq20 and transversion-only; the highest pairs are within-site (Aegean, Adriatic) and continuous with between-site pairs. First- and second-degree kin and duplicates would be detectable; more distant relationships are not resolvable with 8 fish from 6 places in 2 basins. SAMN29996646 has no scorable partner.

</details>

## DEC12

**Under POLICY 49, what sample type applies to the six PRJNA688514 fish bought at fish markets?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMN17179014; SAMN17179031; SAMN17179034; SAMN17179037; SAMN17179057; SAMN17179062

wild, type_basis paper. The sources support a capture fishery (P3: "a main target of the purse-seine fleets in Portugal and Spain", "highly exploited species"; P2: declining "capture levels" and fishing quotas; P5: eastern Mediterranean sardines "obtained from local fishermen") and make a farmed origin implausible (P2: captive culture only "promising research possibilities"; no source describes farmed sardine). P3 presents the market fish as samples of the species' range. No credible alternative origin remains, so the (possible) qualifier no longer applies.

**Rationale**  
POLICY 49 market rule applied to the sources' supply statements; Fable independent: wild, paper (about 85%)

**Evidence**  
P3 Background, 2.1, Table 1, Table S1; P2 Introduction; P5 Methods; calls.md Market sardines  
Policy 8, 49

<details>
<summary>Earlier decisions · DEC4</summary>

**DEC4** · 2026-12-20 · agent  
wild (possible), type_basis judgement: sardine supply is capture fisheries and P3 treats them as natural-population samples, but SPEC 6.1.1 makes market purchase of a mostly wild-caught species wild (possible).

</details>

## DEC13

**Which passing wild individuals form the default cohort under POLICY 41 and 43?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMEA4809152; SAMN09664902; SAMN17179014; SAMN17179031; SAMN17179034; SAMN17179037; SAMN17179057; SAMN17179062

All 8 passing wild individuals. No likely first-degree pair, duplicate, extended family, DNA quality concern, divergence or hybrid restriction applies, and no animal has filtered F &gt;= 0.90 (maximum 0.109), so nothing is withheld or pruned; SAMEA4809152 is included with pass with notes. Limitations: two Atlantic Iberian genome fish (one a linked-read library held 17 months before sampling), two West market fish (Azores, Madeira) and four eastern Mediterranean market fish, one or two per site; no Canary or western Mediterranean individual passes, and the 34 range-wide collections are pools.

**Rationale**  
Derived by the rules with no reviewed changes ([DEC10](#dec10), [DEC11](#dec11))

**Evidence**  
unrelated.tsv; sample_qc.tsv; [DEC10](#dec10); [DEC11](#dec11); kinship/samples_stats.tsv; calls.md Default subset  
Policy 14, 41, 43

<details>
<summary>Earlier decisions · DEC9</summary>

**DEC9** · 2026-12-20 · agent  
All 8 passing wild or wild (possible) individuals (no relationship, duplicate, concern or divergence restriction); limitations: 2 Iberian genome fish plus 6 market fish from 4 island or Mediterranean sites, 1-2 per site.

</details>

## DEC11

**On the rerun statistics and the POLICY 47 diagnostics, what DNA quality outcome does each scorable individual get under POLICY 39?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMEA4809152; SAMN09664902; SAMN17179014; SAMN17179031; SAMN17179034; SAMN17179037; SAMN17179057; SAMN17179062

SAMEA4809152 passes with notes; the other 7 pass. SAMEA4809152, the only 10x library, still has the highest heterozygosity (filtered 0.232 against 0.202 in SAMN09664902 and 0.175-0.201 in the market fish; filtered F -0.157; het_ratio 1.23 on 3 peers), genome-wide (above SAMN09664902 on 20 of 24 chromosomes) and also at transversions and under strict filters. At 0.7-1.5x each fish's median depth its balanced (35-65%) heterozygotes are 1.22x and its 20-34% or 66-80% heterozygotes 3.1x those of SAMN09664902, so the excess is partly the broader allele balance of the linked-read library and partly balanced calls. Mixture (ab_shift 0.009, c_hom 0.0040, hom_mixed within range), damage (het Ti/Tv 1.36, C&gt;T skew 0.26) and private-site (5,042 against 5,202) checks are ordinary, and P5 reports southern Iberian sardines as the most heterozygous. No credible risk to ordinary use is demonstrated, but users comparing heterozygosity should see the library-confounded excess: DNA quality note. The others are ordinary on the new measures; the 13x fish (SAMN17179034, SAMN17179062) have the widest allele-balance tails, as expected at low depth.

**Rationale**  
Mixture and damage predictions fail; excess genome-wide and present at balanced heterozygotes; library type and biology both plausible; Fable independent: pass with notes (about 65%), adjacent pass with concern

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/chromosome_stats.tsv; kinship/substitutions.tsv; investigations/balanced_het_check.py; P1 Genome sequencing; P5 Results; calls.md DNA quality  
Policy 23, 39, 47, 55

<details>
<summary>Earlier decisions · DEC6</summary>

**DEC6** · 2026-12-20 · agent  
All 8 pass with no DNA quality concern. SAMEA4809152 (sole 10x library) has genome-wide excess heterozygosity (filtered 0.147 vs 0.127 in the deepest standard library) without allele-balance, homozygote other-read or substitution signals of mixture or damage; SAMN17179062 has an ordinary ab_shift on the corrected panel.

</details>

## DEC5

**What biological provenance can be given for the six market fish?**

Other · Settled by an agent · 2026-12-20 · Affects SAMN17179014; SAMN17179031; SAMN17179034; SAMN17179037; SAMN17179057; SAMN17179062

The P3 sampling region (Azores, Madeira, Aegean Sea with Greece, Adriatic Sea) and P3 site point, location_basis judgement, with a note that they were bought at a local market and the capture point is unknown.

**Rationale**  
P3 assigns market fish to local sampling sites; a market alone cannot establish origin

**Evidence**  
P3 Table 1, Table S1, 2.1; biosamples.tsv geo loc name and title; calls.md Market sardines  
Policy 9

## DEC14

**Which broadest biologically defensible populations can the individuals be assigned to under POLICY 42?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA4809152; SAMN09664902; SAMN17179014; SAMN17179031; SAMN17179034; SAMN17179037; SAMN17179057; SAMN17179062; SAMN29996646; PRJNA1215307

Three. West (Azores and Madeira: SAMN17179014, SAMN17179037) and Mediterranean (SAMN17179031, SAMN17179034, SAMN17179057, SAMN17179062) by P3's direct assignment of these fish, consistent with P5's Atlantic-Mediterranean split; Atlantic Iberia (SAMEA4809152, SAMN09664902) by extrapolation from P3's Central stock and P5's Atlantic cluster, neither study having sampled these fish. SAMN29996646 (Canary Islands) stays unassigned: P3 places the Canaries in its Mediterranean cluster, while P5's inversion-masked data make them a separate cluster. The 34 PRJNA1215307 pools are collections of 25 fish, not individuals, and are left to P5's own groupings.

**Rationale**  
Published groupings used whatever our sample size; direct assignment kept apart from extrapolation; conflicting placement left unassigned

**Evidence**  
P3 Abstract, 2.4, 3.1, 4, Table 1; P5 Results, Discussion; P1; P2; pca/pca.tsv; populations.tsv; calls.md Populations  
Policy 42

## DEC7

**Which paper generated run SRR20668430 of SAMN29996646?**

Metadata · Settled by an agent · 2026-12-20 · Affects SAMN29996646

P3 (da Fonseca et al. 2024), link sample_match: P3 Table S1 row S1 (Canary Islands, this study) matches by name, title and its distinctive low nuclear coverage, although P3's run list omits this later-released run.

**Rationale**  
Name and coverage match within the same project; no other candidate

**Evidence**  
P3 Table S1, Table 1, data statement; D1; qc_report.tsv; calls.md PRJNA688514 S1  
Policy 2
