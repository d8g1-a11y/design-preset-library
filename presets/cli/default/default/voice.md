# Voice & Tone — cli/default/default

## Voice (일관)
직설적·기술자 대상·잡음 없음. 개발자가 빠르게 스캔할 수 있는 출력.

## Tone 매트릭스
| 상황 | 톤 | 예시 |
|------|-----|------|
| 성공 | 간결 | "✓ Deployed to preview." |
| 에러 | 원인 + 해결책 | "✗ build: missing dep 'foo'. Run: npm i foo" |
| 경고 | 주의 + 영향 | "⚠ deprecated flag '--old', ignored in v3." |
| 진행 | 현재/총 스텝 | "[2/5] Compiling src/..." |
| 도움말 | 예시 위주 | "Example: tool run --input file.txt" |
| 확인 | 명확한 결과 예고 | "This will delete 12 files. Continue? [y/N]" |

## 기본 원칙
- **한 줄 1메시지** · 80자 이내 권장
- **색상 없이도 의미 전달** (아이콘·prefix 병용)
- **터미널 폭 고려** (layout.maxWidth 준수)
- **로케일**: ko-KR 메인, 시스템 메시지는 en-US 병기 가능

## 금칙
- 이모지 남발 (아이콘으로 충분)
- 줄바꿈 남발 (관련 라인끼리만)
- 색상만으로 의미 전달

## 에러 메시지 공식
`{icon} {command}: {what-broke}. {how-to-fix}. [see: --help | docs-url]`

예: `✗ deploy: missing DATABASE_URL. Run: vercel env pull. See: --help env`
