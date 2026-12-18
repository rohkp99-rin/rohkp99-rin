<!--
**rohkp99-rin/rohkp99-rin** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.
-->

# 👋 안녕하세요! 끝까지 원인을 추적해 안정적인 구조를 만드는 웹 개발자 노경빈입니다.

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2563EB,100:06B6D4&height=200&section=header&text=Kyoung%20Pin%20Roh&fontSize=45&fontColor=ffffff&animation=fadeIn" width="100%" />

<p align="center">
  <code>#원인추적</code> <code>#데이터정합성</code> <code>#Git협업</code>
</p>

## 🙋‍♂️ About Me

- **Java · Spring Boot** 기반 웹 개발과 **Node.js · Python(Django)** 풀스택 실습을 병행하고 있습니다.
- 구현 자체보다 요청이 들어와 처리·예외 반환까지 이어지는 **데이터 흐름과 정합성**을 먼저 점검합니다.
- 변경·병합 이후에도 **예외 케이스와 연동 흐름을 재검증**하는 습관을 가지고 있습니다[cite: 6].
- **교육:** AI활용 풀스택 부트캠프 (더조은컴퓨터아카데미, 2026.07 ~ 2027.02) · 대학교 일본학과 수료[cite: 6]
- **자격/기타:** 정보처리기사(취득 예정) · 병역필(사회복무요원)[cite: 6]

## 🛠️ Tech Stack

### Backend
<img src="https://skillicons.dev/icons?i=java,spring,nodejs,express,python,django" />

### Frontend
<img src="https://skillicons.dev/icons?i=html,css,javascript,react" />

### Database & ORM
<img src="https://skillicons.dev/icons?i=mysql,sqlite" />
> Spring Data JPA (Hibernate) · H2 (로컬 개발)[cite: 6]

### Tools & Collaboration
<img src="https://skillicons.dev/icons?i=git,github,idea,vscode" />

### Currently Learning
- Spring Boot · Spring Data JPA · RESTful API
- React · Flutter · CI/CD 기초[cite: 6]

## 🚀 Projects

### 1. SAFE PET — 온라인 반려동물 쇼핑몰 (팀 4인 · 2026.10.30 ~ 2026.12.07)[cite: 6]
> 반려동물 알레르기 정보를 반영해 안전한 사료·간식을 구매할 수 있도록 만든 쇼핑몰[cite: 6]

- **흐름:** `요청 → Controller → Service → Repository(JPA) → MySQL → Thymeleaf`[cite: 6]
- **담당:** `CartItem`·`Wishlist` 엔티티 및 연관관계, 장바구니·찜하기, 알레르기 성분 대조 경고(팝업·툴팁)[cite: 6]
- **트러블슈팅:** 상품 페이지 '담기 취소' 시 등록되던 이슈 → 취소·등록 분기 및 요청 차단으로 정합성 확보[cite: 6]
- **회고:** Git 병합 후 연동 재검증과 자체 QA 체크리스트의 필요성 체감[cite: 6]
- **Tech:** Java, Spring Boot 4.1.2, Spring MVC, Spring Data JPA, MySQL, Thymeleaf, JavaScript(Fetch)[cite: 6]
- 🔗 [GitHub](https://github.com/rohkp99-rin/safepet) · [Notion 상세 문서](https://app.notion.com/p/2-SafePet-41acf645579e81a38f03c55bafc1622b?source=copy_link)[cite: 4, 6]

### 2. 동네픽 — 동네 소식 모바일 SNS (팀 4인 · 2026.11.23 ~ 2026.12.05)[cite: 6]
> 지역 소상공인의 신메뉴·이벤트를 해시태그·가게명 검색으로 공유하는 로컬 피드[cite: 6]

- **흐름:** `요청 → Router → checkLogin → Controller → Model → EJS` (예외 시 `errorhandler`)[cite: 6]
- **담당:** 인증·접근 제어(JWT 쿠키·`bcryptjs`), 피드 CRUD, 좋아요·댓글, 작성자 권한 API[cite: 6]
- **트러블슈팅:** 글 작업 후 목록·상태 갱신 조건 불일치 해소 및 공통 에러 응답 일원화[cite: 6]
- **회고:** 설계 단계에서 상태 갱신·응답 기준을 먼저 맞추는 것의 중요성 확인[cite: 6]
- **Tech:** Node.js, Express, EJS, JWT, bcryptjs, HTML, CSS, JavaScript[cite: 6]
- 🔗 [GitHub](https://github.com/rohkp99-rin/cafesnsnode)

### 3. 게임 경매장 시세 등록시스템 (개인 · 1인 개발)[cite: 6]
> 시즌별 시세를 기록하고 관심 아이템 9개 슬롯의 평균·최신 시세를 비교하는 웹 서비스[cite: 6]

- **흐름:** `URL 라우팅 → View → Model → Template + Chart.js`[cite: 6]
- **구현:** 아이템·시세 CRUD, 빠른 등록, 최근 거래·최고가/최저가 조회, 대시보드 시각화[cite: 6]
- **트러블슈팅:** 초기 구현 위주 코드의 확장 한계 → 핵심 흐름 기준 재구성으로 전환[cite: 6]
- **회고:** 기능 추가 전 구조와 역할 분리를 먼저 잡는 기준 확립[cite: 6]
- **Tech:** Python, Django 5.0.3, Chart.js, HTML, JavaScript[cite: 6]
- 🔗 [GitHub](https://github.com/rohkp99-rin/Maple-Tracker)

## 📫 Contact & Docs
- **Email:** yuzukirin@naver.com · **Phone:** 010-9551-0800[cite: 6]
- **Portfolio PPT / Notion:** Safe pet 상세 문서 및 발표 자료 연동 예정[cite: 6]

---

<p align="center">
  꾸준히 배우고 검증하며 성장하는 개발자가 되겠습니다. 🚀
</p>
