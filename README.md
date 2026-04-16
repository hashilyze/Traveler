# Traveler

Traveler는 Google Maps/Places 기반 음식점 검색과 BPR(Bayesian Personalized Ranking) 기반 음식점 추천 기능을 제공하는 여행자용 웹 애플리케이션입니다.

## 주요 기능

- 음식점 검색
- 음식점 상세 정보 조회
- Google Maps 기반 길찾기
- 사용자 ID 기반 음식점 추천
- 프론트엔드 서버와 추천 API 서버 분리

## 프로젝트 구조

```text
Traveler/
├─ frontend/          # Express 기반 웹 서버 및 정적 프론트엔드
│  ├─ public/         # 화면, 라우트, 컴포넌트, 스타일 파일
│  ├─ package.json
│  └─ server.js
├─ backend/           # Flask 기반 추천 API 서버
│  ├─ BPR/            # 추천 모델 로직
│  ├─ Model/          # SQLAlchemy 모델
│  ├─ docker-compose.yml
│  ├─ requirements.txt
│  └─ server.py
└─ README.md
```

## 기술 스택

### Frontend

- Node.js
- Express
- Vanilla JavaScript
- Google Maps JavaScript API
- Google Places API

### Backend

- Python
- Flask
- Flask-SQLAlchemy
- MySQL
- PyTorch
- NumPy / Pandas / SciPy

## 사전 준비

- Node.js
- Python 3.11
- Docker 및 Docker Compose
- Google Maps Platform API 키
- 백엔드 실행에 필요한 DB 초기화 SQL 및 설정 파일

프론트엔드는 `GOOGLE_API_KEY` 환경 변수를 사용합니다.

```env
GOOGLE_API_KEY=your_google_maps_api_key
PORT=8080
```

현재 `frontend/server.js`는 Docker 환경 기준으로 `/googlemap/.env`를 읽도록 설정되어 있습니다. 로컬에서 실행할 경우 환경에 맞게 `.env` 경로를 조정하거나 실행 환경에 환경 변수를 직접 주입해야 합니다.

백엔드는 `backend/secret/config.py`와 `backend/secret/db/...` 아래의 DB 설정 및 초기화 파일을 필요로 합니다. 이 파일들은 보안 정보와 데이터 덤프를 포함할 수 있으므로 저장소에 없을 수 있습니다.

## 실행 방법

### 1. 추천 API 및 DB 실행

```bash
cd backend
docker compose up
```

실행 후 추천 API는 기본적으로 다음 주소에서 동작합니다.

```text
http://localhost:5000
```

추천 API 예시:

```text
GET /recommend/{user_id}?k=10
```

### 2. 프론트엔드 실행

```bash
cd frontend
npm install
npm start
```

프론트엔드는 기본적으로 다음 주소에서 실행됩니다.

```text
http://localhost:8080
```

## API 개요

### Frontend Server

| Method | Endpoint | 설명 |
| --- | --- | --- |
| GET | `/api/config` | 클라이언트에 Google API 키 전달 |
| GET | `/api/places?query={keyword}` | Google Places Text Search 호출 |
| GET | `/api/detail?place_id={place_id}` | Google Places Detail 호출 |
| GET | `/api/recommends?query={user_id}` | 추천 API 서버 호출 |
| GET | `/api/exactPlaces` | 이름과 좌표 기반 주변 장소 검색 |

### Backend Recommender API

| Method | Endpoint | 설명 |
| --- | --- | --- |
| GET | `/` | 추천 API 상태 메시지 |
| GET | `/recommend/{user_id}` | 사용자 ID 기반 음식점 추천 |

## 화면

### 메인 화면

![main 화면](https://github.com/user-attachments/assets/5d6e997f-0927-4cf8-85ee-7c721c1fab91)

### 추천 기능

![recommend](https://github.com/user-attachments/assets/acb8ab6d-86c9-4a60-8bee-fff1dfb885a0)

### 검색 기능

![Search](https://github.com/user-attachments/assets/4204e509-0a06-44b2-9959-049bfe3c55de)

### 음식점 상세 정보

![new_detail](https://github.com/user-attachments/assets/ec0a907d-c0e2-422d-8d3b-2a803c798903)

### 음식점 길찾기

![new_findRoute](https://github.com/user-attachments/assets/92b02682-dcc1-4474-8418-9c1b1a291d36)

## 라이선스

각 하위 프로젝트의 라이선스 파일을 참고하세요.

- `frontend/LICENSE`
- `backend/LICENSE`
