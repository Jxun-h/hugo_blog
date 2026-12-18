---
author: ["Jxun-h"]
title: "[Programmers] 두 정수 사이의 합 with Python"
date: "2026-12-18 15:10:20+09:00"
description: ""
summary: ""
tags: ["PS", "수학", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/12912" target="_blank">Programmers 12912 두 정수 사이의 합</a>

<br>

### 💡 조건

1.  두 정수 `a`, `b`가 주어졌을 때 `a`와 `b` 사이에 속한 모든 정수의 합을 반환하는 문제다.

2.  `a`와 `b`는 $-10,000,000$ 이상 $10,000,000$ 이하인 정수이며, 두 수의 대소관계는 정해져 있지 않다.

3.  `a`와 `b`가 같은 경우에는 둘 중 아무 수나 반환한다.

4.  **수학, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| a | b | return |
| --- | --- | --- |
| 3 | 5 | 12 |
| 3 | 3 | 3 |
| 5 | 3 | 12 |

<br>

### ⌨️ 문제 풀이

1.  `a`와 `b`의 대소가 정해져 있지 않으므로 `if a < b:`로 분기한다.

2.  `a < b`이면 `range(a, b+1)`, 그렇지 않으면 `range(b, a+1)`의 모든 정수를 리스트로 만들어 `sum()`으로 합을 구해 반환한다.

    ```py
    if a < b:
        return sum([x for x in range(a, b+1)])
    else:
        return sum([x for x in range(b, a+1)])
    ```

3.  `a == b`인 경우에는 `else` 분기에서 `range(b, a+1)`이 원소 하나만 가지므로 자연스럽게 그 수 자체가 반환된다.

<br>

### 🖥 소스 코드

```py
def solution(a, b):
    if a < b:
        return sum([x for x in range(a, b+1)])
    else:
        return sum([x for x in range(b, a+1)])
```

<br>

### 💾 느낀점

대소 분기만으로 `a == b`인 경우까지 한 번에 처리돼서 코드가 짧게 끝났다. 지금처럼 리스트를 만들지 않고 `sum(range(...))`나 등차수열의 합 공식을 쓰면 메모리와 시간 면에서 더 좋을 것 같다.
