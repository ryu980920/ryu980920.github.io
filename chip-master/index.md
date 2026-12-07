---
layout: default
title: "28 nm FD-SOI SPAD의 공정 모델링과 활성영역 ATP 개선 | Yongseong Ryu"
---

[← 포트폴리오 홈](../) · [전체 프로젝트](../projects/)

# 28 nm FD-SOI SPAD의 공정 모델링과 활성영역 ATP 개선

**공통 SDE 기준 구조의 도핑을 SProcess로 구현하고, 애노드 아래에 집중되던 애벌랜치 트리거 확률(ATP)을 대표 활성영역까지 회복시킨 TCAD 연구입니다.**

| 항목 | 내용 |
| --- | --- |
| 기간 | 2026.08–2026.12 |
| 프로젝트 | 숭실대학교 공학지식및실무 · 2026 Chip Master Project |
| 담당 | 유용성 · SProcess 공정 구현, PW/DNW 도핑 보정, SDevice 전계·ATP 분석 |
| 도구 | Sentaurus SDE, SProcess, SNMesh, SDevice, SVisualPy |
| 평가 범위 | 2D 축대칭 전기 TCAD · 300 K |

940 nm dToF용 SPAD 공동연구에서 주상현·유용성이 사용한 공통 SDE 기준 구조를 출발점으로 삼았다. 이 페이지는 유용성이 담당한 공정 모델링과 전기적 검증을 정리한다.

![LL, HH, HL 세 조건의 전자–정공 쌍 ATP 지도와 각 SCR 중심의 반경별 ATP 곡선](images/active-atp.webp)

*LL·HH·HL ATP 분포. 세 지도는 같은 색 범위(0–45%)를 사용한다. 하단 곡선은 각 조건의 SCR 중심 깊이에서 추출한 결과다.*

## 1. SDE 기준을 SProcess 공정 모델로 구현

28 nm FD-SOI SPAD의 P-well(PW)과 Deep N-well(DNW) 도핑을 다중 에너지 주입과 공통 열처리로 구현했다. DNW는 Single에서 Dual, Triple 주입으로 확장했다. Main은 주 도핑 분포를 형성하고, Trim은 접합 근처 농도를, Deep은 기판 쪽 깊은 분포를 조절했다. PW는 Shallow·Mid·Deep 주입을 사용해 얕은 피크와 중간·깊은 영역을 맞췄다.

**해석 흐름** · SDE 기준 구조 → SProcess 공정 모사 → SNMesh 경계 추출·도핑 매핑 → SDevice 전기 해석 → SVisualPy 지표 추출

![공통 SDE 기준과 SProcess P0의 단면 순활성 도핑 분포](images/reference-structure.webp)

*대표 활성 반경은 STI2와 STI3 사이의 **r = 4.6875 µm**이다. 아래 깊이는 STI1 바닥 Si 계면을 0으로 두고 기판 방향을 양으로 잡았다.*

| 대표 활성 반경의 깊이 | SDE | SProcess P0 | 차이 (P0 − SDE) |
| --- | ---: | ---: | ---: |
| PW 활성 B 피크 | −190.7 nm | −187.5 nm | +3.2 nm |
| DNW 활성 P 피크 | 717.3 nm | 709.0 nm | −8.3 nm |
| PW/DNW 접합 | 162.7 nm | 167.4 nm | +4.7 nm |

P0의 항복전압은 **15.026 V**, SDE 기준은 **15.798 V**였다. 도핑 정합을 확인한 뒤 전계와 ATP의 공간 분포를 별도로 평가했다.

## 2. 애노드 축에서 활성영역으로 평가 위치를 넓힘

같은 생성 깊이 **z = 180 nm**에서 애노드 축(r = 0)의 전자–정공 쌍 ATP는 SDE **27.877%**, P0 **26.769%**였다. 같은 깊이의 대표 활성 반경에서는 두 구조 모두 계산값이 10⁻¹⁰% 미만이었다. 이 차이를 확인한 뒤 전계와 정공 수송을 반경 방향으로 분석했다.

![SDE 기준과 SProcess P0에서 높은 ATP가 애노드 바로 아래에 집중된 지도](images/baseline-atp.webp)

