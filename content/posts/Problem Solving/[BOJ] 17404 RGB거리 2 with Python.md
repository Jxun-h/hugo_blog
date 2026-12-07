---
author: ["Jxun-h"]
title: "[BOJ] 17404 RGB거리 2 with Python"
date: "2026-12-07 02:20:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "DP", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17404" target="_blank">BOJ 17404 RGB거리 2</a>

<br>

### 💡 조건

1.  [1149번 RGB거리](/posts/problem-solving/boj-1149-rgb%EA%B1%B0%EB%A6%AC-with-python/)와 같은데 **조건이 하나 늘었다.**

2.  **1번 집의 색은 2번 집뿐 아니라 N번 집의 색과도 같지 않아야 한다.**  
    즉 집들이 **원형으로 이어져** 있다.

3.  집은 빨강, 초록, 파랑 중 하나로 칠하고, **모든 집을 칠하는 비용의 최솟값**을 구한다.

4.  **DP 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제

```py
3
26 40 83
49 60 57
13 89 99
```

#### 실행결과

```py
110
```

<br>

### ⌨️ 문제 풀이

1.  1번과 N번이 이어져 있어서 **1149번 풀이를 그대로 쓰면 둘이 같은 색이 되는 경우가 섞인다.**

2.  고리를 끊는 방법은 **1번 집의 색을 하나로 고정해 놓고 푸는 것**이다.  
    1번 집이 빨강이라고 정하면, 마지막에 **N번 집만 빨강이 아니면** 되므로 조건이 사라진다.

3.  그래서 **1번 집의 색 세 가지를 각각 고정해서 세 번 돌리고** 가장 작은 값을 고른다.

    ```py
    for f in range(3):           # 1번 집을 f색으로 고정
        dp[1][f] = cost[1][f]
        dp[1][나머지] = 아주 큰 값
    ```

4.  고정하지 않은 색에는 **아주 큰 값**을 넣어 그 경로가 선택되지 않게 막는다.  
    0을 넣으면 1번 집을 공짜로 칠한 셈이 되어 틀린다.

5.  가운데 과정은 1149번과 똑같다. 직전 집과 다른 색 중 싼 쪽을 고른다.

    ```py
    dp[i][0] = cost[i][0] + min(dp[i-1][1], dp[i-1][2])
    ```

6.  마지막에 **N번 집의 색이 고정한 색 `f` 와 같은 경우는 빼고** 최솟값을 고른다.

7.  1149번에서는 답이 96 이었는데, 1번과 3번이 같은 색이 될 수 없어서 110 으로 늘어난다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
cost = [[0] * n for _ in range(n + 1)]
dp = [[0] * n for _ in range(n + 1)]

for i in range(1, n + 1):
    cost[i][0], cost[i][1], cost[i][2] = map(int, stdin.readline().split())

ans = int(1e11)
for f in range(3):
    for i in range(3):
        if f == i:
            dp[1][i] = cost[1][i]
        else:
            dp[1][i] = int(1e11)

    for i in range(2, n + 1):
        dp[i][0] = cost[i][0] + min(dp[i - 1][1], dp[i - 1][2])
        dp[i][1] = cost[i][1] + min(dp[i - 1][0], dp[i - 1][2])
        dp[i][2] = cost[i][2] + min(dp[i - 1][0], dp[i - 1][1])

    for i in range(3):
        if i == f:
            continue
        ans = min(ans, dp[n][i])

print(ans)
```

<br>

### 💾 느낀점

1.  **고리를 끊으려면 한 곳을 고정하고 그 경우를 모두 돌려본다**는 패턴을 또 썼다.  
    [2482번 색상환](/posts/problem-solving/boj-2482-%EC%83%89%EC%83%81%ED%99%98-with-python/)·[1006번 습격자 초라기](/posts/problem-solving/boj-1006-%EC%8A%B5%EA%B2%A9%EC%9E%90-%EC%B4%88%EB%9D%BC%EA%B8%B0-with-python/)와 같은 발상이다.

2.  고정하지 않은 색에 0이 아니라 **아주 큰 값**을 넣어야 한다는 게 중요했다.  
    0으로 두면 1번 집을 두 색으로 칠한 경로가 살아남는다.

3.  세 번 돌리는 비용이 아깝게 느껴졌는데, N이 1,000 이라 세 배가 되어도 전혀 문제가 없었다.  
    **복잡한 수식보다 단순한 반복이 나을 때**가 있다.
