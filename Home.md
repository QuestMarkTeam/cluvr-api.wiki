# 1. 프로젝트 소개 (Project Overview) 

## 1) 프로젝트 개요

- Cluvr는 온라인 스터디 및 커뮤니티 중심의 클럽 기반 플랫폼으로, 사용자는 관심 있는 클럽(스터디, 모임 등)에 가입하고 실시간 채팅, 커뮤니티 게시판, 알림 시스템 등을 통해 활발하게 소통할 수 있습니다.
- 클럽마다 사용자 맞춤형 설정을 할 수 있고, 고민/자유게시판에는 **채택 기능과 내공 시스템(클로버)**을 도입해 활발한 지식 교류를 유도합니다.
- 또한 포인트(젬) 기반 결제 시스템을 도입하여, 클럽 가입 시 포인트를 소모하는 등 유료 기능 확장도 고려한 구조입니다.


## 2) 기획 의도 및 해결 과제

- 오프라인 중심이던 스터디/소모임 문화를 온라인 플랫폼으로 구조화

- 단순 가입형 커뮤니티가 아닌, 참여 기반 가치 보상(내공/채택) 중심의 커뮤니티 활성화 유도

- 사용자 맞춤형 클럽 경험 제공(비공개 클럽, 가입양식 등으로 진입장벽 설정)


# 2. 전체 구조 및 탐색 가이드

## 1) 시스템 플로우

## 2) 클래스 구조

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

- [협업 가이드](Convention)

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