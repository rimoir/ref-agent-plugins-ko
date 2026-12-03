---
name: statechart
description: "TLA+ 모델을 TLC로 검사하거나 Lean 4 증명을 검사하고 Mermaid로 그린다. TLA+는 가장 짧은 버그 경로를 보고하고, Lean 4는 쉬운 말로 쓴 보조정리 그래프, 증명 트리, 빈틈, 실패하는 단계, 네이티브 코드, 사용자 정의 공리를 보고한다. /statechart에 쓴다."
disable-model-invocation: true
---

# Statechart

TLA+ 시스템이 상태 사이를 어떻게 움직이는지, 또는 Lean 4 증명이 어떻게 이루어지는지 운영자의 말로 그린다.

## 실행

`scripts/statechart`는 Node 22.18부터 22.x까지, Node 23.6 이상, Bun 1.1.5 이상, Deno 2.0 이상 중 하나로 `scripts/statechart.ts`를 돌린다. 네이티브 Windows에서는 Node 22.18부터 22.x까지, 또는 Node 23.6 이상으로 `node --disable-warning=ExperimentalWarning <skill dir>/scripts/statechart.ts`를 실행한다. 첫 번째 위치 인자가 TLA+ 모드와 Lean 4 모드 중 하나를 고른다. 두 모드 모두 `--out DIR`은 새 폴더이거나 빈 폴더여야 한다.

### TLA+ 모델

저장소 밖 scratch 폴더에서 TLA+ 명세와 그 config를 쓰고 다음을 실행한다.

```sh
<skill dir>/scripts/statechart SPEC.tla [--config FILE] [--view FILE] [--out DIR]
```

TLA+ 첫 실행은 mise로 TLC와 Java를 설치하므로 네트워크가 필요하다. `--tactics`는 `.lean` 파일에만 쓰이고, `.tla` 입력에서는 2로 종료한다.

### Lean 4 증명

Lean `v4.34.1`에 고정된 `.lean` 파일이나 `lean-toolchain`이 없는 독립 `.lean` 파일을 대상으로 실행한다.

```sh
<skill dir>/scripts/statechart FILE.lean THEOREM [--view FILE] [--tactics] [--out DIR]
```

- `THEOREM`에는 `FILE.lean` 안의 전체 선언 이름이나, 하나로 정해지는 점 구분 접미사를 준다. unsafe 선언과 정리가 아닌 정의는 2로 종료한다.
- 차트가 checkout에 섞이지 않도록 `--out`을 저장소 밖 scratch 폴더로 지정한다. `--out`이 없으면 `FILE.lean` 옆의 `<short-theorem>-proof`에 출력한다.
- `--view FILE`은 쉬운 말로 쓴 view 모듈을 `lemmas.mmd`와 `proof.mmd`에 적용한다.
- `--tactics`는 `proof.mmd` 상자 안에 Lean tactic 줄을 그대로 보여 준다.
- `--config`는 TLA+ 명세에만 쓰이고, `.lean` 입력에서는 2로 종료한다.
- 툴체인은 `LEAN_SYSROOT`, 패키지 루트에서 본 `PATH`의 `lean`과 `lake`, `v4.34.1`로 고정한 `mise` `http:lean` 설치 순으로 찾는다. 찾은 바이너리는 모두 `v4.34.1`을 보고해야 한다. 다른 버전에 고정되어 있거나 다른 버전을 보고하면 2로 종료한다.
- Lake 패키지에서 실행하면 그 자리에서 `lake setup-file`을 부른다. `lake setup-file`은 gitignore된 `.lake/` 폴더를 쓰고, 패키지에 `lake-manifest.json`이 없으면 만들 수 있다. `.lake/`가 checkout에 섞이지 않도록 먼저 Lake 패키지를 임시 폴더로 복사한다.

## TLA+ 작업 흐름

### 명세 쓰기

