---
name: myiam
description: myiam-cli로 MyIAM 서비스 설정(로그인 방법, 약관, 정책, 사용자 필드·커스텀 가입 정보, UI 테마, 로그인·가입 화면 문구, OAuth2 클라이언트, API 설정, 2단계 인증 정책)을 관리한다. 서비스 설정을 읽기/생성/수정/삭제/순서변경 하거나, 소속 조직(테넌트)·등급·멤버나 MyIAM과의 서비스 합의(약관 직접 관리) 상태를 조회하거나, SDK 연동에 필요한 .env 값(service_uid, client_id, redirect uri, api/issuer URL)을 얻거나, 인증/대상 서비스 선택이 필요하거나, 서비스를 처음 만들고 API Key·Client Secret을 발급받는 방법을 안내하거나, 앱에 MyIAM 로그인·가입 콜백·회원 탈퇴·계정 관리 화면(비밀번호·프로필·패스키·2단계 인증)을 붙이거나 로그인 오류의 원인을 찾을 때 사용한다.
---

# MyIAM CLI

MyIAM 서비스의 관리자 패널 설정을 터미널에서 관리한다. 관리할 서비스는 `service use`로 고르고, 서버 주소와 CLI 자체 식별자는 빌드 타임에 바이너리에 내장되어 있어 실행 시점 설정이 없다.

