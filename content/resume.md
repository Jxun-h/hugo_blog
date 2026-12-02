---
title: "Resume"
url: "resume"
summary: "이력서"
ShowToc: true
TocOpen: false
---

# 안정적인 서비스 개발을 추구하는 <br> Backend Developer 조형준입니다.

---

## Work Experience

<!-- company start -->

### AiniNetworks

<!-- project start -->

|          |     |                                  |
| -------- | --- | -------------------------------- |
| period   |     | 24.05 - current                  |
| position |     | Back-end Engineer                |
| project  |     | 커머스 주문·물류 플랫폼 개발/운영 |

<details>
<summary style="font-size:75%;">자세히 보기</summary><br>

- **대용량 엑셀 다운로드 개선**
  - 조회 결과를 전부 메모리에 적재하던 방식을 POI SXSSF 스트리밍으로 전환
  - 다운로드 중복 API 호출 제거, 조회 쿼리 fetchSize 조정
  - 통합관리(주문/출고) 화면 전반에 적용

- **멀티 판매채널 주문·클레임 수집 연동**
  - 오픈마켓·자사몰 등 채널별 주문/클레임 수집 인터페이스 개발
  - Python(FastAPI) 수집기와 콜백 기반 비동기 연동 — 수집 완료 시점에 후속 처리로 이어지는 구조
  - 채널별 상이한 클레임 상태 체계를 내부 상태로 정규화

- **동시성 처리**
  - 송장 발번 동시 요청에 대한 lock 처리 적용 — 동일 대상에 번호가 중복 부여되는 문제 해소

- **물류센터 단위 권한 체계 적용**
  - 입고·재고·기초정보 전 메뉴의 그리드/조회에 물류센터 권한 분기 적용

- **배치 운영**
  - Quartz 클러스터 기반 스케줄러 운영, 처리 현황 모니터링 테이블 구성
  - B2B 주문·출고 관련 알림 메일 스케줄러 개발 및 조건 정비

- **레거시 현대화 (진행 중)**
  - Spring Boot 2.7 → 3.5, Java 17 → 21 상향
  - `javax` → `jakarta` 네임스페이스 전환, eGov 표준프레임워크 의존 제거, springdoc 2 전환
  - 연관 저장소 5개 동시 전환

- **Tech Stack**
  - Java 17 / 21
  - Spring Boot, MyBatis
  - MySQL, Oracle
  - Quartz
  - Python (FastAPI)
  - JSP, Maven, Linux

</details><br>

<!-- project end -->

### TAPartners

<!-- project start -->

|          |     |                            |
| -------- | --- | -------------------------- |
| period   |     | 24.01 - 24.02              |
| position |     | Back-end Engineer          |
| project  |     | 건설사업관리 플랫폼 고도화 |

<details>
<summary style="font-size:75%;">자세히 보기</summary><br>

- **건설사업관리 플랫폼 고도화**
  - 기획 중

- **Tech Stack** 
  - Vue3 
  - Java 
  - Oracle SQL
</details><br>

<!-- project end -->

|          |     |                                |
| -------- | --- | -----------------------------  |
| period   |     | 23.06 - 24.01                  |
| position |     | Back-end Engineer              |
| project  |     | 건설사업관리 플랫폼 구축/개발         |

<details>
<summary style="font-size:75%;">자세히 보기</summary><br>

- **건설사업관리 플랫폼 구축/개발**
  - Restful API 작성
  - 다국어 처리를 위한 Oracle Function 생성 및 Query 작성
  - 대용량 Excel Read & Upload 처리 개발
  - Spring JDBC Batch 적용
    > 약 80% 이상의 업로드 속도 개선
  - 공사 관련 청구/정산 프로세스 개발

- **Tech Stack** 
  - Vue3 
  - Java 
  - Oracle SQL
  - SAX Library
  - POI Excel Library

</details><br>


### Toogram Systems

