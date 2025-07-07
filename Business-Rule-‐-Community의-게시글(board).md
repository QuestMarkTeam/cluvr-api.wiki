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

* 클럽 분류 관리
* 다수의 클럽이 카테고리를 통해 그룹핑되도록 지원
* 클럽 검색 및 분류 필터링에 활용

---

# 3. API 기능 (ClubController)

## 1. 클럽 생성

* **URL:** `POST /clubs`
* **권한:** 로그인한 사용자 (클럽장 자동 지정)
* **설명:** 클럽을 생성하고 클럽장을 등록합니다.

### 요청

```json
{
  "name": "스터디 클럽",
  "clubType": "STUDY",
  "maxMemberCount": 10,
  "minCloverRequirement": 5,
  "greeting": "환영합니다!",
  "description": "열정적인 스터디 모임입니다.",
  "posterUrl": "http://example.com/poster.jpg",
  "isPublic": true,
  "joinType": "SIMPLE_REQUEST",
  "categoryDetail": "개발"
}
```

### 응답

```json
{
  "clubId": 123
}
```

### 예외

* 클럽명 중복: `INVALID_REQUEST`
* 공개 여부 혹은 가입 방식 누락 또는 조합 불일치: `INVALID_REQUEST`

---

## 2. 클럽 단건 조회

* **URL:** `GET /clubs/{clubId}`
* **권한:** 누구나 조회 가능
* **설명:** 특정 클럽 ID로 클럽 정보를 조회합니다.

### 응답

```json
{
  "id": 123,
  "name": "스터디 클럽",
  "clubType": "STUDY",
  "maxMemberCount": 10,
  "minCloverRequirement": 5,
  "greeting": "환영합니다!",
  "description": "열정적인 스터디 모임입니다.",
  "posterUrl": "http://example.com/poster.jpg",
  "isPublic": true,
  "joinType": "SIMPLE_REQUEST",
  "createdAt": "2025-07-05T12:34:56"
}
```

### 예외

* 클럽 미존재: `NOT_FOUND`

---

## 3. 클럽 목록 조회

* **URL:** `GET /clubs`
* **쿼리 파라미터:**

  * `clubType` (필수): `STUDY`, `PROJECT`, `COMMUNITY`
  * `page`, `size` (페이징)
* **권한:** 누구나 조회 가능
* **설명:** 클럽 타입에 따른 페이징된 클럽 목록 조회

### 응답

```json
{
  "content": [
    {
      "id": 123,
      "name": "스터디 클럽",
      "clubType": "STUDY",
      "maxMemberCount": 10,
      "isPublic": true
    },
    ...
  ],
  "page": 0,
  "size": 10,
  "totalElements": 50,
  "totalPages": 5
}
```

---

## 4. 클럽 수정

* **URL:** `PUT /clubs/{clubId}`
* **권한:** 클럽장만 가능 (`@IsClubOwner`)
* **설명:** 클럽명, 인사말, 상세 설명 수정

### 요청 (수정 가능한 필드만 포함)

```json
{
  "name": "새 클럽명",
  "greeting": "새 인사말",
  "description": "업데이트된 설명"
}
```

### 예외

* 클럽 미존재: `NOT_FOUND`
* 클럽명 중복: `INVALID_REQUEST`
* 권한 없음: `FORBIDDEN`

---

## 5. 클럽 삭제

* **URL:** `DELETE /clubs/{clubId}`
* **권한:** 클럽장만 가능 (`@IsClubOwner`)
* **설명:** 클럽 소프트 삭제 및 관련 가입 신청서 삭제

### 예외

* 클럽 미존재: `NOT_FOUND`
* 권한 없음: `FORBIDDEN`

---

## 6. 인원 수 무료 증가

* **URL:** `POST /clubs/{clubId}/upgrade-member`
* **권한:** 클럽장만 가능 (`@IsClubOwner`)
* **설명:** 무료 인원수 증가 (최대 20명까지)

### 요청

```json
{
  "memberCount": 3
}
```

### 예외

