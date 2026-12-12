> **목적:** Assembly 없이 QC read의 marker gene으로 40개 시료의 원핵 군집 구조와 환경·냄새물질 연관을 정량한다.  
> **현재 상태:** ✅ 완료 (2026-11-22). 2026-11-28에 bowtie2 비-properly-paired fq SingleM을 잠정으로 추가. Geosmin, 2-MIB, PO4-P의 단위·LOQ·0 처리 규칙만 문서에 없다.  
> **핵심 결과:** Bray-Curtis PERMANOVA에서 Month R² = 0.421, Location R² = 0.284. betadisper는 비유의. 보정 후 2-MIB partial rho는 Pseudanabaena ≈ 0.59, JBAXSK01 ≈ 0.56, Microcystis ≈ 0.39.

[← README로 돌아가기](../README.md)

6절부터 16절은 2026-11-08 README 원문이다. 원문에 남은 betadisper 확인과 Month·Location 보정은 아래 **2026-11-22 확정 결과**에서 닫는다. 냄새 유전자 hit는 [04](04_odor_genes.md)에 있다.

# 6. SingleM 분석

## 목적

MAG 기반 community analysis에서는 다음 문제가 존재할 수 있다.

- Low-abundance organism의 assembly 실패
- fragmented contig
- unbinned community
- microdiversity에 따른 MAG 복원 실패

따라서 assembly 없이 QC read에서 marker gene을 직접 검출하는 SingleM을 사용하여 community profile을 별도로 구축하였다.

## Software

```text
SingleM       v0.21.4
Metapackage   S6.5.0
Taxonomy      GTDB r232
Marker        59 SingleM packages
```

## Thread 사용에 대한 정리

Batch script에서는:

```bash
--threads 30
```

을 지정하였다.

실제 SingleM 로그에서 내부 DIAMOND 명령은:

```bash
diamond blastx --threads 30
```

으로 실행된 것이 확인되었다.

따라서 SingleM 분석을 **완전히 single-thread로 실행했다고 보는 것은 정확하지 않다.**

정확한 표현은 다음과 같다.

> SingleM 실행 시 30 threads를 요청하였으며, 내부 DIAMOND search 단계에는 실제로 30 threads가 전달되었다. 다만 SingleM의 모든 내부 단계가 항상 30 CPU core를 사용하는 것은 아니며, 작업 단계에 따라 CPU utilization이 달라질 수 있다.

또한 40개 sample은 동시에 실행하지 않고:

```text
Sample 1
  ↓
Sample 2
  ↓
Sample 3
  ↓
...
Sample 40
```

형태로 **순차 실행**하였다.

즉:

```text
Sample-level parallelization: 사용하지 않음
DIAMOND internal threading: 30 threads
SingleM internal stages: stage-dependent
```

---

## SingleM 실행 결과

```text
Total samples : 40
Success       : 40
Failed        : 0
```

각 시료에서:

```text
<SAMPLE>_singlem.tsv
<SAMPLE>_krona.html
```

생성.

통합:

```text
all_singlem.tsv
```

SampleID 수정 후:

```text
all_singlem_sampleid_fixed.tsv
```

40개 metadata SampleID와 모두 정확히 일치함을 확인하였다.

---

# 7. SingleM Downstream 분석

별도 환경:

```bash
conda activate singlem_downstream
```

분석 대상 taxonomy:

```text
Domain
Phylum
Class
Order
Family
Genus
Species
```

SingleM 결과에는 일부 Eukaryota도 포함되어 있으므로 주요 community ecology 분석에서는:

```text
Bacteria + Archaea
```

를 이용한 prokaryotic profile을 별도로 사용하였다.

---

# 8. Genus matrix

초기 genus-level taxa:

```text
21,568
```

Filtering 기준:

```text
relative abundance >= 0.1%
in at least 4 samples
```

Filtered genus:

```text
270
```

원본 matrix는 보존하고, filtered matrix를 visualization 및 correlation 분석에 사용하였다.

---

# 9. Alpha diversity

Genus-level profile에서:

- Detected genera
- Shannon index
- Simpson index

계산.

결과:

| 지표 | 평균 | 최소 | 최대 |
|---|---:|---:|---:|
| Shannon | 5.012 | 4.165 | 5.819 |
| Simpson | 0.973 | 0.939 | 0.990 |

SingleM marker profile 기반 값이므로 **절대적인 ecosystem species richness로 해석하지 않고 시료 간 상대 비교에 사용한다.**

