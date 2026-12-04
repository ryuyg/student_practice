# student_practice

FastAPI와 MySQL로 회원 관리 기능을 만드는 백엔드 실습입니다. 웹 화면이나 JSON API에서 요청을 보내고, PyMySQL로 MySQL의 데이터를 읽고 변경하는 과정을 연습합니다.

| 단계 | 실습 내용 |
| --- | --- |
| **v1 · 한 파일로 회원 관리 구현** | `main.py`에서 회원가입, 목록·상세 조회, 비밀번호 변경, 회원 탈퇴의 전체 흐름을 확인합니다. |
| **v2 · 기능을 역할별 파일로 나누기** | DB 연결, SQL, 업무 규칙, 라우터를 각각의 파일로 나눕니다. 현재 저장소에는 SQL 함수, 업무 규칙, 라우터 등록 등을 채우는 TODO가 남아 있습니다. |

## 저장소 구성

```text
student_practice/                       (저장소 루트)
├── README.md
└── student_practice/
    └── step_user_mysql/
        ├── 회원관리_MySQL_수업교안.md
        ├── postman/
        │   └── 회원관리_API.postman_collection.json
        ├── sql/
        │   └── schema.sql
        └── student/
            ├── v1/                     main.py, requirements.txt, templates/
            └── v2/                     main.py, requirements.txt, app/, templates/
```

- [수업 교안](student_practice/step_user_mysql/회원관리_MySQL_수업교안.md)
- [MySQL 스키마](student_practice/step_user_mysql/sql/schema.sql)
- [Postman 컬렉션](student_practice/step_user_mysql/postman/회원관리_API.postman_collection.json)

## v1 로컬 실행

Python과 MySQL이 필요합니다. MySQL을 실행하고, 실습에 사용할 계정에 대상 DB와 테이블을 만들고 읽고 쓸 권한을 부여합니다.

```bash
git clone https://github.com/ryuyg/student_practice.git
cd student_practice
python -m venv .venv
```

Linux와 macOS에서 가상 환경을 활성화합니다.

```bash
source .venv/bin/activate
```

Windows PowerShell에서 가상 환경을 활성화합니다.

```powershell
.\.venv\Scripts\Activate.ps1
```

`student_practice/step_user_mysql/student/v1/main.py`의 `DB_CONFIG`에 로컬 MySQL의 호스트, 포트, 사용자, 비밀번호, DB 이름을 설정합니다. v1의 기본 DB 이름은 `fastapi_db1`이고, 제공된 `schema.sql`의 DB 이름은 `fastapi_db`입니다. 함께 사용할 때는 두 이름을 맞춥니다.

저장소 루트에서 v1 폴더로 이동해 의존성을 설치하고 앱을 실행합니다. 서버 시작 시 `init_db()`가 DB와 `user` 테이블을 준비합니다.

```bash
cd student_practice/step_user_mysql/student/v1
python -m pip install -r requirements.txt
python -m uvicorn main:app --reload
```

