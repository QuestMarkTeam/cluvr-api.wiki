# 1. 공통 아키텍처/패턴

| 항목               | 내용                                                                                                      |
| ---------------- | ------------------------------------------------------------------------------------------------------- |
| ✅ 공통 응답 객체       | - 단일 응답 DTO, 페이징 응답 DTO 등 공통 사용<br>- 예: `CommonResponse<T>`, `PagingResponse<T>`                        |
| ✅ 공통 시간 정보       | - `createdAt`, `updatedAt` 등은 `BaseTimeEntity` 상속으로 관리                                                  |
| ✅ 공통 예외 처리       | - `GlobalExceptionHandler`, `ErrorCode` Enum, `CustomException` 패턴 적용                                   |
| ✅ 공통 Redis 설정    | - `RedisTemplate` → 각 도메인 서비스 내부에서 `RedisService` 통해 호출<br>- 예: `RedisBoardService`, `RedisClubService` |
| ✅ 공통 QueryDSL 설정 | - `QueryDslConfig` 설정으로 기본 설정 적용<br>- 모든 Repository는 `CustomRepository + Impl` 형태 구성                    |
| ✅ BaseRepository | - 기본 CRUD 외 공통 유틸 메서드 정의                                                                                |
| ✅ Gradle 설정      | - `.env` 환경파일 기반 구성 사용                                                                                  |

```yaml
spring:
  config:
    import: optional:file:.env[.properties]
```

---

# 2. 계층별 네이밍 규칙

| 계층           | 네이밍                                                                  |
| ------------ | -------------------------------------------------------------------- |
| Entity       | `Club`, `User`, `Til`, ...                                           |
| DTO          | `ClubRequest`, `ClubResponse`, `TilReviewDto`                        |
| Service      | `ClubService`, `TilReviewService`                                    |
| Controller   | `ClubController`, `AuthController`                                   |
| Repository   | `ClubRepository`, `CustomClubRepository`, `CustomClubRepositoryImpl` |
| Validator    | `ClubJoinValidator`                                                  |
| RedisService | `RedisClubService`, `RedisBoardService`                              |
| Exception    | `ErrorCode`, `CustomException`, `GlobalExceptionHandler`             |

---

# 3. 주석 컨벤션

## 메서드 주석 템플릿

```java
/**
 * 설명: 클럽을 생성하고 초기 세팅을 수행합니다.
 *
 * <p>관리자 권한 체크 및 보유 젬 차감이 선행되며,
 * Club 엔티티와 관련 연관 관계를 모두 설정합니다.
 *
 * @param request 클럽 생성 요청 정보
 * @param user 현재 로그인한 사용자
 * @return 생성된 클럽 정보
 * @throws InsufficientGemException 젬이 부족한 경우 발생
 * @author 헿헿
 */
```

* ✔ 메서드 목적 간단히 작성
* ✔ 복잡한 로직은 `<p>` 태그로 설명 분리
* ✔ `@param`, `@return`, `@throws` 명시적으로 작성
* ✔ 작성자 이름도 명시

---

#  4. 예외 처리 구조

```java
// ErrorCode.java
public enum ErrorCode {
    INVALID_TOKEN("A-001", "유효하지 않은 토큰입니다."),
    INSUFFICIENT_GEM("C-101", "보유한 젬이 부족합니다."),
    ...
}
```

```java
// CustomException.java
public class CustomException extends RuntimeException {
    private final ErrorCode errorCode;
    ...
}
```

```java
// GlobalExceptionHandler.java
@ExceptionHandler(CustomException.class)
public ResponseEntity<ErrorResponse> handleCustomException(CustomException e) {
    return ResponseEntity
        .status(HttpStatus.BAD_REQUEST)
        .body(new ErrorResponse(e.getErrorCode()));
}
```

---

# 5. 기타 설정 컨벤션

| 항목         | 규칙                                                     |
| ---------- | ------------------------------------------------------ |
| `.env` 파일  | 민감 정보 및 환경변수 관리 (`spring.config.import`)               |
| Profile 관리 | `application-{profile}.yml` 로 환경별 분리                   |
| Logging    | `logback-spring.xml` 또는 `log4j2` 사용, 요청/응답 로깅 필터 구현 권장 |

---
