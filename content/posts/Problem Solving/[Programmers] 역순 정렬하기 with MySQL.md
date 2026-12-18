---
author: ["Jxun-h"]
title: "[Programmers] 역순 정렬하기 with MySQL"
date: "2026-12-18 15:21:10+09:00"
description: ""
summary: ""
tags: ["SQL", "SELECT", "프로그래머스"]
categories: ["SQL"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/59035" target="_blank">Programmers 59035 역순 정렬하기</a>

<br>

### 💡 조건

1. 동물 보호소에 들어온 동물 정보를 담은 `ANIMAL_INS` 테이블이 주어진다.
2. 모든 동물의 이름(`NAME`)과 보호 시작일(`DATETIME`)을 조회한다.
3. 결과는 `ANIMAL_ID` 역순으로 정렬한다.
4. **SQL SELECT 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| NAME | DATETIME |
| --- | --- |
| Rocky | 2016-06-07 09:17:00 |
| Shelly | 2015-01-29 15:01:00 |
| Benji | 2016-04-19 13:28:00 |
| Jackie | 2016-01-03 16:25:00 |
| *Sam | 2016-03-13 11:17:00 |

<br>

### ⌨️ 문제 풀이

1. `SELECT NAME, DATETIME`으로 출력할 두 컬럼을 지정하고 `FROM ANIMAL_INS`로 테이블을 선택한다.
2. `ORDER BY ANIMAL_ID DESC`로 `ANIMAL_ID` 기준 내림차순 정렬한다.

<br>

### 🖥 소스 코드

```sql
select NAME, DATETIME from ANIMAL_INS order by ANIMAL_ID DESC
```

<br>

### 💾 느낀점

출력 컬럼에 포함되지 않은 `ANIMAL_ID`를 기준으로 `ORDER BY ... DESC` 정렬을 적용하는 기본 문법을 익혔다.
필요한 컬럼만 명시적으로 선택하는 습관을 들이기 좋은 연습 문제였다.
