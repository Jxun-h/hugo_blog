---
author: ["Jxun-h"]
title: "[BOJ] 16236 아기 상어 with Python"
date: "2026-12-07 18:28:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "BFS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16236" target="_blank">BOJ 16236 아기 상어</a>

<br>

### 💡 조건

1.  N × N 크기의 공간에 물고기 M마리와 아기 상어 1마리가 있다.  
    가장 처음에 아기 상어의 크기는 **2**이고 1초에 상하좌우로 인접한 한 칸씩 이동한다.

2.  아기 상어는 **자신의 크기보다 큰 물고기가 있는 칸은 지나갈 수 없고**, 나머지 칸은 모두 지나갈 수 있다.

3.  아기 상어는 **자신의 크기보다 작은 물고기만** 먹을 수 있다. 크기가 같은 물고기는 먹을 수 없지만 지나갈 수는 있다.

4.  먹을 수 있는 물고기가 여러 마리면 **거리가 가장 가까운 물고기**를 먹으러 간다.  
    거리가 같으면 **가장 위에 있는 물고기**, 그래도 같으면 **가장 왼쪽에 있는 물고기**를 먹는다.

5.  아기 상어는 자신의 크기와 **같은 수의 물고기를 먹을 때마다 크기가 1 증가**한다.

6.  첫째 줄에 공간의 크기 N(2 ≤ N ≤ 20)이 주어진다.  
    공간의 상태는 0(빈 칸), 1~6(물고기 크기), 9(아기 상어의 위치)로 주어진다.

7.  아기 상어가 **몇 초 동안 엄마 상어에게 도움을 요청하지 않고** 물고기를 잡아먹을 수 있는지 출력한다.

8.  **BFS, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
0 0 0
0 0 0
0 9 0
```

#### 실행결과 1

```py
0
```

#### 예제 2

```py
3
0 0 1
0 0 0
0 9 0
```

#### 실행결과 2

```py
3
```

#### 예제 3

```py
4
4 3 2 1
0 0 0 0
0 0 9 0
1 2 3 4
```

#### 실행결과 3

```py
14
```

#### 예제 4

```py
6
5 4 3 2 3 4
4 3 2 3 4 5
3 2 9 5 6 6
2 1 2 3 4 5
3 2 1 6 5 4
6 6 6 6 6 6
```

#### 실행결과 4

```py
60
```

<br>

### ⌨️ 문제 풀이

1.  **"먹을 물고기 하나 고르기"를 반복**하는 문제다.  
    한 번 고를 때마다 BFS 를 돌려 먹을 수 있는 물고기까지의 거리를 전부 구한다.

2.  입력을 받으면서 9가 있는 자리를 `shark_xy` 에 기억하고 그 칸을 0으로 바꿔 둔다.

3.  `bfs()` 는 상어 자리에서 출발해 **크기 이하인 칸**만 지나간다.  
    자기보다 큰 물고기는 지나갈 수 없다는 조건이 여기 들어간다.

    ```py
    if dist[nx][ny] == 0 and board[nx][ny] <= shark_size:
    ```

4.  지나가는 중에 **크기가 자기보다 작은 물고기**를 만나면 후보로 힙에 넣는다.

    ```py
    if board[nx][ny] != 0 and board[nx][ny] < shark_size:
        heapq.heappush(hq, [dist[x][y] + 1, nx, ny])
    ```

5.  힙에 `[거리, 행, 열]` 순서로 넣는 것이 핵심이다.  
    꺼내면 **거리 → 위쪽 → 왼쪽** 순으로 나오는데, 이게 문제가 말한 우선순위와 정확히 같다.

6.  힙이 비어 있으면 더 먹을 물고기가 없다는 뜻이라 지금까지의 `res` 를 출력하고 끝낸다.

7.  하나 꺼내면 그 거리를 `res` 에 더하고, 그 칸을 0으로 비우고, 상어를 그 자리로 옮긴다.  
    그리고 **힙을 비워서** 다음 BFS 를 새로 시작한다.

8.  먹은 수가 크기와 같아지면 크기를 1 늘리고 먹은 수를 0으로 되돌린다.

    ```py
    if shark_stack >= shark_size:
        shark_stack = 0
        shark_size += 1
    ```

9.  N이 20이라 칸이 400개뿐이고 물고기도 그만큼이라, BFS 를 수백 번 돌려도 충분하다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
import heapq
from collections import deque


n = int(stdin.readline().strip())
hq = []

board = []
shark_xy = (0, 0)
dx, dy = [1, 0, 0, -1], [0, 1, -1, 0]
shark_size = 2
shark_stack = 0

for i in range(n):
    data = list(map(int, stdin.readline().rstrip().split()))
    for j in range(n):
        if data[j] == 9:
            shark_xy = (i, j)
    board.append(data)

board[shark_xy[0]][shark_xy[1]] = 0


def bfs():
    dist = [[0] * n for _ in range(n)]

    q = deque()
    q.append(shark_xy)

    while q:
        x, y = q.popleft()
        for i in range(4):
            nx, ny = dx[i] + x, dy[i] + y
            if -1 < nx < n and -1 < ny < n:
                if dist[nx][ny] == 0 and board[nx][ny] <= shark_size:
                    dist[nx][ny] = dist[x][y] + 1
                    q.append((nx, ny))
                    if board[nx][ny] != 0 and board[nx][ny] < shark_size:
                        heapq.heappush(hq, [dist[x][y] + 1, nx, ny])


res = 0
while 1:
    bfs()
    if not hq:
        print(res)
        break
    else:
        dist, x, y = heapq.heappop(hq)
        res += dist
        board[x][y] = 0
        shark_stack += 1
        shark_xy = (x, y)
        hq = []

        if shark_stack >= shark_size:
            shark_stack = 0
            shark_size += 1
```

<br>

### 💾 느낀점

1.  구현할 조건이 많은 문제였다. **지나갈 수 있는 크기**와 **먹을 수 있는 크기**가 다르다는 걸 놓치면 바로 틀린다.

2.  우선순위를 `if` 로 일일이 비교하려다가, **힙에 `[거리, 행, 열]` 순서로 넣으면 끝난다**는 걸 깨닫고 코드가 확 줄었다.  
    튜플 비교 순서가 문제의 우선순위와 똑같다는 게 운이 좋았다.

3.  물고기를 하나 먹을 때마다 힙을 비우는 걸 빼먹으면 이전 BFS 의 후보가 남아 엉뚱한 답이 나온다.  
    상태가 바뀌면 이전 계산을 버려야 한다는 걸 다시 확인했다.

4.  크기가 커지는 조건을 `>=` 로 둔 건 혹시 몰라서였는데, 생각해 보면 `==` 로도 같다.  
    먹을 때마다 검사하니 한 번에 두 칸 넘어갈 일이 없기 때문이다.