---

# 10. Beta diversity

Bray-Curtis dissimilarity를 사용하였다.

분석:

- PCoA
- NMDS

NMDS:

```text
Stress = 0.1137
```

---

# 11. PERMANOVA

Model:

```text
Community ~ Location + Month
```

결과:

| 변수 | R² | P |
|---|---:|---:|
| Month | **0.421** | **0.001** |
| Location | **0.284** | **0.001** |
| Residual | 0.295 | |

## 현재 해석

```text
Month > Location
```

즉 현재 SingleM 결과에서는 **계절 변화가 지점 차이보다 microbial community structure를 더 크게 설명한다.**

단, PERMANOVA의 차이가 group dispersion 차이에 의한 것인지 확인하기 위해 betadisper 결과를 함께 검토해야 한다.

*(2026-11-22: betadisper는 Month F = 0.069, p = 0.9988, Location F = 0.889, p = 0.478이다(9,999회). 표는 아래 확정 결과에 있다.)*

---

# 12. RDA / 환경 변수

RDA에서 유의했던 변수:

| 환경 변수 | P |
|---|---:|
| Temperature | 0.001 |
| pH | 0.007 |
| Electrical conductivity | 0.001 |
| SS | 0.001 |
| TN | 0.005 |
| PO4-P | 0.031 |
| Chl-a | 0.002 |
| 2-MIB | 0.026 |

Geosmin:

```text
p = 0.174
```

으로 RDA에서는 유의하지 않았다.

*(2026-11-22: 이 표는 predictor 순서에 민감했다. VIF와 marginal test는 아래 확정 결과에 있다.)*

---

# 13. NMDS envfit

수온이 가장 강한 community association을 나타냈다.

```text
Temperature

R² = 0.769
FDR = 0.002
```

현재 결과는 한강 수계 microbial community turnover에서:

```text
Season
+
Temperature
+
Nutrient gradient
```

가 매우 중요한 요인일 가능성을 보여준다.

---

# 14. Geosmin association

Genus abundance와 Geosmin의 Spearman correlation 후 BH-FDR 보정을 수행하였다.

```text
FDR < 0.05 genera = 6
```

가장 강한 association:

```text
ZC4RG30

rho = -0.661
FDR = 9.37e-4
```

RDA에서 Geosmin 자체가 유의하지 않았고 전체 270 filtered genera 중 유의 taxon도 6개에 불과하였다.

## Working interpretation

Geosmin은 전체 bacterial community가 광범위하게 변화해서 발생한다기보다는:

```text
특정 producer population
        ↓
geoA
        ↓
Geosmin
```

형태일 가능성을 검토 중이다.

이 결과는 correlation 결과이며 **해당 genus가 Geosmin producer라는 직접적인 증거는 아니다.**

---

# 15. 2-MIB association

2-MIB에서는:

```text
FDR < 0.05 genera = 151
```

으로 훨씬 많은 community association이 확인되었다.

주요 후보:

### Microcystis

```text
rho = 0.805
FDR = 9.27 × 10^-9
```

### Pseudanabaena

```text
rho = 0.785
FDR = 3.38 × 10^-8
```

## 중요한 해석상의 주의점

Month가 community variation의:

```text
42.1%
```

를 설명한다.

따라서 현재 관찰되는:

```text
2-MIB ↔ Microcystis
2-MIB ↔ Pseudanabaena
```

association은:

```text
Month
  ├── 2-MIB 변화
  └── Community 변화
```

라는 공통 계절성에 의한 결과일 수도 있다.

따라서 현재 단계에서 해당 taxa를 **2-MIB producer라고 결론 내리지 않는다.**

*(2026-11-22: Month·Location 보정 partial rho는 아래 확정 결과에 있다. 유전자 hit는 [냄새 유전자](04_odor_genes.md)에서 판단한다.)*

---

# 16. 향후 2-MIB 검증 전략

```mermaid
flowchart TD

    A[2-MIB 농도]
    B[Microcystis abundance]
    C[Pseudanabaena abundance]

    A --> D[Month + Location 보정]
    B --> D
    C --> D

    D --> E{Association 유지?}

    E -->|Yes| F[mibA / mibB 탐색]
    E -->|No| G[Seasonal co-occurrence 가능성]

    F --> H[Taxonomic assignment]
    H --> I[Genomic neighborhood]
    I --> J[Read support]
    J --> K[Producer candidate]
```

