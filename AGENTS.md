---
date created: 2026-04-18
date modified: 2026-12-22
tags: [규칙, 문서관리]
---

@AGENTS/epistemic-rules.md

@[상류 규범 요지](AGENTS/epistemic-rules.md)
@[소통 규약](AGENTS/epistemic-rules/communication.md)
@[작업 흐름](AGENTS/epistemic-rules/workflow.md)

> `@`로 시작하는 줄은 그 경로의 파일을 지금 읽으라는 뜻이다. 경로는 레포(레포지토리) 루트가 아니라 그 줄이 든 파일의 위치 기준이다. 가져오기를 펼치지 않는 도구는 그 파일을 직접 열어 읽는다.

# AI Agent 지침

> 이 파일은 모든 AI 도구가 이 프로젝트를 다룰 때의 기본 지침이다. 출고된 진입점 파일(`CLAUDE.md`, `.github/copilot-instructions.md`)은 이 파일을 가리킨다. 도구별 진입점은 [tool-environment.md](AGENTS/epistemic-rules/tool-environment.md).

## 이 워크스페이스의 정체

이 레포(writing-style)는 사용자(아릉)의 모든 글쓰기에 대한 정식 규약을 연구, 회고, 규정하는 전문화 워크스페이스다. 대상은 평서문 기록(문서, 보고), 회고, 소설 같은 창작, 코드 주석과 커밋 메시지까지 사용자가 쓰는 모든 글이다. 다른 자리의 글쓰기 규칙(사용자 공통 지침, 스캐폴드 문서 작성 규약)은 약식 규칙이고, 이 레포가 그 근거와 전체 규정을 담는 정식 규약이다. 각 약식 규칙의 자리는 [short-rule-locations.md](epistemic-structure/specification/short-rule-locations.md)가 정리한다. 다른 레포에서 윤문할 때 윤문 에이전트가 이 레포를 기준으로 읽으며, 외부 독자의 진입점은 [README.md](README.md)다. 목적은 [epistemic-structure/direction/project-overview.md](epistemic-structure/direction/project-overview.md)에, 범위와 그 근거는 [epistemic-structure/strategy/why-formal-rules-repository.md](epistemic-structure/strategy/why-formal-rules-repository.md)에 있다.

스캐폴드 템플릿을 `upstream`으로 상속한다. 위에서 가져온 상류 규범(요지 [AGENTS/epistemic-rules.md](AGENTS/epistemic-rules.md)와 그 묶음)을 따르고, 상속 자산의 변경과 특수화는 [AGENTS/epistemic-rules/instance-specialization.md](AGENTS/epistemic-rules/instance-specialization.md)를 따른다. 상속된 자산을 제자리에서 고치기 전에는 그 문서의 "변경의 분기"를 거친다.

## 이 워크스페이스의 규범

이 워크스페이스 고유의 규범과 상류 규범의 덮어쓰기 목록을 여기에 둔다. 형식은 [AGENTS/epistemic-rules/instance-specialization.md](AGENTS/epistemic-rules/instance-specialization.md)를 따른다.

writing-style 고유 규범:

- 글쓰기 지식의 배치: 새 글쓰기 지식, 근거, 규정을 어느 범주와 `implementation`에 둘지는 [epistemic-structure/AGENTS/category-placement.md](epistemic-structure/AGENTS/category-placement.md)를 따른다. 상류 범주 판별에 대한 보탬이며 등재는 [epistemic-structure/AGENTS.md](epistemic-structure/AGENTS.md)에 있다.
- 문서의 자리: 새 문서를 둘 자리를 정하거나 문서를 옮길 때는 독자 시점의 배치 원칙 [AGENTS/audience-aware-document-placement.md](AGENTS/audience-aware-document-placement.md)를 읽는다.
- 평서문 기록: 커밋 메시지를 포함해 평서문 기록을 쓰거나 윤문할 때는 [epistemic-structure/specification/plain-prose-rules.md](epistemic-structure/specification/plain-prose-rules.md)와 그 규칙 문서를 읽는다. 윤문할 때는 윤문 절차 [implementation/polishing/workflows/polish.md](implementation/polishing/workflows/polish.md)를 따른다.
- 공개 경계: 이 레포는 공개 레포와 같게 취급한다. 비공개 레포를 이름, 경로, 내용으로 참조하지 않는다.
- 태그 어휘: 의미 감사의 태그 병합안이나 삭제안을 검토하거나 여러 문서에 걸쳐 태그를 바꿀 때는 [AGENTS/tag-vocabulary.md](AGENTS/tag-vocabulary.md)를 읽는다. 상류 [tags.md](AGENTS/epistemic-rules/tags.md) "어휘 정리"가 정한 자리다.

덮어쓰기와 보태기 목록:

- 이 레포 문서의 평서문 기록 규약: 상류 [communication.md](AGENTS/epistemic-rules/communication.md) "문서 작성 스타일", "응답 언어", "대화 보고"와 [writing-style.md](AGENTS/epistemic-rules/writing-style.md), 그 하위 문서에서 겹치는 조항을 대체한다. 이 레포 자신의 평서문 기록(문서, 보고, 커밋 메시지)을 쓰거나 고칠 때 두 규약이 어긋나면 [plain-prose-rules.md](epistemic-structure/specification/plain-prose-rules.md)와 그 규칙 문서를 따른다. 정식 규약에 없는 상류 조항은 그대로 따른다.
- 종결된 문서의 소급 편집: 상류 [document-temporality.md](AGENTS/epistemic-rules/document-temporality.md) "날짜 프리픽스의 의미와 종결 신호"에서 동결 문서의 편집을 의미 내용을 바꾸지 않는 것으로 한정한 부분을 대체한다. 종결된 문서가 정식 규약에 어긋나면 [시간성 규칙 문서](epistemic-structure/specification/plain-prose-rules/document-temporality.md)의 규칙 `history-documents`에 따라 소급해 맞춘다. 기록 시점의 사실, 주체, 시점, 인용한 이름은 상류대로 보존한다.
