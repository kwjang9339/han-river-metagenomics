# 22. 분석 진행 기록

[← README로 돌아가기](README.md)

최신 항목이 위에 있다. 2026-11-08까지의 날짜 항목은 README에 있던 22절 원문이다.

## 2026-12-21 황 확인 · plasmid paired-end · Metaxa2 SSU

2023년 북한강 40시료 범위에서 이미 끝난 확인을 추가했다. 지점 간 비교는 경향 확인용이며, 인과 주장은 하지 않는다. 산문에서 UA/CP/SB/P2는 북한강 본류 4지점(mainstem sites)으로 적는다.

- 황 DIAMOND v2, Cys116, `sqr` 추가 참조를 [황 확인](docs/09_sulfur_checks.md)에 수록했다. 대상 유전자는 1,597개이다. eggNOG MAG 수는 MAG–KO 쌍이며 유전자 수와 같지 않다. `megL`(K01761, 274유전자)은 후보 161유전자 / 150 MAG, borderline 66+2, cystathionine family 41, no hit 4이다. `sqr`(K17218, 296유전자)은 `sqr_supported` 39유전자 / 36 MAG, `sqr` 문턱은 넘었으나 `fccB`가 더 높은 유전자 8, `fccB_hit` 104, unclass 90, no_hit 55이다. unclass 90은 「판정 불가」이며 「`sqr`가 아님」이 아니다. 8개월 평균 raw relative abundance는 `megL` 후보 150 MAG에서 GJ 6.30, 본류 4지점 7.56(GJ가 더 높은 달 0/8), `sqr_supported` 36 MAG에서 GJ 4.21, 본류 4지점 1.41(8/8)이다. VSC는 측정하지 않았다. 125-set와 67-set 비교는 순환이므로 GJ와 본류 4지점의 근거로 쓰지 않는다.
- Cys116: `call=cys116` 16유전자 가운데 `megL_candidate` 5, `cys_family` 11이다. Cys116은 `megL`을 단독으로 가리지 않는다.
- `sqr` 추가 참조: unclass 90유전자에서 `sqr_supported_extra` 21, `fccB_extra` 63, `still_unclass` 6이다. 21과 63은 판정 수이며 확정 배정이 아니다. `sqr_supported_extra` 21개 중 14개는 추가 `sqr` identity가 60% 아래이고, 그중 하나(`coasm_bin_01.2256__k121_50645965_1`)는 pident 31.1, qcov 94.4, bitscore 48.1로 약하다. 20개나 21개를 확정 `sqr`로 적지 않는다. `fccB_extra` 63개 중 38개는 `fccB` identity가 60% 아래이다.
- 이미 확인한 풍부도: SOX 완전(`soxX`+`A`+`Y`+`Z`+`B`) 79 MAG는 GJ 13.97%, 본류 4지점 7.71%, GJ가 더 높은 달 7/8이다. 10월은 GJ 5.05%, 본류 4지점 6.18%이다. `dmdA` 20 MAG는 GJ 1.21% vs 2.04%, 0/8. `mddA` 21 MAG는 0.30% vs 0.60%, 0/8. `mtoX` 14 MAG는 0.28% vs 0.41%, 1/8. 이 값은 eggNOG 문서의 MAG-mapped share와 다른 통계량이다. 유전자 잠재력으로만 읽는다. 황은 네 기능 주제 가운데 하나이며 현재 최우선 과제가 아니다.
- plasmid 6 contig의 paired-end 숙주 확인을 [plasmid CoverM](docs/07_plasmid6_coverm.md)에 수록했다. 표 합 7,488 = 같은 plasmid 7,079 + mates 409이다. mates 409쌍은 848 대표 MAG 밖 contig 343, assembly 미매핑 62, 848 대표 MAG 비닝 4이다. 「848 대표 MAG 밖」은 848 대표 MAG에 배정되지 않은 contig이며, 분류학적으로 미분류가 아니다. co-assembly MAG 연결은 `dfrA14`–*Erythrobacter ramosus* 1쌍(06GJ), `str`–*Trichococcus flocculiformis* 2쌍(06GJ), `mrmA`–*Streptococcus suis_AA* 1쌍(07GJ)이다. `aadA27`, `qac`, `floR`는 0이다. 숙주는 확인되지 않았다. 시료별 MAG 229개는 contig 이름이 `k141`이고 mate는 co-assembly `k121`에 매핑되어, 이름으로는 연결되지 않는다. *Moraxella_A* `06GJ_single_01_bin_01.52`와 *Acinetobacter bouvetii* `11CP_single_01_bin_01.105`는 시료별 MAG이므로 연결이 없다는 이유로 제외하지 않는다. co-assembly MAG에 한해 *Acinetobacter* 연결은 없다. zero alignment 경고는 header 없는 SAM 집계 오류이며 매핑 실패가 아니다. bowtie2에서 409쌍 중 136쌍(33.25%)은 두 번 이상 정렬되었다.
- 2023년 40시료 Metaxa2 SSU 분류를 [rRNA 교차검증](docs/05_rRNA_crossval.md)에 수록했다. 분류된 SSU read는 시료당 18,230–49,883이다. 분류된 SSU 안의 닫힌 비율 8개월 평균은 GJ bacteria 70.39%, eukaryote 16.56%, chloroplast 9.83%, mitochondria 0.57%, archaea 0.09%이고, 본류 4지점 평균은 bacteria 56.45%, eukaryote 22.04%, chloroplast 16.96%, mitochondria 0.88%, archaea 0.03%이다. 6–9월 GJ bacteria는 83.1–93.6%, 본류 월평균은 50.4–60.1%이다. 10월 GJ는 bacteria 33.4%, eukaryote 42.7%, chloroplast 20.3%이다. 기술 통계이며 지점당 월 1시료이다. PacBio 16S · SingleM · MAG와의 교차검증은 예정이다.
- README plasmid CoverM 항목 끝의 남은 「 |」를 지웠다.

