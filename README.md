# isazspotify

# Music Popularity Prediction Using Audio Features

### 팀 ISAZ 기계학습 프로젝트

**팀원:** LIN LIN MYAT AUNG · PUREVSUREN KHATANBUUVEI · SANDI JOHN · SHWE YEE PHOO · ZHU JIAQI

---

## 1. 프로젝트 개요

본 프로젝트는 Spotify 음악 데이터의 오디오 특성(Audio Features)을 활용하여 음악의 인기도(Popularity)를 예측하는 기계학습 프로젝트이다.

음악의 인기도는 아티스트의 인지도, 마케팅, 발매 시기, SNS 트렌드 등 다양한 외부 요인의 영향을 받는다. 본 프로젝트에서는 이러한 외부 요인을 제외하고 음악 자체의 오디오 특성만으로 인기도를 어느 정도 예측할 수 있는지 분석하였다.

총 다섯 가지 회귀 모델을 학습하고 동일한 테스트 데이터셋에서 성능을 비교하였다. 또한 Ablation Study와 Error Analysis를 통해 오디오 특성의 예측 기여도 및 모델의 한계를 분석하였다.

---

## 2. 프로젝트 목표

1. 음악의 오디오 특성과 인기도 사이의 관계를 분석한다.
2. 다양한 회귀 모델을 활용하여 음악의 인기도를 예측한다.
3. 모델별 예측 성능을 비교한다.
4. Ablation Study를 통해 주요 오디오 특성의 예측 기여도를 분석한다.
5. 예측 오차가 큰 곡들의 특징과 모델의 한계를 분석한다.
6. 오디오 특성만을 활용한 음악 인기도 예측의 가능성을 평가한다.

---

## 3. 데이터셋

본 프로젝트에서는 공개된 Spotify Tracks Dataset을 사용하였다.

**데이터셋 출처:**  
[Kaggle – Spotify Tracks Dataset](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset)

### 3.1 데이터 구성

| 구분 | 데이터 수 |
|---|---:|
| 전처리 후 전체 데이터 | 89,741 |
| Training Dataset | 71,792 |
| Test Dataset | 17,949 |
| Training / Test 비율 | 80% / 20% |
| 입력 특성 수 | 7 |
| 예측 대상 | Popularity |

### 3.2 입력 특성 (Input Features)

| Feature | 설명 |
|---|---|
| Danceability | 음악이 춤추기에 얼마나 적합한지 나타내는 값 |
| Energy | 음악의 에너지와 강도 |
| Tempo | 음악의 빠르기(BPM) |
| Valence | 음악이 전달하는 긍정적인 분위기의 정도 |
| Acousticness | 음악의 어쿠스틱 특성 |
| Loudness | 음악의 전체적인 음량(dB) |
| Instrumentalness | 보컬이 없는 연주곡일 가능성 |

### 3.3 예측 대상 (Target Variable)

- Popularity
- 값의 범위: 0~100
- 문제 유형: Regression

---

## 4. 데이터 전처리 및 탐색적 데이터 분석

### 4.1 EDA (Exploratory Data Analysis)

- 데이터의 기본 구조 및 통계량 확인
- 결측치 및 중복 데이터 확인
- Popularity 분포 분석
- Audio Feature 분포 분석
- 입력 특성과 Popularity 사이의 관계 분석

### 4.2 Data Preprocessing

- 필요한 오디오 특성 7개 선택
- 입력 특성(X)과 예측 대상(y) 분리
- 학습 데이터와 테스트 데이터 분리
- 모델에 필요한 Feature Scaling 적용
- 공통 Training 및 Test Dataset 생성
- 곡 식별 및 오류 분석을 위한 Test Metadata 생성

모든 모델은 동일한 공통 Training Dataset과 Test Dataset을 사용하였다.

MLP의 모델 선정 과정에서는 학습 데이터를 다시 Sub-Training Set과 Validation Set으로 분리하였다. StandardScaler는 학습에 사용하는 데이터에만 적합시켜 데이터 누출을 방지하였다.

