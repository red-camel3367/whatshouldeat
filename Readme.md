
---

# 🍽️ Personal Menu Recommender (개인 맞춤형 메뉴 추천 시스템)

> **"오늘 뭐 먹지?"라는 끝없는 고민, 데이터와 AI로 해결하다.**

본 프로젝트는 사용자의 과거 식습관 데이터를 기반으로, **비지도 학습(Unsupervised Learning)**을 통해 취향을 분석하고 **현재의 기분과 상황**에 딱 맞는 메뉴를 추천해 주는 개인화 프로그램입니다.

---

## 📋 프로젝트 개요 (Overview)

식단 데이터를 학습하여 메뉴 간의 유사성을 파악(Clustering)합니다. 사용자가 "익숙한 맛"을 원할 때는 평소 즐겨 찾는 군집 내에서, "새로운 맛"을 원할 때는 군집에서 벗어난 메뉴를 추천하는 알고리즘을 지향합니다.

### 🎯 핵심 기능 (Key Features)

1. **식습관 데이터화**: 사용자의 섭취 메뉴를 체계적인 JSON 구조로 아카이빙합니다.
2. **취향 군집 분석 (Unsupervised Learning)**:
* 메뉴의 국적, 유형, 재료 등을 벡터화하여 비슷한 음식끼리 묶어냅니다.
* 나의 식성(Meat-lover, Noodle-lover 등)을 자동으로 파악합니다.


3. **상황별 맞춤 추천**:
* **Input**: 오늘의 기분, 선호하는 요리 국적, 탐험 욕구(익숙함 vs 새로움)
* **Output**: 최적의 메뉴 제안



---

## 💾 데이터 구조 (Data Structure)

모든 학습 데이터는 아래의 표준 `JSON` 포맷을 따릅니다. 재료와 요리 유형을 세분화하여 유사도 분석의 정확도를 높입니다.

### Data Schema

| Key | Description | Example |
| --- | --- | --- |
| `menu_name` | 대표 메뉴명 | 간장 계란밥 |
| `cuisine` | 요리 국적 | 한식 |
| `type` | 요리 유형 | 덮밥/비빔밥 |
| `main_ing` | 주재료 | 쌀밥, 계란 |
| `sub_ing` | 부재료 | 간장, 참기름 |

### Sample Data (`data.json`)

```json
[
  {
    "menu_name": "간장 계란밥",
    "cuisine": "한식",
    "type": "가정식/덮밥",
    "main_ing": ["쌀밥", "계란"],
    "sub_ing": ["간장", "참기름"]
  },
  {
    "menu_name": "그래놀라 요거트 볼",
    "cuisine": "양식",
    "type": "브런치/가벼운식사",
    "main_ing": ["그래놀라", "우유"],
    "sub_ing": ["꿀", "블루베리"]
  },
  {
    "menu_name": "마라탕",
    "cuisine": "중식",
    "type": "국물요리",
    "main_ing": ["건두부", "소고기"],
    "sub_ing": ["숙주", "청경채"]
  }
]

```

---

## 🧠 추천 알고리즘 로직 (Logic)

이 프로그램은 **K-Means Clustering** 혹은 **DBSCAN**과 같은 비지도 학습 모델을 사용합니다.

1. **데이터 전처리 (Preprocessing)**
* 텍스트 데이터(재료, 유형)를 **One-hot Encoding** 또는 **TF-IDF**를 통해 수치 벡터로 변환합니다.


2. **군집화 (Clustering)**
* 비슷한 특성을 가진 메뉴끼리 그룹화합니다. (예: '매운 국물 요리' 군집, '가벼운 브런치' 군집 등)


3. **사용자 쿼리 처리 (Query Processing)**
* **"익숙한 맛" 선택 시**: 사용자의 섭취 빈도가 가장 높은 군집(Cluster)의 중심점(Centroid)에 가까운 메뉴를 추천합니다.
* **"새로운 맛" 선택 시**: 기존 군집에서 거리가 먼 이상치(Outlier)나, 평소 선택하지 않던 군집의 메뉴를 추천합니다.



---

## 🚀 사용 가이드 (Getting Started)

### 1. 데이터 등록

`data/my_history.json` 파일에 본인이 먹었던 음식들을 양식에 맞춰 추가합니다. 데이터가 쌓일수록 추천의 정확도가 올라갑니다.

### 2. 프로그램 실행 및 옵션 선택

프로그램을 실행하면 다음과 같은 프롬프트가 나타납니다.

```bash
> 오늘의 기분은 어떠신가요? (ex: 우울함, 활기참)
: 피곤함

> 특별히 당기는 국적이 있나요? (Enter to skip)
: 한식

> 어떤 경험을 원하세요?
1. 늘 먹던 그 맛 (Familiar)
2. 새로운 도전 (New)
: 1

```

### 3. 결과 확인

```text
[추천 결과]
오늘은 피곤한 당신을 위해, 조리가 간편하고 속이 편안한 '간장 계란밥'을 추천합니다.
(유사도 점수: 98%)

```

---

## 🛠️ 기술 스택 (Tech Stack)

* **Language**: Python 3.x
* **Data Handling**: Pandas (JSON Parsing)
* **Machine Learning**: Scikit-learn (K-Means, TfidfVectorizer)
* **Interface**: CLI (Command Line Interface) or Streamlit (Web)

---