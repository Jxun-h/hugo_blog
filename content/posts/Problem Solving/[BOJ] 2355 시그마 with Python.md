---
author: ["Jxun-h"]
title: "[BOJ] 2355 시그마 with Python"
date: "2026-12-15 20:21:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2355" target="_blank">BOJ 2355 시그마</a>

<br>

### 💡 조건

1.  두 정수 A, B가 주어진다. **순서는 정해져 있지 않다.**

2.  두 수 사이에 있는 수의 합을 구한다. **A와 B도 포함**한다.

3.  입력과 답 모두 32비트 정수 범위다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 2
```

#### 실행결과 1

```py
3
```

<br>

### ⌨️ 문제 풀이

1.  어느 쪽이 큰지 모르므로 먼저 **작은 값과 큰 값**을 정한다.

    ```py
    a, b = min(arr), max(arr)
    ```

2.  a부터 b까지의 합은 **등차수열의 합**이다.
    항의 개수는 `b - a + 1` 개다.

3.  제출한 코드는 `n = b - a` 로 두고
    `0 + 1 + ... + n` 에 **a를 항의 개수만큼 더하는** 방식으로 구했다.

    ```py
    s = (n * (n + 1)) // 2
    print(s + (a * (n + 1)))
    ```

4.  `(a + b) × 개수 / 2` 로 써도 같다.

5.  반복으로 더하면 범위가 20억이라 끝나지 않는다. **공식으로 구해야** 하는 문제다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = list(map(int, stdin.readline().rstrip().split()))
a, b = min(arr), max(arr)

n = b - a

s = (n * (n + 1)) // 2
print(s + (a * (n + 1)))
```

<br>

### 💾 느낀점

범위가 20억까지라 반복은 불가능하고, 등차수열의 합 공식이 사실상 유일한 답이었다.
A와 B의 순서가 정해져 있지 않다는 조건을 먼저 처리하지 않으면 음수 개수가 나와 틀린다.
