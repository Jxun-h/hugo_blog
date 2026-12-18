---
author: ["Jxun-h"]
title: "[Programmers] 모든 레코드 조회하기 with MySQL"
date: "2026-12-18 15:21:05+09:00"
description: ""
summary: ""
tags: ["SQL", "SELECT", "프로그래머스"]
categories: ["SQL"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/59034" target="_blank">Programmers 59034 모든 레코드 조회하기</a>

<br>

### 💡 조건

1. 동물 보호소에 들어온 동물 정보를 담은 `ANIMAL_INS` 테이블이 주어진다.
2. 보호소에 들어온 모든 동물의 정보를 `ANIMAL_ID` 순으로 조회한다.
3. **SQL SELECT 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| ANIMAL_ID | ANIMAL_TYPE | DATETIME | INTAKE_CONDITION | NAME | SEX_UPON_INTAKE |
| --- | --- | --- | --- | --- | --- |
| A349996 | Cat | 2018-01-22 14:32:00 | Normal | Sugar | Neutered Male |
| A350276 | Cat | 2017-08-13 13:50:00 | Normal | Jewel | Spayed Female |
| A350375 | Cat | 2017-03-06 15:01:00 | Normal | Meo | Neutered Male |
| A352555 | Dog | 2014-08-08 04:20:00 | Normal | Harley | Spayed Female |

<br>

### ⌨️ 문제 풀이

1. `SELECT *`로 `ANIMAL_INS` 테이블의 모든 컬럼을 조회한다.
2. `FROM ANIMAL_INS`로 대상 테이블을 지정해 전체 레코드를 반환한다.

<br>

### 🖥 소스 코드

```sql
select * from ANIMAL_INS
```

<br>

### 💾 느낀점

가장 기초적인 전체 컬럼 조회 쿼리인 `SELECT * FROM ANIMAL_INS`로 해결했다.
문제에서 `ANIMAL_ID` 순 정렬을 명시하고 있으므로 `ORDER BY ANIMAL_ID`까지 명시적으로 붙여 두는 편이 훨씬 안전할 것 같다.
