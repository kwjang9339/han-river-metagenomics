> **목적:** 2023년 북한강 40시료의 출판용 Main Figure 1–4를 패널별로 읽는다.  
> **현재 상태:** ✅ 2026-12-12. PNG·PDF·SVG 12개 파일을 `figures/2023_hanriver/`에 두었다.  
> **핵심 결과:** sa95 848 MAG(HQ 174, MQ 674). PCoA1 31.0%, PCoA2 27.1%. 2-MIB 생산자 후보는 *Pseudanabaena* `10GJ_single_01_bin_01.3`(partial Spearman ρ = 0.696). Geosmin과 AQU-03의 Spearman ρ = 0.21(참고치). AMR 4층의 월-블록 Friedman 참고치는 acquired p = 3.6×10⁻⁵, intrinsic p = 0.095, PARTIALP p = 0.0012, plus p = 0.0012.

[← README로 돌아가기](../README.md)

범위는 2023년 북한강 5지점 × 4–11월 shotgun metagenome 40시료와 dRep `-sa 0.95` 대표 MAG 848개이다. 지점은 GJ(공지천)와 북한강 본류 4지점이다. 본류 4지점은 댐호 3지점(UA·CP·P2) + 상류 전이구간 SB이다. 영어로는 mainstem sites라고 적는다. 종명은 GTDB-Tk r226을 따른다. 종까지 지정되지 않은 MAG는 r226 미등록 종 후보로 적는다. `mib` 또는 `geoA`를 가진 MAG는 생산자 후보(candidate producer)이다. 발현과 배양으로 생산이 확인된 결과는 이 그림에 없다. 지점 간 p값은 탐색적 참고치이다. 인과 주장은 하지 않는다.

그림의 영어 제목은 파일에 인쇄된 그대로이다. 이 문서가 한국어 해설이다.

## 파일

| Figure | 파일 | 패널 |
|---|---|---|
| 1 | `Fig1_MAG_Community_Overview` | 품질, 문 분포, PCoA, 문 조성 |
| 2 | `Fig2_GJ_vs_Reservoirs_Env` | 수질, r226 미등록 종 후보, log2FC |
| 3 | `Fig3_Odor_2MIB_Geosmin` | 2-MIB, *Pseudanabaena*, Geosmin, AQU-03 |
| 4 | `Fig4_AMR_4Layer_MGE` | AMR 4층, 월별 추이, 피크 구성, plasmid |

각 그림은 PNG, PDF, SVG이다. 아래에는 PNG를 넣고 PDF·SVG를 링크한다.

## 공통으로 읽는 법

지점 색은 네 그림이 같다. GJ 주황, UA 파랑, CP 초록, SB 분홍, P2 노랑이다.

풍부도는 패널마다 분모가 다르다.

| 표기 | 뜻 | 패널 |
|---|---|---|
| closed % | 848 MAG 상대풍부도를 시료 안에서 다시 닫아 100%로 만든 값 | 1d, 2b, 3b, 3c의 x, 3d의 x |
| raw CoverM % | unmapped가 분모에 들어 있는 CoverM 원값. [MAG 풍부도](03_mag_abundance.md), [AMR·MGE](05_amr_mge.md)와 같다 | 4a, 4b, 4c |
| raw table value | 원표에 들어 있는 수질·냄새물질 값 | 2a, 3a, 3c의 y, 3d의 y |

Geosmin, 2-MIB, PO4-P의 단위·LOQ·0 처리 규칙은 문서에 없다. 히트맵의 숫자는 그림에 인쇄된 원표 값이다. 농도 크기를 논문 문장으로 고정하는 일은 [SingleM 군집](01_singlem_community.md)의 미해결 항목 그대로이다.

지점별 n = 8이고 월이 반복된다. 그림의 `(ref.)`와 이 문서의 참고치는 같은 뜻이다. p를 원인 판정으로 바꾸어 읽지 않는다.

# Figure 1. MAG 군집 개요

![Figure 1. sa95 848 MAG의 CheckM 품질, GTDB r226 문 분포, Bray–Curtis PCoA, 8개월 평균 문 조성](../figures/2023_hanriver/Fig1_MAG_Community_Overview.png)

