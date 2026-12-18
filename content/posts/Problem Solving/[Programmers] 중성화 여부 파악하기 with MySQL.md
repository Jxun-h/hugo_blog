---
author: ["Jxun-h"]
title: "[Programmers] 중성화 여부 파악하기 with MySQL"
date: "2026-12-18 15:31:50+09:00"
description: ""
summary: ""
tags: ["SQL", "String·Date", "프로그래머스"]
categories: ["SQL"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/59409" target="_blank">Programmers 59409 중성화 여부 파악하기</a>

<br>

### 💡 조건

1. `ANIMAL_INS` 테이블에서 동물의 `ANIMAL_ID`, `NAME`, 중성화 여부를 아이디 순으로 조회해야 한다.
2. `SEX_UPON_INTAKE`에 `'Neutered'` 또는 `'Spayed'`가 포함되어 있으면 `'O'`, 아니면 `'X'`로 표시한다.
3. **SQL CASE / 문자열 조건 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| ANIMAL_ID | NAME | 중성화 |
| --- | --- | --- |
| A355753 | Elijah | O |
| A373219 | Ella | O |
| A382192 | Maxwell 2 | X |

<br>

### ⌨️ 문제 풀이

1. `ANIMAL_INS` 테이블에서 `animal_id`, `name`을 선택한다.
2. `CASE WHEN sex_upon_intake LIKE '%Intact%' THEN 'X' ELSE 'O' END` 표현식으로 중성화 여부를 `'X'` 또는 `'O'`로 변환해 `'중성화'` 별칭을 붙인다.
3. `ORDER BY animal_id`로 아이디 오름차순 정렬한다.

<br>

### 🖥 소스 코드

```sql
select animal_id, name, 
(case when sex_upon_intake like '%Intact%' then 'X' else 'O' end) as '중성화' 
from animal_ins
order by animal_id
```

<br>

### 💾 느낀점

조건에 따라 값을 `'O'`와 `'X'`로 분기해야 해서 `CASE WHEN ... THEN ... ELSE ... END` 구문을 활용했다.
제출 코드에서는 `'Intact'` 포함 여부로 반대로 분기했는데, 만약 `'Unknown'` 같은 다른 상태값이 데이터에 포함된다면 문제 설명대로 `'Neutered'` 또는 `'Spayed'`를 직접 확인하는 편이 더 안전했을 것이다.
조건 분기 시 긍정 조건을 직접 명시하는 습관을 들여야겠다고 생각했다.
