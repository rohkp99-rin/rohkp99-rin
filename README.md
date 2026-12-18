<!--
**rohkp99-rin/rohkp99-rin** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.
-->

# 👋 안녕하세요! 끝까지 원인을 추적해 안정적인 구조를 만드는 웹 개발자 노경빈입니다.

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2563EB,100:06B6D4&height=200&section=header&text=Kyoung%20Pin%20Roh&fontSize=45&fontColor=ffffff&animation=fadeIn" width="100%" />

<p align="center">
  <code>#원인추적</code> <code>#데이터정합성</code> <code>#Git협업</code>
</p>

## 🙋‍♂️ About Me

- **Java · Spring Boot** 기반 웹 개발과 **Node.js · Python(Django)** 풀스택 프로젝트를 병행하고 있습니다.
- 기능 구현뿐 아니라 요청이 들어와 처리·예외 반환까지 이어지는 **데이터 흐름과 내부 동작 원리**를 이해하는 개발자를 지향합니다.
- 오류 발생 시 원인을 끝까지 추적하고, 변경·병합 이후에도 **예외 케이스와 연동 흐름을 재검증**하는 것을 중요하게 생각합니다.
- Git을 활용한 브랜치 기반 협업과 코드 병합(Merge Conflict) 해결 경험이 있습니다.
- **자격/기타:** 정보처리기사(취득 예정) · 병역필(사회복무요원)

## 🛠️ Tech Stack

### Backend
<img src="https://skillicons.dev/icons?i=java,spring,nodejs,express,python,django" />

### Frontend
<img src="https://skillicons.dev/icons?i=html,css,javascript,react" />

### Database & ORM
<img src="https://skillicons.dev/icons?i=mysql,sqlite" />
> Spring Data JPA (Hibernate) · H2 (로컬 개발)

### Tools & Collaboration
<img src="https://skillicons.dev/icons?i=git,github,idea,vscode" />

### Currently Learning
- Spring Boot · Spring Data JPA · RESTful API
- React · Flutter · CI/CD 기초

## 🚀 Projects

### 1. SAFE PET — 온라인 반려동물 쇼핑몰 (팀 4인 · 2026.10.30 ~ 2026.12.07)
> 반려동물의 알레르기 정보를 기반으로 안전한 사료와 간식을 구매할 수 있는 쇼핑몰입니다.

- **아키텍처 흐름:** `요청 → Controller → Service → Repository(JPA) → MySQL → Thymeleaf`
- **주요 담당 업무**
  - `CartItem`, `Wishlist` 엔티티 설계 및 연관관계 매핑
  - 장바구니 담기, 수량 변경, 삭제 및 결제 금액 계산
  - 찜하기 등록·취소 API 구현 및 마이페이지 찜 목록 조회
  - 반려동물 알레르기 정보와 상품 성분 대조 및 경고 기능(팝업·툴팁)
  - 사용자 시나리오 기반 QA 및 데이터 정합성 검증
- **트러블슈팅:** 상품 페이지 '담기 취소' 시 등록되던 이슈 → 취소·등록 분기 및 요청 차단으로 정합성 확보
- **회고:** Git 병합 후 연동 재검증과 자체 QA 체크리스트의 필요성 체감
- **Tech Stack:** Java, Spring Boot 4.1.2, Spring MVC, Spring Data JPA, MySQL, Thymeleaf, JavaScript(Fetch)
- 🔗 [GitHub Repository](https://github.com/rohkp99-rin/safepet) · [Notion 상세 문서](https://app.notion.com/p/2-SafePet-41acf645579e81a38f03c55bafc1622b?source=copy_link)

### 2. 동네픽 — 동네 소식 모바일 SNS (팀 4인 · 2026.11.23 ~ 2026.12.05)
> 지역 소상공인의 신메뉴와 이벤트 등을 해시태그·가게명 검색으로 공유하는 로컬 커뮤니티 서비스입니다.

- **아키텍처 흐름:** `요청 → Router → checkLogin → Controller → Model → EJS` (예외 시 `errorhandler`)
- **주요 담당 업무**
  - Node.js 및 Express 기반 백엔드 구현 및 게시글 CRUD
  - 사용자 인증(JWT 쿠키·`bcryptjs`) 및 로그인 체크 미들웨어 구현
  - 좋아요·댓글 기능 및 작성자 권한 검증 기반 접근 제어
  - 공통 에러 핸들러를 통한 예외 응답 처리
- **트러블슈팅:** 글 작업 후 목록·상태 갱신 조건 불일치 해소 및 공통 에러 응답 일원화
- **회고:** 설계 단계에서 상태 갱신·응답 기준을 먼저 맞추는 것의 중요성 확인
- **Tech Stack:** Node.js, Express, EJS, JWT, bcryptjs, HTML, CSS, JavaScript
- 🔗 [GitHub Repository](https://github.com/rohkp99-rin/cafesnsnode)

### 3. Maple Tracker — 게임 경매장 시세 등록 시스템 (개인 · 1인 개발)
> 시즌별 게임 아이템 거래 시세를 기록하고, 관심 아이템 9개 슬롯의 평균·최신 시세를 비교하는 웹 서비스입니다.

- **아키텍처 흐름:** `URL 라우팅 → View → Model → Template + Chart.js`
- **주요 기능**
  - 아이템·거래 시세 등록, 조회, 수정, 삭제(CRUD) 및 빠른 등록 기능
  - 최근 거래 내역 및 최고가·최저가 조회
  - 관심 아이템 평균 시세와 최신 시세 비교
  - Chart.js 기반 데이터 시각화 대시보드
- **트러블슈팅:** 초기 구현 위주 코드의 확장 한계 → 핵심 흐름 기준 재구성으로 전환
- **회고:** 기능 추가 전 구조와 역할 분리를 먼저 잡는 기준 확립
- **Tech Stack:** Python, Django 5.0.3, SQLite, HTML, CSS, JavaScript, Chart.js
- 🔗 [GitHub Repository](https://github.com/rohkp99-rin/Maple-Tracker)

## 📚 Education

**AI 활용 풀스택 개발 부트캠프** | 더조은컴퓨터아카데미 (2026.07 ~ 2027.02)
- Java, Spring 기반 백엔드 개발 및 MySQL 데이터베이스 · RESTful API
- HTML, CSS, JavaScript, React 프론트엔드 개발
- Flutter 크로스 플랫폼 모바일 개발
- Git, Jira 및 CI/CD 기초

**학력:** 대학교 일본학과 수료

## 💡 My Strengths

- **Problem Solving:** 오류 발생 시 발생 조건과 호출 흐름을 추적하여 원인을 분석합니다.
- **Data Integrity:** 데이터의 일관성과 예외 상황을 고려하여 기능을 구현합니다.
- **Collaboration:** Git 브랜치 기반 협업과 Merge Conflict 해결 경험이 있습니다.
- **Continuous Learning:** 새로운 기술을 학습하고 프로젝트에 적용하며 성장합니다.

## 📫 Contact & Docs

- **Email:** yuzukirin@naver.com · **Phone:** 010-9551-0800
- **Portfolio PPT / Notion:** Safe pet 상세 문서 및 발표 자료 연동 예정

## 🖼️ 이미지 테스트

![테스트 이미지](./images/a.jpg)

---

<p align="center">
  꾸준히 배우고 검증하며 성장하는 개발자가 되겠습니다. 🚀
</p>