---

## 5. 머신러닝 모델

본 프로젝트에서는 지도학습(Supervised Learning) 기반의 다섯 가지 회귀 모델을 사용하였다.

### 5.1 Linear Regression

오디오 특성과 인기도 사이의 선형 관계를 학습하는 기본 회귀 모델이다.

다른 모델의 성능 개선 정도를 비교하기 위한 Baseline Model로 사용하였다.

### 5.2 KNN Regressor

오디오 특성이 유사한 주변 데이터의 인기도를 활용하여 새로운 곡의 인기도를 예측한다.

이웃의 수에 따른 예측 성능을 비교하였다.

### 5.3 Decision Tree Regressor

결정 트리를 활용하여 오디오 특성과 인기도 사이의 비선형적인 관계를 학습한다.

트리의 최대 깊이에 따른 성능 변화와 과적합(Overfitting)을 분석하였다.

최종 선택된 Hyperparameter:

- max_depth: 5

### 5.4 Random Forest Regressor

여러 결정 트리의 예측 결과를 결합하는 Ensemble Learning 모델이다.

Grid Search와 Cross-Validation을 활용하여 Hyperparameter를 탐색하고 Feature Importance를 분석하였다.

최종 선택된 Hyperparameter:

- n_estimators: 200
- max_depth: None
- random_state: 42

### 5.5 MLP Regressor

다층 퍼셉트론(Multi-Layer Perceptron)을 활용하여 오디오 특성과 인기도 사이의 비선형적인 관계를 학습한다.

다음 네 가지 신경망 구조를 비교하였다.

| Experiment | Hidden Layers | Activation |
|---|---|---|
| 1 | (64,) | ReLU |
| 2 | (64, 32) | ReLU |
| 3 | (128, 64, 32) | ReLU |
| 4 | (64, 32) | Tanh |

Early Stopping을 적용하고 Validation RMSE를 기준으로 최적의 모델 구조를 선정하였다.

최종 선택된 모델:

- Hidden Layers: (128, 64, 32)
- Activation: ReLU
- Optimizer: Adam
- Final Training Epochs: 66

선정된 모델은 전체 Training Dataset으로 재학습한 후 Test Dataset에서 평가하였다.

---

## 6. 모델 평가 방법

모든 모델은 동일한 17,949개의 Test Track을 대상으로 평가하였다.

### 평가 지표

| Metric | 설명 | 평가 기준 |
|---|---|---|
| MAE | 실제값과 예측값 사이의 평균 절대 오차 | 낮을수록 우수 |
| RMSE | 큰 예측 오차에 더 큰 영향을 주는 평가 지표 | 낮을수록 우수 |
| R² | 모델이 실제 인기도의 변동을 설명하는 정도 | 높을수록 우수 |

### Prediction Validation

모델별 예측 결과를 비교하기 전에 다음 항목을 검증하였다.

- 데이터 개수 일치 여부
- Prediction CSV의 열 구조
- 실제 Popularity 값의 일치 여부
- 결측치 및 비유한 값 존재 여부
- Test Index 일치 여부(제공된 경우)
- Track ID 일치 여부(제공된 경우)

다섯 가지 모델 모두 적용 가능한 검증 항목을 통과하였다.

---

## 7. 최종 모델 성능 비교

### 7.1 Master Model Comparison

| Rank | Model | MAE | RMSE | R² |
|---:|---|---:|---:|---:|
| 1 | **Random Forest** | **13.8961** | **18.0453** | **0.2201** |
| 2 | KNN Regressor | 13.9385 | 18.3274 | 0.1955 |
| 3 | MLP Regressor | 15.6444 | 19.4869 | 0.0905 |
| 4 | Decision Tree | 16.2941 | 19.9497 | 0.0468 |
| 5 | Linear Regression | 16.7022 | 20.1810 | 0.0245 |

모델 순위는 Test RMSE를 기준으로 정리하였다.

Random Forest는 세 가지 평가 지표에서 모두 가장 우수한 Test 성능을 기록하였다.

