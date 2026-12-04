# shelf CLI 참고(에이전트용)

CLI는 npm 패키지 `shelf-pages`다. 설치하지 않고 `npx -y shelf-pages@latest <명령>`으로 실행한다(아래에서는 `shelf`로 줄여 쓴다). Node 20 이상이 필요하다.

**항상 `--json`을 붙인다.** 결과는 표준 출력에 JSON 한 줄, 오류는 표준 오류에 `{"error":{"code","message","details","exit"}}` 한 줄로 나온다. 종료 코드로 다음 할 일을 고른다.

## 종료 코드

| 코드 | 뜻 | 할 일 |
|---|---|---|
| 0 | 성공 | 결과를 읽는다 |
| 1 | 사용법·입력 오류(`invalid`, 파일 없음, 바이너리 `cat`) | `message`를 읽고 인자를 고친다. 같은 명령을 그대로 반복하지 않는다 |
| 2 | 로그인 필요(토큰 없음·만료·폐기) | 아래 "로그인" 절차 |
| 3 | 권한 없음 | 그 공간에서 viewer이거나 토큰이 그 공간을 못 쓴다. `whoami`의 `writable` 공간을 고르거나 사용자에게 알린다 |
| 4 | 없음(페이지·공간·주제·파일) | ID·slug를 `ls`/`search`/`topics`로 다시 확인한다 |
| 5 | 충돌. `details.reason`으로 나뉜다 | 아래 "충돌" 표 |
| 6 | 크기·저장 용량 한도 | 사진을 줄이거나 불필요한 파일을 뺀다. 용량 한도면 사용자에게 알린다(오래된 페이지 정리, 팀 공간은 운영자가 한도를 늘림) |
| 7 | 서버 연결·서버 오류 | 잠시 뒤 한 번 다시 시도한다. 게시였으면 `details.request_id`를 `--request-id`로 붙여 같은 명령을 보낸다. 이미 저장됐어도 페이지가 둘 생기지 않는다 |

### 충돌(종료 코드 5)

| `details.reason` | 뜻 | 할 일 |
|---|---|---|
| `stale` | 그사이 다른 사람이 고쳤다. `details.current_version`이 현재 번호 | `cat`으로 바뀐 내용을 보고 남의 수정을 덮어쓰지 않게 합친 뒤, 그 번호를 `--base`로 다시 보낸다 |
| `request_in_progress` | 같은 `--request-id`의 게시가 아직 처리 중 | 잠시 뒤 같은 명령을 그대로 다시 보낸다 |
| `request_id_mismatch` | 같은 `--request-id`를 다른 내용에 썼다 | 새 `--request-id`로 보낸다 |
| `slug_taken` | `--slug`를 다른 페이지가 쓰고 있다 | 다른 `--slug`를 쓰거나 빼고 보낸다 |
| `topic_exists` | `topics --create`의 slug가 이미 있다 | `topics`로 그 주제를 확인해 그대로 쓴다 |

## 로그인(종료 코드 2일 때만)

1. 먼저 `shelf whoami --json`으로 정말 로그인이 필요한지 본다.
2. `shelf login --no-open --json`을 **백그라운드로** 실행한다. 승인을 최대 5분 기다리며 막혀 있기 때문이다.
3. 출력의 첫 줄 `{"login_url": "...", "user_code": "ABCD-2345", "expires_in": 300}`에서 주소와 확인 코드를 꺼내 **둘 다 사용자에게 글로 건넨다.** 사용자는 원격 접속 중일 수 있으므로 이 컴퓨터에서 브라우저를 띄우지 않는다. 알릴 내용은 다음과 같다.
   - 5분 안에 열어야 한다는 점
   - 다른 기기의 브라우저에서 열어도 된다는 점
   - 승인 화면에 확인 코드를 입력하고, CLI가 쓸 작업 공간과 권한을 고른 뒤 "허용"을 누르라는 점
   - 확인 코드는 승인 주소에 들어 있지 않다. 주소만 받은 사람은 승인할 수 없게 하려는 것이므로, 주소와 코드를 대화 밖(공개 채널 등)에 올리지 않는다.