## 2026-12-20 plasmid CoverM · eggNOG 848 MAG

2023년 북한강 40시료 범위에서 두 결과를 추가했다. 지점 간 p값은 참고용이며, 인과 주장은 하지 않는다.

- 비닝되지 않은 plasmid 6 contig의 CoverM을 [plasmid CoverM](docs/07_plasmid6_coverm.md)에 수록했다. CoverM 기본 RPKM은 6 contig 참조에 매핑된 read만 분모로 쓰므로, 시료별 전체 library read 수로 나눈 True Library RPKM과 covered fraction을 보고한다. 848 MAG와의 contig 겹침은 0이다. 6월 GJ에서 `dfrA14`는 breadth 100%, 34.0×, True RPKM 9.17이다. 11월 `aadA27`은 다섯 지점 모두 breadth 100%이다. 5 core AMR True RPKM 합의 GJ 중앙값은 4.91, 북한강 본류 4지점은 1.51–1.72이다(Friedman p = 0.0083, 탐색용).
- sa95 848 MAG의 eggNOG-mapper 기능 프로필을 [eggNOG](docs/08_eggnog_848.md)에 수록했다. `nifH`(K02588)는 74 MAG에 있고, 그중 67 MAG는 `bchL`/`bchX` 오주석이며, 완전 질소고정 MAG는 5개이다. 비층화 Fisher 73 vs 52에서 q < 0.05인 KO 1,252개는 문 층화 뒤 75개가 되고, 생지화학 마커는 0개가 된다. Figure 2의 28 vs 39와는 기준이 다르다. K00370은 `narG`와 `nxrA`를 구분하지 않는다. CAIQIA01의 K10187만으로 geosmin 유전자를 확인했다고 두지 않는다. 암모니아 산화·메탄생성·황산염 환원 마커는 848 대표 MAG 안에서 검출되지 않았다.
- 산문에서 UA/CP/SB/P2는 북한강 본류 4지점(mainstem sites)으로 적는다. README Figure 2 행은 「지류 공지천(GJ)과 북한강 본류 4지점 비교」이다. 파일명·열 이름의 `reservoir`는 바꾸지 않았고, 필요하면 reservoir = mainstem 4 sites로 주를 달았다.

## 2026-12-12 Main Figures

