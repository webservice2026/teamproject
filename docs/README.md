# MOBOGGA (모보까)
대학 내 여러 경로에 흩어져 있는 동아리 모집 정보를 한곳에서 조회하고 관리할 수 있는 웹 서비스입니다.

## 배포 및 제출 링크
- **Frontend (Vercel):** https://team-rouge.vercel.app/main
- **Backend (Render):** https://teamproject-1-lvt1.onrender.com
- **Swagger UI:** https://teamproject-1-lvt1.onrender.com/swagger-ui/index.html
- **GitHub Repository:** https://github.com/webservice2026/teamproject

## 주요 기능
- **회원가입 / 로그인:** Spring Security + BCrypt 암호화 + HttpSession(`JSESSIONID`) 인증 유지
- **게시글 / 동아리 CRUD:** 행사·리크루팅 공고 등록, 목록·상세 조회, 수정, 삭제
- **권한 기반 접근 제어 (RBAC):** 일반 사용자(`USER`), 동아리 운영자(`CLUB_ADMIN`), 최고 관리자(`SUPER_ADMIN`) 3단계 분리 및 이중 검증
- **다중 조건 검색:** 메뉴(`볼거리`, `리크루팅`, `동아리`), 카테고리, 키워드 조합 필터링
- **동아리 포스터 업로드 / 다운로드:** 5MB·이미지 확장자 검증, UUID 저장, 미리보기 및 다운로드

## 테스트 계정

| 권한 | 이메일                | 비밀번호     | 비고 |
| :--- |:-------------------|:---------| :--- |
| 최고 관리자 (`SUPER_ADMIN`) | club@handong.ac.kr | club1234 | 동아리 등록·운영자 지정·전체 삭제 |
| 동아리 운영자 (`CLUB_ADMIN`) | 123@123  | 1232 | 본인 동아리 게시글 작성·수정·삭제, 포스터 관리 |
| 일반 사용자 (`USER`) | test@123  | test | 열람·검색 가능, 글쓰기 시 403 차단 확인용 |

## 팀원 및 역할
- **장종우:** React 프론트엔드 전체, 검색·권한 UI, 반응형 CSS, Spring Security 전환·예외/쿠키 수정, Vercel 배포
- **김예서:** Spring Boot·MariaDB·JPA 초기 구축, User·Club·Post 데이터 모델링, 핵심 CRUD·인증·포스터 업로드 API, Render 배포
