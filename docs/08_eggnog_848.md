> **목적:** sa95 대표 MAG 848개의 eggNOG-mapper 기능 프로필을 정리한다.  
> **현재 상태:** ✅ emapper-2.1.13. 표는 [`results_summary/eggnog_848/`](../results_summary/eggnog_848/)에 있다.  
> **핵심 결과:** annotated 합 2,012,337. `nifH`(K02588)는 74 MAG에 있으나 67 MAG는 `bchL`/`bchX` 오주석이고, 질소고정 모듈이 완전한 MAG는 5개이다. 비층화 Fisher에서 q < 0.05인 KO 1,252개는 문 층화 뒤 75개로 줄고, 생지화학 마커 KO는 0개가 된다. 기능 차이는 분류군 교체(GJ의 Pseudomonadota 증가)로 설명된다.

[← README로 돌아가기](../README.md)

대상은 2023년 북한강 5지점 × 8개월(4–11월) 40시료와 dRep `-sa 0.95` 대표 MAG 848개이다. 지점은 GJ(공지천)와 북한강 본류 4지점이다. 본류 4지점은 댐호 3지점(UA·CP·P2) + 상류 전이구간 SB이다. 영어로는 mainstem sites라고 적는다. 표 파일명과 열 이름의 `reservoir`는 mainstem 4 sites와 같다. 지점 간 p값은 참고용이다. 인과 주장은 하지 않는다.

유전자 존재는 eggNOG KO가 1개 이상인 경우이다. 848 MAG 가운데 MQ가 674개이므로, 어떤 유전자가 없다고 해서 그 MAG에 없다고 단정하지 않는다.

# eggNOG-mapper 848 MAG 기능 프로필

## 입력과 QC

emapper-2.1.13 주석이다. MAG 848개가 모두 있고, annotated = 0인 MAG는 없다. annotated 합은 2,012,337이다. AMRFinderPlus에 쓴 Prodigal 단백질 2,263,632개와 같은 세트라면 주석률은 88.9%이다. MAG별 전체 단백질 수는 이 결과 표에 없다.

| 항목 | 값 |
|---|---|
| annotated 중앙값 | 2,266.5 (IQR 1,743–2,907) |
| 게놈 Mb당 annotated 중앙값 | 962 (IQR 862–1,053) |
| annotated 중 KO 비율 중앙값 | 59.9% (IQR 54.1–67.1, 최소 36.9%) |
| annotated 중 COG 비율 중앙값 | 95.3% (IQR 93.4–96.5) |
| 품질 | HQ 174, MQ 674 |

플래그 MAG는 4개이고 모두 MQ이다. `coasm_bin_01.2795`(Pseudomonadota, annotated 241), `coasm_bin_01.1620`, `coasm_bin_01.887`(Babelota), `10GJ_single_01_bin_01.6`.

KO%는 신규성과 뚜렷이 갈리지 않는다. named species 중앙값 59.7%, r226 미등록 종 후보와 새 속 후보를 합친 412 MAG 중앙값 60.0%, Mann–Whitney p = 0.28. 문은 갈린다. Verrucomicrobiota 50.6, Bacteroidota 54.6, Cyanobacteriota 55.6 vs Actinomycetota 69.0, Pseudomonadota 66.6. KO% 하위 5%(< 46.7%) 43개 중 Verrucomicrobiota 21, Planctomycetota 14이다. KO%와 completeness의 Spearman ρ = −0.24이다.

표: [`qc_annotation_per_mag.tsv`](../results_summary/eggnog_848/qc_annotation_per_mag.tsv), [`qc_by_phylum.tsv`](../results_summary/eggnog_848/qc_by_phylum.tsv), [`qc_by_novelty.tsv`](../results_summary/eggnog_848/qc_by_novelty.tsv), [`mag_stats.tsv`](../results_summary/eggnog_848/mag_stats.tsv)

## 비교 집합을 읽는 법

Figure 2 패널 c와 이 문서의 Fisher 비교는 **기준이 다르다**.

