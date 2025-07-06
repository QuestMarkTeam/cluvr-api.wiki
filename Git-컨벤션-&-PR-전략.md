> Cluvr Team 에서는 이슈 기반 브랜치 전략을 따르며, PR 시에는 반드시 `Squash Merge`를 사용합니다.



# 1. 커밋 컨벤션

```bash
Feat/#이슈번호:기능명

# 예시
Feat/#33:Board Create 구현
Fix/#42:클럽 생성 시 예외 처리
Docs/#12:README 작성
```

| 태그         | 설명               |
| ---------- | ---------------- |
| `Feat`     | 새로운 기능           |
| `Fix`      | 버그 수정            |
| `Docs`     | 문서 변경            |
| `Refactor` | 리팩토링             |
| `Test`     | 테스트 코드 작성        |
| `Chore`    | 기타 작업 (빌드, 설정 등) |
| `Build`    | 빌드 관련 설정 작업      |

---

# 2. 브랜치 네이밍

```bash
feat/#이슈번호-기능명

# 예시
feat/#24-board-crud
fix/#42-join-error
build/#4-init-setting
```

> 💡 브랜치명은 소문자, 하이픈(`-`)으로 구분

---

# 3. 이슈 템플릿

```markdown
Feat:기능명

## 예시
Feat:게시판 CRUD 구현
Fix:클럽 초대 코드 버그 수정
```

---

# 4. PR 제목 및 전략

```bash
: Feat/#이슈번호:기능명

# 예시
: Feat/#24:board-crud
```

* 반드시 `:` 붙여서 시작 → PR 리스트에서 눈에 띄게 정렬됨
* 최종 머지는 **Squash Merge** 사용

---

# 5. Git 작업 순서

## 1) 이슈 생성

* GitHub 이슈를 먼저 만들고, 해당 번호 기준으로 브랜치 생성

## 2) 브랜치 생성

```bash
git checkout -b feat/#이슈번호-기능명
```

## 3) 로컬 작업 & 커밋

```bash
git add .
git commit -m "Feat/#24:board-crud 기능 구현"
```

## 4) dev 브랜치와 동기화

```bash
# dev 최신화
git checkout dev
git pull origin dev

# 내 브랜치로 돌아와서 rebase
git checkout feat/#24-board-crud
git rebase dev
```

> ⚠ 충돌 발생 시 직접 해결 → `git add .` → `git rebase --continue`

## 5) 원격 Push

```bash
git push origin feat/#24-board-crud
```

* 오류 시 `--force` 가능하나 **꼭 팀원과 상의 후 사용!**

## 6) GitHub에서 PR 생성

* 제목은 `: Feat/#이슈번호:기능명`
* **PR은 팀원 3명 이상 승인 필요**
* 머지는 반드시 👉 **Squash Merge!!**

---

# 전체 요약

1. 이슈 생성
2. 이슈 번호 기반 브랜치 생성
3. 기능 개발 & 커밋
4. dev 브랜치 기준으로 **rebase**
5. GitHub에 PR → 제목 규칙 지키기
6. **Squash Merge**로 머지!
