# 1. 개요

* 게시글(Board)는 사용자가 질문(Question) 또는 자유(CHITCHAT) 형태로 작성한 게시글을 관리하는 도메인입니다. 
* 게시글은 카테고리, 삭제 여부, 채택 여부 등의 조건을 기반으로 조회 및 관리를 수행하며, 조회 수는 Redis를 활용하여 성능과 확장성을 고려해 관리됩니다. 
* QueryDSL을 사용해 유지보수성과 가독성을 높였으며, 인덱스를 통해 조회 성능을 최적화하였습니다.

---

# 2. 주요 도메인 및 역할

## 2.1 Board 엔티티 (`Board`)

- Board는 커뮤니티 파트의 메인 엔티티라고 할 수 있습니다.
- 소프트 삭제(Soft Delete)를 지원해 실제 데이터 삭제 없이 상태만 변경합니다.

### 주요 필드

| 필드명                      | 설명                                   |
| ------------------------ | ------------------------------------ |
| `id`                     | 게시글 고유 식별자 (Primary Key)              |
| `title`                   | 게시글 제목                                |
| `content`               | 게시글 내용                                |
| `boardType`         | 보드 타입(Chitchat or Question)                |
| `category`               | 게시글의 카테고리(예: Development)          |
| `isSelected`               | 질문 게시판에서 답변 채택 여부                               |
| `clover`            | 게시글 작성 시 사용자가 지불한 클로버 수                             |
| `viewCount`              | 조회 수 (초기 값: 0)                        |
| `user`               | 게시글 작성자 (User 엔티티와 다대일 관계)      |
| `isDeleted`              | Soft Delete 플래그 (true면 삭제 상태)        |
| `createdAt`, `updatedAt` | 생성 및 수정 일시                           |

### 주요 메서드

* `createBoard()`
  게시글 생성
* `readBoards()`
  특정 카테고리와 보드 타입에 해당하는 게시글 조회
* `readBoard()`
  특정 게시글 상세 조회
* `updateBoard()`
  특정 게시글의 title, content 수정 및 clover 추가
* `deleteBoard()`
  Soft Delete 처리 (삭제 상태로 변경)
* `readBoardsWithUser()`
  유저 자신이 작성한 게시글 목록 조회
* `selectBestReply()`
  게시글에 달린 댓글 중 채택하기
* `readRecommendedBoards()`
  인기 게시글 조회

### 역할과 책임

* 클럽 상태 및 속성 관리
* 클럽 운영에 필요한 주요 도메인 로직 보유
* 소프트 삭제를 통한 논리 삭제 처리
* 공개 여부와 가입 방식의 일관성 검증 (서비스 레이어와 협업)

---

## 2.2 Category 엔티티 (`Category`)

- 클럽을 분류하는 카테고리 정보를 관리하는 엔티티입니다.
- 클럽과 직접적인 연관관계(@ManyToOne 등) 대신 `targetId` 필드로 대상 클럽을 참조하며, 클럽 분류 체계를 유지합니다.

### 주요 필드

| 필드명          | 설명                       |
| ------------ | ------------------------ |
| `id`         | 고유 식별자 (Primary Key)     |
| `targetId`   | 분류 대상 클럽 ID (연관관계 대체 필드) |
| `detail`     | 상세 카테고리명                 |
| `targetType` | 대상 타입 (예: CLUB)          |

### 역할과 책임

* 1. 도메인 분류 체계 관리
- Category는 다양한 도메인 객체(예: Club, Board 등)에 카테고리 정보를 부여하여, 객체를 체계적으로 분류하는 역할을 합니다.
- 예: "개발", "자유" 등의 구분을 통해 클럽이나 게시판을 주제별로 정리할 수 있음.

* 2. 유연한 연관 관계 제공
- JPA의 직접적인 연관 관계(@ManyToOne)를 사용하지 않고, targetId와 targetType을 조합해 **다형적인 관계(Multi-target reference)**를 형성합니다.
- 예: 하나의 Category 엔티티가 CLUB, BOARD 등 여러 도메인의 분류에 사용될 수 있음. 이를 통해 카테고리 로직을 공통화하고 재사용성을 높입니다.

* 3. 대상 객체의 타입 기반 분류 기능 제공
- targetType 필드를 활용해 카테고리를 적용할 대상의 종류(예: CLUB, BOARD)를 식별합니다.
- 이로 인해, 동일한 카테고리 명칭(detail)이 여러 도메인에서 중복되더라도 도메인별 독립적인 분류가 가능합니다.

