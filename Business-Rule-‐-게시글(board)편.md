
# 📌게시글(board) 생성
## ✅ 요청 정보
- Method: POST
- URL: {{공통URL}}/api/boards
- Authorization: Bearer Token

## 📥 Request Body
```
{
    "title": "백설공주 이야기",
    "content": "Grimm Brothers 255",
    "boardType": "QUESTION",
    "category": "DEVELOPMENT",
    "clover": 10
}
```

## 📤 Reponse Body
{
    "data": 4,
    "result": {
        "status": 201,
        "code": null,
        "message": "요청 처리 성공",
        "timestamp": "2025-06-15T22:38:25"
    }
}


## Business Flow

  A[요청 수신 (POST /api/boards)] --> B[JWT 인증 필터 → 토큰 검증];
  B --> C[SecurityContextHolder에서 사용자 식별 (sub 추출)];
  C --> D[Controller: createBoard() 호출];
  D --> E[AOP: 트랜잭션 적용 및 GEM 로깅];
  E --> F[Service: createBoard() 실행];
  F --> G[유저 정보 조회];
  G --> H[Board 엔티티 생성 및 DB 저장];
  H --> I[생성된 게시글 ID 반환];
