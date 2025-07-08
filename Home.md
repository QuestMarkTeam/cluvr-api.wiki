# 1. 프로젝트 소개 (Project Overview) 

## 1) 프로젝트 개요

- Cluvr는 온라인 스터디와 커뮤니티 중심의 클럽 기반 플랫폼입니다.
- 사용자는 관심 있는 클럽(스터디, 소모임 등)에 가입해, 실시간 채팅, 커뮤니티 게시판, 알림 기능 등을 통해 활발하게 소통할 수 있습니다.
- 클럽마다 비공개 설정, 가입 양식, 초대코드 등 맞춤형 설정이 가능하며, 커뮤니티 게시판(질문/자유)에는 채택 기능과 내공 시스템(클로버)을 도입해 지식 기반 소통과 활발한 커뮤니티 참여를 유도합니다.
- 또한, 포인트(젬) 기반의 결제 시스템을 적용하여, 클럽 생성 시 포인트 차감, 유료 기능 확장 등 지속 가능한 운영 모델도 함께 고려했습니다.

## 2) 기획 의도 및 해결 과제

- 기존 오프라인 중심의 스터디/소모임 문화를 온라인 클럽 플랫폼으로 구조화하고 확장했습니다.

- 단순한 가입형 커뮤니티가 아닌, 참여 기반의 가치 보상 시스템(클로버/채택)을 통해 사용자의 지식 기여와 활동 유도합니다.

- 사용자의 활동 목적에 맞는 맞춤형 클럽 경험 제공합니다. (예: 비공개 클럽, 가입 양식 설정, 초대코드 기반 접근 제어 등)


# 2. 전체 구조 및 탐색 가이드

## 1) 서비스 플로우 (유저 플로우)

<details> <summary> <b>서비스 플로우 다이어그램</b></summary>

