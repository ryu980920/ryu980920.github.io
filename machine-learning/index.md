---
layout: default
title: "16진수 손글씨 인식 — 데이터 분포 차이 분석과 모델 최적화 | Yongseong Ryu"
---

[← 포트폴리오 홈](../) · [전체 프로젝트](../projects/)

# 16진수 손글씨 인식 — 데이터 분포 차이 분석과 모델 최적화

MNIST·EMNIST 검증에서 97% 안팎의 정확도를 보인 모델들이 팀에서 직접 쓴 손글씨에서는 55~63%에 머물렀다. 숫자 `0–9`와 영문 대문자 `A–F`를 분류하는 과정에서 글자 위치, 크기, 획 굵기 차이를 조사했다. 나는 **MLP가 공식 데이터의 글자 크기 차이를 판단에 이용하는지 검증하고, 학습용 증강과 모델 구조를 개선했다.** 팀의 최종 SVC는 제공된 2차 손글씨 10,877장에서 **정확도 93.22%, Macro Precision 93.26%, Macro F1 93.20%**를 기록했다.

| 항목 | 내용 |
| --- | --- |
| 기간 | 2026.10–2026.12 |
| 프로젝트 | 숭실대학교 머신러닝 · 4인 팀 프로젝트 |
| 내 역할 | 팀장 · 13개 모델 예비 평가 · MLP Normal·Combined 최적화 · 10개 모델 통합 평가 · SVC 추가 튜닝 · KNN 공동 튜닝 · 2차 최종 평가 |
| 도구 | Python, scikit-learn, NumPy, SciPy, Jupyter Notebook |

