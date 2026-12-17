# 와우 골팟·스펙 캡 계산기 (클래식 · 포에버)

https://loodatools.com/wow-calc/

월드 오브 워크래프트 클래식·포에버(시대) 서버용 무료 웹 계산기. 설치·로그인 없이 브라우저에서 바로 사용합니다.

## 기능

1. **골팟 분배금 계산기** — 총 경매 금액, 총 인원, 탱커·힐러 수, 경비, 공장 몫(%, 고정 골드), 탱커·힐러 우대(비율/고정 골드)를 넣으면 1인당 분배 골드와 원화 환산액, 공대창·디스코드에 붙여넣을 정산 문구를 만들어 줍니다. **🧾 아이템별 낙찰 장부** 모드에서는 아이템명·구매자·낙찰가 행을 추가/삭제해 합계를 총 경매 금액에 자동 반영하고, 같은 구매자의 입금 합계(예: `김전사 1,500G (2건)`)를 따로 모아 복붙 문구에 넣어 줍니다(장부는 `localStorage` 저장).
2. **풀도핑 비용 계산기** — 영약·비약·음식·무기 기름/숫돌·물약 항목에 수량·단가를 넣어 1회 레이드 도핑 총 골드와 원화, 분배금 대비 순이익을 계산합니다.
3. **골드 ↔ 현금 계산기** — 골드 시세(1만 골드당 원)와 판매 수수료(기본 5% / 패스 4%)로 실수령 원화를 계산하고, 목표 금액에 필요한 골드를 역산합니다.
4. **전투 스펙 캡 계산기** — 근접(무기숙련·종족 보너스·숙련), 원거리, 캐스터, 탱커(방어숙련) 역할별로 63레벨 보스 기준 필요 캡 대비 부족분·초과분을 보여 줍니다. 무기숙련 300=9%, 305=6%, 숙련 캡 26, 캐스터 16%, 방어숙련 440.

## 기술

- 단일 `index.html` (프레임워크·빌드 없음), 모바일·PC 반응형 다크 UI
- GA4 `G-T49T0RE5WC`, `sitemap.xml`, `robots.txt`, JSON-LD(WebApplication + FAQPage)
- GitHub Pages (`main` 브랜치 루트)

## 면책

기본 시세·수수료 값은 예시입니다. 골드의 현금 거래는 게임 이용약관에서 금지되며 계정 제재로 이어질 수 있으므로, 계산 결과는 참고용으로만 사용하세요.

---

## 라이브 링크 · 허브

**https://loodatools.com/wow-calc/** — 무가입·무료. 골드·경매 금액·인원은 브라우저 안에서만 계산하고 서버로 보내지 않습니다. 아이템별 낙찰 장부는 브라우저 `localStorage`에만 남습니다.

[LoodaTools](https://loodatools.com/)의 일부입니다. [한국어 허브](https://loodatools.com/) · [English hub](https://loodatools.com/en/) · [게임 유틸 전체](https://loodatools.com/) · [소개](https://loodatools.com/about.html) · [개인정보처리방침](https://loodatools.com/privacy.html)

## 함께 쓰는 계산기

| 계산기 | 라이브 | 함께 보면 좋은 이유 |
|---|---|---|
| 와우 포에버 경매장 시세 조회기 | https://loodatools.com/wow-ah/ | 1시간 자동 갱신 시세로 골드 시세 확인 |
| 와우 포에버 스탯·장인·보급품 | https://loodatools.com/wow-forever-tools/ | EP 비교·원가 계산 |
| 와우 본섭 계산기 | https://loodatools.com/wow-retail-calc/ | 손님팟 분배·토큰 시세·경매장 수수료 |
| 디아2R 계산기 | https://loodatools.com/d2r-calc/ | 룬 시세·거래 수수료 환산 |
| 쌀먹 순수익 계산기 | https://loodatools.com/ssalmuk-calc/ | 골드 수익에서 전기세까지 뺀 실수령 |

## 검색 키워드

**한국어:** 와우 골팟 계산기, 골드 분배 계산, GDKP 분배금, 와우 클래식 계산기, 와우 포에버 계산기, 낙찰 장부, 공대 정산 문구, 풀도핑 비용, 골드 현금 환산, 판매 수수료 5%, 적중 캡, 무기숙련 305, 방어숙련 440, 무가입 계산기

**English:** WoW Classic GDKP calculator, gold split calculator, WoW Forever gold calculator, consumable cost per raid, gold to cash calculator, melee hit cap calculator, spell hit cap 16%, defense skill 440, free no sign-up WoW tools
