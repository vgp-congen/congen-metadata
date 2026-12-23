# Hybrid ancestry and suspected DNA mixtures in European eel

Seven eels had unusually many heterozygous calls. The distinction matters for reuse. **Three hybrids pass sample QC** and may be useful for studying ancestry. The default cohort excludes them. **Four Moroccan eels fail QC** because widespread allele imbalance accompanies the excess heterozygosity and distorts estimates of relatedness.

[Liu et al. (2022)](https://doi.org/10.1111/mec.16586) identified Sto_03 as an F1 hybrid between European and American eel and Sto_02 and Bur_05 as backcrosses towards European eel (Table S1). The authors excluded Seb_03, Seb_05, Seb_06 and Seb_07 from Oved Sebou for suspected cross-sample contamination (Note S1). Their 3.4–6.0% estimates came from simulated mixtures.

## Which other eels match the minority reads?

The hybrids have fairly typical allele balance despite their high heterozygosity. The four suspected mixtures stand apart on both measures (panel A). We tested two possible sources proposed in Note S1 by comparing each eel with all 56 other whole-genome samples (panel B).

![Heterozygosity and allele balance in 57 eels, with directional comparisons of minority reads](figures/eel-review.png)

| Eel tested | Proposed source | Sites compared | Excess match | Reverse comparison |
|---|---|---:|---:|---:|
| Seb_03 | Seb_04 | 1,893 | +15.6 percentage points | −1.2 points |
| Seb_05 | Seb_07 | 1,977 | +18.6 percentage points | −1.5 points |

Both proposed sources ranked first, with positive excess on all 19 chromosomes. Neither reverse comparison showed an excess overall. Seb_07 itself fails QC. We found no similarly clear match for the minority reads in Seb_06 or Seb_07.

For panel B we used sites with 6–60 reads assigned to the two alleles, both alleles observed and at most 20% of reads supporting the less common allele in the eel tested. At least 25 eels needed filtered genotype calls. At each site we scored the proposed source by the fraction of its two chromosome copies carrying that allele (0, ½ or 1). We subtracted the mean score across called eels excluding the eel tested, then averaged over sites where the proposed source had a call.

**These differences measure allele matching.** They cannot tell us the proportion of mixed DNA, establish the exact source or identify when mixing occurred. Another genetically similar eel could also contribute matching reads.

## What happens when we remove rare alleles?

![As the minimum minor allele frequency rises, the hybrids approach ordinary heterozygosity while the four suspected mixtures remain elevated](figures/eel-frequency.png)

At SNPs where both alleles reach 20% frequency, the hybrids have about as many heterozygous calls as their peers (ratios 0.99–1.01). The four suspected mixtures still have 10.5–15.6% more. The same distinction persists when the seven eels and the reference individual are left out of the frequency estimates.

The reference eel's ratio falls from 1.13 to 1.06 at the 1% threshold and 1.03 at 20%. It carries many rare reference alleles. These explain part of the excess, although the contribution of its linked-read library remains unclear.

We used the thinned QC VCF of 100,007 nuclear SNPs. Panel A uses the report's peer groups, generally eels from the same study. The frequency plot uses all 56 other eels as peers at every threshold. For each pair we counted heterozygotes only at sites both called after filtering, then took the median ratio across peers. The initial SNP selection, sampling and population structure can all influence this exploratory comparison. We used no frequency threshold to decide sample eligibility.
