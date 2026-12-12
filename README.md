# 한강(북한강) 수계 Freshwater Metagenomics Project

> 최종 업데이트: **2026-12-12**. 날짜별 기록은 [CHANGELOG.md](CHANGELOG.md).

한강(북한강 수계)의 담수 메타지놈에서 미생물 군집, 대표 유전체(MAG), 그리고 Geosmin·2-MIB를 만드는 후보를 본다.

**분석이 끝난 세트**는 2023년 북한강 5지점 × 8개월(4–11월) shotgun metagenome 40개이다. 지점은 GJ(공지천), UA(의암댐), CP(청평댐), SB(삼봉리), P2(팔당댐)이다. 종 수준 대표 MAG는 dRep `-sa 0.95` 848개이다.

한강 2023에서는 군집을 read에서 SingleM으로 프로파일하고, 유전체는 co-assembly와 시료별 assembly에서 MAG를 만든 뒤 CheckM과 dRep으로 대표를 고른다. 대표 MAG의 시료별 풍부도는 CoverM으로 계산한다. 냄새 유전자는 예측 단백질을 DIAMOND로 `geoA`와 `mib`에 맞춰 bin에 연결했다. AMR은 AMRFinderPlus로 848 MAG 단백질을 검색하고, geNomad로 MGE를 분류했다. PacBio full-length 16S와 Metaxa2로 SingleM·MAG 결과를 교차검증하는 작업은 예정이다.

출판용 Main Figure 1–4(PNG, PDF, SVG)는 [`figures/2023_hanriver/`](figures/2023_hanriver/)에 있다. 패널 해설은 [06 Figures](docs/06_figures.md)이다.

## 분석 파이프라인

아래 그림은 한강 2023 40시료의 기본분석과 냄새 유전자 탐색이다. AMR·MGE 스크리닝은 이 그림 밖에 있으며 [05 AMR·MGE](docs/05_amr_mge.md)에 정리했다. 파지와 황·질소 대사는 예정이다.

```mermaid
flowchart TD
    reads["QC reads, 40 samples"]
    reads --> singlem["SingleM community stats"]
    reads --> assembly["co-assembly + per-sample assembly"]
    assembly --> binning[binning]
    binning --> checkm[CheckM]
    checkm --> drep["dRep 95% / 99%"]
    drep --> coverm["CoverM abundance"]
    assembly --> proteins[proteins]
    proteins --> diamond["DIAMOND mib / geoA"]
    diamond --> binmap["bin mapping"]
    pacbio["PacBio 16S"] --> crossval["16S cross-validation"]
    metaxa[Metaxa2] --> crossval
    singlem --> crossval
    coverm --> crossval
```

## 현재 진행 상황

상태는 ✅ 완료, 🔄 진행중, ⏳ 예정 세 가지이다.

| 분석 | 상태 | 핵심 결과 한 줄 | 문서 링크 |
|---|---|---|---|
| Assembly·binning QC 재검증 | ✅ 완료 | 단일 조립 N50 중앙값 609 bp, 0402_01 N50 792 bp. bowtie2 매핑 중앙값 80.0%(GJ 69.1%). GJ 격차는 원인 미해결, 한계로 기술하고 조사 종료 | [02 dRep](docs/02_mag_drep.md) |
| SingleM 군집 | ✅ 완료 | Month R² 0.421, Location R² 0.284 (marginal). betadisper는 유의하지 않아 PERMANOVA 결과는 조성 이동이다 | [01 SingleM](docs/01_singlem_community.md) |
| MAG·dRep | ✅ 완료 | 95% 대표 848개(HQ 174), 99% 대표 1,075개(HQ 182). GTDB-Tk r226: 종 436, r226 미등록 종 후보 401, 새 속 후보 11 | [02 dRep](docs/02_mag_drep.md) |
| MAG 풍부도 | ✅ 완료 | 848개 대표 × 40시료 CoverM. 매핑률 44.2–70.1%(평균 55.5%). GJ 지점 중앙값 59.4%(타 지점 53.0–56.3%; 평균 59.00%와 구분) | [03 CoverM](docs/03_mag_abundance.md) |
| Geosmin·2-MIB | ✅ 한강 2023 핵심 완료 | 2-MIB: *Pseudanabaena* `10GJ_single_01_bin_01.3` 완전 operon(생산자 후보, 발현·배양 미확인). 남세균 `geoA`는 848 MAG에서 미검출. AQU-03 `geoA`–`cnb`는 생산 미확인(ρ = 0.21) | [04 odor](docs/04_odor_genes.md) |
| rRNA 교차검증 | ⏳ 예정 | PacBio 16S 선행 자료가 있음. Metaxa2와 교차비교는 시작 전. CoverM 행렬은 준비됨 | [05 rRNA](docs/05_rRNA_crossval.md) |
| AMR·MGE | ✅ MAG 스크리닝 완료 (2026-12-12) | AMR 160 hit(114 MAG, 13.4%). 고신뢰 13 MAG 중앙값 GJ 0.764% vs 0.193–0.364%(Friedman p = 6.6×10⁻⁵, 참고용). 비닝되지 않은 plasmid 6개의 CoverM은 진행 중 | [05 AMR·MGE](docs/05_amr_mge.md) |
| Phage | ⏳ 예정 | AMR contig의 plasmid·virus 분류는 05에 있다. Virome 분석은 예정 | [배경](docs/00_project_background.md) |
| 황·질소 대사 | ⏳ 예정 | 한강 2023 MAG·read | [배경](docs/00_project_background.md) |