[PDF](../figures/2023_hanriver/Fig1_MAG_Community_Overview.pdf) · [SVG](../figures/2023_hanriver/Fig1_MAG_Community_Overview.svg)

파일 이름은 `Fig1_MAG_Community_Overview`이다. 848개 대표 MAG의 품질과 문 구성, 40시료의 Bray–Curtis 배치, 지점별 문 조성을 한 장에 둔다. 상세 표는 [MAG·dRep](02_mag_drep.md)와 [MAG 풍부도](03_mag_abundance.md)에 있다.

## a. CheckM 품질

제목은 `sa95 Representative MAG Quality (n = 848)`이다. x축은 CheckM completeness(%), y축은 contamination(%)이다.

점은 848개 전부이다. HQ는 174개, MQ는 674개이고 합은 848이다. 파선은 HQ 기준선으로, completeness 90%와 contamination 5%이다. HQ는 이 두 선이 만드는 오른쪽 아래 구역에 있다. MQ는 그 바깥의 나머지이다. 848개는 이미 completeness ≥ 50, contamination ≤ 10을 통과한 대표이다.

## b. GTDB r226 문 분포

제목은 `Taxonomic Distribution (GTDB r226)`이다. 막대는 대표 MAG 수이고, 진한 파랑이 HQ, 옅은 파랑이 MQ이다. 막대 끝의 숫자는 HQ와 MQ를 합친 개수이다. 문 안의 HQ/MQ 분할 숫자는 패널에 인쇄되어 있지 않다.

| 문 | 대표 MAG |
|---|---:|
| Pseudomonadota | 269 |
| Bacteroidota | 221 |
| Actinomycetota | 105 |
| Verrucomicrobiota | 73 |
| Planctomycetota | 63 |
| Cyanobacteriota | 37 |
| Chloroflexota | 14 |
| Myxococcota | 13 |
| Acidobacteriota | 9 |
| Other (11 phyla) | 44 |
| 합계 | 848 |

위에 보인 9개 문과 Other의 11개 문을 더하면 20개 문이다. 44는 그 11개 문의 MAG 수이다.

## c. Bray–Curtis PCoA

제목은 `Community Structure (Bray–Curtis PCoA, n = 40)`이다. 점은 40시료이고, 숫자는 월(4–11)이다. 같은 지점의 여덟 달은 선으로 이어져 있다.

| 축 | 설명 분산 |
|---|---:|
| PCoA1 | 31.0% |
| PCoA2 | 27.1% |

두 축의 합은 58.1%이다.

패널에 인쇄된 PERMANOVA는 MAG 풍부도(CoverM, 848 MAG, Bray–Curtis)의 참고치이다.

| 요인 | R² | F | p |
|---|---:|---:|---:|
| Site | 0.291 | 9.15 | 0.0001 |
| Month | 0.486 | 8.73 | 0.0001 |

R²와 p = 0.0001은 패널에 인쇄되어 있다. F는 같은 검정의 값으로 [README](../README.md)와 [MAG 풍부도](03_mag_abundance.md)에 있다. Month R²가 Site R²보다 크다. 이 R²는 SingleM genus 행렬의 Month 0.421, Location 0.284와 다른 계산이다.

배치만 적으면, GJ의 4–9월은 PCoA1 음수·PCoA2 양수 쪽에 있고 10–11월은 다른 지점 쪽에 가깝게 이동한다. 이 이동을 수질이나 계절의 결과로 잇지 않는다.

## d. 8개월 평균 문 조성

제목은 `8-Month Mean Phylum Composition by Site`이다. y축은 closed 상대풍부도(%)이다. 시료마다 문을 닫아 100%로 만든 뒤, 지점별로 8개월을 평균했다.

아래부터 쌓인 순서는 Pseudomonadota, Bacteroidota, Actinomycetota, Verrucomicrobiota, Cyanobacteriota, Planctomycetota, Chloroflexota, Other이다. 이 Other는 위 일곱 문 밖의 전부이다. 패널 b의 Other(11 phyla, 44 MAG)와 같은 묶음이 아니다. 패널 b의 Myxococcota와 Acidobacteriota는 여기서 Other에 들어간다.