| 비교 | MAG 수 | 기준 | 쓰인 곳 |
|---|---|---|---|
| Figure 2 · 기존 차등 MAG | GJ 우세 28, 본류 4지점 우세 39 | 평균 상대풍부도 ≥ 0.1%이고 8개월 모두 같은 방향 | [Figure 2](06_figures.md), 원고 |
| 이 문서의 KO·모듈 Fisher | GJ_high_8of8 73, GJ_low_8of8 52 | 8개월 모두 같은 방향. 평균 ≥ 0.1% 조건은 Figure 2와 같지 않다 | [`fisher_gj_vs_reservoir_ko.tsv`](../results_summary/eggnog_848/fisher_gj_vs_reservoir_ko.tsv) |

73 vs 52 결과를 Figure 2의 28 vs 39와 같은 집합으로 읽지 않는다. 파일명의 `reservoir`는 본류 4지점이다.

## 질소고정 `nifH`

`nifH`(K02588)는 74 MAG에 주석되어 있다. 이 가운데 67 MAG는 `nifD`/`nifK`가 없고 `bchL`(eggNOG 표기 `chlL`, K04037) 또는 `bchX`(K11333)만 함께 있다. `nifH`는 `bchL`/`bchX`와 상동이라, 이 67 MAG의 K02588은 엽록소 환원효소 오주석으로 본다.

질소고정 모듈 M00175가 완전한 MAG는 5개이다. `06GJ_single_01_bin_01.27`(*Rivihabitans*), `08GJ_single_01_bin_01.71`(*Dolichospermum*), `11CP_single_01_bin_01.43`(*Synechococcus_D*), `coasm_bin_01.2786`(*Zoogloea*), `coasm_bin_01.3153`(*Methyloglobulus*). 이 5 MAG의 상대풍부도 share는 GJ 1.11%, 본류 4지점 0.67%이다.

`nifH` KO 보유 MAG 전체의 share는 GJ 16.25%, 본류 4지점 13.80%이다. 이 값은 오주석 67 MAG를 포함한다.

## 질소·황·메탄 마커

풍부도 share는 마커를 가진 MAG의 상대풍부도 합이다. 분모는 MAG-mapped read이고, 시료 안에서 100%로 다시 닫은 값이다. 표: [`marker_ko_summary.tsv`](../results_summary/eggnog_848/marker_ko_summary.tsv), [`marker_ko_mag_list.tsv`](../results_summary/eggnog_848/marker_ko_mag_list.tsv), [`marker_ko_abund_by_sample.tsv`](../results_summary/eggnog_848/marker_ko_abund_by_sample.tsv), [`key_module_summary.tsv`](../results_summary/eggnog_848/key_module_summary.tsv)

| 마커 | MAG 수 | GJ share % | 본류 4지점 share % | 읽는 법 |
|---|---|---|---|---|
| `narG`/`nxrA` K00370 | 38 | 10.50 | 3.09 | K00370은 질산염 환원(`narG`)과 아질산염 산화(`nxrA`)를 구분하지 않는다 |
| `nirS` / `norB` | 9 / 22 | 1.74 / 3.48 | 0.32 / 1.20 | GJ 쪽 share가 더 크다 |
| `nirK` | 123 | 6.81 | 12.65 | 본류 4지점 쪽 share가 더 크다 |
| `nosZ` | 25 | 2.60 | 2.39 | share 차이는 작다 |
| 완전 탈질 M00529 ≥ 75% | 7 | 1.45 | 0.26 | |
| DNRA M00530 ≥ 75% | 19 | 5.12 | 1.36 | |
| `amoA`/`pmoA` K10944 | 5 | 0.23 | 0.32 | 5 MAG는 *Methylobacter_C*, *Methyloglobulus*, *Methylocystis*, *Limnohabitans*, UBA7672이다. 앞의 세 속은 메탄산화균의 `pmo`와 맞닿아 있다. K10944만으로 암모니아 산화균이라고 두지 않는다 |
| 질산화 모듈 M00528 완전 | 0 | — | — | 완전 모듈은 848 MAG 안에서 검출되지 않았다 |
| comammox M00804 | 0 | — | — | 848 MAG 안에서 검출되지 않았다 |
| `mcrA` K00399 | 0 | — | — | 메탄생성 마커는 848 MAG 안에서 검출되지 않았다 |
| `dsrA`/`dsrB` | 0 | — | — | 이화적 황산염 환원 마커는 848 MAG 안에서 검출되지 않았다 |
| `ureC` | 175 | 35.72 | 23.88 | |
| `soxB` / SOX M00595 완전 | 106 / 79 | 26.74 / 23.28 | 16.37 / 14.11 | 여기 share는 MAG-mapped read를 다시 닫은 값이다. SOX 완전 79 MAG의 다른 풍부도 확인(GJ 13.97%, 본류 4지점 7.71%)은 [황 확인](09_sulfur_checks.md)에 있으며 같은 통계량이 아니다 |
| `sqr` | 213 | 47.12 | 23.93 | MAG 수는 MAG–KO 쌍이다. DIAMOND v2의 `sqr_supported` 39유전자 / 36 MAG와 다른 집계이다. [황 확인](09_sulfur_checks.md) |