* 4. 조회 성능 및 유지보수성 향상
- 직접 연관 관계 대신 targetId와 타입 기반 조회를 활용함으로써, 필요 시 단일 쿼리로 여러 도메인의 카테고리 목록을 조회하거나 엔티티 간 결합도를 낮출 수 있음.
- 향후 새로운 도메인 타입이 추가되어도 Category 엔티티 구조를 변경하지 않고 확장 가능함.

---

# 1. 개요

* 게시글(Board)는 사용자가 질문(Question) 또는 자유(CHITCHAT) 형태로 작성한 게시글을 관리하는 도메인입니다. 
* 게시글은 카테고리, 삭제 여부, 채택 여부 등의 조건을 기반으로 조회 및 관리를 수행하며, 조회 수는 Redis를 활용하여 성능과 확장성을 고려해 관리됩니다. 
* QueryDSL을 사용해 유지보수성과 가독성을 높였으며, 인덱스를 통해 조회 성능을 최적화하였습니다.

---

# 2. 주요 도메인 및 역할

## 2.1 Board 엔티티 (`Board`)

- Board는 커뮤니티 파트의 메인 엔티티라고 할 수 있습니다.
- 소프트 삭제(Soft Delete)를 지원해 실제 데이터 삭제 없이 상태만 변경합니다.

### 주요 필드

| 필드명                      | 설명                                   |
| ------------------------ | ------------------------------------ |
| `id`                     | 게시글 고유 식별자 (Primary Key)              |
| `title`                   | 게시글 제목                                |
| `content`               | 게시글 내용                                |
| `boardType`         | 보드 타입(Chitchat or Question)                |
| `category`               | 게시글의 카테고리(예: Development)          |
| `isSelected`               | 질문 게시판에서 답변 채택 여부                               |
| `clover`            | 게시글 작성 시 사용자가 지불한 클로버 수                             |
| `viewCount`              | 조회 수 (초기 값: 0)                        |
| `user`               | 게시글 작성자 (User 엔티티와 다대일 관계)      |
| `isDeleted`              | Soft Delete 플래그 (true면 삭제 상태)        |
| `createdAt`, `updatedAt` | 생성 및 수정 일시                           |

### 주요 메서드

* `createBoard()`
  게시글 생성
* `readBoards()`
  특정 카테고리와 보드 타입에 해당하는 게시글 조회
* `readBoard()`
  특정 게시글 상세 조회
* `updateBoard()`
  특정 게시글의 title, content 수정 및 clover 추가
* `deleteBoard()`
  Soft Delete 처리 (삭제 상태로 변경)
* `readBoardsWithUser()`
  유저 자신이 작성한 게시글 목록 조회
* `selectBestReply()`
  게시글에 달린 댓글 중 채택하기
* `readRecommendedBoards()`
  인기 게시글 조회

### 역할과 책임

* 게시글 상태 및 속성 관리
* 게시글 운영에 필요한 주요 도메인 로직 보유
* 소프트 삭제를 통한 논리 삭제 처리
* 조회수 관리 및 인기 게시글 계산 (서비스 레이어와 협업)

---

## 2.2 Category 엔티티 (`Category`)

- 게시글을 분류하는 카테고리 정보를 관리하는 엔티티입니다.
- 게시글과 직접적인 연관관계(@ManyToOne 등) 대신 `targetId` 필드로 대상 게시글을 참조하며, 게시글 분류 체계를 유지합니다.

### 주요 필드

| 필드명          | 설명                       |
| ------------ | ------------------------ |
| `id`         | 고유 식별자 (Primary Key)     |
| `targetId`   | 분류 대상 게시글 ID (연관관계 대체 필드) |
| `detail`     | 상세 카테고리명                 |
| `targetType` | 대상 타입 (예: BOARD)          |

### 역할과 책임

* 1. 도메인 분류 체계 관리
- Category는 다양한 도메인 객체(예: Club, Board 등)에 카테고리 정보를 부여하여, 객체를 체계적으로 분류하는 역할을 합니다.
- 예: "개발", "자유" 등의 구분을 통해 클럽이나 게시판을 주제별로 정리할 수 있음.

