---
author: ["Jxun-h"]
title: "[Programmers] 있었는데요 없었습니다 with MySQL"
date: "2026-12-18 15:40:30+09:00"
description: ""
summary: ""
tags: ["SQL", "JOIN", "프로그래머스"]
categories: ["SQL"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/59043" target="_blank">Programmers 59043 있었는데요 없었습니다</a>

<br>

### 💡 조건

1. 보호소에 들어온 동물 정보 `ANIMAL_INS`와 입양 보낸 동물 정보 `ANIMAL_OUTS` 테이블이 주어진다.
2. 보호 시작일(`ANIMAL_INS.DATETIME`)보다 입양일(`ANIMAL_OUTS.DATETIME`)이 더 빠른 동물의 `ANIMAL_ID`와 `NAME`을 조회한다.
3. 결과는 보호 시작일(`ANIMAL_INS.DATETIME`)이 빠른 순(오름차순)으로 정렬한다.
4. **SQL JOIN 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| ANIMAL_ID | NAME |
| --- | --- |
| A381217 | Cherokee |

<br>

### ⌨️ 문제 풀이

1. `animal_outs`와 `animal_ins`를 `animal_outs.animal_id = animal_ins.animal_id` 조건으로 `LEFT JOIN`한다.
2. `WHERE animal_outs.datetime < animal_ins.datetime`으로 입양일이 보호 시작일보다 빠른 행만 남긴다.
3. `animal_outs.animal_id`와 `animal_outs.name`을 선택하고 `ORDER BY animal_ins.datetime`으로 보호 시작일 오름차순 정렬한다.

```sql
where animal_outs.datetime < animal_ins.datetime
order by animal_ins.datetime
```

<br>

### 🖥 소스 코드

```sql
select animal_outs.animal_id, animal_outs.name from animal_outs
left join animal_ins
on animal_outs.animal_id = animal_ins.animal_id
where animal_outs.datetime < animal_ins.datetime
order by animal_ins.datetime
```

<br>

### 💾 느낀점

두 테이블의 `DATETIME` 컬럼을 조인 후 직접 비교해 잘못 입력된 레코드를 찾는 문제였다. 출력 컬럼과 정렬 기준 테이블(`animal_ins.datetime`)만 헷갈리지 않게 지정하면 깔끔하게 해결할 수 있었다.
