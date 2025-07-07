# 1. 개요

* 댓글(Reply)과 대댓글(ReplyChild)는 게시글에 대한 사용자의 의견이나 답변을 계층적으로 관리하는 도메인입니다.
* 댓글은 게시글과 1:N 관계를 가지며, 대댓글은 댓글과 1:N 관계를 가져 2단계 계층 구조를 형성합니다.
* 대댓글은 멘션(@) 기능을 지원하여 특정 사용자를 언급할 수 있습니다.
* 소프트 삭제(Soft Delete)를 지원하여 데이터 무결성을 보장하며, 좋아요/싫어요 기능을 통해 사용자 참여도를 높입니다.
* QueryDSL을 사용해 복잡한 댓글 조회 로직을 처리하며, 페이징을 통해 성능을 최적화합니다.

---

# 2. 주요 도메인 및 역할

## 2.1 Reply 엔티티 (`Reply`)

- Reply는 게시글에 대한 사용자 피드백을 관리하는 핵심 엔티티입니다.
- 소프트 삭제(Soft Delete)를 지원해 실제 데이터 삭제 없이 상태만 변경합니다.
- 대댓글과 1:N 관계를 가져 계층형 구조를 지원합니다.

### 주요 필드

| 필드명                      | 설명                                   |
| ------------------------ | ------------------------------------ |
| `id`                     | 댓글 고유 식별자 (Primary Key)              |
| `content`               | 댓글 내용                                |
| `user`               | 댓글 작성자 (User 엔티티와 다대일 관계)      |
| `board`               | 소속 게시글 (Board 엔티티와 다대일 관계)      |
| `isDeleted`              | Soft Delete 플래그 (true면 삭제 상태)        |
| `isSelected`               | 베스트 답변 채택 여부                               |
| `createdAt`, `updatedAt` | 생성 및 수정 일시                           |

### 주요 메서드

* `createReply()`
  댓글 생성
* `readReplies()`
  특정 게시글의 댓글 목록 조회
* `updateReply()`
  댓글 내용 수정
* `deleteReply()`
  Soft Delete 처리 (삭제 상태로 변경)
* `readRepliesWithUser()`
  유저 자신이 작성한 댓글 목록 조회
* `readReplyCountPerCategoryByUser()`
  사용자별 카테고리 댓글 수 조회

---

## 2.2 ReplyChild 엔티티 (`ReplyChild`)

- ReplyChild는 댓글에 대한 대댓글을 관리하는 엔티티입니다.
- 멘션 기능을 통해 특정 사용자를 언급할 수 있습니다.
- 소프트 삭제(Soft Delete)를 지원합니다.

### 주요 필드

| 필드명                      | 설명                                   |
| ------------------------ | ------------------------------------ |
| `id`                     | 대댓글 고유 식별자 (Primary Key)              |
| `content`               | 대댓글 내용                                |
| `user`               | 대댓글 작성자 (User 엔티티와 다대일 관계)      |
| `parent`               | 상위 댓글 (Reply 엔티티와 다대일 관계)      |
| `mention`               | 멘션 정보 (MentionInfo 임베디드 타입)      |
| `isDeleted`              | Soft Delete 플래그 (true면 삭제 상태)        |
| `createdAt`, `updatedAt` | 생성 및 수정 일시                           |

### 주요 메서드

* `createReplyChild()`
  대댓글 생성
* `readReplyChildren()`
  특정 댓글의 대댓글 목록 조회
* `updateReplyChild()`
  대댓글 내용 수정
* `deleteReplyChild()`
  Soft Delete 처리 (삭제 상태로 변경)

---

## 2.3 MentionInfo 임베디드 타입 (`MentionInfo`)

- 대댓글에서 특정 사용자를 멘션할 때 사용하는 임베디드 타입입니다.
- 멘션된 사용자의 ID와 이름을 저장합니다.

### 주요 필드

| 필드명                      | 설명                                   |
| ------------------------ | ------------------------------------ |
| `userId`                     | 멘션된 사용자 ID              |
| `userName`               | 멘션된 사용자 이름                                |

---

# 3. API 기능

## 3.1 댓글 관련 API (ReplyController)

### 1. 댓글 생성

* **URL:** `POST /api/boards/{boardId}/replies`
* **권한:** 로그인한 사용자
* **설명:** 특정 게시글에 새로운 댓글을 생성합니다.

### 요청

```json
{
  "content": "정말 도움이 되는 글이네요! 감사합니다.",
  "parentId": null
}
```

### 응답

```json
{
  "replyId": 123
}
```

### 2. 댓글 목록 조회

* **URL:** `GET /api/boards/{boardId}/replies`
* **권한:** 누구나 조회 가능
* **설명:** 특정 게시글의 댓글 목록을 페이징하여 조회합니다.

### 응답

