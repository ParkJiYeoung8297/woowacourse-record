<p align="center">
  <a href="assets/ringout-banner.png">
    <img src="assets/ringout-banner.png" alt="RingOut — 목적지에 도착해야 꺼지는 알람 앱" width="720">
  </a>
</p>

# RingOut

> **도착해야 꺼지는 알람** — 계획을 실제 행동으로 이어주는 알람 서비스

**RingOut은 사용자가 지정한 목적지에 도착해야 해제되는 알람 서비스입니다.** 목적지에 도착할 때까지 반복해서 알람을 울려, 계획이 실제 행동으로 이어지도록 돕습니다.

**2026.08–2026.11 · 우아한테크코스 Level 3·4·5 · 백엔드 3명, Android 2명**

<p>
  <a href="https://github.com/woowacourse-teams/2026-ringout" target="_blank" rel="noopener noreferrer"><strong>팀 GitHub ↗</strong></a>
  &nbsp;·&nbsp;
  <a href="https://www.ringout.my/" target="_blank" rel="noopener noreferrer"><strong>공식 사이트 ↗</strong></a>
</p>

<details>
<summary><strong>목차 펼쳐보기</strong></summary>

- [핵심 기능](#핵심-기능)
- [나의 역할과 기여](#나의-역할과-기여)
- [기술 스택](#기술-스택)
- [시스템 구조](#시스템-구조)
- [기술적 도전](#기술적-도전)
- [소프트 스킬](#소프트-스킬)
- [관련 기록](#관련-기록)
- [우아한형제들 전시회](#우아한형제들-전시회)
</details>

---

## 핵심 기능

> **알람 설정 → 알람과 함께 출발 → 목적지 도착 → 꾸준한 실천 기록**

| 기능 | 서비스에서 할 수 있는 일 |
| --- | --- |
| **알람 설정** | 일어날 시간과 반복 요일, 목적지, 반복 알람 간격을 정해 나에게 맞는 알람을 만듭니다. |
| **알람** | 설정한 시간에 알람이 울리고, 목적지에 도착할 때까지 반복해서 울려 다시 잠들지 않고 움직이도록 돕습니다. |
| **목적지 도착 판단** | 현재 위치를 확인해 지정한 목적지에 도착했는지 판단하고 알람을 해제합니다. |
| **데이터 동기화** | 휴대폰에 저장된 알람 설정과 활동 기록을 온라인 상태에서 서버에 반영합니다. |
| **푸시 알림** | 앱을 열어두지 않아도 서비스의 주요 소식을 알림으로 받아볼 수 있습니다. |
| **스트릭** | 목적지에 도착한 기록을 쌓아 씨앗을 나무로 키우며 꾸준히 실천하는 습관을 만들어갑니다. |

알람 실행과 도착 판단은 **서버 연결과 관계없이 모바일에서 동작**합니다.

<p align="center">
  <a href="assets/ringout-phones-transparent.png">
    <img src="assets/ringout-phones-transparent.png" alt="RingOut 앱 화면 예시 — 알람 생성, 알람 화면, 목적지 이동" width="560">
  </a>
</p>

### 도착을 쌓아 나무를 키우는 스트릭

목적지에 도착할 때마다 성장을 확인하고, 다음 목표까지 남은 횟수를 보며 실천을 이어갑니다.

<p align="center">
  <a href="assets/ringout-streak-phones.png">
    <img src="assets/ringout-streak-phones.png" alt="목적지 도착 후 스트릭 기록과 씨앗 성장 화면" width="370">
  </a>
</p>

<br>

---

## 나의 역할과 기여

전체 시스템은 팀이 함께 개발했으며, 아래는 제가 직접 구현하거나 공동 설계에 참여한 내용입니다.

| 영역 | 담당 내용 |
| --- | --- |
| **무중단 배포** | 포트 스위칭 기반 블루·그린 배포 도입, 배포 중 가용성 측정, 실패 시 기존 서비스 유지 검증 |
| **개발·운영 환경 통일** | 개발 서버 구축, 실행 구성과 배포 절차 통일, 설정·배포 파일의 Git 관리 |
| **관리자 기능** | 모임·멤버·알람·배포 이력 조회 API와 웹페이지, 세션 기반 인증·접근 제어 |
| **데이터 동기화** | 클라이언트 크루들과 아웃박스 패턴, 버전 비교, 멱등성을 고려한 동기화 방식 공동 설계 |
| **소셜 로그인** | 모바일 클라이언트와 연동하는 소셜 로그인 구현 |
| **소프트 스킬** | 가볍게 제안하고 가볍게 거절할 수 있는 논의 방식 제안 |

<br>

---

## 기술 스택

| 영역 | 사용 기술 |
| --- | --- |
| Backend | Java, Spring Boot, Spring Security, MySQL |
| Infrastructure | AWS EC2, S3, CloudFront, Docker Compose, Nginx |
| CI/CD | GitHub Actions, Docker Hub, self-hosted runner |
| Monitoring | Spring Boot Actuator, Prometheus, Grafana, Loki, Tempo, OpenTelemetry |
| Load Test | k6 |
| Admin Web | React, Vite, TypeScript |
| Mobile | Kotlin Multiplatform, Compose Multiplatform, Kotlin, Jetpack Compose, Swift, SwiftUI |

<br>

---

## 시스템 구조

### 인프라 구성

<p align="center">
  <a href="assets/system-architecture.png">
    <img src="assets/system-architecture.png" alt="RingOut 개발·운영 인프라 및 모니터링 구성" width="720">
  </a>
</p>

> 개발·운영 애플리케이션 서버 2대, 개발·운영 DB 서버 2대, 모니터링 서버 1대로 EC2 총 5대를 구성했습니다. 위 그림은 개발·운영에서 공통으로 사용하는 구조를 요약한 것입니다.

**알람 실행은 모바일에서, 데이터 동기화는 서버에서 처리합니다.** 서버는 Nginx를 통해 요청을 받아 MySQL에 저장하고, 이미지와 관리자 웹의 정적 리소스는 S3와 CloudFront로 제공합니다.

<br>

### CI/CD 배포 흐름

<p align="center">
  <a href="assets/cicd-pipeline.png">
    <img src="assets/cicd-pipeline.png" alt="GitHub Actions와 Docker Hub, self-hosted runner를 이용한 배포 흐름" width="640">
  </a>
</p>

GitHub Actions에서 이미지를 빌드해 Docker Hub에 올리고, EC2의 self-hosted runner가 `deploy.sh`를 실행합니다. 실행 구성은 Compose 파일로 관리하고 환경별 값은 `.env`로 분리했습니다.

<br>

---

## 기술적 도전

| 배포 가용성 | 운영 환경 검증 | 설정 관리 |
| :---: | :---: | :---: |
| **평균 약 38.05초 → 중단 미관측** | **실패 요청 0 / 601건** | **수정 지점 4곳 → 1곳** |
| 개발 환경 각 3회 비교 | 배포 중 외부 요청으로 확인 | 환경별 값은 `.env`로 분리 |

### 1. 무중단 배포: 배포할 때마다 끊기던 서버를 어떻게 유지할까?

> **문제**
>
> 기존 컨테이너를 종료하고 새 버전을 실행하는 동안 API 요청이 실패했습니다. 실제로 세 차례 측정했을 때 배포 중 평균 약 **38.05초의 중단**이 관측됐습니다.

#### 해결

**추가 인스턴스 비용 없이 적용할 수 있는 포트 스위칭 기반 블루·그린 배포**를 선택했습니다. 기존 EC2에서 Spring Boot와 Nginx를 Docker로 실행하는 구조를 활용했습니다.

<p align="center">
  <a href="assets/deployment-before-after.png">
    <img src="assets/deployment-before-after.png" alt="재생성 배포와 블루·그린 배포의 요청 처리 흐름 비교" width="660">
  </a>
</p>

1. **새 버전 준비** — 8081과 8082를 번갈아 사용해 기존 버전과 새 버전을 함께 실행합니다.
2. **상태 확인과 전환** — 새 버전의 헬스체크가 성공하면 트래픽을 전환합니다.
3. **실패 시 보호** — 헬스체크 실패 시 기존 서버를 유지하고, Nginx 설정 검사·리로드 실패 시 이전 설정으로 복구를 시도합니다.

#### 검증

외부 컴퓨터에서 배포 중에도 지속적으로 요청을 보내 실패 요청과 헬스체크 기반 중단 시간을 기록했습니다.

| 측정 조건 | 기존 방식 | 블루·그린 적용 후 |
| --- | ---: | ---: |
| 개발 환경 측정 횟수 | 3회 | 3회 |
| 회당 측정 시간 | 120초 | 120초 |
| 평균 관측 중단 시간 | 약 38.05초 | 0초 |
| 실패 요청 / 전체 요청 | 562 / 1,802건 | 0 / 1,802건 |

> **운영 환경 검증**
>
> 별도로 측정한 요청 **601건이 모두 성공**했고, 중단은 관측되지 않았습니다. 해당 측정 구간과 샘플링 조건에서의 결과입니다.

#### 실패 대응

배포 시작, 새 서버 준비, 트래픽 전환, 실패 감지, 복구 결과와 종료 시각을 기록했습니다. 실제로 새 버전의 헬스체크에 실패했을 때 기존 8081 서버가 유지되는 것을 확인했습니다.

배포 성공 후 발견되는 기능 오류는 자동 복구 대상에 포함하지 않았습니다. 새 버전 준비 실패 시 기존 서비스 유지와, 배포 완료 후 직전 버전으로 복원하는 절차는 구분했습니다.

<br>

### 2. 배포 환경 통일: 개발에서는 성공한 배포가 왜 운영에서는 실패할까?

> **문제**
>
> 개발에서 성공한 배포가 운영에서 실패하는 일이 두 차례 있었습니다. 비교 결과 실행 구성과 배포 방식이 달랐고, 서버에서 직접 수정한 배포 파일에는 변경 이력도 남지 않았습니다.

<p align="center">
  <a href="assets/configuration-before-after.png">
    <img src="assets/configuration-before-after.png" alt="개발·운영 설정 관리 개선 전후 — 실행 구성의 Git 관리와 환경변수 분리" width="660">
  </a>
</p>

#### 해결

- CI에서 빌드한 같은 Docker 이미지를 두 환경에서 Docker Compose로 실행하도록 맞췄습니다.
- Compose 파일과 `deploy.sh`를 Git으로 관리하고, 환경마다 다른 값은 `.env`로 분리했습니다.
- 하나의 CD 워크플로에서 각 EC2의 self-hosted runner가 공통 배포 스크립트를 실행하도록 통합했습니다.

> **결과**
>
> 환경 설정을 변경할 때 수정할 곳이 **네 곳에서 `.env` 한 곳으로 줄었고**, 실행·배포 파일의 변경 이력을 추적할 수 있게 됐습니다.

<br>

### 3. 데이터 동기화: 오프라인에서 쌓인 변경을 서버에 어떻게 일관되게 반영할까?

> **문제**
>
> 알람은 로컬에서 계속 동작하므로, 오프라인 상태에서 발생한 변경을 서버에 반영해야 합니다. 전송에 실패한 요청을 재시도하면 같은 요청이 여러 번 도착하거나, 이전 설정이 최신 설정보다 늦게 도착할 수 있습니다.

#### 공동 설계

| 상황 | 처리 방향 |
| --- | --- |
| 전송 실패 | 클라이언트 아웃박스에 작업을 보관하고 재전송 |
| 설정 변경 순서 역전 | 서버에서 버전을 비교해 최신 설정만 반영 |
| 알람 기록 중복 전송 | 클라이언트와 식별 기준을 맞추고 upsert로 멱등하게 처리 |

클라이언트 크루들과 요청을 다시 보내는 방식뿐 아니라 중복과 순서 역전 시 서버의 처리 기준까지 함께 정했습니다.

<br>

---

## 소프트 스킬

### 가볍게 제안하고 가볍게 거절하기

> **완성된 의견만 공유하면, 제안도 거절도 무거워집니다.**

오래 고민한 뒤 의견을 내다 보니 거절하기도 어려워진다는 관찰을 공유하고, “가볍게 제안하고 가볍게 거절하자”는 방식을 제안했습니다. 처음에는 거절당한 사람이 상처받을 수 있다는 우려가 있었습니다.

교육에서 배운 **관찰·행동·거절할 수 있는 부분으로 나눠 말하기**를 적용했습니다.

- **관찰**: 오래 고민한 의견일수록 서로 거절하기 어려웠습니다.
- **제안**: 하루 이상 혼자 고민한 내용은 미완성 상태라도 먼저 공유하자고 했습니다.
- **시도**: 2주간 실험한 뒤 유지 여부를 함께 결정하자고 했습니다.

> **피드백** — 팀원들에게 솔직하게 의견을 내기 쉬워졌다는 피드백을 받았습니다.

<br>

---

## 관련 기록

### 📝 블로그

<table>
  <tr>
    <td width="520" valign="middle">
      <a href="https://velog.io/@wldud8297/Ringout개발-서버-구축하기"><strong>개발 서버 구축하기</strong></a><br>
      개발·운영 실행 구성과 배포 절차를 통일한 과정<br><br>
      <sub>velog.io · RingOut</sub>
    </td>
    <td width="220" align="center" valign="middle">
      <a href="https://velog.io/@wldud8297/Ringout개발-서버-구축하기"><img src="assets/cicd-pipeline.png" alt="개발·운영 배포 흐름" width="210"></a>
    </td>
  </tr>
  <tr>
    <td width="520" valign="middle">
      <a href="https://velog.io/@wldud8297/Ringout-안드로이드와-통신하여-소셜-로그인-구현하기"><strong>안드로이드와 통신하여 소셜 로그인 구현하기</strong></a><br>
      모바일 클라이언트와 연동하는 소셜 로그인 구현 과정<br><br>
      <sub>velog.io · RingOut</sub>
    </td>
    <td width="220" align="center" valign="middle">
      <a href="https://velog.io/@wldud8297/Ringout-안드로이드와-통신하여-소셜-로그인-구현하기"><img src="assets/ringout-phones-transparent.png" alt="RingOut 모바일 화면" width="210"></a>
    </td>
  </tr>
  <tr>
    <td width="520" valign="middle">
      <a href="https://velog.io/@wldud8297/Ringout-%EA%B4%80%EB%A6%AC%EC%9E%90%EC%9A%A9-%ED%8E%98%EC%9D%B4%EC%A7%80"><strong>관리자용 페이지</strong></a><br>
      모임·알람·배포 기록을 직접 확인하는 관리자 기능 구현 과정<br><br>
      <sub>velog.io · RingOut</sub>
    </td>
    <td width="220" align="center" valign="middle">
      <a href="https://velog.io/@wldud8297/Ringout-%EA%B4%80%EB%A6%AC%EC%9E%90%EC%9A%A9-%ED%8E%98%EC%9D%B4%EC%A7%80"><img src="assets/ringout-banner.png" alt="RingOut 서비스 소개" width="210"></a>
    </td>
  </tr>
</table>

<br>

---

## 우아한형제들 전시회

**우아한형제들 전시회 팀으로 선정되어 RingOut을 소개했습니다.** 전시회 현장 사진과 서비스 소개 포스터입니다.

### 전시회 현장

<p align="center">
  <img src="assets/exhibition/exhibition-slideshow.gif" alt="전시회 현장 사진 4장이 순서 표시와 함께 자동으로 넘어가는 슬라이드" width="640">
</p>

<details>
<summary><strong>사진 4장 한 번에 보기</strong></summary>

<table>
  <tr>
    <td align="center">
      <a href="assets/exhibition/exhibition-03-mosaic.png"><img src="assets/exhibition/exhibition-03-mosaic.png" alt="데모데이 입구 안내" height="180"></a><br>
      <sub>데모데이 입구 안내</sub>
    </td>
    <td align="center">
      <a href="assets/exhibition/exhibition-04-mosaic.png"><img src="assets/exhibition/exhibition-04-mosaic.png" alt="RingOut 대형 전시 화면" height="180"></a><br>
      <sub>RingOut 대형 전시 화면</sub>
    </td>
    <td align="center">
      <a href="assets/exhibition/exhibition-01-mosaic.png"><img src="assets/exhibition/exhibition-01-mosaic.png" alt="서비스 시연 부스" height="180"></a><br>
      <sub>서비스 시연 부스</sub>
    </td>
    <td align="center">
      <a href="assets/exhibition/exhibition-02-mosaic.png"><img src="assets/exhibition/exhibition-02-mosaic.png" alt="체험과 피드백 테이블" height="180"></a><br>
      <sub>체험과 피드백 테이블</sub>
    </td>
  </tr>
</table>

</details>

<br>

<details>
<summary><strong>📋 서비스 소개와 사용 방법 포스터 펼쳐보기</strong></summary>

<br>

<a href="assets/ringout-poster-hq.png">
  <img src="assets/ringout-poster-hq.png" alt="RingOut 서비스 소개, 알람 생성부터 목적지 도착까지의 사용 방법과 기술적 도전을 정리한 포스터" width="480">
</a>


</details>
