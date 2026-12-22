---
date created: 2026-04-18
date modified: 2026-12-23
tags: [worklog]
description: 작업의 계층 구조와 다음 작업 포인터
---

# 작업 트리

> 작업의 계층 구조와 다음 작업 포인터. 노드 유형, 표기, 갱신 규칙, 삭제 규칙은 [task-tree.md](AGENTS/epistemic-rules/task-tree.md)에 있다.

- [/] 스캐폴드 95164db(지침을 훅, 스크립트, 스킬로 옮긴 판)를 흡수한다
  - 설명: 기준점은 8d2e2c6이다. upstream 머지로 흡수하고, 고유 규범과 이 레포의 정식 규약이 인용한 상류 문서와 절을 새 문언에 맞춘다.
  - 브랜치: chore/261223-upstream-95164db (워크트리: ../writing-style.worktrees/chore-261223-upstream-95164db)

- [x] 스캐폴드 시간성 규범의 동결 조항을 소급 적용에 맞춰 개정하도록 상류에 올린다
  - 설명: 종결된 문서도 규약에 어긋난 부분은 소급해 규약에 맞추고, 규약이 그 문서에 두지 않기로 한 내용도 걷는다. 상속 `document-temporality.md` "날짜 프리픽스의 의미와 종결 신호"는 종결 문서에 의미 내용을 바꾸지 않는 편집만 허용해 이 범위와 어긋난다. 개정 전까지는 루트 AGENTS.md의 덮어쓰기 목록이 이 범위를 정한다. 개정이 들어오면 그 항목을 지우고 약식 규칙 자리 표에 시간성 규범을 올린다.

- [x] 동결 문서가 인용한 이름에 든 문장 부호를 어떻게 다룰지 밝히도록 상류에 올린다
  - 설명: 상속 [document-temporality.md](../AGENTS/epistemic-rules/document-temporality.md) "날짜 프리픽스의 의미와 종결 신호"는 문장 부호를 갱신할 수 있는 표기로, 진술이 인용한 이름을 보존할 의미 내용으로 들어, 인용한 제목 안의 부호가 어느 쪽인지 갈린다. 제안: "인용한 이름에 든 문장 부호도 표기로 보고 갱신한다. 원문 표기로 찾아야 하는 이름이면 링크를 함께 둔다."를 더한다. 이 레포의 정식 규약 [format.md](../epistemic-structure/specification/plain-prose-rules/format.md)는 인용 제목을 부호 치환의 예외로 두지 않는다.

- [/] 워크스페이스 초기 세팅
  - 설명: 이 단계의 모든 "선정/작성" 작업은 사용자 입력 없이 채울 수 없다. AI는 각 작업 전에 필요한 정보를 사용자에게 인터뷰하여 확보한다. 추측으로 채우지 않는다. ref: [epistemic-rules.md](../AGENTS/epistemic-rules.md) "비협상 게이트".
  - [ ] 상류 연결과 채택 방식 기록
    - 설명: 원본은 이미 `upstream` 원격으로 연결돼 있다. 고른 방식과 이유를 [epistemic-structure/strategy/](../epistemic-structure/strategy/AGENTS.md)에 남긴다.
    - 설명: 상류와 연결한 워크스페이스라 `.md` 파일의 날짜를 일괄로 바꾸지 않는다(바꾸면 상류 머지마다 충돌한다). 채택 방식별 처리는 [document-temporality.md](../AGENTS/epistemic-rules/document-temporality.md) "출고 문서의 날짜".
  - [ ] 감사 주기 값 검토
    - 설명: [status-registry.md](AGENTS/epistemic-rules/status-registry.md) "주기 조건"의 값이 작업 빈도에 맞는지 검토한다. 바꿀 값이 있으면 [AGENTS.md](AGENTS.md)에 그 절의 형식으로 바꿀 행만 적은 표를 둔다. 표에 없는 행은 상류 표를 따른다.
  - [ ] 핵심 제약 목록 작성
    - 설명: [epistemic-structure/specification/core-constraints.md](../epistemic-structure/specification/core-constraints.md)의 "제약 목록" 절을 작성한다. 각 제약은 상세 문서와 링크로 연결한다. 작성 완료 후 문서 상단의 `[주의]` 주의문을 삭제한다.
  - [ ] 코딩 규약 확장
    - 설명: [epistemic-structure/specification/conventions.md](../epistemic-structure/specification/conventions.md)에 언어/빌드, 패키지 구조, 네이밍, 가시성, 의존성, 테스트 등 프로젝트 고유 규약을 추가한다. 작성 완료 후 문서 상단의 `[주의]` 주의문을 삭제한다.

