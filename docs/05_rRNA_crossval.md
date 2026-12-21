> **목적:** PacBio full-length 16S, Metaxa2, SingleM, MAG abundance가 같은 군집 변화를 가리키는지 비교한다.  
> **현재 상태:** 🔄 2023년 40시료 Metaxa2 SSU 분류는 끝났다. PacBio 16S · SingleM · MAG와의 교차검증은 예정이다.  
> **핵심 결과:** 분류된 SSU read는 시료당 18,230–49,883이다. 분류된 SSU 안의 닫힌 비율 8개월 평균에서 bacteria는 GJ 70.39%, 북한강 본류 4지점 평균 56.45%이다. 기술 통계이며, 지점당 월 1시료이다.

[← README로 돌아가기](../README.md)

Shotgun 군집을 서로 다른 방법으로 다시 재어, 같은 시료에서 같은 방향이 나오는지를 본다. 비교 축은 PacBio full-length 16S, Metaxa2, SingleM이고, MAG abundance와의 일치도 같은 표에 올린다. 대상은 2023년 북한강 5지점 × 8개월(4–11월) 40시료이다. 지점은 GJ(공지천)와 북한강 본류 4지점이다. 본류 4지점은 댐호 3지점(UA·CP·P2) + 상류 전이구간 SB이다. 지점당 월별 시료는 1개이다. 아래 비율은 기술 통계이다.

## 이미 있는 축

- SingleM genus matrix와 군집 통계는 끝나 있다. [SingleM 군집](01_singlem_community.md)
- PacBio full-length 16S는 선행 분석 자산으로 있다. 배경 문서의 기타 선행 분석에 항목으로만 있고, 이 저장소에는 시료별 요약 표가 아직 없다. [배경](00_project_background.md)
- Metaxa2 SSU 분류는 2023년 40시료에서 끝났다. 아래 절을 본다.
- MAG × sample matrix는 2026-11-23 CoverM으로 준비되었다. [MAG 풍부도](03_mag_abundance.md)

## 2023 Metaxa2 SSU

40시료를 모두 처리했다. 분류된 SSU read는 시료당 18,230–49,883이다.

분류된 SSU read 안에서 닫은 비율의 8개월 평균이다.

| 구분 | bacteria | eukaryote | chloroplast | mitochondria | archaea |
|---|---|---|---|---|---|
| GJ | 70.39% | 16.56% | 9.83% | 0.57% | 0.09% |
| 본류 4지점 평균 | 56.45% | 22.04% | 16.96% | 0.88% | 0.03% |

6–9월 GJ의 bacteria는 83.1–93.6%이다. 같은 달 본류 4지점의 월평균 bacteria는 50.4–60.1%이다.

10월 GJ는 bacteria 33.4%, eukaryote 42.7%, chloroplast 20.3%이다.

이 절은 분류된 SSU의 조성이다. SingleM 속 조성, PacBio 16S, MAG 풍부도와의 교차검증 수치는 아직 없다.

## 2026-11-08에 적었던 계획

### Community analysis

- [ ] Metaxa2
- [ ] SingleM / Metaxa2 / PacBio 16S 교차 검증
- [ ] 주요 freshwater taxa 계절성 분석


## Priority 3. Metaxa2

```text
SingleM
    +
Metaxa2
    +
PacBio full-length 16S
```

3가지 독립적인 community profiling 결과를 비교한다. Metaxa2 SSU 분류는 위에 있다. 교차검증은 남아 있다.


GeoA 통합 비교에도 PacBio 16S와 Metaxa2가 들어 있다. 그 목록은 [냄새 유전자](04_odor_genes.md) 17절에 있다.

전체 분석 흐름도의 community 가지는 [배경](00_project_background.md) 2절에 있다.

## 맞출 내용

세 profiling이 준비되면 같은 SampleID에서 다음을 본다.

- 주요 남세균 속(*Phormidium*, *Tychonema*, *Microcystis*, *Pseudanabaena*)의 계절·지점 패턴이 SingleM, Metaxa2, PacBio 16S에서 같은 방향인지
- SingleM 속 조성과 MAG abundance가 같은 taxon에서 같이 가는지
- 한 방법에서만 보이는 taxon이 있는지

교차검증 수치는 아직 없다. CoverM 행렬과 Metaxa2 SSU 분류는 있다.

관련 문서: [배경](00_project_background.md), [SingleM](01_singlem_community.md), [MAG 풍부도](03_mag_abundance.md), [냄새 유전자](04_odor_genes.md)