---

# 2026-11-22 확정 결과

6–16절의 R²는 유지되고, 그때 열어 둔 betadisper, VIF, Month·Location 보정을 수치로 닫는다. 군집 행렬은 genus relative abundance **40 × 21,568**이다. PERMANOVA와 betadisper의 거리는 **Bray-Curtis**, permutation은 **9,999회**, seed는 **1**이다(같은 모형을 999회, seed 20261019로도 돌렸고 F와 R²는 같다). RDA는 **Hellinger** 변환이다. 아래에 적은 p는 permutation 결과이다.

Shannon 평균 5.012, Simpson 평균 0.973, NMDS stress 0.1137은 9–10절 그대로이다. 8절의 270 genus filter(relative abundance ≥ 0.1%가 4개 이상 시료)는 visualization과 14–15절의 보정 전 Spearman에 쓰인 행렬이다. 이번 PERMANOVA와 RDA는 filter 전 21,568속 행렬에서 계산했다.

## PERMANOVA와 betadisper

모형은 two-way marginal model, `Community ~ Month + Location`이다.

| 변수 | R² | F | p |
|---|---:|---:|---:|
| Month | 0.421 | 5.71 | 0.0001 |
| Location | 0.284 | 6.75 | 0.0001 |
| Residual | 0.295 | | |

세 R²의 합은 1.000이다. F는 two-way marginal model 값이다(출처 `downstream_results/05_statistics/permanova_location_month.tsv`; 이전 판의 3.32 / 3.48은 단일요인 모형 값이었다, 2026-11-24 수정). 출처 스크립트는 `singlem_02_community_stats.R`이다. Restricted permutation에서도 결론은 같았다. Month가 Location보다 크다.

betadisper:

| 요인 | F | p |
|---|---:|---:|
| Month | 0.069 | 0.9988 |
| Location | 0.889 | 0.478 |

그룹 간 분산 차이는 지지되지 않았다. PERMANOVA 결과는 군집 조성의 중심이 계절과 지점에 따라 이동한 것이다.

## RDA, VIF, 변수 선택

12절의 유의 변수 표는 predictor 순서에 따라 달라진 목록이다. 같은 12변수 모형(Geosmin, 2-MIB를 설명변수에 포함, adjusted R² = 0.436)에서 SS, TN, PO4-P의 VIF가 10을 넘었고, marginal test가 남긴 변수는 Temperature, Chl-a, 2-MIB뿐이다.

이화학 변수 전체 모형에서 보고된 VIF는 TN 122, NO3-N 83, TP 33이다.

이후 해석에 쓰는 모형은 TN과 TP를 빼고, Geosmin과 2-MIB는 반응변수로 두어 설명변수에서 제외한 것이다. 이 모형의 VIF는 모두 6.7 이하이고 adjusted R² = 0.436, F = 4.02, p = 0.001이다. Marginal test에서 유의한 변수는 Temperature (p = 0.002), Chl-a (p = 0.001), NH3-N (p = 0.025)이다.

이 축소 모형은 냄새물질을 설명변수로 넣지 않도록 짠 것이다. 2-MIB의 군집 연관은 여기서 탈락한 것으로 읽지 않는다. 12변수 모형의 marginal test와 아래 보정 상관을 본다.

Forward selection(`ordiR2step`)에서 선택된 변수는 보고된 순서로 NH3-N, Temperature, Chl-a, NO3-N, pH, TOC이다. TOC는 경계값으로 p = 0.040과 0.049가 함께 보고되었다. 이 모형의 adjusted R² = 0.408, F = 5.48, p = 0.001이다.

## Partial RDA와 variation partitioning

Month를 조건으로 둔 partial RDA의 adjusted R² = 0.285 (p = 0.001)이다.

Variation partitioning (adjusted R²):

| 분획 | adjusted R² |
|---|---:|
| Month만 | 0.139 |
| Month와 환경의 공유 | 0.285 |
| 환경만 | 0.151 |
| 잔차 | 0.424 |

네 분획의 합은 0.999이다. Partial RDA의 adjusted R² 0.285와 공유 분획 0.285는 숫자가 같고 계산은 다르다. 공유 분획이 각 단독 분획보다 커서 계절과 수질은 같이 움직인다. 환경 단독 분획이 0.151이고 partial RDA가 유의하므로, 환경은 그 공유분 밖에서도 군집을 설명한다.

