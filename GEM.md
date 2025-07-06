![Untitled diagram _ Mermaid Chart-2025-07-06-162032](https://github.com/user-attachments/assets/92c4976c-5943-4ceb-915d-9b46507871b4)

<html>
<body>
<!--StartFragment--><h2 data-start="100" data-end="117">💎 GEM 포인트 시스템</h2>
<p data-start="119" data-end="328">GEM은 사용자 활동을 보상하거나 소비하는 포인트입니다. 클럽 생성, 아이템 구매, 채팅방 생성 등에 GEM을 소모할 수 있으며, 로그인, 댓글 작성, 게시글 작성 등 다양한 활동으로 적립됩니다. 해당 시스템은 <strong data-start="237" data-end="249">Redis 캐싱</strong>, <strong data-start="251" data-end="261">AOP 로깅</strong>, <strong data-start="263" data-end="273">이벤트 발행</strong>, <strong data-start="275" data-end="287">QueryDSL</strong> 및 <strong data-start="290" data-end="301">트랜잭션 처리</strong>를 통해 신뢰성과 성능을 모두 고려한 설계입니다.</p>
<hr data-start="330" data-end="333">
<h3 data-start="335" data-end="344">1. 개요</h3>
<ul data-start="346" data-end="549">
<li data-start="346" data-end="387">
<p data-start="348" data-end="387">사용자 활동에 따른 포인트 적립 및 사용을 기록/처리하는 시스템입니다.</p>
</li>
<li data-start="388" data-end="443">
<p data-start="390" data-end="443">로그인, 게시글 작성 등 주요 활동마다 포인트가 적립되며, 클럽 생성 등은 포인트를 사용합니다.</p>
</li>
<li data-start="444" data-end="498">
<p data-start="446" data-end="498">포인트 데이터는 DB에 기록되며, Redis를 통해 적립 제한, 중복 방지 처리를 수행합니다.</p>
</li>
<li data-start="499" data-end="549">
<p data-start="501" data-end="549">포인트 변화는 <code data-start="509" data-end="517">GemLog</code>에 기록되고, 추후 등급 산정이나 리포트 등에 활용됩니다.</p>
</li>
</ul>
<hr data-start="551" data-end="554">
<h3 data-start="556" data-end="574">2. 주요 도메인 및 역할</h3>
<h4 data-start="576" data-end="597">2.1 <code data-start="585" data-end="593">GemLog</code> 엔티티</h4>
<div class="_tableContainer_80l1q_1"><div tabindex="-1" class="_tableWrapper_80l1q_14 group flex w-fit flex-col-reverse">
컬럼명 | 설명
-- | --
id | 포인트 기록 고유 ID (auto increment)
userId | 사용자 ID
actionType | 적립 / 사용 / 소멸 등 GEM 흐름 구분
activityType | 활동 유형 (예: LOGIN, BOARD, CLUB_CREATE 등)
amount | 포인트 변화량 (+/-)
description | 포인트 사유 설명
createdAt | 생성 시각

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-mermaid"><span>graph TD
A[사용자 활동 발생] --&gt; B{포인트 적립 대상인가?}
B -- 예 --&gt; C[GemUpdateDto 생성]
C --&gt; D[Redis 중복 확인]
D --&gt;|중복 아님| E[DB에 GemLog 저장]
E --&gt; F[User의 gem 값 증감 처리]
F --&gt; G[적립/차감 결과 반환]
B -- 아니오 --&gt; H[처리 중단]
</span></code></div></div></pre>
<hr data-start="2422" data-end="2425">
<h3 data-start="2427" data-end="2443">7. 관련 클래스 구성</h3>
<ul data-start="2445" data-end="2609">
<li data-start="2445" data-end="2481">
<p data-start="2447" data-end="2481"><code data-start="2447" data-end="2459">GemService</code>: GEM 적립/사용 처리 비즈니스 로직</p>
</li>
<li data-start="2482" data-end="2520">
<p data-start="2484" data-end="2520"><code data-start="2484" data-end="2501">GemRedisService</code>: Redis 중복 검사/캐시 처리</p>
</li>
<li data-start="2521" data-end="2553">
<p data-start="2523" data-end="2553"><code data-start="2523" data-end="2541">GemLogRepository</code>: GEM 로그 영속화</p>
</li>
<li data-start="2554" data-end="2584">
<p data-start="2556" data-end="2584"><code data-start="2556" data-end="2574">GemMethodHandler</code>: AOP 인터셉터</p>
</li>
<li data-start="2585" data-end="2609">
<p data-start="2587" data-end="2609"><code data-start="2587" data-end="2597">GemEvent</code>: 이벤트 발행용 객체</p>
</li>
</ul>
<hr data-start="2611" data-end="2614">
<h3 data-start="2616" data-end="2628">8. 기타 사항</h3>
<ul data-start="2630" data-end="2734">
<li data-start="2630" data-end="2664">
<p data-start="2632" data-end="2664">포인트 적립 기준은 운영 정책에 따라 유동적으로 변경 가능</p>
</li>
<li data-start="2665" data-end="2701">
<p data-start="2667" data-end="2701">추후 등급(Tier) 시스템과 연계하여 사용자 보상 확대 가능</p>
</li>
<li data-start="2702" data-end="2734">
<p data-start="2704" data-end="2734">관리자 API를 통해 포인트 부여/차감 이력 조회 가능</p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>