---
date created: 2026-05-19
date modified: 2026-12-22
tags: [strategy]
description: 모든 글쓰기의 정식 규약을 이 레포에 따로 두고 그 포함, 미포함 범위와 약식 규칙과의 관계를 정한 프로젝트 수준 결정
importance: 상
urgency: 중
---

# 모든 글쓰기의 정식 규약을 이 레포에 따로 둔다

## 상황

사용자(아릉)는 평서문 기록, 회고, 소설 같은 창작, 코드 주석까지 여러 갈래의 글을 쓴다. 지금까지 글쓰기 규칙은 여러 자리에 짧게 흩어져 있었다. 모든 AI 작업 환경에 설치되는 사용자 공통 지침, 스캐폴드의 문서 작성 규약, 작업 교훈 단편이다. 이 규칙들은 매 작업에 바로 적용하도록 요지만 담고 있어서, [윤문](../ontology/entity/polishing.md)처럼 글 전체를 본격적으로 다듬을 때 기준으로 삼기에는 근거와 세부가 모자란다.

importance 상: 이 레포의 규약은 사용자의 다른 모든 글쓰기와 다른 레포의 윤문에 기준으로 쓰인다. urgency 중: 시급한 마감은 없으나 규약은 회고와 피드백을 거쳐 다듬는 데 시간이 들어 일찍 시작할수록 좋다.

## 난점

- [정식 규약](../ontology/entity/formal-rules.md)과 [약식 규칙](../ontology/entity/short-rules.md)의 동기화: 정식 규약이 다듬어졌을 때 약식 규칙(공통 지침의 설치 원본, 스캐폴드 문서 작성 규약)으로 언제 어떻게 반영할지 정하지 않았다. 레포 간 반영은 사용자가 트리거할 때만 한다.
- 윤문 때의 우선순위: 다른 레포를 윤문할 때 이 레포의 정식 규약과 그 레포가 따르는 약식 규칙이 어긋나면 어느 쪽을 따를지 정하지 않았다. 정해질 때까지는 윤문 에이전트가 어긋남을 고치기 전에 사용자의 결정을 받는다.

## 대응

이 레포가 추구하는 목적은 [direction/project-overview.md](../direction/project-overview.md)에 있다. 그 목적을 위해 정식 규약을 약식 규칙과 따로 이 레포에 두고, 범위와 관계를 아래처럼 정한다.

### 포함 범위

- 갈래별 정식 규약과 그 근거. 갈래는 [ontology/abstract/writing-genres.md](../ontology/abstract/writing-genres.md)가 정의한다.
- 규칙의 예시, 규약을 글에 적용하는 윤문 도구와 윤문 절차.
- 써 본 글의 회고와 거기서 얻은 교훈.
- 외부 글쓰기 지침과 문체론의 검토.

### 미포함 범위

- 작품의 세계관, 플롯, 인물 같은 콘텐츠.
- 다른 레포의 글 자체. 윤문의 대상은 그 레포의 작업이고, 이 레포는 기준으로 읽히기만 한다.

### 정식 규약과 약식 규칙의 관계

용어 정의는 [정식 규약](../ontology/entity/formal-rules.md)과 [약식 규칙](../ontology/entity/short-rules.md)에 있다. 약식 규칙은 매 작업에 적용하는 요지이고, 이 레포는 그 근거와 전체 규정을 담는다. 두 쪽은 의도적으로 내용이 겹친다. 약식 규칙의 본문 SSOT(single source of truth; 단일 진실 공급원)는 각자의 자리(공통 지침은 그 설치 원본, 스캐폴드 문서 작성 규약은 스캐폴드)에 그대로 둔다.

### 외부 독자

다른 레포의 윤문 에이전트가 이 레포를 기준으로 읽는다. 그래서 규약은 이 레포의 다른 문서를 모두 읽지 않아도 그 자체로 이해되게 쓰고, 진입점 [README.md](../../README.md)에서 닿게 둔다. 배치 규범은 [AGENTS/category-placement.md](../AGENTS/category-placement.md)다.

## 참고

- ref: [direction/project-overview.md](../direction/project-overview.md) - 이 결정이 기준점으로 삼는 목적
- ref: [why-preserve-over-compress.md](why-preserve-over-compress.md) - 압축보다 보존을 우선하는 근거
