---
author: ["Jxun-h"]
title: "[Programmers] 중복 제거하기 with MySQL"
date: "2026-12-18 15:31:45+09:00"
description: ""
summary: ""
tags: ["SQL", "SUM·MAX·MIN", "프로그래머스"]
categories: ["SQL"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/59408" target="_blank">Programmers 59408 중복 제거하기</a>

<br>

### 💡 조건

1. `ANIMAL_INS` 테이블에 들어온 동물 이름의 개수를 조회해야 한다.
2. 이름이 `NULL`인 경우는 집계에서 제외하고, 중복되는 이름은 하나로 센다.
3. **SQL DISTINCT / 집계 함수 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| count |
| --- |
| 2 |

<br>

### ⌨️ 문제 풀이

1. `WHERE NOT NAME IS NULL`로 이름이 `NULL`인 행을 제외한다.
2. `SELECT count(DISTINCT NAME) FROM ANIMAL_INS`로 중복을 제거한 고유한 이름의 개수를 집계한다.

<br>

### 🖥 소스 코드

```sql
select count(DISTINCT NAME)  from ANIMAL_INS where not NAME is null
```

<br>

### 💾 느낀점

`COUNT` 안에 `DISTINCT`를 함께 넣어 중복된 이름을 하나로 묶어 셀 수 있었다.
사실 `COUNT(컬럼명)` 자체가 `NULL`을 제외하지만 `WHERE NOT NAME IS NULL`을 명시해 조건 의도를 분명히 드러냈다.
중복 제거와 `NULL` 처리가 결합된 기본 SQL 패턴을 익히기에 좋았다.
