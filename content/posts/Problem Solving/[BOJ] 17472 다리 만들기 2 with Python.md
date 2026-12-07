---
author: ["Jxun-h"]
title: "[BOJ] 17472 다리 만들기 2 with Python"
date: "2026-12-07 18:42:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "BFS", "최소 스패닝 트리", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17472" target="_blank">BOJ 17472 다리 만들기 2</a>

<br>

### 💡 조건

1.  섬으로 이루어진 나라가 있고 **모든 섬을 다리로 연결**하려고 한다.  
    지도는 N × M 크기의 이차원 격자이며 각 칸은 땅(1)이거나 바다(0)이다.

2.  섬은 연결된 땅이 **상하좌우**로 붙어있는 덩어리를 말한다.

3.  다리는 **바다에만** 건설할 수 있고, 다리의 길이는 다리가 격자에서 차지하는 칸의 수이다.

4.  다리의 양 끝은 섬과 인접한 바다 위에 있어야 하고, **한 다리의 방향이 중간에 바뀌면 안 된다.**  
    또 **다리의 길이는 2 이상**이어야 한다.

5.  섬 A와 B를 연결하는 다리가 중간에 섬 C와 인접한 바다를 지나가는 경우에 섬 C는 A, B와 연결되어 있는 것이 아니다.

6.  1 ≤ N, M ≤ 10, 3 ≤ N×M ≤ 100, **2 ≤ 섬의 개수 ≤ 6**

7.  모든 섬을 연결하는 다리 길이의 **최솟값**을 출력하고, 불가능하면 **-1** 을 출력한다.

8.  **BFS, 최소 스패닝 트리 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
7 8
0 0 0 0 0 0 1 1
1 1 0 0 0 0 1 1
1 1 0 0 0 0 0 0
1 1 0 0 0 1 1 0
0 0 0 0 0 1 1 0
0 0 0 0 0 0 0 0
1 1 1 1 1 1 1 1
```

#### 실행결과 1

```py
9
```

#### 예제 2

```py
7 8
0 0 0 1 1 0 0 0
0 0 0 1 1 0 0 0
1 1 0 0 0 0 1 1
1 1 0 0 0 0 1 1
1 1 0 0 0 0 0 0
0 0 0 0 0 0 0 0
1 1 1 1 1 1 1 1
```

#### 실행결과 2

```py
10
```

#### 예제 3

```py
7 7
1 1 1 0 1 1 1
1 1 1 0 1 1 1
1 1 1 0 1 1 1
0 0 0 0 0 0 0
1 1 1 0 1 1 1
1 1 1 0 1 1 1
1 1 1 0 1 1 1
```

#### 실행결과 3

```py
-1
```

<br>

### ⌨️ 문제 풀이

1.  세 단계로 나뉜다. **① 섬에 번호 매기기 ② 섬과 섬 사이 다리 길이 구하기 ③ 모든 섬을 잇는 최소 비용 고르기**

2.  ① 은 BFS 다. `bfs(x, y, isl_num)` 가 한 섬을 전부 같은 번호로 칠하고, `isl_num_map` 에 기록한다.

3.  ② 는 DFS 로 **한 방향으로 쭉 직진**하면서 길이를 센다. 방향이 바뀌면 안 되기 때문이다.

    ```py
    def dfs(x, y, dir, bridge_dis, start):
        nx = x + dx[dir]
        ny = y + dy[dir]
    ```

4.  직진하다 땅을 만났을 때 **같은 섬이면 무효**, **길이가 1이면 무효**다. 다리는 2 이상이어야 한다.

    ```py
    if start == end:
        return
    if bridge_dis == 1:
        return
    ```

5.  유효하면 `isl_min_dis[start][end]` 를 최솟값으로 갱신한다. 섬 쌍마다 가장 짧은 다리만 남는다.

6.  ③ 은 가능한 다리를 번호로 매기고 **부분집합을 전부 골라 보는** 방식이다.  
    고른 다리들만으로 섬이 전부 이어지는지 BFS 로 확인한다.

    ```py
    if isl_cnt == isl_num:
        min_ans = min(min_ans, bridge_length)
    ```

7.  섬이 최대 6개라 다리 후보가 많아야 15개다. 부분집합이 32,768개뿐이라 전부 봐도 금방이다.

8.  `isl_min_dis` 의 초기값은 10이다. 격자가 10 × 10 이라 다리가 10 이상 될 수 없어서 "없음"을 뜻한다.

9.  어떤 조합으로도 전부 잇지 못하면 `min_ans` 가 그대로 남아 -1 을 출력한다.

<br>

### 🖥 소스 코드

```py
from collections import deque
import sys

