<div align="center">

<img src="images/icon.png" width="96" alt="Hearthlog 아이콘">

# Hearthlog

**AI가 일하는 모습은 픽셀 길드로, 취업 준비는 모험으로.**

Claude Code와 Codex가 하는 일을 작은 길드에서 지켜보고,<br>
기다리는 동안 면접, 개발 용어, CS를 공부하는 Windows와 Mac 앱이에요.

[![최신 버전](https://img.shields.io/github/v/release/maru-dev4905/hearthlog-releases?label=%EC%B5%9C%EC%8B%A0%20%EB%B2%84%EC%A0%84&color=e07b3a)](https://github.com/maru-dev4905/hearthlog-releases/releases/latest)
![Windows 11](https://img.shields.io/badge/Windows%2011-x64-4a7c9c)
![macOS 13 이상](https://img.shields.io/badge/macOS%2013%2B-Apple%20Silicon-4a7c9c)
![한국어](https://img.shields.io/badge/%EC%96%B8%EC%96%B4-%ED%95%9C%EA%B5%AD%EC%96%B4-5f7f4a)

### [⬇ 내려받기](https://github.com/maru-dev4905/hearthlog-releases/releases/latest)

[설치](#설치) · [처음 5분](#처음-5분) · [기능](#기능) · [AI 연결](#ai-연결-선택) · [내 자료](#내-자료는-어디에-있나요) · [자주 묻는 것](#자주-묻는-것)

<img src="images/guild.png" alt="픽셀로 그린 길드 홀에서 길드원 세 명이 각자 일을 하는 화면">

</div>

> 화면 속 작업, 저장소, 기록은 모두 소개하려고 지어낸 예시예요.

## 무엇을 할 수 있나요

| 기능 | 하는 일 |
|---|---|
| 🏰 **AI 지켜보기** | 쓰던 AI CLI에서 시킨 일을 길드원이 돌아다니며 보여줘요 |
| 🃏 **면접 카드 대결** | 면접관의 카드를 뽑아 질문 255개에 답해요 |
| ⚔️ **단어 토벌전** | 개발 줄임말 96개가 몬스터로 나와요 |
| 📚 **서재** | 책 41권, 레슨 1,550개. 내 프로젝트도 배울 수 있어요 |
| 🔥 **모닥불 집중** | 집중할수록 모닥불이 커지는 타이머예요 |
| 🏃 **운동 기록** | 달린 거리만큼 길이 열리고, 운동한 만큼 거인이 깨어나요 |
| 📅 **일주일 돌아보기** | 한 주 동안 한 일, 막힌 질문, 다음에 볼 질문을 한 장으로 봐요 |
| 👑 **꾸미기** | 옷 238가지, 소품과 가구 158가지. 공부해서 번 골드로 사요 |

## 설치

### Windows

1. [최신 버전 페이지](https://github.com/maru-dev4905/hearthlog-releases/releases/latest)에서 `Hearthlog-setup-버전.exe`를 받아요.
2. 받은 파일을 열고 설치할 폴더를 골라요.
3. Windows가 "PC를 보호했습니다"라고 막으면 **추가 정보 → 실행**을 눌러요. 아직 코드 서명을 하지 않은 앱이라 나오는 화면이에요. 이 페이지에서 받은 파일일 때만 눌러 주세요.

### Mac

M1부터 나온 애플 칩 맥에서 돼요. 인텔 맥에서는 안 돼요.

1. [최신 버전 페이지](https://github.com/maru-dev4905/hearthlog-releases/releases/latest)에서 `Hearthlog-mac-버전.dmg`를 받아요.
2. 받은 파일을 열고 **Hearthlog**를 **응용 프로그램** 폴더로 끌어 놓아요.
3. Hearthlog를 한 번 열면 맥이 막아요. 애플에 돈을 내고 확인받은 앱이 아니라서 나오는 화면이에요. 이 페이지에서 받은 파일일 때만 이어서 해 주세요.
4. **시스템 설정 → 개인정보 보호 및 보안**에서 아래쪽 **보안**으로 내려가 **그래도 열기**를 눌러요. 이 단추는 앱을 열려고 한 뒤 1시간쯤만 보여요. ([Apple 안내](https://support.apple.com/ko-kr/guide/mac-help/mh40616/mac))

> 맥용은 이번에 처음 나왔어요. GitHub의 맥에서 자동 시험으로만 확인했고, 사람이 쓰는 맥에서 마이크, 알림, API 키 저장은 아직 확인하지 못했어요. 이상한 점이 있으면 [이슈](https://github.com/maru-dev4905/hearthlog-releases/issues)에 알려 주세요.

### 필요한 것

| 필요한 것 | 내용 |
|---|---|
| 운영 체제 | Windows 11 64비트, 또는 macOS 13 이상(애플 칩) |
| 빈 공간 | 약 600MB |
| Git | 저장소 화면을 쓸 때만 |
| API 키 | 없어도 돼요 |

<details>
<summary>받은 파일이 원본과 같은지 확인하기</summary>

Windows는 PowerShell, 맥은 터미널에서 아래 명령을 돌리고, 나온 값을 같은 버전의 `latest.json`(맥은 `latest-mac.json`)에 있는 `sha512`와 견줘요. 대문자와 소문자는 달라도 괜찮아요.

```powershell
Get-FileHash .\Hearthlog-setup-0.12.0.exe -Algorithm SHA512
```

```bash
shasum -a 512 Hearthlog-mac-0.12.0.dmg
```

</details>

## 처음 5분

1. **앱을 켜면** 글자 크기, AI CLI, 면접 AI, 말하기를 차례로 물어봐요. 모두 건너뛰어도 되고, 설정에서 다시 할 수 있어요.
2. **길드 홀에서 `예시 기록 보기`를 눌러요.** AI를 연결하지 않아도 길드가 어떻게 움직이는지 볼 수 있어요.
3. **오늘의 의뢰를 하나 해요.** 3분쯤 걸리고, 끝내면 골드를 받아요.
4. **소품샵이나 옷장에 가서** 번 골드로 길드를 꾸며요.

무엇이든 찾고 싶으면 `Ctrl+K`를 누르세요.

## 기능

### 🏰 AI가 하는 일 지켜보기

일은 쓰던 CLI에서 그대로 시켜요. 길드원이 책을 읽고, 망치질하고, 시험하는 모습으로 지금 무엇을 하는지 보여줘요. 허락을 기다리는 일이 있으면 바로 알 수 있어요.

<img src="images/org.png" alt="나, AI CLI, 길드원이 실로 이어진 조직도">

**연결하기**

1. **작업 → AI CLI 연결**에서 쓰는 CLI의 **연결**을 눌러요. Orca를 쓰면 맨 위 **Orca** 줄을 눌러요.
2. 켜 둔 CLI 창은 껐다 켜요. Codex는 `/hooks`를 열어 hearthlog 줄을 한 번 허락해요.
3. 평소처럼 CLI에서 일을 시켜요. AI가 답을 기다리거나 오래 걸린 일을 끝내면 알림으로 알려 줘요.

<p align="center"><img src="images/connect.png" width="520" alt="AI CLI마다 연결 버튼이 있는 창"></p>

| CLI | 상태 |
|---|---|
| Claude Code, Codex | 진짜 프로그램으로 확인했어요 |
| Gemini CLI, Kiro, Antigravity, OpenCode | 공식 문서대로 만들었고, 진짜 프로그램으로는 아직 확인하지 못했어요 |

하스로그는 **보기만** 해요. 명령을 대신 돌리거나 허락을 대신 누르지 않아요. 연결할 때 CLI 설정 파일에 신호를 보내는 줄을 넣는데, 원래 파일은 옆에 복사해 두고 **끊기**를 누르면 그 줄만 빼요. 앱이 켜져 있는 동안의 일만 보여요.

### 🃏 면접 카드 대결

면접관이 든 카드를 한 장 뽑으면 질문이 나와요. 잘 답하면 상대의 하트가, 대충 답하면 내 하트가 깨져요.

<img src="images/interview-pick.png" alt="면접관이 카드 네 장을 부채꼴로 들고 있는 화면">

- 프로젝트, 인성, 프론트엔드, 백엔드, 인프라, CS 등 **질문 255개**와 모범 답변이 있어요.
- 글로 적거나, 마이크 버튼을 누르고 말해도 돼요.
- 못 답해도 모범 답변을 읽고 내 말로 다시 답하면 하트가 돌아와요.

<img src="images/interview-answer.png" alt="질문에 답을 적고 힌트를 보는 화면">

### ⚔️ 단어 토벌전

`a11y`, `k8s` 같은 개발 줄임말 96개가 몬스터로 나와요. 뜻을 맞히면 공격하고, 틀린 용어는 나중에 다시 나와요. 일주일 동안 한 공부는 모두 **주간 보스**의 체력을 깎아요. 놓쳐도 벌은 없어요.

| 토벌전 | 주간 보스 |
|---|---|
| <img src="images/hunt.png" alt="폭포 앞에서 몬스터와 뜻 맞히기를 하는 화면"> | <img src="images/boss.png" alt="상자를 진 거인 모양의 주간 보스"> |

### 📚 서재

CS 기초부터 프론트엔드, 백엔드, 인프라, AI까지 **41권**이 있어요. 레슨 하나는 5분 안팎이고, 틀린 문제는 며칠 뒤에 다시 물어봐요.

| 책장 | 레슨 지도 |
|---|---|
| <img src="images/library.png" alt="분야마다 책이 꽂힌 책장"> | <img src="images/lesson-map.png" alt="레슨이 모험 지도로 이어진 화면"> |

**내 프로젝트**에 저장소 폴더를 넣으면, 커밋과 문서를 읽어서 "왜 이렇게 만들었나요?"에 답할 수 있게 가르쳐 줘요. 폴더는 읽기만 하고 고치지 않아요.

<img src="images/project.png" alt="저장소의 결정과 기술을 네 개 장으로 나눠 보여주는 화면">

### 🔥 모닥불 집중

할 일과 시간을 정하고 시작하면 바탕 화면 구석에 작은 타이머가 떠요. 다른 화면에 가거나 앱을 껐다 켜도 이어져요.

<img src="images/focus.png" alt="밤하늘 아래 모닥불 옆에 앉은 길드원과 25분 타이머">

### 🏃 운동도 모험으로

- **러닝 탐험:** 러닝 앱 화면을 끌어다 놓으면 거리와 시간을 읽어요. 거리가 쌓이면 새 지역이 열려요.
- **거인 단련장:** 헬스 기록을 적으면 운동한 부위부터 바위 거인이 깨어나요. 쉬어도 다시 잠들지 않아요.

| 러닝 탐험 | 거인 단련장 |
|---|---|
| <img src="images/running.png" alt="구름 위 등대까지 이어진 러닝 길"> | <img src="images/giant.png" alt="바위 거인이 깨어나는 단련장"> |

### 📅 일주일 돌아보기

**기록 → 일주일**에서 요일마다 한 일과 막힌 질문, AI가 한 일을 봐요. 다음에 볼 질문도 세 개 골라 줘요. 일요일과 월요일에는 위쪽에 **한 주 돌아보기** 단추가 떠요.

<img src="images/week.png" alt="요일마다 한 공부와 운동, 다음에 볼 질문, AI가 한 일이 있는 화면">

### 👑 길드원과 길드 꾸미기

골드는 공부해야만 벌 수 있고, 쉬었다고 줄지 않아요. 옷과 소품은 사기 전에 공짜로 입혀 보고 놓아 볼 수 있어요.

| 옷장 | 소품샵 |
|---|---|
| <img src="images/closet.png" alt="공룡 두건과 갓을 쓴 길드원이 있는 옷장"> | <img src="images/shop.png" alt="벽지와 가구를 고르는 소품샵"> |

## 단축키

맥에서는 `Ctrl` 대신 `⌘`를 눌러요. 토벌(`Ctrl+H`)과 누르고 말하기(`Ctrl+Shift+Space`)만 그대로예요.

| 화면 | 키 | 화면 | 키 |
|---|---|---|---|
| 길드 | `Ctrl+1` | 기록 | `Ctrl+8` |
| 작업 | `Ctrl+2` | 소품샵 | `Ctrl+9` |
| Git | `Ctrl+3` | 조직도 | `Ctrl+0` |
| MCP | `Ctrl+4` | 서재 | `Ctrl+B` |
| 길드원 | `Ctrl+5` | 토벌 | `Ctrl+H` |
| 면접 | `Ctrl+6` | 집중 | `Ctrl+T` |
| 단어 | `Ctrl+7` | 설정 | `Ctrl+,` |
| **무엇이든 찾기** | `Ctrl+K` | **누르고 말하기** | `Ctrl+Shift+Space` |

## AI 연결 (선택)

면접 답변을 AI가 판정하게 하려면 둘 중 하나를 골라요. 둘 다 없으면 정해진 규칙으로만 보는 **예시 판정**이 나와요. 낱말이 겹치는지 정도만 보니 참고만 해 주세요.

| | 이 PC의 AI 모델 | Claude API |
|---|---|---|
| 돈 | 들지 않아요 | 쓴 만큼 내요 |
| 답변을 보내는 곳 | 이 PC를 떠나지 않아요 | Anthropic |
| 준비 | [Ollama](https://ollama.com/download)와 모델 받기 | 설정에 API 키 넣기 |

**이 PC의 모델 쓰기**

```powershell
ollama pull gemma4:e4b-it-qat   # 약 6GB
```

그다음 **설정 → 이 PC의 AI 모델 → 모델 찾기**에서 모델을 고르고 **이 모델 쓰기**를 눌러요.

## 내 자료는 어디에 있나요

- 기록은 모두 이 PC의 `%APPDATA%\Hearthlog`(맥은 `~/Library/Application Support/Hearthlog`)에 있어요. 회원 가입도 없고, 사용 기록을 모으지도 않아요.
- 이력서와 면접 답변은 Claude API를 골랐을 때만, 질문과 판정에 필요한 만큼 보내요.
- 말한 소리와 러닝 사진은 이 PC 안에서 읽고 저장하지 않아요.
- CLI에서 시킨 말, 도구 이름, 파일 이름, 명령은 이 PC에만 적어요. 파일 내용은 적지 않아요.
- 인터넷에는 새 버전을 찾을 때(GitHub), 말하기 모델을 받을 때(Hugging Face), 직접 고른 AI를 쓸 때 연결해요.

## 업데이트와 제거

- **업데이트:** 새 버전이 나오면 앱 위쪽에 버튼이 떠요. **설정 → 업데이트**에서 직접 찾을 수도 있어요. 버튼이 잘 안 되면 새 설치 파일을 받아 그 위에 설치하세요. 기록은 그대로 남아요.
- **맥의 업데이트:** 앱이 새 파일을 받아 열어 줘요. Hearthlog를 응용 프로그램 폴더로 다시 끌어 놓으면 돼요.
- **제거:** 먼저 **작업 → AI CLI 연결**에서 **끊기**를 누른 다음, Windows 설정에서 앱을 지워요. 기록을 남길지는 그때 물어봐요. 맥에서는 응용 프로그램 폴더의 Hearthlog를 휴지통에 넣어요. 기록은 위의 폴더에 남아요.

바뀐 것은 [릴리스 페이지](https://github.com/maru-dev4905/hearthlog-releases/releases)에서 볼 수 있어요.

## 자주 묻는 것

<details>
<summary><b>CLI에서 시킨 일이 안 보여요</b></summary>

앱을 켜 둔 채로 CLI를 껐다 켰는지 확인해 주세요. Codex는 `/hooks`에서 한 번 허락해야 해요. **작업 → AI CLI 연결**에서 마지막 신호가 온 때를 볼 수 있어요.
</details>

<details>
<summary><b>Orca에서 켠 AI도 보이나요?</b></summary>

네. 연결 화면 맨 위의 **Orca** 줄에서 그 안의 Claude Code와 Codex를 한 번에 연결해요. 다만 Orca 창에서 시킨 일이 뜨는 것까지는 아직 직접 확인하지 못했어요.
</details>

<details>
<summary><b>잘 답했는데 하트가 깨졌어요</b></summary>

**다시 판정 → 내가 보기엔 성공**을 누르면 돌아와요. AI를 연결하지 않은 예시 판정에서는 자주 있는 일이에요.
</details>

<details>
<summary><b>마이크를 쓸 수 없대요</b></summary>

Windows 설정 → 개인 정보 → 마이크에서 데스크톱 앱을 켜 주세요. 맥에서는 시스템 설정 → 개인정보 보호 및 보안 → 마이크에서 Hearthlog를 켜 주세요. 말하기는 설정에서 모델(190MB)을 한 번 받아야 해요.
</details>

<details>
<summary><b>다른 PC로 기록을 옮기고 싶어요</b></summary>

앱을 끄고 `%APPDATA%\Hearthlog` 폴더를 새 PC로 옮겨요. API 키는 새 PC에서 다시 넣어야 해요.
</details>

<details>
<summary><b>Mac이나 Linux에서도 되나요?</b></summary>

Mac은 M1부터 나온 애플 칩에서 돼요. 인텔 맥과 Linux에서는 아직 안 돼요.
</details>

문제가 생기거나 바라는 것이 있으면 [이슈](https://github.com/maru-dev4905/hearthlog-releases/issues)에 남겨 주세요. API 키나 이력서 같은 개인 정보는 적지 마세요.

## 그림과 라이선스

- 이 저장소에는 소개와 설치 파일만 있고 소스 코드는 없어요.
- 몬스터 그림은 [모케모(Mokemo Factory)](https://mokemo-factory.booth.pm/)가 그린 것을 고쳐 썼어요. 앱에서 그림을 꺼내 따로 나눠 주거나 팔면 안 돼요.
- 나머지 자료의 출처와 라이선스는 앱의 **설정 → 쓴 자료의 라이선스**에 있어요.
