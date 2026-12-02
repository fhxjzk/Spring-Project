# 동네 기반 재능 거래 플랫폼

고객이 요청서를 올리면 동네 고수들이 견적을 보내고, 고객이 마음에 드는 고수를 골라 안전결제로 거래하는 재능 거래 플랫폼입니다.
지도로 가까운 고수를 찾을 수 있고, 요청서 작성부터 견적, 결제, 거래, 리뷰까지 한 곳에서 이어집니다.

- 기간: 2026.10.26 ~ 2026.11.12 (3주)
- 인원: 6명 (쌍용교육센터 Java 풀스택 과정 팀 프로젝트)

## 주요 기능

| 파트 | 기능 |
| --- | --- |
| 회원과 공통 | 회원가입과 로그인, 고객/고수/관리자 권한, 마이페이지, 공통 레이아웃 |
| 고수와 리뷰 | 고수 프로필과 포트폴리오, 서비스 카테고리, 리뷰, 찜 |
| 요청서와 견적 | 공개 요청서와 지정 요청서, 견적 전달과 거절, 고수 선택, 자동 마감 |
| 결제와 거래 | 포인트 안전결제, 거래 진행, 통계 |
| 채팅과 알림 | 실시간 채팅(WebSocket), 알림 |
| 검색, 신고, 게시판 | 고수 검색, 신고 처리, 게시판 |

## 기술 스택

| 구분 | 내용 |
| --- | --- |
| Back-end | Java 11, Spring Framework 5.3, Spring Security 5.8, MyBatis |
| Front-end | JSP, JavaScript, Ajax |
| DB | Oracle XE |
| WAS | Apache Tomcat 9 |
| 기타 | WebSocket, Kakao Map API, Lombok |
| 도구 | STS 3.9, Git, GitHub |

## 팀 구성

| 파트 | 담당 |
| --- | --- |
| 회원과 공통 | [ksw1748](https://github.com/ksw1748) |
| 고수와 리뷰 | [kpj9218](https://github.com/kpj9218) |
| 요청서와 견적 (팀장) | [fhxjzk](https://github.com/fhxjzk) |
| 결제와 거래 | [Fwe1](https://github.com/Fwe1) |
| 채팅과 알림 | [googi7979-glitch](https://github.com/googi7979-glitch) |
| 검색, 신고, 게시판 | [weenybeeny03](https://github.com/weenybeeny03) |

## 팀장으로 한 일 (fhxjzk)

- 팀 저장소와 기본 프로젝트를 만들고, 팀원 모두 같은 구조로 시작할 수 있게 회원 기능을 예시로 넣었습니다.
- 개발 환경 설정 문서([SETUP.md](SETUP.md)), Git 사용 가이드([GIT_GUIDE.md](GIT_GUIDE.md)), 코딩 규칙([CONVENTION.md](CONVENTION.md))을 써서 공유했습니다.
- `main`, `develop`, `feature/기능명` 브랜치 규칙과 Pull Request 승인 절차를 정해 프로젝트 끝까지 지켰습니다.

## 요청서와 견적 파트 (fhxjzk)

- 요청서와 견적 테이블 6개 설계 ([db/03_request.sql](db/03_request.sql))
- 공개 요청서와 지정 요청서, 견적 전달과 거절, 고수 선택
- 견적이 동시에 몰려도 5개를 넘지 않도록 UPDATE 조건(`quote_count < 5`)으로 제한
- 10분마다 도는 스케줄러로 요청서 자동 마감과 만료 처리 (48시간이 지나거나 견적이 5개 모이면 마감, 고객 선택 기간 7일)
- 고객, 고수, 관리자 권한별 접근 제한 (주소를 조작한 요청도 서버에서 차단)
- 중복 등록 방지 (전송 중 버튼 잠금, 같은 요청서에는 견적 한 번만)
- 요청서와 견적 알림, 관리자 요청서 질문 관리

작업 내용은 [작성한 Pull Request 목록](https://github.com/fhxjzk/Spring-Project/pulls?q=is%3Apr+author%3Afhxjzk)에서 볼 수 있습니다.

## 실행 방법

1. JDK 11, Apache Tomcat 9, Oracle XE를 준비합니다.
2. `src/main/resources/config/secret.properties.example`을 같은 폴더에 `secret.properties`로 복사하고 DB 계정을 적습니다.
3. `db` 폴더의 SQL 파일을 번호 순서대로 실행합니다. (`00_drop_all.sql` → `01_member.sql` → … → `dummy` 폴더)
4. STS에서 Maven 프로젝트로 불러와 Tomcat 9로 실행합니다.

| 아이디 | 비밀번호 | 권한 |
| --- | --- | --- |
| admin | 1111 | 관리자 |
| customer1 ~ 3 | 1111 | 고객 |
| expert1 ~ 3 | 1111 | 고수 |

처음 설정하는 자세한 순서는 [SETUP.md](SETUP.md)에 있습니다.

## 폴더 구조

```
db/                                  테이블 생성 SQL과 더미 데이터
src/main/java/com/project/app/
  member, auth, admin                회원과 공통
  expert, category, review, wish     고수와 리뷰
  request, quote                     요청서와 견적
  trade, point, stats                결제와 거래
  chat, notice                       채팅과 알림
  search, report, board              검색, 신고, 게시판
src/main/resources/mappers/          MyBatis Mapper XML
src/main/webapp/WEB-INF/views/       JSP 화면
```

## 팀 개발 문서

- [SETUP.md](SETUP.md): 개발 환경 설정과 GitHub 협업 규칙
- [GIT_GUIDE.md](GIT_GUIDE.md): Git Bash 명령어, Pull Request, 충돌 해결
- [CONVENTION.md](CONVENTION.md): 패키지, URL, 테이블 이름 규칙
