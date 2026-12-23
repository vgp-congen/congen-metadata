# Calls: Pan troglodytes (chimpanzee)

Fresh review under SPEC 0.2 by v2-b94, 2026-12-22, from the sheet, congen-metadata records, the GenomeArk QC VCF and
the sources in `sources.tsv`. Animal IDs are used beside accessions: 1031 = SAMN53084319, 1034 = SAMN53084320,
1059 = SAMN53084321, 1064 = SAMN53084322, 1076 = SAMN53084323, 1078 = SAMN53084324, 2003 = SAMN53084325,
2047 = SAMN53084326, 2059 = SAMN53084327, 2073 = SAMN53084328.

## The dataset

One BioProject (PRJNA1357362), one run per animal: a three-generation pedigree whose blood the Primate Foundation of
Arizona (PFA) gave the Przeworski lab in 2005, sequenced PCR-free in 2020. Source paper P1 (Munby & Przeworski,
bioRxiv, v2) states the data were deposited under PRJNA1357362 and lists the ten animals with sex, founder status,
subspecies and coverage; coverage matches the sheet runs one to one (`papers_notes.md`). Link `data_availability`
(DEC1).

## Sample type (DEC3, DEC4)

**Offspring: 2047 (SAMN53084326), 2059 (SAMN53084327), 2073 (SAMN53084328), 1076 (SAMN53084323), 1078
(SAMN53084324): `captive`, basis record (DEC3).** The BioProject records each as progeny of colony animals in the
pedigree; P1 lists them as non-founders ("offspring of other individuals in the pedigree"); P2 describes PFA as a
biomedical research facility that bred chimpanzees from 1969 to 1997 (last birth). Genotypes confirm both recorded
parents of the three F1s and of 1078, and the mother of 1076 (DEC6, DEC7). Their Western x Eastern ancestry also fits
captive matings. No source suggests a wild birth. Note `research colony`. Confidence high.

**Founders: 1031 (SAMN53084319), 1034 (SAMN53084320), 1059 (SAMN53084321), 1064 (SAMN53084322), 2003
(SAMN53084325): `captive (possible)`, basis judgement, note `origin unknown: may be wild-born or captive-bred`
(DEC4, open).**

- For captive: the five were adults held in 2005 at a research colony that had bred chimpanzees since about 1969
  [P2]; "founder" means only that no parent was sequenced. P1 lists "founders from the pedigrees and wild-born
  individuals from de Manuel et al. (2016)" as separate sets. SPEC 6.1.1 gives `captive (possible)` for an animal
  held in captivity whose birthplace is not recorded.
- For wild: they must have been born by roughly 1980 to have adult grandchildren by 2005 (the last PFA birth was in
  1997 [P2]), so wild birth and import before the US import ban [P3] is plausible. US captive adults of the period
  included both origins (Videan 2006 abstract, 27 of 73 wild-born; location of those animals not stated).
- Nothing found ties any of the five to a birthplace, birth year or import: not the BioSamples, BioProject, P1,
  PFA-related papers (P2, P3, Videan 2006, Ptak 2004, Becquet 2007) or literature searches (`bioprojects.tsv`).
- The subspecies assignments (four P. t. verus, one P. t. schweinfurthii) come from P1's PCA. Genetics sets no
  origin, and an unadmixed subspecies genotype fits a captive birth to same-subspecies parents as well as a wild
  birth. 2003 is treated like the others.
- Not `unknown`: captivity is documented and the rule covers this case. Not plain `captive`: wild birth is a
  credible alternative (POLICY 49).

Why open: the call follows the rule, but a human can settle the underlying fact and the answer moves the default
cohort from 0 to up to 5. Each founder's birth or import entry should be in PFA colony records or the North
American chimpanzee studbook, or known to the authors. Interim answer: `captive (possible)`. Confidence in the rule
application moderate-high; in the true birthplaces low.

## Data type and pooling (DEC2)

All ten are individual PCR-free WGS (P1 Methods; BioProject): one blood sample per named animal, one run each,
HiSeq 2500 2 x 150. ENA `library_construction_protocol` is empty [D1]; nothing suggests linked reads or mate pairs,
so the draft's 10x prompt in `attention` was resolved and removed.

## Species identity and subspecies notes (DEC5)