* 2. 유연한 연관 관계 제공
- JPA의 직접적인 연관 관계(@ManyToOne)를 사용하지 않고, targetId와 targetType을 조합해 **다형적인 관계(Multi-target reference)**를 형성합니다.
- 예: 하나의 Category 엔티티가 CLUB, BOARD 등 여러 도메인의 분류에 사용될 수 있음. 이를 통해 카테고리 로직을 공통화하고 재사용성을 높입니다.

* 3. 대상 객체의 타입 기반 분류 기능 제공
- targetType 필드를 활용해 카테고리를 적용할 대상의 종류(예: CLUB, BOARD)를 식별합니다.
- 이로 인해, 동일한 카테고리 명칭(detail)이 여러 도메인에서 중복되더라도 도메인별 독립적인 분류가 가능합니다.

* 4. 조회 성능 및 유지보수성 향상
- 직접 연관 관계 대신 targetId와 타입 기반 조회를 활용함으로써, 필요 시 단일 쿼리로 여러 도메인의 카테고리 목록을 조회하거나 엔티티 간 결합도를 낮출 수 있음.
- 향후 새로운 도메인 타입이 추가되어도 Category 엔티티 구조를 변경하지 않고 확장 가능함.

---

# 3. API 기능 (BoardController)

## 1. 게시글 생성

* **URL:** `POST /api/boards`
* **권한:** 로그인한 사용자
* **설명:** 새로운 게시글을 생성합니다. 게시글 작성 시 기본 10클로버가 소모되며, 추가 클로버를 설정할 수 있습니다.

### 요청

```json
{
  "title": "Spring Boot 질문입니다",
  "content": "JPA 연관관계 매핑에 대해 궁금한 점이 있습니다...",
  "boardType": "QUESTION",
  "category": "DEVELOPMENT",
  "clover": 5
}
```

### 응답

```json
{
  "boardId": 123
}
```

### 예외

* 제목/내용 누락: `INVALID_REQUEST`
* 클로버 범위 초과 (0-100): `INVALID_REQUEST`

---

## 2. 게시글 목록 조회

* **URL:** `GET /api/boards`
* **쿼리 파라미터:**
  * `category` (필수): `DEVELOPMENT`, `DESIGN`, `MARKETING` 등
  * `boardType` (필수): `CHITCHAT`, `QUESTION`
  * `page`, `size` (페이징)
* **권한:** 누구나 조회 가능
* **설명:** 특정 카테고리와 게시글 타입에 따른 페이징된 게시글 목록 조회

### 응답

```json
{
  "content": [
    {
      "id": 123,
      "title": "Spring Boot 질문입니다",
      "content": "JPA 연관관계 매핑에 대해...",
      "viewCount": 15,
      "userName": "개발자김",
      "createdAt": "2025-01-15T10:30:00",
      "updatedAt": "2025-01-15T10:30:00"
    }
  ],
  "page": 0,
  "size": 5,
  "totalElements": 50,
  "totalPages": 10
}
```

---

## 3. 게시글 상세 조회

* **URL:** `GET /api/boards/{boardId}`
* **권한:** 로그인한 사용자
* **설명:** 특정 게시글의 상세 정보를 조회합니다. 조회 시 Redis를 통해 조회수가 증가합니다.

### 응답

```json
{
  "id": 123,
  "title": "Spring Boot 질문입니다",
  "content": "JPA 연관관계 매핑에 대해 궁금한 점이 있습니다...",
  "category": "DEVELOPMENT",
  "boardType": "QUESTION",
  "isSelected": false,
  "clover": 15,
  "viewCount": 16,
  "userName": "개발자김",
  "like": 3,
  "dislike": 0,
  "createdAt": "2025-01-15T10:30:00",
  "updatedAt": "2025-01-15T10:30:00",
  "isAuthor": true
}
```

### 예외

* 게시글 미존재: `NOT_FOUND`

---

## 4. 게시글 수정

* **URL:** `PATCH /api/boards/{boardId}`
* **권한:** 게시글 작성자만 가능
* **설명:** 게시글의 제목, 내용을 수정하고 추가 클로버를 설정할 수 있습니다.

### 요청

```json
{
  "title": "수정된 제목",
  "content": "수정된 내용입니다...",
  "clover": 10
}
```

### 예외

* 게시글 미존재: `NOT_FOUND`
* 권한 없음: `FORBIDDEN`
* 클로버 범위 초과: `INVALID_REQUEST`

---

## 5. 게시글 삭제

* **URL:** `DELETE /api/boards/{boardId}`
* **권한:** 게시글 작성자만 가능
* **설명:** 게시글을 소프트 삭제 처리합니다.

