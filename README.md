# 한강(북한강) 수계 Freshwater Metagenomics Report

| 항목 | 내용 |
|---|---|
| **최종 업데이트** | 2026-12-12 ([변경 이력](CHANGELOG.md)) |
| **분석 대상** | 2023년 북한강 수계 5지점 × 8개월(4–11월), 총 **40 shotgun metagenome** |
| **조사 지점** | GJ(공지천), UA(의암댐), CP(청평댐), SB(삼봉리), P2(팔당댐) |
| **대표 MAG 카탈로그** | 종 수준(`dRep -sa 0.95`) **848 MAG** (HQ 174, MQ 674) / 균주 수준(`-sa 0.99`) **1,075 MAG** |
| **출판용 Figure** | Main Figure 1–4 (`PNG`, `PDF`, `SVG`) — [`figures/2023_hanriver/`](figures/2023_hanriver/) · [패널 해설](docs/06_figures.md) |
| **해석 원칙** | 지점 간 *p*값은 반복측정(지점별 *n* = 8) 기반 **탐색적 참고치** · **인과 주장 배제** |

---

## 1. 분석 진행 현황

상태 표기: ✅ 완료 · 🔄 진행 중 · ⏳ 예정

| 분석 영역 | 상태 | 핵심 결과 요약 | 상세 문서 |
|---|---|---|---|
| **Assembly · Binning QC** | ✅ 완료 | 단일 조립 N50 중앙값 609 bp, 공동 조립(`0402_01`) 792 bp · bowtie2 매핑 중앙값 80.0%(GJ 69.1%, 원인 미해결·한계 기술 후 조사 종료) | [02 MAG·dRep](docs/02_mag_drep.md) |
| **SingleM 군집 분석** | ✅ 완료 | PERMANOVA Month *R*² = 0.421, Location *R*² = 0.284 (marginal) · `betadisper` 비유의 → 순수 조성 이동 | [01 SingleM](docs/01_singlem_community.md) |
| **MAG · dRep · GTDB-Tk** | ✅ 완료 | `sa95` 848 MAG(HQ 174) · `r226` 분류: 기지 종 436, **r226 미등록 종 후보** 401, 새 속 후보 11 | [02 MAG·dRep](docs/02_mag_drep.md) |
| **MAG 풍부도 (CoverM)** | ✅ 완료 | 848 MAG × 40시료 · 매핑률 44.2–70.1%(평균 55.5%) · GJ 중앙값 59.4% vs 타 지점 53.0–56.3% | [03 CoverM](docs/03_mag_abundance.md) |
| **이취미 (2-MIB · Geosmin)** | ✅ 핵심 완료 | 2-MIB: *Pseudanabaena* `10GJ_single_01_bin_01.3` 완전 operon(생산자 후보) · Geosmin: 남세균 `geoA` 0건, AQU-03 `geoA`–`cnb` 생산 미확인 | [04 Odor Genes](docs/04_odor_genes.md) |
| **AMR · MGE 스크리닝** | ✅ MAG 완료 / 🔄 plasmid 정량 | AMR 160 hit(114 MAG, 13.4%) · 고신뢰 13 MAG 중앙값 GJ 0.764% vs 0.193–0.364% · 미비닝 plasmid 6개 CoverM 진행 중 | [05 AMR·MGE](docs/05_amr_mge.md) |
| **rRNA 교차검증** | ⏳ 예정 | PacBio full-length 16S 선행 자료 및 CoverM 행렬 확보 · Metaxa2 교차비교 예정 | [05 rRNA](docs/05_rRNA_crossval.md) |
| **Phage (Virome)** | ⏳ 예정 | AMR contig 대상 plasmid·virus 분류 완료([05](docs/05_amr_mge.md)) · 전체 Virome 분석 예정 | [00 Background](docs/00_project_background.md) |
| **황 · 질소 대사** | ⏳ 예정 | 2023년 한강 40시료 MAG · read 기반 대사 경로 분석 예정 | [00 Background](docs/00_project_background.md) |

---

## 2. 분석 파이프라인

> 기본분석 및 이취미 유전자 탐색 흐름. AMR·MGE 스크리닝은 별도([05 AMR·MGE](docs/05_amr_mge.md)), Phage 및 황·질소 대사는 후속 예정.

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

