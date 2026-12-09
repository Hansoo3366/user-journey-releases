# User Journey

AI 방문자가 웹사이트에서 정보를 찾아 보고, 어디서 막히는지 지표로 보여 주는 macOS 데스크톱 앱입니다.
점검할 사이트의 메인 주소만 넣으면 AI 페르소나가 그 사이트를 탐색하고, 성공률·첫 클릭 적중률·막힌 지점을 기록합니다.

> An AI-persona findability tester for any website. You enter a site URL; AI personas explore it and report success rate, first-click accuracy, and where they got stuck.

이 저장소는 **설치 파일만** 제공합니다. 소스 코드는 공개하지 않습니다.
*This repository distributes the installer only; the source code is not public.*

## 내려받기 · Download

[**Releases**](../../releases/latest)에서 최신 `.dmg`를 받습니다.

- **Mac (Apple Silicon):** dmg를 열어 앱을 응용 프로그램 폴더로 옮긴 뒤, 터미널에서 한 번 실행합니다.
  ```
  xattr -cr "/Applications/User Journey.app"
  ```
- Windows 설치 파일은 아직 없습니다.

## 쓰기 전에 · Requirements

- 실행할 PC에 **Chrome 또는 Edge(120 이상)** 가 있어야 합니다.
- AI 공급자(Claude·Gemini·OpenAI) **API 키**가 필요합니다. 앱 설정에서 넣으며, 키는 이 PC의 보안 저장소(키체인)에만 보관됩니다.

## 쓰는 법 · How to use

1. 앱을 처음 켜면 점검할 사이트의 메인 주소를 넣습니다.
2. AI 공급자 API 키를 넣습니다.
3. 찾을 페이지나 정보를 시나리오로 정하고 테스트를 돌립니다.
4. 성공률, 첫 클릭 적중률, 막힌 지점, 경로 선택 이유를 결과 화면과 PDF 보고서에서 봅니다.
