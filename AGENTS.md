<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->



## 프로젝트 개발 지침

- 개인 블로그, 관리자 글 작성·편집, 미디어 업로드 및 세계 시간 도구를 제공한다. Next.js 16 App Router, React 19, TypeScript, Tailwind CSS 4, Supabase, Cloudinary를 사용한다.
- `app/`은 페이지와 Route Handler, `lib/`는 인증·게시글·Supabase 연동, `public/`은 정적 자산, `posts/`는 저장소 내 마크다운을 관리한다.
- 확인된 환경은 Node.js 24.22.3과 npm 11.19.1이다. `npm ci` 후 `npm run dev`로 포트 8080에서 실행한다. `npm run lint`, `npm run build`로 검사하고 빌드 후 `npm start`로 운영 모드를 확인한다.
- 관리자·Supabase·Cloudinary 설정은 서버 코드에서 참조하는 이름을 확인해 PC별 `.env.local` 등에 준비한다. `NEXT_PUBLIC_` 값은 클라이언트에 노출되는 용도로만 쓰고 관리자 및 서비스 역할 키는 서버에 둔다.
- 기존 화면과 게시글 동작, 관리자 경계 및 데이터 형식을 유지한다. `migrate.mjs` 실행, 운영 데이터 변경, Vercel 배포는 대상과 영향을 확인하고 승인 후 진행한다.

## 두 노트북에서 이어서 작업하기

- 새 Codex 채팅에서는 저장소 루트의 이 파일과 `PROJECT_STATUS.md`를 먼저 읽는다. `git status --short --branch`와 `git branch -vv`로 실제 작업 브랜치와 로컬 변경을 확인한다.
- 처음에는 해당 프로젝트의 GitHub 저장소를 독립된 폴더에 복제한다. 이미 복제했다면 작업 트리의 변경을 확인한 후 `git fetch origin`으로 원격 상태를 확인하고, 필요한 브랜치에서만 갱신한다. 환경 설정과 의존성은 각 PC에서 별도로 준비한다.
- 작업이 끝나면 완료 사항, 검증 결과, 남은 일과 재개 지점을 `PROJECT_STATUS.md`에 갱신한다. 개발 규칙이나 구조가 바뀌면 이 파일에도 반영한다.
- 커밋 전 `git diff --cached`로 포함 범위를 확인한다. 로컬 변경을 임의로 초기화하거나 다른 브랜치로 옮기지 않는다. Push와 운영 배포는 사용자 승인 후에 진행한다.
- 비밀번호, 토큰, API 비밀 키, 개인 설정, `.codex/`, 채팅 기록, 임시 파일과 로컬 DB는 공유하지 않는다. 이미 추적 중인 파일은 ignore 규칙만으로 제외되지 않으므로 별도로 확인한다.
- 새 웹·Windows 프로젝트도 독립 Git 저장소로 만들고 첫 작업에서 두 한국어 관리 파일을 둔다.
