> **목적:** 비닝되지 않은 co-assembly plasmid 6개 contig의 2023년 북한강 40시료 풍부도를 CoverM으로 정리하고, paired-end 숙주 확인을 기록한다.  
> **현재 상태:** ✅ 2026-12-12 CoverM 0.8.0. True Library RPKM과 covered fraction(breadth)을 이 문서에 둔다. paired-end 숙주 확인은 2026-12-20–21에 반영했다.  
> **핵심 결과:** 848 MAG와의 contig 겹침은 0이다. 6월 GJ에서는 `dfrA14`·`qac`·`floR`·`mrmA`가 100% breadth이다. 11월에는 `aadA27`이 다섯 지점 모두 100% breadth이다. 5 core AMR True RPKM 합의 GJ 중앙값은 4.91이고, 북한강 본류 4지점 중앙값은 1.51–1.72이다. co-assembly MAG와 이어진 mate pair는 4쌍뿐이며, 숙주는 확인되지 않았다.

[← README로 돌아가기](../README.md)

대상은 2023년 북한강 5지점 × 8개월(4–11월) shotgun metagenome 40시료이다. 지점은 GJ(공지천)와 북한강 본류 4지점이다. 본류 4지점은 댐호 3지점(UA·CP·P2) + 상류 전이구간 SB이다. 영어로는 mainstem sites라고 적는다. 표 파일명·열 이름에 남은 `reservoir`는 mainstem 4 sites와 같다. 지점 간 p값은 참고용이다. 인과 주장은 하지 않는다.

# 비닝되지 않은 plasmid 6 contig CoverM

## 대상 contig

geNomad `genomad_out_01`의 비닝되지 않은 plasmid 가운데, `core` AMR 5건과 `core` BIOCIDE 1건이 확인된 6 contig이다. 길이는 [AMR·MGE](05_amr_mge.md)의 표와 같고, CoverM RPKM에서 역산한 길이와도 같다.

| contig | 유전자 | 구분 | 길이 |
|---|---|---|---|
| `k121_58767286` | `aadA27` | `core` AMR | 4,242 bp |
| `k121_32618939` | `str` | `core` AMR | 6,148 bp |
| `k121_52433084` | `qac` | `core` BIOCIDE | 5,525 bp |
| `k121_13328450` | `floR` | `core` AMR | 5,436 bp |
| `k121_13120391` | `dfrA14` | `core` AMR | 1,291 bp |
| `k121_37530686` | `mrmA` | `core` AMR | 8,657 bp |

848 MAG와의 contig 겹침은 0이다. 근거는 빈 목록 파일 [`plasmid6_in_848mags.txt`](../results_summary/plasmid6/plasmid6_in_848mags.txt)이다.

## 풍부도 정의

CoverM 0.8.0, strobealign 0.20.0으로 6 contig 참조에 40시료 read를 매핑했다. 원표는 [`plasmid6_coverm.tsv`](../results_summary/plasmid6/plasmid6_coverm.tsv)이다.

CoverM 기본 RPKM의 분모는 이 6 contig 참조에 매핑된 read뿐이다. 시료 전체 library 크기가 아니므로, 이 문서의 풍부도에는 쓰지 않는다.

**True Library RPKM**은 아래와 같다.

```text
True Library RPKM = read_count × 10^9 / (contig_length_bp × total_library_reads)
```

`total_library_reads`는 시료별 전체 library read 수이다. 값은 [`sample_library_reads.tsv`](../results_summary/plasmid6/sample_library_reads.tsv)에 있다. 같은 표의 mapped read 합은 CoverM 원표의 contig별 Read Count 합과 40시료 모두 같다.

covered fraction(breadth)과 mean coverage는 CoverM 원값을 그대로 둔다. 시료별 True Library RPKM, breadth, mean coverage는 [`plasmid6_true_library_rpkm.tsv`](../results_summary/plasmid6/plasmid6_true_library_rpkm.tsv)에 있다.

지점 비교는 월을 block으로 한 Friedman 검정이다. 지점별 n = 8이다. 아래 p는 보정 전 값이다. BH q는 6개 유전자 검정을 한 가족으로 두었다. 5 core AMR 합의 p는 탐색용으로 따로 적는다.

## 6월 GJ에서 두드러진 4 contig

아래 6월 GJ 값은 그 시료의 breadth, mean coverage, True Library RPKM이다. 중앙값은 지점별 8개월 True Library RPKM이다.

| 유전자 | contig | 06GJ breadth | 06GJ mean | 06GJ True RPKM | GJ 중앙값 | 본류 4지점 중앙값 | Friedman p | BH q |
|---|---|---|---|---|---|---|---|---|
| `dfrA14` | `k121_13120391` | 100% | 34.0× | 9.17 | 2.11 | 0.29–0.42 | 0.0022 | 0.0066 |
| `qac` | `k121_52433084` | 100% | 19.2× | 3.28 | 1.48 | 0.61–0.68 | 0.028 | 0.055 |
| `floR` | `k121_13328450` | 100% | 16.6× | 1.91 | 0.80 | 0.28–0.33 | 0.406 | 0.406 |
| `mrmA` | `k121_37530686` | 100% | 19.5× | 1.82 | 0.18 | 0.15–0.18 | 0.136 | 0.204 |