Pseudomonadota 구간은 GJ에서 가장 두껍다. 같은 CoverM 조성에서 보고된 값은 GJ 51.5%, 다른 지점 30.6–36.0%이다(잠정). 나머지 문의 정확한 평균 %는 이 패널에 숫자로 인쇄되어 있지 않다.

# Figure 2. GJ와 네 지점, 수질

![Figure 2. 수질 중앙값 히트맵, HQ r226 미등록 종 후보 66개, 8개월 일관 차등 MAG의 log2FC](../figures/2023_hanriver/Fig2_GJ_vs_Reservoirs_Env.png)

[PDF](../figures/2023_hanriver/Fig2_GJ_vs_Reservoirs_Env.pdf) · [SVG](../figures/2023_hanriver/Fig2_GJ_vs_Reservoirs_Env.svg)

파일 이름은 `Fig2_GJ_vs_Reservoirs_Env`이다. 비교 대상은 지류 공지천(GJ)과 북한강 본류 4지점이다. 본류 4지점은 댐호 3지점(UA·CP·P2) + 상류 전이구간 SB이다. 파일명의 `Reservoirs`는 mainstem 4 sites와 같다.

## a. 수질 8항목

제목은 `Water Quality Medians Across Sites (n = 8 months)`이다. 칸의 숫자는 그 지점 8개월의 중앙값이다. 색은 그 중앙값을 항목(열)마다 Z-score로 바꾼 값이다. 붉은색이 그 열에서 높은 중앙값, 푸른색이 낮은 중앙값이다. 1 미만은 소수 둘째 자리, 50 이상은 정수로 인쇄되어 있다. 0.00은 그 자리수의 표기이다.

| 지점 | TN | TP | NH3-N | NO3-N | PO4-P | EC | TOC | Chl-a |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| GJ | 3.2 | 0.07 | 0.20 | 2.4 | 0.03 | 210 | 2.8 | 14.9 |
| UA | 1.4 | 0.01 | 0.05 | 1.1 | 0.00 | 102 | 2.1 | 12.9 |
| CP | 1.7 | 0.02 | 0.03 | 1.5 | 0.00 | 118 | 1.9 | 10.4 |
| SB | 1.8 | 0.02 | 0.03 | 1.6 | 0.00 | 118 | 1.9 | 7.4 |
| P2 | 2.1 | 0.03 | 0.03 | 1.8 | 0.01 | 199 | 2.5 | 13.6 |

GJ 행은 여덟 열 모두 높은 쪽(붉은색)이다. P2의 EC 199도 높다. SB의 Chl-a 7.4는 다섯 지점 중 가장 낮게 인쇄되어 있다. PO4-P의 단위·LOQ·0 처리는 문서에 없다. 이 히트맵과 아래 MAG 차등을 원인과 결과로 잇지 않는다.

## b. HQ r226 미등록 종 후보

제목은 `HQ GTDB r226 Unassigned Species Candidates (n = 66)`이다. 66은 r226 미등록 종 후보 401개 가운데 HQ 66개이다(MQ 335개는 이 패널에 없다). 새 속 후보 11개와 이 66개를 한 집합으로 세지 않는다. y축은 그 66개 MAG의 closed 상대풍부도를 시료마다 합한 값이다. 점은 8개월이고, 상자는 그 여덟 값이다. 상자 중앙값 숫자는 패널에 인쇄되어 있지 않다.

Kruskal–Wallis p = 0.012는 패널에 `(ref.)`로 인쇄된 탐색적 참고치이다. 지점별 n = 8이고 월이 반복된다. 점의 배치는 SB가 높은 쪽, GJ가 낮은 쪽이다. 이 합계는 401개 전체의 풍부도 비율(GJ 53.3%, 다른 지점 39.9–42.2%, 잠정)과 다른 통계량이다. 53.3%는 이 패널의 y축이 아니다.

## c. 8개월 일관 차등 MAG의 log2FC

