# CodeBlue Rush 웹 배포

사이트: https://codeblue-rush.hyunu0703.workers.dev

Unity 버전은 6000.3.23f1이며, Cloudflare Workers는 `wrangler.jsonc`에 따라 `web` 폴더를 배포한다. Cloudflare는 Unity 빌드를 수행하지 않는다.

## 현재 배포 파일

`web/index.html`은 다음 세 파일을 함께 사용한다.

- `web/Build/web.data.831537a62aea.unityweb`
- `web/Build/web.framework.js.bcb9182a3f1c.unityweb`
- `web/Build/web.wasm.21cf01c9b644.unityweb`

세 파일은 같은 Unity 빌드 산출물과 압축 해제 후 바이트 단위로 일치함을 확인했다. 파일명의 해시는 압축된 파일의 SHA-256 앞 12자리이며, 이전 배포 파일과 URL을 구분한다. Unity 기본 로더의 Brotli 압축 해제를 사용하므로 `Content-Encoding` 설정이 필요하지 않다. `web/_headers`는 HTML에 `no-store`를 설정하고 `.unityweb` 파일에 바이너리 Content-Type을 지정한다.

## 확인한 오류와 수정

1. 기존 `web.wasm.unityweb`은 Brotli 압축 데이터가 잘려 압축 해제가 실패했다.
2. 대체 gzip 파일은 서버 응답의 `Content-Encoding: gzip` 누락으로 실행에 실패했다.
3. WebAssembly 압축 문제를 해결한 뒤 공개 사이트에서 초기화 중 `Maximum call stack size exceeded`를 재현했다. 파일 비교 결과, 기존 `.data`의 `Il2CppData/Metadata/global-metadata.dat`가 WebAssembly와 JavaScript에 대응하는 Unity 빌드의 메타데이터와 달랐다. `data.unity3d`, `boot.config`도 달랐다. 같은 빌드 산출물에서 데이터 파일을 다시 압축하고, 세 파일 모두 해시가 포함된 URL로 연결했다.

Unity 버전, 패키지, 게임 스크립트와 씬 설정은 변경하지 않았다. 기존 빌드 파일은 보존하지만 현재 HTML에서는 위의 새 파일만 참조한다.

## 배포

Git 연동 배포라면 `web/index.html`, `web/_headers`와 새 빌드 파일 세 개를 모두 커밋하고 푸시한다. 새 바이너리 파일을 빠뜨리지 않는다.

CLI로 배포할 경우 저장소 루트에서 실행한다.

```powershell
npx wrangler login
npx wrangler deploy
```

npm/npx가 없는 현재 Codex 환경에서는 번들된 pnpm을 사용할 수 있다.

```powershell
$pnpmPath = "$env:USERPROFILE/.cache/codex-runtimes/codex-primary-runtime/dependencies/node/node_modules/pnpm/bin/pnpm.cjs"
node $pnpmPath dlx wrangler login
node $pnpmPath dlx wrangler deploy
```

## 검증 범위와 배포 후 확인

Unity 6000.3.23f1에서 생성된 동일 빌드의 데이터, JavaScript, WebAssembly와 새 파일의 압축 해제 결과가 일치함을 확인했다. 실제 배포용 Unity 로더의 Brotli 인식 및 압축 해제 코드로 세 파일을 복원하고 WebAssembly 유효성을 검사했다. 데이터 파일의 항목 범위와 IL2CPP 메타데이터 원본 일치도 확인했다.

공개 사이트의 기존 초기화 오류는 브라우저에서 재현했다. 수정본의 브라우저 게임 시작과 씬 전환은 미검증이며, 배포는 사용자가 수행한다.

1. 배포 후 사이트를 `Ctrl+Shift+R`로 새로고침한다.
2. Network에서 위의 해시 포함 파일 세 개가 모두 200으로 응답하는지 확인한다.
3. 로딩 바가 사라지고 Start 화면의 게스트 로그인 버튼이 표시되는지 확인한다.
4. Console에 `expected magic word`, `Maximum call stack size exceeded` 오류가 없는지 확인한다.
5. 로그인 후 시작 버튼을 눌러 Waiting 씬으로 진입하는지 확인한다.

다음 Unity 빌드부터는 HTML, loader, framework, wasm, data를 같은 빌드에서 함께 배포한다. 서로 다른 빌드의 WebAssembly와 IL2CPP 메타데이터를 조합하지 않는다.

공식 근거: [Unity 6.3 웹 배포 및 Decompression Fallback](https://docs.unity.com/en-us/engine/6000.3/manual/platform-specific/webgl/building-distribution/deploying), [Cloudflare Workers 정적 파일 헤더](https://developers.cloudflare.com/workers/static-assets/headers/).
