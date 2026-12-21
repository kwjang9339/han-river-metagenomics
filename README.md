# 한강(북한강) 수계 Freshwater Metagenomics Report

| 항목 | 내용 |
|---|---|
| **최종 업데이트** | 2026-12-21 ([변경 이력](CHANGELOG.md)) |
| **분석 대상** | 2023년 북한강 수계 5지점 × 8개월(4–11월), 총 **40 shotgun metagenome** |
| **조사 지점** | GJ(공지천)와 북한강 본류 4지점. 본류 4지점은 댐호 3지점(UA·CP·P2) + 상류 전이구간 SB |
| **대표 MAG 카탈로그** | 종 수준(`dRep -sa 0.95`) **848 MAG** (HQ 174, MQ 674) / 균주 수준(`-sa 0.99`) **1,075 MAG** |
| **출판용 Figure** | Main Figure 1–4 (`PNG`, `PDF`, `SVG`) — [`figures/2023_hanriver/`](figures/2023_hanriver/) · [패널 해설](docs/06_figures.md) |
| **참고** | 지점당 월별 시료 1개씩 4–11월(*n* = 8개월, 독립 반복 시료 없음)이므로 지점 비교의 *p*값은 경향 확인용으로 참고하며, 상관관계만으로 원인을 단정하지 않음 |

---

## 1. 분석 진행 현황

상태: ✅ 완료 · 🔄 진행 중 · ⏳ 예정

| 분석 영역 | 상태 | 요약 | 상세 문서 |
|---|---|---|---|
| **Assembly · Binning QC** | ✅ 완료 | single-sample assembly N50 중앙값 609 bp, co-assembly(`0402_01`) 792 bp. bowtie2 매핑 중앙값 80.0%(GJ 69.1%). GJ 매핑률이 낮은 원인은 미해결이라, 한계로 적어 두고 조사는 종료했다 | [02 MAG·dRep](docs/02_mag_drep.md) |
| **SingleM 군집 분석** | ✅ 완료 | two-way marginal PERMANOVA에서 Month *R*² = 0.421, Location *R*² = 0.284. `betadisper`에서 그룹 간 분산 차이는 없고, 실제 군집 조성 변화로 해석된다 | [01 SingleM](docs/01_singlem_community.md) |
| **MAG · dRep · GTDB-Tk** | ✅ 완료 | `sa95` 848 MAG(HQ 174). `r226` 분류: 기지 종 436, **r226 미등록 종 후보** 401, 새 속 후보 11 | [02 MAG·dRep](docs/02_mag_drep.md) |
| **MAG 풍부도 (CoverM)** | ✅ 완료 | 848 MAG × 40시료. 매핑률 44.2–70.1%(평균 55.5%). GJ 중앙값 59.4%, 다른 지점 53.0–56.3% | [03 CoverM](docs/03_mag_abundance.md) |
| **이취미 (2-MIB · Geosmin)** | ✅ 핵심 완료 | 2-MIB: *Pseudanabaena* `10GJ_single_01_bin_01.3`의 완전 operon(생산자 후보). Geosmin: 남세균 `geoA` 0건. AQU-03의 `geoA`–`cnb`는 생산 미확인 | [04 Odor Genes](docs/04_odor_genes.md) |
| **AMR · MGE 스크리닝** | ✅ 완료 | AMR 160 hit(114 MAG, 13.4%). `high-confidence AMR MAG` 13개의 중앙값은 GJ 0.764%, 다른 지점 0.193–0.364%. unbinned plasmid 6개의 40시료 True Library RPKM을 반영했다. 848 MAG와 겹침 0. paired-end로 co-assembly MAG에 이어진 pair는 4쌍이며, 숙주는 확인되지 않았다 | [05 AMR·MGE](docs/05_amr_mge.md) · [07 plasmid CoverM](docs/07_plasmid6_coverm.md) |
| **MAG 기능 프로필 (eggNOG)** | ✅ 완료 | 848 MAG eggNOG-mapper. `nifH` 74 MAG 중 67은 `bchL`/`bchX` 오주석, 완전 질소고정 5 MAG. 문 층화 뒤 KO 차이 1,252 → 75 | [08 eggNOG](docs/08_eggnog_848.md) |
| **rRNA 교차검증** | 🔄 Metaxa2 SSU 완료 / ⏳ 교차검증 예정 | 2023년 40시료 Metaxa2 SSU 분류는 끝났다. 분류된 SSU read는 시료당 18,230–49,883이다. PacBio 16S · SingleM · MAG와의 교차검증은 예정이다 | [05 rRNA](docs/05_rRNA_crossval.md) |
| **Phage (Virome)** | ⏳ 예정 | AMR contig의 plasmid·virus 분류는 끝났고([05](docs/05_amr_mge.md)), 전체 Virome 분석은 예정이다 | [00 Background](docs/00_project_background.md) |
| **황 · 질소 대사** | 🔄 MAG 확인 기록 / ⏳ read 예정 | 848 MAG의 eggNOG 마커는 정리했다. DIAMOND v2, Cys116, `sqr` 추가 참조, SOX·`dmdA`·`mddA`·`mtoX` 풍부도는 이미 끝난 확인으로 기록했다. 황은 최우선 과제가 아니다. 암모니아 산화·메탄생성·황산염 환원 마커는 848 대표 MAG 안에서 검출되지 않았다. read 수준 대사 경로는 예정이다 | [08 eggNOG](docs/08_eggnog_848.md) · [09 황 확인](docs/09_sulfur_checks.md) |

