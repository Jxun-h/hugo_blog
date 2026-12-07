---
author: ["Jxun-h"]
title: "[BOJ] 11725 트리의 부모 찾기 with Python"
date: "2026-12-07 18:08:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "BFS", "트리", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11725" target="_blank">BOJ 11725 트리의 부모 찾기</a>

<br>

### 💡 조건

1.  **루트 없는 트리**가 주어진다.

2.  이때 트리의 **루트를 1이라고 정했을 때**, 각 노드의 부모를 구한다.

3.  첫째 줄에 노드의 개수 N (2 ≤ N ≤ 100,000)이 주어진다.

4.  둘째 줄부터 N-1개의 줄에 트리 상에서 연결된 두 정점이 주어진다.

5.  첫째 줄부터 N-1개의 줄에 각 노드의 부모 노드 번호를 **2번 노드부터 순서대로** 출력한다.

6.  **BFS, 트리 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
7
1 6
6 3
3 5
4 1
2 4
4 7
```

#### 실행결과 1

```py
4
6
1
3
1
4
```

#### 예제 2

```py
12
1 2
1 3
2 4
3 5
3 6
4 7
4 8
5 9
5 10
6 11
6 12
```

#### 실행결과 2

```py
1
1
2
3
3
4
4
5
5
6
6
```

<br>

### ⌨️ 문제 풀이

1.  입력으로 주어지는 간선에는 **방향이 없다.** 부모와 자식이 어느 쪽인지 알 수 없다.  
    그래서 1번에서 출발해 탐색하면서 **먼저 도착한 쪽을 부모로** 기록한다.

2.  인접 리스트 `arr` 에 양방향으로 넣는다. 노드 번호가 1부터라 길이는 `n + 1` 로 잡는다.

3.  `bfs(1)` 로 루트에서 시작한다. 큐에서 꺼낸 `now` 의 이웃 중 아직 안 간 노드가 있으면 **그 노드의 부모가 `now`** 다.

    ```py
    if i not in visited:
        res[i].append(now)
        visited.add(i)
        q.append(i)
    ```

4.  방문 처리는 집합 `visited` 로 한다. 큐에 넣는 순간 추가해야 같은 노드가 여러 번 들어가지 않는다.

5.  트리라 사이클이 없으니 한 노드에 부모가 두 번 기록될 일은 없다.

6.  출력은 2번부터 N번까지 `res[i]` 를 찍으면 된다.  
    `res[i]` 에 값이 하나뿐이라 `print(*res[i])` 로 풀어 쓴다.

7.  **DFS 로 풀면 재귀 깊이가 10만까지** 갈 수 있다. 한 줄로 늘어선 트리가 입력으로 들어올 수 있기 때문이다.  
    BFS 로 짜면 이 걱정이 없다.

8.  노드가 10만 개라도 간선이 N-1개뿐이라 한 번 훑으면 끝난다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from collections import deque

n = int(stdin.readline())
arr = [[] for _ in range(n + 1)]
for i in range(n - 1):
    a, b = map(int, stdin.readline().split())
    arr[b].append(a)
    arr[a].append(b)

res = [[] for _ in range(n + 1)]


def bfs(root):
    q = deque()
    q.append(root)
    visited = set()
    visited.add(root)

    while q:
        now = q.popleft()
        for i in arr[now]:
            if i not in visited:
                res[i].append(now)
                visited.add(i)
                q.append(i)


bfs(1)
for i in range(2, n + 1):
    print(*res[i])
```

<br>

### 💾 느낀점

1.  **루트를 정하면 방향 없는 트리가 방향 있는 트리가 된다**는 게 이 문제의 전부였다.  
    탐색하면서 먼저 도착한 쪽이 부모라는 사실이 당연한데도 처음엔 바로 떠오르지 않았다.

2.  노드가 10만 개라서 DFS 는 재귀 깊이가 위험하다.  
    한도를 올려도 되지만 **BFS 로 짜면 애초에 생각할 필요가 없어서** 이 쪽을 골랐다.

3.  `res` 를 리스트의 리스트로 잡은 건 지금 보면 과했다. 부모는 하나뿐이니 정수 배열이면 충분했다.  
    대신 `print(*res[i])` 로 바로 찍을 수 있어서 출력은 편했다.

4.  방문 처리를 집합으로 했는데 노드 번호가 1부터 N까지 연속이라 리스트가 더 빨랐을 것 같다.  
    10만 개 정도면 둘 다 괜찮았다.