All `organism` fields read Pan troglodytes and nothing suggests another species. Founders carry a note giving P1's
subspecies (from PCA with labelled reference samples). The F1s (Western x Eastern) and the backcrosses carry a plain
note `subspecies cross: …`. POLICY 28 and 48 reserve hybrid flags for crosses between species; a within-species cross
gets a descriptive note. SPEC 6.1.2 rule 1 flags a "deliberate cross". I read ordinary colony breeding as not that,
but it is arguable (`proposals.md`). Either reading leaves the cohort unchanged, since all offspring are captive. Blood
DNA, no cell lines.

## Chromosome panel

Reference GCA_028858775.3 (mPanTro3, AG18354, male) has assembled chromosomes 1-23, X (CM054457.2), Y (CM054458.2)
and MT (CM054459.2) [D2]. Primary = the 23 autosomes; X and Y are sex-linked; MT is organellar (2 QC sites). All panel
IDs have VCF sites, and `filters.md` has no missing-ID warnings. Recorded sexes (five female, five male, matching P1)
agree with X: females have relative X depth 1.00 and X heterozygosity 0.17-0.22; males have 0.50-0.53 and
0.03-0.05 (`chromosome_stats.tsv`). The whole panel adds X and Y; full brothers 2047 and 2073 rise from 216 to 584
opposite calls there, as expected for hemizygous X. Nothing else changes materially: filtered F moves by at most 0.04.

## Kinship calibration (DEC6)

`kinship/kinship.html`, `pairs_stats.tsv`, `sex_pairs.tsv`. The cohort mixes four Western founders, one Eastern
founder, three F1 hybrids and two backcrosses, so KING-robust is strongly shifted by ancestry. Confirmed mother-son
pairs score KING −0.19 to −0.20, Western-Eastern founder pairs −1.47 to −1.52, and F1-F1 half siblings +0.30. KING is
not used to grade relationships here.

What does discriminate is opposite homozygotes (o) and IBS0 against same-ancestry comparisons:

- Nine of the ten recorded parent-offspring pairs have o = 36-103 of 66-70k joint sites. Unrelated same-ancestry
  pairs have o = 2118-2424 (Western founder pairs) and 2221-2452 (Western founders with F1s who are not their sons).
  On X, mother-son (1031-2059, 1034-2047, 1034-2073), mother-daughter (1059-1076, 1064-1078) and father-daughter
  (2073-1078) pairs have 0 opposite calls.
- Full siblings 2047-2073 have o = 216, about half the paternal half siblings 2047-2059 (485) and 2059-2073 (457).
- The second-degree links in the confirmed chain fit. Grandmother 1034-1078 has IBS0 0.0154 against 0.0301-0.0311
  for 1078 with unrelated Western founders, and 1 opposite X call. Uncle 2047-1078 has IBS0 0.0116; half-uncle
  2059-1078 has 0.0210.
- The six Western founder pairs are uniform (IBS0 0.0302-0.0340, k0n 0.94-1.06). No founder pair stands out; the two
  draft leads 1031-1064 and 1034-1059 sit inside that range and are `unrelated or distant`.
- No pair approaches identity (minimum o = 36), so there are no duplicates. No whole-row shifts beyond the ancestry
  pattern.
- Ranks and counts hold at `dp6_gq20`, `filtered`, `dp10_gq20` and `strict` (e.g. 1059-1076: 37 filtered, 10 strict;
  2059-1076: 1109 filtered, 958 strict). The GATK hard filters alone remove 13.5% of sites (low MQ). The `site` and
  `gatkonly` settings give the same picture: 2059-1076 has 1386 and 1451 opposite against 158-241 for the true
  parent-offspring controls.

Close relatives (`separate`) are the nine confirmed parent-offspring pairs and the full siblings. Half siblings,
grandparent, avuncular and other weaker links are `record`. Limitations: one Eastern animal, so relationships that
involve Eastern ancestry cannot be calibrated against unrelated Eastern pairs. In this pedigree the documented links
are the calibration.

## Pedigree conflict: 2059 (SAMN53084327) is not the father of 1076 (SAMN53084323) (DEC7)

The record says "Progeny of 1059 & 2059: 1076". The genotypes exclude 2059 as her father:

- Autosomes: 1109 opposite homozygotes (IBS0 0.0164), against 36-103 for the nine confirmed parent-offspring pairs.
  With the strict filter it is 958, against 10 and 11 for 1059-1076 and 2073-1078.
- X: a father passes his only X to a daughter, so father-daughter pairs should have no opposite X calls (2073-1078:
  0 of 2013). 2059-1076 has 230 of 2000, the same as 1076 with 2047 (226) and 2073 (233).
