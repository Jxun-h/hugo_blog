---
author: ["Jxun-h"]
title: "[BOJ] 1261 알고스팟 with Python"
date: "2026-12-15 21:18:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "다익스트라", "그래프 이론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1261" target="_blank">BOJ 1261 알고스팟</a>

<br>

### 💡 조건

1.  N × M 미로에서 **0은 빈 방**, **1은 벽**이다.

2.  벽은 부수면 지나갈 수 있고, 한 번 부술 때마다 비용 1이 든다.

3.  (1,1)에서 (N,M)까지 가려면 **최소 몇 개의 벽**을 부숴야 하는지 출력한다.

4.  **다익스트라, 그래프 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 3
011
111
110
```

#### 실행결과 1

```py
3
```

#### 예제 2

```py
4 2
0001
1000
```

#### 실행결과 2

```py
0
```

#### 예제 3

```py
6 6
001111
010000
001111
110001
011010
100010
```

#### 실행결과 3

```py
2
```

<br>

### ⌨️ 문제 풀이

1.  칸을 정점으로 보고 **벽을 부수는 횟수를 거리**로 두면 최단 경로 문제가 된다.

2.  빈 방으로 가면 비용 0, 벽으로 가면 비용 1이므로 **간선의 가중치가 0 또는 1**이다.

3.  **우선순위 큐**를 써서 비용이 적은 칸부터 꺼낸다.

    ```py
    if board[nx][ny] == 1:
        heapq.heappush(q, (cnt + 1, nx, ny))
    else:
        heapq.heappush(q, (cnt, nx, ny))
    ```

4.  목적지에 도착하면 그때의 비용이 후보가 된다.
    우선순위 큐에서 꺼낸 순간이 최솟값이므로 거기서 멈춰도 된다.

5.  가중치가 0과 1뿐이면 **덱(deque)** 을 써서 0은 앞에, 1은 뒤에 넣는 방법(0-1 BFS)으로도 풀 수 있다.
    우선순위 큐 없이 같은 결과가 나온다.

6.  방문 표시를 큐에 넣는 시점에 해 두면 같은 칸이 여러 번 들어가지 않는다.

<br>

### 🖥 소스 코드

```py
import heapq
from sys import stdin

m, n = map(int, stdin.readline().split())
board, dx, dy = [], [1, 0, 0, -1], [0, -1, 1, 0]
ans = int(1e9)

for _ in range(n):
    board.append(list(map(int, list(stdin.readline().rstrip()))))


def solve():
    global ans
    q = []
    heapq.heappush(q, (0, 0, 0))
    visited = set()
    visited.add((0, 0))

    while q:
        cnt, x, y = heapq.heappop(q)

        if (x, y) == (n - 1, m - 1):
            ans = min(ans, cnt)

        for i in range(4):
            nx, ny = x + dx[i], y + dy[i]
            if -1 < nx < n and -1 < ny < m:
                if (nx, ny) not in visited:
                    if board[nx][ny] == 1:
                        heapq.heappush(q, (cnt + 1, nx, ny))
                    else:
                        heapq.heappush(q, (cnt, nx, ny))

                visited.add((nx, ny))


solve()
print(ans)
```

<br>

### 💾 느낀점

"벽을 부수는 횟수"를 거리로 바꿔 보면 익숙한 최단 경로 문제가 된다는 점이 핵심이었다.
가중치가 0과 1뿐이라는 성질을 알면 덱으로 더 가볍게 풀 수 있다는 것도 함께 정리해 두었다.
