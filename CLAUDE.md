# MGSW — MariGoldSoftWare 회사 홈페이지

순수 HTML/CSS 정적 사이트. 빌드 도구 없음. GitHub Pages(main 브랜치 루트)로 자동 배포된다.

- 배포 URL: https://juooy.github.io/MGSW/
- 설계 문서: `docs/superpowers/specs/2026-07-11-homepage-setup-design.md`

## 구조

```
index.html            # 홈 — 회사 소개
products/index.html   # 제품 목록
support/index.html    # 앱 지원 허브 (앱별 문서는 support/<app-slug>/privacy.html, terms.html)
blog/index.html       # 블로그 글 목록 (글은 blog/YYYY-MM-DD-slug.html)
contact.html          # 문의 (Formspree 연동 전까지 mailto)
assets/css/style.css  # 공통 스타일 — 유일한 CSS 파일
assets/img/           # 이미지
404.html
```

## 규약

- **내부 링크는 반드시 상대경로.** 프로젝트 페이지 base path(`/MGSW/`) 때문에 절대경로는 깨진다. 유일한 예외는 `404.html` — 임의 깊이 경로에서 서빙되므로 절대경로(`/MGSW/`) 사용. 커스텀 도메인 전환 시 `404.html`의 경로만 수정하면 된다.
- **공통 헤더/푸터는 마크업 복제.** 템플릿 엔진이 없으므로 네비게이션·푸터를 수정할 때는 모든 페이지를 일괄 수정한다 (`grep`으로 대상 확인).
- **블로그 글 추가는 한 세트**: ① `blog/YYYY-MM-DD-slug.html` 생성 ② `blog/index.html` 목록 맨 위에 항목 등록 (최신순). 둘 중 하나만 하면 안 된다.
- 새 페이지는 기존 페이지의 헤더/푸터 마크업을 복사해 시작하고, 해당 깊이에 맞게 상대경로를 조정한다.
- 문서·커밋 메시지는 한국어.

## 앱별 개인정보처리방침·이용약관

- 앱마다 `support/<app-slug>/privacy.html`(개인정보처리방침)과 `support/<app-slug>/terms.html`(이용약관)을 한 쌍으로 둔다. 새 앱을 올리면 둘 다 만들고 `support/index.html` 해당 분야에 두 링크를 단다.
- 이용약관 링크는 Play Console 판매자 상태 선언에 앱별로 들어간다. 주소를 바꾸면 콘솔 값도 바꿔야 한다.
- 앱 리포에서 수집 데이터·SDK(광고·분석·로그인)·권한·인앱 결제·계정·이용자 제출 기능·대상 연령·플랫폼이 바뀌면 두 문서를 함께 고친다. 시행일을 갱신하고, 이용자에게 불리한 약관 변경은 시행 30일 전부터 이 페이지와 앱 안에 알린다(약관 1항).

| slug | 앱 | 리포 | 유료 기능 (2026-12-30 코드 기준) |
|---|---|---|---|
| novena | 9일기도 | juooy/Rosary (novena flavor) | 광고 제거 구독 |
| rosary | 묵주기도 | juooy/Rosary (rosary flavor) | 광고 제거 구독 |
| prayforthedead | 위령기도 | juooy/CatholicPrayForTheDead | 광고 제거 월 구독 |
| whatsyourname | 너의 세례명은 | juooy/WhatsYourName | 없음 |
| nabul | 나불 | juooy/Buddhist | 후원 인앱 결제 |
| nonogram | 네모로직 | juooy/Nonogram | 없음 |
| beewiki | 비위키 양봉일지 | juooy/BeeWiki | 없음 |
| magicbag | 마술가방 | juooy/MagicTakeOut | Pro 구독·구매 |
| shakeit | 쉐킷 | juooy/ShakeIt | 없음 |
| mic | MIC | juooy/Microphone | 광고 제거 인앱 결제 |
| knittingpattern | 뜨개 도안 | juooy/KnittingPattern | 없음 |
| sold | SOL:D | juooy/SOL-D | 이용약관 미작성 (매장용 서비스) |

## 개발 절차

- **로컬 프리뷰**: `python -m http.server 8000` → http://localhost:8000
- **검증**: 페이지 편집 후 로컬 서버를 띄우고 gstack `/browse`로 렌더링·링크를 확인한 뒤 커밋한다.
- **배포**: main에 push하면 GitHub Pages가 자동 배포 (약 1분 소요). push 후 배포 URL에서 확인.

## 남은 일 (다음 작업 후보)

- 디자인·실제 콘텐츠 (회사 소개 문구, 제품 목록)
- Formspree 계정 생성 후 `contact.html` 폼 활성화 (파일 내 주석 참조)
- 필요 시 커스텀 도메인 (CNAME 추가 + `404.html` 경로 수정)
