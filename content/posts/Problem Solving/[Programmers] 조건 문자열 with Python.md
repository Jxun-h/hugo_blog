---
author: ["Jxun-h"]
title: "[Programmers] 조건 문자열 with Python"
date: "2026-12-18 15:00:10+09:00"
description: ""
summary: ""
tags: ["PS", "구현", "조건문", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/181934" target="_blank">Programmers 181934 조건 문자열</a>

<br>

### 💡 조건

1.  두 문자열 `ineq` (`"<"` 또는 `">"`)와 `eq` (`"="` 또는 `"!"`), 그리고 두 정수 `n`, `m` 이 주어진다.

2.  `ineq` 와 `eq` 의 조합에 따라 다음 네 가지 조건 중 하나로 `n` 과 `m` 을 비교한다.  
    `">", "="` 는 `n >= m`, `"<", "="` 는 `n <= m`, `">", "!"` 는 `n > m`, `"<", "!"` 는 `n < m` 이다.

3.  조건에 맞으면 `1`, 아니면 `0` 을 반환한다.

4.  제한사항은 `1 ≤ n, m ≤ 100` 이다.

5.  **구현, 조건문 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| ineq | eq | n | m | result |
| --- | --- | --- | --- | --- |
| "<" | "=" | 20 | 50 | 1 |
| ">" | "!" | 41 | 78 | 0 |

<br>

### ⌨️ 문제 풀이

1.  `ineq` 와 `eq` 를 하나로 합쳐 `temp = ineq + eq` 로 만든다.  
    두 문자열을 이어 붙이면 `">="`, `"<="`, `">!"`, `"<!"` 네 가지 경우로 깔끔하게 나뉜다.

2.  `if-elif-else` 분기문으로 `temp` 값에 해당하는 비교 연산을 수행하고, 참이면 `1`, 거짓이면 `0` 을 `answer` 에 저장한다.

    ```py
    temp = ineq + eq
    if temp == ">=":
        answer = 1 if n >= m else 0
    elif temp == "<=":
        answer = 1 if n <= m else 0
    elif temp == ">!":
        answer = 1 if n > m else 0
    else:
        answer = 1 if n < m else 0
    ```

3.  마지막으로 `answer` 를 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(ineq, eq, n, m):
    
    temp = ineq + eq
    if temp == ">=":
        answer = 1 if n >= m else 0
    elif temp == "<=":
        answer = 1 if n <= m else 0
    elif temp == ">!":
        answer = 1 if n > m else 0
    else:
        answer = 1 if n < m else 0
    
    
    return answer
```

<br>

### 💾 느낀점

두 문자열을 각각 중첩 `if` 문으로 비교할 수도 있지만 `ineq + eq` 로 합쳐서 네 경우를 평평하게 분기하니 훨씬 읽기 편했다. 경우의 수가 네 개뿐이라 명시적으로 분기해 두는 쪽이 안전하고 명확한 것 같다.
