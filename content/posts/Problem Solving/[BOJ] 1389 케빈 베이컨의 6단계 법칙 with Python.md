---
author: ["Jxun-h"]
title: "[BOJ] 1389 케빈 베이컨의 6단계 법칙 with Python"
date: "2026-12-07 16:20:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "BFS", "최단 경로", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1389" target="_blank">BOJ 1389 케빈 베이컨의 6단계 법칙</a>

<br>

### 💡 조건

1.  케빈 베이컨의 6단계 법칙에 의하면 모든 사람들은 최대 6단계 이내에서 서로 아는 사람으로 연결될 수 있다.

2.  **케빈 베이컨 수**는 어떤 사람이 모든 사람과 케빈 베이컨 게임을 했을 때 나오는 **단계의 합**이다.

3.  BOJ 유저 중에서 **케빈 베이컨의 수가 가장 작은 사람**을 구한다.  
    가장 작은 사람이 여러 명인 경우 **번호가 가장 작은 사람**을 출력한다.

4.  첫째 줄에 유저의 수 N(2 ≤ N ≤ 100)과 친구 관계의 수 M(1 ≤ M ≤ 5,000)이 주어진다.

5.  둘째 줄부터 M개의 줄에 친구 관계 A, B가 주어진다.  
    **친구 관계는 중복되어 들어올 수도 있으며**, 친구가 한 명도 없는 사람은 없고 모든 사람은 친구 관계로 연결되어 있다.

6.  **BFS, 최단 경로 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 5
1 3
1 4
4 5
4 3
3 2
```

#### 실행결과 1

```py
3
```

<br>

### ⌨️ 문제 풀이

1.  모든 쌍의 최단 거리를 구해서 사람별로 더하면 되는 문제다.  
    N이 100뿐이라 **모든 (i, j) 쌍에 BFS 를 한 번씩** 돌려도 넉넉하다.

2.  친구 관계는 중복해서 들어올 수 있으므로 인접 리스트를 **집합**으로 잡았다.  
    `arr[a].add(b)` 로 넣으면 중복이 알아서 사라진다.

    ```py
    arr = [set() for x in range(n + 1)]
    ```

3.  `bfs(x, j)` 는 x에서 출발해 j까지 가는 최단 거리를 구하고, 그 값을 `res[j]` 에 더한다.

4.  큐에는 `(cost, now)` 를 같이 넣어서 지금까지 온 거리를 함께 들고 다닌다.  
    별도의 거리 배열을 만들지 않고 튜플로 처리하는 방식이다.

5.  방문 처리는 `visited` 집합으로 한다. 큐에 **넣을 때** 추가해야 같은 정점이 여러 번 들어가지 않는다.

6.  목적지 `j` 를 꺼냈을 때 `temp` 를 갱신한다.  
    BFS 라 처음 꺼낸 값이 최솟값이지만, `min` 으로 받아 두면 안전하다.

7.  바깥에서 i와 j를 모두 돌리면서 i ≠ j 일 때만 `bfs` 를 부른다.  
    `res[j]` 에 계속 더해지므로 **j를 기준으로 한 케빈 베이컨 수**가 모인다.

    ```py
    for i in range(1, n + 1):
        for j in range(1, n + 1):
            if i != j:
                bfs(i, j)
    ```

8.  마지막에 `res.index(min(res[1:]))` 로 최솟값이 처음 나오는 위치를 찾는다.  
    `index` 가 **앞에서부터** 찾으므로 동점일 때 번호가 작은 사람이 나온다.

9.  `res[0]` 은 쓰지 않는 칸이라 최솟값을 구할 때 `res[1:]` 로 잘라 준다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from collections import deque

inf = int(1e9)
n, m = map(int, stdin.readline().split())
arr = [set() for x in range(n + 1)]
res = [0 for _ in range(n + 1)]

for i in range(m):
    a, b = map(int, stdin.readline().split())
    arr[a].add(b)
    arr[b].add(a)


def bfs(x, j):
    visited = set()
    visited.add(x)
    q = deque()
    q.append((0, x))
    temp = int(1e9)
    
    while q:
        cost, now = q.popleft()
        if now == j:
            temp = min(temp, cost)

        for i in arr[now]:
            if i not in visited:
                q.append((cost + 1, i))
                visited.add(i)

    res[j] += temp


for i in range(1, n + 1):
    for j in range(1, n + 1):
        if i != j:
            bfs(i, j)

print(res.index(min(res[1:])))
```

<br>

### 💾 느낀점

1.  N이 작으면 **생각하기 쉬운 쪽으로 밀어붙여도 된다**는 걸 다시 느꼈다.  
    쌍마다 BFS 를 돌리는 건 분명 낭비인데, 100이면 그냥 돈다.

2.  한 번의 BFS 로 한 정점에서 모든 정점까지의 거리를 다 구할 수 있는데 쌍마다 돌렸다.  
    i마다 한 번씩만 돌려도 되는 걸 알면서도 `res[j]` 에 바로 더하는 구조가 편해서 이렇게 짰다.

3.  동점 처리를 `index` 가 알아서 해 준다는 게 좋았다.  
    따로 조건을 달았으면 코드가 길어졌을 것이다.

4.  플로이드 워셜로도 풀 수 있는 문제인데, 문제 이름이 "6단계"라 그런지 BFS 로 세어 보는 쪽이 더 와닿았다.
