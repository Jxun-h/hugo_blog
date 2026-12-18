---
author: ["Jxun-h"]
title: "[Programmers] 여러 기준으로 정렬하기 with MySQL"
date: "2026-12-18 15:21:35+09:00"
description: ""
summary: ""
tags: ["SQL", "SELECT", "프로그래머스"]
categories: ["SQL"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/59404" target="_blank">Programmers 59404 여러 기준으로 정렬하기</a>

<br>

### 💡 조건

1. 동물 보호소에 들어온 동물 정보를 담은 `ANIMAL_INS` 테이블이 주어진다.
2. 모든 동물의 아이디(`ANIMAL_ID`), 이름(`NAME`), 보호 시작일(`DATETIME`)을 이름 순으로 조회한다.
3. 이름이 같은 동물 중에서는 보호를 나중에 시작한(`DATETIME`이 더 큰) 동물을 먼저 조회한다.
4. **SQL SELECT 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| ANIMAL_ID | NAME | DATETIME |
| --- | --- | --- |
| A350276 | Jewel | 2017-08-13 13:50:00 |
| A396810 | Raven | 2016-08-22 16:13:00 |
| A410668 | Raven | 2015-11-19 13:41:00 |
| A349996 | Sugar | 2018-01-22 14:32:00 |

<br>

### ⌨️ 문제 풀이

1. `SELECT ANIMAL_ID, NAME, DATETIME FROM ANIMAL_INS`로 세 컬럼을 조회한다.
2. `ORDER BY NAME, DATETIME DESC`로 1차 기준은 `NAME` 오름차순, 동명이인에 대한 2차 기준은 `DATETIME` 내림차순으로 정렬한다.

<br>

### 🖥 소스 코드

```sql
select ANIMAL_ID, NAME, DATETIME from ANIMAL_INS order by NAME, DATETIME DESC
```

<br>

### 💾 느낀점

`ORDER BY` 절에 쉼표로 여러 컬럼을 나열하고 컬럼마다 정렬 방향을 다르게 지정하는 다중 정렬 문법을 연습했다.
`NAME`은 기본값인 오름차순, `DATETIME`은 `DESC`를 붙여 문제의 우선순위 조건을 그대로 반영했다.
