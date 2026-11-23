# 🚀 우아한테크코스 기록

우아한테크코스 8기 백엔드 **아티(박지영)**의 학습과 프로젝트 기록입니다.

Java와 객체지향 설계부터 Spring 웹 개발, 프레임워크 구현, 팀 서비스 개발과 운영까지의 과정을 정리합니다. 미션별 구현 과정과 코드 리뷰에서 고민한 내용은 각 저장소와 Pull Request에서 확인할 수 있습니다.

블로그: [Velog](https://velog.io/@wldud8297/posts) · [Tistory](https://wldud8297.tistory.com/)

## 한눈에 보기

| 과정 | 주요 내용 |
| --- | --- |
| [Level 1](#level-1--java와-객체지향) | Java, 객체의 책임과 협력, 테스트, 리팩터링, 웹 기초 |
| [Level 2](#level-2--spring으로-웹-애플리케이션-개발) | Spring, JDBC·JPA, 인증과 인가, 예약 도메인, 외부 API |
| [Level 3](#level-3--팀-프로젝트) | RingOut 팀 프로젝트 |
| [Level 4](#level-4--프레임워크-구현과-시스템-아키텍처-설계) | **만들면서 배우는 프레임워크 · 시스템 아키텍처 설계** |
| [기타 활동](#기타-활동) | 해커톤, 가설 검증, 글쓰기와 회고 |

## Level 1 : Java와 객체지향

Java로 게임을 구현하며 객체의 책임과 협력, 테스트하기 쉬운 설계, 코드 리뷰를 통한 리팩터링을 학습했습니다.

### 진행 미션

| 미션 | Repository | Pull Request |
| --- | --- | --- |
| 블랙잭 | [java-blackjack](https://github.com/ParkJiYeoung8297/java-blackjack) | [956](https://github.com/woowacourse/java-blackjack/pull/956) · [1113](https://github.com/woowacourse/java-blackjack/pull/1113) |
| 장기 | [java-janggi](https://github.com/ParkJiYeoung8297/java-janggi) | [235](https://github.com/woowacourse/java-janggi/pull/235) · [333](https://github.com/woowacourse/java-janggi/pull/333) |
| Today I Learn 페이지 만들기 | [web-today-i-learn](https://github.com/ParkJiYeoung8297/web-today-i-learn) | [102](https://github.com/woowacourse/web-today-i-learn/pull/102) |

### 학습과 고민

- **객체의 책임 분리**: Controller와 Service에 모인 기능을 나누고 도메인 객체에 책임을 배분했습니다.
- **테스트 가능한 설계**: 블랙잭의 카드 섞기 기능을 인터페이스로 분리하고 테스트에서 대체 구현을 주입했습니다.
- **상속과 협력**: Player와 Dealer의 공통 행동과 서로 다른 규칙을 어떤 구조로 표현할지 고민했습니다.
- **도메인 확장과 영속화**: 장기 기물의 이동 규칙을 구현하고 DB를 적용했습니다.
- **웹 기초**: HTML, CSS, JavaScript로 TIL 페이지의 구조와 동작을 구현했습니다.

### 관련 글

- [[우테코 8기] 1주차 : 연극 시연 & 블랙잭 과제](https://wldud8297.tistory.com/20)
- [[우테코 8기] 2주차 : 블랙잭 과제 (사이클 2)](https://wldud8297.tistory.com/21)
- [[우테코 8기] 4-6주차 : 장기 과제 (사이클 1, 2, 연장)](https://wldud8297.tistory.com/23)
- [[우테코] 장기 - H2 데이터베이스 DB 연동](https://velog.io/@wldud8297/%EC%9A%B0%ED%85%8C%EC%BD%94-%EC%9E%A5%EA%B8%B0%EA%B2%8C%EC%9E%84-%EC%B6%94%EC%83%81)

## Level 2 : Spring으로 웹 애플리케이션 개발

방탈출 예약 서비스를 단계적으로 확장하며 웹 요청 처리, 데이터 저장, 서비스 정책, 인증과 인가를 학습했습니다.

### 진행 미션

| 미션 | Repository | Pull Request |
| --- | --- | --- |
| 방탈출 예약 관리 | [spring-roomescape-admin](https://github.com/ParkJiYeoung8297/spring-roomescape-admin) | [448](https://github.com/woowacourse/spring-roomescape-admin/pull/448) · [451](https://github.com/woowacourse/spring-roomescape-admin/pull/451) |
| 방탈출 사용자 예약 | [spring-roomescape-member](https://github.com/ParkJiYeoung8297/spring-roomescape-member) | [342](https://github.com/woowacourse/spring-roomescape-member/pull/342) · [446](https://github.com/woowacourse/spring-roomescape-member/pull/446) |
| 방탈출 인증과 인가 · 선택 미션 | [spring-roomescape-auth](https://github.com/ParkJiYeoung8297/spring-roomescape-auth) | [37](https://github.com/woowacourse/spring-roomescape-auth/pull/37) |
| 방탈출 예약 대기 · JDBC·JPA | [spring-roomescape-waiting](https://github.com/ParkJiYeoung8297/spring-roomescape-waiting) | [357](https://github.com/woowacourse/spring-roomescape-waiting/pull/357) · [510](https://github.com/woowacourse/spring-roomescape-waiting/pull/510) · [594](https://github.com/woowacourse/spring-roomescape-waiting/pull/594) |
| 방탈출 예약 외부 API 연동 | [spring-third-party-api](https://github.com/ParkJiYeoung8297/spring-third-party-api) | [676](https://github.com/woowacourse/spring-roomescape-waiting/pull/676) · [681](https://github.com/woowacourse/spring-roomescape-waiting/pull/681) · [698](https://github.com/woowacourse/spring-roomescape-waiting/pull/698) |
| Spring 학습 테스트 | [spring-learning-test](https://github.com/ParkJiYeoung8297/spring-learning-test) | — |


### 학습과 고민

- **Spring의 동작 원리**: Controller, Service, Repository, Bean, DI의 의미를 제 언어로 설명하는 연습을 했습니다.
- **계층별 검증과 예외 처리**: 입력 검증, 도메인 검증, DB 제약 조건의 역할을 구분하고 에러 응답을 설계했습니다.
- **시간을 다루는 테스트**: 현재 시간에 의존하는 예약 정책을 어떻게 검증하고 시간을 주입할지 고민했습니다.
- **예약과 대기의 모델링**: 예약 슬롯의 책임, 예약 상태와 생명주기, 대기 승인 흐름을 설계했습니다.
- **도메인과 동시성**: Service·DAO에 있던 책임을 도메인으로 옮기며 데이터 정합성과 동시성을 함께 고민했습니다.
- **외부 API 연동**: 결제 API 연동, 요청 제한, 외부 API의 429 응답과 재시도를 다뤘습니다.

## Level 3 : 팀 프로젝트

### RingOut

**RingOut은 Level 3·4·5에 걸쳐 진행한 팀 프로젝트입니다.**

- [팀 저장소](https://github.com/woowacourse-teams/2026-ringout)
- [백엔드 코드](https://github.com/woowacourse-teams/2026-ringout/tree/main/server)
- [모바일 클라이언트](https://github.com/woowacourse-teams/2026-ringout/tree/main/client)
- [직접 작성한 PR 모아보기](https://github.com/woowacourse-teams/2026-ringout/pulls?q=is%3Apr+author%3AParkJiYeoung8297)

알람과 목적지 도착을 다루는 서비스로, 백엔드와 Android·iOS 클라이언트를 함께 개발한 프로젝트입니다. Level 3에서 시작해 이어온 구현과 운영 과정을 이 섹션에 함께 정리합니다.

### RingOut 프로젝트 기록

레벨별 작업 시점은 별도로 확정하지 않고, 확인된 개인 PR을 주제별로 모았습니다.

| 주제 | 구현 내용 | 관련 PR |
| --- | --- | --- |
| 배포 환경 | Amazon Linux EC2에서 Spring 배포 지원 | [#636](https://github.com/woowacourse-teams/2026-ringout/pull/636) |
| 배포 자동화 | EC2 초기 설정 자동화와 Nginx 컨테이너화 | [#637](https://github.com/woowacourse-teams/2026-ringout/pull/637) |
| 배포 안정성 | 무중단 배포 중 Spring 메모리 사용량 제한 | [#638](https://github.com/woowacourse-teams/2026-ringout/pull/638) |
| 요청 크기 제한 | Nginx의 사진 업로드 용량 제한 | [#640](https://github.com/woowacourse-teams/2026-ringout/pull/640) |
| 인증 | Redis 기반 JWT 강제 폐기 | [#676](https://github.com/woowacourse-teams/2026-ringout/pull/676) |
| Redis 배포 | 토큰 폐기용 Redis 배포 구성과 네트워크 이름 고정 | [#677](https://github.com/woowacourse-teams/2026-ringout/pull/677) · [#678](https://github.com/woowacourse-teams/2026-ringout/pull/678) |
| 관리자 기능 | 개인 알람 기록 조회 API와 화면 | [#632](https://github.com/woowacourse-teams/2026-ringout/pull/632) · [#631](https://github.com/woowacourse-teams/2026-ringout/pull/631) |

#### 관련 글

- [[Ringout] 개발 서버 구축하기](https://velog.io/@wldud8297/Ringout%EA%B0%9C%EB%B0%9C-%EC%84%9C%EB%B2%84-%EA%B5%AC%EC%B6%95%ED%95%98%EA%B8%B0)
- [[Ringout] 안드로이드와 통신하여 소셜 로그인 구현하기](https://velog.io/@wldud8297/Ringout-%EC%95%88%EB%93%9C%EB%A1%9C%EC%9D%B4%EB%93%9C%EC%99%80-%ED%86%B5%EC%8B%A0%ED%95%98%EC%97%AC-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0)

#### 추가로 정리할 기록

- k6 부하 테스트와 헬스체크를 활용한 배포 중 다운타임 측정
- 알람 요청이 집중되는 상황의 트래픽·응답 시간·동시성 관찰
- 운영 중 마주친 문제와 개선 전후의 측정 결과
- 팀 협업 방식과 레벨별 회고

## Level 4 : 스프링 프레임워크 구현과 시스템 아키텍처 설계

프레임워크의 내부 동작을 직접 구현하고, 여러 인프라 구성 요소를 연결해 시스템 전체를 설계하는 두 가지 축으로 학습했습니다.

| 주요 학습 | 초점 |
| --- | --- |
| [만들면서 배우는 프레임워크](#만들면서-배우는-프레임워크) | HTTP 서버·MVC·JDBC·DI의 내부 동작과 추상화 |
| [시스템 아키텍처 설계](#시스템-아키텍처-설계) | 인프라 구성, 요청 흐름, 가용성·지연 시간·처리 용량 |

RingOut의 개발·운영 과정은 [프로젝트 기록](#ringout-프로젝트-기록)에 정리했습니다.

### 만들면서 배우는 프레임워크

HTTP 서버, MVC, JDBC와 DI를 구현·학습하며 프레임워크가 제공하는 기능의 원리를 살펴봤습니다.

#### 진행 미션과 학습

| 미션·학습 | 주요 내용 | Repository | Pull Request |
| --- | --- | --- | --- |
| HTTP 서버 구현 | 요청·응답 파싱, 로그인, 쿠키·세션, 스레드풀과 동시성 | [java-http](https://github.com/ParkJiYeoung8297/java-http) | [1189](https://github.com/woowacourse/java-http/pull/1189) · [1288](https://github.com/woowacourse/java-http/pull/1288) · [1373](https://github.com/woowacourse/java-http/pull/1373) · [1422](https://github.com/woowacourse/java-http/pull/1422) |
| MVC 프레임워크 구현 | Reflection, 핸들러 매핑·어댑터, JSP·JSON View, 점진적 리팩터링 | [java-mvc](https://github.com/ParkJiYeoung8297/java-mvc) | [1185](https://github.com/woowacourse/java-mvc/pull/1185) · [1239](https://github.com/woowacourse/java-mvc/pull/1239) · [1310](https://github.com/woowacourse/java-mvc/pull/1310) |
| JDBC 라이브러리 구현 | JdbcTemplate, RowMapper, 예외 변환, 트랜잭션과 동기화 | [java-jdbc](https://github.com/ParkJiYeoung8297/java-jdbc) | [1329](https://github.com/woowacourse/java-jdbc/pull/1329) · [1513](https://github.com/woowacourse/java-jdbc/pull/1513) · [1545](https://github.com/woowacourse/java-jdbc/pull/1545) · [1556](https://github.com/woowacourse/java-jdbc/pull/1556) |
| DI 컨테이너 학습 | IoC, Bean, 의존성, 스코프와 생명주기 | [java-di](https://github.com/ParkJiYeoung8297/java-di) | — |

#### 학습과 고민

- **HTTP 서버와 애플리케이션의 경계**: 요청 파싱, 응답 생성, Controller 매핑을 분리하고 서버가 애플리케이션의 구체적인 구현에 의존하지 않도록 개선했습니다.
- **동시성**: 스레드풀과 동시성 컬렉션을 적용하고, 세션 조회에서 여러 연산 사이에 발생할 수 있는 경쟁 조건을 고민했습니다.
- **점진적 리팩터링**: HandlerMapping과 HandlerAdapter로 기존 MVC와 어노테이션 기반 MVC를 통합하고 JSON 응답을 추가했습니다.
- **재사용 가능한 JDBC 추상화**: 연결·실행·자원 정리를 JdbcTemplate에 모으고, 결과 매핑을 RowMapper로 분리했습니다.
- **트랜잭션 경계**: 여러 DAO가 같은 연결을 사용하도록 만든 뒤, 연결 공유와 트랜잭션 처리를 비즈니스 로직에서 분리했습니다.

### 시스템 아키텍처 설계

**인프라 구성 요소의 역할과 연결 관계를 이해하고, 시스템 전체의 구조를 설계하는 학습입니다.**

`system-architecture` 웹 도구에서 구성 요소를 캔버스에 배치하고 연결하며 요청 흐름과 구조에 따른 특성을 탐색했습니다.

- **구성 요소의 역할**: DNS, 로드 밸런서, CDN, 애플리케이션 서버, 캐시, 데이터 저장소, 메시징과 모니터링 요소를 살펴봤습니다.
- **요청 흐름과 구조**: 노드와 연결로 구성 요소 사이의 관계를 표현하고 시스템의 요청 흐름을 시각화했습니다.
- **설계 관점 비교**: 구성 요소별 가용성, 지연 시간, 처리 용량을 바탕으로 구조에 따른 차이를 탐색했습니다.


## 기타 활동

해커톤, 가설 검증 프로젝트, 글쓰기와 회고는 [기타 활동 기록](docs/other-activities.md)에 정리했습니다.
