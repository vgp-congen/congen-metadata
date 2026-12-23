<!-- congen:begin body -->
# *Columba livia* · Rock pigeon

**Reference assembly**  [GCA_036013475.2](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_036013475.2/) · **bColLiv1.pat.W.v2** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**227 samples** · **12.0×** median depth (7.4–49.8×) · **53,747,450** sites · **3** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!WARNING]
> Only 3 samples are in the default cohort.

## Sampling and population structure

[![PCA](overview.png)](overview.png)

No default samples have coordinates. **3** have only a place name. The PCA uses **217 fitted samples** and 54,262 SNPs. The detailed report includes 1 additional projection. The PCA fit and default cohort differ. [PCA membership (TSV)](sample_qc/pca/pca_cohort.tsv)

The three free-living feral pigeons (blue) sit between the racing homers (right on PC1) and the fancy breeds; every other bird is a domestic breed (orange). The three wild birds are the whole default subset.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Unassigned | Mongolia | 1 | 0 | 0 |
| domestic and feral rock pigeon | South Korea, USA, unknown | 226 | 3 | 0 |
| **Total** | | **227** | **3** | **0** |

[How populations were assigned](sample_qc/README.md#populations)

**Samples without coordinates**

| Sample | Recorded origin | Location notes |
|---|---|---|
| [BGI_PI-BB](https://www.ncbi.nlm.nih.gov/biosample/SAMN01057572/) | USA: Virginia, Lake Anna | — |
| [BGI_PI-BC](https://www.ncbi.nlm.nih.gov/biosample/SAMN01057539/) | USA: Utah, Salt Lake City | — |
| [Cl](https://www.ncbi.nlm.nih.gov/biosample/SAMN28200689/) | South Korea | Two accounts: P13 Table 1 gives "Goyang, Gyungki-do, Korea" for this sample; P14 says the study's feral pigeons were captured where they "had infiltrated the habitat of hill pigeons" (hill pigeons sampled at Gurye-gun and Goheung-gun, Jeollanam-do). Only the shared country is kept. |

## Sample quality and selection

**220 of 227** pass sample QC. **3** enter the default cohort. The strict DNA filter retains the same samples.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

<details>
<summary>Other exclusions (222)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [11186X10_ARM_UPS12-059_Y_M](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [11186X11_BAC_UPS12-092_R_M](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [11186X12_F2HOM_MDS349_ALM_M](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [11263X1_DAT_F](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [11298X2_UZT_GN68_muff](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [11573X1_ICE_UPS13-01](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [11573X2_MOD_UPS14-26](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [11573X3_RAH_UPS14-41](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [11573X4_ARC_UPS14-51](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [11573X5_CHO_UPS14-55](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [11573X6_RAH_CT14-12](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [11573X7_BIR_CT15-05](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [11573X8_ODC_CT15-09](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [12097X1_POM_UPS12-10_B_M](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [12097X2_ENT_UPS15-20_ALM_F](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [12097X3_ENT_UPS15-61_ALM_F](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [12097X4_ENT_FB2831_B_F](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [12097X5_PYG_UPS15-88_B_M](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [12097X6_PYG_MDS496_C_F](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [12319X1_EST_UPS15-07_DUN_M](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [12319X2_BST_UPS15-08_GRZ_M](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [12319X3_BST_UPS15-15_GRZ_F](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [12319X4_OGO_UPS15-19_STRWB_M](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [12319X5_RAF_UPS15-28_C_M](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [12319X6_HEL_UPS14-57_M](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [12319X7_ORF_MDS484_M](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [12319X8_OGO_MDS0619_F](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [14064X1_COF](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [14064X2_AFO](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [14064X3_LFT](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [14064X5_HEL](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [14064X6_CNT](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [14064X7_BUT](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [14064X8_ITO](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [14619X1_RAH](sample_qc/decisions.md#dec6) | domestic and feral rock pigeon | sample type |
| [14619X2_RAH](sample_qc/decisions.md#dec6) | domestic and feral rock pigeon | sample type |
| [14619X3_RAH](sample_qc/decisions.md#dec6) | domestic and feral rock pigeon | sample type |
| [14619X4_RAH](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [14619X5_RAH](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [14619X6_RAH](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [15321X1_AFO](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [15321X2_BST](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [15321X3_BUT](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [15321X4_EGS](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [15321X5_ELT](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [15321X6_EST](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [15321X7_HEL](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [15321X8_ITO](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [15321X9_UZT](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [15778X10_RUS](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [15778X11_AMH](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [15778X12_HAM](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [15778X13_BOK](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [15778X14_KOT](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [15778X15_BUP](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [15778X16_MIF](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [15778X17_NAK](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [15778X18_TUT](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [15778X19_AUT](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [15778X1_DAH](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [15778X20_NOC](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [15778X21_TAG](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [15778X2_TEM](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [15778X3_SCM](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [15778X4_FAS](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [15778X5_HGH](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [15778X6_CSF](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [15778X7_SAI](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [15778X8_FRT](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [15778X9_NUN](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [16238X10_SCA](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [16238X11_MAC](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [16238X12_RHR](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [16238X1_CAN](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [16238X2_GRA](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [16238X3_VMT](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [16238X4_BLT](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [16238X5_DAM](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [16238X6_DRA](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [16238X7_ENC](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [16238X8_ENM](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [18282X1_RAH_MDS_004_M](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [18808X10_ELP_UPS18-09](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [18808X11_IRH_UPS18-11](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [18808X12_ODC_UPS15-17](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [18808X13_BIR_UPS12-084](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [18808X1_AFT_UPS16-094](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [18808X2_SHA_UPS19-01](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [18808X3_PAR_GN122](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [18808X4_ORR_UPS15-71](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [18808X5_BIR_UPS14-014](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [18808X6_TUT_MDS1219](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [18808X7_KOT_8B62290](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [18808X8_WOE_MDS1137](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [18808X9_VSC_UPS17-14](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [BGI_PI-1](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | QC failure |
| [BGI_PI-2](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | QC failure |
| [BGI_PI-3](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [BGI_PI-4](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | QC failure |
| [BGI_PI-5](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | QC failure |
| [BGI_PI-6](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | QC failure |
| [BGI_PI-AB](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [BGI_PI-AD](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [BGI_PI-AF](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [BGI_PI-AG](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [BGI_PI-AH](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [BGI_PI-AI](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [BGI_PI-AJ](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [BGI_PI-AK](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [BGI_PI-AM](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [BGI_PI-AN](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [BGI_PI-AO](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [BGI_PI-AQ](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [BGI_PI-AS](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [BGI_PI-AU](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [BGI_PI-AV](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [BGI_PI-AX](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [BGI_PI-AY](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [BGI_PI-AZ](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [BGI_PI-BA](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [BGI_PI-BD](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [BGI_PI-BE](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [BGI_PI-BF](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [BGI_PI-BG](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [BGI_PI-BH](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [BGI_PI-BI](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [BGI_PI-BJ](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [BGI_PI-DI](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [BGI_fan](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [BGI_idfan](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI0678](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI0696](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI0703](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI0710](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI0720](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI0735](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI0753](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI0759](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI0760](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI0777](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI0781](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI0813](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI0819](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI0824](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI0829](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI0835](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI0836](sample_qc/decisions.md#dec4) | domestic and feral rock pigeon | QC failure |
| [COLI0999](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1003](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1016](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1031](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1046](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1052](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1054](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1056](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1061](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1246](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1250](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1253](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1254](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1259](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1273](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1294](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1299](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1321](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1322](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1331](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1332](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1353](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1356](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1357](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1362](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1376](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1378](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1382](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1477](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1488](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1501](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1504](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1511](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1512](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1518](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1520](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1522](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1535](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1539](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1554](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1568](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1569](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1582](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1599](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1603](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1604](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1606](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1610](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1632](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1795](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1808](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1816](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1835](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1848](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1850](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1855](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1859](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1866](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1872](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI1873](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI2023](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI2027](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI2032](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [COLI2033](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [GENOME_RP_1](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [GENOME_RP_3](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [GENOME_RP_4](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [GENOME_RP_5](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [GENOME_RP_6](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [GENOME_RP_7](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [s46_KIZ-HOP16](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | DNA quality |
| [s51_KIZ-SHT1](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [s52_KIZ-SHT2](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | sample type |
| [s54_KIZ-SHT4](sample_qc/README.md#choosing-samples) | domestic and feral rock pigeon | DNA quality |
| [BGI_C-rup](sample_qc/decisions.md#dec2) | Unassigned | QC failure |

</details>

**Excluded by design** · [SAMN43039852](sample_qc/README.md#choosing-samples) · Parent of the reference individual · [SAMN43039853](sample_qc/README.md#choosing-samples) · Parent of the reference individual. The default cohort always omits the reference individual and its identified parents. See [individual results (TSV)](sample_metadata.tsv).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 227 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **3 default samples**. The `sample_id` column matches the VCF.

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
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036013475.2/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036013475.2/vcfs/filtered.vcf.gz.tbi) | 74.6 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036013475.2/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036013475.2/vcfs/raw.vcf.gz.tbi) | 50.2 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036013475.2/callable_sites/callable_sites.bed) | 5.3 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036013475.2/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036013475.2/qc/plink_input.vcf.gz.csi) | 119.8 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>Extract the default cohort across the whole genome with bcftools</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally. This reads the entire **74.6 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 3

set -o pipefail
base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036013475.2
bcftools view -S default.txt -Ou "$base/vcfs/filtered.vcf.gz" | bcftools +fill-tags -Oz -o columba-livia.default.vcf.gz -- -t AC,AN,AF,NS,F_MISSING
bcftools index columba-livia.default.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **2,067.6 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_036013475.2
sample=SAMN01057539
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036013475.2/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036013475.2/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036013475.2/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

<details>
<summary><strong>Studies and source matches for 12 BioProjects</strong></summary>

- **81 samples** · [PRJNA682513](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA682513)
  - Si S, Xu X, Zhuang Y, Gao X, Zhang H, Zou Z, Luo SJ (2021). The genetics and evolution of eye color in domestic pigeons (Columba livia). PLoS Genetics 17(8):e1009770 [doi:10.1371/journal.pgen.1009770](https://doi.org/10.1371/journal.pgen.1009770) · [evidence](sample_qc/papers.md#prjna682513)
- **54 samples** · [PRJNA680754](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA680754)
  - Boer EF, Van Hollebeke HF, Maclary ET, Holt C, Yandell M, Shapiro MD (2021). A ROR2 coding variant is associated with craniofacial variation in domestic pigeons. Current Biology 31(22):5069-5076.e5 [doi:10.1016/j.cub.2021.08.068](https://doi.org/10.1016/j.cub.2021.08.068) · [evidence](sample_qc/papers.md#prjna680754)
- **38 samples** · [PRJNA167554](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA167554)
  - Shapiro MD, Kronenberg Z, Li C, Domyan ET, Pan H, Campbell M, Tan H, Huff CD, Hu H, Vickrey AI, Nielsen SC, Stringham SA, et al. (2013). Genomic diversity and evolution of the head crest in the rock pigeon. Science 339(6123):1063-1067 [doi:10.1126/science.1230422](https://doi.org/10.1126/science.1230422) · [evidence](sample_qc/papers.md#prjna167554)
- **18 samples** · [PRJNA513877](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA513877)
  - Bruders R, Van Hollebeke H, Osborne EJ, Kronenberg Z, Maclary E, Yandell M, Shapiro MD (2020). A copy number variant is associated with a spectrum of pigmentation patterns in the rock pigeon (Columba livia). PLoS Genetics 16(5):e1008274 [doi:10.1371/journal.pgen.1008274](https://doi.org/10.1371/journal.pgen.1008274) · [evidence](sample_qc/papers.md#prjna513877)
- **13 samples** · [PRJNA986561](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA986561)
  - Maclary ET, Wauer R, Phillips B, Brown A, Boer EF, Samani AM, Shapiro MD (2023). An allelic series at the EDNRB2 locus controls diverse piebalding patterns in the domestic pigeon. PLoS Genetics 19(10):e1010880 [doi:10.1371/journal.pgen.1010880](https://doi.org/10.1371/journal.pgen.1010880) · [evidence](sample_qc/papers.md#prjna986561)
- **9 samples** · [PRJNA428271](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA428271)
  - Vickrey AI, Bruders R, Kronenberg Z, Mackey E, Bohlender RJ, Maclary ET, Maynez R, Osborne EJ, Johnson KP, Huff CD, Yandell M, Shapiro MD (2018). Introgression of regulatory alleles and a missense coding mutation drive plumage pattern diversity in the rock pigeon. eLife 7:e34803 [doi:10.7554/eLife.34803](https://doi.org/10.7554/eLife.34803) · [evidence](sample_qc/papers.md#prjna428271)
- **6 samples** · [PRJNA427400](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA427400)
  - Gazda MA, Andrade P, Afonso S, Dilyte J, Archer JP, Lopes RJ, Faria R, Carneiro M (2018). Signatures of selection on standing genetic variation underlie athletic and navigational performance in racing pigeons. Molecular Biology and Evolution 35(5):1176-1189 [doi:10.1093/molbev/msy030](https://doi.org/10.1093/molbev/msy030) · [evidence](sample_qc/papers.md#prjna427400)
- **4 samples** · [PRJNA532675](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA532675)
  - Shao Y, Tian HY, Zhang JJ, Kharrati-Koopaee H, Guo X, Zhuang XL, Li ML, Nanaie HA, Dehghani Tafti E, Shojaei B, Reza Namavar M, Sotoudeh N, Oluwakemi Ayoola A, Li JL, Liang B, Esmailizadeh A, Wang S, Wu DD (2020). Genomic and phenotypic analyses reveal mechanisms underlying homing ability in pigeon. Molecular Biology and Evolution 37(1):134-148 [doi:10.1093/molbev/msz208](https://doi.org/10.1093/molbev/msz208) · [evidence](sample_qc/papers.md#prjna532675)
- **1 sample** · [PRJNA1003477](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1003477)
  - Maclary ET, Holt C, Concepcion GT, Sovic I, Vickrey AI, Yandell M, Kronenberg Z, Shapiro MD (2024). Assembly and annotation of 2 high-quality columbid reference genomes from sequencing of a Columba livia x Columba guinea F1 hybrid. G3: Genes, Genomes, Genetics 14(2):jkad280 [doi:10.1093/g3journal/jkad280](https://doi.org/10.1093/g3journal/jkad280) · [evidence](sample_qc/papers.md#prjna1003477)
- **1 sample** · [PRJNA1145944](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1145944)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna1145944)
- **1 sample** · [PRJNA1145953](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1145953)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna1145953)
- **1 sample** · [PRJNA837397](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA837397)
  - Kim JA, Choi BS, Kim NS, Kang SG, Park JY, Yeo YG, Bae JH, Lee JH, Um T, Choi IY, An J (2022). Whole-genome sequencing revealed different demographic histories among the Korean endemic hill pigeon (Columba rupestris), rock pigeon (Columba livia var. domestica) and oriental turtle dove (Streptopelia orientalis). Genes & Genomics 44(10):1231-1242 [doi:10.1007/s13258-022-01288-z](https://doi.org/10.1007/s13258-022-01288-z) · [evidence](sample_qc/papers.md#prjna837397)

</details>

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 8932](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=8932) |
| Reference | bColLiv1.pat.W.v2 · `GCA_036013475.2` · paired RefSeq `GCF_036013475.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 229 sheet rows · 227 samples · 870 contigs |
| Depth | Median and range across all 227 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
