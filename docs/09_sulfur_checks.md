> **목적:** 2023년 북한강 40시료에서 이미 끝난 황 유전자 확인만 기록한다.  
> **현재 상태:** ✅ DIAMOND v2, Cys116 확인, `sqr` 추가 참조 확인, SOX·`dmdA`·`mddA`·`mtoX` 풍부도 확인을 수록했다. 황은 네 기능 주제 가운데 하나이며, 현재 최우선 과제가 아니다.  
> **핵심 결과:** `megL` 후보 161유전자 / 150 MAG, `sqr_supported` 39유전자 / 36 MAG. Cys116은 `megL`을 단독으로 가리지 않는다. 추가 `sqr` 참조의 `sqr_supported_extra` 21유전자는 판정 수이며, 확정 `sqr`가 아니다. VSC는 측정하지 않았다.

[← README로 돌아가기](../README.md)

대상은 2023년 북한강 5지점 × 8개월(4–11월) 40시료와 dRep `-sa 0.95` 대표 MAG 848개이다. 지점은 GJ(공지천)와 북한강 본류 4지점이다. 본류 4지점은 댐호 3지점(UA·CP·P2) + 상류 전이구간 SB이다. 영어로는 mainstem sites라고 적는다. 지점 간 비교는 경향 확인용이다. 인과 주장은 하지 않는다.

황 주제의 새 분석을 이 문서에서 제안하지 않는다. 이미 끝난 확인만 적는다.

# 황 유전자 확인

## DIAMOND v2 (2026-12-14)

대상 유전자는 1,597개이다. eggNOG 문서의 MAG 수는 MAG–KO 쌍이며, 여기의 유전자 수와 같지 않다. eggNOG의 `sqr` 213 MAG는 KO K17218이 있는 MAG 수이다. 아래 DIAMOND 판정은 그와 다른 집계이다.

### `megL` (K01761, 유전자 274)

| 판정 | 유전자 | MAG |
|---|---|---|
| `megL` 후보 | 161 | 150 |
| borderline | 66+2 | — |
| cystathionine family | 41 | — |
| no hit | 4 | — |

161 + 66 + 2 + 41 + 4 = 274이다.

### `sqr` (K17218, 유전자 296)

| 판정 | 유전자 | MAG | 읽는 법 |
|---|---|---|---|
| `sqr_supported` | 39 | 36 | |
| `sqr` 문턱은 넘었으나 `fccB`가 더 높음 | 8 | — | |
| `fccB_hit` | 104 | — | |
| unclass | 90 | — | 「판정 불가」이다. 「`sqr`가 아님」으로 읽지 않는다 |
| no_hit | 55 | — | |

39 + 8 + 104 + 90 + 55 = 296이다.

### 풍부도

아래는 GJ와 북한강 본류 4지점의 8개월 평균 raw relative abundance이다. eggNOG 문서의 MAG-mapped share와 다른 값이다.

| 집합 | MAG | GJ | 본류 4지점 | GJ가 더 높은 달 |
|---|---|---|---|---|
| `megL` 후보 | 150 | 6.30 | 7.56 | 0/8 |
| `sqr_supported` | 36 | 4.21 | 1.41 | 8/8 |

VSC는 측정하지 않았다. 위 값은 유전자 잠재력으로만 읽는다. 125-set와 67-set 비교는 순환이므로, GJ와 본류 4지점의 근거로 쓰지 않는다.

## Cys116 확인 (2026-12-20)

`call=cys116`인 유전자는 16개이다. 이 16개 가운데 `megL_candidate`는 5개, `cys_family`는 11개이다. Cys116은 `megL`을 단독으로 가리지 않는다.

표: [`cys116_check.tsv`](../results_summary/sulfur/cys116_check.tsv)

## `sqr` 추가 참조 (2026-12-20)

K17218 unclass 90유전자를 추가 세균 참조와 비교했다.

| 판정 | 유전자 | 읽는 법 |
|---|---|---|
| `sqr_supported_extra` | 21 | 판정 수이다. 확정 `sqr`가 아니다 |
| `fccB_extra` | 63 | 확정 `fccB`가 아니다 |
| `still_unclass` | 6 | 여전히 판정 불가 |

`sqr_supported_extra` 21개 가운데 14개는 추가 `sqr` 참조 identity가 60% 아래이다. 그중 하나는 약하다. `coasm_bin_01.2256__k121_50645965_1`의 추가 `sqr` pident는 31.1, qcov는 94.4, bitscore는 48.1이다. 20개나 21개를 확정 `sqr`로 적지 않는다.

`fccB_extra` 63개 가운데 38개는 `fccB` identity가 60% 아래이다. 63을 확정 `fccB`로 두지 않는다.

표: [`sqr_k17218_unclass_extra_refs.tsv`](../results_summary/sulfur/sqr_k17218_unclass_extra_refs.tsv)

## SOX · `dmdA` · `mddA` · `mtoX` 풍부도

아래 풍부도는 이미 확인한 값이다. eggNOG 문서의 SOX M00595 완전 79 MAG share(GJ 23.28%, 본류 4지점 14.11%)는 MAG-mapped read를 분모로 다시 닫은 값이다. 아래 GJ 13.97%와 본류 7.71%와 같은 통계량으로 바꾸어 읽지 않는다.

| 집합 | MAG | GJ | 본류 4지점 | GJ가 더 높은 달 | 비고 |
|---|---|---|---|---|---|
| SOX 완전 (`soxX`+`A`+`Y`+`Z`+`B`) | 79 | 13.97% | 7.71% | 7/8 | 10월은 GJ 5.05%, 본류 4지점 6.18% |
| `dmdA` | 20 | 1.21% | 2.04% | 0/8 | |
| `mddA` | 21 | 0.30% | 0.60% | 0/8 | |
| `mtoX` | 14 | 0.28% | 0.41% | 1/8 | |

VSC는 측정하지 않았다. 유전자 잠재력으로만 읽는다. 125-set와 67-set 비교는 GJ와 본류 4지점의 근거로 쓰지 않는다.

## 한계

- eggNOG MAG 수와 DIAMOND 유전자 수는 다른 집계이다.
- K17218 unclass 90은 판정 불가이다.
- `sqr_supported_extra` 21과 `fccB_extra` 63은 판정 수이다. 확정 배정이 아니다.
- Cys116만으로 `megL`을 확인했다고 두지 않는다.
- VSC 측정이 없으므로 휘발성 황 화합물 생산으로 읽지 않는다.
- 125-set와 67-set는 순환 비교이다.

관련 문서: [eggNOG](08_eggnog_848.md), [MAG 풍부도](03_mag_abundance.md), [배경](00_project_background.md)