---

## 2. 분석 파이프라인

> 기본 분석과 이취미 유전자를 찾는 흐름이다. AMR·MGE는 [05 AMR·MGE](docs/05_amr_mge.md)에 따로 정리했다. Phage와 황·질소 대사는 예정이다.

```mermaid
flowchart TD
    reads["QC reads (40 samples)"]
    reads --> singlem["SingleM community profiling"]
    reads --> assembly["Co-assembly + Per-sample assembly"]
    assembly --> binning["Binning"]
    binning --> checkm["CheckM QC"]
    checkm --> drep["dRep 95% / 99%"]
    drep --> coverm["CoverM abundance (848 × 40)"]
    assembly --> proteins["Predicted proteins"]
    proteins --> diamond["DIAMOND (mib / geoA)"]
    diamond --> binmap["Bin mapping"]
    pacbio["PacBio 16S"] --> crossval["16S cross-validation"]
    metaxa["Metaxa2"] --> crossval
    singlem --> crossval
    coverm --> crossval
```

---

## 3. 주요 결과

### 3.1 미생물 군집 구조와 환경 요인

계절(월)이 지점보다 군집 구조를 더 크게 설명한다. Month를 통제한 뒤에도 환경 변수는 군집을 설명한다.

| 분석 | 자료 | 수치 | 해석 |
|---|---|---|---|
| **SingleM PERMANOVA** | Genus (40 × 21,568), Bray-Curtis, two-way marginal, 순열 9,999회 | Month *R*² = **0.421** (*F* = 5.71, *p* = 0.0001)<br>Location *R*² = **0.284** (*F* = 6.75, *p* = 0.0001) | 계절 효과가 지점 효과보다 크다. 999회 순열에서도 *F*와 *R*²는 같다 |
| **`betadisper` (그룹 간 분산 차이 확인)** | 순열 9,999회 | Month *p* = **0.9988** / Location *p* = **0.478** | 그룹 간 분산 차이는 없어, 실제 군집 조성 변화로 해석된다 |
| **MAG PERMANOVA · Mantel** | CoverM 848 MAG, 순열 9,999회 | Month *R*² = **0.486** (*F* = 8.73), Location *R*² = **0.291** (*F* = 9.15)<br>SingleM–MAG Mantel *ρ* = **0.945** (*p* = 0.0001) | read 기반(SingleM)과 MAG 기반 군집 구조가 잘 맞는다 |
| **Partial RDA · variation partitioning** | 환경 변수와 Month | Month를 통제한 partial RDA adj. *R*² = **0.285** (*p* = 0.001)<br>variation partitioning: Month만 0.139 · 공유 0.285 · 환경만 0.151 · 잔차 0.424 | 수온 `envfit` *R*² = **0.769** |

---

### 3.2 MAG 카탈로그, 분류, 매핑률

