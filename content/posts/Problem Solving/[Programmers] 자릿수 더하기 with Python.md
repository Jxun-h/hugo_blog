---
author: ["Jxun-h"]
title: "[Programmers] 자릿수 더하기 with Python"
date: "2026-12-18 15:11:20+09:00"
description: ""
summary: ""
tags: ["PS", "수학", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/12931" target="_blank">Programmers 12931 자릿수 더하기</a>

<br>

### 💡 조건

1.  100,000,000 이하의 자연수 `N`이 주어질 때, `N`의 **각 자릿수의 합**을 반환하는 문제다.

2.  예를 들어 `N = 123`이면 `1 + 2 + 3 = 6`을 반환한다.

3.  **수학, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| N | answer |
| --- | --- |
| 123 | 6 |
| 987 | 24 |

<br>

### ⌨️ 문제 풀이

1.  자연수 `n`을 `a = list(str(n))`으로 변환해 각 자릿수를 한 글자씩 분리한다.

2.  `a`의 각 원소 `step`을 다시 정수로 바꿔 `answer`에 누적한다.

    ```py
    for step in a:
        answer += int(step)
    ```

3.  모든 자릿수를 더한 `answer`를 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(n):
    a = list(str(n))
    answer = 0
    for step in a:
        answer += int(step)

    return answer
```

<br>

### 💾 느낀점

숫자를 문자열로 바꾸면 자릿수 분리가 아주 간단해진다. `10`으로 나눈 나머지를 반복해서 더하는 수학적 방식도 있지만, 파이썬에서는 문자열 변환이 코드가 훨씬 직관적인 것 같다.
