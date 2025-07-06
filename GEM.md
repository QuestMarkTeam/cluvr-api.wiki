![Untitled diagram _ Mermaid Chart-2025-07-06-162032](https://github.com/user-attachments/assets/92c4976c-5943-4ceb-915d-9b46507871b4)

<html>
<body>
<!--StartFragment--><h2 data-start="52" data-end="72">🍀 GEM 포인트 시스템 구조</h2>
<p data-start="74" data-end="157">Cluvr는 사용자 활동에 따라 포인트(GEM)를 적립/소모/소멸하는 시스템을 운영합니다. 이 포인트 시스템은 다음과 같은 구조로 구성되어 있습니다.</p>
<hr data-start="159" data-end="162">
<h3 data-start="164" data-end="183">📦 1. GEM 핵심 개념</h3>
<ul data-start="185" data-end="391">
<li data-start="185" data-end="239">
<p data-start="187" data-end="239"><strong data-start="187" data-end="201">GEM (포인트):</strong> 사용자의 활동 보상 또는 사용 수단으로 활용되는 내부 포인트입니다.</p>
</li>
<li data-start="240" data-end="391">
<p data-start="242" data-end="281"><strong data-start="242" data-end="257">ActionType:</strong> GEM의 흐름을 정의하는 상위 개념입니다.</p>
<ul data-start="284" data-end="391">
<li data-start="284" data-end="307">
<p data-start="286" data-end="307"><code data-start="286" data-end="298">EVENT_EARN</code>: 이벤트성 적립</p>
</li>
<li data-start="310" data-end="332">
<p data-start="312" data-end="332"><code data-start="312" data-end="317">USE</code>: 사용자 활동에 의한 사용</p>
</li>
<li data-start="335" data-end="362">
<p data-start="337" data-end="362"><code data-start="337" data-end="347">CHAT_USE</code>: 채팅 생성 등 별도 사용</p>
</li>
<li data-start="365" data-end="391">
<p data-start="367" data-end="391"><code data-start="367" data-end="375">EXPIRE</code>: 유효기간 만료에 따른 소멸</p>
</li>
</ul>
</li>
</ul>
<hr data-start="393" data-end="396">
<h3 data-start="398" data-end="435">🎯 2. GEMUserActivityType (활동 유형)</h3>
<div class="_tableContainer_80l1q_1"><div tabindex="-1" class="_tableWrapper_80l1q_14 group flex w-fit flex-col-reverse">
활동 유형 | 기본 포인트 | 최대 횟수/일 | 설명
-- | -- | -- | --
LOGIN | 100 | 1 | 로그인 시 적립
COMMENT | 10 | 5 | 댓글 작성 시 적립
BOARD | 50 | 5 | 게시글 작성 시 적립
CLUB_CREATE | 200 | 0 | 클럽 생성 시 사용
ITEM_PURCHASE | 0 | 0 | 아이템 구매 시 차감
CHAT_CREATE | 0 | 0 | 채팅방 생성 시 차감
EXPIRED | 0 | 0 | 만료로 인한 소멸

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button aria-label="표 복사" class="hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="icon"><path d="M12.668 10.667C12.668 9.95614 12.668 9.46258 12.6367 9.0791C12.6137 8.79732 12.5758 8.60761 12.5244 8.46387L12.4688 8.33399C12.3148 8.03193 12.0803 7.77885 11.793 7.60254L11.666 7.53125C11.508 7.45087 11.2963 7.39395 10.9209 7.36328C10.5374 7.33197 10.0439 7.33203 9.33301 7.33203H6.5C5.78896 7.33203 5.29563 7.33195 4.91211 7.36328C4.63016 7.38632 4.44065 7.42413 4.29688 7.47559L4.16699 7.53125C3.86488 7.68518 3.61186 7.9196 3.43555 8.20703L3.36524 8.33399C3.28478 8.49198 3.22795 8.70352 3.19727 9.0791C3.16595 9.46259 3.16504 9.95611 3.16504 10.667V13.5C3.16504 14.211 3.16593 14.7044 3.19727 15.0879C3.22797 15.4636 3.28473 15.675 3.36524 15.833L3.43555 15.959C3.61186 16.2466 3.86474 16.4807 4.16699 16.6348L4.29688 16.6914C4.44063 16.7428 4.63025 16.7797 4.91211 16.8027C5.29563 16.8341 5.78896 16.835 6.5 16.835H9.33301C10.0439 16.835 10.5374 16.8341 10.9209 16.8027C11.2965 16.772 11.508 16.7152 11.666 16.6348L11.793 16.5645C12.0804 16.3881 12.3148 16.1351 12.4688 15.833L12.5244 15.7031C12.5759 15.5594 12.6137 15.3698 12.6367 15.0879C12.6681 14.7044 12.668 14.211 12.668 13.5V10.667ZM13.998 12.665C14.4528 12.6634 14.8011 12.6602 15.0879 12.6367C15.4635 12.606 15.675 12.5492 15.833 12.4688L15.959 12.3975C16.2466 12.2211 16.4808 11.9682 16.6348 11.666L16.6914 11.5361C16.7428 11.3924 16.7797 11.2026 16.8027 10.9209C16.8341 10.5374 16.835 10.0439 16.835 9.33301V6.5C16.835 5.78896 16.8341 5.29563 16.8027 4.91211C16.7797 4.63025 16.7428 4.44063 16.6914 4.29688L16.6348 4.16699C16.4807 3.86474 16.2466 3.61186 15.959 3.43555L15.833 3.36524C15.675 3.28473 15.4636 3.22797 15.0879 3.19727C14.7044 3.16593 14.211 3.16504 13.5 3.16504H10.667C9.9561 3.16504 9.46259 3.16595 9.0791 3.19727C8.79739 3.22028 8.6076 3.2572 8.46387 3.30859L8.33399 3.36524C8.03176 3.51923 7.77886 3.75343 7.60254 4.04102L7.53125 4.16699C7.4508 4.32498 7.39397 4.53655 7.36328 4.91211C7.33985 5.19893 7.33562 5.54719 7.33399 6.00195H9.33301C10.022 6.00195 10.5791 6.00131 11.0293 6.03809C11.4873 6.07551 11.8937 6.15471 12.2705 6.34668L12.4883 6.46875C12.984 6.7728 13.3878 7.20854 13.6533 7.72949L13.7197 7.87207C13.8642 8.20859 13.9292 8.56974 13.9619 8.9707C13.9987 9.42092 13.998 9.97799 13.998 10.667V12.665ZM18.165 9.33301C18.165 10.022 18.1657 10.5791 18.1289 11.0293C18.0961 11.4302 18.0311 11.7914 17.8867 12.1279L17.8203 12.2705C17.5549 12.7914 17.1509 13.2272 16.6553 13.5313L16.4365 13.6533C16.0599 13.8452 15.6541 13.9245 15.1963 13.9619C14.8593 13.9895 14.4624 13.9935 13.9951 13.9951C13.9935 14.4624 13.9895 14.8593 13.9619 15.1963C13.9292 15.597 13.864 15.9576 13.7197 16.2939L13.6533 16.4365C13.3878 16.9576 12.9841 17.3941 12.4883 17.6982L12.2705 17.8203C11.8937 18.0123 11.4873 18.0915 11.0293 18.1289C10.5791 18.1657 10.022 18.165 9.33301 18.165H6.5C5.81091 18.165 5.25395 18.1657 4.80371 18.1289C4.40306 18.0962 4.04235 18.031 3.70606 17.8867L3.56348 17.8203C3.04244 17.5548 2.60585 17.151 2.30176 16.6553L2.17969 16.4365C1.98788 16.0599 1.90851 15.6541 1.87109 15.1963C1.83431 14.746 1.83496 14.1891 1.83496 13.5V10.667C1.83496 9.978 1.83432 9.42091 1.87109 8.9707C1.90851 8.5127 1.98772 8.10625 2.17969 7.72949L2.30176 7.51172C2.60586 7.0159 3.04236 6.6122 3.56348 6.34668L3.70606 6.28027C4.04237 6.136 4.40303 6.07083 4.80371 6.03809C5.14051 6.01057 5.53708 6.00551 6.00391 6.00391C6.00551 5.53708 6.01057 5.14051 6.03809 4.80371C6.0755 4.34588 6.15483 3.94012 6.34668 3.56348L6.46875 3.34473C6.77282 2.84912 7.20856 2.44514 7.72949 2.17969L7.87207 2.11328C8.20855 1.96886 8.56979 1.90385 8.9707 1.87109C9.42091 1.83432 9.978 1.83496 10.667 1.83496H13.5C14.1891 1.83496 14.746 1.83431 15.1963 1.87109C15.6541 1.90851 16.0599 1.98788 16.4365 2.17969L16.6553 2.30176C17.151 2.60585 17.5548 3.04244 17.8203 3.56348L17.8867 3.70606C18.031 4.04235 18.0962 4.40306 18.1289 4.80371C18.1657 5.25395 18.165 5.81091 18.165 6.5V9.33301Z"></path></svg></button></span></div></div></div></div>
<hr data-start="785" data-end="788">
<h3 data-start="790" data-end="809">🧠 3. GEM 처리 흐름</h3>
<ol data-start="811" data-end="1079">
<li data-start="811" data-end="853">
<p data-start="814" data-end="853"><strong data-start="814" data-end="823">활동 발생</strong><br data-start="823" data-end="826">
ex) 게시글 작성, 댓글 작성, 로그인 등</p>
</li>
<li data-start="855" data-end="953">
<p data-start="858" data-end="877"><strong data-start="858" data-end="877">GEM 적립/사용 요청 처리</strong></p>
<ul data-start="881" data-end="953">
<li data-start="881" data-end="921">
<p data-start="883" data-end="921"><code data-start="883" data-end="901">GemMethodHandler</code>에서 <code data-start="904" data-end="918">GemUpdateDto</code> 생성</p>
</li>
<li data-start="925" data-end="953">
<p data-start="927" data-end="953"><code data-start="927" data-end="939">GemService</code>에서 적립 또는 차감 처리</p>
</li>
</ul>
</li>
<li data-start="955" data-end="1027">
<p data-start="958" data-end="971"><strong data-start="958" data-end="971">GEM 기록 저장</strong></p>
<ul data-start="975" data-end="1027">
<li data-start="975" data-end="1007">
<p data-start="977" data-end="1007"><code data-start="977" data-end="985">GemLog</code> 테이블에 내역 저장 (적립/사용/소멸)</p>
</li>
<li data-start="1011" data-end="1027">
<p data-start="1013" data-end="1027">적립은 한도 내에서만 수행</p>
</li>
</ul>
</li>
<li data-start="1029" data-end="1079">
<p data-start="1032" data-end="1048"><strong data-start="1032" data-end="1048">이벤트 발행 (선택적)</strong></p>
<ul data-start="1052" data-end="1079">
<li data-start="1052" data-end="1079">
<p data-start="1054" data-end="1079"><code data-start="1054" data-end="1064">GemEvent</code>를 통해 비동기 후처리 가능</p>
</li>
</ul>
</li>
</ol>
<hr data-start="1081" data-end="1084">
<h3 data-start="1086" data-end="1105">🗃️ 4. DB 구조 예시</h3>
<ul data-start="1107" data-end="1218">
<li data-start="1107" data-end="1135">
<p data-start="1109" data-end="1135"><code data-start="1109" data-end="1117">GemLog</code>: GEM의 적립/사용/소멸 내역</p>
</li>
<li data-start="1136" data-end="1165">
<p data-start="1138" data-end="1165"><code data-start="1138" data-end="1144">User</code>: GEM 보유량을 포함한 사용자 정보</p>
</li>
<li data-start="1166" data-end="1218">
<p data-start="1168" data-end="1218"><code data-start="1168" data-end="1185">GemRedisService</code>: 활동 중복 적립 제한 (e.g. 하루 로그인 1회 제한)</p>
</li>
</ul>
<hr data-start="1220" data-end="1223">
<h3 data-start="1225" data-end="1242">🔐 5. 트랜잭션 처리</h3>
<ul data-start="1244" data-end="1322">
<li data-start="1244" data-end="1288">
<p data-start="1246" data-end="1288"><code data-start="1246" data-end="1262">@Transactional</code> 기반으로 DB와 Redis 상태의 일관성 유지</p>
</li>
<li data-start="1289" data-end="1322">
<p data-start="1291" data-end="1322">실패 시 롤백 처리, S3 등 외부 자원도 실패 시 정리</p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>