## 연구 범위 (2026-12-12)

기본분석에 더해 기능 주제 네 가지를 한강 자료에 둔다. 지점 간 p값은 참고용이다(반복측정, 지점별 n=8). 인과 주장은 하지 않는다.

### 기본분석 (한강 2023 완료)

- Assembly·binning QC
- SingleM community profiling
- dRep 95% / 99% MAG: 종 대표 848, 균주 대표 1,075
- GTDB-Tk r226: 종 436, r226 미등록 종 후보 401, 새 속 후보 11
- CoverM abundance: 848 × 40

GJ는 공동 조립체 매핑률이 낮았고(중앙값 69.1% vs 전체 80.0%) 원인은 미해결이다. 다만 sa95 MAG 매핑률은 GJ가 다른 지점보다 낮지 않아(중앙값 59.4% vs 53.0–56.3%), MAG 풍부도 비교에서 GJ가 불리하게 정량되었다는 근거는 없다.

### 1. AMR·MGE — 한강 2023 MAG 스크리닝 완료 (2026-12-12)

sa95 848 MAG의 예측 단백질 2,263,632개를 AMRFinderPlus 4.2.7(DB `2026-10-29.1`, `--plus`)로 검색했다. geNomad v1.11.0으로 MGE를 분류했다. 합계 243 hit, 161 MAG이다. AMR은 160 hit(114 MAG, 13.4%)이고, STRESS는 83 hit(METAL 81, HEAT 1, BIOCIDE 1)이다. 고신뢰 서열 hit 23개(13 MAG)와 `HMM`-only 137개(β-lactamase homolog 102개, 74.5%)를 구분한다. 고신뢰 13 MAG의 CoverM 중앙값은 GJ 0.764%, 다른 지점 0.193–0.364%이다(월-block Friedman χ² = 24.40, p = 6.6×10⁻⁵, 참고용). Metal-stress 64 MAG는 GJ가 높지 않다(3.99% vs 4.34–5.02%). 6월 GJ(2.50%)와 11월(GJ 6.73%, UA 4.30%, CP 4.34%)은 구성이 다르다. 비닝된 `coasm` AMR contig 119개는 plasmid·virus가 0이다. 비닝되지 않은 plasmid의 `core` AMR 5와 BIOCIDE 1은 확인되었고, 그 6개 contig의 40시료 CoverM 정량은 진행 중이다. 4층 QC와 contig 목록은 [AMR·MGE](docs/05_amr_mge.md)에 있다. 인과 주장은 하지 않는다.

### 2. Geosmin & 2-MIB (Volatile compounds) — 한강 2023 핵심 완료

**2-MIB.** *Pseudanabaena* MAG `10GJ_single_01_bin_01.3`(HQ, completeness 96.1%, contamination 1.8%)에 완전한 `mib` operon(`cnbA`–GPPMT–MIBS–`cnbB`)이 있다. 대표 MAG 풍부도와 2-MIB의 Spearman ρ = 0.84–0.867, Site와 Month를 보정한 partial ρ = 0.696이다. 생산자 후보이며, 발현과 배양은 확인되지 않았다.

**Geosmin.** 848 MAG에서 남세균 `geoA`는 검출되지 않았다. *Dolichospermum*도 포함된다. Chloroflexota AQU-03 MAG `coasm_bin_01.1949`(HQ, completeness 91.4%, contamination 1.8%; GTDB r226 `s__AQU-03 sp018969115`, GCA_018969115.1과 ANI 99.69%)에서 `geoA`–`cnb` gene island가 확인되었다. Geosmin synthase는 두 contig 조각에 나뉘어 있고 합계 815 aa이다. GCA_018969115.1 대비 아미노산 동일성은 `geoA` 99.6%(718 aa), C-말단 136 aa에서 100%, `cnb` 99.4%(462 aa)이다. Paired-end link가 bin 배정을 지지한다. Geosmin 생산은 확인되지 않았다(geosmin과 ρ = 0.21).

