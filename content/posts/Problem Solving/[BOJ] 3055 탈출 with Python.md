---
author: ["Jxun-h"]
title: "[BOJ] 3055 탈출 with Python"
date: "2026-12-07 17:30:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "BFS", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/3055" target="_blank">BOJ 3055 탈출</a>

<br>

### 💡 조건

1.  티떱숲의 지도는 R행 C열로 이루어져 있다.  
    비어있는 곳은 `.`, 물이 차있는 지역은 `*`, 돌은 `X`, 비버의 굴은 `D`, 고슴도치의 위치는 `S` 로 나타낸다.

2.  매 분마다 고슴도치는 현재 있는 칸과 **인접한 네 칸** 중 하나로 이동할 수 있다.

3.  물도 매 분마다 **비어있는 칸으로 확장**한다. 물이 있는 칸과 인접해 있는 비어있는 칸은 물이 차게 된다.

4.  물과 고슴도치는 **돌을 통과할 수 없다.** 고슴도치는 물로 차있는 구역으로 이동할 수 없고, **물도 비버의 소굴로 이동할 수 없다.**

5.  고슴도치는 **다음 시간에 물이 찰 예정인 칸으로도 이동할 수 없다.**

6.  첫째 줄에 50보다 작거나 같은 자연수 R과 C가 주어진다. `D` 와 `S` 는 하나씩만 주어진다.

7.  비버의 굴로 이동할 수 있는 가장 빠른 시간을 출력하고, 안전하게 이동할 수 없다면 **KAKTUS** 를 출력한다.

8.  **BFS 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 3
D.*
...
.S.
```

#### 실행결과 1

```py
3
```

#### 예제 2

```py
3 3
D.*
...
..S
```

#### 실행결과 2

```py
KAKTUS
```

#### 예제 3

```py
3 6
D...*.
.X.X..
....S.
```

#### 실행결과 3

```py
6
```

#### 예제 4

```py
5 4
.D.*
....
..X.
S.*.
....
```

#### 실행결과 4

```py
4
```

<br>

### ⌨️ 문제 풀이

1.  **고슴도치와 물이 같이 움직이는** 문제라 한쪽만 보면 안 된다.  
    한 칸 이동하기 전에 물이 먼저 번지고, 그다음에 고슴도치가 움직인다.

2.  입력을 받으면서 `water` 에 물의 좌표를 전부 모으고, `dochi` 와 `goal` 을 따로 기억해 둔다.

3.  `mv_water()` 는 지금 물이 있는 칸들에서 **한 겹 퍼뜨리는** 함수다.  
    번진 칸만 `new_water` 에 담았다가 마지막에 `water` 에 이어 붙인다.

    ```py
    water += new_water
    ```

4.  `arr[nx][ny] == '.'` 인 칸으로만 번지므로 돌 `X` 와 굴 `D` 에는 물이 들어가지 않는다.  
    문제에서 말한 "물은 비버의 소굴로 이동할 수 없다"가 이 조건 하나로 해결된다.

5.  고슴도치는 `mv_dochi()` 에서 움직인다. 우선순위 큐에 `(step, i, j)` 를 넣어 **시간이 작은 것부터** 꺼낸다.

6.  꺼낸 `step` 이 `now_depth` 이상이면 **그 시각의 물을 한 번 번지게** 하고 `now_depth` 를 1 올린다.  
    이렇게 해야 고슴도치가 한 칸 가는 동안 물도 한 칸만 번진다.

    ```py
    if step >= now_depth:
        mv_water()
        now_depth += 1
    ```

7.  이동 조건은 **물도 아니고 돌도 아니고 아직 안 간 칸**이다.  
    물이 번진 뒤에 검사하므로 "다음 분에 물이 찰 칸"도 자연스럽게 걸러진다.

8.  목적지를 꺼내면 그때의 `step` 이 답이다. 큐가 다 비면 갈 수 없는 경우라 `KAKTUS` 를 돌려준다.

9.  `visited` 는 True 가 "아직 안 갔다"는 뜻이다. 물이 있는 칸은 처음부터 False 로 막아 둔다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
import heapq

n, m = map(int, stdin.readline().split())
arr, water, dochi, goal = [], [], 0, 0
dx, dy = [1, 0, 0, -1], [0, 1, -1, 0]

for i in range(n):
    data = list(stdin.readline().rstrip())
    arr.append(data)
    for j in range(m):
        if data[j] == '*':
            water.append((i, j))
        elif data[j] == 'S':
            dochi = (i, j)
        elif data[j] == 'D':
            goal = (i, j)


def mv_water():
    global water
    new_water = []
    for i, j in water:
        for x in range(4):
            nx, ny = dx[x] + i, dy[x] + j
            if 0 <= nx < n and 0 <= ny < m:
                if arr[nx][ny] == '.':
                    arr[nx][ny] = '*'
                    new_water.append((nx, ny))

    water += new_water


def mv_dochi():
    q = []
    heapq.heappush(q, (0, dochi[0], dochi[1]))
    visited = [[True] * m for _ in range(n)]
    visited[dochi[0]][dochi[1]] = False
    for i, j in water:
        visited[i][j] = False

    now_depth = 0
    while q:
        step, i, j = heapq.heappop(q)

        if (i, j) == goal:
            return step

        if step >= now_depth:
            mv_water()
            now_depth += 1

        for x in range(4):
            nx, ny = dx[x] + i, dy[x] + j
            if 0 <= nx < n and 0 <= ny < m:
                if arr[nx][ny] != '*' and arr[nx][ny] != 'X' and visited[nx][ny] is True and arr[nx][ny] != 'S':
                    heapq.heappush(q, (step + 1, nx, ny))
                    visited[nx][ny] = False

    return 'KAKTUS'


print(mv_dochi())
```

<br>

### 💾 느낀점

1.  **두 가지가 동시에 번지는** 문제를 처음 제대로 풀어 봤다.  
    물을 먼저 번지게 하고 고슴도치를 움직인다는 순서만 지키면 나머지는 평범한 BFS 였다.

2.  시간이 섞이지 않게 하는 게 제일 까다로웠다.  
    `now_depth` 로 지금 몇 분째인지 들고 다니면서 그 분의 물을 한 번만 번지게 했다.

3.  보통은 물의 도달 시간을 먼저 전부 구해 놓고 비교하는 방식을 많이 쓰는데,  
    나는 **같이 돌리는** 쪽으로 짰다. 돌아가긴 하지만 순서를 한 번 틀리면 디버깅이 힘들었다.

4.  "물은 굴로 번지지 않는다"처럼 작아 보이는 조건이 답을 바꾼다.  
    이런 문제는 조건을 하나씩 체크리스트로 적어 두고 코드와 대조하는 게 나은 것 같다.
