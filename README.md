# Design Preset (사용자 개인 톤앤매너 라이브러리)

매 프로젝트 `/PRDTRD` **Step 2**에서 사용자가 선택해 프로젝트 컨텍스트에 주입되는 디자인 프리셋 저장소. 순수 **라이브러리 풀**(active 포인터 없음).

## 구조 (3단 계층)

```
~/.claude/design-preset/
├── categories.json                         ← 카테고리 레지스트리 (폼 스키마·감지 힌트)
├── presets/
│   ├── web-app/
│   │   ├── dashboard/
│   │   │   └── default/                    ← tokens.json + voice.md + refs.md
│   │   ├── landing/...
│   │   └── saas/...
│   ├── game/
│   │   ├── rpg/default/                    ← art-direction.json + narrative.md + refs.md
│   │   ├── action/...
│   │   └── card/...
│   ├── cli/
│   │   └── default/default/                ← output-style.json + voice.md + refs.md
│   └── data-pipeline/
│       └── default/default/                ← schema-style.json + naming.md + refs.md
└── README.md
```

**경로 규칙**: `presets/{category}/{subtype}/{name}/`
- category: `categories.json`의 `categories` 키 (web-app · game · cli · data-pipeline 등)
- subtype: 카테고리 내 분류 (web-app의 dashboard/landing, game의 rpg/action 등)
- name: 프리셋 고유 이름 (default · minimal · dark-fantasy 등)

## 관리

전부 `/design` 커맨드로. 직접 편집도 가능 (VSCode 권장).

| 명령 | 동작 |
|------|------|
| `/design` | 카테고리 요약 |
| `/design categories` | categories.json 상세 |
| `/design list [category] [subtype]` | 계층별 프리셋 목록 |
| `/design show <cat>/<sub>/<name>` | 단일 프리셋 상세 |
| `/design new <name> --category <cat> --subtype <sub>` | 대화형 생성 |
| `/design edit <cat>/<sub>/<name>` | VSCode 편집 |
| `/design from-url <url> --category <cat> --subtype <sub>` | URL에서 추출 (chrome-control) |
| `/design delete <cat>/<sub>/<name>` | 삭제 (아카이브로 이동) |
| `/design diff <a-path> <b-path>` | 두 프리셋 비교 |
| `/design category new <name>` | 새 카테고리 신설 |
| `/design subtype new <cat> <name>` | 새 서브타입 신설 |

**제거된 개념**: `active` 파일, `/design use`. 프로젝트가 쓰는 프리셋은 매 `/PRDTRD` Step 2에서 선택.

## 카테고리 확장

1. `categories.json`에 엔트리 추가 (form_files·project_artifact_files·detect_hints 정의)
2. `~/.claude/skills/uxd-writer/references/{new-category}.md` 작성
3. `presets/{new-category}/default/default/` seed 생성
4. **uxd-writer SKILL.md 수정 불필요** — 자동 인식

## 프로젝트별 오버라이드

`{projectPath}/uxd/.preset.override.json` (dot-prefix, 가시 산출물 3파일 정책 외부)
- 선택된 프리셋 위에 DTCG 계층만 부분 머지 (`$metadata` 제외)
- 없으면 프리셋 그대로 사용

## 추적

프로젝트가 사용 중인 프리셋은 `{projectPath}/uxd/{카테고리의 첫 토큰 파일}.json`의 `$metadata.preset` 필드에 `"{cat}/{sub}/{name}"` 형식으로 기록됨.

## 백업

- `presets/{cat}/{sub}/{name}/.history/{ts}/` — /design edit·from-url·new 시 변경 전 스냅샷 (최근 3개)
- `presets/.history/deleted/{ts}/{name}/` — /design delete 시 아카이브
- `presets/.history/migrated-{ts}/` — 대규모 마이그레이션 백업 (예: 2026-04-19 3단 계층 도입)
