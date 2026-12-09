---
author: ["Jxun-h"]
title: "[BOJ] 2887 행성 터널 with Python"
date: "2026-12-09 08:52:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "정렬", "최소 스패닝 트리", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2887" target="_blank">BOJ 2887 행성 터널</a>

<br>

### 💡 조건

1.  행성 N개가 3차원 좌표 위의 점으로 주어진다.

2.  두 행성 A, B를 터널로 연결하는 비용은 **min(|xA-xB|, |yA-yB|, |zA-zB|)** 이다.

3.  터널 N-1개로 모든 행성을 연결할 때의 **최소 비용**을 출력한다.

4.  N은 100,000 이하이고 좌표의 절댓값은 10^9 이하이다.

5.  **정렬, 최소 스패닝 트리 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
11 -15 -15
14 -5 -15
-1 -1 -5
10 -4 -1
19 -4 19
```

#### 실행결과 1

```py
4
```

<br>

### ⌨️ 문제 풀이

1.  모든 쌍을 간선으로 만들면 50억 개가 되어 손도 댈 수 없다. **간선을 줄여야** 한다.

2.  비용이 **세 축의 거리 중 최솟값**이라는 점이 열쇠다.
    x축으로 정렬했을 때 **인접하지 않은 두 점**을 잇는 간선은,
    그 사이에 낀 점과의 간선들로 대체할 수 있어 최소 신장 트리에 필요하지 않다.

3.  그래서 **축별로 정렬한 뒤 인접한 쌍만** 간선으로 만든다.
    간선이 3 × (N-1)개로 줄어든다.

    ```py
    for i in range(n - 1):
        edges.append((x[i + 1][0] - x[i][0], x[i + 1][1], x[i][1]))
        edges.append((y[i + 1][0] - y[i][0], y[i + 1][1], y[i][1]))
        edges.append((z[i + 1][0] - z[i][0], z[i + 1][1], z[i][1]))
    ```

4.  남은 것은 평범한 **크루스칼**이다. 간선을 비용순으로 정렬하고,
    두 끝점의 루트가 다르면 합치면서 비용을 더한다.

5.  유니온 파인드는 `find_parent` 에서 **경로 압축**을 한다.
    찾아가는 길의 부모를 루트로 바꿔 두어 다음 탐색을 짧게 만든다.

6.  행성 10만 개 입력도 1초 안쪽이었다. 비용은 정렬이 대부분 차지한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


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


def solution(n):
    parent = [0] * (n + 1)
    for i in range(1, n + 1):
        parent[i] = i

    x, y, z, edges = [], [], [], []

    for i in range(1, n + 1):
        a, b, c = map(int, stdin.readline().split())
        x.append((a, i))
        y.append((b, i))
        z.append((c, i))

    x.sort()
    y.sort()
    z.sort()

    for i in range(n - 1):
        edges.append((x[i + 1][0] - x[i][0], x[i + 1][1], x[i][1]))
        edges.append((y[i + 1][0] - y[i][0], y[i + 1][1], y[i][1]))
        edges.append((z[i + 1][0] - z[i][0], z[i + 1][1], z[i][1]))

    edges.sort()
    res = 0

    for edge in edges:
        cost, a, b = edge

        if find_parent(parent, a) != find_parent(parent, b):
            union_parent(parent, a, b)
            res += cost

    return res


print(solution(int(stdin.readline())))
```

<br>

### 💾 느낀점

"간선을 어떻게 줄일까"가 전부인 문제였다.
비용이 최솟값으로 정의된 덕분에 축별 인접쌍만 남겨도 된다는 점이 재미있었다.