### 7.2 성능 비교 시각화

#### MAE Comparison

![MAE Comparison](result/figures/mae_comparison.png)

#### RMSE Comparison

![RMSE Comparison](result/figures/rmse_comparison.png)

#### R² Comparison

![R2 Comparison](result/figures/r2_comparison.png)

### 7.3 Linear Regression 대비 성능 개선

| Model | MAE 감소율 | RMSE 감소율 |
|---|---:|---:|
| Random Forest | 16.80% | 10.58% |
| KNN Regressor | 16.55% | 9.18% |
| MLP Regressor | 6.33% | 3.44% |
| Decision Tree | 2.44% | 1.15% |
| Linear Regression | 0.00% | 0.00% |

Random Forest와 KNN의 실험 결과는 오디오 특성과 인기도 사이의 비선형적인 관계를 활용하는 것이 예측 성능 개선에 도움이 될 수 있음을 보여준다.

다만 Random Forest의 R²는 0.2201로, 전체 인기도 변동의 약 22.01%를 설명하는 수준이다.

---

## 8. Ablation Study

오디오 특성이 예측 성능에 미치는 영향을 분석하기 위해 Random Forest를 활용한 Ablation Study를 진행하였다.

동일한 Training-Validation Split 및 Hyperparameter 설정을 유지하면서 Danceability, Energy, Loudness를 각각 제거한 후 모델을 재학습하였다.

### 8.1 실험 결과

| Configuration | MAE | RMSE | R² |
|---|---:|---:|---:|
| All Features | 14.0897 | 18.2232 | 0.2104 |
| Without Danceability | 14.3676 | 18.4913 | 0.1870 |
| Without Energy | 14.3181 | 18.3966 | 0.1953 |
| Without Loudness | 14.3188 | 18.4527 | 0.1904 |

위 결과는 Training Dataset 내부에서 분리한 Validation Set을 기준으로 계산하였다.

![Ablation Study](result/figures/ablation_rmse_comparison.png)

### 8.2 Feature Impact Analysis

| Removed Feature | RMSE 증가량 | RMSE 증가율 |
|---|---:|---:|
| Danceability | +0.2681 | 1.47% |
| Loudness | +0.2295 | 1.26% |
| Energy | +0.1734 | 0.95% |

![Feature Impact](result/figures/ablation_feature_impact.png)

모든 오디오 특성을 사용한 모델이 가장 좋은 Validation 성능을 기록하였다.

개별 제거 실험을 수행한 세 가지 특성 중 Danceability를 제거했을 때 성능 저하가 가장 크게 나타났다.

이는 해당 실험 조건에서 Danceability가 유용한 예측 정보를 제공한다는 것을 보여준다.

---

## 9. Error Analysis

Test Dataset에서 가장 우수한 성능을 기록한 Random Forest의 예측 결과를 대상으로 추가적인 오류 분석을 진행하였다.

### 9.1 Prediction Error Summary

| 항목 | 결과 |
|---|---:|
| 전체 Test Track | 17,949 |
| Mean Absolute Error | 13.8961 |
| Median Absolute Error | 11.1800 |
| Maximum Absolute Error | 95.1845 |
| Mean Signed Error | -0.3688 |
| Overestimation | 9,331 |
| Underestimation | 8,529 |
| Exact Prediction | 89 |

![Error Distribution](result/figures/signed_error_distribution.png)

평균 Signed Error는 0에 가까웠지만 과대 예측과 과소 예측이 서로 상쇄될 수 있으므로, 이를 높은 예측 정확도의 근거로 볼 수는 없다.

### 9.2 Top 10 Largest Prediction Errors

| Rank | Track | Actual | Predicted |
|---:|---|---:|---:|
| 1 | I Ain't Worried | 96.00 | 0.82 |
| 2 | I Love You So | 89.00 | 1.05 |
| 3 | La Llevo Al Cielo | 88.00 | 1.29 |
| 4 | First Class | 86.00 | 0.06 |
| 5 | Hot In It | 84.00 | 0.15 |
| 6 | Sunshine | 83.00 | 1.02 |
| 7 | bad guy | 84.00 | 2.32 |
| 8 | The Business | 82.00 | 1.14 |
| 9 | Feliz Cumpleaños Ferxxo | 84.00 | 3.26 |
| 10 | SEJODIOTO | 79.00 | 0.76 |

