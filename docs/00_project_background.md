> **목적:** 질문, 시료 설계, 선행 분석, 가설, 재현 환경, 한강 연구 범위를 한 문서에 둔다.  
> **현재 상태:** 배경 서술은 2026-12-12 한강(북한강 수계) 범위에 맞추어 있다. 분석 완료 여부는 README 현황 표를 따른다.  
> **핵심 결과:** 한강 2023은 지점 5개 × 8개월 = 40개 시료(분석 완료, sa95 대표 MAG 848). AMR·MGE MAG 스크리닝은 2026-12-12에 검증했다. plasmid 6 contig CoverM과 848 MAG eggNOG 프로필은 2026-12-20에 반영했다. 황 확인, plasmid paired-end 숙주 확인, Metaxa2 SSU 분류는 2026-12-21에 반영했다. 파지와 read 수준 황/질소 대사는 예정.

[← README로 돌아가기](../README.md)

이 문서는 연구 배경, 시료, 방법 개요, 분석 자산과 향후 계획, 가설, 저장소 구성을 담는다. 분석 숫자의 현재 상태는 [README](../README.md)를 본다.

# 한강(북한강) 수계 Freshwater Metagenomics Project

> 한강(북한강 수계)의 담수 메타지놈을 분석한다. 2023년 북한강 40시료에서는 미생물 군집, 대표 유전체(MAG), 환경인자, Geosmin·2-MIB, AMR·MGE, MAG 기능 프로필을 분석했다. 파지와 read 수준 황·질소 대사는 예정이다.

---

아래 Latest Update는 **2026-11-08 스냅샷**이다. 완료 체크리스트, 예비 결과, 당시의 다음 작업이 그대로 있다. 그 이후 결과는 README와 [CHANGELOG](../CHANGELOG.md)의 2026-11-21 이후 항목, 특히 2026-12-12를 본다.

# 🔔 Latest Update

**최종 업데이트: 2026-11-08**

## 최근 완료한 작업

- [x] SingleM 분석 환경 및 GTDB reference metapackage 구축
- [x] 40개 shotgun metagenome 시료 SingleM profiling
- [x] 40개 시료별 SingleM taxonomy table 생성
- [x] 40개 시료별 Krona HTML 생성
- [x] SingleM 결과 통합 및 SampleID 정규화
- [x] 40개 환경 메타데이터와 SampleID 매칭
- [x] Phylum / Order / Genus / Species abundance matrix 생성
- [x] Alpha diversity 분석
- [x] Bray-Curtis 기반 PCoA / NMDS 분석
- [x] Location / Month 기반 PERMANOVA
- [x] RDA 및 NMDS envfit 분석
- [x] Geosmin-미생물 군집 상관분석
- [x] 2-MIB-미생물 군집 상관분석
- [x] SingleM downstream 분석용 reproducible Conda environment 구축

## 현재까지 주요 예비 결과

- **Month가 SingleM community variation의 42.1%를 설명**
- **Location이 28.4%를 설명**
- 따라서 현재 자료에서는 **지점 차이보다 계절 변화가 미생물 군집 구조를 더 크게 설명**
- 수온(Temperature)이 community structure와 가장 강한 환경적 연관성을 보임
- Geosmin은 전체 prokaryotic community structure와 상대적으로 약한 연관성을 보임
- 2-MIB는 Geosmin보다 훨씬 강한 community-level association을 보임
- *Microcystis*와 *Pseudanabaena*가 2-MIB와 강한 양의 상관관계를 보임
- 단, 2-MIB 관련 결과는 Month 및 Location 효과를 보정한 후 재검증 필요

## 바로 다음에 할 작업

1. 2-MIB와 *Microcystis* / *Pseudanabaena*의 관계에서 Month와 Location 효과 보정
2. PERMANOVA 결과에 대한 betadisper 결과 최종 확인
3. RDA 환경변수 간 multicollinearity 및 VIF 점검
4. Metaxa2를 이용한 shotgun rRNA profiling
5. dRep 95% / 99% ANI representative MAG 결과 확정
6. Representative MAG에 40개 시료 read 재매핑
7. SingleM / PacBio full-length 16S / Metaxa2 / MAG abundance 교차 검증
8. GeoA 결과와 SingleM community 결과 통합
9. Shotgun metagenome에서 `mibA` / `mibB` 직접 탐색

