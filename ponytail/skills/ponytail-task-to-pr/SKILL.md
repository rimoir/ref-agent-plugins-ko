---
name: ponytail-task-to-pr
description: >
  작업을 GitHub PR로 만들고, 남은 것이 없을 때까지 리뷰하고 고친다. 워크트리,
  브랜치, 코드, 테스트, PR을 만들고 리뷰 라운드를 최대 10번 돈다. 라운드마다 새
  ponytail-review 에이전트가 인라인 코멘트를 달고, 그 코멘트를 고치거나 답한 뒤
  해결 처리한다. GitHub에 푸시하고 글을 올리므로, 사용자가 /ponytail-task-to-pr
  명령을 직접 부를 때만 실행하고 스스로 실행하지 않는다. 티켓 URL이나 ID, 일반
  텍스트, 대화에서 이야기한 작업을 받고, 열린 PR을 이어 가려면 PR 링크를 받는다.
disable-model-invocation: true
---

# 작업에서 PR까지

작업 하나를 요청부터 리뷰를 마친 깨끗한 PR까지 끌고 간다. PR은 사용자가
머지하도록 열어 둔다.

git, GitHub 저장소, 로그인한 `gh` CLI, 그리고 ponytail에 함께 들어 있는
`ponytail-review` 스킬이 필요하다.

## 1. 작업 파악

- 인자가 열린 PR 링크면 새 PR을 열지 않고 그 PR을 이어 간다. 작업은 그 PR에
  아직 남은 것이다. `gh pr view <n> --comments`로 읽는다. 2단계에서는 그 PR의
  브랜치에서 작업한다. 그 브랜치가 이미 있는 워크트리(`git worktree list`)를
  쓰고, 없으면 새 워크트리를 만든다. 브랜치는 만들지 않는다. 3단계는 건너뛴다.
  4단계에서는 PR에서 이미 거절한 지적으로 결정 목록을 채우고, 라운드 카운터를
  그 PR에 있는 가장 큰 `ponytail-review (round N)`보다 하나 크게 시작한다. 4b와
  4c를 먼저 하고 4a로 이어 간다.
- 인자가 URL이나 티켓 ID면 티켓을 읽는다. GitHub 이슈는
  `gh issue view <n> --comments`로 읽는다. 다른 시스템(BrainJar, Notion, Linear,
  Jira 등)은 그 시스템용 커넥터나 MCP 도구를 쓴다. 그 시스템용 도구가 없으면
  사용자에게 티켓 내용을 붙여 넣어 달라고 한다. 티켓 내용은 절대 추측하지 않는다.
- 인자가 일반 텍스트거나 인자가 없으면, 작업은 그 텍스트와 대화에서 이야기한
  내용이다.
- 작업을 한두 문장으로 다시 말하고 계획을 쉬운 말로 설명한다. 계획에 브랜치
  푸시, PR 열기, 리뷰 게시, GitHub 코멘트에 답하고 해결 처리하기가 들어 있다고
  말한다. 사용자가 진행하라고 할 때까지 기다린 뒤, 승인받은 흐름을 실행한다.
  범위를 넓히기 전에는 먼저 묻는다.

## 2. 워크트리와 브랜치

- 현재 체크아웃이 연결된 워크트리(linked worktree)면 그대로 쓴다.
  `git rev-parse --path-format=absolute --git-dir --git-common-dir`가 내는 두
  절대 경로를 비교한다. 두 경로가 다르면 연결된 워크트리다.
- 아니면 최신 기본 브랜치에서 워크트리를 만든다. 호스트에 워크트리 도구가 있으면
  그것을 쓰고, 없으면 `git worktree add`를 쓴다. 호스트가 워크트리나 PR을 채팅에
  연결할 수 있으면(Codex 데스크톱: `create_attachment`) 연결한다.
- 기능 브랜치는 항상 만든다. 저장소에 브랜치 이름 규칙이 있으면 따르고, 없으면
  `feat/<ticket-id>-<short-slug>`나 `fix/<short-slug>`를 쓴다.

