# 티노의 MGEX 라이트

Shenshou MGEX LED 킷을 웹 블루투스로 조종하는 개인용 컨트롤러예요. `index.html`과 `fonts`·`icons` 폴더, `manifest.webmanifest`만으로 동작하고, 외부 서버에 요청을 보내지 않아요.

- 안드로이드·PC: 크롬이나 엣지에서 열어요.
- 아이폰: Bluefy 앱에서 열어요.
- 블루투스는 https 주소(예: GitHub Pages)에서만 작동해요.
- 한 번 연결한 킷을 기억해서 다음엔 버튼 한 번으로 다시 붙고, 연결이 끊기면 알아서 다시 연결을 시도해요.
- 폰 홈 화면에 추가하면 네온 아이콘으로 앱처럼 열려요. 아이콘 원본은 `icons/icon.svg`예요.
- 음악 탭의 라이트 쇼는 폰 마이크로 박자를 잡아 LED 색을 바꿔요. 소리는 폰 안에서만 분석하고 녹음하거나 보내지 않아요.

BLE 프로토콜과 기본 구조는 [madeindra/shenshou-mgex-led](https://github.com/madeindra/shenshou-mgex-led)(MIT)를 바탕으로 했어요. 라이선스 전문은 `index.html` 맨 위에 있어요.

글꼴은 [Pretendard](https://github.com/orioncactus/pretendard)(SIL Open Font License 1.1)를 저장소 안에 함께 넣었어요. 라이선스는 `fonts/pretendard/LICENSE.txt`에 있어요.