`mrmA`는 40시료 가운데 06GJ에서만 breadth 100%이다. `dfrA14`의 BH q = 0.0066은 0.05 아래이다. `qac`의 BH q = 0.055는 0.05를 넘는다. `floR`와 `mrmA`의 Friedman p는 0.05를 넘는다.

## 11월 다섯 지점에서 오른 2 contig

| 유전자 | contig | 두드러진 시료 | Friedman p | BH q |
|---|---|---|---|---|
| `aadA27` | `k121_58767286` | 11GJ 92.2×, True RPKM 11.51, breadth 100%<br>11UA 117.8×, 10.51, 100%<br>11CP 115.3×, 8.29, 100%<br>11P2 47.1×, 4.00, 100%<br>11SB 23.1×, 2.41, 100%<br>06GJ 27.3×, 3.08, breadth 97.5% | 0.00038 | 0.0023 |
| `str` | `k121_32618939` | 11UA 63.5×, True RPKM 5.22, breadth 100%<br>11CP 48.9×, 3.77, 100% | 0.258 | 0.309 |

`aadA27`의 BH q = 0.0023은 0.05 아래이다. `str`의 Friedman p는 0.05를 넘는다. 11월 `aadA27` 상승을 한 지점의 현상으로 읽지 않는다.

## 5 core AMR 합

5 core AMR은 `aadA27`, `str`, `floR`, `dfrA14`, `mrmA`이다. `qac`는 BIOCIDE이므로 이 합에 넣지 않는다. 시료마다 다섯 contig의 True Library RPKM을 더한 뒤, 지점별 8개월 중앙값을 구했다.

| 지점 | 5 core AMR True RPKM 중앙값 |
|---|---|
| GJ | 4.91 |
| UA | 1.51 |
| CP | 1.71 |
| SB | 1.54 |
| P2 | 1.72 |

GJ 중앙값 4.91은 본류 4지점 중앙값 1.51–1.72의 2.9–3.3배이다. Friedman p = 0.0083이다. 이 합의 검정은 유전자별 6검정과 따로 두며, **탐색용**이다.

한 달 값은 중앙값과 다른 통계량이다. 5 core AMR 합이 큰 시료는 06GJ 16.48, 11UA 17.37, 11GJ 14.64, 11CP 13.70, 11P2 6.07, 11SB 4.97이다.

## 표 파일

| 파일 | 내용 |
|---|---|
| [`plasmid6_coverm.tsv`](../results_summary/plasmid6/plasmid6_coverm.tsv) | CoverM 원표. 기본 RPKM, Mean, Covered Fraction, Read Count |
| [`sample_library_reads.tsv`](../results_summary/plasmid6/sample_library_reads.tsv) | 시료별 mapped read와 전체 library read |
| [`plasmid6_true_library_rpkm.tsv`](../results_summary/plasmid6/plasmid6_true_library_rpkm.tsv) | True Library RPKM과 breadth의 long 표 |
| [`plasmid6_true_library_rpkm_wide.tsv`](../results_summary/plasmid6/plasmid6_true_library_rpkm_wide.tsv) | 같은 값의 wide 표 |
| [`plasmid6_site_median_true_rpkm.tsv`](../results_summary/plasmid6/plasmid6_site_median_true_rpkm.tsv) | 지점별 8개월 True Library RPKM 중앙값 |
| [`plasmid6_in_848mags.txt`](../results_summary/plasmid6/plasmid6_in_848mags.txt) | 848 MAG 겹침 목록. 빈 파일이며 겹침 0 |
| [`plasmid6_mate_link_summary.tsv`](../results_summary/plasmid6/plasmid6_mate_link_summary.tsv) | plasmid contig별 mate 분류와 end/mid 쌍 수 |
| [`plasmid6_bin_links.tsv`](../results_summary/plasmid6/plasmid6_bin_links.tsv) | co-assembly MAG에 이어진 mate pair |
| [`plasmid6_bin_links_by_sample.tsv`](../results_summary/plasmid6/plasmid6_bin_links_by_sample.tsv) | 같은 연결의 시료별 쌍 수 |

## paired-end 숙주 확인 (2026-12-20–21)

여섯 contig는 비닝되지 않은 co-assembly plasmid이고, 848 MAG와의 겹침은 0이다. 40시료에서 mates 409, 같은 plasmid에 붙은 pair 7,079를 집계했다. 표 합 7,488 = 같은 plasmid 7,079 + mates 409이다.

시료마다 나온 zero alignment 경고는 header 없는 SAM을 세는 과정의 집계 오류이다. 매핑 실패로 읽지 않는다.

mates 409쌍의 분류는 아래와 같다.

