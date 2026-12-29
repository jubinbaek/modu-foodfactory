# 모두의식품공장 공개 사이트 배포 가이드

`foodmatch-web/` 폴더를 그대로 올리면 되는 정적 사이트 패키지입니다. 빌드 과정 없음.

## 1. 미니앱과 공개 사이트 차이

| 항목 | `foodmatch-app/` (Pickle 미니앱, 원본 유지) | `foodmatch-web/` (공개 사이트, 이 폴더) |
|---|---|---|
| 실행 위치 | Pickle 앱 안의 미니앱 | Vercel · Netlify 등 정적 호스팅 |
| `의뢰서 업체 문의하기` (미니앱은 `AI로 업체 문의하기`) | Pickle `prompt:` 링크 | 문의 시트 (내용 복사 · 이메일 · 카카오, 견적서 전달 안내) |
| `정보 수정 · 노출 삭제 요청` | Pickle `prompt:` 링크 | 요청 시트 (공장명 자동 입력 · 복사 · 이메일 · 카카오) |
| 견적 의뢰 접수 | 미니앱 백엔드 `POST api/orders` (Flask+SQLite) | `SITE_CONFIG.ordersEndpoint`로 POST. 비어 있으면 브라우저에 임시 저장 |
| 진행 상태 새로고침 | `GET api/orders` | 접수처 GET 지원 시 반영. 미연결 시 버튼 비활성 + 안내 |
| 폰트 | Pickle이 Pretendard 제공 | jsDelivr Pretendard CDN (`Pretendard Variable`) |
| 메타 | 없음 | SEO · Open Graph · Twitter 카드 · 파비콘 |

- `foodmatch-app/`은 수정하지 않았습니다. 앞으로 고칠 때도 `foodmatch-web/index.html`에서만 하고, 미니앱에도 반영할 내용이면 원본에 따로 옮기세요.

## 2. 파일 구성

```
foodmatch-web/
├── index.html               # 사이트 본체 (CSS·JS 포함 단일 파일)
├── assets/
│   ├── brand-logo-bridge-b2s.png
│   └── hero.jpg
├── data/factories-data.js   # 공장 595곳 (window.FACTORIES)
├── vercel.json              # Vercel 캐시 · 보안 헤더
└── DEPLOY.md
```

## 3. 5분 배포

### 방법 A — Netlify 드래그 앤 드롭 (가장 빠름, GitHub 불필요)
1. https://app.netlify.com/drop 접속 (Netlify 무료 계정 로그인)
2. `foodmatch-web` 폴더를 통째로 드래그 앤 드롭
3. 배포가 끝나면 `https://랜덤이름.netlify.app` 주소가 바로 열림
4. Site configuration → Change site name에서 주소 변경 (예: `https://modu-foodfactory.netlify.app`)

### 방법 B — GitHub → Vercel (커밋하면 자동 재배포)
1. GitHub에 새 저장소 생성 (예: `modu-foodfactory`)
2. `foodmatch-web` 폴더 **안의 내용물**(index.html, assets, data, vercel.json)을 저장소 루트에 업로드
3. https://vercel.com/new 에서 해당 저장소 Import
4. Framework Preset **Other**, Build Command·Output Directory는 비워 두고 Deploy
5. 이후 GitHub에 커밋하면 자동 재배포되고 `vercel.json`의 캐시·보안 헤더가 적용됨

- 저장소에 `foodmatch-app/`은 올리지 마세요. 미니앱 전용 `app.py`와 `prompt:` 링크가 들어 있습니다.

## 4. `SITE_CONFIG` 설정

`index.html`에서 `data/factories-data.js` 바로 아래(약 2716행)의 `window.SITE_CONFIG` 세 값만 채우고 다시 배포하면 끝입니다.

| 키 | 용도 | 예시 | 비웠을 때 |
|---|---|---|---|
| `ordersEndpoint` | 의뢰서 POST 접수 주소 | `https://formspree.io/f/abcdwxyz` | localStorage 임시 저장 + 안내 문구로 자동 전환 |
| `contactEmail` | 문의·수정/삭제 요청 받을 메일 | `hello@example.com` | 이메일 버튼 숨김 |
| `kakaoChannelUrl` | 카카오톡 채널 주소 | `https://pf.kakao.com/_xxxxxxxx` | 카카오 버튼 숨김 |

- 세 값 모두 페이지 소스에 그대로 노출됩니다. `contactEmail`은 개인 메일 대신 업무용 메일을 쓰세요.

### Formspree 무료 폼 연결
1. https://formspree.io 가입 → **+ New Form** → 받을 이메일 입력 → Create Form
2. 폼의 Integration 탭에서 Endpoint 복사 (`https://formspree.io/f/xxxxxxxx`)
3. `ordersEndpoint`에 붙여넣기 → 재배포
4. 사이트에서 견적 의뢰 저장 → Formspree Submissions와 메일로 도착 확인
- 무료 플랜은 월 50건(테스트·개발 용도 안내). 본격 영업 전에는 유료 플랜 전환을 권장합니다.
- Formspree는 진행 상태 조회를 지원하지 않습니다. `진행 상태 새로고침`을 누르면 대시보드·메일에서 확인하라는 안내만 뜨는 게 정상입니다.
- 접수 형식: `POST`, `Content-Type: application/json`, `Accept: application/json`. 필드: `id, tier, product, moq, region, budget, note, contact, pickedIds, pickedNames, createdAt, sent, status`. 자체 웹훅·Supabase·서버리스 함수로 옮겨도 같은 필드를 받으면 됩니다.

