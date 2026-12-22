---
date created: 2026-12-20
date modified: 2026-12-23
tags: [specification, 규약]
description: 이 레포가 약식 규칙으로 다루는 글쓰기 규칙의 자리와 적용 대상
---

# 약식 규칙의 자리

이 레포가 [약식 규칙](../ontology/entity/short-rules.md)으로 다루는 글쓰기 규칙의 자리다. 이 레포는 각 자리의 규칙의 근거와 전체 규정을 [정식 규약](../ontology/entity/formal-rules.md)으로 담는다 (ref: [정식 규약과 약식 규칙의 관계](../ontology/relation/formal-and-short-rules.md)).

| 약식 규칙 | 자리 | 적용 대상 |
|-----------|------|-----------|
| 사용자 공통 지침의 문서 작성, 표현 정확성, 응답 구성 조항 | 사용자 공통 지침의 설치 원본. 각 AI 도구의 전역 지침 파일과 채팅 UI 사용자 맞춤 설정에 설치된다 | 모든 AI 작업 환경 |
| 스캐폴드 문서 작성 규약 | 에피스테믹 워크스페이스 스캐폴드의 `AGENTS/epistemic-rules/communication.md` "문서 작성 스타일", "응답 언어", "대화 보고"와 `AGENTS/epistemic-rules/writing-style.md`, 그 하위 문서(`AGENTS/epistemic-rules/writing-style/`). 늘 읽히는 핵심은 `communication.md`에, 나머지 본문과 세부는 `writing-style.md`와 하위 문서에 있다. 이 레포를 포함한 스캐폴드 자식이 상속한다 | 워크스페이스 문서 |
| 스캐폴드 문서 시간성 규범 | 에피스테믹 워크스페이스 스캐폴드의 `AGENTS/epistemic-rules/document-temporality.md` "시간성 혼합 금지", "날짜 프리픽스의 의미와 종결 신호". 이 레포를 포함한 스캐폴드 자식이 상속한다 | 워크스페이스 문서 |

스캐폴드에서 상속한 문서 작성 규약은 이 레포 자신의 문서 작성 규약이기도 하다. 레포 이름 writing-style과 상속한 파일 `AGENTS/epistemic-rules/writing-style.md`의 이름이 같지만 서로 다른 것을 가리킨다. 이 레포 자신의 평서문 기록에서 이 규약과 정식 규약이 어긋날 때 어느 쪽을 따르는지는 루트 [AGENTS.md](../../AGENTS.md) "이 워크스페이스의 규범"이 정한다.
