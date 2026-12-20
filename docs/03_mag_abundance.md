> **목적:** 대표 MAG의 시료별 풍부도를 CoverM으로 계산해 MAG × sample matrix를 만든다.  
> **현재 상태:** ✅ 95% 대표 848개 × 40시료 CoverM 행렬 완료(2026-11-23). GTDB-Tk r226 조성은 2026-11-28 잠정. 매핑률 격차 조사는 2026-11-29에 종료(원인 미해결, 한계로 기술).  
> **핵심 결과:** 시료별 매핑률 44.15–70.05% (평균 55.48%). GJ 지점 중앙값 59.4%(타 지점 53.0–56.3%; 평균 59.00%와 구분). MAG 기준 PERMANOVA Month R² 0.486, Location R² 0.291, SingleM과 Mantel ρ = 0.945. GJ는 공동 조립체 매핑률이 낮았고(중앙값 69.1% vs 전체 80.0%) 원인은 미해결이다. 다만 sa95 MAG 매핑률은 GJ가 다른 지점보다 낮지 않아(중앙값 59.4% vs 53.0–56.3%), MAG 풍부도 비교에서 GJ가 불리하게 정량되었다는 근거는 없다.

[← README로 돌아가기](../README.md)

대표 MAG가 시료 40개에 얼마나 있는지를 담는 행렬이 이 문서의 목표이다. 행렬이 있어야 냄새물질, 환경인자, SingleM 속 조성과 MAG를 같은 시료 축에서 비교할 수 있다.

## 현재 있는 것

선행 분석에 co-assembly bin abundance가 있고, 통합 테이블에 시료별 abundance 열이 있다. 배경 문서에 적힌 해당 서술은 아래와 같다.

### MAG reconstruction

- MetaBAT2 및/또는 COMEBin 결과
- CheckM 결과
- GTDB-Tk taxonomy 결과
- Co-assembly bin abundance 결과

### 기존 통합 테이블

`bin_table_combo`에서:

- Bin ID
- 시료별 abundance
- Completeness
- Contamination
- Strain heterogeneity
- GTDB-Tk classification
- ANI 관련 정보

등을 확인 가능하다.


이 표는 co-assembly bin의 기존 abundance이다. 2026-11-22에 확정한 species 대표 848개의 CoverM 행렬과는 다른 표이다.

## 2026-11-08에 적었던 계획

## Priority 5. MAG abundance

```text
Representative MAG
        +
40 sample reads
        ↓
Bowtie2 / CoverM
        ↓
MAG × sample abundance
```


같은 날짜의 MAG 작업 목록에는 다음이 있었다.

### MAG analysis

- [ ] dRep 95% ANI 결과 확정
- [ ] dRep 99% ANI 결과 확정
- [ ] representative MAG taxonomy 확인
- [ ] representative MAG FASTA DB 구축
- [ ] Bowtie2 / CoverM read recruitment
- [ ] MAG × sample abundance matrix 구축


dRep 95% 대표 수는 그 뒤 확정되었다. 99% run, CoverM, GTDB-Tk는 이후 완료되었다. 대표 집합과 분류는 [MAG·dRep](02_mag_drep.md)에 있다.

## 다음에 계산할 것

Species 대표 848개에 40개 시료의 read를 올려 CoverM relative abundance를 구하고, MAG × sample matrix로 저장한다. Strain-level 대표(`dRep -sa 0.99`)가 나오면 그 집합의 abundance는 별도 행렬로 둔다. Taxonomy는 GTDB-Tk로 대표에 붙인 뒤 행렬과 합친다.

2-MIB와 MAG의 상관은 일부 후보에서 이미 있다. bin_01.2469의 partial rho = 0.649 (p = 0.0001)는 [냄새 유전자](04_odor_genes.md)에 있다. 그 값은 후보 bin에 대한 결과이고, 848개 전체 행렬을 대신하지 않는다.

관련 문서: [배경](00_project_background.md), [dRep](02_mag_drep.md), [냄새 유전자](04_odor_genes.md), [rRNA 교차검증](05_rRNA_crossval.md)

