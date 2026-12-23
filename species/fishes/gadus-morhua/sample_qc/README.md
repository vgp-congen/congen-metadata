# *Gadus morhua* · Sample QC

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**286 of 473** samples in the default cohort across 2 populations. **393 of 473** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **473** |  |
| Individual WGS of this species | **473** |  |
| Pass QC | **393** | −80 failed QC |
| Wild or possibly wild | **289** | −104 captive, bred line or unknown |
| Eligible for selection | **286** | −3 withheld (see below) |
| Default cohort | **286** |  |
| Strict subset (also `dna_quality = pass`) | **283** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Northwest Atlantic | 34 | 34 | 34 | 33 | 32 |
| Northeast Atlantic | 335 | 255 | 255 | 253 | 251 |
| *Unassigned* | 104 | 104 | 0 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

<details>
<summary>187 samples outside the default cohort</summary>

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [122855Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170834/) (SAMN16170834) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [122858Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170835/) (SAMN16170835) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [122860Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170836/) (SAMN16170836) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [122862Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170837/) (SAMN16170837) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [122865Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170838/) (SAMN16170838) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [122867Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170839/) (SAMN16170839) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [122872Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170842/) (SAMN16170842) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [122874Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170843/) (SAMN16170843) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [122875Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170844/) (SAMN16170844) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [122877Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170845/) (SAMN16170845) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [122879Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170846/) (SAMN16170846) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [122881Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170847/) (SAMN16170847) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [122882Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170848/) (SAMN16170848) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [122883Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170849/) (SAMN16170849) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [122886Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170850/) (SAMN16170850) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [122887Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170851/) (SAMN16170851) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [122889Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170852/) (SAMN16170852) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [122892Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170853/) (SAMN16170853) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [122894Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170854/) (SAMN16170854) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [122896Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170855/) (SAMN16170855) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [122902Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170856/) (SAMN16170856) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [122907Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170858/) (SAMN16170858) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [122908Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170859/) (SAMN16170859) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [122913Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170860/) (SAMN16170860) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [122914Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170861/) (SAMN16170861) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [122915Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170862/) (SAMN16170862) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [122916Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170863/) (SAMN16170863) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [122920Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170864/) (SAMN16170864) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [122922Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170865/) (SAMN16170865) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [122923Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170866/) (SAMN16170866) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [122924Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170867/) (SAMN16170867) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [126562Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170868/) (SAMN16170868) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [126564Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170869/) (SAMN16170869) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [126566Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170870/) (SAMN16170870) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [126572Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170871/) (SAMN16170871) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [126582Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170872/) (SAMN16170872) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [126583Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170873/) (SAMN16170873) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [126584Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170874/) (SAMN16170874) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [126586Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170875/) (SAMN16170875) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [126587Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170876/) (SAMN16170876) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [126588Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170877/) (SAMN16170877) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [126591Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170878/) (SAMN16170878) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [126593Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170879/) (SAMN16170879) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [126598Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170880/) (SAMN16170880) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [126601Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170881/) (SAMN16170881) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [126604Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170882/) (SAMN16170882) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [126611Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170883/) (SAMN16170883) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [126624Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170884/) (SAMN16170884) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [126625Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170885/) (SAMN16170885) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [126626Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170886/) (SAMN16170886) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [126628Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170887/) (SAMN16170887) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [126629Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170888/) (SAMN16170888) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [126631Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170889/) (SAMN16170889) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [126635Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170890/) (SAMN16170890) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [126641Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170892/) (SAMN16170892) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [3781Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170893/) (SAMN16170893) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [3782Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170894/) (SAMN16170894) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [3783Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170895/) (SAMN16170895) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [3784Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170896/) (SAMN16170896) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [3785Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170897/) (SAMN16170897) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [3788Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170898/) (SAMN16170898) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [3796Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170899/) (SAMN16170899) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [3800Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170900/) (SAMN16170900) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [3804Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170901/) (SAMN16170901) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [3806Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170902/) (SAMN16170902) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [3810Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170905/) (SAMN16170905) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [3813Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170906/) (SAMN16170906) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [3815Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170907/) (SAMN16170907) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [3816Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170908/) (SAMN16170908) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [3819Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170909/) (SAMN16170909) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [3821Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170910/) (SAMN16170910) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [3822Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170911/) (SAMN16170911) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [3826Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170913/) (SAMN16170913) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [3827Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170914/) (SAMN16170914) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [3831Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170915/) (SAMN16170915) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [3832Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170916/) (SAMN16170916) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [3839Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170917/) (SAMN16170917) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [3844Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170919/) (SAMN16170919) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [3848Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170921/) (SAMN16170921) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion across the sequencing batch |  |
| [RIS_27](https://www.ncbi.nlm.nih.gov/biosample/SAMN17207308/) (SAMN17207308) | Northeast Atlantic | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion | [DEC4](decisions.md#dec4) |
| [RIS_28](https://www.ncbi.nlm.nih.gov/biosample/SAMN17207307/) (SAMN17207307) | Northeast Atlantic | **DNA quality** | flag: DNA quality concern (excess allele-imbalanced heterozygotes). Check allele fractions at confidently homozygous sites in the full reads against peers (SPEC 3.1) before use | [DEC5](decisions.md#dec5) |
| [TVE1105170101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984633/) (SAMEA4984633) | Northeast Atlantic | **DNA quality** | flag: DNA quality concern (excess allele-imbalanced heterozygotes). Check allele fractions at confidently homozygous sites in the full reads against peers (SPEC 3.1) before use | [DEC5](decisions.md#dec5) |
| [GOM0907020](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628968/) (SAMEA117628968) | Northwest Atlantic | **DNA quality** | flag: DNA quality concern (low depth at called genotypes and few proper pairs). Check insert sizes and pairing of the reads in the BAM, and compare genotypes at matched depth, before use | [DEC6](decisions.md#dec6) |
| [Sample_1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA3878038/) (SAMEA3878038) | — | **Sample type** | type bred line | [DEC10](decisions.md#dec10) |
| [Sample_108_NCC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694616/) (SAMEA104694616) | — | **Sample type** | type bred line |  |
| [Sample_132_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694574/) (SAMEA104694574) | — | **Sample type** | type bred line |  |
| [Sample_133_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694524/) (SAMEA104694524) | — | **Sample type** | type bred line |  |
| [Sample_134_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694525/) (SAMEA104694525) | — | **Sample type** | type bred line |  |
| [Sample_138_NCC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694617/) (SAMEA104694617) | — | **Sample type** | type bred line |  |
| [Sample_13_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694526/) (SAMEA104694526) | — | **Sample type** | type bred line |  |
| [Sample_140_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694575/) (SAMEA104694575) | — | **Sample type** | type bred line |  |
| [Sample_151_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694527/) (SAMEA104694527) | — | **Sample type** | type bred line |  |
| [Sample_152_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694528/) (SAMEA104694528) | — | **Sample type** | type bred line |  |
| [Sample_153_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694529/) (SAMEA104694529) | — | **Sample type** | type bred line |  |
| [Sample_155_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694576/) (SAMEA104694576) | — | **Sample type** | type bred line |  |
| [Sample_15_NCC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694618/) (SAMEA104694618) | — | **Sample type** | type bred line |  |
| [Sample_162_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694530/) (SAMEA104694530) | — | **Sample type** | type bred line |  |
| [Sample_164_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694531/) (SAMEA104694531) | — | **Sample type** | type bred line |  |
| [Sample_168_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694577/) (SAMEA104694577) | — | **Sample type** | type bred line |  |
| [Sample_172_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694578/) (SAMEA104694578) | — | **Sample type** | type bred line |  |
| [Sample_173_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694579/) (SAMEA104694579) | — | **Sample type** | type bred line |  |
| [Sample_199_NCC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694619/) (SAMEA104694619) | — | **Sample type** | type bred line |  |
| [Sample_1_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694532/) (SAMEA104694532) | — | **Sample type** | type bred line | [DEC10](decisions.md#dec10) |
| [Sample_200_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694533/) (SAMEA104694533) | — | **Sample type** | type bred line |  |
| [Sample_201_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694534/) (SAMEA104694534) | — | **Sample type** | type bred line |  |
| [Sample_205_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694580/) (SAMEA104694580) | — | **Sample type** | type bred line |  |
| [Sample_214_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694581/) (SAMEA104694581) | — | **Sample type** | type bred line |  |
| [Sample_215_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694582/) (SAMEA104694582) | — | **Sample type** | type bred line |  |
| [Sample_223_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694535/) (SAMEA104694535) | — | **Sample type** | type bred line |  |
| [Sample_224_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694583/) (SAMEA104694583) | — | **Sample type** | type bred line |  |
| [Sample_230_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694584/) (SAMEA104694584) | — | **Sample type** | type bred line |  |
| [Sample_249_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694536/) (SAMEA104694536) | — | **Sample type** | type bred line |  |
| [Sample_251_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694585/) (SAMEA104694585) | — | **Sample type** | type bred line |  |
| [Sample_253_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694537/) (SAMEA104694537) | — | **Sample type** | type bred line |  |
| [Sample_256_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694538/) (SAMEA104694538) | — | **Sample type** | type bred line |  |
| [Sample_258_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694539/) (SAMEA104694539) | — | **Sample type** | type bred line |  |
| [Sample_267_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694586/) (SAMEA104694586) | — | **Sample type** | type bred line |  |
| [Sample_271_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694587/) (SAMEA104694587) | — | **Sample type** | type bred line |  |
| [Sample_272_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694540/) (SAMEA104694540) | — | **Sample type** | type bred line |  |
| [Sample_274_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694541/) (SAMEA104694541) | — | **Sample type** | type bred line |  |
| [Sample_276_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694588/) (SAMEA104694588) | — | **Sample type** | type bred line |  |
| [Sample_27_NCC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694620/) (SAMEA104694620) | — | **Sample type** | type bred line |  |
| [Sample_280_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694542/) (SAMEA104694542) | — | **Sample type** | type bred line |  |
| [Sample_283_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694543/) (SAMEA104694543) | — | **Sample type** | type bred line |  |
| [Sample_285_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694589/) (SAMEA104694589) | — | **Sample type** | type bred line |  |
| [Sample_286_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694544/) (SAMEA104694544) | — | **Sample type** | type bred line |  |
| [Sample_28_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694545/) (SAMEA104694545) | — | **Sample type** | type bred line |  |
| [Sample_291_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694590/) (SAMEA104694590) | — | **Sample type** | type bred line |  |
| [Sample_303_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694591/) (SAMEA104694591) | — | **Sample type** | type bred line |  |
| [Sample_304_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694546/) (SAMEA104694546) | — | **Sample type** | type bred line |  |
| [Sample_310_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694547/) (SAMEA104694547) | — | **Sample type** | type bred line |  |
| [Sample_312_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694592/) (SAMEA104694592) | — | **Sample type** | type bred line |  |
| [Sample_328_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694593/) (SAMEA104694593) | — | **Sample type** | type bred line |  |
| [Sample_329_NCC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694621/) (SAMEA104694621) | — | **Sample type** | type bred line |  |
| [Sample_338_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694594/) (SAMEA104694594) | — | **Sample type** | type bred line |  |
| [Sample_33_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694595/) (SAMEA104694595) | — | **Sample type** | type bred line |  |
| [Sample_347_NCC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694622/) (SAMEA104694622) | — | **Sample type** | type bred line |  |
| [Sample_349_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694596/) (SAMEA104694596) | — | **Sample type** | type bred line |  |
| [Sample_350_NCC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694623/) (SAMEA104694623) | — | **Sample type** | type bred line |  |
| [Sample_35_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694548/) (SAMEA104694548) | — | **Sample type** | type bred line |  |
| [Sample_363_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694549/) (SAMEA104694549) | — | **Sample type** | type bred line |  |
| [Sample_364_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694597/) (SAMEA104694597) | — | **Sample type** | type bred line |  |
| [Sample_365_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694598/) (SAMEA104694598) | — | **Sample type** | type bred line |  |
| [Sample_36_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694550/) (SAMEA104694550) | — | **Sample type** | type bred line |  |
| [Sample_37_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694551/) (SAMEA104694551) | — | **Sample type** | type bred line |  |
| [Sample_387_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694552/) (SAMEA104694552) | — | **Sample type** | type bred line |  |
| [Sample_389_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694599/) (SAMEA104694599) | — | **Sample type** | type bred line |  |
| [Sample_3_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694553/) (SAMEA104694553) | — | **Sample type** | type bred line |  |
| [Sample_400_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694600/) (SAMEA104694600) | — | **Sample type** | type bred line |  |
| [Sample_402_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694601/) (SAMEA104694601) | — | **Sample type** | type bred line |  |
| [Sample_403_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694602/) (SAMEA104694602) | — | **Sample type** | type bred line |  |
| [Sample_405_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694603/) (SAMEA104694603) | — | **Sample type** | type bred line |  |
| [Sample_408_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694604/) (SAMEA104694604) | — | **Sample type** | type bred line |  |
| [Sample_40_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694573/) (SAMEA104694573) | — | **Sample type** | type bred line |  |
| [Sample_41_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694554/) (SAMEA104694554) | — | **Sample type** | type bred line |  |
| [Sample_422_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694555/) (SAMEA104694555) | — | **Sample type** | type bred line |  |
| [Sample_424_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694605/) (SAMEA104694605) | — | **Sample type** | type bred line |  |
| [Sample_433_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694606/) (SAMEA104694606) | — | **Sample type** | type bred line |  |
| [Sample_436_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694607/) (SAMEA104694607) | — | **Sample type** | type bred line |  |
| [Sample_437_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694608/) (SAMEA104694608) | — | **Sample type** | type bred line |  |
| [Sample_43_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694609/) (SAMEA104694609) | — | **Sample type** | type bred line |  |
| [Sample_448_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694556/) (SAMEA104694556) | — | **Sample type** | type bred line |  |
| [Sample_449_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694610/) (SAMEA104694610) | — | **Sample type** | type bred line |  |
| [Sample_456_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694557/) (SAMEA104694557) | — | **Sample type** | type bred line |  |
| [Sample_458_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694611/) (SAMEA104694611) | — | **Sample type** | type bred line |  |
| [Sample_46_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694558/) (SAMEA104694558) | — | **Sample type** | type bred line |  |
| [Sample_477_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694559/) (SAMEA104694559) | — | **Sample type** | type bred line |  |
| [Sample_47_NCC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694624/) (SAMEA104694624) | — | **Sample type** | type bred line |  |
| [Sample_494_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694560/) (SAMEA104694560) | — | **Sample type** | type bred line | [DEC7](decisions.md#dec7) |
| [Sample_496_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694561/) (SAMEA104694561) | — | **Sample type** | type bred line |  |
| [Sample_497_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694562/) (SAMEA104694562) | — | **Sample type** | type bred line |  |
| [Sample_500_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694612/) (SAMEA104694612) | — | **Sample type** | type bred line |  |
| [Sample_501_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694613/) (SAMEA104694613) | — | **Sample type** | type bred line |  |
| [Sample_510_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694563/) (SAMEA104694563) | — | **Sample type** | type bred line |  |
| [Sample_511_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694614/) (SAMEA104694614) | — | **Sample type** | type bred line |  |
| [Sample_63_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694564/) (SAMEA104694564) | — | **Sample type** | type bred line |  |
| [Sample_69_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694565/) (SAMEA104694565) | — | **Sample type** | type bred line |  |
| [Sample_72_NCC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694625/) (SAMEA104694625) | — | **Sample type** | type bred line |  |
| [Sample_73_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694566/) (SAMEA104694566) | — | **Sample type** | type bred line |  |
| [Sample_75_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694567/) (SAMEA104694567) | — | **Sample type** | type bred line |  |
| [Sample_79_NCC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694626/) (SAMEA104694626) | — | **Sample type** | type bred line |  |
| [Sample_80_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694568/) (SAMEA104694568) | — | **Sample type** | type bred line |  |
| [Sample_84_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694569/) (SAMEA104694569) | — | **Sample type** | type bred line |  |
| [Sample_85_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694570/) (SAMEA104694570) | — | **Sample type** | type bred line |  |
| [Sample_87_CROSS](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694615/) (SAMEA104694615) | — | **Sample type** | type bred line |  |
| [Sample_88_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694571/) (SAMEA104694571) | — | **Sample type** | type bred line |  |
| [Sample_89_NEAC](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104694572/) (SAMEA104694572) | — | **Sample type** | type bred line |  |

</details>

<details>
<summary>Samples in the default cohort (286)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [117646Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170923/) (SAMN16170923) | Northeast Atlantic | pass |
| [117787Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170924/) (SAMN16170924) | Northeast Atlantic | pass |
| [117788Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170925/) (SAMN16170925) | Northeast Atlantic | pass |
| [117864Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170927/) (SAMN16170927) | Northeast Atlantic | pass |
| [117866Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170928/) (SAMN16170928) | Northeast Atlantic | pass |
| [117873Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170929/) (SAMN16170929) | Northeast Atlantic | pass |
| [117877Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170930/) (SAMN16170930) | Northeast Atlantic | pass |
| [117886Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170931/) (SAMN16170931) | Northeast Atlantic | pass |
| [117913Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170933/) (SAMN16170933) | Northeast Atlantic | pass |
| [117922Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170934/) (SAMN16170934) | Northeast Atlantic | pass |
| [119342Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170935/) (SAMN16170935) | Northeast Atlantic | pass |
| [119344Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170936/) (SAMN16170936) | Northeast Atlantic | pass |
| [119346Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170937/) (SAMN16170937) | Northeast Atlantic | pass |
| [119351Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170938/) (SAMN16170938) | Northeast Atlantic | pass |
| [119353Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170939/) (SAMN16170939) | Northeast Atlantic | pass |
| [119354Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170940/) (SAMN16170940) | Northeast Atlantic | pass |
| [119405Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170941/) (SAMN16170941) | Northeast Atlantic | pass |
| [119418Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170942/) (SAMN16170942) | Northeast Atlantic | pass |
| [119420Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170943/) (SAMN16170943) | Northeast Atlantic | pass |
| [119427Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170944/) (SAMN16170944) | Northeast Atlantic | pass |
| [119444Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170945/) (SAMN16170945) | Northeast Atlantic | pass |
| [119450Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170946/) (SAMN16170946) | Northeast Atlantic | pass |
| [119465Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170947/) (SAMN16170947) | Northeast Atlantic | pass |
| [119468Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170948/) (SAMN16170948) | Northeast Atlantic | pass |
| [119481Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170949/) (SAMN16170949) | Northeast Atlantic | pass |
| [119483Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170950/) (SAMN16170950) | Northeast Atlantic | pass |
| [119486Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170951/) (SAMN16170951) | Northeast Atlantic | pass |
| [119498Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170952/) (SAMN16170952) | Northeast Atlantic | pass |
| [119534Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170953/) (SAMN16170953) | Northeast Atlantic | pass |
| [119544Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170954/) (SAMN16170954) | Northeast Atlantic | pass |
| [119548Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170955/) (SAMN16170955) | Northeast Atlantic | pass |
| [119549Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170956/) (SAMN16170956) | Northeast Atlantic | pass |
| [119559Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170957/) (SAMN16170957) | Northeast Atlantic | pass |
| [119568Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170958/) (SAMN16170958) | Northeast Atlantic | pass |
| [119569Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170959/) (SAMN16170959) | Northeast Atlantic | pass |
| [119588Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170960/) (SAMN16170960) | Northeast Atlantic | pass |
| [124331Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170961/) (SAMN16170961) | Northeast Atlantic | pass |
| [124334Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170962/) (SAMN16170962) | Northeast Atlantic | pass |
| [124352Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170963/) (SAMN16170963) | Northeast Atlantic | pass |
| [124360Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170964/) (SAMN16170964) | Northeast Atlantic | pass |
| [124447Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170965/) (SAMN16170965) | Northeast Atlantic | pass |
| [124819Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170966/) (SAMN16170966) | Northeast Atlantic | pass |
| [124831Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170967/) (SAMN16170967) | Northeast Atlantic | pass |
| [124837Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170968/) (SAMN16170968) | Northeast Atlantic | pass |
| [3007Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170969/) (SAMN16170969) | Northeast Atlantic | pass |
| [3033Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170970/) (SAMN16170970) | Northeast Atlantic | pass |
| [3066Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170971/) (SAMN16170971) | Northeast Atlantic | pass |
| [3077Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170972/) (SAMN16170972) | Northeast Atlantic | pass |
| [3078Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170973/) (SAMN16170973) | Northeast Atlantic | pass |
| [3080Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170974/) (SAMN16170974) | Northeast Atlantic | pass with notes |
| [3083Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170975/) (SAMN16170975) | Northeast Atlantic | pass |
| [3084Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170976/) (SAMN16170976) | Northeast Atlantic | pass |
| [3098Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170977/) (SAMN16170977) | Northeast Atlantic | pass |
| [3102Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170978/) (SAMN16170978) | Northeast Atlantic | pass |
| [3106Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170979/) (SAMN16170979) | Northeast Atlantic | pass |
| [3109Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170980/) (SAMN16170980) | Northeast Atlantic | pass |
| [3110Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170981/) (SAMN16170981) | Northeast Atlantic | pass |
| [3137Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170982/) (SAMN16170982) | Northeast Atlantic | pass |
| [3159Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170983/) (SAMN16170983) | Northeast Atlantic | pass |
| [3160Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170984/) (SAMN16170984) | Northeast Atlantic | pass |
| [3167Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170985/) (SAMN16170985) | Northeast Atlantic | pass |
| [3168Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170986/) (SAMN16170986) | Northeast Atlantic | pass |
| [3202Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170988/) (SAMN16170988) | Northeast Atlantic | pass |
| [3284Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170989/) (SAMN16170989) | Northeast Atlantic | pass |
| [3293Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170990/) (SAMN16170990) | Northeast Atlantic | pass |
| [3338Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170991/) (SAMN16170991) | Northeast Atlantic | pass |
| [3340Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170992/) (SAMN16170992) | Northeast Atlantic | pass |
| [3344Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170993/) (SAMN16170993) | Northeast Atlantic | pass |
| [3350Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170994/) (SAMN16170994) | Northeast Atlantic | pass |
| [3397Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170996/) (SAMN16170996) | Northeast Atlantic | pass |
| [3512Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170997/) (SAMN16170997) | Northeast Atlantic | pass |
| [3520Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170998/) (SAMN16170998) | Northeast Atlantic | pass |
| [3521Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16170999/) (SAMN16170999) | Northeast Atlantic | pass |
| [3525Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16171000/) (SAMN16171000) | Northeast Atlantic | pass |
| [3529Ice.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN16171001/) (SAMN16171001) | Northeast Atlantic | pass |
| [AVE1403Z10](https://www.ncbi.nlm.nih.gov/biosample/SAMEA8104210/) (SAMEA8104210) | Northeast Atlantic | pass |
| [AVE1403Z11](https://www.ncbi.nlm.nih.gov/biosample/SAMEA8104211/) (SAMEA8104211) | Northeast Atlantic | pass |
| [AVE14090020101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984331/) (SAMEA4984331) | Northeast Atlantic | pass |
| [AVE14090030101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984332/) (SAMEA4984332) | Northeast Atlantic | pass |
| [AVE14090040101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984333/) (SAMEA4984333) | Northeast Atlantic | pass |
| [AVE14090050101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984334/) (SAMEA4984334) | Northeast Atlantic | pass |
| [AVE14090080101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984338/) (SAMEA4984338) | Northeast Atlantic | pass |
| [AVE14090090101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984339/) (SAMEA4984339) | Northeast Atlantic | pass |
| [AVE14090100101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984340/) (SAMEA4984340) | Northeast Atlantic | pass |
| [AVE14090120101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984341/) (SAMEA4984341) | Northeast Atlantic | pass |
| [AVE14090130101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984342/) (SAMEA4984342) | Northeast Atlantic | pass |
| [AVE14090170101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984347/) (SAMEA4984347) | Northeast Atlantic | pass |
| [AVE14090190101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984348/) (SAMEA4984348) | Northeast Atlantic | pass |
| [AVE14090200101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984349/) (SAMEA4984349) | Northeast Atlantic | pass |
| [ICC0304Z11](https://www.ncbi.nlm.nih.gov/biosample/SAMEA8104205/) (SAMEA8104205) | Northeast Atlantic | pass |
| [ICO0304Z20](https://www.ncbi.nlm.nih.gov/biosample/SAMEA8104204/) (SAMEA8104204) | Northeast Atlantic | pass |
| [ICO0304Z23](https://www.ncbi.nlm.nih.gov/biosample/SAMEA8104203/) (SAMEA8104203) | Northeast Atlantic | pass |
| [LIL_1](https://www.ncbi.nlm.nih.gov/biosample/SAMN17207316/) (SAMN17207316) | Northeast Atlantic | pass |
| [LIL_10](https://www.ncbi.nlm.nih.gov/biosample/SAMN17207314/) (SAMN17207314) | Northeast Atlantic | pass |
| [LIL_11](https://www.ncbi.nlm.nih.gov/biosample/SAMN17207312/) (SAMN17207312) | Northeast Atlantic | pass |
| [LIL_13](https://www.ncbi.nlm.nih.gov/biosample/SAMN17207313/) (SAMN17207313) | Northeast Atlantic | pass |
| [LIL_15](https://www.ncbi.nlm.nih.gov/biosample/SAMN17207315/) (SAMN17207315) | Northeast Atlantic | pass |
| [LIL_24](https://www.ncbi.nlm.nih.gov/biosample/SAMN17207319/) (SAMN17207319) | Northeast Atlantic | pass |
| [LIL_25](https://www.ncbi.nlm.nih.gov/biosample/SAMN17207320/) (SAMN17207320) | Northeast Atlantic | pass |
| [LIL_38](https://www.ncbi.nlm.nih.gov/biosample/SAMN17207322/) (SAMN17207322) | Northeast Atlantic | pass |
| [LIL_42](https://www.ncbi.nlm.nih.gov/biosample/SAMN17207321/) (SAMN17207321) | Northeast Atlantic | pass |
| [LIL_48](https://www.ncbi.nlm.nih.gov/biosample/SAMN17207317/) (SAMN17207317) | Northeast Atlantic | pass |
| [LIL_9](https://www.ncbi.nlm.nih.gov/biosample/SAMN17207318/) (SAMN17207318) | Northeast Atlantic | pass |
| [LOF1103016](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628926/) (SAMEA117628926) | Northeast Atlantic | pass |
| [LOF1103Z11](https://www.ncbi.nlm.nih.gov/biosample/SAMEA8104206/) (SAMEA8104206) | Northeast Atlantic | pass |
| [LOF1103Z24](https://www.ncbi.nlm.nih.gov/biosample/SAMEA8110767/) (SAMEA8110767) | Northeast Atlantic | pass |
| [LOF1106001](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628901/) (SAMEA117628901) | Northeast Atlantic | pass |
| [LOF1106003](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628903/) (SAMEA117628903) | Northeast Atlantic | pass |
| [LOF1106005](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628905/) (SAMEA117628905) | Northeast Atlantic | pass |
| [LOF1106006](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628906/) (SAMEA117628906) | Northeast Atlantic | pass |
| [LOF1106008](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628908/) (SAMEA117628908) | Northeast Atlantic | pass |
| [LOF1106012](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628912/) (SAMEA117628912) | Northeast Atlantic | pass |
| [LOF1106013](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628913/) (SAMEA117628913) | Northeast Atlantic | pass |
| [LOF1106015](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628915/) (SAMEA117628915) | Northeast Atlantic | pass |
| [LOF1106019](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628919/) (SAMEA117628919) | Northeast Atlantic | pass |
| [LOF1106021](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628921/) (SAMEA117628921) | Northeast Atlantic | pass |
| [LOF1106022](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628922/) (SAMEA117628922) | Northeast Atlantic | pass |
| [LOF1106023](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628923/) (SAMEA117628923) | Northeast Atlantic | pass |
| [LOF1403001_HM_309](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7587969/) (SAMEA7587969) | Northeast Atlantic | pass |
| [LOF1403002_HM_310](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7587970/) (SAMEA7587970) | Northeast Atlantic | pass |
| [LOF1403003_HM_311](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7587971/) (SAMEA7587971) | Northeast Atlantic | pass |
| [LOF1403004_HM_312](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7587972/) (SAMEA7587972) | Northeast Atlantic | pass |
| [LOF1403005_HM_313](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7587973/) (SAMEA7587973) | Northeast Atlantic | pass |
| [LOF1403006_HM_314](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7587974/) (SAMEA7587974) | Northeast Atlantic | pass |
| [LOF1403007_HM_315](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7587975/) (SAMEA7587975) | Northeast Atlantic | pass |
| [LOF1403008_HM_316](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7587976/) (SAMEA7587976) | Northeast Atlantic | pass |
| [LOF1403009_HM_317](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7587977/) (SAMEA7587977) | Northeast Atlantic | pass |
| [LOF1403010_HM_318](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7587978/) (SAMEA7587978) | Northeast Atlantic | pass |
| [LOF1403011_HM_319](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7587979/) (SAMEA7587979) | Northeast Atlantic | pass |
| [LOF1403012_HM_320](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7587980/) (SAMEA7587980) | Northeast Atlantic | pass |
| [LOF1403014_HM_322](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7587982/) (SAMEA7587982) | Northeast Atlantic | pass |
| [LOF1403015_HM_323](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7587983/) (SAMEA7587983) | Northeast Atlantic | pass |
| [LOF1403016_HM_324](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7587984/) (SAMEA7587984) | Northeast Atlantic | pass |
| [LOF1403017_HM_325](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7587985/) (SAMEA7587985) | Northeast Atlantic | pass |
| [LOF1403018_HM_326](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7587986/) (SAMEA7587986) | Northeast Atlantic | pass |
| [LOF1403019_HM_327](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7587987/) (SAMEA7587987) | Northeast Atlantic | pass |
| [LOF1403023_HM_331](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7587991/) (SAMEA7587991) | Northeast Atlantic | pass |
| [LOF1403024_HM_332](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7587992/) (SAMEA7587992) | Northeast Atlantic | pass |
| [LOF1408001](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628927/) (SAMEA117628927) | Northeast Atlantic | pass |
| [LOF1408002](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628928/) (SAMEA117628928) | Northeast Atlantic | pass |
| [LOF1408003](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628929/) (SAMEA117628929) | Northeast Atlantic | pass with notes |
| [LOF1408004](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628930/) (SAMEA117628930) | Northeast Atlantic | pass |
| [LOF1408005](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117633231/) (SAMEA117633231) | Northeast Atlantic | pass |
| [LOF1408007](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628932/) (SAMEA117628932) | Northeast Atlantic | pass |
| [LOF1408008](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628933/) (SAMEA117628933) | Northeast Atlantic | pass |
| [LOF1408009](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628934/) (SAMEA117628934) | Northeast Atlantic | pass |
| [LOF1408010](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628935/) (SAMEA117628935) | Northeast Atlantic | pass |
| [LOF1408011](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628936/) (SAMEA117628936) | Northeast Atlantic | pass |
| [LOF1408012](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628937/) (SAMEA117628937) | Northeast Atlantic | pass |
| [LOF1408013](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117633232/) (SAMEA117633232) | Northeast Atlantic | pass |
| [LOF1408015](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628939/) (SAMEA117628939) | Northeast Atlantic | pass |
| [LOF1408016](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628940/) (SAMEA117628940) | Northeast Atlantic | pass |
| [LOF1408017](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628941/) (SAMEA117628941) | Northeast Atlantic | pass |
| [LOF1408018](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628942/) (SAMEA117628942) | Northeast Atlantic | pass |
| [LOF1408019](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628943/) (SAMEA117628943) | Northeast Atlantic | pass |
| [LOF1408020](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628944/) (SAMEA117628944) | Northeast Atlantic | pass |
| [LOF1408021](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628945/) (SAMEA117628945) | Northeast Atlantic | pass |
| [LOF1408022](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628946/) (SAMEA117628946) | Northeast Atlantic | pass |
| [LOF1408023](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628952/) (SAMEA117628952) | Northeast Atlantic | pass |
| [LOF1408025](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628947/) (SAMEA117628947) | Northeast Atlantic | pass |
| [LOF1408026](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628948/) (SAMEA117628948) | Northeast Atlantic | pass |
| [LOF1408027](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628949/) (SAMEA117628949) | Northeast Atlantic | pass |
| [NOR0203040101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984552/) (SAMEA4984552) | Northeast Atlantic | pass |
| [NOR0203080101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984562/) (SAMEA4984562) | Northeast Atlantic | pass |
| [NOR0203110101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984569/) (SAMEA4984569) | Northeast Atlantic | pass |
| [NOR0203150101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984579/) (SAMEA4984579) | Northeast Atlantic | pass |
| [NOR0203160101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984580/) (SAMEA4984580) | Northeast Atlantic | pass |
| [NOR0203200101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984590/) (SAMEA4984590) | Northeast Atlantic | pass |
| [NOR0203210101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984591/) (SAMEA4984591) | Northeast Atlantic | pass |
| [NOR0203230101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984595/) (SAMEA4984595) | Northeast Atlantic | pass |
| [NOR0203240101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984596/) (SAMEA4984596) | Northeast Atlantic | pass |
| [ORE12030010101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984597/) (SAMEA4984597) | Northeast Atlantic | pass |
| [ORE12030020101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984598/) (SAMEA4984598) | Northeast Atlantic | pass |
| [ORE12030050101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984601/) (SAMEA4984601) | Northeast Atlantic | pass |
| [ORE12030070101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984603/) (SAMEA4984603) | Northeast Atlantic | pass |
| [ORE12030100101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984606/) (SAMEA4984606) | Northeast Atlantic | pass |
| [ORE12030140101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984610/) (SAMEA4984610) | Northeast Atlantic | pass |
| [ORE12030150101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984611/) (SAMEA4984611) | Northeast Atlantic | pass |
| [ORE12030170101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984613/) (SAMEA4984613) | Northeast Atlantic | pass |
| [ORE12030180101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984614/) (SAMEA4984614) | Northeast Atlantic | pass |
| [ORE12030190101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984615/) (SAMEA4984615) | Northeast Atlantic | pass |
| [ORE12030210101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984617/) (SAMEA4984617) | Northeast Atlantic | pass |
| [RIS_29](https://www.ncbi.nlm.nih.gov/biosample/SAMN17207309/) (SAMN17207309) | Northeast Atlantic | pass |
| [RIS_30](https://www.ncbi.nlm.nih.gov/biosample/SAMN17207310/) (SAMN17207310) | Northeast Atlantic | pass |
| [RIS_4](https://www.ncbi.nlm.nih.gov/biosample/SAMN17207311/) (SAMN17207311) | Northeast Atlantic | pass |
| [RIS_47](https://www.ncbi.nlm.nih.gov/biosample/SAMN17207305/) (SAMN17207305) | Northeast Atlantic | pass |
| [RIS_48](https://www.ncbi.nlm.nih.gov/biosample/SAMN17207306/) (SAMN17207306) | Northeast Atlantic | pass |
| [RIS_7](https://www.ncbi.nlm.nih.gov/biosample/SAMN17207304/) (SAMN17207304) | Northeast Atlantic | pass |
| [TVE1105010101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984618/) (SAMEA4984618) | Northeast Atlantic | pass |
| [TVE1105020101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984619/) (SAMEA4984619) | Northeast Atlantic | pass |
| [TVE1105030101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984620/) (SAMEA4984620) | Northeast Atlantic | pass |
| [TVE1105050101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984622/) (SAMEA4984622) | Northeast Atlantic | pass |
| [TVE1105060101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984623/) (SAMEA4984623) | Northeast Atlantic | pass |
| [TVE1105070101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984624/) (SAMEA4984624) | Northeast Atlantic | pass |
| [TVE1105080101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984625/) (SAMEA4984625) | Northeast Atlantic | pass |
| [TVE1105090101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984626/) (SAMEA4984626) | Northeast Atlantic | pass |
| [TVE1105110101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984627/) (SAMEA4984627) | Northeast Atlantic | pass |
| [TVE1105120101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984628/) (SAMEA4984628) | Northeast Atlantic | pass |
| [TVE1105130101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984629/) (SAMEA4984629) | Northeast Atlantic | pass |
| [TVE1105140101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984630/) (SAMEA4984630) | Northeast Atlantic | pass |
| [TVE1105150101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984631/) (SAMEA4984631) | Northeast Atlantic | pass |
| [TVE1105160101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984632/) (SAMEA4984632) | Northeast Atlantic | pass |
| [TVE1105180101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984634/) (SAMEA4984634) | Northeast Atlantic | pass |
| [TVE1105200101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984636/) (SAMEA4984636) | Northeast Atlantic | pass |
| [TVE1105210101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984637/) (SAMEA4984637) | Northeast Atlantic | pass |
| [TVE1105220101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984638/) (SAMEA4984638) | Northeast Atlantic | pass |
| [TVE1105230101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984639/) (SAMEA4984639) | Northeast Atlantic | pass |
| [TVE1105240101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984640/) (SAMEA4984640) | Northeast Atlantic | pass |
| [TVE1205010101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984641/) (SAMEA4984641) | Northeast Atlantic | pass |
| [TVE1205020101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984642/) (SAMEA4984642) | Northeast Atlantic | pass |
| [TVE1205030101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984643/) (SAMEA4984643) | Northeast Atlantic | pass |
| [TVE1205040101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984644/) (SAMEA4984644) | Northeast Atlantic | pass |
| [TVE1205050101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984645/) (SAMEA4984645) | Northeast Atlantic | pass |
| [TVE1205060101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984646/) (SAMEA4984646) | Northeast Atlantic | pass |
| [TVE1205070101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984647/) (SAMEA4984647) | Northeast Atlantic | pass |
| [TVE1205080101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984648/) (SAMEA4984648) | Northeast Atlantic | pass |
| [TVE1205090101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984649/) (SAMEA4984649) | Northeast Atlantic | pass |
| [TVE1205100101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984650/) (SAMEA4984650) | Northeast Atlantic | pass |
| [TVE1205110101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984651/) (SAMEA4984651) | Northeast Atlantic | pass |
| [TVE1205120101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984652/) (SAMEA4984652) | Northeast Atlantic | pass |
| [TVE1205130101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984653/) (SAMEA4984653) | Northeast Atlantic | pass |
| [TVE1205140101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984654/) (SAMEA4984654) | Northeast Atlantic | pass |
| [TVE1205150101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984655/) (SAMEA4984655) | Northeast Atlantic | pass |
| [TVE1205160101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984656/) (SAMEA4984656) | Northeast Atlantic | pass |
| [TVE1205170101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984657/) (SAMEA4984657) | Northeast Atlantic | pass |
| [TVE1205180101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984658/) (SAMEA4984658) | Northeast Atlantic | pass |
| [TVE1205190101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984659/) (SAMEA4984659) | Northeast Atlantic | pass |
| [TVE1205210101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984660/) (SAMEA4984660) | Northeast Atlantic | pass |
| [TVE1205220101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984661/) (SAMEA4984661) | Northeast Atlantic | pass |
| [TVE1205230101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984662/) (SAMEA4984662) | Northeast Atlantic | pass |
| [TVE1205240101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984663/) (SAMEA4984663) | Northeast Atlantic | pass |
| [TVE1205250101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984664/) (SAMEA4984664) | Northeast Atlantic | pass |
| [TVE1205270101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984666/) (SAMEA4984666) | Northeast Atlantic | pass |
| [TVE1205280101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984667/) (SAMEA4984667) | Northeast Atlantic | pass |
| [TVE1205300101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984669/) (SAMEA4984669) | Northeast Atlantic | pass |
| [TVE1205310101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984670/) (SAMEA4984670) | Northeast Atlantic | pass |
| [TVE1205320101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984671/) (SAMEA4984671) | Northeast Atlantic | pass |
| [TVE1205330101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984672/) (SAMEA4984672) | Northeast Atlantic | pass |
| [TVE1205340101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984673/) (SAMEA4984673) | Northeast Atlantic | pass |
| [TVE1305010101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984674/) (SAMEA4984674) | Northeast Atlantic | pass |
| [TVE1305020101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984675/) (SAMEA4984675) | Northeast Atlantic | pass |
| [TVE1305030101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984676/) (SAMEA4984676) | Northeast Atlantic | pass |
| [TVE1305040101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984677/) (SAMEA4984677) | Northeast Atlantic | pass |
| [TVE1305050101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984678/) (SAMEA4984678) | Northeast Atlantic | pass |
| [TVE1305060101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984679/) (SAMEA4984679) | Northeast Atlantic | pass |
| [TVE1305070101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984680/) (SAMEA4984680) | Northeast Atlantic | pass |
| [TVE1305080101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984681/) (SAMEA4984681) | Northeast Atlantic | pass |
| [TVE1305090101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984682/) (SAMEA4984682) | Northeast Atlantic | pass |
| [TVE1305100101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984683/) (SAMEA4984683) | Northeast Atlantic | pass |
| [TVE1305110101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984684/) (SAMEA4984684) | Northeast Atlantic | pass |
| [TVE1305120101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984685/) (SAMEA4984685) | Northeast Atlantic | pass |
| [TVE1305130101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984686/) (SAMEA4984686) | Northeast Atlantic | pass |
| [TVE1305140101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4984687/) (SAMEA4984687) | Northeast Atlantic | pass |
| [BAT1309Z03](https://www.ncbi.nlm.nih.gov/biosample/SAMEA8104201/) (SAMEA8104201) | Northwest Atlantic | pass |
| [BAT1309Z10](https://www.ncbi.nlm.nih.gov/biosample/SAMEA8104202/) (SAMEA8104202) | Northwest Atlantic | pass |
| [GOM0907001](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628954/) (SAMEA117628954) | Northwest Atlantic | pass |
| [GOM0907004](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628955/) (SAMEA117628955) | Northwest Atlantic | pass |
| [GOM0907006](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628956/) (SAMEA117628956) | Northwest Atlantic | pass |
| [GOM0907009](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628957/) (SAMEA117628957) | Northwest Atlantic | pass |
| [GOM0907010](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628958/) (SAMEA117628958) | Northwest Atlantic | pass |
| [GOM0907011](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628959/) (SAMEA117628959) | Northwest Atlantic | pass |
| [GOM0907012](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628960/) (SAMEA117628960) | Northwest Atlantic | pass |
| [GOM0907013](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628961/) (SAMEA117628961) | Northwest Atlantic | pass |
| [GOM0907014](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628962/) (SAMEA117628962) | Northwest Atlantic | pass |
| [GOM0907015](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628963/) (SAMEA117628963) | Northwest Atlantic | pass |
| [GOM0907016](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628964/) (SAMEA117628964) | Northwest Atlantic | pass |
| [GOM0907017](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628965/) (SAMEA117628965) | Northwest Atlantic | pass |
| [GOM0907018](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628966/) (SAMEA117628966) | Northwest Atlantic | pass |
| [GOM0907019](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117628967/) (SAMEA117628967) | Northwest Atlantic | pass |
| [TWI1307001_HM_333](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7587993/) (SAMEA7587993) | Northwest Atlantic | pass |
| [TWI1307002_HM_334](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7587994/) (SAMEA7587994) | Northwest Atlantic | pass |
| [TWI1307003_HM_335](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7587995/) (SAMEA7587995) | Northwest Atlantic | pass |
| [TWI1307004_HM_336](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7587996/) (SAMEA7587996) | Northwest Atlantic | pass |
| [TWI1307007_HM_341](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7588001/) (SAMEA7588001) | Northwest Atlantic | pass with notes |
| [TWI1307008_HM_342](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7588002/) (SAMEA7588002) | Northwest Atlantic | pass |
| [TWI1307009_HM_343](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7588003/) (SAMEA7588003) | Northwest Atlantic | pass |
| [TWI1307010_HM_344](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7588004/) (SAMEA7588004) | Northwest Atlantic | pass |
| [TWI1307011_HM_345](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7588005/) (SAMEA7588005) | Northwest Atlantic | pass |
| [TWI1307012_HM_346](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7588006/) (SAMEA7588006) | Northwest Atlantic | pass |
| [TWI1307015_HM_351](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7588011/) (SAMEA7588011) | Northwest Atlantic | pass |
| [TWI1307016_HM_352](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7588012/) (SAMEA7588012) | Northwest Atlantic | pass |
| [TWI1307017_HM_353](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7588013/) (SAMEA7588013) | Northwest Atlantic | pass |
| [TWI1307018_HM_354](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7588014/) (SAMEA7588014) | Northwest Atlantic | pass |
| [TWI1307019_HM_355](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7588015/) (SAMEA7588015) | Northwest Atlantic | pass |
| [TWI1307020_HM_356](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7588016/) (SAMEA7588016) | Northwest Atlantic | pass |
| [TWI1307024_HM_362](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7588022/) (SAMEA7588022) | Northwest Atlantic | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 386 pass · 4 pass with notes · 3 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **283 of 286** samples in the default cohort.

**3080Ice.bam** (SAMN16170974) · pass with notes · in the default cohort  
DNA quality note: mild excess of allele-imbalanced heterozygotes relative to peers, heterozygosity ordinary after filters

**GOM0907020** (SAMEA117628968) · pass with concern · outside the cohort  
flag: DNA quality concern (low depth at called genotypes and few proper pairs). Check insert sizes and pairing of the reads in the BAM, and compare genotypes at matched depth, before use

**LOF1408003** (SAMEA117628929) · pass with notes · in the default cohort  
recorded ecotype: Norwegian coastal cod (NCC); DNA quality note: mild excess of allele-imbalanced heterozygotes relative to peers, heterozygosity ordinary after filters

**RIS_28** (SAMN17207307) · pass with concern · outside the cohort  
recorded ecotype: coastal (inshore); flag: DNA quality concern (excess allele-imbalanced heterozygotes). Check allele fractions at confidently homozygous sites in the full reads against peers (SPEC 3.1) before use

**Sample_494_NEAC** (SAMEA104694560) · pass with notes · outside the cohort  
breeding-programme stock: NEAC origin; DNA quality note: mild excess of allele-imbalanced heterozygotes relative to peers, heterozygosity ordinary after filters

**TVE1105170101** (SAMEA4984633) · pass with concern · outside the cohort  
flag: DNA quality concern (excess allele-imbalanced heterozygotes). Check allele fractions at confidently homozygous sites in the full reads against peers (SPEC 3.1) before use

**TWI1307007_HM_341** (SAMEA7588001) · pass with notes · in the default cohort  
DNA quality note: mild excess of allele-imbalanced heterozygotes relative to peers, heterozygosity ordinary after filters

## Sampling locations

![Collection sites (site or event coordinates where sources give them): Northwest Atlantic fish from Newfoundland, Labrador and the Gulf of Maine (no point for GOM), and Northeast Atlantic fish from Iceland, Lofoten, Averoya, the North Sea, Skagerrak and Oresund; Iceland and Lofoten 2014 fish have places without coordinates.](figures/map.png)

Collection sites (site or event coordinates where sources give them): Northwest Atlantic fish from Newfoundland, Labrador and the Gulf of Maine (no point for GOM), and Northeast Atlantic fish from Iceland, Lofoten, Averoya, the North Sea, Skagerrak and Oresund; Iceland and Lofoten 2014 fish have places without coordinates.

317 of 473 samples have no coordinates and are not shown (Northeast Atlantic 198, unassigned 104, Northwest Atlantic 15). Marker size shows the number of samples at a site.

## Population structure

![Report PCA of QC-passing fish on 18 autosomes without the inversion chromosomes: PC1 separates the Northwest Atlantic (Newfoundland, Gulf of Maine, Labrador) from the east; PC2 is a gradient from Iceland and Lofoten to Skagerrak coastal and fjord cod; PC3 and PC4 pick out breeding-programme families (hollow points are projected close relatives).](figures/pca.png)

Report PCA of QC-passing fish on 18 autosomes without the inversion chromosomes: PC1 separates the Northwest Atlantic (Newfoundland, Gulf of Maine, Labrador) from the east; PC2 is a gradient from Iceland and Lofoten to Skagerrak coastal and fjord cod; PC3 and PC4 pick out breeding-programme families (hollow points are projected close relatives).

346 fitted, 44 projected, 83 not in the PCA. 19,883 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Heterozygosity

![Filtered F against median genotype depth: the 79 Thistilfjordur fish (one sequencing batch) all sit far below the other Icelandic sample and every other group, the excess-heterozygosity pattern behind their QC failure; one Risor juvenile (RIS_27) joins them.](figures/heterozygosity.png)

Filtered F against median genotype depth: the 79 Thistilfjordur fish (one sequencing batch) all sit far below the other Icelandic sample and every other group, the excess-heterozygosity pattern behind their QC failure; one Risor juvenile (RIS_27) joins them.

473 of 473 samples have filtered estimates. Pipeline F is available for 473 of them.

## Kinship

![Filtered KING against IBS0: breeding-programme full-sib families form the high-KING, low-IBS0 cluster; the dense cloud at KING 0.10-0.17 is the Thistilfjordur batch artefact, not kin; no wild fish is left out of the default subset for relatedness.](figures/relatedness.png)

Filtered KING against IBS0: breeding-programme full-sib families form the high-KING, low-IBS0 cluster; the dense cloud at KING 0.10-0.17 is the Thistilfjordur batch artefact, not kin; no wild fish is left out of the default subset for relatedness.

111628 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 104 measured samples are assigned to no population; their pairs are shown separately.

[111628 of 111628 possible pairs (TSV)](kinship.tsv) among 473 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Populations

### Northwest Atlantic

34 samples. The primary split within Atlantic cod: P8 "the primary divergence within Atlantic cod to separate the populations of the Northwest Atlantic from those of the Northeast Atlantic (including Iceland)" [P8:Results]; P5 ADMIXTURE "the first group separating out was the GOM versus the rest of the samples, i.e., a separation between the West and East Atlantic ancestry" [P5:Results]. In the report PCA, PC1 (3.7% of variance) places all Newfoundland (Twillingate 2013), Gulf of Maine (2009) and Labrador (Battle Harbour) fish at +0.15 to +0.18 and every eastern fish at -0.03 to -0.01. Residual structure: these are different western stocks (Gulf of Maine, northern cod, Labrador) that do not separate on PC1-PC4 here; GOM0907020 is in the fit list only as a concern (not fitted). Labrador is represented by two fish only

### Northeast Atlantic

335 samples. The eastern side of the primary split (Iceland, Norway, North Sea, Skagerrak, Oresund; P8 Results, P5 Results as for Northwest Atlantic). Treated as one broad population with internal structure: PC2 (1.0%) is a gradient from Iceland and Lofoten migratory cod (positive) through Lofoten coastal cod and the North Sea to Skagerrak fjord and coastal cod (negative); Tvedestrand holds fjord, North Sea and western-Baltic types (P4 Results) and the Skagerrak juveniles are coastal-ecotype fish (P7). Migratory (NEAC) and coastal (NCC) ecotypes differ mainly at the inversion supergenes, which are outside the primary panel (P5, P8). Analysts may want to split by region or ecotype. The 79 Thistilfjordur fish are members by sampling locality and study (Iceland, P1) but fail QC and were not in the PCA. Breeding-programme fish (bred line) are left unassigned

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
