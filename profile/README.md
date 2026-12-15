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

### 무엇을 하나요

- **CoreServer (Go)**: 마크 서버 인증, DB·Redis 접속 관리, Gate 프록시 라우팅, 모듈 설치·관리, 웹패널.
- **Framework (Kotlin)**: 마크 서버마다 하나 설치하는 Paper/Folia 플러그인. 모듈이 저장소를 몰라도 데이터·메시지를 쓰게 합니다.
- **RESR**: 게임 이벤트를 밖으로 보내고, 밖에서 온 액션을 게임 안에서 실행하는 이벤트 중계. 웹패널에서 Python·JS 스크립트로 씁니다.
- **모듈**: 게임 기능은 전부 모듈입니다. 모듈 하나 = 레포 하나, CoreServer에 넣으면 마크 서버 쪽 짝까지 알아서 배포됩니다.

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
