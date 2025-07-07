1. 개요
Board는 사용자가 질문(Question) 또는 자유(CHITCHAT) 형태로 작성한 게시글을 관리하는 도메인입니다. 게시글은 카테고리, 삭제 여부, 채택 여부 등의 조건을 기반으로 조회 및 관리를 수행하며, 조회 수는 Redis를 활용하여 성능과 확장성을 고려해 관리됩니다. QueryDSL을 사용해 유지보수성과 가독성을 높였으며, 인덱스를 통해 조회 성능을 최적화하였습니다.


<html><head></head><body>
컬럼 | 설명
-- | --
id | 게시글 고유 ID (auto increment)
user | 게시글 작성자 (User 엔티티와 다대일 관계)
boardType | 게시판 유형 (질문 or 자유)
category | 게시글 분류 (예: DEVELOPMENT)
title | 게시글 제목
content | 게시글 내용
isSelected | 질문 게시판에서 답변 채택 여부
clover | 게시글 작성 시 사용자가 지불한 클로버 수
isDeleted | 삭제 여부 (Soft delete용)
viewCount | 조회 수 (초기값 0)

</body></html>