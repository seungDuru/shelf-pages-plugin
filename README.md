# shelf-pages 플러그인

[shelf-pages](https://shelf-pages.vercel.app)에 HTML·마크다운 페이지를 올리고, 찾고, 고치는 Claude Code 플러그인입니다. shelf MCP 연결과 스킬 두 개가 함께 설치됩니다.

- `shelf`: 어느 공간·주제에 올릴지, MCP와 CLI 가운데 무엇으로 올릴지, 고친 결과를 되돌리는 법
- `shelf-import`: claude.ai 아티팩트를 shelf로 옮기는 절차

## 설치

```sh
claude plugin marketplace add seungDuru/shelf-pages-plugin
claude plugin install shelf@shelf-pages
```

Claude Code에서 처음 shelf 도구를 쓸 때 브라우저가 열립니다. shelf에 가입한 계정으로 로그인하고 '허용'을 누르세요. shelf는 초대받은 사람만 가입할 수 있습니다.

다른 연결 방법(claude.ai 커넥터, CLI, 봇)은 shelf의 [Claude 연결](https://shelf-pages.vercel.app/connect) 화면에 있습니다.

## 들어 있는 것

```
.claude-plugin/marketplace.json     마켓플레이스(이름 shelf-pages)
plugins/shelf/.claude-plugin/plugin.json
plugins/shelf/.mcp.json             shelf MCP 주소(비밀 값 없음, 로그인은 OAuth)
plugins/shelf/skills/shelf/SKILL.md
plugins/shelf/skills/shelf-import/SKILL.md
```

이 저장소는 shelf-pages 앱 저장소의 `plugin/` 폴더를 옮겨 온 것입니다. 고칠 때는 앱 저장소에서 고친 뒤 이곳에 반영합니다.
