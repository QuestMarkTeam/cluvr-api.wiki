# 1. 개요

JoinRequest는 클럽에 가입을 희망하는 사용자의 가입 요청을 의미하며, 다양한 가입 방식과 상태를 관리합니다.
가입 요청은 클럽과 사용자 간의 관계를 나타내며, 가입 상태(대기, 승인, 거절, 취소)를 포함합니다.
가입 신청 답변(Answer)은 별도의 엔티티로 관리하여, 가입 양식에 따른 사용자 입력 데이터를 저장합니다.

---

# 2. 주요 도메인 및 역할

## 2.1 JoinRequest 엔티티

가입 요청의 핵심 정보와 상태를 관리합니다.

* 사용자, 클럽 연관관계 관리
* 가입 상태 및 가입 방식 관리
* 소프트 삭제 지원으로 데이터 논리 삭제 처리

| 필드명        | 설명                                                                     |
| ---------- | ---------------------------------------------------------------------- |
| id         | 가입 요청 고유 식별자 (Primary Key)                                             |
| user       | 가입 신청한 사용자 (User 엔티티 참조)                                               |
| club       | 가입 대상 클럽 (Club 엔티티 참조)                                                 |
| joinStatus | 가입 상태 (PENDING, APPROVED, REJECTED, CANCELED)                          |
| joinType   | 가입 방식 (PROBLEM\_FORM, SUBMISSION\_FORM, DIRECT\_JOIN, SIMPLE\_REQUEST) |
| isDeleted  | 소프트 삭제 플래그 (true면 삭제 처리됨)                                              |

### 주요 메서드

* `approve()`: 가입 요청 승인 처리
* `reject()`: 가입 요청 거절 처리
* `delete()`: 가입 요청 소프트 삭제 처리

---

## 2.2 JoinRequestAnswer 엔티티

가입 신청 시 제출된 답변 데이터를 저장합니다.
가입 양식(Form)의 필드별 답변을 관리하며, 가입 요청과 다대일 관계를 가집니다.

| 필드명         | 설명                             |
| ----------- | ------------------------------ |
| id          | 답변 고유 식별자 (Primary Key)        |
| joinRequest | 해당 가입 요청 (JoinRequest 엔티티 참조)  |
| formFieldId | 답변 대상 가입 양식 필드 ID              |
| fieldType   | 양식 필드 타입 (SUBMISSION, PROBLEM) |
| answer      | 사용자가 입력한 답변 내용                 |
| isDeleted   | 소프트 삭제 플래그                     |

### 주요 메서드

* `updateAnswer(String answer)`: 답변 내용 수정

---

# 3. API 기능 (JoinController)

아, API 쪽을 더 상세하게 작성해달라는 말씀이셨군요!

제가 간략하게 요약한 부분이라 자세한 요청/응답 DTO 필드나 예외 상황, 권한 검증 세부 내용까지 빠졌는데,
아래처럼 **API별로 요청/응답 예시, 권한, 주요 예외, 설명을 상세하게** 정리해 드릴게요.

---

# 3. API 기능 (JoinController) 상세

## 1) 가입 요청 생성

* **URL:** `POST /api/clubs/{clubId}/join`
* **권한:** 로그인한 사용자
* **설명:**

  * 특정 클럽에 가입 요청을 생성합니다.
  * 가입 양식에 따라 입력값이 다를 수 있습니다.
* **요청 예시:**

  ```json
  {
    "joinType": "SUBMISSION_FORM",
    "answers": [
      {"formFieldId": 1, "answer": "열심히 하겠습니다!"},
      {"formFieldId": 2, "answer": "3년차 개발자입니다."}
    ]
  }
  ```
* **응답 예시:**

  ```json
  {
    "joinRequestId": 101
  }
  ```
* **예외:**

  * 클럽 미존재: `NOT_FOUND`
  * 유저 미존재: `NOT_FOUND`
  * 이미 가입 요청 중복: `INVALID_REQUEST`
  * 가입 양식 불일치: `INVALID_REQUEST`

---

## 2) 즉시 가입 처리

* **URL:** `POST /api/clubs/{clubId}/direct-join`
* **권한:** 로그인한 사용자
* **설명:**

  * 가입 방식이 `DIRECT_JOIN`인 클럽에 대해 별도 가입 요청 없이 즉시 가입 처리
* **요청 예시:** 없음 (경로 변수만 사용)
* **응답:**

  * 성공 시 HTTP 200 OK, 바디는 없음
* **예외:**

  * 클럽 미존재: `NOT_FOUND`
  * 가입 방식 불일치: `INVALID_REQUEST`
  * 이미 가입된 경우: `INVALID_REQUEST`

---

## 3) 클럽 가입 요청 목록 조회 (운영자용)

* **URL:** `GET /api/clubs/{clubId}/join`
* **권한:** 클럽 관리자 (`@IsClubAdmin`)
* **설명:**

  * 클럽에 도착한 가입 요청 목록을 페이징하여 조회
* **쿼리 파라미터:**

  * `page`, `size` (페이징)
* **응답 예시:**

  ```json
  {
    "content": [
      {
        "joinRequestId": 101,
        "userId": 1001,
        "userName": "홍길동",
        "joinStatus": "PENDING",
        "joinType": "SUBMISSION_FORM",
        "createdAt": "2025-07-05T10:00:00"
      },
      ...
    ],
    "page": 0,
    "size": 10,
    "totalElements": 35,
    "totalPages": 4
  }
  ```
