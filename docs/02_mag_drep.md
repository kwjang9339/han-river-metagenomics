> **목적:** Co-assembly와 시료별 assembly의 MAG를 품질로 거르고 dRep으로 종(95%)·균주(99%) 대표를 고른다.  
> **현재 상태:** ✅ 95% species 대표와 99% strain 대표 확정(2026-11-22). GTDB-Tk r226 분류 완료(2026-11-28). Assembly·매핑 QC 재검증 완료(2026-11-24–25).  
> **핵심 결과:** 입력 1,605개에서 95% 대표 848개 (HQ 174, MQ 674; co-assembly 619, 시료별 229), 99% 대표 1,075개 (HQ 182, MQ 893; co-assembly 640, 시료별 435). GTDB-Tk r226: 종 436, r226 미등록 종 후보 401, 새 속 후보 11.

[← README로 돌아가기](../README.md)

4절과 5절은 2026-11-08 README 원문이다. 5절의 “진행 중”은 그날의 상태이고, 95% run 결과는 원문 아래에 있다. 풍부도 행렬은 [03](03_mag_abundance.md)이다.

# 4. 기존 Genome-resolved 분석

## 4.1 Co-assembly

40개 시료 전체에 대한 최종 선택 assembly:

```text
total_assembly_megahit_0402_01
```

MEGAHIT 주요 설정:

```bash
--min-count 3
--k-list 31,41,51,61,71,81,91,101,111,121,131
--mem-flag 1
```

Assembly 결과:

| 항목 | 결과 |
|---|---:|
| Total length | 29.34 Gbp |
| Total contigs | 43.37 M |
| Longest contig | 582,015 bp |
| N50 | 792 bp |

---

# 5. dRep Representative MAG 구축

## 현재 상태

**진행 중이며 최종 결과 검증 필요**

*(2026-11-22: 95% ANI species 대표 848개가 확정되었다. 아래 “2026-11-22 dRep 95% 결과”를 본다. 99% run은 아직이다.)*

수집한 MAG:

```text
4,026 genomes
```

목표 quality filter:

```text
Completeness >= 50%
Contamination < 10%
```

Dereplication 기준:

```text
95% ANI → species-level representative MAG
99% ANI → strain-level representative MAG
```

CheckM 결과와 MAG 파일을 비교한 결과:

```text
MAG files           4,026
CheckM records      3,903
Missing records       123
```

따라서 **CheckM result가 없는 123 MAG는 임의로 representative MAG로 사용하지 않고 별도 QC가 필요하다.**

## 다음 확인 사항

- [ ] 95% ANI run 정상 종료 확인
- [ ] 99% ANI run 정상 종료 확인
- [ ] Representative genome 수 확인
- [ ] dRep clustering table 확인
- [ ] winner genome 품질 확인
- [ ] GTDB-Tk taxonomy와 연결
- [ ] 123개 QC 누락 MAG 처리

---

# 2026-11-22 dRep 95% 결과

5절의 “진행 중”은 2026-11-08 상태이다. Species-level run은 2026-11-22에 끝났다. Strain-level(`-sa 0.99`) run은 아직이다.

## Run

| 항목 | 값 |
|---|---|
| dRep | 4.0.3 |
| ANI | skani |
| primary threshold | `-pa 0.90` |
| secondary threshold | `-sa 0.95` (species) |
| 입력 품질 | completeness ≥ 50, contamination ≤ 10 |

5절에 적어 둔 수집 목표는 contamination < 10%였다. 이번 run의 입력 기준은 contamination ≤ 10이다.

## 입력과 대표

2026-10-16에 MAG 파일 4,026개를 모았고, CheckM 기록이 없는 123개는 대표로 쓰지 않도록 남겨 두었다. 이번 dRep 입력은 그 품질 기준을 통과한 **1,605개**이다. 4,026개에서 1,605개까지 어떤 MAG가 어느 단계에서 빠졌는지는 이 문서에 아직 없다. 123개와 1,605개의 대조표도 없다.

