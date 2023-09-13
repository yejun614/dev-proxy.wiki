## dev-proxy 소개
> dev-proxy는 웹 개발자들이 개발과정에서 손쉽게 웹 페이지를 테스트하고
> CORS오류 없이 API연결 테스트를 진행할 수 있도록 도와주는 프록시 서버
> 소프트웨어 입니다.

## 특징과 기능들
- 로컬 혹은 외부 서버 프록시 기능
- 로컬 정적파일(HTML, CSS, JS, Image, Video) 배포 서버
- Websocket 프록시 기능
- Websocket을 기반으로 하는 실시간 통신 프로토콜 프록시 지원(socket.io, SignalR)
- 관리용 Web UI 제공

## dev-proxy 다운로드
- [v2 release](https://github.com/yejun614/dev-proxy/releases/tag/v2.0.0)
- 자신의 환경(운영체제)에 맞는 프로그램을 다운로드 합니다.
- Windows 환경의 경우 프로그램의 파일 확장명으로 `.exe.`를 추가해 주세요.
- Unix/Linux 환경의 실행 권한을 추가해 주세요. (`chmod +x ./dev-proxy`)
- 프로그램을 실행합니다.

## 관리용 페이지 접속
<img width="500" alt="스크린샷 2023-09-14 오전 12 52 34" src="https://github.com/yejun614/dev-proxy/assets/31740224/ba78ee74-fc52-428f-a7e8-0f8f77bed9a2">

- 프로그램 로그에 적혀 있는 서버 주소와 포트를 확인합니다.
- `http://(서버주소)/dev-proxy/admin`을 웹 브라우저 주소창에 입력합니다.

<img width="833" alt="admin-page" src="https://github.com/yejun614/dev-proxy/assets/31740224/50e1d556-b8cc-4b33-90c7-9a325f6664a5">

## 외부 인터넷에서 dev-proxy로 접속
- 서버의 IP주소를 `0.0.0.0:80`으로 변경합니다.
- 서버의 방화벽 설정에서 80포트를 개방합니다. (환경에 따라서 공유기의 포트포워딩 설정이 추가로 필요할 수 있습니다)
- !!주의사항!! dev-proxy는 개발용으로만 사용하시고 절대 웹 페이지를 대중에 배포하는 용도로는 사용하지 마시기 바랍니다. (심각한 보안문제 발생)

## 추가: 버그 발견시!
- [Github Issues](https://github.com/yejun614/dev-proxy/issues) 페이지에 새로운 이슈를 추가해 주세요.
- 로그 내용과 스크린샷 그리고 운영체제나 실행 환경을 같이 적어주시면 문제 해결에 도움이 됩니다.
