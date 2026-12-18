---
author: ["Jxun-h"]
title: "[Programmers] 최솟값 구하기 with MySQL"
date: "2026-12-18 15:31:15+09:00"
description: ""
summary: ""
tags: ["SQL", "SUM·MAX·MIN", "프로그래머스"]
categories: ["SQL"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/59038" target="_blank">Programmers 59038 최솟값 구하기</a>

<br>

### 💡 조건

1. 동물 보호소 입소 기록 테이블 `ANIMAL_INS`가 주어진다.
2. 보호소에 가장 먼저 들어온 동물의 입소 시각(`DATETIME`)을 조회해야 한다.
3. 출력 컬럼 이름은 예시의 `시간`과 일치하지 않아도 무방하다.
4. **SQL 집계 / 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| 시간 |
| --- |
| 2013-10-14 15:38:00 |

<br>

### ⌨️ 문제 풀이

1. `ANIMAL_INS` 테이블에서 `DATETIME` 컬럼을 선택하고 별칭 `'시간'`을 부여한다.
2. `ORDER BY DATETIME ASC`로 보호 시작일 오름차순 정렬을 수행한다.
3. `LIMIT 1`로 가장 이른 시각의 레코드 1건만 추출한다.

<br>

### 🖥 소스 코드

```sql
select DATETIME as '시간' from ANIMAL_INS order by DATETIME ASC limit 1
```

<br>

### 💾 느낀점

`MIN(DATETIME)` 집계 함수를 쓰는 방법도 있지만 `ORDER BY DATETIME ASC LIMIT 1`로 정렬 후 첫 행을 가져오는 방식으로도 같은 결과를 얻을 수 있었다.
날짜/시간 컬럼 역시 오름차순 정렬 시 가장 오래된 값이 맨 앞에 온다는 기본 성질을 확인했다.
단순한 조회 쿼리라 조건을 정확히 읽고 간결하게 작성하는 데 집중했다.
