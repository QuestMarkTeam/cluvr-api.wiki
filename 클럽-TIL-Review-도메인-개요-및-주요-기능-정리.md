# 1. 개요

 **TIL 리뷰(TilReview)**는 사용자가 클럽 내에서 작성한 TIL에 대해 AI 기반 피드백을 요청하고, 해당 리뷰 결과를 조회할 수 있는 기능입니다.
클럽 단위로 리뷰 요청 및 열람이 이루어지며, 리뷰 분석은 비동기적으로 배치 서버에서 처리됩니다.

- 클럽 내 TIL에 대해 주 1회만 리뷰 요청 가능

- 리뷰 요청은 **클럽 관리자(Admin/Owner)**만 가능

- 리뷰는 비동기 처리되어 자동으로 분석 및 저장

- 클럽 관리자 또는 클럽 멤버는 모든 리뷰를 열람 가능

- 최근 1주일 이내 완료된 리뷰 목록을 조회하는 기능 제공

---

# 2. TilReview 도메인 및 역할

- TIL 리뷰 요청 및 리뷰 결과를 저장한다.

| 필드명          | 설명                        |
| ------------ | ------------------------- |
| `id`         | 리뷰 고유 식별자 (PK)            |
| `requestId`  | 리뷰 요청자 ID (User id)       |
| `clubId`     | 클럽 고유 ID                  |
| `tilId`      | 리뷰 대상 TIL ID              |
| `tilContent` | 리뷰 요청 당시의 TIL 본문 내용 (스냅샷) |
| `reviewed`   | 리뷰 완료 여부 (기본 false)       |
| `score`      | 리뷰 점수                     |
| `summary`    | TIL 요약 내용                 |
| `feedback`   | 피드백 내용                    |

---

# 3. API 기능 (TilReviewController)

## 1) 리뷰 요청 생성

* **URL:** `POST /api/clubs/{clubId}/tils/{tilId}/reviews/request`
* **권한:** 클럽 관리자 (@IsClubAdmin)
* **설명:** 특정 TIL에 대해 리뷰 요청. 주 1회로 제한됨
* **응답:** HTTP 200 OK (`BaseResponse.success(CREATED)`)

**예외**

* 클럽/TIL 미존재: `NOT_FOUND`
* 이번 주 이미 리뷰 요청한 경우: `INVALID_REQUEST`

---

## 2) 리뷰 단건 조회

* **URL:** `GET /api/clubs/{clubId}/tils/{tilId}/reviews/{reviewId}`
* **권한:** 로그인한 사용자
* **설명:** 특정 리뷰 ID에 해당하는 리뷰 상세 정보 조회
* **응답 예시:**

```json
{
  "reviewId": 1001,
  "clubId": 2001,
  "tilId": 3001,
  "tilContent": "오늘은 Redis에 대해 공부했다...",
  "reviewed": true,
  "score": 80,
  "summary": "Redis의 pub/sub 구조 이해",
  "feedback": "내용은 좋지만 예시가 부족합니다."
}
```

**예외**

* 클럽, TIL, 리뷰 미존재: `NOT_FOUND`

---

## 3) 특정 클럽의 TIL 리뷰 목록 조회

* **URL:** `GET /api/clubs/{clubId}/tils/{tilId}/reviews`
* **권한:** 클럽 멤버 (@IsClubMember)
* **설명:** 클럽의 특정 TIL에 작성된 모든 리뷰를 페이징 조회
* **쿼리 파라미터:** `page`, `size` (기본: size=5, sort=createdAt)
* **응답 예시:**

```json
{
  "content": [
    {
      "reviewId": 1002,
      "clubId": 2001,
      "tilId": 3001,
      "tilContent": "오늘은...",
      "reviewed": true,
      "score": 75,
      "summary": "...",
      "feedback": "..."
    }
  ],
  "page": 0,
  "size": 5,
  "totalElements": 2,
  "totalPages": 1
}
```

---

## 4) 일주일간 완료된 리뷰 목록 조회

* **URL:** `GET /api/clubs/tils/weekly`
* **권한:** 인증 사용자
* **설명:** 최근 일주일 내 reviewed=true 상태인 리뷰 목록 조회
* **쿼리 파라미터:** `page`, `size`
* **응답:** `PageResponseDto<CompletedReviewResponseDto>`

---

# 4. 서비스 구현 요약 (TilReviewService)

---

## 4.1 리뷰 요청 처리

* 해당 TIL, 클럽 존재 여부 검증
* **이번 주 중복 요청 방지**: 주간 범위는 월\~일로 계산
* TIL 내용을 스냅샷 형태로 저장하여 TilReview 생성

---

## 4.2 리뷰 조회

* 리뷰 단건 및 페이징 조회 모두 QueryDSL 기반 DTO 조회
* reviewed 상태와 관계없이 단건 조회 가능
* 주간 리뷰 조회는 reviewed=true인 데이터만 대상

---

# 5. 예외 처리 및 권한 검증

| 항목           | 처리 방식                                                |
| ------------ | ---------------------------------------------------- |
| 클럽/유저/리뷰 미존재 | `BusinessException` + `ResponseCode.NOT_FOUND`       |
| 주간 리뷰 중복 요청  | `BusinessException` + `ResponseCode.INVALID_REQUEST` |
| 권한 검증        | `@IsClubAdmin`, `@IsClubMember` 어노테이션 적용             |
| 리뷰 주간 범위 계산  | `WeeklyDateRange` (LocalDate 기준 월\~일 계산)             |

