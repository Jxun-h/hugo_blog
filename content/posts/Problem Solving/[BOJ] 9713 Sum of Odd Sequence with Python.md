---
author: ["Jxun-h"]
title: "[BOJ] 9713 Sum of Odd Sequence with Python"
date: "2026-12-15 21:12:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/9713" target="_blank">BOJ 9713 Sum of Odd Sequence</a>

<br>

### 💡 조건

1.  홀수 **N**이 주어진다.

2.  **1부터 N까지의 홀수의 합**을 출력한다.

3.  N은 100 이하다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
10
1
3
5
7
9
11
13
15
17
19
```

#### 실행결과 1

```py
1
4
9
16
25
36
49
64
81
100
```

<br>

### ⌨️ 문제 풀이

1.  1부터 N까지 돌면서 홀수만 더했다.

    ```py
    for i in range(1, int(...) + 1):
        if i % 2 != 0:
            ans += i
    ```

2.  홀수를 k개 더하면 **k²** 이 된다.
    N까지의 홀수는 `(N+1)/2` 개이므로 답은 **((N+1)/2)²** 이다.

3.  실행결과가 1, 4, 9, 16, ... 으로 제곱수가 되는 것이 그 때문이다.

4.  `range(1, n+1, 2)` 로 돌면 조건문 없이 홀수만 더할 수 있다.

5.  N이 100 이하라 어느 방법이든 통과한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for _ in range(int(stdin.readline())):
    ans = 0
    for i in range(1, int(stdin.readline()) + 1):
        if i % 2 != 0:
            ans += i
    print(ans)
```

<br>

### 💾 느낀점

결과가 제곱수로 나오는 것을 보고 나서야 홀수의 합이 제곱이라는 성질을 다시 떠올렸다.
수학 분류의 마지막 문제가 가장 단순한 규칙을 확인하는 문제여서, 정리하기에 좋았다.