제목은 `Consistent Differential MAGs: Top 12 GJ-Enriched (of 28) vs Top 12 Reservoir-Enriched (of 39)`이다. 그림에 인쇄된 `Reservoir`는 북한강 본류 4지점(mainstem sites)이다. 이 28 vs 39는 평균 상대풍부도 ≥ 0.1% 기준이며, eggNOG 문서의 73 vs 52와 기준이 다르다.

대상은 평균 상대풍부도 ≥ 0.1%이고 8개월 모두 같은 방향인 종 수준 대표 MAG이다. GJ 평균이 네 지점 평균보다 높은 MAG가 28개, 반대가 39개이다. 각 방향에서 평균 상대풍부도가 큰 12개만 그렸다. 고른 기준은 평균 풍부도이고, 막대 순서는 log2FC이다.

x축은 log2(GJ 8개월 평균 / 네 지점 평균)이다. 양수(주황)가 GJ 우세, 음수(파랑)가 네 지점 우세이다. y축 이름은 GTDB r226 속 표기이고, 괄호는 bin 식별자 끝부분, 대괄호는 HQ/MQ이다. 같은 속 이름이 여러 번 나오면 bin이 다른 대표 MAG이다. log2FC 숫자 자체는 패널에 인쇄되어 있지 않다.

아래 두 표는 패널의 위쪽에서 아래쪽 순서이다. GJ 우세가 위이고, 네 지점 우세가 아래이다.

GJ 우세 12개. 첫 줄의 log2FC가 가장 크다.

| 그림 표기 | 품질 |
|---|---|
| Limnohabitans (01.92) | MQ |
| Limnohabitans (01.78) | MQ |
| Limnohabitans_A (01.1208) | MQ |
| Limnohabitans_A (01.80) | MQ |
| Malikia (01.30) | MQ |
| Flavobacterium (01.2040) | MQ |
| Limnohabitans_A (01.993) | MQ |
| Limnohabitans_A (01.433) | MQ |
| Limnohabitans_A (01.1857) | MQ |
| Polynucleobacter (01.737) | MQ |
| Hylemonella (01.26) | HQ |
| Limnohabitans_A (01.77) | HQ |

네 지점 우세 12개. 첫 줄이 0에 가깝고, 마지막 줄의 log2FC가 가장 작다.

| 그림 표기 | 품질 |
|---|---|
| Sediminibacterium (01.44) | MQ |
| Limnohabitans (01.14) | MQ |
| MAG-120802 (01.62) | MQ |
| UBA955 (01.74) | HQ |
| Polynucleobacter (01.69) | MQ |
| UBA953 (01.13) | HQ |
| UBA12225 (01.46) | HQ |
| UBA953 (01.92) | MQ |
| BACL27 (01.70) | MQ |
| UBA953 (01.69) | HQ |
| SXXZ01 (01.39) | HQ |
| UBA2093 (01.83) | MQ |

UBA953은 01.69, 01.92, 01.13 세 bin이다. Limnohabitans는 GJ 우세 두 bin과 네 지점 우세 한 bin(01.14)이 함께 있다. 속 이름이 지점 방향을 정하지 않는다.

# Figure 3. 2-MIB와 Geosmin

![Figure 3. 2-MIB와 Pseudanabaena 생산자 후보, Geosmin과 AQU-03 생산자 후보](../figures/2023_hanriver/Fig3_Odor_2MIB_Geosmin.png)

[PDF](../figures/2023_hanriver/Fig3_Odor_2MIB_Geosmin.pdf) · [SVG](../figures/2023_hanriver/Fig3_Odor_2MIB_Geosmin.svg)

파일 이름은 `Fig3_Odor_2MIB_Geosmin`이다. 2-MIB와 Geosmin 축은 raw table value이다. 단위·LOQ·0 처리 규칙은 문서에 없다. 유전자와 상관의 본문은 [냄새 유전자](04_odor_genes.md)에 있다.

## a. 2-MIB 지점 × 월

제목은 `2-MIB Spatiotemporal Profile`이다. 칸의 숫자는 원표 값이다.