* **예외:**

  * 클럽 미존재: `NOT_FOUND`
  * 권한 없음: `FORBIDDEN`

---

## 4) 내 가입 요청 목록 조회

* **URL:** `GET /api/clubs/join/my`
* **권한:** 로그인한 사용자
* **설명:**

  * 로그인한 사용자가 보낸 가입 요청 목록 조회 (페이징)
* **쿼리 파라미터:**

  * `page`, `size`
* **응답 예시:**

  ```json
  {
    "content": [
      {
        "joinRequestId": 101,
        "clubId": 2001,
        "clubName": "스터디 모임",
        "joinStatus": "APPROVED",
        "joinType": "DIRECT_JOIN",
        "requestedAt": "2025-06-30T14:00:00"
      },
      ...
    ],
    "page": 0,
    "size": 10,
    "totalElements": 5,
    "totalPages": 1
  }
  ```
* **예외:** 없음 (로그인 사용자 기준)

---

## 5) 가입 요청 상세 조회

* **URL:** `GET /api/clubs/{clubId}/join/{joinRequestId}`
* **권한:** 로그인한 사용자
* **설명:**

  * 특정 가입 요청과 그에 딸린 답변들을 상세 조회
  * 답변이 없는 필드는 `null`로 응답
* **응답 예시:**

  ```json
  {
    "joinRequestId": 101,
    "userId": 1001,
    "joinStatus": "PENDING",
    "joinType": "SUBMISSION_FORM",
    "answers": [
      {
        "formFieldId": 1,
        "fieldType": "SUBMISSION",
        "answer": "열심히 하겠습니다!"
      },
      {
        "formFieldId": 2,
        "fieldType": "SUBMISSION",
        "answer": null
      }
    ],
    "createdAt": "2025-07-01T09:00:00"
  }
  ```
* **예외:**

  * 가입 요청 미존재: `NOT_FOUND`
  * 권한 없음 (본인 또는 클럽 관리자 아님): `FORBIDDEN`

---

## 6) 가입 요청 답변 수정

* **URL:** `PATCH /api/clubs/{clubId}/join/{joinRequestId}`
* **권한:** 로그인한 사용자
* **설명:**

  * 가입 요청에 대한 답변(Answer)을 수정
* **요청 예시:**

  ```json
  {
    "answers": [
      {"formFieldId": 1, "answer": "수정된 답변"}
    ]
  }
  ```
* **응답:**

  * HTTP 204 No Content (성공 시)
* **예외:**

  * 가입 요청 미존재: `NOT_FOUND`
  * 권한 없음: `FORBIDDEN`

---

## 7) 가입 요청 취소

* **URL:** `DELETE /api/clubs/{clubId}/join/{joinRequestId}`
* **권한:** 로그인한 사용자
* **설명:**

  * 가입 요청을 취소 처리, Form 타입 가입 요청 시 답변도 소프트 삭제
* **응답:**

  * HTTP 204 No Content (성공 시)
* **예외:**

  * 가입 요청 미존재: `NOT_FOUND`
  * 권한 없음: `FORBIDDEN`

---

## 8) 초대 코드 가입 요청 생성

* **URL:** `POST /api/clubs/join-with-codes`
* **권한:** 로그인한 사용자
* **설명:**

  * 유효한 초대 코드를 사용해 클럽 가입 요청을 생성
  * 초대 코드 중복 및 유효성 검증 포함
* **요청 예시:**

  ```json
  {
    "inviteCode": "AbcDefG12345"
  }
  ```
* **응답 예시:**

  ```json
  {
    "joinRequestId": 110
  }
  ```
* **예외:**

  * 초대 코드 유효하지 않음: `INVALID_REQUEST`
  * 클럽 미존재: `NOT_FOUND`
  * 중복 가입 요청: `INVALID_REQUEST`

---

# 4. 서비스 구현 요약 (JoinService)

## 4.1 주요 검증

* 클럽 및 사용자 존재 여부 확인
* 가입 상태 및 가입 방식 검증
* 중복 가입 요청 방지
* 권한 검증 (클럽 운영자 권한 포함)
* 가입 요청 취소 시 답변 소프트 삭제 처리

## 4.2 가입 요청 처리

* 가입 양식에 따른 신청 처리 (문제, 제출, 즉시 가입 등)
* 즉시 가입 방식 클럽에 대한 별도 처리
* 초대 코드 가입 요청 검증 및 처리

## 4.3 가입 요청 조회

* 클럽 운영진 기준 가입 요청 페이징 조회
* 로그인 사용자 기준 자신이 보낸 가입 요청 페이징 조회
* 단일 가입 요청 및 답변 상세 조회

## 4.4 가입 요청 수정 및 취소

* 가입 요청 답변 수정
* 가입 요청 상태 변경 (취소 처리) 및 답변 소프트 삭제

---

# 5. 예외 처리 및 권한 검증

* `BusinessException` 기반 예외 처리 (NOT\_FOUND, INVALID\_REQUEST 등)
* 메서드별 권한 어노테이션(`@IsClubAdmin`, 인증된 사용자 등) 적용
* 비즈니스 로직에 따른 권한 및 상태 검증
