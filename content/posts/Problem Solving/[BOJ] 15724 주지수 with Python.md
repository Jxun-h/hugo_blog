---
author: ["Jxun-h"]
title: "[BOJ] 15724 주지수 with Python"
date: "2026-12-07 04:10:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "누적합", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15724" target="_blank">BOJ 15724 주지수</a>

<br>

### 💡 조건

1.  1×1 단위 구역이 여러 개 모인 표에 사람 수가 적혀 있다.

2.  **네 개의 숫자로 직사각형 범위**를 알려주면 그 안에 살고 있는 **사람 수의 합**을 출력한다.

3.  예를 들어 `1 1 3 2` 는 1행 1열부터 3행 2열까지의 직사각형을 뜻한다.

4.  **누적합 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제

```py
4 4
9 14 29 7
1 31 6 13
21 26 40 16
8 38 11 23
3
1 1 3 2
1 1 1 4
1 1 4 4
```

#### 실행결과

```py
102
59
293
```

<br>

### ⌨️ 문제 풀이

1.  질의마다 직접 더하면 범위가 클수록 느려진다.  
    **2차원 누적합**을 미리 만들어두면 질의 하나를 덧셈 네 번으로 처리할 수 있다.

2.  `dp[i][j]` 를 **(1,1)부터 (i,j)까지의 합**으로 둔다.  
    위쪽 사각형과 왼쪽 사각형을 더하면 **겹치는 왼쪽 위가 두 번 들어가므로 한 번 뺀다.**

    ```py
    dp[i][j] = graph[i-1][j-1] + dp[i-1][j] + dp[i][j-1] - dp[i-1][j-1]
    ```

3.  질의는 반대로, 전체에서 위쪽 띠와 왼쪽 띠를 빼고 **두 번 뺀 왼쪽 위를 다시 더한다.**

    ```py
    답 = dp[a][b] - dp[x-1][b] - dp[a][y-1] + dp[x-1][y-1]
    ```

4.  인덱스를 1부터 쓰려고 `dp` 를 한 칸씩 크게 잡고 0으로 채웠다.  
    시작 좌표가 1이어도 `dp[0][...]` 이 0이라 그대로 맞는다.

5.  입력 표는 0부터 시작하므로 `graph[i-1][j-1]` 로 한 칸 당겨 읽는다.

6.  [11660번 구간 합 구하기 5](/posts/problem-solving/boj-11660-%EA%B5%AC%EA%B0%84-%ED%95%A9-%EA%B5%AC%ED%95%98%EA%B8%B0-5-with-python/)와 사실상 같은 문제다.  
    표가 정사각형이 아니어도 된다는 점만 다르다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m = map(int, stdin.readline().split())
dp = [[0] * (m + 1) for _ in range(n + 1)]
graph = []
for _ in range(n):
    graph.append(list(map(int, stdin.readline().split())))

for i in range(1, n + 1):
    for j in range(1, m + 1):
        dp[i][j] = graph[i-1][j-1] + dp[i-1][j] + dp[i][j - 1] - dp[i - 1][j - 1]


for _ in range(int(stdin.readline())):
    x, y, a, b = map(int, stdin.readline().split())
    print(dp[a][b] - dp[x - 1][b] - dp[a][y - 1] + dp[x - 1][y - 1])
```

<br>

### 💾 느낀점

1.  2차원 누적합은 **만들 때 한 번 빼고 꺼낼 때 한 번 더하는** 대칭 구조라 외우기 좋다.  
    사각형 네 개를 그려보면 부호가 왜 그런지 바로 보인다.

2.  같은 유형을 11660번에서 먼저 풀어봐서 이번엔 바로 손이 갔다.  
    **표가 정사각형인지 아닌지만 신경 쓰면** 코드가 거의 그대로다.

3.  인덱스를 1부터 쓰기 위해 한 칸 크게 잡는 습관이 이런 문제에서 특히 편했다.
