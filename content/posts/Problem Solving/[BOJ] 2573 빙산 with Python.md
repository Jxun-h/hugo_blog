---
author: ["Jxun-h"]
title: "[BOJ] 2573 빙산 with Python"
date: "2026-12-18 11:46:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "그래프 탐색", "너비 우선 탐색", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2573" target="_blank">BOJ 2573 빙산</a>

<br>

### 💡 조건

1.  **N × M** (3 ≤ N, M ≤ 300) 격자에 빙산의 높이(양수)와 바다(`0`)가 주어진다.

2.  매년 각 빙산 칸은 동서남북으로 인접한 바다(`0`) 칸의 개수만큼 높이가 줄어든다(최소 0).

3.  빙산이 **두 덩어리 이상으로 분리되는 최초의 시간(년)** 을 출력하고, 다 녹을 때까지 분리되지 않으면 `0` 을 출력한다.

4.  **구현, 그래프 탐색, 너비 우선 탐색 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 7
0 0 0 0 0 0 0
0 2 4 5 3 0 0
0 3 0 2 5 2 0
0 7 6 2 4 0 0
0 0 0 0 0 0 0
```

#### 실행결과 1

```py
2
```

<br>

### ⌨️ 문제 풀이

1.  매년 전체 격자를 다 훑지 않기 위해 빙산이 남아 있는 좌표만 리스트 `ice` 에 모아 관리한다.

2.  `while ice:` 반복마다 `ice[0]` 에서 `bfs` 를 한 번만 돌려 연결된 빙산 칸 수 `connected_count` 를 센다.  
    만약 `connected_count != len(ice)` 이면 빙산이 둘 이상으로 갈라진 것이므로 현재 `year` 를 출력하고 종료한다.

    ```py
    connected_count = bfs(ice[0][0], ice[0][1], visited)
    if connected_count != len(ice):
        print(year)
        break
    ```

3.  아직 한 덩어리라면 `ice` 의 각 칸마다 4방향 바다 개수 `sea` 를 먼저 `melt` 리스트에 모두 기록한 뒤 한꺼번에 차감한다.  
    (같은 해에 먼저 녹은 칸이 이웃 칸의 바다 수에 영향을 주지 않도록 하기 위함이다.)

    ```py
    for x, y, sea in melt:
        arr[x][y] = max(0, arr[x][y] - sea)
        if arr[x][y] > 0:
            next_ice.append((x, y))
    ```

4.  남은 좌표 `next_ice` 로 `ice` 를 교체하고 `year += 1` 을 반복한다. 분리되기 전에 `ice` 가 비어 루프가 정상 종료되면 `else:` 절에서 `0` 을 출력한다.

<br>

### 🖥 소스 코드

```py
from collections import deque
import sys

input = sys.stdin.readline

n, m = map(int, input().split())
arr = [list(map(int, input().split())) for _ in range(n)]

# 빙산이 있는 좌표만 저장하여 탐색 범위 축소
ice = []
for i in range(n):
    for j in range(m):
        if arr[i][j] > 0:
            ice.append((i, j))

dx = (-1, 1, 0, 0)
dy = (0, 0, -1, 1)


def bfs(start_x, start_y, visited):
    queue = deque([(start_x, start_y)])
    visited[start_x][start_y] = True
    count = 1

    while queue:
        x, y = queue.popleft()
        for i in range(4):
            nx, ny = x + dx[i], y + dy[i]
            if 0 <= nx < n and 0 <= ny < m:
                if arr[nx][ny] > 0 and not visited[nx][ny]:
                    visited[nx][ny] = True
                    queue.append((nx, ny))
                    count += 1
    return count


year = 0

while ice:
    visited = [[False] * m for _ in range(n)]
    connected_count = bfs(ice[0][0], ice[0][1], visited)

    if connected_count != len(ice):
        print(year)
        break

    melt = []
    for x, y in ice:
        sea = 0
        for i in range(4):
            nx, ny = x + dx[i], y + dy[i]
            if 0 <= nx < n and 0 <= ny < m and arr[nx][ny] == 0:
                sea += 1
        melt.append((x, y, sea))

    next_ice = []
    for x, y, sea in melt:
        arr[x][y] = max(0, arr[x][y] - sea)
        if arr[x][y] > 0:
            next_ice.append((x, y))

    ice = next_ice
    year += 1
else:
    print(0)
```

<br>

### 💾 느낀점

덩어리 개수를 끝까지 다 세지 않고 `ice[0]` 에서 BFS 한 번으로 전체 `len(ice)` 와 비교하는 방식이 깔끔했다.
같은 해에 녹는 양을 `melt` 에 모았다가 한꺼번에 반영해 동시 감소 조건도 정확히 지켰다.
