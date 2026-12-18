---
author: ["Jxun-h"]
title: "[BOJ] 21924 도시 건설 with Python"
date: "2026-12-18 09:58:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "최소 스패닝 트리", "그래프 이론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/21924" target="_blank">BOJ 21924 도시 건설</a>

<br>

### 💡 조건

1.  건물의 개수 **N** (3 ≤ N ≤ 10⁵)과 양방향 도로의 개수 **M**이 주어진다.

2.  각 도로는 두 건물 **a, b**를 비용 **c**로 연결하며, 모든 건물이 연결되도록 최소 비용의 도로만 남기려 한다.

3.  절약할 수 있는 최대 비용을 출력하고, 모든 건물을 연결할 수 없으면 `-1` 을 출력한다.

4.  **최소 스패닝 트리, 그래프 이론 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
7 9
1 2 15
2 3 7
1 3 3
1 4 8
3 5 6
4 5 4
4 6 12
5 7 1
6 7 6
```

#### 실행결과 1

```py
35
```

#### 예제 2

```py
8 10
1 2 4
2 3 9
2 4 9
3 4 4
3 5 1
4 6 14
6 7 5
5 7 3
7 8 7
6 8 3
```

#### 실행결과 2

```py
30
```

#### 예제 3

```py
5 4
1 2 1
2 3 1
3 1 1
4 5 5
```

#### 실행결과 3

```py
-1
```

<br>

### ⌨️ 문제 풀이

1.  모든 건물을 최소 비용으로 연결해야 하므로 **최소 스패닝 트리(크러스컬)** 로 풀이한다.  
    모든 도로의 비용 합 `total` 에서 최소 스패닝 트리 비용 `res` 를 빼면 절약액이 된다.

2.  각 도로 `(c, a, b)` 를 최소 힙 `q` 에 넣으면서 동시에 `total += c` 로 전체 비용을 누적한다.

    ```py
    for _ in range(m):
        a, b, c = map(int, stdin.readline().split())
        heapq.heappush(q, (c, a, b))
        total += c
    ```

3.  `q` 에서 비용이 작은 간선부터 꺼내 `find_parent` 로 두 정점의 대표가 다른지 확인한다.  
    서로 다르면 `union_parent` 로 합치고 `res += c`, 선택한 간선 수 `cnt += 1` 을 갱신한다.

    ```py
    if find_parent(parent, a) != find_parent(parent, b):
        union_parent(parent, a, b)
        res += c
        cnt += 1
    ```

4.  모든 건물이 하나로 이어지려면 간선이 정확히 `n - 1` 개 선택되어야 한다.  
    `cnt == n - 1` 이면 `total - res` 를, 그렇지 않으면 연결 불가이므로 `-1` 을 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin, setrecursionlimit
setrecursionlimit(10 ** 6)
import heapq

n, m = map(int, stdin.readline().split())
parent = [x for x in range(n + 1)]
q = []
visited = [False for _ in range(n + 1)]


def find_parent(parent, x):
    if parent[x] != x:
        parent[x] = find_parent(parent, parent[x])
    return parent[x]


def union_parent(parent, a, b):
    a = find_parent(parent, a)
    b = find_parent(parent, b)

    if a > b:
        parent[a] = b
    else:
        parent[b] = a


res = 0
total = 0
cnt = 0
for _ in range(m):
    a, b, c = map(int, stdin.readline().split())
    heapq.heappush(q, (c, a, b))
    total += c

while q:
    c, a, b = heapq.heappop(q)

    if find_parent(parent, a) != find_parent(parent, b):
        union_parent(parent, a, b)
        res += c
        cnt += 1

if cnt == n - 1:
    print(total - res)
else:
    print(-1)
```

<br>

### 💾 느낀점

6497(전력난)과 마찬가지로 최소 스패닝 트리의 비용이 아니라 절약되는 금액을 구하는 구조였다.
모든 건물이 이어지지 않는 경우를 `cnt == n - 1` 로 판별해 `-1` 을 출력하는 분기만 빠뜨리지 않으면 깔끔하게 정리된다.