| 구분 | 수 |
|---|---:|
| 시료별 assembly | 889 |
| co-assembly | 716 |
| 입력 합계 | 1,605 |
| 입력 중 HQ (completeness ≥ 90, contamination ≤ 5) | 314 |
| species 대표 | 848 |
| primary cluster (`-pa 0.90`) | 804 |
| secondary cluster (`-sa 0.95`) | 848 |
| singleton | 611 (대표의 72%) |
| 대표 중 HQ | 174 |
| 대표 중 MQ | 674 |

HQ 174와 MQ 674의 합이 대표 848이다. 평균 completeness 77.6%, 평균 contamination 3.88%이다.

Co-assembly의 contig 통계(N50 792 bp 포함)는 4.1절에 있다. Contig가 짧아 read 기반 군집을 병행했고, 그 결과는 [SingleM](01_singlem_community.md)에 있다.

## 대표의 출신

| 출신 | 대표 수 |
|---|---:|
| co-assembly | 619 |
| 시료별 assembly | 229 |
| 합계 | 848 |

168개 cluster에는 co-assembly bin과 시료별 assembly bin이 함께 들어 있다. Co-assembly bin 둘이 같은 95% cluster에 들어간 경우는 없다. Co-assembly MAG는 이미 종 수준에서 서로 다르다.

시료별 assembly에서 온 대표 229개의 지점 분포는 다음과 같다.

| 지점 | 대표 수 |
|---|---:|
| CP | 66 |
| GJ | 51 |
| UA | 39 |
| P2 | 37 |
| SB | 36 |
| 합계 | 229 |

월별로는 4월이 42개로 가장 많고 7월이 14개로 가장 적다.

## Cluster의 의미

가장 큰 cluster는 구성원 21–28개이고, 지점 4–5곳과 5–7개월에 걸쳐 있다. 계절과 지점을 가로지르는 반복 taxon이다.

Cluster 63_1의 최소 pairwise ANI는 94.43%이다. Average linkage는 가까운 쌍을 연쇄로 묶으므로, cluster 안 최소 ANI가 secondary 기준 95%보다 조금 낮게 찍힐 수 있다. 63_1은 그 경우로 기록한다.

## 5절 확인 사항과 오늘 상태

| 2026-10-16에 적어 둔 항목 | 2026-11-22 (99% run 전 기록) |
|---|---|
| 95% ANI run 정상 종료 | 종료. 대표 848 |
| 99% ANI run 정상 종료 | 당시 아직. 이후 종료, 대표 1,075 (아래 2026-11-22 dRep 99% 결과) |
| Representative genome 수 | 848 |
| clustering table | 요약까지 정리. primary 804, secondary 848, singleton 611 |
| winner genome 품질 | 평균 completeness 77.6%, contamination 3.88%. HQ 174, MQ 674 |
| GTDB-Tk taxonomy와 연결 | 2026-11-28에 r226으로 완료. 아래 2026-11-28 절 |
| 123개 QC 누락 MAG | 1,605 입력과의 대조표는 아직 없다 |

99% 대표와 CoverM 행렬은 이후 완료되었다. 풍부도는 [MAG 풍부도](03_mag_abundance.md), 냄새 유전자가 붙은 bin은 [냄새 유전자](04_odor_genes.md), 대표 분류는 아래 2026-11-28 절을 본다.

관련 문서: [배경](00_project_background.md), [MAG 풍부도](03_mag_abundance.md), [냄새 유전자](04_odor_genes.md)

## 2026-11-22 dRep 99% 결과

입력은 95% run과 같은 1,605개, 파라미터 `-pa 0.90 -sa 0.99`(dRep 4.0.3, skani)이다. 로그 끝에 `dRep dereplicate finished`가 있어 정상 종료이다.

| 항목 | 값 |
|---|---:|
| 대표(winners) | 1,075 (95% 대비 +227) |
| 대표 중 HQ / MQ | 182 / 893 |
| 출신 co-assembly / 시료별 | 640 / 435 |
| 싱글톤 클러스터 | 872 |
| 95% 클러스터 중 2개 이상으로 나뉜 것 | 92 / 848 |