- 운영자가 동의한 규칙마다 `INVARIANT`로 쓴다. 규칙은 화면, 결과, 저장된 값, 메시지를 검사할 수 있다. 규칙에 필요한 변수는 더하고, 규칙을 성립시키려고 약하게 만들지 않는다.
- `Next`는 `YouPressPlay \/ YouPressStop`처럼 action들의 논리합으로 쓴다. 그렇지 않으면 TLC가 모든 단계를 `Next`라고 부른다.
- 나가는 단계가 없는 상태는 올바른 끝 상태여도 `NoDeadlock`을 깬다. `INVARIANT`나 `PROPERTY`가 이미 `NoDeadlock`을 쓰고 있으면 규칙 이름은 `CHECK_DEADLOCK`이다. `Done == phase \in {"paid", "failed"} /\ UNCHANGED vars`처럼 끝 상태에서 아무것도 바꾸지 않는 action을 `Next`에 더하고, `step()`에서 라벨을 붙인다.

### TLA+ 차트 고르기

운영자에게 보일 상태 라벨, 화살표 라벨, 구간(phase), 색, 제목은 `--view FILE` 모듈에 넣는다. 이 모듈이 export하는 `state(vars)`가 차트 형태를 정한다.

- 문자열이면 평평한 차트를 그린다: `export const state = (v) => (v.paid ? "Paid" : "Paying");`
- 배열이면 부모 상태를 그린다: `export const state = (v) => v.main.split(".");`
- 객체면 키마다 병렬 region을 하나씩 그린다: `export const state = (v) => ({ Playback: v.playback, Volume: v.volume });`

상태 라벨에는 "Paying"이나 "Lease held, write pending"처럼 운영자가 보거나 신경 쓰는 것을 변수 이름 없이 붙인다. `vars`에서 TLA+ 시퀀스는 키가 1부터 시작하는 객체라서 `v.pc[1]`이 `pc[1]`이다. 집합은 배열이다.

`step(action, from, to)`를 export하면 TLC action 이름과 단계 전후의 `vars`로 화살표 라벨을 붙인다. 라벨에는 "you press play"나 "the connect fails"처럼 운영자가 보는 일을 코드나 TLA+ action 이름 없이 쓴다. 두 action이 차트에서 같은 전이를 만들면 같은 라벨을 붙여 화살표 하나를 함께 쓰게 한다.

단계에 조건이 필요하면 `you press play [while the file loads]`처럼 라벨 끝에 그 조건을 운영자의 말로 대괄호에 넣는다. region 차트에서는 다른 region에 걸린 조건을 대괄호로 쓰지 않는다. 명령이 `[when Offline]`처럼 다른 region의 조건을 알아서 붙이고, 직접 쓴 대괄호는 그 조건을 덮어쓴다. 라벨에 보이지 않는 값이 도착 상태를 정하면 "the roster read fails"처럼 그 결과를 라벨에 밝힌다.

view는 선택 속성 세 가지도 export할 수 있다.

- `group(vars)`는 구간 이름을 돌려준다. 차트 상태 뒤의 모델 상태들이 서로 다른 그룹에 속하면 그 차트 상태에는 색이 없다.
- `colors`는 그룹 이름마다 `blue`, `orange`, `purple`, `yellow`, `teal`, `tan`, `pink` 중 하나를 짝짓는다.
- `title`은 차트 제목을 정한다.

`state()`, `group()`, `step()`은 인자에만 의존하게 만든다. 명령은 모델 상태마다 `state()`와 `group()`을 많아야 한 번, 단계마다 `step()`을 많아야 한 번 부르고, 그 답을 차트와 `report.md`에 함께 쓴다.

차트는 한 상태 라벨 안에 머무는 단계를 그리지 않는다. 운영자가 그런 단계를 봐야 하면 라벨을 쪼갠다.

