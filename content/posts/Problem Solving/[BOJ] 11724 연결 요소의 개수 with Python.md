---
author: ["Jxun-h"]
title: "[BOJ] 11724 연결 요소의 개수 with Python"
date: "2026-12-07 18:06:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "DFS", "BFS", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11724" target="_blank">BOJ 11724 연결 요소의 개수</a>

<br>

### 💡 조건

1.  방향 없는 그래프가 주어졌을 때 **연결 요소(Connected Component)의 개수**를 구한다.

2.  첫째 줄에 정점의 개수 N과 간선의 개수 M이 주어진다. (1 ≤ N ≤ 1,000, 0 ≤ M ≤ N×(N-1)/2)

3.  둘째 줄부터 M개의 줄에 간선의 양 끝점 u와 v가 주어진다. (1 ≤ u, v ≤ N, u ≠ v)

4.  **같은 간선은 한 번만** 주어진다.

5.  첫째 줄에 연결 요소의 개수를 출력한다.

6.  **DFS, BFS 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
6 5
1 2
2 5
5 1
3 4
4 6
```

#### 실행결과 1

```py
2
```

#### 예제 2

```py
6 8
1 2
2 5
5 1
3 4
4 6
5 4
2 4
2 3
```

#### 실행결과 2

```py
1
```

<br>

### ⌨️ 문제 풀이

1.  **아직 방문하지 않은 정점에서 탐색을 시작한 횟수**가 곧 연결 요소의 개수다.

2.  인접 리스트 `arr` 은 길이 N 으로 만들고 번호 `x` 의 이웃을 `arr[x - 1]` 에 넣는다.

    ```py
    arr[x - 1].append(y)
    arr[y - 1].append(x)
    ```

3.  `dfs` 가 **방문 여부를 직접 돌려주도록** 했다.  
    이미 방문한 정점에서 불렸으면 아무것도 하지 않고 `False` 를 돌려준다.

    ```py
    if not visited[root_node - 1]:
        visited[root_node - 1] = True
        ...
        return True
    else:
        return False
    ```

4.  그래서 바깥에서는 1번부터 N번까지 돌면서 `dfs` 가 참을 돌려줄 때만 `result` 를 1 늘리면 된다.

5.  한 번 들어가면 그 정점이 속한 덩어리 전체가 `visited` 에 켜지므로, 같은 덩어리의 다른 정점에서는 더 세지 않는다.

6.  간선이 하나도 없으면 모든 정점이 각각 하나의 덩어리라 답이 N이 된다.

7.  정점이 1,000개라 한 줄로 길게 이어진 그래프면 재귀 깊이가 1,000까지 간다.  
    기본 한도가 1,000이라 `setrecursionlimit(10000)` 으로 올려 두었다.

8.  간선이 최대 N×(N-1)/2 개라 약 50만 개까지 들어올 수 있다. 입력은 `stdin.readline` 으로 받는다.

<br>

### 🖥 소스 코드

```py
import sys
sys.setrecursionlimit(10000)

n, m = map(int, sys.stdin.readline().rstrip().split())
arr = [[] for _ in range(n)]

for step in range(m):
    x, y = map(int, sys.stdin.readline().split())
    arr[x - 1].append(y)
    arr[y - 1].append(x)


def dfs(arr, root_node, visited):
    if not visited[root_node - 1]:
        visited[root_node - 1] = True

        for step in arr[root_node - 1]:
            if not visited[step - 1]:
                dfs(arr, step, visited)
        return True
    else:
        return False


result = 0
visited = [False] * n
root_node = 1
for k in range(1, n + 1):
    if dfs(arr, k, visited):
        result += 1
print(result)
```

<br>

### 💾 느낀점

1.  연결 요소 개수 세기의 **가장 순수한 형태**라서 틀을 확인하기 좋았다.  
    격자 문제도 결국 같은 일을 하는 거였다.

2.  `dfs` 가 "내가 이 덩어리를 새로 열었는지"를 돌려주게 한 게 마음에 들었다.  
    바깥에서 `if not visited[k]` 를 또 쓰지 않아도 돼서 중복이 줄었다.

3.  정점이 1,000개면 재귀 깊이가 기본 한도에 딱 걸린다.  
    **한도를 올리는 한 줄이 없으면 한 줄짜리 그래프에서 바로 터진다**는 걸 알아 두면 좋을 것 같다.

4.  `root_node` 라는 변수를 바깥에 선언해 놓고 쓰지 않은 채로 남겨 뒀다.  
    코드를 정리하면서 지웠어야 했는데 그대로 올라갔다.
