---
author: ["Jxun-h"]
title: "[Programmers] 홀짝에 따라 다른 값 반환하기 with Python"
date: "2026-12-18 15:00:15+09:00"
description: ""
summary: ""
tags: ["PS", "수학", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/181935" target="_blank">Programmers 181935 홀짝에 따라 다른 값 반환하기</a>

<br>

### 💡 조건

1.  양의 정수 `n` 이 매개변수로 주어진다.

2.  `n` 이 **홀수**라면 `n` 이하의 모든 양의 홀수의 합을 반환한다.

3.  `n` 이 **짝수**라면 `n` 이하의 모든 양의 짝수의 **제곱의 합**을 반환한다.

4.  제한사항은 `1 ≤ n ≤ 100` 이다.

5.  **수학, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| n | result |
| --- | --- |
| 7 | 16 |
| 10 | 220 |

<br>

### ⌨️ 문제 풀이

1.  누적 합을 담을 `answer` 를 0으로 초기화하고 `n % 2 == 0` 으로 짝수 여부를 판별한다.

2.  `n` 이 짝수일 때는 `range(2, n + 1, 2)` 로 2부터 `n` 이하의 짝수만 순회하면서 `i ** 2` 를 `answer` 에 더한다.

3.  `n` 이 홀수일 때는 `range(1, n + 1, 2)` 로 1부터 `n` 이하의 홀수만 순회하면서 `i` 를 `answer` 에 더한다.

    ```py
    if n % 2 == 0:
        for i in range(2, n + 1, 2):
            answer += (i ** 2)
    else:
        for i in range(1, n + 1, 2):
            answer += i
    ```

4.  반복이 끝난 뒤 `answer` 를 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(n):
    answer = 0
    if n % 2 == 0:
        for i in range(2, n + 1, 2):
            answer += (i ** 2)
    else:
        for i in range(1, n + 1, 2):
            answer += i
    return answer
```

<br>

### 💾 느낀점

`range` 의 간격(step)을 2로 주면 짝수와 홀수만 골라 순회할 수 있어서 따로 나머지 검사를 넣지 않아도 됐다. 짝수일 때 제곱을 더해야 한다는 조건만 놓치지 않으면 무난하게 풀리는 문제였다.
