# *Scatophagus argus* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

**14 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC10](#dec10) | Duplicates | Is the genome-survey female the same fish as P2's genome female, whose genome data include her Illumina reads? | settled |
| [DEC5](#dec5) | Data type | What kind of library is the sheet run of SAMN15158754? | settled |
| [DEC8](#dec8) | Data type | What kind of library is the reference individual's sheet run? | settled |
| [DEC13](#dec13) | QC or identity | What is the default population cohort for this species? | settled |
| [DEC14](#dec14) | QC or identity | Are the current genotypes of SAMN33355758, a former reviewer-dependent QC failure (REV2 manual fail on PCA and low het F), fit for ordinary population-genomic use now that only depth and missingness fail automatically? | settled |
| [DEC1](#dec1) | Other | How do relationships calibrate in this cohort on the primary panel, and which can be resolved? | settled |
| [DEC2](#dec2) | Other | Where were the nine Guangdong Ocean University fish born? | settled |
| [DEC3](#dec3) | Other | Where was the Beibu Bay mitogenome fish born? | settled |
| [DEC4](#dec4) | Other | Are the current genotypes of SAMN17189441 fit for ordinary population-genomic use? | settled |
| [DEC6](#dec6) | Other | Is the mitogenome project run SRR13336106 whole-genome shotgun data? | settled |
| [DEC7](#dec7) | Other | Are the reference individual and the Iridian sample set apart from the cohort by genetics? | settled |
| [DEC9](#dec9) | Relatedness | How are the four high-KING blood-fish pairs related, and what is their cohort effect? | settled |
| [DEC11](#dec11) | Other | Where were the reference individual (Singapore, IMCB) and the Iridian sample (voucher IRGN:CSIRO1) born? | settled |
| [DEC12](#dec12) | Other | Do the reference record's geo_loc_name and lat_lon give the fish's biological origin? | settled |

## DEC10

**Is the genome-survey female the same fish as P2's genome female, whose genome data include her Illumina reads?**

Duplicates · Settled by an agent · 2026-12-22 · Affects SAMN12541485; SAMN15158754

No: opposite-homozygote rate 0.0221 at 20,753 joint sites, as for unrelated fish; P2 reused the survey female's reads. Outcome not needed (SAMN15158754 fails as Hi-C).

**Rationale**  
Heterozygote dropout cannot create opposite homozygotes; the rate matches unrelated pairs

**Evidence**  
investigations/hic_identity.py; P2 Supplementary Table S1; P1 3.1; pairs.tsv  
Policy 13, 22

## DEC5

**What kind of library is the sheet run of SAMN15158754?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN15158754

non-WGS: Hi-C/Chicago (the Hi-C library of P2's genome female); fails QC and is outside the kinship cohort.

**Rationale**  
Paper methods, library name and experiment title agree; 52% proper pairs; SRA WGS/RANDOM label overridden

**Evidence**  
P2 Library Construction and Genome Sequencing; D1 SRX8487541; runs.tsv; qc_report.tsv  
Policy 26

## DEC8

**What kind of library is the reference individual's sheet run?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN12623616

WGS: 10x (library fScaArg1_10X_2, experiment "Whole genome sequencing with 10X linked reads"); note 10x. No reviewer calls, so the 10x exceptions change nothing.

**Rationale**  
Run-specific linked-read wording in the ENA experiment title

**Evidence**  
D1 SRX21463237; runs.tsv  
Policy 11

## DEC13

**What is the default population cohort for this species?**

QC or identity · Settled by an agent · 2026-12-22 · Affects SAMN17189441

One fish, SAMN17189441 (wild, Beibu Bay, 11x). The nine Guangdong Ocean University fish are bred line (possible), the reference is the genome sample, and SAMN15158754 and SAMN33355758 fail QC. A single 11x fish supports little beyond a heterozygosity estimate.

**Rationale**  
Derived under SPEC 7.5 from [DEC2](#dec2)-[DEC11](#dec11); no selection overrides

**Evidence**  
unrelated.tsv; sample_qc.tsv; calls.md Default cohort  
Policy 14, 41, 38

## DEC14

**Are the current genotypes of SAMN33355758, a former reviewer-dependent QC failure (REV2 manual fail on PCA and low het F), fit for ordinary population-genomic use now that only depth and missingness fail automatically?**

QC or identity · Settled by an agent · 2026-12-23 · Affects SAMN33355758

Fail by judgement: widespread allele-balance distortion. About half of its raw heterozygous calls carry minority reads at a discrete 12-14% (ab_low_tail 0.41, ab_mid 0.37, raw F -0.79) on all 23 primary chromosomes, with minority alleles absent from every other cohort member; the standard filters leave 23% of retained heterozygotes off-centre (high-depth peers 3-5%) and drop 23% of calls non-randomly. A second DNA source is the leading explanation but is unconfirmed, so no mixture is named. Default cohort unchanged (divergent and of unknown origin).

**Rationale**  
Separately divergent reference keeps private heterozygotes balanced (private_ab_out 0.033 vs 0.528), so divergence does not explain it; not depth (71x), region, damage or library; filtered F and het_ratio look ordinary but have no same-lineage calibration and retain distorted calls; independent reviewer (Fable) agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/het_hist.tsv; kinship/chromosome_stats.tsv; kinship/hom_bins.tsv; qc_report.tsv; investigations/iridian_balance.py; reviews.json REV1-REV3; calls.md "SAMN33355758: POLICY 56 reassessment"  
Policy 23, 56

## DEC1

**How do relationships calibrate in this cohort on the primary panel, and which can be resolved?**

Other · Settled by an agent · 2026-12-22 · Affects species

Ten Chinese samples (nine Guangdong Ocean University fish and the Beibu Bay fish) form one cluster: every unrelated pair has filtered KING -0.022 to -0.005 and IBS0 0.020-0.022 (about 1,560-1,680 opposite homozygotes at 59,500-78,300 joint sites); four pairs stand apart at KING 0.228-0.265 and IBS0 0.0047-0.0061 (k0 0.18-0.24), a full-sib trio and a full-sib pair; nothing lies between. The reference SAMN12623616 (IBS0 about 0.25) and SAMN33355758 (about 0.15) are divergent from the cluster and from each other, so KING-robust is not interpretable for their pairs. No whole-row shifts within the cluster; SAMN17189441 is shallow but its row matches its peers at every depth setting.

**Rationale**  
Clear gap between unrelated and first-degree pairs within one cluster; depth settings and transversions agree; divergent samples have no informative pairs

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/whole/; calls.md Kinship calibration  
Policy 25, 34, 41

## DEC2

**Where were the nine Guangdong Ocean University fish born?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN12541485; SAMN12541486; SAMN15158754; SAMN16236978; SAMN16242204; SAMN16253045; SAMN16268311; SAMN16287476; SAMN16361240

bred line (possible) for all nine: farm stock (Donghai Island Cultivation Base, GOU breeding center, Yucheng Fish Fry Culture Farm in Zhuhai) is preferred, with wild-caught fry grown on at a farm as the credible alternative; a cross of wild-caught parents (captive) is a minor alternative for the Zhuhai fish. Not default-cohort candidates.

**Rationale**  
Every account places the fish at GOU farms; the group propagates its own stock; P1 says most fingerlings are wild-caught; the blood fish include two full-sib sets. Independent reviewer agreed

**Evidence**  
P1 2.1, 1; P2 Sample Collection and DNA Extraction; P3 Methods; P5 Methods; P6 2.1; P7 Methods; records isolate; pairs.tsv; calls.md Sample type  
Policy 7, 19, 49

## DEC3

**Where was the Beibu Bay mitogenome fish born?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN17189441

wild (paper): presented as a sample of the Beibu Bay population, collected on Weizhou Island (21.027201 N, 109.133285 E); location China: Guangxi, Beihai, Weizhou Island.

**Rationale**  
Paper treats the voucher as a regional population sample; no farm, release or hatchery account; independent reviewer agreed (wild (possible) the fallback)

**Evidence**  
P4 main text and data availability statement; record name BH201905310003; calls.md Sample type  
Policy 19, 9

## DEC4

**Are the current genotypes of SAMN17189441 fit for ordinary population-genomic use?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN17189441

Pass with a DNA quality note: heterozygote allele balance leans toward the cohort's commoner allele (ab_shift 0.067 vs 0.009-0.018), but homozygous calls carry no extra other-allele reads in either direction, heterozygosity (het_ratio 1.003, filtered F 0.358) and kinship are ordinary and the skew is spread over all chromosomes; a minority of heterozygous calls may be miscalled homozygotes. Stays in the default cohort.

**Rationale**  
The mixture prediction fails with adequate power; no measure of the calls used downstream departs from peers; independent reviewer agreed

**Evidence**  
kinship/samples_stats.tsv; investigations/depth_shift.py; investigations/het_balance_by_frequency.py; kinship/chromosome_stats.tsv; calls.md DNA quality  
Policy 23, 47

## DEC6

**Is the mitogenome project run SRR13336106 whole-genome shotgun data?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN17189441

WGS: a TruSeq Nano library of total genomic DNA, from which the mitogenome was assembled; SRA OTHER/PCR and "mitochondrial analysis" describe the purpose.

**Rationale**  
Paper methods plus genome-wide coverage (98.98% mapped, 558 Mb covered)

**Evidence**  
P4 main text; D1 SRX9762845; qc_report.tsv  
Policy 26

## DEC7

**Are the reference individual and the Iridian sample set apart from the cohort by genetics?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN12623616; SAMN33355758

Yes: both get flag: genetically divergent (another species or a highly structured population). Chinese fish are homozygous ALT at a third of filtered QC sites against the reference (IBS0 0.25 vs 0.02 within the cluster); SAMN33355758 has IBS0 0.15 with the Chinese fish and 0.29 with the reference. No species is named and no hybrid claimed.

**Rationale**  
Divergence far beyond within-cluster variation; no independent identification (POLICY 27); independent reviewer agreed, with lower confidence for the distorted SAMN33355758

**Evidence**  
kinship/samples_stats.tsv; kinship/pairs_stats.tsv; investigations/hic_identity.py; calls.md Divergence  
Policy 27, 48

## DEC9

**How are the four high-KING blood-fish pairs related, and what is their cohort effect?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN16236978; SAMN16242204; SAMN16253045; SAMN16287476; SAMN16361240

close relative (likely full siblings), separate: one full-sib trio (SAMN16236978, SAMN16287476, SAMN16361240) and one full-sib pair (SAMN16242204, SAMN16253045). None is a default-cohort candidate, so only the report PCA changes.

**Rationale**  
KING 0.23-0.26, IBS0 a quarter of the unrelated level, stable across settings ([DEC1](#dec1))

**Evidence**  
kinship/pairs_stats.tsv; pairs.tsv; [DEC1](#dec1)  
Policy 41, 34

## DEC11

**Where were the reference individual (Singapore, IMCB) and the Iridian sample (voucher IRGN:CSIRO1) born?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN12623616; SAMN33355758

unknown for both: providers and a sampling country only; no paper; no documented context favours an origin.

**Rationale**  
A provider or collection voucher gives no origin (POLICY 54); searches found no source

**Evidence**  
records; D2; D4; D5; bioprojects.tsv searched  
Policy 54, 19

## DEC12

**Do the reference record's geo_loc_name and lat_lon give the fish's biological origin?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN12623616

No: they give where the provider collected tissue (Singapore), and the point is the national centroid; provenance left empty with a location note.

**Rationale**  
Origin unknown; coordinates are a country centroid

**Evidence**  
record geo_loc_name, lat_lon, biomaterial provider  
Policy 9