---

# 1. 연구 개요

본 프로젝트는 한강(북한강 수계)의 담수 메타지놈을 분석한다. 한강 2023 40시료에서는 shotgun metagenomics, PacBio full-length 16S rRNA sequencing, genome-resolved metagenomics와 환경 메타데이터로 미생물 군집과 대표 유전체(MAG)를 분석하고, **Geosmin과 2-MIB**의 유전자 후보를 좁혔다. AMR·MGE 스크리닝은 2026-12-12에 검증했다. 파지와 황·질소 대사는 예정이다.

## 샘플링 설계

### 한강 2023 (분석 완료)

- 수계: 북한강 5지점
- 기간: 2023년 4월 ~ 11월 (8개월)
- 지점:
  - GJ — 공지천
  - UA — 의암댐
  - CP — 청평댐
  - SB — 삼봉리
  - P2 — 팔당댐
- 매달 각 지점 1 sample
- 전체 시료 수: **5 × 8 = 40 samples**

이 40개 시료가 현재 문서의 군집, MAG, 냄새 유전자 수치의 모집단이다. 종 수준 대표 MAG는 dRep `-sa 0.95` 848개이다.

기능 주제 네 가지(AMR이 Priority 1, Geosmin·2-MIB, Phage, 황·질소 대사)는 한강 자료를 대상으로 한다. 상세는 3.3절과 [README](../README.md)에 있다.

## 환경 메타데이터

현재 40개 시료에 대해 다음 항목이 정리되어 있다.

- 수온
- pH
- 전기전도도
- DO
- SS
- TN
- TP
- TOC
- NH3-N
- NO3-N
- PO4-P
- Chl-a
- Geosmin
- 2-MIB
- Total plankton

---

# 2. 전체 분석 흐름

아래 흐름은 분석이 끝난 한강 2023 40시료이다. 기능 주제의 계획은 3.3절에 있다.

```mermaid
flowchart TD

    A[한강 수계 40개 shotgun metagenomes<br/>5개 지점 × 8개월]

    A --> B[Genome-resolved 분석]
    A --> C[Read-level community 분석]

    B --> B1[40개 시료 Co-assembly]
    B --> B2[40개 Individual assembly]

    B1 --> B3[MetaBAT2 / COMEBin Binning]
    B2 --> B3

    B3 --> B4[CheckM + GTDB-Tk]
    B4 --> B5[dRep 95% / 99% ANI]
    B5 --> B6[Representative MAG DB]
    B6 --> B7[Bowtie2 / CoverM Cross-mapping]
    B7 --> B8[MAG × Sample abundance matrix]

    C --> C1[PacBio Full-length 16S]
    C --> C2[SingleM]
    C --> C3[Metaxa2]

    C2 --> C4[SingleM abundance matrix]
    C3 --> C5[rRNA community matrix]

    C1 --> D[Community 통합 분석]
    C4 --> D
    C5 --> D
    B8 --> D

    D --> E[환경 메타데이터 결합]

    E --> E1[Alpha diversity]
    E --> E2[PCoA / NMDS]
    E --> E3[PERMANOVA]
    E --> E4[RDA / envfit]

    E --> F[맛·냄새 물질 분석]

    F --> F1[Geosmin]
    F --> F2[2-MIB]

    F1 --> G1[GeoA amplicon]
    F1 --> G2[GeoA Gene Atlas]
    F1 --> G3[Phormidium / Tychonema 검증]

    F2 --> H1[Month / Location 보정]
    F2 --> H2[mibA / mibB 탐색]
    F2 --> H3[Microcystis / Pseudanabaena 검증]
```

---

3절은 협업자를 위한 분석 자산과 계획이다. 완료 여부는 README 현황 표를 본다. 2026-11-08에 적었던 우선순위 원문은 18절에 그대로 있다.

# 3. 분석 자산과 계획

