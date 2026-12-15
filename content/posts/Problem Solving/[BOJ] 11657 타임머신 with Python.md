---
author: ["Jxun-h"]
title: "[BOJ] 11657 타임머신 with Python"
date: "2026-12-15 22:17:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "벨만-포드", "그래프 이론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11657" target="_blank">BOJ 11657 타임머신</a>

<br>

### 💡 조건

1.  도시 N개와 버스 M개가 있고, **이동 시간이 음수일 수도** 있다.

2.  1번 도시에서 나머지 도시로 가는 **가장 빠른 시간**을 출력한다.

3.  **음수 사이클**이 있으면 -1을 출력하고, 갈 수 없으면 -1을 출력한다.

4.  **벨만-포드, 그래프 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 4
1 2 4
1 3 3
2 3 -1
3 1 -2
```

#### 실행결과 1

```py
4
3
```

#### 예제 2

```py
3 4
1 2 4
1 3 3
2 3 -4
3 1 -2
```

#### 실행결과 2

```py
-1
```

#### 예제 3

```py
3 2
1 2 4
1 2 3
```

#### 실행결과 3

```py
3
-1
```

<br>

### ⌨️ 문제 풀이

1.  음수 간선이 있으므로 다익스트라를 쓸 수 없다. **벨만-포드**로 푼다.

2.  모든 간선을 **N번** 반복하며 거리를 갱신한다.

    ```py
    if distance[node] != inf and distance[next_node] > distance[node] + cost:
        distance[next_node] = distance[node] + cost
    ```

3.  **N번째 반복에서도 갱신되면** 음수 사이클이 있는 것이다.

4.  아직 도달하지 못한 정점(거리가 초기값)에서는 갱신하지 않아야 한다.
    그 조건이 없으면 도달 불가능한 곳에서 거리가 퍼져 나간다.

5.  도달하지 못한 도시는 -1을 출력한다.

6.  1865(웜홀)와 같은 알고리즘이고, 그쪽은 사이클 존재 여부만 물었다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m = map(int, stdin.readline().split())
inf = int(1e9)
edges = []
distance = [inf] * (n + 1)

for _ in range(m):
    a, b, c = map(int, stdin.readline().split())
    edges.append((a, b, c))


def be_f(start):
    distance[start] = 0
    for i in range(n):
        for j in range(m):
            node = edges[j][0]
            next_node = edges[j][1]
            cost = edges[j][2]

            if distance[node] != inf and distance[next_node] > distance[node] + cost:
                distance[next_node] = distance[node] + cost
                if i == n - 1:
                    return True
    return False


cycle = be_f(1)
if cycle:
    print(-1)
else:
    for i in range(2, n + 1):
        if distance[i] == inf:
            print(-1)
        else:
            print(distance[i])
```

<br>

### 💾 느낀점

벨만-포드를 쓰는 이유가 음수 간선 때문이라는 점은 분명한데, 도달 불가 조건을 빠뜨리기 쉬웠다.
N번째 반복에서 갱신되는지로 음수 사이클을 판정하는 틀은 웜홀 문제와 같아서 한 번 더 정리됐다.