| mate 분류 | 쌍 |
|---|---|
| 848 대표 MAG 밖의 contig | 343 |
| assembly에 매핑되지 않음 | 62 |
| 848 대표 MAG에 비닝됨 | 4 |

여기서 「848 대표 MAG 밖」은 848 대표 MAG에 배정되지 않은 contig이다. 분류학적으로 미분류라는 뜻이 아니다.

bowtie2에서 62쌍은 정렬 0회이다. 409쌍 가운데 136쌍(33.25%)은 두 번 이상 정렬되었다. 기본 출력은 위치 하나만 보고하므로, 반복 서열에서는 배정이 바뀔 수 있다.

### co-assembly MAG에 이어진 4쌍

연결된 bin은 모두 co-assembly bin이고, 각 1–2쌍, 시료는 하나이다.

| plasmid | 유전자 | MAG | 분류 | 쌍 | 시료 | 위치 |
|---|---|---|---|---|---|---|
| `k121_13120391` | `dfrA14` | `coasm_bin_01.1441` | *Erythrobacter ramosus* | 1 | 06GJ | end |
| `k121_32618939` | `str` | `coasm_bin_01.1350` | *Trichococcus flocculiformis* | 2 | 06GJ | mid |
| `k121_37530686` | `mrmA` | `coasm_bin_01.926` | *Streptococcus suis_AA* | 1 | 07GJ | end |

`aadA27`, `qac`, `floR`는 co-assembly MAG 연결이 0이다.

end/mid는 원형 plasmid contig 위의 위치이다. 시작점이 임의이므로 생물학적 말단이 아니다.

### 시료별 MAG는 이름으로는 연결되지 않는다

848 MAG 가운데 229개는 시료별 MAG이고, contig 이름이 `k141_...`이다. mate는 co-assembly에 매핑되었고, 그 contig 이름은 `k121_...`이다. 이름 대조로는 시료별 MAG를 연결할 수 없다. 연결된 bin이 모두 co-assembly bin인 것은 이 설계에서 나오는 결과이며, 시료별 MAG에 대한 반증이 아니다.

풍부도 상관이 앞선 시료별 MAG는 연결이 없다는 이유로 제외하지 않는다.

- *Moraxella_A* `06GJ_single_01_bin_01.52`
- *Acinetobacter bouvetii* `11CP_single_01_bin_01.105`

*Moraxella_A* 속의 co-assembly 대표 MAG는 없다. co-assembly MAG만 보면 *Acinetobacter* MAG 연결은 없다. 시료별 MAG는 이름 대조로 확인할 수 없으므로, *Acinetobacter* 전체가 연결되지 않았다고 적지 않는다.

### 848 대표 MAG 밖 contig와의 연결

더 많은 pair는 848 대표 MAG 밖 contig에 있다.

| plasmid | 상대 contig | 길이 | 쌍 | 비고 |
|---|---|---|---|---|
| `k121_13120391` | `k121_48054929` | 866 bp | 55 | |
| `k121_58767286` | `k121_39775241` | 5,408 bp | 34 | |
| `k121_13328450` | `k121_54734469` | 12,557 bp | 14 | 매핑되지 않은 mate 40 |
| `k121_52433084` | `k121_23275282` | 282 bp | 11 | 연결이 848 대표 MAG 밖 contig 37개에 퍼져 있다 |
| `k121_32618939` | — | — | 9 | 같은 plasmid가 아닌 mate |
| `k121_37530686` | — | — | 24 | 같은 plasmid가 아닌 mate |

co-assembly MAG paired-end 연결은 4쌍뿐이고, 숙주는 확인되지 않았다. paired-end 연결은 후보를 가리키며, 숙주를 확정하지 않는다.

아직 하지 않은 확인은 848 대표 MAG 밖에 연결된 contig 서열과 시료별 MAG 서열의 비교이다.

## 한계

- CoverM 기본 RPKM은 6 contig에 매핑된 read만 분모로 쓴다. 시료 간 비교에는 True Library RPKM을 쓴다.
- breadth가 높아도 숙주 MAG는 이 6 contig에 붙어 있지 않다. 848 MAG와의 겹침은 0이다.
- paired-end로 co-assembly MAG에 이어진 pair는 4쌍이다. 숙주는 확인되지 않았다.
- 시료별 MAG 229개는 contig 이름이 `k141`이라, co-assembly `k121`에 매핑된 mate와 이름으로 연결되지 않는다.
- 848 대표 MAG 밖 contig는 848 대표 MAG에 배정되지 않은 contig이다. 분류학적으로 미분류로 읽지 않는다.
- bowtie2 기본 출력은 다중 정렬에서 위치 하나만 보고한다.
- 지점별 n = 8이고 월이 반복된다. p와 q는 경향 확인용이다.
- 5 core AMR 합의 Friedman p = 0.0083은 탐색용이다.

관련 문서: [AMR·MGE](05_amr_mge.md), [MAG 풍부도](03_mag_abundance.md), [배경](00_project_background.md)
