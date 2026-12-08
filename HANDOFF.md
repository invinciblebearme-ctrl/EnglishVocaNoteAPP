# EnglishVocaNote 작업 인수인계

초등영어활용노트 어휘(EnglishVocaNote)는 초등 3~6학년이 교과 영어 어휘를 학년·학기별로 익히는 React + Vite 웹 앱이며, 학급 현황판과 서버 음성 인식은 Cloudflare Pages Functions를 사용한다.

## 현재 상태 (2026-12-03)

- 로컬 Git 확인: `main`과 로컬에 기록된 `origin/main` 모두 `b0eb3cb`를 가리켰고, 작업 트리에는 추적되지 않은 `HANDOFF.md`만 있었다.
- 전달받은 운영 확인 결과: `b0eb3cb`까지 Cloudflare Pages에 배포됐고, 실제 사이트의 JS가 로컬 빌드 결과와 동일했다. `/api/join`·`/api/dashboard`는 D1에 연결되어 정상 응답했고, `/api/stt` 서버 음성 인식도 정상 응답했다(운영 D1에 마이그레이션 `0002` 적용 완료). 이 문서 작성 중에는 운영 사이트나 API에 다시 접속하지 않았다.
- 브라우저에서 실제 화면과 마이크는 직접 확인하지 않았다. 서버 음성 인식 정상 응답은 브라우저 녹음부터 결과 표시까지 검증했다는 뜻이 아니다.
- `native/`의 Expo 앱은 웹과 별개인 예전 어휘 세트를 사용한다. 로컬 JSON 기준 웹은 84회차·749개 단어 항목, Expo는 80회차·800개 단어 항목이다.

## 실행·빌드·배포

아래는 저장소에 정의된 명령이다. 이번 작업에서는 실행하지 않았다. `npm run dev`와 빌드는 의존성이 준비된 환경을 전제로 한다.

| 목적 | 명령 | 비고 |
| --- | --- | --- |
| 웹 개발 서버 | `npm run dev` | Vite, 기본 주소 `http://localhost:5173` |
| 웹 빌드 | `npm run build` | 결과는 `dist/`에 생성 |
| 빌드 결과 미리 보기 | `npm run preview` | Vite 정적 미리 보기 |
| 로컬 D1 스키마 적용 | `npx wrangler d1 migrations apply word-app-db --local` | 로컬 DB에만 적용 |
| Pages Functions와 로컬 D1을 포함한 실행 | `npm run build && npx wrangler pages dev dist` | README 기준 `http://localhost:8788` |
| 운영 배포 (승인된 별도 작업에서만) | `npm run deploy` | 빌드 후 `npx -y wrangler@4 pages deploy dist --project-name english-voca-note-app --branch main --commit-dirty=true` 실행. Windows의 `deploy_cloudflare.bat`도 같은 npm 스크립트를 호출 |

배포 주소: `https://english-voca-note-app.pages.dev`. 배포 스크립트는 작업 트리에 변경이 있어도 실행할 수 있도록 설정되어 있다.

- 작업 전후 `git status --short --branch`로 변경 범위를 확인하고, 다른 작업자의 변경을 되돌리거나 포함하지 않는다.
- D1 작업 전 대상 DB와 `--local`·`--remote`를 확인한다. 운영 DB는 다른 앱과 공유한다(아래 공용 D1 주의점 참고).
- 배포 전 `npm run build`가 성공하는지 확인한다.

## 핵심 폴더와 파일

| 경로 | 역할 |
| --- | --- |
| `src/App.jsx`, `src/pages/` | 해시 라우팅과 학습 화면: 단어 카드, 듣기 퀴즈, 쓰기 연습, 단어장, 복습, 수업 모드, 학습지, 학생 참여와 교사 현황판 |
| `src/components/RoundList.jsx`, `src/hooks/useSelectedGrade.js` | 듣기/읽기(단어 카드)와 쓰기 연습의 공통 회차 목록 및 학년·학기 선택 공유 |
| `src/data/all_rounds.json`, `data/vocab/`, `scripts/merge_examples.py` | 웹 어휘 데이터, 어휘·예문 원본, 예문을 웹 JSON에 반영하는 스크립트 |
| `src/utils/progress.js`, `src/utils/classSync.js`, `src/utils/pronounce.js` | 로컬 학습 기록·복습, 학급 참여·채점 기록 전송, 브라우저/서버 발음 인식 분기 |
| `functions/api/[[path]].js`, `functions/api/stt.js` | 학급·학생·채점·현황판 API와 별도의 서버 음성 인식 API |
| `wrangler.toml`, `migrations/` | Pages 프로젝트, D1·Workers AI 바인딩, D1 스키마 |
| `public/sw.js`, `public/manifest.webmanifest` | PWA 오프라인 캐시와 설치 설정 |
| `native/app/`, `native/src/data/all_rounds.json` | 별도 Expo 앱 화면과 자체 어휘 데이터 |

## 공용 D1 주의점

