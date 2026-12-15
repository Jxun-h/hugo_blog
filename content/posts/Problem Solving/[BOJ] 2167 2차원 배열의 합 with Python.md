---
author: ["Jxun-h"]
title: "[BOJ] 2167 2차원 배열의 합 with Python"
date: "2026-12-15 17:20:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "누적 합", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2167" target="_blank">BOJ 2167 2차원 배열의 합</a>

<br>

### 💡 조건

1.  N × M 크기의 2차원 배열이 주어진다.

2.  **(i, j) 부터 (x, y) 까지** 직사각형 구간에 있는 수들의 합을 구한다.

3.  N, M은 300 이하, 배열의 수는 절댓값이 10,000 이하, 질의 개수 K는 10,000 이하이다.

4.  **구현, 누적 합 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2 3
1 2 4
8 16 32
3
1 1 2 3
1 2 1 2
1 3 2 3
```

#### 실행결과 1

```py
63
2
36
```

<br>

### ⌨️ 문제 풀이

1.  질의가 10,000개라 매번 구간을 돌면서 더하면 한 번에 최대 90,000칸을 훑게 된다.
    **누적 합**을 미리 만들어 두고 질의마다 상수 번의 덧셈으로 끝낸다.

2.  `dp[i][j]` 를 **(1, 1) 부터 (i, j) 까지의 합**으로 둔다.
    위쪽 합과 왼쪽 합을 더하면 겹치는 부분이 두 번 들어가므로 대각선 위쪽을 한 번 빼 준다.

    ```py
    dp[i][j] = arr[i-1][j-1] + dp[i][j-1] + dp[i-1][j] - dp[i-1][j-1]
    ```

3.  `dp` 의 크기를 `(n+1) x (m+1)` 로 잡아 0번 행과 0번 열을 0으로 비워 두면
    `i-1`, `j-1` 이 음수가 되는 경우를 따로 처리하지 않아도 된다.

4.  질의 (i, j, x, y) 의 답은 큰 직사각형에서 위·왼쪽을 빼고, 두 번 빠진 모서리를 다시 더해 구한다.

    ```py
    print(dp[x][y] - dp[x][j-1] - dp[i-1][y] + dp[i-1][j-1])
    ```

5.  배열을 채우는 데 N × M, 질의 처리에 K번이므로 전체가 넉넉히 들어간다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m = map(int, stdin.readline().strip().split())
arr = []

for _ in range(n):
    arr.append(list(map(int, stdin.readline().strip().split())))

dp = [[0] * (m + 1) for _ in range(n + 1)]

for i in range(1, n + 1):
    for j in range(1, m + 1):
        dp[i][j] = arr[i - 1][j - 1] + dp[i][j - 1] + dp[i - 1][j] - dp[i - 1][j - 1]

for _ in range(int(stdin.readline().strip())):
    i, j, x, y = map(int, stdin.readline().strip().split())
    print(dp[x][y] - dp[x][j - 1] - dp[i - 1][y] + dp[i - 1][j - 1])
```

<br>

### 💾 느낀점

2차원 누적 합은 1차원과 달리 겹치는 영역을 빼고 더하는 부분이 한 번 더 들어간다.
포함과 배제를 그림으로 그려 보고 나서야 부호가 왜 저렇게 되는지 납득이 갔다.
0번 행과 열을 비워 두는 관행이 경계 처리를 얼마나 줄여 주는지도 다시 느꼈다.
