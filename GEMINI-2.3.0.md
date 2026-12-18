# AI usage 2.3.0 · Gemini

메뉴 팝업과 통합 위젯에 Gemini 앱의 5시간 및 주간 사용률을 표시합니다. 위젯 설정에서 표시 여부와 순서를 정할 수 있습니다. 작업 중심 배치에서는 순서가 고정됩니다. 분리 배치는 기존 Claude·Codex 전용 창을 유지합니다. 계정의 한도 화면에 표시되는 값만 사용합니다. Gemini API·CLI 사용량과 결제액은 집계하지 않습니다.

## Gemini 앱 연결

1. AI usage의 설정 → 계정에서 **Gemini 앱에서 읽기**를 켜세요. Mac에서는 시스템 설정 → 개인정보 보호 및 보안 → **기기 제어 및 데이터 접근**에서 **AI usage**를 허용합니다. macOS 버전에 따라 **손쉬운 사용**으로 표시됩니다. 이 권한은 시스템 전체에 적용됩니다. AI usage의 이 기능은 Gemini의 사용량 한도 창에만 접근합니다.
2. Gemini의 **설정 → 사용량 한도**를 열어 두세요. 한국어와 영어를 지원합니다. 약 5초마다 열린 한도 창에 표시된 값이 바뀌었는지 확인합니다. 화면의 수치가 갱신되지 않으면 Gemini에서 새로고침을 누르세요. 창을 닫으면 앱에서 읽기가 멈춥니다.
3. Mac에서는 Gemini 탭, Windows에서는 트레이 팝업에서 동기화 상태를 확인하세요. 같은 값이 계속 표시되면 마지막으로 값이 바뀐 시각이 유지됩니다. 15분이 지나면 이전 기록으로 표시됩니다. 초기화 시각이 지난 수치는 제외합니다. 초기화 시간이 없으면 읽은 뒤 5시간 또는 7일이 지나면 해당 수치를 숨깁니다.

Windows는 Gemini 프로세스가 사용량 한도를 별도 창으로 제공하는 경우에만 직접 읽습니다. 창 제목, 언어 또는 접근성 지원에 따라 읽지 못할 수 있습니다. 그때는 아래 방법을 사용하세요.

## 다른 연결 방법

- **Chrome·Edge로 동기화**를 펼치고 브라우저 연결을 누릅니다. Chrome의 chrome://extensions 또는 Edge의 edge://extensions에서 개발자 모드를 켜고 압축해제된 확장 프로그램 로드로 열린 GeminiBridge 폴더를 선택합니다. 확장 아이콘을 누른 뒤 로그인된 사용량 한도 전용 탭을 배경에 두세요. 전용 탭은 약 5분마다 다시 로드됩니다. 브라우저의 탭 절전 기능이 갱신을 지연시킬 수 있습니다. 다른 폴더로 앱을 옮겼다면 연결을 다시 누릅니다.
- **직접 입력**에서 한도 화면에 표시된 사용률을 0~100 사이로 입력하세요. 비워 둔 항목은 정보 없음으로 표시됩니다. 직접 입력한 수치에는 초기화 시각과 알림이 없습니다.
- 여러 경로를 동시에 사용하면 마지막으로 수신한 한 계정의 수치로 바뀝니다. 서로 다른 계정은 합산하지 않습니다. 연결 해제 시 로컬 수치와 브라우저 연결 등록을 지웁니다. 필요 없어진 확장 프로그램은 브라우저에서 삭제하고 Mac 권한도 시스템 설정에서 해제할 수 있습니다.

[Google의 Gemini 앱 한도 안내](https://support.google.com/gemini/answer/16275805?hl=ko-KR) · [웹 한도 페이지](https://gemini.google.com/usage)

## Privacy and setup

In AI usage → Settings → Account, turn on **Read from the Gemini app**. On macOS, allow AI usage in System Settings → Privacy & Security. Look for “기기 제어 및 데이터 접근” on Korean macOS 27 or Accessibility on earlier versions. Keep Gemini → Settings → Usage limits open. AI usage reads changes in that named window only. The source screen must refresh before new values are available. Native Windows support depends on Gemini exposing a separate Usage limits window. English and Korean are supported.

Alternatively, connect Chrome or Edge in Account settings. Use Developer mode → Load unpacked to load the GeminiBridge folder, click the extension icon and keep the dedicated limits tab in the background. You can also enter used percentages manually. The latest sample replaces the previous one. Disconnect to remove the sample and native messaging registration. Remove the extension in your browser and revoke Accessibility in macOS if no longer needed.

Only percentages, reset timestamps where available, source type and sample time are saved locally. No chats, cookies, sign-in tokens or API keys are imported. Gemini quota does not contribute to the token cost estimate.
