# User 및 인증·인가 도메인 개요

클럽 서비스에서 사용자 프로필 관리와 외부 인증 정보를 처리하는 핵심 도메인입니다. `User` 엔티티는 사용자 기본 정보와 권한, 카테고리, 젬(gem) 등의 속성을 관리하며, 인증/인가 도메인은 외부 제공자(`sub`)를 내부 사용자 ID로 매핑하는 역할을 수행합니다.

---

## 1. 주요 도메인 및 역할

### 1.1 User 엔티티
사용자 프로필과 권한, 카테고리, 젬 정보를 저장합니다.

| 필드명         | 설명                           | 비고                                  |
|---------------|--------------------------------|---------------------------------------|
| `id`          | 사용자 고유 식별자 (PK)        | `Long`, `@Id`, `@GeneratedValue`      |
| `name`        | 사용자 이름                    | `String`, 필수                        |
| `email`       | 이메일                         | `String`, `@Email` 검증              |
| `password`    | 암호화된 비밀번호              | `String`                              |
| `phoneNumber` | 전화번호                       | `String`                              |
| `birthday`    | 생년월일                       | `LocalDate`                           |
| `gender`      | 성별                           | `Enum(Gender)`                       |
| `userRole`    | 사용자 역할                    | `Enum(UserRole)`                     |
| `categoryType`| 관심 카테고리                  | `Enum(CategoryType)`                 |
| `gem`         | 젬 포인트                      | `Integer`, 기본 `0`                   |
| `imageUrl`    | 프로필 이미지 URL              | `String`                              |
| `sub`         | 외부 인증 제공자 고유값        | `String`                              |
| `isDeleted`   | 소프트 삭제 플래그             | `Boolean`, 기본 `false`               |

**주요 메서드**
- `changeName(String name)`
- `changeBirthday(LocalDate birthday)`
- `changeGender(Gender gender)`
- `softDelete()` → `isDeleted = true`

### 1.2 DTO
- **UpdateUserRequestDto**: 프로필 업데이트 요청용 (`name`, `phoneNumber`, `categoryType`, `imageUrl`, `gender`, `birthday`)
- **GetUserMeResponseDto**: 본인 프로필 조회 응답
- **GetUserOtherResponseDto**: 타인 프로필 조회 응답
- **GetUserGemResponseDto**: 본인 젬 포인트 조회 응답

| DTO                      | 주요 필드                                                         |
|--------------------------|-------------------------------------------------------------------|
| UpdateUserRequestDto     | `name`, `phoneNumber`, `categoryType`, `imageUrl`, `gender`, `birthday` |
| GetUserMeResponseDto     | `id`, `name`, `birthday`, `email`, `phoneNumber`, `userRole`, `gender`, `categoryType`, `gem`, `imageUrl`, `createdAt`, `updatedAt` |
| GetUserOtherResponseDto  | `id`, `name`, `birthday`, `gender`, `categoryType`, `userRole`, `gem`, `imageUrl`, `createdAt` |
| GetUserGemResponseDto    | `gem`                                                             |

### 1.3 컨트롤러
- **UserController**
  - `GET  /api/users/me`         : 본인 프로필 조회
  - `GET  /api/users/{id}`      : 다른 사용자 프로필 조회
  - `GET  /api/users/me/gem`    : 본인 젬 조회
  - `PATCH /api/users/me`       : 본인 프로필 수정
  - `DELETE /api/users/me`      : 본인 탈퇴 (소프트 삭제)

- **UserExternalController**
  - `GET /api/users/sub/{sub}/user-id` : 외부 `sub` → 내부 사용자 ID 매핑 조회

---

## 2. API 기능 상세

### 2.1 본인 프로필 조회
- **URL**: `GET /api/users/me`
- **권한**: 인증된 사용자 (`@Auth`)
- **설명**: 본인의 프로필 정보를 반환
- **응답 예시**:
```json
{
  "id": 1,
  "name": "홍길동",
  "birthday": "1990-01-01",
  "email": "hong@example.com",
  "phoneNumber": "010-1234-5678",
  "userRole": "USER",
  "gender": "MALE",
  "categoryType": "SPORTS",
  "gem": 100,
  "imageUrl": "https://...",
  "createdAt": "2025-07-01T10:00:00",
  "updatedAt": "2025-07-05T14:00:00"
}
```
- **예외**:
  - 미인증: `UNAUTHORIZED`

### 2.2 타인 프로필 조회
- **URL**: `GET /api/users/{id}`
- **권한**: 누구나
- **설명**: 다른 사용자의 프로필을 반환 (본인 조회 시 `INVALID_REQUEST`)
- **예외**:
  - 사용자 미존재: `NOT_FOUND`
  - 본인 조회 요청: `INVALID_REQUEST`

### 2.3 본인 젬 조회
- **URL**: `GET /api/users/me/gem`
- **권한**: 인증된 사용자 (`@Auth`)
- **설명**: 본인의 젬 포인트만 반환
- **예외**:
  - 미인증: `UNAUTHORIZED`

### 2.4 프로필 수정
- **URL**: `PATCH /api/users/me`
- **권한**: 인증된 사용자 (`@Auth`)
- **설명**: 전달된 필드만 선택적으로 업데이트
- **요청 예시**:
```json
{
  "name": "새 이름",
  "phoneNumber": "010-0000-0000",
  "categoryType": "MUSIC",
  "imageUrl": "https://...",
  "gender": "FEMALE",
  "birthday": "1992-12-12"
}
```
- **예외**:
  - 사용자 미존재: `NOT_FOUND`
  - 전화번호 중복: `INVALID_REQUEST`

### 2.5 회원 탈퇴 (소프트 삭제)
- **URL**: `DELETE /api/users/me`
- **권한**: 인증된 사용자 (`@Auth`)
- **설명**: `isDeleted` 플래그를 `true`로 설정하여 소프트 삭제 처리

### 2.6 외부 `sub` → 내부 ID 매핑
- **URL**: `GET /api/users/sub/{sub}/user-id`
- **권한**: 인증 불필요
- **설명**: 외부 인증 제공자(`sub`) 값을 내부 사용자 ID로 매핑하여 반환
- **예외**:
  - 매핑된 사용자 없음: `NOT_FOUND`

---

## 3. 서비스 구현 요약
- **UserServiceImpl**
  - `getMyProfile()`, `getUserGem()`, `getOtherProfile()`
  - `updateUser(UpdateUserRequestDto)`: non-null 필드만 변경, 중복 검증
  - `deleteUser()`: soft delete 처리
- **UserQueryServiceImpl**
  - `findBySub(String sub)`: `sub` → 사용자 조회 후 `id` 반환

## 4. 예외 처리 및 권한 검증
- `BusinessException`을 통한 커스텀 예외 관리
- `ResponseCode` Enum 활용 (`NOT_FOUND`, `INVALID_REQUEST`, `UNAUTHORIZED` 등)
- `@Auth` 어노테이션으로 사용자 인증 및 권한 검증
