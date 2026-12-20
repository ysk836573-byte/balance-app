# 잔고 관리 웹앱

- 순수 HTML/JS 한 파일(index.html) + manifest + 서비스워커(sw.js). GitHub Pages(main, root)로 배포.
- 데이터는 사용자 휴대폰 localStorage(`balance-app-v1`)에만 저장. 구조를 바꿀 때는 기존 데이터가 깨지지 않게.

## 버전 규칙 (사용자 요청)
- 앱 화면 맨 아래에 버전(`APP_VERSION`, index.html)이 표시됨.
- 수정 사항은 바로 main에 올려서 반영(대기하지 않음). 이때 버전은 그대로 둠.
- 사용자가 "올려"라고 할 때만 마지막 자리를 1 올림: v1.0.0 → v1.0.1 → v1.0.2 …
- 버전을 올릴 때 sw.js의 `VERSION`도 같은 값으로 맞춤.
