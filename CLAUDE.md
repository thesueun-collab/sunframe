# SUNFRAME (frame your memory) — Claude 작업 안내

명소에서 QR을 찍으면 열리는 웹 포토부스. 4컷 촬영 → 필터·스티커 → 세로 스트립 사진 저장.
사용자(이수은)는 개발자가 아니고 주로 **핸드폰 Claude 앱**에서 한국어로 요청한다.

## 대화 방식
- 한국어로, 쉬운 말로. 코드 용어 대신 "사진 아래 칸", "스티커 목록"처럼 화면 기준으로 설명.
- 화면이 바뀌는 수정은 **미리보기 이미지를 먼저 보여주고**, 사용자가 "반영해줘/좋아"라고 하면 배포.
  스티커 추가처럼 요청이 분명한 작업은 바로 배포해도 됨.
- 배포 후에는 실제 사이트에 반영됐는지 확인하고 알려줄 것.

## 배포
- `main` 에 push 하면 Vercel 이 자동 배포 (프로젝트 `naeilbakkum-hello`, 팀 `sueun1`, 루트 폴더 `src/`).
- 주소: https://sunframestudio.vercel.app/?spot=명소코드
- 커밋 작성자: `git -c user.name="이수은" -c user.email="thesueun@gmail.com" commit ...`
- `src/.vercelignore` 가 CLAUDE.md·docs 등을 업로드에서 뺀다. 이 파일은 저장소 루트에 있어 배포되지 않음.

## 구조 (src/)
- `index.html` + `js/app.js` — 메인 촬영 앱. `js/supabase.js` — 명소 조회·기록(REST 직접 호출)
- `poster.html`(/poster), `demo.html`(/demo), `slides.html`(/slides), `stats.html`(/stats 현황판)
- `ad.json` — 완성 화면 광고(인스타 @sunframestudio)
- `assets/spots/` 명소 로고, `assets/stickers/` 스티커, `assets/fonts/` 글꼴 서브셋

## 명소(spot)
- 명소 이름·지역은 **Supabase** 프로젝트 `frame-your-memory`(id `tvafnelngianhthfwcru`)의 `spots` 표(code, name, region).
  이름만 바꿀 때는 표 한 줄만 고치면 되고 배포가 필요 없음. 새 명소는 표에 줄을 추가해야 이름이 나옴.
  '한글 English' 처럼 쓰면 하단에 두 줄로 나옴.
- 현재 명소: `ingu` 인구해변, `surfpik` 동산해변(SURF:PIK), `cafepokpo` 카페폭포, `gncoffee` 강릉커피축제,
  `itaewon` 홍대 Hongdae(할로윈 에디션, 코드는 itaewon 유지), `test`
- 명소별 설정은 `js/app.js` 상수에 모여 있음:
  - `SPOTS` 오프라인 대비 이름, `SPOT_STRIP` 프레임 색, `SPOT_NAME_FONT` 하단 글꼴
  - `SPOT_LOGOS` 하단 왼쪽 명소 로고, `SPOT_LOGO_WITH_NAME` 로고+이름 배치, `SPOT_DATE_DOWN` 날짜 위치,
    `SPOT_FOOT_LOGO_W` 가운데 우리 로고 폭
  - `SPOT_STICKERS` 명소 전용 스티커 폴더

## 스티커
- 폴더마다 `index.json` (배열 순서 = 화면 순서): `{id, file, w, h, ko, en}`. 기본 폴더 그림을 쓰려면 file 에 `../파일.png`.
- 그림은 투명 PNG, 긴 변 약 300~420px. 사용자 이미지는 배경을 지우고 모양대로 오려서 넣음.
- 스티커 목록이나 그림을 바꾸면 `js/app.js` 의 `STICKER_V` 를 1 올릴 것 (핸드폰 캐시 때문).
- 사용자가 새 스티커를 주면 보통 **맨 위에** 추가 (surfpik 말풍선, cafepokpo SDM 새 캐릭터 선례).

## 미리보기 만드는 법
- `cd src && python3 -m http.server 8765` 후 Playwright 로 `index.html?spot=코드&fakecam=1` 을 열고,
  `drawStripFooter(ctx, 1)` 를 캔버스에 그려 하단 칸만 PNG 로 저장해 보여주면 빠름.
- `?fakecam=1` 은 테스트 모드(기록 안 남음).

## 기록
- 날짜별 작업 내역은 `SUNFRAME_진행현황.md`. 큰 작업을 마치면 한 줄씩 추가.
