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
블로그는 이전에 약 1년간 사용하던 [Tistory][1] 와 현재 보고 계신 [Github Pages][2]가 있습니다.  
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

### Server.
- 성능향상을 위한 리팩토링을 한 경험이 있습니다.
- Java SpringBoot 를 비롯해, Python Django 또한 지원이 가능합니다.
- 필요하다면 셸스크립트를 작성해 반복되는 업무를 자동화 가능합니다.

### Python.
- Python3 환경에 익숙하고 능숙합니다.
- 웹프레임워크를 필요에 따라 구분해 사용할 수 있으며, 공통 로직을 적절히 모듈화해 사용합니다.

### Java
- JDBC를 능숙하게 사용하고, 속도개선을 위해 캐싱이나 배치를 적절히 활용합니다.
- 불필요한 API 호출을 최대한 삼가하며, 합리적인 방식으로 서비스를 분리합니다.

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

[1]: https://dreamtreeits.tistory.com/
[2]: https://github.com/Jxun-h/jxun-h.github.io/