모든 99% 클러스터는 정확히 하나의 95% 클러스터 안에 들어가고, 95% 대표 848개는 모두 99% 대표로도 남았다. 대표 completeness 평균 76.1, contamination 평균 4.07이다.

위 표의 "99% ANI run 정상 종료: 아직"은 2026-11-22 이전 상태이다. GTDB-Tk는 아래 2026-11-28 절에서 닫혔다. 남은 일은 4,026 → 1,605 필터 과정 대조표와 마커 중복 경고 22개 MAG의 처리 방침이다.

## 2026-11-24–25 Assembly·매핑 QC 재검증

계획에 있던 `docs/assembly.md`는 이 저장소에 없다. assembly 통계와 매핑률은 이 문서에 둔다.

- 단일 조립 40개의 N50 중앙값 609 bp. 0402_01(공동조립) N50은 4.1절과 같이 792 bp. 단일 조립 중 07GJ가 가장 약하다(≥1 kb contig 125,486, N50 536).
- 0402_01 bowtie2 매핑 중앙값 80.0%(범위 48.3–88.5%). 지점 중앙값: GJ 69.1, CP 83.7, SB 82.8, UA 80.4, P2 78.8. 최저 6개 시료는 모두 GJ이고, 07GJ 48.3%가 최저이다.
- fastp 보존율 중앙값은 GJ 94.1%로 다른 지점과 같다(CP 94.1, SB 93.9, UA 93.7, P2 93.0). 보존율과 0402 매핑의 Spearman ρ=0.16 (p=0.33). 리드 QC만으로는 GJ 매핑 격차가 설명되지 않는다.
- 입력 MAG 품질 분포: HQ 314, MQ 1,291. 대표 completeness 중앙값 80.2, contamination 중앙값 3.45(앞서 적은 평균 77.6 / 3.88과 구분).
- Nonpareil v3.5.5(40시료): C 중앙값 0.52(0.37–0.64). 지점 중앙값 CP 0.593, SB 0.543, GJ 0.508, UA 0.506, P2 0.493. 07GJ C 0.368이 최저. C와 0402 매핑의 Spearman ρ=0.71 (p=2.3e-7). 두 값은 모두 군집 중복도를 반영하므로 서로 독립적인 근거가 아니다.

GJ 공동 조립체 매핑률 격차(중앙값 69.1% vs 전체 80.0%)는 원인 미해결이며, 한계로 기술하고 조사는 종료했다. 자세한 내용은 [MAG 풍부도](03_mag_abundance.md)에 있다.

## 2026-11-28 GTDB-Tk r226

사양: GTDB-Tk 2.4.1, 참조 r226, 입력은 sa95 대표 848개. 848개 모두 Bacteria로 분류되었다. 0402 기존 분류와의 충돌은 0이다.

| 구분 | 수 | 품질 |
|---|---:|---|
| 종 분류 | 436 | — |
| r226 미등록 종 후보 | 401 | HQ 66 / MQ 335 |
| 새 속 후보 (novel genus candidates) | 11 | HQ 2 / MQ 9, 모두 공동조립 bin |

상위 문: Pseudomonadota 269, Bacteroidota 221, Actinomycetota 105, Verrucomicrobiota 73, Planctomycetota 63, Cyanobacteriota 37. 남조류 속에는 Cyanobium 7, Pseudanabaena 6, Cyanobium_A 5, Vulcanococcus 4, Microcystis 1 등이 있다.

마커 중복 경고("markers with multiple hits")가 있는 MAG는 22개이다. `gtdbtk.bac120.summary.tsv` 경고열에서 확인했다. 로그는 경고가 있는 게놈을 25개로 기록하며, 여기에는 ANI radius 경고만 있는 경우도 포함된다. 22개의 처리 방침은 아직 정하지 않았다.

문 조성과 r226 미등록 종 후보 MAG의 풍부도 비율은 [MAG 풍부도](03_mag_abundance.md)에 있다.


