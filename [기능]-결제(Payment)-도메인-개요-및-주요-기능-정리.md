<html>
<body>
<!--StartFragment--><h1 data-start="119" data-end="149">💳 결제 시스템 (Toss Payments 기반)</h1>
<p data-start="151" data-end="363">Cluvr의 결제 시스템은 <a data-start="166" data-end="223" class="cursor-pointer" rel="noopener" target="_new">Toss Payments</a>를 기반으로 구현되어 있으며, <strong data-start="240" data-end="262">결제 요청 → 승인 → 기록 저장</strong>의 흐름으로 구성됩니다.<br data-start="275" data-end="278">
결제 전에는 <code data-start="285" data-end="301">PendingPayment</code>에 저장하고, 결제 완료 시 <code data-start="317" data-end="329">PaymentLog</code>로 이동되며, 승인 API 호출 이후 검증 절차도 포함됩니다.</p>
<hr data-start="365" data-end="368">
<h2 data-start="370" data-end="378">1. 개요</h2>
<ul data-start="380" data-end="545">
<li data-start="380" data-end="425">
<p data-start="382" data-end="425">프론트에서 클라이언트 결제 요청 → 백엔드에서 Toss 결제 승인 API 호출</p>
</li>
<li data-start="426" data-end="448">
<p data-start="428" data-end="448">승인 성공 시 DB에 결제 로그 저장</p>
</li>
<li data-start="449" data-end="492">
<p data-start="451" data-end="492">승인 전에는 임시 보류 테이블(<code data-start="468" data-end="484">PendingPayment</code>)에 먼저 저장</p>
</li>
<li data-start="493" data-end="512">
<p data-start="495" data-end="512">실패 시 상태 업데이트 및 롤백</p>
</li>
<li data-start="513" data-end="545">
<p data-start="515" data-end="545">Toss 서버와 통신은 <code data-start="528" data-end="542">RestTemplate</code> 기반</p>
</li>
</ul>
<hr data-start="547" data-end="550">
<h2 data-start="552" data-end="569">2. 주요 도메인 및 역할</h2>
<h3 data-start="571" data-end="610">📦 PendingPayment 엔티티 (결제 전 임시 저장소)</h3>
<div class="_tableContainer_80l1q_1"><div tabindex="-1" class="_tableWrapper_80l1q_14 group flex w-fit flex-col-reverse">
컬럼 | 설명
-- | --
id | 고유 ID
orderId | 주문 번호
userId | 사용자 ID
amount | 결제 요청 금액
paymentKey | Toss 결제 키 (null 가능)
status | 상태 (PENDING / CANCELLED / TIMEOUT 등)
createdAt | 요청 시각

</div></div><!--EndFragment-->
</body>
</html>