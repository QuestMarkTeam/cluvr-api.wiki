# 1. 프로젝트 소개 (Project Overview) 

## 1) 프로젝트 개요

- Cluvr는 온라인 스터디와 커뮤니티 중심의 클럽 기반 플랫폼입니다.
- 사용자는 관심 있는 클럽(스터디, 소모임 등)에 가입해, 실시간 채팅, 커뮤니티 게시판, 알림 기능 등을 통해 활발하게 소통할 수 있습니다.
- 클럽마다 비공개 설정, 가입 양식, 초대코드 등 맞춤형 설정이 가능하며, 커뮤니티 게시판(질문/자유)에는 채택 기능과 내공 시스템(클로버)을 도입해 지식 기반 소통과 활발한 커뮤니티 참여를 유도합니다.
- 또한, 포인트(젬) 기반의 결제 시스템을 적용하여, 클럽 생성 시 포인트 차감, 유료 기능 확장 등 지속 가능한 운영 모델도 함께 고려했습니다.

## 2) 기획 의도 및 해결 과제

- 기존 오프라인 중심의 스터디/소모임 문화를 → 온라인 클럽 플랫폼으로 구조화하고 확장

- 단순한 가입형 커뮤니티가 아닌, → **참여 기반의 가치 보상 시스템(클로버/채택)**을 통해 → 사용자의 지식 기여와 활동 유도

- 사용자의 활동 목적에 맞는 맞춤형 클럽 경험 제공 (예: 비공개 클럽, 가입 양식 설정, 초대코드 기반 접근 제어 등)


# 2. 전체 구조 및 탐색 가이드

## 1) 서비스 플로우 (유저 플로우)

