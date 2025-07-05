# Redisson Lock을 이용한 클럽 즉시 가입 동시성 문제 해결 

## ❓ 문제 정의

- 서비스 내 클럽 즉시 가입 기능에서 **동시 요청이 들어오면 중복 가입 요청이 생성되는 문제**가 발생했습니다.

- 예를 들어, 하나의 클럽에 대해 동일한 사용자가 거의 동시에 즉시 가입 요청을 보낼 경우, DB에는 동일한 클럽에 대한 정원보다 가입 요청이 초과 생성되는 현상이 확인되었습니다.

---


## 🔄 첫 번째 시도: Handler 내부에서 직접 락 처리

### 🔗 구현 방식 

```java
// Lock 로직
public void handle(Club club, User user) {
    RLock writeLock = redissonClient.getWriteLock(club.getId());

    boolean acquired = writeLock.tryLock(...);

    if (!acquired) throw ...;

    try {
        joinClub(club, user); // @Transactional
    } finally {
        writeLock.unlock();
    }
}

// joinClub 
@Transactional(rollbackFor = Exception.class, isolation = Isolation.REPEATABLE_READ)
public void joinClub(Club club, User user) {
  Club lockedClub = clubRepository.findByIdOrElseThrow(club.getId());
  clubJoinValidator.validateNotFullMemberCount(lockedClub);
  ClubMember member = new ClubMember(lockedClub, user, ClubMemberRole.MEMBER, ClubMemberStatus.ACTIVE);
  clubMemberRepository.save(member);
}
	
// 실제 서비스 코드
@Transactional
public void createDirectJoin(Long userId, Long clubId) {
  // 1) Direct Join 일 경우 별도 처리 - Early Return
  User findUser = userRepository.findByIdOrElseThrow(userId);
  Club findClub = clubRepository.findByIdOrElseThrow(clubId);

  // 2) 직접 가입 방식만 처리
  if (findClub.getJoinType() != JoinType.DIRECT_JOIN) {
    throw new BusinessException(ResponseCode.INVALID_REQUEST, "즉시 가입 방식이 아닙니다.");
  }

  // 3) 유저 회원가입 핸들러 호출 <- ⭐⭐ 여기서 호출하게 된다. ⭐⭐
  hadle(findClub, findUser)
}
```

- 서비스 계층에서 handle()을 호출해 락을 획득한 후 가입 로직 실행합니다.

- joinClub() 메서드는 @Transactional로 트랜잭션 처리 시도를 합니다.

### **📊 실제 중복 요청이 된 실패 테스트**

<details>
<summary>Jmeter 테스트 결과 확인</summary>

1. Club 속 최대 인원수가 8명입니다.
    
