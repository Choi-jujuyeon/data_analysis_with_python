# 데이터 분석 · 머신러닝 학습 기록

**pandas 기초부터 공공데이터 분석, 머신러닝 실습까지 직접 해 본 「인공지능개론」 수업 과제 모음**

- **기간** · 2024.10 ~ 12 (개인)
- **사용** · Python · pandas · matplotlib · scikit-learn

---

## 1. 무엇을 했나

**같은 도구(pandas)로 표 다루기 → 실제 데이터 분석 → 모델 학습까지 단계를 밟아 갔다.**

| 폴더 | 내용 |
|---|---|
| [`pandas/`](pandas) | 교재 『차근차근 데이터 분석과 인공지능 with Python』 예제. DataFrame 만들기, 조회, 정렬, 조건 검색, 집계, 결측치 처리. 마지막 미션은 영화 데이터를 국적별로 집계한다 |
| [`analyzing_fine_dust_data/`](analyzing_fine_dust_data) | 2022년 미세먼지 데이터 분석. 계절별, 요일 · 시간대별 미세먼지(PM10) 농도를 그래프로 그리고, 초미세먼지(PM2.5)와 미세먼지의 분포를 비교한다 |
| [`ML_practice_publicData/`](ML_practice_publicData) | 공공데이터(사이버 범죄 발생 · 검거 건수)로 세 가지 모델을 실습했다. KNN 분류(`1.py`), 선형 회귀(`2.py`), K-Means 군집화(`3.py`) |

---

## 2. 실행하기

```bash
pip install pandas openpyxl matplotlib scikit-learn
python analyzing_fine_dust_data/Seasonal_pm10.py
```

> 스크립트는 작성할 때의 경로(`C:/AI/data_ai_with_python/...`)에서 엑셀 파일을 읽는다. 다른 위치에서 돌리려면 `read_excel(...)`의 경로를 저장소 안 파일(`analyzing_fine_dust_data/data/2022.xlsx` 등)로 바꾼다.
