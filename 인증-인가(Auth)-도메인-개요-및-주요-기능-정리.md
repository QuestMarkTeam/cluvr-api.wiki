# 인증·인가 도메인 (Cognito 기반)

AWS Cognito User Pool을 이용해 회원가입, 이메일 인증, 로그인/로그아웃, 소셜 로그인 기능을 구현합니다. Spring Security OAuth2 Resource Server로 Cognito JWT를 검증하며, `sub` 클레임을 내부 `User.sub` 필드와 연동합니다.

---

## 1. 주요 DTO

### SignUpUserRequestDto
- `@NotBlank` `name` (최대 10자)
- `@Past` `birthday` (`LocalDate`)
- `@NotBlank @Email` `email`
- `@Pattern` `phoneNumber` (숫자 10~11자리)
- `@NotNull` `gender` (`Enum(Gender)`)
- `@NotNull` `categoryType` (`Enum(CategoryType)`)
- `String` `imageUrl`
- `@Size(8~20)` `password`
- `@NotBlank` `confirmPassword`

### SignUpVerifyRequestDto
- `@NotBlank @Email` `email`
- `@NotBlank @Pattern(6자리 숫자)` `code`

### LoginUserRequestDto
- `@NotBlank @Email` `email`
- `@NotBlank` `password`

### RefreshTokenDto
- `String` `refreshToken`

### SocialLoginRequestDto
- `@NotBlank` `code` (OAuth2 인가 코드)

---

## 2. AuthController 엔드포인트
`@RequestMapping("/api/auth")`

1. **회원가입 (SignUp)**
   - **URL**: `POST /api/auth/signup`
   - **요청 DTO**: `SignUpUserRequestDto`
   - **응답**: `201 Created` `BaseResponse<SignUpUserResponseDto>`
   - **설명**: Cognito에 사용자 생성 요청 후 인증 코드 전송

2. **이메일 인증 (ConfirmSignUp)**
   - **URL**: `POST /api/auth/verify`
   - **요청 DTO**: `SignUpVerifyRequestDto`
   - **응답**: `201 Created` `BaseResponse<String>` (`"이메일 인증이 완료되었습니다."`)
   - **설명**: 전달된 코드로 Cognito `confirmSignUp` 호출

3. **로그인 (Initiate Auth)**
   - **URL**: `POST /api/auth/login`
   - **요청 DTO**: `LoginUserRequestDto`
   - **응답**: `200 OK` `BaseResponse<LoginUserResponseDto>` (JWT 토큰)
   - **설명**: Cognito `USER_PASSWORD_AUTH`로 액세스·리프레시 토큰 발급

4. **로그아웃 (Revoke Token)**
   - **URL**: `POST /api/auth/logout`
   - **요청 DTO**: `RefreshTokenDto`
   - **응답**: `200 OK` `BaseResponse<String>` (`"로그아웃 되었습니다."`)
   - **설명**: Cognito `globalSignOut` 또는 리프레시 토큰 무효화

5. **테스트용 회원가입** (`local`, `test` 프로파일)
   - **URL**: `POST /api/auth/test-signup`
   - **요청 DTO**: `SignUpUserRequestDto`
   - **응답**: `201 Created` `BaseResponse<SignUpUserResponseDto>`
   - **설명**: 로컬 DB에 직접 사용자 생성

6. **소셜 로그인 (OAuth2 Code Grant)**
   - **URL**: `POST /api/auth/social-login`
   - **요청 DTO**: `SocialLoginRequestDto`
   - **응답**: `200 OK` `BaseResponse<SocialLoginResponseDto>` (JWT 토큰)
   - **설명**: 외부 제공자 토큰 교환 후 Cognito 연동 및 JWT 발급

---

## 3. 서비스 구현 요약 (AuthServiceImpl)

- **사용 기술**: AWS SDK `CognitoIdentityProviderClient`, Spring Security OAuth2 Resource Server
- **주요 메서드**:
  - `void signUp(SignUpUserRequestDto dto)`
  - `SignUpUserResponseDto completeSignUp(SignUpVerifyRequestDto req)`
  - `LoginUserResponseDto login(LoginUserRequestDto dto)`
  - `void logout(String refreshToken)`
  - `SignUpUserResponseDto testSignUp(SignUpUserRequestDto dto)`
  - `SocialLoginResponseDto socialLogin(String code)`

---

## 4. 예외 처리 및 권한 검증

- **예외**: `BusinessException` + `ResponseCode` (`INVALID_REQUEST`, `UNAUTHORIZED`, `NOT_FOUND`, `CREATED` 등)
- **Spring Security 설정**:
  ```yaml
  spring:
    security:
      oauth2:
        resourceserver:
          jwt:
            issuer-uri: https://cognito-idp.{region}.amazonaws.com/{userPoolId}
            jwk-set-uri: https://cognito-idp.{region}.amazonaws.com/{userPoolId}/.well-known/jwks.json
  ```
- **인증**: `@Auth` 어노테이션으로 JWT 유효성 및 `sub` 클레임 검사
