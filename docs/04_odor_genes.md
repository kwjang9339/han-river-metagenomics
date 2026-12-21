> **목적:** Geosmin synthase(`geoA`)와 2-MIB 유전자가 어느 MAG에 있는지를 찾아 생산 후보를 좁힌다.  
> **현재 상태:** ✅ 한강 2023 sa95 848 MAG의 mibS / geoA 전체 탐색 완료(2026-12-05).  
> **핵심 결과:** 대표 MAG `10GJ_single_01_bin_01.3` (HQ, 96.1% / 1.8%)의 완전 `mib` operon. Spearman ρ = 0.84–0.867, partial ρ = 0.696. 생산자 후보이며 발현·배양 확인은 없다. 848 MAG에서 남세균 `geoA`는 검출되지 않았다. AQU-03 `coasm_bin_01.1949`의 `geoA`–`cnb`는 생산 미확인(ρ = 0.21). Amplicon은 Phormidium 58.1%, Tychonema 28.9%.

[← README로 돌아가기](../README.md)

17절은 2026-11-08 README의 GeoA amplicon 원문이다. Shotgun 유전자 검색은 그 아래 2026-11-21 결과이다.

# 17. GeoA 분석과 통합

기존 GeoA amplicon 재분석에서는:

```text
Oscillatoriales    91.9%
Nostocales          4.3%
Kitasatosporales    3.8%
```

Genus level:

```text
Phormidium       58.1%
Tychonema        28.9%
Oscillatoria      4.9%
Streptomyces      3.8%
Aphanizomenon     3.6%
Dolichospermum    0.5%
Nostoc            0.2%
```

따라서 향후에는 각 SampleID에서:

```text
Geosmin concentration
        +
GeoA abundance
        +
Phormidium abundance
        +
Tychonema abundance
        +
SingleM abundance
        +
PacBio 16S
        +
Metaxa2
```

를 직접 비교한다.

---

# 2026-11-21 DIAMOND 검색

검색 대상은 co-assembly protein이다. T1 filter는 identity ≥ 40, qcov(query coverage) / scov(subject coverage) ≥ 70이다. 속 abundance와 냄새물질의 상관(보정 전은 14–15절이 [SingleM 문서](01_singlem_community.md)에, 보정 후는 그 문서의 2026-11-22 절에 있다)과 아래 유전자 hit는 서로 다른 증거이다.

## 2-MIB

2-MIB operon이 **MAG bin_01.2469**에 있다.

| 항목 | 값 |
|---|---|
| Taxonomy (bin) | *Pseudanabaena* |
| Completeness | 83.2% |
| Contamination | 4.5% |
| MIBS | identity 99.5%, *Pseudanabaena* sp. dqh15 |
| cnb | identity 99.6%, *P. foetida* |
| 2-MIB와의 partial rho | 0.649 (p = 0.0001; CoverM 이전 공동조립 bin 풍부도 기반 예비값) |

Completeness 83.2%, contamination 4.5%는 dRep 입력 기준(≥ 50 / ≤ 10) 안이다. HQ 기준(≥ 90 / ≤ 5)의 completeness에는 못 미친다. MIMAG 기준으로는 MQ이다. *(2026-11-24: 이 bin은 dRep 95% 클러스터 78_1에 속하고, 그 대표는 HQ MAG `10GJ_single_01_bin_01.3`이다. 아래 2026-11-24 절을 본다.)*

속 단위 *Pseudanabaena* partial rho ≈ 0.59와 이 MAG의 0.649는 다른 계산이다.

우선 검색한 다른 bin, 즉 JBAXSK01 bin과 *Microcystis* bin에서는 `mib` 후보가 나오지 않았다. 두 속은 군집 상관은 남아 있고, 이번 검색에서 유전자가 붙은 후보는 *Pseudanabaena* bin_01.2469이다.

GPPMT hit(identity 96–99%)은 어느 bin에도 들어가지 않은 contig에 있다. 이 contig의 coverage가 bin_01.2469와 같이 움직이면 같은 population에서 잘린 조각일 수 있다. *(2026-11-24: 같은 클러스터의 대표 MAG에서 GPPMT가 MIBS·cnb와 한 contig에 있는 것이 확인되었다.)*

## geoA

Raw hit의 다수는 Castellaniella reference에 붙었고, geraniol dehydrogenase로 보이는 위양성으로 판단했다. Reference를 `geoA_cyano_v2`로 바꾸는 중이다. 이 세트에는 *Phormidium*, *Tychonema*, *Dolichospermum ucrainicum*이 들어 있다.

