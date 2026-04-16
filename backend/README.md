# Traveler Backend

Traveler의 음식점 추천 API 서버입니다. Flask 애플리케이션이 사용자 ID를 입력받아 BPR(Bayesian Personalized Ranking) 모델 기반 추천 음식점 목록을 반환합니다.

## 주요 기능

- 사용자 ID 기반 음식점 추천
- 추천 결과의 음식점 이름, 위도, 경도 조회
- MySQL 데이터베이스 연동
- Docker Compose 기반 MySQL 및 추천 API 실행

## 기술 스택

- Python 3.11
- Flask
- Flask-SQLAlchemy
- MySQL 8.0
- PyTorch
- NumPy / Pandas / SciPy
- Docker / Docker Compose

## 디렉터리 구조

```text
backend/
├─ BPR/
│  └─ BPR.py              # 추천 모델 로직
├─ Model/
│  ├─ Business.py         # 음식점 모델
│  └─ User.py             # 사용자 모델
├─ Dockerfile
├─ docker-compose.yml
├─ requirements.txt
└─ server.py              # Flask API 서버
```

## 필요한 설정 파일

백엔드는 DB 연결 설정과 초기화 SQL 파일을 필요로 합니다.

```text
backend/
└─ secret/
   ├─ config.py
   └─ db/
      ├─ init.sql
      └─ Dump/
         ├─ traveler_business.sql
         └─ traveler_user.sql
```

`secret/config.py`는 Flask 설정 객체인 `Config`를 제공해야 합니다. 예시는 다음과 같습니다.

```python
class Config:
    SQLALCHEMY_DATABASE_URI = "mysql+pymysql://root:1234@db:3306/traveler"
    SQLALCHEMY_TRACK_MODIFICATIONS = False
```

Docker Compose로 실행할 때는 `db`가 MySQL 컨테이너의 서비스 이름입니다. 로컬에서 직접 실행하는 경우에는 DB 호스트를 로컬 환경에 맞게 수정해야 합니다.

## Docker Compose 실행

```bash
docker compose up
```

구성되는 서비스:

| Service | 설명 | Port |
| --- | --- | --- |
| `db` | MySQL 8.0 데이터베이스 | `3306` |
| `recommender` | Flask 추천 API | `5000` |

추천 API 기본 주소:

```text
http://localhost:5000
```

## 로컬 실행

Docker Compose를 사용하지 않고 직접 실행하려면 Python 의존성을 설치한 뒤 서버를 실행합니다.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python server.py
```

Windows PowerShell에서는 가상환경 활성화 명령이 다음과 같습니다.

```powershell
.\.venv\Scripts\Activate.ps1
```

로컬 실행 시에는 `secret/config.py`의 DB 접속 주소가 실제 MySQL 주소를 가리켜야 합니다.

## API

### 상태 확인

```http
GET /
```

응답 예시:

```text
It is recommender API
```

### 음식점 추천

```http
GET /recommend/{user_id}?k=10
```

요청 파라미터:

| 이름 | 위치 | 설명 |
| --- | --- | --- |
| `user_id` | path | 추천 대상 사용자 ID |
| `k` | query | 추천 음식점 개수. 기본값은 `10` |

응답 예시:

```json
{
  "user": {
    "id": 1,
    "name": "user name"
  },
  "restaurants": {
    "count": 10,
    "list": [
      {
        "id": 123,
        "name": "restaurant name",
        "longitude": 127.0,
        "latitude": 37.5
      }
    ]
  }
}
```

사용자가 존재하지 않거나 추천 모델에서 사용자 인덱스를 찾지 못하면 다음 응답을 반환합니다.

```json
{
  "message": "Not found user"
}
```

## 프론트엔드 연동

프론트엔드 서버는 추천 기능에서 다음 API를 호출합니다.

```text
GET /recommend/{user_id}
```

Docker Compose 네트워크에서는 프론트엔드가 다음 주소로 접근하도록 구성할 수 있습니다.

```text
http://recommender:5000/recommend/{user_id}
```

로컬에서 직접 연동할 경우에는 다음 주소를 사용합니다.

```text
http://localhost:5000/recommend/{user_id}
```

## 라이선스

이 프로젝트의 라이선스는 `LICENSE` 파일을 참고하세요.
