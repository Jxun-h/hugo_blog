---
author: ["Jxun-h"]
title: "[Programmers] 상위 n개 레코드 with MySQL"
date: "2026-12-18 15:21:40+09:00"
description: ""
summary: ""
tags: ["SQL", "SELECT", "프로그래머스"]
categories: ["SQL"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/59405" target="_blank">Programmers 59405 상위 n개 레코드</a>

<br>

### 💡 조건

1. 동물 보호소에 들어온 동물 정보를 담은 `ANIMAL_INS` 테이블이 주어진다.
2. 보호소에 가장 먼저 들어온(`DATETIME`이 가장 빠른) 동물의 이름(`NAME`)을 조회한다.
3. 가장 먼저 들어온 동물은 한 마리인 경우만 테스트 케이스로 주어진다.
4. **SQL SELECT 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| NAME |
| --- |
| Jack |

<br>

### ⌨️ 문제 풀이

1. `SELECT NAME FROM ANIMAL_INS`로 동물의 이름 컬럼을 선택한다.
2. `ORDER BY DATETIME ASC`로 보호 시작일 기준 오름차순 정렬해 가장 이른 기록이 맨 앞에 오도록 한다.
3. `LIMIT 1`로 최상위 1건의 레코드만 추출한다.

<br>

### 🖥 소스 코드

```sql
select NAME from ANIMAL_INS order by DATETIME ASC limit 1
```

<br>

### 💾 느낀점

서브쿼리로 `MIN(DATETIME)`을 찾는 대신 `ORDER BY DATETIME ASC LIMIT 1`을 사용해 직관적으로 최상위 1건을 조회했다.
MySQL에서 상위 `N`개 레코드를 제한할 때 `LIMIT` 절이 매우 유용하다는 점을 확인했다.
