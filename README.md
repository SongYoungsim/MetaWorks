# MetaWorks

**업무트래커** — META SYSTEMS 사내 업무 트래킹 시스템입니다. 주간업무보고, 회의록, 회의에서 나온 액션아이템의 진행 상황을 한곳에서 관리하는 반응형 웹 앱입니다.

## 주요 기능

| 화면 | 내용 |
|---|---|
| 대시보드 | 액션아이템 현황, 부서별 진행상태·완료율, 보고서 제출 현황, 임원 결정 대기, AI 주간 요약 |
| 주간업무보고 | 주차별 작성, 미완료 업무 자동 이월, 팀 보고서 제출, 임원 결정 요청·처리, 엑셀 다운로드 |
| 회의록 | 회의록 작성·공유, AI 지시사항 추출, 액션 연결 |
| 액션아이템 | 등록·부서 배정, 엑셀 업로드·검증, AI 추출 |
| 액션트래킹 | 부서별 진행 등록, 이력 조회, 완료 처리 |
| AI봇 | 출처를 포함한 질의응답, 주간 요약, 지연·리스크 액션 점검 |
| 관리자 | 부서·구분·회의구분·운영 설정, 사원·권한 관리 |

권한은 팀원, 팀장, 임원으로 나뉘며, 회의 서기와 시스템 관리자 권한을 추가로 부여할 수 있습니다.

## 기술 스택

- **프런트엔드:** React 19, React Router, TanStack Query, Tiptap, Vite, TypeScript
- **백엔드:** Cloudflare Workers, Hono, Zod
- **데이터:** Cloudflare D1 (Drizzle ORM), R2 (첨부 파일)
- **AI:** Cloudflare Workers AI
- **예약 작업:** Cron Triggers (매시 정각, 자동 알림)
- **테스트:** Vitest

## 시작하기

### 준비물

- Node.js (최신 LTS 권장)와 npm
- Cloudflare 계정 (Workers AI 사용과 원격 배포에 필요)

### 로컬 실행

```bash
npm install
npm run db:migrate:local   # 로컬 D1 스키마 생성
npm run db:seed:local      # 초기 데이터와 관리자 계정 생성
npm run dev                # 개발 서버 실행
```

접속 주소는 개발 서버가 출력합니다.

초기 관리자 계정의 아이디와 임시 비밀번호는 `scripts/seed-credentials.txt`에 저장됩니다. 첫 로그인 때 비밀번호를 바꿔야 합니다. 이 파일과 `scripts/seed.sql`은 Git에서 제외됩니다.

## 명령어

| 명령어 | 설명 |
|---|---|
| `npm run dev` | 개발 서버 실행 |
| `npm run build` | 타입 검사 후 빌드 |
| `npm run preview` | 빌드 후 미리보기 |
| `npm run typecheck` | 타입 검사 |
| `npm test` | 단위 테스트 실행 |
| `npm run test:watch` | 테스트 감시 모드 |
| `npm run db:generate` | 스키마 변경분으로 마이그레이션 생성 |
| `npm run db:migrate:local` / `db:migrate:remote` | 마이그레이션 적용 |
| `npm run db:seed:local` / `db:seed:remote` | 초기 데이터 입력 |
| `npm run logos` | 로고 이미지 생성 |
| `npm run cf-typegen` | Worker 타입 생성 |
| `npm run deploy` | 빌드 후 Cloudflare 배포 |

## 배포

`wrangler.jsonc`는 현재 개발 환경(`metawork-dev`)만 정의합니다. 운영 환경은 오픈 단계에서 `env.production`으로 분리할 예정입니다.

다른 Cloudflare 계정에 배포하려면 D1 데이터베이스와 R2 버킷(`metawork-dev-files`)을 만들고, `wrangler.jsonc`의 `database_id`를 바꾸세요.

```bash
npx wrangler login
npm run db:migrate:remote
npm run db:seed:remote     # 최초 1회
npm run deploy
```

## 폴더 구조

```text
web/          React 앱 (features/ 아래에 화면별 코드)
worker/       API 서버 (routes/, db/, jobs/, lib/, middleware/)
shared/       프런트엔드·백엔드 공통 로직과 테스트
migrations/   D1 마이그레이션 SQL
scripts/      초기 데이터, 로고, 매뉴얼 생성 스크립트
public/       정적 파일
GUI/          화면 시안
output/       사용자 테스트 매뉴얼
```

## 문서

- [기획서](업무트래커_반응형웹_기획서.md)
- [개발계획서](업무트래커_개발계획서.md)
- [기능명세서](업무트래커_기능명세서.md)
- [사용자 테스트 매뉴얼](output/MetaWork_사용자테스트_매뉴얼.docx)