```json
{
  "content": [
    {
      "id": 123,
      "content": "정말 도움이 되는 글이네요! 감사합니다.",
      "userName": "댓글작성자",
      "like": 5,
      "dislike": 0,
      "createdAt": "2025-01-15T10:30:00",
      "updatedAt": "2025-01-15T10:30:00"
    }
  ],
  "page": 0,
  "size": 5,
  "totalElements": 20,
  "totalPages": 4
}
```

### 3. 댓글 수정

* **URL:** `PATCH /api/boards/{boardId}/replies/{replyId}`
* **권한:** 댓글 작성자만 가능
* **설명:** 댓글의 내용을 수정합니다.

### 4. 댓글 삭제

* **URL:** `DELETE /api/boards/{boardId}/replies/{replyId}`
* **권한:** 댓글 작성자만 가능
* **설명:** 댓글을 소프트 삭제 처리합니다.

### 5. 내 댓글 목록 조회

* **URL:** `GET /api/replies/me`
* **권한:** 로그인한 사용자
* **설명:** 현재 로그인한 사용자가 작성한 댓글 목록을 조회합니다.

### 6. 카테고리별 댓글 수 조회

* **URL:** `GET /api/replies/category-count`
* **권한:** 로그인한 사용자
* **설명:** 현재 사용자가 각 카테고리별로 작성한 댓글 수를 조회합니다.

---

## 3.2 대댓글 관련 API (ReplyChildController)

### 1. 대댓글 생성

* **URL:** `POST /api/replies/{replyId}/reply-children`
* **권한:** 로그인한 사용자
* **설명:** 특정 댓글에 새로운 대댓글을 생성합니다. 멘션 기능을 지원합니다.

### 요청

```json
{
  "content": "@댓글작성자 님 말씀이 정말 맞네요!",
  "mentionId": 456
}
```

### 응답

```json
{
  "replyChildId": 789
}
```

### 2. 대댓글 목록 조회

* **URL:** `GET /api/replies/{replyId}/reply-children`
* **권한:** 누구나 조회 가능
* **설명:** 특정 댓글의 대댓글 목록을 페이징하여 조회합니다.

### 응답

```json
{
  "content": [
    {
      "id": 789,
      "userName": "대댓글작성자",
      "content": "@댓글작성자 님 말씀이 정말 맞네요!",
      "mentionInfo": {
        "userId": 456,
        "userName": "댓글작성자"
      },
      "createdAt": "2025-01-15T11:00:00",
      "updatedAt": "2025-01-15T11:00:00"
    }
  ],
  "page": 0,
  "size": 5,
  "totalElements": 10,
  "totalPages": 2
}
```

### 3. 대댓글 수정

* **URL:** `PATCH /api/replies/reply-children/{replyChildId}`
* **권한:** 대댓글 작성자만 가능
* **설명:** 대댓글의 내용을 수정합니다.

### 4. 대댓글 삭제

* **URL:** `DELETE /api/replies/reply-children/{replyChildId}`
* **권한:** 대댓글 작성자만 가능
* **설명:** 대댓글을 소프트 삭제 처리합니다.

---

# 4. 서비스 구현 요약

## 4.1 ReplyService 주요 기능

* 댓글 작성자 권한 확인
* 댓글 내용 길이 검증 (1-255자)
* 게시글 존재 여부 확인 및 예외 처리
* 카테고리별 댓글 수 집계

## 4.2 ReplyChildService 주요 기능

* 대댓글 작성자 권한 확인
* 대댓글 내용 검증
* 멘션 정보 처리 및 검증
* 상위 댓글 존재 여부 확인

## 4.3 공통 기능

* 소프트 삭제 처리 (`@SQLDelete` 어노테이션 활용)
* QueryDSL을 활용한 복잡한 조회 처리
* 페이징을 통한 성능 최적화

---

# 5. 계층형 댓글 구조

## 5.1 2단계 계층 구조

* **1단계:** 게시글 → 댓글 (1:N)
* **2단계:** 댓글 → 대댓글 (1:N)
* 최대 2단계까지만 지원하여 복잡성을 제한

## 5.2 멘션 기능

* 대댓글에서 특정 사용자를 언급 가능
* `@사용자명` 형태로 멘션 표시
* 멘션된 사용자에게 알림 기능 연동 가능

## 5.3 조회 최적화

* QueryDSL을 활용한 효율적인 계층형 조회
* 인덱스를 통한 조회 성능 최적화
* 페이징을 통한 대용량 데이터 처리

---

# 6. 예외 처리 및 권한 검증

* BusinessException 기반 커스텀 예외 처리
* `@Auth` 어노테이션으로 인증된 사용자만 접근
* 댓글/대댓글 작성자 권한 검증
* 내용 길이 및 형식 검증

---

# 7. 참고

* 댓글 내용은 1-255자로 제한
* 대댓글은 멘션 기능 지원
* 소프트 삭제로 데이터 복구 가능
* 2단계 계층 구조로 복잡성 제한
* 좋아요/싫어요 기능 포함 (댓글만)
* QueryDSL을 활용한 복잡한 쿼리 처리
* 페이징을 통한 성능 최적화