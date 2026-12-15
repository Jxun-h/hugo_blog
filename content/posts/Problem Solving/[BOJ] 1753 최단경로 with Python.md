---
author: ["Jxun-h"]
title: "[BOJ] 1753 최단경로 with Python"
date: "2026-12-15 21:31:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "다익스트라", "그래프 이론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1753" target="_blank">BOJ 1753 최단경로</a>

<br>

### 💡 조건

1.  방향 그래프에서 **시작 정점**부터 다른 모든 정점까지의 **최단 거리**를 구한다.

2.  갈 수 없으면 **INF** 를 출력한다.

3.  정점 20,000개, 간선 300,000개 이하이고 가중치는 10 이하의 자연수다.

4.  **다익스트라, 그래프 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 6
1
5 1 1
1 2 2
1 3 3
2 3 4
2 4 5
3 4 6
```

#### 실행결과 1

```py
0
2
3
7
INF
```

<br>

### ⌨️ 문제 풀이

1.  가중치가 모두 양수이므로 **다익스트라**를 쓴다.

2.  **우선순위 큐**에서 거리가 가장 짧은 정점을 꺼내고, 그 정점을 거쳐 가는 거리를 갱신한다.

    ```py
    cost, now = heapq.heappop(q)
    if distance[now] < cost:
        continue
    ```

3.  이미 더 짧은 거리가 기록돼 있으면 **건너뛴다.** 이 한 줄이 없으면 같은 정점을 여러 번 처리한다.

4.  같은 두 정점 사이에 간선이 여러 개 있을 수 있으므로, 읽을 때 **더 짧은 쪽만 남겼다.**

    ```py
    if graph[f][t] > c:
        graph[f][t] = c
    ```

5.  도달하지 못한 정점은 거리가 초기값으로 남아 있어 INF로 출력한다.

6.  간선이 30만 개라 입력을 `sys.stdin` 으로 읽었다.

<br>

### 🖥 소스 코드

```py
import heapq
from sys import stdin

n, m = map(int, stdin.readline().split())
start = int(stdin.readline())
graph = {x: {} for x in range(1, n + 1)}

for _ in range(m):
    f, t, c = map(int, stdin.readline().split())
    if t in graph[f]:
        if graph[f][t] > c:
            graph[f][t] = c
    else:
        graph[f][t] = c


def solve(root):
    distance = {node: int(1e9) for node in graph.keys()}
    q = []
    heapq.heappush(q, (0, root))

    while q:
        cost, now = heapq.heappop(q)
        if distance[now] < cost:
            continue

        for node, dist in graph[now].items():
            w_dist = dist + cost
            if w_dist < distance[node]:
                distance[node] = w_dist
                heapq.heappush(q, (w_dist, node))

    return distance


distance = solve(start)
for i in range(1, n+1):
    if i == start:
        print(0)
    else:
        print(distance[i]) if distance[i] != int(1e9) else print('INF')
```

<br>

### 💾 느낀점

다익스트라의 기본 형태를 묻는 문제라, 우선순위 큐와 갱신 조건을 정확히 쓰는 연습이 됐다.
중복 간선을 미리 거르는 처리는 없어도 답은 같지만, 큐에 들어가는 양이 줄어든다.