[초기 성능](#baseline) · [MLP 오분류 분석과 개선](#mlp) · [10개 모델 비교](#comparison) · [최종 테스트](#final-test) · [실험 자료](#evidence)

## 1. 공식 데이터와 직접 쓴 손글씨의 성능 차이
{: #baseline}

28×28 흑백 이미지로 구성한 16개 클래스에서 13개 알고리즘을 공통 분할로 평가했다. 성능과 모델 계열을 함께 고려해 **SVC, KNN, MLP, HistGradientBoosting, Extra Trees**를 골랐다. 공식 학습 데이터 96,000장은 원본과 증강본을 같은 그룹에 두고 학습 76,800장과 검증 19,200장으로 나눴다. Original Test 16,000장은 최종 모델 평가에 사용했다.

팀원 4명이 각 640장씩 만든 손글씨에서 방향, 흑백 극성, 밝기 단계의 차이를 먼저 정리했다. 이후에도 MLP는 `5→F`, `B→8`, `0→D`를 자주 혼동했다. 글자 모양이 비슷한 쌍에서 오분류가 반복돼 위치와 크기가 판단에 어떤 영향을 주는지 따로 확인했다. [13개 후보 평가 CSV](https://github.com/ryu980920/Machine_Learning/blob/963c719e8239f2c25d77fa75e1b35a30ecd5d4da/03_experiments/W02_2026-11-09_11-15/results/EXP-%EC%9C%A0-002_13models_ranked.csv) · [데이터 구성 및 정제 기록](https://github.com/ryu980920/Machine_Learning/tree/963c719e8239f2c25d77fa75e1b35a30ecd5d4da/02_data)

<figure class="tcaid-figure">
  <a href="images/report-fig02.png"><img src="images/report-fig02.png" alt="5개 기본 모델의 공식 검증 정확도와 팀 손글씨 정확도 비교" width="969" height="440" loading="lazy" style="max-height:none;background:#fff"></a>
  <figcaption><strong>보고서 Fig. 2.</strong> 입력 형식을 정리한 팀 손글씨 2,560장에서도 공식 검증 19,200장과의 정확도 차이는 약 35~43%p였다.</figcaption>
</figure>

## 2. MLP가 글자 크기를 판단에 쓴다는 가설 검증
{: #mlp}

**입력 정렬과 재학습의 효과를 따로 측정했다.** 기존 MLP와 무게중심(CoM) 정렬 후 재학습한 MLP에 원본·정렬 이미지를 각각 넣어 네 조건을 비교했다. 기존 모델에 입력만 정렬했을 때는 팀 손글씨 정확도가 62.85%에서 70.90%로 올랐지만, 문자 정확도는 73.75%에서 52.40%로 떨어졌다. 학습과 평가에 모두 정렬을 적용하면 전체는 77.11%, 문자는 66.98%였다. 위치를 맞춘 후에도 문자 오류가 남아 크기 분포를 조사했다.

**글자 크기에 의존하는 판단을 두 실험으로 확인했다.** 공식 데이터에서 `B·D·F`의 글자 영역 긴 변 중앙값은 24픽셀, 팀 손글씨에서는 20픽셀이었다. 긴 변 길이만 쓰는 이진 분류기는 공식 검증에서 숫자와 문자를 **균형 정확도 99.76%**로 구분했고, 모든 글자의 긴 변을 통일하면 **51.09%**로 떨어졌다. MLP의 가중치를 고정하고 획 연결과 내부 구멍이 유지된 손글씨를 비교했을 때, `B`의 재현율은 0.8배에서 **1.01%**, 1.2배에서 **97.31%**였다. [글자 크기 개입 실험](https://github.com/ryu980920/Machine_Learning/blob/963c719e8239f2c25d77fa75e1b35a30ecd5d4da/05_model_optimize/MLP/Normal/logs/크기편향_원인분석/EXP유012_크기분류단서.md) · [길이 기반 이진 분류 실험](https://github.com/ryu980920/Machine_Learning/blob/963c719e8239f2c25d77fa75e1b35a30ecd5d4da/05_model_optimize/MLP/Normal/logs/크기편향_원인분석/EXP유013_기하특징_이진분류.md)

<figure class="tcaid-figure">
  <a href="images/report-fig05.png"><img src="images/report-fig05.png" alt="공식 학습 데이터와 팀 손글씨에서 5, 9, B, F의 글자 영역 가로폭 분포" width="973" height="692" loading="lazy" style="max-height:none;background:#fff"></a>
  <figcaption><strong>보고서 Fig. 5.</strong> 공식 데이터(파랑)의 B와 F는 팀 손글씨(주황)보다 넓은 구간에 집중됐다. 그림의 가로축은 글자 영역 너비이며, 이진 분류 실험에는 긴 변 길이를 사용했다.</figcaption>
</figure>

### 학습용 증강과 모델 설정 선택

평가 이미지의 크기를 일괄 통일하는 실험에서 문자 인식은 개선됐지만 공식 검증 정확도는 낮아졌다. 학습 단계에서 클래스별로 긴 변 16·18·20·22·24픽셀을 고르게 배정하고 획 굵기를 바꾸는 방식으로 전환했다. Normal과 Combined는 학습 데이터 구성이 달라 증강량과 모델 설정을 따로 최적화했다.

| 개발 실험 | 학습과 평가 조건 | 손글씨 정확도 | 공식 검증 정확도 |
| --- | --- | --- | --- |
| **MLP Normal** | 공식 데이터만 학습 · 팀 손글씨 2,560장 평가 | **62.85% → 92.07%** | 97.32% → 96.54% |
| **MLP Combined** | 공식 데이터 + 다른 작성자 3명의 손글씨 1,920장 학습 · 보류 작성자 640장씩 교차검증 | **81.25% → 92.36%** | 97.12% → 97.08% |

Normal은 크기 증강 80%·획 혼합 강도 14%와 두 은닉층 `(256, 128)`을 채택했다. 학습률 0.0014는 공식 검증 정확도가 소폭 높았지만, `B·8·D`를 확대·축소했을 때 숫자와 문자 사이에서 예측 계열이 바뀐 최대 비율이 21.69%로 선정 기준 20%를 넘었다. 최종 학습률은 0.001이었고, 같은 지표는 16.67%였다. [Normal 설정 선정 기록](https://github.com/ryu980920/Machine_Learning/blob/963c719e8239f2c25d77fa75e1b35a30ecd5d4da/04_reports/MLP_Normal_Optimization_Review_20261122.md)

Combined는 크기·획 증강 31조건을 비교해 크기 증강 30%·획 혼합 강도 28%와 은닉층 `(256,)`을 골랐다. 취약 클래스 `7·9·8·B` 손글씨를 480장 추가한 조건은 작성자 보류 평가가 92.36%에서 92.33%로 낮아졌다. 별도 개발용 438장에서는 0.21%p 올랐지만 개선폭의 부트스트랩 95% 구간이 0을 포함해 기존 학습 구성을 채택했다. [Combined 설정 선정 기록](https://github.com/ryu980920/Machine_Learning/blob/963c719e8239f2c25d77fa75e1b35a30ecd5d4da/04_reports/MLP_Combined_Optimization_Review_20261122.md)

<figure class="tcaid-figure">
  <a href="images/report-fig08.png"><img src="images/report-fig08.png" alt="Combined MLP의 에폭별 학습 및 내부 검증 정확도와 로그 손실" width="1124" height="621" loading="lazy" style="max-height:none;background:#fff"></a>
  <figcaption><strong>보고서 Fig. 8.</strong> Combined의 내부 검증 손실은 10 에폭에서 가장 낮았다. 조기 종료 적용 여부는 별도 작성자 보류 비교에서 판단했고, 해당 비교에서는 조기 종료를 적용하지 않은 조건을 골랐다.</figcaption>
</figure>

<div class="tcaid-figure-grid">
  <figure class="tcaid-figure">
    <a href="images/report-fig04.png"><img src="images/report-fig04.png" alt="기본 MLP의 오분류 이미지 6개와 픽셀별 Integrated Gradients 기여도 지도" width="599" height="941" loading="lazy" style="background:#fff"></a>
    <figcaption><strong>보고서 Fig. 4.</strong> 기본 MLP 오분류의 픽셀별 기여도. 위 3개는 공식 검증, 아래 3개는 팀 손글씨 사례다.</figcaption>
  </figure>
  <figure class="tcaid-figure">
    <a href="images/report-fig09.png"><img src="images/report-fig09.png" alt="별도 손글씨 438장에서 얻은 MLP Normal의 행 정규화 혼동행렬" width="761" height="676" loading="lazy" style="background:#fff"></a>
    <figcaption><strong>보고서 Fig. 9.</strong> Normal 최종 모델을 별도 개발용 손글씨 438장에 적용한 결과. 세 시드 합산 기준으로 7→9와 0→D 혼동이 남았다.</figcaption>
  </figure>
</div>

## 3. 10개 모델 공통 평가와 SVC·KNN 추가 튜닝
{: #comparison}

각 모델의 Normal·Combined 설정을 고정하고 10개를 다시 학습해 신규 손글씨 1,280장으로 공통 평가했다. Combined 재학습에는 기존 팀 손글씨 2,560장 전체를 사용했다. SVC Combined가 **정확도 93.67%, Macro Precision 93.96%**로 1위였고 KNN Combined가 **정확도 92.34%, Macro Precision 92.62%**로 뒤를 이었다. MLP는 장당 약 0.31~0.33ms로 가장 빨랐으며, 이 평가에서의 정확도는 Normal 87.42%, Combined 87.50%였다. [10개 모델 평가 CSV](https://github.com/ryu980920/Machine_Learning/blob/963c719e8239f2c25d77fa75e1b35a30ecd5d4da/06_final_validation/results/summary.csv)

<figure class="tcaid-figure">
  <a href="images/report-fig03.png"><img src="images/report-fig03.png" alt="신규 손글씨 1,280장에서 평가한 5개 알고리즘의 Normal과 Combined 정확도" width="969" height="470" loading="lazy" style="max-height:none;background:#fff"></a>
  <figcaption><strong>보고서 Fig. 3.</strong> 11월 26일에 설정을 고정한 10개 모델의 공통 평가. 이 1,280장은 이후 상위 두 모델의 오분류 분석과 추가 튜닝에 사용했다.</figcaption>
</figure>

- **SVC Combined.** 오답 81장 중 정답이 SVC 점수 2위였던 52장에 주목해 `C`, `gamma`, 표본 가중치와 기하 특징을 비교했다. 기하 특징 5%와 손글씨 가중치 1.5를 적용한 모델은 **94.92%**를 기록했다. `C`와 `gamma`를 조정한 직전 후보보다 신규 손글씨 6장과 공식 검증 15장을 더 맞혔다.
- **KNN Combined.** 팀원과 PCA 차원 축소와 선택적 적응형 이웃 투표를 비교했다. 160차원 특징을 사용하고 `B·C·D` 관련 저신뢰 입력에만 이웃을 7개까지 확인하는 방식으로 정확도 **92.58%**를 얻었다. 같은 최적화 구현에서 추론 시간은 **41.45 → 9.28ms/장**으로 줄었다. [두 모델의 Fine-Tuning 선정 및 측정 기록](https://github.com/ryu980920/Machine_Learning/blob/963c719e8239f2c25d77fa75e1b35a30ecd5d4da/07_fine_tuning/05_final_models/approved_20261130/EXP-FT-FINAL-APPROVAL-20261130.md)

## 4. 제공 손글씨 2차 독립 테스트
{: #final-test}

팀은 실험실 시편 용기의 네 자리 16진수 ID를 읽는 상황을 가정했다. 잘못 읽은 ID를 입력하면 측정값이 다른 시편에 연결될 수 있어 **Precision을 우선하는 자동 입력과 저신뢰 결과의 수동 확인**을 제안했다. 실험에서는 글자 단위 정확도와 Macro Precision을 측정했다. [1차 테스트 결과](https://github.com/ryu980920/Machine_Learning/tree/963c719e8239f2c25d77fa75e1b35a30ecd5d4da/00_FINAL_SUBMISSION/04_Final_Evaluation/Final_Test_Evaluation/EXP_TEST_001)

| 평가 단계 | SVC Combined | KNN Combined |
| --- | --- | --- |
| Fine-Tuning 후 Original Test · 16,000장 | 98.90% | 98.11% |
| 제공 1차 Hand-made Test · 10,877장 | 89.39% | 88.09% |
| 1차 데이터 일부로 재학습 후 보류 검증 · 2,175장 | 97.38% | — |
| **재학습 후 제공 2차 독립 Test · 10,877장** | **93.22%** | — |

두 모델 모두 1차 목표 90%에 미달했다. 이선형이 1차 데이터 중 8,702장을 기존 학습에 더해 SVC를 재학습했고 김다연이 결과를 검토했다. 나머지 2,175장으로 보류 검증한 결과, 다른 글자를 `4`로 읽는 오분류가 85건에서 4건으로 줄었다. 재학습 모델의 Original Test 정확도는 98.91%였다.

2차 평가에서 나는 입력 2,373장이 `0`과 `1`로만 인코딩돼 기존 CoM 밝기 기준에서 획을 검출하지 못하는 문제를 확인했다. 예측 전에 정답을 참조하지 않는 입력 복원 규칙을 확정하고, 해당 이미지에만 255를 곱한 뒤 고정 모델로 평가했다. **10,139장 / 10,877장**을 맞혔고 **Macro Precision 93.26%, Macro Recall 93.21%, Macro F1 93.20%**를 기록했다. [2차 테스트 입력 점검 및 실측 CSV](https://github.com/ryu980920/Machine_Learning/tree/963c719e8239f2c25d77fa75e1b35a30ecd5d4da/00_FINAL_SUBMISSION/04_Final_Evaluation/Final_Test_Evaluation/EXP_TEST_002)

<figure class="tcaid-figure">
  <a href="images/report-fig34.png"><img src="images/report-fig34.png" alt="SVC의 공통 평가, Fine-Tuning, 1차 테스트, 보류 검증, 2차 최종 테스트 정확도" width="969" height="446" loading="lazy" style="max-height:none;background:#fff"></a>
  <figcaption><strong>보고서 Fig. 34.</strong> SVC의 단계별 실측 정확도. 같은 1,280장을 쓴 앞의 두 평가 이후에는 각 막대의 평가 데이터가 달라진다. 97.38%는 1차 보류 검증이고 93.22%는 2차 독립 평가다.</figcaption>
</figure>

2차 데이터에서 밝기 범위를 복원한 이진 입력은 정확도 82.43%, 기존 그레이스케일 입력은 96.23%였다. 이진 입력은 숫자 클래스로만 구성됐으므로 두 집단의 차이에는 입력 형식과 클래스 구성의 영향이 함께 들어 있다. 제공 데이터에는 작성자 ID가 없었고, 실제 네 자리 ID 판독 성능과 자동 입력 임계값은 후속 검증 항목으로 남겼다.

## 실험 자료
{: #evidence}

- [Machine_Learning 팀 연구 저장소](https://github.com/ryu980920/Machine_Learning) · [모델별 연구 노트북](https://github.com/ryu980920/Machine_Learning/tree/963c719e8239f2c25d77fa75e1b35a30ecd5d4da/08_consolidated_notebooks) · [실험 로그와 결과 색인](https://github.com/ryu980920/Machine_Learning/tree/963c719e8239f2c25d77fa75e1b35a30ecd5d4da/00_FINAL_SUBMISSION/07_Experiment_Index)
- 그림과 표의 출처는 **2026년 2학기 머신러닝 4조 최종 보고서**와 연결된 실험 기록이다. 모델별 초기 최적화는 유용성(MLP), 곽지호(SVC·KNN), 김다연(HistGradientBoosting), 이선형(Extra Trees)이 담당했다.