한강 2023 40시료를 기준으로, 선행 분석 자산, 구축·완료된 분석, 향후 분석 계획을 구분한다.

## 3.1 선행 분석 자산

프로젝트를 시작할 때 이미 확보되어 있던 주요 분석 자산은 다음과 같다.

### Sequencing 및 QC

- 40개 shotgun metagenome sequencing data
- QC 완료 read
- Sample별 paired FASTQ

### Assembly

- 40개 시료 MEGAHIT Co-assembly
- 40개 individual assembly
- 일부 MetaSPAdes assembly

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

### 기타 선행 분석

- Prodigal gene prediction
- eggNOG functional annotation
- geNomad virus/plasmid 분석
- PacBio full-length 16S 분석
- GeoA 관련 기존 amplicon 및 primer 분석 데이터

---

## 3.2 구축·완료된 분석

아래는 이 연구에서 구축했고, 한강 2023 40시료에 대해 완료한 분석이다.

### MAG dereplication 환경 구축

- 4,026 MAG 파일 수집
- dRep용 CheckM table 변환
- MAG filename과 CheckM 결과 매칭 확인
- dRep dependency 설치 및 환경 점검
- `Prodigal`
- `Mash`
- `MUMmer`
- `FastANI`
- `skani`
- dRep 분석 스크립트 구성 및 troubleshooting

### SingleM 분석

- SingleM 전용 Conda environment 구축
- SingleM v0.21.4 설치
- GTDB r232 기반 metapackage 설치
- 59 SingleM marker package 확인
- 40개 시료 batch processing script 작성
- 40개 시료 profiling 완료
- Sample별 Krona 생성
- SingleM 결과 통합
- Metadata SampleID와 연결

### SingleM downstream 분석

- `singlem_downstream` Conda environment 구축
- Python / R 분석 환경 구성
- Taxonomy parsing
- Abundance matrix 생성
- Alpha diversity
- Bray-Curtis distance
- PCoA
- NMDS
- PERMANOVA
- betadisper
- RDA
- NMDS envfit
- Geosmin correlation
- 2-MIB correlation
- 자동화 master script 구축

### 한강 2023에서 이어서 완료된 분석

수치는 각 문서에 있다.

- dRep 95% 종 대표 848, 99% 균주 대표 1,075. GTDB-Tk r226 분류(종 436, r226 미등록 종 후보 401, 새 속 후보 11). [MAG·dRep](02_mag_drep.md)
- CoverM 848 × 40. [MAG 풍부도](03_mag_abundance.md)
- 2-MIB: *Pseudanabaena* 대표 MAG의 완전 `mib` operon. 생산자 후보이며 발현·배양은 미확인이다. Geosmin: 848 MAG에서 남세균 `geoA`는 검출되지 않았다. Chloroflexota AQU-03의 `geoA`–`cnb`는 생산이 확인되지 않았다. [냄새 유전자](04_odor_genes.md)
- AMR·MGE: AMRFinderPlus로 848 MAG 단백질을 검색하고 geNomad로 MGE를 분류했다(2026-12-12). 비닝되지 않은 plasmid 6 contig의 40시료 True Library RPKM과 paired-end 숙주 확인은 [plasmid CoverM](07_plasmid6_coverm.md)에 있다. co-assembly MAG 연결은 4쌍이며 숙주는 확인되지 않았다. [AMR·MGE](05_amr_mge.md)
- eggNOG-mapper: sa95 848 MAG 기능 프로필. [eggNOG](08_eggnog_848.md)
- 황 확인: DIAMOND v2, Cys116, `sqr` 추가 참조, SOX·`dmdA`·`mddA`·`mtoX` 풍부도. [황 확인](09_sulfur_checks.md)
- Metaxa2 SSU: 2023년 40시료 분류. 교차검증은 예정. [rRNA 교차검증](05_rRNA_crossval.md)

---

## 3.3 향후 분석 계획

대상 자료는 한강 2023이다. 북한강 5지점 × 8개월, 40시료이고 기본분석은 완료되었다. sa95 대표 MAG는 848개이다. 지점은 공지천(GJ)과 북한강 본류 4지점이다. 본류 4지점은 댐호 3지점(UA·CP·P2) + 상류 전이구간 SB이다.

