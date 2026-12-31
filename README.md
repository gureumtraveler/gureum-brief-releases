# Gureum Brief (구름 브리프)

IT 용어사전을 내장한 Windows용 회의록 앱입니다. 녹음이나 음성 파일을 내 PC에서 전사하고, IT 용어를 바로잡고, 연결한 AI로 요약, 결정 사항, 할 일을 정리합니다.

## 설치

1. [Releases](../../releases)에서 `GureumBrief.exe`를 받습니다.
2. 실행하면 검은 창이 열리고, 처음 한 번 음성 인식 모델과 변환기를 약 1.2GB 내려받습니다. 받은 파일은 정해 둔 SHA-256과 다르면 쓰지 않습니다. 0.2.0에서 올리면 변환기만 새로 받습니다(약 120MB).
3. 끝나면 브라우저에 앱이 열립니다. 검은 창을 닫으면 앱이 꺼집니다.

Windows 10 또는 11 64비트(x64)가 필요합니다. 저장 위치는 `%LOCALAPPDATA%\gureum-brief`입니다.

코드 서명이 없어 Windows가 "알 수 없는 게시자" 경고를 띄울 수 있습니다. 실행 전에 PowerShell에서 `Get-FileHash GureumBrief.exe`의 값이 릴리스의 `SHA256SUMS.txt`와 같은지 확인하세요.

## AI 연결

전사와 용어 교정은 AI 연결 없이 됩니다. 회의 정리와 질문을 쓰려면 앱의 AI 연결에서 ChatGPT, GitHub Copilot, Claude, Gemini 중 하나를 연결하세요. ChatGPT와 GitHub Copilot은 브라우저 로그인을 지원합니다.

## 데이터

음성과 회의록은 내 PC에만 저장합니다. 회의 정리와 질문을 누르면 회의 텍스트가 연결한 AI로 전송됩니다.

## 사용 조건

개인의 비상업적 사용은 무료입니다. 기업용 사용, 상업적 이용, 판매, 배포, 수정, 역분석은 저작권자의 사전 서면 허락이 필요합니다. 전문은 [LICENSE.txt](LICENSE.txt), 오픈소스 고지는 [THIRD-PARTY.txt](THIRD-PARTY.txt)에 있습니다. 소스 코드는 공개하지 않습니다.

---

## 만든이

**구름여행자 (김석우 · Gureum Traveler)**

클라우드 환경에서 바로 쓰는 도구와 웹 유틸리티를 만듭니다.

© 2027 구름여행자
