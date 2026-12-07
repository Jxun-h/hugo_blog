---
author: ["Jxun-h"]
title: "[BOJ] 1260 DFS와 BFS with Python"
date: "2026-12-07 16:10:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "DFS", "BFS", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1260" target="_blank">BOJ 1260 DFS와 BFS</a>

<br>

### 💡 조건

1.  그래프를 **DFS로 탐색한 결과**와 **BFS로 탐색한 결과**를 출력한다.

2.  방문할 수 있는 정점이 여러 개인 경우에는 **정점 번호가 작은 것을 먼저** 방문하고, 더 이상 방문할 수 있는 점이 없으면 종료한다.

3.  정점 번호는 1번부터 N번까지이다.

4.  첫째 줄에 정점의 개수 N(1 ≤ N ≤ 1,000), 간선의 개수 M(1 ≤ M ≤ 10,000), 탐색을 시작할 정점의 번호 V가 주어진다.

5.  다음 M개의 줄에는 간선이 연결하는 두 정점의 번호가 주어진다.  
    **어떤 두 정점 사이에 여러 개의 간선이 있을 수 있고**, 입력으로 주어지는 간선은 양방향이다.

6.  첫째 줄에 DFS 결과를, 그 다음 줄에 BFS 결과를 출력한다.

7.  **DFS, BFS 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4 5 1
1 2
1 3
1 4
2 4
3 4
```

#### 실행결과 1

```py
1 2 4 3
1 2 3 4
```

#### 예제 2

```py
5 5 3
5 4
5 2
1 2
3 4
3 1
```

#### 실행결과 2

```py
3 1 2 5 4
3 1 4 2 5
```

#### 예제 3

```py
1000 1 1000
999 1000
```

#### 실행결과 3

```py
1000 999
1000 999
```

<br>

### ⌨️ 문제 풀이

1.  DFS 와 BFS 를 **그대로 구현해 보는** 문제다. 두 탐색의 차이를 눈으로 확인하기 좋다.

2.  `graph` 를 N+1 칸의 인접 리스트로 만들고 간선을 양쪽에 모두 넣는다.  
    번호를 1부터 쓰기 위해 한 칸을 더 잡아 둔다.

3.  **작은 번호부터 방문해야 하므로** 간선을 다 받은 뒤 각 리스트를 정렬한다.

    ```py
    for step in graph:
        step.sort()
    ```

4.  `dfs` 는 재귀로 쓴다. 들어오자마자 `visited` 를 켜고 자기 번호를 출력한 뒤, 인접한 정점 중 아직 안 간 곳으로 내려간다.

5.  `bfs` 는 `deque` 에 시작 정점을 넣고 돌린다.  
    꺼낼 때 출력하고, 인접 정점을 큐에 넣는 **그 순간에** 방문 표시를 한다.

    ```py
    for step in graph[k]:
        if not visited[step - 1]:
            q.append(step)
            visited[step - 1] = True
    ```

6.  꺼낼 때 방문 표시를 하면 같은 정점이 큐에 여러 번 들어가 중복 출력이 난다.  
    간선이 중복으로 주어질 수 있는 문제라 더 조심해야 한다.

7.  `visited` 는 길이 N의 배열이라 정점 번호 `v` 는 `v - 1` 로 접근한다.

8.  DFS 와 BFS 가 각각 쓸 방문 배열을 **따로 만들어야** 두 번째 탐색이 제대로 돈다.

9.  출력은 `print(v, end=' ')` 로 한 줄에 이어 찍고, DFS 가 끝난 뒤 `print()` 로 줄을 바꾼다.

<br>

### 🖥 소스 코드

```py
from collections import deque
from sys import stdin

n, m, v = map(int, stdin.readline().rstrip().split())

graph = [[] for _ in range(n + 1)]

for step in range(m):
    x, y = map(int, stdin.readline().split())
    graph[x].append(y)
    graph[y].append(x)

for step in graph:
    step.sort()


def dfs(graph, visited, v):
    visited[v - 1] = True
    print(v, end=' ')
    for step in graph[v]:
        if not visited[step - 1]:
            dfs(graph, visited, step)


def bfs(graph, visited, v):
    q = deque([v])
    visited[v-1] = True

    while q:
        k = q.popleft()
        print(k, end=' ')

        for step in graph[k]:
            if not visited[step - 1]:
                q.append(step)
                visited[step - 1] = True


arr = [False] * n
dfs(graph, arr, v)
print()
visited = [False] * n
bfs(graph, visited, v)
```

<br>

### 💾 느낀점

1.  두 탐색을 한 문제에서 나란히 써 보니 차이가 선명했다.  
    DFS 는 호출 스택이 큐 역할을 하고, BFS 는 `deque` 가 그 역할을 한다는 게 눈에 들어왔다.

2.  **큐에 넣는 순간 방문 표시**를 해야 한다는 건 알고 있었는데, 왜 그래야 하는지는 이 문제에서 확실히 알았다.  
    간선 중복이 있으면 바로 티가 난다.

3.  인접 리스트를 정렬하는 한 줄을 빼먹으면 순서가 입력 순서대로 나와 버린다.  
    "번호가 작은 것부터"라는 조건이 코드에서는 정렬 한 줄이라는 게 재미있었다.

4.  방문 배열을 재활용하려다 두 번째 탐색이 아무것도 출력하지 않아서 한참 봤다.  
    별것 아닌 실수인데 이런 데서 시간을 많이 쓴다.