13절 envfit의 최댓값은 Temperature, R² = 0.769, FDR = 0.002이다.

## 2-MIB, 보정 후 속 상관

14–15절은 Month와 Location을 보정하기 전의 Spearman이다. 보정 후 partial rho는 아래와 같다.

| 속 | 보정 전 rho (15절) | 보정 후 partial rho |
|---|---:|---:|
| *Pseudanabaena* | 0.785 | ≈ 0.59 |
| *Microcystis* | 0.805 | ≈ 0.39 |
| JBAXSK01 | 15절 본문에서 따로 제시하지 않음 | ≈ 0.56 |

세 속 모두 보정 뒤에도 2-MIB와 양의 관계이다. 16절의 갈림길에서는 연관이 남아 `mib` 검색으로 넘어갔고, hit는 [냄새 유전자](04_odor_genes.md)에 있다. 속 상관이 producer의 증거는 아니다. 유전자가 확인된 후보는 *Pseudanabaena* 종 클러스터 78_1(대표 `10GJ_single_01_bin_01.3`, 공동조립 멤버 bin_01.2469)이고, MAG 수준 partial rho는 위 속 단위 값과 다른 계산이다([냄새 유전자](04_odor_genes.md)).

## Geosmin

Geosmin은 군집 전체와의 연관이 약하다. 12절 RDA에서 p = 0.174 (약 0.17)이고, 14절에서 FDR < 0.05인 속은 6개이다. 가장 강한 연관은 ZC4RG30 (rho = −0.661)이다. 축소 RDA는 Geosmin을 설명변수에서 빼도록 설계했으므로, 이 판단은 12변수 모형과 14절 상관에 둔다.

## 미해결: 단위, LOQ, 0

Geosmin, 2-MIB, PO4-P의 단위, LOQ, 0을 어떻게 넣었는지는 문서에 없다. 확인된 0의 위치만 적으면 다음과 같다.

- PO4-P가 0인 시료: UA 3개
- 2-MIB가 0인 시료: UA·CP 4–6월, SB 4–5월, 8개

위 통계는 현재 테이블에 들어 있는 값으로 계산된 것이다. 단위와 0 처리가 정리되기 전에는 농도 자체의 크기 비교를 논문 문장으로 고정하지 않는다.

관련 문서: [배경](00_project_background.md), [냄새 유전자](04_odor_genes.md), [rRNA 교차검증](05_rRNA_crossval.md), [MAG 풍부도](03_mag_abundance.md), [진행 기록](../CHANGELOG.md)

# 2026-11-28 bowtie2 비-properly-paired fq SingleM (잠정)

Methods·README에서는 이 입력을 "unmapped"라고만 쓰지 않고 **"bowtie2 비-properly-paired fq"**로 적는다. 정의는 짝지어 정렬되지 않은 쌍(properly paired가 아닌 모든 쌍)이다. 04GJ/08GJ/08CP에서 fq 쌍 수는 전체 쌍 − properly paired 쌍과 일치했다. 구성은 두 리드 모두 미매핑 71.9/73.7/59.0%, 한쪽만 미매핑 10.4/9.8/10.9%, 둘 다 매핑됐으나 비-concordant 17.7/16.5/30.1%이다. **이 조성은 0402_01에 없는 서열의 조성이 아니다.**

분석은 SingleM 0.21.4 (`pipe`, `prokaryotic_fraction`)로 GJ 8시료와 대조 08CP·08UA에서 돌렸다(잠정, 대조 n=2).

| 항목 | 값 |
|---|---|
| 원핵 비율 중앙값 | GJ 8시료 43.6%(범위 10GJ 13.26 – 09GJ 59.06). 10시료 전체 36.3%. 08CP 30.65%, 08UA 27.19% |
| whole-read 대비 속·문 농축(GJ 중앙값, 분류된 항목 안에서 재정규화) | Limnohabitans 1.4배, Limnohabitans_A 1.1배, Patescibacteriota 3.5배. 대조의 Patescibacteriota는 3.4배/3.8배 |

어느 시료든 리드의 절반 이상은 원핵이 아니거나 추정할 수 없다. 군집 조성과 0402_01 매핑률 차이를 인과로 연결하지 않는다. 지점 간 p값은 참고용이다. 재매핑과 매핑률 격차 조사는 [MAG 풍부도](03_mag_abundance.md)에 있다.


