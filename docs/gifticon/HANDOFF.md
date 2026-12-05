# 내 기프티콘 보관함 — 이어서 작업하기 (2026-12-05 기준)

> 다른 컴퓨터나 새 Claude 세션에서 이어서 작업할 때 이 파일부터 보세요.
> 새 세션의 Claude에게는 "docs/gifticon/HANDOFF.md 읽고 이어서 하자"라고 말하면 돼요.

## 어디에 있나
- GitHub 저장소: `thesueun-collab/sunframe`, 브랜치 **`claude/exciting-hawking-1xr1ap`** (아직 main에 합치지 않음)
- 앱 코드: `src/gifticon/` → 배포하면 `/gifticon/` 주소 (아직 배포 안 함)
- 디자인 자료: `docs/gifticon/design/` (배포되지 않는 폴더)
- 도구(테스트·이미지 만들기): `docs/gifticon/tools/`
- 색 조합 디자인 캔버스(Claude 아티팩트): https://claude.ai/artifact/LVA2Rq6wjV6DUZdXTfXwQX

## 앱 파일
| 파일 | 하는 일 |
|---|---|
| `index.html` | 화면 구조와 스타일 (보관함·캘린더·설정 탭, 등록/상세/연장 창) |
| `app.js` | 화면 동작, 사진 글자 읽기(OCR), 카테고리, 캘린더 파일(.ics), 연장, 백업 |
| `core.js` | 저장소(IndexedDB)와 알림 — 화면과 서비스워커가 같이 씀 |
| `sw.js` | 오프라인 실행, 갤러리 공유받기, 백그라운드 확인. **고칠 때마다 `CACHE` 버전 숫자 올리기** (지금 `gifticon-v3`) |
| `manifest.webmanifest`, `icon-*.png` | 설치용 정보와 아이콘 (아이콘은 아직 예전 코랄 선물상자) |

## 지금까지 된 것
- 사진 올리면 유효기간·브랜드·상품명·바코드 번호 자동 읽기 (Tesseract.js, 한글+영문)
- 보관함(D-day 순, 사용 가능/곧 만료/사용 완료/기간 지남, 검색), 상세, 월별 캘린더
- 카테고리 자동 분류: 카페 / 디저트·베이커리 / 외식·배달 / 편의점 / 쇼핑·상품권 / 영화·문화 / 기타
- 휴대폰 캘린더 파일(.ics, 알람 D-7·D-1·당일 기본) / 구글 캘린더 링크
- 앱 알림, 앱 아이콘 배지, 안드로이드 공유로 넣기
- 유효기간 연장(카카오톡 선물하기 등): 자동 인식, 연장 기록, 알림 문구
- 백업 파일 내보내기/불러오기 (데이터는 휴대폰 안에만 저장)

## 정해야 할 것 (사용자 결정 대기)
1. **색 조합**: 후보 G(딥 틸 `#1A4862` + 페일 라임 `#D7DFA3`) 또는 H(딥 퍼플 `#562F7E` + 허니 옐로 `#FBE197`) 중 고르기
   - Claude 추천: 믿음직함은 G, 선물 느낌은 H. 마감 표시(빨강·주황)와 겹치지 않는 게 핵심
   - 비교 이미지: `design/palettes-EFGH-pretendard.png`
2. **글꼴**: 프리텐다드(Pretendard, OFL 무료) 쓰기로 함 → 앱에 아직 안 넣음
3. **로고**: 열린 선물상자에서 날개 달린 것이 날아가는 그림. 1안 쿠폰 / 2안 하트(작게 봐도 잘 보여서 추천)
   - `design/logo-sheet.png`, 원본 `design/logo-heart.svg`, `design/logo-coupon.svg`, 만드는 코드 `tools/logo.js`

## 다음 할 일 후보
- 색·글꼴·로고 정해지면 앱 전체와 아이콘(192·512·180px)에 적용
- Vercel 배포 (`src/vercel.json`에 `/gifticon` 주소 설정 이미 있음) → 실제 휴대폰과 진짜 기프티콘 캡처로 인식률 확인
- 종이쿠폰·스탬프 쿠폰: 종류 탭 + 스탬프 개수(7/10)와 도장 +1 버튼 + 보관 위치 메모 (설계만 함)
- 가게 근처 알림 1단계: 앱 열 때 "내 주변에서 쓸 수 있는 기프티콘" (프랜차이즈는 카카오 지도 장소 검색, 키 필요 / 동네 가게는 위치 한 번 등록)
  - 앱을 닫아둔 상태의 근처 알림은 웹앱으로 불가 → 앱스토어용 정식 앱 단계에서
- 광고: 처음엔 없이 배포, 사용자 생기면 저장 완료 화면·목록 사이에 (바코드 상세 화면엔 절대 금지)

## 테스트하는 법 (컴퓨터에서)
```bash
cd docs/gifticon/tools && npm install && npx playwright install chromium
# 다른 창에서 앱 띄우기
cd src/gifticon && python3 -m http.server 8765
# 테스트 실행: 가짜 기프티콘 사진 만들기 → 자동 읽기 → 등록·카테고리·연장·캘린더 확인, 화면 캡처는 tools 폴더에 저장
cd docs/gifticon/tools && npm test
```