- The mother is confirmed: 1059-1076 has 37 autosomal and 0 X opposite calls.
- The recorded paternal grandmother 1031 (SAMN53084319) looks unrelated to 1076. IBS0 is 0.0314, the same as
  unrelated 1034-1076 (0.0314) and 1064-1076 (0.0308). X has 76 opposite calls against 80 for 1034-1076, where a
  grandmother through 2059's X would give about 0.
- 1076 is still related to all three F1 sons of 2003, about equally (IBS0 0.0159-0.0165, between the documented uncle
  0.0116 and half-uncle 0.0210). She also carries Eastern ancestry: filtered F −0.19, and IBS0 with 2003 of 0.101
  against 0.131 for his confirmed granddaughter 1078 and 0.233 for the Western founders. The pattern fits a sire from
  2003's family who was not sampled. That is a pattern, not a finding.

Pair calls by genetics:

| Pair | Relationship | Confidence | Basis |
|---|---|---|---|
| 2059-1076 | more distant relative | moderate | kinship |
| 2047-1076 | more distant relative | moderate | kinship |
| 2073-1076 | more distant relative | moderate | kinship |
| 2003 (SAMN53084325)-1076 | more distant relative | low | kinship |
| 1076-1078 (SAMN53084324) | more distant relative | low | kinship |
| 1031-1076 | unrelated or distant | moderate | kinship |

2059-1076 cannot be first-degree. Full or half siblings would need a shared parent: their confirmed mothers differ, and
2003 is not 1076's father (6815 opposite calls). The cause is not determined. P1's coverage for 1076 (17.53x) matches
the sheet run (17.40x), so the sequenced sample is the one the authors called 1076. A pedigree record error,
misattributed paternity or a label error at sampling are all possible. P1 removed every site with a Mendelian error in
its pedigrees (862,705 SNPs), which would have absorbed such a conflict, so the source's analyses do not test the
recorded pedigree. Neither sample's QC or type changes. Notes on 1076 and 2059 tell pedigree users.

## DNA quality (DEC8)

All ten pass the fixed criteria by wide margins: depth 15.7-43.4x, F_MISS 0.054-0.076, mapping ≥ 99.95%, proper pairs
≥ 97.4%. Both reviewers accepted the `qc:het_f<-0.1` tool proposal for 2003, 2047, 2059 and 2073. Two flags do not
meet criterion 3, and there are no manual comments.

- **Heterozygosity follows ancestry.** Pipeline F orders exactly as the documented ancestry: Western founders
  +0.37/+0.38, 2003 −0.13, backcrosses −0.07/+0.02, F1s −0.41/−0.42. Filtered F shows the same order (+0.40-0.41,
  −0.19, −0.19/−0.05, −0.60/−0.61). Both are measured against cohort allele frequencies dominated by Western and
  part-Western animals. A Western x Eastern F1 is expected to be heterozygous at most sites where the subspecies
  differ, and an Eastern animal scored against Western frequencies shows excess heterozygosity. The three F1s agree
  within 0.016 (`qc_comparisons.tsv`, group `f1_western_x_eastern`). The flags therefore describe the subspecies
  cross, not a sample fault. No `flag:` note is added; the subspecies notes carry the information.
- **Allele balance.** `ab_shift` is 0.009-0.026 (highest 1059, 0.026, within 0.006 of the other Western founders).
  Low and high allele-balance tails are ordinary. Private-heterozygote balance (`private_ab_out` about 0.5 in the F1s
  and 0.78 in 1078) rests on 60-79 heterozygotes. In a pedigree an offspring's genuine alleles are shared with its
  sampled parents, so the few "private" heterozygotes left are mostly errors; shared heterozygotes are ordinary
  (0.014-0.026 outside 20-80%).
- **Homozygotes.** `vis_homref` and `c_hom` are about twice as high in 2003 and the F1s (0.009-0.010 and
  0.002-0.003) as in Western founders (0.005 and 0.001). The excess sits in bins where 2003 is homozygous for
  Eastern alleles (`hom_bins.tsv`, bins 13-15: other-read fraction about 0.002). It tracks Eastern ancestry, fits
  mapping of the more divergent haplotypes, and is far too small to suggest a material mixture. Proper-pair rates
  show the same ancestry order (2003 97.4%, F1s 98.2%, others 98.5-98.9%). No note.
- **Damage screen.** Within each sample the skew fraction is similar across C>T, T>C and C>A
  (`substitutions.tsv`). It is higher in the shallower samples (backcrosses 14-16x: 0.24-0.31) than in the deep ones,
  a depth effect. There is no C>T-specific excess and private C>T counts are ordinary. Ti/Tv among heterozygotes is
  1.87-2.05. `tv_delta_het_rate` is slightly negative in the Eastern-ancestry samples (−0.007 to −0.013), consistent
  with a different mix of sites rather than damage, since their skewed heterozygotes show no C>T-specific excess.
  Blood DNA, PCR-free.
