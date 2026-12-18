---
author: ["Jxun-h"]
title: "[Programmers] 동물 수 구하기 with MySQL"
date: "2026-12-18 15:31:40+09:00"
description: ""
summary: ""
tags: ["SQL", "SUM·MAX·MIN", "프로그래머스"]
categories: ["SQL"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/59406" target="_blank">Programmers 59406 동물 수 구하기</a>

<br>

### 💡 조건

1. `ANIMAL_INS` 테이블에 보호소로 들어온 동물이 총 몇 마리인지 조회해야 한다.
2. 출력 컬럼 이름은 예시의 `count`와 달라도 무방하다.
3. **SQL 집계 함수 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| count |
| --- |
| 4 |

<br>

### ⌨️ 문제 풀이

1. `SELECT count(*) FROM ANIMAL_INS`로 테이블의 전체 행 수를 집계하여 반환한다.

<br>

### 🖥 소스 코드

```sql
select count(*) from ANIMAL_INS
```

<br>

### 💾 느낀점

`ANIMAL_INS` 테이블의 각 행이 동물 한 마리에 해당하므로 `COUNT(*)` 한 줄로 전체 마릿수를 바로 구할 수 있었다.
특정 컬럼에 `NULL`이 섞여 있을 수 있는 경우와 달리 전체 레코드 수를 세는 문제라 `COUNT(*)`를 쓰는 것이 가장 안전하다.
기본 집계 함수 문법을 확인하는 가벼운 문제였다.
