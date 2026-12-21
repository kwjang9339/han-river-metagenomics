> **목적:** 한강 2023 40시료의 sa95 대표 MAG 848개에서 항생제 내성(AMR)과 이동성 유전요소(MGE)를 스크리닝한다.  
> **현재 상태:** ✅ 2026-12-12 MAG 스크리닝 검증. 비닝되지 않은 plasmid 6개의 40시료 CoverM은 2026-12-20에 True Library RPKM으로 반영했다. paired-end 숙주 확인은 2026-12-20–21에 반영했다.  
> **핵심 결과:** 243 hit, 161 MAG. AMR 160 hit(114 MAG, 13.4%). 서열 일치로 검출된 hit 23개(13 MAG)와 HMM-only 137개. 서열 일치 hit가 있는 13 MAG의 CoverM 중앙값은 GJ 0.764%, 다른 지점 0.193–0.364%(Friedman χ² = 24.40, p = 6.6×10⁻⁵, 참고용). coasm AMR contig 119개는 plasmid·virus 0. 비닝되지 않은 plasmid에서 `core` AMR 5와 BIOCIDE 1. paired-end로 co-assembly MAG에 이어진 pair는 4쌍이며, 숙주는 확인되지 않았다.

[← README로 돌아가기](../README.md)

대상은 2023년 북한강 5지점 × 8개월(4–11월) shotgun metagenome 40시료이다. 지점은 GJ(공지천)와 북한강 본류 4지점이다. 본류 4지점은 댐호 3지점(UA·CP·P2) + 상류 전이구간 SB이다. 유전체는 dRep `-sa 0.95` 대표 MAG 848개이다. 종명은 GTDB-Tk r226을 따른다. 종까지 지정되지 않은 MAG는 r226 미등록 종 후보로 적는다. 지점 간 p값은 참고용이다. 인과 주장은 하지 않는다.

# 2026-12-12 AMR·MGE 스크리닝

## 도구와 데이터베이스

| 항목 | 값 |
|---|---|
| AMRFinderPlus | 4.2.7. DB `2026-10-29.1`. `--plus` |
| 검색 대상 | sa95 848 MAG의 예측 단백질 2,263,632개 |
| geNomad | v1.11.0. plasmid·virus 분류 |
| 풍부도 | CoverM relative abundance 원값(%). 분모에 unmapped가 포함된다. [MAG 풍부도](03_mag_abundance.md)의 2026-11-23 정의와 같다 |

지점 비교는 월을 block으로 한 Friedman 검정이다. 지점별 n = 8이다. 다중비교는 Benjamini–Hochberg(BH) FDR을 기준으로 한다. 이 문서의 p는 보정 전 Friedman p이며 탐색적 참고값이다. BH 보정 q는 싣지 않는다.

## 848 MAG 요약

243 hit가 161 MAG에 있다.

| 구분 | hit | MAG |
|---|---|---|
| 합계 | 243 | 161 |
| AMR | 160 | 114 (114/848 = 13.4%) |
| STRESS | 83 | |
| STRESS · METAL | 81 | |
| STRESS · HEAT | 1 | |
| STRESS · BIOCIDE | 1 | |

STRESS 83 hit는 METAL 81, HEAT 1, BIOCIDE 1이다. AMR 114 MAG와 STRESS hit가 있는 MAG를 더해 161로 읽지 않는다. 161은 hit가 하나라도 있는 고유 MAG이다.

## 서열 수준 hit와 HMM

AMR 160 hit 중 서열 일치로 검출된 hit는 23개이고, 13 MAG에 있다. 나머지는 HMM-only이다.

| 방법 | hit |
|---|---|
| `EXACTP` | 5 |
| `BLASTP` | 14 |
| `PARTIALP` | 4 |
| 서열 수준 합계 | 23 |
| `HMM`-only | 137 |

`HMM`-only 137개 중 β-lactamase homolog는 102개이다(102/137 = 74.5%). HMM-only hit는 획득 내성 유전자로 세지 않는다.

## 4층 QC