## 3. 핵심 결과 보고

### 3.1 미생물 군집 구조 및 환경 요인

- **핵심 결론:** 계절(월) 변동이 지점 차이보다 군집 구조를 더 크게 설명하며, 계절 통제 후에도 환경 변수가 유의한 설명력을 유지함.

| 분석 항목 | 기준 데이터 | 주요 지표 | 해석 |
|---|---|---|---|
| **SingleM PERMANOVA** | Genus (40 × 21,568), Bray-Curtis, two-way marginal (9,999 perm) | Month *R*² = **0.421** (*F* = 5.71, *p* = 0.0001)<br>Location *R*² = **0.284** (*F* = 6.75, *p* = 0.0001) | 계절 효과 > 지점 효과 (999회 순열과 동일) |
| **분산 동질성 (`betadisper`)** | 9,999 permutations | Month *p* = **0.9988** / Location *p* = **0.478** | 분산 차이 없음 → 조성 이동 확인 |
| **MAG PERMANOVA & Mantel** | CoverM 848 MAG (9,999 perm) | Month *R*² = **0.486** (*F* = 8.73), Location *R*² = **0.291** (*F* = 9.15)<br>SingleM–MAG Mantel *ρ* = **0.945** (*p* = 0.0001) | Read 기반과 MAG 기반 군집 구조 고도 일치 |
| **Partial RDA & 변동 분할** | Month 조건화 | Partial RDA adj. *R*² = **0.285** (*p* = 0.001)<br>Month 단독 0.139 · 공유 0.285 · 환경 단독 0.151 · 잔차 0.424 | 수온 `envfit` *R*² = **0.769** |

---

### 3.2 MAG 카탈로그, 분류 및 매핑 QC

| 구분 | 항목 | 수치 / 세부 내용 |
|---|---|---|
| **QC 통과 및 중복 제거** | 입력 (`CheckM` comp ≥ 50%, cont ≤ 10%) | 1,605 MAG (HQ 314) → `dRep 4.0.3` (`-pa 0.90`, `skani`) |
| **종 수준 대표 (`-sa 0.95`)** | 총 848 MAG | HQ **174**, MQ **674** · 출처: co-assembly **619**, 시료별 **229**<br>중앙값 completeness **80.2%**, contamination **3.45%** |
| **균주 수준 대표 (`-sa 0.99`)** | 총 1,075 MAG | HQ **182**, MQ **893** |
| **분류 (`GTDB-Tk 2.4.1`, r226)** | 전원 Bacteria (기존 분류 충돌 0건) | 기지 종 **436** · **r226 미등록 종 후보** **401** (HQ 66 / MQ 335)<br>새 속 후보 **11** (HQ 2 / MQ 9, 전원 co-assembly) · 마커 중복 경고 **22** |
| **GJ vs 타 지점 조성 (잠정)** | CoverM 결합 기준 | Pseudomonadota: GJ **51.5%** vs 타 지점 **30.6–36.0%**<br>r226 미등록 종 후보 비율: GJ **53.3%** vs 타 지점 **39.9–42.2%** |
| **매핑 QC 한계 정리** | 공동 조립(`0402_01`) vs `sa95` MAG | 공동 조립 매핑률: GJ 중앙값 **69.1%** vs 전체 **80.0%** (범위 48.3–88.5%, 원인 미해결·조사 종료)<br>`sa95` MAG 매핑률: GJ 중앙값 **59.4%** (평균 59.00%) vs 타 지점 **53.0–56.3%** → GJ 과소정량 근거 없음 |

---

### 3.3 이취미 유전자 (2-MIB · Geosmin)

