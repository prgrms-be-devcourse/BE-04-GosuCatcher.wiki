# Git Convention
## 브랜치명과 PR 제목에 jira 티켓번호을 일치시킵니다
## Prefix
- `main` : delveop 브랜치에서 모든 작업이 완료된 작업물이 저장되는 공간 
- `develop` : default 브랜치로써, feature 브랜치에서 구현된 기능들이 merge될 브랜치 (스프린트 종료 및 회고 시점에 feature → develop merge)
  - 급하게 해결 해야하는 버그 및 기능의 경우 해당 브랜치에 prefix로 hotfix: XXX로 바로 올립니다.
- `feature` : 기능을 개발하는 브랜치, 이슈별/작업별로 브랜치를 생성하여 기능을 개발합니다.

```
💡 <Prefix>/<Jira-이슈번호>

develop/v1.0.0
feature/1XX
```
### Jira Issue

- 작업 시작 전 Jira Number 생성이 선행되어야 합니다. Number를 참조하여 Branch Name과 Commit Message를 작성합니다.
- 커밋 메세지는 prefix로 메세지 컨벤션을 붙인 후, 메세지 말미에 브랜치 넘버를 적습니다.

### Commit

```
✅ feat : 새로운 기능의 추가

fix : 버그 수정

chore : 빌드 업무 수정, 패키지 매니저 수정 (.gitignore 수정 같은 경우)

docs : 문서 수정

style : 스타일 관련 기능 (코드 포맷팅, 세미콜론 누락, 코드 자체의 변경이 없는 경우)

refactor : 코드 리팩토링

hotfix : 바로 수정되어야 하는 기능 및 버그 해결시

test : 테스트 관련 코드
```

- Commit 제목
    
    ```java
    // 예시 입니다.
    
    feat : 로그인 기능 추가 (GS-100)

    ```
 
- 제목 행 끝에 마침표를 넣지 않습니다.
- 제목 행을 명사형으로 간단하게 작성합니다. (ex: feat : 회원 가입 구현)
- 본문 내용은 하이픈(-)으로 구분하여 적습니다.

### PR

- PR 제목 : [Jira 이슈번호] 간략한 제목
- 자동적용 되는 template 따라서 본문을 작성해주세요.
- 가능하면 PR 본문에 [Jira 티켓](링크)도 달아주세요.
- 본문 내용에는 PR을 처음 보는 사람도 이해하기 쉽도록 변경 사항 등을 하이픈(-)으로 구분하여 적어주세요.
    - 문장 형식으로 적더라도 하이픈으로 구분해주세요.
- 리뷰어는 팀원 모두를 설정해주세요.
- 페어 프로그래밍을 한 경우 `Assignees`에 함께 지정해줍니다.
- merge는 모든 리뷰어의 approve가 필요합니다.
### PR 예시
<img width="647" alt="image" src="https://github.com/prgrms-be-devcourse/BE-04-GosuCatcher/assets/97447334/a1033062-573e-41dc-930b-910bd8d67fed">
<img width="616" alt="image" src="https://github.com/prgrms-be-devcourse/BE-04-GosuCatcher/assets/97447334/530a4989-e272-4d56-8eef-78471bcfd68f">

### 코드리뷰 및 Merge
- PR의 코드상 팀 컨벤션에 어긋나는 경우 or 더 좋은 방향이 있다고 생각이 들면 성실하게 질문 및 답변을 합니다.
- Merge는 3명 이상이 approve시 Merge합니다. 
  - Conflict가 날 경우 최대한 팀원들과 이야기하며 신중하게 코드를 수정합니다. 