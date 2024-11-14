## Commit
- 커밋 메시지는 type, subject, body(선택), footer(선택)로 구성되어야 합니다.

### Type
- feat: A new feature or enhancement added to the codebase.
- fix: A bug fix or correction to resolve an issue.
- docs: Documentation changes or updates.
- refactor: Code refactoring without adding new features or fixing bugs.
- test: Addition or modification of test cases.
- chore: Other changes not directly affecting the code (e.g., build scripts, dependencies).

### 템플릿
```
type: subject

- [body]

[#이슈번호]
```

### 예시

```
feat: 로그인 기능 추가

#1
```

<br>

## Issue
- 제목은 완전한 문장 형태로 작성하지 않으며, 현재형을 사용하세요.
- Assignee와 Label을 설정하세요.
- 이슈를 삭제하는 것 대신, close 함으로써 아카이빙 하세요.

<br>

## Pull Request
- 제목은 완전한 문장 형태로 작성하지 않으며, 현재형을 사용하세요.
- Reviewers, Assignee, Label을 설정하세요.
- Reviwer로는 본인을 제외한 팀원을, Assignee로는 본인을 추가하세요.

<br>

## Branch Strategy
- GitHub-Flow 기반의 브랜치 전략을 사용합니다.

브랜치명 | 구분 | 설명
-- | -- | --
main | 메인 | 배포를 위한 브랜치
feat | 보조 | 기능 단위 개발 브랜치
refactor | 보조 | 리팩토링을 위한 브랜치
fix | 보조 | 오류 해결을 위한 브랜치
chore | 보조 | 기타 작업을 위한 브랜치
docs | 보조 | 문서 작업을 위한 브랜치