![Top 10 Errors](result/figures/top10_prediction_errors.png)

오차가 가장 큰 10개 곡 모두 과소 예측(Underestimation)에 해당하였다.

이는 모델이 일부 높은 인기도의 곡을 예측하는 데 큰 어려움을 겪고 있음을 보여준다.

### 9.3 Actual vs. Predicted Popularity

![Actual vs Predicted](result/figures/actual_vs_predicted_popularity.png)

대부분의 예측값이 중간 수준의 인기도에 집중되는 경향을 보였다.

특히 실제 인기도가 높은 곡에서 큰 과소 예측이 발생하였다.

### 9.4 Popularity Group Analysis

| Popularity Group | Tracks | MAE | Mean Signed Error |
|---|---:|---:|---:|
| 0–20 | 5,002 | 17.0724 | +16.9207 |
| 20–40 | 6,036 | 7.4036 | +4.3905 |
| 40–60 | 5,239 | 12.9362 | -12.6379 |
| 60–80 | 1,581 | 29.6822 | -29.6718 |
| 80–100 | 91 | 50.9465 | -50.9465 |

![Prediction Bias](result/figures/prediction_bias_by_popularity.png)

낮은 인기도의 곡은 과대 예측하고 높은 인기도의 곡은 과소 예측하는 경향을 확인하였다.

특히 가장 높은 인기도 그룹에서는 실제 평균 인기도가 85.07점이지만 평균 예측값은 34.12점에 불과하였다.

---

## 10. 추가 분석

### 10.1 Training and Test Popularity Distribution

![Popularity Distribution](result/figures/train_test_popularity_distribution.png)

Training Dataset과 Test Dataset은 유사한 인기도 분포를 보였다.

그러나 Training Dataset에서 인기도가 80점을 초과하는 곡은 전체 71,792개 중 410개(0.57%)에 불과하였다.

이러한 데이터 불균형은 높은 인기도의 곡에 대한 예측 성능이 낮은 원인 중 하나일 가능성이 있다.

### 10.2 Audio Feature Profile Analysis

오차가 가장 큰 10개 곡과 다른 높은 인기도의 곡들의 오디오 특성을 비교하였다.

Top 10 Error Track은 다른 고인기도 곡에 비해 상대적으로 높은 Danceability를 보였다.

다만 이러한 특성이 큰 예측 오차를 발생시킨 직접적인 원인인지는 추가적인 실험이 필요하다.

### 10.3 Artist-Level Analysis

특정 아티스트와 관련된 Test Track의 실제 인기도와 다섯 가지 모델의 예측값을 비교하였다.

The Weeknd와 관련된 곡 중 실제 인기도가 5 이상인 7개 곡을 대상으로 분석하였다.

| Model | MAE | RMSE |
|---|---:|---:|
| KNN | 27.2924 | 33.0388 |
| Random Forest | 27.6166 | 32.8514 |
| Linear Regression | 31.3663 | 35.2793 |
| MLP | 31.8622 | 37.0926 |
| Decision Tree | 32.3375 | 35.9737 |

![Artist Model Comparison](result/figures/artist_model_mae_comparison.png)

KNN은 해당 곡들의 MAE에서 가장 우수한 성능을 기록하였으며, Random Forest는 RMSE에서 가장 우수한 성능을 기록하였다.

해당 분석은 일부 Test Track을 대상으로 한 기술적 분석이며 전체 모델의 선정 기준으로 사용하지 않았다.

---

## 11. 프로젝트 구조