4. 명령이 끝나면 마지막 줄 `{"logged_in": true, "via", "workspaces"}`를 확인한다. 종료 코드 2와 `login_timeout`이면 새 주소로 1~3을 다시 한다. "이미 사용되었습니다"나 "만료되었거나 이미 승인되었습니다"도 `login`을 처음부터 다시 실행한다. 종료 코드 7과 `unsupported_server`는 서버가 아직 이 CLI 버전을 모르는 것이므로 잠시 뒤 다시 한다.
- 사용자에게 토큰을 받거나 보여 달라고 하지 않는다. 설정 파일(`~/.config/shelf-pages/config.json`)에 토큰이 있으니 읽거나 출력하지 않는다.
- 승인 화면의 "허용"은 사용자가 누른다. 브라우저 도구가 있어도 대신 누르지 않는다.
- 로그인으로 받은 토큰은 쓸 때마다 만료일이 90일 뒤로 늘어난다. 90일 동안 쓰지 않은 컴퓨터에서만 다시 로그인한다.
- 이 컴퓨터에서 shelf 연결을 끊어 달라고 하면 `shelf logout --json`을 실행한다. 브라우저 로그인으로 받은 토큰은 서버에서도 폐기하고 `{"logged_out": true, "token_revoked": true}`를 낸다. `token_revoked`가 `null`이면 저장된 토큰이 없었던 것이다. `false`면 `reason`을 본다: `manual_token`은 사용자가 설정 화면에서 만든 토큰이라 일부러 남긴 것이고(다른 곳에서도 쓸 수 있다), `unreachable`·`unsupported_server`는 서버에서 폐기하지 못한 것이다. 둘 다 폐기가 필요하면 웹 설정의 개인 토큰에서 하라고 알린다.
- 봇·서버처럼 사람이 없는 곳은 사용자가 웹 설정에서 만든 개인 토큰을 `SHELF_TOKEN` 환경 변수로 준다. 운영 서버가 아니면 `SHELF_URL`도 준다.

## 명령과 JSON 결과

| 명령 | 결과(`--json`) |
|---|---|
| `shelf whoami` | `{logged_in, url, user_id, via, token_scope, default_workspace, workspaces:[{id,slug,name,personal,role,writable}]}` |
| `shelf guide` | `{guide}`: 페이지 작성 가이드(마크다운). 첫 게시 전에 한 번 읽는다. MCP 이름 옆 괄호의 CLI 명령을 따른다 |
| `shelf ws` | `[{id,slug,name,personal,role,writable}]` |
| `shelf topics <공간>` | `[{slug,name,defaultVisibility,pageCount,...}]` |
| `shelf topics <공간> --create <이름> [--slug 영문] [--visibility 기본값]` | 만든 주제 `{slug,name,defaultVisibility,...}`. 사용자가 동의했을 때만 쓴다. 한글 이름이면 `--slug`(영문 소문자·숫자·`-`)를 주어야 읽기 쉬운 주소가 된다 |
| `shelf tags [공간]` | `[{id,name,pageCount}]`. 새 태그를 붙이기 전에 비슷한 것이 있는지 본다. 공간을 빼면 기본 공간 |
| `shelf ls [--ws 공간] [--topic 주제] [--tag 태그] [--limit N] [--deleted]` | `[{page_id,title,topic,visibility,updated_at,...}]` (최근 수정 순). `--deleted`는 휴지통 |
| `shelf search <검색어> [--ws 공간] [--limit N]` | 위와 같고 관련도 순, `snippet` 포함 |
| `shelf info <페이지>` | `{page_id,slug,title,summary,workspace:{id,slug,name},topic:{id,slug,name},tags,visibility,kind,base_version,files:[{path,size,content_type,sha256}],storage_bytes,can,app_url,share_url,embed_url}`. 마크다운 페이지의 `files`에는 변환된 `index.html`이 나온다 |
| `shelf cat <페이지> [--path 파일] [--version 번호]` | `{page_id,version,path,content}`. 마크다운 페이지는 원문을 주고 `path`는 `"(markdown source)"`다. 바이너리 파일은 종료 코드 1 |
| `shelf cat <페이지> -o <파일>` | 원문을 파일에 쓰고 `{page_id,version,path,file,bytes}`. 고친 뒤 다시 올릴 때 쓴다 |
| `shelf history <페이지>` | `[{number,current,created_at,created_by,created_via,message}]` |
| `shelf publish ...` | `{page_id,version,title,visibility,app_url,share_url,embed_url,files,images,created}` |
| `shelf edit <페이지> --old <글> --new <글>` 또는 `--edits <JSON 파일\|->` `[--base 번호] [--path 파일] [-m 메시지]` | publish와 같다. 아래 "고치기" |
| `shelf set <페이지> [--title] [--summary] [--topic] [--tag a,b] [--slug] [--visibility]` | `info`와 같다. 내용·기록 번호는 그대로다. `--tag=`이면 태그를 비운다 |
| `shelf revert <페이지> [번호]` | publish와 같다 |
| `shelf share <페이지> --visibility link\|workspace\|private` | `info`와 같다 |
| `shelf rotate-link <페이지>` | `info`와 같고 `share_url`이 새 링크다. 예전 링크는 바로 막힌다. `link` 페이지에서만 된다 |
| `shelf copy <페이지> --topic 주제 [--ws 공간]` | 새 페이지의 `info`. `--ws`를 빼면 원본과 같은 공간에 복제한다. 다른 공간으로 옮기는 기능은 없고 복제만 한다 |
| `shelf delete <페이지>` | `{page_id,deleted,restore_until}`. 휴지통으로 보낸다 |
| `shelf restore <페이지>` | `info`와 같다. `ls --deleted`로 ID를 찾는다 |
| `shelf clear-history <페이지> --yes` | `{page_id,removed}`. 이전 기록을 모두 지우고 되돌릴 수 없다. 사용자가 분명히 원할 때만 `--yes`를 붙인다 |
| `shelf usage [공간]` | `{workspace,used,limit}`(바이트, `limit`이 `null`이면 한도 없음) |