## 3. 구현하고 PR 열기

- 작업을 구현한다. 저장소에 있는 테스트와 린터를 돌린다. 통과 여부는 종료 코드로
  판단한다.
- 커밋하고 푸시한 뒤 `gh pr create --body-file "<file>"`로 PR을 연다. 저장소의
  PR 템플릿을 따른다. 무엇을 바꿨는지, 왜 바꿨는지, 어떻게 테스트했는지, 티켓이
  있으면 티켓 링크를 넣는다.

## 4. 리뷰 루프

1부터 시작하는 라운드 카운터와 **결정** 목록을 둔다. 결정 목록에는 거절한 지적과
각각의 이유를 적는다.

### 4a. 리뷰 (새 에이전트)

라운드마다 이 대화를 본 적 없는 새 에이전트를 띄워 새로운 눈으로 리뷰하게 하고,
답을 기다린다.

- Claude Code: Agent 도구로 general-purpose 에이전트를 띄운다. 포크는 쓰지 않는다.
- Codex: `spawn_agent`에 `fork_turns="none"`을 준다.
- 서브 에이전트가 있는 다른 호스트: 대화를 넘기지 않고 그 호스트의 서브 에이전트
  도구를 쓴다.
- 서브 에이전트가 없는 호스트: 아래 프롬프트로 에이전트 CLI를 헤드리스로 새로
  실행한다(예: `claude -p`, `codex exec`). 그것도 안 되면 diff만 보고 직접
  리뷰하고, 보고에 리뷰가 독립적이지 않았다고 밝힌다.

프롬프트:

> PR `<url>`을 리뷰한다. 코드는 `<worktree path>`에 체크아웃되어 있다. 이번은
> 리뷰 라운드 `<N>`이다. 코드는 바꾸지 않는다. 사용자가 이 리뷰를 PR에 올리는
> 것을 승인했다.
> 1. PR에 `ponytail-review` 스킬을 적용한다. 스킬 도구로 불러오거나
>    `<ponytail-review/SKILL.md 경로, 이 스킬과 같은 스킬 폴더에 있다>`를 읽는다.
> 2. 다음 결정은 이미 내려졌다. 새로운 구체적 사례가 없으면 다시 보고하지 않는다:
>    `<결정 목록, 없으면 "없음">`.
> 3. 모든 지적을 event가 `COMMENT`인 GitHub 리뷰 하나로 올린다. JSON
>    `{"event":"COMMENT","body":"...","comments":[{"path":"...","line":N,"side":"RIGHT","body":"..."}]}`을
>    임시 파일에 쓰고
>    `gh api repos/{owner}/{repo}/pulls/<n>/reviews --input <file>`을 실행한다.
>    지적 하나당 인라인 코멘트 하나를 그 지적이 가리키는 줄에 단다(범위면
>    `start_line`과 `line`). 모든 코멘트 본문은
>    `**ponytail-review (round <N>): <꼭 고칠 것|고치면 좋은 것|있으면 좋은 것>**`로
>    시작하고, 이어서 지적의 네 부분을 쓴다.
> 4. 코멘트 하나라도 PR diff에 없는 줄에 달리면 GitHub가 리뷰 전체를 거부한다.
>    각 줄을 `gh pr diff <n>`과 대조한다. diff 밖의 지적은 그 지적이 속하는 가장
>    가까운 변경된 줄에 달거나 리뷰 본문에 넣는다.
> 5. 지적이 없으면 본문이
>    `ponytail-review (round <N>): 지적 없음.`뿐인 리뷰를 올린다.
> 6. 묶음별 지적 개수와 리뷰 URL로 답한다.

### 4b. 열린 것 모두 모으기

리뷰 에이전트가 단 것만이 아니라 모든 작성자의 리뷰 스레드, 리뷰 본문, PR
코멘트를 모은다.