| 지점 | 4월 | 5월 | 6월 | 7월 | 8월 | 9월 | 10월 | 11월 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| GJ | 0.001 | 0.001 | 0.001 | 0.003 | 0.009 | 0.003 | 0.191 | 0.006 |
| UA | 0.000 | 0.000 | 0.000 | 0.011 | 0.053 | 0.090 | 0.093 | 0.011 |
| CP | 0.000 | 0.000 | 0.000 | 0.005 | 0.030 | 0.044 | 0.112 | 0.025 |
| SB | 0.000 | 0.000 | 0.001 | 0.003 | 0.025 | 0.024 | 0.079 | 0.019 |
| P2 | 0.002 | 0.001 | 0.002 | 0.003 | 0.015 | 0.014 | 0.028 | 0.011 |

10월이 다섯 지점 모두에서 그 지점의 최댓값이다. 인쇄된 최댓값은 10GJ의 0.191이고, 다음은 10CP의 0.112이다. 0.000으로 인쇄된 칸은 UA·CP의 4–6월과 SB의 4–5월, 여덟 칸이다. 이 여덟 칸은 2-MIB가 0인 시료 8개와 같은 위치이다.

## b. *Pseudanabaena* 생산자 후보

제목은 `Pseudanabaena 10GJ_single_01_bin_01.3 (mib+)`이다. 값은 이 MAG의 closed 상대풍부도(%)이다. MAG는 HQ이고 completeness 96.1%, contamination 1.8%이다. 완전한 `mib` operon을 가진 생산자 후보이다.

| 지점 | 4월 | 5월 | 6월 | 7월 | 8월 | 9월 | 10월 | 11월 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| GJ | 0.02 | 0.01 | 0.01 | 0.02 | 0.02 | 0.02 | 1.35 | 0.02 |
| UA | 0.02 | 0.01 | 0.02 | 0.10 | 0.09 | 0.68 | 1.22 | 0.04 |
| CP | 0.02 | 0.01 | 0.01 | 0.04 | 0.02 | 0.21 | 0.57 | 0.06 |
| SB | 0.01 | 0.01 | 0.01 | 0.04 | 0.02 | 0.18 | 0.17 | 0.04 |
| P2 | 0.02 | 0.02 | 0.04 | 0.02 | 0.03 | 0.15 | 0.08 | 0.04 |

표 전체에서 인쇄된 최댓값은 10월 GJ 1.35%와 10월 UA 1.22%이다. 9월 UA는 0.68%이다. GJ·UA·CP는 10월이 그 지점의 최댓값이다. SB는 9월 0.18%와 10월 0.17%가 비슷하고, P2는 9월 0.15%가 10월 0.08%보다 높다. 4–8월 GJ는 0.01–0.02%이다. 생산자 후보로 두는 근거는 아래 패널의 operon이고, 10월이 같다는 사실 자체는 생산의 확인이 아니다.

## c. *Pseudanabaena*와 2-MIB

제목은 `Candidate 2-MIB Producer vs 2-MIB (n = 40)`이다. x축은 이 MAG의 closed %, y축은 2-MIB 원표 값이다. 점은 40시료이다. 라벨이 붙은 시료는 09UA, 10CP, 10GJ, 10SB, 10UA이다. 10GJ가 두 축 모두에서 가장 높다.

패널에 인쇄된 통계는 Site와 Month를 보정한 partial Spearman ρ = 0.696이다. Contig `k141_1098217`에 `cnbA`–GPPMT–MIBS–`cnbB`가 있고, 아미노산 동일성은 99.5–100%이다. 생산자 후보로 두는 근거는 이 operon이다. 같은 시기에 함께 늘어난 다른 남세균 MAG도 비슷한 partial ρ를 보이므로, 상관만으로 이 MAG를 생산자로 정하지 않는다. 발현과 배양은 확인되지 않았다. 보정 전 Spearman과 민감도 분석은 [냄새 유전자](04_odor_genes.md)의 2026-11-24 절에 있다.

## d. AQU-03과 Geosmin

