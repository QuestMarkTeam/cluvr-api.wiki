# 1. 개요

- 인증·인가 도메인은 AWS Cognito User Pool을 기반으로 사용자 가입(SignUp), 이메일 인증(ConfirmSignUp), 로그인(Login), 로그아웃(Logout), 소셜 로그인(Social Login) 기능을 제공합니다.
- Spring Security OAuth2 Resource Server로 발급된 JWT를 검증하며, JWT의 `sub` 클레임을 내부 `User.sub` 필드와 매핑합니다.

---

# 2. 주요 도메인 및 역할

## 2.1 요청 DTO
| DTO                         | 설명                                      |
|-----------------------------|-------------------------------------------|
| `SignUpUserRequestDto`      | 이메일/비밀번호 기반 회원가입 요청          |
| `SignUpVerifyRequestDto`    | 이메일 인증 코드 확인 요청                 |
| `LoginUserRequestDto`       | 이메일/비밀번호 로그인 요청                |
| `RefreshTokenDto`           | 로그아웃용 리프레시 토큰 전달               |
| `SocialLoginRequestDto`     | OAuth2 소셜 로그인 인가 코드 전달           |

## 2.2 응답 DTO
| DTO                         | 설명                                      |
|-----------------------------|-------------------------------------------|
| `LoginUserResponseDto`      | 로그인 응답 (accessToken, refreshToken)   |
| `SocialLoginResponseDto`    | 소셜 로그인 응답 (accessToken, refreshToken) |
| `SignUpUserResponseDto`     | 테스트용 회원가입 결과 (userId)            |

---

# 3. API 기능 (AuthController)

### 3.1 회원가입 (SignUp)
- **URL:** `POST /api/auth/signup`
- **권한:** 모두
- **설명:** Cognito에 사용자 가입 요청 후 이메일 인증 코드 전송
- **요청 예시 (`SignUpUserRequestDto`):**
  ```json
  {
    "name": "홍길동",
    "email": "user@example.com",
    "phoneNumber": "01012345678",
    "birthday": "1990-01-01",
    "gender": "MALE",
    "categoryType": "IT",
    "imageUrl": "https://...",
    "password": "P@ssw0rd!",
    "confirmPassword": "P@ssw0rd!"
  }
  ```
- **응답 예시:**
  ```json
  {
    "status": "SUCCESS",
    "data": "회원가입 요청이 성공적으로 전송되었습니다. 이메일 인증을 진행해주세요.",
    "code": "CREATED"
  }
  ```
- **예외:** 이메일 중복, Cognito 오류 → `INVALID_REQUEST`

### 3.2 이메일 인증 (ConfirmSignUp)
- **URL:** `POST /api/auth/verify`
- **권한:** 모두
- **설명:** 전달된 코드로 Cognito ConfirmSignUp 호출
- **요청 예시 (`SignUpVerifyRequestDto`):**
  ```json
  {
    "email": "user@example.com",
    "code": "654321"
  }
  ```
- **응답:** `201 Created` +
  ```json
  { "status": "SUCCESS", "data": "이메일 인증이 완료되었습니다.", "code": "CREATED" }
  ```
- **예외:** 인증 실패 → `INVALID_REQUEST`

### 3.3 로그인 (Login)
- **URL:** `POST /api/auth/login`
- **권한:** 모두
- **설명:** Cognito USER_PASSWORD_AUTH 플로우로 로그인 및 토큰 발급
- **요청 예시 (`LoginUserRequestDto`):**
  ```json
  { "email": "user@example.com", "password": "P@ssw0rd!" }
  ```
- **응답 예시 (`LoginUserResponseDto`):**
  ```json
  {
    "status": "SUCCESS",
    "data": { "accessToken": "eyJraWQiOi...", "refreshToken": "eyJraWQiOi..." },
    "code": "OK"
  }
  ```
- **예외:** 인증 실패 → `UNAUTHORIZED`

### 3.4 로그아웃 (Logout)
- **URL:** `POST /api/auth/logout`
- **권한:** 인증된 사용자
- **설명:** 전달된 리프레시 토큰으로 Cognito globalSignOut 호출 및 무효화
- **요청 예시 (`RefreshTokenDto`):**
  ```json
  { "refreshToken": "eyJraWQiOi..." }
  ```
- **응답 예시:**
  ```json
  { "status": "SUCCESS", "data": "로그아웃 되었습니다.", "code": "OK" }
  ```
- **예외:** 세션/토큰 미존재 → `NOT_FOUND`

### 3.5 테스트용 회원가입 (TestSignUp)
- **URL:** `POST /api/auth/test-signup`
- **권한:** `local`, `test` 프로파일
- **설명:** 로컬 DB 직접 사용자 생성 (테스트 목적)
- **요청 예시:** `SignUpUserRequestDto` 동일 사용
- **응답 예시 (`SignUpUserResponseDto`):**
  ```json
  { "status": "SUCCESS", "data": { "userId": 123 }, "code": "CREATED" }
  ```

### 3.6 소셜 로그인 (Social Login)
- **URL:** `POST /api/auth/social-login`
- **권한:** 모두
- **설명:** 외부 OAuth2 인가 코드로 Cognito Social 로그인 후 토큰 발급
- **요청 예시 (`SocialLoginRequestDto`):**
  ```json
  { "code": "4/0AX4X..." }
  ```
- **응답 예시 (`SocialLoginResponseDto`):**
  ```json
  { "status": "SUCCESS", "data": { "accessToken": "eyJraWQiOi...", "refreshToken": "eyJraWQiOi..." }, "code": "OK" }
  ```
- **예외:** 인증 실패 → `UNAUTHORIZED`

---

# 4. 서비스 구현 요약 (AuthServiceImpl)

- **주요 메서드**
  1. `void signUp(SignUpUserRequestDto dto)`
  2. `void completeSignUp(SignUpVerifyRequestDto dto)`
  3. `LoginUserResponseDto login(LoginUserRequestDto dto)`
  4. `void logout(String refreshToken)`
  5. `SignUpUserResponseDto testSignUp(SignUpUserRequestDto dto)`
  6. `SocialLoginResponseDto socialLogin(String code)`

- **로직**
  - `signUp`: Cognito 회원가입 요청
  - `completeSignUp`: Cognito 이메일 인증 처리
  - `login`: Cognito 로그인 토큰 발급
  - `logout`: Cognito 세션 종료
  - `testSignUp`: 로컬 DB 테스트용 가입
  - `socialLogin`: 외부 인가 코드로 Cognito 연동 로그인

---

# 5. 예외 처리 및 권한 검증

- `BusinessException` + `ResponseCode`(`INVALID_REQUEST`, `UNAUTHORIZED`, `NOT_FOUND`, `CREATED` 등)
- Spring Security OAuth2 Resource Server 설정:
  ```yaml
  spring:
    security:
      oauth2:
        resourceserver:
          jwt:
            issuer-uri: https://cognito-idp.{region}.amazonaws.com/{userPoolId}
            jwk-set-uri: https://cognito-ipd.{region}.amazonaws.com/{userPoolId}/.well-known/jwks.json
  ```
- `@Auth` 어노테이션으로 요청별 권한 검증 및 JWT `sub` 클레임 매핑
