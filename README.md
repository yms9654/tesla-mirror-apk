# Tesla Mirror — APK

Android 앱 배포 저장소. 폰 화면을 테슬라 차량 내장 브라우저에 WebRTC로 미러링합니다.

## 설치

[**Releases**](https://github.com/yms9654/tesla-mirror-apk/releases) 페이지에서 최신 `app-debug.apk`를 다운로드 → 폰에서 열어 설치. "알 수 없는 출처" 허용 필요.

## 사용법

1. 폰에서 개인용 핫스팟 ON.
2. 테슬라를 해당 SSID에 연결. Wi-Fi 연결 팝업에서 **"Remain connected in Drive"** 체크.
3. 앱 실행 → **Start** → "승객 전용 확인" 다이얼로그 확인 → 시스템 화면 캡처 권한 허용.
4. 앱에 표시된 URL (예: `http://192.168.49.1:8080`) 또는 QR 코드를 테슬라 브라우저에서 접속.
5. 주차 중: 기본 `<video>` 모드로 재생.
6. 주행 중 영상이 검게 나오면 뷰어 HUD의 **canvas** 버튼 클릭 (Tesla의 `<video>` 블랭킹 우회).

## 요구 사항

- Android 8.0 (API 26) 이상
- Tesla MCU2 또는 MCU3 (Model 3/Y 전체, Model S/X 2018-03 이후)

## 법적 안내

**승객 시청 전용**입니다. 운전자 시야에 비디오 스크린을 두는 것은 대한민국 도로교통법 제49조 제1항 제11호 및 다수 국가·주의 법률에 저촉됩니다. 운전자는 절대 시청하지 마세요.

## 소스

Private. 필요한 경우 @yms9654 에게 문의.