서열 일치로 검출된 23개 hit를 네 층으로 나누었다. hit 수 10 + 6 + 4 + 3 = 23이다. 층별 MAG 수 8 + 3 + 4 + 2 = 17이고, 고유 MAG는 13개이다. 층별 MAG 수가 고유 MAG보다 크므로, 일부 MAG는 둘 이상 층에 들어간다. 아래 값은 그 층 MAG의 CoverM 상대 풍부도를 시료마다 합한 뒤, 지점별로 8개월 중앙값을 구한 것이다. 층별 중앙값을 합치면 13 MAG 합계가 되지 않는다. 중앙값의 합은 합의 중앙값이 아니다.

| 층 | MAG | hit | GJ 중앙값 | 다른 지점 중앙값 | Friedman χ² | p |
|---|---|---|---|---|---|---|
| `core` 획득 후보 | 8 | 10 | 0.426% | UA 0.152%, P2 0.122%, SB 0.104%, CP 0.098% | 25.70 | 3.6×10⁻⁵ |
| `core` 내재 β-lactamase | 3 | 6 | 0.073% | 0.069–0.149% | 7.90 | 0.095 |
| `core` `PARTIALP` | 4 | 4 | 0.215% | 0.041–0.050% | 18.10 | 0.0012 |
| `plus` | 2 | 3 | 0.088% | 0.018–0.024% | 18.10 | 0.0012 |
| 서열 일치 hit가 있는 13 MAG 합계 | 13 | 23 | 0.764% | 0.193–0.364% | 24.40 | 6.6×10⁻⁵ |

`core` 획득 후보에서 GJ 중앙값은 다른 지점 중앙값의 2.8–4.3배이다(0.426 / 0.152 = 2.8, 0.426 / 0.098 = 4.3). 배수는 중앙값의 비이고, 효과의 원인으로 읽지 않는다.

내재 β-lactamase 6 hit는 *Elizabethkingia ursingii*의 `blaB/GOB/CME`, `blaMMD`, `blaASDC`이다. GJ 0.073%는 다른 지점 범위 0.069–0.149% 안이다.

`PARTIALP` 4 hit는 *Acinetobacter johnsonii*·*A. bouvetii*의 `blaOXA`, `mef(C)`, `aph(3')-Ia`이다. `plus` 3 hit는 *Moraxella_A*의 `icr-Mo`, *Pseudomonas_E*의 `emhB/C`이다. `plus`는 `--plus`로 같이 보고된 유전자이다.

Metal-stress MAG 64개의 같은 중앙값은 GJ 3.99%, 다른 지점 4.34–5.02%이다. GJ가 더 높다는 패턴은 보이지 않는다. 이 비교의 Friedman p는 여기에 고정하지 않는다. 서열 일치 hit가 있는 AMR 13 MAG의 지점 패턴과 metal-stress 64 MAG의 지점 패턴은 따로 둔다.

## 6월과 11월의 상대 풍부도

서열 일치 hit가 있는 AMR MAG의 CoverM 상대 풍부도에서 두 시점이 두드러진다. 위 표의 중앙값은 8개월 중앙값이고, 아래는 그 달의 값이다. 둘을 같은 통계량으로 바꾸어 읽지 않는다. 두 시점의 구성을 원인과 결과로 잇지 않는다.

### 6월 GJ

GJ는 2.50%이다. 이 달의 상대 풍부도에 기여가 큰 것은 다음이다.

| 분류 | 유전자 |
|---|---|
| *Prevotella copri_B* | `cfxA3` |
| *Megamonas funiformis* | `lnu(C)` |
| *Moraxella_A* | `aph(3')-Ia`, `aac(6')-I`, `icr-Mo` |
| *Flavobacterium* | `lnu(H)`, `mef(C)` |
| `coasm_bin_01.69` | `mph(A)-mrx(A)` |

### 11월

11월에는 전지점에서 상대 풍부도가 함께 높았다. GJ 6.73%, UA 4.30%, CP 4.34%이다. *Acinetobacter johnsonii*의 `blaOXA`(`PARTIALP`)가 주를 이룬다. 11월은 저수온기와 겹친다. 수온을 원인으로 두지 않는다.

## MGE

geNomad v1.11.0으로 AMR contig가 plasmid 또는 virus로 분류되는지를 보았다.

### 비닝된 MAG

| 출신 | AMR contig | plasmid | virus |
|---|---|---|---|
| `coasm` | 119 | 0 | 0 |
| `single` | 40 | 3 (후보) | 0 |