| 구분 | 항목 | 수치 |
|---|---|---|
| **QC · dereplication** | `CheckM` comp ≥ 50%, cont ≤ 10% | 1,605 MAG (HQ 314) → `dRep 4.0.3` (`-pa 0.90`, `skani`) |
| **종 수준 (`-sa 0.95`)** | 848 MAG | HQ **174**, MQ **674**. co-assembly **619**, single-sample assembly **229**<br>completeness 중앙값 **80.2%**, contamination **3.45%** |
| **균주 수준 (`-sa 0.99`)** | 1,075 MAG | HQ **182**, MQ **893** |
| **GTDB-Tk 2.4.1, r226** | 모두 Bacteria. 기존 분류와 충돌 0건 | 기지 종 **436**, **r226 미등록 종 후보** **401** (HQ 66 / MQ 335)<br>새 속 후보 **11** (HQ 2 / MQ 9, 모두 co-assembly). 마커 중복 경고 **22** |
| **GJ vs 다른 지점 (잠정)** | CoverM 조성 | Pseudomonadota: GJ **51.5%**, 다른 지점 **30.6–36.0%**<br>r226 미등록 종 후보 비율: GJ **53.3%**, 다른 지점 **39.9–42.2%** |
| **매핑률** | co-assembly(`0402_01`)와 `sa95` MAG | co-assembly 매핑률은 GJ 중앙값 **69.1%**, 전체 **80.0%**(범위 48.3–88.5%)이다. GJ 매핑률이 낮은 원인은 아직 모른다. 조사는 끝냈다.<br>`sa95` MAG 매핑률은 GJ 중앙값 **59.4%**(평균 59.00%)로 다른 지점 **53.0–56.3%**보다 낮지 않다. MAG 풍부도 비교에서 GJ가 불리하게 정량되었다는 근거는 없다 |

---

### 3.3 이취미 유전자 (2-MIB · Geosmin)

| 구분 | MAG · 유전자 | 유전체 · 서열 유사도 | 농도와의 관계와 한계 |
|---|---|---|---|
| **2-MIB** | *Pseudanabaena* 클러스터 `78_1`<br>대표: `10GJ_single_01_bin_01.3` (HQ, 96.1% / 1.8%)<br>같은 클러스터: `coasm_bin_01.2469` (MQ, 83.2% / 4.5%) | 한 contig에 완전한 `mib` operon(`cnbA`–GPPMT–MIBS–`cnbB`)<br>MIBS는 *Pseudanabaena* sp. dqh15와 **99.5%** identity<br>조립된 contig에서는 다른 계통의 MIBS가 나오지 않았다 | MAG–2-MIB Spearman *ρ* = **0.84–0.867**(점추정 0.867), Site+Month 보정 partial *ρ* = **0.696**(*p* = 0.0001), OLS *β* = **0.95**<br>MIBS 유전자 풍부도 partial *ρ* = **0.649**<br>생산자 후보이며, 발현·배양은 확인하지 않았다. *Cyanobium* `coasm_bin_01.452`도 *ρ* = 0.658로 같이 증가했다. 10월을 빼면 *ρ* = 0.639(*n* = 35), 2-MIB가 0인 시료를 빼면 *ρ* = 0.433(*n* = 27). 영양염·수온·SS로는 10월 급증이 설명되지 않는다. Chl-a와는 연관이 있다(partial *ρ* = 0.505, BH *p* = 0.015). 풍부도가 낮아 조립되지 않은 생산자는 배제할 수 없다 |
| **Geosmin** | 남세균 `geoA`: **0건** (*Dolichospermum* 포함)<br>Chloroflexota AQU-03 `coasm_bin_01.1949` (HQ, 91.4% / 1.8%, `s__AQU-03 sp018969115`) | `GCA_018969115.1` 대비 ANI **99.69%**<br>`geoA`–`cnb` island (contig 2개로 나뉨, 합계 815 aa)<br>아미노산 일치: `geoA` 99.6%(718 aa), C-말단 100%(136 aa), `cnb` 99.4%(462 aa). Paired-end link가 bin 배정을 지지한다 | Geosmin 농도와의 *ρ* = **0.21** → **생산 미확인**<br>별도 자료(GeoA amplicon) 조성: *Phormidium* 58.1%, *Tychonema* 28.9% (MAG 탐색과 별개) |

> 2-MIB 농도가 0인 시료 8개와 MIBS 유전자 read가 0인 시료 14개는 따로 집계했다.

---

### 3.4 항생제 내성(AMR)과 이동성 유전인자(MGE)

`sa95` 848 MAG의 예측 단백질 **2,263,632개**를 `AMRFinderPlus 4.2.7`(DB `2026-10-29.1`, `--plus`)로 검색했다. Contig 분류는 `geNomad v1.11.0`이다.

전체 **243 hit (161 MAG)**이다. AMR **160 hit (114 MAG, 13.4%)**, STRESS **83 hit** (METAL 81, HEAT 1, BIOCIDE 1).