input = sys.stdin.readline
dx = [1, -1, 0, 0]
dy = [0, 0, 1, -1]


def bfs(x, y, isl_num):
    q.append([x, y])
    isl_num_map[x][y] = isl_num
    while q:
        x, y = q.popleft()
        for i in range(4):
            nx = x + dx[i]
            ny = y + dy[i]
            if 0 <= nx < n and 0 <= ny < m and isl_num_map[nx][ny] == -1:
                if a[nx][ny]:
                    isl_num_map[nx][ny] = isl_num
                    q.append([nx, ny])


def dfs(x, y, dir, bridge_dis, start):
    nx = x + dx[dir]
    ny = y + dy[dir]
    if not 0 <= nx < n or not 0 <= ny < m:
        return
    if a[nx][ny] == 1:
        end = isl_num_map[nx][ny]
        if start == end:
            return
        if bridge_dis == 1:
            return
        else:
            isl_min_dis[start][end] = min(bridge_dis, isl_min_dis[start][end])
            return
    bridge_dis += 1
    dfs(nx, ny, dir, bridge_dis, start)


def find_min(cnt, index, end):
    global min_ans
    if cnt == end:
        q = deque()
        c = [0 for _ in range(isl_num)]
        isl_cnt, bridge_length = 1, 0
        for i in range(isl_num):
            if not c[i]:
                q.append(i)
                c[i] = 1
                while q:
                    x = q.popleft()
                    for nx in i2i[x]:
                        if select[i2i_bridge[x][nx]] and not c[nx]:
                            c[nx] = 1
                            q.append(nx)
                            isl_cnt += 1
                            bridge_length += isl_min_dis[x][nx]

        if isl_cnt == isl_num:
            min_ans = min(min_ans, bridge_length)
        return

    for i in range(index, bridge_num):
        select[i] = 1
        find_min(cnt+1, i+1, end)
        select[i] = 0


n, m = map(int, input().split())
a = [list(map(int, input().split())) for _ in range(n)]
q = deque()
isl_num_map = [[-1]*m for _ in range(n)]

isl_num = 0
for i in range(n):
    for j in range(m):
        if a[i][j] and isl_num_map[i][j] == -1:
            bfs(i, j, isl_num)
            isl_num += 1

isl_min_dis = [[10]*isl_num for _ in range(isl_num)]
for i in range(n):
    for j in range(m):
        if a[i][j]:
            for k in range(4):
                dfs(i, j, k, 0, isl_num_map[i][j])

i2i_bridge = [[-1]*isl_num for _ in range(isl_num)]
i2i = [[] for _ in range(isl_num)]
bridge_num = 0
for i in range(isl_num-1):
    for j in range(i+1, isl_num):
        if isl_min_dis[i][j] < 10:
            i2i_bridge[i][j] = bridge_num
            i2i_bridge[j][i] = bridge_num
            i2i[i].append(j)
            i2i[j].append(i)
            bridge_num += 1

select = [0 for _ in range(bridge_num)]
if isl_num % 2 == 0:
    start = isl_num // 2
else:
    start = (isl_num // 2) + 1
min_ans = sys.maxsize
for i in range(start, bridge_num+1):
    find_min(0, 0, i)

if min_ans == sys.maxsize:
    print(-1)
else:
    print(min_ans)
```

<br>

### 💾 느낀점

1.  **단계가 셋이라 하나씩 떼어 놓고 짜야** 했던 문제다.  
    한꺼번에 생각하려 하니 머리가 복잡해져서 종이에 단계를 적어 두고 시작했다.

2.  다리 길이를 재는 부분이 제일 까다로웠다. "방향이 바뀌면 안 된다"는 조건 때문에 일반 BFS 를 쓸 수 없고, 한 방향으로만 직진해야 한다.

3.  "중간에 다른 섬과 인접한 바다를 지나가도 상관없다"는 조건이 다행이었다.  
    직진하다 **땅을 만나면 거기서 끝**이라는 규칙만 지키면 됐다.

4.  마지막 단계는 사실 최소 스패닝 트리다. 크루스칼로 짰으면 훨씬 짧았을 텐데, 섬이 6개뿐이라 부분집합을 전부 보는 쪽으로 밀어붙였다.
