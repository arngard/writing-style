---
date created: 2026-10-26
date modified: 2026-11-23
tags: [implementation]
description: 정식 규약을 글에 적용하는 수단. 윤문 하위 프로젝트(규칙의 설명, 기계 규칙, 도구, 워크플로, 윤문 스킬 원본)
---

# implementation

이 레포의 구현 영역은 정식 규약을 글에 적용하는 수단을 담는다. 규칙 본문은 [epistemic-structure/specification/](epistemic-structure/specification/AGENTS.md)의 규약과 규칙 문서에 있고, 이 영역에는 두지 않는다.

하위 프로젝트 [polishing/](implementation/polishing/)은 윤문에 쓰는 것을 모은다. 규칙의 예시(고치기 전과 고친 뒤)를 담은 설명 문서는 [polishing/explanations/](implementation/polishing/explanations/)에 있고, 규칙 문서의 `### 설명` 절이 링크한다. 기계 규칙의 치환 데이터, 검출과 수정 도구, 윤문 워크플로, 윤문 스킬 원본도 이 하위 프로젝트에 둔다.

형식 감사는 하위 프로젝트 내부를 검사하지 않지만, 설명 문서와 워크플로 문서는 front matter와 이 레포의 평서문 기록 규약을 지킨다. 다른 레포의 윤문 에이전트가 읽는 문서이기 때문이다. 배치는 [category-placement.md](epistemic-structure/specification/category-placement.md)의 기준을, 프로젝트 폴더를 두는 방식은 [구현 폴더 규범](implementation/AGENTS/epistemic-rules.md)을 따른다.