기능 주제는 네 가지이며, 한강 2023 자료를 대상으로 한다. 지점 간 p값은 참고용이다. 인과 주장은 하지 않는다.

### Priority 1. AMR (Antimicrobial Resistance)

한강 2023 sa95 대표 MAG 848개의 예측 단백질 2,263,632개를 AMRFinderPlus 4.2.7(DB `2026-10-29.1`, `--plus`)로 검색했다. geNomad v1.11.0으로 AMR contig와 비닝되지 않은 co-assembly plasmid를 분류했다. 수는 [AMR·MGE](05_amr_mge.md)에 있다. 지점 간 p값은 참고용이다. 인과 주장은 하지 않는다. 비닝되지 않은 plasmid 6개의 40시료 CoverM은 True Library RPKM으로 정리했다. paired-end로 co-assembly MAG에 이어진 pair는 4쌍이며, 숙주는 확인되지 않았다. [plasmid CoverM](07_plasmid6_coverm.md)

### 2. Geosmin과 2-MIB (휘발성 냄새 물질)

한강 2023의 핵심 탐색은 완료되었다. 수는 [냄새 유전자](04_odor_genes.md)의 2026-12-05 절에 있다. 2-MIB는 *Pseudanabaena* 대표 MAG의 완전 operon을 근거로 한 생산자 후보이며, 발현과 배양은 확인되지 않았다. 848 MAG에서 남세균 `geoA`는 검출되지 않았고, Chloroflexota AQU-03의 `geoA`–`cnb`는 geosmin과 ρ = 0.21이며 생산은 확인되지 않았다.

### 3. Phage (Virome / Phage)

예정. 한강 2023 MAG와 read에서 시작한다. AMR contig의 plasmid·virus 분류는 [AMR·MGE](05_amr_mge.md)에 있다. Virome 분석은 시작 전이다.

### 4. 황·질소 대사 (Sulfur / Nitrogen metabolism)

848 MAG의 eggNOG 마커는 [eggNOG](08_eggnog_848.md)에 있다. 암모니아 산화균, 메탄생성균, 황산염 환원균 마커는 848 대표 MAG 안에서 검출되지 않았다. 저풍부·비닝되지 않은 분획은 이 결과에 포함되지 않는다. 이미 끝난 황 확인은 [황 확인](09_sulfur_checks.md)에 있다. 황은 네 기능 주제 가운데 하나이며 현재 최우선 과제가 아니다. read 수준 대사 경로는 예정이다.

### 군집 교차검증

2023년 40시료 Metaxa2 SSU 분류는 끝났다. PacBio full-length 16S, SingleM, MAG 풍부도와의 교차검증은 예정이다. [rRNA 교차검증](05_rRNA_crossval.md)

---

18절과 19절은 2026-11-08 우선순위와 working hypothesis 원문이다. 체크박스는 그날의 목록으로 두었다. 현재 연구 범위와 우선순위는 README를 본다.

# 18. 다음 우선순위

이 절은 2026-11-08 목록이다. 현재 우선순위는 README의 연구 범위에 있다. AMR이 Priority 1이다.

## Priority 1. 현재 SingleM 통계 검증

- [ ] Month betadisper 확인
- [ ] Location betadisper 확인
- [ ] PERMANOVA 해석 확정
- [ ] RDA global significance 확인
- [ ] 환경변수 multicollinearity 확인
- [ ] VIF 계산

## Priority 2. 2-MIB confounding 제거

- [ ] Month 보정
- [ ] Location 보정
- [ ] Partial correlation
- [ ] adjusted regression model
- [ ] *Microcystis* 재검증
- [ ] *Pseudanabaena* 재검증

## Priority 3. Metaxa2

```text
SingleM
    +
Metaxa2
    +
PacBio full-length 16S
```

3가지 독립적인 community profiling 결과를 비교한다.

## Priority 4. dRep

- [ ] 95% ANI representative MAG
- [ ] 99% ANI representative MAG
- [ ] GTDB-Tk taxonomy 연결
- [ ] Representative FASTA DB 구축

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