`shelf help --json`은 `{help}`로 전체 명령 설명을 준다. `<페이지>`에는 `page_id`나 앱 주소의 ID를 넣는다. `shelf open`은 이 컴퓨터에 브라우저를 띄우므로 쓰지 않고, `app_url`을 사용자에게 알려 준다.

## 게시

```sh
# 새 페이지: 파일 하나(.md 또는 .html)
npx -y shelf-pages@latest publish 회의록.md --ws youth --topic meetings --tag 회의록 --json

# 새 페이지: 폴더(index.html + css·js·그림). 첨부가 많아도 자동으로 나눠 보낸다
npx -y shelf-pages@latest publish ./report --ws youth --topic reports --title "11월 보고서" --json

# 기존 페이지를 새 내용으로 바꾸기
npx -y shelf-pages@latest info <페이지> --json          # base_version, title 확인
npx -y shelf-pages@latest publish 회의록.md --page <페이지> --base <base_version> --title "<지금 제목>" -m "안건 3 추가" --json
```

- `--ws`를 빼면 `whoami`의 `default_workspace`로 간다. 그것이 `null`이면 `--ws`가 꼭 필요하다.
- `--topic`을 빼면 그 공간의 주제가 하나뿐일 때 그것으로, 아니면 `general` 주제로 간다. 둘 다 아니면 종료 코드 1과 함께 `details.topics`에 고를 수 있는 주제가 온다. 내용에 맞는 주제가 있으면 `topics`로 slug를 확인해 넣는다.
- `--visibility`를 빼면 주제의 기본값을 따른다. 외부에 보낼 때만 `link`로 한다.
- `--request-id <값>`: 다시 시도할 때 같은 값을 쓰면 게시가 한 번만 된다. 처음부터 값을 정해 두면 안전하다(예: `회의록-20261204`). 주지 않으면 CLI가 만들고, 서버 오류(7)로 끝나면 `details.request_id`로 알려 준다. `--page`와 함께 쓸 때는 `--base`도 준다.
- `--page`로 다시 게시할 때 폴더를 주면 폴더 내용으로 전부 바꾼다. 마크다운·HTML 파일 하나를 주면 본문만 바뀌고 첨부는 이어받는다. 첨부를 지우려면 `--delete a.png,b.css`를 함께 준다.
- 제목은 새 내용의 `<title>`이나 첫 `# 제목`에서 다시 뽑는다. 지금 제목을 지키려면 `--title`을 함께 준다.
- 그림은 HTML에 base64로 넣지 말고 폴더에 파일로 두고 상대 경로로 부른다. shelf가 위치 정보를 지우고 크기를 줄인다(`--no-optimize`로 끈다).

## 고치기(몇 군데만)

`shelf edit`를 쓴다(MCP `edit_page`와 같다).

1. `shelf cat <페이지> --json`으로 현재 원문과 `version`을 본다. 마크다운 페이지는 원문 기준으로 고친다.
2. 한 곳이면 `shelf edit <페이지> --base <version> --old "<찾을 글>" --new "<바꿀 글>" -m "<무엇을 고쳤는지>" --json`.
   - `--old`·`--new`는 `-`로 시작하는 글(`- [ ] 항목`)도 그대로 받는다.
3. 여러 곳이거나 여러 줄이면 `[{"old_text": "...", "new_text": "..."}]`를 JSON 파일로 쓰고 `--edits <파일>`로 보낸다(`--edits -`이면 표준 입력).
- `old_text`는 문서에서 정확히 한 번 나와야 한다. 못 찾거나 여러 번 나오면 종료 코드 1이니, 앞뒤 글을 더 넣어 다시 보낸다.
- HTML 페이지의 다른 파일(CSS 등)은 `--path style.css`로 고친다.
- 사람이 `set`으로 바꿔 둔 제목·요약은 `edit`가 건드리지 않는다. 자동으로 뽑힌 제목은 첫 제목을 고치면 따라 바뀐다.

고칠 곳이 많아 전체를 다시 쓰는 편이 낫다면 `cat -o <파일>`로 받아 고친 뒤 `publish <파일> --page <페이지> --base <version> --title "<지금 제목>"`으로 올린다.
