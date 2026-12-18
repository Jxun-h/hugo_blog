---
author: ["Jxun-h"]
title: "[Programmers] 입양 시각 구하기(1) with MySQL"
date: "2026-12-18 15:32:00+09:00"
description: ""
summary: ""
tags: ["SQL", "GROUP BY", "프로그래머스"]
categories: ["SQL"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/59412" target="_blank">Programmers 59412 입양 시각 구하기(1)</a>

<br>

### 💡 조건

1. 입양 기록 테이블 `ANIMAL_OUTS`에서 `09:00`부터 `19:59`까지 각 시간대별로 발생한 입양 건수를 조회해야 한다.
2. 결과는 시간대(`HOUR`) 순으로 오름차순 정렬해야 한다.
3. **SQL GROUP BY / 날짜 함수 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| HOUR | COUNT |
| --- | --- |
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

<br>

### ⌨️ 문제 풀이

1. `HOUR(DATETIME)` 함수로 입양 시각에서 시(hour) 값만 추출한다.
2. `WHERE HOUR(DATETIME) >= 9 AND HOUR(DATETIME) < 20`으로 9시부터 19시(19:59 포함) 범위의 레코드만 필터링한다.
3. `GROUP BY HOUR(DATETIME)`으로 시간대별 그룹을 묶어 `count(DATETIME)`을 `'COUNT'`로 집계하고 `ORDER BY HOUR(DATETIME)`으로 정렬한다.

<br>

### 🖥 소스 코드

```sql
select HOUR(DATETIME) AS 'HOUR', count(DATETIME) as 'COUNT' from ANIMAL_OUTS
where HOUR(DATETIME) >= 9 and HOUR(DATETIME) < 20
group by HOUR(DATETIME)
order by HOUR(DATETIME)
```

<br>

### 💾 느낀점

`DATETIME` 타입에서 시간대만 뽑아내기 위해 MySQL의 `HOUR()` 함수를 사용했고, 19:59까지 포함해야 하므로 `< 20` 조건으로 범위를 잡았다.
`WHERE`에서 먼저 대상 시간대를 걸러낸 뒤 `GROUP BY`와 `ORDER BY`를 적용하니 쿼리 구조가 명확해졌다.
날짜/시간 함수와 `GROUP BY`를 조합하는 전형적인 패턴을 익힐 수 있었다.
