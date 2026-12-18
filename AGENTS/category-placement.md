---
date created: 2026-10-21
date modified: 2026-12-19
tags: [규칙, 배치, 범주, 구조]
description: 글쓰기 지식을 네 범주와 구현 영역 중 어디에 두는지의 배치 규범
---

# 글쓰기 지식은 성격에 따라 네 범주와 구현 영역에 나눠 둔다

이 레포에서 글쓰기에 관한 지식, 근거, 규정을 어느 자리에 두는지의 규범. 범주를 가르는 일반 규칙은 [범주 판별](../epistemic-structure/AGENTS/epistemic-rules.md) "판별 규칙"을 먼저 따르고, 아래는 이 레포의 도메인에 맞춘 배치다.

## 영역별로 담는 것

| 영역 | 담는 것 | 예 |
|------|---------|-----|
| [ontology/](../epistemic-structure/ontology/AGENTS.md) | 글 갈래와 글쓰기 개념의 정의 | 평서문 기록, 회고, 창작, 주석의 구분. 정식 규약과 약식 규칙. 윤문 |
| [knowledge/](../epistemic-structure/knowledge/AGENTS.md) | 우리 결정과 무관한 외부 사실과 관찰 | 문체론과 참고 문헌, 외부 글쓰기 지침의 검토 사실 |
| [strategy/](../epistemic-structure/strategy/AGENTS.md) | 규약의 근거와 기각한 대안, 회고 | 왜 그렇게 쓰는가, 채택하지 않은 외부 지침과 그 이유, 써 본 글의 회고와 거기서 얻은 교훈 |
| [specification/](../epistemic-structure/specification/AGENTS.md) | 갈래별 정식 규약 본체와 규칙 문서 | 평서문 기록 규약과 그 규칙 문서처럼 선언문으로 쓴 규정 |
| [implementation/](../implementation/AGENTS.md) | 규약을 글에 적용하는 수단 | 규칙의 설명(예시), 기계 규칙의 치환 데이터, 검출과 수정 도구, 윤문 워크플로, 윤문 스킬 원본 |

## 피드백은 해당 규정을 고쳐 반영한다

이 레포는 글쓰기 지침을 완성된 형태로 만들어 가는 곳이다. 사용자의 피드백과 교정은 이 레포의 규칙을 정하는 결정이라, 발언 기록으로 쌓지 않고 해당 규정을 고쳐 반영한다. 같은 주제가 여러 영역에 걸치면 각 영역에는 그 성격의 내용만 두고 링크로 잇는다.

- 규칙은 `specification`의 규약에 선언문으로 쓴다. 규약 본문에는 원리만 두고 결정자, 날짜, 결정의 경위는 담지 않는다. 결정자와 시점은 커밋 이력이 담는다.
- 규칙의 즉각적 취지는 규칙 곁에 두고, 그 너머의 근거와 기각안은 `strategy`의 주제별 문서에 둔다.
- 규칙의 예시(고치기 전과 고친 뒤)는 `implementation`의 설명 문서에 두고 규칙에서 링크한다.

## 회고 문서는 결과를 규정에 반영하면 지운다

회고는 어떤 생산물을 두고 집중해서 돌아볼 때 가끔 쓴다. 써 본 글에 대한 판단과 교훈이라 전략 범주에 둔다. 회고 문서는 분석, 개선 계획, 적용을 거치고, 결과가 `specification`의 해당 갈래 규약에 반영되면 지운다. 회고 문서는 쌓아 두는 기록이 아니라 반영이 끝날 때까지만 있는 작업 문서이고, 남길 교훈은 반영된 규정에 있다.

## 구현 영역은 규약을 글에 적용하는 수단을 담는다

`implementation/`은 규약 본문을 두지 않고, 규약을 글에 적용하는 수단을 담는다. 규칙 본문은 `specification`의 규칙 문서에 둔다. 명세는 `specification`에만 둔다는 범주 판별을 따르기 때문이다. 이렇게 나눈 근거와 기각안은 [2026-11-23 윤문 도구 구성 개편 설계.md](../epistemic-structure/strategy/2026-11-23%20윤문%20도구%20구성%20개편%20설계.md)에 있다.

- 하위 프로젝트 `implementation/polishing/`이 규칙의 설명(예시), 기계 규칙의 치환 데이터, 검출과 수정 도구, 윤문 워크플로, 윤문 스킬 원본을 담는다.
- 기계 규칙의 규정 문장은 규칙 문서에 남는다. 기계 규칙 파일은 그 규칙 이름을 가리키며 치환 데이터만 담는다.
- 형식 감사는 `implementation/` 하위 프로젝트 내부를 검사하지 않지만, 설명 문서와 워크플로 문서는 front matter와 이 레포의 평서문 기록 규약을 지킨다. 다른 레포의 윤문 에이전트가 읽는 문서이기 때문이다.

## 외부 독자를 위한 문서는 진입점에서 닿게 둔다

다른 레포의 윤문 에이전트는 [README.md](../README.md)에서 들어온다. 새 규약이나 규칙 문서를 추가하면 README의 읽는 순서와 [specification/INDEX.md](../epistemic-structure/specification/INDEX.md)의 문서 목록에서 닿는지 확인한다. 배치 원칙의 일반론은 [audience-aware-document-placement.md](../epistemic-structure/specification/audience-aware-document-placement.md)다.