### 예외

* 게시글 미존재: `NOT_FOUND`
* 권한 없음: `FORBIDDEN`

---

## 6. 내 게시글 목록 조회

* **URL:** `GET /api/boards/me`
* **쿼리 파라미터:**
  * `page`, `size` (페이징)
* **권한:** 로그인한 사용자
* **설명:** 현재 로그인한 사용자가 작성한 게시글 목록을 조회합니다.

### 응답

```json
{
  "content": [
    {
      "id": 123,
      "title": "Spring Boot 질문입니다",
      "content": "JPA 연관관계 매핑에 대해...",
      "createdAt": "2025-01-15T10:30:00"
    }
  ],
  "page": 0,
  "size": 5,
  "totalElements": 20,
  "totalPages": 4
}
```

---

## 7. 베스트 답변 채택

* **URL:** `POST /api/boards/{boardId}/replies/{replyId}/best-recommendation`
* **권한:** 게시글 작성자만 가능
* **설명:** 질문 게시글에 달린 답변 중 하나를 베스트 답변으로 채택합니다.

### 예외

* 게시글 미존재: `NOT_FOUND`
* 답변 미존재: `NOT_FOUND`
* 권한 없음: `FORBIDDEN`
* 이미 채택된 게시글: `INVALID_REQUEST`

---

## 8. 인기 게시글 조회

* **URL:** `GET /api/boards/recommendation`
* **쿼리 파라미터:**
  * `category` (필수): 카테고리 타입
* **권한:** 누구나 조회 가능
* **설명:** 해당 카테고리의 인기 게시글을 조회합니다. 조회수, 좋아요, 싫어요 수를 기반으로 계산됩니다.

### 응답

```json
[
  {
    "id": 123,
    "title": "인기 게시글 제목",
    "content": "인기 게시글 내용...",
    "viewCount": 150,
    "userName": "인기작성자",
    "createdAt": "2025-01-15T10:30:00",
    "updatedAt": "2025-01-15T10:30:00"
  }
]
```

---

# 4. 서비스 구현 요약 (BoardServiceImpl)

## 4.1 주요 검증

* 게시글 작성자 권한 확인
* 클로버 범위 검증 (0-100)
* 게시글 존재 여부 확인 및 예외 처리
* 베스트 답변 채택 시 중복 채택 방지

## 4.2 게시글 생성 로직

* 사용자 조회 및 검증
* 기본 클로버(10) + 추가 클로버 합산
* 게시글 저장
* 클로버 차감 처리

## 4.3 조회수 관리

* Redis를 통한 조회수 캐싱
* 실시간 조회수 증가 처리
* 성능 최적화를 위한 배치 처리

## 4.4 인기 게시글 계산

* 당일 조회수 증가량 + 좋아요/싫어요 수 기반
* Redis를 통한 실시간 순위 계산
* 카테고리별 인기 게시글 관리

## 4.5 소프트 삭제 처리

* `@SQLDelete` 어노테이션 활용
* 실제 데이터 삭제 없이 상태만 변경
* 조회 시 삭제된 게시글 제외

---

# 5. Redis 기반 성능 최적화

## 5.1 조회수 캐싱 (BoardViewCountRedisService)

* Redis Hash 구조로 게시글별 조회수 저장
* 실시간 조회수 증가 처리
* 주기적인 DB 동기화

## 5.2 인기 게시글 캐싱 (RecommendBoardRedisService)

* 카테고리별 인기 게시글 순위 저장
* 조회수, 좋아요, 싫어요 가중치 계산
* 실시간 순위 업데이트

## 5.3 이벤트 기반 처리 (BoardEventRedisService)

* 게시글 관련 이벤트 비동기 처리
* 조회수 증가, 좋아요/싫어요 이벤트
* Redis Pub/Sub 패턴 활용

---

# 6. 예외 처리 및 권한 검증

* BusinessException 기반 커스텀 예외 처리
* `@Auth` 어노테이션으로 인증된 사용자만 접근
* 게시글 작성자 권한 검증
* 클로버 범위 및 게시글 타입 검증

---

# 7. 참고

* 게시글 작성 시 기본 10클로버 소모
* 추가 클로버는 0-100 범위 내 설정 가능
* 조회수는 Redis를 통해 실시간 관리
* 인기 게시글은 당일 기준으로 계산
* 소프트 삭제로 데이터 복구 가능
* QueryDSL을 활용한 복잡한 쿼리 처리