![시스템 플로우](https://github.com/user-attachments/assets/049c24c1-16a0-40b3-9b23-e756ed906bee)

## 2) 클래스 다이어그램

<details> <summary> Auth </summary>

![Auth _ Mermaid Chart-2025-07-06-095959](https://github.com/user-attachments/assets/dee83679-1dd0-4625-9967-1ca9a9ee343f)

| 클래스                              | 설명                        |
| -------------------------------- | ------------------------- |
| `AuthController`                 | 인증 관련 API                 |
| `AuthService`                    | 인증 서비스 인터페이스              |
| `AuthServiceImpl`                | 인증 비즈니스 로직 구현체            |
| `AuthUser`                       | 로그인된 유저 정보 보관             |
| `AuthenticationArgumentResolver` | 컨트롤러 파라미터에서 `AuthUser` 추출 |
| `AuthenticationException`        | 인증 실패 예외 처리               |
| `JwtUtil`                 | JWT 토큰 파싱 및 유효 시간 계산        |
| `JwtAuthenticationFilter` | HTTP 요청에서 JWT 검증, 인증 처리     |
| `JwtDecoderConfig`        | Spring Security용 JWT 디코더 설정 |
| `SecurityConfig`          | 필터 체인 구성 및 시큐리티 설정          |

</details>

<details> <summary> User </summary>

![유저](https://github.com/user-attachments/assets/643807ec-3136-4fec-96ef-e376a8ba7093)

| 클래스                                  | 설명                   |
| ------------------------------------ | -------------------- |
| `User`                               | 시스템의 핵심 사용자 도메인      |
| `UserRepository`                     | JPA 기반 저장소 인터페이스     |
| `UserService`, `UserServiceImpl`     | 유저 조회, 업데이트 등 서비스 계층 |
| `UserRole`, `Gender`, `CategoryType` | 사용자 속성에 사용되는 Enum    |

</details>

<details> <summary> Community </summary>

![게시판](https://github.com/user-attachments/assets/a0b76162-e028-4cd4-84d6-abbfe4740ebb)

| 분류    | 클래스                                                            | 설명              |
| ----- | -------------------------------------------------------------- | --------------- |
| 엔티티   | `Board`                                                        | 게시판 도메인         |
| 서비스   | `BoardService`, `BoardServiceImpl`                             | 게시글 처리 로직       |
| 저장소   | `BoardRepository`, `BoardRepositoryCustom`, `Impl`             | 게시글 조회, 수정      |
| Redis | `BoardViewCountRedisService`, `BoardReactionCountRedisService` | 뷰/좋아요 수 관리      |
| 추천    | `RecommendBoardRedisService`                                   | 추천 게시글 관리       |
| Enum  | `BoardType`, `CategoryType`                                    | 게시판 유형, 카테고리 구분 |

</details>

<details> <summary> Community Reply </summary>

![댓글](https://github.com/user-attachments/assets/c16151c3-9750-402f-93f4-22b91652a514)


| 영역    | 클래스                                                      | 설명             |
| ----- | -------------------------------------------------------- | -------------- |
| 댓글    | `Reply`, `ReplyChild`                                    | 댓글, 대댓글        |
| 유틸    | `MentionInfo`                                            | 멘션된 유저 정보      |
| 좋아요   | `Reaction`, `ReactionType`                               | 좋아요/싫어요        |
| 서비스   | `ReplyService*`, `ReactionService*`                      | 댓글 처리 서비스      |
| Redis | `ReplyReactionRedisService`, `ReactionCountRedisService` | 좋아요 수 Redis 처리 |

</details>

<details> <summary> Club </summary>

![클럽](https://github.com/user-attachments/assets/aa8b32b2-6353-45a1-a4e6-17c65df42407)

| 구분     | 클래스                                                          | 설명                 |
| ------ | ------------------------------------------------------------ | ------------------ |
| 핵심 도메인 | `Club`, `ClubMember`                                         | 클럽과 멤버             |
| Enum   | `ClubType`, `JoinType`, `ClubMemberRole`, `ClubMemberStatus` | 클럽 속성 분류           |
| 서비스    | `ClubService`, `ClubMemberService` (+Impl)                   | 클럽 생성, 초대, 멤버관리 등  |
| 유틸     | `ClubJoinValidator`, `ClubValidator`, `ClubRedisService`     | 유효성 검증, 초대코드 Redis |

</details>

<details> <summary> Club Request & Application Form </summary>

![클럽 신청 및 양식](https://github.com/user-attachments/assets/0ae8818f-7e65-4ab1-8c0e-f27a49230eb5)

| 분류   | 클래스                                                    | 설명                    |
| ---- | ------------------------------------------------------ | --------------------- |
| 도메인  | `JoinRequest`, `JoinRequestAnswer`                     | 가입 요청 및 제출 답변         |
| 양식   | `ProblemForm`, `SubmissionForm`                        | 문제 출제/답안 템플릿 관리       |
| Enum | `JoinType`, `JoinStatus`, `FormFieldType`              | 가입 유형/상태/답변 필드 구분     |
| 서비스  | `JoinService`, `JoinServiceImpl`                       | 가입 신청 처리 비즈니스 로직      |
| 저장소  | `JoinRequestRepository`, `JoinRequestAnswerRepository` | JPA 기반 저장소            |
| 쿼리   | `JoinRequestRepositoryQuery`                           | QueryDSL 기반 커스텀 조회    |
| 유틸   | `JoinRedisService`, `ClubJoinValidator`                | Redis 분산 락 처리 / 가입 검증 |

</details>

<details> <summary> TIL </summary>

![TIL](https://github.com/user-attachments/assets/3ee60a50-768d-4f9b-8dfc-4b92f1ef17d5)

| 영역  | 클래스                                                    | 설명               |
| --- | ------------------------------------------------------ | ---------------- |
| TIL | `Til`, `TilRepository`, `TilService`                   | 사용자 작성 TIL 관리    |
| 리뷰  | `TilReview`, `TilReviewRepository`, `TilReviewService` | AI 리뷰 결과 저장 및 조회 |
| 관계  | `TilReview → Til`                                      | 각 리뷰는 특정 TIL에 속함 |


</details>

<details> <summary> Notice </summary>

![Notice](https://github.com/user-attachments/assets/41c0c8ba-2c2e-418a-bf5d-b11704bc3632)

| 클래스                      | 설명                |
| ------------------------ | ----------------- |
| `Notice`                 | 공지사항 엔티티          |
| `NoticeRepository`       | 공지사항 조회/삭제        |
| `NoticeService` / `Impl` | 생성/수정/삭제/조회 서비스   |
| `Club`, `User`           | 공지는 클럽 소속, 작성자 존재 |

</details>

<details> <summary> Gem / Clover </summary>

![포인트 및 내공](https://github.com/user-attachments/assets/a6347fb0-9d96-4e50-863c-986bf8c8b17f)

| 도메인    | 클래스                                                        | 설명                 |
| ------ | ---------------------------------------------------------- | ------------------ |
| Clover | `Clover`, `CloverLog`, `CloverServiceImpl`                 | 클로버 적립/소비, 히스토리 로그 |
| Gem    | `GemLog`, `GemServiceImpl`, `GemRedisService`              | 젬 충전/소비/이벤트 지급     |
| Enum   | `GemActionType`, `CloverActionType`, `GemUserActivityType` | 포인트 유형             |
| 이벤트    | `GemEvent`, `CloverEvent`                                  | 사용자 활동 기반 이벤트 트리거  |
| 핸들러    | `GemMethodHandler` + 구현체들                                  | 행동 타입별 젬 처리 로직 분리  |

</details>

<details> <summary> Global Utils </summary>

![전역 유틸 구성](https://github.com/user-attachments/assets/500d32ea-4166-4566-89cc-bcfa7ec2b40e)


| 영역        | 클래스                                                                                 | 설명                    |
| --------- | ----------------------------------------------------------------------------------- | --------------------- |
| 인증/보안  | `JwtUtil`, `JwtAuthenticationFilter`, `OAuth2LoginSuccessHandler`, `SecurityConfig` | 인증 필터 및 시큐리티 체인       |
| 인증 해석기 | `AuthenticationArgumentResolver`                                                    | Controller에서 유저 자동 주입 |
| 예외 처리  | `GlobalExceptionHandler`, `BusinessException`, `ResponseCode`, `ErrorResponse`      | 전역 예외 처리 구조           |
| 공통 응답  | `ApiResponse`, `PageResponse`                                                       | 일관된 API 응답 포맷 제공      |
</details>

## 3) API 명세서

－ 추후 포스트맨이나 Swagger 링크 첨부

## 4) 도메인 모델 및 ERD

－ ERD 링크: (추후 정리해서 넣겠습니다.)

![ERE Diagram](https://github.com/user-attachments/assets/bca4eb45-c047-4ac1-b79c-90a0d12c0206)

## 5) 기술 스택 (API 서버 기준)

### (1) Backend

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=java&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white)
![Spring JPA](https://img.shields.io/badge/Spring_JPA-6DB33F?style=flat-square&logo=spring&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![OAuth](https://img.shields.io/badge/OAuth-000000?style=flat-square&logo=auth0&logoColor=white)
![QueryDSL](https://img.shields.io/badge/QueryDSL-007ACC?style=flat-square)

### (2) Infrastructure

![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?style=flat-square&logo=amazon-aws&logoColor=white)
![AWS S3](https://img.shields.io/badge/AWS_S3-569A31?style=flat-square&logo=amazon-s3&logoColor=white)
![AWS RDS](https://img.shields.io/badge/AWS_RDS-527FFF?style=flat-square&logo=amazon-rds&logoColor=white)
![AWS ElastiCache](https://img.shields.io/badge/AWS_ElastiCache-FF4F8B?style=flat-square&logo=amazon-aws&logoColor=white)
![AWS Load Balancer](https://img.shields.io/badge/AWS_Load_Balancer-FF9900?style=flat-square&logo=amazon-aws&logoColor=white)
![AWS Route 53](https://img.shields.io/badge/AWS_Route_53-8C4FFF?style=flat-square&logo=amazon-route-53&logoColor=white)
![AWS CodeDeploy](https://img.shields.io/badge/AWS_CodeDeploy-FF9900?style=flat-square&logo=amazon-aws&logoColor=white)
![AWS IAM](https://img.shields.io/badge/AWS_IAM-FF9900?style=flat-square&logo=amazon-aws&logoColor=white)
![AWS Certificate Manager](https://img.shields.io/badge/AWS_Certificate_Manager-FF9900?style=flat-square&logo=amazon-aws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white)

### (3) Monitoring & Testing

![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![JMeter](https://img.shields.io/badge/JMeter-D9411E?style=flat-square&logo=apache-jmeter&logoColor=white)
<!-- ![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black) -->

### ‍(4) Collaboration Tools

![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Slack](https://img.shields.io/badge/Slack-4A154B?style=flat-square&logo=slack&logoColor=white)
![Notion](https://img.shields.io/badge/Notion-000000?style=flat-square&logo=notion&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white)
![Draw.io](https://img.shields.io/badge/Draw.io-FF6F00?style=flat-square&logo=diagrams.net&logoColor=white)
![ERD Cloud](https://img.shields.io/badge/ERD_Cloud-0078D4?style=flat-square)
![Google Slides](https://img.shields.io/badge/Discord-5865F2?style=flat-square&logo=discord&logoColor=white)

### (5) Build Tools & IDE

![IntelliJ IDEA](https://img.shields.io/badge/IntelliJ_IDEA-000000?style=flat-square&logo=intellij-idea&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=flat-square&logo=gradle&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white)

## 6) 협업 가이드

### (1) Code Convention

- [Cluvr Code Convention Guide](Cluvr-코드-컨벤션-가이드)

### (2) Git Convention

- [Cluvr Git Convention, PR Strategy Guide](Cluvr-Git-컨벤션-및-PR-전략-가이드)

# 3. 도메인 개요 및 주요 기능 정리

- [User 도메인](유저(User)-도메인-개요-및-주요-기능-정리)
- [Auth 도메인-인증인가](인증-인가(Auth)-도메인-개요-및-주요-기능-정리)
- [Board 도메인](Business-Rule-‐-게시글(board)편)
- [Club 도메인](클럽(Club)-도메인-개요-및-주요-기능-정리)
- [Join Request](클럽-가입(Join-Request)-도메인-개요-및-주요-기능-정리)
- [Application Form 도메인](문제-양식-및-가입-양식(ApplicationForm)-도메인-개요-및-주요-기능-정리)
- [Notice 도메인](클럽-공지사항(Notice)-도메인-개요-및-주요-기능-정리)
- [TIL 도메인](클럽-TIL(Today‐I‐Learn)-도메인-개요-및-주요-기능-정리)

# 4. 비즈니스 규칙 (Business Rule)


# 5. 기술적 의사 결정 및 성능 개선 사례


## 기술적 의사결정
- [OpenAI API 연동 기술적 의사결정](OpenAI-API-연동-기술적-의사결정(ChatGPT연동))
- [클럽 초대코드 기술적 선택](클럽-비공개-가입을-위한-초대코드-시스템)
- [Cognito 기반 OAuth2 도입](Cognito-기반-OAuth2-도입)
## 성능개선 사례
- [OpenAI 배치 성능 개선](OpenAI-API-기반-TIL-자동-피드백-시스템–배치-성능-개선)

# 6. 트러블 슈팅 

- [동시성제어 트러블슈팅](Redisson-Lock을-이용한-클럽-즉시-가입-동시성-문제-해결)