### 3. Phage (Virome / Phage) — 예정

한강 2023 MAG와 read에서 시작한다. AMR contig의 plasmid·virus 분류는 [AMR·MGE](docs/05_amr_mge.md)에 있다. Virome 분석은 예정이다.

### 4. Sulfur / Nitrogen metabolism — 예정

한강 2023 MAG와 read에서 시작한다.

## 핵심 결과 요약

- **계절이 지점보다 군집을 더 가른다.** SingleM genus Bray-Curtis PERMANOVA(two-way marginal, 9,999 permutations, genus 40 × 21,568)에서 Month R² = 0.421 (F = 5.71, p = 0.0001), Location R² = 0.284 (F = 6.75, p = 0.0001)이다. 999회로 돌려도 F와 R²는 같다. betadisper(9,999회)는 Month p = 0.9988, Location p = 0.478이다. MAG 풍부도(CoverM, 848종, 9,999 permutations)로 다시 해도 Month R² = 0.486 (F = 8.73), Location R² = 0.291 (F = 9.15)로 같은 방향이고, 두 거리 행렬의 Mantel ρ = 0.945 (p = 0.0001)이다.
- **환경은 계절을 통제한 뒤에도 군집을 설명한다.** Month에 조건화된 partial RDA adjusted R² = 0.285 (p = 0.001). 변동 분할은 Month만 0.139, 공유 0.285, 환경만 0.151, 잔차 0.424이다. 수온 envfit R² = 0.769.
- **종 수준 대표 MAG는 848개, 균주 수준은 1,075개이다.** quality filter(completeness ≥ 50, contamination ≤ 10)를 통과한 1,605개(HQ 314)를 dRep 4.0.3(`-pa 0.90`, skani)에 넣었다. `-sa 0.95`에서 대표 848개(HQ 174, MQ 674; co-assembly 619, 시료별 229), `-sa 0.99`에서 1,075개(HQ 182, MQ 893)가 나왔다. 대표 completeness 중앙값 80.2, contamination 중앙값 3.45이다.
- **GTDB-Tk r226(2.4.1)으로 848개 대표를 분류했다.** 모두 Bacteria이다. 종 436, r226 미등록 종 후보 401(HQ 66 / MQ 335), 새 속 후보 11(HQ 2 / MQ 9, 모두 공동조립 bin). 0402 기존 분류와 충돌은 0이다. 마커 중복 경고("markers with multiple hits")가 있는 MAG는 22개이며 summary에서 확인했다. 처리 방침은 아직 정하지 않았다. CoverM 조성과 합치면(잠정) GJ의 Pseudomonadota는 51.5%(타 지점 30.6–36.0%), r226 미등록 종 후보 MAG의 풍부도 비율은 GJ 53.3%(타 지점 39.9–42.2%)이다. 지점 간 p값은 참고용이다(반복측정, 지점별 n=8).
- **GJ의 0402_01 bowtie2 매핑률 격차는 원인 미해결이며, 한계로 기술하고 조사는 종료했다(2026-11-29).** GJ는 공동 조립체 매핑률이 낮았고(중앙값 69.1% vs 전체 80.0%) 원인은 미해결이다. 다만 sa95 MAG 매핑률은 GJ가 다른 지점보다 낮지 않아(중앙값 59.4% vs 53.0–56.3%), MAG 풍부도 비교에서 GJ가 불리하게 정량되었다는 근거는 없다. 0402_01 매핑 범위는 48.3–88.5%이다. 지점 중앙값 59.4%는 지점 평균 59.00%와 구분한다. 두 관찰을 인과로 잇지 않는다. local 비교와 Nonpareil 결과는 보충자료이며, 숫자는 [MAG 풍부도](docs/03_mag_abundance.md)의 보충 기록에 있다.
- **2-MIB producer 후보는 *Pseudanabaena* 종 클러스터 78_1이다.** 대표 MAG `10GJ_single_01_bin_01.3`(HQ, completeness 96.1%, contamination 1.8%)의 한 contig에 cnbA–GPPMT–MIBS–cnbB operon이 있고, MIBS는 *Pseudanabaena* sp. dqh15와 identity 99.5%이다. 같은 클러스터의 `coasm_bin_01.2469`(MQ, 83.2% / 4.5%)에도 MIBS(99.5%)와 cnbB가 있다. 대표 MAG 풍부도와 2-MIB 농도의 Spearman ρ = 0.84–0.867, partial Spearman ρ = 0.696 (Site + Month 보정, 월 내 순열 p = 0.0001)이고, OLS(Site + Month 고정효과, 2-MIB 0은 최솟값의 절반을 가성값으로 처리) β = 0.95이다. 2026-11-24 표의 대표 MAG 풍부도 Spearman 점추정은 0.867이다. MIBS 유전자 풍부도로 보면 partial ρ = 0.649이다. 조립된 contig 전체(bin 여부 무관)에서 이 *Pseudanabaena*형 외의 MIBS는 검출되지 않았다. 단, 조립되지 않은 저풍부 생산자는 배제할 수 없다.
- **단, 2-MIB와의 상관이 이 MAG에만 특이적이지는 않다.** 같은 시기에 증가한 다른 남세균 MAG(예: *Cyanobium* `coasm_bin_01.452` ρ = 0.658)도 비슷한 partial ρ를 보이고, 10월만 빼면 partial ρ = 0.639 (n = 35)이지만, 2-MIB 0 시료까지 빼면 0.433 (n = 27)으로 보정 후에는 경계 수준이다. 측정 영양염(TN, TP, PO4-P, N:P), 수온, SS는 10월 증가를 설명하지 못했고, Chl-a는 연관이 있다(지점 통제 partial ρ = 0.505, BH p = 0.015; 단순 ρ = 0.46, BH p = 0.027). 그래서 유전자 보유를 근거로 한 "후보"로만 기술한다(발현·배양 확인 없음). 2-MIB가 0인 시료는 8개이고, MIBS 유전자 read가 0인 시료(14개)와는 별개이다.
- **고신뢰 AMR MAG의 상대 풍부도 중앙값은 GJ가 다른 지점보다 높고, 6월과 11월의 구성은 다르다.** AMRFinderPlus 4.2.7(DB `2026-10-29.1`, `--plus`)로 sa95 848 MAG의 단백질 2,263,632개를 검색했다. 243 hit가 161 MAG에 있다. AMR은 160 hit(114 MAG, 13.4%)이고 STRESS는 83 hit(METAL 81, HEAT 1, BIOCIDE 1)이다. 서열 수준 고신뢰 hit는 23개(`EXACTP` 5, `BLASTP` 14, `PARTIALP` 4)로 13 MAG에 있다. `HMM`-only는 137개이고, 그 중 102개(74.5%)가 β-lactamase homolog이다. 고신뢰 13 MAG의 CoverM 원 상대 풍부도 중앙값은 GJ 0.764%, 다른 지점 0.193–0.364%이다(월-block Friedman χ² = 24.40, p = 6.6×10⁻⁵). `core` 획득 후보(8 MAG, 10 hit)는 GJ 0.426%이고 UA 0.152%, P2 0.122%, SB 0.104%, CP 0.098%이다(2.8–4.3배, χ² = 25.70, p = 3.6×10⁻⁵). 내재 β-lactamase(3 MAG, 6 hit: *Elizabethkingia ursingii* `blaB/GOB/CME`, `blaMMD`, `blaASDC`)는 GJ 0.073%로 다른 지점 0.069–0.149% 안이고 χ² = 7.90, p = 0.095이다. `core PARTIALP`(4 MAG, 4 hit: *Acinetobacter johnsonii*·*A. bouvetii* `blaOXA`, `mef(C)`, `aph(3')-Ia`)는 GJ 0.215% vs 0.041–0.050%(χ² = 18.10, p = 0.0012)이다. `plus`(2 MAG, 3 hit: *Moraxella_A* `icr-Mo`, *Pseudomonas_E* `emhB/C`)는 GJ 0.088% vs 0.018–0.024%(χ² = 18.10, p = 0.0012)이다. 층별 MAG 수를 더하면 17이고 고유 MAG는 13이므로, 층별 중앙값을 합쳐 13 MAG 합계로 읽지 않는다. Metal-stress 64 MAG는 GJ 3.99% vs 4.34–5.02%로 GJ가 높지 않다. 6월 GJ 2.50%에서 기여가 큰 MAG는 *Prevotella copri_B*(`cfxA3`), *Megamonas funiformis*(`lnu(C)`), *Moraxella_A*(`aph(3')-Ia`, `aac(6')-I`, `icr-Mo`), *Flavobacterium*(`lnu(H)`, `mef(C)`), `coasm_bin_01.69`(`mph(A)-mrx(A)`)이다. 11월에는 전지점에서 함께 높았고(GJ 6.73%, UA 4.30%, CP 4.34%), *A. johnsonii*의 `blaOXA`(`PARTIALP`)가 주를 이룬다. 11월은 저수온기와 겹치며, 수온을 원인으로 두지 않는다. 지점 p는 참고용이다. geNomad v1.11.0에서 `coasm` AMR contig 119개는 plasmid·virus가 0이고, `single` 40개 중 plasmid 후보는 3개(`n_hallmarks` = 0)이다. 비닝되지 않은 plasmid(`genomad_out_01`, 5,426개, 848 MAG와 겹침 0)에서 `core` AMR 5와 BIOCIDE 1이 확인되었다. 이 6개 contig의 CoverM 정량은 진행 중이다. 상세는 [AMR·MGE](docs/05_amr_mge.md)에 있다.
- **Geosmin: 848 MAG에서 남세균 `geoA`는 검출되지 않았고, AQU-03의 생산은 확인되지 않았다.** *Dolichospermum*을 포함한 848개 대표 MAG에서 남세균 `geoA`는 검출되지 않았다. Chloroflexota AQU-03 MAG `coasm_bin_01.1949`(HQ, completeness 91.4%, contamination 1.8%; GTDB r226 `s__AQU-03 sp018969115`, GCA_018969115.1과 ANI 99.69%)에서 `geoA`–`cnb` gene island가 확인되었다. Geosmin synthase는 두 contig 조각, 합계 815 aa이다. GCA_018969115.1 대비 `geoA` 99.6%(718 aa), C-말단 136 aa 100%, `cnb` 99.4%(462 aa)이고, paired-end link가 bin 배정을 지지한다. geosmin과의 ρ = 0.21이며 생산은 미확인이다. GeoA amplicon 조성은 *Phormidium* 58.1%, *Tychonema* 28.9%이고, 대표 MAG의 `geoA` 검색과는 다른 자료이다. 상세는 [냄새 유전자](docs/04_odor_genes.md)의 2026-12-05 절에 있다.

