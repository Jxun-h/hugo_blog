---
author: ["Jxun-h"]
title: "[Programmers] 입양 시각 구하기(2) with MySQL"
date: "2026-12-18 15:41:10+09:00"
description: ""
summary: ""
tags: ["SQL", "GROUP BY", "프로그래머스"]
categories: ["SQL"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/59413" target="_blank">Programmers 59413 입양 시각 구하기(2)</a>

<br>

### 💡 조건

1. 입양 보낸 동물 정보 테이블 `ANIMAL_OUTS`가 주어진다.
2. `0`시부터 `23`시까지 각 시간대별로 입양이 몇 건 발생했는지 `HOUR`, `COUNT` 컬럼으로 조회하며, 입양 기록이 없는 시간대도 `0`건으로 표시해야 한다.
3. 결과는 시간대(`HOUR`) 순으로 정렬한다.
4. **SQL GROUP BY 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| HOUR | COUNT |
| --- | --- |
| 0 | 0 |
| 1 | 0 |
| 2 | 0 |
| 3 | 0 |
| 4 | 0 |
| 5 | 0 |
| 6 | 0 |
| 7 | 3 |
| 8 | 1 |
| 9 | 1 |
| 10 | 2 |
| 11 | 13 |
| 12 | 10 |
| 13 | 14 |
| 14 | 9 |
| 15 | 7 |
| 16 | 10 |
| 17 | 12 |
| 18 | 16 |
| 19 | 2 |
| 20 | 0 |
| 21 | 0 |
| 22 | 0 |
| 23 | 0 |

<br>

### ⌨️ 문제 풀이

1. 테이블에 존재하지 않는 `0`~`23`시 시간대 행을 만들어내기 위해 사용자 정의 변수 `set @hour := -1;`을 초기화한다.
2. `SELECT` 절에서 `(@hour := @hour + 1) as 'HOUR'`로 행마다 시간을 `0`부터 `1`씩 증가시키며, 상관 서브쿼리 `(select count(hour(datetime)) from animal_outs where @hour = hour(datetime)) as 'COUNT'`로 해당 시각의 입양 건수를 집계한다.
3. `FROM animal_outs`에 `WHERE @hour < 23` 조건과 `GROUP BY @hour`를 적용해 `0`시부터 `23`시까지 각 시간대의 건수를 출력한다.

```sql
set @hour := -1;

select (@hour := @hour + 1) as 'HOUR',
(
    select count(hour(datetime))
    from animal_outs
    where @hour = hour(datetime)
) as 'COUNT'
from animal_outs
where @hour < 23
group by @hour
```

<br>

### 🖥 소스 코드

```sql
set @hour := -1;

select (@hour := @hour + 1) as 'HOUR', 
(
    select count(hour(datetime)) 
    from animal_outs
    where @hour = hour(datetime)
) as 'COUNT'

from animal_outs
where @hour < 23
group by @hour
```

<br>

### 💾 느낀점

일반 `GROUP BY HOUR(DATETIME)`만으로는 입양 건수가 `0`인 시간대가 누락되므로 MySQL 사용자 정의 변수 `@hour`를 활용해 `0`~`23`시를 생성하는 방식으로 풀었다. 다만 `SELECT` 절에서 변경하는 변수로 `GROUP BY`를 거는 패턴은 MySQL 버전에 따라 평가 순서에 주의가 필요하므로, 재귀 CTE(`WITH RECURSIVE`)로 시간 테이블을 만들어 조인하는 방법도 함께 익혀두면 좋을 것 같다.
