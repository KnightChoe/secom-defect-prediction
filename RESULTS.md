# 결과 정리

## 문제 정의

UCI SECOM 데이터셋의 반도체 공정 센서 측정값(590개)으로 최종 검사 결과(Pass/Fail)를 예측하는 이진 분류 문제. 불량 비율이 6.6%로 심하게 불균형한 데이터.

## 접근 과정

1. **EDA**: 결측치(538/592 컬럼), 상수 컬럼(116개), 클래스 불균형(6.64%) 확인
2. **전처리**: 결측률 40% 초과·상수 컬럼 제거(590→442 피처) → train/test stratify 분리(1253/314) → 중앙값 대치·표준화(train 기준으로 fit) → SMOTE로 train 클래스 균형(83→1170)
3. **모델링**: Logistic Regression(baseline), Random Forest, XGBoost 비교
4. **임계값 튜닝**: 기본 임계값(0.5)에서는 세 모델 모두 Recall이 매우 낮음(Random Forest는 0) → precision-recall 곡선에서 F1을 최대화하는 임계값 재탐색
5. **해석**: SHAP으로 예측에 가장 크게 기여한 센서 확인 → ANOVA로 통계적 교차 검증

## 최종 결과

| 모델 | Threshold | Precision | Recall | F1 | AUC-PR |
|---|---|---|---|---|---|
| **Random Forest (최종 선정)** | 0.227 | 0.194 | **0.619** | **0.295** | 0.191 |
| XGBoost | 0.017 | 0.167 | 0.571 | 0.258 | 0.158 |
| Logistic Regression | 0.002 | 0.123 | 0.619 | 0.205 | 0.119 |

기본 임계값(0.5)에서는 세 모델 다 사실상 쓸모없었지만(Random Forest는 불량을 단 하나도 못 잡음), 임계값을 낮춰 재조정한 결과 **테스트셋의 실제 불량 21개 중 약 13개(62%)를 잡아내는** 모델을 얻었다. Precision(0.194)이 낮은 건 감수한 트레이드오프다 — 반도체 공정에서는 불량을 놓치는 비용이 오탐(양품 재검사) 비용보다 훨씬 크기 때문에, Recall을 우선한 임계값을 선택했다.

## SHAP 기반 주요 센서 (중요도 상위 10개)

| 순위 | 센서 컬럼 | 중요도(mean |SHAP value|) |
|---|---|---|
| 1 | 59 | 0.0193 |
| 2 | 95 | 0.0152 |
| 3 | 213 | 0.0152 |
| 4 | 486 | 0.0121 |
| 5 | 419 | 0.0119 |
| 6 | 31 | 0.0114 |
| 7 | 511 | 0.0111 |
| 8 | 351 | 0.0111 |
| 9 | 33 | 0.0109 |
| 10 | 433 | 0.0096 |

(데이터셋 특성상 센서명이 익명화된 숫자 컬럼이라 실제 물리적 의미는 알 수 없음. 실제 공정이라면 이 상위 센서들을 엔지니어와 함께 검토해 원인 분석에 활용할 수 있음.)

## 통계적 교차 검증 (ANOVA)

SHAP은 모델 관점의 중요도이므로, 모델과 무관하게 "양품/불량 두 그룹의 평균이 실제로 통계적으로 다른가"를 ANOVA(분산분석)로 교차 검증했다(test셋 기준, p<0.05를 유의미로 판단).

| 센서 | SHAP 중요도 | ANOVA p-value | 유의미(p<0.05) |
|---|---|---|---|
| 59 | 0.0193 | 1.8×10⁻⁸ | ✅ |
| 95 | 0.0152 | 0.590 | ❌ |
| 213 | 0.0152 | 0.660 | ❌ |
| 486 | 0.0121 | 0.464 | ❌ |
| 419 | 0.0119 | 0.638 | ❌ |
| 31 | 0.0114 | 0.492 | ❌ |
| 511 | 0.0111 | 0.822 | ❌ |
| 351 | 0.0111 | 0.644 | ❌ |
| 33 | 0.0109 | 1.2×10⁻⁴ | ✅ |
| 433 | 0.0096 | 0.989 | ❌ |

