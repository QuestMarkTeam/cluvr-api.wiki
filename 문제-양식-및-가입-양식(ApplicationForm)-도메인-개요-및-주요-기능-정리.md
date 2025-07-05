# 1. 개요

ApplicationForm은 클럽 가입 시 사용자가 제출하는 다양한 신청 양식을 관리하는 도메인입니다.
가입 방식에 따라 문제 제출 양식(ProblemForm), 제출 양식(SubmissionForm) 등이 있으며, 클럽별로 하나 이상의 양식을 등록, 수정, 활성화할 수 있습니다.
이는 클럽 가입 절차를 유연하고 체계적으로 관리하도록 지원합니다.

---

# 2. 주요 도메인 및 역할

## 2.1 ProblemForm 엔티티 (문제 양식)

문제 기반 가입 방식을 위한 문제 제출 양식을 나타냅니다.

* 여러 개 등록 가능하며, 클럽별로 활성화된 문제 양식은 하나만 존재할 수 있습니다.
* 문제 내용, 제출 안내, 채점 기준 등 정보를 포함합니다.
* 소프트 삭제(Soft Delete)를 지원합니다.

**주요 필드**

| 필드명                    | 설명                | 비고                  |
| ---------------------- | ----------------- | ------------------- |
| id                     | 문제 양식 고유 식별자 (PK) |                     |
| problemTemplate        | 문제 양식 텍스트         | 필수, TEXT 타입         |
| submissionInstructions | 제출 시 유의사항 및 안내    | TEXT 타입             |
| gradingCriteria        | 채점 기준 설명          | 최대 100자             |
| isActive               | 활성화 상태            | Boolean, 기본 false   |
| club                   | 소속 클럽             | @ManyToOne, Lazy 로딩 |
| isDeleted              | 소프트 삭제 플래그        | Boolean, 기본 false   |

**주요 메서드**

* `updateProblemForm(String)` : 문제 템플릿 수정
* `updateSubmissionInstructions(String)` : 제출 안내 수정
* `updateGradingCriteria(String)` : 채점 기준 수정
* `activate()` : 활성화
* `deactivate()` : 비활성화

---

## 2.2 SubmissionForm 엔티티 (제출 양식)

가입 시 제출할 추가 정보를 담는 양식을 나타냅니다.
클럽당 하나만 존재하며, 단일 제출 템플릿 정보를 저장합니다.

**주요 필드**

| 필드명                | 설명           | 비고                 |
| ------------------ | ------------ | ------------------ |
| id                 | 제출 양식 고유 식별자 |                    |
| submissionTemplate | 제출 양식 텍스트    | TEXT 타입            |
| club               | 소속 클럽        | @OneToOne, Lazy 로딩 |

**주요 메서드**

* `updateSubmissionTemplate(String)` : 제출 템플릿 수정

---

# 3. API 기능 (ProblemFormController / SubmissionFormController)

물론이지! 아래는 `ApplicationForm` 관련 API 명세를 **ClubController 양식**과 똑같이 맞춘 내용이야. 두 가지 유형의 가입 양식이 있으니까, 각각 나눠서 정리했어:

---

# 3. ProblemForm API 기능 (ProblemFormController)

## 1) 문제 양식 생성 (ProblemForm)

* **URL:** `POST /api/clubs/{clubId}/problem-forms`
* **권한:** 클럽장만 가능 (`@Auth` 인증 포함)
* **설명:** 클럽의 가입 방식이 문제 제출 방식(`PROBLEM_FORM`)일 경우, 새로운 문제 양식을 생성하고 기존 활성화된 양식은 비활성화합니다.

### 요청

```json
{
  "problemTemplate": "문제를 작성해주세요.",
  "submissionInstructions": "10분 내 제출해주세요.",
  "gradingCriteria": "정확성, 시간 복잡도 기준으로 채점"
}
```

### 응답

```json
{
  "id": 1
}
```

### 예외

* 클럽 미존재: `NOT_FOUND`
* 클럽의 가입 방식이 문제 양식이 아닌 경우: `INVALID_REQUEST`

---

## 2) 문제 양식 단건 조회

* **URL:** `GET /api/clubs/{clubId}/problem-forms/{problemFormId}`
* **권한:** 누구나
* **설명:** 특정 문제 양식을 조회합니다.

### 응답

```json
{
  "id": 1,
  "problemTemplate": "문제를 작성해주세요.",
  "submissionInstructions": "10분 내 제출해주세요.",
  "gradingCriteria": "정확성, 시간 복잡도 기준",
  "isActive": true,
  "createdAt": "2025-07-05T13:00:00"
}
```

### 예외

* 양식 미존재: `NOT_FOUND`

---

## 3) 문제 양식 목록 조회 (페이징)

* **URL:** `GET /api/clubs/{clubId}/problem-forms`
* **권한:** 누구나
* **설명:** 클럽에 등록된 모든 문제 양식 목록을 조회합니다.

### 응답

```json
{
  "content": [
    {
      "id": 1,
      "problemTemplate": "문제를 작성해주세요.",
      "isActive": true
    },
    {
      "id": 2,
      "problemTemplate": "다른 문제입니다.",
      "isActive": false
    }
  ],
  "page": 0,
  "size": 5,
  "totalElements": 2,
  "totalPages": 1
}
```

### 예외

* 없음

---

## 4) 활성화된 문제 양식 단건 조회

* **URL:** `GET /api/clubs/{clubId}/problem-forms/active`
* **권한:** 누구나
* **설명:** 클럽에서 현재 활성화된 문제 양식을 단건 조회합니다.