## 2026-11-23 CoverM 결과

명령: `coverm genome -1 R1 -2 R2 --genome-fasta-directory dRep_sa95/dereplicated_genomes -x fa -m relative_abundance mean covered_fraction count --min-covered-fraction 0 -t 32` (CoverM 0.8.0, strobealign 0.20.0, samtools 1.25). 40시료와 848개 게놈이 모두 행렬에 있고, 오류·경고는 없었다.

| 항목 | 값 |
|---|---|
| 시료별 매핑률 | 44.15–70.05%, 평균 55.48% (SD 4.76). 가장 낮은 시료 10GJ 44.15% |
| PERMANOVA (marginal, 9,999 perm) | Month R² 0.486 (F 8.73), Location R² 0.291 (F 9.15), 둘 다 p = 0.0001 |
| betadisper | Location p = 0.875, Month p = 0.997 |
| SingleM 속 Bray-Curtis와 Mantel | ρ = 0.945, p = 0.0001 |

상대 풍부도는 CoverM 값 그대로(분모에 unmapped 포함)이고, 군집 거리만 848개 합이 100%가 되도록 재정규화했다. 대표 848개의 GTDB-Tk r226은 2026-11-28에 붙였다([MAG·dRep](02_mag_drep.md)).

위의 "2-MIB와 MAG의 상관" 문단(bin_01.2469, 0.649)은 CoverM 이전 공동조립 bin 풍부도로 계산한 예비값이다. CoverM 기준 값은 [냄새 유전자](04_odor_genes.md)의 2026-11-24 절에 있다.

지점별 sa95 MAG 매핑률은 **중앙값**으로 적으면 GJ 59.4%, SB 56.3%, CP 55.3%, UA 53.2%, P2 53.0%이다(타 지점 중앙값 범위 53.0–56.3%). 지점 평균 GJ 59.00%와 구분한다. 0402_01 bowtie2에서는 GJ가 최저(중앙값 69.1%)인데, sa95 CoverM에서는 최고이다. 대표 MAG에 단일 조립 MAG가 포함된 것과 관련있을 수 있다(가설). 이유는 아직 모른다. 두 관찰을 인과로 잇지 않는다.

## 2026-11-28 GTDB-Tk 조성 (잠정)

CoverM 상대 풍부도를 MAG 분류와 합친 문 조성(매핑된 리드 기준 재정규화, 지점 평균): GJ는 Pseudomonadota 51.5%, Bacteroidota 25.5%, Verrucomicrobiota 4.7%이다. 타 지점은 Pseudomonadota 30.6–36.0%, Verrucomicrobiota 12.4–18.6%이다. r226 미등록 종 후보 MAG의 풍부도 비율(지점 중앙값)은 GJ 53.3%, 타 지점 39.9–42.2%이다. 지점 간 p값(Kruskal–Wallis 등)은 참고용이다(반복측정, 지점별 n=8, 대조 n=2).

(a) "GJ는 북한강 본류 4지점과 군집이 다르고 r226 미등록 Limnohabitans 계열이 우점한다"와 (b) "GJ 리드는 0402_01 공동조립에 덜 매핑된다"는 따로 적고 잇지 않는다. GJ의 sa95 MAG 매핑이 오히려 최고인 사실(위 중앙값)을 함께 둔다.

## 한계 (2026-11-29 확정, 매핑률 조사 종료)

GJ는 공동 조립체 매핑률이 낮았고(중앙값 69.1% vs 전체 80.0%) 원인은 미해결이다. 다만 sa95 MAG 매핑률은 GJ가 다른 지점보다 낮지 않아(중앙값 59.4% vs 53.0–56.3%), MAG 풍부도 비교에서 GJ가 불리하게 정량되었다는 근거는 없다.

출처: 0402_01 매핑표(`mapping_rates_40.tsv`), sa95 CoverM 시료별 매핑표(`per_sample_mapping_stats.tsv`, `pct_reads_mapped_log`). local 대 end-to-end 비교와 Nonpareil 결과는 아래 보충 기록으로만 둔다. 매핑률 관련 추가 분석은 하지 않는다.

