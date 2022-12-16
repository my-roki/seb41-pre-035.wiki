## Issue
### Rule
- 라벨과 프로젝트를 지정해야합니다.

### template
- title 
  ```java
  [scope] title
  // scope: 해당 이슈와 관련된 도메인
  // title: 작업에 대한 요약
  ```
- body
  ```
  ### 하고자 하는 작업이 무엇인가요?
  ex) Todo 생성 기능

  ### 해당 기능을 구현하기 위해 할 일이 무엇인가요?
  1. [ ] Job1
  2. [ ] Job2
  3. [ ] Job3

  ### 예상 작업 시간
  ex) 1h, 3d
  ```

## Pull request
```
## 개요

## 작업사항

## 변경사항 (존재한다면)

## 기타
```

## Commit
### Rule
- 하나의 커밋은 되도록 티켓(Issue)의 작업으로 합니다.

### Template
- `[#issue-no] tag(scope): summary`
  - tag: tag에 대한 설명은 하단 테이블을 참조하세요.
  - scope: 해당 커밋으로 변경될 범위를 기입합니다.
    > 관련된 도메인 또는 컴포넌트 단위.  
    > ex. `member`, `auth`, `board/question`, `board/community`
  - summary: 어떤 내용을 수정하는지 간략하지만 확실히 알 수 있도록 한글로 기입합니다.
  - issue number: 해당 커밋과 관련된 이슈의 번호를 첨부합니다.

- 예시
  ```text
  [#23] feat(auth): 구글 OAuth2를 통한 비회원 회원가입 기능 구현
  [#24] design(board/question): 질문게시판 게시글 제목 및 본문 간격 조정
    ```
### tag
| tag | description |
| ---  | --- |
| feat | 새로운 기능 추가 |
| design | CSS 등 사용자 UI |
| fix | 버그 수정 |
| refact | 코드 리펙터링 (변수명 변경, 세미 콜론 추가 등 단순한 변경 포함) |
| test | 테스트와 관련된 코드 |
| docs | 문서 또는 주석 (spring doc, md 파일 등) |
| build | 빌드 또는 외부 의존성 (npm, gradle) |
| chore | 기타 사항 |
| deploy | 통합 및 배포와 관련된 작업 |