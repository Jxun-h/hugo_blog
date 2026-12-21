---
author: ["Jxun-h"]
title: "[BOJ] 17142 연구소 3 with Python"
date: "2026-12-21 14:25:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그래프 이론", "그래프 탐색", "너비 우선 탐색", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17142" target="_blank">BOJ 17142 연구소 3</a>

<br>

### 💡 조건

1.  **N × N** (4 ≤ N ≤ 50) 연구소 격자에서 빈 칸(`0`), 벽(`1`), 비활성 바이러스(`2`)의 위치가 주어진다.

2.  비활성 바이러스 중 **M개** (1 ≤ M ≤ 10)를 골라 활성 상태로 만들면 매초 상하좌우로 인접한 칸으로 복제되며, 비활성 바이러스 칸에 도달하면 해당 바이러스도 활성화된다.

3.  연구소의 **모든 빈 칸에 바이러스를 퍼뜨리는 최소 시간**을 출력하고, 불가능하면 `-1` 을 출력한다.

4.  **그래프 탐색, 너비 우선 탐색, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
7 3
2 0 0 0 1 1 0
0 0 1 0 1 2 0
0 1 1 0 1 0 0
0 1 0 0 0 0 0
0 0 0 2 0 1 1
0 1 0 0 0 0 0
2 1 0 0 0 0 2
```

#### 실행결과 1

```py
4
```

#### 예제 2

```py
7 3
2 0 2 0 1 1 0
0 0 1 0 1 2 0
0 1 1 2 1 0 0
2 1 0 0 0 0 2
0 0 0 2 0 1 1
0 1 0 0 0 0 0
2 1 0 0 2 0 2
```

#### 실행결과 2

```py
4
```

#### 예제 3

```py
7 4
2 0 2 0 1 1 0
0 0 1 0 1 2 0
0 1 1 2 1 0 0
2 1 0 0 0 0 2
0 0 0 2 0 1 1
0 1 0 0 0 0 0
2 1 0 0 2 0 2
```

#### 실행결과 3

```py
4
```

#### 예제 4

```py
7 5
2 0 2 0 1 1 0
0 0 1 0 1 2 0
0 1 1 2 1 0 0
2 1 0 0 0 0 2
0 0 0 2 0 1 1
0 1 0 0 0 0 0
2 1 0 0 2 0 2
```

#### 실행결과 4

```py
3
```

<br>

### ⌨️ 문제 풀이

1.  입력을 순회하며 바이러스 후보 좌표 목록 `virus_pos` 와 전체 빈 칸 개수 `empty_count` 를 먼저 집계한다.  
    처음부터 빈 칸이 하나도 없으면(`empty_count == 0`) 바이러스를 퍼뜨릴 필요가 없으므로 즉시 `0` 을 출력하고 종료한다.

2.  바이러스 후보는 최대 10개이므로 `combinations(virus_pos, M)` 으로 활성 바이러스 조합을 모두 고르고, 각 조합마다 다중 시작점 `bfs(virus_list)` 를 실행한다.

3.  BFS에서는 벽(`1`)이 아닌 미방문 칸(빈 칸 `0` 과 비활성 바이러스 `2` 모두 포함)으로 이동하며 거리를 기록하되, **감염 완료 카운트와 최대 시간(`infected`, `max_dist`)은 빈 칸(`map_data[nx][ny] == 0`)에 도달했을 때만** 갱신한다.  
    `infected == empty_count` 에 도달하는 순간이 모든 빈 칸을 채우는 최소 시간이므로 즉시 `max_dist` 를 반환한다.

    ```py
    if 0 <= nx < N and 0 <= ny < N and map_data[nx][ny] != 1 and dist[nx][ny] == -1:
        dist[nx][ny] = dist[x][y] + 1
        dq.append((nx, ny))
        if map_data[nx][ny] == 0:
            infected += 1
            max_dist = dist[nx][ny]
            if infected == empty_count:
                return max_dist
    ```

4.  모든 조합의 결과 중 최솟값 `ans` 를 구하고, 끝까지 갱신되지 않았으면 `-1` 을 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from collections import deque
from itertools import combinations

N, M = map(int, stdin.readline().split())
map_data = [list(map(int, stdin.readline().split())) for _ in range(N)]

virus_pos = []
empty_count = 0
for i in range(N):
    for j in range(N):
        if map_data[i][j] == 2:
            virus_pos.append((i, j))
        elif map_data[i][j] == 0:
            empty_count += 1

if empty_count == 0:
    print(0)
    exit()

di = ((1, 0), (0, 1), (-1, 0), (0, -1))
ans = float('inf')

def bfs(virus_list):
    dist = [[-1] * N for _ in range(N)]
    dq = deque()
    for x, y in virus_list:
        dq.append((x, y))
        dist[x][y] = 0

    infected = 0
    max_dist = 0

    while dq:
        x, y = dq.popleft()
        for dx, dy in di:
            nx, ny = x + dx, y + dy
            if 0 <= nx < N and 0 <= ny < N and map_data[nx][ny] != 1 and dist[nx][ny] == -1:
                dist[nx][ny] = dist[x][y] + 1
                dq.append((nx, ny))
                if map_data[nx][ny] == 0:
                    infected += 1
                    max_dist = dist[nx][ny]
                    if infected == empty_count:
                        return max_dist

    return float('inf')

for now_virus_list in combinations(virus_pos, M):
    res = bfs(now_virus_list)
    if res < ans:
        ans = res

print(ans if ans != float('inf') else -1)
```

<br>

### 💾 느낀점

비활성 바이러스 칸을 지나갈 수는 있지만 굳이 끝까지 감염시킬 필요는 없다는 조건 때문에, `map_data[nx][ny] == 0` 일 때만 `infected` 와 `max_dist` 를 갱신하고 `infected == empty_count` 에서 바로 반환하는 구조가 핵심이었다.
처음부터 `empty_count == 0` 인 예외 케이스까지 따로 처리해 깔끔하게 마무리했다.
