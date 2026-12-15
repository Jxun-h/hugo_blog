---
author: ["Jxun-h"]
title: "[BOJ] 1865 웜홀 with Python"
date: "2026-12-15 21:31:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "벨만-포드", "그래프 이론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1865" target="_blank">BOJ 1865 웜홀</a>

<br>

### 💡 조건

1.  지점 사이에 **도로(양방향, 시간 증가)** 와 **웜홀(단방향, 시간 감소)** 이 있다.

2.  출발 지점으로 돌아왔을 때 **시간이 되돌아가 있는 경우**가 있는지 판정한다.

3.  가능하면 `YES`, 아니면 `NO` 를 출력한다.

4.  **벨만-포드, 그래프 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
3 3 1
1 2 2
1 3 4
2 3 1
3 1 3
3 2 1
1 2 3
2 3 4
3 1 8
```

#### 실행결과 1

```py
NO
YES
```

<br>

### ⌨️ 문제 풀이

1.  웜홀은 **음수 가중치 간선**이다. 시간이 되돌아간다는 것은 **음수 사이클**이 있다는 뜻이다.

2.  음수 간선이 있으므로 다익스트라를 쓸 수 없고, **벨만-포드**로 푼다.

3.  모든 간선을 **정점 수 - 1번** 반복해 거리를 갱신한다.

    ```py
    for _ in range(len(graph) - 1):
        for node in graph:
            for neigh in graph[node]:
                if dist[neigh] > dist[node] + graph[node][neigh]:
                    dist[neigh] = dist[node] + graph[node][neigh]
    ```

4.  그러고도 **한 번 더 갱신되면** 음수 사이클이 있는 것이다.

    ```py
    if dist[neigh] > dist[node] + graph[node][neigh]:
        return True
    ```

5.  N-1번이면 모든 최단 경로가 확정되는데, 그 뒤에도 줄어든다면 끝없이 줄어든다는 뜻이기 때문이다.

6.  도로는 양방향이므로 간선을 두 개 넣고, 웜홀은 음수로 한 방향만 넣는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


def solve(graph, root):
    dist = {}
    for node in graph:
        dist[node] = int(2e9)
    dist[root] = 0

    for _ in range(len(graph) - 1):
        for node in graph:
            for neigh in graph[node]:
                if dist[neigh] > dist[node] + graph[node][neigh]:
                    dist[neigh] = dist[node] + graph[node][neigh]

    for node in graph:
        for neigh in graph[node]:
            if dist[neigh] > dist[node] + graph[node][neigh]:
                return True

    return False


for _ in range(int(stdin.readline())):
    n, m, w = map(int, stdin.readline().split())
    graph = {}

    for __ in range(m):
        s, e, t = map(int, stdin.readline().split())
        if s not in graph:
            graph[s] = {}

        if e in graph[s]:
            if graph[s][e] > t:
                graph[s][e] = t
        else:
            graph[s][e] = t

        if e not in graph:
            graph[e] = {}

        if s in graph[e]:
            if graph[e][s] > t:
                graph[e][s] = t
        else:
            graph[e][s] = t

    for __ in range(w):
        s, e, t = map(int, stdin.readline().split())
        if s not in graph:
            graph[s] = {}

        if e in graph[s]:
            if graph[s][e] > -t:
                graph[s][e] = -t
        else:
            graph[s][e] = -t

    if solve(graph, 1) is True:
        print('YES')
    else:
        print('NO')
```

<br>

### 💾 느낀점

"시간이 되돌아간다"를 음수 사이클로 바꿔 읽는 것이 이 문제의 출발점이었다.
벨만-포드가 왜 N-1번 돌고 한 번 더 확인하는지도 이 문제를 풀며 정리가 됐다.