## Priority 8. MGE / ARG

- [ ] Representative MAG ARG annotation
- [ ] Plasmid ARG
- [ ] MAG-plasmid linkage
- [ ] geNomad result integration

---

# 19. 현재 Working Hypothesis

## 전체 미생물 군집

```text
계절 변화
   ↓
수온 변화
   ↓
영양염 및 수질 변화
   ↓
Microbial community turnover
```

## Geosmin

```text
특정 producer population
        ↓
geoA
        ↓
Phormidium / Tychonema
        ↓
Geosmin
```

## 2-MIB

```text
계절 환경 변화
        ↓
Cyanobacteria 및 community 변화
        ↓
Microcystis / Pseudanabaena association
        ↓
2-MIB
```

단, 2-MIB 모델은 아직 **association hypothesis** 단계이며 Month/Location 보정 및 `mibA/mibB` 확인이 필요하다.


## 2026-11-22 갱신

군집 가설은 유지된다. Month가 Location보다 크고, Temperature의 envfit R² = 0.769이다. Month를 조건으로 둔 partial RDA의 adjusted R² = 0.285 (p = 0.001)이다. 변동 분할은 Month만 0.139, 공유 0.285, 환경만 0.151, 잔차 0.424이다. 환경 단독 분획이 남아 있어, 환경은 계절과 공유하는 변동 밖에서도 군집을 설명한다.

Geosmin은 군집 전체보다 특정 producer와 `geoA`로 설명하는 그림을 유지한다. GeoA amplicon에서 비율이 큰 속은 *Phormidium* 58.1%, *Tychonema* 28.9%이다. Shotgun `geoA` 확인은 reference를 고친 뒤에 한다.

2-MIB는 Month와 Location을 보정한 뒤에도 *Pseudanabaena* (partial rho ≈ 0.59), JBAXSK01 (≈ 0.56), *Microcystis* (≈ 0.39)와 양의 관계가 남았다. 유전자 쪽 가장 유력한 후보는 bin_01.2469 (*Pseudanabaena*)이다. 수는 [SingleM 군집](01_singlem_community.md)과 [냄새 유전자](04_odor_genes.md)에 있다.

## 2026-12-12 갱신

연구 범위는 한강(북한강 수계)이다. 한강 2023 40시료의 기본분석은 완료되었고, sa95 대표 MAG는 848개이다. 기능 주제는 AMR(Priority 1), Geosmin·2-MIB, Phage, 황·질소 대사이다. 상세는 3.3절과 README에 있다.

2-MIB는 한강 2023에서 *Pseudanabaena* 대표 MAG `10GJ_single_01_bin_01.3`의 완전 `mib` operon과 partial ρ = 0.696까지 좁혀져 있다. 생산자 후보이며 발현과 배양은 미확인이다. 속 단위 상관은 생산의 증거가 아니다. 2026-11-22에 적은 bin_01.2469는 같은 종 클러스터의 공동조립 멤버이다.

Geosmin은 848 MAG에서 남세균 `geoA`가 검출되지 않았다. *Dolichospermum*을 포함한다. Amplicon의 *Phormidium* 58.1%, *Tychonema* 28.9%는 위 2026-11-22 문단과 17절의 별도 자료이다. Chloroflexota AQU-03 MAG `coasm_bin_01.1949`의 `geoA`–`cnb` gene island는 geosmin과 ρ = 0.21이고, 생산은 확인되지 않았다. 수는 [냄새 유전자](04_odor_genes.md)의 2026-12-05 절에 있다.

AMR·MGE 스크리닝은 같은 날짜에 검증했다. 수는 [AMR·MGE](05_amr_mge.md)에 있다. 종까지 지정되지 않은 MAG는 r226 미등록 종 후보로 적는다.

지점 간 p값은 참고용이다. 인과 주장은 하지 않는다.

---

# 20. GitHub 저장소 구성 계획


2026-11-22에 문서 구성을 아래처럼 맞추었다. 이 날짜에 저장소에 들어 있는 파일은 `README.md`, `CHANGELOG.md`, 그리고 `docs/` 아래 markdown 여섯 개이다. `workflow/`, `config/`, `results_summary/`, `figures/`는 요약 파일만 두는 계획이고 아직 없다.

