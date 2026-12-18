---
author: ["Jxun-h"]
title: "[Programmers] 아픈 동물 찾기 with MySQL"
date: "2026-12-18 15:21:15+09:00"
description: ""
summary: ""
tags: ["SQL", "SELECT", "프로그래머스"]
categories: ["SQL"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/59036" target="_blank">Programmers 59036 아픈 동물 찾기</a>

<br>

### 💡 조건

1. 동물 보호소에 들어온 동물 정보를 담은 `ANIMAL_INS` 테이블이 주어진다.
2. 보호 시작 시 상태(`INTAKE_CONDITION`)가 `'Sick'`인 아픈 동물의 아이디(`ANIMAL_ID`)와 이름(`NAME`)을 조회한다.
3. 결과는 아이디 순으로 조회한다.
4. **SQL SELECT 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| ANIMAL_ID | NAME |
| --- | --- |
| A367012 | Miller |
| A381217 | Cherokee |

<br>

### ⌨️ 문제 풀이

1. `SELECT ANIMAL_ID, NAME FROM ANIMAL_INS`로 아이디와 이름 컬럼을 조회 대상으로 지정한다.
2. `WHERE INTAKE_CONDITION = 'Sick'` 조건절로 상태가 `'Sick'`인 레코드만 필터링한다.

<br>

### 🖥 소스 코드

```sql
select ANIMAL_ID, NAME from ANIMAL_INS where INTAKE_CONDITION = 'Sick'
```

<br>

### 💾 느낀점

`WHERE` 절의 문자열 동등 비교를 통해 특정 조건에 맞는 행만 걸러내는 쿼리를 작성했다.
제출 코드에서는 `ORDER BY ANIMAL_ID`를 생략했는데, 정렬 요구사항이 있는 문제에서는 항상 명시해 주는 습관을 가져야겠다.
