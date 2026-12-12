> **목적:** PacBio full-length 16S, Metaxa2, SingleM, MAG abundance가 같은 군집 변화를 가리키는지 비교한다.  
> **현재 상태:** ⏳ 예정. PacBio 16S는 선행 자산으로 있고 Metaxa2는 실행 전이다.  
> **핵심 결과:** 교차검증 수치는 아직 없다.

[← README로 돌아가기](../README.md)

Shotgun 군집을 서로 다른 방법으로 다시 재어, 같은 시료에서 같은 방향이 나오는지를 본다. 비교 축은 PacBio full-length 16S, Metaxa2, SingleM이고, MAG abundance가 준비되면 SingleM과 MAG의 일치도 같은 표에 올린다.

## 이미 있는 축

- SingleM genus matrix와 군집 통계는 끝나 있다. [SingleM 군집](01_singlem_community.md)
- PacBio full-length 16S는 선행 분석 자산으로 있다. 배경 문서의 기타 선행 분석에 항목으로만 있고, 이 저장소에는 시료별 요약 표가 아직 없다. [배경](00_project_background.md)
- Metaxa2는 실행 전이다.
- MAG × sample matrix는 2026-11-23 CoverM으로 준비되었다. [MAG 풍부도](03_mag_abundance.md)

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

3가지 독립적인 community profiling 결과를 비교한다.


GeoA 통합 비교에도 PacBio 16S와 Metaxa2가 들어 있다. 그 목록은 [냄새 유전자](04_odor_genes.md) 17절에 있다.

전체 분석 흐름도의 community 가지는 [배경](00_project_background.md) 2절에 있다.

## 맞출 내용

세 profiling이 준비되면 같은 SampleID에서 다음을 본다.

- 주요 남세균 속(*Phormidium*, *Tychonema*, *Microcystis*, *Pseudanabaena*)의 계절·지점 패턴이 SingleM, Metaxa2, PacBio 16S에서 같은 방향인지
- SingleM 속 조성과 MAG abundance가 같은 taxon에서 같이 가는지
- 한 방법에서만 보이는 taxon이 있는지

교차검증 수치는 아직 없다. CoverM 행렬은 준비되었고, 남은 입구는 Metaxa2 run이다.

관련 문서: [배경](00_project_background.md), [SingleM](01_singlem_community.md), [MAG 풍부도](03_mag_abundance.md), [냄새 유전자](04_odor_genes.md)