2023년 북한강 5지점 × 4–11월 40시료의 Main Figure 1–4(PNG, PDF, SVG)를 [`figures/2023_hanriver/`](figures/2023_hanriver/)에 넣었다. 패널 해설은 [06 Figures](docs/06_figures.md)이다. 지점 간 p값은 탐색적 참고치이며, 인과 주장은 하지 않는다. 종까지 지정되지 않은 MAG는 r226 미등록 종 후보로 적는다. 냄새 유전자를 가진 MAG는 생산자 후보이다.

- Figure 1 (`Fig1_MAG_Community_Overview`): sa95 848 MAG CheckM 품질(HQ 174, MQ 674; 기준선 90%/5%). GTDB r226 문별 합계는 Pseudomonadota 269, Bacteroidota 221, Actinomycetota 105. Bray–Curtis PCoA는 PCoA1 31.0%, PCoA2 27.1%. PERMANOVA 참고치는 Site R² = 0.291, Month R² = 0.486이다. 패널 d는 8개월 평균 지점별 문 상대풍부도(closed %)이다.
- Figure 2 (`Fig2_GJ_vs_Reservoirs_Env`): 주요 수질 8항목(TN, TP, NH3-N, NO3-N, PO4-P, EC, TOC, Chl-a)의 지점별 8개월 중앙값과 열 방향 Z-score. HQ r226 미등록 종 후보 66개의 지점별 합계 상대풍부도(Kruskal–Wallis p = 0.012, 참고치). 8개월 모두 같은 방향이고 평균 ≥ 0.1%인 MAG 가운데 GJ 우세 28개 중 12개, 나머지 네 지점 우세 39개 중 12개의 log2FC.
- Figure 3 (`Fig3_Odor_2MIB_Geosmin`): 2-MIB 지점×월 히트맵과 *Pseudanabaena* `10GJ_single_01_bin_01.3`(`mib` operon, 생산자 후보) 상대풍부도. Site·Month 보정 partial Spearman ρ = 0.696. Contig `k141_1098217`의 `cnbA`–GPPMT–MIBS–`cnbB` 아미노산 동일성은 99.5–100%이다. Chloroflexota AQU-03 `coasm_bin_01.1949`(`geoA`+, 생산자 후보)와 Geosmin의 Spearman ρ = 0.21(참고치). 4–5월 GJ Geosmin 피크와 10–11월 북한강 본류 4지점 AQU-03 피크는 비동조이다.
- Figure 4 (`Fig4_AMR_4Layer_MGE`): AMR 4층 QC의 지점별 중앙값·IQR. 월-블록 Friedman 참고치는 `core` acquired 8 MAG p = 3.6×10⁻⁵, `core` intrinsic 3 MAG p = 0.095, `core PARTIALP` 4 MAG p = 0.0012, `plus` 2 MAG p = 0.0012이다. 서열 일치 hit가 있는 AMR 13 MAG의 6월 GJ는 2.50%이고, 11월은 GJ 6.73%, UA 4.30%, CP 4.34%이다. 비닝된 MAG의 plasmid 후보 3건은 `n_hallmarks` = 0이다. 비닝되지 않은 co-assembly plasmid 6건은 `n_hallmarks` ≥ 1, score 0.967–0.996이고, `core` AMR 5건(`aadA27`, `str`, `floR`, `dfrA14`, `mrmA`)과 `core` BIOCIDE `qac` 1건이다.

## 2026-12-12 AMR·MGE

한강 2023 sa95 848 MAG의 AMR·MGE 스크리닝을 [AMR·MGE](docs/05_amr_mge.md)에 수록했다. 지점 간 p값은 참고용이며, 인과 주장은 하지 않는다. 종까지 지정되지 않은 MAG는 r226 미등록 종 후보로 적는다.

