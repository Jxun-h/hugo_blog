---
author: ["Jxun-h"]
title: "[Programmers] 동명 동물 수 찾기 with MySQL"
date: "2026-12-18 15:31:25+09:00"
description: ""
summary: ""
tags: ["SQL", "GROUP BY", "프로그래머스"]
categories: ["SQL"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/59041" target="_blank">Programmers 59041 동명 동물 수 찾기</a>

<br>

### 💡 조건

1. `ANIMAL_INS` 테이블에서 두 번 이상 쓰인 동물 이름과 해당 이름이 쓰인 횟수를 조회해야 한다.
2. 이름이 `NULL`인 동물은 집계에서 제외한다.
3. 결과는 이름(`NAME`) 순으로 오름차순 정렬해야 한다.
4. **SQL GROUP BY / HAVING 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| NAME | COUNT |
| --- | --- |
| Lucy | 3 |
| Raven | 2 |

<br>

### ⌨️ 문제 풀이

1. `WHERE NAME IS NOT NULL`로 이름이 없는 행을 먼저 제외한다.
2. `GROUP BY NAME`으로 이름별 그룹을 만들고, `HAVING count(NAME) > 1`로 2회 이상 등장한 이름만 걸러낸다.
3. `SELECT NAME, count(NAME) as 'COUNT'`로 이름과 횟수를 출력하고 `ORDER BY NAME`으로 이름순 정렬한다.

<br>

### 🖥 소스 코드

```sql
select NAME, count(NAME) as 'COUNT' from  ANIMAL_INS
where NAME is not null
group by NAME
having count(NAME) > 1
order by NAME
```

<br>

### 💾 느낀점

그룹화 전에 행을 거르는 `WHERE`와 그룹 집계 결과를 거르는 `HAVING`의 역할 차이를 분명히 구분해 써야 하는 문제였다.
`WHERE NAME IS NOT NULL`로 `NULL`을 미리 제거한 뒤 `GROUP BY`와 `HAVING count(NAME) > 1`을 적용하니 의도한 결과가 깔끔하게 나왔다.
정렬 조건인 `ORDER BY NAME`까지 빠뜨리지 않고 챙겼다.