`high-confidence sequence hit`는 **23 hit**이다(13 MAG: `EXACTP` 5, `BLASTP` 14, `PARTIALP` 4). `HMM`-only는 **137 hit**이고, 그중 β-lactamase homolog가 102개(74.5%)이다.

#### 4층 QC 상대풍부도

아래는 해당 층 MAG의 CoverM 상대풍부도를 시료마다 합한 뒤, 지점별로 8개월 중앙값을 구한 값이다.

| 층 | MAG / hit | GJ 중앙값 | 다른 지점 중앙값 범위 | Friedman (월 block) | 비고 |
|---|---|---|---|---|---|
| **high-confidence 전체** | **13 MAG** / 23 hit | **0.764%** | 0.193–0.364% | χ² = 24.40, *p* = 6.6×10⁻⁵ | 층별 MAG 합(17) ≠ 고유 MAG(13) |
| **Layer 1: `core` 획득 후보** | 8 MAG / 10 hit | **0.426%** | 0.098–0.152% (UA 0.152, P2 0.122, SB 0.104, CP 0.098) | χ² = 25.70, *p* = 3.6×10⁻⁵ | 다른 지점보다 **2.8–4.3배** |
| **Layer 2: 내재 β-lactamase** | 3 MAG / 6 hit | **0.073%** | 0.069–0.149% | χ² = 7.90, *p* = 0.095 | *Elizabethkingia ursingii* `blaB/GOB/CME`, `blaMMD`, `blaASDC` |
| **Layer 3: `core PARTIALP`** | 4 MAG / 4 hit | **0.215%** | 0.041–0.050% | χ² = 18.10, *p* = 0.0012 | *Acinetobacter johnsonii* · *A. bouvetii* `blaOXA`, `mef(C)`, `aph(3')-Ia` |
| **Layer 4: `plus`** | 2 MAG / 3 hit | **0.088%** | 0.018–0.024% | χ² = 18.10, *p* = 0.0012 | *Moraxella_A* `icr-Mo`, *Pseudomonas_E* `emhB/C` |
| **대조: Metal-stress** | 64 MAG | **3.99%** | 4.34–5.02% | — | GJ가 더 높은 패턴은 없다 |

#### 6월·11월과 plasmid

- **6월 GJ 상승 (2.50%):** *Prevotella copri_B*(`cfxA3`), *Megamonas funiformis*(`lnu(C)`), *Moraxella_A*(`aph(3')-Ia`, `aac(6')-I`, `icr-Mo`), *Flavobacterium*(`lnu(H)`, `mef(C)`), `coasm_bin_01.69`(`mph(A)-mrx(A)`)가 주를 이룬다.
- **11월 전지점 상승 (GJ 6.73%, UA 4.30%, CP 4.34%):** *A. johnsonii* `blaOXA`(`PARTIALP`)가 주를 이룬다. 저수온기와 겹치지만, 수온 때문이라고 보기는 어렵다.
- **MGE · plasmid (`geNomad`):**
  - binned `coasm` AMR contig 119개: plasmid·virus **0건**
  - binned `single` AMR contig 40개: plasmid 후보 **3건** (`n_hallmarks` = 0)
  - unbinned plasmid(`genomad_out_01`, 5,426개, 848 MAG와 겹침 0): `core` AMR **5건** + BIOCIDE **1건**이 확인되었다. 이 6개 contig의 40시료 CoverM은 True Library RPKM과 breadth로 정리했다. 5 core AMR True RPKM 합의 GJ 중앙값은 **4.91**, 북한강 본류 4지점은 **1.51–1.72**이다. 상세는 [07 plasmid CoverM](docs/07_plasmid6_coverm.md)
  - 같은 6 contig의 paired-end 숙주 확인: mates 409쌍 가운데 848 대표 MAG 밖 contig 343, assembly 미매핑 62, co-assembly MAG 4이다. 숙주는 확인되지 않았다. 시료별 MAG 229개는 contig 이름이 `k141`이라 co-assembly `k121` mate와 이름으로 연결되지 않는다. 「848 대표 MAG 밖」은 848 대표 MAG에 배정되지 않은 contig이며, 분류학적으로 미분류라는 뜻이 아니다.

---

## 4. 출판용 Figure

파일은 [`figures/2023_hanriver/`](figures/2023_hanriver/)에 있다. 각 그림은 300 dpi `PNG`와 벡터 `PDF` · `SVG`이다. 패널 해설은 [06 Main Figures](docs/06_figures.md)에 있다.