- AMRFinderPlus 4.2.7(DB `2026-10-29.1`, `--plus`)로 단백질 2,263,632개를 검색했다. 243 hit, 161 MAG. AMR 160 hit(114 MAG, 13.4%). STRESS 83 hit(METAL 81, HEAT 1, BIOCIDE 1).
- 서열 일치로 검출된 hit 23개(`EXACTP` 5, `BLASTP` 14, `PARTIALP` 4, 13 MAG). `HMM`-only 137개 중 β-lactamase homolog 102/137(74.5%).
- 서열 일치 hit가 있는 13 MAG의 CoverM 중앙값은 GJ 0.764%, 다른 지점 0.193–0.364%(월-block Friedman χ² = 24.40, p = 6.6×10⁻⁵). `core` 획득 후보 8 MAG는 GJ 0.426%이고, 다른 지점은 UA 0.152%, P2 0.122%, SB 0.104%, CP 0.098%이다(GJ가 2.8–4.3배). 내재 β-lactamase 3 MAG는 GJ가 다른 지점 범위 안이다(p = 0.095). Metal-stress 64 MAG는 GJ가 높지 않다(3.99% vs 4.34–5.02%).
- 6월 GJ 2.50%와 11월(GJ 6.73%, UA 4.30%, CP 4.34%)은 구성이 다르다. 11월은 *Acinetobacter johnsonii* `blaOXA`(`PARTIALP`)가 주를 이루고, 저수온기와 겹친다. 수온을 원인으로 두지 않는다.
- geNomad v1.11.0: `coasm` AMR contig 119개는 plasmid·virus 0. `single` 40개 중 짧은 plasmid 후보 3개(`n_hallmarks` = 0). 비닝되지 않은 plasmid(`genomad_out_01`, 5,426개, 단백질 16,700개, 848 MAG와 겹침 0)에서 `core` AMR 5와 `core` BIOCIDE 1. 이 6개 contig의 CoverM 정량은 진행 중이다.

## 2026-12-12 문서 범위

문서 범위를 현재 한강(북한강 수계) 연구로 맞추었다. 분석이 끝난 자료는 2023년 북한강 5지점(GJ 공지천, UA 의암댐, CP 청평댐, SB 삼봉리, P2 팔당댐) × 4–11월 40시료이고, sa95 대표 MAG는 848개이다. 기능 주제는 한강 자료의 AMR(Priority 1), Geosmin·휘발성 냄새 물질, Phage, 황·질소 대사이다.

## 2026-12-12

협업 문서로 정리했다. 개인 할 일, 내부 조율 메모, 분석 워크플로 메모, 주간 계획 문서를 제거했다. 검증된 수치와 한계 문구는 유지했다. 지점 간 p값은 참고용이며, 인과 주장은 하지 않는다.

- 2026-12-05 sa95 848 MAG `mibS` / `geoA` 전체 탐색을 [냄새 유전자](docs/04_odor_genes.md)에 수록했다. 2-MIB: *Pseudanabaena* `10GJ_single_01_bin_01.3`(HQ, completeness 96.1%, contamination 1.8%)의 완전 `mib` operon(`cnbA`–GPPMT–MIBS–`cnbB`). Spearman ρ = 0.84–0.867, partial ρ = 0.696. 생산자 후보이며 발현·배양은 미확인이다. Geosmin: 848 MAG에서 남세균 `geoA`는 검출되지 않았다(*Dolichospermum* 포함). Chloroflexota AQU-03 `coasm_bin_01.1949`(HQ, completeness 91.4%, contamination 1.8%; GTDB r226 `s__AQU-03 sp018969115`, GCA_018969115.1과 ANI 99.69%)에서 `geoA`–`cnb` gene island가 확인되었다. Geosmin synthase는 두 contig 조각, 합계 815 aa이다. GCA_018969115.1 대비 `geoA` 99.6%(718 aa), C-말단 136 aa 100%, `cnb` 99.4%(462 aa)이고, paired-end link가 bin 배정을 지지한다. Geosmin 생산은 미확인이다(geosmin과 ρ = 0.21).
- 연구 범위: 현재 문서는 한강(북한강 수계) 연구이다. 분석이 끝난 자료는 2023년 북한강 5지점 × 8개월, 40시료(공지천 GJ, 의암댐 UA, 청평댐 CP, 삼봉리 SB, 팔당댐 P2)이고 sa95 대표 MAG는 848개이다. 기능 축은 한강 자료를 대상으로 AMR(최우선, Priority 1; 한강 2023 MAG·read), Geosmin·2-MIB(한강 2023 핵심 완료), Phage(예정), 황·질소 대사(예정)이다.
- 배경 문서 3절 제목은 선행 분석 자산, 구축·완료된 분석, 향후 분석 계획이다.