* 요청 인원 1명 미만: `INVALID_REQUEST`
* 무료 한도 초과: `INVALID_REQUEST`

---

## 7. 인원 수 잼(Gem) 사용 증가

* **URL:** `POST /clubs/{clubId}/upgrade-member-with-gem`
* **권한:** 클럽장만 가능 (`@IsClubOwner`)
* **설명:** 잼을 사용해 최대 인원 수 5명 증가

### 예외

* 무료 인원 증가 한도 미달 시 사용 시도: `INVALID_REQUEST`
* 클럽 미존재: `NOT_FOUND`
* 권한 없음: `FORBIDDEN`

---

## 8. 초대 코드 생성

* **URL:** `POST /clubs/{clubId}/invite-code`
* **권한:** 클럽 관리자 이상 (`@IsClubAdmin`)
* **설명:** Redis에 3일 TTL로 초대 코드 생성 및 저장, 기존 코드가 있을 경우 재생성

### 응답

```json
{
  "inviteCode": "AbcDefG12345"
}
```

### 예외

* 클럽 미존재: `NOT_FOUND`
* 권한 없음: `FORBIDDEN`

---

## 9. 공개 여부 변경

* **URL:** `PATCH /clubs/{clubId}/privacy`
* **권한:** 클럽장만 가능 (`@IsClubOwner`)
* **설명:** 클럽 공개/비공개 상태 변경 및 가입 방식 자동 변경

### 요청

```json
{
  "isPublic": true
}
```

### 예외

* 공개 여부 누락: `INVALID_REQUEST`
* 상태 동일 시: `INVALID_REQUEST`
* 클럽 미존재: `NOT_FOUND`

---

## 10. 가입 방식 변경

* **URL:** `PATCH /clubs/{clubId}/join-type`
* **권한:** 클럽장만 가능 (`@IsClubOwner`)
* **설명:** 공개 여부와 조합된 유효한 가입 방식으로 변경

### 요청

```json
{
  "joinType": "SIMPLE_REQUEST"
}
```

### 예외

* 가입 방식 누락 또는 조합 불일치: `INVALID_REQUEST`
* 클럽 미존재: `NOT_FOUND`

---

# 4. 서비스 구현 요약 (ClubServiceImpl)

## 4.1 주요 검증

* 클럽명 중복 확인
* 공개 여부와 가입 방식 조합 검증
* 인원 증가 시 제한 체크
* 클럽 존재 여부 확인 및 예외 처리

## 4.2 클럽 생성 로직

* 사용자 조회 및 검증
* 클럽 저장
* 카테고리 생성
* 클럽장 멤버 등록

## 4.3 초대코드 생성 및 Redis 저장

* `SecureRandom` + Base64 URL Safe 인코딩으로 12자리 코드 생성
* Redis Hash 저장, 3일 TTL 설정
* 기존 코드 중복 검사 후 재생성

## 4.4 인원 증가 정책

* 20명까지 무료 증가 가능
* 20명 초과 시 잼 사용 필요, 잼당 5명 증가

## 4.5 공개 여부 변경 시 자동 가입방식 변경

---

# 5. Redis 기반 초대코드 캐시 (ClubRedisService)

* RedisTemplate 이용
* 초대코드 및 메타데이터를 Hash 자료구조에 저장
* TTL 설정 (3일)
* 중복 키 존재 여부 확인 가능

---

# 6. 예외 처리 및 권한 검증

* BusinessException 기반 커스텀 예외 처리
* 클럽장, 관리자 권한 어노테이션(`@IsClubOwner`, `@IsClubAdmin`)으로 메서드 단위 접근 제한

---

# 7. 참고

* 클럽 최대 인원 제한: 50명
* 무료 인원 증가 한도: 20명
* 잼(Gem)으로 인원 증가 시 5명씩 추가 가능
* 초대코드는 Redis에 저장, 만료 후 자동 삭제
* 공개 클럽은 초대 코드 가입 방식 불가, 비공개 클럽은 초대 코드 가입 방식만 허용