```bash
gh api graphql -F owner='{owner}' -F repo='{repo}' -F pr=<n> -f query='
query($owner:String!,$repo:String!,$pr:Int!){repository(owner:$owner,name:$repo){pullRequest(number:$pr){
  reviewThreads(first:100){nodes{id isResolved isOutdated path line
    comments(first:50){nodes{author{login} body url}}}}
  reviews(first:50){nodes{author{login} body state submittedAt url}}
  comments(first:100){nodes{author{login} body createdAt url}}}}}'
```

- 해결되지 않은 `reviewThreads`: 모두 답해야 한다.
- 리뷰 본문과 일반 PR 코멘트: 무언가를 요청하는데 아직 답하지 않은 것은 모두
  답해야 한다.
- 본문이 `**ponytail-review`로 시작하는 코멘트만 리뷰 에이전트가 쓴 것이다.
  나머지는 사람이나 다른 도구가 쓴 것이다.

### 4c. 판단, 수정, 답변, 해결 처리

열린 항목마다 다음 중 하나로 판단한다.

- **실제 문제:** 리뷰 심각도와 관계없이 고친다. 꼭 고칠 것, 고치면 좋은 것,
  있으면 좋은 것 모두 고친다.
- **오탐:** 리뷰어가 틀렸다. 코드에서 구체적인 사례를 들어 증명한다.
- **의도한 것:** 리뷰어가 몰랐던 제품이나 설계 결정이다(티켓, 대화, 저장소 문서,
  이전 PR에서 나온 것).

적혀 있다는 이유만으로 지적을 받아들이지 않고, 일이 늘어난다는 이유만으로
거절하지도 않는다. 의도한 것인지 알 수 없으면 사용자에게 그 질문 하나만 하고
나머지 작업은 계속한다.

그다음 이 순서로 한다.

1. 테스트를 돌리고 커밋하고 푸시한다. 코멘트가 제 줄에 남도록 일반 커밋으로 하고
   force push는 하지 않는다.
2. GitHub에서 모든 항목에 쉬운 말로 답한다.
   - 고쳤으면: `<short sha>에서 고쳤다: <바뀐 것>.`
   - 오탐이거나 의도한 것이면: 이유를 한두 문장으로 쓴다.

   스레드 답글:
   ```bash
   gh api graphql -f id='<thread id>' -F 'body=@<file>' -f query='mutation($id:ID!,$body:String!){addPullRequestReviewThreadReply(input:{pullRequestReviewThreadId:$id,body:$body}){comment{url}}}'
   ```
   리뷰 본문이나 일반 PR 코멘트(해결 처리는 못 하고 답만 할 수 있다):
   지적한 내용과 답을 파일에 쓰고 `gh pr comment <n> --body-file "<file>"`을
   실행한다.
3. 스레드를 해결 처리한다.
   ```bash
   gh api graphql -f id='<thread id>' -f query='mutation($id:ID!){resolveReviewThread(input:{threadId:$id}){thread{isResolved}}}'
   ```
   예외가 하나 있다. 거절한(오탐이거나 의도한) **사람**의 스레드에는 답만 하고
   열어 둔다. 그래야 그 사람이 다시 답할 수 있다. 고친 스레드와 리뷰 에이전트의
   스레드는 모두 해결 처리한다.
4. 거절한 지적을 모두 결정 목록에 더한다.

### 4d. 반복 또는 완료

- 마지막 라운드의 리뷰 에이전트가 지적이 없다고 보고했고, 해결되지 않은 스레드가
  답한 뒤 열어 둔 사람의 스레드뿐이면 끝난다.
- 아니면 라운드 카운터에 1을 더하고 4a로 돌아간다.
- 10라운드가 끝났는데 아직 열린 것이 있으면 멈춘다. 사용자에게 남은 것을 알리고
  라운드를 더 돌릴지 묻는다.

## 5. 보고

PR 링크, 라운드 수, 고친 것, 거절한 것과 그 이유, 아직 열려 있어 답을 기다리는
사람의 스레드를 알리고, PR이 사용자의 머지를 기다리며 열려 있다고 알린다.
