# 제주픽 AI — 공식 1페이지 사이트

제주 로컬 매장(식당·카페·민박) 대상 **AI 홍보 무약정 월 구독** 서비스의 공식 1페이지 사이트입니다.
정적 HTML/CSS 한 장으로 되어 있어 GitHub Pages·Netlify·Vercel 어디에나 그대로 올릴 수 있습니다.

## 폴더 구조

```
jejupick-ai-site/
├── index.html          # 전체 페이지 (본문 + CSS 링크 + JSON-LD 구조화 데이터)
├── manifest.json       # 홈 화면 추가(PWA) 이름 "제주픽 AI"·아이콘 정의
├── assets/
│   ├── style.css       # 디자인 시스템 (색·타이포·반응형)
│   ├── logo.png        # 로고 512px (파비콘 원본)
│   ├── favicon.png     # 64px 파비콘
│   ├── icon-192.png    # 홈 화면 아이콘 192px (귤 로고 + "제주픽" 텍스트)
│   ├── icon-512.png    # 홈 화면 아이콘 512px (위와 동일 디자인)
│   ├── apple-touch-icon.png # iOS 홈 화면 아이콘 180px (위와 동일 디자인)
│   ├── og-image.jpg    # 카톡·SNS 링크 미리보기 1200×630
│   ├── reel.mp4        # 히어로 폰 안에서 재생되는 실제 릴스 (720×1280, 무음, 1.6MB)
│   ├── reel-poster.jpg # 위 영상의 포스터 (자동재생 차단 시 대체)
│   ├── reel-jongdal-drink.mp4        # '실제 발행 사례' 카드 릴스 — 종달돌담피자 수제 쉐이크 & 에이드 (720×1280, 무음, 15초)
│   ├── reel-jongdal-drink-poster.jpg # 위 영상의 포스터 (첫 프레임)
│   ├── case-*.jpg      # 실제 제작 사례 썸네일 3장 (4:5)
│   ├── proof-*.jpg     # 보정 전/후 비교 컷 2장
│   └── mascot-roa-*.jpg # 공식 마스코트 제피로아(로아) 4컷 — 윙크(wink)·귤(tangerine)·성산(seongsan)·점프(jump)
├── robots.txt
└── sitemap.xml
```

전체 용량 약 **2.9MB** (영상 1.6MB 포함). 외부 의존성은 Pretendard 폰트 CDN 하나뿐입니다.

## 로컬에서 보기

```bash
cd jejupick-ai-site
python3 -m http.server 8080
# 브라우저에서 http://localhost:8080
```

`index.html`을 더블클릭해도 열리지만, 영상·폰트 확인은 위 방법이 확실합니다.

## GitHub Pages 배포

1. GitHub에서 **`jejupick-ai`** 이름으로 저장소를 만든다 (공개/비공개 모두 Pages 가능 — 무료 플랜은 공개 권장).
2. 이 폴더의 파일을 저장소 루트에 그대로 올린다 (`index.html`이 루트에 오도록).
3. 저장소 **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `/ (root)` → Save**.
4. 1~2분 뒤 `https://<계정>.github.io/jejupick-ai/` 로 열린다.

### 배포 후 반드시 확인할 것

- 저장소 이름이 `jejupick-ai`가 아니면 `index.html`의 **canonical·og:url·og:image·JSON-LD 안의 URL 4곳**과 `robots.txt`·`sitemap.xml`의 주소를 실제 주소로 바꿔야 합니다. (현재 `https://jejupick.ai.kr/` 기준)
- 구글 **서치콘솔**·네이버 **서치어드바이저**에 사이트 등록 → sitemap 제출.
- **구글 비즈니스 프로필 → 웹사이트** 칸에 이 주소 입력, **네이버 플레이스 → 홈페이지** 칸에도 입력.
- 카톡·문자로 링크를 보냈을 때 미리보기 카드(제목·설명·이미지)가 제대로 나오는지 확인. 안 나오면 [카카오 디벨로퍼스 캐시 삭제 도구]로 초기화.

## 자주 고치는 곳 (index.html)

| 내용 | 위치 |
|---|---|
| 요금·구성 | `id="pricing"` 안의 `.plan` 두 개 |
| 무료 체험·프로모션 문구 | `.promo` 블록 |
| 사례 3곳 | `id="work"` 안의 `.work-card` (이미지·상호·릴스 링크) |
| 자주 묻는 질문 | `id="faq"` 안의 `<details>` + head의 `FAQPage` JSON-LD (둘을 같이 고쳐야 검색에 반영) |
| 연락처 | 카카오톡 1:1 오픈채팅 `https://open.kakao.com/o/sLMm1z1i` (index.html 안 `open.kakao.com` 링크 전부 교체) |
| 검색·SNS 미리보기 | head의 `og:*` / `twitter:*` |
| 공식 마스코트 제피로아(로아) | `id="mascot"` 소개 섹션 · 히어로 `.hero-mascot` · QR 헤드 `.qr-mascot` · 접수 `.apply-mascot` |

## 들어간 실제 정보 (허위 수치 없음)

- 상호 **제주픽 AI (JejuPick AI)** · 문의 **카카오톡 1:1 상담방** `https://open.kakao.com/o/sLMm1z1i` (전화번호는 사이트에 노출하지 않음) · 소재지 제주특별자치도 서귀포시 성산읍
- 무약정 요금 **스타터 49,000원 / 스탠다드 99,000원** (VAT 별도, 약정 0개월·위약금 0원)
- 선착순 10곳 **1회 무료 체험** + 구독 전환 시 **4개 국어(한·영·중·일) QR 메뉴판 무료**
- 사례: 종달돌담피자(흑돗 치즈 피자·수제 쉐이크 & 에이드 음료 릴스) / 아구듬뿍&알곤마니 — 모두 실제 게시된 인스타 릴스로 연결
- 보정 전/후 이미지: 종달돌담피자 실제 작업 컷 (원본 무크롭, 색보정만)
- 히어로 영상: 종달돌담피자 흑돗 치즈 피자 실제 제작 릴스 (14초, 1080×1920 원본을 720×1280으로 압축)
- 방문자 수·고객 수·조회수 같은 숫자는 넣지 않았습니다.