| 구분 | 대상 후보 MAG / 유전자 | 유전체 · 상동성 | 환경 상관 및 한계 |
|---|---|---|---|
| **2-MIB** | *Pseudanabaena* 클러스터 `78_1`<br>대표: `10GJ_single_01_bin_01.3` (HQ, 96.1% / 1.8%)<br>동일 클러스터: `coasm_bin_01.2469` (MQ, 83.2% / 4.5%) | 단일 contig 완전 `mib` operon (`cnbA`–GPPMT–MIBS–`cnbB`)<br>MIBS: *Pseudanabaena* sp. dqh15 대비 **99.5%** identity<br>조립 contig 전체에서 타 계통 MIBS 미검출 | • MAG–2-MIB: Spearman *ρ* = **0.84–0.867** (점추정 0.867), partial *ρ* = **0.696** (Site+Month 보정, *p* = 0.0001), OLS *β* = **0.95**<br>• MIBS 유전자 풍부도: partial *ρ* = **0.649**<br>• **한계:** 생산자 후보(발현·배양 미확인), 타 남세균(*Cyanobium* `coasm_bin_01.452` *ρ* = 0.658)도 동반 증가, 10월 제외 시 *ρ* = 0.639(*n* = 35), 2-MIB 0 시료 제외 시 *ρ* = 0.433(*n* = 27) · 영양염·수온·SS는 10월 급증 미설명, Chl-a 연관(partial *ρ* = 0.505, BH *p* = 0.015) · 저풍부 미조립 생산자 배제 불가 |
| **Geosmin** | 남세균 `geoA`: **0건** (*Dolichospermum* 포함)<br>Chloroflexota AQU-03 `coasm_bin_01.1949` (HQ, 91.4% / 1.8%, `s__AQU-03 sp018969115`) | `GCA_018969115.1` 대비 ANI **99.69%**<br>`geoA`–`cnb` island (2 contig 분할, 합계 815 aa)<br>아미노산 일치율: `geoA` 99.6%(718 aa), C-말단 100%(136 aa), `cnb` 99.4%(462 aa) · paired-end link 지지 | • Geosmin 농도 상관 *ρ* = **0.21** → **생산 미확인**<br>• 별도 자료(GeoA amplicon) 조성: *Phormidium* 58.1%, *Tychonema* 28.9% (MAG 탐색과 별개) |

> 참고: 2-MIB 농도 0 시료(8개)와 MIBS 유전자 read 0 시료(14개)는 별도 집계.

---

### 3.4 항생제 내성(AMR) 및 이동성 유전인자(MGE)

- **검색 조건:** `sa95` 848 MAG 예측 단백질 **2,263,632개** · `AMRFinderPlus 4.2.7` (DB `2026-10-29.1`, `--plus`) + `geNomad v1.11.0`
- **전체 검출:** 총 **243 hit (161 MAG)** — AMR **160 hit (114 MAG, 13.4%)** + STRESS **83 hit** (METAL 81, HEAT 1, BIOCIDE 1)
- **신뢰도 구분:** 서열 수준 고신뢰 **23 hit (13 MAG**: `EXACTP` 5, `BLASTP` 14, `PARTIALP` 4) vs `HMM`-only **137 hit** (β-lactamase homolog 102개, 74.5%)

#### 4층 QC별 상대 풍부도 (CoverM 원 상대 풍부도 중앙값)

| 구분 (층) | MAG / Hit 수 | GJ 중앙값 | 타 지점 중앙값 범위 | 월-block Friedman (참고용) | 비고 |
|---|---|---|---|---|---|
| **고신뢰 전체** | **13 MAG** / 23 hit | **0.764%** | 0.193–0.364% | χ² = 24.40, *p* = 6.6×10⁻⁵ | 층별 MAG 합(17) ≠ 고유 MAG(13) |
| **Layer 1: `core` 획득 후보** | 8 MAG / 10 hit | **0.426%** | 0.098–0.152% (UA 0.152, P2 0.122, SB 0.104, CP 0.098) | χ² = 25.70, *p* = 3.6×10⁻⁵ | 타 지점 대비 **2.8–4.3배** |
| **Layer 2: 내재 β-lactamase** | 3 MAG / 6 hit | **0.073%** | 0.069–0.149% | χ² = 7.90, *p* = 0.095 | *Elizabethkingia ursingii* `blaB/GOB/CME`, `blaMMD`, `blaASDC` |
| **Layer 3: `core PARTIALP`** | 4 MAG / 4 hit | **0.215%** | 0.041–0.050% | χ² = 18.10, *p* = 0.0012 | *Acinetobacter johnsonii* · *A. bouvetii* `blaOXA`, `mef(C)`, `aph(3')-Ia` |
| **Layer 4: `plus`** | 2 MAG / 3 hit | **0.088%** | 0.018–0.024% | χ² = 18.10, *p* = 0.0012 | *Moraxella_A* `icr-Mo`, *Pseudomonas_E* `emhB/C` |
| **대조: Metal-stress** | 64 MAG | **3.99%** | 4.34–5.02% | — | GJ 우세 패턴 없음 |

