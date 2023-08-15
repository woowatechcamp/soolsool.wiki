## Branch convention

아래 항목에 없는 내용은 [우린 Git-flow를 사용하고 있어요 - 우아한기술블로그](https://techblog.woowahan.com/2553)를 참고한다.

### branch 제약 사항

사용할 수 있는 branch는 다음과 같다.

* master : 제품으로 출시될 수 있는 브랜치
* develop : 다음 출시 버전을 개발하는 브랜치
* feature : 기능을 개발하는 브랜치
* release : 이번 출시 버전을 준비하는 브랜치
* hotfix : 출시 버전에서 발생한 버그를 수정 하는 브랜치

## Commit convention

아래 항목에 없는 내용은 [angular/CONTRIBUTING.md](https://github.com/angular/angular/blob/main/CONTRIBUTING.md#type)를
참고한다.

### commit 단위

* 관련된 코드끼리 나누어 commit한다.
* 불필요한 commit은 지양한다.
* 단위가 너무 크거나 작아서는 안된다.

### commit message 형식

commit message는 다음과 같이 tag와 message로 구성해야한다.

```
feat: 기능 추가
```

### tag 제약 사항

사용할 수 있는 tag는 다음과 같다.

* build: 의존성과 같은 프로젝트 빌드 변경
* ci: CI 변경
* docs: 문서 변경
* feat: 새로운 기능 추가
* fix: 버그 수정
* perf: 성능 향상
* refactor: feat, fix가 아닌 코드 변경 사항
* test: 테스트 변경 사항

### message 제약 사항

* 최대 72자 이내로 작성한다.
* why-what 패턴으로 상세히 작성한다.

