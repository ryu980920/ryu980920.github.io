---
layout: default
title: "28 nm FD-SOI SPAD의 공정 모델링과 활성영역 ATP 개선 | Yongseong Ryu"
---

[← 포트폴리오 홈](../) · [전체 프로젝트](../projects/)

# 28 nm FD-SOI SPAD의 공정 모델링과 활성영역 ATP 개선

940 nm dToF용 SPAD 공동연구에서 **유용성이 담당한 공정 구현과 전기 TCAD 분석**을 정리했다. 공통 Sentaurus Structure Editor(SDE) 기준의 도핑 분포를 SProcess로 구현한 뒤, 기준 구조에서 애노드 아래에 집중되던 애벌랜치 트리거 확률(ATP)을 활성영역에서 어떻게 높일 수 있는지 검토했다.

| 항목 | 내용 |
| --- | --- |
| 기간 | 2026.08–2026.12 |
| 프로젝트 | 숭실대학교 공학지식및실무 · 2026 Chip Master Project |
| 담당 | 유용성 · 공정 덱 구현, PW/DNW 주입 조건 탐색, 메시·전기 해석 연동, 전계·캐리어·ATP 추출 |
| 공통 기준 | 주상현·유용성 공동연구의 문헌 기반 28 nm FD-SOI SPAD |
| 도구 | Sentaurus Workbench, SDE, SProcess, SNMesh, SDevice, SVisualPy |
| 평가 범위 | 2D 축대칭 전기 TCAD · 300 K |

- **공정 재현** · SDE 대비 P0의 PW/DNW 접합은 4.7 nm 깊어졌다.
- **문제 발견** · 깊이 180 nm에서 두 기준 구조의 애노드 축 ATP는 약 27%였고, STI2–STI3 사이의 대표 활성 지점에서는 두 구조 모두 10⁻¹⁰% 미만이었다.
- **공정 재설계** · DNW Trim을 바꾼 세 조건에서 ATP를 비교했다. 같은 대표 활성 좌표와 정규화 바이어스에서 깊이 180 nm의 ATP는 **LL 10.498%, HH 24.067%, HL 25.146%**였다.

