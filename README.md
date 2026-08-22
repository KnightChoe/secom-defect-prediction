# SECOM 반도체 공정 불량 예측

UCI SECOM 데이터셋(반도체 제조 공정 센서 측정값)을 활용해 공정 불량(pass/fail)을 예측하는 프로젝트입니다.

## 데이터

- 출처: [UCI Machine Learning Repository - SECOM](https://archive.ics.uci.edu/dataset/179/secom)
- 590개 센서 피처 + 라벨(양품/불량), 약 1567개 샘플
- 불량 비율 약 6.6%로 클래스 불균형이 심함

## 프로젝트 구조

```
data/          원본 데이터
notebooks/     탐색적 분석(EDA) 및 실험 노트북
models/        저장된 전처리 도구(imputer, scaler) 및 학습된 모델
src/           재사용 가능한 전처리/모델링 코드
requirements.txt  의존성 목록
```

## 결과

최종 모델과 성능, SHAP 해석, 한계점은 [RESULTS.md](RESULTS.md)에 정리했습니다.

## 환경 설정

```bash
venv/Scripts/python.exe -m pip install -r requirements.txt
```

## 진행 상황

- [x] 프로젝트 환경 세팅
- [x] EDA
- [x] 전처리 / 클래스 불균형 처리
- [x] 모델링 (Logistic Regression / Random Forest / XGBoost 비교, 임계값 튜닝, SHAP 해석)
- [x] 평가 및 결과 정리 ([RESULTS.md](RESULTS.md))
- [x] Spotfire로 결과 시각화 (`spotfire/secom_analysis.dxp`)
- [x] 더미 데이터 추론 데모 (+ LLM 리포트 생성 구조) — [`notebooks/05_inference_demo.ipynb`](notebooks/05_inference_demo.ipynb)
- [ ] LLM 위키
