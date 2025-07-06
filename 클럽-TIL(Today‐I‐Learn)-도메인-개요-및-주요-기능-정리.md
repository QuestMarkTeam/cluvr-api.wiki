# 1. 개요

TIL(Today I Learned)은 사용자가 클럽 내에서 학습하거나 경험한 내용을 기록하는 기능입니다.
각 TIL은 작성자(사용자)와 클럽에 소속되어 있으며, 타인과의 공유를 통해 상호 피드백과 성장의 기회를 제공합니다.
작성자는 클럽 멤버여야 하며, TIL 작성 시 클럽장에게 알림(Notification)이 발송됩니다.

---

# 2. Til 도메인 및 역할

사용자의 TIL 기록을 저장하는 핵심 엔티티입니다.

| 필드명                  | 설명                             |
| -------------------- | ------------------------------ |
| id                   | TIL 고유 식별자 (Primary Key)       |
| user                 | 작성자 (User 엔티티 참조, ManyToOne)   |
| club                 | 클럽 (Club 엔티티 참조, ManyToOne)    |
| title                | TIL 제목 (최대 50자)                |
| content              | TIL 본문 내용 (최대 1000자)           |
| isDeleted            | Soft Delete 플래그                |
| createdAt, updatedAt | 생성 및 수정 일시 (BaseTimeEntity 상속) |

**주요 메서드**

* `updateTitle(String title)` - 제목 수정
* `updateContent(String content)` - 내용 수정

---

# 3. API 기능 (TilController)

## 1) TIL 생성

* **URL**: `POST /api/clubs/{clubId}/til`
* **권한**: 클럽 멤버만 가능 (`@IsClubMember`)
* **설명**: 클럽에 새로운 TIL을 작성합니다. 클럽장이 아닌 경우, 클럽장에게 알림 전송됩니다.

**요청 예시**

```json
{
  "title": "오늘 배운 것",
  "content": "Jpa 영속성 컨텍스트의 동작 원리를 이해함"
}
```

**응답 예시**

```json
{
  "id": 1001
}
```

---

## 2) TIL 단건 조회

* **URL**: `GET /api/clubs/{clubId}/til/{tilId}`
* **권한**: 클럽 멤버만 가능
* **설명**: 특정 TIL ID로 상세 정보를 조회합니다.

**응답 예시**

```json
{
  "authorId": 101,
  "userId": 101,
  "title": "오늘 배운 것",
  "content": "Jpa 영속성 컨텍스트의 동작 원리를 이해함"
}
```

---

## 3) TIL 목록 조회

* **URL**: `GET /api/clubs/{clubId}/til`
* **권한**: 클럽 멤버만 가능
* **설명**: 클럽 내의 TIL들을 페이징하여 조회합니다.

**쿼리 파라미터**

* `page`, `size` (기본 size = 5)

**응답 예시**

```json
{
  "content": [
    {
      "authorId": 101,
      "userId": 101,
      "title": "오늘 배운 것",
      "content": "Jpa 영속성 컨텍스트의 동작 원리를 이해함"
    }
  ],
  "page": 0,
  "size": 5,
  "totalElements": 15,
  "totalPages": 3
}
```

---

## 4) TIL 수정

* **URL**: `PATCH /api/clubs/{clubId}/til/{tilId}`
* **권한**: 작성자 본인만 가능
* **설명**: 작성자가 본인의 TIL을 수정합니다. null 필드는 업데이트하지 않습니다.

**요청 예시**

```json
{
  "title": "업데이트된 제목",
  "content": "내용을 수정하였습니다."
}
```

**응답**

* HTTP 204 No Content

---

## 5) TIL 삭제

* **URL**: `DELETE /api/clubs/{clubId}/til/{tilId}`
* **권한**: 작성자 본인, 클럽장, 클럽 관리자 가능
* **설명**: 해당 TIL을 삭제합니다 (Soft Delete)

**응답**

* HTTP 204 No Content

---

# 4. 서비스 구현 요약 (TilServiceImpl)

## 4.1 주요 검증

* 작성자 본인 검증
* 클럽장 또는 관리자 권한 검증 (삭제 시)
* 유효한 클럽 및 사용자 존재 여부 확인

## 4.2 알림 기능 (Notification)

* TIL 작성 시, 작성자가 클럽장이 아닌 경우 클럽장에게 알림 발송
* 알림 유형: `TIL`, 대상: `CLUB`, 내용: `'홍길동'님이 클럽에 새로운 TIL을 작성했습니다.`

## 4.3 Soft Delete 지원

* `@SQLDelete`로 TIL 삭제 시 `isDeleted = true` 처리
* 조회 시 `isDeleted = false` 조건 자동 포함

---

# 5. 예외 처리 및 권한 검증

| 예외 상황            | 예외 코드           | 설명                            |
| ---------------- | --------------- | ----------------------------- |
| 클럽 또는 사용자 미존재    | `NOT_FOUND`     | 존재하지 않는 리소스 접근 시              |
| TIL 미존재          | `NOT_FOUND`     | 삭제되었거나 없는 TIL 조회 시            |
| 권한 없음 (작성자 아님 등) | `ACCESS_DENIED` | 본인 이외 수정/삭제 시도                |
| 클럽 멤버 아님         | `ACCESS_DENIED` | `@IsClubMember` 어노테이션으로 권한 제한 |
