---
author: ["Jxun-h"]
title: "[BOJ] 6591 이항 쇼다운 with Python"
date: "2026-12-15 20:54:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "조합론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/6591" target="_blank">BOJ 6591 이항 쇼다운</a>

<br>

### 💡 조건

1.  n개 중 k개를 **순서 없이** 고르는 방법의 수를 구한다.

2.  n과 k는 2^31 - 1 이하다.

3.  `0 0` 이 나오면 끝난다.

4.  **수학, 조합론 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4 2
10 5
49 6
0 0
```

#### 실행결과 1

```py
6
252
13983816
```

<br>

### ⌨️ 문제 풀이

1.  `nCk = n! / (k! × (n-k)!)` 인데, n이 20억이라 **팩토리얼을 그대로 구할 수 없다.**

2.  분자와 분모에서 **겹치는 부분을 먼저 약분**해 생각한다.
    `n`부터 `max(k, n-k)+1`까지만 곱하면 분자가 되고,
    분모는 `min(k, n-k)!` 만 남는다.

    ```py
    for i in range(n, max(k, sub_nk), -1):
        a *= i
    for i in range(1, min(k, sub_nk) + 1):
        b *= i
    ```

3.  `k` 와 `n-k` 중 **작은 쪽**을 쓰는 것이 핵심이다. 반복 횟수가 그만큼 줄어든다.

4.  답이 표현 가능한 입력만 주어지므로, 작은 쪽이 충분히 작다는 뜻이다.

5.  나눗셈은 마지막에 한 번만 하며 `//` 로 정수를 유지했다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
while 1:
    n, k = map(int, stdin.readline().split())
    if n == 0 and k == 0:
        break
    sub_nk, a, b = n - k, 1, 1
    for i in range(n, max(k, sub_nk), -1):
        a *= i
    for i in range(1, min(k, sub_nk) + 1):
        b *= i
    print(a // b)
```

<br>

### 💾 느낀점

팩토리얼을 그대로 계산할 수 없는 범위라, 약분을 먼저 하는 것이 이 문제의 전부였다.
k와 n-k 중 작은 쪽을 고르는 요령은 조합 계산에서 거의 항상 쓰인다.
