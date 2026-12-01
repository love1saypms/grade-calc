# 학기말 성취도 계산 웹앱 (grade-calc)

지필·수행평가 반영비율과 분할점수로 학기말점수·성취도를 계산하는 웹앱.

## 구조
- `public/index.html` — 앱 본체 (단일 HTML, SheetJS CDN 사용)
- `supabase/` — Supabase 설정·마이그레이션 (`npx supabase ...`로 실행, CLI는 devDependency)

## 도구 (Windows, PowerShell)
- GitHub: `gh` (winget 설치) — 저장소 생성·푸시
- Vercel: `vercel` (전역 설치) — 배포
- Supabase: `npx supabase` — 전역 설치 아님
- 로컬 실행: `npm run dev` → http://localhost:3000

## 연결된 서비스
- GitHub: love1saypms/grade-calc (비공개), `main`에 push하면 Vercel이 자동 배포
- Vercel: 프로젝트 grade-calc, 공개 주소 https://grade-calc-beta.vercel.app
- Supabase: 조직 grade-calc, 프로젝트 ref `glaxtobjjgxmjbjwxiwt` (서울 ap-northeast-2, 무료), 이 폴더에 link됨
- `.env.local`(커밋 안 됨): SUPABASE_URL, SUPABASE_PUBLISHABLE_KEY, SUPABASE_DB_PASSWORD
- DB 명령 전에 `$env:SUPABASE_DB_PASSWORD`를 .env.local 값으로 설정

## 주의
- 학생 개인정보(학번·이름·점수)를 서버에 저장하는 기능은 사용자 확인 후에만 추가.
- 비밀키(.env)는 커밋 금지. Supabase service_role 키는 브라우저 코드에 넣지 않음.
- 이 폴더는 Google Drive 밖(C:\Users\user\projects)에 둔다 — 동기화 폴더에서는 git/node_modules가 깨질 수 있음.