```text
isazspotify/
├── data/
│   └── processed/
│       ├── X_train.csv
│       ├── X_test.csv
│       ├── y_train.csv
│       ├── y_test.csv
│       └── test_metadata.csv
│
├── notebooks/
│   ├── 01_eda_preprocessing.ipynb
│   ├── 02_linear_knn.ipynb
│   ├── 03_tree_models.ipynb
│   ├── 04_mlp_model.ipynb
│   └── 05_final_evaluation.ipynb
│
├── result/
│   ├── figures/
│   └── tables/
│
├── report/
├── src/
├── .gitignore
├── requirements.txt
└── README.md
```

### 주요 Notebook

| Notebook | 주요 내용 |
|---|---|
| 01_eda_preprocessing.ipynb | EDA 및 데이터 전처리 |
| 02_linear_knn.ipynb | Linear Regression 및 KNN |
| 03_tree_models.ipynb | Decision Tree 및 Random Forest |
| 04_mlp_model.ipynb | MLP 실험 및 Artist-Level Analysis |
| 05_final_evaluation.ipynb | 전체 모델 비교, Ablation Study, Error Analysis 및 최종 결론 |

---

## 12. 설치 및 실행 방법

### 12.1 Repository Clone

```bash
git clone https://github.com/andirioo/isazspotify.git
cd isazspotify
```

### 12.2 가상환경 생성

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

macOS / Linux:

```bash
source .venv/bin/activate
```

### 12.3 라이브러리 설치

```bash
pip install -r requirements.txt
```

주요 사용 라이브러리:

- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

### 12.4 Notebook 실행

VS Code 또는 Jupyter Notebook에서 가상환경의 Python Kernel을 선택한다.

전체 실험을 처음부터 재현하려면 원본 데이터셋과 전처리 데이터 경로를 확인한 후 다음 순서대로 실행한다.

```text
01_eda_preprocessing.ipynb
             ↓
02_linear_knn.ipynb
             ↓
03_tree_models.ipynb
             ↓
04_mlp_model.ipynb
             ↓
05_final_evaluation.ipynb
```

이미 전처리 데이터와 모델별 Prediction CSV가 존재하는 경우에는 최종 평가 Notebook을 실행하여 전체 모델 비교 및 분석을 확인할 수 있다.

각 모델의 예측 결과는 result/tables/에 저장되며, 시각화 결과는 result/figures/에 저장된다.

---

## 13. 최종 평가 결과 파일

### 13.1 CSV Tables

| 파일명 | 설명 |
|---|---|
| master_model_comparison.csv | 전체 모델 성능 비교 |
| model_performance_ranking.csv | 모델 성능 순위 |
| performance_improvement.csv | Baseline 대비 성능 개선 |
| prediction_validation.csv | 모델별 Prediction 검증 |
| ablation_study_results.csv | Ablation Study 결과 |
| ablation_feature_impact.csv | 특성 제거에 따른 성능 변화 |
| top10_prediction_errors.csv | 오차가 가장 큰 10개 곡 |
| popularity_group_error_analysis.csv | 인기도 구간별 오류 분석 |
| train_test_popularity_distribution.csv | 학습 및 테스트 데이터 분포 |
| top10_audio_feature_analysis.csv | 주요 오류 사례의 오디오 특성 |

### 13.2 Figures

| 파일명 | 설명 |
|---|---|
| mae_comparison.png | MAE 비교 |
| rmse_comparison.png | RMSE 비교 |
| r2_comparison.png | R² 비교 |
| ablation_rmse_comparison.png | Ablation RMSE 비교 |
| ablation_feature_impact.png | Feature Impact |
| top10_prediction_errors.png | 주요 오류 사례 |
| signed_error_distribution.png | 예측 오차 분포 |
| actual_vs_predicted_popularity.png | 실제값과 예측값 비교 |
| prediction_bias_by_popularity.png | 인기도 구간별 예측 편향 |
| train_test_popularity_distribution.png | Training/Test 분포 비교 |

최종 평가에서 생성된 CSV 10개와 PNG 10개에 대한 파일 존재 및 크기 검증을 완료하였다.

