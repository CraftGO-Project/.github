<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="assets/logo.svg" alt="CraftGO" width="420">
  </picture>
</p>

<p align="center"><b>여러 마인크래프트 서버를 하나로 묶는 Go 기반 서버 인프라</b><br>
중앙 서버 하나가 마크 서버·프록시·DB·Redis·모듈을 관리하고, 웹패널에서 전부 다룹니다.</p>

<p align="center">
  <a href="https://minecraft.wiki/w/Java_Edition_1.21.11"><img src="assets/chips/minecraft.svg" alt="Minecraft 1.21.11" height="28"></a>
  <a href="https://papermc.io/software/paper"><img src="assets/chips/paper.svg" alt="Paper" height="28"></a>
  <a href="https://papermc.io/software/folia"><img src="assets/chips/folia.svg" alt="Folia" height="28"></a>
  <a href="https://go.dev"><img src="assets/chips/go.svg" alt="Go" height="28"></a>
  <a href="https://kotlinlang.org"><img src="assets/chips/kotlin.svg" alt="Kotlin" height="28"></a>
</p>

---

### 무엇으로 이루어져 있나요

#### 📚 문서

| | |
|:--|:--|
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/Docs-dark.svg"><img src="assets/Docs.svg" alt="Docs" height="44"></picture> | CraftGO 전체 설계도예요. 무엇을 왜 그렇게 정했는지(결정 기록), 기능별 명세, 로고·색 같은 브랜드 규칙이 모여 있어요. 처음이라면 여기부터 보면 돼요. |

#### 🧱 기반

모든 서버와 모듈이 올라서는 바닥이에요.

| | |
|:--|:--|
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/CoreServer-dark.svg"><img src="assets/CoreServer.svg" alt="CoreServer" height="44"></picture> | CraftGO의 두뇌예요. 마크 서버들을 확인해서 연결하고, 플레이어를 알맞은 서버로 보내고, DB·Redis를 관리하고, 모듈을 설치해 돌려요. 웹패널도 여기서 떠요. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/Framework-dark.svg"><img src="assets/Framework.svg" alt="Framework" height="44"></picture> | 마크 서버마다 하나씩 넣는 플러그인이에요. 서버를 CoreServer에 이어 주고, 모듈이 DB나 Redis를 몰라도 데이터를 저장하고 서버끼리 이야기하게 해 줘요. 게임 이벤트를 밖으로 내보내는 RESR도 들어 있어요. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/CDK-dark.svg"><img src="assets/CDK.svg" alt="CDK" height="44"></picture> | Go로 모듈을 만들 때 가져다 쓰는 개발 도구 모음이에요. 플레이어에게 메시지 보내기, 이벤트 받기, 웹패널 탭 만들기를 몇 줄로 할 수 있어요. 숫자 5는 CoreServer와 맞물리는 버전이에요. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/ScriptSDK-dark.svg"><img src="assets/ScriptSDK.svg" alt="ScriptSDK" height="44"></picture> | 웹패널에서 Python이나 JS로 게임 스크립트를 짤 때 쓰는 도구예요. "누가 들어오면 인사하기"처럼 게임 이벤트를 받아 행동을 시킬 수 있어요. |

#### 🧩 템플릿

| | |
|:--|:--|
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/ModuleTemplate-dark.svg"><img src="assets/ModuleTemplate.svg" alt="ModuleTemplate" height="44"></picture> | 새 모듈을 시작하는 빈 틀이에요. Use this template를 누르고 이름만 정하면, 이름과 로고까지 바뀐 모듈이 바로 준비돼요. |

#### 🎮 모듈

게임 기능은 전부 모듈이에요. CoreServer에 넣으면 모든 서버에 알아서 깔려요.

| | |
|:--|:--|
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/ContentCore-dark.svg"><img src="assets/ContentCore.svg" alt="ContentCore" height="44"></picture> | 게임 콘텐츠를 통째로 맡아요. 리소스팩, 커스텀 아이템과 무기, 스킬과 이펙트, 몹과 사냥터, 3D 모델과 애니메이션, GUI 메뉴, 그리고 이걸 만드는 웹 편집기까지 들어 있어요. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/PermCore-dark.svg"><img src="assets/PermCore.svg" alt="PermCore" height="44"></picture> | 권한을 맡아요. 누가 무엇을 할 수 있는지 그룹으로 정해 두면 모든 서버에 똑같이 적용돼요. 웹패널 "권한" 탭에서 바로 고쳐요. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/InventoryCore-dark.svg"><img src="assets/InventoryCore.svg" alt="InventoryCore" height="44"></picture> | 인벤토리를 맡아요. 서버를 옮겨도 가방이 그대로 따라오고, 자동으로 저장해 두었다가 문제가 생기면 예전 상태로 되돌려요. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/TextCore-dark.svg"><img src="assets/TextCore.svg" alt="TextCore" height="44"></picture> | 채팅을 맡을 모듈이에요. 채팅 채널, 닉네임, 이름 앞 칭호, 머리 위 이름표를 다뤄요. 아직 준비 중이에요. |

#### 🛠 도구

| | |
|:--|:--|
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/AgentBench-dark.svg"><img src="assets/AgentBench.svg" alt="AgentBench" height="44"></picture> | AI와 대화하면서 블록 모델을 만드는 편집기예요. 만든 모델은 바로 ContentCore로 보내 게임에서 쓸 수 있어요. |

### 구조

```mermaid
flowchart LR
  P([플레이어]) --> G[Gate 프록시]
  G --> S1[마크 서버<br/>Paper / Folia<br/>+ Framework]
  G --> S2[마크 서버<br/>+ Framework]
  C[CoreServer<br/>웹패널 · 인증 · 모듈 관리] -- 등록·라우팅 --> G
  C <-- 인증 · RESR --> S1
  C <-- 인증 · RESR --> S2
  C --- M[(MySQL)]
  C --- R[(Redis)]
  C --> CM[CoreModule들<br/>Go, CDK]
  CM -. 짝 모듈 배포 .-> S1
```

### 상태

기반(CoreServer·Framework·RESR) 1.0.0을 마치고 콘텐츠 모듈(리소스팩·아이템·스킬·몹·모델·GUI)을 만드는 중입니다.
지금은 비공개로 개발하고 있습니다.
