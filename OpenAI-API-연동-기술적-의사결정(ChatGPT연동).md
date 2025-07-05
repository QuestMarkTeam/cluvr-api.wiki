## 1. OpenAI API 연동 전 고려사항

OpenAI API를 Spring Boot 환경에서 연동하기 전, 반드시 이해하고 준비해야 할 내용입니다.

- 참고한 블로그: [Java Spring Boot 환경에서 ChatGPT API 활용하기](https://adjh54.tistory.com/372)
    
   -> 해당 블로그는 2023년도 게시글로, OpenAI API가 계속 업데이트되고 있으므로 공식 문서 확인이 필요합니다.
    
- OpenAI 최신 모델과 프롬프트 형식은 공식 문서를 참고하여 맞춰야 합니다.

   -> 참고한 공식 문서: [Open AI 공식 문서](https://platform.openai.com/docs/overview)

- 대표적으로 과거와 현재가 다른 부분은 `system` 이었던 프롬프트의 role 이 `developer` 로 변경되었다는 점입니다.

---

## 2. OpenAI API 종류: Responses API vs Chat Completions API

OpenAI에서 제공하는 API는 크게 두 가지가 있습니다.

| 항목 | Chat Completions API | Responses API |
| --- | --- | --- |
| 주요 용도 | 범용 채팅 기반 앱 | 도구 기반 / 에이전트 앱 |
| 요청 구조 | messages[] 배열 | input (문자열 또는 역할 기반 배열) |
| 응답 구조 | choices[].message.content | output[].content[].text |
| 도구 사용 | function calling 가능 | 내장된 web search, file search 등 도구 |
| 상태 관리 | 수동 (messages 배열 계속 추가) | previous_response_id 등 내장 상태관리 |
| 속도 | 빠름 | 상대적으로 느림 (agent flow 포함 시) |
| 저장 | 기본적으로 저장 (계정 설정에 따라 다름) | 기본 저장됨 (store: false로 비활성 가능) |
| 기타 기능 | 다양한 기능 지원 | 이벤트 기반 응답, 구조화된 출력 등 |

- **Responses API**는 에이전트, 도구 결합형 고급 기능에 적합
합니다.
- **Chat Completions API**는 표준 채팅 기반 애플리케이션에서 빠르고 간단한 구현에 적합
합니다.

**따라서, 본 프로젝트는 빠르고 간단한 Chat Completions API를 기본으로 사용합니다.**

---


## 3. HTTP 클라이언트 선택: RestTemplate vs WebClient

- OpenAI API 연동 방식으로는 `RestTemplate`과 `WebClient`가 모두 고려될 수 있었습니다.
- 초기 구현 시에는 참고 블로그에서 사용한 방식대로 `RestTemplate`을 먼저 적용했지만, 다음과 같은 이유로 최종적으로 `WebClient`를 채택하게 되었습니다.


### 후보 비교: RestTemplate vs WebClient

| 항목 | **WebClient** *(최종 선택)* | **RestTemplate** |
| --- | --- | --- |
| **기본 아키텍처** | 비동기, 논블로킹 (Reactive) | 동기, 블로킹 |
| **성능** | 높은 동시성 처리 가능, 경량 구조 | 요청당 스레드 블로킹 → 성능 저하 가능 |
| **스레드 사용** | 적은 스레드로 다중 요청 처리 가능 | 요청마다 스레드 1개씩 차지 |
| **사용 편의성** | 비동기 처리 복잡하지만 유연함 | 코드가 단순하고 직관적임 |
| **Spring 버전** | Spring 5 이상에서 공식 권장 | Spring 4 이전 중심 |

### 속도 측면

- `WebClient`는 **비동기 & 논블로킹** 구조 덕분에, 다수의 요청을 동시에 처리할 때 **스레드 병목 없이 성능 유지**가 가능했습니다.
- 반면 `RestTemplate`은 **동기 방식**으로, 요청이 많아지면 **스레드 대기 → 처리 지연**이 발생했습니다.

### 정리 및 판단 기준

| 상황 | 추천 방식 |
| --- | --- |
| 단순 동기 호출, 적은 요청량 | RestTemplate |
| 대량 요청, 비동기 처리 필요 | WebClient |
| 미래 확장성 및 Spring 5 이상 사용 | WebClient *(공식 권장)* |

### 최종 결정: WebClient 사용

> WebClient는 대량 비동기 요청 처리 성능, 자원 효율성, 확장성 측면에서 본 프로젝트 요구사항에 가장 적합했습니다.
> 

> 또한 Spring 공식 문서 기준으로도 `RestTemplate`는 deprecated 예정이며, `WebClient`가 명확히 권장되고 있는 상황입니다.
> 

---

## 4. OpenAI API 연동 구현

### 4.1 RestTemplate 초기 구현

- 학습 목적 및 기본 이해를 위해 먼저 RestTemplate으로 구현하였습니다.
- Responses API를 참고해 간단한 요청/응답 구현에 성공하였습니다.

![RestTemplate 성공 응답](https://blog.kakaocdn.net/dn/wJCSx/btsOKEuP8Du/93DkUDhTaAkfBcx9dVUrT1/img.png)

### 4.2 WebClient 구현

- 이후 WebClient 기반으로 리팩터링하여,
- 비동기 방식으로 API 호출 처리에 성공하였고,
- 실제 서비스 환경에 적합한 구조를 갖추었습니다.

![WebClient 성공 응답](https://blog.kakaocdn.net/dn/QPOor/btsONegMuid/0yl9Tal9N1T4vAMrbOEkr1/img.png)

---

## 참고 자료

- [[[내일배움캠프Spring-85일차] Open AI 연동 시 고려사항 — Sintory Dev Blog](https://sintory-04.tistory.com/307)](https://sintory-04.tistory.com/307)
- [[[내일배움캠프Spring-86일차] Spring(Java) Open AI 연동 (ChatGPT) — Sintory Dev Blog](https://sintory-04.tistory.com/308)](https://sintory-04.tistory.com/308)

---

# 요약

| 단계 | 선택 및 이유 |
| --- | --- |
| API | Chat Completions API – 범용성, 속도, 단순성 우선 |
| 클라이언트 | WebClient – 비동기 논블로킹, 높은 동시성 처리, 공식 권장 |
| 구현 | 초기 RestTemplate → WebClient로 리팩터링 완료 |