# Branch
브랜치|역할|규칙
-|-|-
main|운영 환경|삭제하지 않는다.
develop|개발 환경|최신 main 브랜치에서 만든다.
feature|기능 개발| 최신 develop 브랜치에서 만든다. develop 브랜치에 머지하면 삭제한다.
fix|버그 수정|최신 develop 브랜치에서 만든다. develop 브랜치에 머지하면 삭제한다.
refactor|리팩토링|최신 develop 브랜치에서 만든다. develop 브랜치에 머지하면 삭제한다.

# Issue

# Commit
### 타입
- `feat` 새로운 기능 추가
- `fix` 버그 수정
- `refactor` 코드 리팩토링
- `docs` 문서 관련
- `test` 테스트 추가 및 수정
- `etc` 그 외
### 규칙
- `feature` or `fix` 브랜치는 [타입]/[이슈코드] 포맷으로 생성한다.

# PR