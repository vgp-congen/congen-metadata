<!-- congen:begin body -->
# *Anser cygnoides* · Swan goose

**Reference assembly**  [GCA_040182565.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_040182565.1/) · **Taihu_goose_T2T_genome** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**302 samples** · **7** in the default cohort · **27.5×** median cohort depth (8.8–29.1×)

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!WARNING]
> Only 7 samples are in the default cohort.

## Sampling and population structure

[![PCA](overview.png)](overview.png)

No default samples have coordinates. **7** have no reported location. The PCA uses **213 fitted samples** and 17,449 SNPs. The detailed report includes 8 additional projections. The PCA fit and default cohort differ. [PCA membership (TSV)](sample_qc/pca/pca_cohort.tsv)

Domestic breeds spread along a north-south axis (PC1) and breed clusters (PC2); the ten undomesticated swan geese (highlighted) separate on PC4. Landes geese are excluded as another species; the two greylag hybrids are projected.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Chinese domestic geese | Unknown | 211 | 0 | 0 |
| Swan goose (undomesticated) | Unknown | 10 | 7 | 0 |
| Unassigned | Unknown | 81 | 0 | 0 |
| **Total** | | **302** | **7** | **0** |

[How populations were assigned](sample_qc/README.md#populations)

<details>
<summary>Samples without coordinates (7)</summary>

| Sample | Recorded origin | Location notes |
|---|---|---|
| [G_SW_1](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533436/) | Unknown | No sampling place recorded. |
| [G_SW_2](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533437/) | Unknown | No sampling place recorded. |
| [G_SW_3](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533438/) | Unknown | No sampling place recorded. |
| [G_SW_4](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533439/) | Unknown | No sampling place recorded. |
| [G_SW_5](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533440/) | Unknown | No sampling place recorded. |
| [SG2](https://www.ncbi.nlm.nih.gov/biosample/SAMN21928434/) | Unknown | Paper gives the origin only as "China". No sampling place recorded. |
| [SG4](https://www.ncbi.nlm.nih.gov/biosample/SAMN21928436/) | Unknown | Paper gives the origin only as "China". No sampling place recorded. |

</details>

## Sample quality and selection

**222 of 302** pass sample QC. **7** enter the default cohort. The strict DNA filter retains the same samples.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Reviewed** by Tim on 2026-12-23. [Review history](sample_qc/README.md#evidence-and-history)

<details>
<summary>Other exclusions (295)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [ASM202101V1](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [BGI_Goose](sample_qc/decisions.md#dec13) | Chinese domestic geese | DNA quality |
| [CB02](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [CB03](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [CB04](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [CB05](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [CB06](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [CL2](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [DA1](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [DZ1](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [DZ2](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [DZ3](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [FC01](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [FC02](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [FC03](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [FC04](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [FC05](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [FC06](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [FC07](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [FC09](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [FC1](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [FC2](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [FC3](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [FC31](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [FC35](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [FC36](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [FC38](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [FC39](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [FC40](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [FC42](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [FC43](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [FC46](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [FC48](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [FC49](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [FC8](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [GE2](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [GF06](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [GF09](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [GF13](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [GF15](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [GF18](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [GF19](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [GF20](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [GF21](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [GF27](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [GF38](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [GF39](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [GF40](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [GF41](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [GF46](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [GF47](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [GF48](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [GF49](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [G_GE_1](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [G_GE_2](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [G_GE_3](sample_qc/decisions.md#dec18) | Chinese domestic geese | QC failure |
| [G_GE_4](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [G_GE_5](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [G_HY_1](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [G_HY_2](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [G_HY_3](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [G_HY_4](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [G_HY_5](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [G_HY_6](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [G_WX_1](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [G_WX_2](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [G_WX_3](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [G_WZ_1](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [G_WZ_2](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [G_WZ_3](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [G_WZ_4](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [G_WZ_5](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [G_WZ_6](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [G_ZD_1](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [G_ZD_2](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [G_ZD_3](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [G_ZD_4](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [G_ZD_5](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [G_ZD_6](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [G_ZE_1](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [G_ZE_2](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [G_ZE_3](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [G_ZE_4](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [G_ZE_5](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [G_ZE_6](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY01](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY02](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY03](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY04](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY05](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY06](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY07](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY08](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY09](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY10](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY11](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY12](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY13](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY14](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY15](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY16](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY17](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY18](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY19](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY20](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY21](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY22](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY23](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY24](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY25](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY26](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY27](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY28](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY29](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY30](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY_B1](sample_qc/decisions.md#dec10) | Chinese domestic geese | sample type |
| [HY_B2](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY_B3](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY_B4](sample_qc/decisions.md#dec10) | Chinese domestic geese | sample type |
| [HY_B5](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY_B6](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY_B7](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY_B8](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY_Y1](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY_Y2](sample_qc/decisions.md#dec10) | Chinese domestic geese | sample type |
| [HY_Y3](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY_Y4](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY_Y5](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY_Y6](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY_Y7](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HY_Y8](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HZ1](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HZ10](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HZ2](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HZ3](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HZ4](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HZ5](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HZ6](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HZ7](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HZ8](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [HZ9](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [LH04](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [LH05](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [LH09](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [LH1](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [LH2](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [LH3](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [LX05](sample_qc/decisions.md#dec11) | Chinese domestic geese | sample type |
| [LX09](sample_qc/decisions.md#dec11) | Chinese domestic geese | sample type |
| [LX1](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [LX13](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [LX14](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [LX16](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [LX17](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [LX2](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [LX21](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [LX22](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [LX28](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [LX29](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [LX3](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [LX36](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [LX37](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [LX45](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [LX46](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [LX47](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [LX48](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [LX49](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [LX50](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [MG1](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [MG2](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [MG2](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [MG3](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [MG3](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [MG4](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [MG5](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [MG6](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [MG7](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [MG8](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [MG9](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [ST01](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [ST01](sample_qc/decisions.md#dec10) | Chinese domestic geese | sample type |
| [ST02](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [ST03](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [ST04](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [ST05](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [ST06](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [ST1](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [ST2](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [ST3](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [ST4](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [ST5](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [ST6](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [ST7](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [TH1](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [TH2](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [TH3](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [WZ1](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [YK1](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [YK2](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [YK3](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [ZJ05](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [ZJ07](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [ZJ08](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [ZJ09](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [ZJ10](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [ZJ12](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [ZJ13](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [ZJ14](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [ZJ15](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [ZJ16](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [lion-head goose](sample_qc/README.md#choosing-samples) | Chinese domestic geese | sample type |
| [Anser cygnoides](sample_qc/decisions.md#dec6) | Swan goose (undomesticated) | sample type |
| [SG1](sample_qc/README.md#choosing-samples) | Swan goose (undomesticated) | relatedness |
| [SG3](sample_qc/README.md#choosing-samples) | Swan goose (undomesticated) | relatedness |
| [95-108taihugoose](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [A_13_6](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [A_13_8](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [A_17_3](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [A_17_5](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [A_17_7](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [A_20_1](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [A_20_2](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [A_20_4](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [A_9_4](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [A_9_5](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [A_9_6](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [CB01](sample_qc/decisions.md#dec17) | Unassigned | sample type |
| [Goose assembly](sample_qc/decisions.md#dec17) | Unassigned | sample type |
| [HLTG_B0181](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [HLTG_B0244](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [HLTG_B0362](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [HLTG_B2913](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [HLTG_B3150](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [HLTG_B3206](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [HLTG_B3260](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [HLTG_B3269](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [HLTG_B3484](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [HLTG_B4639](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [HLTG_B4739](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [HLTG_B5000](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [HLTG_B5008](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [HLTG_B5014](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [HLTG_B5015](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [HLTG_B5016](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [HLTG_B5039](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [HLTG_B5042](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [HLTG_B5051](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [HLTG_B5074](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [HLTG_B5092new](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [HLTG_B5110new](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [HY1](sample_qc/decisions.md#dec10) | Unassigned | QC failure |
| [HY2](sample_qc/decisions.md#dec10) | Unassigned | QC failure |
| [HY3](sample_qc/decisions.md#dec10) | Unassigned | QC failure |
| [LD-H-LVR-1](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [LD-H-LVR-10](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [LD-H-LVR-2](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [LD-H-LVR-4](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [LD-H-LVR-5](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [LD-H-LVR-6-LD-H-TG-13](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [LD-H-LVR-8-LD-H-TG-14](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [LD-H-LVR-9](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [LD01](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [LD02](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [LD03](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [LD04](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [LD05](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [LD06](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [LX06](sample_qc/decisions.md#dec11) | Unassigned | QC failure |
| [LX10](sample_qc/decisions.md#dec11) | Unassigned | QC failure |
| [Male biological replicate 1](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Male biological replicate 2](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Male biological replicate 3](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [ST1](sample_qc/decisions.md#dec10) | Unassigned | QC failure |
| [WB1](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [WB2](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [WB3](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [WB4](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [WB5](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [WW1](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [WW2](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [WW3](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [WW4](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [WW5](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [chongqing](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [chongqing](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [chongqing](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [chongqing](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [chongqing](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [chongqing](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [chongqing](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [chongqing](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [chongqing](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [chongqing](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [chongqing](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [chongqing](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |

</details>

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

**Additional findings**

- [What does the default cohort represent?](sample_qc/notes.md#what-does-the-default-cohort-represent)
- [Chromosome 36 behaves as sex-linked sequence](sample_qc/notes.md#chromosome-36-behaves-as-sex-linked-sequence)
- [Greylag goose ancestry in domestic breeds](sample_qc/notes.md#greylag-goose-ancestry-in-domestic-breeds)
- [DNA quality in domestic geese](sample_qc/notes.md#dna-quality-in-domestic-geese)

## Getting the data

The VCFs contain **all 302 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **7 default samples**. The `sample_id` column matches the VCF.

> [!WARNING]
> **Recalculate allele frequencies after changing samples or masking genotypes.** The original `INFO/AF` and other site statistics can still describe the full release. Run [bcftools +fill-tags](https://samtools.github.io/bcftools/howtos/plugin.fill-tags.html) on the final genotypes before filtering by frequency or missingness.
>
> For an existing subset, run
> ```bash
> bcftools +fill-tags subset.vcf.gz -Oz -o subset.updated.vcf.gz -- -t AC,AN,AF,NS,F_MISSING
> bcftools index subset.updated.vcf.gz
> ```
>
> This updates allele counts, allele number, allele frequencies, called sample count and missing fraction. Other annotations such as `INFO/DP`, genotype likelihoods and site quality are unchanged. Check their meaning before reuse.

| File | Size | Contents |
|---|---:|---|
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040182565.1/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040182565.1/vcfs/filtered.vcf.gz.tbi) | 249.4 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040182565.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040182565.1/vcfs/raw.vcf.gz.tbi) | 152.7 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040182565.1/callable_sites/callable_sites.bed) | 1.9 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040182565.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040182565.1/qc/plink_input.vcf.gz.csi) | 133.4 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>Extract the default cohort across the whole genome with bcftools</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally. This reads the entire **249.4 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 7

set -o pipefail
base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040182565.1
bcftools view -S default.txt -Ou "$base/vcfs/filtered.vcf.gz" | bcftools +fill-tags -Oz -o anser-cygnoides.default.vcf.gz -- -t AC,AN,AF,NS,F_MISSING
bcftools index anser-cygnoides.default.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **2,590.9 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_040182565.1
sample=SAMN21928434
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040182565.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040182565.1/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040182565.1/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

<details>
<summary><strong>Studies and source matches for 21 BioProjects</strong></summary>

- **60 samples** · [PRJNA678815](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA678815)
  - Ouyang J, Zheng S, Huang M, et al. (2022) Chromosome-level genome and population genomics reveal evolutionary characteristics and conservation status of Chinese indigenous geese. Communications Biology 5:1191 [doi:10.1038/s42003-022-04125-x](https://doi.org/10.1038/s42003-022-04125-x) · [evidence](sample_qc/papers.md#prjna678815)
- **53 samples** · [PRJNA989585](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA989585)
  - Wen J, Yu J, Zhang L, et al. (2023) Genomic analysis reveals candidate genes underlying sex-linked eyelid coloboma, feather color traits, and climatic adaptation in Huoyan geese. Animals 13(23):3608 [doi:10.3390/ani13233608](https://doi.org/10.3390/ani13233608) · [evidence](sample_qc/papers.md#prjna989585)
- **37 samples** · [PRJNA813978](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA813978)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna813978)
- **26 samples** · [PRJNA722049](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA722049)
  - Yang Y, Wang H, Li G, Liu Y, Wang C, Qiu S, Wang X, Yao J, Zhu L, He D (2022) Using comparative genomics to detect mutations regulating plumage variations in graylag (A. anser) and swan geese (A. cygnoides). Gene 834:146612 [doi:10.1016/j.gene.2022.146612](https://doi.org/10.1016/j.gene.2022.146612) · [evidence](sample_qc/papers.md#prjna722049)
- **23 samples** · [PRJNA835242](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA835242)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna835242)
- **22 samples** · [PRJNA575503](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA575503)
  - Yang Y, Wang H, Li G, et al. (2020) Exploring the genetic basis of fatty liver development in geese. Scientific Reports 10:14279 [doi:10.1038/s41598-020-71210-8](https://doi.org/10.1038/s41598-020-71210-8) · [evidence](sample_qc/papers.md#prjna575503)
- **18 samples** · [PRJNA662026](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA662026)
  - Wen J, Li H, Wang H, et al. (2023) Origins, timing and introgression of domestic geese revealed by whole genome data. Journal of Animal Science and Biotechnology 14:26 [doi:10.1186/s40104-022-00826-9](https://doi.org/10.1186/s40104-022-00826-9) · [evidence](sample_qc/papers.md#prjna662026)
- **18 samples** · [PRJNA671609](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA671609)
  - Deng Y, Hu S, Luo C, et al. (2021) Integrative analysis of histomorphology, transcriptome and whole genome resequencing identified DIO2 gene as a crucial gene for the protuberant knob located on forehead in geese. BMC Genomics 22:487 [doi:10.1186/s12864-021-07822-9](https://doi.org/10.1186/s12864-021-07822-9) · [evidence](sample_qc/papers.md#prjna671609)
- **12 samples** · [PRJNA835238](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA835238)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna835238)
- **10 samples** · [PRJNA1103430](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1103430)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna1103430)
- **10 samples** · [PRJNA1152750](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1152750)
  - Yang Y, Wang H, Liu Y, et al. (2024) A novel codominant plumage color pattern of white breast patches in WugangTong geese was controlled by EDNRB2. Poultry Science 103:104324 [doi:10.1016/j.psj.2024.104324](https://doi.org/10.1016/j.psj.2024.104324) · [evidence](sample_qc/papers.md#prjna1152750)
- **8 samples** · [PRJNA575114](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA575114)
  - Yang Y, Wang H, Li G, et al. (2020) Exploring the genetic basis of fatty liver development in geese. Scientific Reports 10:14279 [doi:10.1038/s41598-020-71210-8](https://doi.org/10.1038/s41598-020-71210-8) · [evidence](sample_qc/papers.md#prjna575114)
- **4 samples** · [PRJNA767757](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA767757)
  - Wen J, Li H, Wang H, et al. (2023) Origins, timing and introgression of domestic geese revealed by whole genome data. Journal of Animal Science and Biotechnology 14:26 [doi:10.1186/s40104-022-00826-9](https://doi.org/10.1186/s40104-022-00826-9) · [evidence](sample_qc/papers.md#prjna767757)
- **4 samples** · [PRJNA817006](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA817006)
  - Wen J, Li H, Wang H, et al. (2023) Origins, timing and introgression of domestic geese revealed by whole genome data. Journal of Animal Science and Biotechnology 14:26 [doi:10.1186/s40104-022-00826-9](https://doi.org/10.1186/s40104-022-00826-9) · [evidence](sample_qc/papers.md#prjna817006)
- **3 samples** · [PRJNA868424](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA868424)
  - Huang M, Sun J, Wang J, et al. (2025) Goose multi-omics database: a comprehensive multi-omics database for goose genomics. Poultry Science 104(3):104842 [doi:10.1016/j.psj.2025.104842](https://doi.org/10.1016/j.psj.2025.104842) · [evidence](sample_qc/papers.md#prjna868424)
- **1 sample** · [PRJNA183603](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA183603)
  - Lu L, Chen Y, Wang Z, et al. (2015) The goose genome sequence leads to insights into the evolution of waterfowl and susceptibility to fatty liver. Genome Biology 16:89 [doi:10.1186/s13059-015-0652-y](https://doi.org/10.1186/s13059-015-0652-y) · [evidence](sample_qc/papers.md#prjna183603)
- **1 sample** · [PRJNA313495](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA313495)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna313495)
- **1 sample** · [PRJNA554206](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA554206)
  - Gao G, Zhao X, Li Q, et al. (2016) Genome and metagenome analyses reveal adaptive evolution of the host and interaction with the gut microbiota in the goose. Scientific Reports 6:32961 [doi:10.1038/srep32961](https://doi.org/10.1038/srep32961) · [evidence](sample_qc/papers.md#prjna554206)
- **1 sample** · [PRJNA589208](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA589208)
  - Li Y, Gao G, Lin Y, et al. (2020) Pacific Biosciences assembly with Hi-C mapping generates an improved, chromosome-level goose genome. GigaScience 9(10):giaa114 [doi:10.1093/gigascience/giaa114](https://doi.org/10.1093/gigascience/giaa114) · [evidence](sample_qc/papers.md#prjna589208)
- **1 sample** · [PRJNA656093](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA656093)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna656093)
- **1 sample** · [PRJNA736831](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA736831)
  - Zhao Q, Lin Z, Chen J, et al. (2023) Chromosome-level genome assembly of goose provides insight into the adaptation and growth of local goose breeds. GigaScience 12:giad003 [doi:10.1093/gigascience/giad003](https://doi.org/10.1093/gigascience/giad003) · [evidence](sample_qc/papers.md#prjna736831)

</details>

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 8845](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=8845) |
| Reference | Taihu_goose_T2T_genome · `GCA_040182565.1` · paired RefSeq `GCF_040182565.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 331 sheet rows · 302 samples · 74 contigs |
| Depth | Median and range of mean mapped read depth across 7 samples in the default cohort |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