## 문서에 남은 한계

- 마커 중복 경고 22개 MAG의 처리 방침은 아직 정하지 않았다.
- Geosmin, 2-MIB, PO4-P의 단위·LOQ·0 처리 규칙은 문서에 없다. 농도 자체의 크기 비교를 논문 문장으로 고정하지 않는다.
- MetaBAT2 버전 등 일부 파이프라인 버전 기록이 비어 있다.
- rRNA 교차검증(Metaxa2)은 시작 전이다.
- 비닝되지 않은 plasmid 6개의 40시료 CoverM 정량은 진행 중이다. AMR의 지점 간 p는 월-block Friedman의 참고용 값이고, BH 보정 q는 문서에 없다.
- 지점 간 p값은 참고용이다. 인과 주장은 하지 않는다.

## 문서

| 문서 | 내용 |
|---|---|
| [배경·시료·방법](docs/00_project_background.md) | 연구 질문, 한강 2023 40시료, 선행 분석, 가설, 저장소 구성, 재현 환경 |
| [SingleM 군집](docs/01_singlem_community.md) | diversity, PERMANOVA, betadisper, RDA/VIF, envfit, 2-MIB 속 상관, bowtie2 비-properly-paired fq SingleM |
| [MAG·dRep](docs/02_mag_drep.md) | assembly, binning, CheckM, dRep 95% / 99%, QC 재검증, GTDB-Tk r226 |
| [MAG 풍부도](docs/03_mag_abundance.md) | CoverM, MAG × sample matrix, GTDB-Tk 조성, 매핑률 한계(조사 종료, 보충 기록) |
| [냄새 유전자](docs/04_odor_genes.md) | `geoA`, `mib`, bin mapping, GeoA amplicon, 2026-12-05 sa95 848 MAG 전체 탐색 |
| [AMR·MGE](docs/05_amr_mge.md) | 2026-12-12 AMRFinderPlus·geNomad 스크리닝, 4층 QC, 6월·11월 풍부도, plasmid 후보 |
| [rRNA 교차검증](docs/05_rRNA_crossval.md) | PacBio 16S, Metaxa2, SingleM과 MAG의 일치 |
| [Main Figures](docs/06_figures.md) | 2023년 한강 40시료 Figure 1–4 패널 해설. 파일은 [`figures/2023_hanriver/`](figures/2023_hanriver/) |
| [진행 기록](CHANGELOG.md) | 날짜별 작업 로그 (최신이 위) |


