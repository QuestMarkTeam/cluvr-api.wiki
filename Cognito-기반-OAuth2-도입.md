# AWS Cognito × Google OAuth2 소셜 로그인 (Spring Boot)

## 1. 개요
- **목표**: AWS Cognito User Pool을 OAuth2 서버로 활용해, Google 소셜 로그인을 통합  
- **장점**  
  - 인증/인가 로직 중앙화  
  - Google 외 페더레이션(IdP) 추가 용이  
  - Cognito가 발급하는 JWT 활용으로 자체 토큰 관리 부담 감소  

---

## 2. 전체 흐름
1. 클라이언트 → Cognito Hosted UI (Google 로그인)  
2. 인증 완료 후 Cognito → 백엔드 `code` 전달  
3. 백엔드 → Cognito `/oauth2/token` 교환 → `id_token`, `access_token`, `refresh_token` 수신  
4. `id_token` 디코딩 → 사용자 정보 추출 후 DB 저장 또는 조회  
5. 클라이언트에 Cognito가 발급한 JWT(id_token) 전달  

---

## 3. 사전 준비
- AWS 계정: Cognito User Pool  
- Google API Console: OAuth 클라이언트 ID/Secret  
- Spring Boot 3.x, Java 17+

---

## 4. AWS Cognito 설정 요약
1. **User Pool** 생성  
2. **App client** 등록  
   - Grant: Authorization code  
   - Callback URI: `https://your-domain.com/oauth2/idpresponse`  
   - Scopes: `openid`, `email`, `profile`  
3. **도메인** 설정 (Hosted UI 사용)  
4. **Identity Provider** → Google 연동  
   - Google Client ID/Secret 입력  
   - Attribute mapping: `sub`, `email`, `name`  

---

## 5. Google API Console 설정
- OAuth 동의화면 구성  
- Web application용 클라이언트 ID 생성  
- Redirect URI: Cognito Hosted UI callback 주소  
- 생성된 ID/Secret → Cognito 설정에 입력  

---

## 6. Spring Boot 설정 요약

### 6.1. 의존성 (pom.xml)
```xml
<dependency>spring-boot-starter-oauth2-client</dependency>
<dependency>spring-security-oauth2-jose</dependency>
```

### 6.2. 주요 설정 (application.yml)
```yaml
app.cognito:
  domain: your-domain.auth.ap-northeast-2.amazoncognito.com
  userPoolId: ap-northeast-2_xxxxxx
  clientId: ${COGNITO_CLIENT_ID}
  clientSecret: ${COGNITO_CLIENT_SECRET}
  redirectUri: https://your-backend.com/api/auth/social-login

spring.security.oauth2:
  client:
    registration:
      cognito:
        client-id: ${app.cognito.clientId}
        client-secret: ${app.cognito.clientSecret}
        authorization-grant-type: authorization_code
        redirect-uri: ${app.cognito.redirectUri}
        scope: [openid, email, profile]
    provider:
      cognito:
        issuer-uri: https://${app.cognito.domain}/${app.cognito.userPoolId}
        user-name-attribute: sub
```

---

## 7. 주요 컴포넌트 & 역할
- **AppProperties**  
  - `app.cognito` 프로퍼티 바인딩  
- **SecurityConfig**  
  - OAuth2Login 설정  
- **AuthController** (`/api/auth/social-login`)  
  - `code` 받아서 서비스 호출  
- **AuthService**  
  1. Cognito `/oauth2/token` 호출 → `id_token` 수신  
  2. `id_token` 디코딩 → `sub`, `email`, `name` 추출  
  3. 사용자 조회/저장  
  4. 클라이언트에 Cognito JWT(id_token) 반환  

---

## 8. 테스트
1. Hosted UI 로그인  
   ```
   https://{domain}/login?client_id={앱클라이언트ID}&response_type=code&scope=openid email profile&redirect_uri={redirectUri}
   ```
2. 반환된 `code`로  
   ```
   POST /api/auth/social-login
   Body: { "code": "받은_code" }
   ```
3. id_token (Cognito JWT) 및 access/refresh token 확인  