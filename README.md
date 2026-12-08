# 말로 — 내 컴퓨터에서만 도는 한국어 음성 입력 (Windows · 맥)

말한 내용을 **지금 커서가 있는 입력칸에 바로** 넣습니다.
받아쓰기와 문장 정리를 **전부 내 컴퓨터에서** 처리합니다. 계정도, API 키도, 인터넷도 필요 없습니다.

[![다운로드](https://img.shields.io/badge/다운로드-Windows%20x64%20·%20맥-087F82?style=for-the-badge)](https://github.com/daniel-kim-9way/malro/releases/latest)

---

## 무엇을 하나

- **단축키를 누른 채 말하고 손을 떼면** 정리된 문장이 입력칸에 들어갑니다. 짧게 눌러 켜고 다시 눌러 끌 수도 있습니다.
- 입력칸이 없어도 됩니다. 결과는 **항상 클립보드에도** 남습니다.
- **0.9.0부터 Cohere 2 · Cohere 2 Nano 받아쓰기 모델을 고를 수 있습니다.** Nano는 7.7초 문장을 RX 6600 XT에서 0.16초에, 2016년 인텔 맥 CPU로는 5.6초 문장을 1.05초에 받아썼습니다.
- **그래픽카드로 받아쓸 수 있습니다(Windows).** Vulkan을 지원하는 AMD·인텔·NVIDIA 외장 카드면 됩니다. RX 6600 XT에서는 CPU보다 6배쯤 빨랐습니다.
  CPU에 붙은 내장 그래픽은 CPU보다 느릴 수 있어서, 처리 장치를 ‘자동’으로 두면 빠른 쪽을 골라 씁니다.
- 한 번에 **최대 10분**까지 말할 수 있습니다. 쉬는 구간마다 미리 인식해서 말을 마친 뒤 기다리는 시간을 줄입니다.
- **정리 방식**을 고릅니다 — 그대로 받아쓰기 / 문단만 정리 / 말을 자연스럽게 정리.
- **쓰는 곳**에 맞춰 모양이 달라집니다 — AI에게 요청(소제목·번호) / 메모(목록) / 메일(문단).
- **앱별로** 정리 방식·쓰는 곳·받아쓰기 모델·문장 정리 모델을 따로 지정할 수 있습니다.
- 자주 쓰는 **이름·용어**를 등록하면 그 표기로 받아씁니다.
- 말한 원문과 정리 결과를 **내 컴퓨터에 함께 보관**합니다. 검색·비교·즐겨찾기·내보내기가 됩니다.
- 이미 쓴 글을 **선택하고 말로 고칠** 수 있습니다.

## 내 컴퓨터에서 처리한다는 뜻

- 음성 인식은 **Whisper** 또는 **Cohere Transcribe 2.0**, 문장 정리는 **Ollama**의 로컬 모델이 합니다. 모두 내 컴퓨터에서 돕니다.
- 말한 내용도, 정리된 글도 **외부로 나가지 않습니다.**
- 그래서 **사용량 제한도, 구독료도 없습니다.**
- 대신 모델을 한 번 내려받아야 하고(첫 실행 화면이 안내합니다), 컴퓨터 성능과 저장 공간을 씁니다.
- 음성 파일은 **저장하지 않습니다.** 원문·결과는 Windows는 `%LOCALAPPDATA%\Malro\history.sqlite3`, 맥은 `~/Library/Application Support/Malro/history.sqlite3`에 남고, 설정에서 끄거나 지울 수 있습니다.

## 설치 — Windows

1. [Releases](https://github.com/daniel-kim-9way/malro/releases/latest)에서 `Malro-Setup-0.9.0-windows-x64.exe`를 받습니다.
2. 실행하고 안내를 따릅니다. 관리자 권한은 필요 없습니다(내 계정 폴더에 설치됩니다).
3. 첫 실행 화면에서 **PC 사양을 확인하고 맞는 모델을 추천**해 줍니다. 그대로 받으면 됩니다.

> ⚠️ 서명되지 않은 설치 파일이라 Windows SmartScreen이 한 번 경고할 수 있습니다.
> `추가 정보` → `실행`으로 진행하세요. 파일이 맞는지는 아래 체크섬으로 확인할 수 있습니다.

**필요 사양** — Windows 10 (빌드 19045 이상) 또는 Windows 11, 64비트.

**파일 확인** — 각 릴리스의 `SHA256SUMS.txt`와 비교하세요. PowerShell:
```powershell
Get-FileHash .\Malro-Setup-0.9.0-windows-x64.exe -Algorithm SHA256
```

## 설치 — 맥

1. [Releases](https://github.com/daniel-kim-9way/malro/releases/latest)에서 `Malro-0.9.0-mac-intel.dmg`를 받아 열고, 말로를 `Applications` 폴더로 끌어다 놓습니다.
2. Apple 서명이 없어서 처음 한 번은 이렇게 엽니다.
   macOS 14 이하는 말로를 `Control` 키를 누른 채 클릭 → `열기`.
   macOS 15 이상은 한 번 열어 보고 막히면 `시스템 설정` → `개인정보 보호 및 보안` 맨 아래 `그래도 열기`.
3. **손쉬운 사용**(커서 자리에 넣기)과 **마이크** 권한을 켭니다. 켠 다음 말로를 한 번 껐다 켭니다.
4. 첫 실행 화면에서 맥 사양에 맞는 모델을 추천해 줍니다. 그대로 받으면 됩니다.

**필요 사양** — macOS 11 이상. 인텔 맥용이고 CPU로 받아씁니다(2016년 맥북 프로에서 7.2초 문장을 small 모델로 2.7초).
애플 실리콘 맥에서도 Rosetta로 돌아가지만 그래픽카드 받아쓰기는 쓰지 않습니다.
자세한 안내는 릴리스의 `malro-first-steps-mac.html`에 있습니다.

**파일 확인** — 터미널:
```bash
shasum -a 256 Malro-0.9.0-mac-intel.dmg
```

## 기본 단축키

| 하는 일 | Windows | 맥 |
|---|---|---|
| 누른 채 말하기 · 짧게 눌러 시작 / 완료 | `Ctrl + Alt + Space` | `Shift + Command + Space` |
| 녹음·처리 취소 | `Ctrl + Alt + Backspace` | `Control + Option + Delete` |
| 선택한 글 음성 수정 | `Ctrl + Alt + E` | `Control + Option + E` |
| 최근 결과 다시 붙여넣기 | `Ctrl + Alt + V` | `Control + Option + V` |
| 기록 창 열기 | `Ctrl + Alt + H` | `Control + Option + H` |

전부 설정에서 바꿀 수 있습니다. 다른 프로그램과 겹치면 바꾸라고 알려 줍니다.

## 만든 사람

**[미래인재연구소](https://futuretalent.co.kr)** 김봉준.
개발자가 아닌 제가 AI와 함께 만들어서 그날부터 쓰고 있는 도구입니다.

만드는 방법을 가르칩니다 → **[VUILD](https://futuretalent.co.kr/vuild)**

## 라이선스와 고지

이 저장소는 **배포본을 받는 곳**입니다. 소스 코드는 포함하지 않습니다.
설치 파일과 맥 앱에는 사용한 오픈소스의 라이선스 전문과 고지가 `licenses/` 폴더와 `THIRD-PARTY-NOTICES.txt`로 함께 들어갑니다.
Whisper · Cohere 모델과 Ollama 모델은 설치 파일에 포함되지 않고, 첫 실행 때 각 배포처에서 내려받습니다.
