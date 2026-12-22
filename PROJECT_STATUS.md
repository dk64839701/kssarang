# My Blog 작업 상태

- 로컬 경로는 `C:\Projects\kssarang`이고 개발 포트는 8080이다. 로컬 작업 브랜치 `security/transitive-deps-20261217`의 업스트림은 `origin/security/transitive-deps-20261217`이다. [GitHub 저장소](https://github.com/dk64839701/kssarang)

## 병합 및 운영 배포

- PR #1은 관리자 편집·로그인 화면과 주제 캐러셀의 ESLint 오류·경고를 수정했다. 수정 파일 3개를 `main`에 병합했으며 병합 커밋은 `91f31f5`다. 로컬 lint는 오류·경고 0건이었고 TypeScript 검사도 통과했다. Vercel 운영 자동 배포가 성공했다. [PR #1](https://github.com/dk64839701/kssarang/pull/1) · [Vercel 배포](https://vercel.com/dk64839701-2158s-projects/my-blog/8F7fKBxYcYaHavRci4ZAqm1nEHNC)
- PR #2는 `a81022d`의 `package-lock.json` 변경만 `main`에 병합했다. 병합 커밋은 `4cbd8e8`이다. 임시 복사본에서 `npm ci`, lint, TypeScript 검사, 프로덕션 빌드가 통과했다. `npm ci`는 `sharp`와 `unrs-resolver`의 설치 스크립트 허용 목록 경고를 표시했다. [PR #2](https://github.com/dk64839701/kssarang/pull/2)
- PR #2 병합 후 Vercel 자동 배포가 성공했다. 배포 상세에서 소스 커밋 `4cbd8e8`, `Production · Current`, `Ready`, 운영 도메인 `my-blog-seven-indol-50.vercel.app` 연결을 확인했다. [Vercel 배포](https://vercel.com/dk64839701-2158s-projects/my-blog/AWzLvo3cykHdcDy8PMszaL4p7pVf)

## 운영 브라우저 확인

- 홈페이지에 최근 글이 표시됐고, 블로그 목록에서 글을 선택해 상세 제목과 본문이 열리는 것을 확인했다. [홈페이지](https://my-blog-seven-indol-50.vercel.app/) · [블로그 목록](https://my-blog-seven-indol-50.vercel.app/blog) · [확인한 글](https://my-blog-seven-indol-50.vercel.app/blog/my-first-post)
- 캐러셀 이미지는 테스트 화면에서 한 장이 640×420px, 두 장은 각각 320×420px로 표시됐다. 약 10초 후 `여행`에서 `한국 & 아제르바이잔`으로 자동 전환됐고, 이전·다음 버튼과 `수동 전환 중` 표시도 확인했다.

## 남은 보안 권고

PR #2의 잠금 파일을 npm 공개 권고와 대조한 결과 아래 패키지 버전에 대한 권고가 남아 있었다. 이 목록은 검토 당시 설치 버전 기준이다.

| 패키지 | 권고 대상 버전 | 권고 예시 |
| --- | --- | --- |
| `next` | `16.2.5` | [GitHub 권고](https://github.com/advisories/GHSA-26hh-7cqf-hhc6) |
| `postcss` | `8.4.31`, `8.5.14` | [GitHub 권고](https://github.com/advisories/GHSA-fxqj-rqcc-2cmp) |
| `sharp` | `0.34.5` | [GitHub 권고](https://github.com/advisories/GHSA-wq5f-xc86-pv6w) |
| `minimatch` | `10.2.5` | [GitHub 권고](https://github.com/advisories/GHSA-g3hv-75wg-m249) |
| `zod` | `4.4.3` | [GitHub 권고](https://github.com/advisories/GHSA-mrhx-c7xc-m3w5) |