## 2026-11-29

주간 요약(2026-11-22~11-28). 숫자는 요약 수준이며, 인과 주장은 하지 않는다. 가설은 가설로 표시한다. 지점 간 p값은 참고용이다.

- Assembly·binning QC 재검증: 단일 조립 N50 중앙값 609 bp, 0402_01 N50 792 bp. 0402_01 bowtie2 매핑 중앙값 80.0%(범위 48.3–88.5%), GJ 69.1%. fastp 보존율 중앙값은 GJ 94.1%로 다른 지점과 같고, 보존율과 매핑의 Spearman ρ=0.16이라 리드 QC만으로는 격차가 설명되지 않는다.
- Nonpareil v3.5.5(40시료): coverage C 중앙값 0.52(0.37–0.64). C와 0402 매핑의 Spearman ρ=0.71. 07GJ의 C(0.368)가 가장 낮다.
- GTDB-Tk 2.4.1, 참조 r226, sa95 대표 848개: 모두 Bacteria. 종 436, r226 미등록 종 후보 401(HQ 66 / MQ 335), 새 속 후보 11(HQ 2 / MQ 9, 모두 공동조립 bin). 0402 기존 분류와 충돌 0. 마커 중복 경고("markers with multiple hits") 22개 MAG는 summary에서 확인했다. 처리 방침은 미정.
- CoverM × GTDB-Tk 조성(잠정): GJ Pseudomonadota 51.5% vs 타 지점 30.6–36.0%. r226 미등록 종 후보 MAG의 풍부도 비율은 GJ 53.3% vs 타 지점 39.9–42.2%.
- GJ의 sa95 MAG CoverM 매핑은 지점 **중앙값** 59.4%(타 지점 중앙값 53.0–56.3%)로 최고이다. 지점 평균 59.00%와 구분한다. 0402_01 매핑이 낮은 관찰과 인과로 잇지 않는다.
- bowtie2 비-properly-paired fq의 정의 확인(04GJ/08GJ/08CP): 짝지어 정렬되지 않은 쌍(properly paired가 아닌 모든 쌍). 구성은 두 리드 모두 미매핑 71.9/73.7/59.0%, 한쪽만 미매핑 10.4/9.8/10.9%, 둘 다 매핑됐으나 비-concordant 17.7/16.5/30.1%. 이 fq의 SingleM·CoverM 조성은 0402_01에 없는 서열의 조성이 아니다.
- 같은 fq의 SingleM 0.21.4(잠정, GJ 8 + 08CP·08UA): 원핵 비율 GJ 중앙값 43.6%(10시료 전체 36.3%), 08CP 30.65%, 08UA 27.19%.
- 같은 fq의 CoverM 재매핑(잠정): GJ 37.9–58.3%(중앙값 52.1%). 공동조립 bin 28.4–41.9%, GJ 단일 조립 bin 2.4–7.0%(대조 2.5–2.6%).
- local vs end-to-end 비교(QC 원본 리드, 기존 0402_01 인덱스; GJ 3개 vs CP 2개(07CP·08CP), 200만 쌍, 잠정): overall 상승 GJ 평균 +8.4%p vs CP +4.5%p(차이 3.9%p), concordant 상승 +10.9 vs +8.2%p(차이 2.8%p). 사전 기준 5%p 미만이라 end-to-end 엄격성 가설은 지지되지 않는다. local에서도 GJ는 59.9–77.8%로 CP(85.4–89.0%)보다 낮게 남는다. 커버리지로 일부는 설명되지만(Nonpareil C와 0402_01 매핑 ρ=0.71, 40시료), C를 보정해도 GJ가 11.5%p 낮게 남는다(선형모형 매핑~C+GJ, Nonpareil 요약표 `20261128_hanriver_nonpareil_summary_40.tsv`). 이 비교와 Nonpareil 결과는 보충자료이다.
- 2-MIB 통제 모델·MIB 유전자·영양염 분석은 잠정으로 유지한다(기존 11/24 문서). 다음으로 MIBS 탐색을 sa95 *Pseudanabaena* 6개 MAG로 넓힐지를 검토한다.

