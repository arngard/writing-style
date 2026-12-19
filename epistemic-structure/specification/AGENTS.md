---
date created: 2026-04-18
date modified: 2026-12-19
tags: [specification]
---

@AGENTS/epistemic-rules.md

# 명세 디스크립터

명세를 두는 폴더다. 아직 적용하지 않는 초안도 내용이 명세면 이 폴더에 두고 front matter에 `status: 초안`을 단다.

덮어쓰기와 보태기 목록:

- 명세 초안의 자리: 상류 [명세 규범](AGENTS/epistemic-rules.md) "정의"와 [범주 판별](../AGENTS/epistemic-rules.md) "판별 규칙"이 초안을 `strategy/`에 두게 한 조항을 대체한다. 내용이 명세인 초안은 이 폴더에 두고 `status: 초안`으로 구분한다. 이 필드가 없는 명세는 적용 중이고, 초안을 적용하면 필드를 지운다. 대안을 견주는 중이라 무엇을 명세로 할지 정하지 않은 안은 `strategy/`에 둔다.
- 미시 설계 결정의 근거: 상류 [명세 규범](AGENTS/epistemic-rules.md) "작성 스타일"이 결정 배경과 근거를 `strategy/`에 두게 한 조항을 대체한다. 한 명세 안에서 닫히는 미시 설계 결정, 곧 명세보다 앞 자리의 문서(ontology, knowledge, strategy)가 기대지 않는 범위의 이름, 형식, 기본값, 상한값, 세부 동작의 선택은 고른 이유와 기각한 대안까지 그 명세에 함께 둔다. 다른 명세와 구현이 그 결정을 따르는 것은 무방하다. 앞 자리의 문서가 그 결정에 기대게 되면 결정을 `strategy/`로 옮긴다.
