### 구조 개요

```
Client ─▶ API Gateway ─▶ Spring EC2 서버 (알림 서비스 등)
                ▲
         JWT 검증 (Cognito)
```

### 인증 흐름

1. **사용자 로그인/회원가입**
   - Cognito Hosted UI or 직접 구현 (Client Credentials 방식 포함)
   - 로그인 성공 시 **ID Token / Access Token / Refresh Token** 발급

2. **API 요청 시**
   - 클라이언트는 `Authorization: Bearer {access_token}` 헤더로 요청
   - API Gateway에서 **JWT 서명/만료 검증**
   - 검증 통과 시 Spring 서버로 전달됨

3. **Spring 서버 내부**
   - `@AuthenticationPrincipal Jwt jwt` 또는 `SecurityContext` 활용
   - `jwt.getSubject()` 또는 `claim("sub")` → API 서버에서 `userId` 조회
   - `userId` 기준으로 알림 저장/조회 처리

### 보안 및 설계 포인트

- **JWT 검증 책임 분리**
  - API Gateway가 1차 검증 → Spring 서버는 비즈니스만 집중

- **사용자 식별**
  - `custom:userId` 클레임은 일부 리전에서 미지원
  - 대안: `sub` → API 서버에서 `userId` 조회 매핑 필요

- **유지 관리**
  - Gateway에 JWT 키 정보 자동 반영 (Cognito JWKS)
  - EC2 서버에서는 토큰을 직접 검증하지 않도록 설정 권장

### 참고

- 토큰에 `sub` 외 사용자 정보는 최소화
- 역할(Role) 정보가 필요하면 Spring 필터 or API 호출로 보완