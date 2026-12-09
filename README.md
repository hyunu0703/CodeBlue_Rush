# CodeBlue Rush 웹 배포

사이트: https://codeblue-rush.hyunu0703.workers.dev

Cloudflare Workers는 `wrangler.jsonc`의 설정에 따라 `web` 폴더를 배포한다.
Unity 프로젝트 버전은 6000.3.23f1이다.

## 로딩 오류 수정 내용

기존 `web/Build/web.wasm.unityweb`은 Brotli 압축 데이터가 중간에 잘려 압축 해제가 실패한다.
공개 서버의 파일도 로컬 손상 파일과 SHA-256 해시가 같음을 확인했다.

현재 `web/index.html`은 정상적인 `Build/web.wasm.gz`를 사용한다.
`web/_headers`는 이 파일에 `Content-Encoding: gzip`과
`Content-Type: application/wasm`을 설정한다. 세 파일을 함께 배포해야 한다.
데이터와 JavaScript의 `.unityweb` 파일은 기존 Unity 로더의 압축 해제 기능을 사용한다.

## 배포

저장소 루트에서 Cloudflare 계정에 로그인하고 기존 Worker를 갱신한다.

```powershell
npx wrangler login
npx wrangler deploy
```

이 작업 환경처럼 npm/npx가 없으면, 번들된 pnpm으로 실행할 수 있다.

```powershell
$pnpmPath = "$env:USERPROFILE/.cache/codex-runtimes/codex-primary-runtime/dependencies/node/node_modules/pnpm/bin/pnpm.cjs"
node $pnpmPath dlx wrangler login
node $pnpmPath dlx wrangler deploy
```

배포 시 `web/Build/web.wasm.gz`와 `web/_headers`가 포함되어야 한다.
Unity에서 `web` 폴더를 다시 빌드하면 HTML과 빌드 파일이 바뀔 수 있으므로,
실제 출력 파일과 HTML의 경로, 압축 방식, 서버 응답 헤더를 다시 확인한다.
손상된 `.unityweb` 파일의 확장자만 `.gz`로 바꾸면 해결되지 않는다.

## 배포 후 확인

1. 사이트를 열고 `Ctrl+Shift+R`로 새로고침한다.
2. 개발자 도구 Network에서 `Build/web.wasm.gz`가 200으로 응답하고,
   응답 헤더가 `Content-Encoding: gzip`, `Content-Type: application/wasm`인지 확인한다.
3. 로딩 바가 사라지고 게임의 시작 화면이 표시되는지 확인한다.
4. Console에 `both async and sync fetching of the wasm failed` 오류가 없는지 확인한다.

로컬 검사에서 교체 파일의 gzip 압축 해제와 `WebAssembly.validate`가 통과했고,
HTML이 참조하는 데이터, JavaScript, WebAssembly 파일이 모두 존재함을 확인했다.
브라우저 실행 환경에서 로컬 서버에 접속할 수 없어 게임 시작은 미검증이다.

압축 응답 설정 근거:
[Unity 6.3 웹 배포 문서](https://docs.unity.com/en-us/engine/6000.3/manual/platform-specific/webgl/building-distribution/deploying),
[Cloudflare Workers 정적 파일 헤더 문서](https://developers.cloudflare.com/workers/static-assets/headers/).
