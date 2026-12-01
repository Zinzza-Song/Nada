# NADA (나다)

> **ChatGPT 기반 AI 감정 분석 · 감성 다이어리 공유 커뮤니티 플랫폼**
>
> 사용자가 작성한 일기를 ChatGPT API로 분석해 감정 키워드와 조언을 제공하고, 타인과 공감·소통할 수 있는 Spring Boot 기반 팀 프로젝트입니다.

---

## 1. 프로젝트 개요

**NADA**는 일상을 기록하는 개인 다이어리에 **AI 감정 분석**과 **커뮤니티 소통 기능**을 결합한 웹 서비스입니다.

팀장으로서 비전공자 팀원들과 함께 Git 병합 규칙·네이밍 컨벤션·API 명세를 정립하고, 매일 30분 정기 회의를 통해 일정과 기술 이슈를 조율하며 프로젝트 끝까지 전원 완주했습니다.

- **개발 형태:** 팀 프로젝트 (팀장 · 백엔드 개발 및 협업 리딩)
- **아키텍처:** Spring Boot + Thymeleaf 기반 SSR 모놀리식 웹 애플리케이션

---

## 2. 기술 스택 (Tech Stack)

### Backend
- **Language & Framework:** **Java 17**, **Spring Boot 2.5.2**, Spring Security, Spring Data JPA, Spring Mail
- **Authentication & Cache:** **JWT** (Access / Refresh Token, Cookie 기반), **Redis** (Refresh Token 저장 및 TTL 자동 만료)
- **Database:** **MySQL**
- **External API:** **ChatGPT API** (`chatgpt-spring-boot-starter`), **Google Analytics 4 Data API**

### Frontend
- **Template & Web:** Thymeleaf (`thymeleaf-extras-springsecurity5`), HTML5, CSS3, JavaScript

---

## 3. 주요 기능

### ① 감성 다이어리 및 AI 감정 분석 (`diary`, `gpt`)
- 일기 작성·조회·수정·삭제 및 이미지 파일 첨부
- **ChatGPT API 연동 (`GptController`):** 작성한 일기 내용을 분석해 감정 결과(`Analyzed`)와 키워드(`Keyword`)를 추출하고 맞춤 조언 제공
- 일기 공감(`Sympathy`), 댓글 및 댓글 좋아요(`Comment`, `Likes`) 기능

### ② 회원 인증 및 소셜 관계 관리 (`user`, `jwt`)
- **이메일 인증 (`MailAuthService`):** 회원가입 및 비밀번호 재설정 시 SMTP 메일 인증코드 발송
- **JWT + Redis 무상태 인증:** Cookie 기반 JWT 인증 및 Redis `@RedisHash`(TTL 7일)를 활용한 Refresh Token 관리와 Access Token 만료 시 자동 재발급
- 친구 추가·삭제(`Friends`) 및 사용자 차단·해제(`BlockList`)

### ③ 커뮤니티 게시판 (`board`)
- 공지사항(`notice`), Q&A(`qna`), 불량 게시물·사용자 신고(`report`) 게시판

### ④ 관리자 백오피스 및 GA4 통계 (`admin`, `analytics`)
- **Google Analytics 4 Data API 연동 (`GoogleAnalytics`):** 최근 7일 기준 이벤트, 페이지뷰, 접속 기기, 지역별 활성 사용자 통계 조회
- 회원·일기·댓글·신고 내역 관리, 사용자 제재(`Ban`) 및 로그인 이력(`Log`) 조회

---

## 4. 핵심 구현 포인트

### 1. JWT + Redis 기반 무상태(Stateless) 인증 구조
- `SpringSecurityConfig`에서 세션을 `STATELESS`로 설정하고, `JwtAuthenticationFilter`와 `JwtAuthorizationFilter`를 통해 로그인 발급 및 요청별 토큰 검증을 처리했습니다.
- `RefreshToken`을 Redis에 TTL(7일)과 함께 저장해 별도의 만료 정리 배치 없이 자동 만료되도록 설계했으며, Access Token 만료 시 Redis의 Refresh Token을 검증해 새 토큰을 발급하도록 구현했습니다.
- `JwtKey`와 `SigningKeyResolver`를 통해 `kid`(Key ID) 기반 다중 서명 키 검증을 적용했습니다.

### 2. 외부 API 연동 (ChatGPT & GA4)
- 초기 ChatGPT API 자료가 부족한 상황에서 연동 구조를 먼저 검증하고, 프롬프트 응답 파싱 및 예외 처리 흐름을 정리해 팀원들이 안정적으로 기능을 연결할 수 있도록 지원했습니다.
- 관리자 페이지에서 서비스 트래픽과 사용자 행동을 직접 확인할 수 있도록 GA4 Data API를 연동했습니다.

---

## 5. 프로젝트 디렉터리 구조

```text
Nada/
├── build.gradle
└── src/
    └── main/
        ├── java/com/fmi/nada/
        │   ├── admin/          # 관리자 페이지, 로그인 이력(Log) 관리
        │   ├── analytics/      # Google Analytics 4 Data API 연동
        │   ├── board/          # 게시판 (notice, qna, report)
        │   ├── config/         # Spring Security, Redis, JPA Auditing, MVC 설정
        │   ├── diary/          # 일기 CRUD, AI 분석 결과·키워드, 댓글·공감
        │   ├── error/          # 커스텀 에러 페이지 컨트롤러
        │   ├── gpt/            # ChatGPT API 연동 컨트롤러
        │   ├── jwt/            # JWT 필터, 다중 키 서명/검증, Redis RefreshToken
        │   ├── main/           # 메인 화면 및 조언(Advice) 도메인
        │   └── user/           # 회원 CRUD, 이메일 인증, 친구/차단/제재 관리
        └── resources/
            ├── static/         # CSS, 이미지 및 정적 리소스
            └── templates/      # Thymeleaf 뷰 템플릿 (admin, board, diary, user, error)
