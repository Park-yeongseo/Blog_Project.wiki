# 독서 블로그 프로젝트 Wiki

## 📚 프로젝트 개요
- **개발 기간**: 13일
- **팀 구성**: 백엔드 2명
- **기술 스택**: Python 3.13, FastAPI, SQLite, hashlib, JWT, OpenAI API, Docker, AWS EC2
- **목표**: 독서 기록 공유 및 태그 기반 추천 블로그

## 🎯 핵심 기능
1. 사용자 인증 (회원가입, 로그인, JWT)
2. 게시글 CRUD (ISBN 입력, AI 태그 자동 생성)
3. 검색 (제목, 태그, ISBN)
4. 댓글/대댓글
5. 좋아요, 팔로우
6. 태그 기반 추천
7. 조회수 기록

## 📊 데이터베이스 테이블

### Users
```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    bio TEXT,
    total_views INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_deleted BOOLEAN DEFAULT 0
);
```

### Posts
```sql
CREATE TABLE posts (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL,
    title VARCHAR(200) NOT NULL,
    content TEXT NOT NULL,
    isbn VARCHAR(13),
    book_title VARCHAR(200),
    views INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

### Tags
```sql
CREATE TABLE tags (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name VARCHAR(50) UNIQUE NOT NULL,
    usage_count INTEGER DEFAULT 0
);
```

### PostTags
```sql
CREATE TABLE post_tags (
    post_id INTEGER NOT NULL,
    tag_id INTEGER NOT NULL,
    PRIMARY KEY (post_id, tag_id),
    FOREIGN KEY (post_id) REFERENCES posts(id),
    FOREIGN KEY (tag_id) REFERENCES tags(id)
);
```

### Comments
```sql
CREATE TABLE comments (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    post_id INTEGER NOT NULL,
    user_id INTEGER NOT NULL,
    parent_id INTEGER NULL,
    content TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (post_id) REFERENCES posts(id),
    FOREIGN KEY (parent_id) REFERENCES comments(id)
);
```

### Likes
```sql
CREATE TABLE likes (
    user_id INTEGER NOT NULL,
    post_id INTEGER NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (user_id, post_id),
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (post_id) REFERENCES posts(id)
);
```

### Follows
```sql
CREATE TABLE follows (
    follower_id INTEGER NOT NULL,
    following_id INTEGER NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (follower_id, following_id),
    FOREIGN KEY (follower_id) REFERENCES users(id),
    FOREIGN KEY (following_id) REFERENCES users(id)
);
```

### Books
```sql
CREATE TABLE books (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    isbn VARCHAR(13) UNIQUE NOT NULL,
    title VARCHAR(200) NOT NULL,
    author VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### UserTagPreferences
```sql
CREATE TABLE user_tag_preferences (
    user_id INTEGER NOT NULL,
    tag_id INTEGER NOT NULL,
    frequency INTEGER DEFAULT 1,
    PRIMARY KEY (user_id, tag_id),
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (tag_id) REFERENCES tags(id)
);
```

## 📅 개발 일정

| 일차 | 작업 |
|------|------|
| 1-2 | 프로젝트 설정, DB 모델, hashlib 구현, Postman 환경 |
| 3-4 | 회원가입/로그인 API, JWT 인증 |
| 5-6 | 게시글 CRUD, Books 테이블 |
| 7-8 | AI 태그 생성, 검색 기능 |
| 9-10 | 댓글, 좋아요, 팔로우 |
| 11 | 추천 알고리즘 |
| 12 | Docker, AWS 배포 |
| 13 | 테스트, 문서화 |

## 🔐 hashlib 비밀번호 해싱

```python
import hashlib
import secrets

class PasswordHasher:
    @staticmethod
    def hash_password_combined(password: str) -> str:
        salt = secrets.token_hex(32)
        hash_obj = hashlib.pbkdf2_hmac('sha256', password.encode(), salt.encode(), 100000)
        return f"{salt}${hash_obj.hex()}"
    
    @staticmethod
    def verify_password_combined(password: str, combined: str) -> bool:
        salt, stored_hash = combined.split('$')
        hash_obj = hashlib.pbkdf2_hmac('sha256', password.encode(), salt.encode(), 100000)
        return hash_obj.hex() == stored_hash
```

## 📝 주요 API 엔드포인트

### 인증
- `POST /api/v1/auth/signup`
- `POST /api/v1/auth/login`
- `POST /api/v1/auth/logout`
- `DELETE /api/v1/auth/withdraw`

### 게시글
- `GET /api/v1/posts?page=1&limit=10`
- `POST /api/v1/posts` (AI 태그 자동 생성)
- `GET /api/v1/posts/:id`
- `PUT /api/v1/posts/:id`
- `DELETE /api/v1/posts/:id`

### 검색
- `GET /api/v1/search?q=<query>&type=<title|tag|isbn>`

### 댓글
- `POST /api/v1/posts/:id/comments`
- `GET /api/v1/posts/:id/comments`

### 좋아요
- `POST /api/v1/posts/:id/like`
- `DELETE /api/v1/posts/:id/unlike`

### 팔로우
- `POST /api/v1/users/:id/follow`
- `DELETE /api/v1/users/:id/unfollow`

### 추천
- `GET /api/v1/recommendations`

## 🔍 추천 알고리즘

1. 사용자가 작성한 게시글의 태그 빈도 분석
2. 상위 3-5개 태그 추출
3. 해당 태그를 가진 다른 사용자의 게시글 조회
4. 조회수 높은 순으로 20개 반환

```sql
SELECT p.*, COUNT(pt.tag_id) as tag_match
FROM posts p
JOIN post_tags pt ON p.id = pt.post_id
WHERE pt.tag_id IN (사용자의_주요_태그들)
AND p.user_id != 현재_사용자
GROUP BY p.id
ORDER BY tag_match DESC, p.views DESC
LIMIT 20;
```

## 🚀 배포

### Dockerfile
```dockerfile
FROM python:3.13-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### docker-compose.yml
```yaml
version: '3.9'
services:
  backend:
    build: .
    ports:
      - "8000:8000"
    volumes:
      - ./data:/app/data
    environment:
      - DATABASE_URL=sqlite:///data/blog.db
      - JWT_SECRET=${JWT_SECRET}
      - OPENAI_API_KEY=${OPENAI_API_KEY}
    restart: unless-stopped
```

### AWS EC2 배포
```bash
# Docker 설치
sudo apt update && sudo apt install docker.io docker-compose -y

# 프로젝트 클론
git clone <repo-url>
cd <project>

# 환경변수 설정
nano .env

# 실행
sudo docker-compose up -d
```

## 🧪 Postman 테스트

### 환경 변수 설정
```json
{
  "base_url": "http://localhost:8000/api/v1",
  "access_token": "",
  "user_id": "",
  "post_id": ""
}
```

### 로그인 후 토큰 자동 저장
Login API의 Tests 탭에 다음 스크립트 추가:
```javascript
pm.test("Save token", function () {
    var jsonData = pm.response.json();
    pm.environment.set("access_token", jsonData.access_token);
    pm.environment.set("user_id", jsonData.user_id);
});
```

### Authorization 헤더 사용
인증이 필요한 API 요청 시:
- Header 탭에서 `Authorization: Bearer {{access_token}}` 추가
- FastAPI의 `get_current_user` 의존성이 자동으로 토큰 검증

## 🔧 환경변수 (.env)

```env
DATABASE_URL=
JWT_SECRET=
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=1440
OPENAI_API_KEY=
```

## 📁 프로젝트 구조

```
book-blog/
├── main.py
├── requirements.txt
├── .env
├── Dockerfile
├── docker-compose.yml
├── app/
│   ├── config.py              # 환경변수 설정 (Settings 클래스)
│   ├── database.py            # DB 연결, get_db() 의존성
│   ├── security.py            # 비밀번호 해싱(hashlib), JWT 토큰
│   ├── models.py              # SQLAlchemy 모델 (9개 테이블)
│   ├── schemas.py             # Pydantic 스키마 (요청/응답)
│   └── routers/
│       ├── auth.py            # 회원가입, 로그인, 로그아웃, 탈퇴
│       ├── posts.py           # 게시글 CRUD, AI 태그 생성
│       ├── comments.py        # 댓글, 대댓글 CRUD
│       ├── likes.py           # 좋아요, 좋아요 취소
│       ├── follows.py         # 팔로우, 언팔로우, 팔로워/팔로잉 목록
│       ├── search.py          # 제목/태그/ISBN 검색
│       └── recommendations.py # 태그 기반 추천 알고리즘
├── data/                      # SQLite DB
└── tests/postman/             # Postman 컬렉션
```

## ⚠️ 주의사항

- JWT Refresh Token 미구현 (Access Token 24시간)
- SQLite 동시성 제한 (트래픽 적어 문제없음)
- OpenAI API 비용 모니터링 (월 $10 이하 목표)
- 대댓글은 1depth만 지원
- Rate Limiting 미구현