런처 **1.4.2-sd.48-fork.1 (빌드 33)**

[sunim87/decky-poe-launcher](https://github.com/sunim87/decky-poe-launcher) v0.1.14에 카카오 POE1 실행 수정을 더한 비공식 포크 빌드입니다. 원본에 수정이 반영되면 원본 릴리스를 사용하세요.

### 바뀐 점

- 카카오 로그인 뒤 POE1이 실행되지 않던 문제를 고쳤습니다. 카카오 웹페이지는 POE1의 게임 코드로 `poe`를 보내는데, 런처가 `poe1`만 받아 실행 신호를 기록 없이 버리고 있었습니다.
- 카카오 POE1 시작 버튼이 화면 배치 때문에 숨겨져 있어도 누를 수 있게 했습니다.
- 다른 게임이나 알 수 없는 실행 신호를 무시할 때 기록을 남깁니다.
- 런처 자동 업데이트를 이 포크의 릴리스에서 받습니다. 원본의 새 버전은 자동으로 설치되지 않습니다.

이 빌드에서는 런처 안의 자동 제보 전송이 동작하지 않습니다. Electron 실행 파일과 FSR 구성 파일은 원본 v0.1.14 배포본과 같습니다.

### 확인 범위

- 같은 수정을 넣은 시험본으로 카카오 POE1 게임 접속을 확인했습니다. 이 릴리스 파일 자체와 POE2 실행은 실기기에서 확인하지 않았습니다.

### 설치 방법

1. 게임과 Steam의 **POE2 Launcher**를 모두 종료합니다.
2. [Decky-POE-Launcher-v0.1.14-fork.1.zip](https://github.com/jhjang/decky-poe-launcher/releases/download/v0.1.14-fork.1/Decky-POE-Launcher-v0.1.14-fork.1.zip)을 받아 Decky Loader의 ZIP 설치 기능으로 기존 플러그인에 덮어 설치합니다.
3. Decky의 **Decky POE Launcher → 런처 설치/복구**를 한 번 누릅니다. 기존 게임 파일과 Proton 환경은 유지됩니다.

원본 v0.1.14를 쓰고 있었다면 처음 한 번은 위 순서로 직접 설치해야 합니다. `POE-Launcher-runtime-v0.1.14-fork.1.zip`과 `launcher-update.json`은 자동 업데이트용입니다.
