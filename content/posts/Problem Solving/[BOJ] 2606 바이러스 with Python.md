---
author: ["Jxun-h"]
title: "[BOJ] 2606 바이러스 with Python"
date: "2026-12-07 17:15:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "DFS", "BFS", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2606" target="_blank">BOJ 2606 바이러스</a>

<br>

### 💡 조건

1.  웜 바이러스는 네트워크를 통해 전파되는데, 한 컴퓨터가 웜 바이러스에 걸리면 그 컴퓨터와 **네트워크 상에서 연결되어 있는 모든 컴퓨터**가 웜 바이러스에 걸리게 된다.

2.  어느 날 **1번 컴퓨터가 웜 바이러스에 걸렸을 때**, 1번 컴퓨터를 통해 웜 바이러스에 걸리게 되는 **컴퓨터의 수**를 구한다.

3.  첫째 줄에는 컴퓨터의 수가 주어진다. 컴퓨터의 수는 **100 이하**인 양의 정수이고 각 컴퓨터에는 1번부터 차례대로 번호가 매겨진다.

4.  둘째 줄에는 직접 연결되어 있는 컴퓨터 쌍의 수가 주어지고, 이어서 그 수만큼 컴퓨터의 번호 쌍이 주어진다.

5.  1번 컴퓨터는 세는 **대상에서 제외**한다.

6.  **DFS, BFS 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
7
6
1 2
2 3
1 5
5 2
5 6
4 7
```

#### 실행결과 1

```py
4
```

<br>

### ⌨️ 문제 풀이

1.  1번과 **연결되어 있는 정점의 개수**를 세는 문제다. 연결 요소 하나를 통째로 훑으면 된다.

2.  인접 리스트 `arr` 은 길이가 `n + 1` 이지만, 번호 `x` 의 이웃을 `arr[x - 1]` 에 넣는 방식으로 썼다.  
    0번 칸부터 쓰는 셈이다.

    ```py
    arr[x - 1].append(y)
    arr[y - 1].append(x)
    ```

3.  간선을 다 받은 뒤 각 리스트를 정렬한다. 개수만 세는 문제라 순서가 답에 영향을 주지는 않는다.

4.  `dfs` 는 들어오자마자 `visited[root_node - 1]` 을 켜고, 이웃 중 아직 안 간 곳으로 재귀를 돌린다.

5.  1번에서 출발하므로 `dfs(arr, 1, visited)` 한 번만 부르면 1번이 속한 덩어리 전체가 켜진다.

6.  마지막에 `visited` 에서 `True` 인 것만 모아 길이를 세고, **1번 자신은 빼야 하므로 1을 뺀다.**

    ```py
    result = [x for x in visited if x is True]
    print(len(result) - 1)
    ```

7.  1번과 아무도 연결되어 있지 않으면 `visited` 에 `True` 가 하나뿐이라 0이 출력된다.

8.  컴퓨터가 100대뿐이라 재귀 깊이도 깊어야 100이다. 한도를 따로 올릴 필요가 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip())
k = int(stdin.readline().rstrip())
arr = [[] for _ in range(n + 1)]
for step in range(k):
    x, y = map(int, stdin.readline().split())
    arr[x - 1].append(y)
    arr[y - 1].append(x)

for step in arr:
    step.sort()


def dfs(arr, root_node, visited):
    visited[root_node - 1] = True

    for step in arr[root_node - 1]:
        if not visited[step - 1]:
            dfs(arr, step, visited)


visited = [False] * len(arr)
dfs(arr, 1, visited)
result = [x for x in visited if x is True]
print(len(result) - 1)
```

<br>

### 💾 느낀점

1.  연결 요소 하나만 세면 되는 가장 단순한 형태라 금방 풀렸다.  
    DFS 든 BFS 든 아무거나 써도 되는 문제였다.

2.  인접 리스트 인덱스를 `x - 1` 로 쓰다 보니 코드 곳곳에서 `-1` 이 붙어 지저분해졌다.  
    번호가 1부터면 그냥 0번 칸을 비워 두는 쪽이 읽기 편한 것 같다.

3.  **1번 자신을 빼야 한다**는 조건이 답을 1 차이로 만든다.  
    문제에서 "1번 컴퓨터를 통해 걸리게 되는"이라고 못 박아 둔 이유가 있었다.

4.  `visited` 를 리스트 컴프리헨션으로 걸러서 세는 건 좀 돌아가는 방식이다.  
    `sum(visited)` 로도 되는데, 이때는 `True` 가 1로 더해진다는 걸 알고 있어야 한다.