![시스템 플로우](https://github.com/user-attachments/assets/049c24c1-16a0-40b3-9b23-e756ed906bee)

</details>

## 2) 클래스 다이어그램

<details> <summary> <b>Auth</b> </summary>

![Auth _ Mermaid Chart-2025-07-06-095959](https://github.com/user-attachments/assets/dee83679-1dd0-4625-9967-1ca9a9ee343f)

| 영역         | 클래스                              | 설명                                 |
|------------|-------------------------------------|------------------------------------|
| 컨트롤러      | `AuthController`                   | 인증 관련 API 처리                       |
| 서비스        | `AuthService`, `AuthServiceImpl`   | 인증 서비스 인터페이스 및 구현               |
| 유저 주입     | `AuthUser`, `AuthenticationArgumentResolver` | 로그인 유저 정보를 컨트롤러에 주입함         |
| 예외 처리     | `AuthenticationException`          | 인증 실패 시 발생 예외                     |
| JWT 유틸     | `JwtUtil`                           | JWT 토큰 발급 및 유효성 검증                |
| 인증 필터     | `JwtAuthenticationFilter`          | 요청에서 JWT 검증 및 인증 처리               |
| 시큐리티 설정 | `JwtDecoderConfig`, `SecurityConfig` | Spring Security 필터 체인 및 설정 구성       |

</details>

<details> <summary> <b>User</b> </summary>

![유저](https://github.com/user-attachments/assets/643807ec-3136-4fec-96ef-e376a8ba7093)

| 영역     | 클래스                                      | 설명                    |
|--------|---------------------------------------------|-----------------------|
| 도메인    | `User`                                     | 시스템의 핵심 사용자 도메인       |
| 저장소    | `UserRepository`                           | JPA 기반 저장소 인터페이스       |
| 서비스    | `UserService`, `UserServiceImpl`           | 유저 조회 및 업데이트 로직 처리     |
| 속성 Enum | `UserRole`, `Gender`, `CategoryType`       | 사용자 속성에 사용되는 Enum 값들  |

</details>

<details> <summary> <b>Community</b> </summary>

![게시판](https://github.com/user-attachments/assets/a0b76162-e028-4cd4-84d6-abbfe4740ebb)

| 영역     | 클래스                                                          | 설명                |
|--------|---------------------------------------------------------------|-------------------|
| 도메인   | `Board`                                                       | 게시판 도메인           |
| 서비스   | `BoardService`, `BoardServiceImpl`                           | 게시글 등록 및 조회/수정 처리   |
| 저장소   | `BoardRepository`, `BoardRepositoryCustom`, `Impl`           | 게시글 커스텀 조회 등        |
| Redis | `BoardViewCountRedisService`, `BoardReactionCountRedisService` | 조회수, 반응수 Redis 처리   |
| 추천     | `RecommendBoardRedisService`                                 | 추천 게시글 캐싱 처리       |
| Enum  | `BoardType`, `CategoryType`                                    | 게시판 유형, 카테고리 구분     |

</details>

<details> <summary> <b>Community Reply</b> </summary>

![댓글](https://github.com/user-attachments/assets/c16151c3-9750-402f-93f4-22b91652a514)

| 영역     | 클래스                                                        | 설명                      |
|--------|-------------------------------------------------------------|-------------------------|
| 도메인   | `Reply`, `ReplyChild`                                      | 댓글 및 대댓글 구조             |
| 유틸     | `MentionInfo`                                              | 멘션된 유저 정보 파싱 및 표시       |
| 반응     | `Reaction`, `ReactionType`                                 | 댓글에 대한 좋아요/싫어요 처리      |
| 서비스   | `ReplyService*`, `ReactionService*`                        | 댓글 작성, 수정, 반응 처리 서비스     |
| Redis | `ReplyReactionRedisService`, `ReactionCountRedisService`   | 댓글 반응 수 Redis 캐싱         |

</details>

<details> <summary> <b>Club </b></summary>

![클럽](https://github.com/user-attachments/assets/aa8b32b2-6353-45a1-a4e6-17c65df42407)

| 영역     | 클래스                                                            | 설명                          |
|--------|------------------------------------------------------------------|-----------------------------|
| 도메인   | `Club`, `ClubMember`                                             | 클럽 정보와 소속 멤버 구조 관리        |
| Enum  | `ClubType`, `JoinType`, `ClubMemberRole`, `ClubMemberStatus`     | 클럽 속성 및 멤버 역할/상태 구분     |
| 서비스   | `ClubService`, `ClubMemberService` (+Impl)                     | 클럽 생성, 초대, 멤버 관리           |
| 유틸     | `ClubJoinValidator`, `ClubValidator`, `ClubRedisService`       | 유효성 검증 및 초대코드 Redis 처리    |

</details>

<details> <summary> <b>Club Request & Application Form</b> </summary>

![클럽 신청 및 양식](https://github.com/user-attachments/assets/0ae8818f-7e65-4ab1-8c0e-f27a49230eb5)

| 영역     | 클래스                                                    | 설명                        |
|--------|-----------------------------------------------------------|---------------------------|
| 도메인   | `JoinRequest`, `JoinRequestAnswer`                       | 클럽 가입 요청 및 양식 응답 저장           |
| 양식     | `ProblemForm`, `SubmissionForm`                          | 문제 출제 및 제출 템플릿 관리             |
| Enum  | `JoinType`, `JoinStatus`, `FormFieldType`                | 가입 유형, 상태, 양식 필드 타입 구분      |
| 서비스   | `JoinService`, `JoinServiceImpl`                         | 가입 요청 처리 비즈니스 로직            |
| 저장소   | `JoinRequestRepository`, `JoinRequestAnswerRepository`   | 가입 요청 및 답변 저장소               |
| 쿼리     | `JoinRequestRepositoryQuery`                             | QueryDSL 기반 고급 조회              |
| 유틸     | `JoinRedisService`, `ClubJoinValidator`                  | Redis 락 처리, 중복 가입 방지 유효성 검증 |

</details>

<details> <summary> <b>TIL</b> </summary>

![TIL](https://github.com/user-attachments/assets/3ee60a50-768d-4f9b-8dfc-4b92f1ef17d5)

| 영역   | 클래스                                                    | 설명                         |
|------|-----------------------------------------------------------|----------------------------|
| TIL  | `Til`, `TilRepository`, `TilService`                      | 사용자가 작성한 TIL 관리             |
| 리뷰    | `TilReview`, `TilReviewRepository`, `TilReviewService`   | AI 기반 리뷰 결과 저장 및 조회       |
| 관계   | `TilReview → Til`                                        | 각 리뷰는 특정 TIL에 종속됨           |

</details>

<details> <summary> <b>Notice</b> </summary>

![Notice](https://github.com/user-attachments/assets/41c0c8ba-2c2e-418a-bf5d-b11704bc3632)

| 영역     | 클래스                                  | 설명                     |
|--------|-----------------------------------------|------------------------|
| 도메인   | `Notice`                                | 클럽 내 공지사항 도메인 구조         |
| 저장소   | `NoticeRepository`                      | 공지사항 저장, 조회 및 삭제 처리      |
| 서비스   | `NoticeService`, `NoticeServiceImpl`     | 공지사항 생성/수정/삭제/조회 처리     |
| 관계     | `Club`, `User`                          | 공지는 특정 클럽 및 작성자와 연결됨     |


</details>

<details> <summary> <b>Gem / Clover</b> </summary>

![포인트 및 내공](https://github.com/user-attachments/assets/a6347fb0-9d96-4e50-863c-986bf8c8b17f)

| 영역     | 클래스                                                  | 설명                         |
|--------|---------------------------------------------------------|----------------------------|
| Clover | `Clover`, `CloverLog`, `CloverServiceImpl`             | 활동 내공 적립/소비 및 로그 관리       |
| Gem    | `GemLog`, `GemServiceImpl`, `GemRedisService`          | 포인트 충전/소비/이벤트 적립 처리       |
| Enum   | `GemActionType`, `CloverActionType`, `GemUserActivityType` | 활동 및 이벤트 유형 구분             |
| 이벤트   | `GemEvent`, `CloverEvent`                              | 사용자 활동 트리거에 의한 포인트 처리    |
| 핸들러   | `GemMethodHandler` 및 구현체들                           | 액션 타입별 젬 처리 로직 분리         |


</details>

<details> <summary> <b>Global Utils</b> </summary>

![전역 유틸 구성](https://github.com/user-attachments/assets/500d32ea-4166-4566-89cc-bcfa7ec2b40e)


| 영역       | 클래스                                                                                 | 설명                            |
|----------|----------------------------------------------------------------------------------------|-------------------------------|
| 인증/보안   | `JwtUtil`, `JwtAuthenticationFilter`, `OAuth2LoginSuccessHandler`, `SecurityConfig` | 인증 토큰 처리 및 Spring Security 설정 |
| 인증 해석기 | `AuthenticationArgumentResolver`                                                    | 컨트롤러에서 로그인 유저 자동 주입         |
| 예외 처리   | `GlobalExceptionHandler`, `BusinessException`, `ResponseCode`, `ErrorResponse`      | 전역 예외 코드 및 응답 구조 처리         |
| 공통 응답   | `ApiResponse`, `PageResponse`                                                       | 일관된 API 응답 포맷 제공              |

</details>

## 3) API 명세서

－ https://documenter.getpostman.com/view/45603497/2sB2x8DqVq

## 4) 도메인 모델 및 ERD

<details> <summary> <b>ERD Diagram</b> </summary>

- ERD 링크: [(cluvr.dbdiagram.io)](https://dbdiagram.io/d/cluvr-686734f9f413ba350838f022)

![Cluvr ERE Diagram](https://github.com/user-attachments/assets/842efb05-5524-4eb8-9bb6-aac0636c7457)

</details>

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

- [Cluvr Code Convention Guide](https://github.com/QuestMarkTeam/cluvr-api/wiki/%5B%EC%BB%A8%EB%B2%A4%EC%85%98%5D-Cluvr-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98-%EA%B0%80%EC%9D%B4%EB%93%9C)

### (2) Git Convention

(2) Git Convention
[Cluvr Git Convention, PR Strategy Guide](https://github.com/QuestMarkTeam/cluvr-api/wiki/%5B%EC%BB%A8%EB%B2%A4%EC%85%98%5D-Cluvr-Git-%EC%BB%A8%EB%B2%A4%EC%85%98-%EB%B0%8F-PR-%EC%A0%84%EB%9E%B5-%EA%B0%80%EC%9D%B4%EB%93%9C)

## 3. 도메인 개요 및 주요 기능 정리
- [인증인가- Auth 도메인](https://github.com/QuestMarkTeam/cluvr-api/wiki/%5B%EA%B8%B0%EB%8A%A5%5D-%EC%9D%B8%EC%A6%9D-%EC%9D%B8%EA%B0%80(Auth)-%EB%8F%84%EB%A9%94%EC%9D%B8-%EA%B0%9C%EC%9A%94-%EB%B0%8F-%EC%A3%BC%EC%9A%94-%EA%B8%B0%EB%8A%A5-%EC%A0%95%EB%A6%AC)
- [유저- User 도메인](https://github.com/QuestMarkTeam/cluvr-api/wiki/%5B%EA%B8%B0%EB%8A%A5%5D-%EC%9C%A0%EC%A0%80(User)-%EB%8F%84%EB%A9%94%EC%9D%B8-%EA%B0%9C%EC%9A%94-%EB%B0%8F-%EC%A3%BC%EC%9A%94-%EA%B8%B0%EB%8A%A5-%EC%A0%95%EB%A6%AC)
- [재화- Gem 도메인](https://github.com/QuestMarkTeam/cluvr-api/wiki/%5B%EA%B8%B0%EB%8A%A5%5D-GEM-%EB%8F%84%EB%A9%94%EC%9D%B8-%EA%B0%9C%EC%9A%94-%EB%B0%8F-%EC%A3%BC%EC%9A%94-%EA%B8%B0%EB%8A%A5-%EC%A0%95%EB%A6%AC)
- [결제- Payment 도메인](https://github.com/QuestMarkTeam/cluvr-api/wiki/%5B%EA%B8%B0%EB%8A%A5%5D-%EA%B2%B0%EC%A0%9C(Payment)-%EB%8F%84%EB%A9%94%EC%9D%B8-%EA%B0%9C%EC%9A%94-%EB%B0%8F-%EC%A3%BC%EC%9A%94-%EA%B8%B0%EB%8A%A5-%EC%A0%95%EB%A6%AC)
- [내공- Clover 도메인](https://github.com/QuestMarkTeam/cluvr-api/wiki/%5B%EA%B8%B0%EB%8A%A5%5D-CLOVER--%EA%B0%9C%EC%9A%94-%EB%B0%8F-%EC%A3%BC%EC%9A%94-%EA%B8%B0%EB%8A%A5-%EC%A0%95%EB%A6%AC)
- [클럽- Club 도메인](https://github.com/QuestMarkTeam/cluvr-api/wiki/%5B%EA%B8%B0%EB%8A%A5%5D-%ED%81%B4%EB%9F%BD(Club)-%EB%8F%84%EB%A9%94%EC%9D%B8-%EA%B0%9C%EC%9A%94-%EB%B0%8F-%EC%A3%BC%EC%9A%94-%EA%B8%B0%EB%8A%A5-%EC%A0%95%EB%A6%AC)
- [클럽- Application Form 도메인](https://github.com/QuestMarkTeam/cluvr-api/wiki/%5B%EA%B8%B0%EB%8A%A5%5D-%EB%AC%B8%EC%A0%9C-%EC%96%91%EC%8B%9D-%EB%B0%8F-%EA%B0%80%EC%9E%85-%EC%96%91%EC%8B%9D(ApplicationForm)-%EB%8F%84%EB%A9%94%EC%9D%B8-%EA%B0%9C%EC%9A%94-%EB%B0%8F-%EC%A3%BC%EC%9A%94-%EA%B8%B0%EB%8A%A5-%EC%A0%95%EB%A6%AC)
- [클럽- Join Request 도메인](https://github.com/QuestMarkTeam/cluvr-api/wiki/%5B%EA%B8%B0%EB%8A%A5%5D-%ED%81%B4%EB%9F%BD-%EA%B0%80%EC%9E%85(Join-Request)-%EB%8F%84%EB%A9%94%EC%9D%B8-%EA%B0%9C%EC%9A%94-%EB%B0%8F-%EC%A3%BC%EC%9A%94-%EA%B8%B0%EB%8A%A5-%EC%A0%95%EB%A6%AC)
- [클럽- Notice 도메인](https://github.com/QuestMarkTeam/cluvr-api/wiki/%5B%EA%B8%B0%EB%8A%A5%5D-%ED%81%B4%EB%9F%BD-%EA%B3%B5%EC%A7%80%EC%82%AC%ED%95%AD(Notice)-%EB%8F%84%EB%A9%94%EC%9D%B8-%EA%B0%9C%EC%9A%94-%EB%B0%8F-%EC%A3%BC%EC%9A%94-%EA%B8%B0%EB%8A%A5-%EC%A0%95%EB%A6%AC)
- [클럽- TIL 도메인](https://github.com/QuestMarkTeam/cluvr-api/wiki/%5B%EA%B8%B0%EB%8A%A5%5D-%ED%81%B4%EB%9F%BD-TIL(Today%E2%80%90I%E2%80%90Learn)-%EB%8F%84%EB%A9%94%EC%9D%B8-%EA%B0%9C%EC%9A%94-%EB%B0%8F-%EC%A3%BC%EC%9A%94-%EA%B8%B0%EB%8A%A5-%EC%A0%95%EB%A6%AC)
- [클럽- TIL Review 도메인](https://github.com/QuestMarkTeam/cluvr-api/wiki/%5B%EA%B8%B0%EB%8A%A5%5D-%ED%81%B4%EB%9F%BD-TIL-Review-%EB%8F%84%EB%A9%94%EC%9D%B8-%EA%B0%9C%EC%9A%94-%EB%B0%8F-%EC%A3%BC%EC%9A%94-%EA%B8%B0%EB%8A%A5-%EC%A0%95%EB%A6%AC)
- [커뮤니티- Board 도메인](https://github.com/QuestMarkTeam/cluvr-api/wiki/%5B%EA%B8%B0%EB%8A%A5%5D-%EA%B2%8C%EC%8B%9C%EA%B8%80(board)-%EB%8F%84%EB%A9%94%EC%9D%B8-%EA%B0%9C%EC%9A%94-%EB%B0%8F-%EC%A3%BC%EC%9A%94-%EA%B8%B0%EB%8A%A5-%EC%A0%95%EB%A6%AC)
- [커뮤니티- Reply 도메인](https://github.com/QuestMarkTeam/cluvr-api/wiki/%5B%EA%B8%B0%EB%8A%A5%5D-%EB%8C%93%EA%B8%80(reply-&-replyChildren)-%EB%8F%84%EB%A9%94%EC%9D%B8-%EA%B0%9C%EC%9A%94-%EB%B0%8F-%EC%A3%BC%EC%9A%94-%EA%B8%B0%EB%8A%A5-%EC%A0%95%EB%A6%AC)
- [커뮤니티- Reaction 도메인](https://github.com/QuestMarkTeam/cluvr-api/wiki/%5B%EA%B8%B0%EB%8A%A5%5D-%EB%A6%AC%EC%95%A1%EC%85%98(Reaction)-%EB%8F%84%EB%A9%94%EC%9D%B8-%EA%B0%9C%EC%9A%94-%EB%B0%8F-%EC%A3%BC%EC%9A%94-%EA%B8%B0%EB%8A%A5-%EC%A0%95%EB%A6%AC)

# 4. 비즈니스 규칙 (Business Rule)

- (추후 앱에 대한 비즈니스 규칙을 추가할 예정입니다.)

# 5. 기술적 의사 결정 및 성능 개선 사례

## 기술적 의사결정
- [CI/CD 구조 개선 정리](https://github.com/QuestMarkTeam/cluvr-api/wiki/%5B%EA%B8%B0%EC%88%A0%EC%A0%81-%EC%9D%98%EC%82%AC%EA%B2%B0%EC%A0%95%5D-CI-CD-%EA%B5%AC%EC%A1%B0-%EA%B0%9C%EC%84%A0-%EC%A0%95%EB%A6%AC)
- [Cognito 기반 OAuth2 도입](https://github.com/QuestMarkTeam/cluvr-api/wiki/%5B%EA%B8%B0%EC%88%A0%EC%A0%81-%EC%9D%98%EC%82%AC%EA%B2%B0%EC%A0%95%5D-Cognito-%EA%B8%B0%EB%B0%98-OAuth2-%EB%8F%84%EC%9E%85)
- [OpenAI API 연동 기술적 의사결정(ChatGPT연동)](https://github.com/QuestMarkTeam/cluvr-api/wiki/%5B%EA%B8%B0%EC%88%A0%EC%A0%81-%EC%9D%98%EC%82%AC%EA%B2%B0%EC%A0%95%5D-OpenAI-API-%EC%97%B0%EB%8F%99-%EA%B8%B0%EC%88%A0%EC%A0%81-%EC%9D%98%EC%82%AC%EA%B2%B0%EC%A0%95(ChatGPT%EC%97%B0%EB%8F%99))
- [시스템 아키텍처 전환 및 구조 개편](https://github.com/QuestMarkTeam/cluvr-api/wiki/%5B%EA%B8%B0%EC%88%A0%EC%A0%81-%EC%9D%98%EC%82%AC%EA%B2%B0%EC%A0%95%5D-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EC%A0%84%ED%99%98-%EB%B0%8F-%EA%B5%AC%EC%A1%B0-%EA%B0%9C%ED%8E%B8)
- [인증 아키텍처 (API Gateway & Cognito)](https://github.com/QuestMarkTeam/cluvr-api/wiki/%5B%EA%B8%B0%EC%88%A0%EC%A0%81-%EC%9D%98%EC%82%AC%EA%B2%B0%EC%A0%95%5D-%EC%9D%B8%EC%A6%9D-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-(API-Gateway-&-Cognito))
- [클럽 가입 로직 재설계 책임 주체 명확화와 도메인 분리](https://github.com/QuestMarkTeam/cluvr-api/wiki/%5B%EA%B8%B0%EC%88%A0%EC%A0%81-%EC%9D%98%EC%82%AC%EA%B2%B0%EC%A0%95%5D-%ED%81%B4%EB%9F%BD-%EA%B0%80%EC%9E%85-%EB%A1%9C%EC%A7%81-%EC%9E%AC%EC%84%A4%EA%B3%84-%EC%B1%85%EC%9E%84-%EC%A3%BC%EC%B2%B4-%EB%AA%85%ED%99%95%ED%99%94%EC%99%80-%EB%8F%84%EB%A9%94%EC%9D%B8-%EB%B6%84%EB%A6%AC)
- [클럽 비공개 가입을 위한 초대코드 시스템](https://github.com/QuestMarkTeam/cluvr-api/wiki/%5B%EA%B8%B0%EC%88%A0%EC%A0%81-%EC%9D%98%EC%82%AC%EA%B2%B0%EC%A0%95%5D-%ED%81%B4%EB%9F%BD-%EB%B9%84%EA%B3%B5%EA%B0%9C-%EA%B0%80%EC%9E%85%EC%9D%84-%EC%9C%84%ED%95%9C-%EC%B4%88%EB%8C%80%EC%BD%94%EB%93%9C-%EC%8B%9C%EC%8A%A4%ED%85%9C)

## 성능개선 사례
- [OpenAI 배치 성능 개선](https://github.com/QuestMarkTeam/cluvr-api/wiki/%5B%EC%84%B1%EB%8A%A5%EA%B0%9C%EC%84%A0%5D-OpenAI-API-%EA%B8%B0%EB%B0%98-TIL-%EC%9E%90%EB%8F%99-%ED%94%BC%EB%93%9C%EB%B0%B1-%EB%B0%B0%EC%B9%98-%EC%8B%9C%EC%8A%A4%ED%85%9C)

# 6. 트러블 슈팅 

- [API Gateway와 Cognito 연동 문제 해결](https://github.com/QuestMarkTeam/cluvr-api/wiki/%5B%ED%8A%B8%EB%9F%AC%EB%B8%94-%EC%8A%88%ED%8C%85%5D-API-Gateway%EC%99%80-Cognito-%EC%97%B0%EB%8F%99-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0)
- [Redisson Lock을 이용한 클럽 즉시 가입 동시성 문제 해결](https://github.com/QuestMarkTeam/cluvr-api/wiki/%5B%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85%5D-Redisson-Lock%EC%9D%84-%EC%9D%B4%EC%9A%A9%ED%95%9C-%ED%81%B4%EB%9F%BD-%EC%A6%89%EC%8B%9C-%EA%B0%80%EC%9E%85-%EB%8F%99%EC%8B%9C%EC%84%B1-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0)
