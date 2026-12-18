---
author: ["Jxun-h"]
title: "[Programmers] DATETIME에서 DATE로 형 변환 with MySQL"
date: "2026-12-18 15:32:05+09:00"
description: ""
summary: ""
tags: ["SQL", "String·Date", "프로그래머스"]
categories: ["SQL"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/59414" target="_blank">Programmers 59414 DATETIME에서 DATE로 형 변환</a>

<br>

### 💡 조건

1. `ANIMAL_INS` 테이블의 모든 레코드에 대해 `ANIMAL_ID`, `NAME`, 들어온 날짜를 조회해야 한다.
2. 들어온 날짜는 시각(시-분-초)을 제외한 `YYYY-MM-DD` 형식으로 출력해야 한다.
3. 결과는 아이디(`ANIMAL_ID`) 순으로 정렬해야 한다.
4. **SQL 날짜 포맷 변환 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| ANIMAL_ID | NAME | 날짜 |
| --- | --- | --- |
| A349996 | Sugar | 2018-01-22 |
| A350276 | Jewel | 2017-08-13 |
| A350375 | Meo | 2017-03-06 |
| A352555 | Harley | 2014-08-08 |
| A352713 | Gia | 2017-04-13 |

<br>

### ⌨️ 문제 풀이

1. `date_format(datetime, '%Y-%m-%d')`로 `DATETIME` 값을 연-월-일 형식 문자열로 변환하고 별칭 `'날짜'`를 붙인다.
2. `animal_id`, `name`과 함께 조회한 뒤 `ORDER BY animal_id`로 아이디 순 정렬한다.

<br>

### 🖥 소스 코드

```sql
select animal_id, name, date_format(datetime, '%Y-%m-%d') as '날짜' from animal_ins
order by animal_id
```

<br>

### 💾 느낀점

`DATE_FORMAT`에서 4자리 연도는 대문자 `%Y`, 2자리 월·일은 소문자 `%m`, `%d`를 써야 한다는 포맷 지정자 구분을 확실히 익혔다.
대소문자 하나만 달라도 출력 형태가 완전히 바뀌므로 자주 쓰는 날짜 포맷 패턴을 정확히 외워 두는 편이 좋다.
간단하지만 실무와 코딩 테스트 모두에서 자주 쓰이는 날짜 변환 문제였다.