|          |     |                                |
| -------- | --- | -----------------------------  |
| period   |     | 19.12 - 21.01                  |
| position |     | Python Back-end Engineer              |
| project  |     | 선박 자율운항 최적항로 알고리즘 구축/개발         |

<details>
<summary style="font-size:75%;">자세히 보기</summary><br>

- **선박 자율운항 최적항로 알고리즘 구축/개발**
  - 선박 데이터 전처리 및 가공
  - 선박 운항 데이터 전처리 및 가공
  - 선박 운항 항로 렌더링 처리
  - 그래프 탐색 알고리즘 기반 자율운항 항로 계산

- **Tech Stack** 
  - Django
  - PostgreSQl
  - Ubuntu
  - Python3
  - JavaScript

</details><br>

|          |     |                                |
| -------- | --- | -----------------------------  |
| period   |     | 19.07 - 20.01                  |
| position |     | Python Back-end Engineer              |
| project  |     | 선박 데이터 기반 이상탐지 알고리즘 개발 |

<details>
<summary style="font-size:75%;">자세히 보기</summary><br>

- **선박 데이터 기반 이상탐지 알고리즘 개발**
  - 선박 데이터 전처리
  - 마할라노비스 다구찌 기반 이상탐지 알고리즘 개발
  - 선박 데이터 시각화 개발
  - JS 기반 데이터 차트 오픈소스 라이브러리 적용 및 테스트

- **Tech Stack** 
  - Django
  - PostgreSQl
  - Ubuntu
  - Python3
  - JavaScript

</details><br>

---

## Other Experience

### Blog
<p style="font-size: 75%;">Author, Maintainer<br>21.08.28 - 현재</p>

비정기적으로 새롭게 배우고 공부한 내용 등을 글로 작성해 공유합니다.  
블로그는 현재 보고 계신 [Github Pages][2] 입니다.  
현재 블로그는 Hugo + github.io 를 사용해 구현했습니다.
<br><br>

### Internship

| 한이음 ICT 멘토링 |     |                                |
| -------- | --- | -----------------------------  |
| period   |     | 18.04 - 18.11                  |
| position |     | Intern             |
| project  |     | 생활 법령 정보제공 챗봇 서비스 개발    |

<details>
<summary style="font-size:75%;">자세히 보기</summary><br>

- **생활 법령 정보제공 챗봇 서비스 개발**
  - Soap API 를 사용해 공공데이터포털 크롤링
  - 자연어 처리에 사용할 형태소 분석기를 시스템에 import
  - 자연어 처리 Seq2Seq 연구 및 적용 테스트
  - 카카오톡 챗봇 서비스 API 연결 및 테스트

- **Tech Stack** 
  - Python
  - Django
  - Soap API
  - MySQL
  - Linux (Ubuntu)

</details><br>

| 씨에스리 ICT 인턴십 |     |                                |
| -------- | --- | -----------------------------  |
| period   |     | 18.03 - 18.06                  |
| position |     | Intern             |
| project  |     | 블럭코딩 데이터 분석툴(BigZami) 개발    |

<details>
<summary style="font-size:75%;">자세히 보기</summary><br>

- **블럭코딩 데이터 분석툴(BigZami) 개발**
  - Nexacro Flatform 기반 컴포넌트 개발 및 연결
  - SpringBoot 기반 Back-end 환경 구성
  - R - Java 언어 연동 및 Nexacro Flatform 연동 테스트
  - Plotly 오픈소스 라이브러리 적용 테스트

- **Tech Stack** 
  - Nexacro Flatform
  - Java
  - Spring Boot
  - OpenSource Library

</details><br>

| 씨에스리 ICT 인턴십 | | |
| -------- | --- | -----------------------------  |
| period   |     | 17.09 - 17.12|
| position |     | Intern |
| project  |     | IT 지식 제공 챗봇 개발 |

<details>
<summary style="font-size:75%;">자세히 보기</summary><br>

- **IT 지식 제공 챗봇 개발**
  - Django 기반 개발 서버 환경구축
  - 카카오톡 챗봇 서버와 Restful API 연동
  - 형태소 분석기 테스트 및 사용자 전용 단어 사전 구축
  - 자연어 처리 방법 연구 및 분석