화살표는 20개 이하를 목표로 한다. 먼저 `state()` 라벨을 더 거칠게 만든다. 똑같이 동작하는 값은 합치고, 돌아와도 아무것도 바꾸지 않는 진행 중인 호출처럼 운영자에게 필요 없는 세부는 뺀다. 버그 경로의 상태와 표시는 모두 남긴다. `breaks` 상태를 `mayBreak`로 바꾸거나 서로 다른 규칙을 깨는 상태를 합치지 않는다. 그래도 차트가 붐비면 모든 상태에 있는 리셋이나 겹치는 화살표처럼 필요 없는 단계에서 `step()`이 `null`을 돌려주게 한다. 단계를 숨길 때는 네 가지 규칙을 지킨다.

- 차트 상태는 모두 시작 상태에서 화살표로 닿을 수 있게 둔다.
- 모델에서 나가는 단계가 있는 차트 상태에는 나가는 화살표를 적어도 하나 남긴다.
- 화살표 하나의 단계는 모두 숨기거나 하나도 숨기지 않는다. 그래야 그 화살표의 조건이 좁아지지 않는다.
- 넘길 때 숨긴 단계를 나열한다.

### TLA+ 보고서 읽기

- 상태 뒤의 모델 상태가 모두 규칙을 깨면 그 상태에 `breaks`가 붙고, 일부만 깨면 `mayBreak`가 붙는다. Legend는 표시마다 깨진 규칙을 나열하고 여러 규칙을 표시 하나에 합치므로, 넘길 때 어느 상태가 어느 규칙을 깨는지 말한다. region 차트에서는 어떤 상태를 포함하는 region 상태 조합이 모두 규칙을 깰 수 있을 때 그 상태에 표시가 붙는다. 어떤 조합이 규칙을 깰 수 있는데 그 조합의 어느 상태에도 표시가 없으면 그 조합의 상태마다 표시가 붙는다.
- TLC는 규칙을 깨는 상태를 지나서도 탐색하므로, 차트에는 버그 뒤의 상태도 들어가고 한도가 없는 모델은 끝없이 돌 수 있다. 상수를 작게 두거나 `CONSTRAINT`를 더한다.
- `VIEW`나 `SYMMETRY`가 있으면 TLC는 같다고 보는 상태들을 대표 하나로 합친다. 화살표가 단계가 실제로 닿은 상태가 아니라 그 대표를 가리킬 수 있고, 그럴 때는 `report.md`가 알려 준다.
- TLC는 `CONSTRAINT`나 `ACTION_CONSTRAINT` 너머의 상태에서 규칙을 검사하지만, 그 상태를 탐색하거나 교착을 검사하지는 않는다. 차트는 가장 짧은 버그 경로가 한도 너머의 상태에서 끝날 때만 그 상태를 그리고, `report.md`가 그 경로를 알려 준다. TLC는 `ACTION_CONSTRAINT`가 막은 단계 뒤에도 규칙을 검사한다. 다음 상태에 다른 경로로 닿는 경우도 마찬가지다. 차트는 가장 짧은 버그 경로가 막힌 단계로 끝날 때만 그 단계를 그린다.
- 명령은 config를 쓰인 그대로 두고 worker 하나로 TLC를 돌린다. 규칙이 깨지면 그 규칙을 빼고, 깨지는 규칙이 없을 때까지 TLC를 다시 돌린다. 첫 번째로 깨진 뒤의 재실행은 서로 다른 상태 100,000개에서 멈춘다. 재실행이 그 한도에 닿거나 오류로 멈추면 `report.md`는 건너뛴 규칙을 "Rules not checked" 아래에 나열하고, 차트는 그 규칙들을 표시하지 않는다. 그 규칙들은 성립할 수도 깨질 수도 있다. 검사하려면 깨지는 규칙을 config에서 빼거나 모델을 작게 만든다. 한도를 거는 모듈이 TLC의 변수 순서를 바꾸므로 `PROPERTY` 재실행은 다른 반례를 돌려줄 수 있다.
- `tlc.out`에는 쓰인 그대로의 config로 TLC가 출력한 내용이 담긴다. 깨지는 규칙의 버그 경로가 차트에서 빠지면 `tlc-RULE.out`에 그 규칙을 찾은 실행의 출력이 담긴다. Java가 `-XX:+UseParallelGC`로 돌고 TLC가 첫 경고를 되풀이하면, TLC가 `-tool` 출력에서 중복을 빼므로 `tlc.out`에는 그 경고가 한 번만 남는다.

