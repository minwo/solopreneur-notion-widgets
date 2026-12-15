# 노션 위젯 MVP — 작업 메모 (민우님용)

해외 판매용 상품 **Solopreneur Finance OS + Custom Widgets** 프로토타입 세트입니다.
서버·CDN·API 키 없이 순수 HTML/CSS/JS로만 동작하고, 폴더째 GitHub Pages나 Cloudflare Pages에 올리면 끝입니다.

## 폴더 구성

```
notion-widgets-mvp/
├── index.html                    위젯 커스터마이저 (구매자용 URL 생성기)
├── widgets/
│   ├── revenue-goal.html         월 매출 목표 게이지 & 페이스
│   ├── tax-reserve.html          세금·순수익 분배 계산기
│   └── focus-clock.html          시계 + 25/5 포모도로
├── assets/screenshots/           판매 페이지용 캡처 6장 (라이트/다크/웜페이퍼)
├── NOTION_TEMPLATE_BLUEPRINT.md  노션 템플릿 영문 설계서 + 마켓 리스팅 카피/가격
├── QUICK_START.md                구매자용 1장 설치 안내 (영문)
└── README.md                     이 파일
```

## 바로 확인하는 법

- `index.html`을 브라우저로 열면 미리보기·색·숫자 변경은 바로 됩니다.
- 단, **노션 임베드는 배포 후 https 주소에서만** 동작합니다(`file://` 불가). 로컬에서 열면 상단에 안내 배너가 뜹니다.

## 배포 (5분, 비용 0원)

**GitHub Pages**
1. public 저장소 생성 (예: `finance-os`)
2. `index.html` + `widgets/` 폴더 업로드
3. Settings → Pages → Branch `main` / `/root` → Save
4. `https://<아이디>.github.io/finance-os/` 접속 → 커스터마이저에서 URL 복사

**Cloudflare Pages**
Workers & Pages → Create → Pages → Upload assets → 폴더 드래그 → Deploy

## 판매 전에 확인할 것

- 라이트/다크/웜페이퍼 3테마 × 위젯 3종을 실제 노션 `/embed`에 넣어 크기 확인 (권장: 2단 배치 + 시계는 전체 폭)
- 세금 위젯에서 숫자 수정 → 새로고침 → 값 유지되는지 확인 (브라우저 저장)
- 포모도로 소리·알림 확인 (알림은 브라우저 권한 허용 필요)
- 가격: $19 Basic / $29 Pro(추천) / $39 Bundle — 근거와 카피는 블루프린트 §6
- 노션 마켓 제출은 공개 템플릿 URL·커버·스크린샷 5장 필요, 심사 며칠 소요

## 위젯 파라미터 요약

| 위젯 | 주요 파라미터 |
| --- | --- |
| revenue-goal | `goal`, `current`, `currency`, `theme`, `accent`, `title` |
| tax-reserve | `revenue`, `expenses`, `rate`, `currency`, `theme`, `accent` |
| focus-clock | `format`(12/24), `theme`, `accent` |

공통: `theme` = `light` \| `dark` \| `paper`, `accent` = `#` 없는 hex, `currency` = `usd` \| `eur` \| `gbp`