### 카카오톡 채널 연결
1. https://center-pf.kakao.com 에서 채널 개설 (사업자 없이도 가능)
2. 채널 주소(`https://pf.kakao.com/_...`)를 `kakaoChannelUrl`에 입력 → 재배포

### 테스트 순서
1. `SITE_CONFIG`를 비운 상태: 견적 의뢰 저장 → "이 브라우저에 임시 저장됐어요 — 접수 주소 연결 시 서버로 전송돼요" 토스트, 내 목록에 "이 브라우저에 임시 저장됨 · 서버 전송 전" 표시 확인
    - 회신받을 연락처를 비우고 저장하면 저장되지 않고 입력 칸 아래에 안내가 뜨는지, 연락처를 적으면 저장 목록에 `회신 연락처: …` 줄이 보이는지 확인
2. `ordersEndpoint` 연결 후: 저장 → "접수됐어요…" 토스트, Formspree 수신 확인. 실패하면 목록에 `접수 다시 보내기` 버튼이 생김
3. `의뢰서 업체 문의하기` → 문의 시트 상단 견적서 전달 안내, 정리 내용·복사 버튼, 설정한 이메일/카카오 버튼 확인
4. 공장 상세 → `정보 수정 · 노출 삭제 요청` → 공장명이 채워진 요청 시트 확인

### 회신받을 연락처 칸 (포함됨)
- 견적 의뢰 폼에 **회신받을 연락처 (전화번호 또는 이메일)** 입력 칸(`#f-contact`)이 들어 있습니다. 비어 있거나 형식이 맞지 않으면 저장·전송되지 않고 입력 칸 아래에 안내 문구가 뜹니다.
- 입력한 연락처는 브라우저 저장 의뢰서(`localStorage`), `ordersEndpoint` POST 본문(`contact` 필드), 저장한 의뢰 의 목록 표시, `의뢰서 업체 문의하기` 시트의 요약과 `mailto:` 본문에 모두 포함됩니다. 저장한 의뢰의 `의뢰서 불러오기`를 누르면 연락처까지 폼에 다시 채워집니다.
- 이 칸은 방문자가 직접 적는 빈 칸이고, 운영자 개인 연락처나 이메일은 사이트 어디에도 넣지 않았습니다.

## 5. 도메인 연결

- 비용: 호스팅(Vercel·Netlify 무료 플랜)과 HTTPS는 0원, 도메인만 구매. `.com` 등 일반 도메인은 연 1만~3만 원대, `.kr`은 등록처에 따라 연 1만~2만 원대 (등록처·이벤트에 따라 다름).
- 구매처: Cloudflare Registrar, Namecheap, 가비아, 후이즈 등.
- Vercel: Project → Settings → Domains → Add → 도메인 추가 → 안내에 따라 A 레코드(`76.76.21.21`) 또는 네임서버 변경
- Netlify: Domain management → Add a domain → CNAME(`your-site.netlify.app`) 또는 Netlify DNS 사용
- 연결 후 `index.html` 상단의 `YOUR-DOMAIN` 세 곳(`og:url`, `og:image`, `twitter:image`)을 실제 주소로 바꿔 재배포

## 6. 정식 유료 운영 전 체크리스트

1. **사업자등록**: 유료 매칭 대행 전 사업자등록(홈택스 또는 세무사). 업태·종목·과세 유형은 상담으로 확정.
2. **통신판매업·통신판매중개업 신고**: 유료 결제를 받으면 통신판매업 신고, 중개 구조만 취하면 통신판매중개업 신고 검토(전자상거래법). 사이트 하단에 상호·대표·사업자번호·주소·연락처 표시.
3. **약관·개인정보처리방침**: 견적 의뢰·연락처를 받으면 개인정보 수집·이용 동의 체크박스와 처리방침 페이지 필요, 이용약관 별도 게시. 공장 정보 수정·삭제 요청 창구(현재 `contactEmail` 시트) 유지.
4. **결제(PG)**: 베타는 상담만. 유료 전환 시 국내 PG(토스페이먼츠·포트원 등) 계약, 청약철회·환불 규정 고지.
5. **공공데이터 OpenAPI 키 교체**: 운영은 data.go.kr에서 `HACCP 인증업체정보`(한국식품안전관리인증원)·`전국식품제조가공업소 표준데이터`(행정안전부) 활용신청 → API 키 발급 → 자동 갱신으로 교체. 상단 HACCP 배지는 공식 심벌이 아닌 자체 표시이며 면책 문구 유지.
6. **전국 9,378곳 전체 확대**: 지금은 속도용으로 595곳만 탑재(`data/factories-data.js`, 290KB). 전체본은 `/workspace/foodmatch/data/factories.json`(9,378곳, 4.97MB) → 필드 축약·페이지네이션·검색 API(또는 데이터 분할) 후 교체. 4.97MB를 그대로 올리면 첫 로딩이 느립니다.
7. **운영 점검**: 무료 플랜 트래픽·빌드 한도 확인, 폼 스팸(Formspree 스팸 필터), 안내 문구의 확인 시간(평일 10·13·16시)이 실제 응대 가능 시간과 맞는지 확인.
