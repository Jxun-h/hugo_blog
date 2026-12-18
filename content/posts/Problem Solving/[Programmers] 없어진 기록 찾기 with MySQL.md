---
author: ["Jxun-h"]
title: "[Programmers] 없어진 기록 찾기 with MySQL"
date: "2026-12-18 15:40:25+09:00"
description: ""
summary: ""
tags: ["SQL", "JOIN", "프로그래머스"]
categories: ["SQL"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/59042" target="_blank">Programmers 59042 없어진 기록 찾기</a>

<br>

### 💡 조건

1. 보호소에 들어온 동물 정보 테이블 `ANIMAL_INS`와 입양 보낸 동물 정보 테이블 `ANIMAL_OUTS`가 주어진다.
2. 입양 간 기록(`ANIMAL_OUTS`)은 있지만 보호소에 들어온 기록(`ANIMAL_INS`)이 없는 동물의 `ANIMAL_ID`와 `NAME`을 조회한다.
3. 결과는 `ANIMAL_ID` 오름차순으로 정렬한다.
4. **SQL JOIN 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| ANIMAL_ID | NAME |
| --- | --- |
| A349733 | Allie |
| A349990 | Spice |

<br>

### ⌨️ 문제 풀이

1. 입양 기록이 기준이므로 `animal_outs`를 기준으로 `animal_ins`를 `animal_id` 컬럼으로 `LEFT JOIN`한다.
2. `WHERE animal_ins.animal_id IS NULL` 조건을 걸어 `animal_ins`에 매칭되는 행이 없는(입소 기록이 유실된) 동물만 필터링한다.
3. `SELECT` 절에서 `animal_outs.ANIMAL_ID`, `animal_outs.NAME`을 조회하고 `ORDER BY` 절을 작성해 결과를 반환한다.

```sql
from animal_outs
left join animal_ins
on animal_ins.animal_id = animal_outs.animal_id
where animal_ins.animal_id is null
```

<br>

### 🖥 소스 코드

```sql
select animal_outs.ANIMAL_ID, animal_outs.NAME from animal_outs
left join animal_ins
on animal_ins.animal_id = animal_outs.animal_id
where animal_ins.animal_id is null
order by animal_ins.animal_id
```

<br>

### 💾 느낀점

차집합에 해당하는 데이터를 `LEFT JOIN`과 `IS NULL` 조건으로 추출하는 전형적인 패턴으로 풀었다. 작성한 쿼리의 `ORDER BY` 절에 `animal_ins.animal_id`를 적었는데 해당 컬럼은 `WHERE` 조건상 모두 `NULL`이므로 `animal_outs.animal_id`로 정렬하는 것이 정확하다는 점을 되짚어볼 수 있었다.
