---
author: ["Jxun-h"]
title: "[BOJ] 1774 우주신과의 교감 with Python"
date: "2026-12-15 21:31:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "최소 스패닝 트리", "그래프 이론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1774" target="_blank">BOJ 1774 우주신과의 교감</a>

<br>

### 💡 조건

1.  2차원 좌표에 점 N개가 있고, **이미 연결된 쌍 M개**가 주어진다.

2.  모든 점이 연결되도록 **추가로 이어야 하는 통로 길이의 합**을 최소로 한다.

3.  통로의 길이는 두 점 사이의 거리이고, 소수점 둘째 자리까지 출력한다.

4.  **최소 스패닝 트리, 그래프 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4 1
1 1
3 1
2 3
4 3
1 4
```

#### 실행결과 1

```py
4.00
```

<br>

### ⌨️ 문제 풀이

1.  이미 연결된 쌍은 **비용 0으로 이미 선택된 간선**으로 보면 된다.
    유니온 파인드로 먼저 합쳐 두고, 연결된 개수를 센다.

2.  나머지는 모든 점 쌍의 거리를 구해 **크러스컬**로 짧은 것부터 잇는다.

    ```py
    dist = math.sqrt(((x2 - x1) ** 2) + ((y2 - y1) ** 2))
    edges.append((dist, i, j))
    ```

3.  이미 같은 집합이면 건너뛰고, 아니면 합치며 길이를 더한다.

4.  연결된 간선이 **N-1개가 되면** 모두 이어진 것이므로 멈춘다.

5.  점이 N개면 쌍이 N² / 2개라, N이 크면 간선 수가 많아진다. 이 문제의 범위에서는 통한다.

6.  거리가 실수라 합도 실수로 쌓이고, 마지막에 소수점 둘째 자리로 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
import math


def find_parent(parent, x):
    if parent[x] != x:
        parent[x] = find_parent(parent, parent[x])
    return parent[x]


def union_parent(parent, a, b):
    a = find_parent(parent, a)
    b = find_parent(parent, b)

    if a != b:
        parent[b] = a


n, m = map(int, stdin.readline().split())
parent = [x for x in range(n)]
xys = []
edges = []

for _ in range(n):
    x, y = map(int, stdin.readline().split())
    xys.append((x, y))

connected_cnt = 0
for _ in range(m):
    x, y = map(int, stdin.readline().split())
    if find_parent(parent, x - 1) != find_parent(parent, y - 1):
        union_parent(parent, x - 1, y - 1)
        connected_cnt += 1

for i in range(n - 1):
    for j in range(i + 1, n):
        x1, y1 = xys[i]
        x2, y2 = xys[j]
        dist = math.sqrt(((x2 - x1) ** 2) + ((y2 - y1) ** 2))
        edges.append((dist, i, j))

edges.sort(key=lambda x: x[0])

ans = 0
for dist, x, y in edges:
    if find_parent(parent, x) != find_parent(parent, y):
        union_parent(parent, x, y)
        ans += dist
        connected_cnt += 1

    if connected_cnt == n - 1:
        break

print('%.2f' % ans)
```

<br>

### 💾 느낀점

이미 연결된 쌍을 "비용 0 간선"으로 보는 순간 평범한 최소 스패닝 트리가 됐다.
완성 조건을 간선 개수로 세어 두면 중간에 멈출 수 있어서, 남은 간선을 더 보지 않아도 된다.