SHAP 상위 10개 중 **2개(Sensor 59, Sensor 33)만 ANOVA로도 유의미**했다. 나머지 8개는 모델이 중요하다고 본 것과 별개로, 단순 평균 비교로는 양품/불량이 통계적으로 구분되지 않는다는 뜻이다. 이는 모델이 단일 변수의 평균 차이가 아니라 여러 센서의 비선형 조합·상호작용을 학습했음을 시사하며, Sensor 59·33은 두 가지 독립적인 방법(모델 기반/전통 통계 기반)에서 모두 검증된 만큼 실제 공정 원인 분석의 최우선 후보로 신뢰도가 높다.

## Spotfire 시각화

**판정 결과 분포**: 테스트셋 314개 예측 결과를 TP/TN/FP/FN으로 분류. 초록(TP)·회색(TN)이 "맞춘 것", 빨강(FN)이 "가장 나쁜 결과(불량을 놓침)".

![판정 결과 분포](spotfire/screenshots/prediction_results.png)

**SHAP 중요도 상위 15개 센서**: Sensor 59가 압도적으로 중요, 그다음 Sensor 95·213이 비슷한 수준으로 뒤를 이음.

![SHAP 중요도](spotfire/screenshots/shap_importance.png)

**Sensor 59 값 vs 예측 확률**: 회색(TN) 덩어리 안에 빨간 점(FN)이 섞여 있는 것을 볼 수 있다 — 이 놓친 불량들은 Sensor 59 값과 예측 확률이 정상 샘플과 비슷해서, 이 센서 하나만으로는 구분이 어려웠던 경우다. (참고: 모델의 판정 임계값은 0.227로, 이 값 이상이면 불량으로 판정)

![Sensor 59 vs 예측확률](spotfire/screenshots/sensor_vs_probability.png)

**Sensor 59 Box Plot (양품 vs 불량)**: ANOVA로 가장 유의미했던 Sensor 59의 분포를 그룹별로 비교. 양품(파랑) 중앙값 0.44 vs 불량(빨강) 중앙값 11.56으로 두 그룹의 박스가 거의 겹치지 않을 만큼 뚜렷하게 구분된다.

![Sensor 59 Box Plot](spotfire/screenshots/box_plot.png)

원본 대시보드: [`spotfire/secom_analysis.dxp`](spotfire/secom_analysis.dxp) (TIBCO Spotfire 필요)

## 한계 및 향후 개선 방향

- **근본적 어려움**: 실제 불량 샘플이 83개(train 기준)뿐이라 SMOTE로 늘려도 정보량 자체가 부족함. SECOM은 학계에서도 "어려운 불균형 데이터셋"으로 알려져 있음.
- **Precision이 낮음**: 실무 적용 시 오탐이 많아 추가 검토 인력이 필요할 수 있음. 비용 구조에 따라 임계값을 더 조정할 여지 있음.
- **개선 방향**: 피처 엔지니어링(센서 간 상호작용, 시계열 특성 활용), 다른 리샘플링 기법(ADASYN 등) 비교, 앙상블(모델 스태킹) 시도.

## 산출물

- 노트북: [`notebooks/01_eda.ipynb`](notebooks/01_eda.ipynb), [`notebooks/02_preprocessing.ipynb`](notebooks/02_preprocessing.ipynb), [`notebooks/03_modeling.ipynb`](notebooks/03_modeling.ipynb), [`notebooks/04_spotfire_export.ipynb`](notebooks/04_spotfire_export.ipynb), [`notebooks/05_inference_demo.ipynb`](notebooks/05_inference_demo.ipynb)
- 저장된 모델/전처리 도구: `models/`
- Spotfire 대시보드 + 시각화 데이터: `spotfire/`