제목은 `Candidate geoA+ AQU-03 vs Geosmin (n = 40)`이다. x축은 Chloroflexota AQU-03 MAG `coasm_bin_01.1949`의 closed %이다. 이 MAG는 HQ이고 completeness 91.4%, contamination 1.8%이며, GTDB r226 분류는 `s__AQU-03 sp018969115`이다. `geoA`–`cnb`를 가진 생산자 후보이다. 848 MAG에서 남세균 `geoA`는 검출되지 않았다. y축은 Geosmin 원표 값이다.

Spearman ρ = 0.21은 패널에 `(ref.)`로 인쇄된 참고치이다. 라벨이 붙은 시료는 04GJ, 05GJ, 10GJ, 10UA, 11CP이다. 그림 주석은 4–5월 GJ Geosmin 피크와 10–11월 북한강 본류 4지점 AQU-03 피크가 어긋난다고 적는다. 04GJ와 05GJ는 그 4–5월 Geosmin 쪽이다. 10UA와 11CP는 AQU-03이 높은 쪽이다. 10GJ는 Geosmin이 높은 쪽으로 따로 라벨되어 있다. 두 피크가 한 시료에서 같이 높은 배치는 이 패널에 없다. 생산은 미확인이다.

# Figure 4. AMR 4층과 MGE

![Figure 4. AMR 4층 지점 비교, 13 MAG 월별 추이, 6월·11월 구성, plasmid 점수](../figures/2023_hanriver/Fig4_AMR_4Layer_MGE.png)

[PDF](../figures/2023_hanriver/Fig4_AMR_4Layer_MGE.pdf) · [SVG](../figures/2023_hanriver/Fig4_AMR_4Layer_MGE.svg)

파일 이름은 `Fig4_AMR_4Layer_MGE`이다. 검색은 AMRFinderPlus 4.2.7(DB `2026-10-29.1`, `--plus`)이고, plasmid 분류는 geNomad v1.11.0이다. 풍부도는 raw CoverM %이다. hit 목록과 층 정의는 [AMR·MGE](05_amr_mge.md)에 있다.

서열 일치로 검출된 hit는 23개(`EXACTP` 5, `BLASTP` 14, `PARTIALP` 4)이고 13 MAG에 있다. 층별 MAG 수 8 + 3 + 4 + 2 = 17이고 고유 MAG는 13개이므로, 한 MAG가 둘 이상 층에 들어갈 수 있다. 층 중앙값을 더해 13 MAG 합계로 만들지 않는다.

## a. 4층 지점별 중앙값과 IQR

제목은 `4-Layer QC-Stratified AMR Abundance by Site`이다. 막대는 그 층 MAG의 raw CoverM을 시료마다 합한 뒤, 지점별로 8개월 중앙값을 구한 것이다. 오차 막대는 IQR이고 n = 8개월이다. 중앙값 숫자와 χ²는 패널에 인쇄되어 있지 않고, p만 인쇄되어 있다. 아래 중앙값과 χ²는 [AMR·MGE](05_amr_mge.md)의 같은 4층이다.

| 층 (그림 이름) | MAG | hit | GJ 중앙값 | 다른 지점 중앙값 | Friedman χ² | p |
|---|---:|---:|---:|---|---:|---:|
| Core acquired (8 MAGs) | 8 | 10 | 0.426% | UA 0.152%, P2 0.122%, SB 0.104%, CP 0.098% | 25.70 | 3.6×10⁻⁵ |
| Core intrinsic (3 MAGs) | 3 | 6 | 0.073% | 0.069–0.149% | 7.90 | 0.095 (n.s.) |
| Core PARTIALP (4 MAGs) | 4 | 4 | 0.215% | 0.041–0.050% | 18.10 | 0.0012 |
| Plus efflux/colistin (2 MAGs) | 2 | 3 | 0.088% | 0.018–0.024% | 18.10 | 0.0012 |

p는 월을 block으로 한 Friedman 검정의 탐색적 참고치이다. BH 보정 q는 문서에 없다. `core PARTIALP`와 `plus`의 χ²와 p가 같다. 검정은 층마다 따로이다.