- [/] 2026-10-24 의미 감사 발견 사항 처리
  - [ ] 독자 시점의 배치 원칙을 상류에 올린다
    - 설명: [audience-aware-document-placement.md](../AGENTS/audience-aware-document-placement.md)는 도메인과 무관한 배치 원칙이라 상류에 반영할 일반 개선으로 판단했다(ref: [instance-specialization.md](../AGENTS/epistemic-rules/instance-specialization.md) "변경의 분기"). 최종 확인은 상류 머지 검토에서 받는다. 상류에 들어오면 이 레포의 문서와 루트 AGENTS.md의 등재를 지우고 그 문서를 가리키는 링크를 고친다.

- [/] 2026-10-28 흡수 의미 정합 검토 발견 사항 처리
  - [ ] 정식 규약에 없는 상류 약식 규칙 조항을 들일지 정한다
    - 설명: 정식 규약에 없거나 문언이 갈리는 상류 조항은 다음과 같다. (1) 줄임말 회피(상류는 "레포"를 예외로 두고 문서마다 첫 등장에만 "레포(레포지토리)"로 쓴다), 말줄임표와 둥근 따옴표의 ASCII 치환, 코드 블록 절제, 절 참조 형식, 결격 대응, 비속어 금지. (2) [reference-markers.md](../AGENTS/epistemic-rules/writing-style/reference-markers.md): 상황별로 읽을 문서를 안내하는 목록(`상황 -> [문서](경로)`)을 표지 생략 대상에 넣고 그 화살표를 표지로 바꾸지 않는 조항. 색인 성격 목록의 예시 문언도 갈린다(정식은 화자 노드가 의견을 늘어놓은 목록, 약식은 인물이나 주제 문서가 관련 문서를 늘어놓은 목록). (3) [writing-style.md](../AGENTS/epistemic-rules/writing-style.md) "통용되는 개념의 정의". (4) [communication.md](../AGENTS/epistemic-rules/communication.md) "응답 언어"의 도구 호출 설명과 진행 알림처럼 사용자 화면에 보이는 글. (5) [conversation-reporting.md](../AGENTS/epistemic-rules/writing-style/conversation-reporting.md): 질문에 대상 정보, 배경, 선택지, 판단 기준을 함께 두는 조항과, 핵심 원인과 권하는 방향을 선택지보다 먼저 밝히는 순서([working-principles.md](../AGENTS/epistemic-rules/working-principles.md) "1. 넘겨짚지 않는다"). 정식 규약 [composition.md](../epistemic-structure/specification/plain-prose-rules/composition.md)의 결론 앞 요약과 질문을 끝에 두는 조항은 글 안의 배치를 정해 이 순서와 어긋나지 않는다. (6) [attribution-scope.md](../AGENTS/epistemic-rules/writing-style/attribution-scope.md): 의견의 시점, 결정 주체의 커밋 기록, 결정의 표기 범위(정식은 규칙 문서에만, 상류는 현재적 문서의 규칙, 명세, 결정 문장 전반에 걸고 지향 문서의 "정한 주체와 시점" 절만 예외로 둔다). 동기화 방향의 난점이 풀리기 전에는 등재만 한다.
    - 상태 상세: 등재만 유지한다. 정식 규약에 들이지 않은 상류 조항은 이 레포 자신의 문서에서 상류대로 따른다(루트 AGENTS.md "이 워크스페이스의 규범").

- [/] 스크립트화와 트리거에 따른 일괄 윤문에 맞게 레포 구성을 바꾼다
  - 상태 상세: 규칙을 처리 방식에 따라 세 부류로 나눈 구성, 도구, 윤문 스킬 원본은 갖췄다. 남은 것은 다른 레포에서 윤문 도구를 호출하는 작업이다.
  - [x] 스캐폴드의 범위 표시도 대시로 바꾸도록 상류에 올린다
    - 설명: 이 레포의 규칙은 [format.md](../epistemic-structure/specification/plain-prose-rules/format.md)의 `range-dash`다. 스캐폴드의 대상은 `ascii-punctuation.md`의 em dash 항목의 범위 표시 문장과 보존 예외의 `U+2500 ~ U+257F` 표기다.
  - [ ] 다른 레포에서 윤문 도구를 호출할 수 있게 한다
    - 설명: 고칠 대상의 경로나 주소를 입력으로 받는다. 직접 고칠 수 없는 대상에는 수정안만 낸다. 스크립트와 스킬 워크플로의 핵심은 이 레포에 두고 밖에서는 호출만 한다. 밖에서 호출하는 쪽의 설치와 배치는 이 레포의 작업이 아니다.

- [ ] macOS와 Python 3.9에서 윤문 도구 시험을 돌려 확인한다
  - 설명: 2026-11-24 윤문 속도 개선(검토 묶음, `--lines` 범위 옵션)은 Windows의 Python 3.15에서만 시험을 돌렸고, Python 3.9는 구문 검사만 했다. macOS 머신에서 `python3 -B -m unittest discover -s implementation/polishing/tools/tests -v`를, 가능하면 Python 3.9로 돌린다.