지금 geosmin synthase로 볼 수 있는 hit는 *Streptomyces*형이고 identity는 약 56%이다. 그 안에 Chloroflexota bin이 포함된다.

17절 amplicon에서는 *Phormidium* 58.1%, *Tychonema* 28.9%가 대부분이다. Geosmin 생산자는 이 남세균 쪽에 있을 것으로 보고, `geoA_cyano_v2`로 다시 검색해 확인한다. *Streptomyces*형 hit와 Chloroflexota bin의 생산자 여부는 그 재검색 뒤에 판단한다.

*(2026-12-05: sa95 848 MAG 전체 탐색에서 남세균 `geoA`는 검출되지 않았다. Chloroflexota AQU-03의 `geoA`–`cnb`는 생산이 확인되지 않았다. 이 문단은 2026-11-21의 판단으로 두고, 수는 아래 2026-12-05 절을 본다.)*

Geosmin, 2-MIB, PO4-P의 단위와 LOQ, 0 처리는 [SingleM 문서](01_singlem_community.md)의 미해결 항목과 같다.

## 2026-11-08에 적었던 유전자 작업

아래 체크리스트는 그날의 계획이다. 오늘 상태는 위 절을 본다.

## Priority 6. GeoA

- [ ] `geoA` 정밀 DB
- [ ] GeoA Gene Atlas
- [ ] *Phormidium*
- [ ] *Tychonema*
- [ ] Geosmin concentration
- [ ] Community profile 통합

## Priority 7. 2-MIB functional gene

- [ ] `mibA`
- [ ] `mibB`
- [ ] Taxonomy
- [ ] Genomic context
- [ ] Environmental abundance

관련 문서: [SingleM 군집](01_singlem_community.md), [MAG·dRep](02_mag_drep.md), [MAG 풍부도](03_mag_abundance.md)

## 2026-11-24 2-MIB 갱신 (CoverM 기준)

| 항목 | 값 |
|---|---|
| 종 클러스터 | dRep 95% 78_1 (멤버 5, ANI 98.74–99.91) |
| 대표 MAG | `10GJ_single_01_bin_01.3`, completeness 96.11%, contamination 1.81% (HQ) |
| Operon | contig `k141_1098217`에 cnbA–GPPMT–MIBS–cnbB. HQ 멤버 `10UA_single_01_bin_01.16`의 `k141_1838957`에도 같은 배열 |
| Identity (vs 참조) | cnbA 100% (dqh15 AEK21531), GPPMT 99.7%, MIBS 99.5% (dqh15 AEK21533), cnbB 99.6–99.8% (*P. foetida* BEG79525) |
| 다른 후보 bin | `coasm_bin_01.3489`, `.843`, `.452`에는 MIB 유전자 없음 |
| 대표 MAG 풍부도 vs 2-MIB | Spearman ρ 0.867; partial ρ (Site + Month) 0.696, 월 내 순열 p = 0.0001; OLS β 0.95 (Site + Month 고정효과, 2-MIB 0은 최솟값의 절반을 가성값으로 처리; 처리 방식에 따라 β 1.00) |
| MIBS 유전자 풍부도 vs 2-MIB | partial ρ 0.649 (순열 p = 0.0001). MIBS 0인 시료 14개 |

해석상 주의:

- 같은 시기에 함께 증가한 다른 남세균 MAG도 비슷한 partial ρ를 보인다(예: *Cyanobium* `coasm_bin_01.452` 0.658, JBAXSK01 `10UA_single_01_bin_01.17` 0.539). 따라서 상관 자체는 이 MAG에 특이적이지 않고, 생산자 판단의 근거는 유전자 보유이다.
- 10월만 빼면 partial ρ 0.639 (n = 35), 10월과 2-MIB 0 시료를 함께 빼면 0.433 (n = 27)으로, 보정 후에는 경계 수준이다.
- 조립된 contig 전체(bin 여부 무관)에서 *Pseudanabaena*형 외의 MIBS는 검출되지 않았다. 조립되지 않은 저풍부 생산자는 배제할 수 없다.
- 측정 영양염(TN, TP, PO4-P, N:P), 수온, SS는 10월 증가를 설명하지 못했다. Chl-a는 연관이 있다(지점 통제 partial ρ 0.505, BH p 0.015; 단순 ρ 0.46, BH p 0.027).
- 2-MIB 0인 시료는 8개(UA·CP 4–6월, SB 4–5월)이고, MIBS read 0인 14개와는 별개이다. 단위·LOQ·0 처리 규칙은 문서에 없다.

