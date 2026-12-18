---
author: ["Jxun-h"]
title: "[Programmers] 공배수 with Python"
date: "2026-12-18 15:00:20+09:00"
description: ""
summary: ""
tags: ["PS", "수학", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/181936" target="_blank">Programmers 181936 공배수</a>

<br>

### 💡 조건

1.  정수 `number`, `n`, `m` 이 주어진다.

2.  `number` 가 `n` 의 배수이면서 동시에 `m` 의 배수이면 `1`, 아니라면 `0` 을 반환한다.

3.  제한사항은 `10 ≤ number ≤ 100`, `2 ≤ n, m < 10` 이다.

4.  **수학, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| number | n | m | result |
| --- | --- | --- | --- |
| 60 | 2 | 3 | 1 |
| 55 | 10 | 5 | 0 |

<br>

### ⌨️ 문제 풀이

1.  배수 여부는 나머지 연산자 `%` 의 결과가 0인지로 확인한다.

2.  `number % n == 0` 과 `number % m == 0` 두 조건을 `and` 로 묶어 조건부 표현식으로 `answer` 를 구한다.

    ```py
    answer = 1 if number % n == 0 and number % m == 0 else 0
    ```

3.  두 조건을 모두 만족하면 `1`, 하나라도 만족하지 않으면 `0` 이 저장되며 이를 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(number, n, m):
    answer = 1 if number % n == 0 and number % m == 0 else 0
    return answer
```

<br>

### 💾 느낀점

공배수 판별은 두 수로 나눈 나머지가 모두 0인지 확인하면 바로 해결된다. 최소공배수를 따로 구할 필요 없이 논리 연산자 `and` 하나로 간결하게 표현할 수 있었다.
