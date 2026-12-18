---
author: ["Jxun-h"]
title: "[Programmers] 동물의 아이디와 이름 with MySQL"
date: "2026-12-18 15:21:30+09:00"
description: ""
summary: ""
tags: ["SQL", "SELECT", "프로그래머스"]
categories: ["SQL"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/59403" target="_blank">Programmers 59403 동물의 아이디와 이름</a>

<br>

### 💡 조건

1. 동물 보호소에 들어온 동물 정보를 담은 `ANIMAL_INS` 테이블이 주어진다.
2. 모든 동물의 아이디(`ANIMAL_ID`)와 이름(`NAME`)을 `ANIMAL_ID` 순으로 조회한다.
3. **SQL SELECT 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| ANIMAL_ID | NAME |
| --- | --- |
| A349996 | Sugar |
| A350276 | Jewel |
| A350375 | Meo |
| A352555 | Harley |
| A352713 | Gia |
| A352872 | Peanutbutter |
| A353259 | Bj |

<br>

### ⌨️ 문제 풀이

1. `SELECT ANIMAL_ID, NAME FROM ANIMAL_INS`로 아이디와 이름 컬럼을 선택한다.
2. `ORDER BY ANIMAL_ID`로 아이디 기준 오름차순 정렬해 결과를 반환한다.

<br>

### 🖥 소스 코드

```sql
select ANIMAL_ID, NAME from ANIMAL_INS order by ANIMAL_ID
```

<br>

### 💾 느낀점

필요한 두 컬럼을 선택하고 기본 오름차순 정렬(`ORDER BY`)을 적용하는 간결한 쿼리였다.
정렬 방향의 기본값이 `ASC`라는 점을 활용해 불필요한 키워드 없이 작성했다.
