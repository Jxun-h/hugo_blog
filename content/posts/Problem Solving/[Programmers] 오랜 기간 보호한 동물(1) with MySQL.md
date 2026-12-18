---
author: ["Jxun-h"]
title: "[Programmers] 오랜 기간 보호한 동물(1) with MySQL"
date: "2026-12-18 15:40:35+09:00"
description: ""
summary: ""
tags: ["SQL", "JOIN", "프로그래머스"]
categories: ["SQL"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/59044" target="_blank">Programmers 59044 오랜 기간 보호한 동물(1)</a>

<br>

### 💡 조건

1. 보호소에 들어온 동물 정보 `ANIMAL_INS`와 입양 보낸 동물 정보 `ANIMAL_OUTS` 테이블이 주어진다.
2. 아직 입양을 못 간 동물 중 보호소에 가장 오래 있었던 3마리의 `NAME`과 보호 시작일(`DATETIME`)을 조회한다(미입양 동물은 3마리 이상 존재한다).
3. 결과는 보호 시작일 순(오름차순)으로 정렬한다.
4. **SQL JOIN 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| NAME | DATETIME |
| --- | --- |
| Shelly | 2015-01-29 15:01:00 |
| Jackie | 2016-01-03 16:25:00 |
| Benji | 2016-04-19 13:28:00 |

<br>

### ⌨️ 문제 풀이

1. 보호소에 들어온 동물 중 미입양 동물을 찾아야 하므로 `animal_ins`를 기준으로 `animal_outs`를 `animal_id`로 `LEFT OUTER JOIN`한다.
2. `WHERE animal_outs.datetime IS NULL` 조건으로 입양 기록이 없는 동물만 걸러낸다.
3. `ORDER BY animal_ins.datetime`으로 보호 시작일이 이른 순서대로 정렬한 뒤 `LIMIT 3`으로 상위 3마리의 `animal_ins.name`, `animal_ins.datetime`을 조회한다.

```sql
where animal_outs.datetime is null
order by animal_ins.datetime
limit 3
```

<br>

### 🖥 소스 코드

```sql
select animal_ins.name, animal_ins.datetime from animal_ins
left outer join animal_outs
on animal_outs.animal_id = animal_ins.animal_id
where animal_outs.datetime is null
order by animal_ins.datetime
limit 3
```

<br>

### 💾 느낀점

`LEFT OUTER JOIN`으로 미입양 동물을 골라내고 `ORDER BY`와 `LIMIT 3`을 조합해 간단히 해결했다. `ANIMAL_INS`와 `ANIMAL_OUTS` 중 어느 쪽을 기준 테이블로 두어야 하는지만 명확히 잡으면 실수 없이 작성할 수 있는 문제였다.
