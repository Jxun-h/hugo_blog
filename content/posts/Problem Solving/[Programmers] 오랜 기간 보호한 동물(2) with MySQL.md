---
author: ["Jxun-h"]
title: "[Programmers] 오랜 기간 보호한 동물(2) with MySQL"
date: "2026-12-18 15:40:40+09:00"
description: ""
summary: ""
tags: ["SQL", "String·Date", "프로그래머스"]
categories: ["SQL"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/59411" target="_blank">Programmers 59411 오랜 기간 보호한 동물(2)</a>

<br>

### 💡 조건

1. 보호소에 들어온 동물 정보 `ANIMAL_INS`와 입양 보낸 동물 정보 `ANIMAL_OUTS` 테이블이 주어진다.
2. 입양을 간 동물 중 보호 기간(입양일 - 보호 시작일)이 가장 길었던 동물 2마리의 `ANIMAL_ID`와 `NAME`을 조회한다(입양 간 동물은 2마리 이상 존재한다).
3. 결과는 보호 기간이 긴 순(내림차순)으로 정렬한다.
4. **SQL String·Date 및 JOIN 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| ANIMAL_ID | NAME |
| --- | --- |
| A362707 | Girly Girl |
| A370507 | Emily |

<br>

### ⌨️ 문제 풀이

1. `ANIMAL_INS`와 `ANIMAL_OUTS`를 `ANIMAL_INS.ANIMAL_ID = ANIMAL_OUTS.ANIMAL_ID`로 `LEFT OUTER JOIN`한 뒤 `WHERE ANIMAL_OUTS.datetime IS NOT NULL`로 입양 기록이 있는 동물만 추출한다.
2. `ORDER BY (ANIMAL_OUTS.datetime - ANIMAL_INS.datetime) DESC`로 입양일과 보호 시작일의 차이를 내림차순 정렬하고 `LIMIT 2`로 상위 2마리의 `animal_id`, `name`을 조회한다.

```sql
where ANIMAL_OUTS.datetime is not null
order by (ANIMAL_OUTS.datetime - ANIMAL_INS.datetime) desc
limit 2
```

<br>

### 🖥 소스 코드

```sql
select ANIMAL_INS.animal_id, ANIMAL_INS.name from ANIMAL_INS
left outer join ANIMAL_OUTS
on ANIMAL_INS.ANIMAL_ID = ANIMAL_OUTS.ANIMAL_ID
where ANIMAL_OUTS.datetime is not null
order by (ANIMAL_OUTS.datetime - ANIMAL_INS.datetime) desc
limit 2
```

<br>

### 💾 느낀점

두 테이블을 조인해 입양 간 동물의 보호 기간을 기준으로 상위 2건을 추려냈다. MySQL에서 `DATETIME`을 `-` 연산자로 직접 빼면 `YYYYMMDDHHMMSS` 형태 수치 차로 계산되어 월·연도 경계에서 오차가 생길 수 있으므로, 실무나 엄밀한 풀이에서는 `TIMESTAMPDIFF` 함수를 쓰는 편이 더 정확할 것 같다.
