---
author: ["Jxun-h"]
title: "[BOJ] 2589 보물섬 with Python"
date: "2026-12-07 17:10:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "BFS", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2589" target="_blank">BOJ 2589 보물섬</a>

<br>

### 💡 조건

1.  보물섬 지도는 직사각형 모양이며 각 칸은 **육지(L)나 바다(W)** 로 표시되어 있다.

2.  이동은 **상하좌우로 이웃한 육지로만** 가능하며, 한 칸 이동하는 데 **한 시간**이 걸린다.

3.  보물은 서로 간에 **최단 거리로 이동하는 데 있어 가장 긴 시간이 걸리는 육지 두 곳**에 나뉘어 묻혀 있다.

4.  첫째 줄에는 보물 지도의 세로 크기와 가로 크기가 주어진다. 가로, 세로의 크기는 각각 **50 이하**이다.

5.  이어 L과 W로 표시된 보물 지도가 주어지며 각 문자 사이에는 빈 칸이 없다.

6.  첫째 줄에 보물이 묻혀 있는 **두 곳 사이를 최단 거리로 이동하는 시간**을 출력한다.

7.  **BFS 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 7
WLLWWWL
LLLWLLL
LWLWLWW
LWLWLLL
WLLWLWW
```

#### 실행결과 1

```py
8
```

<br>

### ⌨️ 문제 풀이

1.  "모든 육지 쌍의 최단 거리 중 최댓값"을 구하는 문제다.  
    지도가 50 × 50 이라 육지가 많아야 2,500칸이니 **모든 육지에서 BFS 를 한 번씩** 돌려도 된다.

2.  입력을 받으면서 육지 좌표를 `lands` 에 모아 둔다. 나중에 여기만 돌면 된다.

3.  `find_treasure(i, j)` 는 `(i, j)` 에서 출발해 BFS 로 퍼지면서 **가장 멀리 간 지점**을 찾는다.  
    큐에 `(dist, x, y)` 를 넣어 거리까지 같이 들고 다닌다.

4.  꺼낸 거리가 지금까지의 `max_dist` 보다 크면 갱신하고, 그때의 출발점과 도착점을 `treasure` 에 담는다.

    ```py
    if dist > max_dist:
        max_dist = dist
        treasure = [(origin_i, origin_j), (x, y)]
    ```

5.  BFS 는 가까운 곳부터 꺼내므로 **마지막에 꺼내는 칸이 가장 먼 칸**이다.  
    그래서 반환하는 `dist` 가 곧 그 출발점에서의 최대 거리가 된다.

6.  `finded_treasure` 방문 배열은 **출발점마다 새로 만든다.** 재활용하면 두 번째 출발점부터 아무 데도 못 간다.

7.  모든 육지를 돌면서 `_dist` 가 지금까지의 최댓값보다 크면 `t` 에 그 두 지점을 저장해 둔다.

8.  마지막으로 `find_road(t)` 가 저장해 둔 두 지점 사이를 다시 한 번 탐색해 거리를 출력한다.  
    여기서는 우선순위 큐를 써서 거리가 작은 것부터 꺼낸다.

9.  섬이 여러 개로 나뉘어 있어도 각 출발점에서 **닿을 수 있는 범위만** 보므로 문제가 없다.

<br>

### 🖥 소스 코드

```py
from collections import deque
from sys import stdin
import heapq

# 보물의 위치(어느 땅의 좌표에서 어느 땅까지 좌표간의 거리 계산) -> max 값인 곳으로
# 피타고라스 빗변 길이 = 좌표간의 거리

n, m = map(int, stdin.readline().split())
lands = []
dx, dy = [1, 0, 0, -1], [0, 1, -1, 0]

arr = []
for i in range(n):
    data = list(stdin.readline().rstrip())
    for j in range(m):
        if data[j] == 'L':
            lands.append((i, j))
    arr.append(data)


def find_treasure(origin_i, origin_j):
    q = deque()
    dist = 0
    q.append((dist, origin_i, origin_j))
    finded_treasure[origin_i][origin_j] = True
    treasure, max_dist = [], 0

    while q:
        dist, x, y = q.popleft()
        if dist > max_dist:
            max_dist = dist
            treasure = [(origin_i, origin_j), (x, y)]

        for i in range(4):
            nx, ny = x + dx[i], y + dy[i]
            if 0 <= nx < n and 0 <= ny < m:
                if arr[nx][ny] == 'L' and finded_treasure[nx][ny] is False:
                    q.append((dist + 1, nx, ny))
                    finded_treasure[nx][ny] = True

    return dist, treasure


# 한 보물에서 다른 보물의 최단거리 = BFS
def find_road(t):
    i, j = t[0]
    gx, gy = t[1]
    q = []
    visited = [[False for _ in range(m)] for __ in range(n)]
    dist = 0
    heapq.heappush(q, (dist, i, j))
    visited[i][j] = True

    while q:
        dist, x, y = heapq.heappop(q)

        if (x, y) == (gx, gy):
            print(dist)
            return

        for i in range(4):
            nx, ny = x + dx[i], y + dy[i]
            if 0 <= nx < n and 0 <= ny < m:
                if arr[nx][ny] == 'L' and visited[nx][ny] is False:
                    heapq.heappush(q, (dist + 1, nx, ny))
                    visited[nx][ny] = True


dist, t = 0, []
lands.sort()
for i, j in lands:
    finded_treasure = [[False] * m for __ in range(n)]
    if finded_treasure[i][j]:
        continue
    else:
        _dist, _t = find_treasure(i, j)
        if _dist > dist:
            dist = _dist
            t = _t

find_road(t)
```

<br>

### 💾 느낀점

1.  "가장 먼 두 지점"을 구하려면 **모든 지점에서 BFS 를 돌리는 수밖에 없다**는 걸 받아들이는 데 시간이 걸렸다.  
    더 똑똑한 방법이 있을 것 같았는데, 섬이 여러 개면 지름 구하는 요령도 안 통한다.

2.  BFS 에서 마지막에 꺼낸 칸이 가장 먼 칸이라는 성질을 쓰면 최댓값을 따로 안 들고 다녀도 된다.  
    그래도 눈에 보이게 `max_dist` 를 같이 뒀다.

3.  방문 배열을 출발점마다 새로 만드는 비용이 꽤 큰데, 50 × 50 이라 그냥 넘어갔다.  
    크기가 조금만 더 컸으면 다른 방법을 찾아야 했을 것 같다.

4.  두 지점을 찾아 놓고 거리를 다시 재는 건 사실 필요 없는 단계였다.  
    처음 탐색에서 이미 거리를 알고 있었는데, 문제를 "두 곳을 찾는다"로 읽어서 이렇게 짜게 됐다.