- [회원 관리 화면](http://127.0.0.1:8000/)
- [API 문서와 요청 실행 화면](http://127.0.0.1:8000/docs)

## 회원 관리 명세

### 입력과 응답

- **이름**은 1~50자입니다.
- **휴대폰 번호**는 `010-1234-5678`처럼 `010` 뒤에 숫자 4자리씩 두 묶음이 오는 형식입니다. 회원마다 서로 다른 번호를 사용합니다.
- **가입 비밀번호와 새 비밀번호**는 8~20자입니다. 변경할 때는 현재 비밀번호를 확인하고, 현재 값과 다른 새 비밀번호를 받습니다. 탈퇴할 때도 현재 비밀번호를 확인합니다.
- **회원 응답**에는 정수 `id`, 이름 `name`, 휴대폰 번호 `phone`, 가입 시각 `created_at`이 들어갑니다. 비밀번호는 bcrypt 해시로 DB에 저장합니다.

### JSON API

요청 본문이 있는 API에는 `Content-Type: application/json`으로 값을 보냅니다. `user_id`는 가입 응답에서 받은 정수 ID입니다.

| 기능 | 메서드와 경로 | JSON 본문 필드 | 성공 응답 |
| --- | --- | --- | --- |
| 회원가입 | `POST /api/users` | `name`, `phone`, `password` | `201` 회원 정보 |
| 목록 조회 | `GET /api/users` | — | `200` 회원 배열, ID 내림차순 |
| 상세 조회 | `GET /api/users/{user_id}` | — | `200` 회원 정보 |
| 비밀번호 변경 | `PUT /api/users/{user_id}/password` | `current_password`, `new_password` | `200` `{"message": "비밀번호가 변경되었습니다."}` |
| 회원 탈퇴 | `DELETE /api/users/{user_id}` | `password` | `200` `{"message": "회원 탈퇴가 완료되었습니다."}` |

회원가입 요청에 사용할 수 있는 실습 데이터입니다.

```json
{
  "name": "실습 회원",
  "phone": "010-0000-0042",
  "password": "practice-1234"
}
```

| 실패 상황 | HTTP 상태 |
| --- | --- |
| 새 비밀번호가 현재 비밀번호와 같음 | `400 Bad Request` |
| 비밀번호가 일치하지 않음 | `401 Unauthorized` |
| 해당 ID의 회원이 없음 | `404 Not Found` |
| 이미 가입한 휴대폰 번호 | `409 Conflict` |
| 필수 항목 누락 또는 입력 형식·길이 오류 | `422 Unprocessable Entity` |

### 웹 화면

| 주소 | 동작 |
| --- | --- |
| `GET /` | 회원 목록을 보여 줍니다. |
| `GET /signup`, `POST /signup` | 가입 폼을 보여 주고 제출을 처리합니다. |
| `GET /users/{user_id}` | 회원 정보를 보여 줍니다. |
| `POST /users/{user_id}/password` | 상세 화면에서 비밀번호를 변경합니다. |
| `POST /users/{user_id}/delete` | 상세 화면에서 비밀번호를 확인하고 회원을 탈퇴시킵니다. |

가입·변경·탈퇴에 성공하면 서버가 `303` 응답으로 목록이나 상세 화면으로 이동시킵니다.

### MySQL `user` 테이블

| 컬럼 | 의미 |
| --- | --- |
| `id INT` | 자동으로 증가하는 기본 키 |
| `name VARCHAR(50)` | 이름 |
| `phone VARCHAR(13)` | 중복을 막는 `UNIQUE` 제약이 있는 휴대폰 번호 |
| `password VARCHAR(255)` | bcrypt 비밀번호 해시 |
| `created_at DATETIME` | 가입 시각 |
| `updated_at DATETIME` | DB가 관리하는 마지막 수정 시각 |

### Postman 실습 순서

1. v1을 실행하고 컬렉션을 가져옵니다. 컬렉션의 기본 `baseUrl`은 `http://127.0.0.1:8000`입니다. [Postman 컬렉션](student_practice/step_user_mysql/postman/회원관리_API.postman_collection.json)
2. 회원가입 요청을 보냅니다. `201` 응답의 `id`가 컬렉션 변수 `userId`에 저장됩니다.
3. 목록과 상세 응답에서 방금 가입한 회원의 데이터를 확인합니다.
4. 현재 비밀번호로 변경 요청을 보낸 뒤, 변경된 비밀번호로 탈퇴합니다. 상세 조회를 다시 보내면 `404`가 반환됩니다.

## v2 구조와 완성 기준

v2는 v1의 회원 관리 기능을 파일별로 나누는 실습입니다. 아래 설명은 TODO를 채운 뒤 각 파일이 맡는 역할입니다.

```text
v2/
├── main.py                 ← 앱 생성, 시작 시 DB 초기화, 라우터 등록
├── requirements.txt        ← v2 의존성
├── app/
│   ├── __init__.py         ← app 패키지 표시 (빈 파일)
│   ├── config.py           ← DB 접속 정보와 환경변수
│   ├── database.py         ← get_connection, get_db(요청별 연결), init_db
│   ├── schemas.py          ← Pydantic 요청·응답 모델
│   ├── security.py         ← bcrypt 해시 생성과 비밀번호 확인
│   ├── crud.py             ← conn을 받아 조회·저장 SQL 실행
│   ├── services.py         ← 업무 규칙 확인과 HTTPException 처리
│   └── routers/
│       ├── __init__.py
│       ├── api_users.py    ← JSON API (prefix="/api/users")
│       └── pages.py        ← HTML 화면과 폼 처리
└── templates/              ← base, index, signup, detail HTML
```

1. **요청 모델을 맞춥니다.** 현재 `UserCreate`에 적힌 `passward`를 v1과 Postman에서 쓰는 `password`로 맞춥니다.
2. **DB 작업과 업무 규칙을 작성합니다.** `crud.py`에서 SQL을 실행하고, `services.py`에서 중복 가입·비밀번호·회원 존재 여부를 검사합니다.
3. **라우터를 연결합니다.** JSON API와 HTML 화면에서 `Depends(get_db)`로 요청별 DB 연결을 받고, `main.py`의 시작 단계에서 DB를 초기화하고 두 라우터를 등록합니다.
4. **v1과 같은 동작을 확인합니다.** 위 JSON API와 웹 화면의 주소, 입력 규칙, 성공 응답과 오류 상태를 확인합니다.

v2의 DB 연결은 실행 환경의 변수로 설정합니다.

| 환경변수 | 설정값 |
| --- | --- |
| `DB_HOST` | MySQL 호스트, 기본 `127.0.0.1` |
| `DB_PORT` | MySQL 포트, 기본 `3306` |
| `DB_USER` | MySQL 사용자, 기본 `root` |
| `DB_PASSWORD` | 사용하려는 MySQL 계정의 비밀번호 |
| `DB_NAME` | 대상 DB, 기본 `fastapi_db` |

TODO를 채운 뒤 저장소 루트에서 다음 명령을 실행합니다.

```bash
cd student_practice/step_user_mysql/student/v2
python -m pip install -r requirements.txt
python -m uvicorn main:app --reload
```