- **Reference bias.** `filtered_hom_alt_rate` is 0.07 for everyone except 2003 (0.29). This shows that the reference
  haplotypes resemble the Western founders more than the Eastern one. No sample is the genome individual (AG18354 is
  not on the sheet).
- **Region check.** None needed: no concern or failure on genetic grounds is proposed.

Result: all ten `pass`, no DNA quality notes.

## Populations (DEC9)

Western (P. t. verus) = 1031, 1034, 1059, 1064; Eastern (P. t. schweinfurthii) = 2003. P1 assigned the founders by
PCA with 49 published, subspecies-labelled chimpanzees. Our pair data agree: Western-Eastern founder pairs have 16131-16274
opposite homozygotes against 2118-2424 within Western. The subspecies are long-separated groups with independent
demographic histories. The F1s and backcrosses are admixed by pedigree and left unassigned.

## Default cohort (DEC10)

Empty: no animal is `wild` or `wild (possible)`. Under the open DEC4, if all five founders were shown to be
wild-born they would all be candidates: no first-degree link joins them, and the six Western pairs and the four
Western-Eastern pairs are unrelated or distant. That would give a cohort of four Western and one Eastern founder.
The offspring are captive-born and stay out in any case.

## Figures

- `heterozygosity` (compare), coloured by population: shows why the reviewers' het flags arose.
- `relatedness`: shows that IBS0, not KING, separates relatives here, and where the excluded pair 2059-1076 falls.
- PCA left out. The SPEC 11.1 fit removes the sample with most `separate` links in turn, which here projects all five
  founders and fits only 1076, 1078, 2047 and 2059. That leaves three axes of nearly equal variance (0.37, 0.34, 0.29)
  describing relatedness among four offspring, which would mislead (`proposals.md`). The archived GenomeArk PCA
  remains for diagnosis.
- No map: no sample has a biological provenance.

## Independent review

A separate reviewer (Fable) was given the evidence and rules above, without my answers, for the founders' and
offspring's sample type and for the 1076 pedigree conflict.

- Founders: it independently read `captive (possible)`, judgement, with the origin-unknown note; 2003 treated
  alike; not `unknown`.
- Offspring: `captive`, record; a plain subspecies-cross note, not a hybrid flag. It raised the "deliberate cross"
  wording as arguable.
- Open or settled: it judged the agent may settle under the rule but supported an open decision or attention line
  because the outcome moves the cohort from 0 to 5.
- Pedigree: 2059-1076 paternity not supported (high confidence), `more distant relative` (moderate on degree);
  1031-1076 `unrelated or distant`; 2003-1076 `more distant relative` (moderate). It advised describing only the
  conflict, not a cause.

Disagreements: none of substance. I keep DEC4 open because a human can supply the missing fact. I rate 2003-1076 at
low rather than moderate confidence, because shared Eastern ancestry and kinship cannot be separated with one
Eastern animal.

## Sign-off

- Date 2026-12-22; reviewer v2-b94; baseline commit d429668; SPEC 0.2, POLICY rulings to 55.
- Sources checked:
  - BioProject PRJNA1357362 record and XML; all ten BioSamples; ENA run report [D1]; NCBI assembly reports [D2].
  - P1 v1 and v2 (v2 has the data statement and sample tables); P2 full text; P3 abstract.
  - PFA-related and Przeworski-lab literature via PubMed and Europe PMC; Europe PMC accession searches (no hits).
  - Crossref (no published version).
- Missing papers: none needed for the runs. Gap: no source gives the founders' birthplaces (DEC4); a human could
  consult PFA records, the chimpanzee studbook or the authors.
- Independent check: Fable reviewed sample type and the pedigree conflict (above). Outstanding human need: DEC4.
- Counts: sequenced 10; QC pass 10; passing wild 0; candidates 0; selected 0.
- Open decisions: DEC4.
- Validation: `validate.py` 0 errors, 0 warnings (2026-12-22).
- Report built and inspected (2026-12-22). It shows 0 usable of 10 sequenced (all pass QC; 5 captive, 5 captive
  (possible)) and DEC4 as the one open question with its interim answer. The heterozygosity and relatedness
  figures render; `papers.md` shows the single PRJNA1357362 row with data availability.