```text
han-river-metagenomics/
│
├── README.md                      # 첫 페이지. 요약, 현황, 연구 범위
├── CHANGELOG.md                   # 날짜별 진행 기록
│
├── docs/
│   ├── 00_project_background.md   # 배경, 시료, 방법 개요
│   ├── 01_singlem_community.md    # SingleM 군집
│   ├── 02_mag_drep.md             # MAG, dRep
│   ├── 03_mag_abundance.md        # CoverM, MAG × sample
│   ├── 04_odor_genes.md           # geoA, mib, GeoA amplicon
│   └── 05_rRNA_crossval.md        # PacBio 16S, Metaxa2
│
├── workflow/
│   ├── drep/
│   │   └── run_drep.sh
│   ├── singlem/
│   │   ├── run_singlem_all.sh
│   │   └── run_singlem_downstream.sh
│   ├── metaxa2/
│   ├── coverm/
│   └── functional_genes/
│
├── config/
│   └── singlem_downstream_environment.yml
│
├── results_summary/
│   ├── assembly_summary.tsv
│   ├── mag_summary.tsv
│   ├── singlem_summary.tsv
│   ├── permanova_summary.tsv
│   ├── rda_summary.tsv
│   └── odor_compound_summary.tsv
│
└── figures/
    ├── community_composition/
    ├── diversity/
    ├── environmental_association/
    └── geosmin_2mib/
```

`project_overview.md`, `assembly.md`, `mag_binning.md`, `singlem.md`, `singlem_downstream.md`, `geoa.md`, `mge_virome.md`, `future_work.md`라는 2026-11-08 계획 파일명은 위 번호 문서로 바꾸었다. 당시 트리는 바로 아래에 둔다.

### 2026-11-08에 적었던 트리

```text
han-river-metagenomics/
│
├── README.md
│
├── docs/
│   ├── project_overview.md
│   ├── assembly.md
│   ├── mag_binning.md
│   ├── singlem.md
│   ├── singlem_downstream.md
│   ├── geoa.md
│   ├── mge_virome.md
│   └── future_work.md
│
├── workflow/
│   ├── drep/
│   │   └── run_drep.sh
│   │
│   ├── singlem/
│   │   ├── run_singlem_all.sh
│   │   └── run_singlem_downstream.sh
│   │
│   ├── metaxa2/
│   ├── coverm/
│   └── functional_genes/
│
├── config/
│   └── singlem_downstream_environment.yml
│
├── results_summary/
│   ├── assembly_summary.tsv
│   ├── mag_summary.tsv
│   ├── singlem_summary.tsv
│   ├── permanova_summary.tsv
│   ├── rda_summary.tsv
│   └── odor_compound_summary.tsv
│
├── figures/
│   ├── community_composition/
│   ├── diversity/
│   ├── environmental_association/
│   └── geosmin_2mib/
│
└── CHANGELOG.md
```

FASTQ, BAM, assembly FASTA, 전체 MAG FASTA, GTDB/SingleM database 등 대용량 데이터는 GitHub에 올리지 않는다.

GitHub에는:

```text
분석 코드
환경 설정
README
요약 TSV/CSV
최종 figure
Methods 기록
```

위주로 관리한다.

---

# 21. 분석 환경 및 재현성

## Conda environments

```text
p2-GJ
singlem
singlem_downstream
```

## SingleM

```text
SingleM v0.21.4
Metapackage S6.5.0
GTDB r232
```

## 주요 분석 스크립트

```text
run_drep.sh
run_singlem_all.sh
run_singlem_downstream.sh
```

## Downstream 환경 재생성

```bash
conda env create \
  -f singlem_downstream_environment.yml
```

---

관련 문서: [SingleM](01_singlem_community.md), [MAG·dRep](02_mag_drep.md), [MAG 풍부도](03_mag_abundance.md), [냄새 유전자](04_odor_genes.md), [AMR·MGE](05_amr_mge.md), [rRNA 교차검증](05_rRNA_crossval.md), [진행 기록](../CHANGELOG.md)