[초기 SProcess 구현](#process) · [전기 해석](#electrical) · [ATP 저하 진단](#diagnosis) · [DNW Trim 비교](#trim) · [HL 심층 분석](#mechanism) · [결론과 자료](#conclusion)

## 1. 초기 SProcess 구현
{: #process}

### 공통 구조와 평가 좌표

Gao et al.의 28 nm FD-SOI SPAD를 참고한 공통 기준 구조에서, 벌크 Si의 **P-well(PW)과 Deep N-well(DNW) 접합**이 증배 영역을 형성한다. 공정 모델은 상부 Si 7 nm, BOX 25 nm 및 STI1–STI7을 포함한다. STI2–STI4는 활성영역에 놓이고 STI5는 PW 가장자리에 위치한다. 좌표는 STI1 바닥의 Si 계면을 **z = 0**, 기판 쪽을 +z로 정의했다. 반경 r = 0은 애노드 축, r = 4.6875 µm는 STI2와 STI3 사이의 대표 활성 위치, r = 12.5 µm는 PW 가장자리다.

<figure class="tcaid-figure">
  <a href="images/report-fig01.jpg"><img src="images/report-fig01.jpg" alt="SDE 기준과 SProcess P0의 전체 단면 순활성 도핑 지도" width="1878" height="1153" loading="lazy" style="max-height:none;background:#fff"></a>
  <figcaption><strong>Fig. 1.</strong> SDE의 해석적 기준 도핑과 SProcess P0의 순활성 도핑 단면. 좌우 대칭은 단면을 읽기 위한 표시이며, 전기 해석은 r ≥ 0인 축대칭 영역에서 수행했다.</figcaption>
</figure>

### SOI·STI 형성부터 전극 정의까지

1. **공통 시작 구조** · p형 Si 기판 위에 SOI 스택을 정의했다. STI를 비등방 식각하고 산화막으로 채운 뒤 1,000 °C에서 20분 치밀화했다. 동일 구조를 이후 공정 조건들에 사용했다.
2. **웰 형성** · 인(P)으로 DNW와 캐소드 N-well을, 붕소(B)로 활성 PW와 기판 접촉 PW를 형성했다. 공통 웰 RTA는 1,050 °C에서 30초였다.
3. **접촉 형성** · 접촉 위치의 상부 Si와 BOX를 국부 제거했다. 애노드 및 기판 접촉 P⁺ 영역에 B를 5 keV, 8.21 × 10¹³ cm⁻²로 주입하고 1,050 °C에서 1.5초 활성화한 뒤 애노드·캐소드·기판 전극을 정의했다.

### Single DNW에서 Triple DNW·PW로

| 단계 | 확인한 문제와 다음 설계에 반영한 내용 |
| --- | --- |
| **공통 RTA 검토** | 초기 발표의 4개 RTA 비교에서 접합 깊이 차이는 최대 5.68 nm였다. 검토한 구간에서는 주입 에너지와 선량을 중심으로 프로파일을 보정하고 공통 RTA를 1,050 °C, 30초로 고정했다. |
| **Single DNW** | 단일 인 주입으로 피크 깊이·농도·접합 근처와 깊은 쪽의 분포를 함께 맞추기 어려웠다. Main과 저에너지 Trim을 나눠 접합 쪽 농도를 별도로 조절했다. |
| **Dual DNW** | Main·Trim 조정으로 공정 변수를 나눴으나 깊은 쪽 분포가 남았다. 고에너지 Deep을 추가해 기판 방향 분포를 조절했다. |
| **Triple DNW** | Main·Trim·Deep의 에너지와 선량으로 주 분포, 접합 근처, 깊은 쪽의 오차를 함께 비교했다. |
| **Dual PW → Triple PW** | 두 주입으로 얕은 피크를 맞추는 과정에서 중간 깊이의 B 농도가 부족했다. Mid를 추가해 Shallow·Mid·Deep 역할을 나눴다. |

**DOE에서 다음 공정으로 넘어간 판단** · 초기 단일 DNW Latin hypercube sampling(LHS) 250조건에서 가장 넓은 DNW의 등가 σ는 **279.7 nm**였다. SDE 목표 **380.6 nm**와의 차이를 근거로 Dual을 도입했다. 이후 Triple DNW 27조건에서는 SDE 원본 PLX와 깊이별 농도를 대조해 1.4–1.8 µm의 tail 균형이 양호한 **Case 15**를 PW 보정용 시작점으로 골랐다. Triple PW의 Mid 주입 18조건에서는 중간 깊이 농도가 보강되는 동시에 높은 선량에서 shoulder가 나타나, 피크와 접합 방향 농도를 함께 보며 후속 조건을 정했다. [단일 DNW 250조건](https://github.com/jujushmaterial/2026-chip-master-project-record/blob/main/members/ryu980920/timeline/2026-09/2026-09-24.md) · [Triple DNW 후보 선정](https://github.com/jujushmaterial/2026-chip-master-project-record/blob/main/members/ryu980920/timeline/2026-10/2026-10-15-1.md) · [Triple PW 보정](https://github.com/jujushmaterial/2026-chip-master-project-record/blob/main/members/ryu980920/timeline/2026-10/2026-10-21.md)

**최종 P0의 활성 웰 주입 입력** · 다음 수치는 최종 보고서 Table I의 TCAD 공정 입력값이다.

| 웰 | 주입 | 에너지 | 명목 선량 (×10¹² cm⁻²) |
| --- | --- | ---: | ---: |
| DNW (P) | Main | 955 keV | 15.00 |
| DNW (P) | Trim | 550 keV | 7.50 |
| DNW (P) | Deep | 1,485 keV | 7.00 |
| PW (B) | Shallow | 36 keV | 6.36 |
| PW (B) | Mid | 80 keV | 8.00 |
| PW (B) | Deep | 145 keV | 3.60 |

명목 주입 조건은 기울기 7°, 회전 0°, 4회 회전 설정을 사용했다. 접촉을 포함한 전체 형성 순서와 다른 웰 입력은 보고서 Table I에 정리했다.

### 도핑 정합 결과

대표 활성 반경에서 활성 B/P 피크와 순활성 도핑의 부호가 바뀌는 접합 위치를 비교했다. 접합 깊이는 인접 메시 샘플 사이의 영점 보간으로 얻었다.

<figure class="tcaid-figure">
  <a href="images/report-fig02.jpg"><img src="images/report-fig02.jpg" alt="SDE와 P0의 활성 B·P 도핑 곡선, 순활성 도핑 및 접합 깊이" width="1688" height="814" loading="lazy" style="max-height:none;background:#fff"></a>
  <figcaption><strong>Fig. 2.</strong> 대표 활성 반경에서 비교한 활성 B·P 농도, 순활성 도핑 크기 및 접합 위치. 깊이 차이는 P0 − SDE다.</figcaption>
</figure>

| 지표 | SDE | P0 | P0 − SDE |
| --- | ---: | ---: | ---: |
| PW 활성 B 피크 깊이 | −190.7 nm | −187.5 nm | +3.2 nm |
| DNW 활성 P 피크 깊이 | 717.3 nm | 709.0 nm | −8.3 nm |
| PW/DNW 접합 깊이 | 162.7 nm | 167.4 nm | +4.7 nm |
| PW 피크 위치의 순활성 도핑 크기 | 5.752 × 10¹⁷ cm⁻³ | 5.888 × 10¹⁷ cm⁻³ | +0.136 × 10¹⁷ cm⁻³ |
| DNW 피크 위치의 순활성 도핑 크기 | 3.137 × 10¹⁷ cm⁻³ | 3.135 × 10¹⁷ cm⁻³ | −0.002 × 10¹⁷ cm⁻³ |
| 항복전압 | 15.798 V | 15.026 V | −0.772 V |

대표 반경의 피크·접합은 목표 깊이에 가까웠다. Fig. 1에서 보이는 깊은 DNW와 주변부의 차이, 그리고 항복전압 차이를 바탕으로 전계와 ATP는 공간 분포에서 따로 확인했다.

## 2. SNMesh·SDevice·SVisualPy 해석 흐름
{: #electrical}

1. **SNMesh1 / SNMesh2** · SProcess 결과에서 재료 경계·전극을 추출하고 전기 해석 메시로 활성 도핑을 매핑했다. 증배 영역과 PW/DNW 접합 부근을 세분화했다.
2. **SDevice1 / SVisualPy1** · 애노드와 기판을 0 V로 두고 캐소드 역바이어스를 올렸다. 전자·정공 이온화 적분 중 작은 값이 1에 도달하는 전압을 보간해 V<sub>BD</sub>를 정했다. 이 단계의 충돌 이온화 구동력은 준페르미 전위 기울기를 사용했다.
3. **SDevice2 / SVisualPy2** · 전계 크기를 충돌 이온화 구동력으로 사용해 SCR, 전계 및 ATP를 평가했다. 각 구조의 V<sub>BD</sub>를 기준으로 SCR은 **0.987467 × V<sub>BD</sub>**, ATP는 **1.076086 × V<sub>BD</sub>**에서 계산했다.

이 페이지의 **SCR**은 대표 반경에서 PW/DNW 접합을 포함하고 전계 크기가 100 kV/cm 이상인 연속 구간이다. 상·하 경계의 평균과 차이로 중심과 폭을 정의했다. **전자–정공 쌍 ATP**는 같은 위치에서 생성된 한 쌍 중 적어도 한 캐리어가 자기유지 애벌랜치를 일으킬 확률이다. 보고서에서 사용한 관계는 **P<sub>pair</sub> = 1 − (1 − P<sub>e</sub>)(1 − P<sub>h</sub>)**다.

## 3. 애노드 아래에 ATP가 집중되는 문제
{: #diagnosis}

공통 생성 깊이 180 nm에서 SDE와 P0의 애노드 축 ATP는 각각 **27.877%, 26.769%**였다. 동일 깊이에서 대표 활성 반경으로 이동하면 두 값 모두 **10⁻¹⁰% 미만**이었다. 이 결과로 평가 범위를 애노드 축에서 활성영역과 PW 가장자리까지 넓혔다.

<figure class="tcaid-figure">
  <a href="images/report-fig03.jpg"><img src="images/report-fig03.jpg" alt="SDE와 P0에서 애노드 하부에 높은 ATP가 집중된 두 공간 분포 지도" width="1594" height="940" loading="lazy" style="max-height:none;background:#fff"></a>
  <figcaption><strong>Fig. 3.</strong> SDE와 P0의 전자–정공 쌍 ATP 지도. 원은 z = 180 nm에서 애노드 축과 대표 활성 반경을 표시한다.</figcaption>
</figure>

SDE의 15.608 V 저장 결과에서 최대 전계는 애노드 축 **548.0 kV/cm**, 대표 활성 반경 **405.9 kV/cm**, PW 가장자리 **298.9 kV/cm**였다. 활성 반경 최대값은 애노드 축의 74.1%였다. Fig. 4에서는 역바이어스 14 V와 17 V에서 얕은 Si의 반경 방향 정공 준페르미 전위 분포도 확인했다.

<figure class="tcaid-figure">
  <a href="images/report-fig04.jpg"><img src="images/report-fig04.jpg" alt="SDE 기준의 반경 방향 정공 준페르미 전위와 세 반경의 전계 깊이 분포" width="1950" height="721" loading="lazy" style="max-height:none;background:#fff"></a>
  <figcaption><strong>Fig. 4.</strong> (a) z = 1 nm의 반경 방향 정공 준페르미 전위. (b) 역바이어스 15.608 V에서 애노드 축·대표 활성 반경·PW 가장자리의 전계 크기.</figcaption>
</figure>

정공 전도도는 **σ<sub>p</sub> = q p μ<sub>p</sub>**이고, 정공 전류밀도 크기는 전도도와 정공 준페르미 전위 기울기 크기의 곱이다. 같은 전류밀도에서 정공 농도가 낮으면 더 큰 기울기가 필요하다. 이를 바탕으로 STI1 하부의 정공이 희박한 구간이 반경 방향 수송을 제한한다는 가설을 세웠다. 이 가설을 확인하기 위해 접합과 고전계 영역을 깊이 방향으로 옮기는 DNW Trim 조건을 비교했다.

## 4. DNW Trim으로 접합과 SCR 이동 제어
{: #trim}

STI와 나머지 주입·열처리를 고정했다. LL(낮은 에너지·낮은 선량)에서 HL(높은 에너지·낮은 선량)로 바꾸면 **선량이 같은 에너지 비교**, HH(높은 에너지·높은 선량)에서 HL로 바꾸면 **에너지가 같은 선량 비교**가 된다.

| 조건 | DNW Trim 에너지 | 선량 (×10¹² cm⁻²) | V<sub>BD</sub> | SCR 평가 전압 | ATP 평가 전압 |
| --- | ---: | ---: | ---: | ---: | ---: |
| SDE 기준 | — | — | 15.798 V | 15.600 V | 17.000 V |
| P0 | 550 keV | 7.50 | 15.026 V | 14.838 V | 16.169 V |
| LL | 605 keV | 6.00 | 15.514 V | 15.319 V | 16.694 V |
| HH | 660 keV | 7.50 | 15.491 V | 15.297 V | 16.669 V |
| HL | 660 keV | 6.00 | 15.838 V | 15.639 V | 17.043 V |

| 공정 조건 | 접합 깊이 | SCR 중심 | SCR 폭 |
| --- | ---: | ---: | ---: |
| P0 | 167.410 nm | 169.029 nm | 344.901 nm |
| LL | 192.911 nm | 204.039 nm | 401.987 nm |
| HH | 199.917 nm | 210.001 nm | 397.270 nm |
| HL | 205.494 nm | 217.980 nm | 400.827 nm |

<figure class="tcaid-figure">
  <a href="images/report-fig05.jpg"><img src="images/report-fig05.jpg" alt="P0, LL, HH, HL의 접합과 전계 기준 SCR 깊이 비교" width="1691" height="690" loading="lazy" style="max-height:none;background:#fff"></a>
  <figcaption><strong>Fig. 5.</strong> (a) 대표 활성 반경의 순활성 도핑과 접합 깊이. (b) 100 kV/cm 전계 기준의 SCR 상·하 경계와 중심.</figcaption>
</figure>

LL → HL에서 접합은 **12.583 nm**, SCR 중심은 **13.941 nm** 깊어졌고 SCR 폭 차이는 **1.160 nm**였다. 비교군 사이의 주요 변화는 고전계 영역의 깊이 이동이었다. 전계 문턱을 95–120 kV/cm에서 바꿔도 SCR 중심 깊이는 **LL < HH < HL** 순서를 유지했다.

## 5. STI1 하부 정공 수송과 활성영역 전계

### STI1 바로 아래의 국부 변화

STI1 아래 얕은 Si를 비교한 결과, HL에서는 STI1 바닥과 고전계 영역 사이에 정공 농도가 높은 층이 유지됐다. 최종 보고서는 반경 **r = 1.0 µm**에서 두 깊이의 정공 농도를, **z = 20 nm의 반경 cutline**에서 애노드 방향 전류밀도와 양 끝점의 정공 준페르미 전위 차이를 각각 평가했다.

<figure class="tcaid-figure">
  <a href="images/report-fig06.jpg"><img src="images/report-fig06.jpg" alt="SDE와 HL의 STI1 하부 정공 농도 및 수직 전계 네 패널" width="1555" height="1334" loading="lazy" style="max-height:none;background:#fff"></a>
  <figcaption><strong>Fig. 6.</strong> 위쪽 두 패널은 로그 스케일 정공 농도, 아래쪽 두 패널은 수직 전계 성분 Eᵧ다. 점선 창과 원은 동일한 분석 구간과 평가 지점을 표시한다.</figcaption>
</figure>

| STI1 하부 지표 | SDE (15.608 V) | HL (15.639 V) |
| --- | ---: | ---: |
| 정공 농도, r = 1.0 µm · z = 20 nm | 2.883 × 10⁸ cm⁻³ | 8.548 × 10¹⁶ cm⁻³ |
| 정공 농도, r = 1.0 µm · z = 50 nm | 1.117 × 10⁶ cm⁻³ | 6.757 × 10¹³ cm⁻³ |
| 정공 전도도, r = 1.0 µm · z = 20 nm | 4.654 × 10⁻⁹ S/cm | 2.921 S/cm |
| 애노드 방향 정공 전류밀도 크기의 중앙값, z = 20 nm | 0.461 mA/cm² | 2.688 mA/cm² |
| 반경 cutline 양 끝점의 준페르미 전위 차, z = 20 nm | 2.641 V | 약 0 V |

cutline은 r = 0.7625–1.2875 µm였다. 보고서의 HL 전위 차 추출값은 7.27 × 10⁻⁸ V였으며, 수치 정밀도를 고려해 거의 평탄한 전위 분포로 해석했다. 공정으로 구현한 LL·HH·HL만 비교했을 때도 같은 cutline의 **최소 정공 전도도는 0.001566 → 0.044685 → 0.311781 S/cm**, 애노드 방향 정공 전류밀도 중앙값은 **1.807 → 2.249 → 2.688 mA/cm²**였다.

### 활성영역 전체의 전계 분포

<figure class="tcaid-figure">
  <a href="images/report-fig07.jpg"><img src="images/report-fig07.jpg" alt="SDE와 HL의 수직 전계 성분 Eᵧ를 동일 좌표와 색 범위로 비교한 지도" width="1950" height="1436" loading="lazy" style="max-height:none;background:#fff"></a>
  <figcaption><strong>Fig. 7.</strong> SDE와 HL의 수직 전계 Eᵧ 지도. 아래 표의 수치는 각 반경의 깊이 cutline에서 별도로 추출한 전체 전계 크기의 최대값이다.</figcaption>
</figure>

| 평가 반경 | SDE 최대 전계 크기 | HL 최대 전계 크기 |
| --- | ---: | ---: |
| 애노드 축 · 0 µm | 548.0 kV/cm | 544.0 kV/cm |
| 대표 활성 반경 · 4.6875 µm | 405.9 kV/cm | 544.1 kV/cm |
| PW 가장자리 · 12.5 µm | 298.9 kV/cm | 361.6 kV/cm |

대표 활성 반경의 전계 피크는 **162 → 205 nm**로 깊어졌다. 해당 반경의 최대값을 애노드 축 최대값으로 나눈 비율은 **74.1% → 약 100%**였다. 이 결과는 STI1 아래 정공 수송 특성과 활성영역 전계 변화가 함께 나타났음을 보여준다. SDE–HL 비교에는 평가 바이어스와 재료 모델 차이가 포함된다. SDE 전기 모델에서는 상부 Si 영역을 산화막으로 표현했고, 공정 기반 모델에서는 Si로 유지했다. Trim 조건별 ATP와 전계 감쇠는 같은 공정 구현을 공유하는 LL·HH·HL에서 비교했다.

## 6. 활성영역으로 확장된 ATP

<figure class="tcaid-figure">
  <a href="images/report-fig08.jpg"><img src="images/report-fig08.jpg" alt="LL, HH, HL의 ATP 공간 분포와 각 SCR 중심의 반경별 ATP 곡선" width="1267" height="916" loading="lazy" style="max-height:none;background:#fff"></a>
  <figcaption><strong>Fig. 8.</strong> LL·HH·HL의 전자–정공 쌍 ATP 지도는 동일한 0–45% 색 범위를 사용한다. 하단 반경 곡선은 각 조건의 SCR 중심 깊이에서 추출했다.</figcaption>
</figure>

| r = 4.6875 µm에서의 비교 기준 | LL | HH | HL |
| --- | ---: | ---: | ---: |
| 공통 생성 깊이 180 nm | 10.498% | 24.067% | **25.146%** |
| 공통 생성 깊이 210.001 nm | 9.264% | 21.564% | **22.603%** |
| 각 조건의 SCR 중심 | 9.498% | 21.564% | **21.956%** |

각 SCR 중심에서 같은 선량의 LL → HL 비교는 **+12.458%p**, 같은 에너지의 HH → HL 비교는 **+0.392%p**였다. 세 비교군에서 HL이 표의 세 비교 기준에서 가장 높은 ATP를 보였다. 동일한 V<sub>R</sub>/V<sub>BD</sub>로 평가했기 때문에 HH와 HL의 절대 초과 바이어스는 각각 1.178 V와 1.205 V였다.

## 7. HL의 ATP가 가장 높았던 이유
{: #mechanism}

### 피크 전계와 DNW 방향 전계 감쇠

대표 활성 반경에서 LL·HH·HL의 최대 전계는 **550.1, 547.5, 544.1 kV/cm**였다. 최고 ATP를 보인 HL의 피크 전계는 세 조건 중 가장 낮았다. 그래서 전자가 깊은 DNW 방향으로 이동할 때 경험하는 전계의 **깊이별 감쇠**를 비교했다.

<figure class="tcaid-figure">
  <a href="images/report-fig09.jpg"><img src="images/report-fig09.jpg" alt="LL, HH, HL의 전계 크기와 DNW 측 25 nm 평균 감쇠율" width="1738" height="656" loading="lazy" style="max-height:none;background:#fff"></a>
  <figcaption><strong>Fig. 9.</strong> SCR 평가 전압에서 구한 깊이별 전계 크기와 25 nm 구간 평균 감소율. 색칠된 250–400 nm가 DNW 쪽 비교 영역이다.</figcaption>
</figure>

| DNW 쪽 z = 300–325 nm | LL | HH | HL |
| --- | ---: | ---: | ---: |
| 평균 순활성 도핑 (×10¹⁷ cm⁻³) | 1.60 | 1.52 | 1.32 |
| 전계 감쇠율 (kV/cm/nm) | 2.49 | 2.35 | 2.05 |
| 국부 1D Poisson 근사로 추정한 기울기 크기 (kV/cm/nm) | 2.47 | 2.35 | 2.04 |

이 구간에서 HL의 상대적으로 낮은 순활성 도핑은 완만한 전계 감쇠와 일치했다. 1D 근사는 반경 방향 전계의 기여와 자유 캐리어의 공간전하 기여가 작은 경우에 적용한 해석이다.

### 전자와 정공의 충돌 이온화 경로

<figure class="tcaid-figure">
  <a href="images/report-fig10.jpg"><img src="images/report-fig10.jpg" alt="ATP 평가 전압에서의 전계와 전자·정공 충돌 이온화 계수" width="1556" height="1166" loading="lazy" style="max-height:none;background:#fff"></a>
  <figcaption><strong>Fig. 10.</strong> ATP 평가 전압의 전계와 전자·정공 충돌 이온화 계수. 전자는 깊은 DNW 쪽(+z), 정공은 얕은 PW 쪽(−z)으로 이동한다.</figcaption>
</figure>

HH → HL에서 DNW 쪽 **z = 321.875 nm**의 전자 이온화 계수는 **3.49 × 10⁴ → 4.06 × 10⁴ cm⁻¹**로 증가했다. 같은 비교에서 PW 쪽 **z = 97.75 nm**의 정공 이온화 계수는 **1.342 × 10⁴ → 1.152 × 10⁴ cm⁻¹**로 감소했다. 캐리어별 트리거 확률은 이온화 계수의 한 지점 값과 함께 이동 경로 전체의 전계와 연쇄 증배에 좌우된다.

<figure class="tcaid-figure">
  <a href="images/report-fig11.jpg"><img src="images/report-fig11.jpg" alt="LL, HH, HL의 전자와 정공 트리거 확률을 생성 깊이로 비교한 곡선" width="1446" height="600" loading="lazy" style="max-height:none;background:#fff"></a>
  <figcaption><strong>Fig. 11.</strong> 생성 깊이에 따른 전자·정공 트리거 확률. 세로 점선은 HH의 SCR 중심이자 세 조건을 비교한 공통 생성 깊이 210.001 nm다.</figcaption>
</figure>

| 같은 생성 깊이 210.001 nm | HH | HL | 변화 |
| --- | ---: | ---: | ---: |
| 전자 트리거 확률 | 13.675% | 15.194% | +1.519%p |
| 정공 트리거 확률 | 9.138% | 8.736% | −0.402%p |
| 전자–정공 쌍 ATP | 21.564% | 22.603% | +1.039%p |

공통 깊이에서는 전자 트리거 확률의 증가가 정공 성분의 감소를 상쇄했다. HL의 자체 SCR 중심 **217.980 nm**에서는 전자 **13.957%**, 정공 **9.296%**, 쌍 ATP **21.956%**를 얻었다. 생성 깊이를 고정했을 때와 각 구조의 고전계 중심을 따라 비교했을 때 정공 성분의 추세가 어떻게 달라지는지도 확인했다.

## 8. 결론 및 재현 자료
{: #conclusion}

**SDE 기준 도핑을 공정 모델로 구현하고, 대표 활성영역에서 ATP가 낮던 원인을 조사해 DNW Trim 설계로 개선했다.** 평가한 세 공정 조건 중 HL의 대표 활성 반경 ATP가 가장 높았다. 접합과 SCR의 깊이 변화, STI1 하부 정공 수송 특성, DNW 방향 전계 감쇠와 캐리어별 트리거 확률을 순서대로 연결해 그 결과를 해석했다.

연구의 결론은 **2D 전기 TCAD에서 계산한 ATP와 평가 조건**에 적용된다. HH–HL의 선량 효과를 분리하는 동일 절대 초과 바이어스 비교, 메시 수렴성, 저전계 구간의 정공 트리거 확률 종료점에 대한 수치 민감도는 추가 확인 항목이다.

- **공정·전기 해석 기록** · 최종 보고서의 부록 A–D에는 공통 SOI/STI·웰 공정·경계 추출·메시 매핑, E–H에는 항복전압과 평가 바이어스 추출·SCR/ATP 시뮬레이션과 후처리가 실려 있다. I–J의 암전류 덱과 추출 절차는 별도 해석 기록이다.
- **자료 출처** · Fig. 1–11은 「공학지식및실무 최종보고서 – 유용성」에 포함된 이미지다. 초기 RTA 및 DNW/PW 보정 과정은 공동 최종발표의 유용성 발표 파트에서 확인했다.
- [공동 연구 기록](https://github.com/jujushmaterial/2026-chip-master-project-record) · [유용성 연구일지](https://github.com/jujushmaterial/2026-chip-master-project-record/tree/main/members/ryu980920/timeline) · [TCAD 코드 및 데이터](https://github.com/jujushmaterial/2026-chip-master-project-record/tree/main/members/ryu980920/assets)
- 문헌 기준 구조 · [Gao et al., Photonics 11, 526 (2024)](https://doi.org/10.3390/photonics11060526)
