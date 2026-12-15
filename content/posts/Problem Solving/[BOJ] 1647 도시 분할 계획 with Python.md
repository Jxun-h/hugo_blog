---
author: ["Jxun-h"]
title: "[BOJ] 1647 도시 분할 계획 with Python"
date: "2026-12-15 21:23:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "최소 스패닝 트리", "그래프 이론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1647" target="_blank">BOJ 1647 도시 분할 계획</a>

<br>

### 💡 조건

1.  집 N개와 길 M개로 이루어진 마을을 **두 개로 분리**한다.

2.  각 마을 안에서는 모든 집이 연결돼 있어야 하고, 남은 길의 **유지비 합을 최소**로 한다.

3.  그 최솟값을 출력한다.

4.  **최소 스패닝 트리, 그래프 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
7 12
1 2 3
1 3 2
3 2 1
2 5 2
3 4 4
7 3 6
5 1 5
1 6 2
6 4 1
6 5 3
4 5 3
6 7 4
```

#### 실행결과 1

```py
8
```

<br>

### ⌨️ 문제 풀이

1.  먼저 전체를 잇는 **최소 스패닝 트리**를 만든다.

2.  마을을 둘로 나누려면 트리에서 **간선 하나를 끊으면** 된다.
    비용을 가장 줄이려면 **가장 비싼 간선**을 끊는다.

    ```py
    print(result - last)
    ```

3.  크러스컬은 간선을 **싼 것부터** 고르므로, 마지막에 고른 간선이 트리에서 가장 비싸다.
    따로 찾지 않고 그 값을 빼면 된다.

4.  사이클 판정은 유니온 파인드로 하고, 경로 압축을 넣었다.

5.  트리에서 간선 하나를 끊으면 **반드시 두 덩어리**가 되고, 각 덩어리는 그대로 연결돼 있다.
    그래서 조건이 자동으로 지켜진다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


def find_parent(parent, x):
    if parent[x - 1] != x:
        parent[x - 1] = find_parent(parent, parent[x - 1])
    return parent[x - 1]


def union_parent(parent, a, b):
    a = find_parent(parent, a)
    b = find_parent(parent, b)

    if a < b:
        parent[b - 1] = a
    else:
        parent[a - 1] = b


e, v = map(int, stdin.readline().split())
parent = [_ for _ in range(1, e + 1)]
edges = []

for _ in range(v):
    a, b, c = map(int, stdin.readline().split())
    edges.append((c, a, b))

edges.sort()

result = 0
last = 0

for x in edges:
    cost, a, b = x

    if find_parent(parent, a) != find_parent(parent, b):
        union_parent(parent, a, b)
        result += cost
        last = cost

print(result - last)
```

<br>

### 💾 느낀점

"둘로 나눈다"를 "트리에서 간선 하나를 끊는다"로 바꿔 읽는 것이 핵심이었다.
크러스컬이 싼 간선부터 고른다는 성질 덕분에 가장 비싼 간선을 따로 찾지 않아도 됐다.
