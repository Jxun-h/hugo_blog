---
author: ["Jxun-h"]
title: "[Programmers] 이름이 없는 동물의 아이디 with MySQL"
date: "2026-12-18 15:21:25+09:00"
description: ""
summary: ""
tags: ["SQL", "IS NULL", "프로그래머스"]
categories: ["SQL"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/59039" target="_blank">Programmers 59039 이름이 없는 동물의 아이디</a>

<br>

### 💡 조건

1. 동물 보호소에 들어온 동물 정보를 담은 `ANIMAL_INS` 테이블이 주어진다.
2. 이름이 없는 채로 들어온(`NAME`이 `NULL`인) 동물의 `ANIMAL_ID`를 조회한다.
3. 결과는 `ANIMAL_ID` 오름차순으로 정렬한다.
4. **SQL IS NULL 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| ANIMAL_ID |
| --- |
| A368930 |

<br>

### ⌨️ 문제 풀이

1. `SELECT animal_id FROM animal_ins`로 조회할 컬럼과 테이블을 지정한다.
2. `WHERE name IS NULL`로 이름이 비어 있는(`NULL`) 행만 필터링한다.
3. `ORDER BY animal_id`로 아이디 기준 오름차순 정렬한다.

<br>

### 🖥 소스 코드

```sql
select animal_id from animal_ins
where name is null
order by animal_id
```

<br>

### 💾 느낀점

SQL에서 `NULL` 값은 `=` 비교가 아니라 `IS NULL` 연산자로 판별해야 한다는 기본 규칙을 확인한 문제였다.
`ORDER BY animal_id`까지 빠짐없이 작성해 요구사항을 깔끔하게 맞췄다.