### 응답

```json
{
  "id": 1,
  "problemTemplate": "문제를 작성해주세요.",
  "submissionInstructions": "10분 내 제출해주세요.",
  "gradingCriteria": "정확성 기준",
  "isActive": true,
  "createdAt": "2025-07-05T13:00:00"
}
```

### 예외

* 활성화된 양식 없음: `INVALID_REQUEST`

---

## 5) 문제 양식 수정

* **URL:** `PATCH /api/clubs/{clubId}/problem-forms/{problemFormId}`
* **권한:** 클럽장만 가능
* **설명:** 문제 템플릿, 제출 안내, 채점 기준을 수정합니다. 필드 개별 수정 가능.

### 요청

```json
{
  "problemTemplate": "새 문제 템플릿입니다.",
  "submissionInstructions": "변경된 제출 안내입니다.",
  "gradingCriteria": "로직 완성도 기준"
}
```

### 응답

응답 없음 (`204 No Content`)

### 예외

* 클럽/양식 불일치: `NOT_FOUND`

---

## 6) 문제 양식 삭제

* **URL:** `DELETE /api/clubs/{clubId}/problem-forms/{problemFormId}`
* **권한:** 클럽장만 가능
* **설명:** 문제 양식을 soft delete 처리합니다.

### 응답

응답 없음 (`204 No Content`)

### 예외

* 클럽/양식 불일치: `NOT_FOUND`

---

## 7) 문제 양식 활성화/비활성화 전환

* **URL:** `PATCH /api/clubs/{clubId}/problem-forms/{problemFormId}/activation?active=true`
* **권한:** 클럽장만 가능
* **설명:** 문제 양식을 활성화 또는 비활성화합니다. 활성화 시 다른 모든 양식은 자동 비활성화됩니다.

### 응답

응답 없음 (`204 No Content`)

### 예외

* 이미 해당 상태인 경우: `INVALID_REQUEST`
* 클럽과 양식 불일치: `INVALID_REQUEST`

---

# 4. SubmissionForm API 기능 (SubmissionFormController)

## 1) 제출 양식 생성 (SubmissionForm)

* **URL:** `POST /api/clubs/{clubId}/submission-forms`
* **권한:** 클럽장만 가능
* **설명:** 가입 방식이 `SUBMISSION_FORM`인 클럽에 제출 양식을 최초 1회 등록합니다.

### 요청

```json
{
  "submissionForm": "GitHub 링크와 간단한 자기소개를 제출해주세요."
}
```

### 응답

```json
{
  "id": 3
}
```

### 예외

* 클럽 미존재: `NOT_FOUND`
* 가입 방식이 다를 경우: `INVALID_REQUEST`
* 이미 제출 양식 존재: `INVALID_REQUEST`

---

## 2) 제출 양식 단건 조회

* **URL:** `GET /api/clubs/{clubId}/submission-forms/{submissionFormId}`
* **권한:** 누구나
* **설명:** 제출 양식을 단건 조회합니다.

### 응답

```json
{
  "id": 3,
  "submissionTemplate": "GitHub 링크와 간단한 자기소개를 제출해주세요.",
  "createdAt": "2025-07-05T14:00:00"
}
```

### 예외

* 제출 양식 미존재: `NOT_FOUND`

---

## 3) 제출 양식 목록 조회 (페이징)

* **URL:** `GET /api/clubs/{clubId}/submission-forms`
* **권한:** 누구나
* **설명:** 해당 클럽의 제출 양식 목록을 조회합니다.

### 응답

```json
{
  "content": [
    {
      "id": 3,
      "submissionTemplate": "자기소개 포함",
      "createdAt": "2025-07-05T14:00:00"
    }
  ],
  "page": 0,
  "size": 5,
  "totalElements": 1,
  "totalPages": 1
}
```

### 예외

* 없음

---

## 4) 제출 양식 수정

* **URL:** `PATCH /api/clubs/{clubId}/submission-forms/{submissionFormId}`
* **권한:** 클럽장만 가능
* **설명:** 제출 템플릿 내용을 수정합니다.

### 요청

```json
{
  "submissionTemplate": "변경된 제출 안내입니다."
}
```

### 응답

응답 없음 (`204 No Content`)

### 예외

* 클럽/양식 불일치: `NOT_FOUND`

---

## 5) 제출 양식 삭제

* **URL:** `DELETE /api/clubs/{clubId}/submission-forms/{submissionFormId}`
* **권한:** 클럽장만 가능
* **설명:** 제출 양식을 삭제합니다.

### 응답

응답 없음 (`204 No Content`)

### 예외

* 클럽/양식 불일치: `NOT_FOUND`

---

# 5. 서비스 구현 요약

* 클럽 존재 여부 및 가입 방식 검증
* ProblemForm은 클럽별 여러 개 등록 가능하나 활성화는 단일 양식만 허용
* SubmissionForm은 클럽당 하나만 생성 가능
* 문제 양식 생성 시 기존 활성화된 양식 비활성화 처리
* 소프트 삭제 처리 적용 (ProblemForm)
* 예외 상황 별 BusinessException 처리
* 페이지네이션 및 단건 조회 지원

---

# 6. 예외 처리 및 권한 검증

* `BusinessException`을 통한 커스텀 예외 관리
* 클럽장 권한 검증을 위해 `@Auth` 사용자 인증 및 클럽 소속 확인
* 가입 방식과 클럽 상태에 따른 유효성 검증