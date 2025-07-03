
# 📌게시글(board) 생성
## ✅ 요청 정보
- Method: POST
- URL: {{공통URL}}/api/boards
- Authorization: Bearer Token

## 📥 Request Body
```
{
    "title": "백설공주 이야기",
    "content": "Grimm Brothers 255",
    "boardType": "QUESTION",
    "category": "DEVELOPMENT",
    "clover": 10
}
```

## 📤 Reponse Body
```
{
    "data": 4,
    "result": {
        "status": 201,
        "code": null,
        "message": "요청 처리 성공",
        "timestamp": "2025-06-15T22:38:25"
    }
}
```

## Business Flow

  A[요청 수신 (POST /api/boards)] --> B[JWT 인증 필터 → 토큰 검증];
  B --> C[SecurityContextHolder에서 사용자 식별 (sub 추출)];
  C --> D[Controller: createBoard() 호출];
  D --> E[AOP: 트랜잭션 적용 및 GEM 로깅];
  E --> F[Service: createBoard() 실행];
  F --> G[유저 정보 조회];
  G --> H[Board 엔티티 생성 및 DB 저장];
  H --> I[생성된 게시글 ID 반환];

***

# 📌게시글(board) 카테고리별 목록 조회
## ✅ 요청 정보
- Method: GET
- URL: {{공통URL}}/api/boards
- Parameter: category={카테고리}
- Authorization: Bearer Token

## 📥 Request Body
```
x
```

## 📤 Reponse Body
```
{
    "data": {
        "content": [
            {
                "id": 4,
                "title": "백설공주 이야기",
                "content": "Grimm Brothers 255",
                "viewCount": 0,
                "userName": "홍길동",
                "createdAt": "2025-06-15T22:38:25.492548",
                "updatedAt": "2025-06-15T22:38:25.492548"
            },
            {
                "id": 3,
                "title": "백설공주 이야기",
                "content": "Grimm Brothers 255",
                "viewCount": 0,
                "userName": "홍길동",
                "createdAt": "2025-06-15T22:35:03.422945",
                "updatedAt": "2025-06-15T22:35:03.422945"
            },
            {
                "id": 1,
                "title": "백설공주 이야기",
                "content": "Grimm Brothers 255",
                "viewCount": 0,
                "userName": "홍길동",
                "createdAt": "2025-06-15T19:39:51.723791",
                "updatedAt": "2025-06-15T19:39:51.723791"
            }
        ],
        "totalElements": 3,
        "page": 1,
        "size": 5,
        "totalPages": 1
    },
    "result": {
        "status": 200,
        "code": null,
        "message": "요청 처리 성공",
        "timestamp": "2025-06-15T22:39:22"
    }
}
```


## Business Flow

  A[요청 수신 (GET /api/boards?category=...)] --> B[JWT 인증 필터 → 토큰 검증];
  B --> C[Controller: readBoards() 호출];
  C --> D[Service: readBoards() 실행];
  D --> E[Repository: BoardRepositoryImpl.findAllBoardsByCategory() 실행];
  E --> F[Redis: BoardViewCountRedisService.getViewCountFromRedis(board) 실행 및 레디스에서 각 게시글 조회 수 얻기]
  F --> G[Service: dto로 변환];
  G --> H[Controller: 응답];

## 특이 사항
### 🧩 QueryDSL을 사용하여 조회를 만든 이유: 
- JPQL과 달리, 컴파일 타임에 쿼리 오류를 찾을 수 있기 때문에 오타나 필드명이 변경되었을 때 IDE에서 즉시 감지함으로 유지보수성 뛰어남
- 체이닝으로 필요한 필터, 정렬, 검색 등 코드 가독성이 뛰어남
- 엔티티 기반 쿼리 작성으로 도메인 모델 중심의 개발이 쉬움

### QueryDSL을 쓰면서 발생한 문제
- build과정에서 예기치 못한 문제가 발생하는 경우가 있음.
- QClass에서 알 수 없는 문제가 발생하곤 함.

### 🧩 Redis로 조회 수를 얻는 이유
- 단순 조회만 한다면 DB 접근만으로 충분하지만, 게시글 진입 시 조회수가 증가해야 하므로 DB 업데이트 쿼리가 빈번하게 발생함.
- 인기 게시글이나 반복 접근이 많은 경우에는 update 쿼리가 쌓여 DB 부하와 비용 증가가 우려됨.
- 따라서 조회수 증가 로직은 Redis에서 처리하고, 클라이언트에는 Redis의 값을 기준으로 응답함
- Redis에 해당 게시글의 조회수가 없을 경우, DB의 기존 조회수를 가져와 Redis에 캐싱함.



