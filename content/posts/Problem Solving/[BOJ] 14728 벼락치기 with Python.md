---
author: ["Jxun-h"]
title: "[BOJ] 14728 벼락치기 with Python"
date: "2026-12-07 05:10:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "DP", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/14728" target="_blank">BOJ 14728 벼락치기</a>

<br>

### 💡 조건

1.  각 단원마다 **예상 공부 시간 K** 와 **그 단원 문제의 배점 S** 가 주어진다.

2.  어떤 단원의 문제를 맞추려면 **그 단원의 예상 공부 시간만큼 혹은 그보다 더 많이** 공부해야 한다.  
    즉 단원을 반만 공부해서 부분 점수를 받는 건 없다.

3.  남은 시간 동안 공부해서 얻을 수 있는 **최대 점수**를 구하는 문제.

4.  단원 개수 N은 1 이상 100 이하, 총 시간 T는 1 이상 10,000 이하이다.

5.  **DP 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제

```py
3 310
50 40
100 70
200 150
```

#### 실행결과

```py
220
```

<br>

### ⌨️ 문제 풀이

1.  **단원을 통째로 공부하거나 아예 안 하거나** 둘 중 하나다.  
    시간이라는 한정된 자원에 물건을 담는 것과 같아서 **0-1 배낭 문제**가 된다.

2.  `dp[i][j]` 를 **i번째 단원까지 봤을 때 j시간 안에서 얻을 수 있는 최대 점수**로 둔다.

3.  i번째 단원을 보는 시점에서 선택은 둘이다.
    -   공부하지 않는다 → `dp[i-1][j]`
    -   공부한다 → `dp[i-1][j - 공부시간] + 배점`

    ```py
    dp[i][j] = max(dp[i-1][j], dp[i-1][j - use_time] + point)
    ```

4.  남은 시간이 그 단원의 공부 시간보다 적으면 **공부할 수 없으므로** 위 칸을 그대로 가져온다.

    ```py
    if j < use_time:
        dp[i][j] = dp[i-1][j]
    ```

5.  `dp[i-1]` 만 보기 때문에 **같은 단원을 두 번 공부하는 일이 생기지 않는다.**  
    같은 것을 여러 번 쓸 수 있는 문제라면 `dp[i]` 를 봐야 한다.

6.  답은 모든 단원을 보고 전체 시간을 다 쓸 수 있을 때의 값인 `dp[n][limit]` 이다.

7.  예제에서 50+100 시간을 써서 40+70 = 110 이 아니라,  
    100+200 시간을 써서 70+150 = 220 을 얻는 쪽이 답이 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin, setrecursionlimit

setrecursionlimit(100 ** 3)

arr = [[0, 0]]
n, limit = map(int, stdin.readline().split())
for i in range(n):
    arr.append(list(map(int, stdin.readline().split())))

dp = [[0] * (limit + 1) for _ in range(n + 1)]

for i in range(1, n + 1):
    for j in range(1, limit + 1):
        use_time, point = arr[i]

        if j < use_time:
            dp[i][j] = dp[i - 1][j]
        else:
            dp[i][j] = max(dp[i - 1][j], dp[i - 1][j - use_time] + point)

print(dp[n][limit])
```

<br>

### 💾 느낀점

1.  **0-1 배낭 문제의 전형**이라 점화식을 외우듯 쓸 수 있는 문제였다.  
    단원을 쪼갤 수 없다는 조건이 곧 0-1 이라는 뜻이다.

2.  `dp[i-1]` 을 보느냐 `dp[i]` 를 보느냐로 **한 번만 쓸 수 있는지 여러 번 쓸 수 있는지**가 갈린다.  
    [9084번 동전](/posts/problem-solving/boj-9084-%EB%8F%99%EC%A0%84-with-python/)과 비교해 보면 차이가 선명하다.

3.  2차원 표 대신 1차원으로 줄일 수도 있는데, 그때는 반복을 거꾸로 돌려야 한다.  
    표를 그대로 두는 쪽이 읽기 쉬워서 이대로 두었다.