### 저녁 추가 (2026-11-29 22:04, KST)

매핑률 격차 조사를 종료했다. 확정 한계 문구는 다음과 같다. "GJ는 공동 조립체 매핑률이 낮았고(중앙값 69.1% vs 전체 80.0%) 원인은 미해결이다. 다만 sa95 MAG 매핑률은 GJ가 다른 지점보다 낮지 않아(중앙값 59.4% vs 53.0–56.3%), MAG 풍부도 비교에서 GJ가 불리하게 정량되었다는 근거는 없다." 출처는 0402_01 매핑표(`mapping_rates_40.tsv`)와 sa95 CoverM 시료별 매핑표(`per_sample_mapping_stats.tsv`, `pct_reads_mapped_log`). local 비교(GJ 3개 vs CP 2개(07CP·08CP), 200만 쌍)와 Nonpareil 결과는 보충자료로만 둔다. 이후 연구 범위는 2026-12-12 항목에 있다.

## 2026-11-24

- README와 docs 수정: 샘플링 연도 2025 → 2023, SingleM PERMANOVA F값을 two-way marginal 값(Month 5.71, Location 6.75)으로 정정, MIBS identity 100% → 99.5%, bin_01.2469 품질을 MIMAG MQ로 명시.
- 진행 상황 갱신: dRep 99% 완료(대표 1,075개), CoverM 848 × 40 행렬 완료(매핑률 44.15–70.05%).
- 2-MIB: 대표 MAG `10GJ_single_01_bin_01.3`(HQ)에서 cnbA–GPPMT–MIBS–cnbB operon 확인. 상관이 다른 동시 증가 남세균 MAG와 비슷해 "생산자 후보"로만 기술.
- 우선순위 조정: assembly·binning QC 재검증, 메타데이터 확인, 전체 분석 보강을 먼저 진행.

## 2026-11-22

