---
author: ["Jxun-h"]
title: "[Programmers] 어린 동물 찾기 with MySQL"
date: "2026-12-18 15:21:20+09:00"
description: ""
summary: ""
tags: ["SQL", "SELECT", "프로그래머스"]
categories: ["SQL"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/59037" target="_blank">Programmers 59037 어린 동물 찾기</a>

<br>

### 💡 조건

1. 동물 보호소에 들어온 동물 정보를 담은 `ANIMAL_INS` 테이블이 주어진다.
2. `INTAKE_CONDITION`이 `'Aged'`가 아닌 젊은 동물의 아이디(`ANIMAL_ID`)와 이름(`NAME`)을 조회한다.
3. 결과는 아이디 순으로 조회한다.
4. **SQL SELECT 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| ANIMAL_ID | NAME |
| --- | --- |
| A365172 | Diablo |
| A367012 | Miller |
| A381217 | Cherokee |

<br>

### ⌨️ 문제 풀이

1. `SELECT ANIMAL_ID, NAME FROM ANIMAL_INS`로 아이디와 이름을 조회 대상으로 지정한다.
2. `WHERE NOT INTAKE_CONDITION = 'Aged'` 부정 조건절로 `'Aged'` 상태가 아닌 레코드만 필터링한다.

<br>

### 🖥 소스 코드

```sql
select ANIMAL_ID, NAME from ANIMAL_INS where not INTAKE_CONDITION = 'Aged'
```

<br>

### 💾 느낀점

`!=`나 `<>` 대신 `NOT INTAKE_CONDITION = 'Aged'` 형태로 부정 조건을 표현해 필터링했다.
이 문제 역시 결과 정렬 조건이 있으므로 `ORDER BY ANIMAL_ID`를 함께 작성해 두는 것이 더 명확할 것 같다.
