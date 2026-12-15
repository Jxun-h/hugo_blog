---
author: ["Jxun-h"]
title: "[BOJ] 11438 LCA 2 with Python"
date: "2026-12-15 22:17:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "트리", "희소 배열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11438" target="_blank">BOJ 11438 LCA 2</a>

<br>

### 💡 조건

1.  정점 N개짜리 트리에서 두 노드의 **가장 가까운 공통 조상(LCA)** 을 구한다.

2.  질의가 M개 주어진다. N과 M은 100,000 이하다.

3.  **트리, 희소 배열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
15
1 2
1 3
2 4
3 7
6 2
3 8
4 9
2 5
5 11
7 13
10 4
11 15
12 5
14 7
6
6 11
10 9
2 6
7 6
8 13
8 15
```

#### 실행결과 1

```py
2
4
2
1
3
1
```

<br>

### ⌨️ 문제 풀이

1.  질의가 10만 개라 **한 칸씩 올라가는 방식으로는 느리다.**

2.  그래서 **2의 거듭제곱 칸 위의 조상**을 미리 표로 만들어 둔다(희소 배열).

    ```py
    tree = [[0 for _ in range(LOG)] for _ in range(n+1)]
    ```

3.  먼저 BFS로 각 노드의 **깊이**와 **부모**를 구한다.

4.  `tree[v][k] = tree[tree[v][k-1]][k-1]` 로 표를 채운다.
    2^k 칸 위는 **2^(k-1) 칸을 두 번** 올라간 것과 같다.

5.  질의에서는 **깊이를 먼저 맞추고**, 두 노드가 갈라질 때까지 큰 폭부터 함께 올린다.

6.  한 번의 질의가 로그 시간이라 10만 개도 견딘다.

<br>

### 🖥 소스 코드

```py
import sys
input = sys.stdin.readline

max_depth = 100000
LOG = 21

n = int(input())

graph = [[] for _ in range(n+1)]

for _ in range(n-1):
    a, b = map(int, input().split())
    graph[a].append(b)
    graph[b].append(a)

tree = [[0 for _ in range(LOG)] for _ in range(n+1)]

visit = [1]
level = [-1 for _ in range(n+1)]
level[1] = 0

while visit:
    now = visit.pop()

    for next_node in graph[now]:
        if level[next_node] != -1:
            continue

        level[next_node] = level[now] + 1
        tree[next_node][0] = now
        visit.append(next_node)

for i in range(1, LOG):
    for j in range(1, n+1):
        tree[j][i] = tree[tree[j][i - 1]][i - 1]


m = int(input())

for _ in range(m):
    a, b = map(int, input().split())

    if level[a] < level[b]:
        a, b = b, a

    for i in range(LOG-1, -1, -1):
        if level[a] - level[b] >= 2 ** i:
            a = tree[a][i]

    if a == b:
        print(a)
        continue

    for i in range(LOG-1, -1, -1):
        if tree[a][i] != tree[b][i]:
            a = tree[a][i]
            b = tree[b][i]

    print(tree[a][0])
```

<br>

### 💾 느낀점

한 칸씩 올라가는 방식에서 "2의 거듭제곱만큼 건너뛴다"로 바꾸는 것이 이 문제의 핵심이었다.
표를 만드는 식이 거듭제곱의 분할 정복과 같은 꼴이라, 1629(곱셈)에서 본 발상과 이어진다.
