# 서울대공원 입장객 수와 미세먼지 농도

성균관대학교 데이터분석입문 팀 프로젝트입니다. **종로의 미세먼지 농도만으로 서울대공원의 일별 입장객 수를 얼마나 설명할 수 있을까?** 평일과 주말, 전체 입장객과 유료 입장객으로 나누어 단순선형회귀를 적용했습니다.

네 집단의 회귀 기울기는 모두 양수였지만 결정계수는 **0.0034~0.0370**이었습니다. 이 자료에서 미세먼지 농도 한 변수로 설명되는 일별 입장객 수의 변동은 모든 집단에서 4% 미만입니다.

[분석 노트북](Project_Final-1.ipynb) · [PDF 보고서](Analyzing%20the%20correlation%20between%20visitors%20to%20Seoul%20Grand%20Park%20and%20fine%20dust.pdf) · [최종 보고서 DOCX](152.%20명율합작%20최종%20보고서.docx)

## 1. 데이터와 표본 선정

| 자료 | 사용한 열 | 기간 |
| --- | --- | --- |
| [서울대공원 입장객](서울대공원%20입장객_1_10.csv) | 날짜, 요일, 일합계, 유료일계 | 2022년 1월 1일~10월 31일 |
| [종로 미세먼지](종로미세먼지_1_10.csv) | 측정일자, 미세먼지 농도(µg/m³) | 같은 기간 |

두 CSV의 날짜는 304행 모두 같은 순서로 대응합니다. 노트북의 평일 분석은 공휴일 처리를 위해 원본 행 인덱스 67, 124, 151, 156, 251, 254를 제외했습니다. 유료 입장객 분석에서는 미세먼지 농도가 80 µg/m³를 초과한 날도 제외했습니다.

## 2. 회귀 결과와 해석

설명 변수는 일별 미세먼지 농도, 반응 변수는 일별 입장객 수입니다. 기울기는 농도가 1 µg/m³ 높아질 때 회귀선에서 예상되는 인원 차이를 나타냅니다. R²는 표본에서 회귀선이 설명하는 변동의 비율입니다.

| 입장객 기준 | 구분 | 분석 일수 | 기울기 | R² |
| --- | --- | ---: | ---: | ---: |
| 전체 | 평일 | 210 | +16.58 | 0.0264 |
| 전체 | 주말 | 88 | +73.37 | 0.0370 |
| 유료 | 평일 | 202 | +5.97 | 0.0034 |
| 유료 | 주말 | 86 | +62.18 | 0.0216 |

주말의 기울기는 평일보다 크지만, 주말 전체 입장객의 R²도 0.0370입니다. 기울기의 크기와 설명력을 구분해야 합니다. 측정소와 공원의 위치가 다르고 계절, 날씨, 행사 등 다른 요인을 통제하지 않았으므로 인과관계를 추론하기 어렵습니다.

## 3. 결과 재현

저장소 루트에서 다음 명령으로 분석 환경을 준비합니다.

```sh
python -m pip install jupyterlab pandas matplotlib scikit-learn
jupyter lab Project_Final-1.ipynb
```

현재 저장소의 두 CSV는 모두 UTF-8로 읽을 수 있습니다. 원본 노트북에서 미세먼지 CSV에 지정한 `cp949`를 `utf-8-sig`로 바꾸면 이 파일과 맞습니다.

<details>
<summary>두 CSV에서 표본 수, 기울기, R²를 다시 계산하는 코드</summary>

```python
import pandas as pd
from sklearn.linear_model import LinearRegression

visits = pd.read_csv("서울대공원 입장객_1_10.csv", encoding="utf-8-sig")
air = pd.read_csv("종로미세먼지_1_10.csv", encoding="utf-8-sig")
assert len(visits) == len(air) == 304
assert visits["날짜"].astype(str).equals(air["측정일자"].astype(str))

pm = air["미세먼지(㎍/㎥)"]
holiday = visits.index.isin([67, 124, 151, 156, 251, 254])
groups = {
    "평일": visits["요일"].isin(list("월화수목금")) & ~holiday,
    "주말": visits["요일"].isin(["토", "일"]),
}

for column in ["일합계", "유료일계"]:
    for day, selected in groups.items():
        keep = selected if column == "일합계" else selected & (pm <= 80)
        X = pm.loc[keep].to_frame()
        y = visits.loc[keep, column]
        model = LinearRegression().fit(X, y)
        print(column, day, len(X), round(model.coef_[0], 2), round(model.score(X, y), 4))
```

</details>

> 원본 노트북의 유료 입장객 그래프 두 곳은 전체 평일 모델의 계수를 사용합니다. 유료 입장객의 회귀선을 그릴 때는 각각 `n_weekday_model`과 `n_weekend_model`의 계수를 사용하세요. 위 표는 현재 CSV와 해당 집단별 분석 조건으로 다시 계산했습니다.

## 4. 팀원과 역할

| 이름 | 담당 |
| --- | --- |
| 이재욱 | 데이터 수집, 코드 개발 |
| 이환 | 코드 개발, 보고서 작성 |
| 정희진 | 발표 자료 제작 |
| 최준영 | 발표 영상 녹화 |
