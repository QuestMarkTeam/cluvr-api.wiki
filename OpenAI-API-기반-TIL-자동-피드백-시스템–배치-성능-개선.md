## **🚀 문제를 들어가기 전 (Before)** 

### ✅ 기능 배경: TIL 리뷰 자동화 시스템

- 클럽의 구성원들은 클럽만의 TIL(Today I learn)을 작성하고, OpenAI API를 통해 자동으로 피드백을 받고 싶어 합니다.
- 사용자의 요청을 수동으로 처리하는 대신, 1주일에 한 번 **배치 작업**을 통해 누적된 TIL들을 자동으로 분석하고 피드백을 생성합니다.
- 피드백은 `[피드백] | [요약] | [점수]` 형식으로 생성되어 MySQL에 저장됩니다.

![image (11)](https://github.com/user-attachments/assets/d2afd7f6-c12f-4e89-b80a-5be3f8a0558e)


## 💡 문제 정의 (Why)

### ✅ 초기에는 순차 처리 방식 선택

- TIL 피드백의 정확성과 안정성을 고려하여, "한 TIL당 하나의 OpenAI API 호출 → 순차 저장"이라는 흐름이 가장 명확하다고 판단했습니다.
- 이에 따라 **Spring Batch의 Chunk 기반 구조** (`Reader → Processor → Writer`)를 사용했고,
    
    단건 단위로 처리되도록 구성했습니다.
    
- 하지만 실제 테스트에서 다음과 같은 문제가 발생했습니다:

| 항목 | 수치 |
| --- | --- |
| TIL 100건 처리 시간 | **167초** |
| 1건당 처리 시간 | **약 1.67초** |
| System CPU 최대 사용량 | **60.4%** |
| Process CPU 사용량 | 0.377% |
- **System CPU 최대 사용량 60.4%** 는 해당 시점에 서버 전체에서 CPU 사용률이 급등했음을 나타내지만,
- **Process CPU 사용량 0.377%** 는 그중 **배치 Job이 사용한 실제 CPU 자원은 거의 없었다**는 걸 보여줍니다. 이는 **내 배치 Job 자체는 거의 연산을 하지 않고 있었다**는 뜻입니다.

📌 **요약하면:**

> CPU가 바빠서 느린 게 아니라, OpenAI API 응답을 기다리느라 Job이 대부분 **'놀고 있었던 것'** 입니다.
> 
> → 이로 인해 전체 처리 시간이 지연되고, 서버 자원을 비효율적으로 사용하게 되었습니다.
> 
> → 결국 문제의 핵심은 OpenAI API 응답을 기다리는 시간이 대부분이었다는 점이고,
> 이를 해결하기 위해선 API 호출 자체를 병렬로 처리할 수 있는 구조적인 개선이 필요했습니다.

---

## 🛠️ 해결 방법 & 기술 선택 (How)

- 기존 Spring Batch의 Chunk 구조는 **Reader → Processor → Writer** 순서로 동기적으로 처리되도록 설계되어 있습니다.
- 특히, **Processor에서 처리된 결과를 Writer가 받아 저장하는 흐름이 순차적**이기 때문에,
- 비동기 API 호출을 이 흐름에 자연스럽게 녹여내기 어려운 한계가 있었습니다.
- 그래서 저는 **기존 Processor 역할에 있던 OpenAI API 호출 로직을 모두 Writer 단계로 옮겨,
Writer 내부에서 비동기 호출과 DB 업데이트를 병렬로 수행하는 구조로 전환했습니다.**

---

## ♻️ 구현 방식 요약 (What)

### 🔔 핵심 설계

| 처리 단계 | 설명 |
| --- | --- |
| 읽기 (Reader) | `reviewed = false` 인 TIL 데이터를 10건 단위로 읽음 (`Chunk size = 10`) |
| 처리 (Processor) | 생략 – 모든 처리 로직을 Writer에서 수행 |
| 저장 (Writer) | `Flux.fromIterable()`로 비동기 병렬 호출 구현 (OpenAI API + DB 업데이트 포함) |
| 성공 처리 | 응답을 받아 TIL DTO에 피드백/요약/점수 매핑 후 DB 업데이트 |
| 실패 처리 | API 호출 실패 시 기본값 설정 후 DB 업데이트 |
| 동기화 방식 | `CompletableFuture.allOf()`로 모든 비동기 작업이 완료될 때까지 블로킹 대기 |

### ✅ Chunk size = 10 설정

- `Reader`는 한 번에 10개의 리뷰 요청을 읽고, 
- `Processor`는 제거 → 모든 OpenAI API 호출과 DB 저장 로직은 **Writer에서 수행**했습니다.
- **Writer 내부에서 Flux/Mono 기반 비동기 병렬 처리**를 구현하여 **한 Chunk당 10건 병렬 처리**를 유도했습니다.

---

### ✅ 구조 흐름

```java
@Override
public void write(Chunk<? extends ReviewRequestDto> chunk) throws Exception {
    List<Mono<Void>> tasks = StreamSupport.stream(chunk.spliterator(), false)
        .map(item ->
            openAIService.generateChatCompletion(item.getTilContent())

                .doOnNext(result -> {
                    item.setFeedback(result.getFeedback());
                    item.setSummary(result.getSummary());
                    item.setScore(result.getScore());
                    item.setReviewed(true);
                })

                .flatMap(result -> Mono.fromRunnable(() ->
                    jdbcTemplate.update(...)) // 성공 시 DB 저장

                .onErrorResume(e -> {
                    log.warn("AI 호출 실패, ID: {}", item.getId(), e);
                    item.setFeedback("[AI Failed]");
                    item.setSummary("[AI Failed]");
                    item.setScore(0);
                    item.setReviewed(true);
                    return Mono.fromRunnable(() ->
                        jdbcTemplate.update(...)); // 실패 시 기본값 저장
                })
        )
        .collect(Collectors.toList());

    CompletableFuture.allOf(
        tasks.stream().map(Mono::toFuture).toArray(CompletableFuture[]::new)
    ).get(); // 모든 병렬 요청 완료될 때까지 대기
}
```

---

### 🧠 구조 변화 요약

| 항목 | 개선 전 | 개선 후 |
| --- | --- | --- |
| Processor | OpenAI API 호출 | 제거 (Writer로 이관) |
| Writer | DB 저장만 | **OpenAI 호출 + DB 저장 모두 수행** |
| 처리 방식 | 순차 처리 | **Chunk 단위 병렬 처리** |
| 병렬 단위 | 없음 | 10건 단위 병렬 처리 |

## 🎯 결과 및 효과 (Impact)

### ✅ 개선 효과

- 기존 구조는 **순차 처리 (100건 → 100번 API 호출 → 100번 DB 저장)** 했습니다.
- 개선된 구조는 **Chunk 단위로 묶어 10건씩 병렬 처리**했습니다. 
  → 한 Chunk(10건)에 대해 10건 동시 OpenAI API 호출 → 10건 병렬 DB 저장이 이루어집니다. 따라서 전체적으로 (100/10) Chunk × (10 API 호출 + 10 DB 저장) 병렬 처리가 진행되어, 대기 시간이 크게 줄어들 것으로 예상했습니다.

| 항목 | Chunk 1 (완전 순차 처리) | Chunk 10 (병렬 처리) | 개선 효과 |
| --- | --- | --- | --- |
| **전체 처리 시간** | 167초 | 25.7초 | 🔽 약 **84.6% 감소** |
| **TIL 1건당 처리 시간** | 1.67초 | 0.27초 | 🔽 약 **84.8% 감소** |
| **System CPU 최대 사용량** | 60.4% | 28.1% | 🔽 **약 53.5% 감소** |
| **Process CPU 사용량** | 0.377% | 0.377% | 🟰 **동일** |
| **TPS (처리 속도)** | 0.6건/초 | 3.7건/초 | 🔼 **약 6.2배 증가** |

### 📌 분석 요약

- 1️⃣ **처리 시간 및 효율성 개선** 
    - 병렬 처리 도입으로 전체 처리 시간이 **167초 → 25.7초**로 **대폭 단축**되었고,
    - 건당 처리 시간 역시 크게 줄어들어, **응답 대기 시간 병목**이 해소되었습니다.
- 2️⃣ **System 자원 효율 향상**
    - System CPU 사용량은 **약 53% 감소**, 같은 작업을 하더라도 **더 적은 시스템 자원**으로 수행 가능합니다.
- 3️⃣ **TPS (처리량) 비약적 향상**
    - 초당 처리 가능한 TIL 수가 0.6건 → 3.7건으로 **6배 이상 증가**함으로써,
    - **OpenAI API 비용은 동일하지만 더 빠른 시간에 많은 요청을 처리할 수 있는 구조**로 개선되었습니다.
- 4️⃣ **Process CPU 사용량 동일**
    - 병렬 처리로 작업량은 증가했지만, 애플리케이션의 실제 CPU 사용량은 이전과 동일하여 불필요한 부하 없이 처리 효율만 개선된 것으로 볼 수 있습니다.

<details> <summary>[모니터링 결과] 성능 처리 전</summary>

![성능 개선 전 시간](https://github.com/user-attachments/assets/6735cfe4-a2b7-4f15-acb0-817ba3066b70)

![성능 개선 전 CPU](https://github.com/user-attachments/assets/f09a8c7f-e88f-41cb-b9c0-36db5ea8172e)

</details>

<details> <summary>[모니터링 결과] 성능 처리 후</summary>

![성능 개선 1 시간](https://github.com/user-attachments/assets/b1ad78b1-6d30-482f-9f90-31356fa4c332)

![성능 개선 1 CPU](https://github.com/user-attachments/assets/f935926e-e5f6-4173-b100-0d09b23487d8)

</details>

---

### ✅ 결론

- 병렬 처리 방식은 **API 호출 병목을 효과적으로 해결**했으며,
- **처리 성능, 자원 효율성, TPS 모든 측면에서 우수한 개선 효과**를 보였습니다.
- 따라서 향후 유사한 외부 API 기반 대량 배치 처리 시스템에서도 **병렬 처리 기반 구조 도입을 적극 고려할 수 있는 근거**가 됩니다.

---

## 💡 문제 정의 (Why) – 2차 개선 배경

> **“Chunk 10 기반 병렬 처리 구조, 정말 최선일까?”**

1차 개선에서는 기존 `Chunk Size = 1`의 순차 처리 방식에서 벗어나, `Chunk Size = 10`으로 조정하고 **Writer 내부에서 병렬 비동기 처리**를 수행했습니다.

- 병렬성 확보를 통해 **전체 처리 시간은 167초 → 25.7초로 단축** 했습니다.
- TPS(처리 속도)도 **0.6건/초 → 3.7건/초로 약 6배 향상** 했습니다.

> ** 하지만 리팩토링 과정 중 구조적인 한계와 복잡성이 드러나기 시작했습니다. **

---

### ✅ Chunk 기반 병렬 처리의 구조적 한계

| 문제 | 설명 |
| --- | --- |
| **Writer에 모든 로직 집중** | 원래 Processor가 담당하던 로직을 Writer로 옮겨, 역할이 비대해지고 복잡해짐 |
| **동기 구조 위에 비동기 코드 덮기** | Writer는 기본적으로 동기 실행 구조인데, 내부에 `Mono`, `Flux`, `CompletableFuture` 등 비동기 로직이 섞여 구조적 부조가 있음 |
| **예외 흐름이 복잡** | 병렬 처리 도중 일부 실패 시, 처리 흐름 추적과 예외 대응이 어려움. |
| **Reader → Processor → Writer의 명확한 흐름이 깨짐** | 비동기 처리를 위해 흐름을 억지로 조작하면서, 구조적 일관성이 무너짐 |

결국 **비동기적 처리 방식과 Chunk 구조가 궁합이 맞지 않는 상황**에 도달했습니다.

---

## 🛠️ 해결 방법 & 기술 선택 (How)

### 🔔 구조적 일관성을 회복하자 → **Tasklet 전환**

- 비동기 처리를 자연스럽게 녹여내고, 명확한 흐름과 예외 제어를 유지하려면, **Chunk 기반 구조 대신 Tasklet 기반 단일 흐름 처리**가 더 적합하다고 판단했습니다.

| 항목 | Chunk 기반 Writer | Tasklet 기반 |
| --- | --- | --- |
| 병렬 처리 | 비동기 로직 삽입 시 복잡 | `Flux.flatMap()`으로 자연스러운 병렬 처리 |
| 예외 제어 | 복잡한 분기 필요 | `.onErrorResume()`으로 명확하게 대응 가능 |
| 코드 가독성 | 역할 혼합으로 난잡 | 처리 흐름이 명확하게 드러남 |
| 구조 유연성 | Spring Batch 내부 처리 흐름 제약 있음 | 개발자가 흐름을 전부 제어 가능 |


<details> <summary>[추가설명] Chunk 에서도 `AsyncItem`(비동기로직) 으로 처리해도 되지 않나요?</summary>

**AsyncItemProcessor는 설정이 복잡하고 관리 포인트가 늘어난다**
    
> `AsyncItemProcessor`, `AsyncItemWriter`는 각각 `Future<T>`를 리턴하고 내부적으로 TaskExecutor 설정도 필요하다.
> Spring Batch의 **Chunk** 경계 내에서 비동기를 다루는 건 생각보다 복잡하고 예외 처리도 tricky하다. 
> 반면, **Tasklet** 에서는 `Flux/Mono` 로 완전한 비동기 흐름을 직접 제어할 수 있어 가독성·유지보수성이 더 높다고 판단했다.
 
**Tasklet이 Chunk보다 Reactive 흐름과 더 잘 맞는 구조이다.**

> 현 프로젝트에서 Open AI 연동을 `WebClient` + `Flux/Mono` 를 사용하고 있었다.
> `AsyncItemProcessor`는 `Future` 기반이라서 리액티브 프로그래밍과 직접 연결하기 애매하다. 
> `Tasklet` 에서는 `Flux.fromIterable()` 부터 `.flatMap()`까지 리액티브 스트림을 그대로 쓸 수 있어서, 기술 스택 간 충돌이 없었다.

</details>

---

### ✅ Tasklet 구조 선택 이유

- **비동기 병렬 처리를 위한 최적화된 설계** 가 가능합니다.
- **작업 흐름을 개발자가 제어 가능** 가 가능합니다.
- 데이터 양이 1만 건 이상이 아닌, **많아야 수천 건** 수준이라 Chunk의 트랜잭션 복구 이점보다 **병렬 처리 이점이 더 큽니다.**
    - TIL 리뷰 요청의 경우 클럽당 하나씩 일주일에 한 번만 분석요청이 가능하기 때문에 많아야 2,000 - 3,000 건으로 추정됩니다.
- 병렬 처리 중 일부 실패에 대한 **개별 예외 처리 및 로깅 가능**합니다.

---

## ♻️ 구현 방식 요약 (What)

### 💡 핵심 설계

| 단계 | 처리 내용 |
| --- | --- |
| 📥 TIL 조회 | `TilReviewRepository.findAllByReviewedIsFalse()`를 통해 리뷰되지 않은 TIL 목록 조회 |
| ⚙️ 병렬 실행 | `Flux.fromIterable()`로 TIL 리스트를 스트림화하여 OpenAI API 호출을 병렬 처리 (`flatMap`, concurrency=10) |
| 🧠 응답 처리 | `doOnNext()`에서 응답값을 DTO에 매핑 (`feedback`, `summary`, `score`) |
| 🚨 예외 처리 | `onErrorResume()`으로 OpenAI 호출 실패 시 fallback 데이터 설정 후 저장 시도 |
| 💾 DB 저장 | `updateToDb()` 내부에서 `JPA findById → 값 수정 → save()` 방식으로 영속성 컨텍스트에 반영 |
| 🔐 트랜잭션 | `@Transactional`로 전체 Tasklet 처리 단위의 원자성 보장 |

### ⭐ 핵심 로직

<details> <summary>핵심 비즈니스 로직</summary>

```java
public class ReviewRequestTasklet implements Tasklet {

    private final TilReviewRepository tilReviewRepository;
    private final OpenAIService openAIService;
    private final JdbcTemplate jdbcTemplate;

    @Override
    @Transactional
    public RepeatStatus execute(StepContribution contribution, ChunkContext chunkContext) throws Exception {
        // 1. 리뷰할 TIL들 불러오기
        List<ReviewRequestDto> requests = tilReviewRepository.findAllByReviewedIsFalse();

        // 2. 비동기 병렬 호출 + DB 업데이트
        Flux.fromIterable(requests)
            .flatMap(item -> openAIService.generateChatCompletion(item.getTilContent())
                    // 성공 시 성공 값 저장
                    .doOnNext(result -> {
                        item.setFeedback(result.getFeedback());
                        item.setSummary(result.getSummary());
                        item.setScore(result.getScore());
                        item.setReviewed(true);
                    })
                    .flatMap(res -> updateToDb(item))
                    // 실패 시 실패 값 저장
                    .onErrorResume(e -> {
                        log.warn("OpenAI 호출 실패, id={}", item.getId(), e);
                        item.setFeedback("[AI Failed] 피드백 생성 실패");
                        item.setSummary("[AI Failed] 요약 생성 실패");
                        item.setScore(0);
                        item.setReviewed(true);
                        return updateToDb(item);
                    })
                , 10)
            .then()
            .block();

        log.info("총 {}건 리뷰 완료", requests.size());
        return RepeatStatus.FINISHED;
    }

    private Mono<Void> updateToDb(ReviewRequestDto item) {
        return Mono.fromRunnable(() -> {
            TilReview review = tilReviewRepository.findById(item.getId())
                .orElseThrow(() -> new IllegalArgumentException("리뷰 엔티티를 찾을 수 없습니다. ID=" + item.getId()));

            review.updateFeedback(item.getFeedback());
            review.updateSummary(item.getSummary());
            review.updateScore(item.getScore());
            review.updateReviewed(item.getReviewed());

            tilReviewRepository.save(review); // 변경 감지 + save
        });
    }
```

</details> 

---

## 🎯 결과 및 효과 (Impact)

- **성능 병목의 본질**은 OpenAI API 호출의 **대기 시간**이었으며, CPU는 대부분 유휴 상태였습니다.
- `Chunk 10`을 통해 **병렬화 효과**를 얻었지만, `Writer` 구조 내의 비동기 처리와 충돌되는 부분이 있었고, 구조상 부자연스러움이 존재했습니다.
- `Tasklet` 방식은 **비동기 처리와 자연스럽게 통합**되며, **설계의 일관성**과 **효율성**을 모두 확보했다고 볼 수 있습니다.

| 항목 | Chunk 1 (완전 순차 처리) | Chunk 10 (병렬 처리) | Tasklet (비동기 병렬) | Chunk1 → Tasklet | Chunk10 → Tasklet |
| --- | --- | --- | --- | --- | --- |
| **전체 처리 시간** | 167초 | 25.7초 | **18.1초** | **89% 감소** | **29.6% 감소** |
| **TIL 1건당 처리 시간** | 1.67초 | 0.27초 | **0.18초** | **89% 감소** | **33.3% 감소** |
| **System CPU 최대 사용량** | 60.4% | 28.1% | **23.4%** | **61.3% 감소** | **16.7% 감소** |
| **Process CPU 사용량** | 0.377% | 0.377% | **2.6%** | **590% 증가** | **590% 증가** |
| **TPS (처리 속도)** | 0.6건/초 | 3.7건/초 | **5.5건/초** | **8.3배 증가** | **6.2배 증가** |

### 📌 분석 요약

- 1️⃣ **처리 시간 및 효율성 개선**
    - 기존 완전 순차 처리에서 Tasklet 기반 비동기 병렬 처리로 전환하며,
    - 전체 처리 시간이 **167초 → 18.1초**로 **약 89% 단축**되었고,
    - 건당 처리 시간도 크게 줄어들어 응답 대기 시간 병목이 효과적으로 해소되었습니다.
- 2️⃣ **System 자원 효율 향상**
    - System CPU 최대 사용량이 **60.4% → 23.4%**로 약 **53% 감소**,
    - 동일한 작업을 훨씬 적은 시스템 자원으로 수행 가능해졌습니다.
- 3️⃣ **Process CPU 사용량 증가**
    - Process CPU 사용량은 **0.377% → 2.6%**로 증가,
    - 이는 CPU를 더 적극적으로 활용하여 병렬 처리 성능을 극대화했음을 의미,
    - 불필요한 부하 없이 처리 효율이 크게 향상되었습니다.
<details> <summary> CPU 사용량 증가가 왜 좋은가? </summary> 

  - **System CPU 사용률 낮아짐 → 긍정적**:
    - 비동기 처리로 CPU가 API 응답 대기를 낭비하지 않고, 다른 작업(스레드 관리, DB I/O)에 활용할 수 있다.
    - 시스템 전체 부하가 줄어들어 다른 서비스와 자원 공유 가능하다.
  - **Process CPU 사용량 늘어남 → 긍정적**:
    - 비동기 병렬 처리로 CPU를 더 적극적으로 사용 → 작업 처리 속도 향상된다.
    - OpenAI API 호출 병목을 병렬화로 완화한다.
  - **결론**: 시스템은 효율적으로, 애플리케이션은 더 빠르게 작동한 것이기 때문에 긍정적인 지표로 판단할 수 있다.

</details>

- 4️⃣ **TPS (처리량) 비약적 향상**
    - 초당 처리 가능한 TIL 수가 **0.6건 → 5.5건**으로 약 **9배 이상 증가** 되었습니다.
    - OpenAI API 비용 변화 없이도, 처리량 측면에서 훨씬 더 높은 효율을 달성했습니다.

<details> <summary>[모니터링] 최종 성능 개선, Tasklet 적용</summary>    

![성능개선 2 시간](https://github.com/user-attachments/assets/569a09c5-879f-45d5-91a3-018353d25150)

![성능개선 2 CPU](https://github.com/user-attachments/assets/eeadf120-a49a-49e0-87a4-f3598de7bbe0)

</details>

---

## 🚀 결론

- Chunk 구조 도입으로 병렬 처리의 효과를 경험했지만,
    
    **기본적으로 동기 중심 설계인 Chunk 구조는 비동기 처리의 본질적 이점을 충분히 살리지 못함**을 확인했습니다.
    
- 이에 Tasklet 기반 비동기 병렬 처리로 전환하여,
    
    처리 시간과 시스템 자원 사용 측면에서 **최적의 성능 개선 효과를 달성**했습니다.
    
- 특히, TIL과 같이 **수천 건 이하의 적은 양 배치 작업에는 Chunk보다 Tasklet + 비동기 병렬 처리 조합이 더 간결하고 효율적임을 확인**하였습니다.
- 이는 “얼마나 좋아졌는가”에 대한 명확한 수치(처리 시간 약 89% 감소, TPS 약 9배 증가)와 함께,
    
    **비용은 유지하면서도 처리량과 자원 효율은 극대화할 수 있음을 보여줍니다.**
    
- 참고로, TIL은 한 유저가 일주일에 1건만 요청 가능하여, 실질적으로 쌓이는 데이터가 3,000건 이하로 제한적이라는 점도 Tasklet 방식 선택에 타당성을 더합니다.