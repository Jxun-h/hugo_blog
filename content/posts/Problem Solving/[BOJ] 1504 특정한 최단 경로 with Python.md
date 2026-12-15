---
author: ["Jxun-h"]
title: "[BOJ] 1504 특정한 최단 경로 with Python"
date: "2026-12-15 21:23:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "다익스트라", "그래프 이론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1504" target="_blank">BOJ 1504 특정한 최단 경로</a>

<br>

### 💡 조건

1.  방향 없는 그래프에서 **1번에서 N번까지** 최단 경로로 이동한다.

2.  단, 주어진 **두 정점 v1, v2를 반드시 거쳐야** 한다.

3.  정점을 여러 번 지나도 된다. 그런 경로가 없으면 **-1** 을 출력한다.

4.  **다익스트라, 그래프 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4 6
1 2 3
2 3 3
3 4 1
1 3 5
2 4 5
1 4 4
2 3
```

#### 실행결과 1

```py
7
```

<br>

### ⌨️ 문제 풀이

1.  반드시 거쳐야 하는 두 정점이 있으므로, 경로는 두 가지 순서뿐이다.
    **1 → v1 → v2 → N** 또는 **1 → v2 → v1 → N** 이다.

2.  그래서 **1, v1, v2에서 각각 다익스트라**를 돌려 모든 거리를 구해 둔다.

    ```py
    origin = solve(1)
    o_dijk = solve(o)
    p_dijk = solve(p)
    ```

3.  두 순서의 합을 각각 구해 작은 쪽을 고른다.

    ```py
    ans = min((origin[o] + o_dijk[p] + p_dijk[n]), (origin[p] + p_dijk[o] + o_dijk[n]))
    ```

4.  도달할 수 없는 구간이 있으면 거리가 초기값(매우 큰 수)으로 남는다.
    합이 그 값 이상이면 **-1** 을 출력한다.

5.  다익스트라는 우선순위 큐로 구현했고, 이미 더 짧은 거리가 기록된 정점은 건너뛴다.

6.  간선을 다시 지나도 되므로 **구간을 나눠 더해도** 최단 경로가 보장된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
import heapq

n, e = map(int, stdin.readline().split())
nodes = [[] for _ in range(n + 1)]

for i in range(e):
    a, b, c = map(int, stdin.readline().split())
    nodes[a].append((b, c))
    nodes[b].append((a, c))

o, p = map(int, stdin.readline().split())


def solve(s):
    dist = [int(1e9) for _ in range(n + 1)]
    q = []
    heapq.heappush(q, (0, s))
    dist[s] = 0

    while q:
        d, now = heapq.heappop(q)

        if dist[now] > d:
            continue

        for i in nodes[now]:
            cost = d + i[1]

            if dist[i[0]] > cost:
                dist[i[0]] = cost
                heapq.heappush(q, (cost, i[0]))

    return dist


origin = solve(1)
o_dijk = solve(o)
p_dijk = solve(p)
ans = min((origin[o] + o_dijk[p] + p_dijk[n]), (origin[p] + p_dijk[o] + o_dijk[n]))

if ans >= int(1e9):
    print(-1)
else:
    print(ans)
```

<br>

### 💾 느낀점

"반드시 거쳐야 하는 정점"이 둘뿐이라 경로를 세 구간으로 쪼갤 수 있다는 점이 핵심이었다.
간선 재사용이 허용되기 때문에 구간별 최단 거리를 그냥 더해도 된다는 조건도 함께 확인해야 했다.
