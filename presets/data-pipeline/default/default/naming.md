# Naming Convention — data-pipeline/default/default

## 원칙
- 일관성 > 짧음
- 추상적 이름 금지 (`data`, `info`, `temp`)
- 역할이 드러나는 이름

## 테이블
| 대상 | 컨벤션 | 예시 |
|------|--------|------|
| 마스터 | `{domain}s` | `users`, `products` |
| 관계 | `{a}_{b}` | `user_roles`, `order_items` |
| 뷰 | `v_{name}` | `v_active_users` |
| 머티리얼라이즈드 | `mv_{name}` | `mv_daily_stats` |

## 컬럼
| 유형 | 컨벤션 | 예시 |
|------|--------|------|
| PK | `id` | - |
| FK | `{table_single}_id` | `user_id`, `product_id` |
| 불리언 | `is_{state}` or `has_{thing}` | `is_active`, `has_premium` |
| 타임스탬프 | `{verb}_at` | `created_at`, `signed_up_at` |
| 카운트 | `{thing}_count` | `login_count` |
| 금액 | `{thing}_amount` + `_currency` | `total_amount`, `total_currency` |

## 인덱스·제약
- idx: `idx_{table}_{col1}_{col2}`
- unique: `uq_{table}_{col}`
- fk: `fk_{from}_{to}`
- check: `ck_{table}_{rule}`

## API 엔드포인트
- REST: `/v{n}/{resource}` + HTTP verb
- GraphQL: camelCase query/mutation
- 에러 코드: `E{DOMAIN}_{REASON}` (UPPER_SNAKE)

## 로그 필드
- `requestId` (trace id) 필수
- `userId` (식별된 요청만)
- `durationMs` (정수 ms)
- 레벨: debug·info·warn·error·fatal

## PII 마킹
- 컬럼 주석에 `-- PII:{type}` 표기 (`-- PII:email`, `-- PII:phone`)
- 로그 출력 시 마스킹 대상

## 금칙
- 대소문자 혼합 (`userId` vs `user_id`)
- 언어 약어 혼용 (`createdAt` vs `생성일`)
- ORM auto-generated 컨벤션 (`CreatedAt` PascalCase)