## 2026-11-29 주간 보완 (잠정)

11/23–24의 통제 모델·유전자 탐색 숫자는 위 2026-11-24 절을 유지한다. 추가로, 대표 MAG 풍부도 vs 2-MIB의 LMM(site random + month) β = 0.81 (95% CI 0.48–1.15)이 같은 분석에 있다. 위 표의 OLS β = 0.95와 다른 모형이므로 바꿔 읽지 않는다. 두 값 모두 잠정이다.

다음으로 MIBS 탐색을 sa95 *Pseudanabaena* 6개 MAG로 넓힐지를 검토한다. 11/24에 이미 남조류 MAG 6개를 대상으로 탐색해 완전 오페론 2개(`10GJ_single_01_bin_01.3`, `10UA_single_01_bin_01.16`)를 확인했으므로, 대상이 겹치는지를 먼저 본다. `geoA` 재검색은 예정 그대로이다.

*(2026-12-05: mibS와 `geoA`를 sa95 848 MAG 전체에서 탐색했다. 아래 절을 본다.)*

## 2026-12-05 sa95 848 MAG mibS / geoA 전체 탐색

대상은 dRep `-sa 0.95` 대표 848 MAG이다. 한강 2023 자료의 핵심 탐색이며, 발현이나 배양으로 생산을 확인한 결과는 아니다. 지점 간 p값은 참고용이다.

### 2-MIB

*Pseudanabaena* MAG `10GJ_single_01_bin_01.3`(HQ, completeness 96.1%, contamination 1.8%)에서 완전한 `mib` operon(`cnbA`–GPPMT–MIBS–`cnbB`)이 확인되었다. 이 MAG는 dRep 95% 종 클러스터 78_1의 대표이다. 같은 배열의 멤버 MAG `10UA_single_01_bin_01.16`은 2026-11-24 절에 있다.

대표 MAG 풍부도와 2-MIB의 Spearman ρ = 0.84–0.867, Site + Month 보정 partial ρ = 0.696이다. 2026-11-24 표의 대표 MAG 풍부도 Spearman 점추정 0.867은 이 범위 안에 있다. 생산자 후보이며, 발현과 배양은 확인되지 않았다. 조립된 contig 전체에서 *Pseudanabaena*형 외의 MIBS는 검출되지 않았다. 조립되지 않은 저풍부 생산자는 배제할 수 없다. 상세 수치와 주의는 2026-11-24 절과 같다.

### Geosmin

848 MAG에서 남세균 `geoA`는 검출되지 않았다. *Dolichospermum*을 포함한다. 이 결과는 대표 MAG 검색의 범위이다.

Chloroflexota AQU-03 MAG `coasm_bin_01.1949`은 HQ이고 completeness 91.4%, contamination 1.8%이다. GTDB r226 분류는 `s__AQU-03 sp018969115`이고, GCA_018969115.1과의 ANI는 99.69%이다. 이 MAG에서 `geoA`–`cnb` gene island가 확인되었다. Geosmin synthase는 두 contig 조각에 나뉘어 있으며 합계 815 aa이다. GCA_018969115.1 대비 아미노산 동일성은 `geoA` 99.6%(718 aa), C-말단 136 aa에서 100%, `cnb` 99.4%(462 aa)이다. Paired-end link가 bin 배정을 지지한다. 두 도메인이 온전한 geosmin synthase 구조는 이 AQU-03 MAG에서만 확인되었다. eggNOG KO K10187은 CAIQIA01 `coasm_bin_01.1184`에도 있으나, KO 주석만으로 그 MAG를 확인된 geosmin 유전자로 두지 않는다. 상세는 [eggNOG](08_eggnog_848.md)에 있다.

Geosmin 생산은 확인되지 않았다. 이 MAG와 geosmin의 ρ = 0.21이다.

17절 amplicon 조성(*Phormidium* 58.1%, *Tychonema* 28.9%)은 대표 MAG의 `geoA` 검색과는 다른 자료이다.

관련 문서: [배경](00_project_background.md), [SingleM 군집](01_singlem_community.md), [MAG·dRep](02_mag_drep.md), [MAG 풍부도](03_mag_abundance.md)


