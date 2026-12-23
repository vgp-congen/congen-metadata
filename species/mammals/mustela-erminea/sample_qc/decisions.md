# *Mustela erminea* · Review decisions

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

**9 current decisions** · 1 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC1](#dec1) | QC or identity | Should this review follow the split of Mustela erminea sensu lato into M. erminea, M. richardsonii and M. haidarum, failing the North American samples identified as the latter two as other species? | open |
| [DEC5](#dec5) | Duplicates | How are relationships calibrated in this cohort, and are any pairs close relatives or duplicates? | settled |
| [DEC3](#dec3) | Data type | Is the sheet run SRR25745556 a 10x Genomics linked-read library, and which reviewer calls count toward QC? | settled |
| [DEC8](#dec8) | Data type | Which paper generated the mMusErm1 10x run SRR25745556? | settled |
| [DEC2](#dec2) | Other | Do SYT and YTAK show recent crossing between the East and Beringian lineages, or only scattered or historical introgression? | settled |
| [DEC4](#dec4) | Other | Are the genome sample's genotypes suitable for ordinary use, given its allele-balance anomaly and high missingness? | settled |
| [DEC7](#dec7) | Other | Where was REV collected: Revillagigedo Island (BioSample, P1, P2) or the southern mainland coast near Boca de Quadra (museum record)? | settled |
| [DEC9](#dec9) | Other | Which biological populations are supported for the 13 samples? | settled |
| [DEC6](#dec6) | Metadata | Which locality describes SYT and YTAK, given that P1 calls SYT southern Yukon and YTAK the northern Yukon-Alaska border while the museum records place SYT on the Klondike (64.0 N) and YTAK 52 km NW of Whitehorse (61.0 N)? | settled |

## DEC1

**Should this review follow the split of Mustela erminea sensu lato into M. erminea, M. richardsonii and M. haidarum, failing the North American samples identified as the latter two as other species?**

QC or identity · Open by an agent · 2026-12-22 · Affects SAMN08874294; SAMN08874295; SAMN08874296; SAMN08874297; SAMN08874298; SAMN08874299; SAMN08874300; SAMN08874301; SAMN08874302

interim: yes. BC, REV, VT, ANN, KUP and NM fail as other species: Mustela richardsonii and POW as other species: Mustela haidarum (direct identification by voucher-matched GenBank records and P2, NCBI Taxonomy names, genome-wide separation from the Eurasian M. erminea); SYT and YTAK, admixed between the East and Beringian lineages, pass QC with the named hybrid flag ([DEC2](#dec2)) and stay out of the default cohort. If the dataset is meant as M. erminea sensu lato, all nine would pass with lineage notes and the default cohort would be rebuilt.

**Rationale**  
The rules settle the mechanics (NCBI names, direct identification, genome-wide genetic separation not explained by batch, depth or kinship), but whether the focal taxon is the strict or broad species is a project-level choice with large effect (7 of 13 fail, 2 withheld); museum and BioSample names are still M. erminea and P3 could not be read. Independent reviewer recommended open.

**Evidence**  
P1 Supplementary Table 9; P2 Table ST12 and Discussion; D7; D8; D9; D10; calls.md Species identity; investigations/lineage_breadth.py  
Policy 27, 28, 48

## DEC5

**How are relationships calibrated in this cohort, and are any pairs close relatives or duplicates?**

Duplicates · Settled by an agent · 2026-12-22 · Affects SAMN08874298; SAMN08874302; SAMN08874303; SAMN12611999; SAMN43185091; SAMN43185092

Read KING and IBS0 within lineages: unrelated same-lineage pairs give IBS0 0.020-0.024 (Asian M. erminea) and 0.029-0.043 (East, exploratory run), between-lineage pairs 0.07-0.20. No pair approaches the near-zero (parent-offspring) or quarter-of-background (full siblings) opposite-homozygote levels; no duplicates. All reviewed pairs are unrelated or distant; no cohort restriction.

**Rationale**  
Whole-row inspection of filtered KING, IBS0 and opposite counts in kinship.html and pairs_stats.tsv, both panels, dp6/dp10 settings and Eurasian/East backgrounds; the closest pair T136-E26 is at regional background (k0 0.92).

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/whole/pairs_stats.tsv; calls.md Kinship  
Policy 25, 34, 41

## DEC3

**Is the sheet run SRR25745556 a 10x Genomics linked-read library, and which reviewer calls count toward QC?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN12611999

WGS: 10x. REV1 fail (missingness against coverage) and REV2's accepted tool proposal qc:f_miss&gt;0.2 are not counted under the 10x exception; REV2's manual flag names no QC problem. The sample passes the rule criteria.

**Rationale**  
ENA experiment SRX21468846 of this run is titled whole genome sequencing with 10X linked reads; library name mMusErm1_10X_2; the umbrella project describes 10X Genomics libraries.

**Evidence**  
D3; D4; D6; reviews.json  
Policy 11, 32, 54

## DEC8

**Which paper generated the mMusErm1 10x run SRR25745556?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN12611999

None found; the project is recorded as unpublished because its umbrella PRJNA562223 states a G10K-VGP publication embargo.

**Rationale**  
Europe PMC accession and keyword searches found only reuses of the assembly; the umbrella project description states the embargo.

**Evidence**  
D6; bioprojects.tsv searched  
Policy 2

## DEC2

**Do SYT and YTAK show recent crossing between the East and Beringian lineages, or only scattered or historical introgression?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN08874298; SAMN08874302

Recent crossing for both (YTAK a backcross towards the East lineage). Under the [DEC1](#dec1) interim they carry flag: hybrid between Mustela erminea and Mustela richardsonii, pass QC, are withheld from the default cohort and are projected in the report PCA.

**Rationale**  
P1 admixture proportions and MixMapper dates of 0, the source paper calling them a contemporary contact-zone hybrid population, chromosome-scale alternation of ancestry in our data and the highest heterozygosity of the cohort; independent reviewer agreed (SYT high, YTAK moderate confidence).

**Evidence**  
P1 Results and Table 1; P2 Supplementary Results; calls.md Hybrids; investigations/lineage_breadth.py  
Policy 28, 48

## DEC4

**Are the genome sample's genotypes suitable for ordinary use, given its allele-balance anomaly and high missingness?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN12611999

Pass with notes: DNA quality note on excess allele-imbalanced private heterozygotes with low Ti/Tv in the 10x library, most removed by standard filters. Not a concern or failure.

**Rationale**  
The excess sits in private, low-ALT-fraction, transversion-rich heterozygotes on every autosome, with no foreign reads at homozygous sites (lowest c_hom) and filtered heterozygosity in line with its Eurasian peers; mixture is not supported and the filtered calls look ordinary. Independent reviewer agreed (moderate).

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/chromosome_stats.tsv; calls.md Genome sample DNA quality  
Policy 23, 39, 47

## DEC7

**Where was REV collected: Revillagigedo Island (BioSample, P1, P2) or the southern mainland coast near Boca de Quadra (museum record)?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN08874296

Unresolved: keep only USA: Alaska, leave out the shared point 55.0833, -131.7833 (museum uncertainty 10 km) and describe both accounts in location_notes.

**Rationale**  
The accounts name different places sharing only the state; the point is a coarse georeference common to both records and cannot be tied to either place.

**Evidence**  
D7; P1 Supplementary Table 9; P2 Table ST12; BioSample  
Policy 9

## DEC9

**Which biological populations are supported for the 13 samples?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN08874294; SAMN08874295; SAMN08874296; SAMN08874297; SAMN08874299; SAMN08874300; SAMN08874301; SAMN08874303; SAMN43185091; SAMN43185092

Asian M. erminea (Beringian lineage): MON, T136, E26. East lineage: BC, REV, VT, ANN, KUP. West lineage: NM. North Pacific Coast island lineage: POW. SYT, YTAK (admixed) and the New Zealand genome sample (British origin, a single animal of an unstudied European group) left unassigned.

**Rationale**  
P1 refugial clades and P2 M. erminea cluster, matched by the genome-wide IBS0 structure in our data; no study groups the admixed animals or the New Zealand animal with others.

**Evidence**  
P1 Supplementary Table 9; P2 Table ST12 and Supplementary Results; calls.md Populations  
Policy 42

## DEC6

**Which locality describes SYT and YTAK, given that P1 calls SYT southern Yukon and YTAK the northern Yukon-Alaska border while the museum records place SYT on the Klondike (64.0 N) and YTAK 52 km NW of Whitehorse (61.0 N)?**

Metadata · Settled by an agent · 2026-12-22 · Affects SAMN08874298; SAMN08874302

Use the museum record localities and coordinates (also in the BioSamples); record P1's labels in location_notes.

**Rationale**  
The voucher-to-run link is fixed by sequencing volume in P1 Supplementary Table 9, so the specimens are not swapped; the specific record localities agree with their own coordinates, and the paper wording is the inconsistent part.

**Evidence**  
P1 Fig. 1 legend and Supplementary Table 9; D7; BioSample lat lon  
Policy 9