- `wrangler.toml`의 `DB` 바인딩은 `note.allforedu.kr`과 `voca.allforedu.kr`의 단어 앱이 공유하는 `word-app-db`를 가리킨다. 이 앱의 테이블에는 `voca_` 접두사를 쓰고, 마이그레이션 이력은 다른 앱과 섞이지 않도록 `voca_migrations`에 기록한다. 다른 앱의 테이블·이력은 건드리지 않는다.
- `0001_init.sql`은 학급·학생·기기 토큰·채점 기록 테이블을 만든다. `0002_stt_usage.sql`은 음성 인식 호출량 제한에 쓰이는 `voca_stt_usage`를 만든다. 서버 인식은 `AI` 바인딩을 사용한다.
- `/api/join`은 기존 학생이 다시 참여해도 새 기기 토큰의 해시를 D1에 기록하며, `/api/stt`도 유효한 요청의 호출량 제한을 확인할 때 D1 카운터를 갱신한다. 두 API 모두 운영에서 읽기 전용 점검용으로 호출하면 안 된다.

## 최근 작업 (`git log -10`, 최신순)

- 2026-11-22 `b0eb3cb` — 쓰기 연습에서 힌트를 보고 맞혔더라도 이미 오답으로 기록된 단어가 아니면 정답으로 기록.
- 2026-11-21 `a5c7e3a` — 학년·학기별 회차 번호를 표시하고 회차 카드를 가운데 정렬.
- 2026-11-21 `d83bc9f` — 듣기 퀴즈 초점 이동을 수정하고 답을 고르기 전 다음 문제로 넘어가지 않도록 변경.
- 2026-11-21 `4b6eede` — 발음 녹음 개선, 학생을 삭제할 때 해당 학생의 학습 기록과 기기 토큰도 함께 삭제하는 기능 추가.
- 2026-11-21 `fda0d82` — 공용 D1 전환 PR #1 병합.
- 2026-11-21 `b8d4e00` — D1 바인딩을 공용 DB `word-app-db`로 변경.
- 2026-11-21 `4d8d04d` — Chrome·Edge·Whale 발음 기능 호환 대응, 버튼 통일과 CSS 정리.
- 2026-11-21 `20e656e` — 수업 모드·쓰기 연습·듣기 퀴즈·학습지·빈 화면 UI 정리.
- 2026-11-21 `ca806c7` — 회차 목록과 단어 카드 화면 UI 정리.
- 2026-11-21 `9ecd057` — 휴대폰 상단 메뉴가 학년·학기 선택을 가리던 문제 수정.

## 알려진 남은 일

- 확인 필요: 실제 브라우저에서 모바일 학년·학기 선택, 회차 카드, 듣기 퀴즈의 초점·다음 문제 버튼, 쓰기 힌트 후 정답 기록을 점검한다.
- 확인 필요: 실제 마이크로 권한 허용·거부, 녹음, 인식 결과 표시까지 점검한다. 코드상 Chrome은 조건에 따라 Web Speech를 우선 사용하고, Edge·Whale은 서버 경로를 사용하므로 두 경로를 구분해서 확인한다. 실제 음성 전송과 운영 API 호출은 별도 승인이 필요하다.
- 확인 필요: Expo 앱의 어휘를 웹과 동기화할지, 동기화한다면 어느 범위까지 맞출지 결정한다.

## 점검 결과 (codex·agy, 2026-12-03)

codex(코드 리뷰)가 찾은 버그 6건은 Claude가 코드로 확인하고 고쳤다(커밋 전, 배포 전).

| 버그 | 고친 곳 |
| --- | --- |
| 분당 제한(IP당 150회)으로 거절한 음성 인식도 전체 일일 한도(3000회)를 깎음 | `functions/api/stt.js`: 분당 카운터를 먼저 올리고, 통과할 때만 일일 카운터를 올림 |
| 학생 삭제 중 '나가기'를 누르면 삭제 뒤 현황판과 세션이 다시 살아남 | `src/pages/Teacher.jsx`: 나가기 뒤에 끝난 요청 결과는 버림 |
| `1000`처럼 숫자만 넣으면 회차 번호로만 찾아 숫자 뜻 단어를 못 찾음 | `src/utils/round.js`: 맨 숫자는 번호가 안 맞으면 단어·뜻에서도 찾음(`5회`, `1.`, `3-1 1`은 번호만) |
| 쓰기 연습에서 맞힌 뒤 같은 화면에서 틀리게 다시 내면 오답도 기록됨 | `src/pages/ScrambleGame.jsx`: 정답을 기록한 단어는 오답으로 기록하지 않음 |
| 수업 모드에서 버튼에 초점을 두고 Space·Enter를 누르면 카드가 넘어감 | `src/pages/ClassMode.jsx`: 초점이 버튼에 있으면 단축키를 무시 |
| 현황판 학생 줄을 키보드로 열 수 없어 '이 학생 삭제'에 닿지 못함 | `src/pages/Teacher.jsx`: 줄에 `tabIndex`, Enter·Space, `aria-expanded` 추가 |

agy(데이터 QA) 결과: 빌드 성공. `all_rounds.json`은 84회차·749단어로 README와 같고, 빈 값·중복 id·회차 안 중복 단어가 없다. `examples.tsv`와 예문이 모두 일치한다. 참고할 점:
- `grandfather (grandpa)`, `P.E. (physical education)`처럼 괄호 안 표현만 말하거나 쓰면 오답이다(README의 "괄호 앞 핵심어" 규칙대로). 괄호 안 말도 인정할지는 정할 일이다.
- 61회차의 `play (the piano)`와 `play (soccer)`는 쓰기 연습 정답이 둘 다 `play`다. 듣기 퀴즈는 괄호 안까지 읽어 주므로 헷갈리지 않는다.
- 24회차 `P.E. (physical education)`와 68회차 `P.E. (Physical Education)`는 대소문자와 그림 파일 이름이 다르다.
