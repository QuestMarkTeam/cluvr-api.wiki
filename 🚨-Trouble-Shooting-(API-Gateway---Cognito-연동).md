## 🚨 Trouble Shooting (API Gateway + Cognito 연동)

### ❗ Issue #1: JWT에서 `custom:userId` 클레임이 사라짐

- **현상**:  
  Cognito 토큰에서 `custom:userId` 클레임이 누락됨  
  (특히 **us-west-2 (오레곤 리전)**에서 `token customization` 기능 미지원)

- **원인**:  
  Cognito의 토큰 커스터마이징 기능은 일부 리전에서 제한됨

- **해결**:  
  - `custom:userId` 대신 `sub` (UUID 형태 고유 식별자) 사용
  - 백엔드 서버에서 `sub` → `userId` 매핑 API 호출로 대체

- **예시 코드**:

```java
String sub = jwt.getSubject(); // JWT에서 sub 추출
Long userId = apiServerClient.getUserIdBySub(sub); // 내부 API 통해 매핑
```

---

### ❗ Issue #2: API Gateway는 JWT 검증 통과했는데 Spring에서 401 발생

- **현상**:  
  Gateway는 통과했지만, Spring Security가 인증 정보를 읽지 못해 401 Unauthorized 발생

- **원인**:  
  Gateway에서 JWT 검증은 했지만, **Spring 쪽에서 토큰 클레임 매핑 설정 누락**되었을 가능성

- **해결**:
  - `spring-security-oauth2-resource-server` 설정 확인
  - `SecurityContext`가 비어 있는지 디버깅
  - EC2 Spring 서버에서 `@AuthenticationPrincipal Jwt jwt`로 값 수신되는지 체크

---

### ❗ Issue #3:  JWT 토큰 없이 접근하면 Gateway에서 차단되지 않고 Spring까지 도달함

- **현상**:  
  클라이언트가 토큰 없이 호출했는데도 Gateway에서 거르지 못하고 EC2 서버까지 요청 도달

- **원인**:
  - API Gateway의 **JWT Authorizer 설정 누락**
  - 특정 경로에만 적용되어 있거나, 인증 대상 라우팅 설정이 빠짐

- **해결**:
  - API Gateway Method Request/Auth 설정 확인
  - 특정 스테이지/경로에서도 JWT Authorizer가 잘 적용되어 있는지 점검
---
