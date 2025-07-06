# 1. 개요

* Notice(공지사항)는 클럽 내에서 공지 정보를 전달하기 위한 도메인입니다.
* 공지사항은 작성자(유저)와 클럽에 연관되며, 제목과 내용, 생성 및 수정 일시를 포함합니다.
* 공지사항은 소프트 삭제 방식으로 관리되어 실제 데이터 삭제 없이 상태만 변경됩니다.

---

# 2. 주요 도메인 및 역할

## 2.1 Notice 엔티티 (Notice)

공지사항의 핵심 정보를 저장 및 관리합니다.
유저, 클럽과 각각 다대일 관계를 가지며, 제목과 내용, 삭제 여부 필드를 포함합니다.

### 주요 필드

| 필드명                  | 설명                           |
| -------------------- | ---------------------------- |
| id                   | 공지사항 고유 식별자 (Primary Key)    |
| user                 | 작성자 유저 (ManyToOne, User 엔티티) |
| club                 | 소속 클럽 (ManyToOne, Club 엔티티)  |
| title                | 공지 제목                        |
| content              | 공지 내용                        |
| isDeleted            | 소프트 삭제 여부 (true면 삭제 상태)      |
| createdAt, updatedAt | 생성 및 수정 일시                   |

### 주요 메서드

* updateTitle(String title) : 제목 변경
* updateContent(String content) : 내용 변경
* (소프트 삭제는 JPA @SQLDelete 어노테이션으로 처리)

### 역할과 책임

* 공지사항의 생성, 조회, 수정, 삭제 관리
* 소프트 삭제를 통한 데이터 무결성 유지
* 작성자와 클럽 연관 관계 관리

---

# 3. API 기능 (NoticeController)

## 1. 공지사항 생성

* **URL:** `POST /api/clubs/{clubId}/notices`
* **권한:** 클럽 관리자 이상 (`@IsClubAdmin`)
* **설명:** 특정 클럽에 공지사항을 생성합니다.

### 요청

```json
{
  "title": "공지 제목",
  "content": "공지 내용"
}
```

### 응답

```json
{
  "noticeId": 789
}
```

### 예외

* 클럽 미존재: `NOT_FOUND`
* 권한 없음: `FORBIDDEN`
* 요청 데이터 검증 실패: `INVALID_REQUEST`

---

## 2. 공지사항 단건 조회

* **URL:** `GET /api/clubs/{clubId}/notices/{noticeId}`
* **권한:** 누구나 조회 가능
* **설명:** 특정 공지사항 ID로 상세 정보를 조회합니다.

### 응답

```json
{
  "noticeId": 789,
  "authorId": 456,
  "title": "공지 제목",
  "contents": "공지 내용"
}
```

### 예외

* 공지사항 미존재: `NOT_FOUND`

---

## 3. 공지사항 목록 조회

* **URL:** `GET /api/clubs/{clubId}/notices`
* **권한:** 누구나 조회 가능
* **설명:** 특정 클럽의 공지사항 목록을 페이징 조회합니다.

### 요청 쿼리 파라미터

* `page` (기본 0)
* `size` (기본 5)
* `sort` (기본 createdAt 기준)

### 응답 (예시)

```json
{
  "content": [
    {
      "noticeId": 789,
      "authorId": 456,
      "title": "공지 제목",
      "contents": "공지 내용"
    },
    ...
  ],
  "page": 0,
  "size": 5,
  "totalElements": 20,
  "totalPages": 4
}
```

---

## 4. 공지사항 수정

* **URL:** `PATCH /api/clubs/{clubId}/notices/{noticeId}`
* **권한:** 클럽 관리자 이상 (`@IsClubAdmin`)
* **설명:** 공지사항 제목 또는 내용을 부분 수정합니다.

### 요청

```json
{
  "title": "수정된 공지 제목",
  "content": "수정된 공지 내용"
}
```

### 응답

* HTTP 204 No Content (성공 시)

### 예외

* 공지사항 미존재: `NOT_FOUND`
* 권한 없음: `FORBIDDEN`
* 요청 데이터 검증 실패: `INVALID_REQUEST`

---

## 5. 공지사항 삭제

* **URL:** `DELETE /api/clubs/{clubId}/notices/{noticeId}`
* **권한:** 클럽 관리자 이상 (`@IsClubAdmin`)
* **설명:** 공지사항을 소프트 삭제 처리합니다.

### 응답

* HTTP 204 No Content (성공 시)

### 예외

* 공지사항 미존재: `NOT_FOUND`
* 권한 없음: `FORBIDDEN`

---

# 4. 서비스 구현 요약 (NoticeServiceImpl)

* 유저, 클럽, 공지사항 존재 여부 검증
* 공지사항 생성 시 연관 엔티티 참조 및 저장
* 공지사항 조회 시 DTO 매핑 및 예외 처리
* 페이징 적용한 공지사항 목록 조회
* 제목, 내용 부분 업데이트 처리
* 소프트 삭제 적용하여 삭제 처리
* 클럽 관리자 권한 검증 어노테이션(`@IsClubAdmin`) 적용

---

# 5. 참고

* 공지사항은 클럽 내 소통을 위한 공식 알림 수단
* 소프트 삭제 방식을 사용하여 데이터 무결성과 복구 가능성 유지
* 공지사항 목록 조회 시 최신순 정렬 기본
* 생성자(작성자) 정보는 DB에서 관리하나 API 응답에 포함하지 않음(필요 시 확장 가능)

