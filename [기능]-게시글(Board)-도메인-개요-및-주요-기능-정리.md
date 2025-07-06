# 1. 개요
Board는 사용자가 질문(Question) 또는 자유(CHITCHAT) 형태로 작성한 게시글을 관리하는 도메인입니다.
게시글은 카테고리, 삭제 여부, 채택 여부 등의 조건을 기반으로 조회 및 관리를 수행하며, 조회 수는 Redis를 활용하여 성능과 확장성을 고려해 관리됩니다.
QueryDSL을 사용해 유지보수성과 가독성을 높였으며, 인덱스를 통해 조회 성능을 최적화하였습니다.

---
# 2. 주요 도메인 및 역할
2.1 Board 엔티티
![Untitled diagram _ Mermaid Chart-2025-07-06-142732](https://github.com/user-attachments/assets/4ace6655-8a1b-4b2d-aca2-bea6eb6fdefd)


```
<html><head></head><body>
컬럼 | 설명
-- | --
id | 게시글 고유 ID (auto increment)
user | 게시글 작성자 (User 엔티티와 다대일 관계)
boardType | 게시판 유형 (질문 or 자유)
category | 게시글 분류 (예: DEVELOPMENT)
title | 게시글 제목
content | 게시글 내용
isSelected | 질문 게시판에서 답변 채택 여부
clover | 게시글 작성 시 사용자가 지불한 클로버 수
isDeleted | 삭제 여부 (Soft delete용)
viewCount | 조회 수 (초기값 0)

</body></html>
```

📌 인덱스 정보:

(id, is_deleted) — 단건 조회 최적화

(category, is_deleted) — 카테고리 기반 목록 조회 최적화

---
# 3. 게시글 생성
3.1 요청
Method: POST

URL: /api/boards

인증: Bearer Token (JWT)

## Request Body
```
{
  "title": "백설공주 이야기",
  "content": "Grimm Brothers 255",
  "boardType": "QUESTION",
  "category": "DEVELOPMENT",
  "clover": 10
}
```

## Response Body
```
{
  "data": 4,
  "result": {
    "status": 201,
    "message": "요청 처리 성공",
    "timestamp": "2025-06-15T22:38:25"
  }
}
```

# 4. 게시글 목록 조회 (카테고리 기반)
4.1 요청
Method: GET

URL: /api/boards

Query Parameter: category=DEVELOPMENT

인증: Bearer Token (JWT)

Response Body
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
      }
      ...
    ],
    "totalElements": 3,
    "page": 1,
    "size": 5,
    "totalPages": 1
  },
  "result": {
    "status": 200,
    "message": "요청 처리 성공",
    "timestamp": "2025-06-15T22:39:22"
  }
}
```



![Untitled diagram _ Mermaid Chart-2025-07-06-142553](https://github.com/user-attachments/assets/b4b19386-83be-499a-885a-2a66310a51fb)









# 📌 게시글 entity
## Indexing
	index name = "idx_id", columnList = "id, is_deleted",
	index name = "idx_category", columnList = "category, is_deleted"
게시글 하나를 조회할 때 삭제 상태가 아닌 것만 조회하는 단건 조회,
그리고 카테고리 조건과 삭제 상태가 아닌 것만 조회하는 카테고리 목록 조회입니다.
조회 성능을 높이기 위해 인덱스를 도입했습니다.

## columns
```
// id는 autoIncrement입니다.
	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	private Long id;

	@ManyToOne(fetch = FetchType.LAZY)
	@JoinColumn(name = "user_id", nullable = false)
	private User user;

// 게시글에는 질문(Question)과 자유(CHITCHAT)가 있습니다. 채택은 질문에서 할 수 있습니다.
	@Enumerated(EnumType.STRING)
	@Column(nullable = false)
	private BoardType boardType;

	@Enumerated(EnumType.STRING)
	@Column(nullable = false)
	private CategoryType category;

	@Column(nullable = false)
	private String title;

	@Column(nullable = false)
	private String content;

// 게시글에는 채택할 수 있는 기능이 있습니다. 만약 댓글 하나를 채택했을 경우 true, 채택 하지 않았을 시 false입니다. 채택은 질문에서 할 수 있습니다.
	@Column(nullable = false, name = "is_selected")
	private boolean isSelected;

	@Column(nullable = false)
	private int clover;

//게시글 생성 시 항상 false입니다.
	@Column(nullable = false, name = "is_deleted")
	private boolean isDeleted;

//게시글 생성 시 항상 조회 수는 항상 0부터 시작합니다.
	@Column(nullable = false, name = "view_count")
	private long viewCount;
```

# 📌 게시글(board) 생성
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






***

# 📌게시글(board) 단건 조회
## ✅ 요청 정보
- Method: GET
- URL: {{공통URL}}/api/boards/{boardId}
- Authorization: Bearer Token

## 📥 Request Body
```
x
```

## 📤 Reponse Body
```
{
    "data": {
        "id": 9,
        "title": "백설공주 이야기",
        "content": "Grimm Brothers 255",
        "category": "DEVELOPMENT",
        "clover": 100,
        "viewCount": 1,
        "userName": "홍길동",
        "like": 0,
        "dislike": 0,
        "createdAt": "2025-06-15T22:41:50.570317",
        "updatedAt": "2025-06-15T22:41:50.570317",
        "selected": false
    },
    "result": {
        "status": 200,
        "code": null,
        "message": "요청 처리 성공",
        "timestamp": "2025-06-15T22:42:38"
    }
}
```


## Business Flow

  A[요청 수신 (GET /api/boards/9)] --> B[JWT 인증 필터 → 토큰 검증];
  B --> C[SecurityContextHolder에서 사용자 식별 (sub 추출)];
  C --> D[Controller: readBoard() 호출];
  D --> E[Service: readBoard() 실행];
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
