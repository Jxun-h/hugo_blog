---
author: ["Jxun-h"]
title: "[Programmers] 루시와 엘라 찾기 with MySQL"
date: "2026-12-18 15:31:30+09:00"
description: ""
summary: ""
tags: ["SQL", "String·Date", "프로그래머스"]
categories: ["SQL"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/59046" target="_blank">Programmers 59046 루시와 엘라 찾기</a>

<br>

### 💡 조건

1. `ANIMAL_INS` 테이블에서 이름이 `Lucy`, `Ella`, `Pickle`, `Rogan`, `Sabrina`, `Mitty` 중 하나인 동물을 찾는다.
2. 해당 동물의 `ANIMAL_ID`, `NAME`, `SEX_UPON_INTAKE`를 조회해야 한다.
3. 결과는 아이디(`ANIMAL_ID`) 순으로 정렬해야 한다.
4. **SQL 문자열 조건 조회 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| ANIMAL_ID | NAME | SEX_UPON_INTAKE |
| --- | --- | --- |
| A373219 | Ella | Spayed Female |
| A377750 | Lucy | Spayed Female |

<br>

### ⌨️ 문제 풀이

1. `ANIMAL_INS` 테이블에서 `animal_id`, `name`, `sex_upon_intake` 세 컬럼을 선택한다.
2. `WHERE name IN ('Lucy', 'Ella', 'Pickle', 'Rogan', 'Sabrina', 'Mitty')` 절로 대상 이름 목록에 일치하는 행만 필터링한다.

<br>

### 🖥 소스 코드

```sql
select animal_id, name, sex_upon_intake from animal_ins
where name in ('Lucy', 'Ella', 'Pickle', 'Rogan', 'Sabrina', 'Mitty')
```

<br>

### 💾 느낀점

여러 문자열 중 하나와 일치하는지 확인할 때 `OR`를 반복하는 대신 `IN` 연산자를 쓰니 쿼리가 훨씬 깔끔해졌다.
다만 문제에서 요구한 아이디 순 정렬(`ORDER BY animal_id`)을 쿼리에 명시하지 않았는데도 테이블 기본 순서 덕분에 통과한 점은 주의해야 할 부분이다.
앞으로는 기본 정렬 순서에 기대지 않고 문제에 적힌 정렬 조건을 반드시 `ORDER BY`로 명시해야겠다.