이 CLI를 사용하려면 먼저 [myiam.io](https://myiam.io)에 가입해 관리할 서비스를 보유하고 있어야 한다 — 가입 및 서비스 생성은 웹 콘솔에서만 가능하며, CLI는 이미 존재하는 서비스의 설정만 관리한다.

MyIAM 서비스 자체(개념, 패널 필드별 의미 등)에 대한 문서 목차는 https://myiam.io/llms.txt, 전체를 한 파일로 받으려면 https://myiam.io/llms-full.txt(약 500KB) — 이 스킬은 CLI 사용법과, 설정에 맞춰 [앱 쪽에서 무엇을 읽고 구현할지](#회원-흐름을-구현할-때-읽을-문서)만 다룬다.

**myiam.io 문서를 직접 읽을 때는 주소 끝에 `.md`를 붙인다**(`https://myiam.io/docs/quickstart/react.md`). `.md` 없는 주소는 JavaScript로 그리는 화면이라 웹 조회 도구로 받으면 본문이 없다. 사용자에게 링크로 줄 때는 `.md`를 뗀 주소를 준다.

## 설정 (패널 명령 전에 반드시 필요)

```bash
myiam-cli login                       # 브라우저 device-code 플로우, 이전에 선택한 대상 서비스를 복원
myiam-cli service list                # 관리 가능한 서비스 목록 (기본 출력이 JSON)
myiam-cli service use <uid>           # 이후 모든 패널 명령의 대상 서비스 선택
myiam-cli service select              # 목록 조회 + 대화형 선택을 한 번에 (사람용; 에이전트는 list + use 사용)
myiam-cli whoami                      # 로그인한 계정(uid, email)과 선택된 대상 서비스(uid, label, 내 역할) 확인
myiam-cli logout                      # 저장된 인증 정보 삭제
myiam-cli console [page]              # 웹 콘솔을 브라우저로 연다 (CLI에 없는 작업은 전부 여기서)
```

`login`은 인터랙티브 프롬프트 없이(헤드리스/CI에서도 그대로 동작) JSON 출력에 `target_service_uid`와 함께 `target_service_label`/`services`(접근 가능한 서비스 전체 목록, `service list`와 동일한 형태)를 담아 보여준다 — 이전에 선택한 서비스가 있으면 복원하고, 없으면 첫 번째 서비스를 자동 선택한다. `target_service_label`/`services`는 best-effort라 이미 서비스가 선택돼 있는 상태에서 이 부가 조회만 실패하면 로그인 자체는 성공한 채로 두 필드만 빠질 수 있고, `--quiet`에서는 애초에 조회하지 않아 항상 빠진다. 다른 서비스로 바꾸려면 `service use <uid>`(에이전트) 또는 `service select`(사람, 대화형)를 사용한다.

`login`/`logout`/`console`/`--preview`가 여는 브라우저는 `MYIAM_BROWSER` 환경변수로 고른다: 미설정은 OS 기본, `none`(열지 않음 — URL은 stderr에 출력된다), `chrome`/`firefox`/`edge`/`brave`, `safari`/`arc`(macOS 전용), `terminal-browser`(현재 터미널 탭의 terminal-browser에 새 탭, 없으면 분할 창으로 새로 띄움), `custom`(`MYIAM_BROWSER_COMMAND='firefox --private-window %s'`처럼 명령 지정, 셸을 거치지 않음). 실행에 실패하면 경고 후 OS 기본 브라우저로 연다. `login`과 `logout`은 같은 브라우저로 열어야 로그아웃 때 그 브라우저의 myiam 세션 쿠키가 정리된다.

### 웹 콘솔을 열어야 할 때는 `console` — `open`/`xdg-open`을 직접 실행하지 않는다

서비스 생성, API Key·Client Secret 발급, 가입자 관리처럼 CLI에 명령이 없는 작업은 웹 콘솔에서만 가능하다. 이때 **반드시 `myiam-cli console <page>`를 쓴다** — `open`/`xdg-open`/`start`를 직접 부르면 사용자가 `MYIAM_BROWSER`로 고른 브라우저(로그인돼 있는 그 브라우저)를 건너뛰게 된다. URL은 항상 stderr에도 출력되므로 브라우저를 못 여는 환경에서도 사용자에게 줄 주소가 나온다.

```bash
myiam-cli console                # 콘솔 홈
myiam-cli console new-service    # 서비스 생성 (/startup)
myiam-cli console api            # API 설정 — API Key 발급
myiam-cli console oc             # OAuth2 클라이언트 — Client Secret 발급
myiam-cli console user           # 가입자 목록 (CLI 미지원 영역)
myiam-cli console agreement      # 약관 직접 관리 합의 — 동의·해지 신청 (CLI는 조회만)
myiam-cli console docs           # 개발 문서
```

그 밖에 `home` `main` `information`(`info`) `ui` `login-type`(`lt`) `field` `term` `policy` `tier` `tenant`를 받고, 이름이 없는 페이지는 `/`로 시작하는 경로를 그대로 준다(`myiam-cli console /service/term/<uid>/detail`). 전체 목록은 `myiam-cli schema`의 `commands.console.pages`. 콘솔이 보여주는 서비스는 콘솔 자신의 선택을 따르므로, CLI의 `service use`와 다른 서비스를 보고 있을 수 있다 — 사용자에게 콘솔 화면의 서비스명을 확인하도록 안내한다.

`service`/`oauth2-client` 패널 명령은 모두 대상 서비스 선택(`My-Target-Service` 헤더)이 필요하다 — `service use` 전에 호출하면 `TARGET_SERVICE_REQUIRED` 에러가 난다. `config get`/`set`은 없음 — 실행 시점에 바꿀 수 있는 값은 대상 서비스와 위 브라우저 선택뿐이다.

### 서비스를 처음 만드는 경우 — 웹 콘솔에서 생성 + API Key 발급

서비스 생성과 API Key 발급은 CLI에 명령이 없다. `service list`가 빈 배열(`[]`)이거나 사용자가 "새 서비스를 만들고 싶다"고 하면 CLI 명령을 찾지 말고, **`myiam-cli console new-service`로 서비스 생성 페이지를 열어준 뒤** 아래 순서를 안내한다 (`open`/`xdg-open`을 직접 실행하지 않는다 — 위 [웹 콘솔을 열어야 할 때](#웹-콘솔을-열어야-할-때는-console--openxdg-open을-직접-실행하지-않는다) 참고. 브라우저를 열 수 없는 환경이면 이 명령이 stderr에 출력한 URL을 그대로 제시한다).

1. **가입/로그인 후 관리자 콘솔에서 서비스를 생성한다.**
2. **API Key 발급** — `myiam-cli console api`로 열고 **API 설정** 섹션의 **키 아이콘**을 클릭한다. 같은 섹션에서 Endpoint와 서비스 UID도 보인다. (문서: https://myiam.io/docs/admin/service/api-settings)
3. API Key는 **생성 순간 한 번만 표시**되므로 그 자리에서 앱의 설정(`.env` 등)에 붙여넣도록 안내한다 — 어느 변수에 둘지는 [발급된 키를 앱에 넣는 위치](#발급된-키를-앱에-넣는-위치) 참고. 이후 콘솔·CLI 어디서도 원본을 다시 볼 수 없고, 잃어버리면 재생성해야 하며 **재생성하면 기존 키는 즉시 무효화**된다 — 이미 운영 중인 서비스라면 재생성 전에 사용자에게 확인한다.
4. 사용자가 완료했다고 하면 CLI로 돌아와 이어간다:

```bash
myiam-cli login                  # 아직 로그인 전일 때만 (service list는 매번 서버를 새로 조회하므로 재로그인 불필요)
myiam-cli service list           # 새 서비스가 보이는지 확인
myiam-cli service use <uid>
myiam-cli service api read       # created_at이 채워졌으면 API Key 발급 완료
myiam-cli service env            # 나머지 .env 값
```

**Client Secret은 이 단계에서 만들지 않는다 — 필요할 때만 발급한다.** PKCE 퍼블릭 클라이언트(`client_authentication_methods=none`)는 시크릿을 전혀 쓰지 않으므로, 앱 구조가 정해져 [퍼블릭 vs 서버 클라이언트](#퍼블릭-클라이언트pkce-vs-서버-클라이언트)를 고른 뒤 서버 클라이언트(`client_secret_basic`/`client_secret_post`)일 때만 발급을 안내한다.

키 값 자체를 대화에 붙여넣어 달라고 요청하지 않는다 — 사용자가 직접 `.env`에 넣게 하고, 에이전트는 `created_at`/`client_secret_issued_at`으로 발급 여부만 확인한다.

## 출력

모든 명령은 구조화된 JSON을 stdout에 출력한다: 성공 시 `{"ok": true, "data": ...}`, 실패 시 stderr에 `{"error", "code", "hint"}` — `error`에는 HTTP 상태와 서버 `_message`가 함께 담긴다.

**종료 코드로 다음 행동을 가른다 — 재시도해도 되는 것은 `3`뿐이다.**

| 종료 | 코드 | 다음 행동 |
|---|---|---|
| 1 | `AUTH_REQUIRED` | 미로그인, 또는 서버가 토큰·세션 갱신을 거부 → 사용자에게 `myiam-cli login` 안내. 단순 만료는 CLI가 알아서 갱신하므로 이 코드로 오지 않는다 |
| 2 | `FORBIDDEN` | 역할 부족 → 관리자 콘솔이나 권한 있는 계정 필요 |
| 3 | `SERVER_ERROR`(5xx) / `REQUEST_ERROR`(서버 도달 실패) | 잠시 후 같은 명령 재시도 |
| 4 | `NOT_FOUND`, `REQUEST_INVALID`, `TARGET_SERVICE_REQUIRED`, `INPUT_ERROR`, `PARSE_ERROR`, `VALIDATION_ERROR` | 요청을 고쳐야 한다 — uid 확인, 리소스 상태 확인(예: DRAFT 아닌 약관은 `publish` 불가), stdin·플래그 수정 |

공통 플래그: `--output, -o json|table` (기본 json), `--quiet, -q` (성공 시 출력 생략).

## 입력 관례

- **중첩되거나 복잡한 데이터는 stdin이 기본 입력 방식이다.** 개별 플래그는 자주 바뀌는 단일 필드용으로만 존재한다.
- stdin으로 패널 JSON을 읽는 명령은 두 부류로 나뉜다. `--from-stdin` **플래그**를 붙여야 하는 명령(`oc update`, `service field create`, `service policy create`, `service term create`, `service login-type create`/`update`, `service information/ui/api update`)과, 플래그 없이 인자만 주면 항상 stdin을 읽는 명령(`*-detail create`/`update`, `service policy/term/field update`, `position`/`update-sections` 전부)이 있다 — 후자에 `--from-stdin`을 붙이면 `unknown flag` 에러가 난다. 헷갈리면 `myiam-cli schema`에서 해당 명령의 `options`에 `--from-stdin`이 실제로 있는지로 구분한다.
- 모든 stdin 명령은 `{"data": {...패널 필드...}}` 형태를 받는다 — 이는 `read`의 출력 형태와 같아서 `read | jq '{data:.data}' | update` 파이프라인이 그대로 성립한다 (`update` 끝에 `--from-stdin`을 붙일지는 위 구분을 따른다).
- `--from-stdin` 플래그가 있는 명령이라도 개별 플래그(`--label` 등)와 동시에 주면 에러가 난다 — stdin이 패널 전체를 대체하므로 병합되지 않고, 하나만 골라야 한다.
- 리소스 자신의 식별자, 그리고 `list`에 반드시 필요한 상위 UID는 항상 위치 인자 `<uid>`다 (필수 플래그가 아님) — 예: `service policy-detail list <service-policy-uid>`, `service term-detail read <uid>`.

## 조직 / 테넌트 (`tenant`, 별칭 `org`) — 조회 위주

서비스는 조직(테넌트)에 속할 수 있고, **유료 등급은 서비스가 아니라 그 조직이 가진다**. 대상 서비스 선택이 필요 없으며 조직 uid는 위치 인자로 준다.

```bash
myiam-cli tenant list                              # 내가 역할을 가진 조직 + 조직으로 도달 못 하는 내 서비스 2종
myiam-cli tenant read <uid>                        # 이름/등급/상태/소속 서비스
myiam-cli tenant update <uid> --name "새 이름"      # 이름·아이콘만 (OWNER/ADMIN, 즉시 반영)
myiam-cli tenant update <uid> --icon '<svg>...</svg>'  # 인라인 SVG — 한 번 설정하면 API로 비울 수 없다
myiam-cli tenant request list <tenant-uid>         # 요청 이력 — 거절 사유(reason)를 볼 수 있는 유일한 경로
myiam-cli tenant member list <tenant-uid>          # 조직 멤버(역할) 목록
myiam-cli tenant member read <tenant-uid> <service-user-uid>
```

- `tenant list`의 `unassigned_services`는 어느 조직에도 없는 FREE 서비스, `unmanaged_tenant_services`는 조직에 속했지만 **내가 그 조직 역할이 없는** 서비스다(조회만 되고 그 조직 관리는 전부 403). 서비스는 정상 운영된다 — 서비스 역할과 조직 역할은 별개 축이다.
- **삭제 상태는 2단계다.** 삭제를 요청했지만 승인 전이면 `status`는 여전히 `NORMAL`이고 `pending_request_types`에만 `DELETE`가 잡힌다. 승인 후에야 `status: PENDING_DELETE` + `delete_after`가 채워진다.
- 조직 역할은 `OWNER`(조직당 1명) / `ADMIN`(일상 운영은 OWNER와 동등) / `MANAGER`(조회 전용).

- 조직 기능은 관리자 콘솔에서 아직 MyIAM 관리자에게만 열려 있다(정식 오픈 전 임시 게이트). CLI는 게이트를 두지 않고 서버 권한만 따르므로, 콘솔 메뉴에 조직이 안 보인다는 말을 들어도 CLI 조회는 정상이다.
- FREE 등급에서 조직 없이 둘 수 있는 서비스는 2개다. 같은 사람이 OWNER인 조직 없는 서비스들은 FREE 한도 하나(사용자 수·Rate Limit)를 **합산해서** 나눠 쓴다 — 서비스를 하나 더 만들어도 무료 한도가 늘지 않는다. 한 서비스의 사용자 수·호출량이 다른 서비스 때문에 한도에 닿을 수 있으므로, "사용자가 많지 않은데 가입이 막힌다"·"429가 난다"면 같은 소유자의 다른 조직 없는 서비스도 본다. 조직에 속한 서비스는 조직 한도를 합산한다.
- 등급을 올리려는 요청을 받으면 CLI로 시도하지 말고 **관리자 콘솔에서 등급 변경을 요청**하도록 안내한다 — 플랫폼 승인이 필요하고 결제 정보가 얽힌다. `tenant request list`로 그 요청이 승인/거절됐는지는 확인해줄 수 있다.

## OAuth2 클라이언트

```bash
myiam-cli oauth2-client read                      # 별칭: oc read
myiam-cli oc update --redirect-uris "https://a,https://b" --scopes "openid profile"
myiam-cli oc update --post-logout-redirect-uris "https://a"
myiam-cli oc update --grant-types "authorization_code,refresh_token"   # 쉼표 구분, 고정 enum
myiam-cli oc update --auth-methods none           # 쉼표 구분, 고정 enum (none|client_secret_basic|client_secret_post|...)
myiam-cli oc update --meta "..."
myiam-cli oc update --from-stdin                  # 중첩된 client_settings/token_settings (플래그와 동시 사용 불가)
myiam-cli oc token-presets                        # security|balanced|convenience|dev TTL 프리셋
myiam-cli oc update --token-preset balanced       # 프리셋 적용 (다른 필드는 그대로 둠)
```

Client Secret 생성은 CLI에 **없음** — 웹 콘솔 전용 (명확한 사용자 동작 + 1회성 노출이 필요해서 의도적으로 제외). **Client Secret은 서버 클라이언트(`client_authentication_methods`가 `client_secret_basic`/`client_secret_post`)일 때만 필요하다** — PKCE 퍼블릭 클라이언트(`none`)면 발급하지 않는다. 필요할 때는 `myiam-cli console oc`로 연 **서비스 > OAuth2 설정 > Client 기본 정보**에서 Client Secret 옆 **키 아이콘**으로 발급한다(문서: https://myiam.io/docs/admin/service/oauth2-settings). API Key와 마찬가지로 한 번만 표시되고 재생성하면 기존 값이 즉시 무효화된다. `oc read`의 `client_secret_issued_at`이 비어 있으면 아직 발급 전이고, 값 자체는 CLI로 읽을 수 없다.

### 발급된 키를 앱에 넣는 위치

발급된 값은 **MyIAM SDK를 쓰는 앱의 환경변수 파일(`.env` 등)이나 SDK 설정에 사용자가 직접 넣는다** — 콘솔에서 1회만 보이므로 그 자리에서 복사한다. 나머지 값(`service_uid`, `oauth2_client_id`, redirect URI, `api_base_url`, `issuer_url`)은 [`service env`](#sdk-연동값--service-env-하나로-전부)로 한 번에 얻고, 프레임워크별 변수 이름은 각 SDK quickstart 문서를 따른다.

| 앱 형태 | API Key | Client Secret |
|---|---|---|
| 서버(Next.js 서버, Spring Boot, NestJS 등) | 서버 환경변수 | 서버 클라이언트면 서버 환경변수 |
| 웹 SPA(React/Vue 등, `VITE_*`·`NEXT_PUBLIC_*`) | **넣지 않는다** — 번들에 그대로 실린다. REST API가 필요하면 서버에서 Server SDK로 호출 | 넣지 않는다 (PKCE) |
| 모바일(Expo `EXPO_PUBLIC_*`, Flutter `--dart-define`) | 공식 quickstart는 앱에 넣는다. 단 앱 번들에서 추출될 수 있다고 안내하고, 부담되면 `apiKey`를 빼고 `resolveUser`로 자체 백엔드를 경유한다 — 이때 회원가입 완료·사용자 액션 기능은 API Key가 필요하므로 백엔드 쪽에서 처리해야 한다 | 넣지 않는다 (PKCE) |

### 퍼블릭 클라이언트(PKCE) vs 서버 클라이언트

SPA·모바일처럼 시크릿을 숨길 수 없는 앱은 PKCE 퍼블릭 클라이언트로 잡아야 한다. **아래 세 값이 한 세트라 하나만 어긋나도 토큰 교환이 `invalid_client`로 떨어진다.**

| | 퍼블릭(PKCE, SPA/모바일) | 서버(백엔드가 시크릿 보관) |
|---|---|---|
| `client_authentication_methods` | `none` | `client_secret_basic` (또는 `client_secret_post`) |
| `settings.client.require-proof-key` | `true` | 선택 |
| Client Secret | 발급 불필요(앱에 둘 수 없음) | 웹 콘솔에서 발급 필수 |

`scopes`에 **`offline_access`가 없으면 refresh token이 발급되지 않아** access token이 만료되는 순간 로그아웃된 것처럼 보인다 — `authorization_grant_types`에도 `refresh_token`이 같이 있어야 한다. 퍼블릭 클라이언트는 인가 요청에 `scope=offline_access`와 `prompt=consent`를 함께 보내야 받는다 — SDK는 자동으로 붙이고, 주소를 직접 만드는 앱이 `prompt=consent`를 빠뜨리면 로그인은 되는데 `refresh_token`만 없다.

```bash
myiam-cli oc update --auth-methods none \
  --grant-types "authorization_code,refresh_token" \
  --scopes "openid profile offline_access"
myiam-cli oc read | jq '{data: (.data | .client_settings["settings.client.require-proof-key"] = true)}' \
  | myiam-cli oc update --from-stdin
```

- `scopes`는 공백 구분, `authorization_grant_types`/`client_authentication_methods`(`--grant-types`/`--auth-methods`)는 쉼표 구분이다 (뒤 두 개는 고정 enum이라 오타면 `unknown value` 에러가 난다).
- 플래그로 준 값만 바뀌므로 위 세 값은 플래그가 안전하다. `require-proof-key`만 플래그가 없어 stdin 경로로 켜는데, `--from-stdin`은 패널 전체를 대체하므로 반드시 `oc read` 결과에서 시작한다.

## 서비스 개요 / 정보 / UI / 티어 / API

```bash
myiam-cli service main read                       # svc main read — 읽기 전용 대시보드 (약관 목록은 노출 중인 것만)
myiam-cli service main read --preview              # 로컬 브라우저 대시보드로 렌더링, Ctrl+C까지 블로킹

myiam-cli service information read                 # svc info read — 정보·푸터·가입/탈퇴 설정 + 화면 문구
myiam-cli service information update --from-stdin   # label, title, meta, footer, register_user, deregister_user, login, term_consent
                                                     # mfa(2단계 인증 정책)도 여기서 — 아래 참고
                                                     # footer: footerNtype은 "path"(어떤 service policy의 bare path, 예 "terms") 또는 "link"(외부 URL); footerNtitle(LanguageText)은 필수 — 약관(term)은 path가 없어 footer에 못 넣는다, 넣으려면 정책으로도 만들 것

myiam-cli service ui read                           # 테마, 색상, 브랜딩
myiam-cli service ui update --theme DARK            # 단일 필드 플래그
myiam-cli service ui update --from-stdin            # 색상/icon_html (중첩 데이터)
                                                    # light_color/dark_color: primary, on_primary(주 색 버튼 위 글자 — 밝은 주 색이면 짙은 색), danger, fg.*, bg.*, border.* (전체는 `myiam-cli schema`)
myiam-cli service ui preview                        # 실제 로그인 화면을 admin 서버가 렌더링한 그대로 열기 (--page/--theme/--lang, 연 뒤에는 페이지 안 탭/토글/드롭다운으로 계속 전환 가능)

myiam-cli service tier read                         # 읽기 전용: effective_tier(FREE|PRO|ENTERPRISE|UNLIMITED) + 고정 한도 + 소속 조직(tenant) — 조직 없는 FREE 서비스의 한도는 같은 OWNER의 조직 없는 서비스들과 합산

myiam-cli service api read
myiam-cli service api update --allowed-ips "1.2.3.4,5.6.7.8"

myiam-cli service env                               # SDK 연동값 한 번에 (아래 참고)
```

API Key 생성은 CLI에 **없음** — 웹 콘솔 전용([절차](#서비스를-처음-만드는-경우--웹-콘솔에서-생성--api-key-발급)). API Key와 Client Secret 모두 **읽을 수도 없다** — 서버가 해시만 보관하므로 `read` 응답에 값이 없고, `created_at`/`client_secret_issued_at`으로 발급 여부만 알 수 있다.

### SDK 연동값 — `service env` 하나로 전부

**myiam.io 개발 문서(quickstart)의 `.env` 예시에 나오는 값은 API Key/Client Secret을 빼면 전부 `service env` 하나로 얻는다.** 문서를 보고 값을 하나씩 찾아 여러 `read`를 호출하거나 사용자에게 되묻지 말고, 이 명령부터 실행한다.

```bash
myiam-cli service env            # JSON, 서버 1회 호출(/secured/user/context)
myiam-cli service env -o table   # 사람이 .env로 옮겨 적을 때
```

| 출력 필드 | 쓰임 |
|---|---|
| `service_uid` | 서비스 식별자 |
| `oauth2_client_id` | OAuth2 클라이언트 ID |
| `oauth2_redirect_uri` | 로그인 콜백 |
| `oauth2_post_logout_redirect_uri` | 로그아웃 후 이동 주소 |
| `api_base_url` | REST API 서버 |
| `issuer_url` | OIDC issuer 겸 로그인 화면 서버 |

#### 앱 개발을 시작하기 전에: redirect URI 2종을 먼저 등록한다

**앱을 새로 붙이는 작업이면 코드를 쓰기 전에 `redirect_uris`와 `post_logout_redirect_uris`부터 등록한다.** 이 둘이 비어 있거나 실제 앱 주소와 다르면 로그인/로그아웃이 앱으로 돌아올 곳이 없어 SDK 연동이 끝까지 가지 않는다 — 다 만들고 나서 발견하면 디버깅이 가장 오래 걸리는 지점이다. `service env` 결과의 `oauth2_redirect_uri`/`oauth2_post_logout_redirect_uri`가 비었는지부터 확인하고, 비었으면 사용자에게 앱이 뜰 주소를 물어 등록한다.

```bash
myiam-cli oc update \
  --redirect-uris "http://localhost:3000/callback,https://app.example.com/callback" \
  --post-logout-redirect-uris "http://localhost:3000,https://app.example.com"
myiam-cli service env      # 등록 확인
```

- 여러 개는 쉼표로 구분한다. **로컬 개발 주소와 배포 주소를 처음부터 같이** 넣어두면 배포 시점에 다시 손대지 않아도 된다.
- 서버는 등록된 값과 **정확히 일치**할 때만 통과시킨다 — 스킴(http/https), 포트, 경로, 끝 슬래시까지 앱이 실제로 쓰는 값 그대로 넣어야 한다. 모바일이면 커스텀 스킴(`myapp://callback`)이 그대로 들어간다.
- `oc update`는 플래그로 줄 때 현재 설정을 읽어와 준 플래그만 덮으므로 다른 필드는 안전하다. 반대로 `--from-stdin`은 패널 전체를 대체한다.
- **등록한 문자열과 앱 코드의 값이 글자 단위로 같아야 한다.** SDK 초기화의 redirect URI와 로그아웃 호출의 post-logout redirect URI를 여기 등록한 값 그대로(보통 `.env`로) 넣는다 — 로그아웃 호출에 post-logout redirect URI를 빼먹으면 세션은 끊기는데 앱으로 돌아오지 못해 빈 화면에 멈춘다.
- `service env`가 보여주는 redirect URI는 대표값 하나다 — 등록된 전체 목록은 `oc read`의 `redirect_uris`/`post_logout_redirect_uris`로 확인한다.

여기 없는 값은 API Key와 (서버 클라이언트일 때만) Client Secret뿐이고, 읽을 수 없으므로 웹 콘솔에서 발급받아 사용자가 직접 넣어야 한다. 프레임워크별 변수 이름(`VITE_*`, `EXPO_PUBLIC_MYIAM_*` 등)은 CLI가 아니라 각 quickstart 문서에 있다 — 값은 여기서, 이름은 문서에서 가져다 조합한다.

`--preview` (`service main read`, `service information read`, `service ui read`, `svc td read`, `svc pd read`에 있음)는 패널을 로컬 HTML 페이지(`127.0.0.1:0`)로 렌더링하고 브라우저를 연다; JSON 출력에 `preview_url`이 추가된다. 이건 JSON을 보기 편하게 만든 것일 뿐 실제 사용자 화면이 아니다 — 실제 화면은 아래 `service ui preview`로 본다.

예외적으로 `service ui preview`(별도 명령, `service ui read`의 플래그가 아님)는 admin 콘솔이 쓰는 바로 그 실제 preview 엔드포인트를 호출해 로그인/가입 등 실제 사용자 화면을 지금 설정된 브랜딩/테마 그대로 렌더링한다 (목업이 아니라 픽셀 단위로 동일) — `--page`(기본 `login`; login/signup/signup_form/deregister/edit_profile/edit_email/password_set/password_reset/passkey/policy/notice)로 처음 열 화면을, `--theme`(`light`|`dark`)로 테마를, `--lang`(`ko`|`en`|`ja`|`zh`, 기본 `ko`)로 언어를 고른다. 연 뒤에는 명령을 다시 실행하지 않고도 페이지 자체의 탭/Light-Dark 토글/언어 드롭다운으로 계속 바꿔볼 수 있다.

#### 인증 코드를 쓰기 전에: 해당 프레임워크 quickstart 문서를 실제로 읽는다

**로그인·회원가입·콜백·로그아웃 코드를 직접 짜지 않는다.** 이 값들을 쓰는 쪽은 MyIAM SDK고, OAuth2 흐름을 기억에 의존해 손으로 구현하면 PKCE 상태 저장 위치, state 검증, 콜백 실패 처리에서 조용히 어긋난다 — 그 증상은 대부분 "콜백까지는 오는데 로그인이 끝나지 않는다"로 나타나 원인을 찾기 가장 어렵다. 앱에 인증을 붙이는 작업이면 **코드를 쓰기 전에 아래 문서를 웹 조회 도구(Claude Code의 WebFetch 등, 에이전트마다 이름이 다르다)로 가져와 그 코드를 기준으로 삼는다.**

| 프레임워크 | 문서 |
|---|---|
| Next.js (서버 SDK) | https://myiam.io/docs/quickstart/nextjs.md |
| React·SPA (클라이언트 SDK) | https://myiam.io/docs/quickstart/react.md |
| Expo / React Native | https://myiam.io/docs/quickstart/expo.md |
| Flutter | https://myiam.io/docs/quickstart/flutter.md |
| Spring Boot | https://myiam.io/docs/quickstart/spring-boot.md |
| 그 밖의 웹 프레임워크 | https://myiam.io/docs/sdk/web/server.md (서버) · https://myiam.io/docs/sdk/web/client.md (브라우저) |

Vue·NestJS·iOS·Android quickstart는 아직 준비 중이라 내용이 없다 — 이 경우 위 Web SDK 레퍼런스를 대신 읽는다.

#### 회원 흐름을 구현할 때 읽을 문서

quickstart는 로그인·로그아웃까지다. 가입에 서비스 단계를 끼우거나, 계정 관리·탈퇴 화면을 열거나, 오류 원인을 찾을 때는 아래 문서를 먼저 읽는다. **가운데 열의 설정이 맞아야 문서의 코드가 동작하므로 CLI로 설정부터 확인한다.**

| 하려는 일 | 먼저 볼 설정 (CLI) | 문서 |
|---|---|---|
| 로그인·가입 주소 직접 만들기, SNS 바로 가기(`provider`), 화면 언어(`lang`), 로그아웃 주소 | `oc read`의 `redirect_uris`·`post_logout_redirect_uris`·`scopes` | https://myiam.io/docs/flow/authorize.md |
| 로그인 방법과 2단계 인증이 회원에게 어떻게 보이는지 | `svc lt list`, `svc info read`의 `mfa` | https://myiam.io/docs/flow/login-methods.md |
| 초대 코드 확인·가입 승인·서비스 DB에 회원 만들기(가입 콜백), SNS 원본 정보 | `svc info read`의 `register_user` | https://myiam.io/docs/flow/signup.md |
| 가입 항목 추가, 초대 코드·유입 경로 실어 보내기(`custom_fields`) | `svc field list` | https://myiam.io/docs/flow/custom-fields.md |
| 약관 동의·재동의, 약관·처리방침 페이지를 사이트에 iframe으로 넣기 | `service term list`, `service policy list` | https://myiam.io/docs/flow/terms-policies.md |
| 비밀번호·이메일·프로필·패스키·2단계 인증 화면 열기 | 아래 "계정 관리 화면" | https://myiam.io/docs/flow/user-actions.md |
| 회원 탈퇴 (자동/서비스가 확정) | `svc info read`의 `deregister_user`, `oc read`의 `post_logout_redirect_uris` | https://myiam.io/docs/flow/deregister.md |
| 오류 화면·콜백 오류·토큰 오류의 원인 찾기 | 아래 "오류 화면" | https://myiam.io/docs/flow/errors.md |
| 개인정보 암호화·저장 위치·감사 로그·관리자 권한 설명 | — | https://myiam.io/docs/flow/operations.md |

API 필드는 https://myiam.io/docs/api.md 에 있다.

**가입·탈퇴 콜백은 "끝난 뒤"가 아니라 "확정되기 전"에 온다.** 콜백 URL로 `?token=`이 오면 서비스 **서버**가 API Key로 완료 API를 불러야 다음으로 넘어가고, 부르지 않으면 가입·탈퇴가 일어나지 않는다.

| 콜백 | 켜는 설정 | 완료 API | 토큰 유효 시간 |
|---|---|---|---|
| 가입 준비 (약관 동의 뒤, 정보 입력 전) | `register_user.manual_prepare` + `prepare_callback_url` | `prepare/complete` | 30분 |
| 수동 가입 (정보 입력 뒤, 계정 생성 전) | `register_user.manual_signup` + `signup_callback_url` | `register/complete` | 30분 |
| 수동 탈퇴 (본인 확인 뒤) | `deregister_user.auto_deregister: false` + `deregister_callback_url` | `deregister/complete` | 15분 |

- 며칠 걸리는 가입 심사에는 쓸 수 없다(토큰 만료). 가입은 바로 끝내고 승인 전 이용을 서비스가 막게 한다.
- `signup_callback_url`은 로그인 콜백(`redirect_uris`)과 다른 주소로 둔다 — 같으면 한 화면이 `code`와 `token`을 함께 받는다.
- 일부 요청만 수동 가입을 건너뛰려면 `register_user.allow_auto_signup_override`를 켜고 요청에 `auto_signup=true`를 붙인다(서버 없는 앱 등). 약관 동의·정보 입력 화면은 그대로 나온다.
- 네 주소는 CLI가 보내기 전에 검사한다: `custom_link`는 http(s)만, 콜백 3종은 앱 스킴(`myapp://...`)도 된다. `httsp://` 같은 오타와 `javascript:` 등은 `INPUT_ERROR`다.

**계정 관리 화면은 만들지 않는다.** 서비스 서버가 회원의 Access Token과 API Key로 `POST /api/v0/user/prepare/{type}`를 부르고, 응답의 `redirect_url`(15분 유효, 누를 때마다 새로 받는다)로 회원을 보낸다. 조건이 안 맞으면 400이다.

| `type` | 조건 |
|---|---|
| `edit-profile` | 항상 (`edit_params.fields`로 보여 줄 항목만 고른다) |
| `set-password`, `reset-password`, `edit-email` | 비밀번호가 있는 회원 — SNS로만 가입한 회원에게는 버튼을 감춘다 |
| `passkey` | `svc lt list`에 `PASSKEY`가 있을 때 |
| `mfa` | `mfa.policy`가 `OFF`가 아닐 때 |
| `deregister` | 항상. 단 `complete_redirect_url`이 `post_logout_redirect_uris`에 **등록돼 있어야** 한다 — 아니면 탈퇴는 끝났는데 로그아웃 단계에서 400으로 멈춘다 |

**오류 화면 — 인가 요청이 틀리면 앱으로 돌아오지 않고 MyIAM 화면(400)에서 멈춘다.** 앱 코드로는 잡을 수 없으니 화면 문구로 설정을 찾는다.

| 보이는 것 | 할 일 |
|---|---|
| "서비스 연동 설정에 Redirect URL이 등록되지 않았습니다." | `redirect_uris`가 비어 있다 → `oc update --redirect-uris ...` |
| "서비스 연동 설정을 확인해 주세요." | 앱이 보낸 주소를 `oc read`와 대조 — `client_id`, `redirect_uri`(글자 그대로), `scopes`에 없는 scope, 퍼블릭 클라이언트의 `code_challenge`(S256) 누락, `authorization_code` 그랜트 |
| 로그아웃에서 400 | `logout_redirect_uri`를 `post_logout_redirect_uris`에 등록 |
| 콜백에 `error=access_denied` | 회원이 가입을 취소한 것 — 오류로 다루지 말고 첫 화면으로 |
| 토큰 응답 `invalid_grant` | 코드 재사용·만료, `redirect_uri`/`code_verifier` 불일치, refresh token 만료 → 다시 로그인. 콜백 새로고침으로 같은 코드를 두 번 교환하면 이미 받은 토큰까지 무효가 된다 |
| 토큰 응답 `invalid_client` / `unauthorized_client` | `client_authentication_methods`·Client Secret / `refresh_token` 그랜트 확인 |

#### 회원가입이 끝난 뒤의 동작은 서비스 설정이 정한다 — `register_user`

**"가입은 됐는데 다시 로그인 화면이 뜬다", "콜백에 코드가 왔는데 로그인이 끝나지 않는다"는 신고를 받으면 앱 코드보다 이 설정을 먼저 본다.** 기본값 그대로면 정상 동작하지만, 꺼 두면 앱 코드가 아무리 맞아도 그 증상이 난다.

```bash
myiam-cli svc info read | jq '.data.register_user'
```

| 필드 | 기본값 | 꺼져 있을 때/켜져 있을 때 |
|---|---|---|
| `auto_login` | **ON**(미설정 포함) | OFF면 가입 완료 후 자동 로그인이 생략되어 로그인 화면이 한 번 더 뜬다. 방금 만든 계정으로 사용자가 직접 로그인해야 앱으로 돌아온다 |
| `manual_signup` | OFF | ON이면 콜백이 인가 코드 대신 가입 토큰(`?token=`)을 들고 돌아온다. 앱이 API Key로 가입을 확정(`completeRegistration`)하고 응답의 `redirect_url`로 보내야 코드를 받는다 — Web SDK의 `handleCallback()`은 이 단계를 처리하지 않고 `manual_signup_unsupported`로 실패한다. 켤 때는 `signup_callback_url`(가입을 마칠 서비스 쪽 주소)이 **필수**다 — 비어 있으면 CLI가 보내기 전에 막는다 |
| `manual_prepare` | OFF | ON이면 약관 동의 다음이 MyIAM 가입 폼이 아니라 서비스가 지정한 `prepare_callback_url`로 넘어간다 |

세 값 모두 `svc info update --from-stdin`으로 바꾼다. **`--from-stdin`은 패널 전체를 대체하므로 반드시 `read` 결과에서 시작한다.**

```bash
myiam-cli svc info read | jq '{data: (.data | .register_user.auto_login = true)}' \
  | myiam-cli svc info update --from-stdin
```

`manual_signup`/`manual_prepare`는 자체 가입 백엔드를 붙인 서비스를 위한 것이다 — 사용자가 그런 구성을 의도하지 않았는데 켜져 있으면 끄자고 제안한다. 화면에서 보려면 `myiam-cli console info`.

`register_user.self_managed_terms`가 `true`면 [약관 직접 관리 합의](#서비스-합의-service-agreement--조회만)가 효력 중이다 — 가입 때 MyIAM 약관 동의 화면이 없고, SDK 자동 가입 오버라이드(`allow_auto_signup_override`)는 무시되며, `manual_signup`·`provide_profile_data`를 끄는 저장과 약관 노출은 서버가 막는다(`Self Managed Terms Locked`). 읽기 전용 값이라 바꿀 수 없다.

`register_user.provide_sns_raw_data`(기본 OFF)를 켜면 SNS 가입 때 SNS가 준 사용자 정보를 MyIAM이 회원 정보로 옮기기 전 그대로(프로필 이미지·연령대처럼 MyIAM이 저장하지 않는 값 포함) 고객사 서버가 가입 전에 받을 수 있다 — 준비 콜백(`prepare_callback_url`)이나 가입 콜백(`signup_callback_url`)으로 받은 토큰으로 `POST /api/v0/account/register/info`(헤더 `My-Key`·`My-Service`, 본문 `{"token"}`)를 부르면 `sns_type`·`sns_raw_data`가 온다. `provide_profile_data`와는 별개 설정이고, 수동 가입·수동 준비 중 하나로 토큰을 받는 구성이어야 쓸 곳이 있다. 켜기 전에 시작된 가입과 아이디·비밀번호 가입은 `null`, 가입을 마친 토큰은 404, 설정이 꺼져 있으면 400(`SNS raw data is not provided`)이다. 매핑하지 않은 개인정보가 담기므로 사용자가 그 값이 필요하다고 할 때만 켠다.

SNS 가입은 채울 것이 없으면 정보 입력 화면 없이 바로 가입되고, 이메일 인증만 남으면 인증 화면만 뜬다. 비어 있는 선택 필드가 하나라도 있으면 입력 화면이 뜬다 — "SNS 가입에서 입력 화면이 왜 나오나"는 `svc field list`의 선택 항목부터 본다. 가입 때 묻지 않을 선택 필드는 `section: 0`으로 옮기면 세지 않는다([사용자 필드](#사용자-필드-service-field) 참고).

#### 2단계 인증 정책을 바꾼다 — `mfa`

비밀번호·이메일 코드·소셜 로그인 뒤에 인증 앱(TOTP)의 6자리 코드를 한 번 더 묻는 설정이다. 로그인 화면 안에서 끝나므로 앱의 로그인 코드는 바뀌지 않는다.

| 필드 | 기본값 | 뜻 |
|---|---|---|
| `policy` | `OPTIONAL` | `OFF` 묻지 않음(회원 관리 화면도 닫힘, 등록 정보는 보관) / `OPTIONAL` 인증 앱을 등록한 회원에게만 / `REQUIRED` 전원 — 미등록 회원은 다음 로그인 중에 등록해야 한다 |
| `allow_email_otp` | `false` | 이메일 코드로도 통과하게 한다. 인증 앱은 항상 허용. 이메일 코드로 로그인한 회원에게는 쓰지 않는다 |
| `prompt_enroll` | `false` | `OPTIONAL`일 때만 — 미등록 회원에게 로그인 직후 등록을 권하는 화면(건너뛸 수 있음) |

```bash
myiam-cli svc info read | jq '.data.mfa'
myiam-cli svc info read | jq '{data: (.data | .mfa.policy = "REQUIRED")}' \
  | myiam-cli svc info update --from-stdin
```

- **`REQUIRED`나 `OFF`로 바꾸면 전 회원의 로그인이 달라진다. 실행하기 전에 그 영향을 알리고 사용자의 확인을 받는다**(콘솔도 확인 창을 띄운다). 변경은 감사 로그에 남는다.
- **`OPTIONAL`은 정책만으로는 아무도 등록하지 않는다.** 회원이 등록할 길은 앱이 열어 주는 [`mfa` 화면](#회원-흐름을-구현할-때-읽을-문서)이나 `prompt_enroll`뿐이다 — 둘 중 무엇을 쓸지 사용자에게 묻는다.
- 패스키로 로그인한 회원에게는 묻지 않는다(패스키의 [사용자 확인](#로그인-타입-service-login-type-별칭-svc-lt)이 켜진 기본 설정에서).
- **"회원이 휴대폰을 잃어버려 로그인을 못 한다"는 요청은 정책(`mfa.policy`)을 끄는 일이 아니다** — 전 회원에게 영향을 준다. 먼저 복구 코드가 남아 있는지 묻고, 없으면 그 회원만 콘솔에서 초기화하도록 안내한다. 등록 상태 조회와 초기화는 CLI에 없다.
  - 회원 uid를 알면 `myiam-cli console /user/detail/<uid>`(등록 상태와 초기화 버튼이 있는 상세 화면), 모르면 `myiam-cli console user`로 목록을 연다.
  - 콘솔에서 고른 서비스는 `service use`와 별개다 — 화면의 서비스명이 맞는지 먼저 확인하게 한다.
  - 초기화는 소유자·관리자만 할 수 있고 되돌릴 수 없다. 회원 본인임을 어떻게 확인했는지 사유에 적어야 하며 감사 로그에 남는다. **본인 확인과 초기화는 사람이 한다** — 사유를 지어내거나 콘솔 버튼·API를 대신 누르거나 부르지 않는다.
- `read`에 `mfa`가 없으면 이 기능 이전의 CLI이거나 서버다. 이때 보낸 값은 에러 없이 버려지므로 CLI 업데이트를 안내한다.

#### 로그인·가입 화면의 문구를 바꾼다 — 화면 문구

**"로그인 버튼 글자를 바꿔 달라", "가입 화면 제목을 우리 서비스 말투로" 같은 요청은 앱 코드나 CSS가 아니라 이 설정이다.** 로그인·가입·약관 재동의 화면은 MyIAM이 그리므로 앱에서는 고칠 수 없고, 한 줄 문구 12개를 `svc info`로 덮어쓴다. 전용 명령은 없다.

| 묶음 | 필드 | 사용자 화면 |
|---|---|---|
| `login` | `placeholder_id`, `placeholder_password`, `placeholder_email`, `button`, `register_link` | 로그인 — 입력칸 안내 3종, 로그인 버튼, 가입 링크 |
| `register_user` | `term_title`, `term_subtitle`, `term_button` | 가입 · 약관 동의 — 타이틀, 설명, 버튼 |
| `register_user` | `form_title`, `form_button` | 가입 · 사용자 정보 입력 — 타이틀, 버튼 |
| `term_consent` | `agree_button`, `decline_button` | 약관 재동의(약관이 개정된 뒤 로그인하면 나오는 화면) — 동의·거절 버튼 |

값은 전부 LanguageText(`{"ko":"...","en":"..."}`)다.

```bash
myiam-cli svc info read | jq '.data | {login, term_consent, register_user}'   # 덮어쓰지 않은 문구는 {}

myiam-cli svc info read | jq '{data: (.data
  | .login.button = {"ko":"들어가기","en":"Enter"}
  | .register_user.term_title = {"ko":"우리 서비스 약관"}
  | .term_consent.decline_button = {})}' \
  | myiam-cli svc info update --from-stdin

myiam-cli service ui preview --page login --lang en   # 저장한 문구를 실제 화면으로 확인
```

- **기본 문구로 되돌리려면 `{}`를 보낸다.** 필드를 빼거나 `null`로 보내면 "그대로 둔다"는 뜻이라 지워지지 않는다.
- **언어마다 따로 넣는다.** 넣지 않은 언어의 화면에는 다른 언어로 넣은 문구가 아니라 그 언어의 MyIAM 기본 문구가 나간다 — 한국어만 넣으면 영어 화면은 기본 영어 문구 그대로다. 서비스가 여러 언어를 쓰면 사용자에게 언어별 문구를 받아 함께 넣는다. 공백뿐인 값은 저장되지 않는다.
- **재동의 버튼은 뜻을 흐리지 않는다.** `term_consent.agree_button`은 누른 기록이 약관 동의의 근거가 되므로 동의 의사가 분명히 드러나야 하고, `decline_button`은 누르면 로그아웃되어 서비스를 쓸 수 없다는 점이 드러나야 한다. "확인"·"다음" 같은 문구를 제안하지 않는다.
- 미리보기는 `--page login`(로그인), `signup`(약관 동의), `signup_form`(정보 입력)에서 본다. 약관 재동의 화면은 미리보기가 없다.
- `read` 결과에 `login`/`term_consent`가 아예 없으면 서버가 아직 이 기능을 모르는 버전이다 — 그때 보낸 문구는 에러 없이 버려지므로, 저장 후 응답에 값이 돌아왔는지 확인한다.
- 여기 없는 문구(푸터, 탈퇴 경고, 로그인 타입 이름, 입력 필드 라벨)는 각각 `footer`, `deregister_user`, `service login-type`, `service field`가 가진다.

## 로그인 타입 (`service login-type`, 별칭 `svc lt`)

```bash
myiam-cli svc lt list                              # 현재 구성된 로그인 방법 목록
myiam-cli svc lt create --method EMAIL_OTP          # 플래그만으로 생성 (--from-stdin과 동시 사용 불가)
myiam-cli svc lt create --from-stdin                # SNS_* 등 oauth2 오버라이드가 필요할 때 - method는 stdin data 안에
myiam-cli svc lt read <uid>
myiam-cli svc lt update <uid> --client-id ... --client-secret ...
myiam-cli svc lt delete <uid>                      # 비활성화 = 삭제; 별도의 토글은 없음
echo '{"data":{"content":[{"id1":"uidA"},{"id1":"uidB"}]}}' | myiam-cli svc lt position   # 플래그 없음, 항상 stdin
myiam-cli svc lt sns-defaults SNS_KAKAO             # 인증 불필요; Naver/Kakao/Google/Apple의 OAuth2 기본값 조회
```

**SNS 비밀값은 쓰기 전용이다.** `read`/`list`에는 `client_secret`·`apple_private_key`가 나오지 않고 `secrets.has_client_secret`/`has_apple_private_key`로 저장 여부만 보인다. 비우거나 빼고 `update`하면 저장된 값이 그대로 남으므로, `read` 결과를 그대로 되보내도 비밀값이 지워지지 않는다. 값을 바꿀 때만 `--client-secret`(또는 stdin에 새 값)을 준다. 비밀값을 대화에 붙여 달라고 요청하지 말고, 사용자가 직접 명령을 실행하게 한다.

**IDP(아이디·비밀번호) 규칙**은 `data.idp`의 `username`(`1 ≤ min_length ≤ max_length ≤ 96`)·`password`(`1 ≤ min_length ≤ max_length ≤ 128`, `max_length` ≥ 켠 `require_*` 개수)다. 길이는 최소·최대를 같이 보낸다 — 하나를 빼면 0으로 나가 `VALIDATION_ERROR`로 막힌다. `password.disallow_username`(기본 켬)은 새 비밀번호에 아이디의 연속 4자 이상이 들어가면 거절한다 — 이미 쓰던 비밀번호의 로그인은 막지 않는다. 끌 때는 `read` 결과에서 `false`로 바꿔 보낸다.

**패스키 사용자 확인**은 `data.passkey.require_user_verification`(기본 켬, 값이 없어도 켬)이다. 켜져 있으면 패스키 로그인·등록 때 지문·얼굴·PIN을 반드시 거치고, 그래서 [2단계 인증](#2단계-인증-정책을-바꾼다--mfa)을 따로 묻지 않는다. 끄면 사용자 확인이 없는 오래된 보안키로도 로그인되지만 패스키 로그인에도 2단계 인증을 묻는다 — 그런 보안키를 쓰는 회원이 로그인하지 못한다는 문의가 있을 때만, 사용자에게 확인하고 끈다.

```bash
myiam-cli svc lt read <uid> | jq '{data: (.data | .data.passkey.require_user_verification = false)}' \
  | myiam-cli svc lt update --from-stdin
```

`method`(IDP/EMAIL_OTP/PASSKEY/SNS_NAVER/SNS_KAKAO/SNS_GOOGLE/SNS_APPLE)는 생성 시 고정된다. SNS_* 방식은 `sns-defaults` 값이 자동으로 채워지며, `--client-id`/`--client-secret` 또는 `--from-stdin`의 `data.oauth2`로 재정의할 수 있다. 기본값이 없어 직접 넣어야 하는 값은 `sns-defaults` 출력의 `user_provided_fields`에 나온다 — `SNS_APPLE`은 client_id/client_secret 외에 `apple_team_id`/`apple_key_id`/`apple_private_key`(developer.apple.com)도 필요하고, 이 셋은 플래그가 없어 `svc lt read <uid> | jq ... | svc lt update <uid> --from-stdin`으로만 넣는다 (stdin은 패널 전체를 대체하므로 반드시 `read` 결과에서 시작).

## 서비스 합의 (`service agreement`) — 조회만

서비스(OWNER)가 MyIAM과 맺는 합의. 지금 종류는 `SELF_MANAGED_TERMS`(약관 직접 관리 — 고객사가 약관 동의를 직접 받고 관리하는 대신 그 책임을 진다) 하나다.

```bash
myiam-cli svc info read | jq '.data.agreements'          # 종류별 요약 (상태, 버전, 새 버전 여부)
myiam-cli svc agreement read SELF_MANAGED_TERMS          # 상태·막힌 사유(block_reasons)·합의서 전문·내역
myiam-cli svc agreement list [--type SELF_MANAGED_TERMS] # 합의 행, 최신이 위
myiam-cli svc agreement history <uid>                    # 합의 한 건 + 그 버전 전문
```

**CLI는 상태를 조회해 전달하기만 하고, 설정·변경은 관리자 사이트로 안내한다.** 동의, 승인 전 취소, 해지 신청, MyIAM의 보완 요청에 대한 응답은 OWNER가 합의서를 읽고 직접 하는 계약 행위다 — 명령을 찾지 말고 `myiam-cli console agreement`로 콘솔을 열어 준다. 사용자가 "합의해 줘"라고 해도 대신 동의하지 않는다.

`block_reasons`(지금 동의할 수 없는 사유)는 대부분 CLI로 고칠 수 있는 설정이다 — 고칠지는 사용자에게 먼저 확인한다:

| 사유 | 할 일 |
|---|---|
| `MANUAL_SIGNUP_OFF` | `register_user.manual_signup` 켜기(+ `signup_callback_url` 필수) |
| `PROFILE_DATA_OFF` | `register_user.provide_profile_data` 켜기 — 공지 메일을 못 쓰므로 고객사가 가입 때 이메일을 받아야 한다 |
| `AUTO_SIGNUP_OVERRIDE_ON` | `register_user.allow_auto_signup_override` 끄기 |
| `TERM_EXISTS` | 노출 중인 약관을 내리기(`svc term draft`, 개정 시리즈면 `unpublish` 등) |
| `NOT_OWNER` | OWNER에게 넘긴다 (ADMIN은 조회만, MANAGER는 조회도 403) |
| `ALREADY_AGREED`·`PENDING_APPROVAL`·`NO_OFFERED_DOCUMENT`·`TENANT_TRANSFER_IN_PROGRESS` | 설정으로 풀리지 않는다 — 상태만 전한다 |

설정을 모두 맞춘 뒤 `read`의 `block_reasons`가 `NOT_OWNER` 말고는 비었는지 확인하고, 동의는 콘솔에서 하도록 안내한다. 합의가 효력 중일 때 약관 노출·위 설정 변경이 `Self Managed Terms Locked`로 막히는 것은 정상이다 — 해지 신청 중(`REVOKE_REQUESTED`)에는 이관용 초안 약관만 만들고 고칠 수 있다.

## 정책 (`service policy`) / 정책 버전 (`service policy-detail`, 별칭 `svc pd`)

```bash
myiam-cli service policy list
myiam-cli service policy create --label "이용약관" --type SINGLE --path terms   # --status 생략 시 DRAFT
myiam-cli service policy read <uid>
myiam-cli service policy update          # 플래그 없음, 항상 stdin으로 {"data":{...}} 읽음
myiam-cli service policy delete <uid>
myiam-cli service policy publish <uid>   # 노출 / draft <uid> 로 숨김
echo '{"data":{"content":[{"id1":"uidA"},...]}}' | myiam-cli service policy position   # 플래그 없음

myiam-cli svc pd list <service-policy-uid>          # 항목별 content 생략 — 본문은 read <uid>로 확인
myiam-cli svc pd create                             # 플래그 없음, stdin: service_policy_uid, label, version_code, language, title, content, version_string, new_expire_at, exposed_at, status(생략 시 NORMAL)
                                                     # label(이름) / version_code(첫 본문 1, 이후 +1)는 필수 — 약관 섹션의 "버전의 label / version_code" 참고
                                                     # exposed_at은 이름과 달리 사실상 필수, 포맷은 yyyy-MM-ddTHH:mm:ss (오프셋/Z 없는 로컬시간, 예: 2026-07-21T00:00:00)
myiam-cli svc pd read <uid>
myiam-cli svc pd read <uid> --preview               # content HTML을 실사용자 화면 스타일 문서 카드로 렌더링
myiam-cli svc pd update                             # 플래그 없음
myiam-cli svc pd delete <uid>
myiam-cli svc pd publish <uid>                      # 이 버전 노출 / draft <uid> 로 숨김
```

`--path`는 URL 경로 전체가 아니라 bare 값이다 (`/policy/terms`가 아니라 `terms`) — 이 값이 그대로 `service information update`의 footer1target/footer2target(`footerNtype: "path"`)와 매칭된다. `title`(LanguageText, `{"ko":"..."}`)은 `label`과 별개 필드이고 `create`에는 플래그가 없다 — 정책 페이지 렌더링과 footer 연결에 필요하므로 생성 직후 채워둘 것 (`policy update`는 플래그 없이 stdin만 읽는다 — `--from-stdin`을 붙이면 `unknown flag`):

```bash
myiam-cli service policy read <uid> | jq '{data: (.data | .title = {"ko":"이용약관","en":"Terms of Service"})}' \
  | myiam-cli service policy update
```

## 약관 (`service term`) / 약관 버전 (`service term-detail`, 별칭 `svc td`)

정책과 동일한 구조:

```bash
myiam-cli service term list            # --filter all 로 종료된 구약관까지
myiam-cli service term create --label "개인정보 수집·이용 동의" --type REQUIRED   # --status 생략 시 DRAFT
myiam-cli service term read <uid>
myiam-cli service term update          # 플래그 없음, 항상 stdin
myiam-cli service term delete <uid>
myiam-cli service term publish <uid>   # 노출 / revise 후에는 기존 약관 종료 + 재동의
myiam-cli service term draft <uid>     # 숨김 (동의 이력 유지) / 구약관이 있는 계열엔 쓰지 말 것
myiam-cli service term unpublish <uid> # 발행 취소 — 개정판을 초안으로 내리고 구약관 재노출
myiam-cli service term revise <uid>    # 재동의가 필요한 개정 초안 생성
echo '{"data":{"content":[{"id1":"uidA"},...]}}' | myiam-cli service term position   # 플래그 없음

myiam-cli svc td list <service-term-uid>          # 항목별 content 생략 — 본문은 read <uid>로 확인
myiam-cli svc td create                             # 플래그 없음, stdin: service_term_uid, label, version_code, language, title, content, version_string, status(생략 시 NORMAL)
                                                     # label(이름) / version_code(첫 본문 1, 이후 +1)는 필수 — 아래 절 참고
myiam-cli svc td read <uid>
myiam-cli svc td read <uid> --preview
myiam-cli svc td update                             # 플래그 없음
myiam-cli svc td delete <uid>
myiam-cli svc td publish <uid>                      # 이 버전 노출(재동의 없음) / draft <uid> 로 숨김
```

`type`은 약관은 REQUIRED/OPTIONAL, 정책은 SINGLE/BOARD — 그 외는 두 리소스가 서로 대칭이다.

### 어떤 약관·정책을 만들어야 하는가 — 사용자에게 확인하고 정한다

`term`은 **동의를 받고 이력이 남는 항목**, `policy`는 **동의 없이 공개만 하는 문서**(푸터 링크)다. 문서의 법적 성격에 따라 어느 쪽에 만들지가 갈린다 — 개인정보처리방침은 공개 의무 문서라 `policy`이고, 이것을 `term`으로 만들면 공개 문서를 동의 항목으로 받게 된다. 반대로 수집·이용 동의를 `policy`로만 두면 동의 이력이 남지 않는다.

| 문서 | 리소스 | 언제 필요한가 |
|---|---|---|
| 서비스 이용약관 | `term` REQUIRED + 공개용 `policy` | 사실상 항상 |
| 개인정보 수집·이용 동의 | `term` REQUIRED | 항상 — 필수 항목만 최소로 |
| 개인정보처리방침 | **`policy`** (동의 대상 아님, 공개 의무) | 항상 |
| 제3자 제공 동의 | `term`, 보통 OPTIONAL | **실제로 제3자에게 제공할 때만.** 받는 자·항목·목적·보유기간을 특정해야 한다 |
| 처리 위탁(결제대행·문자발송·클라우드 등) | 동의 불필요 — 처리방침에 수탁자 공개 | 제3자 제공과 혼동하지 말 것 |
| 마케팅·광고 수신 동의 | `term` OPTIONAL, 채널별로 분리 | 광고성 정보를 보낼 때. 야간(21~08시) 발송은 별도 동의 |
| 민감정보·고유식별정보 | `term` REQUIRED, 항목별 별도 동의 | 해당 정보를 수집할 때만 |
| 국외 이전 | `term` 또는 처리방침 고지 | 국외로 이전할 때 |
| 만 14세 미만 법정대리인 동의 | **MyIAM에 기능 없음** | 아동 가입을 허용한다면 서비스가 직접 구현해야 한다 |

- **선택 동의를 REQUIRED로 묶지 않는다** — 거부해도 가입이 되어야 하는 항목은 OPTIONAL이다. 서비스 제공에 필수불가결하지 않은 제3자 제공·마케팅이 여기 해당한다.
- **동의서 본문의 "수집 항목"은 `service field list` 결과와 일치시킨다.** 실제 수집 항목과 다른 동의는 의미가 없다. 본문에는 목적·항목·보유기간·거부할 권리와 그에 따른 불이익을 담는다.
- 해외 SNS 로그인(`service login-type list`의 Google/Apple 등)을 켰다면 국외 이전 고지 대상인지 확인한다.
- **선택 동의를 가입 후에 철회하는 화면은 사용자 화면에 없다.** 동의가 나오는 곳은 `service ui preview --page signup`("서비스 정책 동의") 하나뿐이고, `edit_profile`은 입력 필드 수정만 한다. 마케팅 수신 동의를 껐다 켜는 경로가 필요하면 서비스가 직접 구현해야 한다(광고 수신 거부 수단 제공은 법정 의무다).
- `policy`·`notice` 탭이 렌더링하는 것은 `policy` 리소스(공개 문서와 그 개정 이력)다 — 처리방침을 `term`으로 만들면 이 공개 페이지에 뜨지 않는다.
- **어떤 동의가 필요한지는 서비스가 실제로 하는 처리에 달렸다.** 에이전트가 단정해서 만들지 말고 "제3자에게 제공하는가 / 광고를 보내는가 / 민감정보를 받는가 / 만 14세 미만 가입을 받는가"를 먼저 묻고, 확인된 것만 DRAFT로 만든다.
- 동의 이력 조회와 증적은 CLI에 없다(관리자 콘솔 전용).

공개 문서는 `policy`로 만들고 푸터에 연결한다:

```bash
myiam-cli service policy create --label "개인정보처리방침" --type SINGLE --path privacy   # 동의가 아니라 공개
myiam-cli service policy read <uid> | jq '{data: (.data | .title = {"ko":"개인정보처리방침"})}' \
  | myiam-cli service policy update                                                      # title은 create에 플래그가 없다
```

### 버전의 `label` / `version_code` — 서버가 안 막는 필수값

`svc td create`/`svc pd create`의 `label`(이름)과 `version_code`(버전 코드)는 관리자 콘솔에서 필수 입력인데 **서버가 검증하지 않아 빼먹어도 create가 성공한다** — `label`은 빈 문자열, `version_code`는 `0`으로 저장된다. 항상 둘 다 넣는다.

- `label` — 콘솔 버전 목록의 "이름" 열. 보통 상위 약관·정책의 `label`을 그대로 쓴다.
- `version_code` — **사용자에게 보여줄 본문을 고르는 정렬 키**(서버가 version_code 내림차순으로 하나를 뽑는다). **첫 본문은 `1`, 같은 약관·정책에 버전을 추가할 때마다 +1.** 생략해서 전부 `0`이 되면 동률이라 어느 본문이 노출될지 정해지지 않는다. 다음 값은 `svc td list <상위-uid>`(정책은 `svc pd list`)로 현재 최댓값을 확인해 정한다.

`create`뿐 아니라 `update`도 마찬가지다 — 패널 `update`는 전체 대체라 `label`/`version_code`를 빼고 보내면 기존 값이 빈 문자열과 `0`으로 덮인다. 항상 `read` 결과에서 시작한다.

### 노출 상태 (`status`) — 초안으로 준비했다가 한 번에 공개하기

약관·정책과 그 버전 모두 `status`를 갖는다. `NORMAL`이 노출, `DRAFT`가 초안(사용자에게 안 보임)이다. 초안으로 여러 건을 미리 만들어 둔 뒤 한 번에 노출로 바꾸는 것이 의도된 사용법이다. **`term create`/`policy create`는 `--status`를 생략하면 DRAFT로 만든다**(관리자 콘솔과 동일). 버전(`term-detail`/`policy-detail`) 생성은 `NORMAL`이 기본이다 — **이미 노출 중인 약관·정책에 버전을 추가하면 곧바로 사용자에게 보인다.**

**에이전트가 약관·정책 본문을 작성할 때는 초안(DRAFT)까지만 만들고 `publish`/`revise`는 하지 않는다.** 사용자에게 그대로 노출되는 법적 문서이므로 사람이 내용을 검토한 뒤 직접 발행한다. 버전(`svc td create`/`svc pd create`)의 `status`는 **상위 약관·정책의 상태를 먼저 `read`로 확인한 뒤** 정한다:

- 상위가 **NORMAL(노출 중)** → 버전에 `"status":"DRAFT"`를 반드시 넣는다. 생략하면 기본 NORMAL이라 검토 전 본문이 곧바로 공개된다. 검토 후 발행은 `svc td publish <버전-uid>`.
- 상위가 **DRAFT**(방금 `create`/`revise`로 만든 것) → 버전은 `status`를 생략(NORMAL)한다. 상위가 숨겨져 있어 공개되지 않고, 나중에 사람이 상위를 `publish`하면 본문이 함께 보인다. 여기에 DRAFT를 넣으면 상위를 발행해도 본문 버전이 숨겨져 **빈 약관이 노출**된다. 초안 생성과 `read --preview` 확인까지 마친 뒤, 발행 명령(`service term publish <uid>` 등)을 uid와 함께 안내하고 멈춘다.

```bash
myiam-cli service term create --label "개인정보 수집·이용 동의" --type REQUIRED   # DRAFT로 생성됨
echo '{"data":{"service_term_uid":"<uid>","label":"개인정보 수집·이용 동의","version_code":1,"language":"ko","title":"...","content":"<p>...</p>"}}' \
  | myiam-cli svc td create                                                # 본문 작성 — 상위가 DRAFT라 status 생략

# 이미 노출 중인 약관에 본문 버전을 추가할 때만:
echo '{"data":{"service_term_uid":"<노출중-uid>","label":"개인정보 수집·이용 동의","version_code":2,"language":"ko","title":"...","content":"<p>...</p>","status":"DRAFT"}}' \
  | myiam-cli svc td create                                                # version_code는 기존 최댓값+1

myiam-cli service term publish <uid>        # 노출 (관리자 콘솔의 "지금부터 사용")
myiam-cli service term draft <uid>          # 숨김 (관리자 콘솔의 "초안으로 변경")
```

같은 `publish`/`draft` 쌍이 `service policy`, `svc td`(약관 버전), `svc pd`(정책 버전)에도 있다. 이 명령들은 패널을 `read`한 뒤 `status`만 덮어 `update`한다 — **패널 `update`에는 부분 업데이트가 없으므로** `echo '{"data":{"uid":"...","status":"NORMAL"}}' | myiam-cli service term update` 같은 호출은 `label`/`type`을 빈 값으로 덮어쓴다. 상태만 바꿀 땐 반드시 `publish`/`draft`를 쓴다.

`DRAFT` 버전은 버전 코드가 더 높아도 사용자에게 최신 버전으로 잡히지 않는다. 정책 버전의 `exposed_at`과는 별개로 동작한다 — `exposed_at`이 이미 지났어도 `DRAFT`면 공개되지 않는다. `read`/`list`는 관리용이라 초안도 그대로 조회되므로 `read --preview`로 공개 전 내용을 확인할 수 있다.

실제 사용자 화면이 버전을 고르는 규칙:

- **약관 본문**: 요청 언어 → 한국어 → 아무 언어 순으로, 각 단계에서 `NORMAL` 버전 중 버전 코드가 가장 높은 것. 노출 중인 약관에 `NORMAL` 버전이 하나도 없으면 에러 없이 **제목·본문이 빈 동의 항목**으로 뜬다. `exposed_at`은 약관에 없다.
- **정책 본문**: 요청 언어만(대체 언어 없음), `NORMAL`이면서 `exposed_at`이 현재 이전인 버전만.

**`service ui preview`로는 초안이 숨겨졌는지 확인할 수 없다.** 관리자 미리보기는 의도적으로 `DRAFT` 약관과 `DRAFT` 버전까지 렌더링하고(`CLOSED`만 제외), 요청 언어만 보며 대체 언어도 쓰지 않는다. 노출 여부는 미리보기가 아니라 `service term list`/`svc td read`의 `status`로 판단한다.

### 약관 개정 (`revise`) — 재동의를 받아야 할 때

약관에만 **개정 계열**이 있다. `root_service_term_uid`가 같은 약관들이 한 약관의 개정 이력이다.

```bash
myiam-cli service term revise <uid>     # 같은 계열의 새 DRAFT 약관 생성 (본문은 복사되지 않음)
myiam-cli svc td create                 # 새 약관의 본문 작성 (stdin, service_term_uid = 위에서 만든 uid, status 생략 — 상위가 DRAFT)
                                        # 개정판은 uid가 다른 새 약관이므로 version_code는 다시 1부터, label도 새로 넣는다
myiam-cli service term publish <새-uid>  # 기존 약관 종료 + 전원 재동의
myiam-cli service term list --filter all # 종료(CLOSED)된 구약관까지 포함해 이력 확인
```

**재동의가 발생하는 경로는 이것 하나뿐이다.** 같은 약관을 `draft`로 내렸다 `publish`로 다시 올리거나, `svc td`로 새 본문 버전을 노출하는 것은 동의 이력에 영향을 주지 않는다 — 오탈자 수정처럼 다시 동의받을 필요가 없는 변경은 `svc td create`로 새 버전을 추가한다. 어느 쪽인지 애매하면 사용자에게 "이 변경으로 전 사용자에게 다시 동의를 받아야 하는지" 확인한 뒤 고른다.

**잘못 발행했으면 `draft`가 아니라 `unpublish`로 되돌린다.**

```bash
myiam-cli service term unpublish <개정판-uid>   # 개정판 → DRAFT, 직전 구약관 → NORMAL, 재동의 요구도 취소
```

`draft`는 구약관을 `CLOSED`로 둔 채 개정판만 내리므로 계열에 노출 중인 약관이 하나도 남지 않는다 — REQUIRED 약관이면 가입·동의 화면에서 아예 사라진다. 반대로 구약관이 없는 최초 약관은 `unpublish`가 400을 내므로 `draft`를 쓴다.

구약관은 삭제되지 않고 `CLOSED`로 남는다(동의 이력 보존). 기본 `term list`에서는 감춰지고 `--filter all`로만 보인다.

**개정은 `publish`로 끝나지 않는다.** 사용자에게 불리한 변경은 시행 30일 전 공지와 이메일 개별 통지가 법정 요건인데, 그 대량 고지 메일 발송은 관리자 콘솔 전용이라 CLI에 명령이 없다. `publish`까지 마쳤으면 "남은 고지 메일 발송은 관리자 콘솔에서 해야 한다"고 반드시 알린다.

## 사용자 필드 (`service field`)

```bash
myiam-cli service field list
myiam-cli service field create --label "닉네임" --field-key nickname --field-type NICKNAME
myiam-cli service field create --from-stdin          # 위 세 플래그와 동시 사용 불가 - data 안에 label/field_key/field_type 전부 넣을 것
myiam-cli service field read <uid>
myiam-cli service field update          # 플래그 없음, 항상 stdin — field_type/field_key는 변경 불가, 그대로 다시 보낼 것
myiam-cli service field delete <uid>                  # 이것이 곧 "수집 중단"이다 — 별도의 활성/비활성 플래그는 없음
echo '{"data":{"content":[{"id1":"uidA"},...]}}' | myiam-cli service field position          # 플래그 없음
echo '{"data":{"content":[{"uid":"...","section":1},...]}}' | myiam-cli service field update-sections   # 플래그 없음
```

`field_type`(CUSTOM, EMAIL, NAME, NICKNAME, GENDER, BIRTH_YEAR, BIRTHDAY, DATE_OF_BIRTH, MOBILE_NUMBER, HOME_NUMBER, PHONE_NUMBER, ADDRESS)과 `field_key`는 생성 후 영구히 고정된다. `CUSTOM`은 임의의 `field_key`를 직접 정할 수 있고, 그 외 타입은 기존에 존재하던 시스템 필드를 재활성화하는 것이다 — `field_key`는 `field_type`을 소문자로 바꾼 값이다(예: `EMAIL` → `email`, `MOBILE_NUMBER` → `mobile_number`). `field list`/`field read`는 field_key를 노출하지 않으므로(생성 응답에서만 echo됨) 조회하지 말고 이 규칙으로 계산할 것 — 예전에 삭제한 시스템 필드를 다시 켜는 방법도 이것이다.

`--field-type`/`--field-key`/`--label`과 `--from-stdin`을 동시에 주면 에러가 난다 — 반드시 하나만 골라야 하고, `--from-stdin`을 쓸 땐 세 값을 전부 stdin `data` 안에 넣어야 한다.

**초안(`status: DRAFT`)**: 필드를 가입 화면·회원 정보 수정 화면에 내보내기 전에 준비해 두는 상태다. `create --from-stdin`의 `data.status`에 `"DRAFT"`를 넣어 만든다 — 생략하면 `NORMAL`로 바로 노출된다(약관·정책과 달리 CLI가 DRAFT를 기본으로 넣지 않는다). 초안은 필수 항목이어도 가입 때 요구하지 않고, `service ui preview`(관리자 미리보기)에서만 보인다. 발행은 `read` 결과의 `status`만 `NORMAL`로 바꿔 `update`로 되보낸다. 필수 항목을 발행하면 기존 회원에게는 그 값이 없다는 점을, CUSTOM 필드를 초안으로 돌리면 고객사 서버가 보내는 그 키의 값이 (에러 없이) 버려진다는 점을 사용자에게 알린다.

**가입 화면 번호(`section`)**: 1 이상은 가입 화면 번호다(같은 번호끼리 한 화면). **0은 "가입 화면에 그리지 않는다"** — 회원 정보 수정 화면에서만 받고, 가입 때는 SNS가 값을 줬어도 저장하지 않으며, 가입 정보 입력 화면 생략 판정에서도 세지 않는다. 선택 항목(`OPTIONAL`)이면서 이메일이 아닌 필드만 둘 수 있다(어기면 400 `Invalid Field Section`). "선택 필드 하나 때문에 SNS 가입에서 입력 화면이 뜬다"면 그 필드를 0으로 옮기는 것이 방법이다. `update-sections`에 같은 uid를 두 번 넣으면 400이다.

### 커스텀 필드 (`field_type: CUSTOM`) — 서비스가 정한 가입 정보

"가입할 때 부서/추천인 코드/사번을 받고 싶다"는 요청은 CUSTOM 필드로 처리한다. 설정은 `--from-stdin`의 `data.data.custom`에 넣는다.

```bash
echo '{"data":{"label":"부서","field_type":"CUSTOM","field_key":"department","input_type":"OPTIONAL",
  "data":{"custom":{"form_type":"SELECT","validation_type":"NONE",
    "select_options":[{"value":"eng","label":"엔지니어링"},{"value":"mkt","label":"마케팅"}]}},
  "string_table":{"title":{"ko":"부서","en":"Department"}}}}' | myiam-cli svc field create --from-stdin
```

- **키 이름은 snake_case**(`hidden`, `form_type`, `validation_type`, `validation_pattern`, `select_options`, `textarea_rows`, `min_length`, `max_length`, `min_value`, `max_value`)이고 enum은 이름 문자열(`"INPUT"`)이다. camelCase(`formType`)로 보내면 에러 없이 버려져 그 설정이 빠진 채 저장된다.
- **`field_key`**: 영문자로 시작, 영문·숫자·`_`만(`INVALID_CUSTOM_KEY`), 서비스 안에서 유일(`DUPLICATE_CUSTOM_KEY`). 고객사 서버가 값을 넣고 읽을 때 쓰는 이름이다.
- **표시 필드**(`hidden` 생략/false): `form_type` 필수 — `INPUT`, `SELECT`(`select_options` 필수), `SWITCH`(값 `"true"`/`"false"`), `TEXTAREA`. `validation_type`은 `NONE`/`EMAIL`/`PHONE`/`NUMBER`/`URL`/`REGEX`(`validation_pattern` 필수).
- **숨김 필드**(`hidden: true`): 가입 화면에 그리지 않고 고객사가 값을 넣는다 — 가입 링크 쿼리(`?<field_key>=값`), 서버 간 호출인 prepare/complete·register/complete. 쿼리 값은 사용자가 고칠 수 있으므로 믿어야 하는 값(사번·추천인 보상)은 서버 간 호출로 넣으라고 안내한다.
- **필드별 범위**(둘 다 하나만 줘도 된다):
  - `min_length`/`max_length`: 값 길이, `form_type`이 `INPUT`·`TEXTAREA`일 때만. `1 ≤ 최소 ≤ 최대 ≤ 1024`, 최대를 비우면 1024(`Invalid Custom Length Rule`).
  - `min_value`/`max_value`: 숫자 범위(양 끝 포함), `validation_type: NUMBER`일 때만. `0 ≤ 최소 ≤ 최대`(`Invalid Custom Number Rule`). 서버 응답에는 문자열로 오지만 CLI는 숫자로 출력하고, 입력은 둘 다 받는다.
- **상한**:
  - 개수: 서비스당 CUSTOM 필드는 등급 한도까지다(FREE 10 / PRO 30 / ENTERPRISE 50). 초안·숨김도 센다. 한도에 닿으면 새로 만들기만 막히고(`REQUEST_INVALID`, 403 `Custom Field limit exceeded`) 있는 필드의 update·delete는 된다 — 안 쓰는 CUSTOM 필드를 지울지, 등급을 올릴지(`console tier`) 사용자에게 묻는다.
  - 선택 옵션 100개 이하, 옵션 값은 비우지 않고 1,024자 이하.
  - `validation_pattern`은 256자 이하이고 컴파일돼야 한다. 일부만 맞아도 통과하므로 값 전체를 검사하려면 `^…$`로 감싼다.
  - 가입 값은 하나에 1,024자까지다(어느 경로로 넣어도 넘으면 400). 가입 화면에 그리는 필드는 형식·필드별 길이·숫자 범위도 지켜야 한다(어기면 400 `Invalid custom field value`) — 고객사가 미리 넣는 값도 마찬가지로 범위 안이어야 사용자가 그대로 가입할 수 있다. 가입 링크 쿼리는 서버 헤더 한도(8KB) 때문에 긴 한글 값이 더 일찍 막히므로, 긴 값은 prepare/complete로 넣는다.
- 값은 모두 문자열로 저장된다. 다국어 문구는 `string_table`의 `title`/`placeholder`/`error`.

## 작업 흐름 가이드

1. **최초 설정** → `login` (자동 선택된 서비스가 없으면 `service list` → `service use <uid>`). `service list`가 빈 배열(`[]`)을 반환하면 아직 [myiam.io](https://myiam.io)에 가입해 관리할 서비스를 만들지 않은 것이다 — CLI 명령을 더 시도하지 말고 [서비스를 처음 만드는 경우](#서비스를-처음-만드는-경우--웹-콘솔에서-생성--api-key-발급) 순서대로 `myiam-cli console new-service`로 콘솔을 열어 서비스 생성·API Key 발급을 안내한 뒤, 완료되면 다시 `service list`로 확인한다.
2. **앱 개발 시작** → (a) 신규 서비스면 웹 콘솔에서 API Key 발급([절차](#서비스를-처음-만드는-경우--웹-콘솔에서-생성--api-key-발급)) — Client Secret은 (c)에서 서버 클라이언트로 정해졌을 때만 발급, (b) `oc update --redirect-uris ... --post-logout-redirect-uris ...`로 콜백 주소 등록(로컬+배포 함께)하고 같은 값을 앱 코드에도 설정, (c) PKCE 앱이면 `client_authentication_methods=none` + `require-proof-key=true` + `scopes`에 `offline_access`(Client Secret 불필요), 백엔드가 시크릿을 보관하는 서버 앱이면 그때 웹 콘솔에서 Client Secret 발급. 빠뜨리면 순서대로 로그인/로그아웃이 앱으로 못 돌아오거나 토큰 갱신이 안 된다
3. **SDK 연동 / .env 채우기** → `service env` 한 번 (개발 문서의 값은 여기서 다 나온다; API Key와 서버 클라이언트의 Client Secret만 웹 콘솔 — 넣을 위치는 [표](#발급된-키를-앱에-넣는-위치) 참고)
4. **인증 코드 작성** → 값을 다 얻었으면 [해당 프레임워크 quickstart 문서를 웹 조회 도구로 읽고](#인증-코드를-쓰기-전에-해당-프레임워크-quickstart-문서를-실제로-읽는다) 그 코드를 기준으로 붙인다. OAuth2 흐름을 직접 구현하지 않는다. 가입 콜백·계정 관리 화면·탈퇴는 [회원 흐름 문서](#회원-흐름을-구현할-때-읽을-문서)를 이어서 읽는다
5. **로그인/가입이 끝까지 안 갈 때** → MyIAM 오류 화면에서 멈췄으면 [화면 문구로 원인을 찾고](#회원-흐름을-구현할-때-읽을-문서), 앱까지 돌아왔으면 앱 코드를 뜯기 전에 셋을 순서대로 본다 — (a) `oc read`의 `redirect_uris`가 앱이 실제로 보내는 주소와 글자 단위로 같은지, (b) [`svc info read`의 `register_user`](#회원가입이-끝난-뒤의-동작은-서비스-설정이-정한다--register_user)에서 `auto_login`이 꺼져 있거나 `manual_signup`이 켜져 있지 않은지, (c) `oc read`의 `scopes`에 `offline_access`와 `authorization_grant_types`에 `refresh_token`이 있는지
6. **현재 설정 확인** → `service main read`로 개요 대시보드부터 보고, `information`/`ui`/`login-type`/`term`/`policy`/`field`로 세부 진입
7. **필드 하나만 변경** → 해당 플래그 사용 (예: `service ui update --theme DARK`)
8. **중첩/복잡한 데이터 변경** → `read | jq '{data:(.data | 수정)}' | update` — `--from-stdin`은 플래그가 있는 명령(`oc`, `information`/`ui`/`api`, `login-type`)에만 붙인다. `policy`/`term`/`field`/`*-detail`의 `update`에 붙이면 `unknown flag`
9. **순서 변경** (`login-type`, `policy`, `term`, `field`) → `position`에 (플래그 없이, stdin으로) `{"data":{"content":[{"id1":"<uid>"},...]}}` 형태로 전달
10. **눈으로 확인** → 실제 로그인·가입 화면(브랜딩/테마 반영)은 `service ui preview`, 약관·정책 본문이나 패널 값은 해당 `read --preview` (main/information/ui/term-detail/policy-detail만 지원; 받은 JSON을 로컬에서 렌더링한 것일 뿐 실제 사용자 화면은 아님)
11. **스크립팅/CI** → `login`으로 인증 정보를 저장해두면(OS 키체인, 헤드리스 환경은 `~/.myiam/credentials.yaml` 폴백) 같은 명령을 그대로 헤드리스로 사용 가능

## CLI에서 의도적으로 제외한 것

- Client Secret / API Key 생성 — 웹 콘솔 전용 (1회성 노출 UI, 명확한 사용자 동작 필요)
- 서비스 합의의 동의·취소·해지 신청·보완 응답 — OWNER가 합의서를 읽고 하는 계약 행위. CLI는 `svc agreement read|list|history`로 상태를 알려 주고 `console agreement`로 안내한다
- 서비스 생성/파기, 운영자 역할 초대/승인, 소유자 이전 — 되돌리기 어렵거나 사람 간 권한 위임이 필요한 작업, 관리자 콘솔 전용
- 조직(테넌트) 쓰기 동작 대부분 — 생성·삭제·복구·등급변경 요청(플랫폼 승인 필요), 결제/사업자 정보(개인정보), 멤버 초대·역할 변경·소유권 이관, 서비스 이동/양수도. CLI에 있는 쓰기는 `tenant update`(이름·아이콘)뿐이다
- 약관 개정 고지 등 대량 메일 발송 — 발송 건수를 사람이 직접 확인·입력해야 하는 되돌릴 수 없는 작업
- 최종 서비스 가입자(회원) 관리 — 이 CLI는 서비스의 "설정"을 다루는 도구이지 "가입자"를 다루는 도구가 아니다. 회원의 2단계 인증 초기화(사유 필수, 감사 로그)도 여기 든다 — `console user`

이 목록에 있는 작업을 요청받으면 명령을 찾지 말고 **관리자 콘솔에서 수행해야 한다고 안내**한다. 조회 명령(`tenant read`/`request list`/`member list`, `svc agreement read`)으로 현재 상태와 요청 결과를 확인해주는 것까지가 CLI의 역할이다.

## 스키마

`myiam-cli schema`로 전체 명령어 스펙(옵션, enum 값, stdin 필드 형태)을 기계가 읽을 수 있는 형태로 확인할 수 있다 — 명령어가 바뀌면 `cmd/schema.go`와 항상 동기화할 것.
