---
author: ["Jxun-h"]
title: "[Programmers] 최댓값 구하기 with MySQL"
date: "2026-12-18 15:21:50+09:00"
description: ""
summary: ""
tags: ["SQL", "SUM·MAX·MIN", "프로그래머스"]
categories: ["SQL"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/59415" target="_blank">Programmers 59415 최댓값 구하기</a>

<br>

### 💡 조건

1. 동물 보호소에 들어온 동물 정보를 담은 `ANIMAL_INS` 테이블이 주어진다.
2. 가장 최근에 들어온 동물의 보호 시작일(`DATETIME`)을 조회한다.
3. 출력 컬럼 이름(예시의 `시간`)은 일치하지 않아도 된다.
4. **SQL SUM·MAX·MIN 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| 시간 |
| --- |
| 2013-11-18 17:03:00 |

<br>

### ⌨️ 문제 풀이

1. `SELECT DATETIME AS '시간' FROM ANIMAL_INS`로 보호 시작일 컬럼을 조회하며 예시와 맞추어 별칭 `'시간'`을 부여한다.
2. `ORDER BY DATETIME DESC LIMIT 1`로 가장 최신 날짜가 맨 위에 오도록 내림차순 정렬한 뒤 1건만 반환한다.

<br>

### 🖥 소스 코드

```sql
select DATETIME as '시간' from ANIMAL_INS order by DATETIME DESC limit 1
```

<br>

### 💾 느낀점

집계 함수 `MAX(DATETIME)` 대신 `ORDER BY DATETIME DESC LIMIT 1`으로 최댓값을 구했다.
단일 최댓값만 필요할 때는 `SELECT MAX(DATETIME)`을 쓰는 편이 의도가 더 직접적으로 드러나고 간결할 것 같다.
