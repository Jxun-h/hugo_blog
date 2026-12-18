---
author: ["Jxun-h"]
title: "[Programmers] 이름에 el이 들어가는 동물 찾기 with MySQL"
date: "2026-12-18 15:31:35+09:00"
description: ""
summary: ""
tags: ["SQL", "String·Date", "프로그래머스"]
categories: ["SQL"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/59047" target="_blank">Programmers 59047 이름에 el이 들어가는 동물 찾기</a>

<br>

### 💡 조건

1. `ANIMAL_INS` 테이블에서 이름에 `'el'`(대소문자 구분 없음)이 들어가는 개(`ANIMAL_TYPE = 'Dog'`)의 `ANIMAL_ID`와 `NAME`을 조회해야 한다.
2. 결과는 이름 순으로 정렬하고, 이름이 같으면 아이디 순으로 정렬해야 한다.
3. **SQL 문자열 패턴 매칭 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| ANIMAL_ID | NAME |
| --- | --- |
| A355753 | Elijah |
| A382192 | Maxwell 2 |

<br>

### ⌨️ 문제 풀이

1. `ANIMAL_INS` 테이블에서 `animal_id`와 `name`을 조회한다.
2. `WHERE (name LIKE '%el%' OR name LIKE '%EL%') AND animal_type = 'Dog'` 조건으로 이름에 `el`이 포함된 개만 추출한다.
3. `ORDER BY name`으로 이름 오름차순 정렬한다.

<br>

### 🖥 소스 코드

```sql
select animal_id, name from animal_ins
where (name like '%el%' or name like '%EL%')  and animal_type = 'Dog'
order by name
```

<br>

### 💾 느낀점

`LIKE` 패턴 매칭과 `AND` 조건의 연산자 우선순위가 꼬이지 않도록 `OR` 조건을 괄호로 묶어 처리했다.
MySQL 기본 대소문자 비구분 설정 덕분에 통과했지만, 환경에 무관하게 안전하려면 `LOWER(name) LIKE '%el%'`을 쓰고 동명일 때의 보조 정렬 기준 `animal_id`도 `ORDER BY`에 함께 넣는 편이 더 정확했을 것이다.
조건문의 세부 정렬 요구사항을 끝까지 확인하는 습관이 중요하다고 느꼈다.