![8명이 최대 인원수임'](https://github.com/user-attachments/assets/e789e2e6-f8d4-4094-a6e6-f5527e1f8397)
    
2. 1초에 1000명의 유저를 동시에 클럽가입 하게끔 Jmeter를 통해 테스트를 진행했습니다.

![가입시 1000유저를 1초안 에실행되게끔  했음](https://github.com/user-attachments/assets/74c29a2f-69a6-4184-83a5-24afbe137a64)

3. 동시성 제어가 실패하여 16명이 들어간 모습을 확인할 수 있습니다.

![동시성제어 실패](https://github.com/user-attachments/assets/c3379061-8bff-4a47-9e03-f2c2df6b146a)
    
</details>

- 10초에 1000명의 동시 가입에서는 락이 동작해 보이는 것 같았지만, 1초에 1000명의 동시가입 부하 테스트 속에서는 **중복 가입 요청이 발생**했습니다.
- 즉, "락을 걸었는데도 중복 요청이 막히지 않았다"는 상황이었습니다.

---

## 🔍 원인 분석

1. 트랜잭션 메서드(joinClub)가 `@Transactional`이지만 **Handler 내부에서 직접 호출했습니다.**
    - 스프링의 프록시 기반 `@Transactional` AOP가 작동하지 않았습니다. (self-invocation)
    - 결과적으로 **트랜잭션이 실제로 걸리지 않았고, 격리 수준도 무의미해졌습니다.**
2. 락과 트랜잭션이 **서로 다른 레이어에 흩어졌습니다.**
    - 락은 Handler에서 관리, 트랜잭션은 join 메서드 안에서 관리 → **실행 순서와 스코프가 뒤엉**겼습니다.
    - 락을 획득했더라도, 트랜잭션이 따로 시작되므로 **동시성 문제가 여전히 발생**했습니다.
3. Handler 클래스 자체가 비즈니스 서비스가 아니라 AOP, 트랜잭션, 의존성 주입 등에서 **우회되거나 어색한 위치**에 있었습니다.

---

## 📚 결론

> Handler 호출 방식은 락 + 트랜잭션을 제대로 보장할 수 없다는 것을 확인할 수 있습니다.

- Handler 내부에서 직접 `tryLock → joinClub()` 형태로 호출하는 구조는 **Spring 트랜잭션 처리와 충돌**했다고 판단했습니다.
- **Redisson 락만으로는 부족하고, 트랜잭션과의 스코프 정합성이 보장돼야 진짜로 동시성 제어가 가능**합니다.

### ✅ 2차 해결 방안

→ **AOP 기반 분리로 전환하기로 했습니다.**

- `@RedissonLock` 어노테이션 + AOP를 통해 **핵심 로직과 락 처리 완전 분리** 할 것입니다.
- 락을 걸고 나서 비즈니스 로직을 실행하는 구조에서 **Spring의 트랜잭션 프록시도 제대로 작동**할 것으로 예상됩니다.
- Handler처럼 따로 뺄 필요 없이, 실제 서비스 클래스 메서드에서 **트랜잭션과 락을 자연스럽게 결합** 가능할 것으로 판단됩니다.

---

## 🔄 두 번째 시도: AOP 기반 Redisson Lock 적용

### ❓ 문제정의 (Why)

- 이전 시도(Handler 내부 락 처리)는 다음과 같은 이유로 실패했습니다:

- `@Transactional`이 **프록시를 우회**해 트랜잭션이 적용되지 않았다. → 데이터 충돌
- Redisson 락과 트랜잭션의 **스코프가 일치하지 않아** 실제로 동시성 제어가 되지 않았다.

> 따라서, 락은 제대로 작동하며, 트랜잭션도 정상 동작하는 구조가 필요했습니다.


---

### 🛠️ 해결 방법 및 기술 선택 (How)

- AOP를 활용하여 `@RedissonLock`이라는 **스텀 어노테이션 기반 락 처리 구조**를 설계했습니다.

#### 핵심 아이디어

- 락 처리 로직을 AOP에서 전담
- 클럽 ID + 사용자 ID 기반으로 유일한 락 키 구성
- 락 획득 실패 시 예외 처리 or 재시도
- 비즈니스 메서드에서는 오직 로직만 수행 → 관심사 분리

#### 기술 스택

- `Redis` + `Redisson (RReadWriteLock)`
- Spring Boot + AOP 기반 서비스 구조

---

### 🧩 구현 방식 (What)

#### 실제 로직

1. AOP Interface

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface DirectJoinLock {
	String clubId();
}
```

2. Lock Aspect - 일부 로직 생략

```java
// 락 키 생성
String lockKey = prefix + ":" + evaluatedKey;

// 락 획득 시도
RLock lock = redissonClient.getLock(lockKey);
lock.tryLock(waitTime, leaseTime, TimeUnit.SECONDS);

// Proceed with method execution
transactionTemplate.execute(status -> {
  joinPoint.proceed();
}

// 락 해제
if (isLocked && lock.isHeldByCurrentThread()) {
	lock.unlock();
		
```

3. 실제 서비스 코드

```java
  @Transactional
	@DirectJoinLock(clubId = "#clubId") <- 해당 어노테이션만 붙이면 락 성공
	public void createDirectJoin(Long userId, Long clubId) {
	// 비즈니스 로직
	}
```

- 비즈니스 로직은 순수하게 클럽 가입 처리만 수행하도록 구현했습니다.
- 락 처리 책임은 `RedissonLockAspect` 단 하나의 AOP 클래스에서 관리합니다.

---

### ✅ 결과 및 효과 (Impact)

- **중복 가입 요청 완전 차단**
- 적용 전에는 7명(클럽장 포함 8명)이 가입되어야 할 자리에 16명 중 9명이 ‘과다’ 가입되었다. 9/1000 병렬 요청 중 0.9%가 과다 가입으로 실패한 셈이었다. (전체 요청 대비 비율)
- 적용 후에는 테스트 환경에서 1초 이내 **1,000명 유저의 병렬 요청 중 비정상 처리율 0% 확인했다.**

| 항목 | 적용 전 (Handler 기반) | 적용 후 (AOP 기반) |
| --- | --- | --- |
| 락 적용 신뢰성 | 불안정 (프록시 우회) | 신뢰도 높음 |
| 코드 재사용성 | 낮음 | 높음 (어노테이션 기반) |
| 로직 가독성 | 낮음 (혼재됨) | 높음 (관심사 분리) |
| 중복 요청 방지 | 미흡 | 완전 차단 |
| 부하 테스트 결과 - 비정상 처리율 | **0.9%** | **0%** |

### **📊 실제 동시성 제어 테스트**

<details>
<summary>Jmeter 테스트 결과 확인</summary>

1. 테스트 - Jmeter 활용 ( 1000명의 요청을 동시에 처리 )
    
![가입시 1000유저를 1초안 에실행되게끔  했음](https://github.com/user-attachments/assets/a6c01370-236a-477f-84b9-ac08d682212d)
    
![제어 성공했답니돵](https://github.com/user-attachments/assets/60702c60-0b47-497e-822d-39f73b70b8c2)
    
2. 실제 DB 확인
    
![image](https://github.com/user-attachments/assets/fe819e28-b196-43f8-8aa0-02505403f871)
    
</details>
---

### 💬 회고 및 개선 포인트 (Reflection)

#### ✨ 얻은 인사이트

- 단순히 `@Transactional` 만으로는 **멀티 인스턴스 환경에서의 동시성 문제를 막기 어렵다**는 것을 실전에서 체감했습니다.
- **트랜잭션 프록시, AOP, 락의 스코프**를 정확히 이해하지 않으면 동시성 제어는 실패합니다.
- 기술적으로 락을 "거는 것"보다, **"어디서 어떻게 걸어야 제대로 작동하는지"**가 훨씬 중요합니다.
- AOP는 단지 코드 줄이기용이 아니라 **아예 구조의 품질을 바꾸는 핵심 수단**이 될 수 있습니다.

#### 🔄 개선 가능성

- 락 키 충돌 위험 방지를 위한 키 해시 전략 적용 고려할 수 있을 것 입니다.

---

## 📌 마무리

- Redisson을 활용한 분산 락은 **즉시 가입과 같이 민감한 동시성 요구사항이 있는 API에서 매우 유용**하게 쓰일 수 있습니다.

- 동시성 제어에서는 트랜잭션의 적용 범위와 락의 위치가 핵심입니다.

- 스프링의 AOP 트랜잭션 처리는 자기 자신 호출 시 무력화된다는 점을 항상 유의해야 합니다.

- 락은 단순 기능이 아니라, 실행 흐름에 통합되어야 효과가 있습니다.