`core` acquired에서 GJ 0.426%는 다른 지점 중앙값의 2.8–4.3배이다. 배수는 중앙값의 비이다. intrinsic 6 hit는 *Elizabethkingia ursingii*의 `blaB/GOB/CME`, `blaMMD`, `blaASDC`이고, GJ 0.073%는 다른 지점 범위 안에 있다. 그림은 이 층을 n.s.로 표시한다. `PARTIALP` 4 hit는 *Acinetobacter johnsonii*·*A. bouvetii*의 `blaOXA`, `mef(C)`, `aph(3')-Ia`이다. `plus` 3 hit는 *Moraxella_A*의 `icr-Mo`, *Pseudomonas_E*의 `emhB/C`이다.

## b. 서열 일치 hit가 있는 13 MAG의 월별 추이

제목은 `Dual Temporal Peaks in 13 Sequence-Level AMR MAGs`이다. 선은 13 MAG의 raw CoverM 합이다. 8개월 중앙값은 GJ 0.764%, 다른 지점 0.193–0.364%이다(Friedman χ² = 24.40, p = 6.6×10⁻⁵, 참고치). 이 중앙값과 아래의 한 달 값은 다른 통계량이다.

패널이 숫자를 붙인 달은 둘이다.

| 시점 | 값 | 패널이 같이 적은 분류 |
|---|---|---|
| 6월 GJ | 2.50% | *Prevotella*, *Megamonas*, *Moraxella_A*, `mph(A)-mrx(A)` |
| 11월 GJ | 6.73% | *Acinetobacter johnsonii* |
| 11월 UA | 4.30% | 같은 11월 증가 |
| 11월 CP | 4.34% | 같은 11월 증가 |

SB와 P2도 11월에 올라간다. 주석이 퍼센트를 붙인 지점은 GJ, UA, CP이다. 11월 주석은 이 증가를 저수온기와 겹쳐 적는다. 수온을 원인으로 두지 않는다. 6월의 구성과 11월의 구성을 한 현상의 앞뒤로 읽지 않는다.

## c. 6월 GJ와 11월 피크의 구성

제목은 `Taxonomic Drivers of June GJ vs November Peaks`이다. 막대는 `06GJ`, `11GJ`, `11UA`, `11CP`에서 13 MAG 합을 묶음으로 나눈 것이다. 묶음은 그림 범례 순으로 *A. johnsonii* (`blaOXA`), *A. bouvetii* / *A. soli*, *Prevotella* / *Megamonas*, *Moraxella_A* (`aac`/`aph`/`icr`), *Flavobacterium* / DAOTEJ01, 나머지 5 MAG이다. 묶음별 %는 패널에 인쇄되어 있지 않다.

6월 GJ 막대는 *Prevotella* / *Megamonas*, *Moraxella_A*, *Flavobacterium* / DAOTEJ01이 대부분이다. [AMR·MGE](05_amr_mge.md)가 이 달 GJ 2.50%에 기여가 크다고 적은 유전자는 *Prevotella copri_B*의 `cfxA3`, *Megamonas funiformis*의 `lnu(C)`, *Moraxella_A*의 `aph(3')-Ia`·`aac(6')-I`·`icr-Mo`, *Flavobacterium*의 `lnu(H)`·`mef(C)`, `coasm_bin_01.69`의 `mph(A)-mrx(A)`이다. 패널 b 주석의 `mph(A)-mrx(A)`는 이 `coasm_bin_01.69` hit이다.

11월 세 막대는 *A. johnsonii*의 `blaOXA`(`PARTIALP`)가 대부분이다. *A. bouvetii* / *A. soli*가 그 다음으로 보이고, 나머지 묶음은 얇다.

## d. 비닝 MAG 후보와 비닝되지 않은 plasmid

제목은 `Binned MAGs vs Unbinned Co-assembly Plasmids`이다. x축은 geNomad plasmid score이다. 막대 옆 숫자는 score와 길이이다. 위 여섯 개가 비닝되지 않은 co-assembly plasmid이고, 아래 세 개가 비닝된 MAG contig이다.

비닝된 후보는 3건이고 `n_hallmarks` = 0이다. Score가 높아도 hallmark가 없으면 plasmid로 확정하지 않고 후보로 둔다. `arr-3`의 0.991은 `mrmA`의 0.967보다 숫자가 크지만, 그림에서는 hallmark 0 그룹에 있다.

