---
author: ["Jxun-h"]
title: "[BOJ] 21278 호석이 두 마리 치킨 with Python"
date: "2026-12-07 18:35:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "플로이드 워셜", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/21278" target="_blank">BOJ 21278 호석이 두 마리 치킨</a>

<br>

### 💡 조건

1.  도시는 N개의 건물과 M개의 도로로 이루어져 있다.  
    i번째 도로는 서로 다른 두 건물 Aᵢ, Bᵢ 사이를 **1시간**에 양방향으로 이동할 수 있는 도로다.

2.  2개의 건물을 골라서 치킨집을 열려고 한다. 건물 X의 접근성은 **X에서 가장 가까운 치킨집까지 왕복하는 최단 시간**이다.

3.  **모든 건물에서의 접근성의 합을 최소화**할 수 있는 건물 2개를 고른다.

4.  2 ≤ N ≤ 100, N-1 ≤ M ≤ N×(N-1)/2 이며, 어떤 두 건물을 잡아도 오고 가는 방법이 존재한다.

5.  건물 2개의 번호를 오름차순으로 출력하고, 그때의 **왕복 시간의 총합**을 출력한다.

6.  조합이 여러 개면 **작은 번호가 더 작은 것**을, 작은 번호가 같다면 **큰 번호가 더 작은 것**을 출력한다.

7.  **플로이드 워셜, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 4
1 3
4 2
2 5
3 2
```

#### 실행결과 1

```py
1 2 6
```

<br>

### ⌨️ 문제 풀이

1.  N이 **100 이하**다. 그러니 **모든 쌍의 최단 거리를 미리 구해 두고, 치킨집 두 곳을 전부 골라 보면** 된다.

2.  먼저 플로이드 워셜로 `board[i][j]` 에 모든 쌍의 최단 거리를 채운다.  
    도로가 모두 1시간이라 간선 가중치는 전부 1이다.

    ```py
    for k in range(1, n + 1):
        for i in range(1, n + 1):
            for j in range(1, n + 1):
                if i != j:
                    board[i][j] = min(board[i][j], board[i][k] + board[k][j])
    ```

3.  경유지 `k` 가 가장 바깥이어야 전파가 제대로 된다.

4.  `solve(chicken)` 은 치킨집 두 곳이 주어졌을 때의 총합을 계산한다.  
    치킨집이 있는 건물은 거리가 0이므로 `visited` 로 빼 둔다.

5.  나머지 건물마다 **두 치킨집 중 가까운 쪽까지의 거리**를 구하고, **왕복이므로 2를 곱해** 더한다.

    ```py
    temp = min(board[i][chicken[0]], board[i][chicken[1]])
    res += temp * 2
    ```

6.  바깥에서 `i < j` 인 모든 쌍을 돌면서 더 작은 값이 나오면 `ans` 를 갱신한다.

    ```py
    for i in range(1, n + 1):
        for j in range(i + 1, n + 1):
    ```

7.  `i` 를 작은 번호부터, `j` 를 그보다 큰 번호부터 도는 순서라서 **같은 값일 때 갱신하지 않으면** 문제의 우선순위가 자동으로 지켜진다.  
    `res < ans[2]` 처럼 **엄격한 부등호**를 쓰는 게 그래서 중요하다.

8.  플로이드 워셜이 100³ = 100만 번, 쌍을 도는 부분이 100² × 100 = 100만 번이라 둘 다 가볍다.

9.  모든 건물이 연결되어 있다는 보장이 있어 도달 불가를 따로 처리하지 않아도 된다.

<br>

### 🖥 소스 코드

```py
from collections import deque
from sys import stdin

n, m = map(int, stdin.readline().split())
board = [[int(1e9)] * (n + 1) for _ in range(n + 1)]

for i in range(m):
    a, b = map(int, stdin.readline().split())
    board[a][b] = 1
    board[b][a] = 1

for k in range(1, n + 1):
    for i in range(1, n + 1):
        for j in range(1, n + 1):
            if i != j:
                board[i][j] = min(board[i][j], board[i][k] + board[k][j])



def solve(chicken):
    visited = [1 for _ in range(n + 1)]
    visited[0] = 0
    for i in range(2):
        visited[chicken[i]] = 0

    res = 0
    for i in range(1, n + 1):
        if visited[i] == 1:
            temp = min(board[i][chicken[0]], board[i][chicken[1]])
            res += temp * 2
            visited[i] = -1

    return res


ans = [-1, -1, int(1e9)]
for i in range(1, n + 1):
    for j in range(i + 1, n + 1):
        res = solve((i, j))
        if res < ans[2]:
            ans = [i, j, res]

print(*ans)
```

<br>

### 💾 느낀점

1.  **N이 100이면 세 겹 반복을 두 번 돌려도 된다**는 감이 이제 좀 생겼다.  
    범위를 보고 어떤 풀이가 통할지 먼저 가늠하는 습관이 붙는 것 같다.

2.  출력 우선순위를 따로 처리하지 않아도 되는 게 좋았다.  
    **작은 번호부터 도는 순서 + 엄격한 부등호** 조합이면 저절로 해결된다.

3.  왕복이라 2를 곱해야 한다는 걸 놓치면 답이 정확히 절반이 된다.  
    문제에 "왕복"이라고 굵게 적혀 있는 이유가 있었다.

4.  대각선을 0으로 초기화하지 않았는데도 답이 맞았다.  
    `i != j` 조건 때문에 대각선이 계산에 끼어들지 않는 구조였기 때문이다.