SDE 기준의 대표 활성 반경에서 최대 (|E|)는 **405.9 kV/cm**, 애노드 축에서는 **548.0 kV/cm**였다. STI1 아래의 낮은 정공 농도와 반경 방향 정공 준페르미 전위 분포를 바탕으로, 이 구간의 정공 수송 제한이 활성영역 전계 저하에 관여한다는 가설을 세웠다.

## 3. DNW Trim 조건을 바꿔 활성영역 ATP를 비교

STI 형상, 나머지 주입 조건, 공통 열처리를 고정하고 DNW Trim 에너지와 선량을 바꿨다. LL과 HL은 같은 선량에서 에너지를, HH와 HL은 같은 에너지에서 선량을 비교하는 조건이다.

| 조건 | DNW Trim 에너지 | 선량 (×10¹² cm⁻²) | SCR 중심 깊이 | ATP · 공통 깊이 180 nm | ATP · 각 SCR 중심 |
| --- | ---: | ---: | ---: | ---: | ---: |
| LL | 605 keV | 6.00 | 204.039 nm | 10.498% | 9.498% |
| HH | 660 keV | 7.50 | 210.001 nm | 24.067% | 21.564% |
| **HL** | **660 keV** | **6.00** | **217.980 nm** | **25.146%** | **21.956%** |

*ATP는 대표 활성 반경 r = 4.6875 µm에서 각 구조의 항복전압에 대한 역바이어스 비율 (V<sub>R</sub>/V<sub>BD</sub> = 1.076086)을 맞춰 평가했다. SCR은 |E| ≥ 100 kV/cm로 정의한 고전계 구간이다.*

LL에서 HL로 갈 때 접합 깊이는 **192.91 → 205.49 nm**로 이동했다. SDE와 HL의 단면을 비교하면 STI1 바로 아래에서 정공 농도가 높은 층이 HL에서 확보됐으며, 대표 활성 반경의 최대 (|E|)는 **405.9 → 544.1 kV/cm**로 높아졌다. 이 전계 비교에는 두 모델의 구현 및 평가 바이어스 차이가 함께 포함된다. 공정 조건 간 ATP 비교는 위 표의 LL·HH·HL을 기준으로 했다.

![LL, HH, HL의 접합·SCR 깊이와 SDE 및 HL의 STI1 아래 정공 농도 비교](images/junction-and-holes.webp)

## 4. HL에서 ATP가 가장 높았던 이유

같은 주입 에너지의 HH와 HL을 비교하면 HL에서는 **DNW 방향의 전계가 깊이에 따라 더 완만하게 감소**했다. 공통 생성 깊이 210.001 nm에서 전자 트리거 확률은 **13.675% → 15.194%**, 정공 트리거 확률은 **9.138% → 8.736%**였다. 전자 성분의 증가가 정공 성분의 감소를 상쇄해 전자–정공 쌍 ATP는 **21.564% → 22.603%**로 높아졌다.

![DNW 쪽 전계 감소와 전자·정공 충돌 이온화 계수를 비교한 깊이 방향 프로파일](images/field-and-ionization.webp)

**결론** · 평가한 세 주입 조건 중 HL이 대표 활성 반경에서 가장 높은 ATP를 보였다. 두 조건의 초과 바이어스 차이 27 mV가 남아 있어, 선량만의 효과를 분리하려면 동일 절대 초과 바이어스 비교와 메시 수렴 검증이 필요하다.

## 연구 자료

- 최종 결과 수치와 그림의 기준은 유용성의 「공학지식및실무 최종보고서」다. 공정 보정 과정은 공동 최종발표의 유용성 발표 파트(27–53장)를 참고했다.
- [공동 연구 기록](https://github.com/jujushmaterial/2026-chip-master-project-record) · [유용성 연구일지](https://github.com/jujushmaterial/2026-chip-master-project-record/tree/main/members/ryu980920/timeline) · [TCAD 코드 및 데이터](https://github.com/jujushmaterial/2026-chip-master-project-record/tree/main/members/ryu980920/assets)
- 기준 구조의 문헌 출처 · [Gao et al., Photonics (2024)](https://doi.org/10.3390/photonics11060526)