## Lean 4 작업 흐름

한 번 실행하면 `FILE.lean`을 한 번 elaborate하고 `--out`에 파일을 많아야 네 개 쓴다.

- `lemmas.mmd`는 정리의 의존 관계를 `flowchart TD`로 그리고, 노드는 60개까지다. 보조정리마다 단어나 절 경계에서 자른 docstring 요약을 짧은 이름 위에 먼저 보여 주고, 범례에는 `Arrows mean uses`가 적힌다. 실선 엣지는 컴파일러 보조 선언만 거쳐 간다. 점선 `via def` 엣지는 사용자 정의, opaque, inductive를 거쳐 간다. 굵은 엣지는 증명되지 않은 가장 짧은 경로를 따라간다.
- `proof.mmd`는 정리에 tactic 단계가 있으면 증명 트리를 `flowchart TD`로 그리고, 블록은 40개까지다. 상자는 타입과 binder 앞부분을 빼고, 중첩된 분기에서 되풀이되는 `mp.` 같은 부모 접두사를 지운다. 표준 Lean case 태그 `mp`, `mpr`, `inl`, `inr`, `zero`, `succ`, `nil`, `cons`, `true`, `false`는 쉬운 영어로 옮긴다. `--tactics`가 없으면 상자는 tactic 스크립트 원문을 빼고 주장, 새 지역 가정, 호출한 보조정리, 결과를 보여 준다. 결과는 `Proven`, `Unproven gap (sorry)`, `Failing step`, `Open goal`, `Depends on unproven gap` 중 하나다.
- `report.md`는 감사 판정, 증명되지 않은 가장 짧은 경로, 전체 공리 목록, 블록마다 자르지 않은 가설과 목표와 tactic 스크립트, 보조정리 명제, 대상 정리로 범위를 좁힌 Lean 진단을 나열한다.
- `facts.json`은 `scripts/lean/Extract.lean`이 낸 `format: 1` JSON을 담는다.

### Lean 4 view 쓰기

쉬운 말로 쓴 제목, 주장 요약, 그룹 이름, 분기 설명은 `--view FILE` 모듈에 넣는다.

- `title`은 문자열이거나 `{ lemmas?: string, proof?: string }`이다.
- `lemma(info)`는 쉬운 말 문자열, `{ label, group?, hide? }`, 문제없는 보조정리를 숨기는 `null`, `undefined` 중 하나를 돌려준다.
- `group(info)`는 모듈 이름 원문을 대신할 쉬운 말 subgraph 제목, `null`, `undefined` 중 하나를 돌려준다.
- `branch(info)`는 증명 트리 노드에 붙일 쉬운 말 문자열이나 `{ label, detail? }`을 돌려준다. `info`에는 `"root"`, `"root.0"` 같은 안정된 `id` 값과 함께 `goal`, `newHyps`, `tactics`, `lemmas`, `status`, `caseTag`, `rawCaseTag`, `depth`, `isRoot`, `isLeaf`, `times`가 들어 있다. 목표가 서로 다른 분기를 접어 `times > 1`이 되면 `info.goal`은 `""`이고 `info.newHyps`는 비어 있다.
- `caseLabel(tag, info)`는 갈라진 분기에 붙일 쉬운 말 엣지 라벨이나 `undefined`를 돌려준다.

컴파일러는 건전성 규칙 세 가지를 강제한다.