- **Tech Stack** 
  - Django
  - Python2
  - Ubuntu
  - MySQL
  - Rest API

</details><br>

---

## Skills

### Overall.
- 안정적인 서비스 및 효율적인 구현을 좋아합니다.
- 최신 기술보다 상황에 따라 적절한 선택을 하는 것이 최적의 결과가 나온다고 믿습니다.
- 업무에 따라 능숙한 분야가 아니더라도 적극적으로 탐색해 최적의 결과를 낼 수 있도록 노력합니다.

### Communication.
- 직위 및 포지션에 관계없이 적극적인 의사소통을 시도합니다.
- 지적 겸손함을 유지하기 위해 노력합니다.

### Java / Spring.
- Java 17·21, Spring Boot 2.7 ~ 3.5 환경에서 커머스 주문·물류 서비스를 개발하고 운영합니다.
- MyBatis 기반 SQL 을 직접 작성하고 튜닝합니다. 쿼리와 화면, 배치가 한 벌로 움직이도록 함께 고칩니다.
- 레거시 버전 상향 경험이 있습니다. `javax` → `jakarta` 네임스페이스 전환과 표준프레임워크 의존 제거를 연관 저장소 전반에 걸쳐 진행했습니다.

### Database.
- MySQL 을 주로 쓰고, 외부 물류사 연동으로 Oracle 도 다룹니다.
- 실행 계획과 인덱스를 보고 느린 조회를 찾아 고칩니다.
- **대용량 조회는 메모리를 상수로 유지되게 설계합니다.** 전 행을 적재하던 엑셀 다운로드를 스트리밍 방식으로 바꾸고 fetch size 를 명시해 OOM 을 없앤 경험이 있습니다.

### 동시성 / 배치.
- 동시 요청이 같은 자원을 건드릴 때 생기는 문제를 다뤄 본 경험이 있습니다. 번호 채번이 중복되는 문제를 DB 락으로 해결했습니다.
- **유일성과 멱등성은 애플리케이션 조건문이 아니라 DB 제약으로 보장해야 한다**고 생각합니다. 조건문은 두 요청이 겹치는 순간 둘 다 통과시킵니다.
- Quartz 클러스터 기반 배치를 운영하고, 처리 현황을 남겨 실패를 추적할 수 있게 만듭니다.
- 같은 업무가 화면과 배치 두 경로로 들어오는 구조를 다뤄 봤습니다. 한쪽만 고치면 나머지가 옛 동작으로 남는다는 것을 압니다.

### 연동.
- 여러 판매채널의 주문·클레임 수집 인터페이스를 개발했습니다. 채널마다 다른 상태 체계를 내부 상태로 정규화하는 일을 합니다.
- 외부 호출에는 타임아웃과 재시도를 설계합니다. 외부가 느려질 때 우리 쪽 커넥션이 묶이지 않게 하는 것을 중요하게 봅니다.

### Python.
- 주문 수집기를 FastAPI 로 다루며, 콜백 기반 비동기 연동부를 개발했습니다.
- 이전 경력에서는 Django 로 데이터 전처리와 알고리즘 서비스를 개발했습니다.
- 반복되는 작업은 셸 스크립트로 자동화합니다.

---

## Education

### Woosuk Univ.
<p style="font-size: 75%;">정보보안학과<br>2012.03 - 2019.02<br>4.31 / 4.5</p>
정보보안학과에서 4년간 공부하며, 거의 모든 과목을 높은 성적으로 이수하였습니다.<br>
군대에 가기 전, 가고 싶은 곳에 지원하기 위한 준비를 위해 약 1년 간 휴학했습니다.

### certificate
|  |     |                                |
| -------- | --- | -----------------------------  |
| 정보처리기사   |     | 2018.08.17                 |
| 리눅스마스터 2급 |     | 2017.06.10             |

---

[2]: https://github.com/Jxun-h/jxun-h.github.io/