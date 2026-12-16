---
title: "조형준 · Backend Developer"
heroCaption: "Java · Spring · 커머스 주문/물류"
heroLead: "Java/Spring 기반 커머스 백엔드 개발자 조형준입니다. 주문·물류 시스템의 대용량 데이터 처리, 외부 연동 및 운영 안정성 문제를 분석하고 개선해 왔습니다."
heroButtons:
  - label: "Resume"
    url: "/resume/"
    style: "primary"
  - label: "Projects"
    url: "/projects/"
    style: "outline"
  - label: "GitHub"
    url: "https://github.com/Jxun-h"
    style: "outline"
---

<style>
.hm{text-align:left;margin-top:3rem}
.hm h2{font-size:1.35rem;font-weight:800;margin:0 0 .35rem;letter-spacing:-.01em}
.hm .hm-sub{font-size:.9rem;opacity:.6;margin:0 0 1.1rem;line-height:1.6}
.hm-grid{display:grid;gap:.75rem}
@media (min-width:640px){.hm-grid-2{grid-template-columns:1fr 1fr}}
.hm-card{display:block;padding:.95rem 1.05rem;border-radius:.6rem;text-decoration:none;color:inherit;
  border:1px solid rgba(128,128,128,.28);background:rgba(128,128,128,.05);transition:background .15s,border-color .15s}
a.hm-card:hover{background:rgba(128,128,128,.13);border-color:rgba(128,128,128,.5)}
.hm-card h3{font-size:1rem;font-weight:700;margin:0 0 .3rem;line-height:1.45}
.hm-card p{font-size:.88rem;opacity:.72;margin:0;line-height:1.6}
.hm-k{font-size:.74rem;font-weight:700;letter-spacing:.06em;text-transform:uppercase;opacity:.5;margin:0 0 .3rem}
.hm-list{list-style:none;padding:0;margin:0}
.hm-list li{padding:.55rem .1rem;border-bottom:1px solid rgba(128,128,128,.18);font-size:.92rem;line-height:1.6}
.hm-list li:last-child{border-bottom:0}
.hm-list a{font-weight:600;text-decoration:none;color:inherit}
.hm-list a:hover{text-decoration:underline}
.hm-list .hm-why{display:block;font-size:.84rem;opacity:.62;margin-top:.15rem}
.hm-note{font-size:.82rem;opacity:.55;margin:.85rem 0 0;line-height:1.65}
.hm-more{display:inline-block;margin-top:.9rem;font-size:.88rem;font-weight:600}
</style>

<section class="hm">
<h2>대표 성과</h2>
<p class="hm-sub">측정 조건과 범위를 함께 적습니다. 운영에서 실제로 잰 값과 공개 저장소에서 재현한 값을 구분합니다.</p>
<div class="hm-grid hm-grid-2">
  <div class="hm-card">
    <p class="hm-k">대용량 Import</p>
    <h3>Excel Import 44분 → 13초</h3>
    <p>전체 메모리 적재 + 건별 커밋을 SAX 스트리밍 파싱 + 배치 insert 로 전환. 건설 대금 지급·청구 업무의 대용량 Import 구간에서 측정한 값입니다.</p>
  </div>
  <div class="hm-card">
    <p class="hm-k">메모리 안정화</p>
    <h3>8~9만 건 엑셀 다운로드 OOM 해소</h3>
    <p>중복 조회 제거 · 스트리밍 적재 · 임계 초과 시 임시 파일 전환. 이후 공통 유틸로 표준화해 다른 리포트/다운로드에 재사용했습니다.</p>
  </div>
</div>
<p class="hm-note">위 두 값은 사내 운영 환경에서 측정한 것이라 측정 조건(데이터·하드웨어)을 그대로 공개하지 않습니다. 같은 구조를 공개 저장소에서 다시 만들어 잰 결과는 <a href="/projects/02-excel-download-oom/">대용량 다운로드 사례</a>에 적었습니다.</p>
</section>

<section class="hm">
<h2>대표 프로젝트</h2>
<p class="hm-sub">문제 → 원인 → 선택한 설계와 버린 대안 → 결과 → 남은 한계 순으로 정리했습니다.</p>
<div class="hm-grid hm-grid-2">
  <a class="hm-card" href="/projects/01-order-collection-cutoff/">
    <h3>01 · 주문 수집과 컷오프</h3>
    <p>판매채널 주문·클레임 수집을 v2 구조로 전환하고, 누락을 막는 소급 수집과 실패 알림을 표준화.</p>
  </a>
  <a class="hm-card" href="/projects/02-excel-download-oom/">
    <h3>02 · 대용량 엑셀 다운로드</h3>
    <p>8~9만 건에서 터지던 다운로드를 스트리밍·임시 파일 구조로 바꾸고 공통 유틸로 표준화.</p>
  </a>
  <a class="hm-card" href="/projects/03-external-warehouse/">
    <h3>03 · 외부 연동창고</h3>
    <p>창고 유형을 재정의하고 이동·입고·회수 API 와 부분수량·승인/취소 흐름을 신규 설계.</p>
  </a>
  <a class="hm-card" href="/projects/04-excel-import-performance/">
    <h3>04 · 대용량 Excel Import</h3>
    <p>메모리 적재·건별 커밋 구조를 SAX 파싱과 배치 저장으로 바꿔 44분을 13초로.</p>
  </a>
</div>
<a class="hm-more" href="/projects/">사례 전체 보기 →</a>
</section>

<section class="hm">
<h2>Engineering</h2>
<p class="hm-sub">운영에서 실제로 터진 문제를 일반화해 씁니다. 아래 세 편은 <a href="https://github.com/Jxun-h/engineering-notes">engineering-notes</a> 에 실행되는 재현 코드와 테스트가 함께 있습니다.</p>
<ul class="hm-list">
  <li><a href="/engineering/01-idempotent-retry/">멱등성 없는 재시도가 재고를 두 번 깎는다</a>
    <span class="hm-why">재현 코드 있음 — <code>idempotent-fulfillment</code> (JUnit 5 · H2, 테스트 3개)</span></li>
  <li><a href="/engineering/02-streaming-excel-export/">엑셀 한 번 내보내려다 서버가 죽는다</a>
    <span class="hm-why">재현 코드 있음 — <code>streaming-excel</code> (JUnit 5 · POI, 힙 사용량 비교)</span></li>
  <li><a href="/engineering/03-serial-number-contention/">같은 번호가 두 건에 찍히는 이유</a>
    <span class="hm-why">재현 코드 있음 — <code>serial-number</code> (JUnit 5 · H2, 테스트 4개)</span></li>
  <li><a href="/engineering/17-connection-per-iteration/">느린 건 네트워크가 아니라 루프였다</a>
    <span class="hm-why">외부 연동이 느릴 때 무엇이 느린지가 아니라 몇 번 하는지부터 센다</span></li>
  <li><a href="/engineering/19-two-stacks-one-state/">두 벌을 띄웠는데 공유하는 것이 있었다</a>
    <span class="hm-why">메이저 버전 병행 운영에서 프로세스 밖 공유 상태를 가르는 일</span></li>
</ul>
<a class="hm-more" href="/engineering/">기술 노트 전체 보기 →</a>
</section>