- view는 대상 정리, `sorry`나 실패하는 단계가 있는 노드, 사용자 정의 공리, 네이티브 계산 노드, 증명되지 않은 빈틈이나 공리에 기대는 보조정리를 절대 숨길 수 없다. view가 이 중 하나를 숨기려 하면 명령은 2로 종료한다.
- view는 신뢰 클래스를 바꾸거나 증명되지 않은 분기를 초록색으로 바꿀 수 없다. 상태 클래스, 빨간색이나 호박색 도형, 굵은 엣지, 신뢰 배지는 언제나 Lean에서 뽑은 사실에서 나온다.
- view가 문제없는 보조정리를 숨기면 컴파일러는 그 보조정리를 건너 전이 의존 엣지를 잇고, `checkAxioms`가 여전히 `Lean.collectAxioms`와 맞도록 공리를 모두 보존하고, 숨긴 개수를 차트 범례와 `report.md`에 기록한다.

### 종료 코드와 신뢰 경계

- 종료 코드 `0`은 증명이 닫혔고 공리는 많아야 `propext`, `Classical.choice`, `Quot.sound`만 쓴다는 뜻이다.
- 종료 코드 `1`은 감사에서 걸린 것이 있다는 뜻이다. `sorry`, 대상 정리의 실패하는 단계, 열린 목표, `native_decide`나 `Lean.ofReduceBool` 같은 검사되지 않은 네이티브 코드, 사용자 정의 공리가 그것이다.
- 종료 코드 `2`는 잘못된 인자, 잘못된 `--view` export나 건전성 위반, 지원하지 않는 Lean 고정 버전, `module` 헤더가 있는 파일, 없거나 모호한 정리, `checkAxioms`나 `checkTree` 불변식 실패를 뜻한다.
- 종료 코드 `130`이나 `143`은 `SIGINT`나 `SIGTERM`이 실행을 멈추고 worker 프로세스 그룹을 죽였으며 아무것도 쓰지 않았다는 뜻이다.

tactic 추출은 패키지 코드를 elaborate하므로, Lean 차트는 증명을 설명할 뿐 독립 빌드나 공리 검증 관문을 대신하지 않는다.

## 차트 보여 주기

차트는 `mermaid` 코드 블록으로 보여 준다. TLA+는 `chart.mmd`를 보여 준다. Lean 4는 `lemmas.mmd`를 먼저 보여 주고, 더 들여다볼 때 쓰도록 `proof.mmd`를 덧붙인다.

TLA+ 차트의 예산은 상태 500개이고, 쓰인 그대로의 config로 TLC가 센다. 상태가 500개를 넘으면 명령은 버그 경로만 그리고, 깨지는 규칙이 없으면 `chart.mmd`를 쓰지 않는다. 그래도 규칙은 모두 검사하고, `report.md`는 상태 수와 버그 경로를 모두 알려 준다. 전체 그래프를 그리려면 모델을 작게 만든다.

운영자가 이미지를 원하거나 차트가 너무 커서 텍스트로 읽을 수 없으면 `references/render.md`를 따라 Pele로 렌더한다. 운영자가 요청하지 않는 한 다른 렌더러를 쓰지 않는다.

## 넘기기

운영자에게 차트마다 차트와 그 Mermaid 텍스트를 주고, 새 `--out` 폴더로 파일을 다시 만드는 명령을 준다.

- TLA+는 버그마다 한 줄씩 규칙, 운영자가 그 규칙을 말한 문장, `report.md`가 번호 매긴 경로를 더한다. 모델이 빠뜨린 것과 `--view`가 숨긴 단계를 밝힌다.
- Lean 4는 쉬운 말로 쓴 보조정리 차트 `lemmas.mmd`를 앞세우고, 더 들여다볼 때 쓰도록 `proof.mmd`를 함께 준다. `report.md`에서 증명되지 않은 경로와 종료 판정을 옮겨 나열하고, `--view`가 숨긴 보조정리를 밝힌다.

TLA+ 모델이 코드를 설명하면 버그 경로마다 실제 코드에서 테스트나 라이브 재현으로 다시 돌린다. action 하나에 한 단계씩이다. 버그가 일어나지 않으면 아니라고 증명할 때까지 모델이 틀렸다고 본다.
