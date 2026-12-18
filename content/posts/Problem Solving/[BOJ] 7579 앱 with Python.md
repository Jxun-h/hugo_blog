---
author: ["Jxun-h"]
title: "[BOJ] 7579 앱 with Python"
date: "2026-12-18 11:46:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "다이나믹 프로그래밍", "배낭 문제", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/7579" target="_blank">BOJ 7579 앱</a>

<br>

### 💡 조건

1.  활성화된 앱 **N개** (1 ≤ N ≤ 100)의 사용 메모리 **mᵢ**와 비활성화 비용 **cᵢ** (0 ≤ cᵢ ≤ 100), 그리고 확보해야 할 목표 메모리 **M** (1 ≤ M ≤ 10,000,000)이 주어진다.

2.  비활성화한 앱들의 메모리 합이 **M 이상**이 되도록 할 때, **비활성화 비용 합의 최솟값**을 출력한다.

3.  **다이나믹 프로그래밍, 배낭 문제 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 60
30 10 20 35 40
3 0 3 5 4
```

#### 실행결과 1

```py
6
```

<br>

### ⌨️ 문제 풀이

1.  목표 메모리 `M` 이 최대 1,000만으로 너무 크므로, 메모리 대신 **비용의 합**(`sum_cost_memory`, 최대 10,000)을 배낭의 열 인덱스로 잡는다.

2.  `dp[i][j]` 를 **앞의 `i` 개 앱을 고려해 비용 `j` 이하로 확보할 수 있는 최대 메모리**로 정의한다.

3.  각 앱 `i` 의 메모리 `act_mem` 과 비용 `off_mem` 에 대해 0-1 배낭 점화식을 채운다.  
    `j < off_mem` 이면 현재 앱을 끌 수 없어 `dp[i - 1][j]` 를 가져오고, 그렇지 않으면 끄는 경우와 끄지 않는 경우 중 최댓값을 취한다.

    ```py
    if j < off_mem:
        dp[i][j] = dp[i - 1][j]
    else:
        dp[i][j] = max(
            act_mem + dp[i - 1][j - off_mem],
            dp[i - 1][j]
        )
    ```

4.  `dp[i][j] >= m` 을 만족할 때마다 `result = min(result, j)` 로 최소 비용을 갱신해 마지막에 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m = map(int, stdin.readline().split())
active_memory = [0] + list(map(int, stdin.readline().split()))
off_cost_memory = [0] + list(map(int, stdin.readline().split()))

sum_cost_memory = sum(off_cost_memory)
dp = [[0] * (sum_cost_memory + 1) for _ in range(n + 1)]
result = sum_cost_memory

for i in range(1, n + 1):
    act_mem = active_memory[i]
    off_mem = off_cost_memory[i]

    for j in range(sum_cost_memory + 1):
        if j < off_mem:
            dp[i][j] = dp[i - 1][j]
        else:
            dp[i][j] = max(
                act_mem + dp[i - 1][j - off_mem],
                dp[i - 1][j]
            )

        if dp[i][j] >= m:
            result = min(result, j)

print(result)
```

<br>

### 💾 느낀점

일반적인 배낭 문제에서 무게와 가치의 축을 뒤집어, 범위가 작은 비용을 DP 인덱스로 삼는 발상이 핵심이었다.
비용이 0인 앱도 있어 `j` 를 0부터 순회하며 `dp[i][j] >= m` 을 확인하도록 챙겼다.