비닝되지 않은 plasmid는 6건이다. `n_hallmarks` ≥ 1이고, 그림에 인쇄된 score는 0.967–0.996이다. `core` AMR 5건은 `aadA27`, `str`, `floR`, `dfrA14`, `mrmA`이다. `core` BIOCIDE 1건은 `qac`이다. `qac`는 AMR hit가 아니다.

| 구분 | contig | 유전자 | identity | 길이 | 그림에 인쇄된 score | hallmark |
|---|---|---|---|---|---|---|
| core AMR | `k121_58767286` | `aadA27` | 98.1% | 4,242 bp | 0.996 (4.2 kb) | DTR, `MOBP1` |
| core BIOCIDE | `k121_52433084` | `qac` | 83.6% (`HMM`) | 5,525 bp | 0.995 (5.5 kb) | DTR |
| core AMR | `k121_32618939` | `str` | 100% | 6,148 bp | 0.994 (6.1 kb) | DTR, `MOBV` |
| core AMR | `k121_13328450` | `floR` | 99.8% | 5,436 bp | 0.987 (5.4 kb) | ≥1 (이름은 패널에 없음) |
| core AMR | `k121_13120391` | `dfrA14` | 100% | 1,291 bp | 0.982 (1.3 kb) | ≥1 (이름은 패널에 없음) |
| core AMR | `k121_37530686` | `mrmA` | 100% | 8,657 bp | 0.967 (8.7 kb) | ≥1 (이름은 패널에 없음) |
| 비닝 후보 | MAG 11UA.72 | `arr-3` | | 2,740 bp | 0.991 (2.7 kb) | 0 |
| 비닝 후보 | MAG 11CP.129 | `blaOXA` | | 5,042 bp | 0.936 (5.0 kb) | 0 |
| 비닝 후보 | MAG 11UA.72 | `mexE` (`HMM`) | | 6,740 bp | 0.788 (6.7 kb) | 0 |

비닝 후보 세 줄의 길이와 분류는 [AMR·MGE](05_amr_mge.md)의 표와 같다. 11UA.72 두 contig는 *Pseudomonas_E parakoreensis*이고, 11CP.129는 *A. johnsonii*이다. 05에 적힌 score는 0.9905, 0.9358, 0.7884이고, 그림은 이를 0.991, 0.936, 0.788로 인쇄한다.

`coasm` AMR contig 119개는 plasmid도 virus도 0이다. 위 비닝 후보 3건은 `single` 출신이다. 비닝되지 않은 6건의 40시료 풍부도는 [plasmid CoverM](07_plasmid6_coverm.md)에 True Library RPKM과 breadth로 있다. 패널 d는 score·길이·hallmark 비교이다.

## 그림 사이의 한계

- 지점 간 p는 탐색적 참고치이다. 지점별 n = 8이고 월이 반복된다. 인과 주장은 하지 않는다.
- Figure 1d, 2b의 closed %와 Figure 4의 raw CoverM %를 한 분모로 비교하지 않는다.
- Figure 2b의 HQ 66개 합계와, r226 미등록 종 후보 401개의 풍부도 비율을 같은 숫자로 읽지 않는다.
- Figure 2a와 Figure 3의 원표 값은 단위·LOQ·0 처리가 문서에 없는 항목을 포함한다.
- 생산자 후보는 유전자를 가진 MAG이다. ρ는 그 확인을 대신하지 않는다.
- AMR 층 중앙값의 합은 13 MAG 합의 중앙값이 아니다. 6월 2.50%와 11월 6.73%는 8개월 중앙값 0.764%와 다른 통계량이다.
- 비닝 plasmid 후보 3건은 `n_hallmarks` = 0이다.

관련 문서: [배경](00_project_background.md), [SingleM 군집](01_singlem_community.md), [MAG·dRep](02_mag_drep.md), [MAG 풍부도](03_mag_abundance.md), [냄새 유전자](04_odor_genes.md), [AMR·MGE](05_amr_mge.md)


