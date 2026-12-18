---
author: ["Jxun-h"]
title: "[Programmers] 보호소에서 중성화한 동물 with MySQL"
date: "2026-12-18 15:41:05+09:00"
description: ""
summary: ""
tags: ["SQL", "JOIN", "프로그래머스"]
categories: ["SQL"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/59045" target="_blank">Programmers 59045 보호소에서 중성화한 동물</a>

<br>

### 💡 조건

1. 보호소에 들어온 동물 정보 `ANIMAL_INS`와 입양 보낸 동물 정보 `ANIMAL_OUTS` 테이블이 주어진다.
2. 보호소에 들어올 당시(`SEX_UPON_INTAKE`)에는 중성화되지 않았으나(`Intact`), 나갈 당시(`SEX_UPON_OUTCOME`)에는 중성화된(`Spayed` 또는 `Neutered`) 동물의 `ANIMAL_ID`, `ANIMAL_TYPE`, `NAME`을 조회한다.
3. 결과는 `ANIMAL_ID` 순(오름차순)으로 정렬한다.
4. **SQL JOIN 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| ANIMAL_ID | ANIMAL_TYPE | NAME |
| --- | --- | --- |
| A382192 | Dog | Maxwell 2 |
| A410330 | Dog | Chewy |

<br>

### ⌨️ 문제 풀이

1. `animal_ins`와 `animal_outs`를 `animal_outs.animal_id = animal_ins.animal_id`로 `LEFT OUTER JOIN`한다.
2. `WHERE` 절에서 `animal_ins.sex_upon_intake LIKE '%Intact%'`로 입소 시 미중성화 상태였던 동물을 고르고, `AND NOT animal_outs.sex_upon_outcome LIKE '%Intact%'`로 출소 시 중성화 상태로 바뀐 행만 남긴다.
3. `animal_ins.animal_id`, `animal_ins.animal_type`, `animal_ins.name`을 선택하고 `ORDER BY animal_ins.animal_id`로 정렬한다.

```sql
where animal_ins.sex_upon_intake like '%Intact%'
  and not animal_outs.sex_upon_outcome like '%Intact%'
order by animal_ins.animal_id
```

<br>

### 🖥 소스 코드

```sql
select animal_ins.animal_id, animal_ins.animal_type, animal_ins.name from animal_ins
left outer join animal_outs
on animal_outs.animal_id = animal_ins.animal_id
where animal_ins.sex_upon_intake like '%Intact%' and not animal_outs.sex_upon_outcome like '%Intact%'
order by animal_ins.animal_id
```

<br>

### 💾 느낀점

입소 시와 출소 시의 중성화 상태 문자열을 `LIKE`와 `NOT LIKE` 조건으로 비교해 보호소에서 중성화 수술을 거친 동물을 추려냈다. `Spayed`와 `Neutered`를 각각 조건으로 나열하는 대신 `NOT ... LIKE '%Intact%'`로 묶으니 쿼리가 훨씬 간결했다.
