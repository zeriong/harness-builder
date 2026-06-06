# harness-builder

대상 프로젝트의 계층/관심사 분리를 직접 분석해 **프로젝트 맞춤 하네스를 from-scratch로 빌드**하는 Claude Code 스킬.

영문: [README.md](./README.md) 참조. 전체 repo 개요는 [최상단 README](../../README.ko.md)를 봐주세요.

## 제공 기능

| 스킬 | 역할 | 호출 |
|------|------|------|
| `harness-builder` | 8-phase 빌드 실행 — 룰 도출, `review-gate.sh` 생성, hook 배선, skill 본문 작성 | `/harness-builder` |

## 출력물 (대상 프로젝트에 작성)

```
.claude/
├── settings.json
├── hooks/inject-context.sh
├── scripts/review-gate.sh
└── skills/
    ├── project-rules/SKILL.md
    └── harness-engineering/SKILL.md

docs/conventions/<rule>.md   # 도출된 룰마다 1개씩
```

## 트리거 키워드

한/영: `harness 만들어`, `build harness`, `harness 셋업`, `프로젝트 룰 추출`, `review gate 깔아줘`, `harness-builder`.

## `.claude/` 템플릿과의 차이

템플릿은 *다른 사람의* 룰을 강제할 뿐입니다. 이 스킬은 *내 repo*를 읽어, 실제로 위반이 발견된 룰(또는 사용자가 명시적으로 권고한 룰)만 도입합니다. 모든 룰은 `file:line` 인용을 동반하고, 빌드 중 패치가 적용되면 side-effect 재검증을 위해 Phase 1으로 회귀합니다.

## 사용해야 할 때

- `.claude/` 셋업이 없는 프로젝트에서 Claude Code 작업을 시작할 때
- 프로젝트 구조가 크게 변경되어 기존 `.claude/`를 다시 빌드해야 할 때
- 추상적인 컨벤션이 아니라 내 repo의 실제 코드에 묶인 룰을 원할 때

## 건너뛰어도 될 때

- 단일 파일 유틸리티나 1회성 스크립트 — 하네스가 오버킬
- 이미 잘 다듬어진 `.claude/`가 있는 repo
- 계층 구조가 불분명한 repo (fact-check 루프가 잡을 구조가 필요함)