## 보충 기록: 0402_01 매핑률 격차 조사 (종료)

아래는 조사를 닫기 전에 모은 세부 실험이다. 본 분석의 한계는 위 두 문장으로 적는다.

### bowtie2 비-properly-paired fq의 정의

04GJ/08GJ/08CP에서 이 fq의 쌍 수는 전체 쌍 − properly paired 쌍과 일치했다. 즉 **짝지어 정렬되지 않은 쌍(properly paired가 아닌 모든 쌍)**이다. 구성은 두 리드 모두 미매핑 71.9/73.7/59.0%, 한쪽만 미매핑 10.4/9.8/10.9%, 둘 다 매핑됐으나 비-concordant 17.7/16.5/30.1%이다. Methods에서는 "bowtie2 비-properly-paired fq"로 쓴다. **이 fq의 조성은 0402_01에 없는 서열의 조성이 아니다.** SingleM 숫자는 [SingleM 군집](01_singlem_community.md)의 2026-11-28 절에 있다.

### 같은 fq의 CoverM 재매핑 (strobealign)

GJ 재매핑률 37.9–58.3%(중앙값 52.1%), 08CP 48.1%, 08UA 44.6%. 공동조립 bin으로 간 비율은 28.4–41.9%, GJ 단일 조립 bin은 2.4–7.0%(대조 2.5–2.6%)이다. "공동조립 bin에 재매핑되었다 = 이미 0402_01에 있던 같은 서열에 붙었다"는 가설이다. bowtie2와 strobealign, CoverM identity 필터 차이가 섞여 있다.

### local vs end-to-end 비교

가설 두 가지를 열어 두었다. 설명 1은 bowtie2 end-to-end `--very-sensitive`의 엄격성 때문에 0402_01에 있는 서열인데도 GJ 리드가 덜 붙었다는 것이다. GJ 고유 서열 가설(미확인)은 0402_01에는 없고 GJ 단일 조립에만 있는 서열이라는 설명이다. 판별은 같은 0402_01 인덱스에 QC를 마친 원본 리드를 `--very-sensitive`와 `--very-sensitive-local`로 정렬해, GJ 3개 vs CP 2개(07CP·08CP), 200만 쌍(seed 42; GJ는 04·07·08GJ)의 상승폭을 비교하는 것이었다. 사전 기준은 local에서 GJ 상승폭이 CP보다 5%p 이상 크면 설명 1을 지지하는 것이었다. overall만 보지 않고 concordant(짝이 맞게 붙은) 비율도 함께 보았다.

| 구분 | overall 상승 | concordant 상승 | local 이후에도 안 붙은 비율 |
|---|---|---|---|
| GJ 평균 | +8.4%p | +10.9%p | 04GJ 22.2%, 07GJ 40.1%, 08GJ 24.3% |
| CP 평균 | +4.5%p | +8.2%p | 07CP 14.6%, 08CP 11.0% |
| 차이 | 3.9%p | 2.8%p | — |

둘 다 사전 기준 5%p에 못 미치므로 설명 1은 지지되지 않는다. local로 바꿔도 GJ는 59.9–77.8%로, CP(85.4–89.0%)보다 10–25%p 낮게 남는다. GJ 단일 조립 bin 몫도 4–7%라 GJ 고유 서열 가설만으로도 부족하고, 그 가설은 미확인이다. 재매핑이 주로 공동조립 bin으로 간 CoverM 결과와는 긴장이 있다. 시료 수는 GJ 3개 vs CP 2개(07CP·08CP), 200만 쌍이라 가설 수준이다.

커버리지로 일부는 설명되지만(Nonpareil C와 0402_01 매핑 ρ=0.71, 40시료), C를 보정해도 GJ가 11.5%p 낮게 남는다(선형모형 매핑~C+GJ, Nonpareil 요약표 `20261128_hanriver_nonpareil_summary_40.tsv`). 원인 자체는 미해결이며, 조사는 2026-11-29에 종료했다.


