# UP×AI 설치 파일 배포

통화·문자·메일을 한 업무 목록으로 모으는 업무 비서 **UP×AI**의 설치 파일만 올리는 곳입니다.
소스 코드·키·고객 자료는 여기에 없습니다.

## 내려받기

[Releases](https://github.com/upxai-kr/upxai-releases/releases/latest)의 최신 버전에서 받습니다.

| 파일 | 내용 |
| --- | --- |
| `UPxAI-Setup-버전.exe` | 윈도우 PC 서버 설치 파일(내 PC 설치형) |
| `UPxAI-버전.apk` | 갤럭시(안드로이드) 폰 앱 |
| `manifest.json` | 버전표(지문·바뀐 내용). 설치된 프로그램이 서명을 확인한 뒤 '새 버전 있음'을 알립니다 |

설치 방법은 안내 사이트 [www.upxai.co.kr](https://www.upxai.co.kr/install.html)의 설치 안내를 보세요.

## 받은 파일이 진짜인지

릴리스의 `manifest.json`에 파일마다 SHA-256 지문이 있습니다. 윈도우에서는 PowerShell로 확인합니다.

```powershell
Get-FileHash .\UPxAI-Setup-0.1.0.exe -Algorithm SHA256
```

설치된 프로그램은 서명이 맞는 버전표만 믿고 업데이트합니다.

## 이 저장소에 올리는 것

릴리스는 비공개 개발 저장소의 출시 작업이 판매자 승인을 받은 뒤 자동으로 만듭니다. 손으로 파일을 올리지 않습니다.

판매자: 업프리(개인) · 문의는 앱의 '의견 보내기'로 받습니다.

## 개인정보 처리방침

[PRIVACY.md](PRIVACY.md)
