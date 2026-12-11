# FND · 조이스틱 제어 앱 (Android, USB OTG)

휴대폰을 **USB OTG 케이블로 아두이노에 연결**해, 앱의 숫자 버튼으로 **FND(7세그먼트)에 숫자를 띄우고**, 보드의 조이스틱 값을 받아 보는 안드로이드 앱입니다.
펌웨어는 [bluetooth-Fnd-joystick-Uno](https://github.com/ewan1998/bluetooth-Fnd-joystick-Uno) 저장소에 있습니다.

## 주요 기능

- **연결 스위치**: USB 시리얼 연결/해제, 연결 상태를 보드 LCD에도 표시
- **숫자 버튼 0~9**: 누른 숫자를 FND에 표시
- **조이스틱 값 수신**: X·Y 값과 버튼(ON/OFF) 상태를 앱에 표시
- 글자 색 바꾸기, 초기화(Reset)

## 동작 방식

앱과 보드는 USB 시리얼 위에서 **Firmata 프로토콜**로 통신합니다.

| 명령 | 코드 |
|---|---|
| FND 숫자 1 ~ 9 | `0x10`, `0x20`, … `0x90` |
| FND 숫자 0 | `0x99` |

## 개발 환경

- 언어: Java
- Android: minSdk 29 (Android 10 이상)
- 라이브러리: [usb-serial-for-android](https://github.com/mik3y/usb-serial-for-android) 3.4.6, Firmata 통신 클래스 직접 포함(`util/`)
- `SerialManager.java`: USB 장치 탐색·권한 요청·포트 열기를 묶은 클래스

## 실행 방법

1. Android Studio로 프로젝트를 엽니다.
2. 휴대폰과 아두이노를 USB OTG 케이블로 연결합니다.
3. 앱에서 연결 스위치를 켜고, USB 권한 요청을 허용합니다.
