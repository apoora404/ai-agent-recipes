# AI Agent Recipes

AI 에이전트로 직접 결과물을 만들어 보는 한국어 실습 모음입니다. 각 실습에는 에이전트가 읽을 **작업 지시서(JSON)**와 사람이 따라 할 **시작 안내서**가 있습니다.

## 01. 글로 3D 전나무 만들기

사진 없이 글로 전나무 한 그루를 만들고, Blender에서 열 수 있는 3D 파일(`.glb`)로 저장합니다. AI 에이전트가 Tripo Studio를 사용할 수 있도록 연결하는 기능이 **MCP**입니다.

**[실습 파일 전체 다운로드 ZIP](https://github.com/apoora404/ai-agent-recipes/archive/refs/heads/main.zip)** · [시작 안내서](./Tripo_시작하기.txt) · [작업 지시서 보기](./Tripo_MCP_Agent.json)

**준비물**은 PC, [Tripo Studio](https://studio.tripo3d.ai/) 개인 무료 계정, 설치 명령 실행과 MCP·OAuth 로그인을 지원하는 AI 에이전트입니다. Claude Code, Codex, Cursor 등을 사용한다면 현재 환경에서 이 기능을 지원하는지 확인하세요.

> **시작 전 확인** · 무료 플랜의 생성물은 공개되며 비상업용입니다. 개인 사진은 사용하지 마세요. 이 실습은 Tripo 무료 크레딧을 총 15개 이내로 제한합니다. 생성은 한 번만 요청하고, 결과에 GLB 파일이 없을 때만 별도 내보내기를 한 번 요청합니다. 무료로 진행할 수 있는지 불확실하면 결제하지 않고 멈춥니다. AI 에이전트 이용료는 별도입니다.

### 따라 하기

1. Tripo Studio에 로그인한 뒤 위의 ZIP 파일을 내려받아 압축을 풉니다.
2. AI 에이전트에서 빈 실습 폴더를 열고, 압축을 푼 파일 중 `Tripo_MCP_Agent.json`을 채팅에 첨부합니다. 첨부가 안 되면 실습 폴더에 복사하세요. **MCP 설정 메뉴에 등록하는 파일이 아닙니다.**
3. 아래 문장을 복사해 에이전트에 보냅니다.

   ```text
   Tripo_MCP_Agent.json을 읽고 공식 MCP 설치부터 전나무 GLB 저장까지 순서대로 진행해 줘.
   무료 제공 크레딧 15개 이내에서 한 번만 생성하고, 내가 직접 할 일은 하나씩 알려 줘.
   ```

4. 설치 요청을 확인하고 **Tripo 로그인 화면에서 직접** 연결을 승인합니다. 비밀번호나 인증 코드는 채팅에 보내지 마세요.
5. 완료되면 실습 폴더에서 `tripo-output/christmas-tree.glb`를 찾습니다. Blender의 **파일 → 가져오기 → glTF 2.0**에서 이 파일을 열어 보세요.

### 중간에 끊겼다면

Tripo Studio 웹과 MCP는 같은 크레딧을 사용합니다. MCP에는 웹의 무료 재시도가 적용되지 않습니다. 처음부터 다시 시작하지 말고 같은 실습 폴더를 여세요. 채팅에만 첨부했던 `Tripo_MCP_Agent.json`이 보이지 않으면 다시 첨부한 뒤 아래 문장을 보내세요.

```text
Tripo_MCP_Agent.json을 읽고 기존 작업부터 확인해 줘.
이미 생성이나 내보내기를 요청했다면 다시 요청하지 말고 기존 결과만 찾아 줘.
요청 여부가 불분명하면 멈추고, Studio에서 직접 확인하는 방법을 알려 줘.
```

연결 방법과 무료 이용 조건은 [Tripo 공식 MCP 안내](https://studio.tripo3d.ai/mcp)와 [요금제](https://www.tripo3d.ai/pricing)에서 확인하세요.
