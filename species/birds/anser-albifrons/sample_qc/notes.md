# Coverage and chromosome Z in the greater white-fronted goose

## Why do three birds lose more genotype calls?

**AnAl01U02, AnAl01F02 and AnAl01F04 all pass QC and remain in the ten-bird default cohort.** Coverage varies with chromosome GC content in opposite directions. This matters for analyses that require a genotype from every bird, especially on GC-rich chromosomes.

![Fraction of autosomal genotypes retained and lost to depth and other filters, split by chromosome GC content](figures/depth-loss.png)

The plot uses the last three characters of each sample label. Among the 5,492 QC SNPs on autosomes with at least 50% GC, the other eight birds retained an average of 95.8% of genotypes.

- **U02** retained 65.1%. At 32.4% of sites, depth fell below eight reads. Its lower mean coverage explains little of this difference. Randomly thinning the depths of the eight comparison birds to U02's mean coverage predicts that only 3.8–6.5% of their sites would fall below eight reads.
- **F02 and F04** retained 74.7% and 64.4%. Depth exceeded the upper cutoff at 20.6% and 29.6% of sites respectively. F04 also had many shallow calls on chromosomes with lower GC.

The percentages describe the thinned QC panel after site filtering. We grouped SNPs by whole-chromosome GC content in [assembly GCA_976913865.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_976913865.1/). We counted depth below eight or above three times each bird's median first, then other losses such as low genotype quality and uneven allele balance. These data do not establish the cause of the coverage differences.

## Why do apparent heterozygotes cluster near the end of Z?

**Use caution with diploid genotype calls on chromosome Z (`OZ320938.1`), especially at 75–84 Mb.** The reference came from a male and lacks a W chromosome. Reads from similar sequence on W could map to Z and produce apparent heterozygotes. The autosomal QC and relatedness analyses already exclude Z.

![Relative depth and heterozygosity in inferred ZW and ZZ birds along chromosome Z](figures/goose-Z.png)

We inferred six ZW and five ZZ birds from Z depth relative to autosomal depth. The source records give no sex for these birds. Each point represents a 1 Mb bin, with a shorter final bin.

- **At 75–84 Mb**, all six inferred ZW birds were heterozygous and the five inferred ZZ birds shared the same homozygous genotype at 408 of 1,167 SNPs. At 306 of those sites every bird had at least six reads and genotype quality of at least 20.
- **From 84 Mb to the end of Z**, none of 302 SNPs showed that pattern. Relative depth was similar between groups. Heterozygotes made up 22.6% of called genotypes in inferred ZW birds and 22.9% in inferred ZZ birds.

The terminal interval could be part of the pseudoautosomal region, where Z and W recombine. The QC panel alone cannot confirm recombination or define its boundary. The shaded intervals describe the observed pattern and should not be used as a site mask.
