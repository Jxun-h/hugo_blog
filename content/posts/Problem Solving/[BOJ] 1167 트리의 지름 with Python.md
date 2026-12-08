---
author: ["Jxun-h"]
title: "[BOJ] 1167 트리의 지름 with Python"
date: "2026-12-08 08:30:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "BFS", "DFS", "트리", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1167" target="_blank">BOJ 1167 트리의 지름</a>

<br>

### 💡 조건

1.  **트리의 지름**이란 트리에서 임의의 두 점 사이의 거리 중 **가장 긴 것**을 말한다.

2.  첫 번째 줄에 트리의 정점의 개수 V가 주어진다. (2 ≤ V ≤ 100,000)

3.  둘째 줄부터 V개의 줄에 걸쳐 간선의 정보가 주어진다.  
    먼저 **정점 번호**가 주어지고, 이어서 **정점번호와 그 정점까지의 거리**가 두 개씩 주어진다.

4.  각 줄의 마지막에는 **-1** 이 입력으로 주어진다.

5.  주어지는 거리는 모두 10,000 이하의 자연수이다.

6.  첫째 줄에 트리의 지름을 출력한다.

7.  **BFS, DFS, 트리 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
1 3 2 -1
2 4 4 -1
3 1 2 4 3 -1
4 2 4 3 3 5 6 -1
5 4 6 -1
```

#### 실행결과 1

```py
11
```

<br>

### ⌨️ 문제 풀이

1.  트리의 지름은 **아무 정점에서나 가장 먼 정점을 찾고, 거기서 다시 가장 먼 정점까지의 거리**를 재면 된다.  
    탐색을 두 번만 돌리면 끝나는 성질이다.

2.  모든 쌍을 다 재려면 10만 × 10만이라 말이 안 된다. 그래서 이 성질이 꼭 필요하다.

3.  입력 형식이 까다롭다. 한 줄이 `정점 (이웃 거리)* -1` 이라 **쌍의 개수가 `(길이 - 2) // 2`** 다.

    ```py
    for _ in range((length - 2) // 2):
        graph[node].add((data[to_node], data[cost]))
        graph[data[to_node]].add((node, data[cost]))
        to_node += 2
        cost += 2
    ```

4.  맨 앞 정점 번호와 맨 뒤 -1 을 빼고 2로 나눈 값이 이웃 수다. 인덱스를 2씩 밀면서 읽는다.

5.  간선은 양방향이라 양쪽에 모두 넣는다.

6.  `bfs(root)` 는 거리가 가장 먼 정점과 그 거리를 `(정점, 거리)` 로 돌려준다.  
    큐에 `(정점, 지금까지의 거리)` 를 같이 넣어 가중치를 누적한다.

    ```py
    q.append((node, cost + dist))
    if cost + dist > res[1]:
        res = (node, cost + dist)
    ```

7.  먼저 1번에서 한 번 돌려 가장 먼 정점을 찾고, **그 정점에서 다시 돌려** 나온 거리가 지름이다.

    ```py
    root = bfs(1)
    res = bfs(root[0])
    print(res[1])
    ```

8.  간선 가중치가 있지만 트리라 경로가 유일하므로 BFS 로 거리를 재도 문제가 없다.  
    사이클이 없으니 한 번 방문한 정점은 다시 볼 이유가 없다.

9.  정점이 10만 개라 재귀 DFS 는 깊이가 위험하다. 큐를 쓰는 쪽이 안전하다.

<br>

### 🖥 소스 코드

```py
from collections import deque
from sys import stdin

n = int(stdin.readline())
graph = [set() for _ in range(n + 1)]
max_dist = 0

# 데이터 전처리
for _ in range(n):
    data = list(map(int, stdin.readline().split()))

    node = data[0]
    length = len(data)
    to_node, cost = 1, 2
    for _ in range((length - 2) // 2):
        if data[to_node] not in graph[node]:
            graph[node].add((data[to_node], data[cost]))
            graph[data[to_node]].add((node, data[cost]))

        to_node += 2
        cost += 2


# 탐색
def bfs(root):
    global max_dist
    q = deque()
    q.append((root, 0))
    visited = set()
    visited.add(root)
    res = (0, 0)

    while q:
        now, dist = q.popleft()
        for node, cost in graph[now]:
            if node not in visited:
                q.append((node, cost + dist))
                visited.add(node)
                if cost + dist > res[1]:
                    res = (node, cost + dist)

    return res


# 실행
root = bfs(1)
res = bfs(root[0])
print(res[1])
```

<br>

### 💾 느낀점

1.  **"가장 먼 곳에서 다시 가장 먼 곳"** 이라는 성질을 알고 있느냐가 전부인 문제였다.  
    모르면 어떻게 손을 대야 할지 감이 안 온다.

2.  가중치가 있는데도 BFS 로 괜찮은 이유는 **트리라서 경로가 하나뿐**이기 때문이다.  
    일반 그래프였으면 다익스트라를 써야 했다.

3.  입력 파싱이 탐색보다 더 번거로웠다. `(길이 - 2) // 2` 를 계산하는 부분에서 한 번 틀렸다.  
    이런 형식은 예제 한 줄을 손으로 세어 보고 시작하는 게 빠르다.

4.  정점이 10만 개라 처음부터 재귀는 포기했다.  
    트리 문제에서 N이 10만이면 반복문으로 가는 게 거의 정답인 것 같다.