- README를 한 페이지 요약으로 줄이고, 본문을 `docs/00`–`docs/05`와 이 CHANGELOG로 나누었다.
- SingleM 군집 통계를 확정했다. 행렬은 genus relative abundance 40 × 21,568, 거리는 Bray-Curtis, permutation 999회, seed 20261019.
- PERMANOVA (two-way marginal model): Month R² = 0.421 (F = 3.32, p = 0.001), Location R² = 0.284 (F = 3.48, p = 0.001), residual R² = 0.295. Restricted permutation에서도 결론은 같았다.
- betadisper: Month F = 0.069 (p = 0.999), Location F = 0.889 (p = 0.489). 분산 차이는 지지되지 않았고, PERMANOVA는 조성 이동이다.
- RDA는 Hellinger 변환. 설명변수 12개(Geosmin, 2-MIB 포함) 모형의 adjusted R² = 0.436. SS, TN, PO4-P의 VIF가 10을 넘고, 유의 변수 목록이 predictor 순서에 의존했다. Marginal test에서는 Temperature, Chl-a, 2-MIB만 남았다.
- 이화학 전체 모형에서 보고된 VIF는 TN 122, NO3-N 83, TP 33. TN과 TP를 빼고 냄새물질을 반응변수로 둔 모형의 VIF는 모두 6.7 이하, adjusted R² = 0.436, F = 4.02, p = 0.001. Marginal 유의 변수는 Temperature (p = 0.002), Chl-a (p = 0.001), NH3-N (p = 0.025).
- Forward selection (`ordiR2step`): NH3-N, Temperature, Chl-a, NO3-N, pH, TOC. TOC는 p = 0.040 / 0.049로 경계값. adjusted R² = 0.408, F = 5.48, p = 0.001.
- Month를 조건으로 둔 partial RDA adjusted R² = 0.285 (p = 0.001). Variation partitioning: Month만 0.139, 공유 0.285, 환경만 0.151, 잔차 0.424.
- 보정 후 2-MIB 연관 속은 *Pseudanabaena* (partial rho ≈ 0.59), JBAXSK01 (≈ 0.56), *Microcystis* (≈ 0.39). Geosmin의 군집 연관은 약하고 RDA p ≈ 0.17. envfit에서 Temperature R² = 0.769.
- Geosmin, 2-MIB, PO4-P의 단위·LOQ·0 처리 규칙은 아직 문서에 없다. PO4-P가 0인 시료는 UA 3개, 2-MIB가 0인 시료는 4–6월 UA/CP/SB 8개이다.
- dRep 4.0.3 (skani, `-pa 0.90 -sa 0.95`) species 대표를 확정했다. 입력 1,605 MAG (시료별 assembly 889, co-assembly 716, completeness ≥ 50, contamination ≤ 10, 그중 HQ 314)에서 대표 848. Primary cluster 804, secondary cluster 848, singleton 611 (72%). HQ 174, MQ 674. 평균 completeness 77.6%, contamination 3.88%.
- 대표 출신은 co-assembly 619, 시료별 assembly 229. 두 출신이 함께 들어간 cluster는 168개. Co-assembly bin 둘이 같은 95% cluster에 들어간 경우는 없다.
- 시료별 assembly 출신 대표는 지점별로 CP 66, GJ 51, UA 39, P2 37, SB 36. 월별로는 4월이 42개로 가장 많고 7월이 14개로 가장 적다.
- 가장 큰 cluster는 구성원 21–28개이고 지점 4–5곳, 5–7개월에 걸친다. Cluster 63_1의 최소 pairwise ANI 94.43%는 average-linkage chaining으로 기록했다.
- 대표 848개의 taxonomy는 아직 없다. 다음은 `-sa 0.99`, CoverM, GTDB-Tk이다.
- 냄새 유전자는 2026-11-21 DIAMOND 검색을 `docs/04_odor_genes.md`에 수록했다. T1 filter는 identity ≥ 40, qcov/scov ≥ 70. bin_01.2469 (*Pseudanabaena*, completeness 83.2%, contamination 4.5%)에서 2-MIB operon. MIBS identity 100% (*Pseudanabaena* sp. dqh15), cnb identity 100% (*P. foetida*), 이 bin의 2-MIB partial rho = 0.649 (p = 0.0001). GPPMT(identity 96–99%)는 unbinned contig. JBAXSK01과 *Microcystis* priority bin에는 `mib` 후보가 없었다.
- `geoA` raw hit의 다수는 Castellaniella reference였고 geraniol dehydrogenase로 보이는 위양성으로 판단했다. Reference를 `geoA_cyano_v2`(*Phormidium*, *Tychonema*, *Dolichospermum ucrainicum*)로 수정 중이다. Geosmin synthase로 볼 수 있는 hit는 *Streptomyces*형 약 56%이며 Chloroflexota bin이 포함된다. Amplicon 기준 예상 생산자는 *Phormidium* 58.1%, *Tychonema* 28.9%이고 확인은 남아 있다.
## 2026-11-21

- Co-assembly protein에 대한 DIAMOND `mib` / `geoA` 검색을 마쳤다. 수치와 해석은 위 2026-11-22 항목에 문서화했다.

## 2026-11-08

- SingleM 결과 및 downstream 분석 정리
- 기존 분석 / 신규 분석 / 향후 분석 구분
- 현재 working hypothesis 정리
- GitHub README 기반 지속적 연구 진행 기록 체계 구축

## 2026-10-19

- `singlem_downstream` environment 구축
- 40개 SingleM result 통합
- Metadata와 SampleID 매칭
- Taxonomy matrix 생성
- Alpha diversity 분석
- PCoA / NMDS
- PERMANOVA
- RDA
- envfit
- Geosmin correlation
- 2-MIB correlation

## 2026-10-18

- 40개 시료 SingleM batch profiling 완료
- 성공: 40
- 실패: 0
- 각 시료 Krona 생성

## 2026-10-17

- SingleM v0.21.4 설치
- SingleM S6.5.0 metapackage 다운로드
- GTDB r232 확인
- 59 marker package 확인

## 2026-10-16

- dRep 환경 구성 및 troubleshooting
- 4,026 MAG 수집
- MAG / CheckM table 비교
- 123개 CheckM missing MAG 확인
- dRep dependency 점검



