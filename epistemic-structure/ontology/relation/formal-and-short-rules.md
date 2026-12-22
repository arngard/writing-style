---
date created: 2026-12-20
date modified: 2026-12-22
tags: [ontology, 규약]
description: 정식 규약이 약식 규칙의 근거와 전체 규정을 담는 관계와 두 쪽의 의도적 겹침
---

# 정식 규약과 약식 규칙의 관계

## 관계

[정식 규약](../entity/formal-rules.md)은 [약식 규칙](../entity/short-rules.md)의 근거와 전체 규정을 담는 쪽이다. 규칙 묶음으로 보면 정식 규약 하나에 약식 규칙이 여럿 대응하고, 약식 규칙 하나는 정식 규약 하나에 대응한다. 조항으로 보면 대응이 없는 것이 있다. 정식 규약에 아직 들이지 않은 약식 조항도 있고, 약식 규칙에 없는 정식 조항도 있다. 약식 규칙의 본문 SSOT(single source of truth; 단일 진실 공급원)는 각자의 자리에 있고, 두 쪽은 의도적으로 내용이 겹친다.

## 이유

약식 규칙은 매 작업에 바로 적용하도록 요지만 담고, 정식 규약은 글 전체를 다듬을 때 기준이 되도록 근거와 세부를 담는다 (ref: [why-formal-rules-repository.md](../../strategy/why-formal-rules-repository.md)). 정식 규약의 변경을 약식 규칙에 언제 어떻게 반영할지는 정하지 않았다.

## 근거 자료

- 두 개념을 처음 정한 커밋 f71bfc8(2026-10-21): 2026-12-22 확인.
- `why-formal-rules-repository.md`: 2026-12-22 확인.