암모니아 산화균, 메탄생성균, 황산염 환원균은 **848 대표 MAG 안에서 검출되지 않았다**. 이 문장은 저풍부 분류군과 비닝되지 않은 분획을 포함하지 않는다. 생태계에 없다고 읽지 않는다. MQ 674개가 있으므로 유전자 부재도 단정하지 않는다.

K00370/K00371(`narG`/`nxrA`, `narH`/`nxrB`)은 상동 유전자 쌍이다. 질산염 환원과 아질산염 산화를 KO만으로 나누지 않는다.

## 광합성·탄소고정·냄새 유전자

| 마커 | MAG 수 | 비고 |
|---|---|---|
| `psbA` | 42 (남세균 32/37) | GJ share 2.88%, 본류 4지점 6.01% |
| `pufM` | 124 | GJ 19.52%, 본류 4지점 16.48%. `pufL`+`pufM` 111 MAG |
| `rbcL` | 112 | `rbcL`+`prk` 59 MAG. M00165 ≥ 75%는 239 MAG이나 공유 효소가 섞이므로 `rbcL`+`prk`를 기준으로 둔다 |
| geosmin synthase K10187 | 2 | Chloroflexota AQU-03 `coasm_bin_01.1949`(HQ)와 남세균 CAIQIA01 `coasm_bin_01.1184`(MQ) |
| 2-MIB synthase K16218 | 1 | *Pseudanabaena* `10GJ_single_01_bin_01.3` |

K10187이 두 MAG에 있다는 사실만으로 CAIQIA01을 geosmin 유전자 확인 MAG로 두지 않는다. 두 도메인이 온전한 geosmin synthase 구조는 AQU-03 `coasm_bin_01.1949`에서만 확인되었다. 상세는 [냄새 유전자](04_odor_genes.md)에 있다. AQU-03의 geosmin 생산은 ρ = 0.21이며 확인되지 않았다.

탄소고정 모듈 가운데 rTCA는 ≥ 75%가 33 MAG, 완전 0이다. 3-HP, Wood–Ljungdahl, DC/4-HB, HP/HB 모듈은 848 MAG 안에서 완전 0이다.

## GJ와 본류 4지점의 KO 비교

비층화 Fisher(73 vs 52 MAG)에서 3,785 KO 가운데 BH q < 0.05는 1,252개이다. GJ 방향은 883개이다. 모듈은 158개 중 40개이다. 예: 글루타티온 합성 M00118 53.4% vs 9.6%, Calvin(≥ 75%) 43.8% vs 13.5%.

문 층화 CMH(Pseudomonadota, Bacteroidota, Actinomycetota)에서는 3,436 KO 가운데 q < 0.05가 75개이다.

- GJ 방향 예: `copB` OR 15.9, SOD2 14.8, PiT 12.3, `ptsI` 12.1, `actP` 11.0
- 본류 4지점 방향 예: `coxS`/`coxL` OR 0.06–0.07, F420 합성 `cofE`/`cofD`, `ccmB`/`ccmC`/`ccmF`
- 생지화학 마커 KO는 층화 뒤 q < 0.05가 0개이다. `pufM` q = 0.31, `narG`/`nxrA` K00370 q = 0.71