#### 시공간 패턴 및 MGE·Plasmid 현황

- **6월 GJ 상승 (2.50%):** *Prevotella copri_B*(`cfxA3`), *Megamonas funiformis*(`lnu(C)`), *Moraxella_A*(`aph(3')-Ia`, `aac(6')-I`, `icr-Mo`), *Flavobacterium*(`lnu(H)`, `mef(C)`), `coasm_bin_01.69`(`mph(A)-mrx(A)`) 중심 구성.
- **11월 전지점 상승 (GJ 6.73%, UA 4.30%, CP 4.34%):** *A. johnsonii* `blaOXA`(`PARTIALP`) 주도 (저수온기와 겹치나 수온을 원인으로 단정하지 않음).
- **MGE · Plasmid 분류 (`geNomad`):**
  - 비닝된 `coasm` AMR contig 119개: plasmid·virus **0건**
  - 비닝된 `single` AMR contig 40개: plasmid 후보 **3건** (`n_hallmarks` = 0)
  - 비닝되지 않은 plasmid(`genomad_out_01`, 5,426개, 848 MAG 겹침 0): `core` AMR **5건** + BIOCIDE **1건** 확인 → **6개 contig의 40시료 CoverM 정량 진행 중**

---

## 4. 출판용 Figure 요약

파일 위치: [`figures/2023_hanriver/`](figures/2023_hanriver/) (각 300 dpi `PNG`, 벡터 `PDF` · `SVG`) · 상세 해설: [06 Main Figures](docs/06_figures.md)

| Figure | 파일명 접두사 | 핵심 내용 |
|---|---|---|
| **Figure 1** | `Fig1_MAG_Community_Overview` | 848 대표 MAG 품질·분류 구성 및 SingleM·CoverM 군집 구조 개요 |
| **Figure 2** | `Fig2_GJ_vs_Reservoirs_Env` | GJ vs 본류 저수지 지점 비교, 환경 요인(RDA/envfit) 및 매핑 QC |
| **Figure 3** | `Fig3_Odor_2MIB_Geosmin` | 2-MIB(*Pseudanabaena* 후보 operon·상관) 및 Geosmin(`geoA` 탐색) 결과 |
| **Figure 4** | `Fig4_AMR_4Layer_MGE` | AMR 4층 QC 지점·월별 분포, 6월·11월 조성 차이 및 MGE/plasmid 분류 |

---

## 5. 한계 및 미완료 항목

### 해석 · 통계 원칙
- 지점 간 *p*값은 반복측정(지점별 *n* = 8) 기반 **참고용**이며, 모든 결과에서 **인과 주장을 배제**함.
- AMR 지점 간 Friedman *p*값에 대한 BH 보정 *q*값은 아직 문서에 반영되지 않음.
- Geosmin, 2-MIB, PO₄-P의 단위·LOQ·0 처리 규칙이 미기록 상태이므로 농도 절대 크기 비교를 논문 문장으로 고정하지 않음.

### 미확정 · 진행 중 항목
- [ ] GTDB-Tk 마커 중복 경고 22개 MAG의 처리 방침 결정
- [ ] MetaBAT2 버전 등 일부 파이프라인 도구 버전 기록 보완
- [ ] 비닝되지 않은 plasmid 6개 contig의 40시료 CoverM 정량 결과 반영
- [ ] rRNA 교차검증(Metaxa2 vs PacBio 16S · SingleM · MAG) 수행
- [ ] 후속 주제 착수: Phage(Virome), 황·질소 대사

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
| [05 rRNA 교차검증](docs/05_rRNA_crossval.md) | PacBio 16S, Metaxa2, SingleM과 MAG 일치성 검토 |
| [06 Main Figures](docs/06_figures.md) | 2023년 한강 40시료 Figure 1–4 패널 해설 |
| [CHANGELOG](CHANGELOG.md) | 날짜별 작업 로그 (최신순) |
