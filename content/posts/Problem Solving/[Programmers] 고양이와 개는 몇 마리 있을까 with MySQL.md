---
author: ["Jxun-h"]
title: "[Programmers] 고양이와 개는 몇 마리 있을까 with MySQL"
date: "2026-12-18 15:31:20+09:00"
description: ""
summary: ""
tags: ["SQL", "GROUP BY", "프로그래머스"]
categories: ["SQL"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/59040" target="_blank">Programmers 59040 고양이와 개는 몇 마리 있을까</a>

<br>

### 💡 조건

1. 동물 보호소 입소 테이블 `ANIMAL_INS`에서 고양이(`Cat`)와 개(`Dog`)가 각각 몇 마리인지 조회해야 한다.
2. 결과는 고양이를 개보다 먼저 출력해야 한다.
3. **SQL GROUP BY 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| ANIMAL_TYPE | count |
| --- | --- |
| Cat | 2 |
| Dog | 1 |

<br>

### ⌨️ 문제 풀이

1. `ANIMAL_INS` 테이블을 `GROUP BY ANIMAL_TYPE`으로 생물 종별 그룹화한다.
2. 각 그룹에 대해 `ANIMAL_TYPE`과 행 개수 `count(*)`를 조회한다.
3. `'Cat'`이 `'Dog'`보다 사전순으로 앞이므로 `ORDER BY ANIMAL_TYPE`으로 오름차순 정렬한다.

<br>

### 🖥 소스 코드

```sql
select ANIMAL_TYPE, count(*) from ANIMAL_INS group by ANIMAL_TYPE order by ANIMAL_TYPE
```

<br>

### 💾 느낀점

`GROUP BY`로 종별 개수를 묶고 `ORDER BY ANIMAL_TYPE`으로 정렬하면 알파벳 순서상 `Cat`이 `Dog`보다 먼저 나오게 된다.
만약 테이블에 다른 동물 종이 섞여 있었다면 `WHERE ANIMAL_TYPE IN ('Cat', 'Dog')` 조건을 추가해야 더 안전했을 것이다.
기본적인 그룹화와 정렬 순서를 연습하기 좋은 문제였다.
