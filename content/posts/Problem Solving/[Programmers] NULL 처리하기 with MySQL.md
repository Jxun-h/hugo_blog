---
author: ["Jxun-h"]
title: "[Programmers] NULL 처리하기 with MySQL"
date: "2026-12-18 15:31:55+09:00"
description: ""
summary: ""
tags: ["SQL", "IS NULL", "프로그래머스"]
categories: ["SQL"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/59410" target="_blank">Programmers 59410 NULL 처리하기</a>

<br>

### 💡 조건

1. `ANIMAL_INS` 테이블에서 동물의 `ANIMAL_TYPE`, `NAME`, `SEX_UPON_INTAKE`를 아이디 순으로 조회해야 한다.
2. 이름이 `NULL`인 동물은 이름 자리에 `"No name"`으로 대체해 표시해야 한다.
3. **SQL NULL 처리 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| ANIMAL_TYPE | NAME | SEX_UPON_INTAKE |
| --- | --- | --- |
| Cat | Jewel | Spayed Female |
| Cat | Meo | Neutered Male |
| Dog | No name | Spayed Female |

<br>

### ⌨️ 문제 풀이

1. `SELECT animal_type, ifnull(name, 'No name'), sex_upon_intake FROM animal_ins`로 `name`이 `NULL`일 때 `'No name'`이 출력되도록 한다.
2. `ORDER BY animal_id`로 아이디 오름차순 정렬해 결과를 반환한다.

<br>

### 🖥 소스 코드

```sql
select animal_type, ifnull(name, 'No name'), sex_upon_intake from animal_ins
order by animal_id
```

<br>

### 💾 느낀점

MySQL의 `IFNULL` 함수를 사용하면 `CASE` 문보다 훨씬 간결하게 `NULL` 대체 값을 지정할 수 있었다.
표준 SQL 호환성이 필요할 때는 `COALESCE(name, 'No name')`로도 똑같이 작성할 수 있다는 점을 함께 떠올렸다.
정렬 기준인 `animal_id`가 조회 컬럼에는 없지만 `ORDER BY`에 그대로 사용할 수 있음을 확인했다.
