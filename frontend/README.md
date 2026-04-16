# Traveler Frontend

Traveler의 프론트엔드 서버와 정적 웹 애플리케이션입니다. Express 서버가 정적 파일을 제공하고, Google Places API 및 백엔드 추천 API를 호출하는 중간 API 역할을 합니다.

## 주요 기능

- 음식점 키워드 검색
- 음식점 상세 정보 조회
- 음식점 사진 표시
- Google Maps 기반 길찾기
- 사용자 ID 기반 음식점 추천 결과 표시

## 기술 스택

- Node.js
- Express
- Vanilla JavaScript
- Google Maps JavaScript API
- Google Places API

## 디렉터리 구조

```text
frontend/
├─ public/
│  ├─ components/      # 화면 컴포넌트
│  ├─ routes/          # Home, Restaurant 라우트
│  ├─ store/           # 음식점 검색/추천 상태 관리
│  ├─ core/            # 공통 유틸리티
│  ├─ App.js
│  ├─ index.html
│  ├─ main.css
│  └─ main.js
├─ Dockerfile
├─ package.json
├─ package-lock.json
└─ server.js
```

## 환경 변수

프론트엔드 서버는 Google API 키를 사용합니다.

```env
GOOGLE_API_KEY=your_google_maps_api_key
PORT=8080
```

현재 `server.js`는 다음 경로에서 `.env` 파일을 읽습니다.

```js
dotenv.config({ path: "/googlemap/.env" });
```

Docker 환경이 아니라 로컬에서 직접 실행하는 경우에는 실행 환경에 맞게 `.env` 경로를 수정하거나, `GOOGLE_API_KEY`를 시스템 환경 변수로 설정해야 합니다.

## 실행 방법

```bash
npm install
npm start
```

기본 실행 주소:

```text
http://localhost:8080
```

## API

Express 서버는 클라이언트와 외부 API 사이의 프록시 역할을 합니다.

| Method | Endpoint | 설명 |
| --- | --- | --- |
| GET | `/api/config` | 클라이언트에 Google API 키 전달 |
| GET | `/api/places?query={keyword}` | Google Places Text Search API 호출 |
| GET | `/api/detail?place_id={place_id}` | Google Places Detail API 호출 |
| GET | `/api/recommends?query={user_id}` | 백엔드 추천 API 호출 |
| GET | `/api/exactPlaces?name={name}&latitude={lat}&longitude={lng}` | 이름과 좌표 기반 주변 장소 검색 |

## 백엔드 연동

추천 기능은 다음 주소의 백엔드 서비스를 호출합니다.

```text
http://recommender:5000/recommend/{user_id}
```

이 주소는 Docker Compose 내부 네트워크의 서비스 이름을 기준으로 합니다. 로컬에서 프론트엔드만 직접 실행할 경우에는 `server.js`의 추천 API 주소를 로컬 백엔드 주소에 맞게 조정해야 합니다.

예시:

```text
http://localhost:5000/recommend/{user_id}
```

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

이 프로젝트의 라이선스는 `LICENSE` 파일을 참고하세요.