추가로 최종 성능 비교 관련 CSV 4개의 내용이 Notebook에서 계산한 원본 결과와 일치하는 것을 확인하였다.

---

## 14. 팀원별 역할

| Member | 담당 분야 | 주요 작업 |
|---|---|---|
| Member 1 | EDA & Data Preprocessing | 데이터 분석, 전처리, 공통 데이터셋 생성 |
| Member 2 | Linear Regression & KNN | 기본 회귀 모델 및 KNN 학습, 성능 평가 |
| Member 3 | Tree-Based Models | Decision Tree, Random Forest, Hyperparameter 탐색, Feature Importance |
| Member 4 | MLP Regressor | 신경망 구조 비교, Activation Function 실험, Artist-Level Analysis |
| Member 5 | Final Evaluation | 전체 모델 통합 평가, Ablation Study, Error Analysis, 결과 시각화 및 최종 결론 |

최종 통합 과정에서는 모델별 데이터 일관성, 모델 선정 절차, 결과 저장 방식 및 재현성을 개선하였다.

---

## 15. 프로젝트 한계

본 프로젝트의 실험 결과를 해석할 때 다음과 같은 한계를 고려해야 한다.

1. 음악 자체의 오디오 특성 7개만을 사용하였으므로 아티스트 인지도, 마케팅, 발매 시기, SNS 트렌드 등의 외부 요인을 반영하지 못하였다.

2. 높은 인기도의 곡이 Training Dataset에서 차지하는 비율이 매우 낮았다.

3. Ablation Study는 전체 7개 특성 중 3개 특성에 대해서만 수행하였다.

4. Top 10 Error Analysis 및 Artist-Level Analysis는 제한된 표본을 대상으로 하였다.

5. Linear Regression과 KNN의 Prediction CSV에는 Test Index 및 Track ID가 포함되어 있지 않아 데이터 순서와 실제 인기도 값으로 일치 여부를 검증하였다.

6. 모델별 Hyperparameter 탐색 및 Validation 방식에 차이가 존재한다.

7. 프로젝트 개발 과정에서 동일한 Test Dataset의 성능을 이전에도 확인하였기 때문에 완전히 독립적인 최종 평가 데이터로 간주하기 어렵다.

---

## 16. 향후 개선 방향

- 아티스트 인지도 및 발매 관련 특성 추가
- Playlist 노출 및 시간에 따른 인기도 변화 정보 활용
- 높은 인기도의 곡에 대한 학습 성능 개선
- 전체 7개 Audio Feature에 대한 Ablation Study 진행
- 모든 모델에 일관된 Validation 및 Hyperparameter Selection 방식 적용
- 유사한 오디오 특성을 가지지만 인기도 차이가 큰 곡들에 대한 추가 분석
- 새로운 독립적인 Test Dataset을 활용한 일반화 성능 평가

---

## 17. 최종 결론

본 프로젝트에서는 Spotify 음악 데이터의 오디오 특성만을 활용하여 음악의 인기도를 예측하는 다섯 가지 회귀 모델을 개발하고 비교하였다.

Random Forest가 MAE 13.8961, RMSE 18.0453, R² 0.2201로 가장 우수한 Test 성능을 기록하였다.

Ablation Study에서는 모든 오디오 특성을 사용했을 때 가장 좋은 성능을 보였으며, 개별 제거 실험을 진행한 세 가지 특성 중 Danceability의 제거가 가장 큰 성능 저하를 발생시켰다.

Error Analysis에서는 높은 인기도를 가진 곡이 크게 과소 예측되는 경향을 확인하였다.

최종적으로 오디오 특성은 음악의 인기도를 예측하는 데 일정 수준의 정보를 제공하지만, 음악의 인기도를 충분히 설명하기에는 한계가 있음을 확인하였다.

따라서 본 프로젝트는 음악의 상업적 성공을 정확하게 예측하는 시스템보다는 오디오 특성 기반 인기도 예측의 가능성과 한계를 탐색하는 기계학습 연구로서 의미를 가진다.

---

**Team ISAZ | Machine Learning Project**