`coasm` 119개는 plasmid도 virus도 아니다. `single` 40개 중 plasmid로 분류된 contig는 3개이고, virus는 0개이다. 세 contig는 짧고 `n_hallmarks` = 0이다. Hallmark가 없으므로 plasmid로 확정하지 않고 후보로 둔다.

| 분류 | 유전자 | 길이 | plasmid score | `n_hallmarks` |
|---|---|---|---|---|
| *Pseudomonas_E parakoreensis* | `arr-3` | 2,740 bp | 0.9905 | 0 |
| *A. johnsonii* | `blaOXA` | 5,042 bp | 0.9358 | 0 |
| *Pseudomonas_E parakoreensis* | `mexE` | 6,740 bp | 0.7884 | 0 |

### 비닝되지 않은 co-assembly plasmid

co-assembly geNomad 결과 `genomad_out_01`은 plasmid 5,426개, 단백질 16,700개이다. 848 MAG와의 contig 겹침은 0이다.

이 plasmid에서 서열 일치로 검출된 `core` AMR hit 5개와 `core` BIOCIDE(`HMM`) hit 1개가 확인되었다. 여섯 contig 모두 `n_hallmarks` ≥ 1이고, plasmid score는 0.967–0.996이다.

| contig | 길이 | 구조·hallmark | 유전자 | identity | 구분 |
|---|---|---|---|---|---|
| `k121_58767286` | 4,242 bp | DTR, `MOBP1` | `aadA27` | 98.1% | `core` AMR |
| `k121_32618939` | 6,148 bp | DTR, `MOBV` | `str` | 100% | `core` AMR |
| `k121_52433084` | 5,525 bp | DTR | `qac` | 83.6% (`HMM`) | `core` BIOCIDE |
| `k121_13328450` | 5,436 bp | — | `floR` | 99.8% | `core` AMR |
| `k121_13120391` | 1,291 bp | — | `dfrA14` | 100% | `core` AMR |
| `k121_37530686` | 8,657 bp | — | `mrmA` | 100% | `core` AMR |

DTR은 직접말단반복이다. `MOBP1`과 `MOBV`는 그 contig에서 보고된 geNomad hallmark이다. 구조 칸의 —는 DTR이나 hallmark 이름을 이 표에 고정하지 않는다는 뜻이다. 그 세 contig도 `n_hallmarks` ≥ 1이다. DTR로 적은 contig는 위 세 개뿐이다.

이 6개 contig의 40시료 CoverM은 [plasmid CoverM](07_plasmid6_coverm.md)에 있다. CoverM 기본 RPKM은 쓰지 않고, 시료별 전체 library read 수로 나눈 True Library RPKM과 covered fraction을 적었다. 848 MAG와의 contig 겹침은 0이다.

같은 문서에 paired-end 숙주 확인이 있다. mates 409쌍 가운데 co-assembly MAG에 이어진 pair는 4쌍이다. 숙주는 확인되지 않았다. 시료별 MAG 229개는 contig 이름이 `k141`이라, co-assembly `k121`에 매핑된 mate와 이름으로는 연결되지 않는다. 848 대표 MAG 밖 contig는 848 대표 MAG에 배정되지 않은 contig이며, 분류학적으로 미분류라는 뜻이 아니다.

## 한계

- 지점 간 p는 월-block Friedman의 참고용 값이다. BH FDR은 다중비교의 기준이고, 보정 q는 이 문서에 없다. 인과 주장은 하지 않는다.
- `HMM`-only hit, 특히 β-lactamase homolog 102개는 획득 내성과 구분한다.
- 내재 β-lactamase 층의 GJ 중앙값은 다른 지점 범위 안이다. 서열 일치 hit가 있는 13 MAG 합계의 지점 패턴과 바꾸어 읽지 않는다.
- Metal-stress 64 MAG에서는 GJ가 더 높지 않다.
- 비닝된 plasmid 후보 3개는 `n_hallmarks` = 0이다.
- 비닝되지 않은 plasmid 6개의 시료별 풍부도는 [plasmid CoverM](07_plasmid6_coverm.md)의 True Library RPKM이다.
- 같은 6 contig의 paired-end 연결은 숙주를 확정하지 않는다. co-assembly MAG 연결은 4쌍이다.

관련 문서: [배경](00_project_background.md), [MAG·dRep](02_mag_drep.md), [MAG 풍부도](03_mag_abundance.md)