층화 뒤 1,252개가 75개로 줄고 생지화학 마커가 0개가 되므로, 비층화에서 보이던 기능 차이는 MAG 수준의 고유 기능이라기보다 분류군 교체로 설명된다. CoverM 조성에서 GJ의 Pseudomonadota는 51.5%, 다른 지점은 30.6–36.0%이다([MAG 풍부도](03_mag_abundance.md), 잠정).

표: [`fisher_gj_vs_reservoir_ko.tsv`](../results_summary/eggnog_848/fisher_gj_vs_reservoir_ko.tsv), [`fisher_gj_vs_reservoir_module.tsv`](../results_summary/eggnog_848/fisher_gj_vs_reservoir_module.tsv), [`cmh_phylum_stratified_gj_vs_reservoir_ko.tsv`](../results_summary/eggnog_848/cmh_phylum_stratified_gj_vs_reservoir_ko.tsv)

파일명의 `reservoir`는 mainstem 4 sites이다.

## 신규 MAG의 마커 기여

r226 미등록 종 후보 401개와 새 속 후보 11개를 합치면 412/848(48.6%)이다. 마커 보유 MAG 중 신규 비율은 대체로 40–52%이다. 풍부도 기여는 그보다 낮은 경우가 있다. `pufL`/`pufM` 29.7–30.8%, `nifH` 37%, `ureC` 47%. `nrfA`는 예외로, 신규 MAG가 MAG 수의 78.6%, 풍부도의 73.5%이다. 표: [`novel_contribution_markers.tsv`](../results_summary/eggnog_848/novel_contribution_markers.tsv)

## CAZy와 COG

CAZy 유전자 수: GT 13,717, GH 11,171, CBM 1,200, CE 818, PL 300, AA 44. 상위 패밀리는 GT2 3,846(822 MAG), GT4 2,234, GH13 1,994이다. MAG당 GH 중앙값은 Myxococcota 28, Verrucomicrobiota·Planctomycetota 20, Bacteroidota 14, Pseudomonadota 5이다.

COG 프로필은 문마다 다르다. 예: Bacteroidota M +3.1%p, Cyanobacteriota S +5.4%p. 표: [`cazy_top40_families.tsv`](../results_summary/eggnog_848/cazy_top40_families.tsv), [`cazy_by_phylum.tsv`](../results_summary/eggnog_848/cazy_by_phylum.tsv), [`cog_profile_by_phylum_pct.tsv`](../results_summary/eggnog_848/cog_profile_by_phylum_pct.tsv)

MAG별 KO·모듈·CAZy·COG 표는 [`mag_ko.tsv.gz`](../results_summary/eggnog_848/mag_ko.tsv.gz), [`mag_mod.tsv.gz`](../results_summary/eggnog_848/mag_mod.tsv.gz), [`mag_cazy.tsv`](../results_summary/eggnog_848/mag_cazy.tsv), [`mag_cog.tsv`](../results_summary/eggnog_848/mag_cog.tsv), [`module_completeness_848x_kegg.tsv.gz`](../results_summary/eggnog_848/module_completeness_848x_kegg.tsv.gz)이다.

## 한계

- 유전자 존재는 eggNOG KO ≥ 1이다. MQ 674개이므로 유전자 부재를 단정하지 않는다.
- K02588 ≈ `bchL`/`bchX`, K10944 = `pmoA`/`amoA`, K00370/K00371 = `narG`/`nxrA`이다. KO 이름만으로 기능을 확정하지 않는다.
- CAIQIA01의 K10187은 eggNOG KO 주석이다. 온전한 두 도메인 geosmin synthase는 AQU-03에서만 확인되었다.
- 73 vs 52 Fisher와 Figure 2의 28 vs 39는 기준이 다르다.
- 암모니아 산화균·메탄생성균·황산염 환원균의 비검출은 848 대표 MAG 안의 결과이다.
- 풍부도 share는 MAG-mapped 재정규화 기준이다. 같은 MAG가 여러 마커에 중복된다.
- Wilcoxon p(n = 8쌍)는 참고용이다.

관련 문서: [MAG·dRep](02_mag_drep.md), [MAG 풍부도](03_mag_abundance.md), [냄새 유전자](04_odor_genes.md), [Figure](06_figures.md), [황 확인](09_sulfur_checks.md)
