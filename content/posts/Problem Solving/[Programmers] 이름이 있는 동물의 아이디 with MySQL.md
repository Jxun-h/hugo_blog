---
author: ["Jxun-h"]
title: "[Programmers] 이름이 있는 동물의 아이디 with MySQL"
date: "2026-12-18 15:21:45+09:00"
description: ""
summary: ""
tags: ["SQL", "IS NULL", "프로그래머스"]
categories: ["SQL"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/59407" target="_blank">Programmers 59407 이름이 있는 동물의 아이디</a>

<br>

### 💡 조건

1. 동물 보호소에 들어온 동물 정보를 담은 `ANIMAL_INS` 테이블이 주어진다.
2. 이름이 있는(`NAME`이 `NULL`이 아닌) 동물의 `ANIMAL_ID`를 조회한다.
3. 결과는 `ANIMAL_ID` 오름차순으로 정렬한다.
4. **SQL IS NULL 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| ANIMAL_ID |
| --- |
| A465637 |
| A524634 |

<br>

### ⌨️ 문제 풀이

1. `SELECT animal_id FROM animal_ins`로 조회할 컬럼과 테이블을 지정한다.
2. `WHERE name IS NOT NULL` 조건절로 이름이 존재하는 행만 필터링한다.

<br>

### 🖥 소스 코드

```sql
select animal_id from animal_ins
where name is not null
```

<br>

### 💾 느낀점

`IS NOT NULL`을 사용해 `NULL`이 아닌 데이터만 걸러내는 기본 패턴을 연습했다.
오름차순 정렬 조건이 명시되어 있으므로 `ORDER BY animal_id`까지 명시적으로 추가하는 편이 더 정확할 것 같다.