| Figure | 파일명 접두사 | 내용 |
|---|---|---|
| **Figure 1** | `Fig1_MAG_Community_Overview` | 848 대표 MAG의 품질·분류와 SingleM·CoverM 군집 구조 개요 |
| **Figure 2** | `Fig2_GJ_vs_Reservoirs_Env` | 지류 공지천(GJ)과 북한강 본류 4지점 비교 |
| **Figure 3** | `Fig3_Odor_2MIB_Geosmin` | 2-MIB(*Pseudanabaena* 생산자 후보의 operon과 상관)와 Geosmin(`geoA` 탐색) |
| **Figure 4** | `Fig4_AMR_4Layer_MGE` | AMR 4층 QC의 지점·월 분포, 6월·11월 조성 차이, MGE/plasmid 분류 |

---

## 5. 한계와 남은 일

### 아직 비어 있는 기록

- AMR 지점 비교에 쓴 Friedman *p*의 BH 보정 *q*는 아직 문서에 없다.
- Geosmin, 2-MIB, PO₄-P는 단위·LOQ·0 처리 규칙이 적혀 있지 않다. 농도 절대 크기를 비교하는 논문 문장으로 확정하지 않는다.

### 진행 중 · 미정

- [ ] GTDB-Tk 마커 중복 경고 22개 MAG를 어떻게 처리할지 결정
- [ ] MetaBAT2 버전 등, 빠져 있는 도구 버전 기록
- [x] unbinned plasmid 6개 contig의 40시료 CoverM 정량 결과를 반영
- [x] unbinned plasmid 6개 contig의 paired-end 숙주 확인을 반영. 숙주는 확인되지 않았다
- [x] 2023년 40시료 Metaxa2 SSU 분류를 반영
- [x] 황 DIAMOND v2, Cys116, `sqr` 추가 참조, SOX·`dmdA`·`mddA`·`mtoX` 풍부도 확인을 기록
- [ ] rRNA 교차검증(Metaxa2 vs PacBio 16S · SingleM · MAG) 수행
- [ ] 이어서 할 분석: Phage(Virome), read 수준 황·질소 대사

---

## 6. 문서 목차

| 문서 | 포함 내용 |
|---|---|
| [00 배경 · 시료 · 방법](docs/00_project_background.md) | 연구 질문, 한강 2023 40시료, 선행 분석, 가설, 저장소 구성, 재현 환경 |
| [01 SingleM 군집](docs/01_singlem_community.md) | 다양성, PERMANOVA, `betadisper`, RDA/VIF, `envfit`, 2-MIB 속 상관, bowtie2 비-properly-paired SingleM |
| [02 MAG · dRep](docs/02_mag_drep.md) | Assembly, binning, CheckM, dRep 95% / 99%, QC 재검증, GTDB-Tk r226 |
| [03 MAG 풍부도](docs/03_mag_abundance.md) | CoverM, MAG × sample 행렬, GTDB-Tk 조성, 매핑률 한계 보충 기록 |
| [04 냄새 유전자](docs/04_odor_genes.md) | `geoA`, `mib`, bin mapping, GeoA amplicon, 2026-12-05 `sa95` 848 MAG 전체 탐색 |
| [05 AMR · MGE](docs/05_amr_mge.md) | 2026-12-12 AMRFinderPlus · geNomad 스크리닝, 4층 QC, 6월·11월 풍부도, plasmid 후보 |
| [05 rRNA 교차검증](docs/05_rRNA_crossval.md) | 2023년 40시료 Metaxa2 SSU 분류, PacBio 16S, SingleM과 MAG 일치성 검토 |
| [06 Main Figures](docs/06_figures.md) | 2023년 한강 40시료 Figure 1–4 패널 해설 |
| [07 plasmid CoverM](docs/07_plasmid6_coverm.md) | 비닝되지 않은 plasmid 6 contig의 40시료 True Library RPKM과 breadth, paired-end 숙주 확인 |
| [08 eggNOG 848 MAG](docs/08_eggnog_848.md) | sa95 848 MAG eggNOG-mapper 기능 프로필 |
| [09 황 확인](docs/09_sulfur_checks.md) | DIAMOND v2, Cys116, `sqr` 추가 참조, SOX·`dmdA`·`mddA`·`mtoX` 풍부도 |
| [CHANGELOG](CHANGELOG.md) | 날짜별 작업 로그 (최신순) |
